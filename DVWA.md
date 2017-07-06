Ingresar con las credenciales de root mediante SSH al servidor linux

Ingresar a la carpeta de publicación de apache

`cd /var/www/html/`

Descargar DVWA mediante WGET

`wget https://github.com/ethicalhack3r/DVWA/archive/master.zip`

El comando anterior descargará un archivo llamado master.zip en la carpeta de publicación de apache, ahora procedemos a descomprimir el archivo **master.zip** para este proceso instalamos el paquete unzip.

`apt-get install unzip`

Descomprimimos el archivo

`unzip master.zip`

Si listamos los archivos aparecerá algo como esto:

![](https://dvirus.training/wp-content/uploads/2017/07/Selección_587.png)

Renombramos la carpeta DVWA-master

`mv DVWA-master app-vulnerable`

Establecemos los permisos apropiados de apache:

`chown -R  www-data: app-vulnerable/`

Si listamos observaremos que el propietario de las carpetas y su contenido es el usuario www-data
![](https://dvirus.training/wp-content/uploads/2017/07/Selección_588.png)

Ingresamos a la carpeta de configuración de la app-vulnerable

`cd app-vulnerable/config/`

Hacemos una copia del archivo de configuración

`cp config.inc.php.dist config.inc.php`

Editamos el archivo de configuración 

`nano config.inc.php`

Debemos modificar los siguientes parámetros
![](https://dvirus.training/wp-content/uploads/2017/07/Selección_589.png)

1) Motor de base de datos, en este caso dejamos MySQL por defecto
2) Nombre de la base de datos, la crearemos más adelante
3) Usuario de la base de datos, dejamos root por defecto
4) Contraseña de la base de datos, colocamos la contraseña del usuario root de MySQL

Guardamos los cambios (CTRL + O), presionamos enter para confirmar y salimos del archivo (CTRL + X)

Ahora creamos la base de datos, ingresamos al interprete de MySQL:

`mysql -u root -p`

Colocamos la contraseña del usuario root de MySQL, si todo va bien deberíamos ver algo como esto:

![](https://dvirus.training/wp-content/uploads/2017/07/Selección_590.png)

Creamos la base de datos dvwa

`create database dvwa;`

y salimos de la consola de MySQL con el comando exit, estos dos pasos deberían verse algo así:
![](https://dvirus.training/wp-content/uploads/2017/07/Selección_591.png)

Abrimos un navegador web e ingresamos a http://ipdenuestroserver/app-vulnerable, nos debe aparecer el mensaje de bienvenida de DVWA

![](https://dvirus.training/wp-content/uploads/2017/07/Selección_592.png)

ingresamos con usuario dvwa y password dvwa

Al ingresar iniciaremos el proceso de configuración de la aplicación

![](https://dvirus.training/wp-content/uploads/2017/07/Selección_593.png)

Debemos configurar los parámetros que aparecen marcados en rojo para continuar:

Iniciamos con PHP function allow_url_include: 

Editar el archivo de configuración de php

`nano /etc/php5/apache2/php.ini`

Buscar la línea donde está el parámetro allow_url_include y cambiar el valor Off por On, guardar los cambios y salir del archivo:

![](https://dvirus.training/wp-content/uploads/2017/07/Selección_594.png)

Reiniciar el servicio de apache

`/etc/init.d/apache2 restart`

Validar que el punto marcado en rojo esté en color verde y continuar la instalación

![](https://dvirus.training/wp-content/uploads/2017/07/Selección_595.png)

Si todo va bien nos debe redirigir al sitio de autenticación, ingresamos con admin/password
![](https://dvirus.training/wp-content/uploads/2017/07/Selección_596.png)
