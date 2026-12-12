[English](FAQ) · **Español**

# Preguntas frecuentes

Preguntas generales sobre las funciones, la configuración y la resolución de problemas de CyberPaste.

---

## General

### ¿Qué es CyberPaste?
CyberPaste es un gestor gratuito y de código abierto del historial del portapapeles para Windows. Guarda todo lo que copias (texto, código, imágenes, archivos y enlaces) en una base de datos SQLite local, para que puedas recuperar cualquier clip en cualquier momento.

Los perfiles nuevos y vacíos reciben cinco clips variados de ejemplo, incluido un ejemplo de Código; los clips existentes se conservan.

### ¿CyberPaste es gratuito?
Sí. CyberPaste es completamente gratuito y de código abierto bajo licencia GPL-3.0-only. No hay funciones de pago, anuncios ni rastreo. Puedes ayudar a que siga siendo gratuito [aquí](https://github.com/CyberGems/CyberPaste#%EF%B8%8F-donate).

### ¿Qué versiones de Windows son compatibles?
Windows 10 (64 bits) o posterior, incluido Windows 11.

### ¿CyberPaste funciona sin conexión?
Sí. CyberPaste funciona totalmente sin conexión. Solo las funciones de IA y la comprobación de actualizaciones necesitan internet.

---

## Portapapeles

### ¿Qué tipos de contenido admite CyberPaste?
- **Texto** — Texto plano con conservación del formato
- **Código** — Con resaltado de sintaxis y detección de lenguaje; el contenido HTML enriquecido se conserva y se guarda aquí
- **Texto enriquecido (RTF)** — Formato de texto enriquecido de procesadores de texto, limpiado a texto plano
- **Imágenes** — Con extracción de texto por OCR
- **Enlaces** — Direcciones web
- **Archivos** — Rutas de archivos del Explorador

### ¿Cuántos clips puede guardar CyberPaste?
El valor predeterminado es 300 clips. Configúralo con el control **Límite del Historial** en Configuración → Portapapeles (50 – 1000, pasos de 50). Esa misma pestaña incluye **Eliminación automática del historial**, que depura los clips no anclados más antiguos cuando se activa (está desactivada de forma predeterminada).

### ¿CyberPaste detecta las operaciones de cortar?
Sí. CyberPaste detecta `Ctrl+X` y `Mayús+Supr` mediante hooks globales de teclado.

### ¿Qué elimina el filtrado automático de ruido del portapapeles?
CyberPaste descarta los eventos vacíos de vaciado del portapapeles, el texto que solo contiene espacios y los datos RTF que incluyen información de formato pero ningún contenido útil. La comprobación se realiza antes de crear la entrada en el historial, está siempre activa y no tiene ningún interruptor en Configuración. Los clips válidos se guardan aunque Windows no pueda identificar la aplicación de origen.

### ¿Puedo editar clips después de capturarlos?
Sí. Haz clic derecho en un clip → Editar. Se abre el modal de edición, donde puedes modificar el contenido y guardar con `Ctrl+S` o `Ctrl+Intro` (`Escape` cancela).

---

## Búsqueda

### ¿Cómo funciona la búsqueda?
CyberPaste realiza una comparación sin distinción de mayúsculas sobre el contenido y la vista previa de cada clip, directamente en la base de datos SQLite local. Los resultados se paginan y aparecen al instante.

### ¿Puedo filtrar por tipo de contenido?
Sí. Usa los chips de filtro: Todos, Texto, Código, Imágenes, Enlaces, Archivos.

### ¿La búsqueda distingue mayúsculas?
No. La búsqueda no distingue mayúsculas de forma predeterminada.

### ¿CyberPaste recuerda las búsquedas recientes?
Sí. Las búsquedas recientes se guardan en local con orden de uso más reciente. Pulsa `Ctrl+H` para abrir el menú del historial, reutiliza una consulta con las flechas e `Intro`, o borra el historial. `%` y `_` se tratan como caracteres literales, no como comodines.

---

## Exportación y progreso

### ¿Puedo guardar un clip individual?
Sí. Usa **Guardar como** en el menú contextual de un clip o en su ventana de contenido. CyberPaste admite imágenes, texto, HTML, RTF, enlaces, archivos originales y clips de varios archivos. La exportación no modifica el clip original.

### ¿Los logros se envían a algún sitio?
No. Los logros y el progreso de uso permanecen en el perfil local. Puedes desactivar el progreso o reiniciarlo desde Configuración → Logros y progreso. Las copias manuales y automáticas incluyen la instantánea del progreso.

---

## Acciones de IA

### ¿Qué proveedores de IA son compatibles?
- OpenAI
- DeepSeek
- Kimi (Moonshot AI)
- Gemini
- Grok (xAI)
- Meta (Muse Spark)
- Personalizado: cualquier endpoint compatible con OpenAI (Ollama local, …)

### ¿Se envían mis datos al proveedor de IA?
Solo se envía el contenido del clip seleccionado. No se incluye el historial ni los metadatos.

### ¿Puedo usar IA sin conexión?
Sí, selecciona el proveedor Personalizado y apunta a un endpoint local como Ollama (`http://localhost:11434/v1`).

### ¿Puedo personalizar los prompts de IA?
Sí. La plantilla de prompt de cada acción se edita en Configuración → IA.

---

## Privacidad

### ¿Mis datos del portapapeles se sincronizan con la nube?
No. Todos los datos permanecen en una base de datos SQLite local en tu equipo.

### ¿Cómo excluyo aplicaciones sensibles?
Ve a Configuración → Seguridad → **Apps excluidas**. Añade el nombre del ejecutable o su ruta.

### ¿Puedo exportar mis datos?
Sí. Configuración → Respaldo y Datos → Copia de Seguridad y Restauración → **Exportar copia**. La copia es un archivo JSON con clips, carpetas, imágenes, ajustes y progreso local. Para un clip individual, usa **Guardar como** en su menú contextual.

### ¿Cómo borro todo el historial?
Configuración → Respaldo y Datos → **Limpiar historial** (con confirmación). También está disponible en el menú de la barra de título.

---

## Resolución de problemas

### Windows muestra una advertencia de SmartScreen al instalar
Es normal en versiones nuevas hasta que Windows gana reputación suficiente para el archivo; consulta [Instalación y configuración](Installation-and-Setup-es#windows-smartscreen): haz clic en **Más información** y después en **Ejecutar de todos modos**.

### El atajo principal no funciona
- Comprueba si el atajo entra en conflicto con otra aplicación
- Verifica que el atajo esté definido en Configuración → General → Atajos
- Reinicia CyberPaste después de cambiar los atajos

### CyberPaste no captura clips
- Asegúrate de que CyberPaste esté en ejecución (comprueba la bandeja del sistema)
- Comprueba si la app de origen está en la lista de aplicaciones excluidas
- Verifica que la monitorización del portapapeles esté activada

### Los clips no aparecen en la búsqueda
- Comprueba que el filtro de tipo esté en «Todos»
- Prueba con términos más cortos o sencillos
- Ten en cuenta que las imágenes no se pueden buscar por su contenido; solo los resultados de OCR guardados como clips de texto

### Uso elevado de memoria
- Reduce el límite de clips en Configuración → Portapapeles
- Borra los clips antiguos
- Reinicia CyberPaste

### Las acciones de IA no consiguen conectarse
- Verifica que la clave de API sea correcta
- Comprueba tu conexión a internet
- Para Ollama local, asegúrate de que el servicio esté en marcha

---

## Contribuir

### ¿Cómo informo de un error?
Abre una incidencia en [GitHub Issues](https://github.com/CyberGems/CyberPaste/issues) con:
- Versión de CyberPaste
- Versión de Windows
- Pasos para reproducirlo
- Comportamiento esperado frente al observado

### ¿Cómo contribuyo con código?
1. Haz un fork del repositorio
2. Crea una rama de funcionalidad
3. Envía una pull request
4. Describe tus cambios en la descripción de la PR

### ¿Cómo ayudo con las traducciones?
Las cadenas de la interfaz están en archivos JSON bajo `frontend/src/i18n/locales/`. Envía una PR con tu traducción.

### ¿Cómo puedo donar?
Consulta la [sección Donar](https://github.com/CyberGems/CyberPaste#%EF%B8%8F-donate) del README principal.
