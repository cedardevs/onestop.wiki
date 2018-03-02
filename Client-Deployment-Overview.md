### Client

##### Installation
The client is a a pure HTML/JavaScript/CSS application packaged as a tarball. To host it simply expand the tar into the root of your web server.

Note that the app requires NodeJS to be built from source (as it is concatenated, minified, compressed, etc.)
but it has no dependency on node at runtime.

##### Dependencies
The client assumes that it can make requests to `/onestop/api/info`, `/onestop/api/collection/search` and `/onestop/api/granule/search` in order to execute searches.
Hence, a reverse proxy must be put into place from that path to the api application.
For example, if you are hosting the client using `httpd` and the api application is running
on the same host, you could add the following to your `httpd.conf`:

```
ProxyPass        /onestop/api/search http://localhost:8097/onestop/api/collection/search
ProxyPassReverse /onestop/api/search http://localhost:8097/onestop/api/collection/search
```

Note that the API application has other endpoints, e.g. for uploading metadata and triggering indexing,
But that these endpoint are potentially destructive and should likely not be exposed to the public.
The only endpoint that the client uses (so far) is the search endpoint.

##### Configuration
The client has no configuration of its own.
