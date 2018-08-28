<a id="toc"></a>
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
    + [Identity Provider Example Configs](#idp-example-configs)
  * [Authorization and data source setup](#authz-datasource)
  * [OpenSAML 3 and other dependencies](#opensaml3-dependencies)
  * [Spring Security configuration class](#spring-security-config)
  * [Spring Security custom filter](#spring-security-custom-filter)
  * [SAML filter utility](#saml-filter-util)
  * [Populating IdentityProvider from YML](#idp-from-yml)

<a id="jce"></a>
## Java Cryptographic Extension (JCE)
It is possible you may run into an error like this one when using cryptographic libraries and features in Java (as you would be here):

``Exception in thread "main" java.security.InvalidKeyException: Illegal key size``

Before Java 9, most distributions of Java didn’t automatically provide the extended policies which allow for longer key lengths. As of Oracle Java 8 u162 this “unlimited” policy is enabled by default and you no longer need to manually install the policy file in the JRE or set the security property crypto.policy.
If, for whatever reason, you are not up to this version and still have this error, you can read more about the workaround here:

[JCE policy changes in Java SE 8u151, 8u152 and 8u162](https://golb.hplar.ch/2017/10/JCE-policy-changes-in-Java-SE-8u151-and-8u152.html)

[↑ return to table of contents](#toc)

<a id="idp-doc"></a>
## Identity providers and their documentation

<a id="icam"></a>
### ICAM

- [NOAA SSO Service Integration Primer](https://docs.google.com/document/d/1ZaSxIMiHiLvBSJ-YswuORJy_DFMH79ScX0tLePVFBzI/edit?usp=sharing)
- [ICAM System Change Request](https://www.csp.noaa.gov/noaa/security-program/HSPD-12/howtoguides/ICAM-Services-CCR.pdf)
- Points of Contact
  * NOAA ICAM Team <a href="mailto:icam.id.team@noaa.gov?Subject=ICAM%20Integration%20Questions" target="_top">icam.id.team@noaa.gov</a>

- SP Metadata examples (compare to `IdentityProvider` [example configs](#idp-example-configs))
  * [sciapps metadata](https://raw.githubusercontent.com/cedardevs/onestop/master/api-metadata/src/main/groovy/org.cedar.onestop.api.metadata/security/SP_Metadata_ICAM_sciapps.xml)
  * [localhost metadata](https://raw.githubusercontent.com/cedardevs/onestop/master/api-metadata/src/main/groovy/org.cedar.onestop.api.metadata/security/SP_Metadata_ICAM_local.xml)

To generate the metadata manually for ICAM as listed above, the following online utility was used:
- [OneLogin SP Metadata Online Tool](https://developers.onelogin.com/saml/online-tools/build-metadata/sp)

<a id="logingov"></a>
### login.gov

- [https://www.login.gov/developers/](https://www.login.gov/developers/)
- Points of Contact
  * Steven Urciuoli - TEH-C-C <a href="mailto:steven.urciuoli@gsa.gov?Subject=login%2Egov%20Integration%20Questions" target="_top">steven.urciuoli@gsa.gov</a>
  * Vishal Iyer - QEACC <a href="mailto:vishal.iyer@gsa.gov?Subject=login%2Egov%20Integration%20Questions" target="_top">vishal.iyer@gsa.gov</a>

- SP Metadata (configured through [login.gov Dashboard](https://dashboard.int.identitysandbox.gov/))

#### login.gov screenshot of Dashboard w/test apps list
[[https://github.com/cedardevs/onestop/blob/master/wiki/images/login-gov-dashboard.png|alt=login.gov dashboard]]

#### login.gov screenshot of "SP Metadata" config for sciapps
[[https://github.com/cedardevs/onestop/blob/master/wiki/images/login-gov-app-sciapps.png|alt=login.gov dashboard]]

#### login.gov screenshot of "SP Metadata" config for localhost
[[https://github.com/cedardevs/onestop/blob/master/wiki/images/login-gov-app-localhost.png|alt=login.gov dashboard]]


[↑ return to table of contents](#toc)

<a id="certificates-icam"></a>
## Certificates for trusting ICAM login

<a id="mac-instructions"></a>
### Mac instructions

Even if you aren’t using CAC authentication with ICAM, you will need the “DoD Root CA 3” certificate from this site:

[https://militarycac.com/macnotes.htm#DoD_certificates](https://militarycac.com/macnotes.htm#DoD_certificates)

You’ll find a link to this root certificate in the section regarding adding certs:

[http://militarycac.com/maccerts/RootCert3.cer](http://militarycac.com/maccerts/RootCert3.cer)

Once you’ve installed the root cert into Keychain Access, you will need to locate that cert in Keychain Access. Double-click on it, and expand the “Trust” section to set “Always trust” when using this certificate.

After you’ve trusted this certificate, you should be able to navigate to this site:

[https://crl.gds.disa.mil/](https://crl.gds.disa.mil/)

Here, you can download additional certificate authorities.

<a id="icam-dev-servers"></a>
### ICAM development servers

- DOD ID SW CA-37
- DOD ID SW CA-38

<a id="icam-prod-servers"></a>
### ICAM production servers

ICAM Production SSO server certificates are issued by Digicert which should be trusted on most machines and not require additional certificates.

<a id="existing-keystores"></a>
### Existing development keystores

You can find pre-generated, password-protected JKS Keystores here:

- [sciapps.colorado.edu.jks](https://github.com/cedardevs/help/blob/master/keystores/sciapps.colorado.edu.jks)

<a id="generating-keystore"></a>
### Generating Java keystore for future deployments

This is the first step in creating the keystore. You will need:

- public certificate (.cer)
- private key (.key)

We have traditionally deployed the public cert on sciapps to `/etc/ssl/certs`. It is stored as an ansible vault encrypted file in our `cu-server-admin` project. Originally the certificate and key was obtained from CU IT when they setup our servers for us.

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

<a id="change-keystore-alias"></a>
### Change alias of keystore key, if needed (defaults to "1")

Some of the logic used in the OpenSAML libraries to sign requests use this alias to pull the private key out of the keystore (there could be multiple keys in this store). You should know that if you generated this keystore manually, it will autogenerate an alias of “1”.

For the sake of coherency, I highly recommend changing this alias to something more meaningful in your keystore.

```
keytool -changealias -alias "1" -destalias "sciapps.colorado.edu" -keystore keystore.jks
Enter keystore password:
Enter key password for <1>
```

<a id="change-private-key-password"></a>
### Change password of private key, if needed

_You can probably ignore this step!_

For the sake of development we are simply using a password for the keystore and not the key within the keystore, so this command is unnecessary.

**Note**: If you DO set this, Keycloak’s JBoss implementation apparently needs this password to match the keystore password (weird), if setting a private key password at all.

`keytool -keypasswd -alias sciapps.colorado.edu -keystore keystore.jks`

<a id="verify-keystore"></a>
### How to verify keystore information

```
keytool -list -v -keystore keystore.jks
Enter keystore password: <this is the password you used to create the jks keystore>
```

[↑ return to table of contents](#toc)

<a id="spring-security"></a>
## Spring Security integration

<a id="application-yml"></a>
### application.yml
---
#### high-level feature toggles

- The `security.ignored` line should be commented out if the auth feature is **enabled**.
- `features.secure.upload` should be `true` if auth feature is **enabled**
- `features.secure.authorization` should be `true` if auth feature is **enabled**
- `features.basicAuth.disabled` should be `false` if auth feature is **enabled**

**Note**: settings below reflect a **disabled** auth feature.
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

**Note**: `key-password` only needs to be set if the JKS keystore has a password on the private key inside the key store. For our development cert on sciapps.colorado.edu, this is not needed, but this may be required in a production environment.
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

If the auth feature is **enabled**, then you will need to supply a configuration based on the identity provider used for SAML authentication. The `identityprovider` prefix is needed as a parent of the following properties in order for the configuration to be picked up.

- `name` (String) this is a convenience string for logging/debugging purposes

The SP metadata we provide to the identity providers to be imported in their sandbox/development environments determines the following properties.

- `issuerSP` (String) otherwise known as `entityID` in your SP metadata
- `assertionConsumerServiceURL` (String)
- `assertionConsumerServiceLogoutURL` (String)

The custom filter integrates directly into a Spring Boot app (as a temporary stop-gap solution) and compares the full path of the request coming in to the "assertion consumer service" URLs to make a determination about attempting authentication in Spring or delegating a secure endpoint to our SAML filter utility. The assertion consumer service URLs are also determined by you in the metadata you provide the IDPs, so these need to match exactly.

Some other properties can be determined from IDP metadata provided by the identity provider. Please reference the IDP metadata for the bindings associated with these endpoints and pay close attention to the differences. For ICAM and login.gov the bindings in the examples below will be your best bet, as other bindings types have not be fully tested.

- `loginEndpoint` (String)
- `loginBinding` (String) ensure this binding matches the endpoint binding type
- `logoutEndpoint` (String)
- `logoutBinding` (String) ensure this binding matches the endpoint binding type
- `issuerIDP` (String)

#### login.gov IDP Metadata:
- [sandbox environment](https://idp.int.identitysandbox.gov/api/saml/metadata)
- production environment ?

#### ICAM IDP Metadata:
- [inquire with the ICAM team for their IDP metadata](#icam)

Some values (indicated below) should **not** need to change between environments (dev/test/prod), but they might be different for different identity providers. Note the differences in the examples between ICAM and login.gov.

- `authnContextRefs` (List<String>)
- `authnContextComparisonType` (String)
- `nameIDPolicyFormat` (String)
- `forceAuthn` (Boolean) `null` for ICAM => do not set in YML!
- `isPassive` (Boolean) `null` for ICAM => do not set in YML!
- `signatureAlgorithm` (String)
- `signatureCanonicalizationAlgorithm` (String)
- `digestAlgorithm` (String)

The following values are also specific to identity provider, but they are related to how the response from the identity provider (when successful) is parsed. Because the structure of the responses from different identity providers can be different, these values indicate how to extract the UUID and email assertions.

- `emailAssertionName` (String)
- `emailAssertionNameFormat` (String) `null` for ICAM => do not set in YML!
- `uuidAssertionName` (String)
- `uuidAssertionNameFormat` (String) `null` for ICAM => do not set in YML!

**Warning**: Spring's `@Configuration` class will interpret `prop: null` in a YML file as an an empty string `""`. If you actually need a null value, simply comment out the line or remove the line from the YML. The configuration will then interpret that parameter as `null`. This is sometimes necessary to make a proper request for an identity provider so that extraneous values in an `<AuthnRequest>` are left out rather than set to empty strings or `false` in the case of a `Boolean`.

The following sections are examples of how an identity provider has been configured for localhost and sciapps development.

<a id="idp-example-configs"></a>
### Identity Provider Example Configs

#### ICAM (sciapps)
```
identityprovider:
  name: "ICAM (sciapps)"
  loginEndpoint: "https://sso-dev.lb.csp.noaa.gov:443/openam/SSOPOST/metaAlias/noaa-online/noaa-online-idp"
  loginBinding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
  logoutEndpoint: "https://sso-dev.lb.csp.noaa.gov:443/openam/IDPSloRedirect/metaAlias/noaa-online/noaa-online-idp"
  logoutBinding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
  issuerSP: "https://sciapps.colorado.edu/onestop/api/"
  issuerIDP: "noaa-online-idp"
  authnContextRefs:
    - "urn:oasis:names:tc:SAML:2.0:ac:classes:unspecified"
  authnContextComparisonType: "minimum"
  assertionConsumerServiceURL: "https://sciapps.colorado.edu/onestop/api/loginConsume"
  assertionConsumerServiceLogoutURL: "https://sciapps.colorado.edu/onestop/api/logoutConsume"
  nameIDPolicyFormat: "urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified"
  signatureAlgorithm: "http://www.w3.org/2000/09/xmldsig#rsa-sha1"
  signatureCanonicalizationAlgorithm: "http://www.w3.org/2001/10/xml-exc-c14n#"
  digestAlgorithm: "http://www.w3.org/2000/09/xmldsig#sha1"
  emailAssertionName: "mail"
  uuidAssertionName: "uid"
```
#### ICAM (localhost)
```
identityprovider:
  name: "ICAM (localhost)"
  loginEndpoint: "https://sso-dev.lb.csp.noaa.gov:443/openam/SSOPOST/metaAlias/noaa-online/noaa-online-idp"
  loginBinding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
  logoutEndpoint: "https://sso-dev.lb.csp.noaa.gov:443/openam/IDPSloRedirect/metaAlias/noaa-online/noaa-online-idp"
  logoutBinding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
  issuerSP: "https://localhost:8098/onestop/api/"
  issuerIDP: "noaa-online-idp"
  authnContextRefs:
    - "urn:oasis:names:tc:SAML:2.0:ac:classes:unspecified"
  authnContextComparisonType: "minimum"
  assertionConsumerServiceURL: "https://localhost:8098/onestop/api/loginConsume"
  assertionConsumerServiceLogoutURL: "https://localhost:8098/onestop/api/logoutConsume"
  nameIDPolicyFormat: "urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified"
  signatureAlgorithm: "http://www.w3.org/2000/09/xmldsig#rsa-sha1"
  signatureCanonicalizationAlgorithm: "http://www.w3.org/2001/10/xml-exc-c14n#"
  digestAlgorithm: "http://www.w3.org/2000/09/xmldsig#sha1"
  emailAssertionName: "mail"
  uuidAssertionName: "uid"
```
#### login.gov (sciapps)
```
identityprovider:
  name: "login.gov (sciapps)"
  loginEndpoint: "https://idp.int.identitysandbox.gov/api/saml/auth"
  loginBinding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
  logoutEndpoint: "https://idp.int.identitysandbox.gov/api/saml/logout"
  logoutBinding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
  issuerSP: "urn:gov:gsa:SAML:2.0.profiles:sp:sso:NOAA:authentication_sciapps"
  issuerIDP: "https://idp.int.identitysandbox.gov/api/saml"
  authnContextRefs:
    - "http://idmanagement.gov/ns/assurance/loa/1"
    - "http://idmanagement.gov/ns/requested_attributes?ReqAttr=email"
  authnContextComparisonType: "minimum"
  assertionConsumerServiceURL: "https://sciapps.colorado.edu/onestop/api/loginConsume"
  assertionConsumerServiceLogoutURL: "https://sciapps.colorado.edu/onestop/api/logoutConsume"
  nameIDPolicyFormat: "urn:oasis:names:tc:SAML:2.0:nameid-format:persistent"
  forceAuthn: false
  isPassive: true
  signatureAlgorithm: "http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"
  signatureCanonicalizationAlgorithm: "http://www.w3.org/2001/10/xml-exc-c14n#"
  digestAlgorithm: "http://www.w3.org/2001/04/xmlenc#sha256"
  emailAssertionName: "email"
  emailAssertionNameFormat: "urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress"
  uuidAssertionName: "uuid"
  uuidAssertionNameFormat: "urn:oasis:names:tc:SAML:2.0:nameid-format:persistent"
```
#### login.gov (localhost)
```
identityprovider:
  name: "login.gov (localhost)"
  loginEndpoint: "https://idp.int.identitysandbox.gov/api/saml/auth"
  loginBinding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
  logoutEndpoint: "https://idp.int.identitysandbox.gov/api/saml/logout"
  logoutBinding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
  issuerSP: "urn:gov:gsa:SAML:2.0.profiles:sp:sso:NOAA:authentication_localhost"
  issuerIDP: "https://idp.int.identitysandbox.gov/api/saml"
  authnContextRefs:
    - "http://idmanagement.gov/ns/assurance/loa/1"
    - "http://idmanagement.gov/ns/requested_attributes?ReqAttr=email"
  authnContextComparisonType: "minimum"
  assertionConsumerServiceURL: "https://localhost:8098/onestop/api/loginConsume"
  assertionConsumerServiceLogoutURL: "https://localhost:8098/onestop/api/logoutConsume"
  nameIDPolicyFormat: "urn:oasis:names:tc:SAML:2.0:nameid-format:persistent"
  forceAuthn: false
  isPassive: true
  signatureAlgorithm: "http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"
  signatureCanonicalizationAlgorithm: "http://www.w3.org/2001/10/xml-exc-c14n#"
  digestAlgorithm: "http://www.w3.org/2001/04/xmlenc#sha256"
  emailAssertionName: "email"
  emailAssertionNameFormat: "urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress"
  uuidAssertionName: "uuid"
  uuidAssertionNameFormat: "urn:oasis:names:tc:SAML:2.0:nameid-format:persistent"
```

[↑ return to table of contents](#toc)

<a id="authz-datasource"></a>
### Authorization and data source setup

This section details how to setup a datasource and schema for authorizing users logging in via any Authentication source. We are using an H2 in-memory database here, but any relational database can be used. This represents the minimal schema that uses a user’s email address for authorization.

#### Dependencies

- compile 'org.liquibase:liquibase-core'
- compile 'com.h2database:h2:1.4.197'
- compile "org.springframework.boot:spring-boot-starter-data-jpa"

#### Liquibase files

Within your root project’s path ‘src/main/resources’ folder, create a directory called changelog. Then within changelog, create another directory called changes. Inside the changelog directory, create the following liquibase files.

**Note**: A sub-category such as columns under createTable is indented two spaces. If a sub-category is defined with a hyphen ( - ), then that category’s children are indented four spaces.

#### 001-create-users-table.yaml
```
databaseChangeLog:
- changeSet:
    id: someID001
    author: someAuthor
    changes:
    - createTable:
        columns:
        - column:
            autoIncrement: true
            constraints:
              primaryKey: true
            name: user_id
            type: BIGINT
        - column:
            constraints:
              nullable: false
            name: email
            type: VARCHAR(255)
        tableName: user
```

#### 002-create-roles-table.yaml
```
databaseChangeLog:
- changeSet:
    id: someID002
    author: someAuthor
    changes:
    - createTable:
        columns:
        - column:
            autoIncrement: true
            constraints:
              primaryKey: true
            name: role_id
            type: BIGINT
        - column:
            constraints:
              nullable: false
            name: role_name
            type: VARCHAR(255)
        tableName: role
```

#### 003-create-user-roles-table.yaml
```
databaseChangeLog:
- changeSet:
    id: bnguyen003
    author: bnguyen
    changes:
    - createTable:
        columns:
        - column:
            constraints:
                nullable: false
            name: user_id
            type: BIGINT
        - column:
            constraints:
                nullable: false
            name: role_id
            type: BIGINT
        tableName: user_roles
    - addForeignKeyConstraint:
        baseColumnNames: user_id
        baseTableName: user
        constraintName: fk_user
        deferrable: false
        initiallyDeferred: false
        onDelete: RESTRICT
        onUpdate: RESTRICT
        referencedColumnNames: user_id
        referencedTableName: user
    - addForeignKeyConstraint:
        baseColumnNames: role_id
        baseTableName: role
        constraintName: fk_role
        deferrable: false
        initiallyDeferred: false
        onDelete: RESTRICT
        onUpdate: RESTRICT
        referencedColumnNames: role_id
        referencedTableName: role
```

Finally, add the master changelog file to include all of these migrations. Create the file ‘db.changelog-master.yaml’ within ‘/src/main/resources/changelog’. Add the following to the file:

```
databaseChangeLog:
    - includeAll:
        path: db/changelog/changes/
```

#### Domain Entity Classes

##### Role.groovy
```
package org.cedar.onestop.api.metadata.authorization.domain

import javax.persistence.CascadeType
import javax.persistence.Column
import javax.persistence.Entity
import javax.persistence.FetchType
import javax.persistence.GeneratedValue
import javax.persistence.GenerationType
import javax.persistence.Id
import javax.persistence.ManyToMany
import javax.persistence.Table
import javax.validation.constraints.NotEmpty

@Entity
@Table(name='role')
class Role {
   @Id
   @GeneratedValue(strategy = GenerationType.IDENTITY)
   @Column(name='role_id')
   Long id

   @NotEmpty
   @Column(name='role_name')
   String roleName

   @ManyToMany(fetch=FetchType.LAZY, mappedBy = 'roles')
   List<User> users = []
}
```

##### User.groovy
```
package org.cedar.onestop.api.metadata.authorization.domain

import javax.persistence.CascadeType
import javax.persistence.Column
import javax.persistence.FetchType
import javax.persistence.GeneratedValue
import javax.persistence.GenerationType
import javax.persistence.Id
import javax.persistence.JoinColumn
import javax.persistence.JoinTable
import javax.persistence.ManyToMany
import javax.persistence.Table
import javax.persistence.Entity
import javax.validation.constraints.Email
import javax.validation.constraints.NotEmpty

@Entity
@Table(name='user')
class User {
   @Id
   @GeneratedValue(strategy = GenerationType.IDENTITY)
   @Column(name='user_id')
   Long userId

   @NotEmpty
   @Email
   @Column(name='email')
   String email

   @ManyToMany(fetch=FetchType.LAZY, cascade=[ CascadeType.PERSIST, CascadeType.MERGE])
   @JoinTable(
           name='user_roles',
           joinColumns=[@JoinColumn(name='user_id')],
           inverseJoinColumns=[@JoinColumn(name='role_id')]
   )
   List<Role> roles = []
}
```

##### UserDetailsImpl.groovy

This class is used to create a UserDetail object for authorizing in Spring Security Filters.

```
package org.cedar.onestop.api.metadata.authorization.domain

import org.springframework.security.core.GrantedAuthority
import org.springframework.security.core.userdetails.UserDetails

class UserDetailsImpl implements UserDetails{
   String username
   String password
   boolean accountNonExpired
   boolean accountNonLocked
   boolean credentialsNonExpired
   boolean enabled
   List<GrantedAuthority> authorities

   UserDetailsImpl(User user, List<GrantedAuthority> auths) {
       this.username = user.email
       this.password = ''
       this.authorities = auths
       this.accountNonExpired = true
       this.accountNonLocked = true
       this.credentialsNonExpired = true
       this.enabled = true
   }
}
```

#### Repository Classes

##### RoleRepository.groovy
```
package org.cedar.onestop.api.metadata.authorization.repository

import org.cedar.onestop.api.metadata.authorization.domain.Role
import org.springframework.data.repository.CrudRepository
import org.springframework.data.repository.Repository

interface RoleRepository extends CrudRepository<Role, Long> {
   Role findByRoleName(String name)
}
```

##### UserRepository.groovy
```
package org.cedar.onestop.api.metadata.authorization.repository

import org.cedar.onestop.api.metadata.authorization.domain.User
import org.springframework.data.repository.CrudRepository
import org.springframework.data.repository.Repository

import java.lang.invoke.MethodHandleImpl

interface UserRepository extends CrudRepository<User, Long>{
   User findByEmail(String email)
}
```

#### Service Classes

##### RoleService.groovy
```
package org.cedar.onestop.api.metadata.authorization.service

import org.cedar.onestop.api.metadata.authorization.domain.Role
import org.cedar.onestop.api.metadata.authorization.repository.RoleRepository
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.stereotype.Service

@Service
class RoleService {
   @Autowired
   private final RoleRepository roleRepository

   Role findByRole(String role) {
       roleRepository.findByRoleName(role)
   }

   Role saveRole(String name) {
       Role role = new Role(roleName: name)
       roleRepository.save(role)
   }
}
```

##### UserDetailsServiceImpl.groovy
```
package org.cedar.onestop.api.metadata.authorization.service

import org.cedar.onestop.api.metadata.authorization.domain.Role
import org.cedar.onestop.api.metadata.authorization.domain.User
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.dao.DataAccessException
import org.springframework.security.core.userdetails.UserDetails
import org.springframework.security.core.userdetails.UserDetailsService
import org.springframework.security.core.userdetails.UsernameNotFoundException
import org.springframework.stereotype.Service

import javax.transaction.Transactional

@Service
class UserDetailsServiceImpl implements UserDetailsService {
   @Autowired
   private final UserService userService

   @Autowired
   private final RoleService roleService

   @Transactional
   UserDetails loadUserByUsername(String email)
       throws UsernameNotFoundException, DataAccessException {

       User user = userService.findByEmail(email)
       if (user == null) {
           user = createUserWithUserRole(email)
       }

       return userService.buildUserFromUserEntity(user)
   }

   private User createUserWithUserRole(String email) {
       User user = userService.createUser(email)
       Role userRole = roleService.findByRole('USER')
       user.roles.add(userRole)

       return userService.saveUser(user)
   }
}
```

##### UserService.groovy
```
package org.cedar.onestop.api.metadata.authorization.service

import org.cedar.onestop.api.metadata.authorization.domain.User
import org.cedar.onestop.api.metadata.authorization.domain.UserDetailsImpl
import org.cedar.onestop.api.metadata.authorization.repository.UserRepository
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.security.core.GrantedAuthority
import org.springframework.security.core.authority.SimpleGrantedAuthority
import org.springframework.security.core.userdetails.UserDetails
import org.springframework.stereotype.Service

@Service
class UserService {
   @Autowired
   private final UserRepository userRepository

   User saveUser(User user) {
       return userRepository.save(user)
   }

   User createUser(String email) {
       User user = new User(email: sanitize(email))
       userRepository.save(user)
   }

   User findByEmail(String email) {
       return userRepository.findByEmail(sanitize(email))
   }

   UserDetails buildUserFromUserEntity(User user) {
       List<GrantedAuthority> authorities = []

       user.roles.each { role ->
           authorities.add(new SimpleGrantedAuthority(role.roleName))
       }
       UserDetails userDetails = new UserDetailsImpl(user, authorities)

       return userDetails
   }

   private String sanitize(String email) {
       return email.trim().toLowerCase()
   }
}
```

#### Example for database seeding

You can pre-seed the database with roles for users and roles via a configuration file. It is also possible to do this using SQL files with liquibase.

```
package org.cedar.onestop.api.metadata.authorization

import org.cedar.onestop.api.metadata.authorization.domain.Role
import org.cedar.onestop.api.metadata.authorization.domain.User
import org.cedar.onestop.api.metadata.authorization.service.RoleService
import org.cedar.onestop.api.metadata.authorization.service.UserService
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.beans.factory.annotation.Value
import org.springframework.boot.ApplicationArguments
import org.springframework.boot.ApplicationRunner
import org.springframework.context.annotation.PropertySource
import org.springframework.stereotype.Component

import javax.transaction.Transactional

@Component
@PropertySource("roles.yml")
@Transactional
class DatabaseLoader implements ApplicationRunner {
   @Autowired
   private final RoleService roleService

   @Autowired
   private final UserService userService

   @Value('${roles.names:}')
   private String roleNames

   @Value('${user.roles:}')
   private String userRoles

   @Override
   void run(ApplicationArguments args) throws Exception {
       seedRoles()
       seedUsersWithRoles()
   }

   private void seedRoles() {
       List<String> roleList = upcasedRoleNames()
       roleList.each { roleName -> roleService.saveRole(roleName) }
   }

   private void seedUsersWithRoles() {
       Map usersWithRoles = mappedUserRoles()
       usersWithRoles.keySet().each { email ->
           User user = userService.createUser(email)
           String roleName = usersWithRoles[email]
           Role role = roleService.findByRole(roleName)
           Role userRole = roleService.findByRole('USER')
           user.roles.addAll([role, userRole])
           userService.saveUser(user)
       }
   }

   private List<String> upcasedRoleNames(String roles=roleNames) {
       return roles.split(';').collect { roleName -> roleName.toUpperCase() }
   }

   private Map<String,String> mappedUserRoles() {
       Map mapUserRoles = [:]

       def userRoleList = userRoles.split(';')
       userRoleList.each { String userRole ->
           String email = userRole.split(':').first().toLowerCase()
           String roleName = userRole.split(':').last().toUpperCase()

           mapUserRoles[email] = roleName
       }

       return mapUserRoles
   }
}
```

Create a roles.yml file within `/src/main/resources`. By default, this example code gives all every user the ‘USER’ role.

```
roles.names: ADMIN;USER
user.roles: elliott.richerson@noaa.gov:ADMIN;bao.nguyen@noaa.gov:ADMIN
```

[↑ return to table of contents](#toc)

<a id="opensaml3-dependencies"></a>
### OpenSAML 3 and other dependencies

```
repositories {
 mavenCentral()
 // opensaml repo
 maven { url "https://build.shibboleth.net/nexus/content/repositories/releases" }
}
```

For reference these features were originally written against these versions (July 20, 2018):

- openSAMLVersion = '3.3.1' 
- javaxServletAPIVersion = '4.0.1'

```
// opensaml
compile("org.opensaml:opensaml-core:${project.openSAMLVersion}")
compile("org.opensaml:opensaml-saml-api:${project.openSAMLVersion}")
compile("org.opensaml:opensaml-saml-impl:${project.openSAMLVersion}")
compile("org.opensaml:opensaml-messaging-api:${project.openSAMLVersion}")
compile("org.opensaml:opensaml-messaging-impl:${project.openSAMLVersion}")
compile("org.opensaml:opensaml-soap-api:${project.openSAMLVersion}")
compile("org.opensaml:opensaml-soap-impl:${project.openSAMLVersion}")

// javax servlet
compile("javax.servlet:javax.servlet-api:${project.javaxServletAPIVersion}")

// don’t forget spring security itself!
compile "org.springframework.boot:spring-boot-starter-security"
```

[↑ return to table of contents](#toc)

<a id="spring-security-config"></a>
### Spring Security configuration class

It is important to note that the Spring Security configuration and Spring filter bean you use to wrap the `SAMLFilter` functionality can vary greatly depending on different application needs, but the following code snippets are to give guidance in terms of leveraging built-in Spring security features while breaking into custom logic as needed by a custom filter.

#### SpringSecurityConfig.groovy (auth enabled)
```
package org.cedar.onestop.api.metadata.authorization.configs

import org.cedar.onestop.api.metadata.authorization.service.UserDetailsServiceImpl
import org.cedar.onestop.api.metadata.springsecurity.CustomSecurityFilter
import org.cedar.onestop.api.metadata.springsecurity.IdentityProviderConfig
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty
import org.springframework.boot.autoconfigure.web.ServerProperties
import org.springframework.context.annotation.Bean
import org.springframework.context.annotation.Configuration
import org.springframework.security.authentication.AuthenticationManager
import org.springframework.security.config.annotation.web.builders.HttpSecurity
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter

@ConditionalOnProperty("features.secure.authorization")
@Configuration
@EnableWebSecurity
class SpringSecurityConfig extends WebSecurityConfigurerAdapter {

    @Autowired
    private ServerProperties serverProperties

    @Autowired
    private IdentityProviderConfig idpConfig

    @Autowired
    private UserDetailsServiceImpl userDetailsServiceImpl

    // this is needed to pass the authentication manager into our custom security filter
    @Bean
    @Override
    AuthenticationManager authenticationManagerBean() throws Exception {
        return super.authenticationManagerBean()
    }

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.csrf().disable()
            .authorizeRequests()
            .antMatchers("/upload.html").hasAuthority('ADMIN')
            .antMatchers("/admin/**").hasAuthority('ADMIN')
            .antMatchers("/metadata/**").hasAuthority('ADMIN')
            .antMatchers("/test/permitAll").permitAll()
            .antMatchers("/test/userOnly").hasAuthority('USER')
            .anyRequest().authenticated()
            .and()
            .addFilterBefore(
                new CustomSecurityFilter(authenticationManagerBean(), userDetailsServiceImpl, serverProperties, idpConfig),
                UsernamePasswordAuthenticationFilter.class
            )
    }
}
```

#### SpringSecurityDisabled.groovy (auth disabled)
```
package org.cedar.onestop.api.metadata.authorization.configs

import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty
import org.springframework.context.annotation.Configuration
import org.springframework.security.config.annotation.web.builders.HttpSecurity
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter

@ConditionalOnProperty("features.basicAuth.disabled")
@Configuration
@EnableWebSecurity
class SpringSecurityDisabled extends WebSecurityConfigurerAdapter {

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.httpBasic().disable().csrf().disable()
            .authorizeRequests()
            .antMatchers("/**").permitAll()
            .anyRequest().authenticated()
    }
}

```

[↑ return to table of contents](#toc)

<a id="spring-security-custom-filter"></a>
### Spring Security custom filter

The OpenSAML library utility we are using from Shibboleth helps us to consistently construct and sign `<AuthnRequest>`s, by passing along key store information our Spring application already knows about. The heavy load of this logic is left to the Java Filter `SAMLFilter` we wrote, but you still need to create a Spring-specific wrapper around this filter. Spring Security is looking for a class which extends GenericFilterBean. In this case, we leverage AbstractAuthenticationProcessingFilter.

```
package org.cedar.onestop.api.metadata.springsecurity

import org.cedar.onestop.api.metadata.authorization.service.UserDetailsServiceImpl
import org.cedar.onestop.api.metadata.security.CredentialUtil
import org.cedar.onestop.api.metadata.security.IdentityProvider
import org.cedar.onestop.api.metadata.security.SAMLConsume
import org.cedar.onestop.api.metadata.security.SAMLFilter
import org.cedar.onestop.api.metadata.security.SAMLUtil
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty
import org.springframework.boot.autoconfigure.web.ServerProperties
import org.springframework.security.authentication.AbstractAuthenticationToken
import org.springframework.security.authentication.AuthenticationManager
import org.springframework.security.core.Authentication
import org.springframework.security.core.AuthenticationException
import org.springframework.security.core.context.SecurityContextHolder
import org.springframework.security.core.userdetails.UserDetails
import org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter
import org.springframework.security.web.authentication.preauth.PreAuthenticatedAuthenticationToken

import javax.servlet.FilterChain
import javax.servlet.ServletException
import javax.servlet.ServletRequest
import javax.servlet.ServletResponse
import javax.servlet.http.HttpServletRequest
import javax.servlet.http.HttpServletResponse
import java.nio.file.AccessDeniedException
import java.security.Principal

@ConditionalOnProperty("features.secure.authorization")
class CustomSecurityFilter extends AbstractAuthenticationProcessingFilter {

    private final List<String> securedEndpointsRegex = [/\/metadata.*$/, /\/admin\/.+$/, /\/upload.html$/, /^.+\/userOnly$/]

    // SAMLFilter to be wrapped by this Spring aware filter bean
    private SAMLFilter samlFilter

    UserDetailsServiceImpl userDetailsServiceImpl

    CustomSecurityFilter(AuthenticationManager authenticationManager, UserDetailsServiceImpl userDetailsServiceImpl, ServerProperties serverProperties, IdentityProviderConfig idpConfig) {
        super("/")
        this.setAuthenticationManager(authenticationManager)
        this.userDetailsServiceImpl = userDetailsServiceImpl
        this.samlFilter = new SAMLFilter(
                // provide an identity provider for which this filter will authenticate against
                new IdentityProvider(
                        name: idpConfig.name,
                        loginEndpoint: idpConfig.loginEndpoint,
                        loginBinding: idpConfig.loginBinding,
                        logoutEndpoint: idpConfig.logoutEndpoint,
                        logoutBinding: idpConfig.logoutBinding,
                        issuerSP: idpConfig.issuerSP,
                        issuerIDP: idpConfig.issuerIDP,
                        authnContextRefs: idpConfig.authnContextRefs,
                        authnContextComparisonType: idpConfig.authnContextComparisonType,
                        assertionConsumerServiceURL: idpConfig.assertionConsumerServiceURL,
                        assertionConsumerServiceLogoutURL: idpConfig.assertionConsumerServiceLogoutURL,
                        nameIDPolicyFormat: idpConfig.nameIDPolicyFormat,
                        forceAuthn: idpConfig.forceAuthn,
                        isPassive: idpConfig.isPassive,
                        signatureAlgorithm: idpConfig.signatureAlgorithm,
                        signatureCanonicalizationAlgorithm: idpConfig.signatureCanonicalizationAlgorithm,
                        digestAlgorithm: idpConfig.digestAlgorithm,
                        emailAssertionName: idpConfig.emailAssertionName,
                        emailAssertionNameFormat: idpConfig.emailAssertionNameFormat,
                        uuidAssertionName: idpConfig.uuidAssertionName,
                        uuidAssertionNameFormat: idpConfig.uuidAssertionNameFormat
                )
        )

        // set keystore values to be used in custom SAML filter via the SecurityProperties known by Spring config
        CredentialUtil.setKeyStorePath(serverProperties.ssl.keyStore)
        CredentialUtil.setKeyStorePassword(serverProperties.ssl.keyStorePassword)
        CredentialUtil.setAlias(serverProperties.ssl.keyAlias)
        CredentialUtil.setKeyPassword(serverProperties.ssl.keyPassword)

        logger.debug(CredentialUtil.info())

        // initialize custom SAML filter
        samlFilter.init()
    }

    @Override
    void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) throws IOException, ServletException {

        HttpServletRequest request = (HttpServletRequest) req
        HttpServletResponse response = (HttpServletResponse) res

        // determine which request path we are filtering
        String path = request.getServletPath()
        String fullPath = request.getRequestURL()

        logger.debug("Custom Spring Security Filter:\n\t")
        logger.debug("path = ${path}")
        logger.debug("fullPath = ${fullPath}")
        logger.debug(samlFilter.identityProvider.info())

        boolean secureEndpoint = false
        securedEndpointsRegex.each { regex ->
            if (path.matches(regex)) {
                secureEndpoint = true
            }
        }

        // if we hit "consumeLogin" we've already returned from the identity provider and need to create our authentication context
        if(fullPath == samlFilter.identityProvider.assertionConsumerServiceURL) {
            Authentication authentication
            try {
                authentication = attemptAuthentication(request, response)
                if(authentication == null) {
                    response.setStatus(HttpServletResponse.SC_UNAUTHORIZED)
                    return
                }
            }
            catch(AuthenticationException failed) {
                logger.debug("${failed.message}")
                response.setStatus(HttpServletResponse.SC_UNAUTHORIZED)
                return
            }

            try {
                SecurityContextHolder.getContext().setAuthentication(authentication)

                // set authenticated session to be checked to avoid redundant authentication attempts
                SAMLUtil.setAuthenticatedSession(request)

                // redirect to goto url
                SAMLUtil.redirectToGotoURL(request, response)
            }
            catch(Exception e) {
                logger.error(e.getMessage(), e)
                if(e.getCause() instanceof AccessDeniedException) {
                    response.setStatus(HttpServletResponse.SC_UNAUTHORIZED)
                    return
                }
            }
        }
        else if(fullPath == samlFilter.identityProvider.assertionConsumerServiceLogoutURL) {
            // TODO: handle logout by unsetting session?
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED)
        }
        else if(secureEndpoint) {
            // delegate filter to our custom SAML filter
            samlFilter.doFilter(req, res, chain)
        }
        else {
            // return to other spring security filters
            chain.doFilter(req, res)
        }
    }

    @Override
    Authentication attemptAuthentication(HttpServletRequest request, HttpServletResponse response) throws AuthenticationException, IOException, ServletException {
        // consumeLogin should have a SAMLResponse param in the request
        String samlResponseEncoded = request.getParameter("SAMLResponse")

        Authentication userAuthenticationToken = authUserBySAMLResponse(samlResponseEncoded, request)

        return userAuthenticationToken
    }

    private AbstractAuthenticationToken authUserBySAMLResponse(String samlResponseEncoded, HttpServletRequest request) {
        AbstractAuthenticationToken authenticationToken = null
        try {
            long clockSkew = 3000       // milliseconds before a lower time bound, or after an upper time bound, to consider still acceptable
            long messageLifetime = 2000 // milliseconds for which a message is valid after it is issued
            Map<String,String> assertions = SAMLConsume.getAssertions(samlResponseEncoded, request, clockSkew, messageLifetime)

            if(assertions.email != null) {
                Principal securityUser = new Principal() {
                    @Override
                    String getName() {
                        return assertions.email
                    }
                }
                UserDetails userDetails = this.userDetailsServiceImpl.loadUserByUsername(securityUser.getName())
                return new PreAuthenticatedAuthenticationToken(securityUser,"", userDetails.getAuthorities())
            }
        }
        catch(Exception e) {
            logger.error("Error during authUserBySAMLResponse", e)
        }
        return authenticationToken
    }
}
```

[↑ return to table of contents](#toc)

<a id="saml-filter-util"></a>
### SAML filter utility

The `SAMLFilter` is the core component of the SAML utility classes used for authenticating against login.gov and ICAM.

`SAMLFilter` is a pure `javax.servlet.Filter` class. This class and related utilities should not rely on any Spring libraries. This was by-design to minimize the amount of code required to integrate this solution into other apps.

In the case of Spring Boot, you can reference the previous section in this document to see how `SAMLFilter`, `CredentialUtil`, and `SAMLUtil` (for example), interplay with the flow of Spring Security Filters. This was used as a reference point to determine how these components would play into other kinds of apps and demonstrates a simple use-case.

Another important class built into these utilities is the `IdentityProvider` class. This one stores all the necessary information in order to make proper requests to ICAM or login.gov. This assumes those identity providers have already imported relevant and corresponding “SP Metadata” to be aware of your app’s endpoints and public certificate, for example.

During development, we created easy-to-use enumerations in an `IdentyProviderEnumeration` class. This allowed us to configure everything specific to a different identity provider and environment in one place and quickly switch (in one line) which identity provider our application pointed to at runtime. Having all these values for constructing a SAML request in one place also helped greatly when debugging the initial configuration to successfully communicate with these providers.

In an actual deployment, the YML configuration is used to construct an `IdentityProvider` to be used in the filter.

[↑ return to table of contents](#toc)

<a id="idp-from-yml"></a>
### Populating IdentityProvider from YML

```
package org.cedar.onestop.api.metadata.springsecurity

import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty
import org.springframework.boot.context.properties.ConfigurationProperties
import org.springframework.context.annotation.Configuration

@ConditionalOnProperty("features.secure.authorization")
@Configuration
@ConfigurationProperties(prefix = "identityprovider")
class IdentityProviderConfig {
    String name
    String loginEndpoint
    String loginBinding
    String logoutEndpoint
    String logoutBinding
    String issuerSP
    String issuerIDP
    List<String> authnContextRefs = new ArrayList<>()
    String authnContextComparisonType
    String assertionConsumerServiceURL
    String assertionConsumerServiceLogoutURL
    String nameIDPolicyFormat
    Boolean forceAuthn
    Boolean isPassive
    String signatureAlgorithm
    String signatureCanonicalizationAlgorithm
    String digestAlgorithm
    String emailAssertionName
    String emailAssertionNameFormat
    String uuidAssertionName
    String uuidAssertionNameFormat
}
```

[↑ return to table of contents](#toc)