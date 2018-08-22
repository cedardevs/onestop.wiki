# SAML Authentication

- [Java Cryptographic Extension (JCE)](#Java)
- Identity providers and their documentation
  * ICAM
  * login.gov
- Certificates for trusting ICAM login
  * Mac instructions
  * ICAM development servers
  * ICAM production servers
  * Existing development keystores
  * Generating Java keystore for future deployments
  * Change alias of keystore key, if needed (defaults to "1")
  * Change password of private key, if needed
  * How to verify keystore information
- Spring Security integration
  * application.yml
  * Authorization and data source setup
  * OpenSAML 3 and other dependencies
  * Spring Security configuration class
  * Spring Security custom filter
  * SAML filter utility
  * Example IdentityProvider values



## Java Cryptographic Extension (JCE) <a id="jce"></a>
