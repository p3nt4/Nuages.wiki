# Handlers
Handlers are custom code acting as a proxy between Implants and the Nuages API, to implement custom communication protocols (DNS tunneling, domain fronting, IRC etc...).

Handlers can be implemented:
 - As external programs as seen in this directory
 - As modules, managed by the Nuages Server (https://github.com/p3nt4/Nuages/tree/master/Server/handlers/)
 - Or as external programs wrapped into modules

## Using handlers
![](https://user-images.githubusercontent.com/19682240/80044200-c5377a00-84d1-11ea-9362-8a2dc59dac57.png)