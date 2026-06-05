<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>WAIS-IV — Dígitos [aleatorio]</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{
  --ink:#0d0d0d; --ink2:#666; --bg:#f2f0eb; --surf:#fff;
  --line:#d8d4cc; --accent:#1c4ed8; --ok:#15803d; --err:#b91c1c;
}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
body{
  font-family:'Space Grotesk',sans-serif;
  background:var(--bg);color:var(--ink);
  min-height:100vh;padding:1.75rem 1rem 4rem;
  -webkit-text-size-adjust:100%;
}
#wrap{max-width:560px;margin:0 auto}

header{display:flex;align-items:baseline;gap:.6rem;flex-wrap:wrap;margin-bottom:.35rem}
h1{font-family:'Space Mono',monospace;font-size:1.25rem;font-weight:700;letter-spacing:-.03em}
h1 em{font-style:normal;color:var(--ink2);font-weight:400}
.tag{font-family:'Space Mono',monospace;font-size:.6rem;letter-spacing:.12em;text-transform:uppercase;
  color:var(--ink2);border:1px solid var(--line);padding:.15rem .45rem;border-radius:2px}
.rule{height:2px;background:var(--ink);margin:.65rem 0 1.5rem}

.phases{display:flex;gap:.5rem;align-items:center;margin-bottom:1rem}
.pdot{width:11px;height:11px;border-radius:50%;background:var(--line);transition:background .25s;flex-shrink:0}
.pdot.active{background:var(--ink)}
.pdot.done{background:var(--ok)}
#plbl{font-family:'Space Mono',monospace;font-size:.68rem;letter-spacing:.08em;color:var(--ink2);margin-left:.25rem}

#stage{
  background:var(--ink);color:#fff;border-radius:8px;
  height:150px;display:flex;align-items:center;justify-content:center;
  font-family:'Space Mono',monospace;font-size:6rem;font-weight:700;
  margin-bottom:.9rem;transition:background .18s;user-select:none;-webkit-user-select:none;
}
#stage.idle{font-size:.82rem;letter-spacing:.1em;text-transform:uppercase;color:#888;font-weight:400;padding:1rem;text-align:center}
#stage.ok-fl{background:#14532d}
#stage.err-fl{background:#7f1d1d}

#trial-bar{
  display:flex;gap:.5rem;align-items:center;margin-bottom:.9rem;flex-wrap:wrap;
  font-family:'Space Mono',monospace;font-size:.7rem;letter-spacing:.05em;
  min-height:1.6rem;visibility:hidden;
}
#trial-bar.show{visibility:visible}
.chip{background:var(--ink);color:#fff;padding:.15rem .55rem;border-radius:3px;
  font-size:.65rem;text-transform:uppercase;letter-spacing:.1em;white-space:nowrap}
.meta{color:var(--ink2)}

#banner{
  font-size:.83rem;padding:.6rem .9rem;border-radius:5px;margin-bottom:.9rem;
  line-height:1.4;min-height:2.5rem;display:none;align-items:center;
  border-left:3px solid transparent;
}
#banner.show{display:flex}
#banner.ok  {background:#dcfce7;color:var(--ok); border-color:var(--ok)}
#banner.bad {background:#fee2e2;color:var(--err);border-color:var(--err)}
#banner.info{background:#dbeafe;color:var(--accent);border-color:var(--accent)}

.inp-block{
  background:var(--surf);border:1px solid var(--line);border-radius:8px;
  padding:1rem 1rem .9rem;margin-bottom:1.1rem;
}
.inp-lbl{font-size:.76rem;color:var(--ink2);display:block;margin-bottom:.5rem}
#resp{
  width:100%;font-family:'Space Mono',monospace;font-size:1.5rem;
  padding:.55rem .7rem;border:2px solid var(--line);border-radius:5px;
  outline:none;background:#fafafa;color:var(--ink);transition:border-color .15s;
  margin-bottom:.75rem;letter-spacing:.18em;-webkit-appearance:none;
}
#resp:focus{border-color:var(--accent)}
#resp:disabled{background:#f0f0f0;color:#bbb;cursor:not-allowed}
#btn-submit{
  width:100%;font-family:'Space Mono',monospace;font-size:.85rem;font-weight:700;
  letter-spacing:.08em;text-transform:uppercase;padding:.8rem 1rem;
  background:var(--accent);color:#fff;border:none;border-radius:5px;cursor:pointer;
  min-height:52px;-webkit-tap-highlight-color:transparent;transition:opacity .15s;
}
#btn-submit:active:not(:disabled){opacity:.75}
#btn-submit:disabled{opacity:.3;cursor:not-allowed}

