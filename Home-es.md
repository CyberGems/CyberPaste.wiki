[English](Home) · **Español**

<p align="center">
  <img src="https://raw.githubusercontent.com/CyberGems/CyberPaste/main/frontend/public/logo.png" width="120" alt="Logotipo de CyberPaste" />
</p>

<h1 align="center">¡Bienvenido al wiki de CyberPaste!</h1>

**CyberPaste** es un gestor del historial del portapapeles para Windows, cuidado y centrado en la privacidad. Guarda todo lo que copias (texto, código, imágenes, archivos y enlaces) en una base de datos SQLite local, para que puedas recuperar cualquier clip en cualquier momento. Busca, organiza, ancla, edita y pega al instante.

Aquí puedes consultar las funciones y el uso detallado de CyberPaste.

> ¿Es tu primera vez? Empieza por [¿Cómo se usa CyberPaste?](How-Do-You-Use-es) con ejemplos sencillos del día a día.

---

## Funciones principales de un vistazo

| Función | Descripción |
|---|---|
| **Motor del portapapeles** | Contenido enriquecido: texto, código (HTML incluido), texto enriquecido (RTF), imágenes, enlaces y archivos |
| **Modos de vista** | Modo Pantalla Completa (cuadrícula) y Modo Compacto (lista de alta densidad) |
| **Modo Emojis** | Colección de emojis dedicada con búsqueda bilingüe y pegado instantáneo |
| **Organización** | Carpetas, favoritos, anclaje y gestión por lotes |
| **Acciones de IA** | Resumir, traducir, explicar código y corregir gramática |
| **OCR** | Extrae texto de imágenes mediante Windows Media OCR |
| **Notificaciones** | Avisos emergentes HUD con cuenta atrás, horario silencioso y pausa desde la bandeja con duraciones flexibles |
| **Logros** | Progreso opcional exclusivamente local e hitos a largo plazo |
| **Privacidad** | 100 % local-first, apps sensibles excluidas y filtrado automático de ruido del portapapeles |
| **Personalización** | 3 temas (Claro, Oscuro y CyberPaste) más Sistema, que sigue a Windows. El efecto de cristal esmerilado pertenece al tema CyberPaste. Atajo global y pegado automático |

---

## Primeros pasos

