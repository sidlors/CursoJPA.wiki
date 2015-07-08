###Introduction to Querying

1. Encontrar una entidad por su llave primaria
1. Entender los queries basicos de Java Persistence API query language(JPQL)
1. Entender los native SQL queries
1. Entendor los queries basicos de Criteria API


###7.1 Encontrar una entidad por su llave primaria

Primary Keys in Entities: 

Each entity contains a unique identity contained in the object. E.g. A customer entity has an identity that might be identified by the customer number. A primary key allows a client to be a particular entity instance. Every unique entity must be associated with a primary key. To prove its uniqueness every entity may have either a simple or a composite primary key. 

 To denote the primary key property or field Simple primary key use javax.persistence.Id annotations.

Composite primary keys must be composed of either a single persistent property or field or a set of single persistent properties or fields. Composite primary keys uses javax.persistence.IdClass and javax.persistence.EmbededId.

The primary key, or the fields of the composite primary key (like property or field) must follow one of the following Java language types.

Java primitive types
Java primitive wrapper types
java.lang.String
 java.util.Date (the temporal type should be DATE)
java.sql.Date
Floating point types are not allowed to use in primary keys.

Primary Key Classes: A primary class must follow the certain rules:

The class must have an access modifier as public.
The class must include a public default constructor.
Primary key must contain the properties of the type public or protected if property-based access is used.
The class must be serialized.
The class must implement the equals(Other other) and hashCode() methods.
If the class has the mapping to multiple fields or properties of the entity class then the names and types of the primary key fields must match with those of the entity class. 
The fields order_Id and itemId are combined together to make the primary key to uniquely identify the composite key. The code for managing composite key is shown as: 

```java
public final class ListItemKey implements Serializable{

 public Interger order_Id;
 public int item_Id;
 public ListItemKey() {}

 public ListItemKey(Integer order_Id, int item_Id){
 this.order_Id = order_Id;
 this.item_Id = item_Id;
 }

 public boolean equals(Object otherOb){
 if(this == otherOb){
 return true;
 }

 if(!otherOb instanceof ListItemKey){
 return false;
 }

 ListItemKey other = (ListItemKey) otherOb;
 return ((order_Id==null?other.order_Id==null:order_Id.equals(other.order_Id))
     &&(item_Id == other.item_Id));
 }

 public int hashCode(){
 return ((orderId==null?0:orderId.hashCode())^((int) itemId));
 }

 public String toString() {
 return "" + orderId + "-" + itemId;
 }
 }
```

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

```java
public List findWithName(String name) {
    return em.createQuery(
        "SELECT c FROM Customer c WHERE c.name LIKE :custName")
        .setParameter("custName", name)
        .getResultList();
}
```
Named parameters are case-sensitive and may be used by both dynamic and static queries.

Positional Parameters in Queries

You may use positional parameters instead of named parameters in queries. Positional parameters are prefixed with a question mark (?) followed the numeric position of the parameter in the query. The Query.setParameter(integer position, Object value) method is used to set the parameter values.

In the following example, the findWithName business method is rewritten to use input parameters:

```java
public List findWithName(String name) {
    return em.createQuery(
        “SELECT c FROM Customer c WHERE c.name LIKE ?1”)
        .setParameter(1, name)
        .getResultList();
}
```

Input parameters are numbered starting from 1. Input parameters are case-sensitive, and may be used by both dynamic and static queries.