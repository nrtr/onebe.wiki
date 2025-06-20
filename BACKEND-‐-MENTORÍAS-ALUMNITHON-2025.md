_**Preparar entorno local**_


* Java JDK 17 o superior
* [Visual Studio Code](https://code.visualstudio.com/)
* [Spring Boot CLI o Spring Initializr](https://start.spring.io/)
* Oracle JDBC driver (ojdbc8.jar o superior)
* Oracle 19c en ejecución (puede ser local o remoto)
* [Git](https://git-scm.com/)
* Postman





_**Crear proyecto Spring Boot con Oracle**_

Spring Initializr](https://start.spring.io/)

Parámetros:
Project: Maven
Language: Java
Spring Boot: 3.1+
Group: com.miempresa
Artifact: backend
Dependencies:
Spring Web
Spring Data JPA
Oracle Driver
Spring Boot DevTools (opcional)

Haz clic en "Generate" y descomprime el proyecto en una carpeta local.


<img width="464" alt="image" src="https://github.com/user-attachments/assets/14660eae-4375-46dc-9a4f-8d27765a9d7d" />

<img width="397" alt="image" src="https://github.com/user-attachments/assets/f69e3896-ac10-4ebe-84af-22cb4b347092" />


Generamos ....  Descargamos ....

_**Importar proyecto en VS Code**_


Instala las extensiones:

* Java Extension Pack
* Spring Boot Extension Pack
* Abre la carpeta del proyecto
* .....
* Espera que VS Code descargue dependencias ([Gradle - Groovy](https://start.spring.io/)).




_**Configurar conexión a Base de Datos**_

En el archivo src/main/resources/application.properties

<img width="578" alt="image" src="https://github.com/user-attachments/assets/8eced9b5-5995-4021-88b9-b7d9524e06ae" />




Estructura de archivo de configuración Gradle 



.

`plugins {`
	`id 'java'`
	`id 'org.springframework.boot' version '3.5.2'`
	`id 'io.spring.dependency-management' version '1.1.7'`
`}`

`group = 'com.onebe'`
`version = '0.0.1-SNAPSHOT'`

`java {`
	`toolchain {`
		`languageVersion = JavaLanguageVersion.of(17)`
	    `sourceCompatibility = JavaVersion.VERSION_17`
        `targetCompatibility = JavaVersion.VERSION_17`
	`}`
`}`

`repositories {`
	`mavenCentral()`
`}`

`dependencies {`
	`implementation 'org.springframework.boot:spring-boot-starter-data-jpa'`
	`implementation 'org.springframework.boot:spring-boot-starter-web'`
	`implementation 'jakarta.validation:jakarta.validation-api:3.0.2'`
    `implementation 'org.hibernate.validator:hibernate-validator:8.0.1.Final'`


	`implementation 'org.hibernate.orm:hibernate-core:6.4.4.Final'`
    `implementation 'com.oracle.database.jdbc:ojdbc11:23.7.0.25.01'`

	
	`developmentOnly 'org.springframework.boot:spring-boot-devtools'`
	`runtimeOnly 'com.oracle.database.jdbc:ojdbc11'`
	`testImplementation 'org.springframework.boot:spring-boot-starter-test'`
	`testRuntimeOnly 'org.junit.platform:junit-platform-launcher'`


    `implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.5.0'`


`}`

`tasks.named('test') {`
	`useJUnitPlatform()`
`}`

.




Las clases como en este caso _Usuario_ pertenece al paquete com.onebe.backend.model, que agrupa las clases del modelo las que representan los datos o entidades de la base de datos).


**_Crear una entidad y un CRUD básico_**

src/main/java/com/onebe/backend/model/Cliente.java

Clase representa a la tabla USU_USUARIO en la base de datos. Cada atributo es una columna, y las anotaciones JPA permiten a Java (a través de frameworks como Hibernate o Spring Data JPA) interactuar fácilmente con los registros de esa tabla como si fueran objetos Java.


Atributos y Anotaciones
Cada atributo se corresponde con una columna de la tabla, y está mapeado con anotaciones como:

_@Id:  la llave primaria._

_@GeneratedValue(strategy = GenerationType.IDENTITY): el ID se genera automáticamente en la base de datos con un autoincremento)._

_@Column(name = "USU_NOMBRE1", length = 100): especifica el nombre de la columna en la tabla y la longitud máxima._


**_Getters y Setters_**

Permiten acceder o modificar los atributos. 

public String getNombre1() { return nombre1; }

.

public void setNombre1(String nombre1) { this.nombre1 = nombre1; }



**_Crear el DTO con validaciones_**

Endpoint GET y POST con validación en Spring Boot

Clase anotada con @RestController


Usar @NotBlank, @NotNull, @Size, @Email según el campo.

Validación en campos como usuFechaReg o usuFechaMod porque normalmente son generados por el sistema.

usuClave requiere especial atención en producción (encriptación, seguridad), pero aquí solo validamos tamaño.







