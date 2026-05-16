# Actividad Diseño y arquitectura de despliegue 2 
### Fecha 05/05/26

---

## Ejemplo 01:

## *Primero creamos la imagen y corremos el contenedor*
<br>

<img width="max" height="max" alt="image" src="https://github.com/user-attachments/assets/161bb50f-ab6f-4078-b2d2-81fc60d0d3f3" />
<br><br><br>

<img width="max" height="max" alt="image" src="https://github.com/user-attachments/assets/491e0889-78af-4704-b2c3-e48448c6c92d" />
<br><br><br>


## *ingresamos al contenedor:*
<br>
<img width="max" height="max" alt="image" src="https://github.com/user-attachments/assets/4e5327ee-7cc3-4071-a6cf-847fba28f77e" />
<br><br><br>

## *Actualizamos listado de paquetes del SO del contenedor*
<br>
<img width="max" height="max" alt="image" src="https://github.com/user-attachments/assets/1ff6d2d2-dfe5-40e1-b831-dcb4672ba62d" />
<br><br><br>

## *Instalamos editor de texto VIM dentro del contenedor*
<br>
<img width="max" height="max" alt="image" src="https://github.com/user-attachments/assets/15eecb43-83d2-44a3-94d2-aa43dec3bdca" />
<br><br><br>

## *y editamos el archivo index.html con dicho editor*
<br>
<img width="max" height="max" alt="image" src="https://github.com/user-attachments/assets/ab8c15c5-0088-4a81-84de-9f1f8b05ddd7" />
<br><br><br>
<img width="max" height="max" alt="image" src="https://github.com/user-attachments/assets/c9394d69-3af3-4680-8cce-d97b3ef6242f" />
<br><br><br>

## *Revisamos el archivo para ver si se realizaron los cambios:*
<br>
<img width="max" height="max" alt="image" src="https://github.com/user-attachments/assets/8210da9c-acb9-481a-b0ca-7b01b6eb9dba" />
<br><br><br>
<img width="max" height="max" alt="image" src="https://github.com/user-attachments/assets/609215cd-b325-457a-a77d-b0bb2497c790" />
<br><br><br>


## *Ahora Accedemos desde visual studio code, con la herramienta remote explorer y dev containers:*
<br>
<img width="max" height="max" alt="image" src="https://github.com/user-attachments/assets/fad42c56-8272-478e-a888-2519ca11669e" />
<br><br><br>

## *Realizamos los cambios*
<br>
<img width="max" height="max" alt="image" src="https://github.com/user-attachments/assets/1806ef9e-6166-4da1-b0d1-2d2c567b36f7" />
<br><br><br>


---

## Ejemplo 02:

<img width="max" height="max" alt="image" src="https://github.com/user-attachments/assets/a884bec2-3459-4ea5-8c68-7c9542e96385" />
<br><br><br>

```
docker run -d --name wordpress-db --mount source=wordpress-db,target=/var/lib/mysql -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=wordpress -e MYSQL_USER=manager -e MYSQL_PASSWORD=secret mariadb:10.3.9

```

<img width="max" height="max" alt="image" src="https://github.com/user-attachments/assets/d6ffdab2-6bbb-4bf4-9e45-35e24c29b489" />
<br><br><br>

```

docker run -d --name wordpress --link wordpress-db:mysql --mount type=bind,source="${PWD}/wordpress",target=/var/www/html -e WORDPRESS_DB_USER=manager -e WORDPRESS_DB_PASSWORD=secret -p 8080:80 wordpress:4.9.8

```

## *Luego de crear ambos contenedores, para mariadb y wordpress*
<br>
<img width="max" height="max" alt="image" src="https://github.com/user-attachments/assets/4f1587b8-1af1-4a7f-b383-a282f8fcec4e" />
<br><br><br>

----------------------------------------------------------------------------------------------------------------------------------------------------------------


## Ejemplo 03:
_¿que inconvenientes trae correr scripts de S.O?_

_Primero que el script simplemente puede fallar , en el mejor de los casos, y en el peor se puede romper algo. La portabilidad es un problema importante ya que cada S.O tiene su sintaxis correspondiente en lo que a terminal se refiere, sistema de archivos, variables de entorno, permisos y seguridad. aunque tambien existen herramientas que nos permiten correr scripts de linux en Windows y viceversa._
