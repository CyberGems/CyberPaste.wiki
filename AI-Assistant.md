# AI Assistant

CyberPaste includes an AI assistant that can process your clipboard content with smart actions like summarizing, translating, explaining code, and fixing grammar. It works with any OpenAI-compatible API provider.

---

## Overview

The AI assistant processes clip content through customizable prompts:
- Right-click any clip → **AI Actions** → Choose action
- Or use the detail panel AI buttons
- Results appear in a dialog with copy option

### Workflow
1. Select a clip (text or code)
2. Open AI actions (right-click or detail panel)
3. Choose an action (Summarize, Translate, etc.)
4. AI processes the content
5. View result in dialog
6. Copy result or replace original clip

---

## Smart Actions

### Default Actions
| Action | Description |
|---|---|
| **Summarize** | Condense long text into key points |
| **Translate** | Translate text to another language |
| **Explain Code** | Explain what code does in plain language |
| **Fix Grammar** | Correct grammar and spelling errors |

### Custom Actions
Create your own AI actions with:
- Custom name (displayed in menu)
- Custom prompt template
- Independent provider settings

---

## Supported Providers

### Built-in Providers
Selecting a provider auto-fills its base URL and default model — you only add your API key. Any other model from the same provider can be typed into the model field.

| Provider | Default Base URL | Default Model |
|---|---|---|
| **OpenAI** | `https://api.openai.com/v1` | `gpt-5.6-luna` |
| **DeepSeek** | `https://api.deepseek.com` | `deepseek-v4-flash` |
| **Kimi** (Moonshot AI) | `https://api.moonshot.ai/v1` | `kimi-k2.6` |
| **Gemini** | `https://generativelanguage.googleapis.com/v1beta/openai` | `gemini-3.5-flash` |
| **Grok** (xAI) | `https://api.x.ai/v1` | `grok-4.6` |
| **Meta** (Muse Spark) | `https://api.meta.ai/v1` | `muse-spark-1.3` |

### Custom Provider
CyberPaste talks to every provider through the OpenAI Chat Completions format (`POST {base_url}/chat/completions`), so anything speaking that protocol works:

| Endpoint | Base URL | Model |
|---|---|---|
| **Ollama** (local, fully offline) | `http://localhost:11434/v1` | Any pulled model (e.g., `llama3`) |
| **Any OpenAI-compatible API** | Your endpoint URL | Your model name |

### Provider Configuration
| Setting | Description |
|---|---|
| **Provider** | Select from list or custom |
| **API Key** | Your provider API key |
| **Model** | Model name (e.g., "gpt-4o", "llama3") |
| **Base URL** | Custom API endpoint URL |

---

## Configuration

### Provider Settings
1. Go to Settings → AI
2. Select your provider
3. Enter API key
4. Choose model (or enter custom name)
5. For custom providers, enter base URL

### Custom Prompts
Each action uses a prompt template:
- Default prompts are pre-configured
- Edit prompts to customize behavior
- Use `{content}` placeholder for clip content
- Use `{language}` for target language (translate)

### Example Custom Prompt
```
Summarize the following text in 3 bullet points:
{content}
```

---

## AI Result Dialog

After processing, the result dialog shows:
- Action name and provider used
- Original content (collapsible)
- AI-generated result
- **Copy** button to copy result
- **Replace** button to overwrite original clip
- **Regenerate** button to retry

---

## Tips for Better Results

1. **Be specific in prompts** — Include desired format, length, style
2. **Use code blocks** — For code explanation, specify the language
3. **Set temperature** — Lower for factual, higher for creative
4. **Chunk large content** — Very long clips may exceed token limits
5. **Use local models** — Ollama for privacy-sensitive content

---

## Privacy Note

When using AI:
- Clip content is sent to the configured API provider
- No data is sent anywhere else
- For maximum privacy, use a local Ollama instance (Custom provider → `http://localhost:11434/v1`)
- API keys are stored locally only
