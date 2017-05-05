## System Information

### Deployment Overview, Dependencies

The OneStop system is comprised of:

- Back end services built on Spring Boot and written in Groovy
- An HTML/CSS/JavaScript client built on Redux and React.

Deploying it requires:

- Back end:
    - Java 8
    - Network connectivity to a node in an ElasticSearch cluster
- Front end:
    - Web server to serve static content
    - A web server proxy on the client's host from the path `/onestop/api` to the API app, `[api host machine]:8097/onestop/api` by default.

As an example, here is how you could install the entire system on a single Fedora/RedHat/CentOS machine:

1. Install Java 8 (Oracle Java works as well)

    ```
    yum install java-1.8.0-openjdk.x86_64
    ```

1. Install and start ElasticSearch

    ```shell
    yum install elasticsearch
    systemctl start elasticsearch
    ```

1. Download and start the latest API application snapshot:

    ```shell
    curl https://oss.jfrog.org/oss-snapshot-local/cires/ncei/onestop/onestop-api/0.1.0-SNAPSHOT/onestop-api-0.1.0-SNAPSHOT.jar > /usr/local/bin/onestop-api.jar
    chmod +x /usr/local/bin/onestop-api.jar
    ln -s /usr/local/bin/onestop-api.jar /etc/init.d/onestop-api
    systemctl start onestop-api
    ```

1. Host the latest client application snapshot with your favorite web server:

    ```shell
    curl https://oss.jfrog.org/oss-snapshot-local/cires/ncei/onestop/onestop-client/0.1.0-SNAPSHOT/onestop-client-0.1.0-SNAPSHOT.tar | tar -x -C /usr/share/nginx/html
    systemctl restart nginx
    ```

1. Add a proxy for the API application to your web server, e.g. in nginx add something like:
    ```shell
    location /onestop/api/search {
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_pass http://127.0.0.1:8097/onestop/api/search;
    }
    ```
    
You should now be able to hit your web server, see the UI, and execute search queries (probably with no results yet).
For more detailed information about each component, see the sections below.

### Building from Source

You can build the software from source by running `./gradlew build` from the root directory of the code.

This will use Gradle to download the necessary dependencies, run the tests, and compile the software.
The API and client artifacts will be located at `api/build/libs/onestop-api-[version].war` and `client/build/libs/onestop-client-[version].tar`, respectively.