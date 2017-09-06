# Aplicación Web Ghost

![ghost](http://i.imgur.com/BFBj9xz.png)

Hemos seleccionado la herramienta de creación de Blogs conocida como [Ghost], la cual es una alternativa ligera a sitios como [Medium.com] entre otras.

# Características.

## Historias

* Creación de un blog.
* Edición de un Blog.
* Eliminar un Blog.
* Visualizar un blog.
* Filtrado de Blogs.

## Equipo

* Creación de un nuevo usuario que administre el blog.
* Asignación de roles (Autor, Editor, Administrador)
* Perfil de un usuario.
* Editar un usuario.
* Eliminar o suspender a un usuario.

## Suscriptores.

* Crear, eliminar, editar y listar suscriptores.
* Exportar suscriptores (CSV)
* Importar Suscriptores (CSV)

## Tags.

* Creación de tags.
* Edición.
* Eliminación.

## Otras funcionalidades.

* Subir una imagen de una entrada a un blog.
* Subir imagen de perfil de usuario.
* Subir imagen de un Tag.
* Importar post de otra instalación de Ghost.
* Exportar entradas.

# Instalación.

1. Se ha descargado Ghost versión 1.6.2: https://github.com/TryGhost/Ghost/releases la versión 1.7.1 presenta dificultades con las plantillas.

2. Una vez descargado el proyecto se ha ejecutado el comando ```npm install``` el cual descarga todas las dependencias/librerías necesarias para la ejecución de la aplicación.

3. Se debe realizar la migración de la base de datos, en este caso Ghost en modo desarrollo funciona con SqlLite, para realizar la migración se debe instalar el paquete *knex-migrator* de forma global
```npm install -g knex-migrator```

4. Se ejecuta el comando ```knex-migrator reset && knex-migrator init```

![migrate](http://i.imgur.com/twsvd9j.png)

5. Luego de la instalación del anterior paquete se ejecuta el comando ```npm start```, el cual iniciará la aplicación, en este caso en modo desarrollo en el puerto 2368

![runghost](http://i.imgur.com/9UBTQgG.png)

6. Una vez que el servicio está en funcionamiento al acceder al sitio http://localhost:2368/ se solicita crear el usuario que administrará el sistema.

![createuser](http://i.imgur.com/2dkrBjA.png)


# Instalación vía Docker (06 de Septiembre de 2017)

Es posible hacer la instalación de Ghost a través de Docker, siguiente los siguientes pasos:

![Docker](https://github.com/jhrubiano10/pruebas_automaticas/blob/master/images/image_docker.png?raw=true)

1. Instalar Docker en la máquina donde se hará la ejecución: https://www.docker.com/get-docker
2. Una vez instalado Docker, ejecutar el comando: ```docker run -p 2368:2368 --rm ghost```
3. Ingresar a la dirección http://localhost:2368 para visitar el Blog
4. Ingresar a la dirección http://localhost:2368/ghost/ para crear el usuario administrador.

### Siendo:

* ```ghost``` la imagen de la aplicación.
* ```--rm``` flag para indicarle a docker que una vez termine de ejecutar la aplicación, se elimine el contenedor (la imagen persiste)
* ```-p``` indica el puerto donde escuchará la aplicación, siendo el primero el puerto de la máquina host y el segundo el del contenedor, la siguiente ejecución también es válida cambiando el puerto del host ```docker run -p 3001:2368 ghost``` en este caso el acceso sería a través de http://localhost:3001

### Consideraciones:

* Los datos generados al iniciar el contenedor serán eliminados una vez se terminé la ejecución de la aplicación, si se desean persistir deberá asociar un [volumen]
* Una vez se termina la ejecución del contenedor este se eliminará, debido al flag ```--rm``` pero la imagen persistirá, puede consultarse las imágenes existentes a través del comando ```docker images``` si se desea borrar la imagen es posible a través del comando ```docker rmi ghost``` Es posible ver los contenedores que están en ejecución a través de ```docker ps``` y los que estuvieron en ejecución a través de ```docker ps -a```


# Tecnología.

* NodeJS/Express
* SqlLite (Es posible configurar Mysql)
* Mailtrap (como servicio de correo electrónico)
* EmberJS

![tech](http://i.imgur.com/9nrdto1.png)

# Ambiente.

Se ha ejecutado la aplicación en Node versión **7.9** y npm versión **4.2**

[Ghost]:https://github.com/TryGhost/Ghost
[Medium.com]:https://medium.com/
[volumen]:https://docs.docker.com/engine/admin/volumes/volumes/#differences-between--v-and---mount-behavior