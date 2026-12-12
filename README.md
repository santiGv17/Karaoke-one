<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#11111b">
  <title>Ritmo — Karaoke Automático con YouTube</title>
  <style>
    :root {
      color-scheme: dark;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: #11111b;
      color: #f4f1ff;
      font-synthesis: none;
      text-rendering: optimizeLegibility;
      --muted: #a6a1b7;
      --accent: #c4a1ff;
      --panel: #1b1a28;
      --border: #343145;
    }
    * { box-sizing: border-box; }
    body {
      min-width: 320px;
      min-height: 100vh;
      margin: 0;
      background:
        radial-gradient(ellipse at 82% 0%, #35265a 0, transparent 38rem),
        #11111b;
    }
    button, input, textarea { font: inherit; }
    button { cursor: pointer; }
    .shell { width: min(1120px, calc(100% - 40px)); margin: 0 auto; padding: 32px 0 56px; }
    header { display: flex; align-items: center; gap: 12px; margin-bottom: 34px; }
    .brand-mark {
      display: grid;
      width: 42px;
      height: 42px;
      place-items: center;
      border-radius: 14px;
      background: linear-gradient(145deg, #d6bdff, #9470ef);
      color: #171126;
      font-size: 22px;
      font-weight: 900;
    }
    .brand { margin: 0; font-size: 19px; letter-spacing: -.04em; }
    .brand span { color: var(--accent); }
    .eyebrow { color: var(--accent); font-size: 12px; font-weight: 700; letter-spacing: .12em; text-transform: uppercase; }
    h1 { margin: 10px 0 8px; font-size: clamp(32px, 5vw, 48px); line-height: 1.05; letter-spacing: -.055em; }
    .intro { max-width: 660px; margin: 0; color: var(--muted); line-height: 1.6; }
    .layout { display: grid; grid-template-columns: minmax(0, .92fr) minmax(320px, 1.08fr); gap: 20px; margin-top: 30px; }
    .panel { padding: 22px; border: 1px solid var(--border); border-radius: 20px; background: rgb(27 26 40 / 92%); box-shadow: 0 18px 50px rgb(0 0 0 / 16%); }
    .panel-heading { display: flex; align-items: center; justify-content: space-between; gap: 12px; margin-bottom: 16px; }
    h2 { margin: 0; font-size: 17px; letter-spacing: -.02em; }
    label { display: block; margin-bottom: 8px; color: #d7d2e4; font-size: 13px; font-weight: 650; }
    .url-row { display: flex; gap: 10px; }
    input, textarea {
      width: 100%;
      border: 1px solid var(--border);
      border-radius: 11px;
      outline: none;
      background: #13121d;
      color: #f4f1ff;
    }
    input { min-width: 0; padding: 12px 13px; }
    textarea { min-height: 220px; padding: 13px; resize: vertical; line-height: 1.6; font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 12.5px; }
    input:focus, textarea:focus { border-color: #9c7ce4; box-shadow: 0 0 0 3px rgb(156 124 228 / 16%); }
    .field + .field { margin-top: 18px; }
    .hint { margin: 8px 0 0; color: var(--muted); font-size: 12px; line-height: 1.5; }
    .button {
      display: inline-flex;
      min-height: 42px;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 0 15px;
      border: 0;
      border-radius: 11px;
      background: var(--accent);
      color: #1b1429;
      font-weight: 750;
      white-space: nowrap;
      transition: transform .15s ease, filter .15s ease;
    }
    .button:hover { filter: brightness(1.08); transform: translateY(-1px); }
    .button:disabled { cursor: not-allowed; filter: grayscale(.7); opacity: .48; transform: none; }
    .button.secondary { border: 1px solid var(--border); background: #262437; color: #f4f1ff; }
    .video-frame { position: relative; overflow: hidden; width: 100%; aspect-ratio: 16 / 9; border-radius: 13px; background: #0c0b12; }
    .video-frame iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }
    .video-placeholder { display: grid; height: 100%; place-items: center; padding: 20px; color: var(--muted); text-align: center; }
    .video-placeholder span { display: block; margin-bottom: 9px; color: var(--accent); font-size: 30px; }
    .sync-bar { display: flex; align-items: center; justify-content: space-between; gap: 12px; margin-top: 14px; flex-wrap: wrap; }
    .sync-copy { color: var(--muted); font-size: 12px; line-height: 1.45; }
    .offset-controls { display: inline-flex; align-items: center; gap: 6px; }
    .offset-btn {
      min-height: 32px;
      padding: 0 10px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: #262437;
      color: #f4f1ff;
      font-size: 12px;
      font-weight: 700;
    }
    .lyrics-box { min-height: 340px; max-height: 540px; overflow-y: auto; margin-top: 16px; padding: 28px 18px; border: 1px solid var(--border); border-radius: 15px; background: #13121d; scroll-behavior: smooth; }
    .empty-lyrics { color: var(--muted); font-size: 14px; line-height: 1.6; text-align: center; }
    .lyric-line {
      width: 100%;
      display: block;
      padding: 10px 12px;
      border: 0;
      border-radius: 10px;
      background: transparent;
      color: #8f89a3;
      font-size: clamp(16px, 2vw, 21px);
      line-height: 1.45;
      text-align: center;
      transition: color .2s ease, background .2s ease, transform .2s ease;
    }
    .lyric-line + .lyric-line { margin-top: 6px; }
    .lyric-line.synced { color: #cbc5dc; }
    .lyric-line.synced:hover { background: rgb(196 161 255 / 7%); }
    .lyric-line.active { background: rgb(196 161 255 / 15%); color: #f3ebff; font-weight: 800; transform: scale(1.03); }
    .status { min-height: 20px; margin: 12px 0 0; color: var(--muted); font-size: 12px; line-height: 1.5; }
    .status.error { color: #ff9aab; }
    @media (max-width: 820px) {
      .shell { width: min(100% - 28px, 640px); padding-top: 22px; }
      .layout { grid-template-columns: 1fr; }
      .panel { padding: 18px; }
    }
    @media (max-width: 460px) {
      .url-row { flex-direction: column; }
      .url-row .button { width: 100%; }
    }
  </style>
</head>
<body>
  <main class="shell">
    <header>
      <div class="brand-mark" aria-hidden="true">♪</div>
      <p class="brand">Ritmo <span>/ karaoke auto</span></p>
    </header>
    <div class="eyebrow">Letra y avance automático</div>
    <h1>Pega el enlace y canta.</h1>
    <p class="intro">Al cargar el enlace de YouTube, la aplicación busca la letra sincronizada automáticamente y avanza línea por línea mientras suena la canción.</p>

    <div class="layout">
      <section class="panel" aria-labelledby="setup-title">
        <div class="panel-heading"><h2 id="setup-title">Canción y letra</h2></div>

        <div class="field">
          <label for="youtube-url">Enlace de YouTube</label>
          <div class="url-row">
            <input id="youtube-url" type="url" placeholder="https://www.youtube.com/watch?v=..." autocomplete="url">
            <button class="button" id="load-video" type="button" disabled>Cargar</button>
          </div>
          <p class="hint">Soporta enlaces de YouTube, youtu.be y Shorts.</p>
        </div>

        <div class="field">
          <label for="search-query">Canción detectada (puedes editarla para buscar)</label>
          <div class="url-row">
            <input id="search-query" type="text" placeholder="Se llena solo o escribe Artista - Canción">
            <button class="button secondary" id="search-lyrics-btn" type="button">Buscar</button>
          </div>
        </div>

        <div class="field">
          <label for="lyrics-input">Letra cargada (formato .LRC o texto)</label>
          <textarea id="lyrics-input" placeholder="Aquí aparecerá la letra automáticamente al cargar el enlace..."></textarea>
          <p class="hint">Si la letra tiene marcas [mm:ss.xx], avanzará sola. Toca cualquier línea sincronizada para saltar a ese segundo.</p>
        </div>
      </section>

      <section class="panel" aria-labelledby="player-title">
        <div class="panel-heading"><h2 id="player-title">Escenario en vivo</h2></div>

        <div class="video-frame" id="video-frame">
          <div class="video-placeholder" id="video-placeholder"><div><span>♫</span>Pega un enlace de YouTube para empezar</div></div>
        </div>

        <div class="sync-bar">
          <div class="sync-copy" id="offset-label">Ajuste de tiempo: 0.0s</div>
          <div class="offset-controls" aria-label="Ajustar adelanto o retraso de letra">
            <button class="offset-btn" id="offset-minus" type="button">-0.5s</button>
            <button class="offset-btn" id="offset-reset" type="button">0s</button>
            <button class="offset-btn" id="offset-plus" type="button">+0.5s</button>
          </div>
        </div>

        <div class="lyrics-box" id="lyrics-box" aria-live="polite">
          <p class="empty-lyrics">Pega un enlace de YouTube arriba.<br>La letra aparecerá aquí y avanzará sola al reproducir.</p>
        </div>

        <p class="status" id="status" role="status" aria-live="polite"></p>
      </section>
    </div>
  </main>

  <script>
    const urlInput = document.querySelector("#youtube-url");
    const queryInput = document.querySelector("#search-query");
    const searchBtn = document.querySelector("#search-lyrics-btn");
    const lyricsInput = document.querySelector("#lyrics-input");
    const loadButton = document.querySelector("#load-video");
    const lyricsBox = document.querySelector("#lyrics-box");
    const statusEl = document.querySelector("#status");
    const placeholder = document.querySelector("#video-placeholder");
    const offsetLabel = document.querySelector("#offset-label");
    const offsetMinus = document.querySelector("#offset-minus");
    const offsetReset = document.querySelector("#offset-reset");
    const offsetPlus = document.querySelector("#offset-plus");

    let player;
    let playerReady = false;
    let parsedLines = []; // { time: number|null, text: string }
    let activeIndex = -1;
    let syncOffset = 0; // segundos de ajuste opcional

    function setStatus(message, isError = false) {
      statusEl.textContent = message;
      statusEl.classList.toggle("error", isError);
    }

    function updateOffsetLabel() {
      const sign = syncOffset > 0 ? "+" : "";
      offsetLabel.textContent = `Ajuste de tiempo: ${sign}${syncOffset.toFixed(1)}s`;
    }

    function youtubeVideoId(value) {
      try {
        const url = new URL(value.trim());
        const host = url.hostname.toLowerCase().replace(/^www\./, "");
        if (host === "youtu.be") {
          return url.pathname.split("/").filter(Boolean)[0] || null;
        }
        if (host !== "youtube.com" && host !== "m.youtube.com" && host !== "youtube-nocookie.com") {
          return null;
        }
        if (url.pathname === "/watch") return url.searchParams.get("v");
        const match = url.pathname.match(/^\/(?:embed|shorts|live)\/([^/?]+)/);
        return match ? match[1] : null;
      } catch {
        return null;
      }
    }

    function cleanSongTitle(rawTitle) {
      return (rawTitle || "")
        .replace(/\(official.*?\)|\[official.*?\]|\(video.*?\)|\[video.*?\]|\(letra.*?\)|\[letra.*?\]|\(lyrics.*?\]|\(lyrics.*?\)|\(audio.*?\)|\[audio.*?\]|\(visualizer.*?\)|\[visualizer.*?\]|\(hd\)|\(4k\)|ft\.|feat\./gi, " ")
        .replace(/[|•★]+.*$/g, " ")
        .replace(/\s+/g, " ")
        .trim();
    }

    async function detectTitleFromOembed(videoId) {
      try {
        const videoUrl = encodeURIComponent(`https://www.youtube.com/watch?v=${videoId}`);
        const res = await fetch(`https://www.youtube.com/oembed?url=${videoUrl}&format=json`);
        if (!res.ok) return "";
        const data = await res.json();
        return cleanSongTitle(data.title || "");
      } catch {
        return "";
      }
    }

    async function fetchSyncedLyrics(query) {
      const cleanQ = (query || "").trim();
      if (!cleanQ) {
        setStatus("Escribe el nombre de la canción para buscar la letra.", true);
        return;
      }

      setStatus(`Buscando letra automática para "${cleanQ}"...`);

      try {
        const res = await fetch(`https://lrclib.net/api/search?q=${encodeURIComponent(cleanQ)}`);
        if (!res.ok) throw new Error("Error de red");
        const results = await res.json();

        if (!Array.isArray(results) || results.length === 0) {
          setStatus("No se encontró letra automática. Puedes escribir otro nombre o pegar la letra.", true);
          return;
        }

        const syncedItem = results.find(item => typeof item.syncedLyrics === "string" && item.syncedLyrics.trim().length > 0);
        if (syncedItem) {
          lyricsInput.value = syncedItem.syncedLyrics.trim();
          renderLyrics();
          setStatus(`Letra sincronizada cargada: ${syncedItem.trackName} - ${syncedItem.artistName}. ¡Dale play!`);
          return;
        }

        const plainItem = results.find(item => typeof item.plainLyrics === "string" && item.plainLyrics.trim().length > 0);
        if (plainItem) {
          lyricsInput.value = plainItem.plainLyrics.trim();
          renderLyrics();
          setStatus(`Letra encontrada sin marcas de tiempo para: ${plainItem.trackName} - ${plainItem.artistName}.`);
          return;
        }

        setStatus("No hay letra disponible para este resultado.", true);
      } catch {
        setStatus("No se pudo conectar con el servicio de letras.", true);
      }
    }

    function parseLyricsText(rawText) {
      const lrcRegex = /^\[(\d{1,2}):(\d{2})(?:\.(\d{1,3}))?\]\s*(.*)$/;
      const rows = rawText.split(/\r?\n/);
      const items = [];

      for (const row of rows) {
        const trimmed = row.trim();
        if (!trimmed) continue;
        // Ignorar etiquetas de metadatos LRC como [ar:...] o [ti:...]
        if (/^\[[a-z]{2,4}:[^\]]*\]$/i.test(trimmed)) continue;

        const match = trimmed.match(lrcRegex);
        if (match) {
          const mins = parseInt(match[1], 10);
          const secs = parseInt(match[2], 10);
          const fracStr = (match[3] || "0").padEnd(3, "0").slice(0, 3);
          const millis = parseInt(fracStr, 10);
          const time = mins * 60 + secs + millis / 1000;
          const text = match[4].trim();
          if (text) {
            items.push({ time, text });
          }
        } else {
          items.push({ time: null, text: trimmed });
        }
      }

      return items;
    }

    function renderLyrics() {
      parsedLines = parseLyricsText(lyricsInput.value);
      activeIndex = -1;
      lyricsBox.replaceChildren();

      if (parsedLines.length === 0) {
        const empty = document.createElement("p");
        empty.className = "empty-lyrics";
        empty.innerHTML = "Tus líneas aparecerán aquí.<br>Pega un enlace de YouTube para buscarlas automáticamente.";
        lyricsBox.append(empty);
        return;
      }

      parsedLines.forEach((item, index) => {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "lyric-line";
        btn.textContent = item.text;

        if (typeof item.time === "number") {
          btn.classList.add("synced");
          btn.setAttribute("aria-label", `Línea ${index + 1}: ${item.text}. Toca para ir a este momento.`);
          btn.addEventListener("click", () => {
            if (playerReady && player && typeof player.seekTo === "function") {
              player.seekTo(Math.max(0, item.time - syncOffset), true);
            }
          });
        } else {
          btn.setAttribute("aria-label", `Línea ${index + 1}: ${item.text}`);
        }

        lyricsBox.append(btn);
      });
    }

    function updateActiveLine() {
      if (!playerReady || !player || typeof player.getCurrentTime !== "function") return;
      const hasTimedLines = parsedLines.some(item => typeof item.time === "number");
      if (!hasTimedLines) return;

      const currentTime = player.getCurrentTime() + syncOffset;
      let nextActive = -1;

      for (let i = 0; i < parsedLines.length; i++) {
        const t = parsedLines[i].time;
        if (typeof t === "number" && t <= currentTime) {
          nextActive = i;
        }
      }

      if (nextActive === activeIndex) return;
      activeIndex = nextActive;

      const buttons = lyricsBox.querySelectorAll(".lyric-line");
      buttons.forEach((btn, idx) => {
        btn.classList.toggle("active", idx === activeIndex);
      });

      if (activeIndex >= 0 && buttons[activeIndex]) {
        buttons[activeIndex].scrollIntoView({ block: "center", behavior: "smooth" });
      }
    }

    async function loadVideo() {
      const videoId = youtubeVideoId(urlInput.value);
      if (!videoId || !/^[\w-]{11}$/.test(videoId)) {
        setStatus("Enlace no válido. Pega una URL de video de YouTube.", true);
        return;
      }

      placeholder.hidden = true;
      syncOffset = 0;
      updateOffsetLabel();

      if (player && typeof player.loadVideoById === "function") {
        player.loadVideoById(videoId);
      } else {
        player = new YT.Player("video-frame", {
          videoId,
          playerVars: { playsinline: 1, rel: 0 },
          events: {
            onReady: (event) => {
              playerReady = true;
              const iframe = event.target.getIframe();
              if (iframe) {
                iframe.setAttribute("referrerpolicy", "strict-origin-when-cross-origin");
              }
              setStatus("Reproductor listo. Buscando letra...");
            },
            onError: (event) => {
              const messages = {
                2: "YouTube rechazó el identificador del video.",
                5: "No se pudo reproducir este video en el reproductor HTML5.",
                100: "El video no existe o no está disponible.",
                101: "El propietario no permite reproducir este video aquí.",
                150: "El propietario no permite reproducir este video aquí."
              };
              setStatus(messages[event.data] || "No se pudo cargar el video.", true);
            }
          }
        });
      }

      setStatus("Detectando canción y buscando letra...");
      let title = await detectTitleFromOembed(videoId);

      if (!title && playerReady && typeof player.getVideoData === "function") {
        const data = player.getVideoData();
        title = cleanSongTitle(data && data.title ? data.title : "");
      }

      if (title) {
        queryInput.value = title;
        await fetchSyncedLyrics(title);
      } else {
        setStatus("Escribe el nombre de la canción y el artista para buscar la letra.");
      }
    }

    loadButton.addEventListener("click", loadVideo);
    urlInput.addEventListener("keydown", (event) => {
      if (event.key === "Enter") loadVideo();
    });

    searchBtn.addEventListener("click", () => fetchSyncedLyrics(queryInput.value));
    queryInput.addEventListener("keydown", (event) => {
      if (event.key === "Enter") fetchSyncedLyrics(queryInput.value);
    });

    lyricsInput.addEventListener("input", renderLyrics);

    offsetMinus.addEventListener("click", () => {
      syncOffset = Number((syncOffset - 0.5).toFixed(1));
      updateOffsetLabel();
      activeIndex = -1;
      updateActiveLine();
    });

    offsetPlus.addEventListener("click", () => {
      syncOffset = Number((syncOffset + 0.5).toFixed(1));
      updateOffsetLabel();
      activeIndex = -1;
      updateActiveLine();
    });

    offsetReset.addEventListener("click", () => {
      syncOffset = 0;
      updateOffsetLabel();
      activeIndex = -1;
      updateActiveLine();
    });

    const tag = document.createElement("script");
    tag.src = "https://www.youtube.com/iframe_api";
    document.head.append(tag);

    window.onYouTubeIframeAPIReady = () => {
      loadButton.disabled = false;
    };

    window.setInterval(updateActiveLine, 150);
  </script>
</body>
</html>
