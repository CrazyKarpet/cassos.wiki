### Mise en place de l'infrastructure

#### VM
La VM utilisée pour effectuer ce travail était une Debian 12, si vous avez un Linux comme OS c'est aussi possible de le faire en local sans VM.
##### Paramètres de la VM - Installation

```
Network Adapter : VM Net 7 (NAT)
Réseau : 10.0.0.0/24 
Gateway : 10.0.0.2
[X] Connect host to virtual adapter
[ ] Use local DHCP
```

```
IP : 10.0.0.100 /24
GW : 10.0.0.2
root -> Pa$$w0rd
cpnv -> Pa$$w0rd
```

```
Softwar Selection
Remove everything exept
[x] SSH Server
[x] Standard system utilities
```

#### Docker Install
Source : https://docs.docker.com/engine/install/debian/

```
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```
##### Install Latest Docker Version
```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
##### Test Installation
```
sudo docker run hello-world
```
##### Commandes Docker
```markdown
[Liste les containers actifs]
docker ps
[Lister tout les containers Actifs/Nonactifs]
sudo docker ps -a
[Up / Down Compose en entier]
sudo docker compose up -d
sudo docker compose down -d

[Executer des commandes dans les containers]
docker exec -it <mycontainer> bash
docker exec -it <mycontainer> ip addr
docker exec -it <mycontainer> sh
```
##### Commandes Docker de nettoyage
```markdown
[Stop all containers]
sudo docker stop `sudo docker ps -qa`

[Remove all containers]
sudo docker rm `sudo docker ps -qa`

[Remove all images]
sudo docker rmi -f `sudo docker images -qa `

[Remove all volumes]
sudo docker volume rm $(sudo docker volume ls -q)
sudo docker volume rm $(sudo docker volume ls -qf dangling="true")

[Remove all networks]
sudo docker network rm `sudo docker network ls -q`

[All Remove]
sudo docker stop `sudo docker ps -qa`
sudo docker rm `sudo docker ps -qa`
sudo docker rmi -f `sudo docker images -qa `
sudo docker volume rm $(sudo docker volume ls -q)
sudo docker volume rm $(sudo docker volume ls -qf dangling="true")

> Your installation should now be all fresh and clean.

[The following commands should not output any items:]
sudo docker ps -a
sudo docker images -a
sudo docker volume ls

[The following command show only show the default networks:]
sudo docker network ls
```
#### Git Clone

> Ajouter lien vers GitHub

Depuis la VM Linux
```
git clone https://github.com/CrazyKarpet/cassos.git
```

Ce déplacer dans le dossier cloné puis lancer l'infrastructure
```
sudo docker compose up -d
```

Configurer le keycloak comme dans la documentation et tester

### Sauvegarde et restauration

Grace aux volumes on peut faire docker compose up et down et l'infra est toujours la avec la bonne configuration