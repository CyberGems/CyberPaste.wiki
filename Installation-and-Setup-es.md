[English](Installation-and-Setup) · **Español**

# Instalación y configuración

Esta guía cubre la instalación de CyberPaste, la compilación desde el código fuente y cómo mantenerlo actualizado.

---

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **Sistema operativo** | Windows 10 de 64 bits o posterior |
| **Arquitectura** | x64 |
| **Procesador** | Doble núcleo a 1 GHz o equivalente |
| **Memoria** | 2 GB |
| **Espacio en disco** | ~50 MB |
| **Entorno de ejecución** | WebView2 Evergreen Runtime (el instalador lo descarga; la versión portable lo requiere instalado) |
| **Privilegios** | Usuario estándar |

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

> El asistente de instalación pregunta el idioma al iniciarse: inglés, español, alemán, francés, italiano o portugués de Brasil. Esta elección afecta solo al instalador; el idioma de la app se ajusta en la configuración rápida o en Configuración. El instalador también ofrece la opción **Iniciar con Windows**, desmarcada por defecto.

### Portable
1. Descarga el `CyberPaste_<versión>_x64-portable.zip` más reciente desde [Releases](https://github.com/CyberGems/CyberPaste/releases/latest)
2. Extráelo en una carpeta con permisos de escritura
3. Ejecuta `CyberPaste.exe`

**Portable frente a instalada:**
- Guarda su propio perfil en una carpeta `data` junto a `CyberPaste.exe`; si borras la carpeta portable borras ese perfil. La versión instalada sigue usando `%APPDATA%\CyberPaste`
- Para llevar tu historial actual, cierra CyberPaste y copia el contenido de `%APPDATA%\CyberPaste` en la carpeta `data` portable antes del primer inicio
- No registra el inicio automático de Windows ni se actualiza sola (para actualizar: cierra CyberPaste, descarga el siguiente ZIP y sustituye el ejecutable)
- No ejecutes a la vez las versiones portable e instalada: comparten el mismo monitor del portapapeles, el atajo global y la integración con la bandeja
- WebView2 debe estar ya disponible en el sistema (no se incluye)

> Las notas de la versión incluyen **sumas de comprobación SHA256** para que verifiques el instalador o el ZIP portable descargado.

### Windows SmartScreen

Windows puede mostrar una advertencia de SmartScreen la primera vez que ejecutes el instalador de CyberPaste; es normal hasta que Windows gana reputación suficiente para el archivo. Lo mismo puede ocurrir al iniciar la versión portable. (Las sumas de comprobación verifican la integridad del archivo; SmartScreen es una advertencia independiente basada en la reputación.)

Para continuar:

1. Haz clic en **Más información**.
2. Haz clic en **Ejecutar de todos modos**.

---

## Primer arranque

En el primer inicio con un perfil nuevo, CyberPaste abre la configuración rápida de tres pasos:

1. **Bienvenida**: elige el idioma de la interfaz, el tema y el tinte de acento
2. **Vista y ejemplos**: elige **COMPACT** o **Completa** y si quieres incluir cinco clips de ejemplo en el idioma elegido
3. **Listo**: revisa el atajo que abre CyberPaste y, si quieres, copia una frase de práctica para probar la captura

Usa **Omitir** o el botón de cerrar para terminar antes; los perfiles existentes omiten la configuración rápida y la captura empieza al cerrarla. Al reabrirla, tu historial se conserva y no se vuelven a añadir clips de ejemplo. Para volver a abrirla, usa **Configuración → General → Configuración rápida → Mostrar configuración rápida**.

---

## Compilar desde el código fuente

### Requisitos previos
| Herramienta | Versión |
|---|---|
| **Node.js** | 20.19+ (CI usa 20, 22 y 24 en distintos workflows) |
| **Rust** | Estable actual (CI usa `dtolnay/rust-toolchain@stable`) |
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

CyberPaste puede arrancar automáticamente al iniciar sesión. El instalador ofrece **Iniciar con Windows** desmarcado por defecto en instalaciones nuevas; las actualizaciones conservan tu elección.

### Activar/desactivar
- **Configuración** → General → **Iniciar con Windows**
- O bien: Configuración de Windows → Aplicaciones → Inicio → Activar CyberPaste

### Cómo funciona
CyberPaste y su instalador escriben la misma entrada bajo `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, con la ruta del ejecutable entre comillas y `--autostart`. Al arrancar y al abrir Configuración, la app sincroniza su interruptor guardado con la entrada real del registro. El desinstalador elimina la entrada de inicio.

> Desde **v1.19.1**, la entrada Run se escribe con la **ruta del ejecutable entre comillas**, lo que corrige el inicio automático cuando CyberPaste está instalado en `C:\Program Files\...` (antes la ruta sin comillas con espacios nunca arrancaba, incluso con la opción activada).

---

## Actualización automática

CyberPaste utiliza el actualizador de Tauri. Tauri verifica las firmas de los paquetes de actualización, mientras que el instalador distribuido no está firmado con Authenticode.

### Cómo funciona
Las comprobaciones están activadas por defecto. Desactiva **Configuración → General → Otros → Avisos de actualización** para evitar la comprobación al iniciar, o elige **Acerca de → Buscar ahora** para comprobar manualmente.
Una actualización disponible abre el mismo aviso flotante en **Completo** y **COMPACT**, también accesible desde el indicador de la barra de título.
Permite descargar, descargar en segundo plano, cancelar, omitir una versión y **Reiniciar para actualizar**.
Las actualizaciones internas no están disponibles en ediciones portable ni de tienda.

### Ajustes de actualización
| Opción | Descripción |
|---|---|
| **Avisos de actualización** | Comprobaciones al iniciar en Configuración → General → Otros; activadas por defecto |

### Actualización manual
1. Abre **Acerca de** desde **Ayuda** o la marca de la ventana → **Buscar ahora**
2. O bien: descarga el instalador NSIS más reciente desde [Releases](https://github.com/CyberGems/CyberPaste/releases/latest) y ejecútalo

---

## Ubicación de los datos

### Ubicaciones predeterminadas
| Dato | Ubicación |
|---|---|
| **Base de datos** | `%APPDATA%\CyberPaste\cyber_paste.db` |
| **Imágenes** | `%APPDATA%\CyberPaste\images\` |
| **Ajustes** | `%APPDATA%\CyberPaste\settings.json` |
| **Registros** (compilaciones de release) | `%LOCALAPPDATA%\me.cybergems.cyberpaste\logs\` |

> ℹ️ La base de datos, las imágenes y el archivo de ajustes viven bajo `%APPDATA%\CyberPaste`, que es la carpeta de perfil propia de la app y lo único que [`get_data_dir()`](https://github.com/CyberGems/CyberPaste/blob/main/src-tauri/src/lib.rs) resuelve para los datos de perfil. Los registros son la excepción: usan el directorio de registros de Tauri bajo el identificador `me.cybergems.cyberpaste`. En compilaciones de depuración, los registros van a stdout/webview en lugar de a archivos.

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
- Base de datos, imágenes y ajustes (`%APPDATA%\CyberPaste`)

### Entrada de inicio automático
- Una desinstalación normal elimina la entrada `CyberPaste` bajo `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, tanto si **Iniciar con Windows** estaba activado como si no
- Las actualizaciones y las desinstalaciones en modo actualización conservan la entrada para que la elección del usuario sobreviva a la actualización

> ⚠️ Para eliminar todos los datos, borra manualmente `%APPDATA%\CyberPaste` después de desinstalar.
