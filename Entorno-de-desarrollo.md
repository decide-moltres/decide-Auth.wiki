### Sistema Operativo
* Windows 10
* Ubuntu 19.10
* Ubuntu 18.04
* Ubuntu Bash for Windows 1804.2019.521.0
### Base de Datos
* PostgreSQL 10
### Django
* Django 2.0
### Python
* Python 3.0
### Editor de código
* Visual Studio Code 1.41.1

Las dependecias del código vienen definidas en el archivo [requierements.txt](https://github.com/decide-moltres/decide-Auth/blob/master/requirements.txt) del proyecto.
## Instalación del sistema
Una vez nos encontremos en el sistema operativo preferido abrimos Bash for Windows en el caso que usemos Windows 10 y la terminal de Linux si usamos Ubuntu. Para instalar el sistema se seguirán los siguientes pasos:

### 1. Creación de un espació virtual
* apt install python3 python3-pip postgresql -y
* pip3 install virtualenv
* virtualenv myenv
* source myenv/bin/actívate
### 2. Creación del repositorio en local
* mkdir ~/decide-Auth
* cd ~/decide-Auth
* git clone https://github.com/decide-moltres/decide-Auth.git
### 3. Creación de la base de datos
*  sudo -u postgres -h localhost psql -c "create user decide with password 'decide'"
 *  sudo -u postgres -h localhost psql -c "ALTER USER decide CREATEDB"
 *  sudo -u postgres -h localhost psql -c "DROP DATABASE IF EXISTS decide"
 *  sudo -u postgres -h localhost psql -c "create database decide owner 'decide'"

En el caso se no se nos iniciase directamente la base de datos debemos ejecutar lo siguiente:
* sudo apt-get install postgresql

Dentro de la carpeta decide-Auth hacemos 
* pip3 install -r ~/decide-repo/requirements.txt

Dentro de la carpeta de decide hacemos
 * python3 ./manage.py makemigrations
 * python3 ./manage.py migrate
### 4. Creación de un super usuario
 Seguimos dentro de la carpeta decide
 * python3 ./manage.py createsuperuser
### 5. Lanzar servidor
 * python3 ./manage.py runserver
