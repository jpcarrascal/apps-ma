# Editor de Fotos — Specification

A very simple photo editor for an older, non-technical user. It ships as **one self-contained HTML file** (HTML + CSS + JS inline, no network access, no external fonts or libraries), copied to the computer and opened by double-clicking.

## 1. Goals

1. Make a **two-photo collage** (side by side or stacked) with **no empty space**.
2. Add **text** on top of one photo or of the collage.
3. **Save as .jpg** at the highest resolution the source photos allow.
4. Be usable without help: large controls, plain Spanish, one clear step at a time, nothing that can't be undone.

## 2. Non-goals (v1)

Filters, brightness and contrast, freehand cropping of a single photo, stickers, more than two photos, borders between photos, saving or reopening projects, sharing or uploading. Everything runs locally and nothing leaves the computer.

## 3. Users and environment

- **User:** an older person with limited computer experience, possibly reduced eyesight and less precise mouse control.
- **Platform:** a current desktop browser (Chrome, Safari, Edge or Firefox) opening the file from disk (`file://`).
- **Language:** all interface text in **Spanish**.

## 4. User flow

The screen always shows a large preview and **one panel of controls for the current step**. A step indicator at the top shows where the person is (e.g. `1 Fotos › 2 Ajustar › 3 Texto › 4 Guardar`). They can go back to an earlier step without losing work.

### Step 0 — Inicio
Two large buttons:
- **"Una foto"**: edit a single photo (add text only).
- **"Dos fotos juntas"**: make a collage.

### Step 1 — Elegir fotos
- One large **"Elegir foto"** button per slot. It opens the system file picker; dragging a file onto the slot also works.
- Accepts any image the browser can open (JPG, PNG, WebP; HEIC only where the browser supports it, which in practice means Safari). If a file can't be opened, show: *"No se pudo abrir esta foto. Pruebe con otra."*
- Each loaded photo shows a thumbnail with a **"Cambiar"** button.
- **Single photo:** as soon as the photo loads, the app goes straight to the Texto step and opens the "Escriba el texto" box. If the person cancels, they stay on the Texto step.
- **Collage:** **"Siguiente"** becomes active once both photos are loaded.

### Step 2 — Ajustar (collage only; skipped for a single photo)
- **Layout toggle:** two large picture buttons, **"Lado a lado"** and **"Una encima de otra"**.
- **"Intercambiar fotos"** button swaps the two photos.
- **Adjusting the crop:** each photo fills exactly half of the frame. The person drags a photo with the mouse to choose which part is shown. A hint reads *"Arrastre cada foto para elegir qué parte se ve."*
- **Per-photo controls:** one compact row of three buttons for each photo: **＋ Acercar**, **− Alejar**, **⟲ Centrar** (resets position and zoom). Zoom can't go below the level where the photo fills its half, so gaps can't appear.
- **Everything fits without scrolling** on a typical laptop window (checked at 1280×760).

### Step 3 — Texto
- **One text box only (for now).** The **"Añadir texto"** button is shown only while there's no text. It opens a large text box (multi-line allowed) with **"Listo"** and **"Cancelar"**.
- The new text appears in the centre of the image. The person can:
  - **Drag** it to place it.
  - Use its controls, which are always visible while a text exists (it is selected automatically and shown with a dashed frame). Clicking outside the text does nothing:
    - **Edit text** ("Cambiar texto")
    - **Size**: 4 large buttons, *Pequeño / Mediano / Grande / Muy grande*
    - **Colour**: 8 large swatches (white, black, yellow, red, blue, green, pink, orange)
    - **Delete** ("Borrar texto"), with a confirmation
- Deleting the text brings back the "Añadir texto" button.
- **Readability:** text always gets an automatic contrasting outline (dark outline on light colours, light outline on dark colours) and a soft shadow, so it stays readable on any photo.
- **Font:** one bold, highly readable system sans-serif (Helvetica/Arial family). Using a system font keeps the file self-contained and means the preview and the export look the same.

### Step 4 — Guardar
- Shows the final preview and one large **"Guardar foto"** button.
- Saves `foto-AAAA-MM-DD-HHMM.jpg` through the browser's download, which normally lands in **Descargas**. Afterwards: *"¡Listo! La foto se guardó en la carpeta Descargas."*
- Shows the output size in simple terms, e.g. *"Tamaño: 6000 × 4000 píxeles"*.
- **"Hacer otra"** returns to the start, asking for confirmation if the work hasn't been saved.

### Always available
- **"Atrás"** on every step after Inicio.
- **"Empezar de nuevo"**, with the confirmation *"¿Seguro? Se perderán los cambios."*
- If the person tries to close the tab with unsaved work, the browser shows its standard warning.

## 5. Image rules

### 5.1 Orientation
Photos are drawn upright according to their EXIF orientation. Modern browsers do this by default for `<img>` and canvas `drawImage`, and loading through `createImageBitmap(file, {imageOrientation: 'from-image'})` makes it explicit.

### 5.2 Single photo
Output = the photo at its **native pixel size**, not cropped or resized, with the text drawn on top.

