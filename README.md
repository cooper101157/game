<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>可愛石頭開盲盒 - 經濟收藏版</title>
<style>
  :root {
    --bg-color: #f4f3ef;
    --tray-color: #dcd6ca;
    --box-front: #9ba8a5;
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
    background: rgba(0,0,0,0.6);
    backdrop-filter: blur(4px);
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
    padding: 28px;
    border-radius: 25px;
    max-width: 410px;
    width: 100%;
    text-align: center;
    position: relative;
    box-shadow: 0 20px 50px rgba(0,0,0,0.3);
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
  }

  .interactive-box-wrap {
    margin: 22px auto 26px auto;
    width: 180px;
    height: 220px;
    position: relative;
    perspective: 600px;
  }

  .big-box {
    width: 100%;
    height: 100%;
    background: linear-gradient(145deg, var(--box-top), var(--box-front));
    border-radius: 16px;
    border: 5px solid #fff;
    box-shadow: 0 15px 30px rgba(0,0,0,0.15);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    position: relative;
    overflow: hidden;
  }

  .tear-strip {
    position: absolute;
    top: 40px;
    left: 0;
    width: 100%;
    height: 36px;
    background: rgba(255,255,255,0.9);
    border-top: 3px dashed #354f52;
    border-bottom: 3px dashed #354f52;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.85rem;
    font-weight: bold;
    color: #354f52;
    cursor: pointer;
    z-index: 5;
    transition: transform 0.6s ease-in, opacity 0.5s;
  }

  .tear-strip.tearing {
    transform: translateX(120%) rotate(15deg);
    opacity: 0;
  }

  .box-lid {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 55px;
    background: #c2cbc8;
    border-bottom: 2px solid rgba(0,0,0,0.08);
    z-index: 3;
    transition: transform 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94);
    transform-origin: top left;
  }

  .box-lid.open {
    transform: translateY(-60px) rotate(-35deg);
    opacity: 0;
  }

  .modal-actions {
    display: flex;
    gap: 10px;
    justify-content: center;
    flex-wrap: wrap;
  }

  .result-display {
    display: none;
    flex-direction: column;
    align-items: center;
    animation: popIn 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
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

  /* 搖晃動畫（依材質/重量分級） */
  @keyframes shake-porous {
    0%, 100% { transform: translate(0, 0) rotate(0); }
    25% { transform: translate(-10px, -14px) rotate(-9deg); }
    50% { transform: translate(10px, -18px) rotate(9deg); }
    75% { transform: translate(-7px, -9px) rotate(-6deg); }
  }
  @keyframes shake-smooth {
    0%, 100% { transform: translateX(0); }
    25% { transform: translateX(-11px) rotate(-4deg); }
    50% { transform: translateX(11px) rotate(4deg); }
    75% { transform: translateX(-7px) rotate(-2deg); }
  }
  @keyframes shake-dense {
    0%, 100% { transform: translate(0, 0); }
    25% { transform: translate(-3px, 4px) rotate(-1.5deg); }
    50% { transform: translate(3px, 3px) rotate(1.5deg); }
    75% { transform: translate(-2px, 4px) rotate(-1deg); }
  }
  @keyframes shake-crystal {
    0%, 100% { transform: rotate(0); }
    15% { transform: rotate(-7deg) translateY(-4px); }
    30% { transform: rotate(7deg) translateY(-2px); }
    45% { transform: rotate(-6deg) translateY(-5px); }
    60% { transform: rotate(6deg) translateY(-2px); }
  }
  @keyframes shake-prismatic {
    0%, 100% { transform: scale(1) rotate(0); box-shadow: 0 15px 30px rgba(0,0,0,0.15); }
    25% { transform: scale(1.05) rotate(-6deg); box-shadow: 0 0 25px rgba(255, 215, 0, 0.85); }
    50% { transform: scale(1.08) rotate(6deg); box-shadow: 0 0 35px rgba(255, 105, 180, 0.85); }
    75% { transform: scale(1.05) rotate(-4deg); box-shadow: 0 0 25px rgba(135, 206, 250, 0.85); }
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

  <!-- 開箱互動彈窗 -->
  <div class="modal-overlay" id="modal">
    <div class="modal-card">
      <button class="close-modal" id="closeModalBtn" onclick="closeModal()">&times;</button>
      <h2 id="modalTitle" style="margin: 0 0 5px 0; color: #354f52;">石頭盒 #1</h2>

      <!-- 開箱前畫面 -->
      <div id="preOpenView">
        <div class="interactive-box-wrap">
          <div class="big-box" id="bigBox">
            <div class="box-lid" id="boxLid"></div>
            <div class="tear-strip" id="tearStrip" onclick="tearOpenBox()">
              ✂️ 點擊撕開 ($300)
            </div>
            <div style="font-size: 4rem; margin-top: 30px; opacity: 0.9;">🪨</div>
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

  // 聲音材質/重量檔位定義（統一由材質與重量決定音色）
  const SOUND_PROFILES = {
    porous_light:   { baseFreq: 420,  decay: 0.08, hits: 3, gap: 95,  type: 'triangle', noiseVol: 0.14, filterFreq: 2600 }, // 輕盈多孔（沙沙+輕敲）
    smooth_medium:  { baseFreq: 290,  decay: 0.12, hits: 2, gap: 130, type: 'sine',     noiseVol: 0.04, filterFreq: 900  }, // 圓潤中量（溫潤悶響）
    dense_heavy:    { baseFreq: 115,  decay: 0.16, hits: 2, gap: 160, type: 'sine',     noiseVol: 0.02, filterFreq: 380  }, // 厚重高密度（低沉厚實）
    crystal_bright: { baseFreq: 1480, decay: 0.18, hits: 4, gap: 75,  type: 'sine',     noiseVol: 0.03, filterFreq: 4200 }, // 晶體清脆（高頻叮咚）
    prismatic_rare: { baseFreq: 980,  decay: 0.28, hits: 4, gap: 90,  type: 'triangle', noiseVol: 0.08, filterFreq: 3500 }  // 彩虹共鳴（和弦泛音）
  };

  // 7 款可愛石頭：一般(1款:100)、稀有(2款:200)、史詩(2款:250)、傳說(1款:500)、隱藏款(1款:2000)
  const MODELS = [
    {
      id: 0, name: "浮石團子", emoji: "🫧", rarity: "一般", rClass: "r-common", price: 100, rare: false,
      material: "porous_light", shakeAnim: "shake-porous",
      desc: "充滿氣孔的火山浮石，輕巧得像一團棉花。"
    },
    {
      id: 1, name: "河卵石圓圓", emoji: "🪨", rarity: "稀有", rClass: "r-rare", price: 200, rare: false,
      material: "smooth_medium", shakeAnim: "shake-smooth",
      desc: "被溪水打磨得滑溜溜的卵石，手感非常討喜。"
    },
    {
      id: 2, name: "海玻璃豆", emoji: "🩵", rarity: "稀有", rClass: "r-rare", price: 200, rare: false,
      material: "smooth_medium", shakeAnim: "shake-smooth",
      desc: "帶著淡淡海藍光澤的磨砂玻璃石。"
    },
    {
      id: 3, name: "黑曜石塊", emoji: "🖤", rarity: "史詩", rClass: "r-epic", price: 250, rare: false,
      material: "dense_heavy", shakeAnim: "shake-dense",
      desc: "高密度火山玻璃，沉甸甸的很有份量感。"
    },
    {
      id: 4, name: "花崗岩磚", emoji: "🧱", rarity: "史詩", rClass: "r-epic", price: 250, rare: false,
      material: "dense_heavy", shakeAnim: "shake-dense",
      desc: "斑點紋理紮實的花崗岩，敲起來非常穩重。"
    },
    {
      id: 5, name: "紫晶簇寶", emoji: "🔮", rarity: "傳說", rClass: "r-legend", price: 500, rare: false,
      material: "crystal_bright", shakeAnim: "shake-crystal",
      desc: "晶面分明的紫水晶簇，晃動時會發出清脆共鳴。"
    },
    {
      id: 6, name: "極光蛋白石", emoji: "💎", rarity: "隱藏款", rClass: "r-hidden", price: 2000, rare: true,
      material: "prismatic_rare", shakeAnim: "shake-prismatic",
      desc: "6 個中盒才有機會遇見 1 顆的彩虹蛋白石，價值 $2000！"
    }
  ];

  // 狀態變數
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

  // 依材質與重量統一合成搖晃音效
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

  // 一中盒 6 個皆不重複
  function generateCase() {
    const regularIds = shuffleArray([0, 1, 2, 3, 4, 5]); // 6 款常規不重複
    const selectedIds = regularIds.slice(0, 6);

    // 6 中盒有 1 盒會有隱藏款（替換其中 1 個，仍保持 6 個不重複）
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

    document.getElementById('closeModalBtn').style.display = 'block';
    document.getElementById('modalTitle').textContent = `石頭盒 #${index + 1}`;
    document.getElementById('preOpenView').style.display = 'block';
    document.getElementById('resultView').style.display = 'none';
    document.getElementById('tearStrip').classList.remove('tearing');
    document.getElementById('boxLid').classList.remove('open');
    document.getElementById('bigBox').style.animation = 'none';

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
    const box = currentCase[selectedIndex];
    const model = MODELS[box.modelId];
    const bigBox = document.getElementById('bigBox');

    bigBox.style.animation = 'none';
    bigBox.offsetHeight;
    bigBox.style.animation = `${model.shakeAnim} 0.6s ease-in-out`;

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

    const strip = document.getElementById('tearStrip');
    const lid = document.getElementById('boxLid');

    playTearSound();
    strip.classList.add('tearing');

    setTimeout(() => {
      lid.classList.add('open');
      playTone(523.25, 'sine', 0.2, 0.14);
      setTimeout(() => playTone(659.25, 'sine', 0.25, 0.14), 100);
    }, 350);

    setTimeout(() => {
      revealResult();
    }, 850);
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

  // 啟動遊戲
  initInventory();
  generateCase();
  updateMoneyUI();
  renderCase();
  renderCollection();
</script>
</body>
</html>
