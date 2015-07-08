##2 Java Persistence API Entities

###Objetivos:

1. Describe the difference between objects and entities
1. Describe the difference between persistent fields and properties
1. Identify and use common Java Persistence API annotations, such as @Entity, @Id, @Table, and @Column


###2.1 Diferencia entre los objetos y Entidades

Objetos:

¿En verdad se necesita aquí una definición de este concepto? :rotating_light: 


Entidades (En adelante Entities o Entity):

Una Entity puede ser considerado como un objeto de dominio persistencia de peso ligero. Una Entity define una tabla en una base de datos relacional y cada instancia de la Entity corresponde a una fila en esa tabla. Una Entity se refiere a una colección lógica de los datos que se pueden almacenar o se recupera como un todo. 

Por ejemplo, en una aplicación de banca, el Cliente y la cuenta bancaria pueden ser tratados como Entities . Nombre del cliente, dirección del cliente, etc se puede lógicamente agrupadas para representar una Entity cliente. De igual número de cuenta, saldo total etc puede ser lógicamente agruparse bajo Entity CuentaBancaria. 

Las clases Entity deben cumplir lo siguiente:

* La clase de Entity debe estar anotada utilizando la anotación @Entity(javax.persistence.Entity).
* Se debe tener un constructor sin argumentos público o protegido, y también puede contener otros constructores.
* No se puede declarar final.
* Clases de Entity pueden extenderse desde otras Entities y clases no Entity, así; lo contrario también es posible.
* No pueden tener variables de instancia públicas. Los miembros de la clase deben ser expuestas utilizando sólo métodos getter y setter públicos, siguiendo el estilo JavaBean.
* Clases de Entity, siendo POJOs, en general, es necesario que no implementan las interfaces especiales. Sin embargo, si se van a pasar como argumentos en la red, entonces deben implementar la interfaz Serializable.


###2.2 Diferencia entre los campos y propiedades persistentes

Se puede anotar con @Column la propiedad directamente o al metodo getter de la propiedad. ya veremos mas adelante que esto tiene una implicacion al momento de hacer herencia, pues habra algunos campos que no vamos a querer hacer persistir, y para ello usaremos la anotacion [@Transiend](#transient).

**Persistence Fields**: La Persistencia accede a las variables de instancia de la clase de Entity directamente en tiempo de ejecución, si la clase de Entity utiliza campos de persistencia es necesario aplicar la anotación de objeto/relacional de las variables de instancia.

**Persistent Properties**: La clase Entity debe seguir las convenciones de los métodos JavaBeans, es decir las propiedades de la clase deben tener sus métodos getters y settters respecticamente, en caso de una propiedad booleana puede usar la propiedad en lugar de getProperty.


###2.3 Identificar y usar anotaciones comunes JPA

JPA utiliza muchas interfaces y tipos de anotaciones definidas en el paquete javax.persistence. JPA utiliza clases de Entity que se asignan a las tablas en la base de datos. Estas clases de Entity se definen mediante las anotaciones JPA. muestra la clase de Entity llamada Empleado que se corresponde con la tabla EMPLOYEE en la base de datos de aplicaciones de ejemplo.

Clase Employee entity:

```java
@Entity
@Table(name = "employee")
@NamedQueries(
{@NamedQuery(name = "Employee.findByEmpId", query = "SELECT e FROM Employee e WHERE e.empId = :empId"),
@NamedQuery(name = "Employee.findByEmpFirstname", query = "SELECT e FROM Employee e WHERE e.empFirstname =:empFirstname"),
@NamedQuery(name = "Employee.findByEmpLastname", query = "SELECT e FROM Employee e WHERE e.empLastname =:empLastname")})
public class Employee implements Serializable {
  @Id
  @Column(name = "emp_id", nullable = false)
  private Integer empId;
  @Column(name = "emp_firstname", nullable = false)
  private String empFirstname;
  @Column(name = "emp_lastname", nullable = false)
  private String empLastname;

  public Employee() {    }
  public Employee(Integer empId) {
        this.empId = empId;
  }
  public Employee(Integer empId, String empFirstname, String empLastname) {
        this.empId = empId;
        this.empFirstname = empFirstname;
        this.empLastname = empLastname;
  }
  
  public Integer getEmpId() {
        return empId;
      }
  public void setEmpId(Integer empId) {
        this.empId = empId;
  }
  public String getEmpFirstname() {
        return empFirstname;
  }
  public void setEmpFirstname(String empFirstname) {
        this.empFirstname = empFirstname;
  }
  public String getEmpLastname() {
        return empLastname;
  }
  public void setEmpLastname(String empLastname) {
        this.empLastname = empLastname;
  }
/****
*override equals, hashcode and toString methods
*using @Override annotation
******/
```
###@Table

La anotación @Table (javax.persistence.Table) especifica el nombre de la tabla a la que se asigna esta instancia de la Entity. 

Los miembros de la clase pueden ser tipos primitivos de Java, envoltorios(wrappers) de primitivos Java, tipos enumerados, o incluso otras clases anidadas. 


###@Column

Se especifica la asignación a cada columna de la tabla mediante la anotación @Column javax.persistence.Column. Esta asignación se puede utilizar con campos persistentes, en cuyo caso la Entity utiliza campos persistentes también, o con métodos de captador / definidor, en cuyo caso la Entity utiliza propiedades persistentes. Sin embargo, la misma convención se debe seguir para una clase de Entity en particular. 

###@Transient

Además, los campos que están anotados mediante la anotación @Transient (javax.persistence.Transient) no serán persistieron en la base de datos.

##2.3 En persistence.xml 

En este archivo se informa el proveedor de JPA sobre la base de datos que queremos utilizar. Esto se hace mediante la especificación del controlador JDBC que Hibernate debe utilizar. Como queremos usar la base de datos [H2](www.h2database.com), la propiedad **connection.driver_class** se establece en el valor org.h2.Driver.
 
  + Tenemos que decirle a Hibernate el dialecto JDBC que debe utilizar. Como Hibernate proporciona una implementación de dialecto dedicado para H2, elegimos éste con la propiedad **hibernate.dialect**. Con este dialecto de Hibernate es capaz de crear las sentencias SQL apropiados para la base de datos de H2.


Por último, pero no menos importante ofrecemos tres opciones que vienen muy útil en el desarrollo de una nueva aplicación, pero que no sería utilizado en entornos de producción. El primero de ellos es la propiedad **hibernate.hbm2ddl.auto** que le dice a Hibernate como crear todas las tablas a partir de cero desde el inicio. Si ya existe la tabla, se eliminará. En nuestra aplicación de ejemplo esta es una buena característica que podemos confiar en el hecho de que la base de datos está vacía en la a principios y que todos los cambios que hemos hecho en el esquema desde nuestra último inicio de la aplicación se reflejan en el esquema.

La segunda opción es **hibernate.show_sql** que se le dice a Hibernate para que imprima cada declaración SQL que se emite a la base de datos en la línea de comandos. Con esta opción habilitada podemos rastrear fácilmente todas las declaraciones y echar un vistazo si todo funciona como se esperaba. Y finalmente le decimos a Hibernate que imprima de una manera agradable la salida SQL para una mejor legibilidad estableciendo la  propiedad hibernate.format_sql en true.