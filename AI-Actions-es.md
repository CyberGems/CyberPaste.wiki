[English](AI-Actions) · **Español**

# Acciones de IA

CyberPaste incluye acciones de IA opcionales que procesan el texto del portapapeles bajo demanda: resumir, traducir, explicar código y corregir gramática. Están inactivas hasta que conectas un proveedor compatible con OpenAI, y CyberPaste funciona completamente sin ellas.

No se realiza ninguna solicitud al modelo hasta que configures un proveedor y ejecutes una acción.

---

## Resumen

Las acciones de IA procesan el contenido de un clip mediante prompts personalizables:
- Haz clic derecho en cualquier clip → **Acciones de IA** → Elige la acción
- O usa los botones de IA del panel de detalles
- El resultado aparece en un diálogo con opción de copia

### Flujo de trabajo
1. Selecciona un clip (texto, código, enlace o HTML/RTF, que se reducen a texto plano)
2. Abre las acciones de IA (clic derecho o panel de detalles)
3. Elige una acción (Resumir, Traducir, etc.)
4. La IA procesa el contenido
5. Consulta el resultado en el diálogo
6. Copia el resultado

> ℹ️ Se necesita una clave de API. Las imágenes no son compatibles; la IA solo trabaja con contenido de texto.

> ℹ️ El último resultado de cada acción se guarda en caché en los metadatos del clip (`ai_summary`, `ai_translation`, `ai_explanation`, `ai_grammar_fix`).

---

## Acciones inteligentes

### Acciones integradas
| Acción | Prompt predeterminado |
|---|---|
| **Resumir** | «Resume este contenido de forma concisa.» |
| **Traducir** | Bidireccional: español ↔ inglés; cualquier otro idioma se traduce al inglés |
| **Explicar código** | «Explica este fragmento de código.» |
| **Corregir gramática** | «Corrige la gramática y la ortografía.» |

### Personalización
Cada una de las cuatro acciones se puede personalizar:
- **Nombre visible personalizado** (aparece en los menús; de forma predeterminada usa la etiqueta localizada)
- **Prompt personalizado** (se usa como prompt del sistema)

> ℹ️ No puedes crear acciones nuevas más allá de estas cuatro y no hay ajustes de proveedor por acción: el proveedor es global (Configuración → IA).

---

## Proveedores compatibles

### Proveedores integrados
Al seleccionar un proveedor se rellenan automáticamente su URL base y su modelo predeterminado; solo tienes que añadir tu clave de API. En el campo de modelo puedes escribir cualquier modelo de la lista del proveedor (o cualquier otro nombre).

| Proveedor | URL base predeterminada | Modelo predeterminado |
|---|---|---|
| **OpenAI** | `https://api.openai.com/v1` | `gpt-5.6-luna` |
| **DeepSeek** | `https://api.deepseek.com` | `deepseek-v4-flash` |
| **Kimi** (Moonshot AI) | `https://api.moonshot.ai/v1` | `kimi-k2.6` |
| **Gemini** | `https://generativelanguage.googleapis.com/v1beta/openai` | `gemini-3.5-flash` |
| **Grok** (xAI) | `https://api.x.ai/v1` | `grok-4.6` |
| **Meta** (Muse Spark) | `https://api.meta.ai/v1` | `muse-spark-1.3` |

### Modelos disponibles por proveedor
| Proveedor | Modelos en la app |
|---|---|
| **OpenAI** | GPT-5.6 Luna *(rápido y económico, predeterminado)* · GPT-5.6 Terra *(equilibrado)* · GPT-5.6 Sol *(insignia)* · GPT-6 Astra *(el más capaz)* |
| **DeepSeek** | V4 Flash *(predeterminado)* · V4 Pro |
| **Kimi** | K2.6 *(predeterminado)* · K2.5 · K3 *(insignia)* |
| **Gemini** | 3.1 Flash-Lite · 3.5 Flash *(predeterminado)* · 3.8 Flash · 3.1 Pro |
| **Grok** | 4.6 *(predeterminado)* · 4.5 · 4.3 |
| **Meta** | Muse Spark 1.3 *(más reciente, predeterminado)* · 1.2 · 1.1 |

Se puede introducir manualmente cualquier otro nombre de modelo (el campo pasa a modo personalizado cuando el valor no está en la lista).

### Proveedor personalizado
CyberPaste habla con todos los proveedores mediante el formato OpenAI Chat Completions (`POST {base_url}/chat/completions`), así que funciona cualquier servicio que use ese protocolo:

| Endpoint | URL base | Modelo |
|---|---|---|
| **Ollama** (local, totalmente sin conexión) | `http://localhost:11434/v1` | Cualquier modelo descargado (p. ej. `llama3`) |
| **Cualquier API compatible con OpenAI** | La URL de tu endpoint | El nombre de tu modelo |

### Configuración del proveedor
| Opción | Descripción |
|---|---|
| **Proveedor** | Elegir de la lista o personalizado |
| **Clave de API** | Tu clave de API del proveedor |
| **Modelo** | Nombre del modelo (p. ej. «gpt-4o», «llama3») |
| **URL base** | URL del endpoint de API personalizado |

---

## Configuración

### Ajustes del proveedor
1. Ve a Configuración → IA
2. Selecciona tu proveedor
3. Introduce la clave de API
4. Elige el modelo (o escribe un nombre personalizado)
5. Para proveedores personalizados, introduce la URL base

### Prompts personalizados
Cada acción usa un prompt que se envía como **prompt del sistema**; el contenido del clip se envía siempre como mensaje de usuario:
- Los prompts predeterminados ya vienen configurados
- Edita los prompts en Configuración → IA (Intro confirma cada campo)
- El editor de prompts de la v1.20 añade controles de renombrado/restablecimiento y descripciones para cada campo, con marcadores de posición predeterminados veraces

### Ejemplo de prompt personalizado
Como el contenido del clip llega como mensaje de usuario, tu prompt solo tiene que describir qué hacer con él:
```
Resume el siguiente texto en 3 viñetas.
```

---

## Diálogo de resultado de IA

Tras el procesamiento, el diálogo de resultado muestra:
- El título de la acción
- El resultado generado por la IA
- Un botón **Copiar** para copiar el resultado

> ℹ️ No hay botones de Reemplazar ni Regenerar; vuelve a ejecutar la acción desde el menú contextual para regenerar, y pega o edita manualmente para sustituir el contenido.

---

## Consejos para mejores resultados

1. **Sé concreto en los prompts** — Tu prompt es el mensaje del sistema; incluye el formato, la longitud y el estilo deseados
2. **Usa bloques de código** — Para explicar código, especifica el lenguaje en tu prompt
3. **Divide el contenido largo** — Los clips muy extensos pueden superar el límite de tokens del proveedor
4. **Usa modelos locales** — Ollama para contenido sensible en privacidad

---

## Nota de privacidad

Al usar IA:
- El contenido del clip se envía al proveedor de API configurado
- Ningún otro modelo o proveedor recibe la carga útil de la acción.
- Para la máxima privacidad, usa una instancia local de Ollama (Proveedor personalizado → `http://localhost:11434/v1`)
- Las claves de API se guardan únicamente en local
