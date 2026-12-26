[English](Clipboard-Engine) · **Español**

# Motor del portapapeles

El motor del portapapeles es el núcleo de CyberPaste. Monitoriza tu portapapeles, captura contenido enriquecido y guarda todo en una base de datos SQLite local para recuperarlo al instante.

![Modo compacto de CyberPaste con la lista de clips recientes, barra de búsqueda y filtros por categoría](images/compact-es.png)

*Lista compacta del portapapeles con búsqueda y filtros por categoría.*

---

## Tipos de contenido

### Texto
Los clips de texto plano se guardan conservando íntegramente el formato. El motor detecta:
- Texto de una sola línea y multilínea
- Espacios en blanco y sangría
- Caracteres Unicode y emojis

### Código
Los clips de código se detectan automáticamente y se muestran con resaltado de sintaxis:
- Lenguaje tomado de los metadatos del clip (p. ej. la extensión del archivo de origen) o de un parámetro explícito
- Resaltado de sintaxis mediante el motor syntect
- Insignia del lenguaje en la tarjeta del clip

### HTML
El contenido del portapapeles con formato HTML se conserva, pero solo cuando aporta valor real:
- Los navegadores colocan `text/plain` y `text/html` en el portapapeles; CyberPaste prefiere el texto plano
- El HTML se guarda como clip de código (con resaltado de sintaxis HTML) cuando contiene elementos enriquecidos estructurales (tablas, imágenes, iframes) o cuando no se proporcionó texto plano
- Un fragmento con estilos que solo es una frase, como un `span` coloreado envuelto en `StartFragment`, se guarda como ese texto visible
- Así las copias de la web quedan limpias, en lugar de guardar envoltorios del DOM
- Desde v1.31.0 no existe un tipo de clip HTML independiente; las filas HTML antiguas migran a código al iniciar

### RTF
El contenido en Rich Text Format se detecta y se limpia:
- Se eliminan las etiquetas RTF para extraer el texto plano
- Se omiten los cuerpos RTF triviales o ruidosos (p. ej. solo tablas de fuentes)
- Desde v1.31.0 las filas RTF antiguas migran a texto al iniciar; RTF es un formato conservado, no una categoría de clip
- Desde v1.28.1 las variantes RTF/HTML de las capturas de la familia de texto también se **conservan como canal secundario invisible** (tabla `clip_rich`).

  - Al volver a pegar el clip, CyberPaste escribe el texto plano junto con el RTF/HTML guardado, de modo que los destinos enriquecidos como Word o Google Docs recuperan la negrita, el tamaño de fuente y los colores originales, mientras que los destinos planos como el Bloc de notas siguen recibiendo texto plano.
  - No se guardan envoltorios RTF triviales sin formato real.
  - Las variantes respetan el límite de tamaño de texto.
  - Editar un clip borra sus variantes guardadas.
  - Un interruptor en Configuración → Portapapeles («Conservar formato enriquecido al copiar y pegar») desactiva toda la función.

### Imágenes
Las imágenes del portapapeles se capturan y se guardan:
- Los bytes completos de la imagen se guardan en la base de datos; los archivos en disco bajo `%APPDATA%\CyberPaste\images`
- Generación de miniaturas para cuadrículas rápidas
- Extracción de texto por OCR disponible
- Visor de imágenes a pantalla completa con zoom
- Al pegar imágenes del historial en el Explorador, se nombran `Clipboard_image.png`, `Clipboard_image(01).png`, `Clipboard_image(02).png`, y así sucesivamente
- Al iniciar, los registros PNG antiguos guardados como texto base64 se reparan en archivos PNG binarios con los metadatos de tamaño corregidos

### Enlaces
Los enlaces web se detectan y clasifican automáticamente:
- Detección de URL mediante patrones
- Acción de pegado rápido

### Archivos
Rutas de archivos procedentes de operaciones de copia en el Explorador:
- Capturadas mediante `CF_HDROP` (se comprueba antes que el texto, ya que el Explorador coloca ambos)
- Lista JSON de todas las rutas con un `file_count` en los metadatos
- La vista previa muestra el nombre del primer archivo (p. ej. `report.docx (+3 más)`)

---

## Monitorización del portapapeles

### Métodos de captura
| Método | Descripción |
|---|---|
| **Copiar (Ctrl+C)** | Detección estándar de copia al portapapeles |
| **Cortar (Ctrl+X)** | Detectado por un hook global de teclado (ventana de 600 ms) |
| **Cortar (Mayús+Supr)** | Detección alternativa de cortado mediante el mismo hook |

