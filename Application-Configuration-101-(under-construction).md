# The Configuration Process
Configuring OneStop to run for development, testing, and production purposes is predominantly done via a configuration file. A template, with the defaults used by the application, can be found in the repository [here](https://github.com/cires-ncei/onestop/blob/master/api/defaults.yml).

Since OneStop is a Spring Boot application, it can easily take advantage of this externalized configuration. Spring will look for properties files, YAML files, environment variables, and command-line arguments in the order specified [here](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html). The compiled OneStop application includes an [application.yml](https://github.com/cires-ncei/onestop/blob/master/api/src/main/resources/application.yml) file that contains the default values noted in the aforementioned defaults.yml file. However, if Spring encounters additional configuration parameters in its step-through of specified locations, any or all of these parameters can be overwritten. Likewise, previously unspecified values may be added.

# Running Locally
For development purposes, the included application.yml file should suffice. If you wish to modify or add any configuration parameters though, an application.yml file placed at the onestop/api level will be ignored by git, safely allowing you to keep your customizations contained to your workspace. For developers, this is the ideal place to configure the UI banner and featured datasets, logging levels, and -- if you're feeling adventurous -- tinker with the Elasticsearch search configuration.

# Running on a Server
Wherever you choose to put your configuration values, it is important that some of the default values be replaced and otherwise optional parameters be provided before deploying OneStop to a production environment. Let's go through the categories:

### Server Values
Use to modify the port and context path that the app uses when executed directly. Defaults result in http://localhost:8097/onestop/api

### Elasticsearch Values
Depending on how you have Elasticsearch setup, some or all of the available configuration values here may be of interest to you. 

### Logging Values


### UI Values

