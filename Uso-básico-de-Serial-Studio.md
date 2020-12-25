Serial Studio tiene tres secciones principales:

- Panel de visualización de datos
- Panel de dispositivos
- Consola serial

Estos paneles se pueden *habilitar/deshabilitar* utilizando los botones mostrados en la barra de herramientas:

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/toolbar.png?raw=true" width="50%"/>

## Visualización de datos

El visualizador de datos permite observar los datos en tiempo real entregados por el dispositivo serial. Existen tres tipos principales de objetos:

- **Grupos:** muestran los datos recibidos y sus unidades de manera textual
- **Gráficas:** representación gráfica de los datos recibidos y cómo varían en el tiempo
- **Widgets:** representación gráfica de ciertos grupos de información, como acelerómetros, giroscopios y ubicación en un mapa

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/data-visualization.png?raw=true" width="90%"/>

Los grupos de datos y las gráficas pueden ser habilitadas/deshabilitadas utilizando los controles en la barra lateral izquierda. Los widgets pueden ser observados al hacer clic en la pestaña de *Widgets* en la parte superior de la ventana.

## Panel de dispositivos

El panel de dispositivos permite configurar las opciones de conexión y comunicación con el dispositivo serial:

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/device-manager.png?raw=true" width="20%"/>

Cómo se puede observar, en la parte superior de la ventana podemos seleccionar el modo de comunicación que deseamos utilizar. Serial Studio puede procesar la información serial entrante de dos formas:

- El dispositivo serie envía periódicamente una trama de datos JSON completa (modo automático).
- El usuario especifica la estructura JSON en un archivo y el dispositivo serie solo envía datos separados por comas (modo manual).

El modo manual es útil si no desea utilizar una biblioteca JSON en su programa de microcontrolador, o si necesita enviar grandes cantidades de información. En cambio, el modo automático es útil en proyectos más simples o cuando el programa microcontrolador utilizado ya hace uso de una biblioteca de JSON para procesar datos.

## Consola

Finalmente, la consola muestra los datos recibidos tal y como son leídos por el puerto serial. En caso de que lo requiere, usted puede escribir y mandar commandos al dispositivo serial si es necesario.

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/console.png?raw=true" width="90%"/>

La consola puede ser útil para depurar errores o fallas de comunicación entre Serial Studio y el dispositivo serial.
