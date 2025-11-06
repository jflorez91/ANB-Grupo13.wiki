# Desplegar aplicacion Backend y NGINX

***
## Aplicación backend

###  1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/ANBVideoManageAPI.git
```
* Ingresar al repo creado
```bash
cd ANBVideoManageAPI
```
### 2. Cambiar de rama
* Validar las ramas
```bash
git branch
```
* Cambiar a rama despligue
```bash
git switch despliegue
```
### 3. Desplegar docker compose de la aplpicación
```bash
sudo docker compose up -d --build
```
### 4. Validar que los servicios esten corriendo.
```bash
sudo docker ps -a
```

***
## Aplicación NGINX
### 1. Ingresar a la ruta /ANBVideoManageAPI/aplication/nginx
```bash
cd /ANBVideoManageAPI/aplication/nginx
```
### 2. Crear la red externa (solo una vez, si aún no existe)
```bash
sudo docker network create anb-network
```

### 3. Conecta tu contenedor de API a esa red si aún no lo está
```bash
sudo docker network connect --alias api anb-network <nombre_o_id_contenedor_api>
```
**NOTA:** Para validar el nombre del contenerdor usar el comando Sudo docker ps -a 


### 4. Deplegar el docker compose
* Desdela ruta ANB-Grupo13/aplication/nginx
```bash
sudo docker compose -f ./Docker-compose.nginx.yml -p nginx up -d --build
```
