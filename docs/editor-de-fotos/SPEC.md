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

The screen always shows a large preview and **one panel of controls for the current step**. There is no step indicator (it was removed to keep the screen simple). The person can go back to an earlier step without losing work.

Steps: **single photo** = Fotos → Texto → Guardar. **Collage** = Fotos → Ajustar → Texto (first photo) → Texto (second photo) → Guardar.

### Step 0 — Inicio
Two large buttons. For **1 second** after one is clicked, all clicks are ignored, so the second click of a double-click doesn't open the file picker.
- **"Una foto"**: edit a single photo (add text only).
- **"Dos fotos juntas"**: make a collage.

### Step 1 — Elegir fotos
- One large **"Elegir foto"** button per slot, which opens the system file picker. Drag and drop is **not** supported, so the only way is to click. For a single photo, the panel also has a big **"Elegir foto"** button.
- Accepts any image the browser can open (JPG, PNG, WebP; HEIC only where the browser supports it, which in practice means Safari). If a file can't be opened, show: *"No se pudo abrir esta foto. Prueba con otra."*
- Each loaded photo shows a thumbnail with a **"Cambiar foto"** button always visible on top of the photo, near its bottom edge. Clicking the photo itself also opens the picker.
- **Single photo:** as soon as the photo loads, the app goes straight to the Texto step and opens the "Escribe el texto" box. If the person cancels, they stay on the Texto step.
- **Collage:** **"Siguiente"** becomes active once both photos are loaded (hint: *"Cuando tengas las dos fotos, pulsa «Siguiente»"*).

### Step 2 — Ajustar (collage only; skipped for a single photo)
- **Layout toggle:** two large picture buttons, **"Lado a lado"** and **"Una encima de otra"**.
- **"Intercambiar fotos"** button swaps the two photos.
- **Adjusting the crop:** each photo fills exactly half of the frame. The person drags a photo with the mouse to choose which part is shown. When the mouse is over a photo, that half gets a white outline and a label *"✥ Arrastra para mover la foto"*, or *"Pulsa «Acercar» para poder moverla"* if the photo already fits exactly and can't move.
- **Per-photo controls:** one compact row of three buttons for each photo: **＋ Acercar**, **− Alejar**, **⟲ Centrar** (resets position and zoom). Zoom can't go below the level where the photo fills its half, so gaps can't appear.
- **Everything fits without scrolling** on a typical laptop window (checked at 1280×760).

### Step 3 — Texto (one step per photo; every text step is optional)
- **One text box per text step.** Single photo: one Texto step. Collage: two Texto steps, titled *"Texto para la foto de la izquierda/derecha"* (or *de arriba/de abajo*).
- The **"Añadir texto"** button is shown only while the step has no text. It opens a large text box (multi-line allowed) with **"Aceptar"** and **"Cancelar"**.
- The new text starts in the centre of the photo the step is about. It can then be **placed anywhere** on the image, including over the other photo. In each step only that step's text can be dragged or edited; the other text is shown but not interactive. The person can:
  - **Drag** it to place it.
  - Use its controls, which are always visible while a text exists (it is selected automatically and shown with a dashed frame). Clicking outside the text does nothing:
    - **Edit text** ("Cambiar texto")
    - **Font** ("Letra"): 2 buttons, **Normal** (Helvetica Neue Bold, the default) and **A mano** (Bradley Hand Bold, handwritten). Each button shows "Aa" in its font.
    - **Size**: a slider with a small "A" and *Pequeño* on the left and a big "A" and *Muy grande* on the right. The text on the photo changes size live while dragging. Large thumb for easy grabbing; arrow keys also work.
    - **Colour**: 8 large swatches (white, black, yellow, red, blue, green, brown, fuchsia)
    - **Delete** ("Borrar texto"), with a confirmation
- Deleting the text brings back the "Añadir texto" button.
- **Readability:** text always gets an automatic contrasting outline (dark outline on light colours, light outline on dark colours) and a soft shadow, so it stays readable on any photo.
- **Fonts:** only fonts installed on every Mac, so the file stays self-contained and the preview and the saved file look the same: Helvetica Neue Bold (falls back to Helvetica or Arial) and Bradley Hand Bold (falls back to the generic `cursive`). The outline is thinner for Bradley Hand (11% of the font size instead of 16%) so its strokes stay clean.

