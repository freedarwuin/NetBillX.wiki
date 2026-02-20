## Requisitos del Sistema

La mayoría de los servidores web actuales con PHP y MySQL instalados pueden ejecutar NetBillX sin inconvenientes.

Requisitos mínimos

- Linux o Windows OS
- PHP versión 7.4 o superior
- Soporte para PDO y MySQLi
- Librería de imágenes GD2
- Soporte CURL
- MySQL versión 4.1.x o superior

Puede instalarse en dispositivos Raspberry Pi.

El problema con Windows es que es más difícil configurar el cronjob, es mejor Linux.

## Instalación

### Clonación con Git

clona este repositorio o descarga el zip o release

1. Renombra **pages_template** a **pages**
2. Renombra **config.sample.php** a **config.php** y hazlo escribible (chmod 777)
3. Da permisos de escritura a las carpetas **ui/cache/** y **ui/compiled**
4. Abre el navegador y ejecuta la instalación
5. Configura el [cronjob](https://github.com/freedarwuin/NetBillX/wiki/Cron-Jobs) o programador para **system/cron.php**
6. Haz **config.php** no escribible (chmod 644)
7. Ahora ve a [[Getting-Started]]

### Instalación con Composer

Ve al directorio donde deseas instalar
Instala Composer en tu sistema

```bash
# Debian/Ubuntu
sudo apt install composer
# Centos/Redhat
sudo yum install composer
```

instalar en el directorio actual

```bash
composer create-project freedarwuin/NetBillX .
```

instalar en un nuevo directorio

```bash
composer create-project freedarwuin/NetBillX NetBillX
```

### Instalación Manual

1. Descarga el proyecto desde [Master Branch](https://github.com/freedarwuin/NetBillX/archive/refs/heads/master.zip) o desde [Release](https://github.com/freedarwuin/NetBillX/releases)
2. Descomprime y súbelo al servidor
3. Renombra **pages_template** a **pages**
4. Renombra **config.sample.php** a **config.php** y hazlo escribible (chmod 777)
5. Da permisos de escritura a las carpetas **ui/cache/** y **ui/compiled**
6. Abre el navegador y ejecuta la instalación
7. Configura el [cronjob](https://github.com/freedarwuin/NetBillX/wiki/Cron-Jobs) o programador para **system/cron.php**
8. Haz **config.php** no escribible (chmod 644)
9. Ahora ve a [[Getting-Started]]

### Instalación con Docker

Descarga NetBillX, extrae en la carpeta que deseas usar.

Puedes usar Docker Compose, renombra **docker-compose.example.yml** a **docker-compose.yml**, edita según tu configuración.

### o hacerlo manualmente

Abre la terminal, ve a la carpeta de NetBillX y ejecuta este comando dentro de la carpeta.  
Cambia el puerto `8880` según tu necesidad.

```bash
docker run -d -p 8880:80 --name NetBillX -v "$PWD":/var/www/html php:8.2-apache
```

Instalar extensiones PHP

```bash
docker exec NetBillX apt-get update
docker exec NetBillX apt-get install -y --fix-missing apt-utils gnupg cron
docker exec NetBillX echo "deb http://httpredir.debian.org/debian bookworm all" >> /etc/apt/sources.list
docker exec NetBillX echo "deb-src http://httpredir.debian.org/debian bookworm all" >> /etc/apt/sources.list
docker exec NetBillX apt-get update
docker exec NetBillX apt-get install -y zlib1g-dev libzip-dev \
    libpng-dev libjpeg-dev libgif-dev libwebp-dev \
    libfreetype6-dev libjpeg62-turbo-dev libxpm-dev
docker exec NetBillX docker-php-ext-configure gd --enable-gd \
    --with-webp --with-jpeg \
    --with-xpm --with-freetype
docker exec NetBillX docker-php-ext-install json
docker exec NetBillX docker-php-ext-install gd
docker exec NetBillX docker-php-ext-install curl
docker exec NetBillX docker-php-ext-install xml
docker exec NetBillX docker-php-ext-install mbstring
docker exec NetBillX docker-php-ext-install pdo
docker exec NetBillX docker-php-ext-install pdo_mysql
docker exec NetBillX docker-php-ext-install zip
docker exec NetBillX service apache2 reload
```

Configurar Cron

```bash
cat <<EOF | docker exec --interactive NetBillX sh
crontab -l | { cat; echo "0 * * * * cd /var/www/html/system && php cron.php"; } | crontab -
crontab -l | { cat; echo "0 7 * * * cd /var/www/html/system && php cron_reminder.php"; } | crontab -
EOF
```

Para conectar con MySQL en tu host, usa `host.docker.internal` como Mysql Host

## ACTUALIZACIÓN

para versiones antiguas, menores a la versión 6, respalda **system/config.php**, elimina todos los archivos excepto la carpeta **pages**, sube todos los archivos nuevos, coloca **config.php** en la carpeta raíz (no en la carpeta system), ve a la carpeta **/install** y ejecuta Update.

para versión 6 en adelante, solo reemplaza todos los archivos, usando filezilla puedes elegir sobrescribir si el tamaño o la fecha del archivo es diferente.

o ejecuta git pull si usaste git clone

## Página de Login MikroTik

El cliente necesita registrarse en NetBillX, por lo tanto debes agregar un enlace en la página de Login de MikroTik, simplemente agrega este enlace en cualquier parte del Login de MikroTik, cambia el dominio por la IP o dominio de tu servidor.

```html
<a href="http://domain/?nux-mac=$(mac-esc)&nux-ip=$(ip)&nux-router=1" class="btn btn-block btn-success">Register<a>
```

`?nux-mac=$(mac-esc)&nux-ip=$(ip)&nux-router=1` ayudará al usuario a iniciar sesión automáticamente desde el Panel de Usuario.

**net-router** es opcional, revisa el ID del MikroTik en Networks -> Routers, esto hará que el cliente solo vea los planes disponibles para ese Router/Ubicación.