# B2 - Trabajo Consulta 2: Conexión base de datos relacional
**NOMBRE:** _Diego Nicolay Jiménez Carrión_

## ¿Qué es JDBC y cuáles son sus componentes?

Java Database Connectivity (JDBC) es una API que permite a las aplicaciones Java interactuar con bases de datos relacionales. Esta especificación define un conjunto de interfaces y clases que permiten realizar operaciones como establacer conexiones, ejecutar consultas SQL y procesar resultados.

Los componentes principales de JDBC son:

* **Driver JDBC:** Son los controladores de la API y son esenciales porque actúan como intermediarios entre la aplicación Java y la base de datos de la que se nutre. Cada sistema de gestión de bases de datos tiene su propio driver JDBC. Estos se usan para que la conexión se adecuada para cada tipo de base de datos que se usa.

* **URL de conexión:** Este componente es una cadena que es responsable de la identificación de la base de datos a la que se tiene que acceder desde la aplicación Java. En ella hay información sobre el tipo de base de datos, la dirección del servidor, el puerto y algunos detalles más que son necesarios para poder realizar la conexión.

* **API JDBC:** Proporciona un conjunto de clases e interfaces que facilitan la ejecución de consultas de tipo SQL. Además, también se puede hacer gestión de las transacciones y manipular los datos en las bases. Algunas de las clases clave son _‘Connection’_,_ ‘Statement’_ o _‘ResultSet’_


## Documente 2 librerías de Scala que permitan conectarse a una base de datos relacional. En una tabla resuma sus diferencias.

Slick y Doobie son dos de las bibliotecas más utilizadas en Scala para interactuar con bases de datos relacionales.

### Slick

Slick es una biblioteca avanzada de acceso a bases de datos para Scala que permite a los desarrolladores escribir consultas SQL utilizando la sintaxis de Scala. Esta biblioteca se basa en el concepto de Functional Relational Mapping (FRM), lo que significa que combina la programación funcional con el acceso a datos relacionales.

**Características**

* Composición de consultas: Slick permite construir consultas SQL de manera composicional, utilizando las colecciones de Scala.

* Verificación estática: Todas las entidades y consultas son verificadas en tiempo de compilación, lo que ayuda a prevenir errores en tiempo de ejecución.

* Integración con Futures: Permite realizar operaciones asíncronas fácilmente, lo que es útil para aplicaciones que requieren alta concurrencia.

**Ventajas**

* Consulta compleja: Soporta la creación de consultas SQL complejas de manera sencilla y legible.

* Interoperabilidad: Al estar basado en Scala, se integra bien con otras bibliotecas y herramientas del ecosistema Scala.

Desventajas

* Curva de aprendizaje: Puede ser difícil para los nuevos usuarios debido a su enfoque funcional y la necesidad de comprender conceptos avanzados.

* Configuración inicial: Requiere una configuración más extensa en comparación con otras bibliotecas más simples.

### Doobie

Doobie es otra biblioteca para interactuar con bases de datos SQL en Scala, pero se centra más en el uso del paradigma funcional y utiliza el concepto de "cats-effect" para manejar efectos secundarios.

Características

* Manejo de efectos: Utiliza ConnectionIO para manejar operaciones relacionadas con la base de datos, lo que permite un manejo más seguro y limpio de los efectos secundarios.

* Transacciones completas: Soporta transacciones completas, lo que facilita el manejo de operaciones atómicas sobre la base de datos.

Ventajas

* Manejo robusto de errores: Proporciona un buen manejo de errores y tipos, lo que reduce la posibilidad de fallos en tiempo de ejecución.

* Simplicidad en consultas: Las consultas se pueden escribir en un estilo muy declarativo y funcional.

Desventajas

* Dependencia de cats-effect: Requiere conocimientos previos sobre cats-effect, lo que puede ser una barrera para algunos desarrolladores.

* Menor documentación: Aunque está creciendo, su comunidad y documentación son menos extensas en comparación con Slick.


| Librería | Descripción | Ventajas | Desventajas |
|----------|-------------|----------|-------------|
| Slick    | Una biblioteca funcional para trabajar con bases de datos relacionales en Scala. Utiliza un enfoque basado en tipos para construir consultas SQL. | - Soporte para consultas complejas.  <br> - Integración con Futures para programación asíncrona. | - Curva de aprendizaje más pronunciada. |
| Doobie   | Una biblioteca que proporciona un enfoque funcional para interactuar con bases de datos SQL en Scala, utilizando cats-effect. | - Soporte completo para transacciones. <br> - Buen manejo de errores y tipos. | - Requiere conocimientos previos sobre cats-effect. |



## Documentación: Establecer una conexión a una base de datos relacional (MySQL) desde Scala

### Generacion de una base de datos en MySql

1. Crear una base de datos en MySQL

* Para ello se puede usar la siguiente sentencia de sql en mysql:

```sql 
CREATE DATABASE consulta;
```


* Luego para asegurarnos que vamos a trabajar en la base de datos creada usamos lo siguiente:

```sql 
USE consulta; 
```

* Creamos una tabla dentro de la base de datos, esta tabla debe estar definida con sus atributos y del tipo que corresponden

```sql 
DROP TABLE IF EXISTS persona;
CREATE TABLE persona (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50),
    edad INT,
    ciudad VARCHAR(50),
    numero_identidad VARCHAR(50)
);
```

* Insertamos datos para poder trabajar con esos datos como hacer consultas, analizar futuras estadisticas

```sql 
INSERT INTO persona (nombre, edad, ciudad, numero_identidad) VALUES
('Juan Pérez', 28, 'Madrid', '12345678A'),
('Laura Gómez', 34, 'Barcelona', '23456789B'),
('Carlos Sánchez', 45, 'Valencia', '34567890C'),
('Ana Martín', 29, 'Sevilla', '45678901D'),
('Luis Fernández', 38, 'Bilbao', '56789012E'),
('Marta Ruiz', 22, 'Zaragoza', '67890123F'),
('José López', 50, 'Granada', '78901234G'),
('Isabel Díaz', 31, 'Alicante', '89012345H'),
('Pedro García', 40, 'Murcia', '90123456I'),
('Sara Torres', 26, 'Palma de Mallorca', '01234567J');
```

![image](https://github.com/user-attachments/assets/efade4db-976c-41a1-bef4-001d36d155b1)


![image](https://github.com/user-attachments/assets/8e62d966-11c7-4059-ae2b-add939a64b93)

* Para poder ver los datos de nuestra en sql usaremos lo siguiente:

```sql 
SELECT * 
FROM persona;
```

![image](https://github.com/user-attachments/assets/03a8b83d-bcf3-4848-a704-c43f3d4149e1)


### Desde Scala establezca la conexión a la base datos

* Creamos un proyecto de scala y entramos al build.sbt para instalar las dependencias el siguiente código es para hacer el uso de `SLICK` en nuestro código no haremos uso de ese código a excepción de la dependencia: `"mysql" % "mysql-connector-java" % "8.0.33"` y en el build.sbt no se pondra una dependencia

```scala
libraryDependencies ++= Seq(
  "com.typesafe.slick" %% "slick" % "3.3.2", // Versión de Slick
  "com.typesafe.slick" %% "slick-hikaricp" % "3.3.2", // Para el pool de conexiones HikariCP
  "mysql" % "mysql-connector-java" % "8.0.33" // Conector JDBC para MySQL
)
```

![image](https://github.com/user-attachments/assets/b0b2b03b-d5cb-442a-ab4c-875e04fddf76)

* A continuación creamos un objeto de tipo scala en el src/main del proyecto se crea una variable en donde se pone la configuración para hacer la conexión 


```scala
// Parámetros de conexión
  val url = "jdbc:mysql://localhost:3306/consulta" // Nombre de la base de datos: consulta
  val username = "root"
  val password = "camomilla10.@"

  var connection: Connection = null
```

![image](https://github.com/user-attachments/assets/4b2acba5-f380-4f87-9e79-f60b0b247f4e)

* Una vez hecho lo anterior mediante un try-catch hacemos la conexión y procesamos resultados guardando en variables los datos obtenidos de la base de datos y finalmente se imprime   


```scala
import java.sql.{Connection, DriverManager, ResultSet}

object conexionSql extends App {
  // Parámetros de conexión
  val url = "jdbc:mysql://localhost:3306/consulta" // Nombre de la base de datos: consulta
  val username = "root"
  val password = "camomilla10.@"

  var connection: Connection = null

  try {
    // Establecer la conexión
    connection = DriverManager.getConnection(url, username, password)
    println("Conexión exitosa a la base de datos!")

    // Crear un Statement y ejecutar una consulta
    val statement = connection.createStatement()
    val resultSet: ResultSet = statement.executeQuery("SELECT * FROM persona")

    // Procesar los resultados
    while (resultSet.next()) {
      val id = resultSet.getInt("id")
      val nombre = resultSet.getString("nombre")
      val edad = resultSet.getInt("edad")
      val ciudad = resultSet.getString("ciudad")
      val numeroIdentidad = resultSet.getString("numero_identidad")
      println(s"ID: $id, \n\tNombre: $nombre, \n\tEdad: $edad, \n\tCiudad: $ciudad, \n\tNúmero de Identidad: $numeroIdentidad")
      println("o-----------------------------------------------------+")
    }


  } catch {
    case e: Exception => e.printStackTrace()
  } finally {

    // Cerrar la conexión
    if (connection != null) {
      connection.close()
      println("Cerrando conexión...")
    }
  }
  }

}
```



![image](https://github.com/user-attachments/assets/c3c5e2e3-94fb-47c7-90aa-ea23924bc51b)




## BIBLIOGRAFIA

JDBC: conectividad en bases de datos en Java | Tokio School. (s. f.). Tokio School. https://www.tokioschool.com/noticias/jdbc/