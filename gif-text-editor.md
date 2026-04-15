gif-text-editor&lt;!doctype html&gt;

&lt;html lang="en"&gt;

&lt;head&gt;

  &lt;meta charset="UTF-8" /&gt;

  &lt;meta name="viewport" content="width=device-width, initial-scale=1.0" /&gt;

  &lt;title&gt;GIF Text Editor&lt;/title&gt;

  &lt;style&gt;

    \* {

      box-sizing: border-box;

    }

    :root {

      --bg: #0f172a;

      --panel: rgba(15, 23, 42, 0.86);

      --border: rgba(148, 163, 184, 0.18);

      --text: #f8fafc;

      --muted: #cbd5e1;

      --soft: #94a3b8;

      --accent1: #3b82f6;

      --accent2: #8b5cf6;

    }

    body {

      margin: 0;

      font-family: Inter, Arial, sans-serif;

      color: var(--text);

      background:

        radial-gradient(circle at top left, rgba(59,130,246,0.18), transparent 30%),

        radial-gradient(circle at bottom right, rgba(168,85,247,0.16), transparent 28%),

        var(--bg);

      min-height: 100vh;

    }

    .page {

      max-width: 1320px;

      margin: 0 auto;

      padding: 24px;

    }

    .layout {

      display: grid;

      grid-template-columns: 360px 1fr;

      gap: 24px;

    }

    .panel {

      background: var(--panel);

      border: 1px solid var(--border);

      border-radius: 20px;

      padding: 24px;

      backdrop-filter: blur(12px);

    }

    h1 {

      margin: 0 0 8px;

      font-size: 2rem;

    }

    .subtext {

      margin: 0 0 24px;

      color: var(--muted);

      line-height: 1.5;

    }

    .field {

      display: block;

      margin-bottom: 18px;

    }

    .field-label {

      display: block;

      margin-bottom: 8px;

      font-weight: 600;

      color: #e2e8f0;

    }

    input\[type="file"\],

    textarea,

    input\[type="range"\],

    input\[type="color"\] {

      width: 100%;

    }

    input\[type="file"\] {

      padding: 10px;

      border-radius: 12px;

      background: #111827;

      border: 1px solid #334155;

      color: var(--text);

    }

    textarea {

      resize: vertical;

      min-height: 110px;

      padding: 12px 14px;

      border-radius: 12px;

      border: 1px solid #334155;

      background: #111827;

      color: var(--text);

      outline: none;

    }

    input\[type="color"\] {

      height: 48px;

      border: none;

      background: transparent;

      cursor: pointer;

    }

    .position-readout {

      color: var(--muted);

      font-size: 0.95rem;

      margin-bottom: 10px;

    }

    .btn {

      border: none;

      border-radius: 12px;

      padding: 12px 16px;

      cursor: pointer;

      font-weight: 700;

      font-size: 15px;

    }

    .btn-primary {

      width: 100%;

      color: white;

      background: linear-gradient(135deg, var(--accent1), var(--accent2));

      margin-top: 8px;

    }

    .btn-primary:disabled {

      opacity: 0.6;

      cursor: not-allowed;

    }

    .btn-secondary {

      background: #1e293b;

      color: var(--text);

      border: 1px solid #334155;

    }

    .status-box {

      margin-top: 18px;

      padding: 14px;

      border-radius: 12px;

      background: #111827;

      border: 1px solid #334155;

      color: var(--muted);

      line-height: 1.5;

      min-height: 56px;

    }

    .download-link {

      display: inline-block;

      margin-top: 14px;

      color: #93c5fd;

      text-decoration: none;

    }

    .preview-title {

      font-size: 1.1rem;

      font-weight: 700;

      margin-bottom: 12px;

    }

    .preview-shell {

      min-height: 520px;

      border-radius: 18px;

      overflow: hidden;

      background: #020617;

      border: 1px solid #334155;

      display: flex;

      align-items: center;

      justify-content: center;

      padding: 18px;

    }

    .empty-preview {

      color: var(--soft);

      text-align: center;

      padding: 24px;

    }

    .preview-stage {

      position: relative;

      display: none;

      max-width: 100%;

      max-height: 78vh;

      line-height: 0;

    }

    .preview-gif {

      display: block;

      max-width: 100%;

      max-height: 78vh;

      object-fit: contain;

      user-select: none;

      pointer-events: none;

      border-radius: 12px;

    }

    .text-overlay {

      position: absolute;

      left: 50%;

      top: 15%;

      transform: translate(-50%, -50%);

      font-family: Impact, Arial Black, sans-serif;

      font-weight: 900;

      font-size: 42px;

      color: white;

      text-align: center;

      white-space: pre-wrap;

      line-height: 1.1;

      text-shadow:

        -2px -2px 0 rgba(0,0,0,0.95),

        2px -2px 0 rgba(0,0,0,0.95),

        -2px 2px 0 rgba(0,0,0,0.95),

        2px 2px 0 rgba(0,0,0,0.95),

        0 0 14px rgba(0,0,0,0.35);

      padding: 8px 12px;

      border-radius: 10px;

      cursor: grab;

      user-select: none;

      touch-action: none;

      max-width: 90%;

      word-break: break-word;

    }

    .text-overlay:active {

      cursor: grabbing;

    }

    .hint {

      margin-top: 12px;

      color: var(--soft);

      font-size: 0.95rem;

    }

    @media (max-width: 980px) {

      .layout {

        grid-template-columns: 1fr;

      }

      .preview-shell {

        min-height: 360px;

      }

    }

  &lt;/style&gt;

