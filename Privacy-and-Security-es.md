[English](Privacy-and-Security) · **Español**

# Privacidad y seguridad

CyberPaste está diseñado con la privacidad como principio fundamental. El historial del portapapeles, las imágenes y los ajustes permanecen en local. Las comprobaciones de actualización opcionales contactan con GitHub, y las acciones de IA envían el contenido seleccionado solo después de configurar un proveedor y realizar una acción explícita. Los servidores de destino pueden ver tu dirección IP.

---

## Arquitectura local-first

### Almacenamiento de datos
Todos los datos del portapapeles se guardan en local:
- **Base de datos:** SQLite en `%APPDATA%\CyberPaste\cyber_paste.db`
- **Sin sincronización en la nube:** el historial del portapapeles, las imágenes y los ajustes no se sincronizan con un servicio en la nube
- **Sin analíticas:** cero telemetría ni seguimiento de uso
- **Sin cuenta:** ni registro ni servidor de cuentas

### Qué permanece en local
| Dato | Ubicación |
|---|---|
| Historial del portapapeles | Base de datos SQLite local |
| Ajustes | Archivo de configuración local |
| Claves de API de IA | Valor protegido con DPAPI dentro del archivo de ajustes local |
| Lista de apps excluidas | Ajustes locales |
| Imágenes | `%APPDATA%\CyberPaste\images` |

### Qué sale de tu equipo
Las siguientes funciones opcionales usan solicitudes de red:
- **Peticiones de IA:** el contenido del clip seleccionado y el prompt de la acción se envían al proveedor de IA configurado después de una acción explícita
- **Comprobaciones al iniciar:** cuando están activadas, CyberPaste contacta con el feed de actualizaciones de GitHub Releases al arrancar
- **Comprobaciones manuales:** Acerca de → Buscar ahora contacta con GitHub Releases cuando lo solicitas
- **Solicitudes de notas de versión:** al consultar las notas de la versión se solicitan a GitHub
- **Star en GitHub:** al pulsar Star en Acerca de, Más o la bandeja se usa tu propia sesión de GitHub CLI para marcar el repositorio; si la CLI no está disponible, se abre su página en el navegador

Los servidores de destino pueden ver tu dirección IP.

---

## Aplicaciones excluidas

### ¿Por qué excluir aplicaciones?
Algunas aplicaciones manejan datos sensibles que no deberían guardarse en el historial del portapapeles:
- Gestores de contraseñas (KeePass, Bitwarden, 1Password)
- Aplicaciones bancarias
- Software de historiales médicos
- Cualquier app con información confidencial

### Cómo excluir aplicaciones
1. Ve a **Configuración → Seguridad → Apps excluidas**
2. Añade el ejecutable a la lista

### Coincidencia de exclusión
CyberPaste comprueba ambos:
- **Nombre de proceso** — p. ej. `keepass.exe`
- **Ruta completa del ejecutable** — p. ej. `C:\Program Files\KeePass\keepass.exe`

La coincidencia no distingue mayúsculas de minúsculas.

Cuando una app excluida es el origen de un evento del portapapeles:
- El clip no se guarda
- No se muestra ninguna notificación
- El evento del portapapeles se descarta silenciosamente

---

## Filtrado automático de ruido del portapapeles

CyberPaste descarta automáticamente los eventos vacíos de vaciado del portapapeles, el texto que solo contiene espacios y los datos RTF sin contenido útil.

- La comprobación se ejecuta antes de crear la entrada en el historial, está siempre activa y no tiene interruptor en Configuración.
- Examina el contenido en sí, así que un clip válido no se rechaza solo porque Windows no pueda identificar la aplicación de origen.
- Consulta [Motor del portapapeles](Clipboard-Engine-es).

---

## Retención de datos

### Eliminación automática
- **Límite del Historial** — Solo se conservan los N clips más recientes (control deslizante 50 – 1000, predeterminado 300)
- **Eliminación automática del historial** (Configuración → Portapapeles) depura los clips no anclados más antiguos cuando se activa (desactivada de forma predeterminada)

### Qué está protegido del borrado automático
- **Clips anclados** — Nunca se eliminan automáticamente

### Eliminación manual
- Eliminar clips individuales (tecla Supr o menú contextual)
- Eliminar varios clips por lote
- Limpiar todo el historial (Configuración → Respaldo y Datos, con confirmación; también en el menú de la barra de título)

---

## Seguridad de la base de datos

### Cifrado en reposo
La base de datos SQLite es un archivo estándar sin cifrar:
- Se puede abrir con cualquier navegador de SQLite
- Las claves de API de IA se protegen con DPAPI de Windows y se guardan con el prefijo `dpapi:` en `%APPDATA%\me.cybergems.cyberpaste\settings.json`; las claves antiguas en texto plano se migran al cargar los ajustes
- Para entornos sensibles, considera la protección a nivel de sistema operativo (BitLocker, permisos de cuenta de usuario estándar)

---

## Exportación y copias de seguridad

La exportación e importación de la copia completa, incluida la instantánea de progreso local, están documentadas en [Copias de seguridad](Backup-es). Allí también se explica cómo guardar un solo clip con **Guardar como**.

## Privacidad de la IA

Al usar funciones de IA:
- Solo se envía el contenido del clip seleccionado (como mensaje de usuario, con tu prompt como mensaje del sistema)
- No se incluye el historial ni los metadatos
- La comunicación es directa entre tu equipo y el proveedor de IA
- Para la máxima privacidad, usa modelos locales de Ollama

### Almacenamiento de la clave de API
Las claves de API de los proveedores de IA:
- Se cifran con DPAPI de Windows y se guardan en local en el archivo de ajustes (prefijo `dpapi:`)
- Nunca se transmiten salvo a la API del proveedor
- Se pueden eliminar en cualquier momento (borra el campo en Configuración → IA)

### Política de privacidad

La declaración completa de la app, con la lista de conexiones automáticas y cómo desactivarlas, está en [PRIVACY.es.md](https://github.com/CyberGems/CyberPaste/blob/main/PRIVACY.es.md). La declaración general de la suite está en [cybergems.org/es/privacy](https://cybergems.org/es/privacy).

