# Desplegar aplicaciones worker

***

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
sudo docker compose -f ./worker/Docker-compose.worker.yml -p worker up -d
```