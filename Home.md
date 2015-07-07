#¡Bienvenido a la wiki del CursoJPA!


###Overview of the Java Persistence API

1. Describe the basics of Object Relational Mapping (ORM)
1. Define the key concepts of the Java Persistence API (entity, entity manager, and persistence unit)


___________________________________________________________________________________

###1.1 Lo básico en el ORM (Object Relational Mapping)

¿Qué es el mapeo objeto / relacional? 

Lanzamientos Persistencia Bases de Datos Relacionales Los Objeto-Relacionales Impedancia Discrepancia Granularidad subtipos de navegación Asociaciones (herencia) Identidad Datos persistencia Hibernate ORM se ocupa de ayudar a su aplicación para lograr la persistencia. Entonces, ¿qué es la persistencia? Persistencia significa simplemente que nos gustaría de datos de nuestra aplicación a sobrevivir el proceso de las aplicaciones. En términos de Java, nos gustaría que el estado de (algunos de) los objetos de vivir más allá del alcance de la JVM para que el mismo estado se encuentra disponible más adelante. Bases de datos relacionales Específicamente, Hibernate ORM tiene que ver con la persistencia de datos que se aplica a las bases de datos relacionales (RDBMS). En el mundo de las aplicaciones orientadas a objetos, a menudo hay una discusión sobre el uso de una base de datos de objetos (ODBMS) en lugar de un RDBMS. No vamos a explorar esa discusión aquí. Baste decir que RDBMS siguen siendo un mecanismo de persistencia muy popular y lo hará así en el futuro previsible.



##0.Presentacion

El API de Persistence Java (JPA) es una especificación independiente de proveedor  para el mapeo de objetos Java a las tablas de bases de datos relacionales. Implementaciones de esta especificación permite a los desarrolladores de aplicaciones abstraer del producto de base de datos específica con la que están trabajando y les permiten implementar operaciones CRUD (crear, leer, actualizar y eliminar) las operaciones de tal manera que el mismo código funciona en diferentes productos de base de datos. Estos marcos no sólo manejan el código que interactúa con la base de datos (el código JDBC), sino también  mapear los tipos de estructuras de datos utilizadas por la aplicación.

Los 3 componentes de JPA son:

*  Entidades(Entities): En las versiones actuales las entidades JPA son POJO's. Las versiones anteriores de JPA se obligados a extender como subclase  de las clases proporcionadas por JPA, pero este enfoque hacía más difíciles realizar pruebas debido a dichas dependecies, las nuevas versiones de JPA no requieren que las entidades sean subclase de alguna clase de Framework.

* Metadatos objeto-relacional: El desarrollador de la aplicación debe proporcionar la asignación entre las clases Java y sus atributos a las tablas y columnas de la base de datos. Esto se puede hacer cualquiera de los archivos de configuración mínimas dedicados o en la versión más reciente también por anotaciones.

* Java Persistence Query Language (JPQL): Como JPA tiene como objetivo abstracto a partir del producto de base de datos específica, el framework también proporciona un langauge consultas dedicado que se puede utilizar en lugar de SQL. Esta traducción de JPQL a SQL permite que las implementaciones del framework de soporte a diferentes dialectos de bases de datos y permite que el desarrollador ejecutar consultas en una base de datos de forma independiente asu vendor.

____________________________________________________
