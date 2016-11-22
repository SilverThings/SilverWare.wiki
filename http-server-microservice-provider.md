# Http server microservice provider
This provider allows deploying a servlet into a servlet container and exposing microservices via REST. In addition, REST endpoints can be secured via SSL. The underlying web server is represented by [Undertow](http://undertow.io/), a flexible, performant and fully embeddable web server based on NIO.

## Exposing microservices via REST
A microservices in SilverWare can be exposed via REST using **JAX-RS 2.0** annotations. SilverWare scans all microservices annotated by JAX-RS annotations and adds each one as a web resource to [http://resteasy.jboss.org/](RESTEasy) deployment in Undertow. When a microservice web resource instance is created, SilverWare looks the microservice up in all providers and then returns the correct microservice instance based on the microservice metadata. This allows injecting microservice web resources into other microservices via CDI.

Http server microservice provider contains the following set of configuration properties:
* **silverware.http.rest.context.path** - the context path where microservice web resources are exposed, default value=**silverware**
* **silverware.http.rest.servlet.mapping.prefix** - configure the resteasy.servlet.mapping.prefix property in RESTEasy, default value=**rest**
