**Llamando al codec de audio - Chimp**


La actividad consiste en modificanr el código base proporcionado, este es un juego de una animación de 800x600 pixeles, donde el objeto animado se desplaza a lo largo y ancho de la pantalla y nuestro objetivo es golpearlo. Se deberá cambiar el objeto de animación, es decir, no usar la imagen chimp, en su lugar, sustituirla por otra de 54x79 pixeles. Además se deberan cambiar los efectos sonoros del juego.

Centrandose en la adaptación y personalización de este código para cumplir con los requisitos específicos.

**Herramientas a emplear**

- Lenguaje de programación Python

- Librería de Pytho, Pygame

- Raspberry

**Elementos que garantizan los resultados rsperados**

- Asegurarse de utilizar una imagen PNG o JPG de 54x79 píxeles para el objeto animado

- Archivos de audio WAV (formato compatible con Pygame), para los efectos sonoros

**Metodología**

La metodología se centrará en la adaptación y personalización del código para cumplir con los requisitos deseados.

- Identificar las secciones del código encargadas de cargar la imagen del chimpancé

- Localizar las líneas de código que manejan la carga y reproducción de los efectos de sonido

-  Sustituir las rutas y nombres de los archivos a reemplzar por los nuevos

**Entradas**

- Imagen nueva de 54x79 píxeles

- Archivos de sonido nuevos

**Salidas**

- Programa modificado ejecutándose en Raspberry


**Condiciones de operación del experimento**

- Raspberry Pi con sistema operativo Raspbian

- Python instalado

- Pygame instalado en la Raspberry


**Resultados**

https://github.com/user-attachments/assets/3dcc9023-3ba9-4b85-92d4-0e86ff0518dd

- La ventana se abrió con la resolución correcta

- El nuevo objeto se mostró y se movía por la pantalla

- Los sonidos no se reprodujeron correctamente hasta que se instalo la libreria sudo `apt-get install libsdl2-mixer-2.0-0`

**Errores en la medición**

- Rutas incorrectas
- Formatos no compatibles
- Tamaño incorrecto de la imagen
- Sin audio aparente

**Calibración**

- Revisar las rutas de los archivos
- Verificar los formatos de los archivos
- Instalar la libreria `sudo apt-get install libsdl2-mixer-2.0-0` y hacer uso de audifonos

**Conclusiones**

Es importante saber dónde y cómo modificar las imágenes, sonidos y la lógica de movimiento. Ya que un error común es especificar mal la ruta de las imágenes o sonidos. También es importante asegurarse de que estos estén en formatos que Pygame pueda manejar.

La capacidad de identificar y corregir errores rápidamente es crucial, al igual que familiarizarse con sus funciones básicas para cargar recursos, dibujar y manejar eventos.

Algunas mejoras que se pudieron identificar son las siguientes:

- Animar varios objetos simultáneamente

- Convertirlo en un juego con más objetivos y puntuación

- Explorar técnicas para mejorar el rendimiento en la Raspberry Pi