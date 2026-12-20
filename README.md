<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>可愛石頭開盲盒 - 3D 立體開盒版</title>
<style>
  :root {
    --bg-color: #f4f3ef;
    --tray-color: #dcd6ca;
    --box-front: #9ba8a5;
    --box-side: #84928f;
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
    padding: 20px;
  }

  h1 {
    margin: 0 0 10px 0;
    color: #354f52;
    font-size: 2rem;
    text-shadow: 1px 1px 0px #fff;
  }

  .stats-bar {
    display: flex;
    gap: 12px;
    background: #fff;
    padding: 12px 22px;
    border-radius: 50px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.06);
    margin-bottom: 20px;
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

  .btn:hover:not(:disabled) {
    filter: brightness(1.06);
  }

  .btn:active:not(:disabled) {
    transform: translateY(3px);
    box-shadow: 0 1px 0 #3f4b52;
  }

  .btn:disabled {
    background: #ccc;
    box-shadow: 0 4px 0 #aaa;
    cursor: not-allowed;
  }

  .btn-secondary {
    background: #52796f;
    box-shadow: 0 4px 0 #354f52;
  }

  .btn-sell {
    background: #e9c46a;
    color: #3f3218;
    box-shadow: 0 4px 0 #c9a24b;
  }

  .btn-small {
    padding: 4px 8px;
    font-size: 0.72rem;
    border-radius: 12px;
    box-shadow: 0 2px 0 #c9a24b;
    margin-top: 5px;
  }

  /* 中盒容器 */
  .display-case {
    background: var(--tray-color);
    padding: 25px;
    border-radius: 20px;
    box-shadow: 0 15px 30px rgba(0,0,0,0.1), inset 0 -5px 0 rgba(0,0,0,0.05);
    border: 4px solid #fff;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    max-width: 560px;
    width: 100%;
    margin-bottom: 25px;
  }

  /* 單個盲盒 */
  .blind-box {
    aspect-ratio: 1 / 1.25;
    background: linear-gradient(135deg, var(--box-top) 0%, var(--box-front) 100%);
    border-radius: 12px;
    border: 3px solid #fff;
    box-shadow: 0 8px 15px rgba(0,0,0,0.1);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    position: relative;
    transition: transform 0.2s, box-shadow 0.2s;
    overflow: hidden;
  }

  .blind-box:hover:not(.opened) {
    transform: translateY(-6px);
    box-shadow: 0 12px 20px rgba(0,0,0,0.15);
  }

  .blind-box.opened {
    background: #fff;
    border: 3px dashed #cfd4d2;
    box-shadow: inset 0 4px 8px rgba(0,0,0,0.05);
    cursor: default;
  }

  .blind-box .box-label {
    background: rgba(255,255,255,0.88);
    padding: 3px 9px;
    border-radius: 10px;
    font-size: 0.78rem;
    font-weight: bold;
    color: #354f52;
    margin-top: 6px;
  }

  .blind-box .price-tag {
    position: absolute;
    top: 6px;
    right: 6px;
    background: rgba(0,0,0,0.22);
    color: #fff;
    font-size: 0.72rem;
    padding: 2px 6px;
    border-radius: 8px;
    font-weight: bold;
  }

  .blind-box .q-mark {
    font-size: 2.5rem;
    color: #fff;
    text-shadow: 0 2px 4px rgba(0,0,0,0.15);
  }

  .blind-box .revealed-emoji {
    font-size: 3rem;
    animation: popIn 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  }

  .blind-box.rare {
    background: linear-gradient(135deg, #fff3b0, #ffccd5, #bde0fe);
    border-color: gold;
  }

  /* 稀有度標籤顏色 */
  .rarity-pill {
    display: inline-block;
    padding: 2px 8px;
    border-radius: 10px;
    font-size: 0.7rem;
    font-weight: bold;
    color: #fff;
    margin-bottom: 4px;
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
    border-radius: 15px;
    max-width: 680px;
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

  .collection h3 {
    margin: 0;
    font-size: 1.05rem;
  }

  .collection-grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 8px;
  }

  .col-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 10px 4px;
    border-radius: 12px;
    background: #f5f5f5;
    font-size: 0.72rem;
    text-align: center;
    border: 2px solid transparent;
    transition: all 0.2s;
  }

  .col-item.locked {
    opacity: 0.55;
  }

  .col-item.owned {
    background: #f7faf9;
    border-color: #c7d6d2;
  }

  .col-item.rare-slot.owned {
    background: linear-gradient(135deg, #fff9db, #ffdeeb);
    border-color: gold;
  }

  .col-item .emoji {
    font-size: 1.8rem;
    margin: 4px 0;
  }

  .col-item .val-text {
    color: var(--money-color);
    font-weight: bold;
    font-size: 0.72rem;
  }

  .col-item .qty-badge {
    background: var(--text-dark);
    color: #fff;
    padding: 1px 6px;
    border-radius: 10px;
    font-size: 0.68rem;
    margin-top: 2px;
  }

  /* 彈窗 Modal */
  .modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(20, 28, 30, 0.68);
    backdrop-filter: blur(5px);
    display: none;
    align-items: center;
    justify-content: center;
    z-index: 100;
    padding: 20px;
  }

  .modal-overlay.active {
    display: flex;
  }

  .modal-card {
    background: #fff;
    padding: 28px 24px 30px;
    border-radius: 25px;
    max-width: 440px;
    width: 100%;
    text-align: center;
    position: relative;
    box-shadow: 0 25px 60px rgba(0,0,0,0.35);
    overflow: hidden;
  }

  .close-modal {
    position: absolute;
    top: 15px;
    right: 20px;
    font-size: 1.5rem;
    cursor: pointer;
    color: #999;
    background: none;
    border: none;
    z-index: 20;
  }

  /* 3D 舞台與立體紙盒 */
  .scene-3d {
    width: 240px;
    height: 240px;
    margin: 18px auto 12px auto;
    perspective: 900px;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
  }

  .box-shadow-floor {
    position: absolute;
    bottom: 24px;
    width: 150px;
    height: 36px;
    background: radial-gradient(ellipse at center, rgba(0,0,0,0.26) 0%, rgba(0,0,0,0) 70%);
    transform: rotateX(75deg);
    pointer-events: none;
    transition: transform 0.4s, opacity 0.4s;
  }

  .cube-wrapper {
    width: 130px;
    height: 150px;
    position: relative;
    transform-style: preserve-3d;
    transform: rotateX(-16deg) rotateY(-24deg);
    transition: transform 0.6s cubic-bezier(0.22, 1, 0.36, 1);
  }

  .cube-wrapper.opening-angle {
    transform: rotateX(-24deg) rotateY(14deg) translateY(20px);
  }

  .cube-face {
    position: absolute;
    box-sizing: border-box;
    border: 2px solid rgba(255,255,255,0.65);
    backface-visibility: visible;
  }

  /* 前面 */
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

  /* 後面 */
  .face-back {
    width: 130px;
    height: 150px;
    background: #6c7a77;
    transform: rotateY(180deg) translateZ(65px);
    border-radius: 4px;
  }

  /* 左面 */
  .face-left {
    width: 130px;
    height: 150px;
    background: #7c8b88;
    transform: rotateY(-90deg) translateZ(65px);
    border-radius: 4px;
  }

  /* 右面 */
  .face-right {
    width: 130px;
    height: 150px;
    background: #7f8e8b;
    transform: rotateY(90deg) translateZ(65px);
    border-radius: 4px;
  }

  /* 底面 */
  .face-bottom {
    width: 130px;
    height: 130px;
    background: #52605d;
    top: 20px;
    transform: rotateX(-90deg) translateZ(65px);
  }

  /* 內壁（深色陰影） */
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

  /* 頂蓋（以後緣為轉軸掀開） */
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
    box-shadow: inset 0 0 18px rgba(0,0,0,0.06);
  }

  .face-top-lid.open {
    transform: rotateX(205deg) translateZ(65px);
  }

  /* 3D 撕開拉條 */
  .tear-strip-3d {
    position: absolute;
    top: 12px;
    left: -2px;
    width: 134px;
    height: 28px;
    background: rgba(255,255,255,0.92);
    border-top: 2.5px dashed #354f52;
    border-bottom: 2.5px dashed #354f52;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.72rem;
    font-weight: bold;
    color: #354f52;
    cursor: pointer;
    z-index: 6;
    transition: transform 0.55s ease-in, opacity 0.45s;
    box-shadow: 0 2px 6px rgba(0,0,0,0.12);
  }

  .tear-strip-3d.tearing {
    transform: translateX(140px) translateZ(40px) rotateZ(24deg) rotateY(45deg);
    opacity: 0;
  }

  /* 從盒中彈出的 3D 石頭 */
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

  .reveal-item-3d.popped {
    transform: translateY(-95px) translateZ(35px) scale(1.18) rotateY(360deg);
    opacity: 1;
  }

  .reveal-item-3d.rare-glow {
    filter: drop-shadow(0 0 22px gold) drop-shadow(0 0 12px #ff85c0);
  }

  .modal-actions {
    display: flex;
    gap: 10px;
    justify-content: center;
    flex-wrap: wrap;
    margin-top: 8px;
  }

  .result-display {
    display: none;
    flex-direction: column;
    align-items: center;
    animation: popIn 0.45s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  }

  .result-display .big-emoji {
    font-size: 4.8rem;
    margin: 8px 0;
    filter: drop-shadow(0 10px 10px rgba(0,0,0,0.15));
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
  .toast.show {
    opacity: 1;
    transform: translateY(0);
  }
  .toast.error {
    background: rgba(230, 57, 70, 0.95);
  }

  /* 3D 搖晃動畫（依材質/重量分級） */
  @keyframes shake3d-porous {
    0%, 100% { transform: rotateX(-16deg) rotateY(-24deg); }
    20% { transform: rotateX(-8deg) rotateY(-38deg) translateY(-18px) rotateZ(-10deg); }
    45% { transform: rotateX(-24deg) rotateY(-8deg) translateY(-24px) rotateZ(12deg); }
    70% { transform: rotateX(-10deg) rotateY(-34deg) translateY(-14px) rotateZ(-8deg); }
  }
  @keyframes shake3d-smooth {
    0%, 100% { transform: rotateX(-16deg) rotateY(-24deg); }
    25% { transform: rotateX(-16deg) rotateY(-38deg) translateX(-16px) rotateZ(-5deg); }
    50% { transform: rotateX(-16deg) rotateY(-10deg) translateX(16px) rotateZ(5deg); }
    75% { transform: rotateX(-16deg) rotateY(-32deg) translateX(-10px) rotateZ(-3deg); }
  }
  @keyframes shake3d-dense {
    0%, 100% { transform: rotateX(-16deg) rotateY(-24deg); }
    25% { transform: rotateX(-20deg) rotateY(-26deg) translateY(6px); }
    50% { transform: rotateX(-14deg) rotateY(-21deg) translateY(4px); }
    75% { transform: rotateX(-19deg) rotateY(-25deg) translateY(6px); }
  }
  @keyframes shake3d-crystal {
    0%, 100% { transform: rotateX(-16deg) rotateY(-24deg); }
    16% { transform: rotateX(-22deg) rotateY(-34deg) translateY(-8px) rotateZ(-6deg); }
    32% { transform: rotateX(-10deg) rotateY(-14deg) translateY(-5px) rotateZ(6deg); }
    48% { transform: rotateX(-20deg) rotateY(-32deg) translateY(-9px) rotateZ(-5deg); }
    64% { transform: rotateX(-12deg) rotateY(-16deg) translateY(-4px) rotateZ(5deg); }
  }
  @keyframes shake3d-prismatic {
    0%, 100% { transform: rotateX(-16deg) rotateY(-24deg) scale(1); }
    25% { transform: rotateX(-10deg) rotateY(-42deg) scale(1.06) translateY(-10px); }
    50% { transform: rotateX(-24deg) rotateY(-6deg) scale(1.09) translateY(-14px); }
    75% { transform: rotateX(-12deg) rotateY(-36deg) scale(1.05) translateY(-8px); }
  }
  @keyframes popIn {
    0% { transform: scale(0.3); opacity: 0; }
    100% { transform: scale(1); opacity: 1; }
  }

  @media (max-width: 650px) {
    .collection-grid { grid-template-columns: repeat(4, 1fr); }
    .display-case { gap: 12px; padding: 15px; }
  }
</style>
</head>
<body>

  <h1>🪨 可愛石頭開盲盒</h1>

  <div class="stats-bar">
    <span class="money-badge">💰 資金：$<span id="moneyDisplay">3000</span></span>
    <span>單盒價格：<strong>$300</strong></span>
    <span>中盒：#<span id="caseCount">1</span></span>
    <button class="btn btn-secondary" onclick="newCase()">🔄 更換新中盒</button>
    <button class="btn" id="restartBtn" onclick="resetGame()" style="display:none;">🔁 重新開始遊戲</button>
  </div>

  <!-- 一中盒 6 個（不重複） -->
  <div class="display-case" id="displayCase"></div>

  <!-- 收藏庫與圖鑑 -->
  <div class="collection">
    <div class="collection-header">
      <h3>🎒 石頭收藏庫（可隨時變賣換現金）</h3>
      <span style="font-size: 0.85rem; color: #666;">
        總估值：$<span id="totalValue">0</span> ｜ 圖鑑：<span id="unlockedCount">0</span>/7
      </span>
    </div>
    <div class="collection-grid" id="collectionGrid"></div>
  </div>

  <!-- 3D 開箱互動彈窗 -->
  <div class="modal-overlay" id="modal">
    <div class="modal-card">
      <button class="close-modal" id="closeModalBtn" onclick="closeModal()">&times;</button>
      <h2 id="modalTitle" style="margin: 0 0 4px 0; color: #354f52;">石頭盒 #1</h2>

      <!-- 開箱前 3D 畫面 -->
      <div id="preOpenView">
        <div class="scene-3d">
          <div class="box-shadow-floor" id="floorShadow"></div>
          <div class="cube-wrapper" id="cubeWrapper">
            <div class="cube-face face-back"></div>
            <div class="cube-face face-left"></div>
            <div class="cube-face face-right"></div>
            <div class="cube-face face-bottom"></div>
            <div class="face-inner"></div>
            <div class="reveal-item-3d" id="revealItem3d">🪨</div>
            <div class="face-top-lid" id="boxLid">✦</div>
            <div class="cube-face face-front">
              <div class="tear-strip-3d" id="tearStrip" onclick="tearOpenBox()">✂️ 撕開 ($300)</div>
              <div style="font-size: 3.1rem; margin-top: 28px; filter: drop-shadow(0 3px 4px rgba(0,0,0,0.18));">🪨</div>
            </div>
          </div>
        </div>

        <div class="modal-actions">
          <button class="btn btn-secondary" onclick="shakeBox()">👋 搖一搖</button>
          <button class="btn" id="confirmOpenBtn" onclick="tearOpenBox()">✂️ 付 $300 撕開</button>
        </div>
      </div>

      <!-- 開箱後結果 -->
      <div class="result-display" id="resultView">
        <span class="rarity-pill" id="resRarity">一般</span>
        <div class="big-emoji" id="resEmoji">🪨</div>
        <h2 id="resName" style="margin: 4px 0;">浮石團子</h2>
        <div style="font-size: 1.15rem; font-weight: bold; color: var(--money-color); margin-bottom: 6px;">
          市價：$<span id="resPrice">100</span>
        </div>
        <p id="resDesc" style="color: #666; font-size: 0.88rem; margin: 0 0 18px 0;"></p>
        <div class="modal-actions">
          <button class="btn btn-sell" onclick="sellCurrentPull()">💰 立即賣掉 (+$<span id="sellBtnPrice">100</span>)</button>
          <button class="btn btn-secondary" onclick="keepCurrentPull()">📥 放入收藏庫</button>
        </div>
      </div>
    </div>
  </div>

  <div class="toast" id="toast"></div>

<script>
  const BOX_COST = 300;
  const INITIAL_MONEY = 3000;

  // 聲音材質/重量檔位定義
  const SOUND_PROFILES = {
    porous_light:   { baseFreq: 420,  decay: 0.08, hits: 3, gap: 95,  type: 'triangle', noiseVol: 0.14, filterFreq: 2600 },
    smooth_medium:  { baseFreq: 290,  decay: 0.12, hits: 2, gap: 130, type: 'sine',     noiseVol: 0.04, filterFreq: 900  },
    dense_heavy:    { baseFreq: 115,  decay: 0.16, hits: 2, gap: 160, type: 'sine',     noiseVol: 0.02, filterFreq: 380  },
    crystal_bright: { baseFreq: 1480, decay: 0.18, hits: 4, gap: 75,  type: 'sine',     noiseVol: 0.03, filterFreq: 4200 },
    prismatic_rare: { baseFreq: 980,  decay: 0.28, hits: 4, gap: 90,  type: 'triangle', noiseVol: 0.08, filterFreq: 3500 }
  };

  // 7 款可愛石頭
  const MODELS = [
    {
      id: 0, name: "浮石團子", emoji: "🫧", rarity: "一般", rClass: "r-common", price: 100, rare: false,
      material: "porous_light", shakeAnim: "shake3d-porous",
      desc: "充滿氣孔的火山浮石，輕巧得像一團棉花。"
    },
    {
      id: 1, name: "河卵石圓圓", emoji: "🪨", rarity: "稀有", rClass: "r-rare", price: 200, rare: false,
      material: "smooth_medium", shakeAnim: "shake3d-smooth",
      desc: "被溪水打磨得滑溜溜的卵石，手感非常討喜。"
    },
    {
      id: 2, name: "海玻璃豆", emoji: "🩵", rarity: "稀有", rClass: "r-rare", price: 200, rare: false,
      material: "smooth_medium", shakeAnim: "shake3d-smooth",
      desc: "帶著淡淡海藍光澤的磨砂玻璃石。"
    },
    {
      id: 3, name: "黑曜石塊", emoji: "🖤", rarity: "史詩", rClass: "r-epic", price: 250, rare: false,
      material: "dense_heavy", shakeAnim: "shake3d-dense",
      desc: "高密度火山玻璃，沉甸甸的很有份量感。"
    },
    {
      id: 4, name: "花崗岩磚", emoji: "🧱", rarity: "史詩", rClass: "r-epic", price: 250, rare: false,
      material: "dense_heavy", shakeAnim: "shake3d-dense",
      desc: "斑點紋理紮實的花崗岩，敲起來非常穩重。"
    },
    {
      id: 5, name: "紫晶簇寶", emoji: "🔮", rarity: "傳說", rClass: "r-legend", price: 500, rare: false,
      material: "crystal_bright", shakeAnim: "shake3d-crystal",
      desc: "晶面分明的紫水晶簇，晃動時會發出清脆共鳴。"
    },
    {
      id: 6, name: "極光蛋白石", emoji: "💎", rarity: "隱藏款", rClass: "r-hidden", price: 2000, rare: true,
      material: "prismatic_rare", shakeAnim: "shake3d-prismatic",
      desc: "6 個中盒才有機會遇見 1 顆的彩虹蛋白石，價值 $2000！"
    }
  ];

  let money = INITIAL_MONEY;
  let currentCase = [];
  let inventory = {};
  let everUnlocked = new Set();
  let caseNumber = 1;
  let selectedIndex = null;
  let isTearing = false;
  let waitingDecision = false;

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
    filter.Q.value = 1.2;

    const gain = audioCtx.createGain();
    gain.gain.value = vol;

    noise.connect(filter);
    filter.connect(gain);
    gain.connect(audioCtx.destination);
    noise.start();
  }

  function playMaterialShakeSound(materialKey) {
    const profile = SOUND_PROFILES[materialKey] || SOUND_PROFILES.smooth_medium;
    for (let i = 0; i < profile.hits; i++) {
      const delay = i * profile.gap;
      setTimeout(() => {
        const jitter = 0.92 + Math.random() * 0.16;
        playTone(profile.baseFreq * jitter, profile.type, profile.decay, 0.14);
        if (materialKey === 'prismatic_rare') {
          playTone(profile.baseFreq * 1.5 * jitter, 'sine', profile.decay * 1.2, 0.08);
        }
        if (profile.noiseVol > 0) {
          playNoiseBurst(profile.decay * 0.7, profile.filterFreq, profile.noiseVol);
        }
      }, delay);
    }
  }

  function playTearSound() {
    playNoiseBurst(0.32, 1800, 0.16);
  }

  function showToast(msg, isError = false) {
    const toast = document.getElementById('toast');
    toast.textContent = msg;
    toast.className = 'toast show' + (isError ? ' error' : '');
    clearTimeout(toast._timer);
    toast._timer = setTimeout(() => toast.classList.remove('show'), 2200);
  }

  function initInventory() {
    inventory = {};
    MODELS.forEach(m => inventory[m.id] = 0);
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
    const regularIds = shuffleArray([0, 1, 2, 3, 4, 5]);
    const selectedIds = regularIds.slice(0, 6);
    if (Math.random() < (1 / 6)) {
      const replaceIdx = Math.floor(Math.random() * 6);
      selectedIds[replaceIdx] = 6;
    }
    currentCase = selectedIds.map(modelId => ({ modelId, opened: false }));
  }

  function newCase() {
    caseNumber++;
    document.getElementById('caseCount').textContent = caseNumber;
    generateCase();
    renderCase();
  }

  function updateMoneyUI() {
    document.getElementById('moneyDisplay').textContent = money;
    checkBankrupt();
  }

  function getTotalInventoryValue() {
    return MODELS.reduce((sum, m) => sum + (inventory[m.id] || 0) * m.price, 0);
  }

  function checkBankrupt() {
    const totalVal = getTotalInventoryValue();
    const restartBtn = document.getElementById('restartBtn');
    restartBtn.style.display = (money < BOX_COST && totalVal + money < BOX_COST) ? 'inline-block' : 'none';
  }

  function resetGame() {
    money = INITIAL_MONEY;
    caseNumber = 1;
    everUnlocked = new Set();
    initInventory();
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
      const el = document.createElement('div');
      const model = MODELS[box.modelId];
      el.className = 'blind-box' + (box.opened ? ' opened' : '') + (box.opened && model.rare ? ' rare' : '');

      if (box.opened) {
        el.innerHTML = `
          <div class="revealed-emoji">${model.emoji}</div>
          <span class="rarity-pill ${model.rClass}">${model.rarity}</span>
          <div class="box-label">$${model.price}</div>
        `;
      } else {
        el.innerHTML = `
          <div class="price-tag">$${BOX_COST}</div>
          <div class="q-mark">?</div>
          <div class="box-label">石頭盒 #${index + 1}</div>
        `;
        el.onclick = () => openModal(index);
      }

      container.appendChild(el);
    });
  }

  function renderCollection() {
    const grid = document.getElementById('collectionGrid');
    grid.innerHTML = '';
    document.getElementById('unlockedCount').textContent = everUnlocked.size;
    document.getElementById('totalValue').textContent = getTotalInventoryValue();

    MODELS.forEach(model => {
      const qty = inventory[model.id] || 0;
      const unlocked = everUnlocked.has(model.id);
      const item = document.createElement('div');
      item.className = 'col-item ' + (qty > 0 ? 'owned' : 'locked') + (model.rare ? ' rare-slot' : '');

      item.innerHTML = `
        <span class="rarity-pill ${model.rClass}">${model.rarity}</span>
        <div class="emoji">${unlocked ? model.emoji : '❓'}</div>
        <div style="font-weight:bold;">${unlocked ? model.name : '未解鎖'}</div>
        <div class="val-text">$${model.price}</div>
        <div class="qty-badge">持有: ${qty}</div>
        ${qty > 0 ? `<button class="btn btn-sell btn-small" onclick="sellFromInventory(${model.id})">賣出 1 個</button>` : ''}
      `;
      grid.appendChild(item);
    });
    checkBankrupt();
  }

  function sellFromInventory(modelId) {
    if ((inventory[modelId] || 0) <= 0) return;
    const model = MODELS[modelId];
    inventory[modelId]--;
    money += model.price;
    playTone(880, 'sine', 0.12, 0.1);
    setTimeout(() => playTone(1174.66, 'sine', 0.15, 0.1), 80);
    updateMoneyUI();
    renderCollection();
    showToast(`賣出【${model.name}】獲得 $${model.price}！`);
  }

  function openModal(index) {
    selectedIndex = index;
    isTearing = false;
    waitingDecision = false;

    const model = MODELS[currentCase[index].modelId];

    document.getElementById('closeModalBtn').style.display = 'block';
    document.getElementById('modalTitle').textContent = `石頭盒 #${index + 1}`;
    document.getElementById('preOpenView').style.display = 'block';
    document.getElementById('resultView').style.display = 'none';

    // 重置 3D 狀態
    const cube = document.getElementById('cubeWrapper');
    cube.style.animation = 'none';
    cube.classList.remove('opening-angle');

    document.getElementById('tearStrip').classList.remove('tearing');
    document.getElementById('boxLid').classList.remove('open');

    const reveal3d = document.getElementById('revealItem3d');
    reveal3d.textContent = model.emoji;
    reveal3d.classList.remove('popped', 'rare-glow');
    if (model.rare) reveal3d.classList.add('rare-glow');

    const canAfford = money >= BOX_COST;
    document.getElementById('confirmOpenBtn').disabled = !canAfford;

    document.getElementById('modal').classList.add('active');
  }

  function closeModal() {
    if (waitingDecision) return;
    document.getElementById('modal').classList.remove('active');
    selectedIndex = null;
  }

  function shakeBox() {
    if (selectedIndex === null || isTearing) return;
    const model = MODELS[currentCase[selectedIndex].modelId];
    const cube = document.getElementById('cubeWrapper');

    cube.style.animation = 'none';
    cube.offsetHeight;
    cube.style.animation = `${model.shakeAnim} 0.65s ease-in-out`;

    playMaterialShakeSound(model.material);
  }

  function tearOpenBox() {
    if (selectedIndex === null || isTearing) return;
    if (money < BOX_COST) {
      showToast('資金不足 $300！請先到收藏庫賣出石頭。', true);
      return;
    }

    money -= BOX_COST;
    updateMoneyUI();
    isTearing = true;

    const cube = document.getElementById('cubeWrapper');
    const strip = document.getElementById('tearStrip');
    const lid = document.getElementById('boxLid');
    const reveal3d = document.getElementById('revealItem3d');

    // 步驟 1：轉到開盒視角並撕開拉條
    cube.classList.add('opening-angle');
    playTearSound();
    strip.classList.add('tearing');

    // 步驟 2：掀開 3D 頂蓋
    setTimeout(() => {
      lid.classList.add('open');
      playTone(523.25, 'sine', 0.2, 0.14);
      setTimeout(() => playTone(659.25, 'sine', 0.25, 0.14), 100);
    }, 380);

    // 步驟 3：石頭從 3D 盒內旋轉彈出
    setTimeout(() => {
      reveal3d.classList.add('popped');
    }, 620);

    // 步驟 4：切換至結算畫面
    setTimeout(() => {
      revealResult();
    }, 1500);
  }

  function revealResult() {
    const box = currentCase[selectedIndex];
    box.opened = true;
    const model = MODELS[box.modelId];
    everUnlocked.add(model.id);
    waitingDecision = true;

    document.getElementById('closeModalBtn').style.display = 'none';
    document.getElementById('preOpenView').style.display = 'none';
    const resultView = document.getElementById('resultView');
    resultView.style.display = 'flex';

    const rBadge = document.getElementById('resRarity');
    rBadge.textContent = model.rarity;
    rBadge.className = 'rarity-pill ' + model.rClass;

    document.getElementById('resEmoji').textContent = model.emoji;
    document.getElementById('resName').textContent = model.name;
    document.getElementById('resPrice').textContent = model.price;
    document.getElementById('sellBtnPrice').textContent = model.price;
    document.getElementById('resDesc').textContent = model.desc;

    if (model.rare) {
      playTone(783.99, 'triangle', 0.4, 0.2);
      setTimeout(() => playTone(1046.5, 'triangle', 0.6, 0.2), 180);
    }

    renderCase();
    renderCollection();
  }

  function sellCurrentPull() {
    if (selectedIndex === null) return;
    const model = MODELS[currentCase[selectedIndex].modelId];
    money += model.price;
    playTone(880, 'sine', 0.12, 0.1);
    setTimeout(() => playTone(1174.66, 'sine', 0.15, 0.1), 80);
    updateMoneyUI();
    showToast(`已賣出【${model.name}】，獲得 $${model.price}！`);
    waitingDecision = false;
    closeModal();
  }

  function keepCurrentPull() {
    if (selectedIndex === null) return;
    const model = MODELS[currentCase[selectedIndex].modelId];
    inventory[model.id] = (inventory[model.id] || 0) + 1;
    renderCollection();
    showToast(`已將【${model.name}】放入收藏庫！`);
    waitingDecision = false;
    closeModal();
  }

  initInventory();
  generateCase();
  updateMoneyUI();
  renderCase();
  renderCollection();
</script>
</body>
</html>
