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



**_Crear una entidad y un CRUD básico_**

src/main/java/com/onebe/backend/model/Cliente.java


