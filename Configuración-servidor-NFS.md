# Configuración de servidores de almacenamiento compartido NFS

***
## Configuración de servidor principal
### 1. Preparar el sistema
```bash
sudo apt update
```
### 2. Instalación servicios NFS-Kernel-Server
```bash
sudo apt install nfs-kernel-server
```
### 3. Se crea directorio compartidos
```bash
sudo mkdir /var/nfs/storage/processed/ -p
```
```bash
sudo mkdir /var/nfs/storage/uploads/ -p
```
### 4. Se otrogan permisos de usuario
```bash
sudo chown nobody:nogroup /var/nfs/storage/processed/
```
```bash
sudo chown nobody:nogroup /var/nfs/storage/uploads/
```
### 5. Configuracion ruta NFS
```bash
sudo nano /etc/exports
```
### 6. Agregar configuracion y direccionamiento IP

````
# /etc/exports: the access control list for filesystems which may be exported
#               to NFS clients.  See exports(5).
#
# Example for NFSv2 and NFSv3:
# /srv/homes       hostname1(rw,sync,no_subtree_check) hostname2(ro,sync,no_subtree_check)
#
# Example for NFSv4:
# /srv/nfs4        gss/krb5i(rw,sync,fsid=0,crossmnt,no_subtree_check)
# /srv/nfs4/homes  gss/krb5i(rw,sync,no_subtree_check)
#
*[Se agrega ubicacion del directorio compartido] <IP del servidor>(Configuraciones adiciones)
/var/nfs/storage/processed/ 172.31..16.154/20(rw,sync,no_subtree_check)
/var/nfs/storage/uploads/ 172.31..16.154/20(rw,sync,no_subtree_check)
````

### 7. Se exportan las configuraciones.
```bash
sudo exportfs -a
```
### 8. Reiniciar servicios NFS
```bash
sudo systemctl restart nfs-kernel-server
```

***
## Configuración servidor cliente
### 1. Preparar el sistema
```bash
sudo apt update
```
### 2. Instalación servicios NFS-Kernel-Server
```bash
sudo apt install nfs-common
```
### 3. Se crea directorio compartidos
```bash
mkdir /home/ubuntu/storage/uploads/ -p
```
```bash
mkdir /home/ubuntu/storage/processed/ -p
```
* se dan permisos al directorio
```bash
sudo chmod -R 777 /home/ubuntu/storage/
```
### 4. Se modifica archivo fstab
```bash
sudo nano /etc/fstab
```
* se debe agregar la ip de lservidor origen y la ruta donde se estima compartir los documentos.

````
LABEL=cloudimg-rootfs   /        ext4   discard,commit=30,errors=remount-ro     0 1
LABEL=BOOT      /boot   ext4    defaults        0 2
LABEL=UEFI      /boot/efi       vfat    umask=0077      0 1
#<ip destino>:[direcion destino] [direccion servidor cliente] (configuraciones nfs)
10.0.1.211:/var/nfs/storage/processed/ home/ubuntu/storage/processed/ nfs defaults 0 0
10.0.1.211:/var/nfs/storage/uploads/ /home/ubuntu/storage/uploads/ nfs defaults 0 0
````

### 5. Montar los archivos que esten disponbibles en los directorios.
```bash
sudo mount -a
```