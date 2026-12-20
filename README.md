<p align="center">
  <img src="media/portada.svg" width="100%" alt="Crosshair Studio Pro · Diseña tu mira y ajústala píxel a píxel en Windows">
</p>

<p align="center">
  <strong>Elige entre 81 miras o crea la tuya desde cero.</strong><br>
  Compara dos diseños en la misma escena, guarda un perfil para cada juego<br>
  y calibra la posición sin salir de la partida.
</p>

<p align="center">
  <a href="https://github.com/keliyo/crosshair-studio-pro-releases/releases/latest/download/Crosshair-Studio-Pro-Setup.exe"><img src="media/descargar.svg" width="280" alt="Descargar Crosshair Studio Pro para Windows"></a>
  &nbsp;
  <a href="https://github.com/keliyo/crosshair-studio-pro-releases/releases"><img src="media/versiones.svg" width="158" alt="Ver versiones y novedades"></a>
  &nbsp;
  <a href="https://github.com/keliyo/crosshair-studio-pro-releases/issues/new"><img src="media/ayuda.svg" width="176" alt="Pedir ayuda en GitHub"></a>
</p>

<p align="center">
  Windows 10 y 11 · 64 bits · Interfaz en español · <a href="https://github.com/keliyo/crosshair-studio-pro-releases/releases/tag/v1.1.0">Novedades de la versión 1.1</a>
</p>

[![Editor de Crosshair Studio Pro. Mira blanca sobre una montaña, controles de forma y color y vista previa a cuatro aumentos.](media/editor.png)](media/editor.png)

## De la primera prueba a tu propia mira

| Elige una forma | Dale tu estilo |
| :--- | :--- |
| [![Primera página de la colección con 27 diseños de cruces, círculos, puntos y marcos.](media/coleccion.png)](media/coleccion.png) | [![Editor de capas con un anillo sobre la cruz y controles de tamaño, grosor, opacidad y posición.](media/capas.png)](media/capas.png) |
| Abre **Biblioteca → Colección · 81 miras**. Prueba un punto pequeño para apuntar con precisión o una cruz con separación para dejar libre el centro. | En **Editor → Capas**, combina formas o importa un PNG o SVG. Ajusta la posición y la opacidad de cada capa. En las formas también puedes cambiar el color y el grosor. |

### ¿Se distingue tanto en la nieve como en la sombra?

En **Contraste A/B** puedes comparar dos perfiles a tamaño real. En esta escena, el contorno oscuro ayuda a distinguir la mira verde en la nieve. Prueba otra imagen con **Usar captura PNG** y decide qué diseño se ve mejor en tus mapas.

[![Comparación a escala real del perfil Competitivo en blanco y el perfil Clásica en verde con contorno oscuro, sobre la misma montaña.](media/contraste.png)](media/contraste.png)

### Un perfil para cada juego

En **Perfiles**, duplica una mira antes de probar cambios. Puedes conservar la original, compartir el nuevo diseño con **Copiar código** o exportarlo como PNG. Para asociar el perfil seleccionado a un juego, pon el juego en primer plano y pulsa <kbd>Ctrl</kbd> + <kbd>Mayús</kbd> + <kbd>F7</kbd>.

[![Vista de Perfiles con nueve diseños, opciones de duplicar, copiar código y exportar PNG.](media/perfiles.png)](media/perfiles.png)

*Capturas de Crosshair Studio Pro 1.1 con perfiles de ejemplo. Pulsa cualquier imagen para ampliarla.*

## Instala y calibra

