# Drakengard 2 en español latino

Traducción no oficial de Drakengard 2 para PS2 al español latino. Textos, gráficos y edición Undub. Proyecto desarrollado por Nekochochas.

**PlayStation 2 · USA · SLUS-21373**  
[Ver lanzamientos y descargas](https://github.com/nekochochas-creator/Drakengard-2-Espanol-Latino/releases) · [Informar de un problema](https://github.com/nekochochas-creator/Drakengard-2-Espanol-Latino/issues) · [Canal de Nekochochas](https://www.youtube.com/@nekochochas)

## Elige las voces

Las dos ediciones tienen textos y gráficos en español latino y se probaron en PCSX2. Para cada una necesitas tu propia ISO del disco estadounidense sin modificar.

| Voces | ZIP del parche compacto 1.1 | Tamaño |
| --- | --- | ---: |
| Inglés | `Drakengard2_ES_LATAM_EN_compacto.zip` | 52,07 MiB |
| Japonés (UNDUB) | `Drakengard2_ES_LATAM_UNDUB_compacto.zip` | 1,10 GiB |

Busca el ZIP de tu edición en **Releases → Assets**. Cada parche estará disponible cuando aparezca allí con el nombre de la tabla. Los archivos automáticos *Source code* de GitHub solo contienen el repositorio.

## Cómo jugar

1. Extrae el ZIP completo de una edición. Deja al menos 4 GiB libres para la nueva ISO.
2. Elige uno de estos métodos.
   - **Windows** · Abre `APLICAR.bat` con Python 3.9 o posterior y Tkinter. Selecciona la ISO original y pulsa **Aplicar y verificar**.
   - **Portal de Nekochochas v0.12.2** · En **Drakengard 2 → Ver parches y descargas → Ya tengo el parche**, selecciona la ISO original y el archivo `.xdelta` extraído. Pulsa **Elegir destino y aplicar**.
3. Guarda el resultado con un nombre nuevo. Espera a que termine la verificación y abre esa copia en PCSX2.

**Para cambiar las voces, vuelve a la ISO original.** Cada parche se aplica por separado. Conserva tus partidas y la imagen original.

## Verificación

La ISO base debe medir **4 372 922 368 bytes**. Si la comprobación falla, revisa la región y asegúrate de que la imagen esté intacta. Puedes comparar las huellas en PowerShell con `Get-FileHash -Algorithm SHA256 "archivo"` sustituyendo `archivo` por la ruta correspondiente.

<details>
<summary>Huellas SHA-256 de la ISO original, los paquetes y las dos copias traducidas</summary>

| Archivo | SHA-256 |
| --- | --- |
| ISO estadounidense original | `b3c49703ac3596649b62180fb99c72fe21de114b3786f2db4a5d5eed323d09c1` |
| ZIP EN | `4f2bb7f1b012cc8007b4200fdffdc74fe492391b35947005962e1ab7012b8df7` |
| Parche .xdelta EN | `1367c51b530681b0e9a2eaabc982768511edf4afd30edb9512d5c294d9529b9e` |
| ISO traducida EN | `7e0070ae4dfb050651d2e30f26ac82aaa2c28f270cd10931cd7ee62883011757` |
| ZIP UNDUB | `3e947466a2450535f174a8ab84bea9ea6d00d3903d5dad83ef9e998fc066a1f0` |
| Parche .xdelta UNDUB | `fcf3cfafee29fc35d6d855325bd64b07bc06d09275395f01d1560c87f17fae82` |
| ISO traducida UNDUB | `45241fa76de44e7d2ca0672232a899307dd328e003e5206e3b2d0bbc85122d8a` |

</details>

Si encuentras un error, indica la edición, la versión de PCSX2, la ruta, el capítulo y el verso. Una captura del problema ayuda a localizarlo. Evita adjuntar la ISO o archivos del juego.

DRAKENGARD 2 EN ESPAÑOL LATINO
----------------------------------------
### 🐾 ¿Ya descargaste el parche? Reclama tu premio
Entra a [la guía de Nekochochas](https://nekochochas-c8976.web.app/?premio=d2) y recibe el logro **Paquete recibido** con el fondo **El taller** para tu perfil. Con los tres proyectos ganas el fondo animado **Caja sorpresa**. También hay guías de armas, finales e historias de NieR y Drakengard.
