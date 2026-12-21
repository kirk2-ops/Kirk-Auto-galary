# Kirk-Auto-galary
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Car Auto Gallery</title>
  <style>
    :root {
      --bg: #0b0d12;
      --surface: #141822;
      --surface-hover: #1c2230;
      --border: rgba(255, 255, 255, 0.08);
      --text: #f3f5f8;
      --muted: #9aa3b2;
      --accent: #ef4444;
      --accent-soft: rgba(239, 68, 68, 0.16);
      --radius: 14px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      background: radial-gradient(circle at top, #171d2c 0%, var(--bg) 52%);
      color: var(--text);
      min-height: 100vh;
      line-height: 1.5;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 40;
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      background: rgba(11, 13, 18, 0.8);
      border-bottom: 1px solid var(--border);
    }

    .header-inner {
      max-width: 1320px;
      margin: 0 auto;
      padding: 1rem 1.25rem;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 0.7rem;
      font-weight: 800;
      font-size: 1.25rem;
      letter-spacing: -0.02em;
    }

    .brand-badge {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background: linear-gradient(135deg, #ef4444, #b91c1c);
      display: grid;
      place-items: center;
      font-size: 1rem;
      box-shadow: 0 6px 20px rgba(239, 68, 68, 0.35);
    }

    .search-wrap {
      flex: 1;
      max-width: 380px;
      min-width: 220px;
      position: relative;
    }

    .search-wrap input {
      width: 100%;
      padding: 0.65rem 1rem 0.65rem 2.4rem;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      font-size: 0.92rem;
      outline: none;
      transition: border-color 0.2s, box-shadow 0.2s;
    }

    .search-wrap input:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 3px var(--accent-soft);
    }

    .search-icon {
      position: absolute;
      left: 0.9rem;
      top: 50%;
      transform: translateY(-50%);
      color: var(--muted);
      font-size: 0.9rem;
      pointer-events: none;
    }

    main {
      max-width: 1320px;
      margin: 0 auto;
      padding: 1.5rem 1.25rem 4rem;
    }

    .filters {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-bottom: 1.25rem;
    }

    .filter-btn {
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--muted);
      padding: 0.45rem 0.9rem;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      transition: all 0.18s ease;
    }

    .filter-btn:hover {
      background: var(--surface-hover);
      color: var(--text);
    }

    .filter-btn.active {
      background: var(--accent);
      border-color: var(--accent);
      color: #fff;
      box-shadow: 0 4px 14px rgba(239, 68, 68, 0.35);
    }

    .filter-count {
      font-size: 0.72rem;
      padding: 0.08rem 0.42rem;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.12);
    }

    .meta-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 1rem;
      color: var(--muted);
      font-size: 0.88rem;
    }

    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 1.15rem;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow: hidden;
      cursor: pointer;
      transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
      display: flex;
      flex-direction: column;
    }

    .card:hover {
      transform: translateY(-4px);
      border-color: rgba(255, 255, 255, 0.22);
      box-shadow: 0 14px 32px rgba(0, 0, 0, 0.45);
    }

    .card-img-wrap {
      position: relative;
      aspect-ratio: 16 / 10;
      background: #0f131b;
      overflow: hidden;
    }

    .card-img-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      transition: transform 0.35s ease;
    }

    .card:hover .card-img-wrap img {
      transform: scale(1.05);
    }

    .brand-tag {
      position: absolute;
      top: 0.65rem;
      left: 0.65rem;
      background: rgba(11, 13, 18, 0.78);
      backdrop-filter: blur(6px);
      border: 1px solid rgba(255, 255, 255, 0.14);
      color: #fff;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.03em;
      text-transform: uppercase;
      padding: 0.22rem 0.55rem;
      border-radius: 6px;
    }

    .card-body {
      padding: 0.85rem 0.95rem;
    }

    .card-title {
      font-size: 0.98rem;
      font-weight: 700;
      color: var(--text);
    }

    .card-sub {
      font-size: 0.8rem;
      color: var(--muted);
      margin-top: 0.15rem;
    }

    /* Lightbox */
    .lightbox {
      position: fixed;
      inset: 0;
      z-index: 100;
      background: rgba(5, 7, 10, 0.92);
      backdrop-filter: blur(8px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 1.5rem;
    }

    .lightbox.open {
      display: flex;
    }

    .lightbox-content {
      max-width: 980px;
      width: 100%;
      text-align: center;
    }

    .lightbox-content img {
      width: 100%;
      max-height: 74vh;
      object-fit: contain;
      border-radius: 12px;
      background: #10141d;
      border: 1px solid var(--border);
    }

    .lightbox-caption {
      margin-top: 0.85rem;
      font-size: 1.1rem;
      font-weight: 700;
    }

    .lightbox-brand {
      color: var(--muted);
      font-size: 0.88rem;
    }

    .lb-btn {
      position: fixed;
      top: 50%;
      transform: translateY(-50%);
      width: 44px;
      height: 44px;
      border-radius: 50%;
      border: 1px solid var(--border);
      background: rgba(20, 24, 34, 0.85);
      color: #fff;
      font-size: 1.35rem;
      cursor: pointer;
      display: grid;
      place-items: center;
      transition: background 0.15s;
    }

    .lb-btn:hover {
      background: var(--accent);
    }

    .lb-prev { left: 1rem; }
    .lb-next { right: 1rem; }

    .lb-close {
      position: fixed;
      top: 1rem;
      right: 1rem;
      width: 42px;
      height: 42px;
      border-radius: 50%;
      border: 1px solid var(--border);
      background: rgba(20, 24, 34, 0.85);
      color: #fff;
      font-size: 1.35rem;
      cursor: pointer;
      display: grid;
      place-items: center;
    }

    .lb-close:hover {
      background: var(--accent);
    }

    .empty {
      grid-column: 1 / -1;
      text-align: center;
      padding: 4rem 1rem;
      color: var(--muted);
    }
  </style>
</head>
<body>
  <header>
    <div class="header-inner">
      <div class="brand">
        <span class="brand-badge">🚗</span>
        <span>Car Auto Gallery</span>
      </div>
      <div class="search-wrap">
        <span class="search-icon">🔍</span>
        <input id="searchInput" type="text" placeholder="Search Toyota, Subaru, Supra, WRX..." />
      </div>
    </div>
  </header>

  <main>
    <div class="filters" id="filters"></div>
    <div class="meta-bar">
      <span id="resultCount">Loading gallery...</span>
      <span>Click any car to open fullscreen</span>
    </div>
    <section class="gallery" id="gallery"></section>
  </main>

  <div class="lightbox" id="lightbox" aria-hidden="true">
    <button class="lb-close" id="lbClose" aria-label="Close">×</button>
    <button class="lb-btn lb-prev" id="lbPrev" aria-label="Previous">‹</button>
    <div class="lightbox-content">
      <img id="lbImg" src="" alt="" />
      <div class="lightbox-caption" id="lbTitle"></div>
      <div class="lightbox-brand" id="lbSub"></div>
    </div>
    <button class="lb-btn lb-next" id="lbNext" aria-label="Next">›</button>
  </div>

  <script>
    const cars = [
      // Toyota (extra emphasis)
      { brand: "Toyota", model: "GR Supra MK5", type: "Sports Coupe", color: "#dc2626", img: "https://images.unsplash.com/photo-1617814076367-b759c7d7e738?auto=format&fit=crop&w=900&q=80" },
      { brand: "Toyota", model: "Supra MK4 (A80)", type: "JDM Legend", color: "#f97316", img: "https://images.unsplash.com/photo-1626668893632-6f3a4466d22f?auto=format&fit=crop&w=900&q=80" },
      { brand: "Toyota", model: "GR86", type: "Sports Coupe", color: "#2563eb", img: "

