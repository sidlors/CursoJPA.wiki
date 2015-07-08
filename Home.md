#¡Bienvenido a la wiki del Curso JPA!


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
* [Java Ultra-Lite Persistence](http://julp.sourceforge.net/)

La mayoría de estas herramientas son frameworks de persistencia que proporcionan una capa de abstracción entre la aplicación Java y la base de datos. Un framework persistencia mapea los objetos en el dominio de aplicación a los datos que necesita ser mantenido en una base de datos.


##1.2 Presentacion Java Persistence API


El Java Persistence API es la interfaz de gestión de mapeo y persistencia objeto-relacional estándar **desde la plataforma Java EE 5** (JPA 1.0). 

Como parte del esfuerzo de la especificación EJB 3, que es apoyado por todos los principales proveedores de Java. La API de Java Persistence se basa en las ideas de los principales Frameworks y las API de persistencia, como Hibernate, Oracle TopLink, Java Data Objects (JDO), y persistencia gestionada por contenedor. 

JPA proporciona una plataforma en la que se pueden utilizar las implementaciones específicas de los proveedores de persistencia. Una de las principales características de la API de Java Persistence es que cualquier proveedor de persistencia puede ser "enchufado" a la misma ya que El API de Persistence Java ( en adelantate JPA) es una especificación independiente de proveedor  para el mapeo de objetos Java a las tablas de bases de datos relacionales. 

Implementaciones de esta especificación permite a los desarrolladores de aplicaciones abstraer del producto de base de datos específica con la que están trabajando y les permiten implementar operaciones CRUD (crear, leer, actualizar y eliminar) las operaciones de tal manera que el mismo código funciona en diferentes productos de base de datos. Estos marcos no sólo manejan el código que interactúa con la base de datos (el código JDBC), sino también  mapear los tipos de estructuras de datos utilizadas por la aplicación.

Los 3 componentes de JPA son:

*  Entidades(Entities): En las versiones actuales las entidades JPA son POJO's. Las versiones anteriores de JPA se obligados a extender como subclase  de las clases proporcionadas por JPA, pero este enfoque hacía más difíciles realizar pruebas debido a dichas dependecies, las nuevas versiones de JPA no requieren que las entidades sean subclase de alguna clase de Framework.

* Metadatos objeto-relacional: El desarrollador de la aplicación debe proporcionar la asignación entre las clases Java y sus atributos a las tablas y columnas de la base de datos. Esto se puede hacer cualquiera de los archivos de configuración mínimas dedicados o en la versión más reciente también por anotaciones.

* Java Persistence Query Language (JPQL): Como JPA tiene como objetivo abstracto a partir del producto de base de datos específica, el framework también proporciona un langauge consultas dedicado que se puede utilizar en lugar de SQL. Esta traducción de JPQL a SQL permite que las implementaciones del framework de soporte a diferentes dialectos de bases de datos y permite que el desarrollador ejecutar consultas en una base de datos de forma independiente a su vendor.

Algunos Vendors que implementan JPA 2.0


* [Batoo JPA](https://en.wikipedia.org/wiki/Batoo_JPA)
* [DataNucleus (formerly JPOX)](https://en.wikipedia.org/wiki/DataNucleus)
* [EclipseLink (formerly Oracle TopLink)](https://en.wikipedia.org/wiki/EclipseLink)
* [Kundera](https://github.com/impetus-opensource/Kundera)
* [ObjectDB](https://en.wikipedia.org/wiki/ObjectDB)
* [OpenJPA](https://en.wikipedia.org/wiki/OpenJPA)
* [Versant Corporation JPA (not relational, object database)](https://en.wikipedia.org/wiki/Versant_Corporation)


>La nueva especificación JPA 2.1 (No es vista en este curso) y sus principales características son:

1. Converters - allowing custom code conversions between database and object types.
1. Criteria Update/Delete - allows bulk updates and deletes through the Criteria API.
1. Stored Procedures - allows queries to be defined for database stored procedures.
1. Schema Generation
1. Entity Graphs - allow partial or specified fetching or merging of objects.
1. JPQL/Criteria enhancements - arithmetic sub-queries, generic database functions, join ON clause, TREAT option.

Algunos Vendors que implementan 

* [DataNucleus](https://en.wikipedia.org/wiki/DataNucleus)
* [EclipseLink](https://en.wikipedia.org/wiki/EclipseLink)
* [Hibernate](https://en.wikipedia.org/wiki/Hibernate_(Java))


###Historia de JPA

Los *entities beans* definidos en la especificación EJB 2.1 no lograron impresionar a la industria como una solución completa persistencia por varias razones:

* Los beans de entidad son componentes de peso pesado y están estrechamente acoplados al servidor Java EE. Esto los hace menos adecuados que POJOs ligeros, que son más deseables para su reutilización.

* Los beans de entidad son difíciles de desarrollar y desplegar.

* BMP Beans obligan a usar JDBC, mientras que los beans de entidad CMP son altamente dependientes en el servidor Java EE para su configuración y declaración ORM. 


Estas restricciones afectarian al rendimiento de la aplicación. Para abordar estas cuestiones, el grupo de expertos de software EJB 3 desarrolló JPA como parte de JSR 220. 

JPA toma prestado las mejores ideas de otras tecnologías de persistencia. Se define un modelo de persistencia estándar para todas las aplicaciones Java. 

###Conclusion:

**JPA puede ser usado como la solución de persistencia para aplicaciones tanto Java SE y Java EE.**

JPA utiliza anotaciones de metadatos y / o archivos XML para configurar el mapeo entre objetos Java en el dominio de aplicación y las tablas en la base de datos relacional. 

**JPA es una solución ORM completa y apoya la herencia y polimorfismo.** 

También define un lenguaje de consulta similar a SQL, JPQL (Java Persistence Query Language), que es diferente de EJB-QL (EJB Query Language), el lenguaje utilizado por los beans de entidad.

____________________________________________________