&lt;/head&gt;

&lt;body&gt;

  &lt;div class="page"&gt;

    &lt;div class="layout"&gt;

      &lt;aside class="panel"&gt;

        &lt;h1&gt;GIF Text Editor&lt;/h1&gt;

        &lt;p class="subtext"&gt;

          Upload a GIF, add text, drag it anywhere, and download the final animated GIF.

        &lt;/p&gt;

        &lt;label class="field"&gt;

          &lt;span class="field-label"&gt;Upload GIF&lt;/span&gt;

          &lt;input id="gifUpload" type="file" accept="image/gif" /&gt;

        &lt;/label&gt;

        &lt;label class="field"&gt;

          &lt;span class="field-label"&gt;Text&lt;/span&gt;

          &lt;textarea id="textInput" rows="4" placeholder="Write your text..."&gt;Your text here&lt;/textarea&gt;

        &lt;/label&gt;

        &lt;label class="field"&gt;

          &lt;span class="field-label" id="fontSizeLabel"&gt;Font size: 42px&lt;/span&gt;

          &lt;input id="fontSize" type="range" min="16" max="100" value="42" /&gt;

        &lt;/label&gt;

        &lt;label class="field"&gt;

          &lt;span class="field-label"&gt;Text color&lt;/span&gt;

          &lt;input id="textColor" type="color" value="#ffffff" /&gt;

        &lt;/label&gt;

        &lt;div class="field"&gt;

          &lt;span class="field-label"&gt;Text position&lt;/span&gt;

          &lt;div class="position-readout" id="positionReadout"&gt;X: 50% • Y: 15%&lt;/div&gt;

          &lt;button id="resetPosition" class="btn btn-secondary" type="button"&gt;Reset Position&lt;/button&gt;

        &lt;/div&gt;

        &lt;button id="downloadBtn" class="btn btn-primary" type="button" disabled&gt;

          Download GIF

        &lt;/button&gt;

        &lt;a id="downloadAgain" class="download-link" href="#" download style="display:none;"&gt;

          Download again

        &lt;/a&gt;

        &lt;div id="statusBox" class="status-box"&gt;Upload a GIF to begin.&lt;/div&gt;

      &lt;/aside&gt;

      &lt;section class="panel"&gt;

        &lt;div class="preview-title"&gt;Preview&lt;/div&gt;

        &lt;div class="preview-shell"&gt;

          &lt;div id="emptyPreview" class="empty-preview"&gt;

            Upload a GIF to preview it here.

          &lt;/div&gt;

          &lt;div id="previewStage" class="preview-stage"&gt;

            &lt;img id="previewGif" class="preview-gif" alt="GIF preview" /&gt;

            &lt;div id="textOverlay" class="text-overlay"&gt;Your text here&lt;/div&gt;

          &lt;/div&gt;

        &lt;/div&gt;

        &lt;p class="hint"&gt;Drag the text directly on the GIF preview to position it.&lt;/p&gt;

      &lt;/section&gt;

    &lt;/div&gt;

  &lt;/div&gt;

  &lt;script src="https://unpkg.com/gifuct-js/dist/gifuct-js.min.js"&gt;&lt;/script&gt;

  &lt;script src="https://cdnjs.cloudflare.com/ajax/libs/gif.js/0.2.0/gif.js"&gt;&lt;/script&gt;

  &lt;script&gt;

    const gifUpload = document.getElementById("gifUpload");

    const textInput = document.getElementById("textInput");

    const fontSize = document.getElementById("fontSize");

    const fontSizeLabel = document.getElementById("fontSizeLabel");

    const textColor = document.getElementById("textColor");

    const resetPosition = document.getElementById("resetPosition");

    const downloadBtn = document.getElementById("downloadBtn");

    const downloadAgain = document.getElementById("downloadAgain");

    const statusBox = document.getElementById("statusBox");

    const previewStage = document.getElementById("previewStage");

    const previewGif = document.getElementById("previewGif");

    const textOverlay = document.getElementById("textOverlay");

    const emptyPreview = document.getElementById("emptyPreview");

    const positionReadout = document.getElementById("positionReadout");

    const clamp = (value, min, max) =&gt; Math.min(max, Math.max(min, value));

    const state = {

      gifUrl: "",

      gifData: null,

      fileName: "",

      downloadUrl: "",

      isDragging: false,

      isRendering: false,

      xPercent: 50,

      yPercent: 15

    };

    function setStatus(message) {

      statusBox.textContent = message;

    }

    function cleanupGifUrl() {

      if (state.gifUrl) {

        URL.revokeObjectURL(state.gifUrl);

        state.gifUrl = "";

      }

    }

    function cleanupDownloadUrl() {

      if (state.downloadUrl) {

        URL.revokeObjectURL(state.downloadUrl);

        state.downloadUrl = "";

      }

      downloadAgain.style.display = "none";

      downloadAgain.removeAttribute("href");

    }

    function updateDownloadButton() {

      downloadBtn.disabled = !state.gifData || state.isRendering;

      downloadBtn.textContent = state.isRendering ? "Rendering..." : "Download GIF";

    }

    function updateOverlay() {

      textOverlay.textContent = textInput.value || " ";

      textOverlay.style.color = textColor.value;

      textOverlay.style.fontSize = fontSize.value + "px";

      textOverlay.style.left = state.xPercent + "%";

      textOverlay.style.top = state.yPercent + "%";

      fontSizeLabel.textContent = "Font size: " + fontSize.value + "px";

      positionReadout.textContent =

        "X: " + Math.round(state.xPercent) + "% • Y: " + Math.round(state.yPercent) + "%";

    }

    function showPreview() {

      emptyPreview.style.display = "none";

      previewStage.style.display = "inline-block";

    }

    function hidePreview() {

      emptyPreview.style.display = "block";

      previewStage.style.display = "none";

    }

    function updatePositionFromPointer(clientX, clientY) {

      const rect = previewStage.getBoundingClientRect();

      if (!rect.width || !rect.height) return;

      const nextX = clamp(((clientX - rect.left) / rect.width) \* 100, 0, 100);

      const nextY = clamp(((clientY - rect.top) / rect.height) \* 100, 0, 100);

      state.xPercent = nextX;

      state.yPercent = nextY;

      updateOverlay();

    }

    async function handleGifUpload(event) {

      const file = event.target.files && event.target.files\[0\];

      if (!file) return;

      if (file.type !== "image/gif") {

        setStatus("Please upload a GIF file only.");

        return;

      }

      try {

        cleanupGifUrl();

        cleanupDownloadUrl();

        setStatus("Reading GIF...");

        state.fileName = file.name;

        const objectUrl = URL.createObjectURL(file);

        state.gifUrl = objectUrl;

        previewGif.src = objectUrl;

        const buffer = await file.arrayBuffer();

        const parsed = gifuctjs.parseGIF(buffer);

        const frames = gifuctjs.decompressFrames(parsed, true);

        state.gifData = {

          frames,

          width: parsed.lsd.width,

          height: parsed.lsd.height

        };

        showPreview();

        updateDownloadButton();

        updateOverlay();

        setStatus(

          "Loaded " +

            file.name +

            " • " +

            parsed.lsd.width +

            "x" +

            parsed.lsd.height +

            " • " +

            frames.length +

            " frames"

        );

      } catch (error) {

        console.error(error);

        cleanupGifUrl();

        cleanupDownloadUrl();

        state.gifData = null;

        hidePreview();

        updateDownloadButton();

        setStatus("Could not read that GIF.");

      }

    }

    function drawTextOnCanvas(ctx, width, height) {

      const cleanText = textInput.value.trim();

      if (!cleanText) return;

      const stageRect = previewStage.getBoundingClientRect();

      const displayedHeight = stageRect.height || height;

      const scale = height / displayedHeight;

      const exportFontSize = Math.max(12, Number(fontSize.value) \* scale);

      const x = (state.xPercent / 100) \* width;

      const y = (state.yPercent / 100) \* height;

      ctx.save();

      ctx.font = "900 " + exportFontSize + "px Impact, Arial Black, sans-serif";

      ctx.textAlign = "center";

      ctx.textBaseline = "middle";

      ctx.fillStyle = textColor.value;

      ctx.strokeStyle = "rgba(0, 0, 0, 0.92)";

      ctx.lineWidth = Math.max(2, exportFontSize \* 0.12);

      ctx.lineJoin = "round";

      const lines = cleanText.split("\\n");

      const lineHeight = exportFontSize \* 1.15;

      const startY = y - ((lines.length - 1) \* lineHeight) / 2;

      lines.forEach((line, index) =&gt; {

        const lineY = startY + index \* lineHeight;

        ctx.strokeText(line, x, lineY);

        ctx.fillText(line, x, lineY);

      });

      ctx.restore();

    }

    async function downloadEditedGif() {

      if (!state.gifData || state.isRendering) {

        setStatus("Upload a GIF first.");

        return;

      }

      try {

        state.isRendering = true;

        updateDownloadButton();

        cleanupDownloadUrl();

        setStatus("Rendering animated GIF...");

        const { frames, width, height } = state.gifData;

        const baseCanvas = document.createElement("canvas");

        baseCanvas.width = width;

        baseCanvas.height = height;

        const baseCtx = baseCanvas.getContext("2d", { willReadFrequently: true });

        const exportCanvas = document.createElement("canvas");

        exportCanvas.width = width;

        exportCanvas.height = height;

        const exportCtx = exportCanvas.getContext("2d");

        baseCtx.clearRect(0, 0, width, height);

        const encoder = new GIF({

          workers: 2,

          quality: 10,

          width,

          height,

          repeat: 0,

          workerScript: "https://cdnjs.cloudflare.com/ajax/libs/gif.js/0.2.0/gif.worker.js"

        });

        let restoreFrameImage = null;

        let previousFrame = null;

        frames.forEach((frame, index) =&gt; {

          if (previousFrame) {

            if (previousFrame.disposalType === 2) {

              baseCtx.clearRect(

                previousFrame.dims.left,

                previousFrame.dims.top,

                previousFrame.dims.width,

                previousFrame.dims.height

              );

            } else if (previousFrame.disposalType === 3 && restoreFrameImage) {

              baseCtx.putImageData(restoreFrameImage, 0, 0);

            }

          }

          if (frame.disposalType === 3) {

            restoreFrameImage = baseCtx.getImageData(0, 0, width, height);

          } else {

            restoreFrameImage = null;

          }

          const patchImageData = new ImageData(

            frame.patch,

            frame.dims.width,

            frame.dims.height

          );

          baseCtx.putImageData(

            patchImageData,

            frame.dims.left,

            frame.dims.top

          );

          exportCtx.clearRect(0, 0, width, height);

          exportCtx.drawImage(baseCanvas, 0, 0);

          drawTextOnCanvas(exportCtx, width, height);

          encoder.addFrame(exportCanvas, {

            copy: true,

            delay: Math.max(20, (frame.delay || 10) \* 10)

          });

          previousFrame = frame;

          if (index % 5 === 0) {

            setStatus("Preparing frames... " + (index + 1) + "/" + frames.length);

          }

        });

        encoder.on("progress", (progress) =&gt; {

          setStatus("Encoding GIF... " + Math.round(progress \* 100) + "%");

        });

        encoder.on("finished", (blob) =&gt; {

          state.isRendering = false;

          updateDownloadButton();

          const url = URL.createObjectURL(blob);

          state.downloadUrl = url;

          const baseName = (state.fileName || "edited").replace(/\\.gif$/i, "");

          const finalName = baseName + "-with-text.gif";

          downloadAgain.href = url;

          downloadAgain.download = finalName;

          downloadAgain.style.display = "inline-block";

          setStatus("Done. Your edited GIF is ready.");

          const link = document.createElement("a");

          link.href = url;

          link.download = finalName;

          link.click();

        });

        encoder.render();

      } catch (error) {

        console.error(error);

        state.isRendering = false;

        updateDownloadButton();

        setStatus("Failed to create the GIF.");

      }

    }

    gifUpload.addEventListener("change", handleGifUpload);

    textInput.addEventListener("input", updateOverlay);

    fontSize.addEventListener("input", updateOverlay);

    textColor.addEventListener("input", updateOverlay);

    resetPosition.addEventListener("click", () =&gt; {

      state.xPercent = 50;

      state.yPercent = 15;

      updateOverlay();

    });

    textOverlay.addEventListener("pointerdown", (event) =&gt; {

      event.preventDefault();

      state.isDragging = true;

      textOverlay.setPointerCapture && textOverlay.setPointerCapture(event.pointerId);

      updatePositionFromPointer(event.clientX, event.clientY);

    });

    window.addEventListener("pointermove", (event) =&gt; {

      if (!state.isDragging) return;

      updatePositionFromPointer(event.clientX, event.clientY);

    });

    window.addEventListener("pointerup", () =&gt; {

      state.isDragging = false;

    });

    downloadBtn.addEventListener("click", downloadEditedGif);

    previewGif.addEventListener("load", () =&gt; {

      showPreview();

      updateOverlay();

    });

    window.addEventListener("beforeunload", () =&gt; {

      cleanupGifUrl();

      cleanupDownloadUrl();

    });

    hidePreview();

    updateOverlay();

    updateDownloadButton();

  &lt;/script&gt;

&lt;/body&gt;

&lt;/html&gt;