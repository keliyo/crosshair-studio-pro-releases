<p align="center">
  <img src="media/v2/portada.svg" width="100%" alt="Crosshair Studio Pro 2.0 · Vista previa del editor de miras para Windows x64">
</p>

<p align="center">
  <strong>Una mira para cada juego.</strong><br>
  Elige entre 81 diseños, combina formas por capas y compara hasta cuatro miras en la misma escena.
</p>

<p align="center">
  <a href="#diseña-tu-mira">Editor</a> &nbsp; · &nbsp;
  <a href="#laboratorio-de-contraste">Laboratorio</a> &nbsp; · &nbsp;
  <a href="#calibración-y-atajos">Calibración</a> &nbsp; · &nbsp;
  <a href="#descargas">Descargas</a>
</p>

[![Inicio de Crosshair Studio Pro 2.0 en tema oscuro. El perfil Competitivo aparece sobre un paisaje nevado, con zoom a 4× y controles de tamaño, color, opacidad y posición.](media/v2/inicio.png)](media/v2/inicio.png)

<p align="center">
  <strong>Vista previa de la 2.0.0-alpha.4</strong> · En desarrollo para Windows 10 y 11 de 64 bits<br>
  <sub>Las seis capturas muestran la nueva interfaz con perfiles de ejemplo. Pulsa una imagen para ampliarla.</sub>
</p>

## Diseña tu mira

En **Inicio**, cambia de perfil y ajusta el tamaño, el color, la opacidad y la posición directamente sobre el lienzo. Usa **1×** para ver el tamaño real o amplía hasta **32×** para revisar el contorno. Cuando termines, **Jugar** activa la mira y oculta el editor.

| Biblioteca | Perfiles |
| :--- | :--- |
| [![Primera página de la colección con 27 de los 81 diseños.](media/v2/coleccion.png)](media/v2/coleccion.png) | [![Nueve perfiles de ejemplo con la mira Clásica seleccionada y las opciones de duplicar, copiar código y exportar.](media/v2/perfiles.png)](media/v2/perfiles.png) |
| Abre **Colección · 81 miras** y elige una miniatura. Hay puntos, diagonales, anillos, cruces y marcos. | Duplica un diseño para probar cambios. Puedes guardar hasta 256 perfiles, marcar favoritos o compartir una mira con **Copiar código**. |

### De una cruz sencilla a un diseño por capas

| Ajusta la forma | Combina capas |
| :--- | :--- |
| [![El perfil Halo sobre el fondo Noche con cuadrícula, selector de color y los controles de diseño.](media/v2/editor.png)](media/v2/editor.png) | [![El perfil Clásica combina una cruz verde con un anillo de 20 píxeles desde el panel Capas.](media/v2/capas.png)](media/v2/capas.png) |
| Elige una de las **16 formas**. Ajusta grosor, separación y rotación. Activa la cuadrícula para comprobar la simetría. | En **Capas**, añade un anillo a la cruz o importa un PNG o SVG. Puedes ordenar y ocultar hasta **32 capas** y exportar el resultado como PNG transparente. |

## Laboratorio de contraste

¿Qué mira se distingue mejor sobre la nieve? En esta escena, la cruz verde con contorno oscuro de **Clásica** alcanza un contraste medio de **3,66∶1**. La cruz blanca de **Competitivo** obtiene **2,89∶1**. Puedes repetir la comparación en tu propio mapa con **Usar captura PNG**.

[![El Laboratorio de contraste compara los perfiles Competitivo, Clásica, Diagonal y Halo sobre la misma montaña y muestra sus mediciones.](media/v2/laboratorio.png)](media/v2/laboratorio.png)

Cambia entre visión estándar, escala de grises y las simulaciones de protanopía, deuteranopía o tritanopía. Las mediciones sirven para comparar diseños. El fondo y el tamaño de la mira también influyen en cómo la percibes.

## Calibración y atajos

En **Mis juegos**, asocia un perfil al ejecutable de cada juego. Studio recuerda la calibración por monitor y resolución. Para ajustarla, abre el **Centro de control**, elige **Calibrar posición** y mueve la mira con las flechas. Pulsa **Enter** para guardar o **Esc** para cancelar.

