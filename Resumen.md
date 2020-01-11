#Resumen
Como parte de la evaluación del curso Evolución y Gestión de la Configuración del curso escolar 2019/2020 del grado Ingeniería Informática de Software ofrecido por la Universidad de Sevilla e impartida por Don Prof. Dr. David Benavides Cuevas se ha desarrollado un proyecto de software. 

El proyecto está programado mediante el framework de Python Django, se trata de un sistema de votación electrónico desarrollado por la empresa wadobo. Así mismo, el proyecto está dividido en varios módulos de desarrollo desde los cuales se deben implementar algunos cambios sobre el proyecto base.

El proyecto recibe el nombre de Decide y se trata de un proyecto con fines únicamente educativos, desarrollado para que los estudiantes aprendan a trabajar con git, github y código heredado.

Desde el módulo de autentificación nos hemos encargado de realizar los cambios en el inicio de sesión de usuarios, creando una página que permita el login. Así mismo, se ha diseñado una página de inicio para facilitar al usuario registrarse. Se ha decidido que además de realizar un registro con un formulario de Django se va a permitir el registro mediante redes sociales, tales como Github, Facebook, Box, Telegram y Reddit. Se ha controlado que no puedas registrarte con diferentes redes sociales si compartes el mismo correo. También hemos creado una vista en la que un usuario pueda modificar su perfil y sus datos de inicio de sesión, como la contraseña. Hemos dotado estas vistas de un bonito diseño usando CSS y Bootstrap, además de una traducción a diferentes idiomas.

Junto a todo esto, hemos usado codacy para revisar la calidad del código, travis para lanzar builds y probar nuestra aplicación con cada commit, y finalmente Heroku para desplegar en la nube nuestro proyecto.


## **Integración con otros equipos**

https://github.com/decide-moltres/decide-votacion – Nos integramos con votación al trabajar usando sus cambios recientes en un repositorio compartido, además, nos pidieron hacer unas modificaciones al modelo del usuario para poder realizar votaciones más complejas.

https://github.com/decide-moltres/decide-cabina-angular – Nos integramos con Cabina al trabajar usando sus cambios recientes en un repositorio compartido, además de que usan nuestros métodos de auth con redes sociales en su aplicación con angular.

https://github.com/decide-moltres/decide-visualizacion – Nos integramos con visualización al trabajar usando sus cambios recientes en un repositorio compartido.

https://github.com/decide-moltres/decide-censo – Nos integramos con censo al trabajar usando sus cambios recientes en un repositorio compartido.
