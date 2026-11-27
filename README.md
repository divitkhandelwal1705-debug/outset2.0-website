
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Outset — Built for your next step</title>
<meta name="description" content="Outset — Your space to focus, plan, and grow.">
<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap');

:root {
  --bg: #0c0e14;
  --panel: #141721;
  --panel2: #191e2b;
  --text: #f2f4fa;
  --muted: #8d96aa;
  --border: rgba(255,255,255,.08);
  --blue: #758cff;
  --blue2: #5268f4;
  --purple: #a68cff;
  --green: #66d9b2;
  --orange: #ffb77a;
  --shadow: 0 20px 60px rgba(0,0,0,.2);
}

* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: 'DM Sans', sans-serif;
  background: var(--bg);
  color: var(--text);
  min-height: 100vh;
  transition: background .3s, color .3s;
}
body.light {
  --bg: #f4f6fb;
  --panel: #ffffff;
  --panel2: #eef1fa;
  --text: #202437;
  --muted: #737c91;
  --border: rgba(25,35,65,.1);
  --shadow: 0 20px 60px rgba(30,40,90,.08);
}
button, input, textarea { font: inherit; }
button { cursor: pointer; }
.app { display: flex; min-height: 100vh; }

/* SIDEBAR */
.sidebar {
  width: 245px;
  padding: 26px 18px;
  border-right: 1px solid var(--border);
  display: flex;
  flex-direction: column;
  background: var(--panel);
  position: fixed;
  inset: 0 auto 0 0;
  z-index: 5;
}
.logo {
  display: flex;
  align-items: center;
  gap: 11px;
  padding: 3px 9px 32px;
  font-family: Manrope, sans-serif;
  font-weight: 800;
  font-size: 22px;
  letter-spacing: -.8px;
}
.logo-mark {
  width: 35px;
  height: 35px;
  border-radius: 12px;
  background: linear-gradient(135deg,#8096ff,#654bf2);
  display: grid;
  place-items: center;
  color: white;
  box-shadow: 0 5px 22px #6575f533;
}
.nav-label {
  color: var(--muted);
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 1.3px;
  padding: 12px 10px;
}
.nav {
  display: flex;
  flex-direction: column;
  gap: 5px;
}
.nav button {
  background: transparent;
  border: 0;
  color: var(--muted);
  padding: 12px;
  border-radius: 11px;
  text-align: left;
  display: flex;
  align-items: center;
  gap: 12px;
  transition: .2s;
}
.nav button:hover { background: var(--panel2); color: var(--text); }
.nav button.active {
  background: linear-gradient(90deg,#7186ff20,#7186ff08);
  color: var(--blue);
  box-shadow: inset 3px 0 var(--blue);
}
.nav-emoji { width: 20px; text-align: center; font-size: 17px; }
.sidebar-bottom { margin-top: auto; }
.profile {
  border-top: 1px solid var(--border);
  margin-top: 18px;
  padding: 18px 8px 0;
  display: flex;
  align-items: center;
  gap: 10px;
}
.avatar {
  width: 38px;
  height: 38px;
  background: linear-gradient(135deg,#b1a0ff,#5b76e9);
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-weight: 800;
  color: white;
}
.profile-name { font-size: 13px; font-weight: 700; }
.profile-sub { color: var(--muted); font-size: 11px; margin-top: 3px; }

/* MAIN */
.main {
  margin-left: 245px;
  width: calc(100% - 245px);
  padding: 30px 42px 55px;
  max-width: 1700px;
}
.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 34px;
}
.breadcrumb { color: var(--muted); font-size: 13px; }
.top-actions { display: flex; gap: 9px; align-items: center; }
.icon-btn {
  background: var(--panel);
  border: 1px solid var(--border);
  border-radius: 12px;
  width: 42px;
  height: 42px;
  color: var(--text);
  font-size: 17px;
  transition: .2s;
}
.icon-btn:hover { border-color: var(--blue); transform: translateY(-1px); }
.page { display: none; animation: fade .3s ease; }
.page.active { display: block; }
@keyframes fade {
  from { opacity: 0; transform: translateY(7px); }
  to { opacity: 1; transform: translateY(0); }
}
h1, h2, h3, p { margin-top: 0; }
h1 {
  font-family: Manrope, sans-serif;
  font-size: clamp(26px,3vw,35px);
  letter-spacing: -1.3px;
  margin-bottom: 8px;
}
.subtitle { color: var(--muted); font-size: 14px; margin-bottom: 28px; }
.section-title {
  font-family: Manrope, sans-serif;
  font-size: 17px;
  font-weight: 700;
  margin: 0;
}
.card {
  background: var(--panel);
  border: 1px solid var(--border);
  border-radius: 18px;
  padding: 22px;
  box-shadow: var(--shadow);
}
.card-title-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin-bottom: 18px;
}
.small-muted { font-size: 12px; color: var(--muted); }
.primary-btn {
  border: 0;
  color: white;
  font-weight: 700;
  background: linear-gradient(135deg,var(--blue),var(--blue2));
  padding: 11px 16px;
  border-radius: 11px;
  transition: .2s;
}
.primary-btn:hover { transform: translateY(-2px); box-shadow: 0 7px 22px #6379ff30; }
.secondary-btn {
  border: 1px solid var(--border);
  color: var(--text);
  background: var(--panel2);
  padding: 10px 14px;
  border-radius: 10px;
}
input, textarea {
  width: 100%;
  border: 1px solid var(--border);
  background: var(--bg);
  color: var(--text);
  padding: 12px 14px;
  border-radius: 11px;
  outline: none;
}
input:focus, textarea:focus { border-color: var(--blue); }
input::placeholder, textarea::placeholder { color: var(--muted); }

/* WELCOME */
.welcome {
  background: linear-gradient(120deg,#242b4a,#25213d 60%,#1c2637);
  border: 1px solid #8899ff1f;
  border-radius: 22px;
  padding: 30px;
  position: relative;
  overflow: hidden;
  margin-bottom: 24px;
}
.welcome::after {
  content: "";
  position: absolute;
  width: 280px;
  height: 280px;
  border-radius: 50%;
  background: #8b8aff12;
  border: 1px solid #8b8aff20;
  right: -80px;
  top: -100px;
  box-shadow: 0 0 80px #8b8aff15;
}
.welcome-tag {
  color: #b8c2ff;
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 1.8px;
  margin-bottom: 15px;
}
.welcome h1 { font-size: 30px; position: relative; z-index: 1; }
.welcome p { color: #c1c8e0; font-size: 14px; line-height: 1.7; margin-bottom: 0; position: relative; z-index: 1; }
.welcome strong { color: #a9b8ff; }

/* DASHBOARD STATS */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(4,1fr);
  gap: 16px;
  margin-bottom: 24px;
}
.stat-card { padding: 20px; }
.stat-icon {
  width: 38px; height: 38px; border-radius: 12px;
  display: grid; place-items: center; font-size: 17px;
  margin-bottom: 16px;
}
.stat-value { font-size: 27px; font-family: Manrope,sans-serif; font-weight: 800; margin-bottom: 5px; }
.stat-label { color: var(--muted); font-size: 12px; }
.stat-note { font-size: 11px; margin-top: 12px; color: var(--green); }

/* DASH GRID */
.dashboard-grid {
  display: grid;
  grid-template-columns: 1.15fr .85fr;
  gap: 18px;
}
.task-list { display: flex; flex-direction: column; gap: 10px; }
.task-row {
  display: flex; align-items: center; gap: 11px;
  padding: 11px; border: 1px solid var(--border); border-radius: 12px;
  transition: .2s;
}
.task-row:hover { background: var(--panel2); }
.task-check {
  width: 19px; height: 19px; accent-color: var(--blue); flex-shrink: 0;
}
.task-text { font-size: 13px; flex: 1; overflow-wrap: anywhere; }
.task-row.done .task-text { text-decoration: line-through; color: var(--muted); }
.delete-btn {
  background: transparent; border: 0; color: var(--muted); font-size: 17px;
  opacity: .7; padding: 4px 7px;
}
.delete-btn:hover { color: #ff6e86; opacity: 1; }
.add-row { display: flex; gap: 8px; margin-top: 12px; }
.add-row input { flex: 1; min-width: 0; }
.add-row button { flex-shrink: 0; }
.progress-track {
  height: 8px; border-radius: 20px; background: var(--panel2); overflow: hidden;
}
.progress-fill {
  height: 100%; border-radius: inherit;
  background: linear-gradient(90deg,var(--blue),var(--purple));
  transition: width .5s;
}
.progress-info { display: flex; justify-content: space-between; margin-bottom: 10px; font-size: 12px; color: var(--muted); }
.progress-ring-wrap { display: flex; align-items: center; justify-content: center; padding: 18px 0 25px; }
.progress-ring {
  width: 145px; height: 145px; border-radius: 50%;
  background: conic-gradient(var(--blue) var(--progress,0%),var(--panel2) 0);
  display: grid; place-items: center; position: relative;
}
.progress-ring::before {
  content: ""; position: absolute; inset: 12px;
  background: var(--panel); border-radius: 50%;
}
.ring-center { position: relative; text-align: center; }
.ring-number { font-size: 29px; font-family: Manrope; font-weight: 800; }
.ring-label { font-size: 11px; color: var(--muted); }
.quick-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-top: 18px; }
.quick-action {
  background: var(--panel2); border: 1px solid var(--border); border-radius: 13px;
  padding: 16px; color: var(--text); text-align: left; transition: .2s;
}
.quick-action:hover { border-color: var(--blue); transform: translateY(-2px); }
.quick-action span { font-size: 21px; display: block; margin-bottom: 8px; }
.quick-action strong { font-size: 12px; }

/* TASKS */
.task-controls { display: flex; gap: 10px; margin-bottom: 18px; flex-wrap: wrap; }
.task-controls input { flex: 1; min-width: 170px; }
.task-controls select {
  background: var(--panel); color: var(--text);
  border: 1px solid var(--border); border-radius: 10px; padding: 10px;
}
.task-meta { font-size: 10px; color: var(--muted); margin-top: 4px; }

/* TIMER */
.timer-card { text-align: center; padding: 38px 20px; }
.timer-mode { color: var(--blue); font-size: 12px; letter-spacing: 1px; text-transform: uppercase; font-weight: 700; }
.timer-display {
  font-family: Manrope; font-size: clamp(65px,12vw,100px);
  font-weight: 800; letter-spacing: -5px; margin: 18px 0;
  font-variant-numeric: tabular-nums;
}
.timer-circle {
  width: min(300px,80vw); height: min(300px,80vw);
  border-radius: 50%; margin: 25px auto;
  border: 4px solid var(--border);
  display: flex; flex-direction: column; justify-content: center; align-items: center;
  box-shadow: 0 0 55px #7889ff0c;
}
.timer-actions { display: flex; gap: 10px; justify-content: center; flex-wrap: wrap; }
.timer-presets { display: flex; justify-content: center; gap: 9px; margin: 18px 0; flex-wrap: wrap; }
.timer-presets button { background: var(--panel2); border: 1px solid var(--border); color: var(--text); padding: 9px 13px; border-radius: 10px; }
.timer-presets button.selected { border-color: var(--blue); color: var(--blue); }
.timer-description { color: var(--muted); font-size: 13px; margin-top: 20px; }

/* NOTES */
.notes-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 15px; }
.note-card {
  border: 1px solid var(--border); background: var(--panel);
  border-radius: 16px; padding: 19px; min-height: 175px;
  display: flex; flex-direction: column; transition: .2s;
}
.note-card:hover { transform: translateY(-3px); border-color: #758cff66; }
.note-card h3 { font-size: 15px; margin-bottom: 10px; }
.note-card p { color: var(--muted); font-size: 13px; line-height: 1.6; white-space: pre-wrap; flex: 1; overflow-wrap: anywhere; }
.note-card-footer { display: flex; justify-content: space-between; color: var(--muted); font-size: 10px; align-items: center; }
.note-add { border: 1px dashed #758cff55; background: #758cff08; display: grid; place-items: center; min-height: 175px; color: var(--blue); cursor: pointer; border-radius: 16px; }
.note-add:hover { background: #758cff12; }
.note-form { display: grid; gap: 10px; margin-bottom: 18px; }
.note-form textarea { min-height: 100px; resize: vertical; }

/* GOALS */
.goal-list { display: grid; gap: 14px; }
.goal-item { border: 1px solid var(--border); border-radius: 14px; padding: 17px; background: var(--panel); }
.goal-header { display: flex; justify-content: space-between; align-items: flex-start; gap: 12px; margin-bottom: 14px; }
.goal-name { font-weight: 700; font-size: 14px; }
.goal-percent { color: var(--blue); font-weight: 700; font-size: 12px; }
.goal-controls { display: flex; gap: 10px; align-items: center; margin-top: 13px; }
.goal-controls input[type=range] { padding: 0; accent-color: var(--blue); flex: 1; }
.goal-add-form { display: flex; gap: 8px; margin-bottom: 16px; }
.goal-add-form input { flex: 1; }

/* HABITS */
.habits-grid { display: grid; grid-template-columns: repeat(2,1fr); gap: 12px; }
.habit-item {
  background: var(--panel); border: 1px solid var(--border); border-radius: 14px;
  padding: 17px; display: flex; gap: 12px; align-items: center;
}
.habit-icon { font-size: 23px; }
.habit-info { flex: 1; }
.habit-name { font-size: 13px; font-weight: 700; }
.habit-streak { font-size: 11px; color: var(--muted); margin-top: 4px; }
.habit-tick { accent-color: var(--green); width: 19px; height: 19px; }
.habit-item.completed { border-color: #66d9b244; background: #66d9b208; }

/* MODAL */
.modal-backdrop {
  position: fixed; inset: 0; background: #0009; z-index: 20;
  display: none; justify-content: center; align-items: center; padding: 20px;
  backdrop-filter: blur(6px);
}
.modal-backdrop.show { display: flex; }
.modal {
  width: 100%; max-width: 440px; background: var(--panel);
  border: 1px solid var(--border); border-radius: 20px; padding: 24px;
  box-shadow: 0 30px 100px #0005;
}
.modal h2 { font-family: Manrope; font-size: 20px; }
.modal form { display: grid; gap: 12px; }
.modal-footer { display: flex; justify-content: flex-end; gap: 9px; margin-top: 8px; }

/* TOAST */
.toast {
  position: fixed; bottom: 24px; right: 24px; z-index: 30;
  background: var(--panel2); border: 1px solid var(--border); border-radius: 12px;
  padding: 14px 18px; font-size: 13px; box-shadow: var(--shadow);
  transform: translateY(100px); opacity: 0; transition: .3s;
}
.toast.show { transform: translateY(0); opacity: 1; }
.empty-state { color: var(--muted); text-align: center; padding: 25px; font-size: 13px; }
.footer { color: var(--muted); font-size: 11px; text-align: center; padding: 35px 0 0; }

/* MOBILE */
@media(max-width:1100px) {
  .main { padding: 25px; }
  .stats-grid { grid-template-columns: repeat(2,1fr); }
  .notes-grid { grid-template-columns: repeat(2,1fr); }
}
@media(max-width:760px) {
  .sidebar { width: 70px; padding: 20px 9px; }
  .logo { justify-content: center; padding: 0 0 25px; }
  .logo-name,.nav-label,.nav-text,.profile-details { display: none; }
  .nav button { justify-content: center; padding: 13px 7px; }
  .nav-emoji { font-size: 19px; }
  .profile { justify-content: center; padding: 15px 0 0; }
  .main { margin-left: 70px; width: calc(100% - 70px); padding: 20px 14px 40px; }
  .dashboard-grid { grid-template-columns: 1fr; }
  .stats-grid { gap: 10px; }
  .stat-card { padding: 15px; }
  .stat-value { font-size: 23px; }
  .card { padding: 16px; border-radius: 15px; }
  .welcome { padding: 22px; }
  .welcome h1 { font-size: 25px; }
  .notes-grid { grid-template-columns: 1fr; }
  .habits-grid { grid-template-columns: 1fr; }
  .topbar { margin-bottom: 24px; }
  .timer-display { letter-spacing: -3px; }
}
@media(max-width:390px) {
  .stats-grid { grid-template-columns: 1fr 1fr; }
  .stat-icon { margin-bottom: 10px; }
  .add-row { flex-direction: column; }
}
</style>
</head>

<body>
<div class="app">
  <aside class="sidebar">
    <div class="logo">
      <div class="logo-mark">↗</div>
      <span class="logo-name">outset</span>
    </div>

    <div class="nav-label">WORKSPACE</div>
    <nav class="nav">
      <button class="active" data-page="dashboard"><span class="nav-emoji">◈</span><span class="nav-text">Dashboard</span></button>
      <button data-page="tasks"><span class="nav-emoji">☑</span><span class="nav-text">Tasks</span></button>
      <button data-page="focus"><span class="nav-emoji">◷</span><span class="nav-text">Focus</span></button>
      <button data-page="notes"><span class="nav-emoji">▤</span><span class="nav-text">Notes</span></button>
      <button data-page="goals"><span class="nav-emoji">◎</span><span class="nav-text">Goals</span></button>
      <button data-page="habits"><span class="nav-emoji">✳</span><span class="nav-text">Habits</span></button>
    </nav>

    <div class="sidebar-bottom">
      <div class="nav-label">PERSONAL</div>
      <nav class="nav">
        <button id="themeSidebar"><span class="nav-emoji">◐</span><span class="nav-text">Toggle theme</span></button>
      </nav>
      <div class="profile">
        <div class="avatar">O</div>
        <div class="profile-details">
          <div class="profile-name">Outset Explorer</div>
          <div class="profile-sub">Building better days</div>
        </div>
      </div>
    </div>
  </aside>

  <main class="main">
    <div class="topbar">
      <div class="breadcrumb">Workspace / <span id="currentSection">Dashboard</span></div>
      <div class="top-actions">
        <button class="icon-btn" id="themeBtn" title="Toggle theme">◐</button>
        <button class="icon-btn" id="homeBtn" title="Dashboard">⌂</button>
      </div>
    </div>

    <!-- DASHBOARD -->
    <section class="page active" id="dashboard">
      <div class="welcome">
        <div class="welcome-tag">YOUR SPACE TO GROW</div>
        <h1 id="welcomeTitle">Make today count.</h1>
        <p>Small steps. Clear intentions. <strong>Big progress.</strong><br>Welcome to your space to focus, plan, and grow.</p>
      </div>

      <div class="stats-grid">
        <div class="card stat-card">
          <div class="stat-icon" style="background:#758cff20;color:#758cff">☑</div>
          <div class="stat-value" id="statTasks">0</div>
          <div class="stat-label">Tasks completed</div>
          <div class="stat-note">Keep moving forward</div>
        </div>
        <div class="card stat-card">
          <div class="stat-icon" style="background:#66d9b220;color:#66d9b2">◷</div>
          <div class="stat-value" id="statFocus">0</div>
          <div class="stat-label">Focus minutes</div>
          <div class="stat-note">Time well spent</div>
        </div>
        <div class="card stat-card">
          <div class="stat-icon" style="background:#ffb77a20;color:#ffb77a">◎</div>
          <div class="stat-value" id="statGoals">0</div>
          <div class="stat-label">Active goals</div>
          <div class="stat-note">Dream. Plan. Do.</div>
        </div>
        <div class="card stat-card">
          <div class="stat-icon" style="background:#a68cff20;color:#a68cff">✳</div>
          <div class="stat-value" id="statHabits">0</div>
          <div class="stat-label">Habits completed today</div>
          <div class="stat-note">Consistency wins</div>
        </div>
      </div>

      <div class="dashboard-grid">
        <div class="card">
          <div class="card-title-row">
            <h2 class="section-title">Today's tasks</h2>
            <button class="secondary-btn" onclick="goPage('tasks')">View all →</button>
          </div>
          <div id="dashboardTasks" class="task-list"></div>
          <div class="add-row">
            <input id="quickTaskInput" placeholder="Add a task for today..." maxlength="120">
            <button class="primary-btn" onclick="addTask('quickTaskInput')">+</button>
          </div>
        </div>

        <div class="card">
          <div class="card-title-row">
            <h2 class="section-title">Daily progress</h2>
            <span class="small-muted">Tasks</span>
          </div>
          <div class="progress-info"><span>Completion</span><span id="progressText">0%</span></div>
          <div class="progress-track"><div class="progress-fill" id="progressBar" style="width:0%"></div></div>
          <div class="progress-ring-wrap">
            <div class="progress-ring" id="progressRing" style="--progress:0%">
              <div class="ring-center">
                <div class="ring-number" id="ringPercent">0%</div>
                <div class="ring-label">completed</div>
              </div>
            </div>
          </div>
          <div class="quick-grid">
            <button class="quick-action" onclick="goPage('focus')"><span>◷</span><strong>Start focusing</strong></button>
            <button class="quick-action" onclick="goPage('notes')"><span>▤</span><strong>Write a note</strong></button>
            <button class="quick-action" onclick="goPage('goals')"><span>◎</span><strong>My goals</strong></button>
            <button class="quick-action" onclick="goPage('habits')"><span>✳</span><strong>Build habits</strong></button>
          </div>
        </div>
      </div>
    </section>

    <!-- TASKS -->
    <section class="page" id="tasks">
      <h1>Your tasks.</h1>
      <p class="subtitle">Organize your day, one task at a time.</p>
      <div class="card">
        <div class="task-controls">
          <input id="taskInput" placeholder="What needs to get done?" maxlength="120">
          <select id="taskCategory">
            <option value="Personal">Personal</option>
            <option value="Study">Study</option>
            <option value="Work">Work</option>
            <option value="Other">Other</option>
          </select>
          <button class="primary-btn" onclick="addTask('taskInput')">Add task +</button>
        </div>
        <div class="card-title-row">
          <h2 class="section-title">Task list</h2>
          <span class="small-muted" id="taskCountLabel">0 tasks</span>
        </div>
        <div id="allTasks" class="task-list"></div>
      </div>
    </section>

    <!-- FOCUS -->
    <section class="page" id="focus">
      <h1>Find your focus.</h1>
      <p class="subtitle">One thing at a time. Give it your attention.</p>
      <div class="card timer-card">
        <div class="timer-mode" id="timerMode">FOCUS SESSION</div>
        <div class="timer-circle">
          <div class="timer-display" id="timerDisplay">25:00</div>
          <div class="small-muted" id="timerStatus">Ready when you are.</div>
        </div>
        <div class="timer-presets">
          <button class="selected" onclick="setTimer(25,this)">25 min</button>
          <button onclick="setTimer(15,this)">15 min</button>
          <button onclick="setTimer(5,this)">5 min</button>
          <button onclick="setTimer(1,this)">1 min</button>
        </div>
        <div class="timer-actions">
          <button class="primary-btn" id="timerStart" onclick="toggleTimer()">Start focus</button>
          <button class="secondary-btn" onclick="resetTimer()">Reset</button>
        </div>
        <p class="timer-description">Put distractions aside. You don't have to do everything—just the next thing.</p>
      </div>
      <div class="stats-grid" style="margin-top:18px">
        <div class="card stat-card">
          <div class="stat-value" id="focusToday">0</div>
          <div class="stat-label">Focus minutes earned</div>
        </div>
        <div class="card stat-card">
          <div class="stat-value" id="focusSessions">0</div>
          <div class="stat-label">Sessions completed</div>
        </div>
      </div>
    </section>

    <!-- NOTES -->
    <section class="page" id="notes">
      <h1>Your thoughts.</h1>
      <p class="subtitle">Capture ideas before they disappear.</p>
      <div class="card note-form">
        <input id="noteTitle" placeholder="Note title..." maxlength="80">
        <textarea id="noteBody" placeholder="Write something worth remembering..." maxlength="2000"></textarea>
        <button class="primary-btn" onclick="addNote()">Save note</button>
      </div>
      <div class="notes-grid" id="notesGrid"></div>
    </section>

    <!-- GOALS -->
    <section class="page" id="goals">
      <h1>Think bigger.</h1>
      <p class="subtitle">Big goals are built from little steps.</p>
      <div class="card">
        <div class="goal-add-form">
          <input id="goalInput" placeholder="What do you want to achieve?" maxlength="100">
          <button class="primary-btn" onclick="addGoal()">Add goal +</button>
        </div>
        <div id="goalsList" class="goal-list"></div>
      </div>
    </section>

    <!-- HABITS -->
    <section class="page" id="habits">
      <h1>Show up daily.</h1>
      <p class="subtitle">Make the little things count. Check off what you complete today.</p>
      <div class="card">
        <div class="goal-add-form">
          <input id="habitInput" placeholder="Add a new habit..." maxlength="60">
          <button class="primary-btn" onclick="addHabit()">Add habit +</button>
        </div>
        <div id="habitsList" class="habits-grid"></div>
      </div>
    </section>

    <div class="footer">OUTSET · Built for your next step.</div>
  </main>
</div>

<!-- NOTE MODAL -->
<div class="modal-backdrop" id="noteModal">
  <div class="modal">
    <h2>Edit note</h2>
    <form onsubmit="saveEditedNote(event)">
      <input id="editNoteTitle" placeholder="Note title">
      <textarea id="editNoteBody" placeholder="Your note..." rows="6"></textarea>
      <div class="modal-footer">
        <button type="button" class="secondary-btn" onclick="closeNoteModal()">Cancel</button>
        <button type="submit" class="primary-btn">Save changes</button>
      </div>
    </form>
  </div>
</div>
<div class="toast" id="toast">Saved!</div>

<script>
/* =========================================
   OUTSET APP — DATA & STORAGE
========================================= */
const STORAGE_KEY = "outset_v2_data";

function defaultData() {
  return {
    tasks: [],
    notes: [],
    goals: [],
    habits: [],
    focusMinutes: 0,
    focusSessions: 0,
    theme: "dark"
  };
}

function loadData() {
  try {
    const saved = localStorage.getItem(STORAGE_KEY);
    return saved ? { ...defaultData(), ...JSON.parse(saved) } : defaultData();
  } catch (e) {
    return defaultData();
  }
}
let data = loadData();

function saveData() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
  renderAll();
}

/* =========================================
   NAVIGATION
========================================= */
function goPage(pageName) {
  document.querySelectorAll(".page").forEach(p => p.classList.remove("active"));
  const target = document.getElementById(pageName);
  if (target) target.classList.add("active");

  document.querySelectorAll(".nav button[data-page]").forEach(btn => {
    btn.classList.toggle("active", btn.dataset.page === pageName);
  });

  const names = {
    dashboard:"Dashboard",tasks:"Tasks",focus:"Focus",
    notes:"Notes",goals:"Goals",habits:"Habits"
  };
  document.getElementById("currentSection").textContent = names[pageName] || pageName;
  window.scrollTo({ top: 0, behavior: "smooth" });
}

document.querySelectorAll(".nav button[data-page]").forEach(btn => {
  btn.addEventListener("click", () => goPage(btn.dataset.page));
});
document.getElementById("homeBtn").addEventListener("click", () => goPage("dashboard"));

/* =========================================
   THEME
========================================= */
function applyTheme() {
  document.body.classList.toggle("light", data.theme === "light");
}
function toggleTheme() {
  data.theme = data.theme === "dark" ? "light" : "dark";
  applyTheme();
  localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
}
document.getElementById("themeBtn").addEventListener("click", toggleTheme);
document.getElementById("themeSidebar").addEventListener("click", toggleTheme);

/* =========================================
   TASKS
========================================= */
function addTask(inputId) {
  const input = document.getElementById(inputId);
  const text = input.value.trim();
  if (!text) { input.focus(); return; }

  data.tasks.unshift({
    id: Date.now() + Math.random(),
    text,
    category: inputId === "taskInput" ? document.getElementById("taskCategory").value : "Personal",
    completed: false,
    created: new Date().toISOString()
  });
  input.value = "";
  saveData();
  showToast("Task added!");
}

function toggleTask(id) {
  const task = data.tasks.find(t => t.id === id);
  if (task) task.completed = !task.completed;
  saveData();
}

function deleteTask(id) {
  data.tasks = data.tasks.filter(t => t.id !== id);
  saveData();
}

function taskHTML(task) {
  return `
    <div class="task-row ${task.completed ? "done" : ""}">
      <input type="checkbox" class="task-check" ${task.completed ? "checked" : ""}
        onchange="toggleTask(${task.id})">
      <div class="task-text">
        ${escapeHTML(task.text)}
        <div class="task-meta">${escapeHTML(task.category || "Personal")}</div>
      </div>
      <button class="delete-btn" onclick="deleteTask(${task.id})" title="Delete task">×</button>
    </div>`;
}

function renderTasks() {
  const dashboard = document.getElementById("dashboardTasks");
  const all = document.getElementById("allTasks");
  const pending = data.tasks.filter(t => !t.completed);
  const recent = data.tasks.slice(0,5);

  dashboard.innerHTML = recent.length
    ? recent.map(taskHTML).join("")
    : '<div class="empty-state">No tasks yet. Add your first task above ✨</div>';

  all.innerHTML = data.tasks.length
    ? data.tasks.map(taskHTML).join("")
    : '<div class="empty-state">Your task list is empty. Add something you want to accomplish!</div>';

  const label = document.getElementById("taskCountLabel");
  label.textContent = `${pending.length} remaining · ${data.tasks.filter(t=>t.completed).length} completed`;
}

/* =========================================
   NOTES
========================================= */
let editingNoteId = null;

function addNote() {
  const title = document.getElementById("noteTitle").value.trim();
  const body = document.getElementById("noteBody").value.trim();
  if (!title && !body) {
    document.getElementById("noteTitle").focus();
    return;
  }
  data.notes.unshift({
    id: Date.now() + Math.random(),
    title: title || "Untitled note",
    body,
    created: new Date().toISOString()
  });
  document.getElementById("noteTitle").value = "";
  document.getElementById("noteBody").value = "";
  saveData();
  showToast("Note saved!");
}

function editNote(id) {
  const note = data.notes.find(n => n.id === id);
  if (!note) return;
  editingNoteId = id;
  document.getElementById("editNoteTitle").value = note.title;
  document.getElementById("editNoteBody").value = note.body;
  document.getElementById("noteModal").classList.add("show");
}

function saveEditedNote(event) {
  event.preventDefault();
  const note = data.notes.find(n => n.id === editingNoteId);
  if (note) {
    note.title = document.getElementById("editNoteTitle").value.trim() || "Untitled note";
    note.body = document.getElementById("editNoteBody").value.trim();
  }
  closeNoteModal();
  saveData();
  showToast("Note updated!");
}

function closeNoteModal() {
  document.getElementById("noteModal").classList.remove("show");
  editingNoteId = null;
}
function deleteNote(id) {
  data.notes = data.notes.filter(n => n.id !== id);
  saveData();
}
function renderNotes() {
  const grid = document.getElementById("notesGrid");
  grid.innerHTML = data.notes.length ? data.notes.map(note => `
    <div class="note-card">
      <h3>${escapeHTML(note.title)}</h3>
      <p>${escapeHTML(note.body)}</p>
      <div class="note-card-footer">
        <span>${new Date(note.created).toLocaleDateString()}</span>
        <div>
          <button class="delete-btn" onclick="editNote(${note.id})" title="Edit">✎</button>
          <button class="delete-btn" onclick="deleteNote(${note.id})" title="Delete">×</button>
        </div>
      </div>
    </div>`).join("") :
    '<div class="empty-state">Your notes will appear here.</div>';
}

/* =========================================
   GOALS
========================================= */
function addGoal() {
  const input = document.getElementById("goalInput");
  const text = input.value.trim();
  if (!text) { input.focus(); return; }
  data.goals.unshift({ id: Date.now() + Math.random(), text, progress: 0 });
  input.value = "";
  saveData();
  showToast("Goal created!");
}
function updateGoal(id, progress) {
  const goal = data.goals.find(g => g.id === id);
  if (goal) goal.progress = Number(progress);
  saveData();
}
function deleteGoal(id) {
  data.goals = data.goals.filter(g => g.id !== id);
  saveData();
}
function renderGoals() {
  const list = document.getElementById("goalsList");
  list.innerHTML = data.goals.length ? data.goals.map(goal => `
    <div class="goal-item">
      <div class="goal-header">
        <div class="goal-name">${escapeHTML(goal.text)}</div>
        <div class="goal-percent">${goal.progress}%</div>
      </div>
      <div class="progress-track">
        <div class="progress-fill" style="width:${goal.progress}%"></div>
      </div>
      <div class="goal-controls">
        <input type="range" min="0" max="100" step="5" value="${goal.progress}"
          aria-label="Goal progress"
          oninput="updateGoal(${goal.id},this.value)">
        <button class="delete-btn" onclick="deleteGoal(${goal.id})">×</button>
      </div>
    </div>`).join("") :
    '<div class="empty-state">Add a goal to give your progress direction ✨</div>';
}

/* =========================================
   HABITS
========================================= */
function addHabit() {
  const input = document.getElementById("habitInput");
  const text = input.value.trim();
  if (!text) { input.focus(); return; }
  data.habits.push({
    id: Date.now() + Math.random(),
    text,
    doneDates: []
  });
  input.value = "";
  saveData();
  showToast("Habit added!");
}
function todayKey() {
  const d = new Date();
  return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,"0")}-${String(d.getDate()).padStart(2,"0")}`;
}
function toggleHabit(id) {
  const habit = data.habits.find(h => h.id === id);
  if (!habit) return;
  const today = todayKey();
  if (habit.doneDates.includes(today)) {
    habit.doneDates = habit.doneDates.filter(d => d !== today);
  } else {
    habit.doneDates.push(today);
  }
  saveData();
}
function deleteHabit(id) {
  data.habits = data.habits.filter(h => h.id !== id);
  saveData();
}
function renderHabits() {
  const list = document.getElementById("habitsList");
  const today = todayKey();
  list.innerHTML = data.habits.length ? data.habits.map(habit => {
    const done = habit.doneDates.includes(today);
    const count = habit.doneDates.length;
    return `
      <div class="habit-item ${done ? "completed" : ""}">
        <span class="habit-icon">✳</span>
        <div class="habit-info">
          <div class="habit-name">${escapeHTML(habit.text)}</div>
          <div class="habit-streak">${count} day${count===1?"":"s"} checked · ${done?"Done today!":"Not yet today"}</div>
        </div>
        <input class="habit-tick" type="checkbox" ${done?"checked":""}
          onchange="toggleHabit(${habit.id})" aria-label="Mark habit complete">
        <button class="delete-btn" onclick="deleteHabit(${habit.id})" title="Delete habit">×</button>
      </div>`;
  }).join("") :
  '<div class="empty-state">Add habits you want to practice consistently.</div>';
}

/* =========================================
   FOCUS TIMER
========================================= */
let timerMinutes = 25;
let timerRemaining = 25 * 60;
let timerInterval = null;
let timerRunning = false;

function setTimer(minutes, button) {
  if (timerRunning) return;
  timerMinutes = minutes;
  timerRemaining = minutes * 60;
  document.querySelectorAll(".timer-presets button").forEach(b => b.classList.remove("selected"));
  if (button) button.classList.add("selected");
  updateTimerDisplay();
  document.getElementById("timerStatus").textContent = "Ready when you are.";
}

function updateTimerDisplay() {
  const m = Math.floor(timerRemaining / 60);
  const s = timerRemaining % 60;
  document.getElementById("timerDisplay").textContent =
    `${String(m).padStart(2,"0")}:${String(s).padStart(2,"0")}`;
}

function toggleTimer() {
  if (timerRunning) {
    pauseTimer();
  } else {
    startTimer();
  }
}
function startTimer() {
  timerRunning = true;
  document.getElementById("timerStart").textContent = "Pause";
  document.getElementById("timerStatus").textContent = "You're in focus mode.";
  timerInterval = setInterval(() => {
    timerRemaining--;
    updateTimerDisplay();
    if (timerRemaining <= 0) completeTimer();
  }, 1000);
}
function pauseTimer() {
  clearInterval(timerInterval);
  timerRunning = false;
  document.getElementById("timerStart").textContent = "Resume";
  document.getElementById("timerStatus").textContent = "Paused.";
}
function resetTimer() {
  clearInterval(timerInterval);
  timerRunning = false;
  timerRemaining = timerMinutes * 60;
  document.getElementById("timerStart").textContent = "Start focus";
  document.getElementById("timerStatus").textContent = "Ready when you are.";
  updateTimerDisplay();
}
function completeTimer() {
  clearInterval(timerInterval);
  timerRunning = false;
  data.focusMinutes += timerMinutes;
  data.focusSessions += 1;
  timerRemaining = 0;
  updateTimerDisplay();
  document.getElementById("timerStart").textContent = "Start focus";
  document.getElementById("timerStatus").textContent = "Session complete! Great work.";
  saveData();
  showToast("Focus session complete! 🎉");
  alert("Focus session complete! Great work. Take a short break.");
  timerRemaining = timerMinutes * 60;
  updateTimerDisplay();
}

/* =========================================
   DASHBOARD / STATS / RENDERING
========================================= */
function renderStats() {
  document.getElementById("statTasks").textContent = data.tasks.filter(t => t.completed).length;
  document.getElementById("statFocus").textContent = data.focusMinutes;
  document.getElementById("statGoals").textContent = data.goals.filter(g => g.progress < 100).length;
  document.getElementById("statHabits").textContent = data.habits.filter(h => h.doneDates.includes(todayKey())).length;
  document.getElementById("focusToday").textContent = data.focusMinutes;
  document.getElementById("focusSessions").textContent = data.focusSessions;

  const total = data.tasks.length;
  const done = data.tasks.filter(t => t.completed).length;
  const pct = total ? Math.round(done / total * 100) : 0;
  document.getElementById("progressText").textContent = pct + "%";
  document.getElementById("progressBar").style.width = pct + "%";
  document.getElementById("progressRing").style.setProperty("--progress",pct+"%");
  document.getElementById("ringPercent").textContent = pct+"%";
}

function renderAll() {
  renderTasks();
  renderNotes();
  renderGoals();
  renderHabits();
  renderStats();
}

function escapeHTML(str) {
  return String(str ?? "").replace(/[&<>"']/g, c => ({
    "&":"&amp;", "<":"&lt;", ">":"&gt;", '"':"&quot;", "'":"&#39;"
  }[c]));
}

/* =========================================
   TOASTS
========================================= */
let toastTimer;
function showToast(message) {
  const toast = document.getElementById("toast");
  toast.textContent = message;
  toast.classList.add("show");
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => toast.classList.remove("show"), 2400);
}

/* =========================================
   KEYBOARD SUPPORT
========================================= */
document.getElementById("quickTaskInput").addEventListener("keydown", e => {
  if (e.key === "Enter") addTask("quickTaskInput");
});
document.getElementById("taskInput").addEventListener("keydown", e => {
  if (e.key === "Enter") addTask("taskInput");
});
document.getElementById("goalInput").addEventListener("keydown", e => {
  if (e.key === "Enter") addGoal();
});
document.getElementById("habitInput").addEventListener("keydown", e => {
  if (e.key === "Enter") addHabit();
});
document.getElementById("noteModal").addEventListener("click", e => {
  if (e.target.id === "noteModal") closeNoteModal();
});
document.addEventListener("keydown", e => {
  if (e.key === "Escape") closeNoteModal();
});

/* =========================================
   INITIALIZATION
========================================= */
applyTheme();
renderAll();
</script>
</body>
</html>
