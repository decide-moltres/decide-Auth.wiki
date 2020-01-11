# Instalación del Entorno

Lo primero en el proceso de desarrollo ha consistido en la instalación del entorno. Lo primero es una herramienta para usar Ubuntu, ya sea Ubuntu for Windows o una máquina virtual. Los miembros que optamos por la primera opción acabamos usando la segunda, usando VirtualBox.

Una vez tenemos instalada la máquina virtual, usamos GitHub para el repositorio, gestión de incidencias, documentación...
Procedemos a realizar un fork del proyecto inicial en el cual vamos a trabajar y desplegamos Decide tal y como se vio en las prácticas, y escogemos un IDE para trabajar. Luego, usaremos Heroku para desplegar la aplicación.

# Tareas e incidencias

Cada miembro del equipo hemos tenido asignadas diferentes tareas a lo largo del desarrollo del proyecto. Las tareas podían diferenciarse por tipo (Feature, Configuration...) y cuando trabajábamos en una tarea seguíamos ciertos patrones:
* Cada tarea tenía una rama propia creada a partir de develop en la que se trabajaba.
* Hasta que la tarea no era funcional en la rama propia, no se realizaba el merge a la rama develop.
* Por cada día que se trabajase en la tarea, se debía de hacer como mínimo un commit.
* Los commit debian hacerse de la forma concreta que habíamos determinado.

# Ejemplo de cambio al sistema
## Implementar traducción a otros idiomas (#72)
Una vez decidimos que vamos a realizar esta tarea, lo primero es la creación de la tarea. Decidimos a que miembro se va a asignar en primera instancia y se le asigna una prioridad. A continuación, se procede a crear una rama a partir de develop para trabajar en esa tarea. A partir de ahí, los miembros asignados empiezan a trabajar en esta.

Empezamos a buscar información y a discutir cual es la mejor forma de realizar la tarea. 

![Ejemplo de commit en la tarea](https://i.imgur.com/q5S8rOd.png)

Aquí podemos observar el primer commit realizado en esta tarea. 

Para esta hubo que instalar [get text](https://packages.ubuntu.com/search?keywords=gettext), que tuvimos que añadirlo a el archivo requirements.txt
También se tuvo que hacer una carpeta locale para guardar todas las traducciones. Al usar el comando 
python3 ./manage.py makemessages ~l es, 
se creó el archivo .po para las traducciones a español (El sistema está por defecto en Inglés).

Cada vez que modificábamos este archivo .po con nuevas traducciones era necesario usar el comando 
python3 ./manage.py compilemessages
para que los cambios es reflejasen en la página.

Para la realización de esta tarea, se tuvieron que añadir cosas al archivo general de settings.py entre otros. A continuación se adjunta una captura con código añadido para esta tarea al archivo _Base.html_
![Código](https://i.imgur.com/8ac8YQE.png)

Una vez la tarea es totalmente funcional, se procede a mergear la rama creada a develop para integrarla con el resto del proyecto. Luego, se despliega el proyecto en Heroku y se comprueba su correcto funcionamiento.

Por último, una vez todo funciona, se procede a cerrar la tarea en GitHub.