.controls{
  background:var(--surf);border:1px solid var(--line);border-radius:8px;
  padding:.9rem 1rem;margin-bottom:1.25rem;
  display:flex;flex-wrap:wrap;gap:.8rem 1.25rem;align-items:flex-end;
}
.cg{display:flex;flex-direction:column;gap:.3rem}
.cg label{font-family:'Space Mono',monospace;font-size:.65rem;color:var(--ink2);
  letter-spacing:.06em;text-transform:uppercase}
.cg input{
  font-family:'Space Mono',monospace;font-size:.82rem;padding:.38rem .55rem;
  border:1px solid var(--line);border-radius:4px;outline:none;
  width:90px;background:#fafafa;-webkit-appearance:none;
}
.cg input:focus{border-color:var(--accent)}
.cg a{font-size:.68rem;color:var(--accent);text-decoration:none}
#btn-play{
  font-family:'Space Mono',monospace;font-size:.88rem;font-weight:700;
  letter-spacing:.1em;text-transform:uppercase;padding:.65rem 1.75rem;
  background:var(--ink);color:#fff;border:none;border-radius:5px;cursor:pointer;
  min-height:52px;-webkit-tap-highlight-color:transparent;transition:opacity .15s;
}
#btn-play:active:not(:disabled){opacity:.6}
#btn-play:disabled{opacity:.35;cursor:not-allowed}

.score-card{background:var(--surf);border:1px solid var(--line);border-radius:8px;overflow:hidden}
.score-ttl{font-family:'Space Mono',monospace;font-size:.62rem;letter-spacing:.12em;
  text-transform:uppercase;color:var(--ink2);padding:.7rem 1rem .2rem}
