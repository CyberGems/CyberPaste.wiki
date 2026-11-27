[English](OCR-and-Image-Viewer) · **Español**

# Visor e inspección por OCR

CyberPaste incluye un visor multimedia adaptable con extracción de texto por OCR local, que te permite inspeccionar todos los tipos de clip (imágenes, texto, código —incluido HTML—, texto enriquecido, enlaces y archivos) con zoom, desplazamiento y herramientas de metadatos completos sin salir de la app.

---

## Visor multimedia universal

### Abrir el visor
- Haz clic derecho en cualquier clip → **Ver** (modal de vista previa) o **Abrir visor completo** (ventana a pantalla completa)
- Haz doble clic o pulsa `Intro` en las tarjetas de contenido donde esté configurado
- **Extraer texto (OCR)** en clips de imagen abre el visor directamente con el panel de OCR

### Funciones del visor
| Función | Descripción |
|---|---|
| **Inspección adaptable de contenido** | Visor universal que muestra imágenes de alta resolución, texto con estilos, código con resaltado de sintaxis, HTML/RTF renderizado, destinos de enlaces e iconos de archivo |
| **Insignia VISOR y pie de metadatos** | Indicador VISOR en la cabecera y pie compacto con el tipo de clip, la app de origen y las marcas de tiempo de captura |
| **Apertura sin destellos, al área de trabajo** | La ventana se abre oculta con un primer fotograma temático (oscuro en Oscuro/CyberPaste, claro en Claro) y sin destello blanco. Cuando la última vez estaba maximizada, se construye al tamaño del área de trabajo del monitor de destino, sin salto visible de tamaño |
| **Zoom y desplazamiento** | Rueda del ratón o botones de la barra (5 % – 800 %) para contenido, con arrastre para desplazarse cuando está ampliado |
| **Ajustar a la ventana** | Ajusta el contenido automáticamente al abrir; el doble clic alterna entre ajuste y escala 1:1 |
| **Copiar y exportar** | Copia con un clic o exporta con Guardar como mediante los diálogos de archivo nativos de Windows |
| **Panel de OCR** | Panel integrado con el texto extraído de imágenes (copiar / guardar / cerrar) |
| **Memoria de la ventana** | Se recuerdan tamaño, posición y estado maximizado entre sesiones, con validación de los bordes de pantalla |
| **Menú de la barra de título** | Menú completo de control de ventana con conciencia del tema |

El visor puede guardar directamente el contenido mostrado. Las operaciones de edición de imágenes externas siguen usando el editor externo configurado.

### Editor externo
Configura un editor de imágenes externo:
1. Ve a Configuración → Portapapeles
2. Define la **Ruta del editor de imágenes** con tu editor preferido
3. Haz clic derecho en un clip de imagen → **Abrir visor externo**

### Vista previa del panel de detalles
- **Panel de detalles**: El zoom de imagen es independiente, se centra y se ajusta del 100 % al 300 %, con arrastre para desplazarse cuando está ampliado.
- **Visor completo**: Permite un rango más amplio, del 5 % al 800 %, mediante la rueda o la barra de herramientas, y también permite arrastrar para desplazarse.

---

## Extracción de texto por OCR

### Cómo funciona el OCR
1. Haz clic derecho en un clip de imagen → **Extraer texto (OCR)** (o abre el panel de OCR desde el visor)
2. CyberPaste usa la API Windows.Media.Ocr; es totalmente local, nada sale de tu equipo
3. La imagen se preprocesa y se amplía antes del reconocimiento para mejorar la precisión
4. El texto se reconstruye teniendo en cuenta la disposición (agrupación de líneas y estimación de sangrías)
5. Los resultados aparecen en el panel de OCR del visor y pueden abrirse como un diálogo de resultado editable

### Postprocesado inteligente
- **Estimación de sangrías** — Se usa la anchura mediana de carácter para convertir sangrías en píxeles en espacios
- **Corrección de tildes en español** — Se corrigen automáticamente los patrones habituales de acentos ausentes

### Diálogo de resultado de OCR
- Texto extraído en un cuadro editable
- Botón **Copiar**
- Botón **Guardar como** (exporta el resultado de OCR como archivo de texto)
- Botón **Guardar en clip** (crea un clip de texto nuevo)
- Interruptor **Copia automática** (se conserva por instalación; activado de forma predeterminada)

> ℹ️ El diálogo no muestra el idioma detectado ni puntuaciones de confianza.

### Idiomas admitidos
Windows Media OCR funciona con los idiomas instalados en tu sistema:
- CyberPaste solicita el idioma que hayas elegido y recurre a los idiomas del perfil de usuario
- La cobertura depende de tus paquetes de idioma de Windows

### Consejos de OCR
1. **Alta resolución** — Las imágenes grandes dan mejores resultados (la ampliación se aplica automáticamente)
2. **Buen contraste** — Funciona mejor el texto oscuro sobre fondo claro
3. **Orientación recta** — Evita el texto inclinado o girado

---

## Almacenamiento de imágenes

### Captura
Las imágenes se capturan desde el portapapeles:
- Los bytes completos de la imagen se guardan en la base de datos SQLite
- Se generan miniaturas para la cuadrícula
- Los archivos completos se conservan bajo `%APPDATA%\CyberPaste\images` y se limpian cuando se depuran los clips
