<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>可愛盲盒抽抽樂</title>
<style>
  :root {
    --bg-color: #fdf6f0;
    --tray-color: #e8d5c4;
    --box-front: #ffb5a7;
    --box-top: #fcd5ce;
    --box-side: #f9dcc4;
    --accent: #f28482;
    --text-dark: #4a4e69;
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
    color: #e07a5f;
    font-size: 2rem;
    text-shadow: 1px 1px 0px #fff;
  }

  .stats-bar {
    display: flex;
    gap: 15px;
    background: #fff;
    padding: 10px 20px;
    border-radius: 50px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.05);
    margin-bottom: 20px;
    font-weight: bold;
    font-size: 0.95rem;
    flex-wrap: wrap;
    justify-content: center;
  }

  .btn {
    background: var(--accent);
    color: white;
    border: none;
    padding: 10px 22px;
    border-radius: 25px;
    font-size: 1rem;
    font-weight: bold;
    cursor: pointer;
    box-shadow: 0 4px 0 #d65a58;
    transition: all 0.1s;
  }

  .btn:hover {
    filter: brightness(1.05);
  }

  .btn:active {
    transform: translateY(3px);
    box-shadow: 0 1px 0 #d65a58;
  }

  .btn-secondary {
    background: #81b29a;
    box-shadow: 0 4px 0 #5b8c74;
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
    max-width: 550px;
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
    border: 3px dashed #dcdcdc;
    box-shadow: inset 0 4px 8px rgba(0,0,0,0.05);
    cursor: default;
  }

  .blind-box .box-label {
    background: rgba(255,255,255,0.8);
    padding: 4px 10px;
    border-radius: 10px;
    font-size: 0.8rem;
    font-weight: bold;
    color: #e07a5f;
    margin-top: 8px;
  }

  .blind-box .q-mark {
    font-size: 2.5rem;
    color: #fff;
    text-shadow: 0 2px 4px rgba(0,0,0,0.1);
  }

  .blind-box .revealed-emoji {
    font-size: 3.2rem;
    animation: popIn 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  }

  .blind-box.rare {
    background: linear-gradient(135deg, #fff3b0, #ffccd5, #bde0fe);
    border-color: gold;
  }

  /* 圖鑑區 */
  .collection {
    background: #fff;
    padding: 15px 20px;
    border-radius: 15px;
    max-width: 550px;
    width: 100%;
    box-shadow: 0 5px 15px rgba(0,0,0,0.05);
  }

  .collection h3 {
    margin: 0 0 12px 0;
    font-size: 1rem;
    text-align: center;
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
    padding: 8px 4px;
    border-radius: 10px;
    background: #f5f5f5;
    font-size: 0.7rem;
    text-align: center;
    opacity: 0.45;
    filter: grayscale(100%);
    transition: all 0.3s;
  }

  .col-item.unlocked {
    opacity: 1;
    filter: grayscale(0%);
    background: #fff5f5;
    border: 1px solid #ffd6d6;
  }

  .col-item.rare-slot.unlocked {
    background: linear-gradient(135deg, #fff9db, #ffdeeb);
    border: 1px solid gold;
  }

  .col-item .emoji {
    font-size: 1.6rem;
    margin-bottom: 4px;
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
    padding: 30px;
    border-radius: 25px;
    max-width: 400px;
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

  /* 互動大盒子 */
  .interactive-box-wrap {
    margin: 20px auto;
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

  /* 撕開拉條 */
  .tear-strip {
    position: absolute;
    top: 40px;
    left: 0;
    width: 100%;
    height: 36px;
    background: rgba(255,255,255,0.85);
    border-top: 3px dashed #e07a5f;
    border-bottom: 3px dashed #e07a5f;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.85rem;
    font-weight: bold;
    color: #e07a5f;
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
    background: #fcd5ce;
    border-bottom: 2px solid rgba(0,0,0,0.05);
    z-index: 3;
    transition: transform 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94);
    transform-origin: top left;
  }

  .box-lid.open {
    transform: translateY(-60px) rotate(-35deg);
    opacity: 0;
  }

  .feedback-bubble {
    background: #fff3f0;
    border: 2px solid #ffb5a7;
    padding: 12px 16px;
    border-radius: 15px;
    min-height: 54px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.95rem;
    color: #5c4033;
    margin-bottom: 18px;
    font-weight: 500;
  }

  .modal-actions {
    display: flex;
    gap: 10px;
    justify-content: center;
  }

  /* 結果展示 */
  .result-display {
    display: none;
    flex-direction: column;
    align-items: center;
    animation: popIn 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  }

  .result-display .big-emoji {
    font-size: 5rem;
    margin: 10px 0;
    filter: drop-shadow(0 10px 10px rgba(0,0,0,0.15));
  }

  .rare-badge {
    background: linear-gradient(90deg, #ff9a9e, #fad0c4, #a1c4fd);
    color: #fff;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 0.8rem;
    font-weight: bold;
    text-shadow: 0 1px 2px rgba(0,0,0,0.2);
    margin-bottom: 6px;
  }

  /* 不同的搖晃動畫 */
  @keyframes shake-light {
    0%, 100% { transform: translate(0, 0) rotate(0); }
    25% { transform: translate(-8px, -12px) rotate(-10deg); }
    50% { transform: translate(8px, -18px) rotate(10deg); }
    75% { transform: translate(-6px, -8px) rotate(-8deg); }
  }

  @keyframes shake-heavy {
    0%, 100% { transform: translate(0, 0); }
    25% { transform: translate(-3px, 4px) rotate(-2deg); }
    50% { transform: translate(3px, 2px) rotate(2deg); }
    75% { transform: translate(-2px, 5px) rotate(-1deg); }
  }

  @keyframes shake-tall {
    0%, 100% { transform: translateY(0); }
    20% { transform: translateY(-10px); }
    40% { transform: translateY(4px); }
    60% { transform: translateY(-12px); }
    80% { transform: translateY(2px); }
  }

  @keyframes shake-wide {
    0%, 100% { transform: translateX(0); }
    25% { transform: translateX(-14px) rotate(-5deg); }
    50% { transform: translateX(14px) rotate(5deg); }
    75% { transform: translateX(-10px) rotate(-3deg); }
  }

  @keyframes shake-rattle {
    0%, 100% { transform: rotate(0); }
    10% { transform: rotate(-6deg); }
    20% { transform: rotate(6deg); }
    30% { transform: rotate(-8deg); }
    40% { transform: rotate(8deg); }
    50% { transform: rotate(-4deg); }
    60% { transform: rotate(4deg); }
  }

  @keyframes shake-tight {
    0%, 100% { transform: translate(0, 0); }
    50% { transform: translate(2px, -2px); }
  }

  @keyframes shake-rare {
    0%, 100% { transform: scale(1) rotate(0); box-shadow: 0 15px 30px rgba(0,0,0,0.15); }
    25% { transform: scale(1.05) rotate(-6deg); box-shadow: 0 0 25px rgba(255, 215, 0, 0.8); }
    50% { transform: scale(1.08) rotate(6deg); box-shadow: 0 0 35px rgba(255, 105, 180, 0.8); }
    75% { transform: scale(1.05) rotate(-4deg); box-shadow: 0 0 25px rgba(135, 206, 250, 0.8); }
  }

  @keyframes popIn {
    0% { transform: scale(0.3); opacity: 0; }
    100% { transform: scale(1); opacity: 1; }
  }

  @media (max-width: 500px) {
    .display-case { gap: 12px; padding: 15px; }
    .collection-grid { grid-template-columns: repeat(4, 1fr); }
  }
</style>
</head>
<body>

  <h1>🎁 可愛萌寵開盲盒</h1>

  <div class="stats-bar">
    <span>已開中盒：<span id="caseCount">1</span></span>
    <span>已收集：<span id="collectedCount">0</span> / 7</span>
    <button class="btn btn-secondary" onclick="newCase()">🔄 更換新中盒</button>
  </div>

  <!-- 一中盒 6 個 -->
  <div class="display-case" id="displayCase"></div>

  <!-- 收集圖鑑 -->
  <div class="collection">
    <h3>✨ 模型收集圖鑑</h3>
    <div class="collection-grid" id="collectionGrid"></div>
  </div>

  <!-- 開箱互動彈窗 -->
  <div class="modal-overlay" id="modal">
    <div class="modal-card">
      <button class="close-modal" onclick="closeModal()">&times;</button>
      <h2 id="modalTitle" style="margin: 0 0 5px 0; color: #e07a5f;">盲盒 #1</h2>

      <!-- 開箱前畫面 -->
      <div id="preOpenView">
        <div class="interactive-box-wrap">
          <div class="big-box" id="bigBox">
            <div class="box-lid" id="boxLid"></div>
            <div class="tear-strip" id="tearStrip" onclick="tearOpenBox()">
              ✂️ 點擊撕開拉條
            </div>
            <div style="font-size: 4rem; margin-top: 30px; opacity: 0.9;">🎁</div>
          </div>
        </div>

        <div class="feedback-bubble" id="feedbackText">
          選好盒子了！可以先「搖一搖」聽聽裡面的聲音喔～
        </div>

        <div class="modal-actions">
          <button class="btn btn-secondary" onclick="shakeBox()">👋 搖一搖</button>
          <button class="btn" onclick="tearOpenBox()">✂️ 確定撕開</button>
        </div>
      </div>

      <!-- 開箱後結果 -->
      <div class="result-display" id="resultView">
        <div class="rare-badge" id="rareBadge" style="display: none;">★ 隱藏款 (1/6 中盒機率) ★</div>
        <div class="big-emoji" id="resEmoji">🐱</div>
        <h2 id="resName" style="margin: 5px 0;">奶茶貓咪</h2>
        <p id="resDesc" style="color: #666; font-size: 0.9rem; margin-bottom: 20px;"></p>
        <button class="btn" onclick="closeModal()">放回展示櫃</button>
      </div>
    </div>
  </div>

<script>
  // 定義 7 款可愛模型（6款常規 + 1款隱藏）
  const MODELS = [
    {
      id: 0, name: "布丁柴犬", emoji: "🐶", rare: false,
      shakeAnim: "shake-heavy",
      shakeHints: ["沉甸甸的！底部幾乎沒有晃動感。", "感覺裡面裝了一隻圓滾滾、份量十足的小傢伙！"],
      desc: "像焦糖布丁一樣胖嘟嘟的柴犬，難怪拿起來這麼沉。"
    },
    {
      id: 1, name: "草莓兔兔", emoji: "🐰", rare: false,
      shakeAnim: "shake-tall",
      shakeHints: ["上下搖晃時，頂部好像有長長的東西輕微頂到盒蓋！", "高度很滿，上下幾乎沒有多餘空間。"],
      desc: "長長的大耳朵差點頂破盒蓋，可愛爆擊！"
    },
    {
      id: 2, name: "抹茶貓咪", emoji: "🐱", rare: false,
      shakeAnim: "shake-light",
      shakeHints: ["拿起來非常輕盈，晃動時很流暢！", "呼呼～裡面空間很大，感覺是隻苗條的小傢伙。"],
      desc: "輕飄飄的抹茶貓，拿在手上幾乎沒什麼重量。"
    },
    {
      id: 3, name: "起司倉鼠", emoji: "🐹", rare: false,
      shakeAnim: "shake-rattle",
      shakeHints: ["咔啦咔啦！感覺裡面有細小的零件跟盒子碰撞！", "體積似乎很小，搖起來在盒子裡一直滾動～"],
      desc: "超迷你的起司倉鼠，在盒子裡還有附一小塊起司配件！"
    },
    {
      id: 4, name: "藍莓小熊", emoji: "🐻", rare: false,
      shakeAnim: "shake-wide",
      shakeHints: ["左右搖晃時，側邊會發出『咚咚』的悶響！", "寬度很寬，感覺是隻胖胖的寬體模型。"],
      desc: "寬寬的藍莓小熊，存在感非常強烈。"
    },
    {
      id: 5, name: "蘇打企鵝", emoji: "🐧", rare: false,
      shakeAnim: "shake-tight",
      shakeHints: ["咦？完全搖不動！卡得超級緊實！", "幾乎沒有聲音，內襯海綿塞得滿滿的。"],
      desc: "胖胖的肚子加上底座，把整個盲盒塞得滿滿噹噹。"
    },
    {
      id: 6, name: "彩虹獨角獸", emoji: "🦄", rare: true,
      shakeAnim: "shake-rare",
      shakeHints: ["！！！搖晃的時候好像有股神奇的微微震動感…！", "感覺重量非常特別，而且似乎有閃亮亮的預感？"],
      desc: "恭喜你！抽中了 6 個中盒才會出現 1 隻的超級隱藏款！"
    }
  ];

  // 狀態變數
  let currentCase = [];      // 當前一中盒的 6 個盲盒資料
  let collected = new Set(); // 已收集的模型 id
  let caseNumber = 1;
  let selectedIndex = null;
  let isTearing = false;

  // Web Audio API 產生簡單音效（不需外部音檔）
  const audioCtx = new (window.AudioContext || window.webkitAudioContext)();

  function playTone(freq, type, duration, vol = 0.1) {
    if (audioCtx.state === 'suspended') audioCtx.resume();
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.type = type;
    osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
    gain.gain.setValueAtTime(vol, audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + duration);
    osc.connect(gain);
    gain.connect(audioCtx.destination);
    osc.start();
    osc.stop(audioCtx.currentTime + duration);
  }

  function playTearSound() {
    if (audioCtx.state === 'suspended') audioCtx.resume();
    const bufferSize = audioCtx.sampleRate * 0.3;
    const buffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
    const data = buffer.getChannelData(0);
    for (let i = 0; i < bufferSize; i++) {
      data[i] = (Math.random() * 2 - 1) * (1 - i / bufferSize);
    }
    const noise = audioCtx.createBufferSource();
    noise.buffer = buffer;
    const filter = audioCtx.createBiquadFilter();
    filter.type = 'bandpass';
    filter.frequency.value = 1800;
    const gain = audioCtx.createGain();
    gain.gain.value = 0.15;
    noise.connect(filter);
    filter.connect(gain);
    gain.connect(audioCtx.destination);
    noise.start();
  }

  // 初始化新的一中盒
  function generateCase() {
    currentCase = [];
    // 前 6 個常規款，每隻出現機率 1/6（這裡採用每盒獨立隨機抽取 1/6）
    for (let i = 0; i < 6; i++) {
      const randomRegularId = Math.floor(Math.random() * 6);
      currentCase.push({
        modelId: randomRegularId,
        opened: false
      });
    }

    // 隱藏款機制：6 中盒有 1 盒會有隱藏款（1/6 機率）
    const hasHidden = Math.random() < (1 / 6);
    if (hasHidden) {
      const replaceIndex = Math.floor(Math.random() * 6);
      currentCase[replaceIndex].modelId = 6; // 隱藏款 ID
    }
  }

  function newCase() {
    caseNumber++;
    document.getElementById('caseCount').textContent = caseNumber;
    generateCase();
    renderCase();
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
          <div class="box-label">${model.name}</div>
        `;
      } else {
        el.innerHTML = `
          <div class="q-mark">?</div>
          <div class="box-label">盲盒 #${index + 1}</div>
        `;
        el.onclick = () => openModal(index);
      }

      container.appendChild(el);
    });
  }

  function renderCollection() {
    const grid = document.getElementById('collectionGrid');
    grid.innerHTML = '';
    document.getElementById('collectedCount').textContent = collected.size;

    MODELS.forEach(model => {
      const item = document.createElement('div');
      const isUnlocked = collected.has(model.id);
      item.className = 'col-item' + (isUnlocked ? ' unlocked' : '') + (model.rare ? ' rare-slot' : '');
      item.innerHTML = `
        <div class="emoji">${isUnlocked ? model.emoji : '❓'}</div>
        <div>${isUnlocked ? model.name : (model.rare ? '隱藏款' : '未解鎖')}</div>
      `;
      grid.appendChild(item);
    });
  }

  // 彈窗控制
  function openModal(index) {
    selectedIndex = index;
    isTearing = false;

    document.getElementById('modalTitle').textContent = `盲盒 #${index + 1}`;
    document.getElementById('preOpenView').style.display = 'block';
    document.getElementById('resultView').style.display = 'none';
    document.getElementById('tearStrip').classList.remove('tearing');
    document.getElementById('boxLid').classList.remove('open');
    document.getElementById('bigBox').style.animation = 'none';
    document.getElementById('feedbackText').textContent = '選好盒子了！可以先「搖一搖」聽聽裡面的聲音喔～';

    document.getElementById('modal').classList.add('active');
  }

  function closeModal() {
    document.getElementById('modal').classList.remove('active');
    selectedIndex = null;
  }

  // 搖一搖互動
  function shakeBox() {
    if (selectedIndex === null || isTearing) return;
    const box = currentCase[selectedIndex];
    const model = MODELS[box.modelId];
    const bigBox = document.getElementById('bigBox');

    // 重新觸發動畫
    bigBox.style.animation = 'none';
    bigBox.offsetHeight; // 強制 reflow
    bigBox.style.animation = `${model.shakeAnim} 0.6s ease-in-out`;

    // 播放搖晃音效
    const pitch = model.rare ? 600 : (200 + model.id * 60);
    playTone(pitch, 'triangle', 0.15, 0.15);
    setTimeout(() => playTone(pitch * 1.2, 'triangle', 0.15, 0.12), 120);

    // 隨機顯示該模型的專屬搖晃提示
    const hint = model.shakeHints[Math.floor(Math.random() * model.shakeHints.length)];
    document.getElementById('feedbackText').textContent = hint;
  }

  // 撕開盲盒
  function tearOpenBox() {
    if (selectedIndex === null || isTearing) return;
    isTearing = true;

    const strip = document.getElementById('tearStrip');
    const lid = document.getElementById('boxLid');

    // 播放撕開音效與動畫
    playTearSound();
    strip.classList.add('tearing');

    setTimeout(() => {
      lid.classList.add('open');
      playTone(523.25, 'sine', 0.2, 0.15); // Do
      setTimeout(() => playTone(659.25, 'sine', 0.25, 0.15), 100); // Mi
    }, 350);

    setTimeout(() => {
      revealResult();
    }, 850);
  }

  function revealResult() {
    const box = currentCase[selectedIndex];
    box.opened = true;
    const model = MODELS[box.modelId];
    collected.add(model.id);

    // 切換到結果畫面
    document.getElementById('preOpenView').style.display = 'none';
    const resultView = document.getElementById('resultView');
    resultView.style.display = 'flex';

    document.getElementById('resEmoji').textContent = model.emoji;
    document.getElementById('resName').textContent = model.name;
    document.getElementById('resDesc').textContent = model.desc;
    document.getElementById('rareBadge').style.display = model.rare ? 'inline-block' : 'none';

    if (model.rare) {
      playTone(783.99, 'triangle', 0.4, 0.2); // Sol
      setTimeout(() => playTone(1046.5, 'triangle', 0.6, 0.2), 180); // 高音 Do
    }

    renderCase();
    renderCollection();
  }

  // 啟動遊戲
  generateCase();
  renderCase();
  renderCollection();
</script>
</body>
</html>
