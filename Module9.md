###Using the Java Persistence API Criteria API

1. Contrast queries that use the Criteria API with queries that use the Java Persistence query language
1. Describe the metamodel object approach to querying
1. Create Criteria API queries


###9.2 Describe the metamodel object approach to querying

Similar to JPQL, the Criteria API is based on the abstract schema of persistent entities, their relationships, and embedded objects. The Criteria API operates on this abstract schema to allow developers to find, modify, and delete persistent entities by invoking Java Persistence API entity operations. The Metamodel API works in concert with the Criteria API to model persistent entity classes for Criteria queries.

The Criteria API and JPQL are closely related and are designed to allow similar operations in their queries. Developers familiar with JPQL syntax will find equivalent object-level operations in the Criteria API.

The following simple Criteria query returns all instances of the Pet entity in the data source:

EntityManager em = ...;
CriteriaBuilder cb = em.getCriteriaBuilder();
CriteriaQuery<Pet> cq = cb.createQuery(Pet.class);
Root<Pet> pet = cq.from(Pet.class);
cq.select(pet);
TypedQuery<Pet> q = em.createQuery(cq);
List<Pet> allPets = q.getResultList();
The equivalent JPQL query is:

SELECT p
FROM Pet p
This query demonstrates the basic steps to create a Criteria query:

Use an EntityManager instance to create a CriteriaBuilder object.

Create a query object by creating an instance of the CriteriaQuery interface. This query object’s attributes will be modified with the details of the query.

Set the query root by calling the from method on the CriteriaQuery object.

Specify what the type of the query result will be by calling the select method of the CriteriaQuery object.

Prepare the query for execution by creating a TypedQuery<T> instance, specifying the type of the query result.

Execute the query by calling the getResultList method on the TypedQuery<T> object. Because this query returns a collection of entities, the result is stored in a List.

The tasks associated with each step are discussed in detail in this chapter.

To create a CriteriaBuilder instance, call the getCriteriaBuilder method on the EntityManager instance:

CriteriaBuilder cb = em.getCriteriaBuilder();
The query object is created by using the CriteriaBuilder instance:

CriteriaQuery<Pet> cq = cb.createQuery(Pet.class);
The query will return instances of the Pet entity, so the type of the query is specified when the CriteriaQuery object is created to create a typesafe query.

The FROM clause of the query is set, and the root of the query specified, by calling the from method of the query object:

Root<Pet> pet = cq.from(Pet.class);
The SELECT clause of the query is set by calling the select method of the query object and passing in the query root:

cq.select(pet);
The query object is now used to create a TypedQuery<T> object that can be executed against the data source. The modifications to the query object are captured to create a ready-to-execute query:

TypedQuery<Pet> q = em.createQuery(cq);
This typed query object is executed by calling its getResultList method, because this query will return multiple entity instances. The results are stored in a List<Pet> collection-valued object.

List<Pet> allPets = q.getResultList();

###9.3 Criteria API

Until now we have used the Java Persistence Query Language (JPQL) to issue queries to the database. An alternative to the JPQL is the "Criteria API". This API provides a pure Java method based API to construct a query.

The following example queries the database for persons with firstName = 'Homer':

```java
CriteriaBuilder builder = entityManager.getCriteriaBuilder();
CriteriaQuery<Person> query = builder.createQuery(Person.class);
Root<Person> personRoot = query.from(Person.class);
query.where(builder.equal(personRoot.get("firstName"), "Homer"));
List<Person> resultList = entityManager.createQuery(query).getResultList();
```


When starting to build a criteria query, we have to ask the EntityManager for a CriteriaBuilder object. This builder can then be used to create the actual Query object. The way to tell this query which table(s) to query is accomplished by invoking the methodfrom() and passing the entity that is mapped to the corresponding table. The Query object also offers a method to add the where clause:

```java
query.where(builder.equal(personRoot.get("firstName"), "Homer"));
```

The condition itself is then created using the CriteriaBuilder and its equal() method. More complex queries can then be assembled by using the appropriate logical conjunction:

```java
query.where(builder.and(
    builder.equal(personRoot.get("firstName"), "Homer"),
    builder.equal(personRoot.get("lastName"), "Simpson")));
```

In general CriteriaQuery defines the following clauses and options:

  1. distinct(): Specifies whether the database should filter out duplicate values.
  2. from(): Specifies the table/entity the query is submitted for.
  3. select(): Specifies a select query.
  4. multiselect(): Specifies a list of selections.
  5. where(): Specifies the where clause of the query.
  6. orderBy(): Specifies the ordering for the query.
  7. groupBy(): Specifies groups that are formed over the result.
  8. having(): Specifies restrictions for groups that are defined over the result.
  9. subquery(): Specifies a subquery that can be used in other queries.


The above methods allow you to assemble queries completely dynamically based on any filter restrictions the user has provided.