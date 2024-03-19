Documentation

# Keyclock
Pour chaque screenshot les address IP sont faite avec 172.17.0.1 ce qui corespond a l'addres IP de docker
![image](https://github.com/CrazyKarpet/cassos/assets/47849716/7067b7e1-55f9-4680-963e-492c794064f6)
VOus pouvez aussi utilisé l'address ip de la machine notament si vous avez docker dans une VM
## Create client
![image](https://github.com/CrazyKarpet/cassos/assets/47849716/3c287840-2e96-4275-a076-9441106c69b6)
![image](https://github.com/CrazyKarpet/cassos/assets/47849716/ed5944ac-475e-4b36-afd2-4f348f4ef57f)
![image](https://github.com/CrazyKarpet/cassos/assets/47849716/89f639a3-7a4b-4f10-9443-93e0f0a675d2)
![image](https://github.com/CrazyKarpet/cassos/assets/47849716/83f43e3e-b115-48b5-9b24-d0009788e61c)
### Change login setting
![image](https://github.com/CrazyKarpet/cassos/assets/47849716/24817eca-243d-41dd-aca2-cfc917db5240)

# Moodle
Login : user 

Password : bitnami

### click on Oauth 2 serverices
![image](https://github.com/CrazyKarpet/cassos/assets/47849716/a372f635-8af4-4913-9de5-405b37b49d75)

### CHose custom
![image](https://github.com/CrazyKarpet/cassos/assets/47849716/8a180b19-621e-423b-b3c0-41f698f9a8c1)

### config client
![image](https://github.com/CrazyKarpet/cassos/assets/47849716/dd3ac60b-aba5-4139-b2b8-a54705eb8ffd)


### copy secret form keyclaok
![image](https://github.com/CrazyKarpet/cassos/assets/47849716/73d82af3-ed24-48a5-bf29-150d1d731562)

### pour "Service base URL" user docker IP or l'ip de la machine qui héberge Docker

### Resolve this issue
![image](https://github.com/CrazyKarpet/cassos/assets/47849716/dda73a9e-2ac8-4c01-9f0e-d061f1077612)
### ALlé sous général ensuite HTTP security et remove l'ip de docker
![image](https://github.com/CrazyKarpet/cassos/assets/47849716/7df67e4f-7b58-4aa6-ab9f-b8f6b2015e87)

### Configure endpoint
![image](https://github.com/CrazyKarpet/cassos/assets/47849716/17ccdaf8-1b8e-4c6a-96db-ee560fe759cc)
### Click on create new endpoint for issue "Keycloak"
![image](https://github.com/CrazyKarpet/cassos/assets/47849716/ca227a3d-91fe-40ca-b3ec-e98b77e29567)

### Faire 3 entrée Adapté les IP en fonction de votre infra
```
Name : authorization_endpoint
URL : https://172.17.0.1:28080/realms/master/protocol/openid-connect/auth

Name : token_endpoint     
URL : https://172.17.0.1:28080/realms/master/protocol/openid-connect/token

Name : userinfo_endpoint     
URL : https://172.17.0.1:28080/realms/master/protocol/openid-connect/userinfo
```

![image](https://github.com/CrazyKarpet/cassos/assets/47849716/2c376a1d-ca04-45e1-96de-b2058b494bb4)

### ça march epas 
peut etre ça mais nsm
![image](https://github.com/CrazyKarpet/cassos/assets/47849716/47896bfe-a800-4641-bf33-3e794aa0d8ea)
