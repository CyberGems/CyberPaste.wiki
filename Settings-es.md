[English](Settings) · **Español**

# Configuración

CyberPaste se configura desde una ventana de Configuración organizada en pestañas: **General**, **Portapapeles**, **Notificaciones**, **COMPACT**, **Modo Pantalla Completa**, **Seguridad**, **Carpetas**, **IA**, **Respaldo y Datos** y **Logros y progreso**. Los cambios se guardan automáticamente y el cuadro de búsqueda de la parte superior encuentra opciones en todas las pestañas.

---

## General

### Apariencia
| Opción | Descripción |
|---|---|
| **Idioma** | Automático (sistema), Deutsch, English, Español, Français, Italiano, Português (Brasil) |
| **Tema** | 3 temas: CyberPaste, Gris y Claro. Sistema sigue a Windows (CyberPaste si está en oscuro, Claro si está en claro) como cuarta opción, no como una cuarta apariencia. Las tarjetas de vista previa alineadas al píxel pintan el acento activo y permiten la selección directa |
| **Tinte de acento** | Diez tintes (Cian, Azul, Violeta, Fucsia, Rosa, Rojo, Coral, Ámbar, Verde y Plata) recolorean los temas CyberPaste, Gris y Claro; Sistema sigue a CyberPaste o Claro, y Plata convierte Gris en monocromo |
| **Esquinas Redondeadas** | Redondeo de las esquinas de la ventana |
| **Iniciar con Windows** | Arranca automáticamente al iniciar sesión |
| **Animación de barra de título** | Efectos animados en la barra de título |
| **Ocultar al perder el foco** | Oculta la ventana tras un clic fuera de ella. Fijar la ventana la mantiene abierta |
| **Posición de la ventana** | Común a ambas vistas: Inteligente (predeterminado), Cursor o Caret. Ubica COMPACT y elige el monitor de Completo |

### Sonidos
| Opción | Descripción |
|---|---|
| **Sonido del portapapeles** | Reproduce un sonido al capturar un clip (interruptor + ruta personalizada WAV/MP3) |
| **Sonido de inicio** | Reproduce un sonido al arrancar (interruptor + ruta personalizada) |

### Atajos
| Opción | Descripción |
|---|---|
| **Alternar ventana** | Atajo principal (predeterminado: Ctrl+Shift+V) |
| **Alternar modo de vista** | Cambia entre Completo y COMPACT (predeterminado: Ctrl+M) |

Atajos de ventana y barra de título.

| Atajo | Acción |
|---|---|
| **F1** | Abrir Acerca de |
| **Ctrl+E** | Alternar vista rápida al pasar el cursor |
| **Ctrl+R** | Restablecer tamaño de ventana |
| **Alt+M** | Abrir el menú Más |
| **Alt+F4** | Salir de CyberPaste |
| **Win+Arriba** | Maximizar la ventana (gesto de Windows) |
| **Win+Abajo** | Restaurar o minimizar la ventana (gesto de Windows) |
| **Ctrl+L** | Alternar el diseño COMPACT |
| **Ctrl+← / Ctrl+→** | Cambiar de carpeta en Completo y COMPACT |
| **← / →** | Cambiar de carpeta en COMPACT |
| **Ctrl+H** | Revelar la búsqueda y alternar el historial en Completo; alternar el historial en COMPACT |

### Campos de texto
Haz clic derecho en cualquier campo editable para abrir el menú contextual temático de CyberPaste. Ofrece Deshacer, Rehacer, Cortar, Copiar, Pegar, Seleccionar todo y Eliminar, cada uno con su icono y su etiqueta en todos los idiomas incluidos. Las acciones se desactivan cuando no se pueden aplicar y siempre actúan solo sobre el campo que abrió el menú.

### Otros
| Opción | Descripción |
|---|---|
| **Mantén CyberPaste visible en la bandeja** | Guía para anclar el icono de la bandeja en la Configuración de Windows |
| **Mostrar recomendaciones de apps de CyberGems** | Muestra u oculta las recomendaciones de aplicaciones |

