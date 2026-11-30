[English](View-Modes) · **Español**

# Modos de vista

CyberPaste ofrece dos modos de vista distintos para adaptarse a distintas formas de trabajar. Cambia entre ellos al instante con `Ctrl+M`.

---

## Modo Pantalla Completa

El Modo Pantalla Completa presenta los clips en una cuadrícula adaptable de varias columnas con tarjetas visuales enriquecidas.

### Comportamiento de la ventana
- **Pantalla completa del área de trabajo** — La ventana ocupa todo el área de trabajo del monitor, de modo que las barras de tareas acopladas a cualquier borde siguen visibles y se puede hacer clic en ellas
- **Presentación al ras** — Sin márgenes laterales y con esquinas rectas mientras está llena; se mantiene la transparencia Mica/acrylic
- **Tamaño fijo** — La cuadrícula llena siempre el área de trabajo; la ventana no la puede redimensionar el usuario en el Modo Pantalla Completa y no tiene botón de maximizar
- **Elección de monitor**: Al abrirse, Full usa la preferencia común de posición de General. Inteligente (predeterminado) prioriza el cursor de escritura, después el ratón y por último la ventana activa; Cursor sigue al ratón y Caret prioriza el cursor de escritura y después la ventana activa. Al pasar de Compacto a Full se conserva el monitor de la ventana actual
- **Ocultar al hacer clic fuera** — Con *Ocultar al perder el foco* activado, solo los clics fuera del área de trabajo (barra de tareas, otro monitor u otra app) ocultan la ventana; hacer clic dentro de la cuadrícula la mantiene abierta

### Diseño
- **Cuadrícula adaptable** — Las columnas se ajustan al ancho de la ventana
- **Formato de tarjeta panorámico** — Alterna entre tarjetas estándar y formato panorámico apaisado
- **Escala de zoom**: `Ctrl+Rueda` o `Ctrl+↑` / `Ctrl+↓` ajustan la escala de la cuadrícula (60 %–175 %). Cada paso del teclado cambia la escala en 10 puntos porcentuales; el botón central del porcentaje restablece el 100 %
- **Selección por arrastre con marco**: Haz clic y arrastra desde zonas vacías para seleccionar varias tarjetas y aplicar acciones por lote o borrarlas. Solo se resaltan las tarjetas del conjunto seleccionado, aunque el clip activo anterior quede fuera
- **Navegación 2D** — Las flechas navegan por filas y columnas
- **Desplazamiento vertical**: Los clips se distribuyen en una cuadrícula de varias columnas con desplazamiento vertical

### Panel de detalles de Pantalla Completa
- **Columna integrada**: Se abre junto a la cuadrícula y la desplaza sin tapar las tarjetas.
- **Alternar y selección**: Pulsa `I` para abrirlo o cerrarlo. La selección por arrastre está desactivada dentro del panel.
- **Contenido reactivo**: La vista previa y los metadatos siguen al clip activo. El título muestra su número de ranura y los controles anterior/siguiente navegan entre clips.
- **Selección múltiple**: Muestra el recuento de selección y un icono de tarjetas apiladas, oculta los controles de vista previa y los metadatos de un solo clip, y desactiva **Copiar**. Anclar y Eliminar siguen actuando sobre el clip activo.
- **Zoom persistente e independiente**: La visibilidad del panel y el zoom del texto se restauran entre sesiones, con texto más grande por defecto. El zoom de imagen es independiente, se centra, se ajusta del 100 % al 300 % y permite arrastrar para desplazarse cuando está ampliado.
- **Después de borrar**: El panel permanece abierto después de borrar clips.

### Tarjetas de clip
Cada tarjeta muestra:
- **Vista previa del contenido**: El texto aprovecha el área disponible de la tarjeta y se desvanece al recortarse en el borde inferior. El texto normal respeta los límites de las palabras; las imágenes muestran una miniatura
- **Icono de tipo** — Indicador visual del tipo de contenido
- **Icono de origen y etiqueta de app** — Insignia de la aplicación de la que procede el clip
- **Marca de tiempo** — Cuándo se capturó el clip
- **Número de clip** — Número secuencial de captura
- **Indicador de anclaje** — Insignia visual de los clips anclados

### Vista rápida al pasar el cursor
Pasa el cursor por una tarjeta para ver una vista previa ampliada sin abrir el clip. Activa o desactiva las vistas rápidas con `Ctrl+E`:

- **Imágenes** — Vista previa de alta resolución con metadatos (dimensiones, tamaño de archivo), ampliada hasta 1280×800 px respetando la proporción natural
- **Cuándo aparece el texto**: Solo se abre cuando el texto completo no cabe en la tarjeta, midiendo la fuente, el ajuste de líneas y el espacio disponible reales
- **Texto completo**: Carga el clip completo al pasar el cursor, en lugar de la vista previa abreviada de la lista. El contenido largo aprovecha la altura disponible de la sección de clips; entra en la vista rápida y usa la rueda para seguir leyendo
- **Tipografía**: El texto plano y enriquecido usan Segoe UI, igual que Compacto; el código conserva su fuente monoespaciada
- **Barra de título**: Permanece nítida y fuera del desenfoque de fondo de la vista rápida, tanto en Compacto como en Full
- **Posicionamiento**: El texto comienza en la parte superior de la sección de clips y las imágenes se centran en la tarjeta. Ambos permanecen dentro de la ventana
- **Cerrar**: Las imágenes se ocultan al mover un poco el cursor, incluso sobre la vista previa. El texto permanece abierto al mover el cursor y desplazarse dentro de la vista previa; para cerrarlo, retira el cursor o pulsa Escape
- **Volver a abrir**: Tras cerrar una vista rápida, sal de su tarjeta de origen y vuelve a entrar para verla de nuevo. Pasar entre el contenido, el encabezado y el footer sigue siendo la misma visita
- **Navegación**: Cambiar de carpeta, modificar o limpiar una búsqueda, o alternar entre Compacto y Full cierra la vista rápida y cancela las vistas previas pendientes. Mueve de nuevo el cursor para abrir otra
- No se abre cuando la ventana aparece bajo un cursor que no se ha movido (desde v1.19)

### Ajustes de la cuadrícula
| Opción | Descripción |
|---|---|
| **Escala de cuadrícula** | Nivel de zoom (0,6× – 1,75×, pasos de 0,1, persistente) |
| **Columnas de cuadrícula** | Número de columnas (0 = automático) |
| **Mostrar barra de desplazamiento** | Muestra la barra superpuesta |
| **Mostrar icono de origen** | Icono de la aplicación en las tarjetas |
| **Mostrar hora** | Marca de tiempo de captura en las tarjetas |
| **Mostrar icono de tipo** | Icono del tipo de contenido en las tarjetas |
| **Mostrar número** | Número secuencial en las tarjetas |
| **Filtro de tipo** | Chip de filtro predeterminado |
| **Mostrar HUD** | Visualización de datos en la barra de título |
| **Mostrar vista rápida** | Interruptor de vista rápida (`Ctrl+E`) |

### HUD
Cuando está activado, la barra de título muestra una insignia que rota **pistas de atajos de teclado** (`Ctrl+F`, `Intro`, `Supr`, `Alt+P`, `I`, `Esc`) junto con el **atajo global** configurado.

---

## Modo Compacto

El Modo Compacto ofrece una lista de alta densidad para ver el máximo número de clips.

### Comportamiento de la ventana
- **Panel flotante** — A diferencia del Modo Pantalla Completa, Compacto sigue siendo una ventana redimensionable y libremente colocable (maximizar con `Win+Arriba`), con esquinas redondeadas y posición configurable junto al cursor o al caret

### Diseño
- **Lista de una sola columna** — Máximo de clips visibles a la vez
- **Altura de fila y zoom de densidad** — Altura de fila configurable; `Ctrl+Rueda` alterna dinámicamente la densidad de filas (Pequeño 34 px, Mediano 40 px, Grande 48 px)
- **Altura automática** — La altura de fila se ajusta al contenido

### Navegación por carpetas
Dos estilos de navegación por carpetas:
| Estilo | Descripción |
|---|---|
| **Barra lateral** | Lista vertical de carpetas a la izquierda |
| **Barra horizontal** | Pestañas de carpetas arriba con chevrones de desplazamiento izquierda/derecha y desplazamiento suave con la rueda |

Las tiras de carpetas usan desplazamiento suave con deltas normalizados de línea y página, limitado a los bordes de la lista de carpetas. Los efectos al pasar el cursor y los tooltips se suprimen hasta que termina el desplazamiento.

El pie del Modo Compacto mantiene fijas las indicaciones de Intro para pegar y Esc para ocultar.

- La línea central rota lentamente las pistas de escribir para buscar, flechas de carpeta, vista rápida y zoom de densidad con el mismo texto discreto.
- Cuando hay filtros activos (por tipo o aplicación de origen), el pie muestra insignias combinadas de los filtros activos junto al recuento de clips filtrados.
- El diálogo de confirmación de eliminación segura de carpetas evita pérdidas accidentales.

### Filas de clip
Cada fila muestra:
- **Vista previa del contenido** — Texto de una sola línea o miniatura
- **Icono de tipo** — Indicador compacto del tipo de contenido
- **Icono de origen** — Icono pequeño de la aplicación
- **Marca de tiempo** — Tiempo relativo (p. ej. «hace 2 min») en una columna reservada para que los iconos de tipo y origen sigan alineados
- **Número de clip** — Número secuencial pequeño

### Vista rápida al pasar el cursor

Pasa el cursor por una fila para ver una vista previa ampliada sin abrir el clip. Activa o desactiva las vistas rápidas con `Ctrl+E`:

- **Cuándo aparece el texto**: Solo se abre cuando el texto completo no cabe en la fila de una sola línea. La comprobación usa la fuente y el ancho de texto reales, incluido el espacio que dejan la barra lateral y los iconos de la fila
- **Texto completo**: Carga el clip completo al pasar el cursor, en lugar de la vista previa abreviada de la lista. Los saltos de línea se conservan dentro de la vista rápida
- **Tipografía**: El texto plano y enriquecido usan Segoe UI, igual que las filas y las vistas rápidas de texto de Full; el código conserva su fuente monoespaciada
- **Barra de título**: Permanece nítida y fuera del desenfoque de fondo de la vista rápida, tanto en Compacto como en Full
- **Lectura**: Entra en la vista rápida de texto y usa la rueda para leer contenido largo. Permanece abierta mientras el cursor esté dentro
- **Imágenes**: Muestra una vista previa ampliada. Se cierra al mover un poco el cursor, incluso dentro de la vista previa
- **Cerrar**: Retira el cursor de la vista rápida de texto o pulsa Escape para cerrarla
- **Volver a abrir**: Sal de la fila de origen y vuelve a entrar para mostrar de nuevo la misma vista rápida. Pasar entre la miniatura, el texto y los iconos de acciones dentro de esa fila no la reactiva
- **Navegación**: Cambiar de carpeta, modificar o limpiar una búsqueda, o alternar entre Compacto y Full cierra la vista rápida y cancela las vistas previas pendientes. Mueve de nuevo el cursor para abrir otra

### Ajustes del Modo Compacto
| Opción | Descripción |
|---|---|
| **Altura de fila** | Altura de cada fila de clip |
| **Altura automática** | Ajusta la fila al contenido |
| **Vista rápida activada** | Pasar el cursor para ver el contenido completo (`Ctrl+E`) |
| **Mostrar icono de origen** | Icono de la aplicación en las filas |
| **Mostrar hora** | Marca de tiempo en las filas |
| **Mostrar icono de tipo** | Icono de tipo en las filas |
| **Mostrar número** | Número secuencial en las filas |
| **Mostrar barra de desplazamiento** | Muestra la barra de desplazamiento |
| **Barra lateral plegada** | Plega la barra lateral de carpetas |
| **Diseño de carpetas** | Barra lateral o barra horizontal |

---

## Cambiar entre modos

### Atajo de teclado
Pulsa `Ctrl+M` para alternar entre los modos Pantalla Completa y Compacto.

### Transición morph
El cambio entre vistas anima el redimensionado de la ventana (~200 ms con easing) tras un fondo atenuado que aparece y se desvanece:
- Sin destello de fondo durante la transición
- El cambio de vista ocurre tras el fondo atenuado, sin spinner ni otros elementos en movimiento
- Conserva la consulta de búsqueda y el filtro de tipo

### Persistencia del modo
- El último modo usado se guarda en los ajustes y se restaura al iniciar
- Cada modo de vista conserva sus propios ajustes
- Al cambiar se conservan la consulta de búsqueda y el filtro

---

## Chips de filtro por tipo

Ambos modos admiten filtrado rápido por tipo de contenido:

| Filtro | Descripción |
|---|---|
| **Todos** | Muestra todos los clips |
| **Texto** | Solo clips de texto plano |
| **Código** | Clips de código con resaltado de sintaxis |
| **Imágenes** | Solo clips de imagen |
| **Enlaces** | Solo clips de URL |
| **Archivos** | Solo clips de ruta de archivo |

Haz clic en un chip para filtrar. El chip muestra un recuento en vivo de las coincidencias. Desde v1.19 la fila de chips está centrada en el Modo Pantalla Completa con un control para limpiar el filtro, y también aloja los controles rápidos de zoom, el alternador del panel de detalles y un botón de deshacer.

---

## Navegación

### Navegación por teclado
| Tecla | Acción |
|---|---|
| **↑ ↓** | Navegar por los clips (dirección de la lista) |
| **← →** | Moverse entre tarjetas (Completo) o cambiar de carpeta (Compacto) |
| **Ctrl+← / Ctrl+→** | Cambiar de carpeta en ambos modos. En Compacto, `←` / `→` solos hacen lo mismo |
| **Intro** | Pegar el clip seleccionado |
| **Espacio** | Abrir el menú de acciones del clip seleccionado |
| **I** | Alternar el panel de detalles |
| **RePág / AvPág** | Desplazarse por páginas |
| **Inicio / Fin** | Saltar al primer / último clip |

### Historial de búsqueda
Las búsquedas recientes se abren automáticamente debajo del campo enfocado en Completo y Compacto.
El menú permanece dentro del viewport, permite borrar el historial, navegar con el teclado y cerrarlo al hacer clic fuera, y devuelve el foco a la búsqueda con `Escape`.
En Completo, `Ctrl+H` también revela la búsqueda; en Compacto, alterna el historial directamente.

### Navegación con ratón
- **Clic**: En Full, el encabezado de la tarjeta selecciona el clip. Haz clic en el área central para pegar, o doble clic si así está configurado. Los botones del footer conservan sus acciones; el icono de la app de origen sigue filtrando por app. Compacto respeta su comportamiento de clic configurado
- **Ctrl+Clic** — Alternar selección múltiple (modo por lotes)
- **Mayús+Clic** — Selección de rango (modo por lotes)
- **Clic derecho** — Abrir el menú contextual
- **Rueda de desplazamiento** — Navegar por la lista; **Ctrl+Rueda** amplía la cuadrícula (Modo Pantalla Completa)
