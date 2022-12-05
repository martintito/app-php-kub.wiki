Se ha podido identificar esta herramienta de monitoreo:

![image](https://user-images.githubusercontent.com/11054794/205548503-cb866928-a12b-44fa-9611-e321422a2d70.png)

![image](https://user-images.githubusercontent.com/11054794/205549618-770c2ac7-3bf6-4a6c-9839-2b5fbbde9884.png)



![image](https://user-images.githubusercontent.com/11054794/205550491-1bf66216-1672-421c-8f3f-2dbfffd9e5fa.png)

# Para mostrar una lista de todas las métricas disponibles para una instancia (AWS CLI)

`aws cloudwatch list-metrics --namespace AWS/EC2 --dimensions Name=InstanceId,Value=i-1234567890abcdef0`

# Para mostrar una lista de métricas de todas las instancias (AWS CLI)

`aws cloudwatch list-metrics --namespace AWS/EC2 --metric-name CPUUtilization`