# Descripción del sistema

Nuestro sistema consiste en una plataforma para realizar votaciones. Esta plataforma ha sido desarrollada usando Django 3.7 y python 3. Esta plataforma nos la dieron a medio hacer alojada en github y hemos tenido que ir implementando diferentes funcionalidades y arreglando todos los bugs y errores que hemos ido encontrando durante el desarrollo y que se han reportado en las issues. Este sistema también cuenta con una base de datos que hemos creado en PostgreSQL.

Al entrar en la web si nos vamos en la url a la dirección `/authentication/` Se nos muestra una pantalla de Bienvenida en la que podemos acceder a otras vistas para iniciar sesión o registrarnos.

Para iniciar sesión podemos usar una cuenta de usuario que tengamos registrada previamente, o simplemente hacer login con una red social de las que tenemos disponibles (reddit, box, facebook, github...). Tenemos disponible un login con telegram, Al usarse esta, deberá introducir su teléfono móvi y aceptar que un bot de telegram configurado por el equipo de Auth le pueda mandar mensajes, tras esto recibirá al móvil una confirmación para hacer login y tendrá que aceptarla.