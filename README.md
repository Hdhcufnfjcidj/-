# -<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>💪 Качок-Кликер</title>
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>💪</text></svg>">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; user-select: none; }
  body {
    font-family: 'Arial Black', Arial, sans-serif;
    background: radial-gradient(circle at 50% 20%, #2a1a3e, #0d0517);
    color: #fff;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
  }
  .game {
    text-align: center;
    padding: 20px;
    max-width: 500px;
    width: 100%;
  }
  h1 {
    font-size: 28px;
    background: linear-gradient(90deg, #ff6b6b, #ffd93d);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    margin-bottom: 10px;
    text-shadow: 0 0 20px rgba(255,107,107,0.4);
  }
  .stats {
    display: flex;
    justify-content: space-around;
    margin-bottom: 8px;
    font-size: 14px;
  }
  .stat {
    background: rgba(255,255,255,0.08);
    padding: 8px 14px;
    border-radius: 12px;
    border: 1px solid rgba(255,255,255,0.15);
  }
  .stat b { color: #ffd93d; font-size: 18px; display: block; }

  .fatigue-wrap {
    margin: 8px auto 4px;
    width: 100%;
    max-width: 320px;
  }
  .fatigue-label {
    display: flex;
    justify-content: space-between;
    font-size: 12px;
    margin-bottom: 4px;
    color: #ccc;
  }
  .fatigue-label b { color: #ff6b6b; }
  .fatigue-bar {
    width: 100%;
    height: 16px;
    background: rgba(255,255,255,0.1);
    border-radius: 10px;
    overflow: hidden;
    border: 1px solid rgba(255,255,255,0.2);
  }
  .fatigue-fill {
    height: 100%;
    width: 0%;
    border-radius: 10px;
    background: linear-gradient(90deg, #4ade80, #ffd93d, #ff6b6b);
    transition: width 0.15s linear;
  }
  .fatigue-fill.tired {
    background: linear-gradient(90deg, #ff6b6b, #ff3d3d);
    animation: pulseTired 0.5s infinite alternate;
  }
  @keyframes pulseTired {
    from { filter: brightness(1); }
    to   { filter: brightness(1.4); }
  }
  .fatigue-status {
    font-size: 12px;
    margin-top: 4px;
    color: #ffd93d;
    min-height: 16px;
  }

  .stage {
    position: relative;
    margin: 6px auto;
    width: 260px;
    height: 280px;
    display: flex;
    justify-content: center;
    align-items: flex-end;
    cursor: pointer;
  }
  .muscle-ring {
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100%;
    border-radius: 50%;
    background: conic-gradient(#ff6b6b var(--p, 0%), rgba(255,255,255,0.08) 0);
    mask: radial-gradient(circle, transparent 68%, black 70%);
    -webkit-mask: radial-gradient(circle, transparent 68%, black 70%);
    transition: --p 0.3s;
    pointer-events: none;
  }

  .lifter {
    position: relative;
    width: 200px;
    height: 250px;
    transition: transform 0.1s;
    z-index: 2;
  }
  .lifter.pump { transform: scale(1.03); }
  .lifter.tired-shake { animation: shake 0.25s infinite; }
  @keyframes shake {
    0%,100% { transform: translateX(0); }
    25%     { transform: translateX(-3px); }
    75%     { transform: translateX(3px); }
  }

  .leg {
    position: absolute;
    bottom: 0;
    width: 34px;
    height: 80px;
    background: linear-gradient(180deg, #6b8cff, #3a4fbf);
    border-radius: 12px 12px 16px 16px;
  }
  .leg.left  { left: 55px; }
  .leg.right { right: 55px; }
  .shoe {
    position: absolute;
    bottom: -6px;
    left: -6px;
    width: 46px;
    height: 20px;
    background: #ff3d3d;
    border-radius: 10px;
  }

  .torso {
    position: absolute;
    bottom: 70px;
    left: 50%;
    transform: translateX(-50%);
    width: 100px;
    height: 95px;
    background: linear-gradient(180deg, #ffb14e, #ff8a3d);
    border-radius: 30px 30px 20px 20px;
    box-shadow: inset 0 -10px 20px rgba(0,0,0,0.2);
  }
  .abs {
    position: absolute;
    bottom: 70px;
    left: 50%;
    transform: translateX(-50%);
    width: 60px;
    height: 55px;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3px;
    z-index: 3;
  }
  .abs div {
    background: rgba(180,90,20,0.55);
    border-radius: 4px;
  }

  .head {
    position: absolute;
    bottom: 160px;
    left: 50%;
    transform: translateX(-50%);
    width: 62px;
    height: 62px;
    background: linear-gradient(180deg, #ffd29e, #ffb373);
    border-radius: 50%;
    z-index: 4;
  }
  .hair {
    position: absolute;
    top: -8px; left: 50%;
    transform: translateX(-50%);
    width: 66px; height: 30px;
    background: #2a1a3e;
    border-radius: 33px 33px 8px 8px;
  }
  .eye {
    position: absolute;
    top: 26px;
    width: 8px; height: 8px;
    background: #1a0d2e;
    border-radius: 50%;
  }
  .eye.left  { left: 15px; }
  .eye.right { right: 15px; }
  .mouth {
    position: absolute;
    bottom: 10px; left: 50%;
    transform: translateX(-50%);
    width: 22px; height: 10px;
    border-bottom: 3px solid #1a0d2e;
    border-radius: 0 0 12px 12px;
  }

  .arm {
    position: absolute;
    bottom: 105px;
    width: 22px;
    height: 75px;
    background: linear-gradient(180deg, #ffb14e, #ff8a3d);
    border-radius: 12px;
    transform-origin: top center;
    transition: transform 0.55s cubic-bezier(0.45, 0.05, 0.55, 0.95);
    z-index: 1;
    will-change: transform;
  }
  .arm.left  { left: 40px;  transform: rotate(-25deg); }
  .arm.right { right: 40px; transform: rotate(25deg); }
  .arm.up.left  { transform: rotate(-155deg); }
  .arm.up.right { transform: rotate(155deg); }
  .arm.tired {
    transition: transform 0.9s cubic-bezier(0.5, 0.9, 0.5, 1);
  }

  .hand {
    position: absolute;
    bottom: -6px; left: 50%;
    transform: translateX(-50%);
    width: 26px; height: 26px;
    background: #ffd29e;
    border-radius: 50%;
  }
  .dumbbell {
    position: absolute;
    bottom: -18px; left: 50%;
    transform: translateX(-50%);
    width: 44px; height: 10px;
    background: #555;
    border-radius: 5px;
  }
  .dumbbell::before, .dumbbell::after {
    content: '';
    position: absolute;
    top: -8px;
    width: 14px; height: 26px;
    background: linear-gradient(180deg, #888, #444);
    border-radius: 4px;
  }
  .dumbbell::before { left: -4px; }
  .dumbbell::after  { right: -4px; }

  .sweat {
    position: absolute;
    width: 6px; height: 6px;
    background: #7fd6ff;
    border-radius: 50%;
    opacity: 0;
    z-index: 5;
  }
  .sweat.drop {
    animation: sweatFall 0.7s ease-in forwards;
  }
  @keyframes sweatFall {
    0%   { opacity: 1; transform: translateY(0); }
    100% { opacity: 0; transform: translateY(40px); }
  }

  .click-btn {
    margin: 8px 0;
    font-size: 20px;
    font-weight: bold;
    padding: 18px 36px;
    border: none;
    border-radius: 20px;
    cursor: pointer;
    background: linear-gradient(135deg, #ff6b6b, #ff3d3d);
    color: white;
    box-shadow: 0 8px 0 #a02525, 0 10px 30px rgba(255,61,61,0.5);
    transition: all 0.08s;
    text-transform: uppercase;
    letter-spacing: 1px;
  }
  .click-btn:active {
    transform: translateY(6px);
    box-shadow: 0 2px 0 #a02525, 0 5px 15px rgba(255,61,61,0.5);
  }
  .click-btn.exhausted {
    background: linear-gradient(135deg, #777, #555);
    box-shadow: 0 8px 0 #333, 0 10px 30px rgba(0,0,0,0.4);
    cursor: not-allowed;
  }

  .upgrades {
    margin-top: 12px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    max-height: 180px;
    overflow-y: auto;
    padding: 5px;
  }
  .upgrade {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: rgba(255,255,255,0.07);
    border: 1px solid rgba(255,255,255,0.15);
    border-radius: 12px;
    padding: 12px 16px;
    cursor: pointer;
    transition: all 0.15s;
  }
  .upgrade:hover:not(.locked) {
    background: rgba(255,217,61,0.15);
    border-color: #ffd93d;
    transform: translateX(4px);
  }
  .upgrade.locked { opacity: 0.45; cursor: not-allowed; }
  .upgrade-info { text-align: left; }
  .upgrade-name { font-weight: bold; font-size: 15px; }
  .upgrade-desc { font-size: 11px; color: #aaa; margin-top: 2px; }
  .upgrade-price { font-weight: bold; color: #ffd93d; font-size: 15px; white-space: nowrap; }

  .float {
    position: absolute;
    font-size: 22px;
    font-weight: bold;
    color: #ffd93d;
    pointer-events: none;
    animation: floatUp 0.8s ease-out forwards;
    text-shadow: 0 0 10px #ff6b6b;
  }
  .float.weak {
    color: #aaa;
    font-size: 16px;
    text-shadow: none;
  }
  @keyframes floatUp {
    0%   { opacity: 1; transform: translateY(0) scale(1); }
    100% { opacity: 0; transform: translateY(-80px) scale(1.5); }
  }
  .level-badge {
    display: inline-block;
    margin-top: 4px;
    padding: 5px 15px;
    background: linear-gradient(90deg, #ff6b6b, #ffd93d);
    border-radius: 20px;
    font-size: 13px;
    color: #1a0d2e;
  }

  .reset-btn {
    margin-top: 12px;
    padding: 8px 18px;
    font-size: 12px;
    font-weight: bold;
    background: rgba(255,255,255,0.08);
    color: #ff6b6b;
    border: 1px solid rgba(255,107,107,0.4);
    border-radius: 10px;
    cursor: pointer;
    transition: all 0.15s;
  }
  .reset-btn:hover {
    background: rgba(255,107,107,0.2);
    border-color: #ff6b6b;
  }

  .save-toast {
    position: fixed;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%) translateY(80px);
    background: rgba(74, 222, 128, 0.95);
    color: #0d0517;
    padding: 10px 22px;
    border-radius: 12px;
    font-size: 13px;
    font-weight: bold;
    opacity: 0;
    transition: all 0.3s;
    pointer-events: none;
    z-index: 100;
  }
  .save-toast.show {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }
</style>
</head>
<body>
<div class="game">
  <h1>💪 КАЧОК-КЛИКЕР 💪</h1>

  <div class="stats">
    <div class="stat">Масца<b id="muscles">0</b></div>
    <div class="stat">За клик<b id="perClick">1</b></div>
  </div>

  <div class="fatigue-wrap">
    <div class="fatigue-label">
      <span>😮‍💨 Усталость</span>
      <b id="fatiguePct">0%</b>
    </div>
    <div class="fatigue-bar">
      <div class="fatigue-fill" id="fatigueFill"></div>
    </div>
    <div class="fatigue-status" id="fatigueStatus">Свеж и полон сил!</div>
  </div>

  <div class="stage" id="stage">
    <div class="muscle-ring" id="ring"></div>

    <div class="lifter" id="lifter">
      <div class="leg left"><div class="shoe"></div></div>
      <div class="leg right"><div class="shoe"></div></div>

      <div class="torso"></div>
      <div class="abs">
        <div></div><div></div><div></div><div></div><div></div><div></div>
      </div>

      <div class="head">
        <div class="hair"></div>
        <div class="eye left"></div>
        <div class="eye right"></div>
        <div class="mouth"></div>
      </div>

      <div class="arm left" id="armL">
        <div class="hand"></div>
        <div class="dumbbell"></div>
      </div>
      <div class="arm right" id="armR">
        <div class="hand"></div>
        <div class="dumbbell"></div>
      </div>

      <div class="sweat" id="sweat" style="top:20px; left:60px;"></div>
    </div>
  </div>

  <div class="level-badge" id="level">Уровень: Дрыщ</div>

  <button class="click-btn" id="clickBtn">ПОДНЯТЬ ГАНТЕЛИ</button>

  <div class="upgrades" id="upgrades"></div>

  <button class="reset-btn" id="resetBtn">🗑️ Сбросить прогресс</button>
</div>

<div class="save-toast" id="saveToast">💾 Прогресс сохранён!</div>

<script>
const SAVE_KEY = 'kachok_clicker_save_v1';

let muscles = 0;
let perClick = 1;

const MAX_FATIGUE = 100;
let fatigue = 0;
const FATIGUE_PER_CLICK = 8;
const RECOVERY_PER_SEC = 12;

const levels = [
  { name: "Дрыщ", at: 0 },
  { name: "Новичок", at: 50 },
  { name: "Качок", at: 200 },
  { name: "Терминатор", at: 500 },
  { name: "Шварценеггер", at: 1000 },
  { name: "БОГ МЫСЦОВ", at: 5000 }
];

const defaultUpgrades = [
  { name: "🥛 Протеин", desc: "+1 за клик", cost: 15, add: 1, owned: 0 },
  { name: "🏋️ Побольше гантель", desc: "+3 за клик", cost: 60, add: 3, owned: 0 },
  { name: "💉 Стероиды", desc: "+10 за клик", cost: 250, add: 10, owned: 0 },
  { name: "🔥 Претрешка", desc: "+30 за клик", cost: 1000, add: 30, owned: 0 },
  { name: "🧬 Мутант-сыворотка", desc: "+100 за клик", cost: 5000, add: 100, owned: 0 }
];

let upgrades = JSON.parse(JSON.stringify(defaultUpgrades));

const muscleEl = document.getElementById('muscles');
const perClickEl = document.getElementById('perClick');
const ringEl = document.getElementById('ring');
const clickBtn = document.getElementById('clickBtn');
const upgradesEl = document.getElementById('upgrades');
const levelEl = document.getElementById('level');
const stage = document.getElementById('stage');
const lifter = document.getElementById('lifter');
const armL = document.getElementById('armL');
const armR = document.getElementById('armR');
const sweat = document.getElementById('sweat');
const fatigueFill = document.getElementById('fatigueFill');
const fatiguePct = document.getElementById('fatiguePct');
const fatigueStatus = document.getElementById('fatigueStatus');
const resetBtn = document.getElementById('resetBtn');
const saveToast = document.getElementById('saveToast');

let repTimer = null;
let repPhase = 'idle';
let holdTimeout = null;

function startRep() {
  if (repPhase !== 'idle') return;

  const effort = 1 + (fatigue / MAX_FATIGUE) * 1.2;
  const liftTime = 550 * effort;
  const holdTime = 180;
  const lowerTime = 600 * effort;

  if (fatigue >= 60) {
    armL.classList.add('tired');
    armR.classList.add('tired');
  } else {
    armL.classList.remove('tired');
    armR.classList.remove('tired');
  }

  repPhase = 'lifting';
  armL.classList.add('up');
  armR.classList.add('up');
  lifter.classList.add('pump');

  holdTimeout = setTimeout(() => {
    repPhase = 'holding';
  }, liftTime);

  repTimer = setTimeout(() => {
    repPhase = 'lowering';
    armL.classList.remove('up');
    armR.classList.remove('up');
    lifter.classList.remove('pump');

    repTimer = setTimeout(() => {
      repPhase = 'idle';
    }, lowerTime);
  }, liftTime + holdTime);
}

function stopRep() {
  clearTimeout(repTimer);
  clearTimeout(holdTimeout);
  repPhase = 'idle';
  armL.classList.remove('up');
  armR.classList.remove('up');
  lifter.classList.remove('pump');
}

function saveGame() {
  const data = {
    muscles: muscles,
    perClick: perClick,
    upgrades: upgrades.map(u => ({ cost: u.cost, owned: u.owned })),
    savedAt: Date.now()
  };
  try {
    localStorage.setItem(SAVE_KEY, JSON.stringify(data));
  } catch (e) {
    console.warn('Не удалось сохранить:', e);
  }
}

function loadGame() {
  try {
    const raw = localStorage.getItem(SAVE_KEY);
    if (!raw) return false;
    const data = JSON.parse(raw);

    muscles = data.muscles || 0;
    perClick = data.perClick || 1;

    if (Array.isArray(data.upgrades)) {
      data.upgrades.forEach((saved, i) => {
        if (upgrades[i]) {
          upgrades[i].cost = saved.cost;
          upgrades[i].owned = saved.owned || 0;
        }
      });
    }

    if (data.savedAt) {
      const elapsedMs = Date.now() - data.savedAt;
      const elapsedSec = Math.floor(elapsedMs / 1000);
      if (elapsedSec > 5) {
        fatigue = 0;
        const offlineCap = 8 * 3600;
        const offlineSec = Math.min(elapsedSec, offlineCap);
        const offlineGain = Math.floor(offlineSec * 0.5);
        if (offlineGain > 0) {
          muscles += offlineGain;
          setTimeout(() => showOfflineToast(offlineGain, elapsedSec), 500);
        }
      }
    }
    return true;
  } catch (e) {
    console.warn('Не удалось загрузить:', e);
    return false;
  }
}

function showOfflineToast(gain, sec) {
  const hours = Math.floor(sec / 3600);
  const mins = Math.floor((sec % 3600) / 60);
  let t = '';
  if (hours > 0) t += hours + ' ч ';
  if (mins > 0) t += mins + ' мин ';
  if (!t) t = sec + ' сек';

  const toast = document.createElement('div');
  toast.className = 'save-toast show';
  toast.style.background = 'rgba(255,217,61,0.95)';
  toast.textContent = `💤 Пока тебя не было (${t}) — накачал +${gain} 💪`;
  document.body.appendChild(toast);
  setTimeout(() => {
    toast.classList.remove('show');
    setTimeout(() => toast.remove(), 300);
  }, 3500);
}

function showSaveToast() {
  saveToast.classList.add('show');
  setTimeout(() => saveToast.classList.remove('show'), 1200);
}

function resetGame() {
  if (!confirm('Точно сбросить весь прогресс? Это нельзя отменить!')) return;
  localStorage.removeItem(SAVE_KEY);
  muscles = 0;
  perClick = 1;
  fatigue = 0;
  upgrades = JSON.parse(JSON.stringify(defaultUpgrades));
  stopRep();
  updateUI();
  showSaveToast();
}

function updateFatigueUI() {
  const pct = Math.round(fatigue);
  fatigueFill.style.width = pct + '%';
  fatiguePct.textContent = pct + '%';

  if (pct >= 100) {
    fatigueFill.classList.add('tired');
    fatigueStatus.textContent = "😵 Полностью выжат! Отдыхай...";
    clickBtn.classList.add('exhausted');
    lifter.classList.add('tired-shake');
  } else {
    fatigueFill.classList.remove('tired');
    clickBtn.classList.remove('exhausted');
    lifter.classList.remove('tired-shake');

    if (pct >= 75) {
      fatigueStatus.textContent = "🥵 Тяжело дышит... медленно качается";
    } else if (pct >= 45) {
      fatigueStatus.textContent = "😓 Устал, но держится";
    } else if (pct >= 15) {
      fatigueStatus.textContent = "🙂 Разогревается";
    } else {
      fatigueStatus.textContent = "💪 Свеж и полон сил!";
    }
  }

  if (pct < 60) {
    armL.classList.remove('tired');
    armR.classList.remove('tired');
  }
}

function updateUI() {
  muscleEl.textContent = Math.floor(muscles);
  perClickEl.textContent = perClick;

  let next = levels.find(l => l.at > muscles);
  if (next) {
    let prevAt = 0;
    for (let i = levels.length - 1; i >= 0; i--) {
      if (levels[i].at <= muscles) { prevAt = levels[i].at; break; }
    }
    let pct = ((muscles - prevAt) / (next.at - prevAt)) * 100;
    ringEl.style.setProperty('--p', pct + '%');
  } else {
    ringEl.style.setProperty('--p', '100%');
  }

  let cur = levels[0];
  for (let l of levels) if (muscles >= l.at) cur = l;
  levelEl.textContent = "Уровень: " + cur.name;

  renderUpgrades();
  updateFatigueUI();
}

function renderUpgrades() {
  upgradesEl.innerHTML = '';
  upgrades.forEach(u => {
    const div = document.createElement('div');
    const canBuy = muscles >= u.cost;
    div.className = 'upgrade' + (canBuy ? '' : ' locked');
    div.innerHTML = `
      <div class="upgrade-info">
        <div class="upgrade-name">${u.name} ${u.owned > 0 ? '×'+u.owned : ''}</div>
        <div class="upgrade-desc">${u.desc}</div>
      </div>
      <div class="upgrade-price">${u.cost} 💪</div>
    `;
    if (canBuy) div.onclick = () => buyUpgrade(u);
    upgradesEl.appendChild(div);
  });
}

function buyUpgrade(u) {
  if (muscles < u.cost) return;
  muscles -= u.cost;
  perClick += u.add;
  u.owned++;
  u.cost = Math.floor(u.cost * 1.8);
  updateUI();
  saveGame();
}

function spawnFloat(text, weak) {
  const f = document.createElement('div');
  f.className = 'float' + (weak ? ' weak' : '');
  f.textContent = '+' + text;
  f.style.left = (100 + (Math.random()*60 - 30)) + 'px';
  f.style.top = '20px';
  stage.appendChild(f);
  setTimeout(() => f.remove(), 800);
}

function dropSweat() {
  sweat.classList.remove('drop');
  void sweat.offsetWidth;
  sweat.classList.add('drop');
}

function pump() {
  if (fatigue >= MAX_FATIGUE) {
    spawnFloat("😵", true);
    return;
  }

  let efficiency = 1 - (fatigue / MAX_FATIGUE) * 0.7;
  let gain = Math.max(1, Math.round(perClick * efficiency));

  muscles += gain;
  fatigue = Math.min(MAX_FATIGUE, fatigue + FATIGUE_PER_CLICK);

  spawnFloat(gain, efficiency < 0.6);
  dropSweat();
  startRep();

  updateUI();
  saveGame();
}

clickBtn.addEventListener('click', pump);
stage.addEventListener('click', pump);
resetBtn.addEventListener('click', resetGame);

setInterval(() => {
  if (fatigue > 0) {
    fatigue = Math.max(0, fatigue - RECOVERY_PER_SEC / 10);
    updateFatigueUI();
  }
}, 100);

setInterval(saveGame, 5000);

window.addEventListener('beforeunload', saveGame);

document.addEventListener('visibilitychange', () => {
  if (document.hidden) {
    saveGame();
    stopRep();
  }
});

loadGame();
updateUI();
</script>
</body>
</html>