### Step 4 — Guardar
- Shows the final preview and one large **"Guardar foto"** button. The image size is not shown.
- Saves `foto-AAAA-MM-DD-HHMM.jpg` (see §9 for the save dialog). Afterwards the panel says where it was saved (*"La foto se guardó en la carpeta Descargas con el nombre…"*), with a smaller **"Guardarla otra vez"** button.
- **After saving, the photo is dimmed** and a box on top of it shows *"✓ Foto guardada"* and a big **"Empezar de nuevo"** button, so it's clear this photo is done. There is no separate "Hacer otra foto" button.

### Always available
- **"Atrás"** on every step after Inicio.
- **"Empezar de nuevo"** (top right) returns to the start screen, asking for confirmation only if there are unsaved changes.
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
- **Safety cap:** if the output would exceed **16,384 px on a side** or **~50 megapixels** in total (browser canvas and memory limits), it is scaled down proportionally to fit. This only happens with very large originals.
- Zooming in beyond 1× doesn't change the output size; the zoomed area is scaled up to fill the cell.

### 5.5 Text geometry
- Text position is stored **relative to the whole output image** (centre point, as fractions 0–1 of width and height). Each text also records which text step it belongs to (`slot` 0 or 1); it is not tied to a photo's half.
- Text size is stored as a **fraction of the output image's shorter side**, any value from 4% (Pequeño) to 16% (Muy grande); new texts start at 11%. Line height is 1.2×.
- Outline width = 16% of the font size (11% for Bradley Hand), drawn centred on the letter edges. Shadow blur ≈ 8% of the font size.
- Text is word-wrapped onto extra lines so no line is wider than 95% of the image; the chosen size is always kept. The dashed text box is always exactly 95% of the image width (not fitted to the words), so it looks the same whatever is typed. Only a single word longer than that width shrinks the text to fit (all modes). Line breaks typed by the user are kept. The text box in the editing dialog is centred, like the text on the photo. Text can still extend past the top/bottom or the sides when dragged there; whatever falls outside is cut off. While dragging, the text's centre is kept inside the image.

### 5.6 Export
- Rendered on an offscreen canvas at full output resolution.
- `canvas.toBlob('image/jpeg', 0.95)`. Quality 0.95 is visually lossless, and 1.0 roughly doubles the file size with no visible gain.
- Download through a temporary `<a download>` element and an object URL.
- A *"Guardando…"* overlay is shown while encoding, because large images can take a few seconds.

## 6. Interface and accessibility

- Base font size **20 px**, buttons **at least 56 px tall** with an icon **and** a word (never an icon alone).
- High contrast with a light background, and one accent colour for the main action of each step.
- No hover-only features, double-clicks, right-clicks or keyboard shortcuts are required. Everything works with a single click or drag. (The Ajustar hover label is an extra hint; the panel also explains dragging.)
- Large drag targets: the whole photo half, and the whole text block plus padding.
- Plain, friendly language (informal *tú*) with no technical words (no "canvas", "resolución", "exportar", "píxel").
- **Gender-neutral wording:** no adjectives that agree with the reader's gender (e.g. no *"listo/lista"*; use *"Cuando tengas las dos fotos…"*, *"Aceptar"*, *"Foto guardada"*).
- Errors are explained in a sentence and say what to do next.
- Layout adapts to the window size. The preview always fits the available space.

## 7. Architecture

