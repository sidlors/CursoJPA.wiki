##Introducing the Auction Application

1. Describe the auction application
1. Define the domain objects of the auction application
1. Describe the implementation model for the auction system



En este curso vamos a andar a través de diferentes aspectos de JPA y desarrollaremos una sencilla aplicación **Java SE** que almacena y recupera datos desde una base relacional. Usaremos las siguientes bibliotecas/entornos:

* maven >= 3.0 como tool de Build
* JPA 2.0 contenida en en Java Enterprise Edition (JEE) 6.0
* Framework Hibernate como una implementacion de JPA (4.3.8.Final)
* H2 como base relacional version 1.3.176


###0.1.Configuracion del Proyecto

Como primer paso vamos a crear un proyecto simple maven desde linea de comandos:


>mvn archetype:create -DgroupId=com.javacodegeeks.ultimate -DartifactId=jpa

```
01|-- src
02|   |-- main
03|   |   `-- java
04|   |       `-- com
05|   |           `-- javacodegeeks
06|   |                `-- ultimate
07|   `-- test
08|   |   `-- java
09|   |       `-- com
10|   |           `-- javacodegeeks
11|   |                `-- ultimate
12`-- pom.xml
```

The libraries our implementation depends on are added to the dependencies section of the pom.xml file in the following way:
```xml
<properties>
    <jee.version>7.0</jee.version>
    <h2.version>1.3.176</h2.version>
    <hibernate.version>4.3.8.Final</hibernate.version>
</properties>
<dependencies>
    <dependency>
        <groupId>javax</groupId>
        <artifactId>javaee-api</artifactId>
        <version>${jee.version}</version>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <version>${h2.version}</version>
    </dependency>
    <dependency>
        <groupId>org.hibernate</groupId>
        <artifactId>hibernate-entitymanager</artifactId>
        <version>${hibernate.version}</version>
    </dependency>
</dependencies>
```

Para tener una mejor visión de conjunto de las versiones separadas, definimos cada versión como una propiedad Maven y referencia más adelante en la sección de dependencias.