**Avisos de actualización:** comprobaciones al iniciar y avisos compartidos; activados por defecto. Las comprobaciones manuales están en **Acerca de → Buscar ahora**.

---

## Portapapeles

### Límites y Almacenamiento
| Opción | Descripción |
|---|---|
| **Límite del Historial** | Número máximo de clips conservados (control deslizante de 50 a 1000, pasos de 50, predeterminado 300) |
| **Eliminación automática del historial** | Depura los clips no anclados que superen el período elegido (de 1 día a 1 año); desactivada de forma predeterminada. Los clips anclados y las carpetas nunca se eliminan |
| **Límite de clips de texto** | Tamaño máximo de texto capturado: 1, 5 (predeterminado), 10, 25, 50 o 100 MB |
| **Límite de clips de imagen** | Tamaño máximo de imagen capturada: 10, 25 (predeterminado), 50 o 100 MB |
| **Cuota de almacenamiento** | Espacio máximo en disco SQLite asignado al historial del portapapeles: 1, 2, 5, 10 (predeterminado), 25, 50 o 100 GB |

### Comportamiento y Pegado
| Opción | Descripción |
|---|---|
| **Pausar monitorización** | Detiene temporalmente la captura de nuevos eventos del portapapeles |
| **Pegar con un clic** | Pega el clip inmediatamente con un solo clic (activado por defecto) |
| **Pegado automático** | Pega el clip tras seleccionarlo (activado por defecto) |
| **Inyección de pegado automática** | Simula Ctrl+V después de pegar (para apps que necesitan el pegado simulado) |
| **Escribir para buscar** | Empieza a buscar en cuanto escribes |
| **Restablecer vista al pegar** | Activado por defecto. Vuelve a la vista y carpeta configuradas después de pegar y limpia la búsqueda antes de reabrir la ventana |
| **Ruta del editor de imágenes** | Ejecutable personalizado para la inspección externa de imágenes |
| **Conservar formato enriquecido al copiar y pegar** | Mantiene el canal secundario RTF/HTML para destinos enriquecidos; al desactivarlo se pega siempre texto plano |

---

## Notificaciones

| Opción | Descripción |
|---|---|
| **Notificaciones activadas** | Interruptor maestro |
| **Mostrar mensajes de acción** | Avisos de confirmación de acciones |
| **Avisos de duplicados** | Notificaciones de detección de duplicados |
| **Posición** | 5 ubicaciones (predeterminado: abajo al centro) |
| **Monitor** | Monitor principal o una pantalla concreta |
| **Duración** | Corta (1,5 s), Normal (3 s), Larga (5 s), Muy larga (8 s) |
| **Acción al hacer clic** | Ninguna, Cerrar, Abrir, Visor del sistema, Alternar anclaje |
| **Notificación de prueba** | Envía un aviso de ejemplo |
| **Horario silencioso** | Franja diaria de inicio y fin que suprime los avisos rutinarios y sus sonidos, mientras las alertas críticas siguen disponibles |

### Pausa de notificaciones (bandeja)

El elemento **Pausar notificaciones** del menú de la bandeja las pausa durante 1, 6, 12 o 24 horas, o hasta que las reactives. No es un interruptor de Configuración: la elección se hace en la bandeja, se guarda con tus ajustes y sobrevive a los reinicios.

Mientras la pausa está activa, esta pestaña muestra un banner con la hora de reanudación (o «Hasta que las vuelvas a activar») y un botón **Reanudar ahora**. El menú de la bandeja refleja el mismo estado con un elemento ámbar **Reanudar notificaciones**.

- Se suprimen los avisos rutinarios y los sonidos de captura, duplicado e inicio, mientras las alertas de error siguen apareciendo.
- La captura del portapapeles no se ve afectada.
- El **horario silencioso** sigue siendo una programación diaria independiente, descrita en [Notificaciones](Notifications-es).

---

## COMPACT

