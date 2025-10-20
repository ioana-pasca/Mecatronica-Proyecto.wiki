En esta página de la Wiki estaremos escribiendo el progreso de nuestro proyecto!

# Índice del Proyecto de Robot Kantam

1. [Introducción](#introducción)
2. [Primeros pasos](#primeros-pasos)
3. [Consiguiendo los componentes](#consiguiendo-los-componentes)
4. [Preparando el entorno de desarrollo](#preparando-el-entorno-de-desarrollo)
5. [Probando componentes](#probando-componentes)
6. [Control del robot](#control-del-robot)
7. [Investigación sobre ruedas](#investigación-sobre-ruedas)
8. [Servos para control del robot](#servos-para-control-del-robot)
9. [Avances con el modelado 3D](#avances-con-el-modelado-3d)
10. [Ideas sobre las ruedas](#ideas-sobre-las-ruedas)
11. [Más avances sobre modelado 3D y mecanismos](#más-avances-sobre-modelado-3d-y-mecanismos)
12. [Avances montaje del robot](#avances-montaje-del-robot)
1. [Ideas para el mecanismo del brazo](#ideas-para-el-mecanismo-del-brazo)
1. [Pintando el robot](#pintando-el-robot)
1. [Servo de 180 a 360](#servo-de-180-a-360)
1. [Mecanismo para acceder al interior](#mecanismo-para-acceder-al-interior)
1. [Ultimos avances antes de la presentacion](#ultimos-avances-antes-de-la-presentacion)

# Introducción

Nuestra idea es recrear el robot Kantam de la serie de Shin Chan, aquí dejamos un ejemplo

<p align="center">
    <img src="https://github.com/user-attachments/assets/7bf0731e-1f0b-4644-b036-f476386f6a01" alt="Boceto" width="800">
</p>

Queremos que nuestro robot dispare sus puños, pueda desplazarse y se le iluminen los ojos, probablemente añadamos más cosas, pero de momento esta es la idea principal.

Encontramos el [modelo 3d](https://www.thingiverse.com/thing:4394364) que adaptaremos para poder meterle todos los componentes que creamos necesarios.

# Primeros pasos

Queríamos pensar el mecanismo para poder expulsar los puños y mover el robot, teniendo en cuenta el espacio con el que contamos dentro del robot. Se crearon unos bocetos pensando en lo factible hacerlo. Tomamos como referencia las pistolas de ventosas.

<p align="center">
    <img src="https://github.com/user-attachments/assets/9d7d454e-19ca-42f0-b50d-80947207843d" alt="Boceto" width="400">
</p>

También quisimos ver [videos de referencia](https://www.youtube.com/watch?v=ZgezG_WKf_0) y hasta se ha llegado a comprar una para estudiar el mecanismo más de cerca:

<div style="display: flex; justify-content: center; gap: 10px;">
    <img src="https://github.com/user-attachments/assets/c4e001f2-ffd6-474a-a2b2-5857b53859d7" alt="Imagen 1" width="450">
    <img src="https://github.com/user-attachments/assets/a0f29740-05d9-4ab2-8317-509d41ea4eba" alt="Imagen 2" width="450">
</div>

Con estas cosas miradas llegamos a una idea final que será la que probemos próximamente:

<div style="display: flex; justify-content: center; gap: 10px;">
    <img src="https://github.com/user-attachments/assets/2156acd7-03e2-45ad-a68d-be6859bdf76b" alt="Imagen 1" width="400">
    <img src="https://github.com/user-attachments/assets/b321b277-1ffb-4e3d-b20c-eccf355a4802" alt="Imagen 2" width="400">
</div>

# Consiguiendo los componentes

Para poder tener todos los materiales para nuestra idea, hemos bajado al laboratorio a por dos kits de arduino plus, battery shields y por amazon se han pedido unas esp32. También contamos con más componentes cada uno. En cuanto tengamos todos los materiales iremos probando el funcionamiento de todo.

<p align="center">
    <img src="https://github.com/user-attachments/assets/38f62a53-42a2-4430-b214-ca35336158fd" alt="Boceto" width="500">
</p>

<p align="center">
    <img src="https://github.com/user-attachments/assets/5a52d069-71f4-463c-b408-916bef6d7459" alt="Boceto" width="500">
</p>

# Preparando el entorno de desarrollo

Estuvimos investigando en distintos páginas y vídeos para averiguar si era posible programar la esp32 desde Visual Studio Code, encontramos que la extensión [PlataformIO IDE](https://docs.platformio.org/en/latest/integration/ide/vscode.html?utm_source=vscode&utm_medium=walkthrough&utm_campaign=get-started) nos dejaba hacer esto. Se nos complicó un poquito (unos más que a otros) la instalación del mismo porque tiene muchas dependencias. Algunos enlaces que hemos consultado y que pueden resultar de utilidad son:

1. [Getting Started with ESP32 - Step-By-Step Tutorial](https://www.youtube.com/watch?v=tc3Qnf79Ny8&t=457s)
2. [Standard Toolchain Setup for Linux and macOS](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/linux-macos-setup.html#standard-toolchain-setup-for-linux-and-macos)
3. [Adding User to dialout or uucp on Linux](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/establish-serial-connection.html#adding-user-to-dialout-or-uucp-on-linux)
4. [Install Python Interpreter](https://docs.platformio.org/en/latest/faq/install-python.html#install-python-interpreter)
5. [Programming an ESP32 using VS Code](https://www.reddit.com/r/esp32/comments/1arkw26/programming_an_esp32_using_vs_code/)
6. [PlatformIO IDE for VSCode](https://docs.platformio.org/en/latest/integration/ide/vscode.html?utm_source=vscode&utm_medium=walkthrough&utm_campaign=get-started)
7. [platform-espressif32](https://github.com/platformio/platform-espressif32)

También nos ayudó reiniciar Visual Studio.

Hemos usado [este código de prueba](https://github.com/LiamSaboridoSueiro/Mecatronica-Proyecto/tree/main/Test_code_esp32/Esp32-Hello-World), que está subido al repo, para comprobar su funcionamiento.

# Probando componentes

Estos días hemos estado investigando cómo poner en funcionamiento los servos y el motor (que nos vienen en un kit de arduino que nos dieron en el laboratorio) para comprobar la compatibilidad de los componentes. A parte de esto queríamos ver cuál era el mínimo número de elementos necesarios para que funcionara el robot sin tener que ocupar mucho espacio.

Aquí tenemos el circuito que hemos usado para un motor:

<p align="center">
    <img src="https://github.com/user-attachments/assets/9640abe4-b203-43eb-b641-7b7c71706144" alt="Boceto" width="800">
</p>

Más adelante subiremos videos de las pruebas que estuvimos haciendo.

Como apunte extra las librerías necesarias para el funcionamiento de estos componentes usando PlataformIO IDE se descargan a través de la propia extensión

# Control del robot

Estuvimos pensando en cómo controlar el robot porque hay varias opciones para hacerlo. Barajamos entre una aplicación móvil (bluetooth o wifi) o manejarlo con un mando bluetooth. Buscando código por internet se nos hizo más fácil controlarlo con un mando porque podemos añadir más funcionalidades de manera intuitiva, a parte de que quedaría más como un robot de juguete.

Para conectar el mando de PS4 (o cualquiera de los que acepte la librería que uses) a la ESP32 mediante Bluetooth, usamos la librería [BluePad32](https://github.com/ricardoquesada/bluepad32).

Pasos para realizar la configuración

1. **Instalación de librerías y configuración**:
    - Instalar los gestores de placas para **ESP32** y **BluePad32** en el **Arduino IDE**.
    - Agregar las URLs en las preferencias del IDE para tener acceso a estas librerías.
    - Instalar las placas: **ESP32 de Expressive Systems** y **BluePad32**.

2. **Elegir la placa**:
    - Seleccionar la placa correcta desde el menú de la ESP32, como la **DOIT ESP32 Devkit V1**.

3. **Subir el código de ejemplo**:
    - Utilizar un sketch de ejemplo de **BluePad32** para conectar el controlador.
    - El código tiene tres secciones clave:
        - **dump gamepad**: Muestra en el monitor serie los botones del controlador y sus valores.
        - **process gamepad**: Aquí es donde se puede agregar el código para activar componentes, como motores o LEDs.
        - **setup**: Definir los pines del ESP32 y conectar elementos como servos o LEDs.

4. **Probar y mapear los botones**:
    - Conectar el controlador y abrir el monitor serie para ver los valores que se generan al presionar los botones.
    - Anotar los valores específicos de los botones, joysticks, etc., para asignarlos a las funciones de tu proyecto.

5. **Control de componentes**:
    - Asignar cada botón o joystick del controlador a una acción en el ESP32, como encender un LED o mover un servo.
    - Hacer pruebas para verificar que el controlador y la ESP32 interactúan correctamente.

Nos costó un poco poder controlar los dos motores a la vez porque el cableado es mucho y te puedes perder fácilmente. Después de rehacerlo 5 veces, por lo menos, conseguimos que fueran los dos motores a la vez. Lo hicimos con el controlador L2930D porque era el controlador más pequeño del que disponíamos (tenemos que ahorrar todo el espacio que podamos).

Al final estuvimos unos cuantos días entre motores y mando, pero consiguimos que funionase. Aquí dejamos su funcioanmiento:

https://github.com/user-attachments/assets/70397a37-ff6c-4f93-afae-401b5983fd17

Le añadimos una pila de 9v para que tuviera más potencia el circuito, aunque todavía tenemos que ver cómo vamos a gestionar las baterías dentro del robot. Queremos que se parezca lo máximo posible a la serie, pero que funcione bien y entre todo. Esta es la disposición de las baterías en la serie:

<p align="center">
    <img src="https://github.com/user-attachments/assets/88a39aa0-2c75-4b72-8473-7becf2b2cd09" alt="shinchan_kantam_pila1" width="800">
</p>

<p align="center">
    <img src="https://github.com/user-attachments/assets/00deb407-57b5-4b34-b04e-56c68830f632" alt="shinchan_kantam_pila2" width="800">
</p>

# Investigación sobre ruedas

Los últimos días estuvimos mirando cómo incorporaríamos las ruedas al robot Kantam, ya que tenemos un espacio reducido. Siempre tuvimos en mente que fueran unas rudas de oruga (tipo tanque) que son las más estables siendo ruedas pequeñas. No sabíamos si queríamos impirmir también la base de las ruedas o comprar la goma, estuvimos mirando estos diseños en thingverse:
* [PrintBot Rhino de bq](https://www.thingiverse.com/thing:288663)
* [MR6 - Mini Prototyping Tank Robot de timmiclark](https://www.thingiverse.com/thing:2753227) este fue el primero que vimos con cadenas impresas
* [Rover platform de nahueltaibo](https://www.thingiverse.com/thing:2527319) con solo dos ejes con lado y con cadenas para imprimir
* [Modular Rover Tracks de nahueltaibo](https://www.thingiverse.com/thing:2804287) con un solo motor

Nos quedan estas cosas por hacer:
* adaptar diseño 3d a nuestro robot
* empezar a modificar diseño 3d
* buscar piezas
* comprar piezas
* comprobar voltaje para esp, motores y servos

# Servos para control del robot

La última vez que estuvimos haciendo el sistema de movimiento del robot solo añadimos los motores con control del mando, pero ahora hemos probado los servos.

Nuestra idea con los servos era que sirvieran para el sistema de gatillo del brazo, por lo que solo necesitamos que se mueva un cacho por un botón.

Adjuntataré videos próximamente que se nos olvidó grabarlo.

# Avances con el modelado 3D

Como queríamos empezar a imrpirmir y comprobar los tamaños, cómo encajarían las cosas, etc. Nos metimos de lleno a modificarlo los modelados. Intentamos pasar los modelos a FreeCAD, pero se nos hizo más dificil trabajar con ellos en blender, que al haber tenido una asinatura entera con blender estábamos más familiarizados.

El primer paso fue vaciarlos, que también fue una pelea para hacerlo con la forma del modelo. Al final pudimos vaciar exitósamente todas las piezas. Todavía estamos trabajando en cómo implimentar el mecanismo del gatillo disparador para el puño, tenemos que imprimir y hacer pruebas a ver qué funciona.

Con las piernas igual, tenemos varias ideas ya que queremos mantenernos lo más fiel posible al modelo original, teniendo en cuanta que tiene que ser mucho más grande porque no podemos hacer piezas a medida.

# Ideas sobre las ruedas

La idea que se tuvo al principio fue usar el zapato como cubierta. Esto hace que quede más grande el pie de lo que debería, pero que no se vea el sistema de dentro y pueda parecerse lo máximo posible al robot original. Después de encontrar el modelo de ruedas de oruga con un solo motor tuvimos completamente claro como debía ser el diseño final de la pierna.

<p align="center">
    <img src="https://github.com/user-attachments/assets/5d1dc794-5ade-428e-8765-5d0215da4c8d" alt="idea_rueda" width="500">
</p>

# Más avances sobre modelado 3D y mecanismos

Links de consulta de modelados 3d:
* [ESP32 38Pin Development Board WiFi+Bluetooth Ultra-Low Power Consumption Dual Core](https://grabcad.com/library/esp32-38pin-development-board-wifi-bluetooth-ultra-low-power-consumption-dual-core-1)
* [Protoboard 400 Pts](https://grabcad.com/library/protoboard-400-pts-1)
* [Servo Mount by AlexGale](https://www.thingiverse.com/thing:1679838)

Estos modelados los hemos usado para a la hora de modelar poder tener en cuenta los tamaños de los componentes. De esta manera no hemos tenido que estar tomando medidas y trabajando con medidas para pruebas.

Para el mecanismo del brazo usar el mecanismo de boli de click:
* [click pen mechanism 10 mm diameter 3D print model](https://www.cgtrader.com/3d-print-models/hobby-diy/mechanical-parts/click-pen-mechanism-10-mm-diameter)
* [Mechanical Switch Fidget Click](https://www.printables.com/model/71100-mechanical-switch-fidget-click?lang=en)
* [Ballpoint pen's click mechanism (Latch mechanism V3)](https://www.printables.com/model/695673-ballpoint-pens-click-mechanism-latch-mechanism-v3?lang=en)
* [DIY Push Latch Mechanism 自製反彈器機構 (DIY/3D Printing)](https://www.youtube.com/watch?app=desktop&v=VA7UGVCpcFk&ab_channel=Coffreedom)
* [Print in Place Latch Mechanism | Design for Mass Production 3D Printing](https://www.youtube.com/watch?v=4wRKmcWXEkw&ab_channel=Slant3D)
* [Servo Latch - Geocache Box Servo Latch](https://www.thingiverse.com/thing:4737545/files)
* [Servo Latch by koobysnacks77](https://www.thingiverse.com/thing:2815343/files)
* [Latching Lock for Micro Servo SG90 9G](https://cults3d.com/en/3d-model/tool/latching-lock-for-micro-servo-sg90-9g)
* [Push Latch Mechanism](https://www.printables.com/model/273742-push-latch-mechanism)
* [Push-Push Latch Actuator (aka Strike)](https://www.printables.com/model/567323-push-push-latch-actuator-aka-strike?lang=en)
* [Sistema de liberación de la carga útil](https://cults3d.com/es/modelo-3d/herramientas/payload-release-system?srsltid=AfmBOorPBW1EGLwreJojFDi3BMSgk-mSJnxIo5zzoF-84ucnOPiiYChf)
* [Mecanismo compatible con trinquete y trinquete](https://cults3d.com/es/modelo-3d/variado/ratchet-and-pawl-compliant-mechanism)

# Avances montaje del robot

Estuvimos varias semanas imprimiendo en 3D y testeando modelos. Ya tenemos casi todo el robot completado, nos falta el brazo.

Aquí dejamos algunas fotos del proceso de impresión y prueba.

![image](https://github.com/user-attachments/assets/c36af541-90c0-4aa8-b4ff-d030b4420322)

Lo primero que imprimimos fue una de las piernas, como estábamos aprendiendo a configurar la impresión tardamos 1 día y 17 horas en tenerla impresa. Mientras que la segunda fue un día.

<div style="display: flex; justify-content: center; gap: 10px;">
    <img src="https://github.com/user-attachments/assets/fd8de571-bfb3-43a3-a353-c8e474951b53" alt="carcasa ruedas" width="300">
    <img src="https://github.com/user-attachments/assets/66eee3e4-bb2b-4dcf-a6d2-acb9644ebbf2" alt="partes decorativas" width="300">
</div>

<div style="display: flex; justify-content: center; gap: 10px;">
    <img src="https://github.com/user-attachments/assets/9ac54c5d-209a-4632-9587-6f3da65ca32c" alt="carcasa ruedas" width="300">
    <img src="https://github.com/user-attachments/assets/850a6a61-2224-47ed-9b77-969ffd9099dd" alt="mala impresion ruedas" width="300">
</div>

Para ser nuestra primera vez imprimiendo tuvimos muy pocos problemas, pero si salieron unos cuantos.

<div style="display: flex; justify-content: center; gap: 10px;">
    <img src="https://github.com/user-attachments/assets/51032610-1309-4bbd-a910-4d70fe54eb69" alt="pecho y cabeza" width="300">
    <img src="https://github.com/user-attachments/assets/89afab13-0b59-421e-8cf0-7c1ca3f2d522" alt="practicamente todo el robot menos el mecanimo del brazo" width="300">
</div>

Empezar a ver piezas grandes juntas y ver que solo nos quedaba el brazo fue bastante satisfactorio.

https://github.com/user-attachments/assets/b87dae3d-d6b6-42d4-8f91-a70c405ab8da

https://github.com/user-attachments/assets/165a3f0f-5a6f-487e-b868-c03cfbafd427

También hicimos pruebas con las ruedas montadas

<div style="display: flex; justify-content: center; gap: 10px;">
    <img src="https://github.com/user-attachments/assets/3aa21b2a-3ef5-4edd-83de-664d1f5bd4db" alt="pruebas del destrozo 1" width="300">
    <img src="https://github.com/user-attachments/assets/90277692-8a13-48c9-a143-57ed0a2eaf58" alt="pruebas del destrozo 2" width="300">
</div>

Durante todo el proceso siempre hemos tenido muchas cosas sobre la mesa...

# Ideas para el mecanismo del brazo

Este fue el mayor problema desde que planteamos el proyecto porque no encontramos nada muy parecido a nuestra idea, aun buscando inspiración en otros mecanismos o modelos. EL proceso se puede resumir en esta sucesión de modelos. Explicaremos cada uno de los problemas que nos encontramos y por qué decidimos el modelo final que tenemos (el cual ya es completamente funcional):

<p align="center">
    <img src="https://github.com/user-attachments/assets/baa83c1f-01c2-4632-9f80-702038cd442f" alt="evolucion_brazo" width="800">
</p>

Como se puede ver se empieza por el dos ya que en los primeros días del proyecto ya teníamos una idea que es lo que se intentaba mantener con los siguientes modelos, pero que fue imposible. Añadir que para los primeros modelos nos centramos en añadir todo en el hombro que es un espacio reducido y que nos produjo muchos problemas.

El segundo modelo el problema que tenía era que el servo pudiera mantener toda la fuerza que generaba y que se pudiera apartar de la trayectoria del palo del puño lo suficientemente rápido como para no afectar a lo lejos que pueda llegar. Viendo estos problemas decidimos pensar en otra forma teniendo como inspiración los mecanismos de los bolígrafos.

El problema del tercer modelo era precisamente querer imitar el mecanismo de los bolígrafos ya que las tintas de los bolígrafos no salen disparadas. Buscamos inspiración de las típicas "pistolas" hechas con bolígrafos, pero lo que vimos es que salía disparado con el muelle. Viendo que era un mecanismo demasiado complicado para lo que queríamos y que nos estábamos enfocando demasiado en el hombro decidimos pensar en más partes del brazo.

Lo que no nos gustó del cuarto modelo es que fuera mediante algo físico que requiriera que alguien metiera y sacara un palo en vez de apretar un botón del mando y pudiera ser a distancia. Pero nos estábamos acercando ya que vimos que el antebrazo y la muñeca sí que tenían espacio suficiente para meter un servo. 

<p align="center">
    <img src="https://github.com/user-attachments/assets/8cb008d0-4094-4795-9e2e-73be085dcd4e" alt="idea_rueda" width="500">
</p>

Así llegamos al quinto modelo del brazo, que casi es el final, pero nos dimos cuenta que al hacer dos "caminos" para el sobresaliente del palo del puño la parte del centro, que era la que soportaba toda la fuerza del muelle, se volvía muy endeble. De esta forma llegamos al último modelo en el que solo hay un camino, de esta forma la fuerza que hace el muelle es aguantada por toda la estructura del brazo.

<p align="center">
    <img src="https://github.com/user-attachments/assets/d1e31b35-7dc1-4b78-a989-71019285ce81" alt="idea_rueda" width="500">
</p>

En esta imagen se puede apreciar el problema que comentamos de que era demasiado endeble el trozo de plástico en el que se aguantaba la fuerza del muelle.

En el siguiente video ponemos a prueba la fuerza necesaria para que el servo empuje la pestañita del palo del puño.

https://github.com/user-attachments/assets/4fcbcc78-40a0-4438-a755-6147a35970b9

Este video fue antes de añadir grasa (que tenía por casa para mecanismos) a la parte del brazo donde se aguantaba la pestaña del palo del brazo y a las ruedas, de esta forma el pla no se desgasta tan rápido y va mucho más fluido.

A parte de esto los engranajes que hemos usado son los siguientes:
* [Parametrisches Kegelrad-Paar / Parametric Pair of Bevel Gears by janssen86](https://www.thingiverse.com/thing:1588376)
* [Automotive Differential with Hypoid Gearing, Motorized Model by otvinta3d](https://www.thingiverse.com/thing:2116304)

# Pintando el robot

Desde el principio teníamos pensado pintar el robot de los colores originales, para que quedase más fiel y no teníamos pensado que tardase mucho en hacerse. Casi no lo hacemos pero decidimos que merecía la pena ya que habíamos impreso todo.

<p align="center">
    <img src="https://github.com/user-attachments/assets/98406a70-581a-47c3-bd25-6f2996b6ad90" alt="idea_rueda" width="500">
</p>

Las partes más grandes se pintan con pintura en spray y para las partes más pequeñas o algunos detalles con pintura acrilica.

Como se dijo íbamos a pintar detalles con acrílico y temrinar de pintar partes del brazo. Con ayuda hemos podido ver cómo va quedando junto todo el robot

<p align="center">
    <img src="https://github.com/user-attachments/assets/6752a0e5-5d94-4441-916c-951af6fe3e3e" alt="robot_pintado" width="500">
</p>

Los detalles más pequeños en blanco son repintados o pintados completamente de blanco y el naranja es todo acrílico

# Servo de 180 a 360
A la hora de hacer el movimiento completo del brazo nos encontramos con el problema del espacio. Un motor podría haber sido la solución más fácil por tema de potencia y ensamblaje, pero era demasiado grande. La siguiente solución fue un servo o micro servo, su problema era que solo podían girar 180º. Buscando descubrimos los servos de rotación continua, que podían dar toda la vuelta, el problema es que ya habíamos comprado un servo normal. Más tarde nos dimos cuenta que un servo normal podía convertirse en uno de rotación continua si lo abríamos y le hacíamos unas modificación, así que nos pusimos a probar. 

Dimos con varios vídeos y páginas al respecto:
* [How to Make ANY servo rotate 360° - EASY and FAST](https://www.youtube.com/watch?v=JhHSXCLsN4k&ab_channel=TroyMcMillan)
* [MOD DE ROTACIÓN CONTINUA PARA SERVO CON CONTROL DE VELOCIDADY ROTACION](https://www.youtube.com/watch?v=4Z-j6bUJTQ8&t=171s&ab_channel=H.R.ESYSTEMS)
* [Trucar servo de 180º a 360º rotación continua - Futaba S3003](https://www.youtube.com/watch?v=UKBdr6GrKv8&t=5s&ab_channel=Createc3D)
* [One and Multiple Servo Motor Control with ESP32 - No More Servo Jitter!](https://www.youtube.com/watch?v=U9ZYHRlxTvs&t=33s&ab_channel=Maker101)
* [Tower Pro MG996R Servo](https://www.youtube.com/watch?v=diHYaLvZJBM&ab_channel=Cyber_One)
* [A Step-by-Step Guide To Control 360-degree Servo Motor Using ESP32](https://www.makerguides.com/control-360-degree-servo-motor-using-esp32/)
* [ESP32 - MGR996R](https://esp32io.com/tutorials/esp32-mg996r)
* [POLOLU-2149.pdf](https://www.tme.eu/Document/8953dc44a9a8f0644a8e556e147735e2/POLOLU-2149.pdf)

El que más se parecía al nuestro fue el primero, así que seguí los pasos de este. Lo único que yo no tenía un controlador por lo que ideé un código (linkear código) en el que le iba poniendo por segundos las rotaciones que quería e iba ajustando el potenciómetro.

El resultado final es el siguiente:

https://github.com/user-attachments/assets/a0ed774e-de40-4ac9-988b-fd2af6289bc9

A parte de esto, estos días hemos estado pegando piezas entre sí. La tienda a la que fuimos nos recomendó pegarlo con epoxi, así que hemos estado alternando entre pegamento de contacto, epoxi y silicona caliente. Nos faltaría juntar todo el código y probar todo el robot a la vez.

Debido a las dificultades que hemos tenido para ajustar el potenciómetro del servo, hemos comprado uno de 360. Aún así nos ha dado problemas debido a lo sensible que es el potenciómetro, al mínimo golpe fuerte se descalibra. Por esto no estamos seguros de poder enseñar el movimiento del brazo.

# Mecanismo para acceder al interior

Una vez estábamos empezando a cerrar el cuerpo volvimos a pensar en cómo colocar todo y en cómo accederíamos a los componentes del interior por si necesitamso cambiar cosas.

El primer problema del espacio lo solucionamos metiendo las baterías (portable como normal) en el interior de las piernas, haciendo las piernas extraíbles para poder cargarlas. De esta forma ganábamos muchísimo espacio en el interior del cuerpo.

Para poder acceder a la parte de la placa y demás decidimos hacer que la tapa que va encima del pecho se pueda abrir con una bisagra, así podemos toquetear por dentro sin tener que dejar el pecho abierto (es un problema por los hombros). Para el diseño final, podemos hacer que se abra el pecho si le hacemos un hueco a uno de los lados del pecho, como aparece en el modelo original. También deberíamos hacer todos los huecos bien para colocar las cosas dentro. Otra idea que nos gustaría hacer próximamente sería añadir servos también a la parte del pecho y la cintura para poder apuntar teniendo en cuenta esos movimientos.

El diseño actual es este:

<div style="display: flex; justify-content: center; gap: 10px;">
    <img src="https://github.com/user-attachments/assets/2452c7e1-5c4d-4ee4-8b9a-a3071c462dad" alt="pruebas del destrozo 1" width="300">
    <img src="https://github.com/user-attachments/assets/66807b61-ae76-41f8-8053-e52d41a03dab" alt="pruebas del destrozo 2" width="300">
</div>

Las ideas son las siguientes:

<p align="center">
    <img src="https://github.com/user-attachments/assets/059f2dda-c514-4d1f-8dbb-73337fc8ffde" alt="ideas para robot" width="500">
</p>

A parte de lo de la bisagra tendríamos que añadir una tapa dónde se apoyen las baterías.

# Ultimos avances antes de la presentacion

Ya conseguimos que el servo comprado funcionase perfectamente, el problema es que no tuvimos en cuenta que al ser un servo más grande que le inicialmente pensado necesitaríamos una batería. Por lo que al final nos hemos tenido que resignar a dejar el brazo fijo, y por esto mismo podemos simplemente apoyar el brazo en el engranaje que hemos hecho. De todos modos el código que hemos hecho para calibrarlo y para que funcione hacia adelante y atrás es completamente funcional. Aun así hemos dejado el mecanismo de la cabeza por si acaso en un futuro hacemos más cosas.

A parte de esto le hemos añadido un switch a la batería de 12v (son un poquillo más porque son 3.3 * 4 más o menos) para no tener que andar tapando los cables de la batería por si causaban chispas. También hemos reforzado la soldadura de las mismas.

Estos son los videos finales del robot:

https://github.com/user-attachments/assets/cd0b8e70-e178-4336-b036-f92e3e24208e

https://github.com/user-attachments/assets/74963e08-1285-4aae-b570-7c4b17dc9a58

https://github.com/user-attachments/assets/4dc3d6c1-b06a-4b80-8868-072dac8a94a4

Esta es la última vez que el robot Kantam dispara, porque como se puede apreciar en el video el pla de la muñeca cede junto con todo el mecanismo del interior. Como hemos comentado anteriormente nos esperábaos que esto pudiera pasar debido a que no se ha impreso todo de una pieza y además con un pla bastante endeble. Igualmente en este video se muestra toda la funcionalidad del Kantam, tanto su movimiento como su disparo.

https://github.com/user-attachments/assets/81687602-f731-471a-904c-65a4feb582af