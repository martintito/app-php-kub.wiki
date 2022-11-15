# Crear un despliegue apache en AWS en modo imperativo (metodo alterntivo al modo declarativo que tuiliza yaml)

Comando para crear un despliegue basado en la imagen de apache del dockerfile
```bash
kubectl create deployment apache --image=httpd
```

Listar todos los recursos

```bash
kubectl get all
```

![image](https://user-images.githubusercontent.com/11054794/201795591-9c3930f2-5d83-4bc1-a14d-726439d8830d.png)

Crear un servicio externo que me permita acceder desde un browser mi pc al cluster que tenga dentro de AWS

```bash
kubectl expose deployment apache --type=LoadBalancer --port=80
```
![image](https://user-images.githubusercontent.com/11054794/201796073-c75f564c-9cff-4a8b-8a28-c534e9dd9476.png)


