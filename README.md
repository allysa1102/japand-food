<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>和食巡禮｜日本十二道經典美食與當地名店指南</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700&family=Noto+Serif+TC:wght@500;700;900&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-washi: #FAF6EE;
      --bg-card: #FFFFFF;
      --bg-soft: #F2ECE0;
      --ink-dark: #1E1C1A;
      --ink-muted: #665E57;
      --vermilion: #C83E2B;
      --vermilion-hover: #A83020;
      --matcha: #4E6846;
      --gold: #B08535;
      --border: #E5DEC9;
      --shadow: 0 10px 30px rgba(30, 28, 26, 0.07);
      --radius: 16px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Noto Sans TC', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-washi);
      color: var(--ink-dark);
      line-height: 1.65;
      background-image: radial-gradient(rgba(176, 133, 53, 0.08) 1px, transparent 1px);
      background-size: 24px 24px;
    }

    h1, h2, h3, h4, .serif {
      font-family: 'Noto Serif TC', serif;
    }

    /* Header / Nav */
    header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(250, 246, 238, 0.92);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
    }

    .nav-container {
      max-width: 1220px;
      margin: 0 auto;
      padding: 14px 24px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-seal {
      width: 38px;
      height: 38px;
      background: var(--vermilion);
      color: #fff;
      border-radius: 8px;
      display: grid;
      place-items: center;
      font-family: 'Noto Serif TC', serif;
      font-weight: 900;
      font-size: 18px;
      letter-spacing: 1px;
      box-shadow: 0 3px 10px rgba(200, 62, 43, 0.25);
    }

    .brand-text h1 {
      font-size: 1.15rem;
      letter-spacing: 0.08em;
    }

    .brand-text span {
      font-size: 0.75rem;
      color: var(--ink-muted);
      display: block;
    }

    .wishlist-btn {
      background: var(--ink-dark);
      color: #fff;
      border: none;
      padding: 9px 18px;
      border-radius: 999px;
      font-size: 0.88rem;
      font-weight: 500;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 8px;
      transition: transform 0.2s, background 0.2s;
    }

    .wishlist-btn:hover {
      background: var(--vermilion);
      transform: translateY(-1px);
    }

    .wishlist-count {
      background: var(--vermilion);
      color: #fff;
      font-size: 0.75rem;
      padding: 1px 7px;
      border-radius: 999px;
      font-weight: 700;
    }

    .wishlist-btn:hover .wishlist-count {
      background: #fff;
      color: var(--vermilion);
    }

    /* Hero */
    .hero {
      max-width: 1220px;
      margin: 0 auto;
      padding: 48px 24px 32px;
      text-align: center;
    }

    .hero-tag {
      display: inline-block;
      padding: 5px 14px;
      border: 1px solid var(--gold);
      color: var(--gold);
      border-radius: 999px;
      font-size: 0.8rem;
      letter-spacing: 0.12em;
      margin-bottom: 14px;
      background: rgba(255, 255, 255, 0.6);
    }

    .hero h2 {
      font-size: clamp(1.85rem, 4vw, 2.85rem);
      font-weight: 900;
      letter-spacing: 0.06em;
      margin-bottom: 14px;
      color: var(--ink-dark);
    }

    .hero p {
      max-width: 680px;
      margin: 0 auto 24px;
      color: var(--ink-muted);
      font-size: 1rem;
    }

    .hero-stats {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 24px;
      margin-top: 20px;
    }

    .stat-pill {
      background: var(--bg-card);
      border: 1px solid var(--border);
      padding: 10px 20px;
      border-radius: 12px;
      font-size: 0.88rem;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.03);
    }

    .stat-pill strong {
      color: var(--vermilion);
      font-size: 1.05rem;
      margin-right: 4px;
    }

    /* Controls / Filters */
    .controls {
      max-width: 1220px;
      margin: 0 auto 28px;
      padding: 0 24px;
    }

    .control-panel {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px 22px;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .filter-row {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }

    .filter-group {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .filter-label {
      font-size: 0.82rem;
      color: var(--ink-muted);
      font-weight: 700;
      margin-right: 4px;
    }

    .chip {
      border: 1px solid var(--border);
      background: var(--bg-washi);
      color: var(--ink-dark);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.84rem;
      cursor: pointer;
      transition: all 0.2s;
    }

    .chip:hover {
      border-color: var(--vermilion);
      color: var(--vermilion);
    }

    .chip.active {
      background: var(--vermilion);
      color: #fff;
      border-color: var(--vermilion);
      font-weight: 500;
    }

    .chip.region-chip.active {
      background: var(--matcha);
      border-color: var(--matcha);
    }

    .search-box {
      position: relative;
      min-width: 240px;
      flex: 1;
      max-width: 320px;
    }

    .search-box input {
      width: 100%;
      padding: 9px 14px 9px 36px;
      border: 1px solid var(--border);
      border-radius: 999px;
      font-size: 0.88rem;
      background: var(--bg-washi);
      outline: none;
      transition: border-color 0.2s;
    }

    .search-box input:focus {
      border-color: var(--vermilion);
      background: #fff;
    }

    .search-icon {
      position: absolute;
      left: 13px;
      top: 50%;
      transform: translateY(-50%);
      color: var(--ink-muted);
      font-size: 0.9rem;
    }

    /* Grid */
    .main-grid {
      max-width: 1220px;
      margin: 0 auto 64px;
      padding: 0 24px;
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
      gap: 24px;
    }

    .food-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow: hidden;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }

    .food-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 16px 36px rgba(30, 28, 26, 0.11);
    }

    .card-visual {
      position: relative;
      height: 220px;
      background: linear-gradient(135deg, #2D2926 0%, #4A3E36 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      color: #fff;
    }

    .card-visual img.user-photo {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      z-index: 2;
      transition: transform 0.4s ease;
    }

    .food-card:hover .card-visual img.user-photo {
      transform: scale(1.04);
    }

    .card-visual .pattern-bg {
      position: absolute;
      inset: 0;
      opacity: 0.14;
      background-image: repeating-linear-gradient(45deg, #fff 0, #fff 1px, transparent 0, transparent 50%);
      background-size: 14px 14px;
    }

    .card-visual .food-emoji {
      font-size: 4rem;
      z-index: 1;
      filter: drop-shadow(0 6px 14px rgba(0,0,0,0.35));
      margin-bottom: 6px;
    }

    .card-visual .jp-watermark {
      font-family: 'Noto Serif TC', serif;
      font-size: 1.35rem;
      letter-spacing: 0.22em;
      opacity: 0.92;
      z-index: 1;
    }

    .card-number {
      position: absolute;
      top: 12px;
      left: 12px;
      z-index: 3;
      background: rgba(30, 28, 26, 0.8);
      color: #fff;
      font-size: 0.75rem;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 999px;
      backdrop-filter: blur(4px);
    }

    .card-region-badge {
      position: absolute;
      top: 12px;
      right: 12px;
      z-index: 3;
      background: var(--matcha);
      color: #fff;
      font-size: 0.75rem;
      padding: 4px 10px;
      border-radius: 999px;
      font-weight: 500;
      box-shadow: 0 2px 6px rgba(0,0,0,0.2);
    }

    .upload-photo-label {
      position: absolute;
      bottom: 10px;
      right: 10px;
      z-index: 3;
      background: rgba(255, 255, 255, 0.9);
      color: var(--ink-dark);
      font-size: 0.72rem;
      padding: 4px 10px;
      border-radius: 999px;
      cursor: pointer;
      font-weight: 500;
      box-shadow: 0 2px 8px rgba(0,0,0,0.2);
      transition: background 0.2s, opacity 0.2s;
      opacity: 0.88;
    }

    .upload-photo-label:hover {
      background: #fff;
      color: var(--vermilion);
      opacity: 1;
    }

    .upload-photo-input {
      display: none;
    }

    .card-body {
      padding: 20px;
      flex: 1;
      display: flex;
      flex-direction: column;
    }

    .card-header-line {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 10px;
      margin-bottom: 8px;
    }

    .card-title {
      font-size: 1.25rem;
      font-weight: 700;
      color: var(--ink-dark);
    }

    .card-jp-sub {
      font-size: 0.8rem;
      color: var(--vermilion);
      font-weight: 500;
      letter-spacing: 0.04em;
    }

    .fav-icon-btn {
      background: var(--bg-soft);
      border: none;
      width: 34px;
      height: 34px;
      border-radius: 50%;
      cursor: pointer;
      font-size: 1rem;
      display: grid;
      place-items: center;
      flex-shrink: 0;
      transition: transform 0.2s, background 0.2s;
    }

    .fav-icon-btn:hover {
      transform: scale(1.1);
    }

    .fav-icon-btn.saved {
      background: #FDECEA;
      color: var(--vermilion);
    }

    .card-desc {
      font-size: 0.9rem;
      color: var(--ink-muted);
      margin-bottom: 14px;
    }

    .mini-shop-box {
      background: var(--bg-washi);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px 14px;
      margin-top: auto;
      margin-bottom: 14px;
    }

    .mini-shop-title {
      font-size: 0.78rem;
      color: var(--gold);
      font-weight: 700;
      letter-spacing: 0.05em;
      margin-bottom: 6px;
    }

    .mini-shop-list {
      list-style: none;
      font-size: 0.85rem;
    }

    .mini-shop-list li {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      padding: 3px 0;
      border-bottom: 1px dashed rgba(229, 222, 201, 0.8);
    }

    .mini-shop-list li:last-child {
      border-bottom: none;
    }

    .mini-shop-area {
      font-size: 0.75rem;
      color: var(--ink-muted);
      background: #fff;
      padding: 1px 7px;
      border-radius: 999px;
      border: 1px solid var(--border);
      white-space: nowrap;
    }

    .detail-btn {
      width: 100%;
      padding: 11px 16px;
      background: var(--ink-dark);
      color: #fff;
      border: none;
      border-radius: 10px;
      font-size: 0.9rem;
      font-weight: 500;
      cursor: pointer;
      transition: background 0.2s;
    }

    .detail-btn:hover {
      background: var(--vermilion);
    }

    /* Empty state */
    .empty-state {
      grid-column: 1 / -1;
      text-align: center;
      padding: 56px 20px;
      background: var(--bg-card);
      border: 1px dashed var(--border);
      border-radius: var(--radius);
      color: var(--ink-muted);
    }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(20, 18, 16, 0.65);
      backdrop-filter: blur(4px);
      z-index: 100;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-card {
      background: var(--bg-washi);
      width: 100%;
      max-width: 740px;
      max-height: 90vh;
      overflow-y: auto;
      border-radius: 20px;
      border: 1px solid var(--border);
      box-shadow: 0 25px 60px rgba(0, 0, 0, 0.3);
      position: relative;
    }

    .modal-header {
      background: var(--ink-dark);
      color: #fff;
      padding: 24px 28px;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 16px;
    }

    .modal-header h3 {
      font-size: 1.55rem;
      margin-bottom: 4px;
    }

    .modal-close {
      background: rgba(255, 255, 255, 0.14);
      border: none;
      color: #fff;
      width: 36px;
      height: 36px;
      border-radius: 50%;
      font-size: 1.2rem;
      cursor: pointer;
      flex-shrink: 0;
    }

    .modal-close:hover {
      background: var(--vermilion);
    }

    .modal-content {
      padding: 24px 28px 30px;
    }

    .modal-hero-img-wrap {
      width: 100%;
      height: 240px;
      border-radius: 14px;
      overflow: hidden;
      margin-bottom: 18px;
      border: 1px solid var(--border);
      box-shadow: 0 6px 16px rgba(0,0,0,0.08);
    }

    .modal-hero-img-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .tip-banner {
      background: #fff;
      border-left: 4px solid var(--gold);
      padding: 14px 16px;
      border-radius: 8px;
      margin-bottom: 22px;
      font-size: 0.9rem;
    }

    .tip-banner strong {
      color: var(--gold);
    }

    .restaurant-item {
      background: #fff;
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 18px 20px;
      margin-bottom: 14px;
      box-shadow: 0 4px 14px rgba(0,0,0,0.03);
    }

    .restaurant-top {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 8px;
    }

    .restaurant-name {
      font-size: 1.1rem;
      font-weight: 700;
      color: var(--ink-dark);
    }

    .restaurant-tag {
      font-size: 0.76rem;
      background: var(--bg-soft);
      color: var(--vermilion);
      padding: 3px 10px;
      border-radius: 999px;
      font-weight: 700;
    }

    .restaurant-meta {
      font-size: 0.86rem;
      color: var(--ink-muted);
      margin-bottom: 8px;
      display: grid;
      gap: 4px;
    }

    .restaurant-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 12px;
    }

    .map-link {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      text-decoration: none;
      font-size: 0.82rem;
      color: #fff;
      background: var(--matcha);
      padding: 6px 13px;
      border-radius: 8px;
      font-weight: 500;
    }

    .map-link:hover {
      opacity: 0.9;
    }

    .save-shop-btn {
      font-size: 0.82rem;
      border: 1px solid var(--vermilion);
      background: #fff;
      color: var(--vermilion);
      padding: 6px 13px;
      border-radius: 8px;
      cursor: pointer;
      font-weight: 500;
    }

    .save-shop-btn.saved {
      background: var(--vermilion);
      color: #fff;
    }

    /* Drawer (Wishlist) */
    .drawer-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.45);
      z-index: 120;
      display: none;
      justify-content: flex-end;
    }

    .drawer-backdrop.open {
      display: flex;
    }

    .drawer {
      width: 100%;
      max-width: 400px;
      background: var(--bg-washi);
      height: 100%;
      padding: 24px;
      overflow-y: auto;
      box-shadow: -10px 0 30px rgba(0, 0, 0, 0.2);
      display: flex;
      flex-direction: column;
    }

    .drawer-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-bottom: 14px;
      border-bottom: 1px solid var(--border);
      margin-bottom: 18px;
    }

    .wishlist-item {
      background: #fff;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px 14px;
      margin-bottom: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .remove-btn {
      background: none;
      border: none;
      color: var(--ink-muted);
      cursor: pointer;
      font-size: 1rem;
    }

    .remove-btn:hover {
      color: var(--vermilion);
    }

    footer {
      text-align: center;
      padding: 28px 20px;
      border-top: 1px solid var(--border);
      color: var(--ink-muted);
      font-size: 0.84rem;
      background: rgba(255, 255, 255, 0.5);
    }

    @media (max-width: 640px) {
      .main-grid {
        grid-template-columns: 1fr;
      }
      .modal-content, .modal-header {
        padding: 18px;
      }
      .modal-hero-img-wrap {
        height: 180px;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="nav-container">
      <div class="brand">
        <div class="brand-seal">味</div>
        <div class="brand-text">
          <h1>和食巡禮・日本美食圖鑑</h1>
          <span>12 道經典和食 × 嚴選當地名店地圖</span>
        </div>
      </div>
      <button class="wishlist-btn" id="openWishlistBtn">
        <span>❤️ 美食清單</span>
        <span class="wishlist-count" id="wishlistCount">0</span>
      </button>
    </div>
  </header>

  <section class="hero">
    <div class="hero-tag">JAPANESE GOURMET GUIDE</div>
    <h2>從百年老舖到街頭甜點的味覺旅行</h2>
    <p>根據您精選的 12 道日本代表性美食，收錄東京、京都與福岡在地極具口碑的必吃餐廳、交通位置與點餐秘訣。只要將 12 張照片放進 <code>images/</code> 資料夾並依序命名（01～12），即可自動呈現在網頁中！</p>
    <div class="hero-stats">
      <div class="stat-pill"><strong>12</strong> 道圖片美食全收錄</div>
      <div class="stat-pill"><strong>30+</strong> 家日本當地名店推薦</div>
      <div class="stat-pill"><strong>3</strong> 大美食城市（東京・京都・福岡）</div>
    </div>
  </section>

  <section class="controls">
    <div class="control-panel">
      <div class="filter-row">
        <div class="filter-group" id="categoryFilters">
          <span class="filter-label">料理分類：</span>
          <button class="chip active" data-cat="all">全部</button>
          <button class="chip" data-cat="主食麵飯">主食麵飯</button>
          <button class="chip" data-cat="炭火燒烤炸物">炭火燒烤・炸物</button>
          <button class="chip" data-cat="壽司鍋物">壽司・鍋物</button>
          <button class="chip" data-cat="和菓子甜點">和菓子・甜點</button>
        </div>
        <div class="search-box">
          <span class="search-icon">🔍</span>
          <input type="text" id="searchInput" placeholder="搜尋料理、餐廳或地區（如 淺草）..." />
        </div>
      </div>
      <div class="filter-row">
        <div class="filter-group" id="regionFilters">
          <span class="filter-label">推薦地區：</span>
          <button class="chip region-chip active" data-region="all">全部地區</button>
          <button class="chip region-chip" data-region="東京">東京</button>
          <button class="chip region-chip" data-region="京都">京都</button>
          <button class="chip region-chip" data-region="福岡">福岡</button>
        </div>
      </div>
    </div>
  </section>

  <main class="main-grid" id="foodGrid"></main>

  <footer>
    <p>和食巡禮・日本十二道經典美食指南｜提醒：日本名店多有公休日或採預約／現場發放整理券制度，出發前建議點擊地圖連結確認最新營業資訊。</p>
  </footer>

  <!-- Restaurant Detail Modal -->
  <div class="modal-backdrop" id="detailModal">
    <div class="modal-card">
      <div class="modal-header">
        <div>
          <h3 id="modalTitle"></h3>
          <div id="modalSubtitle" style="font-size: 0.88rem; opacity: 0.82;"></div>
        </div>
        <button class="modal-close" id="closeModalBtn">✕</button>
      </div>
      <div class="modal-content" id="modalBody"></div>
    </div>
  </div>

  <!-- Wishlist Drawer -->
  <div class="drawer-backdrop" id="wishlistDrawer">
    <div class="drawer">
      <div class="drawer-header">
        <h3 class="serif">❤️ 我的日本美食清單</h3>
        <button class="modal-close" style="background: var(--ink-dark);" id="closeDrawerBtn">✕</button>
      </div>
      <div id="wishlistItems" style="flex: 1;"></div>
    </div>
  </div>

  <script>
    const foods = [
      {
        id: 1,
        no: "01",
        name: "竹簾蕎麥麵",
        jp: "ざるそば / Zaru Soba",
        emoji: "🥢",
        gradient: "linear-gradient(135deg, #2B2D2F 0%, #595248 100%)",
        category: "主食麵飯",
        regions: ["東京"],
        desc: "將煮熟的蕎麥麵以冰水緊實冰鎮後盛於竹簾上，撒上海苔絲，搭配蔥花、山葵與濃厚鰹魚醬油沾汁享用。",
        tip: "道地吃法：山葵直接點在麵條上（不攪進醬汁），夾起一小撮麵條輕沾醬汁前段一口吸食，最後再用熱「蕎麥湯」兌入剩餘沾汁飲盡。",
        restaurants: [
          {
            name: "並木藪蕎麥 (並木藪蕎麦)",
            area: "東京・淺草雷門",
            address: "東京都台東区雷門2-11-9（地鐵淺草站步行1-3分鐘）",
            feature: "創業於1913年，江戶三大蕎麥流派「藪」派代表。招牌竹簾蕎麥麵（ざるそば）搭配濃口沾汁，麵香十足。",
            budget: "¥1,000～¥1,999（不接受預約・只收現金）"
          },
          {
            name: "神田松屋本店 (神田まつや)",
            area: "東京・神田",
            address: "東京都千代田区神田須田町1-13（丸之內線淡路町站出口即達）",
            feature: "1884年創業的木造歷史建築，職人每日店內現打。除冷蕎麥麵外，芝麻醬汁蕎麥麵也極受推崇。",
            budget: "¥1,000～¥1,999（不接受預約）"
          }
        ]
      },
      {
        id: 2,
        no: "02",
        name: "日式炭火燒鳥",
        jp: "焼き鳥 / Yakitori",
        emoji: "🍢",
        gradient: "linear-gradient(135deg, #4A2511 0%, #8C4A27 100%)",
        category: "炭火燒烤炸物",
        regions: ["東京"],
        desc: "職人精細分切雞腿、雞蔥串、雞胗、雞肉丸等部位，以高溫備長炭直火烤製，可依部位搭配海鹽或秘傳醬汁。",
        tip: "內行必點部位：雞腿大蔥（ねぎま）、雞肉丸（つくね）以及在口中爆漿的「提燈（ちょうちん）」。",
        restaurants: [
          {
            name: "鳥しき (Torishiki)",
            area: "東京・目黑",
            address: "東京都品川区上大崎2-14-12（JR目黑站步行約3分鐘）",
            feature: "東京燒鳥界傳奇殿堂，連續多年榮獲米其林一星。嚴選福島伊達雞以備長炭燒烤，採用無菜單套餐制。",
            budget: "¥10,000起（需提前電話預約）"
          },
          {
            name: "とり喜 (Toriki)",
            area: "東京・錦糸町",
            address: "東京都墨田区錦糸1-8-13（JR錦糸町站步行約4分鐘）",
            feature: "首家獲米其林星級肯定的串燒名店，擅長用高溫白炭快速鎖住肉汁，外微酥內柔嫩。",
            budget: "¥8,000～¥12,000（建議事先預約）"
          },
          {
            name: "鳥よし (Toriyoshi 中目黑／銀座)",
            area: "東京・中目黑 / 銀座",
            address: "東京都目黒区上目黒2-8-6（中目黑本店）",
            feature: "孕育出無數東京頂尖燒鳥職人的名門老店，備長炭香氣濃郁，多數店鋪採現場排隊制。",
            budget: "¥6,000～¥9,000"
          }
        ]
      },
      {
        id: 3,
        no: "03",
        name: "江戶前鰻魚重",
        jp: "うな重 / Unaju",
        emoji: "🍱",
        gradient: "linear-gradient(135deg, #3A1D12 0%, #753A1E 100%)",
        category: "主食麵飯",
        regions: ["東京"],
        desc: "盛裝於傳統漆器方盒中的蒲燒鰻魚飯。關東做法會先白燒、清蒸去掉多餘油脂，再反覆沾醬炭烤至入口即化。",
        tip: "桌上通常備有「山椒粉」，輕撒少許在肥美的鰻魚上能大幅提升香氣與清爽感。",
        restaurants: [
          {
            name: "尾花 (うなぎ 尾花)",
            area: "東京・南千住",
            address: "東京都荒川区南千住5-33-1（南千住站步行約5分鐘）",
            feature: "明治時代創業的百年傳奇，堅持點餐後現殺蒸烤，肉質像雲朵般綿軟。常獲選 Tabelog 百名店與米其林肯定。",
            budget: "¥6,600～¥10,000（現場排隊制・只收現金）"
          },
          {
            name: "五代目 野田岩",
            area: "東京・東麻布",
            address: "東京都港区東麻布1-5-4（赤羽橋站步行約5分鐘）",
            feature: "超過200年歷史的江戶前老舖，曾多次獲得米其林一星，季節對時還能品嚐稀有的天然鰻魚與白燒料理。",
            budget: "¥6,000～¥12,000"
          },
          {
            name: "淺草 色川",
            area: "東京・淺草",
            address: "東京都台東区雷門2-6-11（淺草站步行約3分鐘）",
            feature: "傳承六代的巷弄人氣老店，曾受《孤獨的美食家》介紹，蒲燒醬香迷人且魚肉細緻。",
            budget: "¥4,500～¥6,500"
          }
        ]
      },
      {
        id: 4,
        no: "04",
        name: "日式銅鑼燒",
        jp: "どら焼き / Dorayaki",
        emoji: "🥞",
        gradient: "linear-gradient(135deg, #6E3B18 0%, #B36E38 100%)",
        category: "和菓子甜點",
        regions: ["東京"],
        desc: "兩片烤得金黃焦香的蜂蜜鬆餅皮，夾入綿密且保有紅豆顆粒口感的北海道十勝紅豆粒餡，是日本國民級經典和菓子。",
        tip: "手工銅鑼燒賞味期限通常只有 2～3 天，建議買完當日直接品嚐，最能感受餅皮濕潤蓬鬆的香氣。",
        restaurants: [
          {
            name: "御菓子司 龜十 (亀十)",
            area: "東京・淺草雷門",
            address: "東京都台東区雷門2-18-11（淺草站2號出口步行2分鐘）",
            feature: "東京銅鑼燒御三家之一，尺寸巨大且餅皮如戚風蛋糕般蓬鬆，黑餡與白餡皆極具人氣，日賣超過3,000個。",
            budget: "1個 ¥430 左右（只收現金・建議預留排隊時間）"
          },
          {
            name: "上野 兔屋 (うさぎや)",
            area: "東京・上野",
            address: "東京都台東区上野1-10-10（御徒町／上野廣小路站步行4分鐘）",
            feature: "1913年創業的現代雙片銅鑼燒元祖！餅皮融入紫雲英蜂蜜Ｑ彈濕潤，與十勝紅豆餡堪稱黃金比例。",
            budget: "1個 ¥240 左右（16:00後建議事先預訂）"
          },
          {
            name: "黑松本舖 草月",
            area: "東京・東十條",
            address: "東京都北区東十条2-15-16（JR東十條站南口步行2分鐘）",
            feature: "同樣名列御三家的老店，招牌「黑松」在麵糊加入黑糖與蜂蜜，烤出獨特松樹皮般的虎紋與濃郁黑糖香。",
            budget: "平價排隊名店"
          }
        ]
      },
      {
        id: 5,
        no: "05",
        name: "日式炭火烤麻糬",
        jp: "焼き餅・あぶり餅 / Yakimochi",
        emoji: "🍡",
        gradient: "linear-gradient(135deg, #52453A 0%, #8A7460 100%)",
        category: "和菓子甜點",
        regions: ["京都", "東京"],
        desc: "將純糯米年糕置於網架或炭火上烘烤至表面金黃膨脹、微焦酥香，可單吃或沾海苔醬油、白味噌與紅豆湯享用。",
        tip: "京都今宮神社的「あぶり餅」一份固定為 11 串或 13 串奇數，象徵吉利與祈求除疫平安。",
        restaurants: [
          {
            name: "一文字屋和輔 (一和)",
            area: "京都・今宮神社",
            address: "京都府京都市北区紫野今宮町69（市巴士「今宮神社前」步行1分鐘）",
            feature: "西元1000年創業，傳承25代、日本現存最古老飲食店之一！只專賣沾滿黃豆粉的炭烤小麻糬佐白味噌甜醬。",
            budget: "1份 ¥600 左右（週三公休）"
          },
          {
            name: "本家根元 かざりや",
            area: "京都・今宮神社",
            address: "京都府京都市北区紫野今宮町96（一和正對面）",
            feature: "創業於1637年、擁有約400年歷史的對門名店。同樣販售炭火烤麻糬，口感比對面更偏Ｑ軟，非常推薦兩家一起PK！",
            budget: "1份 ¥600 左右（只收現金）"
          },
          {
            name: "甘味處 淺草梅園本店",
            area: "東京・淺草",
            address: "東京都台東区浅草1-31-12（淺草仲見世通旁）",
            feature: "創業於1854年的江戶甘味老舖，店內的「田舎しるこ（紅豆湯烤麻糬）」與「元祖粟善哉」讓文豪也流連忘返。",
            budget: "¥800～¥1,200（只收現金）"
          }
        ]
      },
      {
        id: 6,
        no: "06",
        name: "日式炭火燒肉",
        jp: "焼肉 / Yakiniku",
        emoji: "🥩",
        gradient: "linear-gradient(135deg, #4D1818 0%, #8C2D2D 100%)",
        category: "炭火燒烤炸物",
        regions: ["東京"],
        desc: "在炙熱炭爐網架上燒烤油花如雪花般分布的黑毛和牛，從鹽味厚切牛舌、橫膈膜到壽喜燒風格的薄切沙朗，肉香四溢。",
        tip: "頂級和牛油脂豐富，建議順序為「鹽味牛舌 → 瘦肉赤身 → 醬汁油花部位」，最後來一碗冷麵解膩最完美。",
        restaurants: [
          {
            name: "よろにく (Yoroniku 南青山本店)",
            area: "東京・表參道",
            address: "東京都港区南青山6-6-22 LunaRossa B1（表參道站步行10分鐘）",
            feature: "帶動東京精緻燒肉革命的指標名店！全程專人桌邊代烤，招牌「松露壽喜燒」與「絲絨里肌」入口即化。",
            budget: "套餐 ¥12,000～¥16,000（強烈建議提前線上預約）"
          },
          {
            name: "燒肉 Jumbo (焼肉ジャンボ はなれ／本鄉店)",
            area: "東京・文京區本鄉",
            address: "東京都文京区本郷3-27-9（本鄉三丁目站步行4分鐘）",
            feature: "現代燒肉稀少部位始祖，嚴選A5黑毛和牛。必點將薄切牛肉快速炙烤後沾蛋液食用的「野原燒」與「菲力牛煲飯」。",
            budget: "¥10,000～¥15,000（需預約）"
          },
          {
            name: "敘敘苑 (叙々苑)",
            area: "東京・新宿 / 六本木 / 銀座",
            address: "東京都內多間分店（如東京歌劇城53樓等高空景觀店）",
            feature: "日本人心中人氣第一的經典連鎖燒肉，無煙烤爐與貼心服務深受旅客喜愛，午間套餐性價比極高。",
            budget: "午間套餐 ¥3,000起／晚餐 ¥10,000起"
          }
        ]
      },
      {
        id: 7,
        no: "07",
        name: "博多豚骨拉麵＆炒飯",
        jp: "豚骨ラーメン＆焼きめし",
        emoji: "🍜",
        gradient: "linear-gradient(135deg, #754E24 0%, #B38547 100%)",
        category: "主食麵飯",
        regions: ["福岡"],
        desc: "乳白色濃厚豚骨湯底搭配極細直麵、叉燒、青蔥與溏心蛋，再配上一盤鍋氣十足的日式炒飯（半チャーハン／焼きめし），是最滿足的九州庶民組合。",
        tip: "在博多點麵可選擇麵條硬度（推薦「硬め」或「バリカタ」），吃完麵後還能喊一聲「替玉（加麵）」續攤！",
        restaurants: [
          {
            name: "博多拉麵 ShinShin (天神本店／博多DEITOS店)",
            area: "福岡・天神 / 博多車站",
            address: "福岡縣福岡市中央区天神3-2-19（天神站步行5分鐘）",
            feature: "屋台起家的排隊名店，湯頭以豚骨、雞骨與蔬菜熬煮，濃厚卻不帶豬腥味！招牌拉麵搭配半份炒飯與一口餃是絕配。",
            budget: "¥1,000～¥1,500（營業至深夜）"
          },
          {
            name: "博多達摩總本店 (博多だるま)",
            area: "福岡・渡邊通",
            address: "福岡縣福岡市中央区渡辺通1-8-25（渡邊通站步行約3分鐘）",
            feature: "1963年創業，鐵釜16小時熬煮的濃厚重口味豚骨湯底極具代表性，炒飯香氣逼人同樣廣受在地人喜愛。",
            budget: "¥1,000～¥1,500"
          },
          {
            name: "一蘭 本社總本店",
            area: "福岡・中洲",
            address: "福岡縣福岡市博多区中洲5-3-2（中洲川端站步行1分鐘）",
            feature: "發跡於福岡的一蘭總部大樓，24小時營業且保留經典「味集中座位」，是初次朝聖博多豚骨拉麵的經典首選。",
            budget: "¥1,000～¥1,600"
          }
        ]
      },
      {
        id: 8,
        no: "08",
        name: "日式炸豬排定食",
        jp: "とんかつ / Tonkatsu",
        emoji: "🍤",
        gradient: "linear-gradient(135deg, #8F5219 0%, #CC8333 100%)",
        category: "炭火燒烤炸物",
        regions: ["東京"],
        desc: "嚴選國產豚肉裹上酥鬆麵包粉油炸至金黃香脆，搭配大量清爽高麗菜絲與濃郁豬排醬或岩鹽品嚐。",
        tip: "老饕吃法：第一塊建議「原味或只沾少許岩鹽」，最能吃出高品質豬肉脂肪的甘甜與肉汁。",
        restaurants: [
          {
            name: "とんかつ まい泉 (邁泉豬排 青山本店)",
            area: "東京・表參道",
            address: "東京都渋谷区神宮前4-8-5（表參道站A2出口步行3分鐘）",
            feature: "由大正時代澡堂改建的復古大空間，主打「用筷子就能夾斷」的軟嫩豬排與豐富黑豚／茶美豚選擇。",
            budget: "¥1,700～¥4,000（平日午間另有優惠套餐）"
          },
          {
            name: "ぽん多本家 (PON多本家)",
            area: "東京・上野",
            address: "東京都台東区上野3-23-3（上野廣小路站步行2分鐘）",
            feature: "1905年由曾任宮內廳御廚的初代店主創立，連續多年入選米其林必比登，使用自家製豬油低溫油炸。",
            budget: "¥3,000～¥4,500"
          },
          {
            name: "とんかつ 成藏 (成蔵)",
            area: "東京・南阿佐谷",
            address: "東京都杉並区成田東4-33-9（南阿佐谷站步行5分鐘）",
            feature: "東京炸豬排界王者！獨創低溫慢炸出雪白輕盈的「粉雪麵衣」，肉質呈夢幻微粉色且多汁不膩。",
            budget: "¥3,500～¥5,000（採完全預約制）"
          }
        ]
      },
      {
        id: 9,
        no: "09",
        name: "三色糰子／花見糰子",
        jp: "三色団子 / Hanami Dango",
        emoji: "🍡",
        gradient: "linear-gradient(135deg, #6D4C57 0%, #4E6846 100%)",
        category: "和菓子甜點",
        regions: ["東京", "京都"],
        desc: "粉紅、純白與翠綠三顆圓潤糯米糰子串成一串，分別象徵春櫻、白雪與新綠，軟糯微甜最適合邊散步邊配熱茶享用。",
        tip: "三色糰子的順序多為由上而下「粉→白→綠」，代表櫻花季前後的季節更迭（花蕾→盛開→葉櫻）。",
        restaurants: [
          {
            name: "和菓子 楓",
            area: "東京・淺草傳法院通",
            address: "東京都台東区浅草1-36-7（淺草站步行約3分鐘）",
            feature: "在淺草傳法院通深耕30年的和菓子老舖，其經典粉白綠三色「花見糰子」圓潤可愛、口感Ｑ軟不黏牙。",
            budget: "1串 ¥150～¥250"
          },
          {
            name: "向島 言問團子",
            area: "東京・隅田川畔（淺草／向島）",
            address: "東京都墨田区向島5-5-22（隅田公園步行可達）",
            feature: "江戶末期創業的老字號，店名即為招牌三色糰子（小豆餡、白餡、京都白味噌與新潟赤味噌餡），無添加且風味高雅。",
            budget: "3個一組 ¥630 左右"
          },
          {
            name: "羽二重團子 本店",
            area: "東京・日暮里",
            address: "東京都荒川区東日暮里5-54-3（JR日暮里站步行3分鐘）",
            feature: "1819年創業，連夏目漱石等文豪都曾入書稱讚。招牌生醬油烤糰子與紅豆泥糰子口感如「羽二重」絲綢般細膩。",
            budget: "¥500～¥1,000"
          }
        ]
      },
      {
        id: 10,
        no: "10",
        name: "日式可麗餅",
        jp: "クレープ / Japanese Crepe",
        emoji: "🍓",
        gradient: "linear-gradient(135deg, #8F4554 0%, #C47F8A 100%)",
        category: "和菓子甜點",
        regions: ["東京"],
        desc: "捲成甜筒狀的日式散步可麗餅，結合法式薄餅工藝與繽紛鮮奶油、新鮮莓果、冰淇淋與巧克力醬，造型極度吸睛。",
        tip: "照片中的同款品牌正是「gelato pique cafe creperie」，主打加入頂級法國 ÉCHIRÉ 奶油的微酥餅皮！",
        restaurants: [
          {
            name: "gelato pique cafe creperie",
            area: "東京・表參道 / 澀谷 / 池袋 / 惠比壽",
            address: "表參道Hills本館B2F／澀谷Hikarie／池袋Sunshine City／Atre惠比壽西館",
            feature: "正是您圖片中的品牌！以「大人的甜點」為理念，使用法國小麥麵粉與 ÉCHIRÉ 頂級奶油煎出外脆內Ｑ的可麗餅。",
            budget: "¥600～¥1,300"
          },
          {
            name: "Marion Crepes (原宿竹下通店)",
            area: "東京・原宿",
            address: "東京都渋谷区神宮前1-6-15（JR原宿站竹下口步行3分鐘）",
            feature: "1976年創立的日式手持捲筒可麗餅元祖！多達數十種甜鹹口味與滿滿鮮奶油，是原宿散步的經典畫面。",
            budget: "¥500～¥900"
          }
        ]
      },
      {
        id: 11,
        no: "11",
        name: "江戶前壽司",
        jp: "寿司 / Sushi",
        emoji: "🍣",
        gradient: "linear-gradient(135deg, #1E3240 0%, #3E5C76 100%)",
        category: "壽司鍋物",
        regions: ["東京"],
        desc: "集結新鮮鮪魚、鮭魚、鮮蝦握壽司與各類海鮮捲壽司。醋飯酸甜比例與熟成魚鮮，展現日本飲食文化的極致工藝。",
        tip: "享用握壽司時，建議將魚料那一面翻轉輕沾少許醬油（勿讓醋飯吸過多醬油而散開），一口品嚐最佳風味。",
        restaurants: [
          {
            name: "久兵衛 銀座本店",
            area: "東京・銀座",
            address: "東京都中央区銀座8-7-6（地鐵新橋／銀座站步行5分鐘）",
            feature: "1935年創業、發明「軍艦卷」的日本江戶前壽司殿堂！細膩刀工與數寄屋造空間美學令人難忘。",
            budget: "午間 ¥8,250起／晚間套餐 ¥16,500起（建議預約）"
          },
          {
            name: "梅丘壽司美登利 (銀座店／澀谷店)",
            area: "東京・銀座 / 澀谷",
            address: "東京都中央区銀座7-2先（銀座店）／澀谷Mark City（澀谷店）",
            feature: "豐洲市場每日直送的高CP值人氣王，以超厚切生魚片與蓋滿整盤的「特大元祖一條星鰻壽司」聞名。",
            budget: "¥2,500～¥4,500（建議提早抽號碼牌或線上候位）"
          },
          {
            name: "築地 鮨山治",
            area: "東京・築地",
            address: "東京都中央区築地4-9-11 2F（築地站步行約5分鐘）",
            feature: "深耕築地超過70年的在地老舖，漁獲鮮度無可挑剔，可在充滿老東京人情味的吧台享用實打實的江戶前手藝。",
            budget: "¥3,000～¥6,000"
          }
        ]
      },
      {
        id: 12,
        no: "12",
        name: "日式關東煮",
        jp: "おでん / Oden",
        emoji: "🍲",
        gradient: "linear-gradient(135deg, #3D352B 0%, #6B5C49 100%)",
        category: "壽司鍋物",
        regions: ["東京"],
        desc: "在柴魚與昆布熬煮的滾燙高湯中，慢火燉煮白蘿蔔、水煮蛋、蒟蒻、鱈寶、竹輪、福袋年糕與炸魚餅，冬日裡最暖心的庶民美食。",
        tip: "關東風關東煮湯色較深（醬油調味），習慣搭配「黃芥末（からし）」提味；老舖常備有豆腐飯作為收尾。",
        restaurants: [
          {
            name: "日本橋 お多幸本店",
            area: "東京・日本橋",
            address: "東京都中央区日本橋2-2-3（日本橋站B5出口步行1分鐘）",
            feature: "1923年創業的百年關東煮名店！除入味透徹的經典關東煮外，淋上秘製滷汁與整塊老豆腐的「とうめし（豆腐飯）」更是必吃絕品。",
            budget: "¥2,500～¥4,000"
          },
          {
            name: "淺草關東煮 大多福 (お多福)",
            area: "東京・淺草",
            address: "東京都台東区千束1-6-2（淺草TX站步行約7分鐘）",
            feature: "1915年創業、入選米其林必比登推介的百年老宅名店！以昆布與柴魚熬煮超過30種食材，庭園建築氛圍極佳。",
            budget: "¥3,500～¥5,500"
          },
          {
            name: "新橋 お多幸",
            area: "東京・新橋",
            address: "東京都港区新橋3-7-9 カワベビルB1（JR新橋站步行約3分鐘）",
            feature: "昭和7年（1932年）創業，保留經典關東風味高湯與超過25種手工關東煮，充滿濃厚下班後居酒屋氣氛。",
            budget: "¥3,000～¥4,500（週日及國定假日公休）"
          }
        ]
      }
    ];

    let activeCategory = "all";
    let activeRegion = "all";
    let searchQuery = "";
    let uploadedPhotos = {};
    let wishlist = JSON.parse(localStorage.getItem("jpFoodWishlist") || "[]");

    const foodGrid = document.getElementById("foodGrid");
    const detailModal = document.getElementById("detailModal");
    const wishlistDrawer = document.getElementById("wishlistDrawer");
    const wishlistCount = document.getElementById("wishlistCount");

    function getImgCandidates(f) {
      return [
        `images/${f.no}.jpg`,
        `images/${f.no}.png`,
        `images/${f.no}.jpeg`,
        `images/${f.no}.webp`,
        `images/${f.id}.jpg`,
        `images/${f.id}.png`
      ];
    }

    window.handleImgError = function(img, hideParentOnFail = false) {
      const foodId = parseInt(img.dataset.foodId, 10);
      const f = foods.find(item => item.id === foodId);
      if (!f) {
        if (hideParentOnFail && img.parentElement) img.parentElement.style.display = "none";
        else img.style.display = "none";
        return;
      }
      const candidates = getImgCandidates(f);
      const nextIdx = parseInt(img.dataset.try || "0", 10) + 1;
      if (nextIdx < candidates.length) {
        img.dataset.try = nextIdx;
        img.src = candidates[nextIdx];
      } else {
        if (hideParentOnFail && img.parentElement) {
          img.parentElement.style.display = "none";
        } else {
          img.style.display = "none";
        }
      }
    };

    function saveWishlist() {
      localStorage.setItem("jpFoodWishlist", JSON.stringify(wishlist));
      updateWishlistUI();
    }

    function toggleWishlistItem(id, title, subtitle) {
      const idx = wishlist.findIndex(item => item.id === id);
      if (idx > -1) {
        wishlist.splice(idx, 1);
      } else {
        wishlist.push({ id, title, subtitle });
      }
      saveWishlist();
      renderCards();
    }

    function updateWishlistUI() {
      wishlistCount.textContent = wishlist.length;
      const container = document.getElementById("wishlistItems");
      if (wishlist.length === 0) {
        container.innerHTML = `<p style="color: var(--ink-muted); text-align: center; padding: 40px 10px;">尚未加入任何美食或餐廳。<br>點擊卡片上的 ❤️ 即可收藏！</p>`;
        return;
      }
      container.innerHTML = wishlist.map(item => `
        <div class="wishlist-item">
          <div>
            <div style="font-weight: 700; font-size: 0.95rem;">${escapeHtml(item.title)}</div>
            <div style="font-size: 0.8rem; color: var(--ink-muted);">${escapeHtml(item.subtitle)}</div>
          </div>
          <button class="remove-btn" onclick="removeWishlist('${escapeAttr(item.id)}')" title="移除">✕</button>
        </div>
      `).join("");
    }

    window.removeWishlist = function(id) {
      wishlist = wishlist.filter(item => item.id !== id);
      saveWishlist();
      renderCards();
    };

    function escapeHtml(str) {
      return String(str).replace(/[&<>"']/g, m => ({
        "&": "&amp;", "<": "&lt;", ">": "&gt;", "\"": "&quot;", "'": "&#39;"
      }[m]));
    }

    function escapeAttr(str) {
      return String(str).replace(/'/g, "\\'");
    }

    function renderCards() {
      const filtered = foods.filter(f => {
        const matchCat = activeCategory === "all" || f.category === activeCategory;
        const matchRegion = activeRegion === "all" || f.regions.includes(activeRegion);
        const q = searchQuery.trim().toLowerCase();
        const matchSearch = !q ||
          f.name.toLowerCase().includes(q) ||
          f.jp.toLowerCase().includes(q) ||
          f.desc.toLowerCase().includes(q) ||
          f.restaurants.some(r => r.name.toLowerCase().includes(q) || r.area.toLowerCase().includes(q));
        return matchCat && matchRegion && matchSearch;
      });

      if (filtered.length === 0) {
        foodGrid.innerHTML = `<div class="empty-state">找不到符合「${escapeHtml(searchQuery)}」條件的日本美食，試著切換分類或關鍵字吧！</div>`;
        return;
      }

      foodGrid.innerHTML = filtered.map(f => {
        const foodWishId = `food-${f.id}`;
        const isSaved = wishlist.some(w => w.id === foodWishId);
        const manualUrl = uploadedPhotos[f.id];
        const imgSrc = manualUrl || getImgCandidates(f)[0];

        return `
          <article class="food-card">
            <div class="card-visual" style="background: ${f.gradient}">
              <div class="pattern-bg"></div>
              <img
                src="${imgSrc}"
                alt="${escapeHtml(f.name)}"
                class="user-photo"
                ${manualUrl ? "" : `data-food-id="${f.id}" data-try="0" onerror="handleImgError(this, false)"`}
              />
              <span class="card-number">NO.${f.no}</span>
              <span class="card-region-badge">${f.regions.join(" / ")}</span>
              <div class="food-emoji">${f.emoji}</div>
              <div class="jp-watermark">${f.jp.split("/")[0].trim()}</div>
              <label class="upload-photo-label" title="可手動選取電腦中的照片更換">
                📷 換圖
                <input type="file" accept="image/*" class="upload-photo-input" onchange="handlePhotoUpload(event, ${f.id})" />
              </label>
            </div>
            <div class="card-body">
              <div class="card-header-line">
                <div>
                  <h3 class="card-title serif">${escapeHtml(f.name)}</h3>
                  <div class="card-jp-sub">${escapeHtml(f.jp)}</div>
                </div>
                <button class="fav-icon-btn ${isSaved ? "saved" : ""}" onclick="toggleWishlistItem('${foodWishId}', '${escapeAttr(f.name)}', '${escapeAttr(f.regions.join("・") + "必吃")}')" title="收藏這道料理">
                  ${isSaved ? "❤️" : "🤍"}
                </button>
              </div>
              <p class="card-desc">${escapeHtml(f.desc)}</p>
              <div class="mini-shop-box">
                <div class="mini-shop-title">📍 當地推薦名店</div>
                <ul class="mini-shop-list">
                  ${f.restaurants.map(r => `
                    <li>
                      <span>${escapeHtml(r.name)}</span>
                      <span class="mini-shop-area">${escapeHtml(r.area)}</span>
                    </li>
                  `).join("")}
                </ul>
              </div>
              <button class="detail-btn" onclick="openDetailModal(${f.id})">查看推薦餐廳與交通詳情 →</button>
            </div>
          </article>
        `;
      }).join("");
    }

    window.handlePhotoUpload = function(event, foodId) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(e) {
        uploadedPhotos[foodId] = e.target.result;
        renderCards();
      };
      reader.readAsDataURL(file);
    };

    window.openDetailModal = function(foodId) {
      const f = foods.find(item => item.id === foodId);
      if (!f) return;

      document.getElementById("modalTitle").textContent = `${f.emoji} ${f.name}`;
      document.getElementById("modalSubtitle").textContent = `${f.jp}｜推薦地區：${f.regions.join("・")}`;

      const manualUrl = uploadedPhotos[f.id];
      const imgSrc = manualUrl || getImgCandidates(f)[0];

      const restaurantsHtml = f.restaurants.map((r, index) => {
        const shopWishId = `shop-${f.id}-${index}`;
        const isSaved = wishlist.some(w => w.id === shopWishId);
        const mapUrl = `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(r.name + " " + r.area)}`;
        return `
          <div class="restaurant-item">
            <div class="restaurant-top">
              <div class="restaurant-name">${escapeHtml(r.name)}</div>
              <span class="restaurant-tag">${escapeHtml(r.area)}</span>
            </div>
            <div class="restaurant-meta">
              <div><strong>特色亮點：</strong>${escapeHtml(r.feature)}</div>
              <div><strong>地址交通：</strong>${escapeHtml(r.address)}</div>
              <div><strong>參考預算：</strong>${escapeHtml(r.budget)}</div>
            </div>
            <div class="restaurant-actions">
              <a href="${mapUrl}" target="_blank" rel="noopener noreferrer" class="map-link">🗺️ 在 Google 地圖查看</a>
              <button class="save-shop-btn ${isSaved ? "saved" : ""}" onclick="toggleShopInModal('${shopWishId}', '${escapeAttr(r.name)}', '${escapeAttr(f.name + "｜" + r.area)}', ${f.id})">
                ${isSaved ? "✓ 已加入清單" : "+ 加入美食清單"}
              </button>
            </div>
          </div>
        `;
      }).join("");

      document.getElementById("modalBody").innerHTML = `
        <div class="modal-hero-img-wrap">
          <img
            src="${imgSrc}"
            alt="${escapeHtml(f.name)}"
            ${manualUrl ? "" : `data-food-id="${f.id}" data-try="0" onerror="handleImgError(this, true)"`}
          />
        </div>
        <div class="tip-banner">
          <strong>💡 職人品嚐小秘訣：</strong>${escapeHtml(f.tip)}
        </div>
        <h4 class="serif" style="margin-bottom: 12px; font-size: 1.1rem;">嚴選日本當地推薦餐廳</h4>
        ${restaurantsHtml}
      `;

      detailModal.classList.add("open");
    };

    window.toggleShopInModal = function(shopId, name, subtitle, foodId) {
      toggleWishlistItem(shopId, name, subtitle);
      openDetailModal(foodId);
    };

    // Event Listeners
    document.querySelectorAll("#categoryFilters .chip").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll("#categoryFilters .chip").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        activeCategory = btn.dataset.cat;
        renderCards();
      });
    });

    document.querySelectorAll("#regionFilters .chip").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll("#regionFilters .chip").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        activeRegion = btn.dataset.region;
        renderCards();
      });
    });

    document.getElementById("searchInput").addEventListener("input", e => {
      searchQuery = e.target.value;
      renderCards();
    });

    document.getElementById("closeModalBtn").addEventListener("click", () => {
      detailModal.classList.remove("open");
    });

    detailModal.addEventListener("click", e => {
      if (e.target === detailModal) detailModal.classList.remove("open");
    });

    document.getElementById("openWishlistBtn").addEventListener("click", () => {
      wishlistDrawer.classList.add("open");
    });

    document.getElementById("closeDrawerBtn").addEventListener("click", () => {
      wishlistDrawer.classList.remove("open");
    });

    wishlistDrawer.addEventListener("click", e => {
      if (e.target === wishlistDrawer) wishlistDrawer.classList.remove("open");
    });

    // Init
    updateWishlistUI();
    renderCards();
  </script>
</body>
</html>
