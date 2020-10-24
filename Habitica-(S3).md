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
**Tipo de prueba:** VRT- Pruebas de GUI  
**Nivel de prueba:** Prueba de Sistema  
**Descripción:** Esta prueba busca detectar cambios de GUI mediante el uso de la librería resemblejs. La idea principal buscar tomar screenshoots del sistema cuando se encuentra en diferentes estados y buscar las diferencias generadas en la GUI. El criterio de aceptación dado a este tipo de prueba es definido a la vista del Tester.  
**Funcionalidades a probar:** Cambio de Avatar, Cambio de Nickname, Selección de habilidades fuertes y débiles, Diarias que vencen, pendientes completadas y recompensas en lista de deseos y personalizadas.  

**Tipo de prueba:** Generación de datos  
**Nivel de prueba:** Prueba de Sistema  
**Descripción:** La prueba busca la creación de contenido con datos falsos de modo que se valide que se puede ingresar cualquier tipo de palabra en los títulos y notas de estas funcionalidades y aún así el contenido se cree.  
**Funcionalidades a probar:** Creación de los 4 tipos de contenidos en Habítica mediante el uso de datos falsos por título y nota.  

**Tipo de prueba:** Random Testing (Carry Over)  
**Nivel de prueba:** Prueba de Sistema  
**Descripción:** La prueba busca generar eventos aleatorios de modo que se pueda llevar la aplicación a un estado donde deje de funcionar, con el fin de encontrar posibles bugs que no cubren otras pruebas.  
**Funcionalidades a probar:** Generación de eventos aleatorios así como la cantidad de los mismos sobre la GUI.  

**Tipo de prueba:** BDD (Carry Over)  
**Nivel de prueba:** Prueba de Integración/Sistema  
**Descripción:** La prueba busca probar funcionalidades del sistema y evaluar el comportamiento del mismo a modo de historia de usuario, de modo que la prueba pueda ser incluso escrita y entendida por cualquier Stakeholder del proyecto, para esto se hace uso de Lenguaje Ubicuo (A nivel de dominio) y se apoya en lenguajes como Gherkin.  
**Funcionalidades a probar:** Registro, Login y Creación de tareas fueron las historias de usuario priorizadas por los testers para validar el sistema.  

## Arquitectura

Se hace una refactorización de la arquitectura donde finalmente se define el modelo de base de datos

![db_pruebas](https://raw.githubusercontent.com/Takezo316/MISO4208_PA/master/wikifiles/db_pruebas.png)

## Ejecución de pruebas

### VRT

Ejecución de la prueba cambio de avatar. Fijarse en el cabello

Antes del cambio

![s1](https://raw.githubusercontent.com/Takezo316/MISO4208_PA/master/wikifiles/s1.png)

Después del cambio

![s2](https://raw.githubusercontent.com/Takezo316/MISO4208_PA/master/wikifiles/s2.png)

Diferencia

![s3](https://raw.githubusercontent.com/Takezo316/MISO4208_PA/master/wikifiles/s3.png)

### Generación de datos

Ejecución de la prueba de creación de hábitos con datos falsos

![datagen](https://raw.githubusercontent.com/Takezo316/MISO4208_PA/master/wikifiles/datagen.png)


## Dificultades

* El tiempo invertido a veces suele ser mas del necesario ya que el conocimiento sobre Nodejs de los integrantes es limitado así como el entendimiento de los diferentes frameworks de pruebas. Por ello, aunque se intenta dejar Cypress como estándar para la ejecución de pruebas a veces se ve limitado en acciones lo que nos fuerza a invertir mas tiempo en investigación.

* Algunas pruebas realizadas sobre el sistema en Sprint pasados se rompieron ya que algunos criterios de selección de componentes cambios, esto puede deberse a que el sistema de Habítica parece tener habilitado i18n.

* Las pruebas de VRT a veces suelen ser no concluyentes debido a que el screenshot generado por Cypress a veces se corre y es tomado en diferentes posiciones del scrollbar, esto hace que al comparar los screenshots con resemblejs resulte en que toda la imagen es diferente.

* Ejecutar eventos y pruebas en cantidades puede desbloquear recompensas o logros, abrir popups etc. Esto afecta la conclusión de las pruebas.

* No se logra la implementación de BDD