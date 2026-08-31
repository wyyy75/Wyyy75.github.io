<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Portfolio - The R&B Vibe</title>
  <style>
    :root {
      --bg: #121212;
      --card-bg: #181818;
      --hover-bg: #282828;
      --text-main: #ffffff;
      --text-sub: #b3b3b3;
      --accent: #1db954;
      --font: 'Circular Std', -apple-system, BlinkMacSystemFont, sans-serif;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: var(--font); background-color: var(--bg); color: var(--text-main); line-height: 1.5; padding: 2rem; }

    .playlist-header { display: flex; align-items: flex-end; gap: 2rem; margin-bottom: 2rem; }
    .cover-art { width: 175px; height: 175px; background-color: var(--card-bg); display: flex; align-items: center; justify-content: center; font-size: 5rem; color: var(--accent); box-shadow: 0 15px 40px rgba(0,0,0,0.7); border-radius: 4px; }
    .header-info h1 { font-size: 3.5rem; margin-bottom: 1rem; }
    .header-info p { color: var(--text-sub); font-size: 1.2rem; font-weight: bold; }

    .track-list { border-top: 1px solid var(--hover-bg); margin-top: 1rem; }
    .track { display: grid; grid-template-columns: 50px 2fr 1.5fr 1fr; align-items: center; padding: 0.8rem 1rem; border-radius: 4px; color: var(--text-sub); cursor: default; }
    .track:hover { background-color: var(--hover-bg); color: var(--text-main); }
    .track.header { color: var(--text-sub); font-size: 0.8rem; text-transform: uppercase; border-bottom: 1px solid var(--hover-bg); cursor: default; }
    .track.header:hover { background-color: transparent; }

    .track-number { text-align: center; font-weight: bold; }
    .track-title { color: var(--text-main); font-weight: 600; }
    .track-album { font-size: 0.95rem; }
    .track-duration { text-align: right; font-size: 0.95rem; }

    .gallery-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1rem; margin-top: 1rem; }
    .gallery-item { background-color: var(--card-bg); border-radius: 4px; overflow: hidden; aspect-ratio: 16/9; display: flex; align-items: center; justify-content: center; color: var(--text-sub); }
  </style>
</head>
<body>

  <div class="playlist-header">
    <div class="cover-art">&#9835;</div>
    <div class="header-info">
      <h1>The Vibe Portfolio</h1>
      <p>Soulful Skills & Journey</p>
    </div>
  </div>

  <div class="track-list">
    <div class="track header">
      <div class="track-number">#</div>
      <div class="track-title">Title</div>
      <div class="track-album">Style</div>
      <div class="track-duration">Mood</div>
    </div>
    
    <div class="track">
      <div class="track-number">1</div>
      <div class="track-title">Intro (SZA Style)</div>
      <div class="track-album">Professional Summary</div>
      <div class="track-duration">Raw & Real</div>
    </div>

    <div class="track">
      <div class="track-number">2</div>
      <div class="track-title">Skillset (Kehlani Vibe)</div>
      <div class="track-album">Core Competencies</div>
      <div class="track-duration">Smooth & Capable</div>
    </div>

    <div class="track">
      <div class="track-number">3</div>
      <div class="track-title">Focus Point (H.E.R. Tone)</div>
      <div class="track-album">Key Achievements</div>
      <div class="track-duration">Impactful & Deep</div>
    </div>
    
    <div class="track">
      <div class="track-number">4</div>
      <div class="track-title">Gallery (Visuals)</div>
      <div class="track-album">Work Samples</div>
      <div class="track-duration">
        <div class="gallery-grid">
          <div class="gallery-item">Photo 1</div>
          <div class="gallery-item">Photo 2</div>
        </div>
      </div>
    </div>

    <div class="track">
      <div class="track-number">5</div>
      <div class="track-title">Music Integration</div>
      <div class="track-album">Background Audio</div>
      <div class="track-duration">Spotify Player Placeholder</div>
    </div>

    <div class="track">
      <div class="track-number">6</div>
      <div class="track-title">Outro (Connect)</div>
      <div class="track-album">Contact Me</div>
      <div class="gallery-duration">Get in Touch</div>
    </div>
  </div>

</body>
</html>