### 5.3 Collage geometry
- **Layouts:** side by side (cells left and right) or stacked (cells top and bottom). The two cells are always the **same size** and touch exactly, with no gap or border.
- **Cell shape (aspect ratio):** chosen automatically to minimise cropping: the **geometric mean** of the two photos' aspect ratios (`sqrt(a1 * a2)`, where `a = width / height`). Two portrait photos give a portrait cell, and a mix gives something in between.
- **Crop at zoom 1:** each photo is scaled to *cover* its cell (like CSS `object-fit: cover`) and centred. Pan offset and zoom (1×–4×) are stored per photo. Panning is clamped so the photo always covers its cell.

### 5.4 Collage output resolution
- For each photo, compute the largest cell it can fill at zoom 1 **without upscaling** (its native crop size at the cell's aspect ratio).
- **Output cell size = the larger of the two.** The higher-resolution photo keeps all of its detail and the smaller one is scaled up to match. The result can't exceed what the source photos provide, which is the limitation you said was acceptable.
- Output size: side by side = `2·cellW × cellH`; stacked = `cellW × 2·cellH`.
- **Safety cap:** if the output would exceed **16,384 px on a side** or **~50 megapixels** in total (browser canvas and memory limits), it is scaled down proportionally to fit. This only happens with very large originals, and the Guardar step then mentions it.
- Zooming in beyond 1× doesn't change the output size; the zoomed area is scaled up to fill the cell.

### 5.5 Text geometry
- Text position is stored **relative to the output image** (centre point, as fractions 0–1 of width and height).
- Text size is stored as a **fraction of the output image's shorter side**: Pequeño 4%, Mediano 7%, Grande 11%, Muy grande 16%. Line height is 1.2×.
- Outline width ≈ 12% of the font size. Shadow blur ≈ 8% of the font size.
- Text may extend past the image edges; whatever falls outside is cut off. While dragging, the text's centre is kept inside the image.

### 5.6 Export
- Rendered on an offscreen canvas at full output resolution.
- `canvas.toBlob('image/jpeg', 0.95)`. Quality 0.95 is visually lossless, and 1.0 roughly doubles the file size with no visible gain.
- Download through a temporary `<a download>` element and an object URL.
- A *"Guardando…"* overlay is shown while encoding, because large images can take a few seconds.

## 6. Interface and accessibility

- Base font size **20 px**, buttons **at least 56 px tall** with an icon **and** a word (never an icon alone).
- High contrast with a light background, and one accent colour for the main action of each step.
- No hover-only features, double-clicks, right-clicks or keyboard shortcuts are required. Everything works with a single click or drag.
- Large drag targets: the whole photo half, and the whole text block plus padding.
- Plain, polite language (formal *usted*) with no technical words (no "canvas", "resolución", "exportar", "píxel" outside the size note).
- Errors are explained in a sentence and say what to do next.
- Layout adapts to the window size. The preview always fits the available space.

## 7. Architecture

- **One file:** `index.html` (served at `…/editor-de-fotos/` on GitHub Pages), made up of `<style>`, markup, and one `<script>` with no dependencies.
- **State** is a single plain object:
  ```js
  state = {
    mode: 'single' | 'collage',
    step: 0..4,
    layout: 'horizontal' | 'vertical',
    photos: [{ bitmap, w, h, zoom, panX, panY }, ...], // pan as fractions
    texts:  [{ id, content, x, y, size, color }],
    selectedTextId, dirty
  }
  ```
- **One render function**, `render(ctx, outW, outH, {forExport})`, draws photos and text for a given target size. The on-screen preview calls it with the display size (multiplied by `devicePixelRatio`), and export calls it with the full output size. This guarantees the saved file matches the preview.
- **Pointer handling:** Pointer Events (mouse, touch and pen). Hit-testing works out whether a drag lands on a text (text wins) or on a photo half (pans the photo, collage only, in step 2).
- **Memory:** photos are decoded once into `ImageBitmap`. The preview draws from them directly, scaled down by the canvas.

## 8. Testing

- Manual checklist, run in Chrome and Safari:
  - portrait + portrait, landscape + landscape, and portrait + landscape, in both layouts
  - a photo with an EXIF rotation (taken with a phone held sideways)
  - very large (48 MP) and very small (640 px) photos together
  - text with several lines in each size and colour, dragged to the corners
  - the saved JPG opened in Preview/Photos shows the expected pixel size and matches the screen
- Automated smoke test, if Playwright is available: load generated test images, run the collage flow, export, and check the output's dimensions.

## 9. Decisions

1. **Platform: macOS.** Safari opens iPhone **HEIC** photos directly; Chrome can't. If a HEIC file fails to open, the error message tells the person to use Safari.
2. **JPEG quality: 0.95.**
3. **Saving: "Guardar como".** Where the browser supports `window.showSaveFilePicker` (Chrome, Edge), the standard macOS save dialog opens with the dated name pre-filled, so the person picks the folder and name. Safari has no such API, so it falls back to the normal download (to *Descargas*, unless Safari is set to "Preguntar para cada descarga", in which case Safari shows its own dialog). The dialog is opened *before* the image is rendered, so the click still counts as a user gesture. If the person cancels the dialog, nothing happens.
4. **Size cap** (§5.4) set to **50 megapixels**, a safer limit for Safari's canvas memory.
