# Paso a paso de Instalación de Docker y Docker compose en un servidor 

***

## 1. Preparar el sistema
```bash
sudo apt update
```
```bash
sudo apt install -y ca-certificates curl gnupg
```
## 2. Agregar repositorio oficial de Docker en el servidor
* Crear directorio de llaves y descargar la GPG:
```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/$(. /etc/os-release; echo $ID)/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```
* Agregar el repositorio estable
```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/$(. /etc/os-release; echo $ID) \
  $(. /etc/os-release; echo $VERSION_CODENAME) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
## 3. Instalar Docker Engie
```bash
sudo apt update
```
```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```