# Cereebro

## Key concepts

Cereebro is made of two parts :

 * Cereebro Snitch : an "agent" installed on every application, that _snitches_ on the component and its relationship
 * Cereebro Server : reads the information provided by all the snitches in the system, and aggregates them to reconstitute the whole component graph

### Core classes

 * `Component` : The base unit of a system : application, database, cache, file... for the moment only the minimal component attributes are managed (name + type)
 * `ComponentRelationships` : a `Component` and its relationships with others (`Dependency` or `Consumer` components)

On the client side (Snitch) :

 * `RelationshipDetector` : analyses the internals of an application to detect relationships with other components
 * `Snitch` : reveals information on a `Component` and its relationships by using `RelationshipDetector`s
 * `SystemFragment` : a portion of a given system, revealed from a `Snitch`'s point of view

On the server side :

 * `SnitchRegistry` : holds a registry of `Snitch` intances
 * `System` : The big picture, consisting of all `Component`s and their relationships
 * `SystemResolver` : browses a `SnitchRegistry` to build the dependency graph of a `System`

## How to use 

Even though the cereebro server does not need your applications to be Spring based, 
the most effective and interesting way to use Cereebro is by coupling it with Spring Cloud and Netflix OSS.

 * [Cereebro, Netflix OSS and the Eureka server](Using-Cereebro-with-Spring-Cloud-Netflix-and-Eureka)

## Customizing the Cereebro snitch

### Application properties

`CereebroProperties` :

    # The host application component name
    # Defaults to the value of ${spring.application.name) (preferred), 
    # or a random string if none is set
    cereebro.application.component.name=
    # The host application component type
    cereebro.application.component.type=application/http
    
    # Dependency components, will be added to the ones detected programmatically
    cereebro.application.dependencies[0].component.name
    cereebro.application.dependencies[0].component.type

    # Consumer components
    cereebro.application.consumers[0].component.name
    cereebro.application.consumers[0].component.type

Note that when using yaml, consumers and dependencies should be defined as arrays :

    cereebro:
      application:
        
        dependencies:
          - 
            component:
              name: xxx
              type: yyy
        
        consumers:
          - 
            component:
              name: aaa
              type: bbb

Snitch actuator Endpoint properties :

    # Relative path of the actuator endpoint
    endpoints.cereebro.path=/cereebro/snitch
    
    # Enable the actuator endpoint
    endpoints.cereebro.enabled=true
    
    # Whether the actuator endpoint is considered sensitive
    # (See Spring Boot docs for more information)
    endpoints.cereebro.sensitive=true

### Automatically detecting relationships

All you have to do is to implement the `RelationshipDetector` interface, and declare it as a Spring bean.  
The Cereebro Snitch endpoint aggregates the results of all relationship detector instances in the Spring context.

We welcome contributions to the `cereebro-snitch-spring-boot-autoconfigure` and `cereebro-spring-cloud-autoconfigure` modules 
for technologies or frameworks supported by Spring Boot / Cloud !

## Customizing the Cereebro server

### Application properties

`CereebroServerProperties` :

    # Display name of your system
    cereebro.server.system.name=cereebro
    
    # Relative path of the system resource (JSON/HTML)
    cereebro.server.system.path=/cereebro/system
    
    # Fixed list of Spring springframework.io.Resource that produce SystemFragment JSON
    # Use comma separated strings for properties files, or an array for yaml
    cereebro.server.system.snitch.resources=

### Other sources

The Cereebro server browses `SnitchRegistry` instances to access each Snitch.  
If you find a different way to discover information about components and their relationships, 
you can implement your own `Snitch` and declare a new Spring Bean implementing `SnitchRegistry` in your Cereebro server application.

This is basically what our own starters do. For example `cereebro-eureka-client-spring-cloud-starter` brings a configuration class that declares a `DiscoveryClientSnitchRegistry`.

### UI

The Cereebro offers a basic UI at `/cereebro/system`.  
This same resource can also be consumed as a JSON/HTTP API by adding a header (`Accept: application/json`) or appending `.json` at the end of the path.

You can build your UI by consuming this resource and creating your own view, 
either on the Cereebro server using Spring MVC, or from a separate web application of yours.

From the Cereebro server you can indeed use the Java API directly.  
To retrieve the `System` object provided by the HTTP API, you can get a `SystemService` instance injected from the Spring Context.
