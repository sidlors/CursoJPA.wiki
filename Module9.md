###Using the Java Persistence API Criteria API

1. Contrast queries that use the Criteria API with queries that use the Java Persistence query language
1. Describe the metamodel object approach to querying
1. Create Criteria API queries


##9. Criteria API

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
