[English](Backup) · **Español**

# Copias de seguridad

Una copia de CyberPaste es un único archivo JSON con clips, carpetas, imágenes, configuración y progreso local. No hay un botón aparte de "exportar ajustes" ni de "restablecer valores": la copia incluye tu configuración e importar una copia reemplaza el estado actual. Todo está en **Configuración → Respaldo y Datos → Copia de Seguridad y Restauración**.

## Exportar copia

1. Ve a Configuración → Respaldo y Datos → Copia de Seguridad y Restauración
2. Pulsa **Exportar copia**

El archivo contiene clips, carpetas, imágenes, configuración y progreso local. El formato es JSON estándar y puede procesarse con otras herramientas.

## Importar copia

1. Ve a Configuración → Respaldo y Datos → Copia de Seguridad y Restauración
2. Pulsa **Importar copia** y confirma

La aplicación pide confirmación y luego se recarga con los datos restaurados. Las copias antiguas sin instantánea de progreso siguen siendo importables y no borran el progreso local existente.

## Copias automáticas

Las copias automáticas están activadas por defecto y se ejecutan una vez al día mientras CyberPaste está abierto, en segundo plano:

| Ajuste | Opciones / Predeterminado |
|---|---|
| **Copia automática** | Activada por defecto |
| **Carpeta de copias** | La carpeta `Backups` dentro de la carpeta de datos de CyberPaste por defecto, o cualquier carpeta que elijas |
| **Copias a conservar** | 1, 2, 3 (predeterminado), 5, 10 o 20; las copias antiguas se eliminan solo después de guardar correctamente una nueva |
| **Crear copia ahora** | Crea una copia sin esperar a la ejecución diaria |

Las copias se llaman `CyberPaste Backup YYYY-MM-DD_HH-MM-SS.json`.

## Progreso y logros

Las copias incluyen la instantánea de progreso:

- La fecha original del perfil
- Los totales de progreso de por vida
- Los resúmenes de actividad diaria
- Los logros desbloqueados y sus fechas de desbloqueo

El progreso se guarda aparte de las filas del portapapeles, así que borrar clips, depurar el historial o cambiar el límite del historial no elimina los logros. Consulta [Logros y progreso](Achievements-and-Progress-es) para los hitos en sí.

## Clips individuales

Para guardar un elemento en lugar de toda la biblioteca, usa **Guardar como** desde el menú contextual de un clip o desde su ventana de contenido. Admite imágenes, texto, HTML, RTF y URL, se queda en local y no modifica el clip original.

## Relacionado

- [Configuración](Settings-es) — almacenamiento de datos, borrar historial y el resto de la pestaña
- [Privacidad y seguridad](Privacy-and-Security-es) — qué guarda la copia y cómo eliminar datos
- [Logros y progreso](Achievements-and-Progress-es) — estadísticas locales e hitos
