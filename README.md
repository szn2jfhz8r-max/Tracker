<!DOCTYPE html>
<html lang="ru" data-theme="light">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>Трекер здоровья 🌿</title>
<style>
  :root,
  html[data-theme="light"] {
    --bg-gradient: linear-gradient(135deg, #f6fbff 0%, #eaf4fb 50%, #dcecf7 100%);
    --card-bg: #ffffff;
    --card-border: #d6e6f2;
    --text-main: #1f2d3a;
    --text-muted: #6b8496;
    --input-bg: #f8fcff;
    --input-border: #cfe2f0;
    --record-bg: #f2f9fe;
    --stat-bg: #eef7fd;
    --accent: #8fc4e6;
    --accent-2: #4f91bd;
    --accent-text: #ffffff;
    --shadow: 0 8px 32px rgba(120, 170, 210, 0.18);
    --danger: #d9736a;
    --danger-bg: rgba(217, 115, 106, 0.12);
    --danger-border: rgba(217, 115, 106, 0.35);
    --water: #5aa9d6;
    --water-bg: rgba(90, 169, 214, 0.12);
    --food: #e0a96d;
    --food-bg: rgba(224, 169, 109, 0.14);
    --stress: #b98bd0;
    --stress-bg: rgba(185, 139, 208, 0.14);
    --sleep: #6f9fd0;
    --sleep-bg: rgba(111, 159, 208, 0.14);
    --sugar: #c47a94;
    --sugar-bg: rgba(196, 122, 148, 0.14);
    --tip-bg: #f0f8fe;
    --advice-bg: #eaf6ff;
    --advice-border: #9fcbe8;
  }

  html[data-theme="dark"] {
    --bg-gradient: #000000;
    --card-bg: #0a0a0a;
    --card-border: #1f1f1f;
    --text-main: #e6e6e6;
    --text-muted: #7a7a7a;
    --input-bg: #111111;
    --input-border: #2a2a2a;
    --record-bg: #0f0f0f;
    --stat-bg: #0d0d0d;
    --accent: #9fc7e0;
    --accent-2: #5f9cc4;
    --accent-text: #000000;
    --shadow: 0 8px 32px rgba(0, 0, 0, 0.9);
    --danger: #e07a5f;
    --danger-bg: rgba(224, 122, 95, 0.12);
    --danger-border: rgba(224, 122, 95, 0.35);
    --water: #5aa9d6;
    --water-bg: rgba(90, 169, 214, 0.12);
    --food: #c79a63;
    --food-bg: rgba(199, 154, 99, 0.12);
    --stress: #a97cc0;
    --stress-bg: rgba(169, 124, 192, 0.12);
    --sleep: #7fa8d4;
    --sleep-bg: rgba(127, 168, 212, 0.12);
    --sugar: #b87a90;
    --sugar-bg: rgba(184, 122, 144, 0.12);
    --tip-bg: #0d0d0d;
    --advice-bg: #0f1a22;
    --advice-border: #2a4a5f;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  html, body { width: 100%; overflow-x: hidden; }

  body {
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    background: var(--bg-gradient);
    min-height: 100vh;
    min-height: 100dvh;
    color: var(--text-main);
    padding: 14px 12px calc(24px + env(safe-area-inset-bottom));
    transition: background 0.4s ease, color 0.4s ease;
    font-size: 16px;
  }

  #confettiCanvas {
    position: fixed; top: 0; left: 0; width: 100%; height: 100%;
    pointer-events: none; z-index: 2000;
  }

  .container { max-width: 560px; margin: 0 auto; width: 100%; }

  header { text-align: center; margin-bottom: 14px; padding: 8px 56px 4px; position: relative; }
  header h1 { font-size: 1.6rem; color: var(--accent-2); margin-bottom: 4px; letter-spacing: 0.3px; line-height: 1.2; }
  header p { color: var(--text-muted); font-size: 0.82rem; }

  .theme-toggle {
    position: absolute; top: 4px; right: 0;
    width: 44px; height: 44px; border-radius: 50%;
    background: var(--card-bg); border: 1px solid var(--card-border);
    color: var(--text-main); font-size: 1.15rem; cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    transition: transform 0.3s, background 0.3s; box-shadow: var(--shadow);
    opacity: 0.8;
  }
  .theme-toggle:active { transform: scale(0.92); }

  .card {
    background: var(--card-bg); border: 1px solid var(--card-border);
    border-radius: 16px; padding: 16px; margin-bottom: 14px;
    box-shadow: var(--shadow); transition: background 0.4s, border-color 0.4s;
  }
  .card h2 {
    font-size: 1.05rem; margin-bottom: 14px; color: var(--accent-2);
    display: flex; align-items: center; gap: 8px;
  }

  .form-grid { display: grid; grid-template-columns: 1fr; gap: 12px; margin-bottom: 14px; }
  .field label { display: block; font-size: 0.82rem; color: var(--text-muted); margin-bottom: 6px; font-weight: 500; }
  .field input, .field select {
    width: 100%; padding: 13px 14px; background: var(--input-bg);
    border: 1px solid var(--input-border); border-radius: 12px;
    color: var(--text-main); font-size: 1rem;
    transition: border-color 0.2s, background 0.3s;
    font-family: inherit; min-height: 48px;
  }
  .field input:focus, .field select:focus { outline: none; border-color: var(--accent); }
  .field input::placeholder { color: var(--text-muted); opacity: 0.7; }

  html[data-theme="light"] .field input[type="date"]::-webkit-calendar-picker-indicator,
  html[data-theme="light"] .field input[type="time"]::-webkit-calendar-picker-indicator { filter: none; cursor: pointer; }
  html[data-theme="dark"] .field input[type="date"]::-webkit-calendar-picker-indicator,
  html[data-theme="dark"] .field input[type="time"]::-webkit-calendar-picker-indicator { filter: invert(1); cursor: pointer; }

  .btn {
    background: rgba(79, 145, 189, 0.55);
    border: 1px solid rgba(79, 145, 189, 0.75);
    padding: 14px 24px; border-radius: 12px;
    color: var(--accent-text); font-size: 1rem; font-weight: 600;
    cursor: pointer; transition: transform 0.15s, box-shadow 0.15s, background 0.2s;
    width: 100%; min-height: 50px; font-family: inherit;
  }
  html[data-theme="light"] .btn { color: #fff; }
  .btn:hover { background: rgba(79, 145, 189, 0.75); }
  .btn:active { transform: scale(0.98); background: rgba(79, 145, 189, 0.9); }

  .btn-ghost {
    background: rgba(79, 145, 189, 0.12);
    border: 1px solid rgba(79, 145, 189, 0.4);
    color: var(--text-main); padding: 12px 16px; border-radius: 12px;
    cursor: pointer; font-size: 0.88rem;
    transition: background 0.2s, border-color 0.2s;
    font-family: inherit; min-height: 44px; width: 100%;
  }
  .btn-ghost:hover { background: rgba(79, 145, 189, 0.25); }
  .btn-ghost:active { background: rgba(79, 145, 189, 0.4); }

  .btn-danger {
    background: rgba(217, 115, 106, 0.15);
    border: 1px solid rgba(217, 115, 106, 0.45);
    color: var(--danger); padding: 12px 16px; border-radius: 12px;
    cursor: pointer; font-size: 0.88rem;
    transition: background 0.2s;
    font-family: inherit; min-height: 44px; width: 100%;
  }
  .btn-danger:hover { background: rgba(217, 115, 106, 0.3); }
  .btn-danger:active { background: rgba(217, 115, 106, 0.45); }

  .tracker-tabs {
    display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 14px;
    background: var(--card-bg); padding: 8px; border-radius: 16px;
    border: 1px solid var(--card-border); box-shadow: var(--shadow);
  }
  .tracker-tab {
    padding: 12px 8px; border: none;
    background: rgba(79, 145, 189, 0.1);
    color: var(--text-muted); border-radius: 12px; cursor: pointer;
    font-weight: 600; font-size: 0.88rem; transition: all 0.2s; font-family: inherit;
    display: flex; flex-direction: column; align-items: center; gap: 4px;
    min-height: 64px; justify-content: center;
  }
  .tracker-tab .icon { font-size: 1.3rem; }
  .tracker-tab:hover { background: rgba(79, 145, 189, 0.2); }
  .tracker-tab:active { background: rgba(79, 145, 189, 0.3); }
  .tracker-tab.active { background: rgba(79, 145, 189, 0.65); color: #fff; }
  html[data-theme="dark"] .tracker-tab.active { color: #000; }

  .tracker-panel { display: none; }
  .tracker-panel.active { display: block; }

  .chart { display: flex; align-items: flex-end; gap: 4px; height: 150px; padding-top: 20px; }
  .bar-wrap { flex: 1; display: flex; flex-direction: column; align-items: center; height: 100%; justify-content: flex-end; min-width: 0; }
  .bar {
    width: 100%; max-width: 34px; background: linear-gradient(180deg, var(--accent), var(--accent-2));
    border-radius: 5px 5px 0 0; min-height: 4px; position: relative; transition: height 0.5s ease;
  }
  .bar.water { background: linear-gradient(180deg, var(--water), #3d7fa6); }
  .bar.food { background: linear-gradient(180deg, var(--food), #b8823f); }
  .bar.stress { background: linear-gradient(180deg, var(--stress), #8f63a8); }
  .bar.sugar { background: linear-gradient(180deg, var(--sugar), #9a5a73); }
  .bar .bar-value {
    position: absolute; top: -18px; left: 50%; transform: translateX(-50%);
    font-size: 0.68rem; color: var(--accent-2); font-weight: 700; white-space: nowrap;
  }
  .bar-label { font-size: 0.65rem; color: var(--text-muted); margin-top: 5px; white-space: nowrap; }

  .records { display: flex; flex-direction: column; gap: 8px; }
  .record {
    display: flex; align-items: center; gap: 10px; padding: 12px;
    background: var(--record-bg); border-radius: 12px;
    border-left: 3px solid var(--accent-2); transition: background 0.4s;
  }
  .record.water { border-left-color: var(--water); }
  .record.food { border-left-color: var(--food); }
  .record.stress { border-left-color: var(--stress); }
  .record.sleep { border-left-color: var(--sleep); }
  .record.sugar { border-left-color: var(--sugar); }

  .record-info { display: flex; flex-direction: column; gap: 3px; flex: 1; min-width: 0; }
  .record-date { font-weight: 600; font-size: 0.92rem; }
  .record-details { font-size: 0.78rem; color: var(--text-muted); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }

  .record-value { font-size: 0.98rem; font-weight: 700; color: var(--accent-2); white-space: nowrap; flex-shrink: 0; }
  .record.water .record-value { color: var(--water); }
  .record.food .record-value { color: var(--food); }
  .record.stress .record-value { color: var(--stress); }
  .record.sugar .record-value { color: var(--sugar); }

  .delete-btn {
    background: var(--danger-bg); border: 1px solid var(--danger-border);
    color: var(--danger); width: 38px; height: 38px; border-radius: 10px;
    cursor: pointer; font-size: 0.95rem; display: flex; align-items: center;
    justify-content: center; transition: background 0.2s; font-family: inherit; flex-shrink: 0;
    opacity: 0.85;
  }
  .delete-btn:active { background: var(--danger-border); }

  .empty { text-align: center; color: var(--text-muted); padding: 24px 12px; font-size: 0.9rem; }

  .toast {
    position: fixed; bottom: calc(20px + env(safe-area-inset-bottom)); left: 50%;
    transform: translateX(-50%) translateY(120px);
    background: rgba(79, 145, 189, 0.85);
    color: #fff; padding: 12px 22px; border-radius: 12px; font-weight: 600;
    font-size: 0.92rem; box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
    transition: transform 0.3s ease; z-index: 3000; max-width: calc(100vw - 32px); text-align: center;
  }
  html[data-theme="dark"] .toast { color: #000; }
  .toast.show { transform: translateX(-50%) translateY(0); }

  .tools-row { display: flex; flex-direction: column; gap: 10px; margin-top: 14px; }

  .water-quick { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-top: 4px; }
  .water-btn {
    padding: 14px 6px;
    background: rgba(90, 169, 214, 0.18);
    border: 1px solid rgba(90, 169, 214, 0.55);
    color: var(--water); border-radius: 12px; cursor: pointer; font-weight: 600;
    font-size: 0.85rem; transition: all 0.2s; font-family: inherit;
    display: flex; flex-direction: column; align-items: center; gap: 3px;
    min-height: 68px; justify-content: center;
  }
  .water-btn:hover { background: rgba(90, 169, 214, 0.3); }
  .water-btn:active { background: rgba(90, 169, 214, 0.55); color: #fff; transform: scale(0.96); }
  .water-btn .big { font-size: 1rem; }
  .water-btn .small { font-size: 0.7rem; opacity: 0.8; }

  .water-progress {
    margin-top: 14px; padding: 14px; background: var(--water-bg);
    border-radius: 12px; border: 1px solid var(--water);
  }
  .water-progress .top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; font-size: 0.85rem; gap: 8px; }
  .water-progress .top strong { color: var(--water); font-size: 1rem; }
  .progress-bar { width: 100%; height: 10px; background: var(--input-bg); border-radius: 5px; overflow: hidden; }
  .progress-fill { height: 100%; background: var(--water); border-radius: 5px; transition: width 0.4s ease; }

  .sugar-status {
    margin-top: 14px; padding: 14px; border-radius: 12px;
    background: var(--sugar-bg); border: 1px solid var(--sugar);
    font-size: 0.88rem; display: flex; justify-content: space-between; align-items: center; gap: 8px;
  }
  .sugar-status strong { font-size: 1.05rem; color: var(--sugar); }

  #adviceBox {
    position: fixed;
    left: 50%;
    bottom: calc(20px + env(safe-area-inset-bottom));
    transform: translateX(-50%) translateY(160%);
    width: calc(100vw - 28px);
    max-width: 520px;
    background: var(--advice-bg);
    border: 1px solid var(--advice-border);
    border-radius: 16px;
    padding: 14px 16px;
    box-shadow: 0 12px 40px rgba(40, 90, 130, 0.28);
    z-index: 4000;
    transition: transform 0.35s ease;
    display: flex;
    gap: 12px;
    align-items: flex-start;
  }
  #adviceBox.show { transform: translateX(-50%) translateY(0); }
  #adviceBox .advice-icon { font-size: 1.4rem; line-height: 1; flex-shrink: 0; margin-top: 1px; }
  #adviceBox .advice-body { flex: 1; min-width: 0; }
  #adviceBox .advice-title { font-size: 0.82rem; font-weight: 700; color: var(--accent-2); margin-bottom: 3px; }
  #adviceBox .advice-text { font-size: 0.88rem; line-height: 1.45; color: var(--text-main); }
  #adviceBox .advice-close {
    flex-shrink: 0; width: 30px; height: 30px; border-radius: 50%;
    border: 1px solid var(--advice-border); background: transparent;
    color: var(--text-muted); cursor: pointer; font-size: 0.9rem;
    display: flex; align-items: center; justify-content: center;
  }
  #adviceBox .advice-close:active { background: rgba(79,145,189,0.15); }

  .tips-cat { margin-bottom: 18px; }
  .tips-cat:last-child { margin-bottom: 0; }
  .tips-cat-header {
    display: flex; align-items: center; gap: 8px;
    font-size: 0.95rem; font-weight: 700; color: var(--accent-2);
    margin-bottom: 10px; padding-bottom: 8px;
    border-bottom: 1px solid var(--card-border);
  }
  .tips-cat-header .badge {
    font-size: 0.7rem; font-weight: 600; padding: 3px 8px; border-radius: 999px;
    background: rgba(79, 145, 189, 0.65); color: #fff;
  }
  html[data-theme="dark"] .tips-cat-header .badge { color: #000; }
  .tips-cat-header .badge.t1 { background: rgba(185, 139, 208, 0.75); }
  .tips-cat-header .badge.t2 { background: rgba(90, 169, 214, 0.75); }

  .tips-list { display: flex; flex-direction: column; gap: 8px; }
  .tip {
    background: var(--tip-bg); border-radius: 12px; padding: 12px 14px;
    font-size: 0.86rem; line-height: 1.45; border-left: 3px solid var(--accent-2);
  }
  .tip.t1 { border-left-color: var(--stress); }
  .tip.t2 { border-left-color: var(--water); }

  @media (min-width: 640px) {
    body { padding: 20px; }
    .container { max-width: 720px; }
    header h1 { font-size: 2rem; }
    .form-grid { grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); }
    .tracker-tabs { grid-template-columns: repeat(3, 1fr); }
    .tools-row { flex-direction: row; }
    .btn-ghost, .btn-danger { width: auto; }
    .chart { height: 180px; }
    .bar { max-width: 50px; }
  }
</style>
</head>
<body>

<canvas id="confettiCanvas"></canvas>

<div class="container">
  <header>
    <h1>🌿 Трекер здоровья</h1>
    <p>Заботьтесь о себе каждый день</p>
    <button class="theme-toggle" id="themeToggle" onclick="toggleTheme()" title="Сменить тему">🌙</button>
  </header>

  <div class="tracker-tabs">
    <button class="tracker-tab active" data-tab="water" onclick="switchTab('water')">
      <span class="icon">💧</span> Вода
    </button>
    <button class="tracker-tab" data-tab="food" onclick="switchTab('food')">
      <span class="icon">🍎</span> Еда
    </button>
    <button class="tracker-tab" data-tab="sleep" onclick="switchTab('sleep')">
      <span class="icon">😴</span> Сон
    </button>
    <button class="tracker-tab" data-tab="stress" onclick="switchTab('stress')">
      <span class="icon">🧘</span> Стресс
    </button>
    <button class="tracker-tab" data-tab="sugar" onclick="switchTab('sugar')">
      <span class="icon">🩸</span> Сахар
    </button>
    <button class="tracker-tab" data-tab="tips" onclick="switchTab('tips')">
      <span class="icon">💡</span> Советы
    </button>
  </div>

  <div class="tracker-panel active" id="panel-water">
    <div class="card">
      <h2>💧 Вода</h2>
      <div class="water-quick">
        <button class="water-btn" onclick="quickWater(200)"><span class="big">+200</span><span class="small">стакан</span></button>
        <button class="water-btn" onclick="quickWater(300)"><span class="big">+300</span><span class="small">кружка</span></button>
        <button class="water-btn" onclick="quickWater(500)"><span class="big">+500</span><span class="small">бутылка</span></button>
      </div>
      <div class="water-progress">
        <div class="top"><span>Сегодня выпито</span><strong><span id="waterToday">0</span> / 2000 мл</strong></div>
        <div class="progress-bar"><div class="progress-fill" id="waterProgress" style="width:0%"></div></div>
      </div>
      <div class="form-grid" style="margin-top:16px">
        <div class="field"><label>Дата</label><input type="date" id="waterDate"></div>
        <div class="field"><label>Количество (мл)</label><input type="number" id="waterAmount" placeholder="250" min="1" inputmode="numeric"></div>
      </div>
      <button class="btn" onclick="addWater()">Добавить</button>
    </div>
    <div class="card"><h2>📊 За 7 дней</h2><div class="chart" id="chart-water"></div></div>
    <div class="card">
      <h2>📋 Записи</h2>
      <div class="records" id="records-water"></div>
      <div class="tools-row"><button class="btn-ghost" onclick="clearType('water')">Очистить воду</button></div>
    </div>
  </div>

  <div class="tracker-panel" id="panel-food">
    <div class="card">
      <h2>🍎 Еда</h2>
      <div class="form-grid">
        <div class="field"><label>Дата</label><input type="date" id="foodDate"></div>
        <div class="field"><label>Приём пищи</label>
          <select id="foodMeal"><option>Завтрак</option><option>Обед</option><option>Ужин</option><option>Перекус</option></select>
        </div>
        <div class="field"><label>Калории</label><input type="number" id="foodCalories" placeholder="450" min="0" inputmode="numeric"></div>
        <div class="field"><label>Описание</label><input type="text" id="foodDesc" placeholder="Овсянка с ягодами"></div>
      </div>
      <button class="btn" onclick="addFood()">Добавить</button>
    </div>
    <div class="card"><h2>📊 Калории за 7 дней</h2><div class="chart" id="chart-food"></div></div>
    <div class="card">
      <h2>📋 Записи</h2>
      <div class="records" id="records-food"></div>
      <div class="tools-row"><button class="btn-ghost" onclick="clearType('food')">Очистить еду</button></div>
    </div>
  </div>

  <div class="tracker-panel" id="panel-sleep">
    <div class="card">
      <h2>😴 Сон</h2>
      <div class="form-grid">
        <div class="field"><label>Дата</label><input type="date" id="sleepDate"></div>
        <div class="field"><label>Часов сна</label><input type="number" id="sleepHours" placeholder="7.5" step="0.5" min="0" max="24" inputmode="decimal"></div>
        <div class="field"><label>Качество (1–10)</label><input type="number" id="sleepQuality" placeholder="8" min="1" max="10" inputmode="numeric"></div>
      </div>
      <button class="btn" onclick="addSleep()">Добавить</button>
    </div>
    <div class="card"><h2>📊 Часы сна за 7 дней</h2><div class="chart" id="chart-sleep"></div></div>
    <div class="card">
      <h2>📋 Записи</h2>
      <div class="records" id="records-sleep"></div>
      <div class="tools-row"><button class="btn-ghost" onclick="clearType('sleep')">Очистить сон</button></div>
    </div>
  </div>

  <div class="tracker-panel" id="panel-stress">
    <div class="card">
      <h2>🧘 Стресс</h2>
      <div class="form-grid">
        <div class="field"><label>Дата</label><input type="date" id="stressDate"></div>
        <div class="field"><label>Уровень (1–10)</label><input type="number" id="stressLevel" placeholder="4" min="1" max="10" inputmode="numeric"></div>
        <div class="field"><label>Заметка</label><input type="text" id="stressNote" placeholder="Что случилось?"></div>
      </div>
      <button class="btn" onclick="addStress()">Добавить</button>
    </div>
    <div class="card"><h2>📊 Уровень стресса за 7 дней</h2><div class="chart" id="chart-stress"></div></div>
    <div class="card">
      <h2>📋 Записи</h2>
      <div class="records" id="records-stress"></div>
      <div class="tools-row"><button class="btn-ghost" onclick="clearType('stress')">Очистить стресс</button></div>
    </div>
  </div>

  <div class="tracker-panel" id="panel-sugar">
    <div class="card">
      <h2>🩸 Сахар в крови</h2>
      <div class="form-grid">
        <div class="field"><label>Дата</label><input type="date" id="sugarDate"></div>
        <div class="field"><label>Время</label><input type="time" id="sugarTime"></div>
        <div class="field"><label>Показатель (ммоль/л)</label><input type="number" id="sugarValue" placeholder="5.6" step="0.1" min="0" inputmode="decimal"></div>
        <div class="field"><label>Когда</label>
          <select id="sugarWhen">
            <option>Натощак</option>
            <option>До еды</option>
            <option>Через 2 часа после еды</option>
            <option>На ночь</option>
            <option>Ночью</option>
          </select>
        </div>
        <div class="field"><label>Заметка</label><input type="text" id="sugarNote" placeholder="Самочувствие, инсулин и т.п."></div>
      </div>
      <button class="btn" onclick="addSugar()">Добавить</button>
      <div class="sugar-status" id="sugarStatus">
        <span>Последний показатель</span>
        <strong id="sugarLast">—</strong>
      </div>
    </div>
    <div class="card"><h2>📊 Сахар за 7 дней</h2><div class="chart" id="chart-sugar"></div></div>
    <div class="card">
      <h2>📋 Записи</h2>
      <div class="records" id="records-sugar"></div>
      <div class="tools-row"><button class="btn-ghost" onclick="clearType('sugar')">Очистить сахар</button></div>
    </div>
  </div>

  <div class="tracker-panel" id="panel-tips">
    <div class="card">
      <h2>💡 Советы для диабетиков</h2>

      <div class="tips-cat">
        <div class="tips-cat-header">
          <span>Общее для всех типов</span>
          <span class="badge">Общее</span>
        </div>
        <div class="tips-list">
          <div class="tip">Регулярно измеряйте сахар и записывайте результаты — это помогает врачу подобрать терапию.</div>
          <div class="tip">Пейте достаточно воды и ограничьте сладкие напитки.</div>
          <div class="tip">Ухаживайте за ногами: осматривайте кожу, носите удобную обувь.</div>
          <div class="tip">Посещайте офтальмолога и эндокринолога не реже 1–2 раз в год.</div>
          <div class="tip">При сильной жажде, слабости, тошноте или запахе ацетона — срочно обратитесь к врачу.</div>
          <div class="tip">Ведите дневник питания и сахара — это лучший способ заметить закономерности.</div>
          <div class="tip">Спите 7–8 часов: недосып повышает уровень сахара.</div>
          <div class="tip">Контролируйте стресс — он тоже влияет на гликемию.</div>
        </div>
      </div>

      <div class="tips-cat">
        <div class="tips-cat-header">
          <span>Диабет 1 типа</span>
          <span class="badge t1">Тип 1</span>
        </div>
        <div class="tips-list">
          <div class="tip t1">Не пропускайте инъекции инсулина и следите за сроками годности препаратов и расходников.</div>
          <div class="tip t1">Носите с собой быстрые углеводы (сок, таблетки глюкозы) на случай гипогликемии.</div>
          <div class="tip t1">Проверяйте сахар перед сном и перед физической нагрузкой.</div>
          <div class="tip t1">Считайте хлебные единицы (ХЕ) и подбирайте дозу инсулина под приём пищи.</div>
          <div class="tip t1">Меняйте места инъекций, чтобы избежать липодистрофии.</div>
          <div class="tip t1">При физической нагрузке заранее снижайте дозу инсулина по согласованию с врачом.</div>
          <div class="tip t1">Носите с собой глюкагон и документ о диагнозе.</div>
          <div class="tip t1">Проверяйте кетоны при сахаре выше 14 ммоль/л.</div>
        </div>
      </div>

      <div class="tips-cat">
        <div class="tips-cat-header">
          <span>Диабет 2 типа</span>
          <span class="badge t2">Тип 2</span>
        </div>
        <div class="tips-list">
          <div class="tip t2">Соблюдайте диету с низким гликемическим индексом и контролируйте размер порций.</div>
          <div class="tip t2">Регулярная физическая активность (30 минут в день) повышает чувствительность к инсулину.</div>
          <div class="tip t2">Принимайте сахароснижающие препараты строго по назначению врача.</div>
          <div class="tip t2">Следите за весом — даже снижение на 5–10% заметно улучшает контроль сахара.</div>
          <div class="tip t2">Ограничьте быстрые углеводы: сладости, выпечку, сладкие напитки.</div>
          <div class="tip t2">Ешьте больше овощей, бобовых и цельнозерновых продуктов.</div>
          <div class="tip t2">Измеряйте сахар натощак и через 2 часа после еды, чтобы оценить эффект еды.</div>
          <div class="tip t2">Не пропускайте плановые осмотры — диабет 2 типа часто протекает незаметно.</div>
        </div>
      </div>

    </div>
  </div>

  <div class="card">
    <h2>⚙️ Данные</h2>
    <div class="tools-row"><button class="btn-danger" onclick="clearAll()">Удалить все данные</button></div>
  </div>
</div>

<div class="toast" id="toast"></div>

<div id="adviceBox">
  <div class="advice-icon" id="adviceIcon">💡</div>
  <div class="advice-body">
    <div class="advice-title" id="adviceTitle">Совет</div>
    <div class="advice-text" id="adviceText"></div>
  </div>
  <button class="advice-close" onclick="hideAdvice()">✕</button>
</div>

<script>
  var LS_DATA = 'health_data_v1';
  var LS_THEME = 'health_theme';

  // ================= БЕЗОПАСНОЕ ХРАНИЛИЩЕ =================
  var memoryStore = {};
  var storageAvailable = false;

  function initStorage() {
    try {
      var testKey = '__health_test__';
      window.localStorage.setItem(testKey, '1');
      window.localStorage.removeItem(testKey);
      storageAvailable = true;
    } catch (e) {
      storageAvailable = false;
    }
  }
  initStorage();

  function storageGet(key) {
    if (storageAvailable) {
      try { return window.localStorage.getItem(key); } catch (e) {}
    }
    return Object.prototype.hasOwnProperty.call(memoryStore, key) ? memoryStore[key] : null;
  }

  function storageSet(key, value) {
    if (storageAvailable) {
      try {
        window.localStorage.setItem(key, value);
        return true;
      } catch (e) {}
    }
    memoryStore[key] = value;
    return false;
  }

  // ================= КОНФЕТТИ + КОТЯТА =================
  var confettiCanvas = document.getElementById('confettiCanvas');
  var confettiCtx = confettiCanvas.getContext('2d');
  var confettiParticles = [];
  var confettiAnim = null;
  var confettiDpr = window.devicePixelRatio || 1;

  function resizeConfetti() {
    confettiCanvas.width = window.innerWidth * confettiDpr;
    confettiCanvas.height = window.innerHeight * confettiDpr;
    confettiCanvas.style.width = window.innerWidth + 'px';
    confettiCanvas.style.height = window.innerHeight + 'px';
    confettiCtx.setTransform(confettiDpr, 0, 0, confettiDpr, 0, 0);
  }
  resizeConfetti();
  window.addEventListener('resize', resizeConfetti);

  var CONFETTI_COLORS = ['#5aa9d6', '#4f91bd', '#8fc4e6', '#6bb6de', '#3d7fa6'];

  function spawnConfetti(x, y) {
    var count = 14;
    for (var i = 0; i < count; i++) {
      var angle = Math.random() * Math.PI * 2;
      var speed = 2 + Math.random() * 4;
      confettiParticles.push({
        type: 'confetti', x: x, y: y,
        vx: Math.cos(angle) * speed,
        vy: Math.sin(angle) * speed - 2,
        size: 4 + Math.random() * 4,
        color: CONFETTI_COLORS[Math.floor(Math.random() * CONFETTI_COLORS.length)],
        rotation: Math.random() * Math.PI * 2,
        rotSpeed: (Math.random() - 0.5) * 0.3,
        life: 1
      });
    }
    var catCount = 4;
    for (var c = 0; c < catCount; c++) {
      var catAngle = Math.random() * Math.PI * 2;
      var catSpeed = 2 + Math.random() * 3;
      confettiParticles.push({
        type: 'cat', x: x, y: y,
        vx: Math.cos(catAngle) * catSpeed,
        vy: Math.sin(catAngle) * catSpeed - 3,
        size: 12 + Math.random() * 6,
        color: CONFETTI_COLORS[Math.floor(Math.random() * CONFETTI_COLORS.length)],
        rotation: (Math.random() - 0.5) * 0.5,
        rotSpeed: (Math.random() - 0.5) * 0.12,
        life: 1
      });
    }
    if (!confettiAnim) confettiAnim = requestAnimationFrame(updateConfetti);
  }

  function drawCat(ctx, p) {
    var s = p.size;
    ctx.strokeStyle = p.color;
    ctx.lineWidth = Math.max(1.5, s * 0.16);
    ctx.lineCap = 'round';
    ctx.beginPath();
    ctx.moveTo(s * 0.45, s * 0.15);
    ctx.quadraticCurveTo(s * 0.95, s * 0.05, s * 0.85, -s * 0.45);
    ctx.stroke();

    ctx.fillStyle = p.color;
    ctx.beginPath();
    ctx.ellipse(0, s * 0.25, s * 0.55, s * 0.45, 0, 0, Math.PI * 2);
    ctx.fill();

    ctx.beginPath();
    ctx.arc(0, -s * 0.25, s * 0.5, 0, Math.PI * 2);
    ctx.fill();

    ctx.beginPath();
    ctx.moveTo(-s * 0.5, -s * 0.55);
    ctx.lineTo(-s * 0.25, -s * 0.95);
    ctx.lineTo(-s * 0.1, -s * 0.6);
    ctx.closePath();
    ctx.fill();

    ctx.beginPath();
    ctx.moveTo(s * 0.5, -s * 0.55);
    ctx.lineTo(s * 0.25, -s * 0.95);
    ctx.lineTo(s * 0.1, -s * 0.6);
    ctx.closePath();
    ctx.fill();

    ctx.fillStyle = 'rgba(255,255,255,0.45)';
    ctx.beginPath();
    ctx.moveTo(-s * 0.42, -s * 0.58);
    ctx.lineTo(-s * 0.26, -s * 0.82);
    ctx.lineTo(-s * 0.16, -s * 0.62);
    ctx.closePath();
    ctx.fill();

    ctx.beginPath();
    ctx.moveTo(s * 0.42, -s * 0.58);
    ctx.lineTo(s * 0.26, -s * 0.82);
    ctx.lineTo(s * 0.16, -s * 0.62);
    ctx.closePath();
    ctx.fill();

    ctx.fillStyle = '#1f2d3a';
    ctx.beginPath();
    ctx.arc(-s * 0.18, -s * 0.25, s * 0.07, 0, Math.PI * 2);
    ctx.fill();
    ctx.beginPath();
    ctx.arc(s * 0.18, -s * 0.25, s * 0.07, 0, Math.PI * 2);
    ctx.fill();

    ctx.fillStyle = '#ffffff';
    ctx.beginPath();
    ctx.arc(0, -s * 0.1, s * 0.06, 0, Math.PI * 2);
    ctx.fill();

    ctx.strokeStyle = 'rgba(255,255,255,0.7)';
    ctx.lineWidth = Math.max(1, s * 0.04);
    ctx.beginPath();
    ctx.moveTo(-s * 0.25, -s * 0.08);
    ctx.lineTo(-s * 0.6, -s * 0.15);
    ctx.moveTo(-s * 0.25, -s * 0.02);
    ctx.lineTo(-s * 0.6, 0.02 * s);
    ctx.moveTo(s * 0.25, -s * 0.08);
    ctx.lineTo(s * 0.6, -s * 0.15);
    ctx.moveTo(s * 0.25, -s * 0.02);
    ctx.lineTo(s * 0.6, 0.02 * s);
    ctx.stroke();
  }

  function updateConfetti() {
    confettiCtx.clearRect(0, 0, window.innerWidth, window.innerHeight);
    for (var i = confettiParticles.length - 1; i >= 0; i--) {
      var p = confettiParticles[i];
      p.vy += p.type === 'cat' ? 0.12 : 0.15;
      p.x += p.vx;
      p.y += p.vy;
      p.vx *= 0.99;
      p.rotation += p.rotSpeed;
      p.life -= p.type === 'cat' ? 0.01 : 0.015;
      if (p.life <= 0 || p.y > window.innerHeight + 30) {
        confettiParticles.splice(i, 1);
        continue;
      }
      confettiCtx.save();
      confettiCtx.globalAlpha = Math.max(0, p.life);
      confettiCtx.translate(p.x, p.y);
      confettiCtx.rotate(p.rotation);
      if (p.type === 'cat') {
        drawCat(confettiCtx, p);
      } else {
        confettiCtx.fillStyle = p.color;
        confettiCtx.fillRect(-p.size / 2, -p.size / 2, p.size, p.size * 0.6);
      }
      confettiCtx.restore();
    }
    if (confettiParticles.length > 0) {
      confettiAnim = requestAnimationFrame(updateConfetti);
    } else {
      confettiAnim = null;
      confettiCtx.clearRect(0, 0, window.innerWidth, window.innerHeight);
    }
  }

  document.addEventListener('pointerdown', function (e) {
    spawnConfetti(e.clientX, e.clientY);
  });

  // ================= ДАННЫЕ =================
  function emptyData() {
    return { water: [], food: [], sleep: [], stress: [], sugar: [] };
  }

  function loadData() {
    try {
      var raw = storageGet(LS_DATA);
      if (!raw) return emptyData();
      var d = JSON.parse(raw) || {};
      return {
        water: Array.isArray(d.water) ? d.water : [],
        food: Array.isArray(d.food) ? d.food : [],
        sleep: Array.isArray(d.sleep) ? d.sleep : [],
        stress: Array.isArray(d.stress) ? d.stress : [],
        sugar: Array.isArray(d.sugar) ? d.sugar : []
      };
    } catch (e) {
      return emptyData();
    }
  }

  function saveData() {
    var ok = storageSet(LS_DATA, JSON.stringify(appData));
    if (!ok && !storageAvailable) {
      // Работаем в памяти — предупреждаем один раз
      if (!saveData._warned) {
        saveData._warned = true;
        toast('Хранилище недоступно — данные до закрытия страницы');
      }
    }
    return true;
  }

  var appData = loadData();

  function todayStr() {
    var d = new Date();
    return d.getFullYear() + '-' +
      String(d.getMonth() + 1).padStart(2, '0') + '-' +
      String(d.getDate()).padStart(2, '0');
  }

  function nowTimeStr() {
    var d = new Date();
    return String(d.getHours()).padStart(2, '0') + ':' +
      String(d.getMinutes()).padStart(2, '0');
  }

  var dateState = { water: '', food: '', sleep: '', stress: '', sugar: '' };

  function getDate(type) {
    var el = document.getElementById(type + 'Date');
    var fromInput = el ? el.value : '';
    if (fromInput) { dateState[type] = fromInput; return fromInput; }
    if (!dateState[type]) dateState[type] = todayStr();
    return dateState[type];
  }

  function bindDateInput(type) {
    var el = document.getElementById(type + 'Date');
    if (!el) return;
    el.value = dateState[type];
    el.addEventListener('change', function () {
      if (el.value) dateState[type] = el.value;
    });
  }

  function applyTheme(theme) {
    document.documentElement.setAttribute('data-theme', theme);
    var btn = document.getElementById('themeToggle');
    if (btn) btn.textContent = theme === 'dark' ? '☀️' : '🌙';
    storageSet(LS_THEME, theme);
  }
  function toggleTheme() {
    var cur = document.documentElement.getAttribute('data-theme') || 'light';
    applyTheme(cur === 'dark' ? 'light' : 'dark');
  }

  function switchTab(tab) {
    var tabs = document.querySelectorAll('.tracker-tab');
    for (var i = 0; i < tabs.length; i++) {
      tabs[i].classList.toggle('active', tabs[i].getAttribute('data-tab') === tab);
    }
    var panels = document.querySelectorAll('.tracker-panel');
    for (var j = 0; j < panels.length; j++) {
      panels[j].classList.toggle('active', panels[j].id === 'panel-' + tab);
    }
  }

  var toastTimer;
  function toast(msg) {
    var t = document.getElementById('toast');
    if (!t) return;
    t.textContent = msg;
    t.classList.add('show');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(function () { t.classList.remove('show'); }, 2500);
  }

  var adviceTimer;
  function showAdvice(icon, title, text) {
    var box = document.getElementById('adviceBox');
    if (!box) return;
    document.getElementById('adviceIcon').textContent = icon;
    document.getElementById('adviceTitle').textContent = title;
    document.getElementById('adviceText').textContent = text;
    box.classList.add('show');
    clearTimeout(adviceTimer);
    adviceTimer = setTimeout(function () { hideAdvice(); }, 6000);
  }
  function hideAdvice() {
    var box = document.getElementById('adviceBox');
    if (box) box.classList.remove('show');
    clearTimeout(adviceTimer);
  }

  function daySum(type, field, date) {
    var sum = 0;
    for (var i = 0; i < appData[type].length; i++) {
      if (appData[type][i].date === date) sum += Number(appData[type][i][field] || 0);
    }
    return sum;
  }

  function dayAvg(type, field, date) {
    var sum = 0, cnt = 0;
    for (var i = 0; i < appData[type].length; i++) {
      if (appData[type][i].date === date) {
        sum += Number(appData[type][i][field] || 0);
        cnt++;
      }
    }
    return cnt ? sum / cnt : 0;
  }

  function sugarClass(v) {
    if (v < 3.9) return 'Низкий';
    if (v <= 7.0) return 'Норма';
    if (v <= 10.0) return 'Повышен';
    return 'Высокий';
  }

  // ================= ДОБАВЛЕНИЕ =================
  function addWater() {
    var date = getDate('water');
    var amountEl = document.getElementById('waterAmount');
    var amount = parseFloat(amountEl.value);
    if (!amount || amount <= 0 || isNaN(amount)) return toast('Введите количество');
    appData.water.push({ id: Date.now(), date: date, amount: amount });
    saveData();
    amountEl.value = '';
    renderAll();
    toast('Вода записана 💧');
    adviseWater(amount);
  }

  function quickWater(amount) {
    appData.water.push({ id: Date.now(), date: todayStr(), amount: amount });
    saveData();
    renderAll();
    toast('+' + amount + ' мл 💧');
    adviseWater(amount);
  }

  function adviseWater(justAdded) {
    var today = todayStr();
    var total = daySum('water', 'amount', today);
    if (total >= 2500) {
      showAdvice('💧', 'Много воды', 'Выпито ' + total + ' мл за сегодня. Это больше 2,5 л — не переусердствуйте, если нет жары и нагрузок.');
    } else if (total < 800) {
      showAdvice('💧', 'Пейте больше воды', 'За сегодня всего ' + total + ' мл. Старайтесь выпивать стакан воды каждые 1–2 часа.');
    } else if (total < 2000) {
      showAdvice('💧', 'Неплохо!', 'Выпито ' + total + ' мл. До цели 2000 мл осталось ' + (2000 - total) + ' мл.');
    } else {
      showAdvice('✅', 'Цель по воде достигнута', 'Выпито ' + total + ' мл за сегодня. Отличный результат!');
    }
    if (justAdded > 600) {
      showAdvice('⚠️', 'Большая порция за раз', 'Вы выпили ' + justAdded + ' мл за один раз. Лучше пить небольшими порциями в течение дня.');
    }
  }

  function addFood() {
    var date = getDate('food');
    var meal = document.getElementById('foodMeal').value;
    var caloriesEl = document.getElementById('foodCalories');
    var descEl = document.getElementById('foodDesc');
    var calories = parseFloat(caloriesEl.value);
    var desc = descEl.value.trim();
    if (!calories || calories <= 0 || isNaN(calories)) return toast('Введите калории');
    appData.food.push({ id: Date.now(), date: date, meal: meal, calories: calories, desc: desc });
    saveData();
    caloriesEl.value = '';
    descEl.value = '';
    renderAll();
    toast('Еда записана 🍎');
    adviseFood(calories, meal);
  }

  function adviseFood(calories, meal) {
    var today = todayStr();
    var total = daySum('food', 'calories', today);
    if (calories >= 900) {
      showAdvice('🍎', 'Слишком калорийный приём', 'За ' + meal.toLowerCase() + ' ' + calories + ' ккал — это много для одного приёма. Разделите на несколько частей.');
    } else if (total > 2500) {
      showAdvice('🍎', 'Много калорий за день', 'Сегодня уже ' + total + ' ккал. Постарайтесь сделать ужин легче и добавьте прогулку.');
    } else if (total > 2000) {
      showAdvice('🍎', 'Калории на границе', 'За сегодня ' + total + ' ккал. Следите за размером порций и не перекусывайте сладким.');
    } else if (total < 1000 && meal === 'Ужин') {
      showAdvice('🍎', 'Слишком мало за день', 'Всего ' + total + ' ккал. Организму нужна энергия — добавьте белок и овощи.');
    } else {
      showAdvice('✅', 'Еда записана', 'Приём пищи на ' + calories + ' ккал. Всего за день: ' + total + ' ккал.');
    }
  }

  function addSleep() {
    var date = getDate('sleep');
    var hoursEl = document.getElementById('sleepHours');
    var qualityEl = document.getElementById('sleepQuality');
    var hours = parseFloat(hoursEl.value);
    var quality = parseFloat(qualityEl.value);
    if (!hours || hours <= 0 || isNaN(hours)) return toast('Введите часы сна');
    appData.sleep.push({ id: Date.now(), date: date, hours: hours, quality: quality || 0 });
    saveData();
    hoursEl.value = '';
    qualityEl.value = '';
    renderAll();
    toast('Сон записан 😴');
    adviseSleep(hours, quality);
  }

  function adviseSleep(hours, quality) {
    if (hours < 5) {
      showAdvice('😴', 'Очень мало сна', 'Всего ' + hours + ' ч. Недосып повышает сахар и аппетит — постарайтесь сегодня лечь раньше.');
    } else if (hours < 7) {
      showAdvice('😴', 'Мало сна', hours + ' ч — чуть меньше нормы. Для взрослого рекомендуется 7–8 часов.');
    } else if (hours > 10) {
      showAdvice('😴', 'Слишком долгий сон', hours + ' ч. Иногда это сигнал усталости или недомогания — понаблюдайте за самочувствием.');
    } else {
      showAdvice('✅', 'Хороший сон', hours + ' ч — отличная продолжительность.');
    }
    if (quality && quality <= 4) {
      showAdvice('😴', 'Низкое качество сна', 'Оценка ' + quality + '/10. Проветрите комнату и уберите экраны за час до сна.');
    }
  }

  function addStress() {
    var date = getDate('stress');
    var levelEl = document.getElementById('stressLevel');
    var noteEl = document.getElementById('stressNote');
    var level = parseFloat(levelEl.value);
    var note = noteEl.value.trim();
    if (!level || level <= 0 || isNaN(level)) return toast('Введите уровень стресса');
    appData.stress.push({ id: Date.now(), date: date, level: level, note: note });
    saveData();
    levelEl.value = '';
    noteEl.value = '';
    renderAll();
    toast('Стресс записан 🧘');
    adviseStress(level);
  }

  function adviseStress(level) {
    if (level >= 8) {
      showAdvice('🧘', 'Высокий стресс', 'Уровень ' + level + '/10. Сделайте паузу, подышите 4–7–8 и отложите важные решения.');
    } else if (level >= 6) {
      showAdvice('🧘', 'Повышенный стресс', 'Уровень ' + level + '/10. Короткая прогулка или растяжка помогут снизить напряжение.');
    } else if (level <= 2) {
      showAdvice('✅', 'Спокойное состояние', 'Уровень ' + level + '/10. Отличный момент, чтобы заняться полезными делами.');
    } else {
      showAdvice('🧘', 'Стресс записан', 'Уровень ' + level + '/10. Следите за динамикой в графике.');
    }
  }

  function addSugar() {
    var date = getDate('sugar');
    var timeEl = document.getElementById('sugarTime');
    var valueEl = document.getElementById('sugarValue');
    var when = document.getElementById('sugarWhen').value;
    var noteEl = document.getElementById('sugarNote');
    var value = parseFloat(valueEl.value);
    var time = timeEl.value || nowTimeStr();
    var note = noteEl.value.trim();
    if (!value || value <= 0 || isNaN(value)) return toast('Введите показатель сахара');
    appData.sugar.push({ id: Date.now(), date: date, time: time, value: value, when: when, note: note });
    saveData();
    valueEl.value = '';
    noteEl.value = '';
    renderAll();
    toast('Сахар записан 🩸');
    adviseSugar(value, when);
  }

  function adviseSugar(value, when) {
    if (value < 3.0) {
      showAdvice('⚠️', 'Очень низкий сахар', value + ' ммоль/л. Срочно примите быстрые углеводы (сок, таблетку глюкозы) и перемерьте через 15 минут.');
    } else if (value < 3.9) {
      showAdvice('🩸', 'Низкий уровень сахара', value + ' ммоль/л — гипогликемия. Съешьте 15–20 г быстрых углеводов и повторите замер.');
    } else if (value <= 7.0) {
      showAdvice('✅', 'Сахар в норме', value + ' ммоль/л (' + when.toLowerCase() + '). Отличный показатель!');
    } else if (value <= 10.0) {
      showAdvice('🩸', 'Сахар повышен', value + ' ммоль/л. Проверьте, не было ли лишних углеводов, и при необходимости посоветуйтесь с врачом.');
    } else if (value <= 14.0) {
      showAdvice('⚠️', 'Высокий сахар', value + ' ммоль/л. Выпейте воды, исключите сладкое и перемерьте через 2 часа.');
    } else {
      showAdvice('🚨', 'Очень высокий сахар', value + ' ммоль/л. Проверьте кетоны и срочно свяжитесь с врачом.');
    }
  }

  function deleteRecord(type, id) {
    appData[type] = appData[type].filter(function (r) { return r.id !== id; });
    saveData();
    renderAll();
    toast('Запись удалена');
  }
  function clearType(type) {
    var names = { water:'воду', food:'еду', sleep:'сон', stress:'стресс', sugar:'сахар' };
    if (!appData[type].length) return toast('Уже пусто');
    if (!confirm('Удалить все записи: ' + names[type] + '?')) return;
    appData[type] = [];
    saveData();
    renderAll();
    toast('Очищено');
  }
  function clearAll() {
    if (!confirm('Удалить ВСЕ данные без возможности восстановления?')) return;
    appData = emptyData();
    saveData();
    renderAll();
    toast('Все данные удалены');
  }

  // ================= РЕНДЕР =================
  function renderAll() {
    renderWaterToday();
    renderSugarLast();
    var types = ['water', 'food', 'sleep', 'stress', 'sugar'];
    for (var i = 0; i < types.length; i++) {
      renderRecords(types[i]);
      renderChart(types[i]);
    }
  }

  function renderWaterToday() {
    var today = todayStr();
    var sum = daySum('water', 'amount', today);
    var todayEl = document.getElementById('waterToday');
    var progEl = document.getElementById('waterProgress');
    if (todayEl) todayEl.textContent = sum;
    if (progEl) progEl.style.width = Math.min(100, (sum / 2000) * 100) + '%';
  }

  function renderSugarLast() {
    var el = document.getElementById('sugarLast');
    if (!el) return;
    if (!appData.sugar.length) { el.textContent = '—'; return; }
    var sorted = appData.sugar.slice().sort(function (a, b) {
      if (a.date === b.date) return (b.time || '').localeCompare(a.time || '');
      return b.date.localeCompare(a.date);
    });
    var last = sorted[0];
    el.textContent = last.value + ' ммоль/л · ' + sugarClass(last.value);
  }

  function fmtDate(d) {
    if (!d) return '';
    var p = d.split('-');
    if (p.length !== 3) return d;
    return p[2] + '.' + p[1] + '.' + p[0];
  }

  function renderRecords(type) {
    var container = document.getElementById('records-' + type);
    if (!container) return;
    var list = appData[type].slice().sort(function (a, b) {
      if (a.date === b.date) return (b.id || 0) - (a.id || 0);
      return b.date.localeCompare(a.date);
    });
    if (!list.length) { container.innerHTML = '<div class="empty">Пока нет записей</div>'; return; }

    container.innerHTML = list.map(function (r) {
      var value = '', details = '';
      if (type === 'water') value = r.amount + ' мл';
      else if (type === 'food') { value = r.calories + ' ккал'; details = (r.meal || '') + (r.desc ? ' · ' + r.desc : ''); }
      else if (type === 'sleep') { value = r.hours + ' ч'; details = r.quality ? 'Качество: ' + r.quality + '/10' : ''; }
      else if (type === 'stress') { value = r.level + '/10'; details = r.note || ''; }
      else if (type === 'sugar') {
        value = r.value + ' ммоль/л';
        details = (r.time ? r.time + ' · ' : '') + (r.when || '') + ' · ' + sugarClass(r.value) + (r.note ? ' · ' + r.note : '');
      }
      return '<div class="record ' + type + '">' +
        '<div class="record-info">' +
          '<div class="record-date">' + fmtDate(r.date) + '</div>' +
          (details ? '<div class="record-details">' + escapeHtml(details) + '</div>' : '') +
        '</div>' +
        '<div class="record-value">' + value + '</div>' +
        '<button class="delete-btn" onclick="deleteRecord(\'' + type + '\', ' + r.id + ')">✕</button>' +
      '</div>';
    }).join('');
  }

  function last7Days() {
    var days = [];
    var now = new Date();
    for (var i = 6; i >= 0; i--) {
      var d = new Date(now.getFullYear(), now.getMonth(), now.getDate() - i);
      days.push(d.getFullYear() + '-' +
        String(d.getMonth() + 1).padStart(2, '0') + '-' +
        String(d.getDate()).padStart(2, '0'));
    }
    return days;
  }

  function renderChart(type) {
    var container = document.getElementById('chart-' + type);
    if (!container) return;
    var days = last7Days();
    var values = [], maxVal = 1, i, v;

    if (type === 'water') {
      for (i = 0; i < days.length; i++) values.push(daySum('water', 'amount', days[i]));
      maxVal = Math.max.apply(null, [2000].concat(values));
    } else if (type === 'food') {
      for (i = 0; i < days.length; i++) values.push(daySum('food', 'calories', days[i]));
      maxVal = Math.max.apply(null, [2000].concat(values));
    } else if (type === 'sleep') {
      for (i = 0; i < days.length; i++) values.push(daySum('sleep', 'hours', days[i]));
      maxVal = Math.max.apply(null, [8].concat(values));
    } else if (type === 'sugar') {
      for (i = 0; i < days.length; i++) values.push(dayAvg('sugar', 'value', days[i]));
      maxVal = Math.max.apply(null, [10].concat(values));
    } else {
      for (i = 0; i < days.length; i++) values.push(dayAvg('stress', 'level', days[i]));
      maxVal = 10;
    }

    container.innerHTML = days.map(function (d, idx) {
      v = values[idx];
      var h = maxVal ? Math.max(4, (v / maxVal) * 100) : 4;
      var label = d.slice(8, 10) + '.' + d.slice(5, 7);
      var valText = v > 0 ? Math.round(v * 10) / 10 : '';
      return '<div class="bar-wrap">' +
        '<div class="bar ' + type + '" style="height:' + h + '%">' +
          (valText !== '' ? '<span class="bar-value">' + valText + '</span>' : '') +
        '</div>' +
        '<div class="bar-label">' + label + '</div>' +
      '</div>';
    }).join('');
  }

  function escapeHtml(s) {
    return String(s).replace(/[&<>"']/g, function (c) {
      return { '&':'&amp;', '<':'&lt;', '>':'&gt;', '"':'&quot;', "'":'&#39;' }[c];
    });
  }

  function init() {
    applyTheme(storageGet(LS_THEME) || 'light');
    appData = loadData();
    var today = todayStr();
    var types = ['water', 'food', 'sleep', 'stress', 'sugar'];
    for (var i = 0; i < types.length; i++) {
      dateState[types[i]] = today;
      bindDateInput(types[i]);
    }
    var timeEl = document.getElementById('sugarTime');
    if (timeEl && !timeEl.value) timeEl.value = nowTimeStr();
    renderAll();
  }

  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', init);
  else init();
</script>
</body>
</html>
