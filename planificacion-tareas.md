### Objetivo: ###

El objetivo del proyecto es la creación de un Gestor de fórmulas ágil dentro de la calculadora de Moodle y crear un entorno de pruebas para testear si dichas fórmulas definidas funcionan correctamente.


### Tareas a realizar: ###

1. Creación de calculadora intuitiva.
1. Creación de entorno de pruebas.
1. Documentación proyecto.


### Fecha de entrega: ###

Para la entrega del proyecto nos hemos fijado la fecha máxima de 8 de Junio.


### Planificación: ###

Para la realización del proyecto tenemos 7 semanas operativas. A continuación vamos a hacer una pequeña planificación de la dedicación que le vamos a dar a cada semana. De momento será bastante general.

*Tarea 1:* Dispondremos de 3 semanas comprendidas del 18 de Abril hasta 8 de Mayo. Creo que es la parte que más casuística y problemas puede llevarme. Ya que es mi "primer contacto" con Moodle. 

*Tarea 2:* Dispondremos de 2 semanas comprendidas entre el 9 y 22 de Mayo.

*Tarea 3:* Dispondremos de 2 semanas comprendidas entre el 23 de Mayo y 5 de Junio. Dejo 4 días de margen para posibles modificaciones o retrasos que puedan existir.


### Mockups: ###

Mockup de la tarea 1:

![image](https://cloud.githubusercontent.com/assets/7501990/15410134/6ae81272-1e18-11e6-8c2c-8dcbe8612e1e.png)


JORDI: 
* Aquí no havíem dit de mirar de poder fer canvis directament sobre la graella de Moodle, via injecció de codi al DOM? 
* Si ja ho contemplaves, és aquest el resultat de la pàgina d'edició individual d'un dels elements (zona principal)? 
* Ja m'agrada el que hi hagi un block amb el llistat de categories i tasques. Però crec que és complicat de visualitzar si tenim una estructura molt llarga (moltes tasques, amb categories, etc)

Mockup de la tarea 2:

![image2](https://cloud.githubusercontent.com/assets/7501990/15410164/9b92d6a0-1e18-11e6-81a1-1522e659aae4.png)

JORDI:
* Crec que aquí hauríem de seguir el model que ja té Moodle per veure les notes d'un usuari: tipus taula 2D, amb activitat/categoria per fila i la nota resultant. Així, el profe podria anar posant notes a les activitats a qualificar i que les notes s'anessin actualitzant automàticament. Aquí aniria perfecte un model REST + AJAX.