1. Descarga el instalador más reciente desde [Releases](https://github.com/CyberGems/CyberPaste/releases/latest)
2. Copia cualquier cosa: CyberPaste la captura automáticamente
3. Pulsa `Ctrl+Shift+V` para abrir la ventana del portapapeles
4. Busca, haz clic o navega para pegar cualquier clip anterior

> **Estado de WinGet:** la compatibilidad con WinGet está prevista, pero el paquete `CyberGems.CyberPaste` todavía no se ha publicado en la fuente oficial de la comunidad de WinGet. El comando `winget install CyberGems.CyberPaste` no funcionará hasta que se complete esa publicación.

---

## Índice de documentación

### Empieza aquí
- [¿Cómo se usa CyberPaste?](How-Do-You-Use-es) — Ejemplos sencillos del día a día para nuevos usuarios

### Funciones principales
- [Motor del portapapeles](Clipboard-Engine-es) — Tipos de contenido, monitorización y captura
- [Modos de vista](View-Modes-es) — Modo Pantalla Completa y Modo Compacto
- [Organización](Organization-es) — Carpetas, favoritos y gestión por lotes
- [Acciones de IA](AI-Actions-es) — Acciones inteligentes, proveedores y prompts
- [Visor y OCR](OCR-and-Image-Viewer-es) — Extracción de texto y visualización de imágenes
- [Notificaciones](Notifications-es) — Avisos HUD, sonidos y respuesta

### Configuración
- [Privacidad y seguridad](Privacy-and-Security-es) — Local-first, apps excluidas y datos
- [Logros y progreso](Achievements-and-Progress-es) — Estadísticas locales, hitos y comportamiento de las copias
- [Configuración](Settings-es) — Todas las opciones configurables
- [Atajos de teclado](Keyboard-Shortcuts-es) — Referencia completa de atajos
- [Instalación y configuración](Installation-and-Setup-es) — Instalar, compilar e inicio automático

### Referencia
- [Preguntas frecuentes](FAQ-es) — Preguntas habituales
- [Novedades](https://github.com/CyberGems/CyberPaste/releases) — Historial de versiones

---

## Novedades

### v1.33.0 (2026-11-26)
- **Panel de detalles reactivo**: El panel de Pantalla Completa está integrado en el diseño, desplaza la cuadrícula sin taparla y sigue al clip activo con vista previa, metadatos y navegación anterior/siguiente. Permanece abierto después de borrar.
- **Selección múltiple y arrastre**: La selección múltiple muestra un recuento y un icono de tarjetas apiladas, oculta los controles de vista previa y los metadatos de un solo clip, y desactiva Copiar. Anclar y Eliminar siguen actuando sobre el clip activo. El resaltado por arrastre se limita a las tarjetas seleccionadas y no funciona dentro del panel.
- **Zoom y desplazamiento**: El zoom del texto persiste, mientras que el zoom de imagen es independiente, se centra y se ajusta del 100 % al 300 % con arrastre para desplazarse.
- **Nombres de imágenes en el Explorador**: Al pegar imágenes del historial en el Explorador se usan `Clipboard_image.png`, `Clipboard_image(01).png`, `Clipboard_image(02).png`, y así sucesivamente.
- **Marca de la bandeja**: Las marcas e iconos de la Tarjeta principal y Más de CyberGems se iluminan a la vez al pasar el cursor, con un zoom sutil en ambos iconos de marca.
- **Documentación de privacidad**: La documentación de privacidad en inglés y español se actualiza para reflejar el comportamiento local-first actual y el tratamiento de datos.

### v1.32.0 (2026-11-25)
- **Actualizaciones**: avisos flotantes de actualización compartidos en Completo y Compacto, comprobaciones opcionales al iniciar y comprobaciones manuales en Acerca de.
- **Navegación**: F1 abre Acerca de, se corrigen los atajos de ventana y Ayuda, las búsquedas recientes se abren automáticamente y las tiras de carpetas se desplazan con suavidad.
- **Compatibilidad del portapapeles**: mejoras en iconos y atribución de apps UWP, y reparación al iniciar de registros PNG antiguos en base64.

### v1.31.0 (2026-11-11)
- **Pausa de notificaciones desde la bandeja**: pausa de 1, 6, 12 o 24 horas (se sugieren 24 horas) o hasta que las reactives. El elemento ámbar de la bandeja muestra la hora de reanudación, Configuración → Notificaciones replica el estado con un botón **Reanudar ahora** y la pausa sobrevive a los reinicios. Se silencian los avisos rutinarios y los sonidos de captura, duplicado e inicio, mientras las alertas de error siguen apareciendo.
- **Una sola categoría Código (HTML incluido)**: los clips HTML viven ahora en Código con resaltado de sintaxis HTML. El tipo HTML independiente desaparece de filtros, estadísticas, avisos y logros, y el historial existente migra al primer inicio. El pegado enriquecido, el alternar entre vista renderizada y código fuente del visor y Guardar como `.html` siguen funcionando, y el logro de todos los tipos ya es alcanzable.
- **Pulido del visor y de la bandeja**: el visor abre con un primer fotograma temático y sin destello en blanco; cuando la última vez estaba maximizado, se construye al tamaño del área de trabajo del monitor para que no haya un salto de tamaño. El elemento Salir de la bandeja se comporta como cualquier otro, con una sombra oscura más suave y brillos de icono atenuados.
- **Correcciones**: «Buscar actualizaciones...» desde la bandeja funciona incluso cuando Acerca de tiene que abrirse de cero, las ventanas transparentes se recuperan tras suspender/reanudar, el orden del portapapeles sobrevive a los reinicios, pegar una imagen del historial la guarda como archivo y las copias mixtas de CyberSnap prefieren la imagen.
- **Pistas y localización**: el HUD de Pantalla Completa, el pie del Modo Compacto y las pistas de emojis comparten un único módulo, con los atajos interpolados desde constantes compartidas. El menú de la bandeja está completamente traducido al inglés y al español, respaldado por una nueva auditoría `i18n:check`.

### v1.30.0 (2026-11-08)
- **Nuevos atajos de una sola tecla**: `Alt+L` bloquea la app y `Ctrl+K` pausa/reanuda la monitorización del portapapeles en ambos modos de vista; el HUD y el pie anuncian ambos.
- **Destinos de carpeta contextuales**: «Copiar a carpeta» oculta la carpeta que estás explorando y solo ofrece el portapapeles principal cuando estás dentro de una carpeta.
- **Selección más discreta e instalador pulido**: acentos de selección acero-verde azulado en el tema predeterminado, cabecera del instalador con la marca y enlaces a VirusTotal en las notas de la versión.
- **Rendimiento**: el paquete de dependencias se divide en fragmentos estables, así que las actualizaciones de la app ya no invalidan la caché de terceros.

> Las versiones v1.24.0 a v1.29.0 no se listan aquí. Consulta el [registro de cambios](https://github.com/CyberGems/CyberPaste/releases) para ver todas las versiones.

### v1.23.0 (2026-09-25)
- **Ocultar al hacer clic fuera** — Al hacer clic en el escritorio o en otra app, la ventana vuelve a ocultarse en los modos Completo y Compacto, incluso cuando se mantiene por encima de otras ventanas
- **Frases simples** — El HTML del portapapeles con estilos que solo contiene una frase coloreada se guarda como texto plano; las tablas y demás HTML real siguen siendo HTML
- **Búsqueda y carpetas** — El historial de búsqueda vive dentro del campo, `Ctrl+F` enfoca la búsqueda y los atajos de carpeta son `Ctrl+←/→` en Completo y `←/→` en Compacto
- **Pistas del Modo Compacto** — El pie rota lentamente las pistas de búsqueda, carpeta y vista rápida con el mismo estilo discreto, y los cambios de carpeta usan un resaltado breve y silencioso

### v1.22.0 (2026-09-24)
- **Historial de búsqueda con teclado** — `Ctrl+H` abre el menú con la primera consulta seleccionada; las flechas e Intro funcionan de forma coherente en los modos Completo y Compacto
- **Atajos unificados en la barra de título** — Vista rápida (`Ctrl+E`), restablecer tamaño (`Ctrl+R`), Más (`Alt+M`), maximizar (`Win+Arriba`) y diseño Compacto (`Ctrl+L`) usan un solo modificador o el gesto de Windows
- **Menús adaptables y controles de vista rápida** — Más se recoloca y desplaza cuando hace falta, mientras los controles de vista rápida se sitúan junto a los filtros y controles de búsqueda pertinentes sin un resaltado persistente
- **Pulido de Acerca de y de las ventanas** — Respuesta de actualización descartable, copia de diagnósticos, recomendaciones aleatorias de CyberGems y foco más fiable en ventanas secundarias

### v1.21.0 (2026-09-22)
- **Logros y progreso** — Estadísticas locales opcionales, hitos a largo plazo de hasta 25 000 clips, seguimiento de días activos e instantáneas de progreso seguras en las copias
- **Horario silencioso** — Horario de notificaciones silenciosas configurable que también suprime los sonidos asociados sin perder las alertas críticas
- **Guardar como** — Exporta clips directamente desde los menús contextuales o las ventanas de contenido como imágenes, texto, HTML, RTF, enlaces, archivos originales y paquetes de varios archivos
- **Historial de búsqueda** — Búsquedas recientes persistentes con orden de uso más reciente, controles de limpieza, comodines literales y un estado propio de «sin resultados»
- **Pulido del bloqueo y la bandeja** — Los intentos de PIN erróneos limpian y vuelven a enfocar el campo, los diálogos nativos permanecen adjuntos a la ventana principal y la guía de la bandeja lleva la marca y es bilingüe

### v1.20.0 (2026-09-07)
- **Ajustes de IA** — Nuevo proveedor **Meta (Muse Spark)**, editor de prompts con renombrado/restablecimiento y descripciones, tooltips temáticos y valores predeterminados de traducción bidireccional mejorados
- **Menús de ventana** — Menús Más en la ventana principal y en el visor de imágenes; la marca de la ventana abre **Acerca de** directamente
- **Navegación** — `Espacio` abre el menú de acciones del clip seleccionado; los clips pueden **moverse al principio o al final** de la lista en vivo
- **Limpiar historial** — Disponible directamente desde el menú de la barra de título; el límite del historial ahora cuenta correctamente los elementos anclados

### v1.19.x (2026-09-06)
- **Botón de actualización en la barra de título** — Aparece una píldora plegable cuando hay una versión nueva, sincronizada con Acerca de y el LED de la bandeja
- **Menús de ayuda** — Documentación, wiki, novedades, GitHub y Acerca de tanto desde la barra de título como desde la bandeja
- **Corrección del inicio automático** — El inicio automático de Windows funciona ahora cuando la app se instala en `Program Files`

Consulta el [registro de cambios](https://github.com/CyberGems/CyberPaste/releases) completo para ver todas las versiones.


---

## Compartir

Si CyberPaste te resulta útil, ayuda a que otra gente lo descubra:

<p align="center">
  <a href="https://www.reddit.com/submit?url=https%3A%2F%2Fcybergems.org%2Fapps%2Fcyberpaste%2F&title=CyberPaste%20%E2%80%94%20free%20%26%20open-source%20desktop%20tool%20for%20Windows"><img src="https://img.shields.io/badge/Share_on_Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white" alt="Compartir en Reddit" /></a>
  &nbsp;<a href="https://twitter.com/intent/tweet?text=CyberPaste%20%E2%80%94%20free%20%26%20open-source%20desktop%20tool%20for%20Windows&url=https%3A%2F%2Fcybergems.org%2Fapps%2Fcyberpaste%2F"><img src="https://img.shields.io/badge/Share_on_X-1DA1F2?style=for-the-badge&logo=x&logoColor=white" alt="Compartir en X" /></a>
  &nbsp;<a href="https://www.facebook.com/sharer/sharer.php?u=https%3A%2F%2Fcybergems.org%2Fapps%2Fcyberpaste%2F"><img src="https://img.shields.io/badge/Share_on_Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white" alt="Compartir en Facebook" /></a>
  &nbsp;<a href="mailto:?subject=CyberPaste%20%E2%80%94%20free%20%26%20open-source%20desktop%20tool%20for%20Windows&body=CyberPaste%20%E2%80%94%20free%20%26%20open-source%20desktop%20tool%20for%20Windows%20https%3A%2F%2Fcybergems.org%2Fapps%2Fcyberpaste%2F"><img src="https://img.shields.io/badge/Share_by_Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Compartir por correo" /></a>
  &nbsp;<a href="https://t.me/share/url?url=https%3A%2F%2Fcybergems.org%2Fapps%2Fcyberpaste%2F&text=CyberPaste%20%E2%80%94%20free%20%26%20open-source%20desktop%20tool%20for%20Windows"><img src="https://img.shields.io/badge/Share_on_Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Compartir en Telegram" /></a>
  &nbsp;<a href="https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fcybergems.org%2Fapps%2Fcyberpaste%2F"><img src="https://img.shields.io/badge/Share_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Compartir en LinkedIn" /></a>
</p>