- **One file:** `index.html` (served at `…/editor-de-fotos/` on GitHub Pages), made up of `<style>`, markup, and one `<script>` with no dependencies.
- **State** is a single plain object:
  ```js
  state = {
    mode: 'single' | 'collage',
    step: 'inicio' | 'fotos' | 'ajustar' | 'texto0' | 'texto1' | 'guardar',
    layout: 'horizontal' | 'vertical',
    photos: [{ bitmap, w, h, zoom, panX, panY }, ...], // pan as fractions
    texts:  [{ slot, content, x, y, size, color, font: 'sans' | 'script' }], // at most one per text step
    dirty, saved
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
  - text with several lines at several slider sizes and colour, dragged to the corners
  - the saved JPG opened in Preview/Photos shows the expected pixel size and matches the screen
- Automated smoke test, if Playwright is available: load generated test images, run the collage flow, export, and check the output's dimensions.

## 9. Decisions

1. **Platform: macOS.** Safari opens iPhone **HEIC** photos directly; Chrome can't. If a HEIC file fails to open, the error message tells the person to use Safari.
2. **JPEG quality: 0.95.**
3. **Saving: "Guardar como".** Where the browser supports `window.showSaveFilePicker` (Chrome, Edge), the standard macOS save dialog opens with the dated name pre-filled, so the person picks the folder and name. Safari has no such API, so it falls back to the normal download (to *Descargas*, unless Safari is set to "Preguntar para cada descarga", in which case Safari shows its own dialog). The dialog is opened *before* the image is rendered, so the click still counts as a user gesture. If the person cancels the dialog, nothing happens.
4. **Size cap** (§5.4) set to **50 megapixels**, a safer limit for Safari's canvas memory.

## 10. Mode "Varias fotos" (scattered prints collage)

A third option on the start screen, **"Varias fotos"**. It makes a collage that looks like printed photos dropped on a table: each photo has a thin white border, is slightly tilted, and they overlap to fill the canvas.

### Decisions
- **Canvas:** **portrait 3:4 (3000 × 4000)** or **square (3600 × 3600)**, chosen automatically for the best fit, with portrait preferred. (Each photo is only a part of the canvas, so the "as large as the photos allow" rule from the other modes doesn't apply.)
- **Background:** black.
- **Photos:** 2 to 12.
- **Control:** automatic layout plus a **"🔀 Otra distribución"** button that tries a new random layout. No dragging of individual photos (for now).
- **Text:** one text box, same as the single-photo mode.

### Flow
Fotos → Distribución → Texto → Guardar.

1. **Fotos:** the stage shows a grid of thumbnails, each with an always-visible **"✕ Quitar"** button, plus a **"＋ Añadir fotos"** tile while there are fewer than 12. The panel has a big **"＋ Añadir fotos"** button, a count (*"Tienes 5 de 12 fotos"*), and a note that several can be chosen at once (⌘-click in the file window). If more files are picked than fit, only the first ones are added and a message says so. Photos that can't be opened are skipped, with a message. **"Siguiente"** is active once there are at least 2 photos.
2. **Distribución:** shows the collage and a big **"🔀 Otra distribución"** button. A hint says that photos can be added or removed with **"Atrás"**. Adding or removing photos creates a new layout.
3. **Texto** and **Guardar:** same as the other modes.

### Layout algorithm
Goal: fill the canvas with **little or no overlap**. (An earlier version scattered oversized prints at random; that overlapped too much.)

1. **Tile the canvas exactly** with rows or columns of photos, like Google Photos galleries. In a row, all photos share one height and their widths add up to the canvas width (columns work the same way with the axes swapped). Rows are then stretched to the canvas height. This changes every cell's shape by the same factor `m`, and `|ln m|` measures how much cropping or black space that costs.
2. **Search:** for each canvas shape, try 400 random arrangements (photo order, rows vs columns, where the rows break). Cost = `|ln m| + 0.45 · ln(largest cell / smallest cell) + canvas bias` (square +0.06, so portrait is preferred). The bias stops one photo from becoming huge and another tiny.
3. **Variety:** pick at random among the near-best arrangements (within 0.04 of the best cost), so "Otra distribución" gives a different result each time.
4. **Cell → print:** leave a small black margin (1.2% of the canvas width). The print takes the shape closest to its cell's that needs **at most 12% cropping** of the photo (centred crop); any remaining mismatch becomes black space. Rotate it by a random 1.5°–5° either way. Scale it so the tilted print, white border included, fits inside its own cell, then enlarge it by up to 6% at random, so corners may just touch. Nudge it a little within any free space.
5. **Random drawing order**, and the white border (3%) and soft shadow as before.

"🔀 Otra distribución" just runs this again.
