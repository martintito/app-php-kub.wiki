**Ejecutar minikube con virtualbox**

`minikube start --no-vtx-check`

Ver el estatus del minikube

`minikube status`

**Crear un deployment para mysql**

` kubectl create deployment mysql8 --image=mysql:8 --port=3306 --dry-run=client -o yaml > deployment-mysql.yaml`



**Aplicar el deployment creado**

`kubectl apply -f .\deployment-mysql.yaml`


Exponer el deployment mysql

`kubectl expose deployment mysql8 --port=3306 --type=ClusterIP`

Listar los servicios

![image](https://user-images.githubusercontent.com/11054794/204081580-a8944a02-d5f8-4b55-9236-f01c6b98dcfc.png)

Crear servicio de usuarios

`kubectl create deployment msvc-usuarios --image=aguzf/usuarios:latest --port=8001`

Ver los detalles 

![image](https://user-images.githubusercontent.com/11054794/204081815-febfd074-7f99-4bf2-ad4f-b0491d09daa5.png)
