#¡Bienvenido a la wiki del CursoJPA!


###Overview of the Java Persistence API

1. Describe the basics of Object Relational Mapping (ORM)
1. Define the key concepts of the Java Persistence API (entity, entity manager, and persistence unit)


___________________________________________________________________________________

###1.1 Lo básico en el ORM (Object Relational Mapping)



Mapeo objeto-relacional (ORM) ha surgido como una solución a lo que a veces se llama la Mapeo objeto-relacional. ORM es una técnica que persiste de forma transparente los objetos de aplicación a las tablas de una base de datos relacional. 

ORM se comporta como una base de datos virtual, que oculta la arquitectura de base de datos subyacente por parte del usuario. ORM proporciona funciones para realizar operaciones CRUD completos y alienta consulta orientado a objetos. ORM también admite la asignación de metadatos y ayuda en la gestión de transacciones de la aplicación.

Un ejemplo ayudará a ilustrar cómo funciona ORM. 

Considere un objeto Car simple que necesita ser persistido en la base de datos. El objeto de coches en el modelo de dominio es la representación de la tabla CAR en el modelo de datos. Los atributos del objeto de coches se derivan de las columnas de la tabla CAR.

![](http://snag.gy/5yCYV.jpg)

Hay muchas herramientas ORM código abierto, incluyendo

* [Hibernate](http://hibernate.org/orm/documentation/)
* [iBATIS/MyBatis SQL Maps](http://ibatis.apache.org/)
* Java Ultra-Lite Persistence.(http://julp.sourceforge.net/)

La mayoría de estas herramientas son frameworks de persistencia que proporcionan una capa de abstracción entre la aplicación Java y la base de datos. Un framework persistencia mapea los objetos en el dominio de aplicación a los datos que necesita ser mantenido en una base de datos.


##0.Presentacion Java Persistence API

El API de Persistence Java (JPA) es una especificación independiente de proveedor  para el mapeo de objetos Java a las tablas de bases de datos relacionales. Implementaciones de esta especificación permite a los desarrolladores de aplicaciones abstraer del producto de base de datos específica con la que están trabajando y les permiten implementar operaciones CRUD (crear, leer, actualizar y eliminar) las operaciones de tal manera que el mismo código funciona en diferentes productos de base de datos. Estos marcos no sólo manejan el código que interactúa con la base de datos (el código JDBC), sino también  mapear los tipos de estructuras de datos utilizadas por la aplicación.

Los 3 componentes de JPA son:

*  Entidades(Entities): En las versiones actuales las entidades JPA son POJO's. Las versiones anteriores de JPA se obligados a extender como subclase  de las clases proporcionadas por JPA, pero este enfoque hacía más difíciles realizar pruebas debido a dichas dependecies, las nuevas versiones de JPA no requieren que las entidades sean subclase de alguna clase de Framework.

* Metadatos objeto-relacional: El desarrollador de la aplicación debe proporcionar la asignación entre las clases Java y sus atributos a las tablas y columnas de la base de datos. Esto se puede hacer cualquiera de los archivos de configuración mínimas dedicados o en la versión más reciente también por anotaciones.

* Java Persistence Query Language (JPQL): Como JPA tiene como objetivo abstracto a partir del producto de base de datos específica, el framework también proporciona un langauge consultas dedicado que se puede utilizar en lugar de SQL. Esta traducción de JPQL a SQL permite que las implementaciones del framework de soporte a diferentes dialectos de bases de datos y permite que el desarrollador ejecutar consultas en una base de datos de forma independiente a su vendor.

____________________________________________________