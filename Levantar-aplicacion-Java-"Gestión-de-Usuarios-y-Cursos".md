Una de las características de Spring Boot es que incluye no solo el framework sino tambien autoconfiguracion, dependencias mas facil de administrar y tambien el servidor Tomcat.

**Crear .jar de la aplicación**

`.\mvnw.cmd clean package`

**levantar el servicio en producción**

`java -jar .\target\msvc-usuarios-0.0.1-SNAPSHOT.jar`

![image](https://user-images.githubusercontent.com/11054794/204072186-e3e470f3-90d6-488b-b534-c47f80858de1.png)

la idea es hacer esto utilizando docker dockerizar la aplicacion, configurar un contenedor mediante una imageny que nos permita pubicar una aplicación