<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#11111b">
  <title>Ritmo — Karaoke con YouTube</title>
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
    .intro { max-width: 650px; margin: 0; color: var(--muted); line-height: 1.6; }
    .layout { display: grid; grid-template-columns: minmax(0, 1fr) minmax(310px, .82fr); gap: 20px; margin-top: 30px; }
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
    textarea { min-height: 258px; padding: 13px; resize: vertical; line-height: 1.6; }
    input:focus, textarea:focus { border-color: #9c7ce4; box-shadow: 0 0 0 3px rgb(156 124 228 / 16%); }
    .field + .field { margin-top: 21px; }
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
    .sync-bar { display: flex; align-items: center; justify-content: space-between; gap: 12px; margin-top: 16px; }
    .sync-copy { color: var(--muted); font-size: 12px; line-height: 1.45; }
    .lyrics-box { min-height: 340px; max-height: 560px; overflow-y: auto; margin-top: 17px; padding: 24px 18px; border: 1px solid var(--border); border-radius: 15px; background: #13121d; scroll-behavior: smooth; }
    .empty-lyrics { color: var(--muted); font-size: 14px; line-height: 1.6; text-align: center; }
    .lyric-line {
      width: 100%;
      display: block;
      padding: 9px 10px;
      border: 0;
      border-radius: 9px;
      background: transparent;
      color: #aaa5b7;
      font-size: clamp(16px, 2vw, 20px);
      line-height: 1.45;
      text-align: center;
      transition: color .2s ease, background .2s ease, transform .2s ease;
    }
    .lyric-line + .lyric-line { margin-top: 5px; }
    .lyric-line.synced { color: #d4cfe0; }
    .lyric-line.active { background: rgb(196 161 255 / 13%); color: #e5d7ff; font-weight: 800; transform: scale(1.025); }
    .status { min-height: 20px; margin: 12px 0 0; color: var(--muted); font-size: 12px; }
    .status.error { color: #ff9aab; }
    .privacy-note { margin: 20px 2px 0; color: var(--muted); font-size: 12px; line-height: 1.6; }
    @media (max-width: 780px) {
      .shell { width: min(100% - 28px, 620px); padding-top: 22px; }
      .layout { grid-template-columns: 1fr; }
      .panel { padding: 18px; }
    }
    @media (max-width: 460px) {
      .url-row { flex-direction: column; }
      .url-row .button { width: 100%; }
      .sync-bar { align-items: stretch; flex-direction: column; }
      .sync-bar .button { width: 100%; }
    }
  </style>
</head>
<body>
  <main class="shell">
    <header>
      <div class="brand-mark" aria-hidden="true">♪</div>
      <p class="brand">Ritmo <span>/ karaoke</span></p>
    </header>
    <div class="eyebrow">Tu canción, tu escenario</div>
    <h1>Canta a tu propio ritmo.</h1>
    <p class="intro">Pega un enlace de YouTube, añade la letra que tengas permiso para usar y sincroniza cada línea mientras suena la canción.</p>
    <div class="layout">
      <section class="panel" aria-labelledby="setup-title">
        <div class="panel-heading"><h2 id="setup-title">Prepara tu karaoke</h2></div>
        <div class="field">
          <label for="youtube-url">Enlace de YouTube</label>
          <div class="url-row">
            <input id="youtube-url" type="url" placeholder="https://www.youtube.com/watch?v=..." autocomplete="url">
            <button class="button" id="load-video" type="button" disabled>Cargar video</button>
          </div>
          <p class="hint">Acepta enlaces de YouTube, youtu.be y Shorts.</p>
        </div>
        <div class="field">
          <label for="lyrics-input">Letra de la canción</label>
          <textarea id="lyrics-input" placeholder="Pega aquí la letra que tengas derecho a utilizar.&#10;Escribe cada línea en un renglón separado."></textarea>
          <p class="hint">La letra se queda en tu navegador; esta aplicación no la descarga desde YouTube.</p>
        </div>
      </section>
      <section class="panel" aria-labelledby="player-title">
        <div class="panel-heading"><h2 id="player-title">Reproductor</h2></div>
        <div class="video-frame" id="video-frame">
          <div class="video-placeholder" id="video-placeholder"><div><span>♫</span>Pega un enlace para cargar tu canción</div></div>
        </div>
        <div class="sync-bar">
          <div class="sync-copy">Pulsa el botón al comenzar cada línea para sincronizarla.</div>
          <button class="button" id="sync-line" type="button" disabled>Marcar siguiente línea</button>
        </div>
        <div class="lyrics-box" id="lyrics-box" aria-live="polite">
          <p class="empty-lyrics">Tus líneas aparecerán aquí.<br>Primero pega la letra en el panel de preparación.</p>
        </div>
        <p class="status" id="status" role="status" aria-live="polite"></p>
        <p class="privacy-note">Usa letras propias, de dominio público o con licencia. Para mostrar letras automáticamente se necesita integrar un proveedor autorizado de letras.</p>
      </section>
    </div>
  </main>
  <script>
    const urlInput = document.querySelector("#youtube-url");
    const lyricsInput = document.querySelector("#lyrics-input");
    const loadButton = document.querySelector("#load-video");
    const syncButton = document.querySelector("#sync-line");
    const lyricsBox = document.querySelector("#lyrics-box");
    const status = document.querySelector("#status");
    const placeholder = document.querySelector("#video-placeholder");
    let player;
    let playerReady = false;
    let lines = [];
    let lineTimes = new Map();
    let lastLyrics = "";
    let activeIndex = -1;
    function setStatus(message, isError = false) {
      status.textContent = message;
      status.classList.toggle("error", isError);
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
    function loadVideo() {
      const videoId = youtubeVideoId(urlInput.value);
      if (!videoId || !/^[\w-]{11}$/.test(videoId)) {
        setStatus("Enlace no válido. Pega una URL de video de YouTube.", true);
        return;
      }
      placeholder.hidden = true;
      if (player) {
        player.loadVideoById(videoId);
      } else {
        player = new YT.Player("video-frame", {
          videoId,
          playerVars: { playsinline: 1, rel: 0 },
          events: {
            onReady: () => {
              playerReady = true;
              syncButton.disabled = lines.length === 0;
              setStatus("Video listo. Reproduce la canción y sincroniza las líneas.");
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
      setStatus("Cargando video...");
    }
    function renderLyrics() {
      const nextLyrics = lyricsInput.value;
      if (nextLyrics !== lastLyrics) {
        lineTimes.clear();
        activeIndex = -1;
        lastLyrics = nextLyrics;
      }
      lines = nextLyrics.split(/\r?\n/).map(line => line.trim()).filter(Boolean);
      lyricsBox.replaceChildren();
      if (lines.length === 0) {
        const empty = document.createElement("p");
        empty.className = "empty-lyrics";
        empty.textContent = "Tus líneas aparecerán aquí. Primero pega la letra en el panel de preparación.";
        lyricsBox.append(empty);
      } else {
        lines.forEach((text, index) => {
          const button = document.createElement("button");
          button.type = "button";
          button.className = "lyric-line";
          button.textContent = text;
          button.setAttribute("aria-label", `Línea ${index + 1}${lineTimes.has(index) ? ", sincronizada; pulsa para volver a ese momento" : ""}`);
          if (lineTimes.has(index)) button.classList.add("synced");
          button.addEventListener("click", () => {
            const time = lineTimes.get(index);
            if (playerReady && time !== undefined) player.seekTo(time, true);
          });
          lyricsBox.append(button);
        });
      }
      syncButton.disabled = !playerReady || lines.length === 0 || lineTimes.size === lines.length;
      if (lineTimes.size) setStatus(`${lineTimes.size} de ${lines.length} líneas sincronizadas.`);
    }
    function syncNextLine() {
      if (!playerReady || lines.length === 0) return;
      let index = lines.findIndex((_, lineIndex) => !lineTimes.has(lineIndex));
      if (index < 0) return;
      lineTimes.set(index, player.getCurrentTime());
      const buttons = lyricsBox.querySelectorAll(".lyric-line");
      buttons[index].classList.add("synced");
      buttons[index].setAttribute("aria-label", `Línea ${index + 1}, sincronizada; pulsa para volver a ese momento`);
      syncButton.disabled = lineTimes.size === lines.length;
      setStatus(`Línea ${index + 1} sincronizada.`);
    }
    function updateActiveLine() {
      if (!playerReady || lineTimes.size === 0) return;
      const currentTime = player.getCurrentTime();
      let nextActive = -1;
      for (const [index, time] of lineTimes) {
        if (time <= currentTime && (nextActive === -1 || time >= lineTimes.get(nextActive))) {
          nextActive = index;
        }
      }
      if (nextActive === activeIndex) return;
      activeIndex = nextActive;
      const buttons = lyricsBox.querySelectorAll(".lyric-line");
      buttons.forEach((button, index) => {
        button.classList.toggle("active", index === activeIndex);
      });
      if (activeIndex >= 0) buttons[activeIndex].scrollIntoView({ block: "center", behavior: "smooth" });
    }
    loadButton.addEventListener("click", loadVideo);
    urlInput.addEventListener("keydown", event => {
      if (event.key === "Enter") loadVideo();
    });
    lyricsInput.addEventListener("input", renderLyrics);
    syncButton.addEventListener("click", syncNextLine);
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
