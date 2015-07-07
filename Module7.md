###Introduction to Querying

1. Encontrar una entidad por su llave primaria
1. Entender los queries basicos de Java Persistence API query language(JPQL)
1. Entender los native SQL queries
1. Entendor los queries basicos de Criteria API


###7.1 Encontrar una entidad por su llave primaria

###7.2 Entender los queries basicos de Java Persistence API query language(JPQL)

Java Persistence query language (en adelante JPQL) define las consultas de las entities y su estado persistente. El lenguaje de consulta le permite escribir consultas portátiles que funcionan independientemente DBMS. 

El lenguaje de consulta utiliza los esquemas abstractos de persistencia de entidades, incluidas sus relaciones, de su modelo de datos y define los operadores y expresiones basadas en este modelo de datos.

El lenguaje de consulta utiliza una sintaxis similar a SQL para seleccionar objetos o valores basados en la entidad abstracta tipos de esquema y las relaciones entre ellos. 

Los métodos EntityManager.createQuery y EntityManager.createNamedQuery se utilizan para consultar el almacén de datos mediante el uso de JPQL.

```java
public List findWithName(String name) {
return em.createQuery(
    "SELECT c FROM Customer c WHERE c.name LIKE :custName")
    .setParameter("custName", name)
    .setMaxResults(10)
    .getResultList();
}
```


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