| Acción | Atajo predeterminado |
| :--- | :--- |
| Abrir el centro de control | <kbd>Ctrl</kbd> + <kbd>Mayús</kbd> + <kbd>F6</kbd> |
| Asignar el perfil al juego activo | <kbd>Ctrl</kbd> + <kbd>Mayús</kbd> + <kbd>F7</kbd> |
| Mostrar u ocultar la mira | <kbd>Ctrl</kbd> + <kbd>Mayús</kbd> + <kbd>F8</kbd> |
| Abrir u ocultar el editor | <kbd>Ctrl</kbd> + <kbd>Mayús</kbd> + <kbd>F9</kbd> |
| Pasar al siguiente perfil | <kbd>Ctrl</kbd> + <kbd>Mayús</kbd> + <kbd>F10</kbd> |
| Centrar la mira | <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Inicio</kbd> |

> [!IMPORTANT]
> Usa la mira en juegos que permitan superposiciones externas. La opción más compatible es **pantalla completa sin bordes**. En pantalla completa exclusiva, Windows puede dejar de presentar la ventana de la mira. [Cómo funcionan las optimizaciones de pantalla completa](https://devblogs.microsoft.com/directx/demystifying-full-screen-optimizations/).

## Descargas

La **2.0** de las capturas está en desarrollo. La descarga pública corresponde a **1.1.0**, con la interfaz anterior. Las nuevas versiones aparecerán en [Releases](https://github.com/keliyo/crosshair-studio-pro-releases/releases).

<p align="center">
  <a href="https://github.com/keliyo/crosshair-studio-pro-releases/releases/download/v1.1.0/Crosshair-Studio-Pro-Setup.exe"><img src="media/v2/descargar.svg" width="280" alt="Descargar Crosshair Studio Pro 1.1.0 estable para Windows"></a>
  &nbsp;
  <a href="https://github.com/keliyo/crosshair-studio-pro-releases/releases"><img src="media/versiones.svg" width="158" alt="Ver todas las versiones"></a>
  &nbsp;
  <a href="https://github.com/keliyo/crosshair-studio-pro-releases/issues/new"><img src="media/ayuda.svg" width="176" alt="Pedir ayuda en GitHub"></a>
</p>

## Preguntas frecuentes

<details>
<summary><strong>¿Studio 2.0 cambia la resolución del escritorio?</strong></summary>

La versión 2.0.0-alpha.4 conserva la configuración del escritorio. **Mis juegos** muestra la última resolución y frecuencia que Windows indicó para el monitor con la mira activa a pantalla completa. El juego puede renderizar a otra resolución.

</details>

<details>
<summary><strong>¿Por qué veo la mira en el escritorio y desaparece en el juego?</strong></summary>

Comprueba que la mira esté activa y que el perfil corresponda al ejecutable del juego. Si has creado asociaciones, la mira solo aparece en los juegos asignados. Si desaparece al cambiar de modo de vídeo, prueba el modo sin bordes. Studio dibuja la mira en una ventana externa y respeta las restricciones de cada juego.

</details>

<details>
<summary><strong>¿Qué archivo debo descargar y cómo lo verifico?</strong></summary>

En la [versión estable](https://github.com/keliyo/crosshair-studio-pro-releases/releases/tag/v1.1.0), elige **Crosshair-Studio-Pro-Setup.exe**. El instalador 1.1.0 carece de firma Authenticode y Windows puede mostrar un aviso de SmartScreen. Compara la huella SHA-256 del archivo con la de `update-v1.txt` de la misma versión. Si difieren, cancela la instalación.

Los archivos «Source code» que genera GitHub contienen los materiales de esta página.

</details>

<details>
<summary><strong>¿Cómo informo de un problema?</strong></summary>

[Abre una incidencia](https://github.com/keliyo/crosshair-studio-pro-releases/issues/new) e indica la versión de Studio, la versión de Windows, la resolución, la frecuencia del monitor y el modo de pantalla. Si ocurre en un juego concreto, incluye su nombre y los pasos para reproducirlo. Oculta cualquier dato personal de las capturas que adjuntes.

</details>
