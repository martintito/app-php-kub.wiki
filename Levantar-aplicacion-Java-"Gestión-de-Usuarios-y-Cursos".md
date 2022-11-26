Una de las características de Spring Boot es que incluye no solo el framework sino tambien autoconfiguracion, dependencias mas facil de administrar y tambien el servidor Tomcat.

**Crear .jar de la aplicación**

`.\mvnw.cmd clean package`

Saltar los tests

`.\mvnw.cmd clean package -DskipTests`

**levantar el servicio en producción**

`java -jar .\target\msvc-usuarios-0.0.1-SNAPSHOT.jar`

![image](https://user-images.githubusercontent.com/11054794/204072186-e3e470f3-90d6-488b-b534-c47f80858de1.png)

la idea es hacer esto utilizando docker dockerizar la aplicacion, configurar un contenedor mediante una imageny que nos permita pubicar una aplicación.

Detenemos la aplicación con CRTL + C

![image](https://user-images.githubusercontent.com/11054794/204072578-e3820a2e-aaad-469e-b922-c68c14850ad1.png)

# **DOCKERIZAR LA APLICACIÓN**

En el IDE se instala un pluggin para docker

![image](https://user-images.githubusercontent.com/11054794/204072710-7c28cdd4-b669-44f6-9a15-7725a40d2e14.png)

Dockerfile 

![image](https://user-images.githubusercontent.com/11054794/204072961-a08ec2c6-5eed-4018-ada1-813ed6f7613e.png)

Carpeta del jar en mi aplicacion
`./target/msvc-usuarios-0.0.1-SNAPSHOT.jar `
Carpeta en la imagen
`.`

Ejecutar el comando para levantar la aplicación
`ENTRYPOINT ["java", "-jar", "msvc-usuarios-0.0.1-SNAPSHOT.jar"]`

**Creando la imagen**

`docker build .`

![image](https://user-images.githubusercontent.com/11054794/204073083-2751ba17-c243-43ec-8cc6-6b8b19773dde.png)

**Ver la imagen creada**

![image](https://user-images.githubusercontent.com/11054794/204073348-2da53526-0c8f-4121-82db-b755bc25ebeb.png)

**Ejecutar el contenedor**

`docker run 08a131481c78`

![image](https://user-images.githubusercontent.com/11054794/204074443-9d55552b-d779-4133-bfb4-57f406ac30ff.png)


**Ver el contenedor**

`docker ps`

![image](https://user-images.githubusercontent.com/11054794/204074305-b751da4d-7dea-4a89-932f-af7cbf786dd4.png)
