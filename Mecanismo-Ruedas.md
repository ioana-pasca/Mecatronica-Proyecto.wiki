# Primeras Ideas
<p align="center">
    <img src="https://github.com/user-attachments/assets/b321b277-1ffb-4e3d-b20c-eccf355a4802" alt="Imagen 2" width="400">
</p>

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

# Ideas sobre las ruedas

La idea que se tuvo al principio fue usar el zapato como cubierta. Esto hace que quede más grande el pie de lo que debería, pero que no se vea el sistema de dentro y pueda parecerse lo máximo posible al robot original. Después de encontrar el modelo de ruedas de oruga con un solo motor tuvimos completamente claro como debía ser el diseño final de la pierna.

<p align="center">
    <img src="https://github.com/user-attachments/assets/5d1dc794-5ade-428e-8765-5d0215da4c8d" alt="idea_rueda" width="500">
</p>

Lo primero que imprimimos fue una de las piernas, como estábamos aprendiendo a configurar la impresión tardamos 1 día y 17 horas en tenerla impresa. Mientras que la segunda fue un día.

<div style="display: flex; justify-content: center; gap: 10px;">
    <img src="https://github.com/user-attachments/assets/fd8de571-bfb3-43a3-a353-c8e474951b53" alt="carcasa ruedas" width="300">
    <img src="https://github.com/user-attachments/assets/66eee3e4-bb2b-4dcf-a6d2-acb9644ebbf2" alt="partes decorativas" width="300">
</div>

<div style="display: flex; justify-content: center; gap: 10px;">
    <img src="https://github.com/user-attachments/assets/9ac54c5d-209a-4632-9587-6f3da65ca32c" alt="carcasa ruedas" width="300">
    <img src="https://github.com/user-attachments/assets/850a6a61-2224-47ed-9b77-969ffd9099dd" alt="mala impresion ruedas" width="300">
</div>

También hicimos pruebas con las ruedas montadas

<div style="display: flex; justify-content: center; gap: 10px;">
    <img src="https://github.com/user-attachments/assets/90277692-8a13-48c9-a143-57ed0a2eaf58" alt="pruebas del destrozo 2" width="300">
</div>

https://github.com/user-attachments/assets/b87dae3d-d6b6-42d4-8f91-a70c405ab8da

https://github.com/user-attachments/assets/165a3f0f-5a6f-487e-b868-c03cfbafd427