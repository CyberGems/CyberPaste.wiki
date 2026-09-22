# OCR & Image Viewer

CyberPaste includes a full-screen image viewer with local OCR text extraction, allowing you to view clipboard images and pull text out of them without leaving the app.

---

## Image Viewer

### Opening the Viewer
- Right-click an image clip → **View** (preview modal) or **Open full viewer** (full-screen window)
- **Extract text (OCR)** from the same context menu opens the viewer with the OCR drawer

### Viewer Features
| Feature | Description |
|---|---|
| **Zoom** | Mouse wheel or buttons, 5% – 800% |
| **Pan** | Click and drag when zoomed in |
| **Fit to window** | Auto-fits the image when opened |
| **Actual size** | Double-click toggles between fit and 1:1 |
| **Copy** | Copy the image back to the clipboard |
| **Save As** | Export the image as a PNG through the native Windows dialog |
| **OCR drawer** | In-viewer panel with the extracted text (copy / close) |
| **Window memory** | Size, position and maximized state are remembered |
| **Title-bar menu** | Full window menu (since v1.20) |

The viewer can save the displayed image as a PNG. Other image editing operations still use the configured external editor.

### External Editor
Configure an external image editor:
1. Go to Settings → General
2. Set **Image editor path** to your preferred editor
3. Right-click an image clip → **Open external viewer**

---

## OCR Text Extraction

### How OCR Works
1. Right-click an image clip → **Extract text (OCR)** (or open the OCR drawer from the viewer)
2. CyberPaste uses the Windows.Media.Ocr API; fully local, nothing leaves your machine
3. The image is preprocessed and upscaled before recognition for better accuracy
4. Text is reconstructed with layout awareness (line grouping and indentation estimation)
5. Results appear in the viewer's OCR drawer and can be opened as an editable result dialog

### Smart Post-Processing
- **Indent estimation** — Median character width is used to convert pixel indents into spaces
- **Spanish diacritics correction** — Common missing-accent patterns are fixed automatically

### OCR Result Dialog
- Extracted text in an editable text box
- **Copy** button
- **Save As** button (exports the OCR result as a text file)
- **Save to clip** button (creates a new text clip)
- **Auto-copy** toggle (persisted per installation; on by default)

> ℹ️ The dialog does not show detected language or confidence scores.

### Supported Languages
Windows Media OCR works with the languages installed on your system:
- CyberPaste requests your chosen language and falls back to the user profile languages
- Coverage depends on your Windows language packs

### OCR Tips
1. **High resolution** — Larger images give better results (upscaling is applied automatically)
2. **Good contrast** — Dark text on light background works best
3. **Straight orientation** — Avoid skewed or rotated text

---

## Image Storage

### Capture
Images are captured from the clipboard:
- Full image bytes stored in the SQLite database
- Thumbnails generated for the grid
- Full files persisted under `%APPDATA%\CyberPaste\images` and cleaned up when clips are pruned
