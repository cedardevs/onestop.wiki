# The Configuration Process
Configuring OneStop to run for development, testing, and production purposes is predominantly done via a configuration file. **A template, with the defaults used by the application, can be found in the repository [here](https://github.com/cires-ncei/onestop/blob/master/api/defaults.yml).**

Since OneStop is a Spring Boot application, it can easily take advantage of this externalized configuration. Spring will look for properties files, YAML files, environment variables, and command-line arguments in the order specified [here](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html). The compiled OneStop application includes an [application.yml](https://github.com/cires-ncei/onestop/blob/master/api/src/main/resources/application.yml) file that contains the default values noted in the aforementioned defaults.yml file. However, if Spring encounters additional configuration parameters in its step-through of specified locations, any or all of these parameters can be overwritten. Likewise, previously unspecified values may be added.

# Running Locally
For development purposes, the included application.yml file should suffice. If you wish to modify or add any configuration parameters though, an application.yml file placed at the onestop/api level will be ignored by git, safely allowing you to keep your customizations contained to your workspace. For developers, this is the ideal place to configure the UI banner and featured datasets, logging levels, and -- if you're feeling adventurous -- tinker with the Elasticsearch search configuration.

# Running on a Server
Wherever you choose to put your configuration values, it is important that some of the default values be replaced and otherwise optional parameters be provided before deploying OneStop to a production environment. Let's go through the categories:

### Server Values
Use to modify the port and context path that the app uses when executed directly. Defaults result in http://localhost:8097/onestop/api

### Elasticsearch Values
Depending on how you have Elasticsearch setup, some or all of the available configuration values here may be of interest to you:
- **Cluster name** (elasticsearch.cluster.name): The default name of any Elasticsearch cluster is simply 'elasticsearch'. If you've renamed your cluster, though, it needs to be declared here.
- **Host and port** (elasticsearch.host; elasticsearch.port): Comma-separated list (no spaces) of hosts to connect to the Elasticsearch cluster, and port (i.e., if you have configured it to be something other than 9300)
- **Transport client sniffing** (elasticsearch.client.transport.sniff): It is possible to specify one or more hosts and allow the application to "sniff out" the data nodes in the cluster to communicate with. By default, this is enabled. However, if you only want the application to connect to the identified node(s), you may disable this functionality.
- **Read-only and read-write credentials** (elasticsearch.[ro|rw].[user|pass]): Providing credentials will inform the OneStop application to connect to the cluster with Shield enabled, using the given credentials. Read-write access is required for admin, ETL, and metadata loading functionality. 
- **SSL enabling** (elasticsearch.ssl.enabled; elasticsearch.ssl.keystore.[path|password]): The SSL parameters establish an encrypted connection between the application and cluster. These features also assume that Shield is setup on the cluster.
- **Index prefix** (elasticsearch.index.prefix): If, for example, your Shield credentials only provide access to a set of prefixed indices in your cluster, include said prefix here. 

### Logging Values
Logging output is quite customizable and all possible configuration settings allowed by Spring boot (see [reference](http://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-logging.html)) can be used.

### UI Value
Some features of the associated UI are customizable via the API. A banner can be placed at the top of all pages, with a personalized message and color scheme (CSS colors). The defaults are white text against a red background. 

Additionally, featured data sets are customizable. Here's an example:
>     - title: GHRSST
>       searchTerm: ghrsst
>       imageUrl: "https://image.url.png"
>     - title: Digital Elevation Models
>       searchTerm: '"digital elevation"'
>       imageUrl: "https://image.url.jpg"
>     - title: NWLON and PORTS
>       searchTerm: +nwlon +ports
>       imageUrl: "https://image.url.png"
