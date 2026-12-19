[English](Notifications) · **Español**

# Notificaciones

CyberPaste usa avisos emergentes HUD inteligentes para informarte de los eventos del portapapeles sin interrumpir tu trabajo.

---

## Tipos de notificación

### Notificaciones del portapapeles
| Evento | Contenido |
|---|---|
| **Clip capturado** | Título por tipo (Texto/Código/Imagen/Enlace/Archivo copiado) más la vista previa del clip |
| **Duplicado detectado** | Aviso del tipo «Ya está en el historial», con su propio sonido |
| **Corte detectado** | Indicador de corte para capturas de Ctrl+X / Mayús+Supr |
| **Confirmaciones de acciones** | Anclar/desanclar, mover a carpeta, mover al principio/final, etc. (condicionado por **Mostrar mensajes de acción**) |
| **Éxito / Error / Info** | Resultados genéricos de acciones de la app |

### Notificaciones del sistema
| Evento | Contenido |
|---|---|
| **Actualización disponible** | Abre el aviso flotante de actualización compartido en Completo o COMPACT. |
| **Bienvenida** | Se muestra al iniciar |
| **Errores** | Avisos discretos cuando una acción falla |

---

## Avisos de actualización

Los avisos de actualización son paneles internos compartidos, no avisos HUD.

Las comprobaciones están activadas por defecto. Desactiva **Configuración → General → Otros → Avisos de actualización** para evitar la comprobación al iniciar, o elige **Acerca de → Buscar ahora** para comprobar manualmente.
Una actualización disponible abre el mismo aviso flotante en **Completo** y **COMPACT**, también accesible desde el indicador de la barra de título.
Permite descargar, descargar en segundo plano, cancelar, omitir una versión y **Reiniciar para actualizar**.
Las actualizaciones internas no están disponibles en ediciones portable ni de tienda.

---

## Apariencia de los avisos

### Estilo HUD
Los avisos aparecen como tarjetas compactas:
- Posición en esquina o borde (configurable)
- Se cierran solos tras la duración configurada
- **Barra de progreso** con la cuenta atrás del tiempo restante
- Animaciones suaves

### Posición de los avisos
| Posición |
|---|
| **Arriba a la izquierda** · **Arriba a la derecha** · **Abajo a la izquierda** · **Abajo al centro** *(predeterminado)* · **Abajo a la derecha** |

### Opciones de los avisos
| Opción | Descripción |
|---|---|
| **Activados** | Interruptor maestro de avisos |
| **Posición** | Ubicación en pantalla (5 opciones, predeterminado abajo al centro) |
| **Duración** | Tiempo que permanecen visibles (predeterminado 3000 ms) |
| **Aviso de duplicado** | Muestra las notificaciones de detección de duplicados |
| **Monitor** | Monitor de destino de los avisos |
| **Acción al hacer clic** | Qué ocurre al hacer clic en un aviso |
| **Mostrar mensajes de acción** | Avisos de confirmación de acciones |

### Horario silencioso

Activa el **Horario silencioso** en Configuración → Notificaciones y elige una hora de inicio y otra de fin. Durante la franja configurada se suprimen las notificaciones no críticas y sus sonidos asociados. Las alertas críticas siguen apareciendo.

El horario silencioso cubre los sonidos de captura, duplicado, copia, bienvenida y demás respuesta rutinaria. No desactiva la captura del portapapeles ni elimina notificaciones del historial.

### Pausar notificaciones desde la bandeja

Elige **Pausar notificaciones** en el menú de la bandeja para silenciarlas temporalmente sin cambiar tus ajustes:

| Duración | Comportamiento |
|---|---|
| **Durante 1, 6, 12 o 24 horas** | Las notificaciones se reanudan automáticamente a la hora elegida. 24 horas se marca como sugerido |
| **Hasta que las vuelva a activar** | Permanece en pausa hasta que las reanudes |

Mientras la pausa está activa, la bandeja muestra un elemento ámbar **Reanudar notificaciones** con la hora de reanudación (o «En pausa hasta que las vuelvas a activar»), y un clic pone fin a la pausa. Configuración → Notificaciones refleja el estado en un banner con un botón **Reanudar ahora**. La pausa se guarda con tus ajustes, sobrevive a los reinicios y las pausas temporizadas expiran por sí solas sin necesidad de limpieza.

Se suprimen todos los avisos rutinarios, incluidos los sonidos de captura, duplicado e inicio; las alertas de error siguen apareciendo. La captura del portapapeles continúa, así que los clips siguen entrando en tu historial. Esta pausa es independiente del **horario silencioso**, que sigue una programación diaria.

---

## Acciones al hacer clic en un aviso

Configura qué ocurre al hacer clic en un aviso:
| Acción | Descripción |
|---|---|
| **Ninguna** | El clic no hace nada |
| **Cerrar** | Descarta el aviso (predeterminado) |
| **Abrir** | Abre la ventana principal del portapapeles |
| **Visor del sistema** | Abre el clip en el visor del sistema (p. ej. una imagen) |
| **Alternar anclaje** | Ancla/desancla el clip capturado |

---

## Configuración de sonido

### Sonidos incluidos
Tres sonidos WAV integrados, reproducidos mediante el motor MCI de Windows:
- **Captura** — se reproduce cuando se guarda un clip
- **Duplicado** — se reproduce cuando se detecta un duplicado
- **Activación / inicio** — se reproduce al arrancar

No se necesitan archivos externos; si falta un archivo de sonido, la reproducción se omite silenciosamente.

### Sonidos personalizados
Puedes apuntar los sonidos de captura e inicio a tus propios archivos:
1. Ve a Configuración → General → Sonidos
2. Define una ruta de sonido personalizada para la captura o el inicio
3. Activa cada evento de sonido de forma independiente (sonido de captura, sonido de inicio)

### Formatos admitidos
**WAV** y **MP3** (mediante Windows MCI). El volumen sigue al volumen del sistema.

---

## Privacidad de las notificaciones

Los avisos muestran la misma **vista previa del clip** que las tarjetas del portapapeles: no existe un modo «ocultar contenido». Si una aplicación de origen es sensible, añádela a la lista de **Aplicaciones Ignoradas** (Configuración → Seguridad) para que nada de ella se capture ni se notifique.
