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

2. Una vez descargado el proyecto se ha ejecutado el comando ```npm install```, el cual descarga todas las dependencias/librerías necesarias para la ejecución de la aplicación.

3. Se debe realizar la migración de la base de datos, en este caso Ghost en modo desarrollo funciona con SqlLite, para realizar la migración se debe instalar el paquete *knex-migrator* de forma global
```npm install -g knex-migrator````

4. Se ejecuta el comando ```knex-migrator reset && knex-migrator init```

![migrate](http://i.imgur.com/twsvd9j.png)

5. Luego de la instalación del anterior paquete se ejecuta el comando ```npm start```, el cual iniciará la aplicación, en este caso en modo desarrollo en el puerto 2368

![runghost](http://i.imgur.com/9UBTQgG.png)

6. Una vez que el servicio está en funcionamiento al acceder al sitio http://localhost:2368/ se solicita crear el usuario que administrará el sistema.

![createuser](http://i.imgur.com/2dkrBjA.png)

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