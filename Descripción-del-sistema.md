# Descripción del sistema

Nuestro sistema consiste en una plataforma para realizar votaciones. Esta plataforma ha sido desarrollada usando Django 3.7 y python 3. Esta plataforma nos la dieron a medio hacer alojada en github y hemos tenido que ir implementando diferentes funcionalidades y arreglando todos los bugs y errores que hemos ido encontrando durante el desarrollo y que se han reportado en las issues. Este sistema también cuenta con una base de datos que hemos creado en PostgreSQL.

Al entrar en la web si nos vamos en la url a la dirección `/authentication/` Se nos muestra una pantalla de Bienvenida en la que podemos acceder a otras vistas para iniciar sesión o registrarnos.

Para iniciar sesión podemos usar una cuenta de usuario que tengamos registrada previamente, o simplemente hacer login con una red social de las que tenemos disponibles (reddit, box, facebook, github...). Tenemos disponible un login con telegram, Al usarse esta, deberá introducir su teléfono móvi y aceptar que un bot de telegram configurado por el equipo de Auth le pueda mandar mensajes, tras esto recibirá al móvil una confirmación para hacer login y tendrá que aceptarla.

# Cambios desarrollados para el proyecto

A continuación enumeraremos los cambios que hemos ido haciendo en el proyecto:

1. Creación del modelo **"UserProfile"**.
2. Creación de una vista de inicio.
3. Creación de una vista de inicio de sesión.
4. Creación de una vista para cambiar la contraseña de un usuario.
5. Creación de una vista para cambiar los datos del perfil de un usuario
6. Creación de una cabecera para la aplicación.
7. Internacionalización de nuestras vistas en inglés y español
8. Aplicar **CSS y Bootstrap** a nuestras vistas
9. Permitir iniciar sesión mediante **correo electrónico** en lugar de nombre de usuario.
10. Permitir iniciar sesión mediante redes sociales: Github, Telegram, Google, Box, Reddit y Facebook.
11. Configurar un bot en telegram para el inicio de sesión.
12. No permitir que un usuario pueda registrarse varias veces con diferentes redes sociales.
13. Se ha introducido un captcha que hay que rellenar para poder registrarse.
14. 