# Boomkaffe<!DOCTYPE html>
<html lang="sq">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Qoma Boomkaffe</title>
  <style>
    :root {
      --bg: #faf6f0;
      --text: #2b2118;
      --accent: #6b4226;
      --muted: #7a6a5c;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }
    header {
      text-align: center;
      padding: 4rem 1.5rem 3rem;
      background: var(--accent);
      color: #fff;
    }
    header h1 { font-size: clamp(2rem, 6vw, 3rem); letter-spacing: 0.02em; }
    header p { opacity: 0.85; margin-top: 0.5rem; }
    main { max-width: 720px; margin: 0 auto; padding: 2.5rem 1.5rem; }
    section { margin-bottom: 2.5rem; }
    h2 {
      font-size: 1.4rem;
      color: var(--accent);
      border-bottom: 1px solid #e3d6c6;
      padding-bottom: 0.4rem;
      margin-bottom: 1rem;
    }
    .menu-item {
      display: flex;
      justify-content: space-between;
      gap: 1rem;
      padding: 0.6rem 0;
      border-bottom: 1px dashed #e3d6c6;
    }
    .menu-item span.price { font-weight: 600; white-space: nowrap; }
    .menu-item small { display: block; color: var(--muted); font-size: 0.9rem; }
    .info p { margin-bottom: 0.4rem; }
    footer {
      text-align: center;
      padding: 2rem 1rem;
      color: var(--muted);
      font-size: 0.9rem;
    }
  </style>
</head>
<body>

  <header>
    <h1>Qoma Boomkaffe</h1>
    <p>Kafe, ëmbëlsira dhe një vend i ngrohtë për t'u ulur</p>
  </header>

  <main>
    <section>
      <h2>Menuja</h2>

      <div class="menu-item">
        <div>
          Espresso
          <small>Kafe e fortë, e shtrënguar</small>
        </div>
        <span class="price">120 MKD</span>
      </div>

      <div class="menu-item">
        <div>
          Cappuccino
          <small>Espresso me qumësht të shkumëzuar</small>
        </div>
        <span class="price">150 MKD</span>
      </div>

      <div class="menu-item">
        <div>
          Latte
          <small>Espresso me shumë qumësht</small>
        </div>
        <span class="price">160 MKD</span>
      </div>

      <div class="menu-item">
        <div>
          Çaj
          <small>Çaj i zgjedhur me erëza</small>
        </div>
        <span class="price">100 MKD</span>
      </div>

      <div class="menu-item">
        <div>
          Ëmbëlsirë e ditës
          <small>Ndryshon çdo ditë</small>
        </div>
        <span class="price">120 MKD</span>
      </div>
    </section>

    <section class="info">
      <h2>Informacion</h2>
      <p><strong>Adresa:</strong> [Shto adresën këtu], Qoma</p>
      <p><strong>Telefoni:</strong> [Shto numrin këtu]</p>
      <p><strong>Orari:</strong> Hënë–Diel, 08:00–23:00</p>
    </section>
  </main>

  <footer>
    &copy; 2026 Qoma Boomkaffe
  </footer>

</body>
</html>
