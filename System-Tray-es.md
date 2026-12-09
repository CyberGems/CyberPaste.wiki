[English](System-Tray) · **Español**

# Bandeja del sistema

CyberPaste es un gestor del portapapeles que vive en la bandeja. El icono abre su propio menú emergente, en el tema y el idioma de la app (inglés, español, alemán, francés, italiano y portugués).

---

## Tarjeta principal

| Elemento | Acción |
|---|---|
| **Cabecera** | Logo de CyberPaste, nombre y versión. Al hacer clic se abre **Acerca de**. Cuando hay una actualización disponible aparece un punto verde pulsante junto a la versión. |
| **Mostrar / Ocultar** | Muestra u oculta la ventana de CyberPaste. Junto al elemento se muestra el atajo global (`Ctrl+Shift+V` por defecto). |
| **Pausar monitoreo / Reanudar monitoreo** | Detiene o reinicia la captura del portapapeles. La fila se vuelve ámbar mientras el monitoreo está pausado. |
| **Pausar notificaciones** | Abre el panel de pausa descrito abajo. |
| **Reanudar notificaciones** | Sustituye a la fila anterior mientras hay una pausa activa, muestra la hora de reanudación y termina la pausa con un clic. |
| **Bloquear ahora / Desbloquear...** | Solo aparece cuando el bloqueo de la app está activado. **Bloquear ahora** bloquea la app al momento; una vez bloqueada, la fila pasa a **Desbloquear...** y trae al frente la ventana bloqueada para introducir el PIN. |
| **Configuración...** | Abre la configuración de CyberPaste. |
| **Ayuda** | Abre el panel de ayuda. |
| **Más de CyberGems** | Abre el panel del suite. Se oculta cuando las recomendaciones de apps están desactivadas. |
| **Salir** | Cierra CyberPaste. |

### Panel Pausar notificaciones

| Elemento | Resultado |
|---|---|
| **Por 1 hora** | Silencia las notificaciones rutinarias durante 60 minutos. |
| **Por 6 horas** | Silencia las notificaciones rutinarias durante 6 horas. |
| **Por 12 horas** | Silencia las notificaciones rutinarias durante 12 horas. |
| **Por 24 horas** (Sugerida) | Silencia las notificaciones rutinarias durante un día. |
| **Hasta que las reactive** | Pausa indefinida, que se termina a mano desde la bandeja o desde Configuración → Notificaciones. |

Los avisos rutinarios permanecen en silencio hasta que termina la pausa, mientras la captura del portapapeles sigue funcionando. La pausa solo afecta a las notificaciones, no a lo que CyberPaste registra.

---

## Ayuda

| Elemento | Acción |
|---|---|
| **Fijar icono en la bandeja...** | Abre el aviso animado de anclaje con un acceso directo a la configuración de iconos de la barra de tareas de Windows. |
| **Documentación online** | Abre el wiki de CyberPaste. |
| **Preguntas frecuentes** | Abre las FAQ del wiki. |
| **Registro de cambios** | Abre la lista de versiones. |
| **Sitio web** | Abre cybergems.org. |
| **Donar** | Abre la sección de donaciones del repositorio. |
| **Acerca de...** | Abre Acerca de CyberPaste. |
| **Buscar actualizaciones...** | Busca una versión nueva a petición. |

Los tooltips de la bandeja se limitan a 63 caracteres y usan puntos suspensivos cuando se truncan. La casilla del aviso de anclaje sigue el tema de la app y empieza marcada, así que al cerrarlo no vuelve a aparecer.

---

## Más de CyberGems

La cabecera del panel es un enlace de marca CyberGems al sitio web, seguida de una fila por app recomendada y una entrada **Ver todas en cybergems.org**.

---

## Notas de comportamiento

- El menú es una ventana aparte: se cierra al perder el foco, al hacer clic fuera o con `Esc`.
- **Marca al pasar el cursor**: En las cabeceras de la Tarjeta principal y Más de CyberGems, la marca y el icono se iluminan a la vez. Ambos iconos de marca comparten el mismo efecto de zoom sutil.
- Las versiones portable e instalada comparten el mismo monitor del portapapeles, el atajo global y la integración con la bandeja, así que no las ejecutes a la vez.
- Si no se capturan elementos, comprueba que CyberPaste sigue en la bandeja antes de revisar la lista de apps ignoradas. Consulta [Preguntas frecuentes](FAQ-es) y [Notificaciones](Notifications-es).
