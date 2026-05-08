# Actividad Diseño y arquitectura de despliegue 2, dia 05/05/26

---

## Ejemplo 01:

*Primero creamos la imagen y corremos el contenedor*

*ingresamos al contenedor:*

*Actualizamos SO*

*Instalamos editor de texto VIM dentro del contenedor*

*y editamos el archivo index.html con dicho editor*

*Revisamos el archivo para ver si se realizaron los cambios:*

*Ahora Accedemos desde visual studio code, con la herramienta remote explorer y dev containers:*

*Realizamos los cambios*

---

## Ejemplo 02:



docker run -d --name wordpress-db --mount source=wordpress-db,target=/var/lib/mysql -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=wordpress -e MYSQL_USER=manager -e MYSQL_PASSWORD=secret mariadb:10.3.9  


docker run -d --name wordpress --link wordpress-db:mysql --mount type=bind,source="${PWD}/wordpress",target=/var/www/html -e WORDPRESS_DB_USER=manager -e WORDPRESS_DB_PASSWORD=secret -p 8080:80 wordpress:4.9.8

*Luego de crear ambos contenedores, para mariadb y wordpress*