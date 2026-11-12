[English](Installation-and-Setup) · **Español**

# Instalación y configuración

Esta guía cubre la instalación de CyberPaste, la compilación desde el código fuente y cómo mantenerlo actualizado.

---

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **Sistema operativo** | Windows 10 (64 bits) o posterior |
| **Arquitectura** | x64 |
| **WebView2** | Necesario: el instalador lo bootstrap automáticamente; la versión portable requiere que ya esté presente |
| **Runtime** | Ninguno (Tauri incluye todas las demás dependencias) |
| **Espacio en disco** | ~50 MB |
| **RAM** | 2 GB |

---

## Métodos de instalación

### WinGet (próximamente)

La compatibilidad con WinGet está prevista, pero `CyberGems.CyberPaste` todavía no se ha publicado en la fuente oficial de la comunidad de WinGet. Por tanto, el siguiente comando **todavía no está disponible**:

```powershell
winget install CyberGems.CyberPaste
```

Hasta que se publique el paquete, usa el instalador NSIS o el ZIP portable de más abajo. Esta sección se actualizará cuando esté disponible el identificador oficial del paquete.

### Instalador (NSIS)
1. Descarga el instalador `*-setup.exe` más reciente desde [Releases](https://github.com/CyberGems/CyberPaste/releases/latest)
2. Ejecuta el instalador; te permite elegir una instalación **por usuario** o **por equipo (Program Files)**
3. Sigue el asistente de instalación
4. Inicia CyberPaste

### Portable
1. Descarga el `CyberPaste_<versión>_x64-portable.zip` más reciente desde [Releases](https://github.com/CyberGems/CyberPaste/releases/latest)
2. Extráelo en una carpeta con permisos de escritura
3. Ejecuta `CyberPaste.exe`

**Portable frente a instalada:**
- Comparte los mismos datos de usuario y ajustes que la versión instalada; eliminar la carpeta portable **no** borra tu historial del portapapeles
- No registra el inicio automático de Windows ni se actualiza sola (para actualizar: cierra CyberPaste, descarga el siguiente ZIP y sustituye el ejecutable)
- No ejecutes a la vez las versiones portable e instalada: comparten el mismo monitor del portapapeles, el atajo global, la integración con la bandeja y el perfil
- WebView2 debe estar ya disponible en el sistema (no se incluye)

> Las notas de la versión incluyen **sumas de comprobación SHA256** para que verifiques el instalador o el ZIP portable descargado.

### Windows SmartScreen

Windows puede mostrar una advertencia de SmartScreen la primera vez que ejecutes el instalador de CyberPaste; es normal hasta que Windows gana reputación suficiente para el archivo. Lo mismo puede ocurrir al iniciar la versión portable. (Las sumas de comprobación verifican la integridad del archivo; SmartScreen es una advertencia independiente basada en la reputación.)

Para continuar:

1. Haz clic en **Más información**.
2. Haz clic en **Ejecutar de todos modos**.

---

## Compilar desde el código fuente

### Requisitos previos
| Herramienta | Versión |
|---|---|
| **Node.js** | 18+ (CI usa Node 20) |
| **Rust** | 1.77+ |
| **npm** | Se incluye con Node.js |

### Preparación

```powershell
# Clonar el repositorio
git clone https://github.com/CyberGems/CyberPaste.git
cd CyberPaste

# Instalar dependencias
npm install

# Ejecutar en modo desarrollo
npm run tauri dev
```

### Compilar para producción

```powershell
npm run tauri build
```

El instalador generado estará en:
```
src-tauri/target/release/bundle/nsis/CyberPaste_<versión>_x64-setup.exe
```

---

## Inicio automático

CyberPaste puede arrancar automáticamente al iniciar sesión:

### Activar/desactivar
- **Configuración** → General → **Iniciar con Windows**
- O bien: Configuración de Windows → Aplicaciones → Inicio → Activar CyberPaste

### Cómo funciona
CyberPaste se registra en el inicio de Windows mediante el plugin de autostart de Tauri, escribiendo una entrada bajo `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.

> Desde **v1.19.1**, la entrada Run se escribe con la **ruta del ejecutable entre comillas**, lo que corrige el inicio automático cuando CyberPaste está instalado en `C:\Program Files\...` (antes la ruta sin comillas con espacios nunca arrancaba, incluso con la opción activada).

---

## Actualización automática

CyberPaste distribuye actualizaciones firmadas mediante el plugin de actualización de Tauri.

### Cómo funciona
1. Cuando **Actualizaciones automáticas** está activado, CyberPaste consulta el feed de actualizaciones (`latest.json` en GitHub Releases) al iniciar
2. Cuando hay una actualización disponible se te avisa en tres sitios:
   - Una notificación emergente
   - Una **píldora de actualización** plegable en la barra de título de la ventana (desde v1.19.0)
   - La ventana **Acerca de**, con un control **Comprobar ahora**
3. Abre el modal de actualización y haz clic en **Descargar**
4. La actualización se descarga y su **firma se verifica** antes de instalarse
5. CyberPaste se reinicia con la versión nueva

### Ajustes de actualización
| Opción | Descripción |
|---|---|
| **Actualizaciones automáticas** | Comprueba si hay versiones nuevas al iniciar (interruptor en la ventana Acerca de) |

### Actualización manual
1. Abre **Acerca de** (menú de la barra de título o la marca de la ventana) → **Comprobar ahora**
2. O bien: descarga el instalador NSIS más reciente desde [Releases](https://github.com/CyberGems/CyberPaste/releases/latest) y ejecútalo

> ℹ️ Las **versiones portable** no comprueban ni instalan actualizaciones automáticamente; descarga el siguiente ZIP portable, cierra CyberPaste y sustituye el ejecutable.

---

## Ubicación de los datos

### Ubicaciones predeterminadas
| Dato | Ubicación |
|---|---|
| **Base de datos** | `%APPDATA%\CyberPaste\cyber_paste.db` |
| **Imágenes** | `%APPDATA%\CyberPaste\images\` |
| **Ajustes** | `%APPDATA%\me.cybergems.cyberpaste\settings.json` |
| **Registros** (compilaciones de release) | `%LOCALAPPDATA%\me.cybergems.cyberpaste\logs\` |

> ℹ️ La base de datos y las imágenes viven bajo `CyberPaste`; el archivo de ajustes y los registros usan el identificador de app `me.cybergems.cyberpaste` (los directorios de datos y registros de Tauri). En compilaciones de depuración, los registros van a stdout/webview en lugar de a archivos.

---

## Desinstalación

### Desinstalación estándar
1. Configuración de Windows → Aplicaciones → Aplicaciones instaladas
2. Busca CyberPaste → Haz clic en **Desinstalar**

### Qué se elimina
- Archivos del programa
- Accesos directos del menú Inicio
- La carpeta de instalación recordada (se guarda en el registro para restaurarla al reinstalar)

### Qué se conserva
- Base de datos e imágenes (`%APPDATA%\CyberPaste`)
- Ajustes (`%APPDATA%\me.cybergems.cyberpaste`)

### Entrada de inicio automático
- Si desactivas **Iniciar con Windows** en Configuración antes de desinstalar, la entrada Run se elimina limpiamente
- Si la opción estaba activada, la entrada bajo `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` puede permanecer; elimínala manualmente (o vuelve a ejecutar la app antigua, desactívala y desinstala)

> ⚠️ Para eliminar todos los datos, borra manualmente `%APPDATA%\CyberPaste` y `%APPDATA%\me.cybergems.cyberpaste` después de desinstalar.
