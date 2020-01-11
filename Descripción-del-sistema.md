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

# Explicación de los cambios

### 1. Creación del modelo **"UserProfile"**:

Votación nos solicitó que creasemos el modelo UserProfile, este está relacionado con el modelo del usuario y contiene información extra como el sexo, si pertenece a un partido político, la posición que ocupa dentro de este, a que región pertenece...

### 2. Creación de una vista de inicio.

Se ha creado una vista que le de la bienvenida al usuario nada más entrar en la página.

### 3. Creación de una vista de inicio de sesión.

Se ha creado una vista que te permite acceder a diferentes formas de inicio de sesión dentro de la aplicación.

### 4. Creación de una vista para cambiar la contraseña de un usuario.

Se ha creado una vista que te permite cambiar tu propia contraseña, esta vista es útil cuando te registras con redes sociales, pues al registrarte de esta forma, tu contraseña es un token que el usuario no conoce, y la única forma de volver a iniciar sesión es mediante una red social que comparta el mismo correo.

### 5. Creación de una vista para cambiar los datos del perfil de un usuario

Se ha creado una vista que permite al usaurio cambiar los datos de su perfil, como su nombre de usuario o el correo electrónico.

### 6. Creación de una cabecera para la aplicación.

Se ha creado una cabecera para la aplicación que te lleva al resto de vistas creadas por auth y te muestra el nombre de usuario con el que has iniciado sesión.