1. **[Descarga el instalador para Windows](https://github.com/keliyo/crosshair-studio-pro-releases/releases/latest/download/Crosshair-Studio-Pro-Setup.exe)** y abre `Crosshair-Studio-Pro-Setup.exe`.
2. Elige un diseño en **Biblioteca**. Comprueba el tamaño real con el zoom **1×** y pulsa **Activar overlay**.
3. En el juego, pulsa **Ctrl + Alt + F7**, mueve la mira con **Ctrl + Alt + flechas** y vuelve a pulsar **Ctrl + Alt + F7** para guardar la calibración de esa pantalla y resolución.

> [!IMPORTANT]
> Usa la mira en juegos que permitan superposiciones externas. La opción más compatible es **pantalla completa sin bordes**. En pantalla completa exclusiva, Windows puede dejar de mostrar la mira aunque esté activada. [Cómo funciona la pantalla completa en Windows](https://devblogs.microsoft.com/directx/demystifying-full-screen-optimizations/).

## Atajos de teclado

| Acción | Teclas |
| :--- | :--- |
| Mostrar u ocultar la mira | <kbd>Ctrl</kbd> + <kbd>Mayús</kbd> + <kbd>F8</kbd> |
| Abrir u ocultar el editor | <kbd>Ctrl</kbd> + <kbd>Mayús</kbd> + <kbd>F9</kbd> |
| Pasar al siguiente perfil | <kbd>Ctrl</kbd> + <kbd>Mayús</kbd> + <kbd>F10</kbd> |
| Centrar la mira | <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Inicio</kbd> |
| Guardar y cerrar Studio | <kbd>Ctrl</kbd> + <kbd>Mayús</kbd> + <kbd>F11</kbd> |

## Preguntas frecuentes

<details>
<summary><strong>¿Por qué veo la mira en el escritorio y desaparece en el juego?</strong></summary>

Comprueba que la mira esté activa y que el perfil corresponda al ejecutable del juego. Si has creado asociaciones, la mira solo aparece en los juegos asignados. Si desaparece al cambiar de modo de vídeo, prueba el modo sin bordes. Studio dibuja la mira en una ventana externa y respeta las restricciones de cada juego.

</details>

<details>
<summary><strong>¿Qué ocurre si cambio de monitor o de resolución?</strong></summary>

En **Ajustes** puedes seleccionar el monitor y corregir la posición. Si estrenas una combinación de pantalla y resolución, pulsa **Ctrl + Alt + F7** para iniciar la calibración. Centra la mira con **Ctrl + Alt + Inicio** y repite **Ctrl + Alt + F7** para guardar.

</details>

<details>
<summary><strong>¿Qué archivo debo descargar? ¿Cómo compruebo su procedencia?</strong></summary>

El instalador es **Crosshair-Studio-Pro-Setup.exe**. El archivo `update-v1.txt` contiene la versión y la huella SHA-256 que utiliza el actualizador. Los archivos «Source code» que genera GitHub contienen los materiales de esta página.

La versión 1.1 carece de firma Authenticode y Windows puede mostrar un aviso de SmartScreen. Descarga el instalador desde las [versiones oficiales](https://github.com/keliyo/crosshair-studio-pro-releases/releases). Puedes comparar la huella de tu archivo con la del manifiesto de la misma versión. Si no coinciden, cancela la instalación.

</details>

<details>
<summary><strong>¿Cómo informo de un problema?</strong></summary>

[Abre una incidencia](https://github.com/keliyo/crosshair-studio-pro-releases/issues/new) e indica la versión de Studio, la versión de Windows, la resolución, la frecuencia del monitor y el modo de pantalla. Si ocurre en un juego concreto, incluye su nombre y los pasos para reproducirlo. Oculta cualquier dato personal de las capturas que adjuntes.

</details>

---

<p align="center">
  <a href="https://github.com/keliyo/crosshair-studio-pro-releases/releases/latest/download/Crosshair-Studio-Pro-Setup.exe"><img src="media/descargar.svg" width="280" alt="Descargar la última versión estable de Crosshair Studio Pro"></a><br><br>
  <a href="https://github.com/keliyo/crosshair-studio-pro-releases/releases">Historial de versiones</a> · <a href="https://github.com/keliyo/crosshair-studio-pro-releases/issues">Ayuda e incidencias</a>
</p>
