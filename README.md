<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>可愛石頭開盲盒 - 自動變現＆警衛怒氣抓包版</title>
<style>
  :root {
    --bg-color: #f4f3ef;
    --tray-color: #dcd6ca;
    --box-front: #9ba8a5;
    --box-side: #7f8e8b;
    --box-top: #c2cbc8;
    --accent: #5c6b73;
    --text-dark: #2f3e46;
    --money-color: #2a9d8f;
  }

  * {
    box-sizing: border-box;
    user-select: none;
    -webkit-user-select: none;
  }

  body {
    margin: 0;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background-color: var(--bg-color);
    color: var(--text-dark);
    display: flex;
    flex-direction: column;
    align-items: center;
    min-height: 100vh;
    padding: 18px 20px 28px;
  }

  h1 {
    margin: 0 0 10px 0;
    color: #354f52;
    font-size: 2rem;
    text-shadow: 1px 1px 0px #fff;
  }

  /* 主頁警衛列 */
  .guard-banner {
    display: flex;
    align-items: center;
    gap: 14px;
    background: #fff;
    padding: 10px 20px;
    border-radius: 18px;
    box-shadow: 0 6px 16px rgba(0,0,0,0.08);
    border: 3px solid #52796f;
    margin-bottom: 14px;
    max-width: 600px;
    width: 100%;
    transition: border-color 0.25s, background 0.25s;
  }

  .guard-banner.warning {
    border-color: #e9c46a;
    background: #fffdf4;
  }

  .guard-banner.facing {
    border-color: #e63946;
    background: #fff2f2;
  }

  .guard-avatar {
    width: 54px;
    height: 54px;
    border-radius: 14px;
    background: #354f52;
    color: #fff;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 2rem;
    flex-shrink: 0;
    transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1), background 0.25s;
  }

  .guard-banner.warning .guard-avatar {
    background: #c98a1e;
    transform: rotateY(90deg) scale(1.05);
  }

  .guard-banner.facing .guard-avatar {
    background: #d62828;
    transform: rotateY(180deg) scale(1.1);
  }

  .guard-info {
    flex: 1;
    min-width: 0;
  }

  .guard-status-title {
    font-weight: bold;
    font-size: 1rem;
    color: #2b9348;
  }

  .guard-banner.warning .guard-status-title { color: #b67600; }
  .guard-banner.facing .guard-status-title { color: #d62828; }

  .guard-meter {
    margin-top: 6px;
    height: 8px;
    background: #e6ecea;
    border-radius: 999px;
    overflow: hidden;
  }

  .guard-meter-fill {
    height: 100%;
    width: 0%;
    background: #2b9348;
    transition: width 0.12s linear, background 0.25s;
  }

  .guard-banner.warning .guard-meter-fill { background: #e9c46a; }
  .guard-banner.facing .guard-meter-fill { background: #e63946; }

  .stats-bar {
    display: flex;
    gap: 12px;
    background: #fff;
    padding: 12px 22px;
    border-radius: 50px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.06);
    margin-bottom: 18px;
    font-weight: bold;
    font-size: 0.95rem;
    flex-wrap: wrap;
    justify-content: center;
    align-items: center;
  }

  .money-badge {
    background: #e9f5f3;
    color: var(--money-color);
    padding: 5px 14px;
    border-radius: 20px;
    border: 2px solid #b7e4c7;
    font-size: 1.05rem;
  }

  .btn {
    background: var(--accent);
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 25px;
    font-size: 0.95rem;
    font-weight: bold;
    cursor: pointer;
    box-shadow: 0 4px 0 #3f4b52;
    transition: all 0.1s;
  }

  .btn:hover:not(:disabled) { filter: brightness(1.06); }
  .btn:active:not(:disabled) { transform: translateY(3px); box-shadow: 0 1px 0 #3f4b52; }
  .btn:disabled { background: #ccc; box-shadow: 0 4px 0 #aaa; cursor: not-allowed; }
  .btn-secondary { background: #52796f; box-shadow: 0 4px 0 #354f52; }
  .btn-danger { background: #d62828; box-shadow: 0 4px 0 #9b1c1c; }

  /* 中盒 3D 展示櫃 */
  .display-case {
    background: var(--tray-color);
    padding: 28px 24px;
    border-radius: 22px;
    box-shadow: 0 16px 32px rgba(0,0,0,0.12), inset 0 -5px 0 rgba(0,0,0,0.06);
    border: 4px solid #fff;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
    max-width: 600px;
    width: 100%;
    margin-bottom: 25px;
  }

  .mini-scene {
    height: 155px;
    perspective: 700px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    position: relative;
  }

  .mini-scene.opened { cursor: default; }

  .mini-cube {
    width: 82px;
    height: 98px;
    position: relative;
    transform-style: preserve-3d;
    transform: rotateX(-16deg) rotateY(-24deg);
    transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
  }

  .mini-scene:not(.opened):hover .mini-cube {
    transform: rotateX(-22deg) rotateY(-12deg) translateY(-10px) scale(1.06);
  }

  .mini-face {
    position: absolute;
    box-sizing: border-box;
    border: 1.5px solid rgba(255,255,255,0.72);
    backface-visibility: visible;
  }

  .mini-front {
    width: 82px;
    height: 98px;
    background: linear-gradient(145deg, #b3bfbc, #8f9e9b);
    transform: translateZ(41px);
    border-radius: 4px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    color: #fff;
  }

  .mini-back { width: 82px; height: 98px; background: #677572; transform: rotateY(180deg) translateZ(41px); border-radius: 4px; }
  .mini-left { width: 82px; height: 98px; background: #778683; transform: rotateY(-90deg) translateZ(41px); border-radius: 4px; }
  .mini-right { width: 82px; height: 98px; background: #7e8d8a; transform: rotateY(90deg) translateZ(41px); border-radius: 4px; }
  .mini-top { width: 82px; height: 82px; background: linear-gradient(145deg, #d3dad8, #b2beba); transform: rotateX(90deg) translateZ(41px); }
  .mini-bottom { width: 82px; height: 82px; background: #4e5b58; top: 16px; transform: rotateX(-90deg) translateZ(41px); }

  .mini-price {
    position: absolute;
    top: 5px;
    right: 5px;
    background: rgba(0,0,0,0.28);
    font-size: 0.65rem;
    padding: 1px 5px;
    border-radius: 6px;
    font-weight: bold;
  }

  .mini-q { font-size: 1.7rem; text-shadow: 0 2px 4px rgba(0,0,0,0.2); }
  .mini-tag { margin-top: 5px; background: rgba(255,255,255,0.9); color: #354f52; font-size: 0.66rem; padding: 1px 6px; border-radius: 8px; font-weight: bold; }

  .mini-opened-card {
    width: 100%;
    height: 128px;
    background: #fff;
    border: 2.5px dashed #cfd4d2;
    border-radius: 14px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    box-shadow: inset 0 4px 10px rgba(0,0,0,0.05);
    animation: popIn 0.35s ease;
  }

  .mini-opened-card.rare {
    background: linear-gradient(135deg, #fff9db, #ffdeeb, #e3f2fd);
    border: 2.5px solid gold;
  }

  .rarity-pill {
    display: inline-block;
    padding: 2px 8px;
    border-radius: 10px;
    font-size: 0.68rem;
    font-weight: bold;
    color: #fff;
    margin-bottom: 3px;
  }
  .r-common { background: #8d99ae; }
  .r-rare { background: #4ea8de; }
  .r-epic { background: #9b5de5; }
  .r-legend { background: #f77f00; }
  .r-hidden { background: linear-gradient(90deg, #ff595e, #ffca3a, #8ac926, #1982c4, #6a4c93); }

  /* 收藏庫區 */
  .collection {
    background: #fff;
    padding: 18px 20px;
    border-radius: 16px;
    max-width: 900px;
    width: 100%;
    box-shadow: 0 5px 15px rgba(0,0,0,0.05);
  }

  .collection-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 12px;
    flex-wrap: wrap;
    gap: 8px;
  }

  .collection h3 { margin: 0; font-size: 1.05rem; }

  .filter-bar {
    display: flex;
    gap: 6px;
    flex-wrap: wrap;
    margin-bottom: 14px;
  }

  .filter-btn {
    border: 1px solid #d5dcd9;
    background: #f6f8f7;
    color: #354f52;
    padding: 4px 12px;
    border-radius: 999px;
    font-size: 0.78rem;
    font-weight: bold;
    cursor: pointer;
  }

  .filter-btn.active {
    background: #354f52;
    color: #fff;
    border-color: #354f52;
  }

  .collection-grid {
    display: grid;
    grid-template-columns: repeat(6, 1fr);
    gap: 10px;
  }

  .col-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 10px 6px;
    border-radius: 12px;
    background: #f5f5f5;
    font-size: 0.72rem;
    text-align: center;
    border: 2px solid transparent;
    transition: all 0.2s;
  }

  .col-item.locked { opacity: 0.52; }
  .col-item.owned { background: #f7faf9; border-color: #c7d6d2; }
  .col-item.rare-slot.owned { background: linear-gradient(135deg, #fff9db, #ffdeeb); border-color: gold; }
  .col-item .emoji { font-size: 1.8rem; margin: 4px 0; }
  .col-item .val-text { color: var(--money-color); font-weight: bold; font-size: 0.72rem; }
  .col-item .qty-badge { background: var(--text-dark); color: #fff; padding: 1px 6px; border-radius: 10px; font-size: 0.66rem; margin-top: 2px; }

  /* 彈窗 Modal */
  .modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(20, 28, 30, 0.72);
    backdrop-filter: blur(5px);
    display: none;
    align-items: center;
    justify-content: center;
    z-index: 100;
    padding: 20px;
  }
  .modal-overlay.active { display: flex; }

  .modal-card {
    background: #fff;
    padding: 22px 24px 26px;
    border-radius: 25px;
    max-width: 460px;
    width: 100%;
    text-align: center;
    position: relative;
    box-shadow: 0 25px 60px rgba(0,0,0,0.35);
    overflow: hidden;
  }

  .modal-guard-tag {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 4px 12px;
    border-radius: 999px;
    font-size: 0.8rem;
    font-weight: bold;
    background: #e9f5f3;
    color: #2b9348;
    margin-bottom: 6px;
  }
  .modal-guard-tag.warning { background: #fff3cd; color: #9c6500; }
  .modal-guard-tag.facing { background: #ffe3e3; color: #c92a2a; }

  .close-modal {
    position: absolute;
    top: 14px;
    right: 18px;
    font-size: 1.5rem;
    cursor: pointer;
    color: #999;
    background: none;
    border: none;
    z-index: 20;
  }

  /* 被抓包怒氣表情 Overlay */
  .angry-overlay {
    display: none;
    position: absolute;
    inset: 0;
    background: rgba(214, 40, 40, 0.95);
    color: #fff;
    z-index: 30;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 10px;
    padding: 24px;
    animation: angerShake 0.28s infinite alternate;
  }
  .angry-overlay.active { display: flex; }
  .angry-face { font-size: 5.2rem; filter: drop-shadow(0 8px 16px rgba(0,0,0,0.35)); }
  .angry-title { font-size: 1.55rem; font-weight: 900; letter-spacing: 1px; }
  .angry-sub { font-size: 0.95rem; opacity: 0.95; }

  @keyframes angerShake {
    0% { transform: translateX(-6px) rotate(-1.5deg); }
    100% { transform: translateX(6px) rotate(1.5deg); }
  }

  .scene-3d {
    width: 290px;
    height: 235px;
    margin: 10px auto 10px auto;
    perspective: 900px;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    cursor: grab;
    touch-action: none;
    border-radius: 18px;
    background: radial-gradient(circle at 50% 60%, rgba(220,214,202,0.45), rgba(220,214,202,0.08) 72%);
  }

  .scene-3d:active { cursor: grabbing; }

  .drag-hint-pill {
    position: absolute;
    top: 10px;
    left: 50%;
    transform: translateX(-50%);
    background: rgba(53, 79, 82, 0.84);
    color: #fff;
    font-size: 0.72rem;
    padding: 4px 12px;
    border-radius: 999px;
    pointer-events: none;
    white-space: nowrap;
  }

  .box-shadow-floor {
    position: absolute;
    bottom: 20px;
    width: 156px;
    height: 36px;
    background: radial-gradient(ellipse at center, rgba(0,0,0,0.26) 0%, rgba(0,0,0,0) 70%);
    transform: rotateX(75deg);
    pointer-events: none;
  }

  .cube-wrapper {
    width: 130px;
    height: 150px;
    position: relative;
    transform-style: preserve-3d;
    transition: transform 0.08s linear;
  }

  .cube-wrapper.opening-transition {
    transition: transform 0.65s cubic-bezier(0.22, 1, 0.36, 1);
  }

  .cube-face {
    position: absolute;
    box-sizing: border-box;
    border: 2px solid rgba(255,255,255,0.65);
    backface-visibility: visible;
  }

  .face-front {
    width: 130px;
    height: 150px;
    background: linear-gradient(145deg, #aeb9b6, #8f9e9b);
    transform: translateZ(65px);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    border-radius: 4px;
  }

  .face-back {
    width: 130px;
    height: 150px;
    background: #6c7a77;
    transform: rotateY(180deg) translateZ(65px);
    border-radius: 4px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: rgba(255,255,255,0.55);
    font-size: 0.8rem;
    font-weight: bold;
  }

  .face-left { width: 130px; height: 150px; background: #7c8b88; transform: rotateY(-90deg) translateZ(65px); border-radius: 4px; }
  .face-right { width: 130px; height: 150px; background: #7f8e8b; transform: rotateY(90deg) translateZ(65px); border-radius: 4px; }
  .face-bottom { width: 130px; height: 130px; background: #52605d; top: 20px; transform: rotateX(-90deg) translateZ(65px); }

  .face-inner {
    position: absolute;
    width: 126px;
    height: 126px;
    left: 2px;
    top: 2px;
    background: radial-gradient(circle, #2a3436 20%, #151b1c 100%);
    transform: rotateX(90deg) translateZ(63px);
    pointer-events: none;
  }

  .face-top-lid {
    position: absolute;
    width: 130px;
    height: 130px;
    top: 0;
    left: 0;
    background: linear-gradient(145deg, #cfd6d4, #b2beba);
    border: 2px solid rgba(255,255,255,0.85);
    transform-origin: top center;
    transform: rotateX(90deg) translateZ(65px);
    transition: transform 0.75s cubic-bezier(0.22, 1, 0.36, 1);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.6rem;
    color: rgba(255,255,255,0.75);
  }

  .face-top-lid.open { transform: rotateX(205deg) translateZ(65px); }

  .tear-strip-3d {
    position: absolute;
    top: 12px;
    left: -2px;
    width: 134px;
    height: 28px;
    background: rgba(255,255,255,0.94);
    border-top: 2.5px dashed #354f52;
    border-bottom: 2.5px dashed #354f52;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.72rem;
    font-weight: bold;
    color: #354f52;
    cursor: ew-resize;
    touch-action: none;
    z-index: 8;
    box-shadow: 0 2px 6px rgba(0,0,0,0.14);
    transform-origin: left center;
    transition: opacity 0.3s;
  }

  .tear-strip-3d.ripped-away {
    transform: translate3d(150px, -24px, 45px) rotateZ(28deg) rotateY(50deg) !important;
    opacity: 0;
    pointer-events: none;
    transition: transform 0.45s ease-out, opacity 0.4s ease-out;
  }

  .tear-track-wrap { margin: 6px auto 12px auto; max-width: 300px; }
  .tear-track-label { font-size: 0.8rem; font-weight: bold; color: #354f52; margin-bottom: 5px; display: flex; justify-content: space-between; }

  .tear-track {
    position: relative;
    height: 36px;
    background: #eef1f0;
    border: 2px dashed #8f9e9b;
    border-radius: 999px;
    overflow: hidden;
    display: flex;
    align-items: center;
    padding: 3px;
    touch-action: none;
  }

  .tear-fill {
    position: absolute;
    left: 0;
    top: 0;
    bottom: 0;
    width: 0%;
    background: linear-gradient(90deg, #81b29a, #2a9d8f);
    opacity: 0.28;
    transition: width 0.04s linear;
  }

  .tear-thumb {
    position: relative;
    z-index: 2;
    height: 28px;
    padding: 0 14px;
    border-radius: 999px;
    background: #354f52;
    color: #fff;
    font-size: 0.78rem;
    font-weight: bold;
    display: flex;
    align-items: center;
    gap: 5px;
    cursor: grab;
    box-shadow: 0 3px 8px rgba(0,0,0,0.2);
    transform: translateX(0px);
  }

  .tear-thumb:active { cursor: grabbing; }

  .reveal-item-3d {
    position: absolute;
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 4rem;
    transform: translateY(18px) translateZ(0px) scale(0.2);
    opacity: 0;
    pointer-events: none;
    transition: transform 0.75s cubic-bezier(0.34, 1.56, 0.64, 1), opacity 0.35s ease;
    filter: drop-shadow(0 12px 18px rgba(0,0,0,0.28));
  }

  .reveal-item-3d.popped { transform: translateY(-95px) translateZ(35px) scale(1.18) rotateY(360deg); opacity: 1; }
  .reveal-item-3d.rare-glow { filter: drop-shadow(0 0 22px gold) drop-shadow(0 0 12px #ff85c0); }

  .modal-actions { display: flex; gap: 10px; justify-content: center; flex-wrap: wrap; margin-top: 8px; }

  .result-display {
    display: none;
    flex-direction: column;
    align-items: center;
    animation: popIn 0.45s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  }

  .result-display .big-emoji { font-size: 4.8rem; margin: 8px 0; filter: drop-shadow(0 10px 10px rgba(0,0,0,0.15)); }

  /* 換中盒預覽清單 */
  .preview-list {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 8px;
    margin: 14px 0 10px;
    text-align: left;
  }

  .preview-row {
    background: #f6f8f7;
    border: 1.5px solid #dce3e0;
    border-radius: 12px;
    padding: 8px 10px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 0.82rem;
  }

  .preview-row.opened-row { opacity: 0.55; background: #efefef; }
  .preview-total {
    background: #e9f5f3;
    color: #2a9d8f;
    font-weight: bold;
    padding: 8px 12px;
    border-radius: 12px;
    margin-bottom: 14px;
    font-size: 0.95rem;
  }

  .toast {
    position: fixed;
    bottom: 25px;
    background: rgba(42, 157, 143, 0.95);
    color: #fff;
    padding: 10px 22px;
    border-radius: 30px;
    font-weight: bold;
    box-shadow: 0 6px 20px rgba(0,0,0,0.2);
    opacity: 0;
    transform: translateY(20px);
    transition: all 0.3s;
    pointer-events: none;
    z-index: 200;
  }
  .toast.show { opacity: 1; transform: translateY(0); }
  .toast.error { background: rgba(214, 40, 40, 0.96); }

  @keyframes popIn {
    0% { transform: scale(0.3); opacity: 0; }
    100% { transform: scale(1); opacity: 1; }
  }

  @media (max-width: 780px) {
    .collection-grid { grid-template-columns: repeat(4, 1fr); }
  }
  @media (max-width: 520px) {
    .collection-grid { grid-template-columns: repeat(3, 1fr); }
    .display-case { gap: 12px; padding: 16px; }
    .preview-list { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

  <h1>🪨 可愛石頭開盲盒</h1>

  <!-- 主頁警衛巡邏列 -->
  <div class="guard-banner" id="guardBanner">
    <div class="guard-avatar" id="guardAvatar">🧥</div>
    <div class="guard-info">
      <div class="guard-status-title" id="guardTitle">警衛背對中 — 可以偷搖盒子！</div>
      <div class="guard-meter">
        <div class="guard-meter-fill" id="guardMeterFill"></div>
      </div>
    </div>
  </div>

  <div class="stats-bar">
    <span class="money-badge">💰 資金：$<span id="moneyDisplay">3000</span></span>
    <span>單盒價格：<strong>$300</strong></span>
    <span>中盒：#<span id="caseCount">1</span></span>
    <button class="btn btn-secondary" onclick="openCasePreviewModal()">🔄 更換新中盒</button>
    <button class="btn" id="restartBtn" onclick="resetGame()" style="display:none;">🔁 重新開始遊戲</button>
  </div>

  <!-- 一中盒 6 個（全 3D 不重複） -->
  <div class="display-case" id="displayCase"></div>

  <!-- 收藏庫與圖鑑（抽到自動賣出，僅展示解鎖與累計） -->
  <div class="collection">
    <div class="collection-header">
      <h3>🎒 石頭圖鑑與抽到紀錄（共 30 款 · 抽到自動賣出變現）</h3>
      <span style="font-size: 0.85rem; color: #666;">
        累計售出：$<span id="totalSoldValue">0</span> ｜ 圖鑑：<span id="unlockedCount">0</span>/30
      </span>
    </div>
    <div class="filter-bar" id="filterBar">
      <button class="filter-btn active" data-filter="全部">全部 (30)</button>
      <button class="filter-btn" data-filter="一般">一般 (7)</button>
      <button class="filter-btn" data-filter="稀有">稀有 (8)</button>
      <button class="filter-btn" data-filter="史詩">史詩 (7)</button>
      <button class="filter-btn" data-filter="傳說">傳說 (5)</button>
      <button class="filter-btn" data-filter="隱藏款">隱藏款 (3)</button>
    </div>
    <div class="collection-grid" id="collectionGrid"></div>
  </div>

  <!-- 3D 開箱互動彈窗 -->
  <div class="modal-overlay" id="modal">
    <div class="modal-card">
      <div class="angry-overlay" id="angryOverlay">
        <div class="angry-face">😡💢</div>
        <div class="angry-title">被警衛抓包偷搖了！</div>
        <div class="angry-sub">強制扣款 $300 買下這盒，馬上開箱！</div>
      </div>

      <button class="close-modal" id="closeModalBtn" onclick="closeModal()">&times;</button>
      <div class="modal-guard-tag" id="modalGuardTag">🟢 警衛背對中 · 可偷搖</div>
      <h2 id="modalTitle" style="margin: 0 0 4px 0; color: #354f52;">石頭盒 #1</h2>

      <div id="preOpenView">
        <div class="scene-3d" id="scene3d">
          <div class="drag-hint-pill">警衛背對時拖動甩動 · 面對時搖晃會被抓包強制買下！</div>
          <div class="box-shadow-floor"></div>
          <div class="cube-wrapper" id="cubeWrapper">
            <div class="cube-face face-back">STONE BOX</div>
            <div class="cube-face face-left"></div>
            <div class="cube-face face-right"></div>
            <div class="cube-face face-bottom"></div>
            <div class="face-inner"></div>
            <div class="reveal-item-3d" id="revealItem3d">🪨</div>
            <div class="face-top-lid" id="boxLid">✦</div>
            <div class="cube-face face-front">
              <div class="tear-strip-3d" id="tearStrip3d">✂️ 拖拉撕開</div>
              <div style="font-size: 3.1rem; margin-top: 28px; filter: drop-shadow(0 3px 4px rgba(0,0,0,0.18));">🪨</div>
            </div>
          </div>
        </div>

        <div class="tear-track-wrap">
          <div class="tear-track-label">
            <span>按住向右拖拉撕開封條 ($300)</span>
            <span id="tearPercent">0%</span>
          </div>
          <div class="tear-track" id="tearTrack">
            <div class="tear-fill" id="tearFill"></div>
            <div class="tear-thumb" id="tearThumb">✂️ 拖拉 →</div>
          </div>
        </div>

        <div class="modal-actions">
          <button class="btn btn-secondary" onclick="resetCubeAngle()">🧭 恢復正面</button>
        </div>
      </div>

      <div class="result-display" id="resultView">
        <span class="rarity-pill" id="resRarity">一般</span>
        <div class="big-emoji" id="resEmoji">🪨</div>
        <h2 id="resName" style="margin: 4px 0;">浮石團子</h2>
        <div style="font-size: 1.15rem; font-weight: bold; color: var(--money-color); margin-bottom: 6px;">
          已自動賣出：+$<span id="resPrice">100</span>
        </div>
        <p id="resDesc" style="color: #666; font-size: 0.88rem; margin: 0 0 18px 0;"></p>
        <div class="modal-actions">
          <button class="btn btn-secondary" onclick="closeModal()">✅ 繼續挑下一盒</button>
        </div>
      </div>
    </div>
  </div>

  <!-- 換中盒前：展示未抽盲盒內容物與價值彈窗 -->
  <div class="modal-overlay" id="previewModal">
    <div class="modal-card">
      <button class="close-modal" onclick="closePreviewModal()">&times;</button>
      <h2 style="margin: 0 0 6px 0; color: #354f52;">📦 本中盒未抽內容物一覽</h2>
      <div style="font-size: 0.85rem; color: #666;">確認目前剩餘盲盒內容與價值後，再生成全新一中盒</div>
      <div class="preview-list" id="previewList"></div>
      <div class="preview-total" id="previewTotal">未抽剩餘總價值：$0</div>
      <div class="modal-actions">
        <button class="btn" onclick="closePreviewModal()">取消</button>
        <button class="btn btn-secondary" onclick="confirmGenerateNewCase()">✨ 確認並生成新中盒</button>
      </div>
    </div>
  </div>

  <div class="toast" id="toast"></div>

<script>
  const BOX_COST = 300;
  const INITIAL_MONEY = 3000;

  const MODELS = [
    { id: 0,  name: "浮石團子",   emoji: "🫧", rarity: "一般",   rClass: "r-common", price: 100,  rare: false, massFactor: 1.35, sound: { freq: 360,  ratio: 1.25, type: "triangle", hits: 2, gap: 68,  decay: 0.07, filter: 2200, noise: 0.12 }, desc: "充滿氣孔的火山浮石，輕巧得像一團棉花。" },
    { id: 1,  name: "砂岩小餅",   emoji: "🥠", rarity: "一般",   rClass: "r-common", price: 110,  rare: false, massFactor: 1.25, sound: { freq: 395,  ratio: 1.42, type: "sawtooth", hits: 3, gap: 55,  decay: 0.06, filter: 2900, noise: 0.16 }, desc: "表面帶著細緻顆粒感的溫暖砂岩。" },
    { id: 2,  name: "石灰岩塊",   emoji: "🤍", rarity: "一般",   rClass: "r-common", price: 120,  rare: false, massFactor: 1.20, sound: { freq: 435,  ratio: 1.18, type: "sine",     hits: 2, gap: 82,  decay: 0.09, filter: 1850, noise: 0.09 }, desc: "淡白素雅的沉積岩，常見卻耐看。" },
    { id: 3,  name: "泥岩丸子",   emoji: "🟤", rarity: "一般",   rClass: "r-common", price: 130,  rare: false, massFactor: 1.15, sound: { freq: 315,  ratio: 1.33, type: "triangle", hits: 1, gap: 90,  decay: 0.11, filter: 1450, noise: 0.14 }, desc: "觸感粉粉的小泥岩，圓滾滾的很好捏。" },
    { id: 4,  name: "頁岩薄片",   emoji: "📄", rarity: "一般",   rClass: "r-common", price: 140,  rare: false, massFactor: 1.30, sound: { freq: 520,  ratio: 1.67, type: "square",   hits: 3, gap: 48,  decay: 0.05, filter: 3400, noise: 0.11 }, desc: "有著層狀紋理的薄石片，搖起來輕盈。" },
    { id: 5,  name: "礁石珊瑚",   emoji: "🪸", rarity: "一般",   rClass: "r-common", price: 150,  rare: false, massFactor: 1.28, sound: { freq: 475,  ratio: 1.54, type: "triangle", hits: 4, gap: 60,  decay: 0.07, filter: 2650, noise: 0.18 }, desc: "帶著海風氣息的多孔珊瑚礁石。" },
    { id: 6,  name: "白雲石粒",   emoji: "☁️", rarity: "一般",   rClass: "r-common", price: 160,  rare: false, massFactor: 1.22, sound: { freq: 590,  ratio: 1.36, type: "sine",     hits: 2, gap: 74,  decay: 0.08, filter: 2450, noise: 0.07 }, desc: "像小雲朵一樣輕軟白淨的礦石。" },

    { id: 7,  name: "河卵石圓圓", emoji: "🪨", rarity: "稀有",   rClass: "r-rare",   price: 170,  rare: false, massFactor: 1.00, sound: { freq: 260,  ratio: 1.48, type: "sine",     hits: 1, gap: 110, decay: 0.13, filter: 920,  noise: 0.04 }, desc: "被溪水打磨得滑溜溜的卵石，手感極佳。" },
    { id: 8,  name: "海玻璃豆",   emoji: "🩵", rarity: "稀有",   rClass: "r-rare",   price: 180,  rare: false, massFactor: 1.05, sound: { freq: 760,  ratio: 1.82, type: "sine",     hits: 2, gap: 85,  decay: 0.14, filter: 3200, noise: 0.03 }, desc: "帶著淡淡海藍光澤的磨砂玻璃石。" },
    { id: 9,  name: "青玉鵝卵",   emoji: "🟢", rarity: "稀有",   rClass: "r-rare",   price: 190,  rare: false, massFactor: 0.98, sound: { freq: 330,  ratio: 1.62, type: "triangle", hits: 2, gap: 96,  decay: 0.12, filter: 1380, noise: 0.05 }, desc: "透著柔和綠意的溪谷青玉石。" },
    { id: 10, name: "粉晶水滴",   emoji: "🩷", rarity: "稀有",   rClass: "r-rare",   price: 200,  rare: false, massFactor: 1.02, sound: { freq: 640,  ratio: 1.50, type: "sine",     hits: 3, gap: 72,  decay: 0.11, filter: 2700, noise: 0.04 }, desc: "圓潤討喜的淺粉色石英石。" },
    { id: 11, name: "琥珀蜜豆",   emoji: "🟠", rarity: "稀有",   rClass: "r-rare",   price: 210,  rare: false, massFactor: 1.08, sound: { freq: 540,  ratio: 1.38, type: "triangle", hits: 2, gap: 105, decay: 0.15, filter: 1950, noise: 0.06 }, desc: "透出蜂蜜光澤的小顆天然琥珀。" },
    { id: 12, name: "虎眼貓石",   emoji: "🟡", rarity: "稀有",   rClass: "r-rare",   price: 220,  rare: false, massFactor: 0.96, sound: { freq: 410,  ratio: 1.75, type: "sawtooth", hits: 2, gap: 88,  decay: 0.10, filter: 1750, noise: 0.05 }, desc: "在光線下會閃動金黃貓眼紋的石頭。" },
    { id: 13, name: "月長霧石",   emoji: "🌙", rarity: "稀有",   rClass: "r-rare",   price: 230,  rare: false, massFactor: 1.04, sound: { freq: 830,  ratio: 1.44, type: "sine",     hits: 1, gap: 125, decay: 0.19, filter: 3500, noise: 0.02 }, desc: "表面泛著朦朧月光的溫潤圓石。" },
    { id: 14, name: "青金藍丸",   emoji: "🔵", rarity: "稀有",   rClass: "r-rare",   price: 240,  rare: false, massFactor: 0.95, sound: { freq: 375,  ratio: 1.90, type: "triangle", hits: 3, gap: 78,  decay: 0.11, filter: 1620, noise: 0.05 }, desc: "深藍底色點綴細碎金砂的優雅寶石。" },

    { id: 15, name: "黑曜石塊",   emoji: "🖤", rarity: "史詩",   rClass: "r-epic",   price: 250,  rare: false, massFactor: 0.55, sound: { freq: 112,  ratio: 1.45, type: "sine",     hits: 1, gap: 140, decay: 0.18, filter: 360,  noise: 0.03 }, desc: "高密度火山玻璃，沉甸甸的很有份量感。" },
    { id: 16, name: "花崗岩磚",   emoji: "🧱", rarity: "史詩",   rClass: "r-epic",   price: 270,  rare: false, massFactor: 0.50, sound: { freq: 138,  ratio: 1.58, type: "triangle", hits: 2, gap: 150, decay: 0.16, filter: 480,  noise: 0.05 }, desc: "斑點紋理紮實的花崗岩，敲起來非常穩重。" },
    { id: 17, name: "玄武岩柱",   emoji: "⬛", rarity: "史詩",   rClass: "r-epic",   price: 290,  rare: false, massFactor: 0.52, sound: { freq: 162,  ratio: 1.32, type: "sine",     hits: 1, gap: 130, decay: 0.21, filter: 540,  noise: 0.02 }, desc: "深沉堅硬的六角柱狀玄武岩。" },
    { id: 18, name: "赤鐵重塊",   emoji: "🔩", rarity: "史詩",   rClass: "r-epic",   price: 310,  rare: false, massFactor: 0.45, sound: { freq: 195,  ratio: 2.15, type: "square",   hits: 2, gap: 115, decay: 0.14, filter: 980,  noise: 0.02 }, desc: "含鐵量高、拿在手上格外墜手的鐵礦石。" },
    { id: 19, name: "大理石方",   emoji: "🏛️", rarity: "史詩",   rClass: "r-epic",   price: 330,  rare: false, massFactor: 0.58, sound: { freq: 225,  ratio: 1.66, type: "sine",     hits: 2, gap: 120, decay: 0.17, filter: 840,  noise: 0.03 }, desc: "帶有典雅灰白雲紋的厚重雕塑石。" },
    { id: 20, name: "孔雀石塊",   emoji: "🦚", rarity: "史詩",   rClass: "r-epic",   price: 350,  rare: false, massFactor: 0.54, sound: { freq: 252,  ratio: 1.88, type: "triangle", hits: 3, gap: 98,  decay: 0.15, filter: 1150, noise: 0.04 }, desc: "層層綠紋交織的密實孔雀石。" },
    { id: 21, name: "黃鐵礦方",   emoji: "🪙", rarity: "史詩",   rClass: "r-epic",   price: 370,  rare: false, massFactor: 0.48, sound: { freq: 285,  ratio: 2.42, type: "sawtooth", hits: 2, gap: 92,  decay: 0.16, filter: 1680, noise: 0.02 }, desc: "像天然金屬積木一樣閃亮的愚人金礦。" },

    { id: 22, name: "紫晶簇寶",   emoji: "🔮", rarity: "傳說",   rClass: "r-legend", price: 500,  rare: false, massFactor: 1.15, sound: { freq: 1180, ratio: 1.61, type: "sine",     hits: 3, gap: 72,  decay: 0.22, filter: 4200, noise: 0.02 }, desc: "晶面分明的紫水晶簇，晃動時清脆共鳴。" },
    { id: 23, name: "祖母綠柱",   emoji: "💚", rarity: "傳說",   rClass: "r-legend", price: 550,  rare: false, massFactor: 1.12, sound: { freq: 1320, ratio: 1.50, type: "triangle", hits: 3, gap: 84,  decay: 0.25, filter: 4600, noise: 0.02 }, desc: "翠綠清澈的高貴六方晶柱。" },
    { id: 24, name: "紅寶石心",   emoji: "❤️", rarity: "傳說",   rClass: "r-legend", price: 600,  rare: false, massFactor: 1.10, sound: { freq: 1490, ratio: 1.75, type: "sine",     hits: 4, gap: 64,  decay: 0.20, filter: 5000, noise: 0.03 }, desc: "如火焰般濃郁飽滿的紅寶石原晶。" },
    { id: 25, name: "藍寶石星",   emoji: "💙", rarity: "傳說",   rClass: "r-legend", price: 650,  rare: false, massFactor: 1.14, sound: { freq: 1680, ratio: 1.33, type: "sine",     hits: 2, gap: 96,  decay: 0.30, filter: 5400, noise: 0.01 }, desc: "折射出夜空星輝的皇家藍晶體。" },
    { id: 26, name: "金髮晶球",   emoji: "✨", rarity: "傳說",   rClass: "r-legend", price: 700,  rare: false, massFactor: 1.18, sound: { freq: 1860, ratio: 2.00, type: "triangle", hits: 4, gap: 58,  decay: 0.19, filter: 5800, noise: 0.04 }, desc: "晶體內包覆著細密金絲的稀有水晶球。" },

    { id: 27, name: "極光蛋白石", emoji: "💎", rarity: "隱藏款", rClass: "r-hidden", price: 1500, rare: true,  massFactor: 1.25, sound: { freq: 920,  ratio: 1.50, type: "triangle", hits: 4, gap: 76,  decay: 0.32, filter: 4500, noise: 0.06, chord: [1.25, 1.5] }, desc: "6 中盒才有機會遇見的彩虹蛋白石，價值 $1500！" },
    { id: 28, name: "銀河隕石核", emoji: "🌌", rarity: "隱藏款", rClass: "r-hidden", price: 2000, rare: true,  massFactor: 1.28, sound: { freq: 680,  ratio: 1.41, type: "sine",     hits: 3, gap: 92,  decay: 0.38, filter: 3800, noise: 0.09, chord: [0.75, 1.66] }, desc: "來自深空、隱約閃爍星塵流光的夢幻隕石，價值 $2000！" },
    { id: 29, name: "七彩聖鑽王", emoji: "👑", rarity: "隱藏款", rClass: "r-hidden", price: 2500, rare: true,  massFactor: 1.30, sound: { freq: 1240, ratio: 1.61, type: "triangle", hits: 5, gap: 62,  decay: 0.35, filter: 6000, noise: 0.05, chord: [1.25, 1.5, 2.0] }, desc: "擁有完美折射與彩虹火彩的傳奇隱藏石皇，價值 $2500！" }
  ];

  const REGULAR_IDS = MODELS.filter(m => !m.rare).map(m => m.id);
  const HIDDEN_IDS = MODELS.filter(m => m.rare).map(m => m.id);

  let money = INITIAL_MONEY;
  let totalSoldValue = 0;
  let currentCase = [];
  let pullCounts = {};
  let everUnlocked = new Set();
  let currentFilter = '全部';
  let caseNumber = 1;
  let selectedIndex = null;
  let isTearing = false;
  let hasPaidForCurrentBox = false;
  let waitingDecision = false;

  // 警衛狀態：'back' | 'warning' | 'facing'
  let guardState = 'back';
  let guardTimer = 0;
  let guardDuration = 22000;
  let caughtTriggered = false;

  // 3D 拖動與甩動狀態
  let isDraggingCube = false;
  let lastPointerX = 0;
  let lastPointerY = 0;
  let lastMoveTime = 0;
  let rotX = -16;
  let rotY = -24;
  let rattleOffsetX = 0;
  let rattleOffsetY = 0;
  let lastSoundTime = 0;
  let lastDirX = 0;
  let lastDirY = 0;

  // 拖拉撕開狀態
  let isDraggingTear = false;
  let tearStartX = 0;
  let tearProgress = 0;
  let lastTearSoundTime = 0;

  const audioCtx = new (window.AudioContext || window.webkitAudioContext)();

  function playTone(freq, type, duration, vol = 0.1) {
    if (audioCtx.state === 'suspended') audioCtx.resume();
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.type = type;
    osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
    gain.gain.setValueAtTime(vol, audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
    osc.connect(gain);
    gain.connect(audioCtx.destination);
    osc.start();
    osc.stop(audioCtx.currentTime + duration);
  }

  function playNoiseBurst(duration, filterFreq, vol) {
    if (audioCtx.state === 'suspended') audioCtx.resume();
    const bufferSize = Math.max(1, Math.floor(audioCtx.sampleRate * duration));
    const buffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
    const data = buffer.getChannelData(0);
    for (let i = 0; i < bufferSize; i++) {
      data[i] = (Math.random() * 2 - 1) * Math.pow(1 - i / bufferSize, 1.4);
    }
    const noise = audioCtx.createBufferSource();
    noise.buffer = buffer;

    const filter = audioCtx.createBiquadFilter();
    filter.type = 'bandpass';
    filter.frequency.value = filterFreq;
    filter.Q.value = 1.4;

    const gain = audioCtx.createGain();
    gain.gain.value = vol;

    noise.connect(filter);
    filter.connect(gain);
    gain.connect(audioCtx.destination);
    noise.start();
  }

  function playAlarmSound() {
    playTone(740, 'sawtooth', 0.22, 0.16);
    setTimeout(() => playTone(520, 'sawtooth', 0.26, 0.16), 170);
    setTimeout(() => playTone(820, 'sawtooth', 0.24, 0.16), 360);
  }

  function playModelUniqueSound(model, intensity = 1) {
    const s = model.sound;
    const clampedVol = Math.min(0.22, 0.095 * intensity);
    for (let i = 0; i < s.hits; i++) {
      const delay = i * s.gap;
      const stepScale = 1 + i * 0.045;
      setTimeout(() => {
        const f1 = s.freq * stepScale;
        const f2 = f1 * s.ratio;
        playTone(f1, s.type, s.decay, clampedVol);
        playTone(f2, 'sine', s.decay * 0.85, clampedVol * 0.55);
        if (s.chord) {
          s.chord.forEach((mult, idx) => {
            playTone(f1 * mult, 'triangle', s.decay * 1.15, clampedVol * (0.45 / (idx + 1)));
          });
        }
        if (s.noise > 0) {
          playNoiseBurst(s.decay * 0.65, s.filter, s.noise * Math.min(1.4, intensity));
        }
      }, delay);
    }
  }

  function playTearSound(vol = 0.14) {
    playNoiseBurst(0.14, 2100, vol);
  }

  function showToast(msg, isError = false) {
    const toast = document.getElementById('toast');
    toast.textContent = msg;
    toast.className = 'toast show' + (isError ? ' error' : '');
    clearTimeout(toast._timer);
    toast._timer = setTimeout(() => toast.classList.remove('show'), 2500);
  }

  // 警衛循環：背對延長5倍 (19~31s)，面對延長2倍 (4.4~7.0s)
  function setGuardState(nextState) {
    guardState = nextState;
    guardTimer = 0;

    const banner = document.getElementById('guardBanner');
    const avatar = document.getElementById('guardAvatar');
    const title = document.getElementById('guardTitle');
    const modalTag = document.getElementById('modalGuardTag');

    banner.classList.remove('warning', 'facing');
    modalTag.classList.remove('warning', 'facing');

    if (nextState === 'back') {
      guardDuration = (3800 + Math.random() * 2400) * 5;
      avatar.textContent = '🧥';
      title.textContent = '警衛背對中 — 可以安心偷搖盒子！';
      modalTag.textContent = '🟢 警衛背對中 · 可偷搖';
    } else if (nextState === 'warning') {
      guardDuration = 1400;
      banner.classList.add('warning');
      modalTag.classList.add('warning');
      avatar.textContent = '👀';
      title.textContent = '警衛準備轉頭了！快停手！';
      modalTag.textContent = '🟡 警衛轉頭中 · 準備停手';
    } else {
      guardDuration = (2200 + Math.random() * 1300) * 2;
      banner.classList.add('facing');
      modalTag.classList.add('facing');
      avatar.textContent = '🚨';
      title.textContent = '警衛面對你！搖晃會先怒氣抓包再強制買下！';
      modalTag.textContent = '🔴 警衛面對你 · 禁止搖晃';
    }
  }

  function startGuardLoop() {
    setGuardState('back');
    let lastTick = performance.now();
    setInterval(() => {
      const now = performance.now();
      const dt = now - lastTick;
      lastTick = now;

      guardTimer += dt;
      const ratio = Math.min(1, guardTimer / guardDuration);
      document.getElementById('guardMeterFill').style.width = `${Math.round(ratio * 100)}%`;

      if (guardTimer >= guardDuration) {
        if (guardState === 'back') setGuardState('warning');
        else if (guardState === 'warning') setGuardState('facing');
        else setGuardState('back');
      }
    }, 100);
  }

  function forceBuyWhenCaught() {
    if (caughtTriggered || isTearing || waitingDecision || selectedIndex === null) return;
    caughtTriggered = true;
    isDraggingCube = false;

    playAlarmSound();

    if (money < BOX_COST && !hasPaidForCurrentBox) {
      showToast('被警衛抓包！但你資金不足 $300，無法強制買下！', true);
      waitingDecision = false;
      closeModal();
      checkBankrupt();
      return;
    }

    if (!hasPaidForCurrentBox) {
      money -= BOX_COST;
      hasPaidForCurrentBox = true;
      updateMoneyUI();
    }

    // 先展示生氣表情，再強制開盲盒
    const angryOverlay = document.getElementById('angryOverlay');
    document.getElementById('closeModalBtn').style.display = 'none';
    angryOverlay.classList.add('active');

    setTimeout(() => {
      angryOverlay.classList.remove('active');
      completeTearOpen();
    }, 1150);
  }

  function applyCubeTransform() {
    const cube = document.getElementById('cubeWrapper');
    cube.style.transform = `translate3d(${rattleOffsetX}px, ${rattleOffsetY}px, 0) rotateX(${rotX}deg) rotateY(${rotY}deg)`;
  }

  function resetCubeAngle() {
    if (isTearing) return;
    const cube = document.getElementById('cubeWrapper');
    cube.classList.add('opening-transition');
    rotX = -16;
    rotY = -24;
    rattleOffsetX = 0;
    rattleOffsetY = 0;
    applyCubeTransform();
    setTimeout(() => cube.classList.remove('opening-transition'), 650);
  }

  function initDrag3D() {
    const scene = document.getElementById('scene3d');

    scene.addEventListener('pointerdown', (e) => {
      if (isTearing || waitingDecision || caughtTriggered) return;
      if (e.target.closest('.tear-strip-3d')) return;
      isDraggingCube = true;
      scene.setPointerCapture(e.pointerId);
      lastPointerX = e.clientX;
      lastPointerY = e.clientY;
      lastMoveTime = performance.now();
      document.getElementById('cubeWrapper').classList.remove('opening-transition');
    });

    scene.addEventListener('pointermove', (e) => {
      if (!isDraggingCube || isTearing || waitingDecision || caughtTriggered || selectedIndex === null) return;
      const now = performance.now();
      const dt = Math.max(1, now - lastMoveTime);
      const dx = e.clientX - lastPointerX;
      const dy = e.clientY - lastPointerY;

      const model = MODELS[currentCase[selectedIndex].modelId];
      const turnScale = 0.52 * (0.75 + model.massFactor * 0.25);
      rotY += dx * turnScale;
      rotX = Math.max(-75, Math.min(75, rotX - dy * turnScale));

      const speed = Math.hypot(dx, dy) / dt;
      const dirX = Math.sign(dx);
      const dirY = Math.sign(dy);
      const reversed = (dirX !== 0 && dirX !== lastDirX) || (dirY !== 0 && dirY !== lastDirY);

      if (speed > 0.65 && (reversed || now - lastSoundTime > 160)) {
        if (guardState === 'facing') {
          forceBuyWhenCaught();
          return;
        }

        const intensity = Math.min(2.0, speed * 0.9);
        playModelUniqueSound(model, intensity);
        lastSoundTime = now;

        rattleOffsetX = Math.max(-18, Math.min(18, dx * 0.65 * model.massFactor));
        rattleOffsetY = Math.max(-18, Math.min(18, dy * 0.65 * model.massFactor));
        applyCubeTransform();

        setTimeout(() => {
          rattleOffsetX = 0;
          rattleOffsetY = 0;
          if (!isTearing) applyCubeTransform();
        }, 120);
      } else {
        applyCubeTransform();
      }

      if (dirX !== 0) lastDirX = dirX;
      if (dirY !== 0) lastDirY = dirY;
      lastPointerX = e.clientX;
      lastPointerY = e.clientY;
      lastMoveTime = now;
    });

    const stopDrag = (e) => {
      if (!isDraggingCube) return;
      isDraggingCube = false;
      rattleOffsetX = 0;
      rattleOffsetY = 0;
      if (!isTearing) applyCubeTransform();
      try { scene.releasePointerCapture(e.pointerId); } catch (_) {}
    };

    scene.addEventListener('pointerup', stopDrag);
    scene.addEventListener('pointercancel', stopDrag);
  }

  function updateTearVisual(progress) {
    tearProgress = Math.max(0, Math.min(1, progress));
    const pct = Math.round(tearProgress * 100);
    document.getElementById('tearPercent').textContent = `${pct}%`;
    document.getElementById('tearFill').style.width = `${pct}%`;

    const track = document.getElementById('tearTrack');
    const thumb = document.getElementById('tearThumb');
    const maxShift = Math.max(0, track.clientWidth - thumb.clientWidth - 6);
    thumb.style.transform = `translateX(${tearProgress * maxShift}px)`;

    const strip3d = document.getElementById('tearStrip3d');
    if (!strip3d.classList.contains('ripped-away')) {
      strip3d.style.transform = `translate3d(${tearProgress * 95}px, ${-tearProgress * 16}px, ${tearProgress * 28}px) rotateZ(${tearProgress * 16}deg)`;
      strip3d.style.opacity = String(1 - tearProgress * 0.65);
    }
  }

  function initTearDrag() {
    const track = document.getElementById('tearTrack');
    const strip3d = document.getElementById('tearStrip3d');

    const beginTear = (e) => {
      if (isTearing || waitingDecision || caughtTriggered || selectedIndex === null) return;
      if (money < BOX_COST && !hasPaidForCurrentBox) {
        showToast('資金不足 $300！', true);
        return;
      }
      isDraggingTear = true;
      tearStartX = e.clientX - tearProgress * (track.clientWidth - 88);
      track.setPointerCapture(e.pointerId);
    };

    track.addEventListener('pointerdown', beginTear);
    strip3d.addEventListener('pointerdown', (e) => {
      e.stopPropagation();
      beginTear(e);
    });

    track.addEventListener('pointermove', (e) => {
      if (!isDraggingTear || isTearing) return;
      const maxRange = Math.max(1, track.clientWidth - 88);
      const nextProgress = (e.clientX - tearStartX) / maxRange;
      updateTearVisual(nextProgress);

      const now = performance.now();
      if (now - lastTearSoundTime > 90) {
        playTearSound(0.08);
        lastTearSoundTime = now;
      }

      if (tearProgress >= 0.96) {
        isDraggingTear = false;
        completeTearOpen();
      }
    });

    const endTear = (e) => {
      if (!isDraggingTear) return;
      isDraggingTear = false;
      try { track.releasePointerCapture(e.pointerId); } catch (_) {}
      if (!isTearing && tearProgress < 0.96) {
        updateTearVisual(0);
      }
    };

    track.addEventListener('pointerup', endTear);
    track.addEventListener('pointercancel', endTear);
  }

  function completeTearOpen() {
    if (isTearing || selectedIndex === null) return;
    if (!hasPaidForCurrentBox) {
      if (money < BOX_COST) {
        showToast('資金不足 $300！', true);
        updateTearVisual(0);
        return;
      }
      money -= BOX_COST;
      hasPaidForCurrentBox = true;
      updateMoneyUI();
    }

    isTearing = true;
    isDraggingCube = false;
    updateTearVisual(1);

    const cube = document.getElementById('cubeWrapper');
    const strip3d = document.getElementById('tearStrip3d');
    const lid = document.getElementById('boxLid');
    const reveal3d = document.getElementById('revealItem3d');

    cube.classList.add('opening-transition');
    rotX = -24;
    rotY = 14;
    rattleOffsetX = 0;
    rattleOffsetY = 20;
    applyCubeTransform();

    playTearSound(0.18);
    strip3d.classList.add('ripped-away');

    setTimeout(() => {
      lid.classList.add('open');
      playTone(523.25, 'sine', 0.2, 0.14);
      setTimeout(() => playTone(659.25, 'sine', 0.25, 0.14), 100);
    }, 340);

    setTimeout(() => {
      reveal3d.classList.add('popped');
    }, 600);

    setTimeout(() => {
      revealResult();
    }, 1460);
  }

  function initPullCounts() {
    pullCounts = {};
    MODELS.forEach(m => pullCounts[m.id] = 0);
  }

  function shuffleArray(arr) {
    const copy = arr.slice();
    for (let i = copy.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [copy[i], copy[j]] = [copy[j], copy[i]];
    }
    return copy;
  }

  function generateCase() {
    const selectedIds = shuffleArray(REGULAR_IDS).slice(0, 6);
    if (Math.random() < (1 / 6)) {
      const replaceIdx = Math.floor(Math.random() * 6);
      const hiddenPick = HIDDEN_IDS[Math.floor(Math.random() * HIDDEN_IDS.length)];
      selectedIds[replaceIdx] = hiddenPick;
    }
    currentCase = selectedIds.map(modelId => ({ modelId, opened: false }));
  }

  // 先展示未抽盲盒內容物與價值，再生成新的中盒
  function openCasePreviewModal() {
    const listEl = document.getElementById('previewList');
    listEl.innerHTML = '';
    let remainingValue = 0;
    let remainingCount = 0;

    currentCase.forEach((box, idx) => {
      const model = MODELS[box.modelId];
      if (!box.opened) {
        remainingValue += model.price;
        remainingCount++;
      }
      const row = document.createElement('div');
      row.className = 'preview-row' + (box.opened ? ' opened-row' : '');
      row.innerHTML = `
        <span>#${idx + 1} ${model.emoji} <strong>${model.name}</strong></span>
        <span>${box.opened ? '已抽' : '$' + model.price}</span>
      `;
      listEl.appendChild(row);
    });

    document.getElementById('previewTotal').textContent =
      `未抽剩餘 ${remainingCount} 盒 · 總價值 $${remainingValue}`;
    document.getElementById('previewModal').classList.add('active');
  }

  function closePreviewModal() {
    document.getElementById('previewModal').classList.remove('active');
  }

  function confirmGenerateNewCase() {
    closePreviewModal();
    caseNumber++;
    document.getElementById('caseCount').textContent = caseNumber;
    generateCase();
    renderCase();
    showToast(`已生成全新第 #${caseNumber} 中盒！`);
  }

  function updateMoneyUI() {
    document.getElementById('moneyDisplay').textContent = money;
    checkBankrupt();
  }

  function checkBankrupt() {
    const restartBtn = document.getElementById('restartBtn');
    restartBtn.style.display = money < BOX_COST ? 'inline-block' : 'none';
  }

  function resetGame() {
    money = INITIAL_MONEY;
    totalSoldValue = 0;
    caseNumber = 1;
    everUnlocked = new Set();
    initPullCounts();
    generateCase();
    document.getElementById('caseCount').textContent = caseNumber;
    updateMoneyUI();
    renderCase();
    renderCollection();
    showToast('已重新開始遊戲！獲得初始資金 $3000');
  }

  function renderCase() {
    const container = document.getElementById('displayCase');
    container.innerHTML = '';

    currentCase.forEach((box, index) => {
      const model = MODELS[box.modelId];
      const scene = document.createElement('div');
      scene.className = 'mini-scene' + (box.opened ? ' opened' : '');

      if (box.opened) {
        scene.innerHTML = `
          <div class="mini-opened-card ${model.rare ? 'rare' : ''}">
            <div style="font-size:2.5rem;">${model.emoji}</div>
            <span class="rarity-pill ${model.rClass}">${model.rarity}</span>
            <div class="mini-tag">已售 +$${model.price}</div>
          </div>
        `;
      } else {
        scene.innerHTML = `
          <div class="mini-cube">
            <div class="mini-face mini-back"></div>
            <div class="mini-face mini-left"></div>
            <div class="mini-face mini-right"></div>
            <div class="mini-face mini-top"></div>
            <div class="mini-face mini-bottom"></div>
            <div class="mini-face mini-front">
              <div class="mini-price">$${BOX_COST}</div>
              <div class="mini-q">?</div>
              <div class="mini-tag">3D 盒 #${index + 1}</div>
            </div>
          </div>
        `;
        scene.onclick = () => openModal(index);
      }

      container.appendChild(scene);
    });
  }

  function initFilterButtons() {
    document.querySelectorAll('.filter-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        currentFilter = btn.dataset.filter;
        renderCollection();
      });
    });
  }

  function renderCollection() {
    const grid = document.getElementById('collectionGrid');
    grid.innerHTML = '';
    document.getElementById('unlockedCount').textContent = everUnlocked.size;
    document.getElementById('totalSoldValue').textContent = totalSoldValue;

    const list = currentFilter === '全部'
      ? MODELS
      : MODELS.filter(m => m.rarity === currentFilter);

    list.forEach(model => {
      const qty = pullCounts[model.id] || 0;
      const unlocked = everUnlocked.has(model.id);
      const item = document.createElement('div');
      item.className = 'col-item ' + (unlocked ? 'owned' : 'locked') + (model.rare ? ' rare-slot' : '');

      item.innerHTML = `
        <span class="rarity-pill ${model.rClass}">${model.rarity}</span>
        <div class="emoji">${unlocked ? model.emoji : '❓'}</div>
        <div style="font-weight:bold;">${unlocked ? model.name : '未解鎖'}</div>
        <div class="val-text">$${model.price}</div>
        <div class="qty-badge">抽到: ${qty}</div>
      `;
      grid.appendChild(item);
    });
    checkBankrupt();
  }

  function openModal(index) {
    selectedIndex = index;
    isTearing = false;
    hasPaidForCurrentBox = false;
    waitingDecision = false;
    caughtTriggered = false;
    isDraggingCube = false;
    isDraggingTear = false;

    const model = MODELS[currentCase[index].modelId];

    document.getElementById('angryOverlay').classList.remove('active');
    document.getElementById('closeModalBtn').style.display = 'block';
    document.getElementById('modalTitle').textContent = `石頭盒 #${index + 1}`;
    document.getElementById('preOpenView').style.display = 'block';
    document.getElementById('resultView').style.display = 'none';

    rotX = -16;
    rotY = -24;
    rattleOffsetX = 0;
    rattleOffsetY = 0;
    const cube = document.getElementById('cubeWrapper');
    cube.classList.remove('opening-transition');
    applyCubeTransform();

    const strip3d = document.getElementById('tearStrip3d');
    strip3d.classList.remove('ripped-away');
    strip3d.style.transform = '';
    strip3d.style.opacity = '1';

    updateTearVisual(0);
    document.getElementById('boxLid').classList.remove('open');

    const reveal3d = document.getElementById('revealItem3d');
    reveal3d.textContent = model.emoji;
    reveal3d.classList.remove('popped', 'rare-glow');
    if (model.rare) reveal3d.classList.add('rare-glow');

    document.getElementById('modal').classList.add('active');
  }

  function closeModal() {
    if (waitingDecision) return;
    document.getElementById('modal').classList.remove('active');
    selectedIndex = null;
  }

  function revealResult() {
    const box = currentCase[selectedIndex];
    box.opened = true;
    const model = MODELS[box.modelId];
    everUnlocked.add(model.id);
    pullCounts[model.id] = (pullCounts[model.id] || 0) + 1;

    // 抽到自動賣出並入帳
    money += model.price;
    totalSoldValue += model.price;
    updateMoneyUI();

    waitingDecision = false;
    document.getElementById('angryOverlay').classList.remove('active');
    document.getElementById('closeModalBtn').style.display = 'block';
    document.getElementById('preOpenView').style.display = 'none';
    const resultView = document.getElementById('resultView');
    resultView.style.display = 'flex';

    const rBadge = document.getElementById('resRarity');
    rBadge.textContent = model.rarity;
    rBadge.className = 'rarity-pill ' + model.rClass;

    document.getElementById('resEmoji').textContent = model.emoji;
    document.getElementById('resName').textContent = model.name;
    document.getElementById('resPrice').textContent = model.price;
    document.getElementById('resDesc').textContent = model.desc;

    if (model.rare) {
      playModelUniqueSound(model, 1.5);
    } else {
      playTone(880, 'sine', 0.12, 0.1);
      setTimeout(() => playTone(1174.66, 'sine', 0.15, 0.1), 80);
    }

    showToast(`抽到【${model.name}】，已自動賣出 +$${model.price}！`);
    renderCase();
    renderCollection();
  }

  initDrag3D();
  initTearDrag();
  initFilterButtons();
  initPullCounts();
  generateCase();
  updateMoneyUI();
  renderCase();
  renderCollection();
  startGuardLoop();
</script>
</body>
</html>
