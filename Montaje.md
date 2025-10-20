# Avances montaje del robot

Estuvimos varias semanas imprimiendo en 3D y testeando modelos. Ya tenemos casi todo el robot completado, nos falta el brazo.

Aquí dejamos algunas fotos del proceso de impresión y prueba.

![image](https://github.com/user-attachments/assets/c36af541-90c0-4aa8-b4ff-d030b4420322)

Para ser nuestra primera vez imprimiendo tuvimos muy pocos problemas, pero si salieron unos cuantos.

<div style="display: flex; justify-content: center; gap: 10px;">
    <img src="https://github.com/user-attachments/assets/51032610-1309-4bbd-a910-4d70fe54eb69" alt="pecho y cabeza" width="300">
    <img src="https://github.com/user-attachments/assets/89afab13-0b59-421e-8cf0-7c1ca3f2d522" alt="practicamente todo el robot menos el mecanimo del brazo" width="300">
</div>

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