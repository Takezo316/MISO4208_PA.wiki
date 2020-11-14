# Habítica

## Descripción

Habitica es una aplicación de código abierto para la gamificación de tareas diarias o de cosas por hacer. En otras palabras, es un administrador de tareas en forma de juego de rol.

Habitica es una aplicación web de autoayuda con mecánicas de juego incluidas para ayudar al jugador a mantenerse motivado para conseguir alcanzar sus objetivos.

El juego tiene la forma de un RPG, en que el jugador recoge elementos como oro y armadura para volverse más fuerte. Las recompensas se consiguen luchando por los objetivos en la vida real. Estos objetivos, en el juego, se clasifican en hábitos, tareas diarias y tareas pendientes. 

En Habítica se pueden encontrar cosas como:

* **Habitos:** Son los hábitos de las personas, pueden ser negativos o positivos. La ejecución de los hábitos tiene repercusiones sobre la salud o estadísticas de tu personaje.
* **Tareas Diarias:** Son tareas organizadas y repetitivas que deben ser llevadas a cabo durante el día, el no realizar las tareas diarias hace perder salud.
* **Pendientes:** Son las tareas que no tienen tiempo limite de realización, completarlas otorga experiencia y no hacen perder salud.
* **Recompensas:** Puedes añadir recompensas por completar tus logros.

## Stack tecnológico:

### Habítica

Habítica cuenta con un desarrollo completamente en JavaScript. 

* **Front-End:** Vue.js
* **Back-End:** Nodejs con Express
* **Base de datos:** MongoDB
* **Ejecución local:** docker-compose

### Stack de pruebas

Se cuenta con 2 computadores

- **Computador 1:**
    * **Modelo del sistema:** HP ProBook 440 G4
    * **Procesador:** Intel(R) Core(TM) i7-7500U CPU @ 2.70GHz, 2904 Mhz, 2 procesadores principales, 4 procesadores lógicos
    * **RAM:** 8GB DDR4
    * **SO:** Microsoft Windows 10 Pro
    * **Tipo de sistema:** Mx64-based PC

- **Computador 2:**
    * **Modelo del sistema:** Generic - Gigabyte H310M S2H
    * **Procesador:** Intel(R) Core(TM) i3-8100 CPU @ 3.60GHz (4 CPUs)
    * **RAM:** 16GB DDR4 2333MHz
    * **SO:** Microsoft Windows 10 Pro
    * **Tipo de sistema:** Mx64-based PC

A nivel de software se hace uso de las siguientes herramientas y librerías:

* Nodejs 12.18.3
* Angular 8
* MySQL 5.7
* express
* cypress
* mocha
* chai
* aws-sdk
* resemblejs
* faker.js
* AWS S3
* AWS SQS

## Presupuesto de pruebas

* **Horas persona:** Se supone una inversión de 6 horas semanales por integrante del equipo al desarrollo y contribución del proyecto, dichas horas incluyen, investigación y lectura sobre las herramientas a usar, exploración de las aplicaciones, codificación y documentación del Sprint para un total de 54 horas de trabajo en el Sprint.

* **Horas Máquina:**  Se cuentan con 100 dólares de presupuesto en AWS repartidos en 2 diferentes cuentas además de la infrastructura local ya mencionada.

## Plan de ejecución

En el actual Sprint se busca agregar a la herramienta de automatización de pruebas VRT y Generación de datos desde el punto de vista de pruebas, La conexión del modelo de base de datos junto con la cola del worker a nivel de infrastructura y disminuir el carry over o deuda técnica generada en el Sprint pasado. 

### Tipos y niveles de pruebas
**Tipo de prueba:** MUTATION
**Nivel de prueba:** Prueba de Sistema  
**Descripción:**  



## Arquitectura


## Modelo de base de datos
Se hace una refactorización de la arquitectura donde finalmente se define el modelo de base de datos

![db_pruebas](https://raw.githubusercontent.com/Takezo316/MISO4208_PA/master/wikifiles/db_pruebas.png)


## Mutation Modelo

![db_mutation](https://raw.githubusercontent.com/Takezo316/MISO4208_PA/master/wikifiles/mutantes/mutation.jpg)
## Ejecución de pruebas

### MUTACIÓN

## Mutantes generados

![datagen](https://raw.githubusercontent.com/Takezo316/MISO4208_PA/master/wikifiles/mutantes/generados.JPG)


![datagen](https://raw.githubusercontent.com/Takezo316/MISO4208_PA/master/wikifiles/mutantes/mutantes.png)


## Mutantes Test

![datagen](https://raw.githubusercontent.com/Takezo316/MISO4208_PA/master/wikifiles/mutantes/testejecutados.png)


![datagen](https://raw.githubusercontent.com/Takezo316/MISO4208_PA/master/wikifiles/mutantes/mutantes1.png)



## Dificultades

* Los dos miembros del equipo se encontraron con dificultades medicas 