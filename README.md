# water-habit-app
Water and daily habit tracker app
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>HydroHabit — Water & Habit Tracker</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background: #0f172a; color: #f8fafc; display: flex; justify-content: center; min-height: 100vh; padding: 20px; }
    .app { width: 100%; max-width: 420px; display: flex; flex-direction: column; gap: 20px; }
    .header { text-align: center; padding-top: 10px; }
    .header h1 { font-size: 24px; color: #38bdf8; }
    .header p { font-size: 14px; color: #94a3b8; margin-top: 4px; }
    .card { background: #1e293b; border-radius: 20px; padding: 20px; box-shadow: 0 10px 25px rgba(0,0,0,0.3); }
    .water-box { text-align: center; }
    .circle { width: 150px; height: 150px; border-radius: 50%; border: 6px solid #38bdf8; margin: 15px auto; display: flex; flex-direction: column; justify-content: center; align-items: center; background: rgba(56, 189, 248, 0.1); }
    .circle span { font-size: 32px; font-weight: bold; color: #fff; }
    .circle small { font-size: 13px; color: #94a3b8; }
    .btn-row { display: flex; gap: 10px; justify-content: center; margin-top: 15px; }
    button { border: none; border-radius: 12px; padding: 12px 18px; font-size: 15px; font-weight: 600; cursor: pointer; transition: 0.2s; }
    .btn-add { background: #0284c7; color: white; flex: 1; }
    .btn-add:active { transform: scale(0.96); }
    .btn-reset { background: #334155; color: #cbd5e1; }
    .habit-title { font-size: 18px; margin-bottom: 12px; color: #e2e8f0; }
    .habit-item { display: flex; align-items: center; justify-content: space-between; background: #0f172a; padding: 14px; border-radius: 14px; margin-bottom: 10px; cursor: pointer; border: 1px solid #334155; }
    .habit-item.done { border-color: #22c55e; background: rgba(34, 197, 94, 0.12); }
    .check { width: 24px; height: 24px; border-radius: 50%; border: 2px solid #64748b; display: flex; align-items: center; justify-content: center; font-size: 14px; }
    .habit-item.done .check { background: #22c55e; border-color: #22c55e; color: #0f172a; font-weight: bold; }
    .ad-banner { background: #1e293b; border: 1px dashed #475569; border-radius: 12px; padding: 14px; text-align: center; font-size: 12px; color: #64748b; margin-top: auto; }
  </style>
</head>
<body>
  <div class="app">
    <div class="header">
      <h1>💧 HydroHabit</h1>
      <p>Daily Water & Healthy Routine</p>
    </div>

    <div class="card water-box">
      <h3>Today's Water Goal</h3>
      <div class="circle">
        <span id="waterCount">0</span>
        <small>of 2000 ml</small>
      </div>
      <div class="btn-row">
        <button class="btn-add" onclick="addWater(250)">+ 250 ml (1 Glass)</button>
        <button class="btn-reset" onclick="resetWater()">Reset</button>
      </div>
    </div>

    <div class="card">
      <div class="habit-title">Daily Habits</div>
      <div class="habit-item" onclick="toggleHabit(this, 'h1')" id="h1">
        <span>🏃‍♂️ 15 Min Morning Exercise</span>
        <div class="check">✓</div>
      </div>
      <div class="habit-item" onclick="toggleHabit(this, 'h2')" id="h2">
        <span>📖 Read 10 Pages</span>
        <div class="check">✓</div>
      </div>
      <div class="habit-item" onclick="toggleHabit(this, 'h3')" id="h3">
        <span>📵 No Phone Before Sleep</span>
        <div class="check">✓</div>
      </div>
    </div>

    <div class="ad-banner">
      [ Ad Space — Your AdMob / AdSense Banner Will Be Here ]
    </div>
  </div>

  <script>
    let water = Number(localStorage.getItem('water')) || 0;
    document.getElementById('waterCount').innerText = water;

    function addWater(ml) {
      water += ml;
      localStorage.setItem('water', water);
      document.getElementById('waterCount').innerText = water;
    }

    function resetWater() {
      water = 0;
      localStorage.setItem('water', 0);
      document.getElementById('waterCount').innerText = 0;
    }

    function toggleHabit(el, id) {
      el.classList.toggle('done');
      localStorage.setItem(id, el.classList.contains('done'));
    }

    ['h1', 'h2', 'h3'].forEach(id => {
      if (localStorage.getItem(id) === 'true') {
        document.getElementById(id).classList.add('done');
      }
    });
  </script>
</body>
</html>
