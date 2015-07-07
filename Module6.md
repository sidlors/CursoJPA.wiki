###Persisting Enums and Collections

1. Persist entities that contain enums with @Enumerated
1. Persist entities that contain lists with @ElementCollection
1. Persist entities that contain maps with @ElementCollection





##6. Data Types and Converters

When dealing with legacy databases it can happen that you the standard mapping provided by JPA may not be enough. The following table lists how the Java types are mapped to the different database types:

|Java type |Database type |
|---|---|
|ring (char, char[])|VARCHAR (CHAR, VARCHAR2, CLOB, TEXT)|
|Number (BigDecimal, BigInteger, Integer, Double, Long, Float, Short, Byte)|NUMERIC (NUMBER, INT, LONG, FLOAT, DOUBLE) |
|Int, long, float, double, short, byte |NUMERIC (NUMBER, INT, LONG, FLOAT, DOUBLE) |
|byte[] |VARBINARY (BINARY, BLOB)|
|boolean (Boolean) |BOOLEAN (BIT, SMALLINT, INT, NUMBER) |
|java.util.Date, java.sql.Date, java.sql.Time, java.sql.Timestamp, java.util.Calendar|TIMESTAMP (DATE, DATETIME) |
|java.lang.Enum |NUMERIC (VARCHAR, CHAR)|
|java.util.Serializable |VARBINARY (BINARY, BLOB)|

An interesting point in this table is the mapping for enum types. To demonstrate the usage of enums in JPA let's add the enumProjectType to the entity:

```java
@Entity
@Table(name = "T_PROJECT")
public class Project {

...
    private ProjectType projectType;
    public enum ProjectType {
        FIXED, TIME_AND_MATERIAL
    }

    ...

    @Enumerated(EnumType.ORDINAL)
    public ProjectType getProjectType() {
        return projectType;
    }

    public void setProjectType(ProjectType projectType) {
        this.projectType = projectType;
    }

}
```

As we can see from the snippet above, the annotation @Enumerated allows us to map enums to database colums by specifying how to map the different values to the column. Choosing EnumType.ORDINAL means that each enum constant is mapped to a specific number in the database. When we set our "Java Project" to TIME_AND_MATERIAL we get the following output:

```SQL
sql> select * from t_project;
```

|ID | PROJECTTYPE | TITLE|
|---|-------------|------|
|1  | 1           | Java Project|

(1 row, 2 ms)

As an alternative we could also use the value EnumType.STRING. In this case the column is of type String and encodes the enum by calling its name() method:

```sql
sql> select * from t_project;
```

|ID | PROJECTTYPE       | TITLE|
|----|---------|---|
|1  | TIME_AND_MATERIAL | Java Project|

(1 row, 2 ms)

If both solutions do not satisfy your requirements, you can write your own converter. This is done by implementing the Java interfaceAttributeConverter and annotating the class with @Converter. The following class for example converts a boolean value into the two numeric values 1 and -1:

```java
@Converter
public class BooleanConverter implements AttributeConverter<Boolean, Integer> {
    @Override
    public Integer convertToDatabaseColumn(Boolean aBoolean) {
        if (Boolean.TRUE.equals(aBoolean)) {
            return 1;
        } else {
            return -1;
        }
    }

    @Override
    public Boolean convertToEntityAttribute(Integer value) {
        if (value == null) {
            return Boolean.FALSE;
        } else {
            if (value == 1) {
                return Boolean.TRUE;
            } else {
                return Boolean.FALSE;
            }
        }
    }
}
```

This converter can be applied to our IdCard when we want provide the information if an ID card is valid or not as a boolean value:

```java
private boolean valid;

...

@Column(name = "VALID")
@Convert(converter = BooleanConverter.class)
public boolean isValid() {
    return valid;
}

public void setValid(boolean valid) {
    this.valid = valid;
}

```

Inserting an ID card with false for the attribute valid, results in the following output:

```SQL
sql> select * from t_id_card;
```

|ID | ID_NUMBER | ISSUE_DATE              | VALID|
|----|------|-----|----|
|1  | 4711      | 2015-02-04 16:43:30.233 | -1|

