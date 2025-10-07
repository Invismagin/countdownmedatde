# countdownmedatde
countdown for medat 2026
<!doctype html>
<html lang="de">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Countdown — MedAT 3. Juli</title>
  <style>
    :root{--bg:#ffffff;--card:#fdfdfd;--accent1:#fe85bc;--accent2:#a6c762;--text:#333}
    html,body{height:100%;margin:0;font-family:Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial}
    .wrap{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:18px;background:linear-gradient(135deg,var(--accent1),var(--accent2))}
    .card{background:#fff;padding:18px 22px;border-radius:14px;box-shadow:0 8px 30px rgba(0,0,0,0.2);width:100%;max-width:420px;color:var(--text)}
    .title h1{font-size:18px;margin:0}
    .subtitle{color:#666;font-size:12px;margin-top:4px}
    .timer{display:flex;justify-content:space-between;margin-top:16px;gap:8px}
    .seg{flex:1;background:#f9f9f9;padding:12px;border-radius:10px;text-align:center}
    .num{font-size:26px;font-weight:700;color:var(--accent1)}
    .lbl{font-size:11px;color:#666;margin-top:6px;text-transform:uppercase;letter-spacing:0.06em}
    .small{margin-top:10px;font-size:12px;color:#555;display:flex;justify-content:space-between;align-items:center}
    .accent{color:var(--accent2);font-weight:600}
  </style>
</head>
<body>
  <div class="wrap">
    <div class="card" role="region" aria-label="Countdown — MedAT 3. Juli">
      <div class="title">
        <h1>MedAT — 3. Juli</h1>
        <div class="subtitle">Automatischer Countdown (Ortszeit)</div>
      </div>
      <div id="timer" class="timer" aria-live="polite">
        <div class="seg"><div class="num" id="days">0</div><div class="lbl">Tage</div></div>
        <div class="seg"><div class="num" id="hours">0</div><div class="lbl">Stunden</div></div>
        <div class="seg"><div class="num" id="minutes">0</div><div class="lbl">Minuten</div></div>
        <div class="seg"><div class="num" id="seconds">0</div><div class="lbl">Sekunden</div></div>
      </div>
      <div class="small">
        <div>Nächster MedAT: <span class="accent" id="targetDateLabel"></span></div>
        <div id="status" aria-hidden></div>
      </div>
    </div>
  </div>
  <script>
    const TARGET_MONTH = 6; 
    const TARGET_DAY = 3;
    function getNextTarget() { 
      const now = new Date();
      let year = now.getFullYear();
      const candidate = new Date(year, TARGET_MONTH, TARGET_DAY, 0, 0, 0, 0);
      if (now > candidate) year += 1;
      return new Date(year, TARGET_MONTH, TARGET_DAY, 0, 0, 0, 0);
    }
    const target = getNextTarget();
    const opts = { year: 'numeric', month: 'long', day: 'numeric' };
    document.getElementById('targetDateLabel').textContent = target.toLocaleDateString(undefined, opts);
    function update() {
      const now = new Date();
      const diff = target - now;
      if (diff <= 0) {
        ['days','hours','minutes','seconds'].forEach(id => document.getElementById(id).textContent = '0');
        document.getElementById('status').textContent = 'Heute ist es soweit — viel Erfolg!';
        clearInterval(timerInterval);
        return;
      }
      const sec = Math.floor(diff / 1000);
      const days = Math.floor(sec / 86400);
      const hours = Math.floor((sec % 86400) / 3600);
      const minutes = Math.floor((sec % 3600) / 60);
      const seconds = sec % 60;
      document.getElementById('days').textContent = days;
      document.getElementById('hours').textContent = String(hours).padStart(2,'0');
      document.getElementById('minutes').textContent = String(minutes).padStart(2,'0');
      document.getElementById('seconds').textContent = String(seconds).padStart(2,'0');
    }
    update();
    const timerInterval = setInterval(update, 1000);
  </script>
</body>
</html>
