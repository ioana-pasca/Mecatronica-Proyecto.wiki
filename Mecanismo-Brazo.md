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

<p align="center">
    <img src="https://github.com/user-attachments/assets/2156acd7-03e2-45ad-a68d-be6859bdf76b" alt="Imagen 1" width="400">
</p>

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