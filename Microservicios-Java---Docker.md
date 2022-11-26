Una de las características de Spring Boot es que incluye no solo el framework sino tambien autoconfiguracion, dependencias mas facil de administrar y tambien el servidor Tomcat.

# Pasos para instanciar la aplicación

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

# **dockerizar la aplicación ' dockerizando Usuarios**

En el IDE se instala un pluggin para docker

![image](https://user-images.githubusercontent.com/11054794/204072710-7c28cdd4-b669-44f6-9a15-7725a40d2e14.png)

Dockerfile 

![image](https://user-images.githubusercontent.com/11054794/204072961-a08ec2c6-5eed-4018-ada1-813ed6f7613e.png)

![image](https://user-images.githubusercontent.com/11054794/204091626-ab42b768-5bc6-4c09-a064-a86674b1a621.png)

![image](https://user-images.githubusercontent.com/11054794/204094656-c677c087-ad0f-46ba-ba94-ce0de60e1fdb.png)


Carpeta del jar en mi aplicacion
`./target/msvc-usuarios-0.0.1-SNAPSHOT.jar `
Carpeta en la imagen
`.`

Ejecutar el comando para levantar la aplicación
`ENTRYPOINT ["java", "-jar", "msvc-usuarios-0.0.1-SNAPSHOT.jar"]`

**Creando la imagen**

`docker build -t usuarios . `

`docker build -t usuarios . -f .\msvc-usuarios\Dockerfile`


![image](https://user-images.githubusercontent.com/11054794/204073083-2751ba17-c243-43ec-8cc6-6b8b19773dde.png)

**Ver la imagen creada**

![image](https://user-images.githubusercontent.com/11054794/204073348-2da53526-0c8f-4121-82db-b755bc25ebeb.png)

**Ejecutar el contenedor**
Levantamos el contenedor en el puerto exterior 8001
`docker run -p 8001:8001 usuarios`

![image](https://user-images.githubusercontent.com/11054794/204074575-2d9c42b5-b2f3-4144-abac-b8fdfa71c056.png)



**Ver el contenedor**

`docker ps`

![image](https://user-images.githubusercontent.com/11054794/204074305-b751da4d-7dea-4a89-932f-af7cbf786dd4.png)




### Dockerizacion de Cursos

![image](https://user-images.githubusercontent.com/11054794/204092445-1a4405a6-fd38-4547-bd9c-9d410f881a6f.png)

**Creando repositorio y enviando imagenes a Docker Hub **
![image](https://user-images.githubusercontent.com/11054794/204093380-21fcc18b-00ac-456a-acc2-218e1092667a.png)


