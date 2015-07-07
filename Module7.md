###Introduction to Querying

1. Find an Entity by its primary key
1. Understand basic Java Persistence API query language queries
1. Understand native SQL queries
1. Understand basic Criteria API queries


###7.2 Understand basic Java Persistence API query language queries


Java Persistence query language (en adelante JPQL) define las consultas de las entities y su estado persistente. El lenguaje de consulta le permite escribir consultas portátiles que funcionan independientemente DBMS. 

El lenguaje de consulta utiliza los esquemas de persistencia abstractas de entidades, incluidas sus relaciones, por su modelo de datos y define los operadores y expresiones basadas en este modelo de datos.

El alcance de una consulta abarca los esquemas abstractos de entidades relacionadas que están empaquetados en la misma unidad de persistencia. El lenguaje de consulta utiliza una sintaxis similar a SQL para seleccionar objetos o valores basados en la entidad abstracta tipos de esquema y las relaciones entre ellos. 

Los métodos EntityManager.createQuery y EntityManager.createNamedQuery se utilizan para consultar el almacén de datos mediante el uso de consultas en lenguaje de consulta de Java Persistence.

```java
public List findWithName(String name) {
return em.createQuery(
    "SELECT c FROM Customer c WHERE c.name LIKE :custName")
    .setParameter("custName", name)
    .setMaxResults(10)
    .getResultList();
}
```


The Java Persistence query language defines queries for entities and their persistent state. The query language allows you to write portable queries that work regardless of the underlying data store.

The query language uses the abstract persistence schemas of entities, including their relationships, for its data model and defines operators and expressions based on this data model. The scope of a query spans the abstract schemas of related entities that are packaged in the same persistence unit. The query language uses an SQL-like syntax to select objects or values based on entity abstract schema types and relationships among them.

The EntityManager.createQuery and EntityManager.createNamedQuery methods are used to query the datastore by using Java Persistence query language queries.

The createQuery method is used to create dynamic queries, which are queries defined directly within an application’s business logic:

public List findWithName(String name) {
return em.createQuery(
    "SELECT c FROM Customer c WHERE c.name LIKE :custName")
    .setParameter("custName", name)
    .setMaxResults(10)
    .getResultList();
}

El método createNamedQuery se utiliza para crear consultas estáticas, o consultas que se definen en los metadatos mediante el uso de la anotación @NamedQuery (javax.persistence.NamedQuery). El elemento NamedQuery especifica el nombre de la consulta que se utilizará con el método createNamedQuery. El elemento de consulta NamedQuery es la consulta:
```java
@NamedQuery(
    name="findAllCustomersWithName",
    query="SELECT c FROM Customer c WHERE c.name LIKE :custName"
)

```
Here’s an example of createNamedQuery, which uses the @NamedQuery:

```java
@PersistenceContext
public EntityManager em;
...
customers = em.createNamedQuery("findAllCustomersWithName")
    .setParameter("custName", "Smith")
    .getResultList();
```
Named Parameters in Queries
Named parameters are query parameters that are prefixed with a colon (:). Named parameters in a query are bound to an argument by the following method:

javax.persistence.Query.setParameter(String name, Object value)
In the following example, the name argument to the findWithName business method is bound to the :custName named parameter in the query by calling Query.setParameter:

public List findWithName(String name) {
    return em.createQuery(
        "SELECT c FROM Customer c WHERE c.name LIKE :custName")
        .setParameter("custName", name)
        .getResultList();
}
Named parameters are case-sensitive and may be used by both dynamic and static queries.

Positional Parameters in Queries
You may use positional parameters instead of named parameters in queries. Positional parameters are prefixed with a question mark (?) followed the numeric position of the parameter in the query. The Query.setParameter(integer position, Object value) method is used to set the parameter values.

In the following example, the findWithName business method is rewritten to use input parameters:

public List findWithName(String name) {
    return em.createQuery(
        “SELECT c FROM Customer c WHERE c.name LIKE ?1”)
        .setParameter(1, name)
        .getResultList();
}
Input parameters are numbered starting from 1. Input parameters are case-sensitive, and may be used by both dynamic and static queries.