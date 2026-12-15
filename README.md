[index.html](https://github.com/user-attachments/files/36380739/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>AI Sports Analyser</title>
<style>
  :root{--bg:#0f1419;--card:#18202a;--line:#263241;--txt:#e7edf3;--mut:#8a99a8;--acc:#3ddc97;--warn:#ffb454;--bad:#ff6b6b}
  *{box-sizing:border-box}
  body{margin:0;background:var(--bg);color:var(--txt);font:15px/1.45 system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
  header{padding:14px 18px;border-bottom:1px solid var(--line);display:flex;align-items:center;gap:12px;flex-wrap:wrap}
  header h1{font-size:18px;margin:0}
  header span{color:var(--mut);font-size:13px}
  main{display:grid;grid-template-columns:minmax(0,1.6fr) minmax(0,1fr);gap:14px;padding:14px;max-width:1200px;margin:0 auto}
  @media(max-width:860px){main{grid-template-columns:minmax(0,1fr)}}
  .card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:12px}
  .stage{position:relative;background:#000;border-radius:10px;overflow:hidden;aspect-ratio:16/10;display:flex;align-items:center;justify-content:center}
  .stage video,.stage canvas{position:absolute;inset:0;width:100%;height:100%;object-fit:contain}
  .stage video{opacity:0}
  .ph{color:var(--mut);text-align:center;padding:20px;position:relative}
  .row{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px;align-items:center}
  select,button,label.btn{background:#223042;color:var(--txt);border:1px solid var(--line);border-radius:8px;padding:8px 12px;font:inherit;cursor:pointer}
  button:disabled{opacity:.5;cursor:default}
  input[type=file]{display:none}
  .big{font-size:56px;font-weight:700;line-height:1;color:var(--acc)}
  .grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
  .k{color:var(--mut);font-size:12px;text-transform:uppercase;letter-spacing:.04em}
  .v{font-size:22px;font-weight:600}
  .fb{min-height:48px}
  .fb div{padding:6px 10px;border-radius:8px;margin-top:6px;font-size:14px}
  .good{background:#12352a;color:#9ff0c9}.tip{background:#3a2c12;color:#ffd699}
  canvas#chart{width:100%;height:110px;display:block;background:#121a22;border-radius:8px}
  table{width:100%;border-collapse:collapse;font-size:13px}
  th,td{padding:5px 6px;border-bottom:1px solid var(--line);text-align:left}
  th{color:var(--mut);font-weight:500}
  #status{color:var(--mut);font-size:13px;margin-top:8px;min-height:18px}
  .small{font-size:12px;color:var(--mut)}
  h3{margin:0 0 8px;font-size:14px}
</style>
</head>
<body>
<header>
  <h1>AI Sports Analyser</h1>
  <span>Pose estimation, rep counting and form feedback. Everything runs in your browser and no video is uploaded.</span>
</header>
<main>
  <section class="card">
    <div class="stage">
      <div class="ph" id="ph">Choose an exercise, then upload a video or start the webcam.<br>Film from the side, with your whole body in frame.</div>
      <video id="video" playsinline muted></video>
      <canvas id="out"></canvas>
    </div>
    <div class="row">
      <select id="ex">
        <option value="squat">Squat</option>
        <option value="pushup">Push-up</option>
        <option value="curl">Bicep curl</option>
      </select>
      <label class="btn">Upload video<input id="file" type="file" accept="video/*"></label>
      <button id="cam">Start webcam</button>
      <button id="stop" disabled>Stop</button>
      <button id="reset">Reset</button>
    </div>
    <div id="status">Loading pose model...</div>
  </section>

  <section class="card">
    <div class="grid">
      <div><div class="k">Reps</div><div class="big" id="reps">0</div></div>
      <div><div class="k">Stage</div><div class="v" id="stage">-</div>
        <div class="k" style="margin-top:8px" id="jointName">Angle</div><div class="v" id="ang">-</div></div>
      <div><div class="k">Avg form score</div><div class="v" id="score">-</div></div>
      <div><div class="k">Last rep</div><div class="v" id="last">-</div></div>
    </div>
    <h3 style="margin-top:14px">Live feedback</h3>
    <div class="fb" id="fb"><div class="good">Waiting for movement...</div></div>
    <h3 style="margin-top:14px">Joint angle over time</h3>
    <canvas id="chart" width="600" height="110"></canvas>
    <h3 style="margin-top:14px">Rep log</h3>
    <table><thead><tr><th>#</th><th>Depth</th><th>Time</th><th>Score</th><th>Notes</th></tr></thead><tbody id="log"></tbody></table>
    <div class="row"><button id="copy">Copy session as JSON</button><span class="small" id="copied"></span></div>
  </section>
</main>

<script src="https://cdn.jsdelivr.net/npm/@mediapipe/pose/pose.js" crossorigin="anonymous"></script>
<script>
// ---------- Analysis logic ----------
const LM = {nose:0,lSh:11,rSh:12,lEl:13,rEl:14,lWr:15,rWr:16,lHip:23,rHip:24,lKn:25,rKn:26,lAn:27,rAn:28};

function angle(a, b, c) {           // angle at point b, in degrees
  if (!a || !b || !c) return NaN;
  const v1 = {x:a.x-b.x, y:a.y-b.y}, v2 = {x:c.x-b.x, y:c.y-b.y};
  const dot = v1.x*v2.x + v1.y*v2.y;
  const m = Math.hypot(v1.x,v1.y) * Math.hypot(v2.x,v2.y);
  if (!m) return NaN;
  return Math.acos(Math.max(-1, Math.min(1, dot/m))) * 180/Math.PI;
}

function pickSide(lm) {             // use the body side the camera sees best
  const vis = ids => ids.reduce((s,i)=>s+(lm[i]?.visibility ?? 0),0)/ids.length;
  const L = vis([LM.lSh,LM.lHip,LM.lKn,LM.lAn,LM.lEl,LM.lWr]);
  const R = vis([LM.rSh,LM.rHip,LM.rKn,LM.rAn,LM.rEl,LM.rWr]);
  return L >= R ? 'l' : 'r';
}

// down/up = angle thresholds for a rep. Change these to tune each exercise.
const EXERCISES = {
  squat: {
    label: 'Squat', joint: 'Knee angle', down: 100, up: 160,
    need: ['Sh','Hip','Kn','An'], needText: 'hips, knees and ankles',
    measure: (lm,s) => angle(lm[LM[s+'Hip']], lm[LM[s+'Kn']], lm[LM[s+'An']]),
    form: (lm,s,minAng) => {
      const tips = [];
      const back = angle(lm[LM[s+'Sh']], lm[LM[s+'Hip']], lm[LM[s+'Kn']]);
      if (back < 55) tips.push('Chest too far forward: keep your back more upright');
      if (minAng != null && minAng > 110) tips.push('Go deeper: thighs to about parallel');
      return tips;
    }
  },
  pushup: {
    label: 'Push-up', joint: 'Elbow angle', down: 90, up: 155,
    need: ['Sh','El','Wr','Hip','An'], needText: 'shoulders, elbows, wrists, hips and ankles',
    measure: (lm,s) => angle(lm[LM[s+'Sh']], lm[LM[s+'El']], lm[LM[s+'Wr']]),
    form: (lm,s,minAng) => {
      const tips = [];
      const line = angle(lm[LM[s+'Sh']], lm[LM[s+'Hip']], lm[LM[s+'An']]);
      if (line < 160) tips.push('Hips sagging or piking: keep body in a straight line');
      if (minAng != null && minAng > 100) tips.push('Lower your chest more');
      return tips;
    }
  },
  curl: {
    label: 'Bicep curl', joint: 'Elbow angle', down: 40, up: 150,
    need: ['Hip','Sh','El','Wr'], needText: 'shoulder, elbow and wrist',
    measure: (lm,s) => angle(lm[LM[s+'Sh']], lm[LM[s+'El']], lm[LM[s+'Wr']]),
    form: (lm,s,minAng) => {
      const tips = [];
      const sw = angle(lm[LM[s+'Hip']], lm[LM[s+'Sh']], lm[LM[s+'El']]);
      if (sw > 35) tips.push('Elbow drifting forward: pin it to your side');
      if (minAng != null && minAng > 55) tips.push('Curl higher for full range');
      return tips;
    }
  }
};

class RepCounter {
  constructor(ex) { this.ex = ex; this.reset(); }
  reset() {
    this.reps = 0; this.state = 'up'; this.ema = null;
    this.minAng = null; this.repStart = null; this.log = []; this.scores = [];
  }
  update(ang, tMs, tips) {
    if (!isFinite(ang)) return {angle:this.ema, state:this.state, repEvent:null};
    this.ema = this.ema == null ? ang : this.ema*0.6 + ang*0.4;   // smoothing
    const a = this.ema; let ev = null;
    if (this.state === 'up' && a < this.ex.down && a > 25) {
      this.state = 'down'; this.minAng = a; this.repStart = tMs;
    } else if (this.state === 'down') {
      this.minAng = Math.min(this.minAng, a);
      if (a > this.ex.up) {
        this.state = 'up'; this.reps++;
        const dur = (tMs - this.repStart)/1000;
        const issues = tips ? tips(this.minAng) : [];
        const score = Math.max(0, 100 - issues.length*25 - (dur < 0.8 ? 15 : 0));
        ev = {n:this.reps, depth:Math.round(this.minAng), seconds:+dur.toFixed(1), issues, score};
        if (dur < 0.8) ev.issues = ev.issues.concat(['Too fast: control the movement']);
        this.log.push(ev); this.scores.push(score);
      }
    }
    return {angle:a, state:this.state, repEvent:ev};
  }
  avgScore() { return this.scores.length ? Math.round(this.scores.reduce((x,y)=>x+y,0)/this.scores.length) : null; }
}
</script>
<script>
// ---------- App ----------
const $ = id => document.getElementById(id);
const video = $('video'), out = $('out'), ctx = out.getContext('2d');
let pose = null, ready = false, running = false, stream = null, counter, series = [], sideLock = null;
let lastFeedbackAt = 0;

const CONNECT = [[11,12],[11,13],[13,15],[12,14],[14,16],[11,23],[12,24],[23,24],[23,25],[25,27],[24,26],[26,28]];

function newCounter(){
  counter = new RepCounter(EXERCISES[$('ex').value]); series = []; sideLock = null;
  $('jointName').textContent = EXERCISES[$('ex').value].joint;
  $('log').innerHTML = ''; $('last').textContent = '-';
  $('fb').innerHTML = '<div class="good">Waiting for movement...</div>';
  renderStats();
}
function setStatus(t){ $('status').textContent = t; }

async function initPose(){
  try {
    pose = new Pose({locateFile: f => 'https://cdn.jsdelivr.net/npm/@mediapipe/pose/' + f});
    pose.setOptions({modelComplexity:1, smoothLandmarks:true, minDetectionConfidence:0.5, minTrackingConfidence:0.5});
    pose.onResults(onResults);
    await pose.initialize();
    ready = true; setStatus('Model ready. Upload a video or start the webcam.');
  } catch(e){ setStatus('Could not load the pose model: ' + (e.message||e)); }
}

function onResults(res){
  out.width = video.videoWidth || 640; out.height = video.videoHeight || 400;
  ctx.drawImage(res.image, 0, 0, out.width, out.height);
  const lm = res.poseLandmarks;
  if (!lm){ setStatus('No person detected. Step back so your whole body is in frame.'); return; }
  const ex = EXERCISES[$('ex').value];
  const s = sideLock || pickSide(lm);
  const visible = ex.need.every(k => (lm[LM[s+k]]?.visibility ?? 0) > 0.5);
  if (!visible){
    setStatus('Body not fully visible: step back so your ' + ex.needText + ' are in frame.');
    draw(lm, false);
    return;               // do not count reps on guessed joints
  }
  if (!sideLock) sideLock = s;
  if ($('status').textContent.startsWith('Body not')) setStatus('Tracking...');
  const ang = ex.measure(lm, s);
  const tMs = video.currentTime ? video.currentTime*1000 : performance.now();
  const r = counter.update(ang, tMs, min => ex.form(lm, s, min));
  const liveTips = ex.form(lm, s, null);
  draw(lm, liveTips.length === 0);
  series.push(r.angle); if (series.length > 300) series.shift();
  $('ang').textContent = r.angle ? Math.round(r.angle) + '\u00b0' : '-';
  $('stage').textContent = r.state === 'down' ? 'Down' : 'Up';
  if (r.repEvent) addRep(r.repEvent);
  const now = performance.now();
  if (now - lastFeedbackAt > 400){ lastFeedbackAt = now; showFeedback(liveTips); }
  renderStats(); drawChart(ex);
}

function draw(lm, goodForm){
  const w = out.width, h = out.height;
  ctx.lineWidth = Math.max(3, w/200);
  ctx.strokeStyle = goodForm ? '#3ddc97' : '#ffb454';
  for (const [a,b] of CONNECT){
    if ((lm[a].visibility??1) < .4 || (lm[b].visibility??1) < .4) continue;
    ctx.beginPath(); ctx.moveTo(lm[a].x*w, lm[a].y*h); ctx.lineTo(lm[b].x*w, lm[b].y*h); ctx.stroke();
  }
  ctx.fillStyle = '#fff';
  for (const i of [11,12,13,14,15,16,23,24,25,26,27,28]){
    if ((lm[i].visibility??1) < .4) continue;
    ctx.beginPath(); ctx.arc(lm[i].x*w, lm[i].y*h, Math.max(4,w/160), 0, 6.3); ctx.fill();
  }
}

function showFeedback(tips){
  $('fb').innerHTML = tips.length ? tips.map(t=>`<div class="tip">${t}</div>`).join('') : '<div class="good">Form looks good</div>';
}

function addRep(e){
  const tr = document.createElement('tr');
  tr.innerHTML = `<td>${e.n}</td><td>${e.depth}\u00b0</td><td>${e.seconds}s</td><td>${e.score}</td><td>${e.issues.join('; ')||'OK'}</td>`;
  $('log').prepend(tr);
  $('last').textContent = e.score + ' / 100';
}

function renderStats(){
  $('reps').textContent = counter.reps;
  const a = counter.avgScore(); $('score').textContent = a==null ? '-' : a;
}

function drawChart(ex){
  const c = $('chart'), g = c.getContext('2d'), W = c.width, H = c.height;
  g.clearRect(0,0,W,H);
  const y = a => H - 8 - (a/180)*(H-16);
  g.strokeStyle = '#33465a'; g.setLineDash([4,4]);
  for (const th of [ex.down, ex.up]){ g.beginPath(); g.moveTo(0,y(th)); g.lineTo(W,y(th)); g.stroke(); }
  g.setLineDash([]); g.strokeStyle = '#3ddc97'; g.lineWidth = 2; g.beginPath();
  series.forEach((a,i)=>{ const x = i/299*W; i?g.lineTo(x,y(a)):g.moveTo(x,y(a)); }); g.stroke();
}

let rafId = null;
async function loop(){
  if (!running) return;
  if (video.readyState >= 2 && !video.paused && !video.ended){
    try { await pose.send({image: video}); } catch(e){ setStatus('Analysis error: ' + e.message); }
  }
  if (video.ended){ stop(true); return; }
  rafId = requestAnimationFrame(loop);
}

function start(){ running = true; $('stop').disabled = false; $('ph').style.display='none'; loop(); }
function stop(done){
  running = false; cancelAnimationFrame(rafId); $('stop').disabled = true;
  if (stream){ stream.getTracks().forEach(t=>t.stop()); stream = null; }
  if (done) setStatus('Finished. ' + counter.reps + ' reps, average form score ' + (counter.avgScore() ?? '-') + '.');
}

$('file').addEventListener('change', e => {
  const f = e.target.files[0]; if (!f) return;
  if (!ready){ setStatus('Model still loading, please wait.'); return; }
  stop(); newCounter();
  video.srcObject = null; video.src = URL.createObjectURL(f); video.loop = false;
  video.onloadeddata = () => { video.play().then(()=>{ setStatus('Analysing video...'); start(); }); };
});

$('cam').addEventListener('click', async () => {
  if (!ready){ setStatus('Model still loading, please wait.'); return; }
  try {
    stop(); newCounter();
    stream = await navigator.mediaDevices.getUserMedia({video:{width:640,height:480}});
    video.src = ''; video.srcObject = stream; await video.play();
    setStatus('Webcam live. Stand side-on with your whole body in frame.'); start();
  } catch(e){
    setStatus('Webcam not available (' + (e.name||'blocked') + '). Use localhost or https and allow the camera.');
  }
});

$('stop').addEventListener('click', () => stop(true));
$('reset').addEventListener('click', () => { newCounter(); });
$('ex').addEventListener('change', newCounter);
$('copy').addEventListener('click', async () => {
  const data = JSON.stringify({exercise:$('ex').value, reps:counter.reps, avgScore:counter.avgScore(), log:counter.log}, null, 2);
  try { await navigator.clipboard.writeText(data); $('copied').textContent = 'Copied'; }
  catch(e){ $('copied').textContent = 'Copy blocked'; }
});

newCounter(); initPose();
</script>
</body>
</html>
