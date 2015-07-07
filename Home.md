#¡Bienvenido a la wiki del CursoJPA!


###Overview of the Java Persistence API

1. Describe the basics of Object Relational Mapping (ORM)
1. Define the key concepts of the Java Persistence API (entity, entity manager, and persistence unit)


___________________________________________________________________________________

###1.1 Lo básico en el ORM (Object Relational Mapping)

![](http://snag.gy/5yCYV.jpg)

Object-relational mapping (ORM) has emerged as a solution to what is sometimes called the object-relational impedance mismatch. ORM is a technique that transparently persists application objects to the tables in a relational database. ORM behaves like a virtual database, hiding the underlying database architecture from the user. ORM provides functionality to perform complete CRUD operations and encourages object-oriented querying. ORM also supports metadata mapping and helps in the transaction management of the application.

An example will help illustrate how ORM works. Consider a simple Car object that needs to be persisted in the database. The Car object in the domain model is the representation of the CAR table in the data model. The attributes of the Car object are derived from the columns of the CAR table.

There are many open source ORM tools, including Hibernate, iBATIS SQL Maps, and Java Ultra-Lite Persistence. Most of these tools are persistence frameworks that provide a layer of abstraction between the Java application and the database. A persistence framework maps the objects in the application domain to data that needs to be persisted in a database.

MyBatis
It is primarily data mapper with a database-centric view of things. You map result sets to objects without giving a rat’s rear-end about whether that data came from single/multiple tables, stored procs etc.
Pros:
+ simplicity and faster development
+ good for writing pure sql (stored procs, functions included, complex queries)
Cons:
– SQLs might be tied to a specific database vendor
– no in-built caching, paging mechanism (querying with max records actually does a full table scan)
When to Use:
* use when complete control over SQL is needed, especially if you have good knowledge of SQL.
* data model doesn’t cleanly match object model or can change/get complex over time.
Hibernate
This is primarily an Object-Relational Mapper with an object-centric view of the world. In other words, it maps your object model to database tables with relatively little effort from your side (if the object model is in sync with data model).
Pros:
+ database-agnostic query language
+ automatic SQL generation, OOPS concepts supported
+ HQL-level object caching, in-built pagination => high scalability.
Cons:
– fine tuning usually required and sessions are a pain to get right
– schema changes can cause problems
– complexity cost
When To Use:
* use when data-object mapping is synced and you have complete control over db.
* when writing SQL is painful or complex.


##0.Presentacion

El API de Persistence Java (JPA) es una especificación independiente de proveedor  para el mapeo de objetos Java a las tablas de bases de datos relacionales. Implementaciones de esta especificación permite a los desarrolladores de aplicaciones abstraer del producto de base de datos específica con la que están trabajando y les permiten implementar operaciones CRUD (crear, leer, actualizar y eliminar) las operaciones de tal manera que el mismo código funciona en diferentes productos de base de datos. Estos marcos no sólo manejan el código que interactúa con la base de datos (el código JDBC), sino también  mapear los tipos de estructuras de datos utilizadas por la aplicación.

Los 3 componentes de JPA son:

*  Entidades(Entities): En las versiones actuales las entidades JPA son POJO's. Las versiones anteriores de JPA se obligados a extender como subclase  de las clases proporcionadas por JPA, pero este enfoque hacía más difíciles realizar pruebas debido a dichas dependecies, las nuevas versiones de JPA no requieren que las entidades sean subclase de alguna clase de Framework.

* Metadatos objeto-relacional: El desarrollador de la aplicación debe proporcionar la asignación entre las clases Java y sus atributos a las tablas y columnas de la base de datos. Esto se puede hacer cualquiera de los archivos de configuración mínimas dedicados o en la versión más reciente también por anotaciones.

* Java Persistence Query Language (JPQL): Como JPA tiene como objetivo abstracto a partir del producto de base de datos específica, el framework también proporciona un langauge consultas dedicado que se puede utilizar en lugar de SQL. Esta traducción de JPQL a SQL permite que las implementaciones del framework de soporte a diferentes dialectos de bases de datos y permite que el desarrollador ejecutar consultas en una base de datos de forma independiente asu vendor.

____________________________________________________