table{width:100%;border-collapse:collapse}
thead th{font-family:'Space Mono',monospace;font-size:.62rem;letter-spacing:.1em;text-transform:uppercase;
  color:var(--ink2);padding:.55rem 1rem;text-align:left;border-bottom:1px solid var(--line);background:#fafaf8}
tbody td{padding:.6rem 1rem;font-size:.88rem;border-bottom:1px solid #f0ede6}
tbody tr:last-child td{border-bottom:none}
td.n{font-family:'Space Mono',monospace;font-size:.82rem;font-weight:700}
tfoot tr{background:#f7f4ef;border-top:2px solid var(--line)}
tfoot td{padding:.65rem 1rem;font-family:'Space Mono',monospace;font-size:.82rem;font-weight:700}
tfoot td:first-child{font-size:.88rem;font-family:'Space Grotesk',sans-serif;font-weight:400}
</style>
</head>
<body>
<div id="wrap">

<header>
  <h1>WAIS-IV — <em>Dígitos</em></h1>
  <span class="tag">aleatorio</span>
</header>
<div class="rule"></div>

<div class="phases">
  <div class="pdot" id="p0"></div>
  <div class="pdot" id="p1"></div>
  <div class="pdot" id="p2"></div>
  <span id="plbl">—</span>
</div>

<div id="stage" class="idle">PULSA REPRODUCIR</div>

<div id="trial-bar">
  <span class="chip" id="tb-mode">—</span>
  <span class="meta">Longitud: <strong id="tb-len">—</strong></span>
  <span class="meta">·</span>
  <span class="meta">Ensayo <strong id="tb-t">—</strong>/2</span>
</div>

<div id="banner"></div>

<div class="inp-block">
  <label class="inp-lbl" id="resp-lbl" for="resp">Escribe los dígitos que escuchaste:</label>
  <input id="resp" type="text" inputmode="numeric" autocomplete="off"
         autocorrect="off" autocapitalize="off" spellcheck="false"
         disabled placeholder="———"/>
  <button id="btn-submit" disabled>Enviar y continuar</button>
</div>

<div class="controls">
  <div class="cg">
    <label for="lang-in">Voz (idioma)</label>
    <input id="lang-in" type="text" value="es-ES"/>
    <a href="https://www.andiamo.co.uk/resources/iso-language-codes/" target="_blank">Códigos →</a>
  </div>
  <div class="cg">
    <label for="age-in">Edad (años)</label>
    <input id="age-in" type="number" value="25" min="16" max="79" step="1"/>
  </div>
  <div class="cg" style="justify-content:flex-end">
    <button id="btn-play">▶ Reproducir</button>
  </div>
</div>

<div class="score-card">
  <div class="score-ttl">Tus Puntuaciones</div>
  <table>
    <thead><tr><th>Categoría</th><th>Bruta</th><th>CI est.</th></tr></thead>
    <tbody>
      <tr><td>Directo</td>  <td class="n" id="r0">0</td><td class="n" id="q0">0</td></tr>
      <tr><td>Inverso</td>  <td class="n" id="r1">0</td><td class="n" id="q1">0</td></tr>
      <tr><td>Secuencia</td><td class="n" id="r2">0</td><td class="n" id="q2">0</td></tr>
      <tr><td>Total</td>    <td class="n" id="rt">0</td><td class="n" id="qt">0</td></tr>
    </tbody>
    <tfoot>
      <tr><td>Punt. Escalar</td><td class="n" colspan="2" id="ss">0</td></tr>
    </tfoot>
  </table>
</div>

</div>
<script>
// ═══════════════════════════════════════════════════════════════
//  WAIS-IV Dígitos — Versión Española
//  Fix móvil: la voz se lanza "fire-and-forget" con setTimeouts
//  fijos. Nunca esperamos callbacks de SpeechSynthesis (no son
//  fiables en iOS Safari).
// ═══════════════════════════════════════════════════════════════

// ── Normas (bruta combinada → puntuación escalar) ───────────────
const NORMS={
  16:[1,1,1,1,1,1,1,1,1,1,1,1,1,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,19,19,19,19,19,19,19,19,19,19,19,19,19],
  18:[1,1,1,1,1,1,1,1,1,1,1,1,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19],
  20:[1,1,1,1,1,1,1,1,1,1,1,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19],
  25:[1,1,1,1,1,1,1,1,1,1,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19],
  30:[1,1,1,1,1,1,1,1,1,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19],
  35:[1,1,1,1,1,1,1,1,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19],
  45:[1,1,1,1,1,1,1,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19],
  55:[1,1,1,1,1,1,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19],
  65:[1,1,1,1,1,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19],
  70:[1,1,1,1,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19],
  75:[1,1,1,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19,19],
};
function ageKey(a){
  if(a<18)return 16;if(a<20)return 18;if(a<25)return 20;if(a<30)return 25;
  if(a<35)return 30;if(a<45)return 35;if(a<55)return 45;if(a<65)return 55;
  if(a<70)return 65;if(a<75)return 70;return 75;
}
function toSS(r,a){const t=NORMS[ageKey(a)];return t[Math.min(r,t.length-1)]}
function ssIQ(s){return 100+(s-10)*5}
function subIQ(r,mx,a){if(!r)return 0;const s=Math.max(1,Math.min(19,Math.round(1+(r/mx)*18)));return ssIQ(s)}

// ── Secuencia aleatoria (dígitos 1–9, sin repetición consecutiva) ─
function genSeq(n){
  const a=[];let p=-1;
  for(let i=0;i<n;i++){
    let d;do{d=1+Math.floor(Math.random()*9)}while(d===p);
    a.push(d);p=d;
  }return a;
}

// ── Voz: fire-and-forget, SIN esperar callback ──────────────────
// En iOS Safari, onend es poco fiable. Nunca bloqueamos la ejecución
// esperando que la voz termine; avanzamos siempre con setTimeout.
function trySpeak(text, lang){
  if(!window.speechSynthesis)return;
  try{
    // cancelamos lo pendiente para evitar cola acumulada
    speechSynthesis.cancel();
    const u=new SpeechSynthesisUtterance(String(text));
    u.lang=lang||'es-ES';
    u.rate=0.82;
    u.pitch=1;
    u.volume=1;
    speechSynthesis.speak(u);
  }catch(e){}
}

// Desbloqueo de audio en iOS (debe llamarse SÍNCRONAMENTE en el tap)
function unlockAudio(){
  if(!window.speechSynthesis)return;
  try{
    speechSynthesis.cancel();
    const u=new SpeechSynthesisUtterance('');
    u.volume=0;
    speechSynthesis.speak(u);
  }catch(e){}
}

// Helper de espera
function wait(ms){return new Promise(r=>setTimeout(r,ms))}

// ── Reproducir secuencia con timers fijos ───────────────────────
// Cada dígito se muestra DIGIT_MS milisegundos (visible en pantalla
// y la voz arranca al mismo tiempo). Luego pausa breve y sigue.
// Nunca esperamos respuesta de la voz → no se puede quedar colgado.
const DIGIT_MS = 1050; // tiempo de visualización por dígito
const GAP_MS   = 220;  // pausa entre dígitos

function playSeqTimers(seq, lang, onDone){
  let i=0;
  const stage=document.getElementById('stage');

  function step(){
    if(i>=seq.length){
      stage.textContent='?';
      stage.className='';
      onDone();
      return;
    }
    const d=seq[i++];
    stage.className='';
    stage.textContent=d;
    trySpeak(d, lang);                            // lanza voz, no espera
    setTimeout(()=>{
      stage.textContent='·';
      setTimeout(step, GAP_MS);
    }, DIGIT_MS);
  }
  step();
}

function playSeq(seq, lang){
  return new Promise(resolve=>playSeqTimers(seq, lang, resolve));
}

// ── Subtests ────────────────────────────────────────────────────
const TESTS=[
  {id:'fwd',lbl:'DIRECTO',   min:2,max:9,maxRaw:16},
  {id:'bwd',lbl:'INVERSO',   min:2,max:8,maxRaw:14},
  {id:'seq',lbl:'SECUENCIA', min:2,max:8,maxRaw:14},
];
const RESP_LBL={
  fwd:'Escribe los dígitos en el mismo orden:',
  bwd:'Escribe los dígitos en orden inverso (de atrás hacia adelante):',
  seq:'Escribe los dígitos ordenados de menor a mayor:',
};

// ── DOM ─────────────────────────────────────────────────────────
const stageEl =document.getElementById('stage');
const trialBar=document.getElementById('trial-bar');
const bannerEl=document.getElementById('banner');
const respEl  =document.getElementById('resp');
const btnSub  =document.getElementById('btn-submit');
const btnPlay =document.getElementById('btn-play');

function $id(id){return document.getElementById(id)}

// ── Estado ──────────────────────────────────────────────────────
let S={phase:-1,spanLen:2,trial:0,spanRes:[],seq:[],raw:[0,0,0],running:false};

// ── Dots ────────────────────────────────────────────────────────
function updateDots(){
  ['DIRECTO','INVERSO','SECUENCIA'].forEach((lbl,i)=>{
    const d=$id('p'+i);
    d.className='pdot'+(i<S.phase?' done':i===S.phase?' active':'');
  });
  $id('plbl').textContent=S.phase>=0&&S.phase<3?TESTS[S.phase].lbl:S.phase>=3?'COMPLETO':'—';
}
function allDone(){
  for(let i=0;i<3;i++)$id('p'+i).className='pdot done';
  $id('plbl').textContent='COMPLETO';
}

// ── Banner ──────────────────────────────────────────────────────
function showB(m,t){bannerEl.textContent=m;bannerEl.className='show '+t}
function hideB(){bannerEl.className=''}

// ── Puntuaciones ────────────────────────────────────────────────
function refreshScores(){
  const age=parseInt($id('age-in').value)||25;
  const[fw,bw,sq]=S.raw;
  const tot=fw+bw+sq,ss=toSS(tot,age);
  $id('r0').textContent=fw;  $id('q0').textContent=fw?subIQ(fw,16,age):0;
  $id('r1').textContent=bw;  $id('q1').textContent=bw?subIQ(bw,14,age):0;
  $id('r2').textContent=sq;  $id('q2').textContent=sq?subIQ(sq,14,age):0;
  $id('rt').textContent=tot; $id('qt').textContent=tot?ssIQ(ss):0;
  $id('ss').textContent=ss;
}

// ── Verificar respuesta ──────────────────────────────────────────
function checkAns(input){
  const c=input.replace(/\s/g,'');
  const d=S.seq.map(String).join('');
  const id=TESTS[S.phase].id;
  if(id==='fwd')return c===d;
  if(id==='bwd')return c===[...d].reverse().join('');
  return c===[...d].sort().join('');
}
function correctStr(){
  const d=S.seq.map(String).join('');
  const id=TESTS[S.phase].id;
  if(id==='fwd')return d.split('').join(' ');
  if(id==='bwd')return[...d].reverse().join(' ');
  return[...d].sort().join(' ');
}

// ── Ensayo ──────────────────────────────────────────────────────
async function runTrial(){
  const t=TESTS[S.phase];
  updateDots();
  trialBar.classList.add('show');
  $id('tb-mode').textContent=t.lbl;
  $id('tb-len').textContent=S.spanLen;
  $id('tb-t').textContent=S.trial+1;
  $id('resp-lbl').textContent=RESP_LBL[t.id];

  S.seq=genSeq(S.spanLen);
  respEl.disabled=true;respEl.value='';
  btnSub.disabled=true;btnPlay.disabled=true;
  hideB();
  stageEl.className='';stageEl.textContent='…';

  await wait(750);

  const lang=$id('lang-in').value||'es-ES';
  await playSeq(S.seq, lang);   // timers fijos, nunca se queda colgado

  respEl.disabled=false;btnSub.disabled=false;
  try{respEl.focus()}catch(e){}
}

// ── Enviar ───────────────────────────────────────────────────────
async function doSubmit(){
  const val=respEl.value.trim();
  if(!val)return;
  btnSub.disabled=true;respEl.disabled=true;

  const ok=checkAns(val);
  S.spanRes.push(ok);
  if(ok){
    S.raw[S.phase]++;
    stageEl.className='ok-fl';stageEl.textContent='✓';
    showB('✓ Correcto','ok');
  }else{
    stageEl.className='err-fl';stageEl.textContent='✗';
    showB('✗ Incorrecto — respuesta: '+correctStr(),'bad');
  }
  refreshScores();
  await wait(1700);

  S.trial++;
  const spanOver=(S.trial>=2);
  if(spanOver){
    S.trial=0;
    const anyOk=S.spanRes.some(Boolean);
    S.spanRes=[];
    const stop=!anyOk||S.spanLen>=t().max;
    if(stop){
      S.phase++;
      if(S.phase>=TESTS.length){
        stageEl.className='idle';stageEl.textContent='✓ COMPLETADO';
        hideB();showB('Prueba completada. Consulta tus puntuaciones abajo.','ok');
        trialBar.classList.remove('show');
        btnPlay.disabled=true;allDone();S.running=false;return;
      }
      S.spanLen=TESTS[S.phase].min;
      stageEl.className='idle';stageEl.textContent=TESTS[S.phase].lbl;
      showB('Iniciando: '+TESTS[S.phase].lbl,'info');
      await wait(1800);
    }else{
      S.spanLen++;
    }
  }
  hideB();
  await runTrial();
}
function t(){return TESTS[S.phase]}

// ── Botones ──────────────────────────────────────────────────────
btnPlay.addEventListener('click',()=>{
  if(S.running)return;
  unlockAudio();   // ← síncronamente en el tap, desbloquea iOS
  S={phase:0,spanLen:TESTS[0].min,trial:0,spanRes:[],seq:[],raw:[0,0,0],running:true};
  refreshScores();
  showB('Iniciando: '+TESTS[0].lbl,'info');
  setTimeout(async()=>{hideB();await runTrial();},600);
});

btnSub.addEventListener('click',doSubmit);
respEl.addEventListener('keydown',e=>{if(e.key==='Enter'&&!btnSub.disabled)doSubmit()});
$id('age-in').addEventListener('input',refreshScores);

updateDots();
</script>
</body>
</html>