### Detección de duplicados
Cuando se vuelve a copiar el mismo contenido:
- El contenido se somete a hash (SHA-256) y se compara con los clips existentes
- Aparece un aviso de duplicado (configurable)
- No se crea una entrada duplicada

### Filtrado automático de ruido del portapapeles
CyberPaste valida el contenido del portapapeles antes de crear una entrada en el historial. Este filtrado está siempre activo y no tiene interruptor en Configuración:
- Los eventos vacíos de vaciado del portapapeles no crean clips
- El texto vacío o que solo contiene espacios no se guarda
- Se omiten los datos RTF que solo contienen tablas de formato u otro contenido no textual
- El contenido válido se conserva aunque Windows no pueda identificar la aplicación de origen

El filtrado se basa en el contenido capturado, no en si se conoce la aplicación de origen. Su objetivo es evitar entradas vacías o sin sentido sin perder clips legítimos.

### Monitorización inteligente
- **Según el proceso**: identifica la aplicación de la que procede el clip (nombre + icono)
- **Atribución UWP**: usa la app enfocada que está en primer plano para aplicaciones empaquetadas y lee los logotipos del `AppxManifest.xml` incluido en el paquete. La atribución histórica se completa una sola vez al iniciar y solo cuando el origen es inequívoco
- **Hash de contenido**: SHA-256 para la detección de duplicados
- **Conciencia del cortado**: los eventos de cortar marcan la app de origen para poder etiquetar las capturas

---

## Modelo de datos de un clip

Cada clip guarda:
| Campo | Descripción |
|---|---|
| `id` | Clave primaria numérica |
| `uuid` | Identificador único |
| `clip_type` | Una de cinco categorías: texto, código, imagen, url o archivo. Las filas antiguas `html` migran a `code` y las antiguas `rtf` a `text` al iniciar, ya que HTML y RTF son formatos conservados, no categorías de clip |
| `content` | Contenido completo (bytes de texto, bytes de imagen o lista JSON de archivos) |
| `text_preview` | Texto breve de vista previa para mostrar y buscar |
| `content_hash` | Hash SHA-256 para la detección de duplicados |
| `folder_id` | Carpeta asignada (si la hay) |
| `is_deleted` | Marcador de borrado lógico |
| `is_thumbnail` | Indica si `content` contiene una miniatura |
| `source_app` | Nombre de la aplicación de origen |
| `source_icon` | Icono de la aplicación de origen |
| `metadata` | Metadatos JSON (rutas de archivos, dimensiones de imagen, pistas de lenguaje…) |
| `sort_order` | Orden explícito (usado por mover al principio/final) |
| `is_pinned` | Estado de anclaje |
| `created_at` | Marca de tiempo de captura |
| `last_accessed` | Marca de tiempo del último acceso |

> Los resultados de OCR y el lenguaje del código no se guardan como columnas; «Guardar en clip» del OCR crea un clip de texto nuevo y el lenguaje del código vive en los metadatos.

> Los clips anclados además reservan una ranura numerada (`pinned_slot`): la insignia permanece con el clip aunque se eliminen otros, y los clips no anclados ocupan los números restantes. Las ranuras se asignan al anclar, se liberan al desanclar y se actualizan al arrastrar un clip anclado.

---

## Búsqueda

La búsqueda es una consulta SQL paginada contra la base de datos local:
- Coincidencia `LIKE` sin distinción de mayúsculas sobre `text_preview` y `content`
- Filtrado por tipo en el servidor en el Modo Pantalla Completa (en el cliente en COMPACT)
- Resultados paginados (limit/offset) con carga diferida de solo la vista previa para contenido grande
- Desplazamiento virtual en la interfaz para listas fluidas

---

## Retención y límites

### Límites de almacenamiento
| Opción | Predeterminado | Descripción |
|---|---|---|
| `max_items` | 300 | Número máximo de clips a conservar (control deslizante 50 – 1000, pasos de 50) |
| `auto_delete_days` | 0 (desactivado) | Depura los clips no anclados que superen el período elegido (de 1 día a 1 año); 0 lo desactiva |

### Borrado automático
Cuando se alcanzan los límites:
- Primero se eliminan los clips no anclados más antiguos
- Los clips anclados nunca se borran automáticamente
- Las imágenes eliminadas se quitan del disco y se limpian los archivos huérfanos

---

## Base de datos

### Configuración SQLite
- **Ubicación:** `%APPDATA%\CyberPaste\cyber_paste.db`
- **Formato:** archivo SQLite estándar vía sqlx (sin cifrado en reposo)
- **Índices:** optimizados para búsqueda y filtrado

### Rendimiento
- Consultas paginadas con carga de solo la vista previa para contenido grande
- Desplazamiento virtual para una interfaz fluida
