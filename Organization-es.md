[English](Organization) · **Español**

# Organización

CyberPaste ofrece herramientas de organización para gestionar tu historial del portapapeles: carpetas, anclaje, gestión por lotes y ordenación flexible.

---

## Carpetas

### Crear carpetas
1. Haz clic en el botón **Nueva carpeta** de la barra lateral o de la barra de carpetas
2. Escribe un nombre de carpeta
3. La carpeta aparece en la lista de carpetas

### Gestionar carpetas
| Acción | Descripción |
|---|---|
| **Renombrar** | Menú contextual de la carpeta → Renombrar |
| **Eliminar** | Menú contextual de la carpeta → Eliminar |
| **Reordenar** | Arrastra las carpetas dentro de la lista (suelta antes/después de otra carpeta) |

### Asignar clips a carpetas
- **Arrastrar y soltar** — Arrastra clips sobre una carpeta
- **Menú contextual** — Clic derecho en el clip → Mover a carpeta
- **Mover en lote** — Selecciona varios clips → Mover a carpeta

### Navegación por carpetas
- Haz clic en una carpeta para filtrar los clips de esa carpeta
- **Portapapeles principal** muestra todo, independientemente de la carpeta
- Los contadores muestran el número de clips por carpeta

---

## Anclar clips

Los clips anclados permanecen al principio de la lista para acceder rápido a ellos:
- Pulsa `Alt+P` para anclar/desanclar el clip seleccionado
- Clic derecho en el clip → Anclar/Desanclar
- Los clips anclados muestran una insignia de anclaje
- El clip más reciente no se puede anclar (ya está al principio)

### Comportamiento del anclaje
- Los clips anclados aparecen siempre primero en la lista
- Los clips anclados nunca se eliminan automáticamente por los límites de retención
- Orden: primero los clips anclados y después el resto por antigüedad
- **Mover al principio** en el Portapapeles principal con un clip no anclado también lo copia de vuelta al portapapeles activo

> ℹ️ CyberPaste no tiene una función de «favoritos» independiente; anclar es la forma de tener clips a mano.

---

## Gestión por lotes

### Selección múltiple
Selecciona varios clips para operaciones por lotes:

| Método | Descripción |
|---|---|
| **Ctrl+Clic** | Alterna la selección individual de un clip |
| **Mayús+Clic** | Selecciona un rango desde el último seleccionado |
| **Ctrl+A** | Selecciona todos los clips visibles |

### Acciones por lote
La barra de acciones por lote aparece con el recuento de selección («N clips seleccionados»):

| Acción | Modo Pantalla Completa | Modo Compacto |
|---|---|---|
| **Mover a carpeta** | ✅ | ✅ |
| **Eliminar** | ✅ | ✅ |
| **Copiar** | — | ✅ |
| **Cancelar / salir del modo por lotes** | ✅ | ✅ |

---

## Acciones de clip

### Menú contextual
Haz clic derecho en cualquier clip para ver las acciones:

| Acción | Descripción |
|---|---|
| **Ver** | Abre el modal de vista previa (clips de imagen) |
| **Abrir visor completo** | Abre la imagen en el visor completo (clips de imagen) |
| **Extraer texto (OCR)** | Ejecuta OCR local en un clip de imagen |
| **Abrir visor externo** | Abre una imagen en tu editor externo configurado |
| **Editar** | Abre el clip en el editor |
| **Copiar** | Vuelve a copiar el clip al portapapeles |
| **Copiar como texto plano** | Copia sin formato enriquecido |
| **Anclar / Desanclar** | Alterna el estado de anclaje |
| **Mover al principio / Mover al final** | Lleva el clip a cualquiera de los extremos de la lista |
| **Mover a carpeta** | Asigna a una carpeta |
| **Acciones de IA** | Resumir, Traducir, Explicar código, Corregir gramática (submenú) |
| **Eliminar** | Quita el clip del historial |

### Panel de detalles
Pulsa `I` para alternar la columna de detalles integrada del Modo Pantalla Completa. Se sitúa junto a la cuadrícula y la desplaza sin tapar las tarjetas; la selección por arrastre está desactivada dentro del panel.

La vista previa y los metadatos se actualizan con el clip activo. El título muestra su número de ranura, los controles anterior/siguiente navegan entre clips y el panel permanece abierto después de borrar clips.

Para un solo clip, el panel ofrece vista previa del contenido, controles para copiar y anclar/desanclar. La visibilidad del panel y el zoom del texto persisten, con texto más grande por defecto. El zoom de imagen es independiente, se centra, se ajusta del 100 % al 300 % y permite arrastrar para desplazarse.

Con varios clips seleccionados, muestra el recuento y un icono de tarjetas apiladas, oculta los controles de vista previa y los metadatos de un solo clip, y desactiva **Copiar**. Anclar y Eliminar siguen actuando sobre el clip activo.

> ℹ️ El panel de detalles no tiene acción de edición; los clips se editan desde el menú contextual (**Editar**), que abre el editor.

### Editar clip
Abre el editor para modificar el contenido del clip:
- Editor de texto con resaltado de sintaxis
- `Tabulador` inserta 2 espacios
- `Ctrl+S` o `Ctrl+Intro` guardan
- `Escape` cancela la edición

---

## Numeración de clips

Los clips pueden mostrar un número secuencial en tarjetas/filas. Se configura en Configuración → Modo Compacto → Diseño y Navegación:
- **Posicional** — La posición del clip en la lista (1 es el más reciente)
- **Cuenta atrás** — Numeración descendente desde el límite del historial
- Los números también controlan el pegado rápido `Ctrl+1 … Ctrl+9` en el Modo Compacto

---

## Ordenación

### Orden predeterminado
Los clips se ordenan por un orden explícito (de arriba abajo), con la hora de captura como respaldo (el más reciente primero).

### Con clips anclados
Los clips anclados aparecen siempre al principio y después el resto por antigüedad.

### Vista de carpeta
Dentro de una carpeta, los clips se ordenan con las mismas reglas.