| Opción | Descripción |
|---|---|
| **Altura de fila** | Altura de las filas de clips |
| **Altura automática** | Ajusta la fila al contenido |
| **Vista rápida activada** | Vista previa al pasar el cursor |
| **Mostrar barra de desplazamiento / icono de origen / hora / icono de tipo / número** | Interruptores de detalle de las filas |
| **Barra lateral plegada** | Plega la barra lateral de carpetas de forma predeterminada |
| **Diseño de carpetas** | Barra lateral (vertical) o barra horizontal |
| **Numeración de Clips** | Posicional o cuenta atrás |

---

## Modo Pantalla Completa

| Opción | Descripción |
|---|---|
| **Escala de cuadrícula** | Nivel de zoom (porcentaje, 60 % – 175 %) |
| **Columnas de cuadrícula** | Número de columnas (automático o fijo) |
| **Mostrar barra de desplazamiento / icono de origen / hora / icono de tipo / número** | Interruptores de detalle de las tarjetas |
| **Mostrar HUD** | Pistas de atajos + insignia del atajo global en la barra de título |
| **Mostrar vista rápida** | Vista previa ampliada al pasar el cursor por una tarjeta |
| **Filtro de tipo** | Chip de filtro predeterminado |

La visibilidad del panel de detalles y el zoom del texto persisten entre sesiones. El zoom de imagen es independiente y no cambia el zoom del texto.

---

## Carpetas

Gestiona las carpetas en un solo lugar: crear, renombrar (con una acción de lápiz dedicada), eliminar, reordenar (arrastrar) y elegir iconos y colores personalizados. La vista de carpetas expandida admite hasta 7 elementos cómodamente sin desplazamiento vertical.

---

## Seguridad

| Opción | Descripción |
|---|---|
| **Bloqueo de la app** | Oculta la ventana del portapapeles tras un PIN o contraseña, con clave de recuperación y bloqueo al ocultar. Protege la interfaz; no cifra los archivos en disco |
| **Apps excluidas** | Aplicaciones cuyo contenido del portapapeles nunca se captura. La coincidencia se hace por nombre de ejecutable o ruta completa |

---

## IA

| Opción | Descripción |
|---|---|
| **Proveedor** | OpenAI, DeepSeek, Kimi, Gemini, Grok, Meta (Muse Spark), Personalizado |
| **Clave de API** | Clave de API del proveedor |
| **Modelo** | Nombre del modelo (lista desplegable con los modelos del proveedor, o personalizado) |
| **URL base** | Se rellena automáticamente según el proveedor; editable para endpoints personalizados |
| **Prompt / Título: Resumir, Traducir, Explicar código, Corregir gramática** | Prompt y nombre visible personalizados por acción, con restablecimiento y descripciones |

Consulta [Acciones de IA](AI-Actions-es) para más detalles.

---

## Respaldo y Datos

### Almacenamiento de Datos
- Lectura del **tamaño de la base de datos**
- Botón **Abrir directorio de datos**

### Gestión de Datos
| Acción | Descripción |
|---|---|
| **Limpiar historial** | Elimina todos los clips (con confirmación) |
| **Cargar clips de ejemplo** | Muestra temporalmente clips de demostración (los clips reales no se eliminan) |

### Copia de Seguridad y Restauración

La exportación e importación manual, y las copias automáticas diarias, están documentadas en [Copias de seguridad](Backup-es).

## Logros y progreso

El progreso es opcional, exclusivamente local y está activado de forma predeterminada. La pestaña muestra totales acumulados, días activos, la fecha original del perfil y los logros a largo plazo.

| Opción | Descripción |
|---|---|
| **Progreso de uso** | Activa o desactiva los contadores locales nuevos sin borrar el progreso existente |
| **Notificaciones de logros** | Muestra u oculta los avisos de desbloqueo de forma independiente |
| **Reiniciar progreso** | Borra contadores y logros desbloqueados sin eliminar clips |

La fecha original del perfil se conserva al reiniciar el progreso. Consulta [Logros y progreso](Achievements-and-Progress-es) para ver la lista completa de hitos y el comportamiento de las copias.
