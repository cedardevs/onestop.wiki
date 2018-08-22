<a id="toc"></a>
# SAML Authentication and Authorization

## Table of Contents 
- [Java Cryptographic Extension (JCE)](#jce)
- [Identity providers and their documentation](#idp-doc)
  * [ICAM](#icam)
  * [login.gov](#logingov)
- [Certificates for trusting ICAM login](#certificates-icam)
  * [Mac instructions](#mac-instructions)
  * [ICAM development servers](#icam-dev-servers)
  * [ICAM production servers](#icam-prod-servers)
  * [Existing development keystores](#existing-keystores)
  * [Generating Java keystore for future deployments](#generating-keystore)
  * [Change alias of keystore key, if needed (defaults to "1")](#change-keystore-alias)
  * [Change password of private key, if needed](#change-private-key-password)
  * [How to verify keystore information](#verify-keystore)
- [Spring Security integration](#spring-security)
  * [application.yml](#application-yml)
  * [Authorization and data source setup](#authz-datasource)
  * [OpenSAML 3 and other dependencies](#opensaml3-dependencies)
  * [Spring Security configuration class](#spring-security-config)
  * [Spring Security custom filter](#spring-security-custom-filter)
  * [SAML filter utility](#saml-filter-util)
  * [Example IdentityProvider values](#example-idps)


## Java Cryptographic Extension (JCE) <a id="jce"></a>
It is possible you may run into an error like this one when using cryptographic libraries and features in Java (as you would be here):

``Exception in thread "main" java.security.InvalidKeyException: Illegal key size``

Before Java 9, most distributions of Java didn’t automatically provide the extended policies which allow for longer key lengths. As of Oracle Java 8 u162 this “unlimited” policy is enabled by default and you no longer need to manually install the policy file in the JRE or set the security property crypto.policy.
If, for whatever reason, you are not up to this version and still have this error, you can read more about the workaround here:

[JCE policy changes in Java SE 8u151, 8u152 and 8u162](https://golb.hplar.ch/2017/10/JCE-policy-changes-in-Java-SE-8u151-and-8u152.html)

## Identity providers and their documentation <a id="idp-doc"></a>

### ICAM <a id="icam"></a>

- [NOAA SSO Service Integration Primer](https://docs.google.com/document/d/1ZaSxIMiHiLvBSJ-YswuORJy_DFMH79ScX0tLePVFBzI/edit?usp=sharing)
- [ICAM System Change Request](https://www.csp.noaa.gov/noaa/security-program/HSPD-12/howtoguides/ICAM-Services-CCR.pdf)
- Points of Contact
  * NOAA ICAM Team <a href="mailto:icam.id.team@noaa.gov?Subject=ICAM%20Integration%20Questions" target="_top">icam.id.team@noaa.gov</a>

### login.gov <a id="logingov"></a>

- [https://www.login.gov/developers/](https://www.login.gov/developers/)
- Points of Contact
  * Steven Urciuoli - TEH-C-C <a href="mailto:steven.urciuoli@gsa.gov?Subject=login%2Egov%20Integration%20Questions" target="_top">steven.urciuoli@gsa.gov</a>
  * Vishal Iyer - QEACC <a href="mailto:vishal.iyer@gsa.gov?Subject=login%2Egov%20Integration%20Questions" target="_top">vishal.iyer@gsa.gov</a>

## Certificates for trusting ICAM login <a id="certificates-icam"></a>

### Mac instructions <a id="mac-instructions"></a>

Even if you aren’t using CAC authentication with ICAM, you will need the “DoD Root CA 3” certificate from this site:

[https://militarycac.com/macnotes.htm#DoD_certificates](https://militarycac.com/macnotes.htm#DoD_certificates)

You’ll find a link to this root certificate in the section regarding adding certs:

[http://militarycac.com/maccerts/RootCert3.cer](http://militarycac.com/maccerts/RootCert3.cer)

Once you’ve installed the root cert into Keychain Access, you will need to locate that cert in Keychain Access. Double-click on it, and expand the “Trust” section to set “Always trust” when using this certificate.

After you’ve trusted this certificate, you should be able to navigate to this site:

[https://crl.gds.disa.mil/](https://crl.gds.disa.mil/)

Here, you can download additional certificate authorities.

### ICAM development servers <a id="icam-dev-servers"></a>

- DOD ID SW CA-37
- DOD ID SW CA-38

### ICAM production servers <a id="icam-prod-servers"></a>

ICAM Production SSO server certificates are issued by Digicert which should be trusted on most machines and not require additional certificates.

### Existing development keystores <a id="existing-keystores"></a>

You can find pre-generated, password-protected JKS Keystores here:

- [sciapps.colorado.edu.jks](https://github.com/cedardevs/help/blob/master/keystores/sciapps.colorado.edu.jks)

### Generating Java keystore for future deployments <a id="generating-keystore"></a>

This is the first step in creating the keystore. You will need:

- public certificate (.cer)
- private key (.key)

For example, if you were generating the keystore from the public cert / private key used on sciapps.colorado.edu:

`openssl pkcs12 -export -in sciapps.colorado.edu.cer -inkey sciapps.colorado.edu.key -out keystore.p12`

`Enter Export Password: <enter and write down .p12 keystore password>`

`Verifying - Enter Export Password: <enter and write down .p12 keystore password>`

This will generate an intermediate .p12 keystore, but you will want to convert this file into a JKS (Java Key Store) for compatibility with various Java libraries:

```
keytool -importkeystore -srckeystore keystore.p12 \
> -srcstoretype PKCS12 \
> -destkeystore keystore.jks \
> -deststoretype JKS
```

```
Enter destination keystore password: <enter and write down .jks keystore password>
Re-enter new password: <enter and write down .jks keystore password>
Enter source keystore password: <this is the password you used to create the p12 keystore>
Entry for alias 1 successfully imported.
Import command completed:  1 entries successfully imported, 0 entries failed or cancelled
```

### Change alias of keystore key, if needed (defaults to "1") <a id="change-keystore-alias"></a>

Some of the logic used in the OpenSAML libraries to sign requests use this alias to pull the private key out of the keystore (there could be multiple keys in this store). You should know that if you generated this keystore manually, it will autogenerate an alias of “1”.

For the sake of coherency, I highly recommend changing this alias to something more meaningful in your keystore.

```
keytool -changealias -alias "1" -destalias "sciapps.colorado.edu" -keystore keystore.jks
Enter keystore password:
Enter key password for <1>
```

### Change password of private key, if needed <a id="change-private-key-password"></a>

_You can probably ignore this step!_

For the sake of development we are simply using a password for the keystore and not the key within the keystore, so this command is unnecessary.

Note: If you DO set this, Keycloak’s JBoss implementation apparently needs this password to match the keystore password (weird), if setting a private key password at all.

`keytool -keypasswd -alias sciapps.colorado.edu -keystore keystore.jks`

### How to verify keystore information <a id="verify-keystore"></a>

```
keytool -list -v -keystore keystore.jks
Enter keystore password: <this is the password you used to create the jks keystore>
```

## Spring Security integration <a id="spring-security"></a>

### application.yml <a id="application-yml"></a>
---
#### high-level feature toggles

- The `security.ignored` line should be commented out if the auth feature is **enabled**.
- `features.secure.upload` should be `true` if auth feature is **enabled**
- `features.secure.authorization` should be `true` if auth feature is **enabled**
- `features.basicAuth.disabled` should be `false` if auth feature is **enabled**

Note: settings below reflect a **disabled** auth feature.
```
security.ignored: /**
features.secure.upload: false
features.secure.authorization: false
features.basicAuth.disabled: true
```
---
#### user role config

These are the users and roles to be bootstrapped into the authorization data source.
```
roles.names: ADMIN;USER
user.roles: elliott.richerson@noaa.gov:ADMIN;bao.nguyen@noaa.gov:ADMIN
```
---
#### keystore config

Note: `key-password` only needs to be set if the JKS keystore has a password on the private key inside the key store. For our development cert on sciapps.colorado.edu, this is not needed, but this may be required in a production environment.
```
server:
  # Comment out everything between the dashes if auth feature is disabled
  # -----------------------------------------------------------------
  ssl:
    key-alias: \${KEYSTORE_ALIAS}
    #key-password: \${KEY_PASSWORD}
    enabled-protocols: TLSv1.2
    protocol: TLS
    enabled: true
    key-store-password: \${KEYSTORE_PASSWORD}
    key-store: /etc/api-metadata/keystore.jks
    key-store-type: JKS
  # -----------------------------------------------------------------
```
---
#### SAML Identity Provider Configuration

If the auth feature is **enabled**, then you will need to provide an identity provider configuration based on the identity provider used for SAML authentication.

The following sections are examples of how an identity provider has been configured for localhost and sciapps development.

The SP metadata we provide to the identity provider to be imported in their sandbox/development environments determines some of these values and requires some knowledge. For example, the `issuerSP` (otherwise known as the `entityID` in your metadata).

The assertion consumer service URLs are also determined by you in the metadata you provide the IDPs, so these need to match exactly.

These values can be determined from IDP metadata provided by the identity provider:

- `loginEndpoint` (String)
- `loginBinding` (String)
- `logoutEndpoint` (String)
- `logoutBinding` (String)
- `issuerIDP` (String)

login.gov IDP Metadata:
- [sandbox environment](https://idp.int.identitysandbox.gov/api/saml/metadata)
- production environment ?

ICAM IDP Metadata:
- [inquire with the ICAM team for their IDP metadata](#icam)

Some values (indicated below) should **not** need to change between environments, but they might be different for different identity providers. Note the differences in the examples below between ICAM and login.gov.

- `authnContextRefs` (List<String>)
- `authnContextComparisonType` (String)
- `nameIDPolicyFormat` (String)
- `forceAuthn` (Boolean)
- `isPassive` (Boolean)
- `signatureAlgorithm` (String)
- `signatureCanonicalizationAlgorithm` (String)
- `digestAlgorithm` (String)

The following values are also specific to identity provider, but they are related to how the response from the identity provider (when successful) is parsed. Because the structure of the responses from different identity providers can be different, these values indicate how to extract the UUID and email assertions differently.

- `emailAssertionName` (String)
- `emailAssertionNameFormat` (String)
- `uuidAssertionName` (String)
- `uuidAssertionNameFormat` (String)

**NOTE**: Spring's `@Configuration` class will interpret `prop: null` in a YML file as an an empty string `""`. If you actually need a null value, simply comment out the line or remove the line from the YML. The configuration will then interpret that parameter as `null`. This is sometimes necessary to make a proper request for an identity provider so that extraneous values in an `<AuthnRequest>` are left out rather than set to empty strings or `false` in the case of a `Boolean`.

```
# - comment out between dashes if auth feature is disabled
# -----------------------------------------------------------------
# ICAM (sciapps)
# -----------------------------------------------------------------
#identityProvider:
#  name: "ICAM (sciapps)"
#  loginEndpoint: "https://sso-dev.lb.csp.noaa.gov:443/openam/SSOPOST/metaAlias/noaa-online/noaa-online-idp"
#  loginBinding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
#  logoutEndpoint: "https://sso-dev.lb.csp.noaa.gov:443/openam/IDPSloRedirect/metaAlias/noaa-online/noaa-online-idp"
#  logoutBinding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
#  issuerSP: "https://sciapps.colorado.edu/onestop/api/"
#  issuerIDP: "noaa-online-idp"
#  authnContextRefs:
#    - "urn:oasis:names:tc:SAML:2.0:ac:classes:unspecified"
#  authnContextComparisonType: "minimum"
#  assertionConsumerServiceURL: "https://sciapps.colorado.edu/onestop/api/loginConsume"
#  assertionConsumerServiceLogoutURL: "https://sciapps.colorado.edu/onestop/api/logoutConsume"
#  nameIDPolicyFormat: "urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified"
##  forceAuthn: null
##  isPassive: null
#  signatureAlgorithm: "http://www.w3.org/2000/09/xmldsig#rsa-sha1"
#  signatureCanonicalizationAlgorithm: "http://www.w3.org/2001/10/xml-exc-c14n#"
#  digestAlgorithm: "http://www.w3.org/2000/09/xmldsig#sha1"
#  emailAssertionName: "mail"
##  emailAssertionNameFormat: null
#  uuidAssertionName: "uid"
##  uuidAssertionNameFormat: null
# -----------------------------------------------------------------
# ICAM (localhost)
# -----------------------------------------------------------------
#identityprovider:
#  name: "ICAM (localhost)"
#  loginEndpoint: "https://sso-dev.lb.csp.noaa.gov:443/openam/SSOPOST/metaAlias/noaa-online/noaa-online-idp"
#  loginBinding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
#  logoutEndpoint: "https://sso-dev.lb.csp.noaa.gov:443/openam/IDPSloRedirect/metaAlias/noaa-online/noaa-online-idp"
#  logoutBinding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
#  issuerSP: "https://localhost:8098/onestop/api/"
#  issuerIDP: "noaa-online-idp"
#  authnContextRefs:
#    - "urn:oasis:names:tc:SAML:2.0:ac:classes:unspecified"
#  authnContextComparisonType: "minimum"
#  assertionConsumerServiceURL: "https://localhost:8098/onestop/api/loginConsume"
#  assertionConsumerServiceLogoutURL: "https://localhost:8098/onestop/api/logoutConsume"
#  nameIDPolicyFormat: "urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified"
#  forceAuthn: null
#  isPassive: null
#  signatureAlgorithm: "http://www.w3.org/2000/09/xmldsig#rsa-sha1"
#  signatureCanonicalizationAlgorithm: "http://www.w3.org/2001/10/xml-exc-c14n#"
#  digestAlgorithm: "http://www.w3.org/2000/09/xmldsig#sha1"
#  emailAssertionName: "mail"
##  emailAssertionNameFormat: null
#  uuidAssertionName: "uid"
##  uuidAssertionNameFormat: null
# -----------------------------------------------------------------
# login.gov (sciapps)
# -----------------------------------------------------------------
#identityProvider:
#  name: "login.gov (sciapps)"
#  loginEndpoint: "https://idp.int.identitysandbox.gov/api/saml/auth"
#  loginBinding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
#  logoutEndpoint: "https://idp.int.identitysandbox.gov/api/saml/logout"
#  logoutBinding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
#  issuerSP: "urn:gov:gsa:SAML:2.0.profiles:sp:sso:NOAA:authentication_sciapps"
#  issuerIDP: "https://idp.int.identitysandbox.gov/api/saml"
#  authnContextRefs:
#    - "http://idmanagement.gov/ns/assurance/loa/1"
#    - "http://idmanagement.gov/ns/requested_attributes?ReqAttr=email"
#  authnContextComparisonType: "minimum"
#  assertionConsumerServiceURL: "https://sciapps.colorado.edu/onestop/api/loginConsume"
#  assertionConsumerServiceLogoutURL: "https://sciapps.colorado.edu/onestop/api/logoutConsume"
#  nameIDPolicyFormat: "urn:oasis:names:tc:SAML:2.0:nameid-format:persistent"
#  forceAuthn: false
#  isPassive: true
#  signatureAlgorithm: "http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"
#  signatureCanonicalizationAlgorithm: "http://www.w3.org/2001/10/xml-exc-c14n#"
#  digestAlgorithm: "http://www.w3.org/2001/04/xmlenc#sha256"
#  emailAssertionName: "email"
#  emailAssertionNameFormat: "urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress"
#  uuidAssertionName: "uuid"
#  uuidAssertionNameFormat: "urn:oasis:names:tc:SAML:2.0:nameid-format:persistent"
# -----------------------------------------------------------------
# login.gov (localhost)
# -----------------------------------------------------------------
#identityProvider:
#  name: "login.gov (localhost)"
#  loginEndpoint: "https://idp.int.identitysandbox.gov/api/saml/auth"
#  loginBinding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
#  logoutEndpoint: "https://idp.int.identitysandbox.gov/api/saml/logout"
#  logoutBinding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
#  issuerSP: "urn:gov:gsa:SAML:2.0.profiles:sp:sso:NOAA:authentication_localhost"
#  issuerIDP: "https://idp.int.identitysandbox.gov/api/saml"
#  authnContextRefs:
#    - "http://idmanagement.gov/ns/assurance/loa/1"
#    - "http://idmanagement.gov/ns/requested_attributes?ReqAttr=email"
#  authnContextComparisonType: "minimum"
#  assertionConsumerServiceURL: "https://localhost:8098/onestop/api/loginConsume"
#  assertionConsumerServiceLogoutURL: "https://localhost:8098/onestop/api/logoutConsume"
#  nameIDPolicyFormat: "urn:oasis:names:tc:SAML:2.0:nameid-format:persistent"
#  forceAuthn: false
#  isPassive: true
#  signatureAlgorithm: "http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"
#  signatureCanonicalizationAlgorithm: "http://www.w3.org/2001/10/xml-exc-c14n#"
#  digestAlgorithm: "http://www.w3.org/2001/04/xmlenc#sha256"
#  emailAssertionName: "email"
#  emailAssertionNameFormat: "urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress"
#  uuidAssertionName: "uuid"
#  uuidAssertionNameFormat: "urn:oasis:names:tc:SAML:2.0:nameid-format:persistent"
# -----------------------------------------------------------------
```

### Authorization and data source setup <a id="authz-datasource"></a>

### OpenSAML 3 and other dependencies <a id="opensaml3-dependencies"></a>

### Spring Security configuration class <a id="spring-security-config"></a>

### Spring Security custom filter <a id="spring-security-custom-filter"></a>

### SAML filter utility <a id="saml-filter-util"></a>

### Example IdentityProvider values <a id="example-idps"></a>

[return to table of contents](#toc)