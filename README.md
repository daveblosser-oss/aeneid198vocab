# aeneid198vocab[index.html.html](https://github.com/user-attachments/files/26576007/index.html.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aeneid Vocabulary Gimkit — Book I</title>
<style>
  :root {
    --purple-dark: #3C3489;
    --purple-mid: #534AB7;
    --purple-light: #EEEDFE;
    --purple-text: #26215C;
    --teal: #0F6E56;
    --teal-light: #E1F5EE;
    --teal-text: #085041;
    --red-light: #FCEBEB;
    --red-text: #791F1F;
    --red-border: #A32D2D;
    --bg: #faf9f6;
    --bg2: #f0ede6;
    --border: rgba(0,0,0,0.12);
    --text: #1a1a18;
    --text2: #5a5850;
    --text3: #9a9890;
    --card: #ffffff;
    --radius: 12px;
    --radius-sm: 8px;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: Georgia, 'Times New Roman', serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    display: flex;
    align-items: flex-start;
    justify-content: center;
    padding: 2rem 1rem 4rem;
  }
  .container { width: 100%; max-width: 540px; }
  .screen { display: none; }
  .screen.active { display: block; }

  .header { text-align: center; margin-bottom: 2rem; padding-top: 1rem; }
  .eyebrow { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif; font-size: 11px; letter-spacing: 0.12em; color: var(--text3); text-transform: uppercase; margin-bottom: 6px; }
  .header-title { font-size: 30px; color: var(--text); line-height: 1.2; }
  .header-sub { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif; font-size: 14px; color: var(--text2); margin-top: 6px; }

  .card { background: var(--card); border: 1px solid var(--border); border-radius: var(--radius); padding: 1.25rem; margin-bottom: 1rem; }

  button { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif; cursor: pointer; }
  .btn { display: inline-block; padding: 10px 22px; border: 1px solid rgba(0,0,0,0.2); border-radius: var(--radius-sm); background: transparent; color: var(--text); font-size: 15px; transition: background 0.15s; }
  .btn:hover { background: var(--bg2); }
  .btn:active { transform: scale(0.98); }
  .btn-primary { background: var(--purple-mid); color: var(--purple-light); border-color: var(--purple-mid); }
  .btn-primary:hover { background: var(--purple-dark); border-color: var(--purple-dark); }
  .btn-primary:disabled { background: var(--bg2); color: var(--text3); border-color: var(--border); cursor: default; }

  .choice-btn { display: block; width: 100%; text-align: left; padding: 13px 16px; margin-bottom: 10px; border: 1px solid var(--border); border-radius: var(--radius-sm); background: var(--card); color: var(--text); font-size: 15px; transition: background 0.12s; }
  .choice-btn:hover:not(:disabled) { background: var(--bg2); }
  .choice-btn.correct { background: var(--teal-light); border-color: var(--teal); color: var(--teal-text); }
  .choice-btn.wrong { background: var(--red-light); border-color: var(--red-border); color: var(--red-text); }
  .choice-btn:disabled { cursor: default; }

  .stat-bar { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-bottom: 1.25rem; }
  .stat { background: var(--bg2); border-radius: var(--radius-sm); padding: 10px 12px; text-align: center; }
  .stat-label { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif; font-size: 11px; color: var(--text3); letter-spacing: 0.06em; text-transform: uppercase; margin-bottom: 4px; }
  .stat-val { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif; font-size: 22px; font-weight: 500; }

  .progress-bar { height: 5px; background: var(--bg2); border-radius: 3px; margin-bottom: 1.25rem; overflow: hidden; }
  .progress-fill { height: 100%; background: var(--purple-mid); border-radius: 3px; transition: width 0.3s ease; }

  .feedback { padding: 11px 15px; border-radius: var(--radius-sm); font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif; font-size: 14px; margin-bottom: 1rem; display: none; }
  .feedback.show { display: block; }
  .feedback.correct { background: var(--teal-light); color: var(--teal-text); }
  .feedback.wrong { background: var(--red-light); color: var(--red-text); }

  .q-word { font-size: 38px; color: var(--text); margin-bottom: 4px; }
  .q-context { font-size: 13px; color: var(--text3); font-style: italic; }

  .tag { display: inline-block; font-size: 13px; padding: 3px 10px; border-radius: 20px; background: var(--purple-light); color: var(--purple-text); margin: 3px; }

  .shop-item { display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 13px 0; border-bottom: 1px solid var(--border); }
  .shop-item:last-child { border-bottom: none; }

  .review-row { display: flex; justify-content: space-between; align-items: baseline; padding: 8px 0; border-bottom: 1px solid var(--border); font-size: 14px; }
  .review-row:last-child { border-bottom: none; }
  .review-word { font-size: 17px; }

  .final-cash { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif; font-size: 52px; font-weight: 500; color: var(--purple-mid); margin: 8px 0; }
  .section-label { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif; font-size: 11px; letter-spacing: 0.08em; text-transform: uppercase; color: var(--text3); margin-bottom: 10px; }
  .sans { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif; }
</style>
</head>
<body>
<div class="container">

  <div id="start-screen" class="screen active">
    <div class="header">
      <div class="eyebrow">Aeneid &middot; Book I &middot; Lines 198&ndash;207</div>
      <h1 class="header-title">Vocabulary Gimkit</h1>
      <p class="header-sub">Answer correctly to earn sestertii. Visit the shop to boost your earnings.</p>
    </div>
    <div style="text-align:center;margin-bottom:2rem;">
      <button class="btn btn-primary" onclick="startGame()" style="font-size:16px;padding:13px 36px;">Start game</button>
    </div>
    <div class="card">
      <div class="section-label">Vocabulary covered</div>
      <div id="word-list"></div>
    </div>
  </div>

  <div id="game-screen" class="screen">
    <div class="stat-bar">
      <div class="stat"><div class="stat-label">Cash</div><div class="stat-val" id="cash-display">$0</div></div>
      <div class="stat"><div class="stat-label">Streak</div><div class="stat-val" id="streak-display">0</div></div>
      <div class="stat"><div class="stat-label">Question</div><div class="stat-val" id="q-display">1/15</div></div>
    </div>
    <div class="progress-bar"><div class="progress-fill" id="progress-fill" style="width:0%"></div></div>
    <div class="card">
      <div class="section-label" style="margin-bottom:6px;">What does this word mean?</div>
      <div class="q-word" id="question-word"></div>
      <div class="q-context" id="question-context"></div>
    </div>
    <div id="choices"></div>
    <div id="feedback" class="feedback"></div>
    <div style="display:flex;gap:10px;margin-top:0.5rem;align-items:center;">
      <button class="btn btn-primary" id="next-btn" onclick="nextQuestion()" style="display:none;flex:1;">Next question</button>
      <button class="btn" onclick="openShop()" style="font-size:13px;padding:8px 16px;">Shop</button>
    </div>
  </div>

  <div id="shop-screen" class="screen">
    <div style="display:flex;align-items:center;gap:12px;margin-bottom:1.5rem;">
      <button class="btn" onclick="closeShop()" style="padding:7px 16px;font-size:13px;">&larr; Back</button>
      <span style="font-size:20px;">Shop</span>
      <span style="margin-left:auto;font-weight:500;" class="sans" id="shop-cash"></span>
    </div>
    <div class="card">
      <div id="shop-items"></div>
    </div>
  </div>

  <div id="end-screen" class="screen">
    <div class="header">
      <div class="eyebrow">Game over</div>
      <h2 class="header-title">Final score</h2>
    </div>
    <div class="card" style="text-align:center;">
      <div class="final-cash" id="final-cash"></div>
      <div class="sans" style="font-size:14px;color:var(--text2);" id="final-stats"></div>
    </div>
    <div style="display:flex;gap:10px;margin:0 0 1.5rem;">
      <button class="btn btn-primary" onclick="restartGame()" style="flex:1;">Play again</button>
    </div>
    <div class="card">
      <div class="section-label">Words to review</div>
      <div id="review-list"></div>
    </div>
  </div>

</div>
<script>
var vocab = [
  {word:"socii",def:"allies, comrades",context:"O socii\u2014",distractors:["enemies","gods","sailors"]},
  {word:"ignari",def:"ignorant, unaware",context:"neque enim ignari sumus ante malorum",distractors:["afraid","worthy","forgetful"]},
  {word:"graviora",def:"heavier, worse things",context:"O passi graviora",distractors:["greater things","braver things","earlier things"]},
  {word:"finem",def:"end, limit",context:"dabit deus his quoque finem",distractors:["beginning","glory","strength"]},
  {word:"rabiem",def:"rage, madness",context:"Scyllaeam rabiem",distractors:["cave","rocks","sea"]},
  {word:"penitus",def:"deep within, far inside",context:"penitusque sonantis",distractors:["loudly","slowly","clearly"]},
  {word:"scopulos",def:"rocks, crags",context:"penitusque sonantis scopulos",distractors:["waves","shores","islands"]},
  {word:"revocate",def:"call back, rouse",context:"revocate animos",distractors:["abandon","remember","fear"]},
  {word:"animos",def:"spirits, courage",context:"revocate animos",distractors:["ships","arms","gods"]},
  {word:"maestum",def:"sad, sorrowful",context:"maestumque timorem",distractors:["great","bitter","sudden"]},
  {word:"timorem",def:"fear",context:"maestumque timorem mittite",distractors:["grief","anger","hope"]},
  {word:"mittite",def:"put aside, send away",context:"maestumque timorem mittite",distractors:["hold onto","increase","remember"]},
  {word:"forsan",def:"perhaps, maybe",context:"forsan et haec olim meminisse iuvabit",distractors:["certainly","never","always"]},
  {word:"meminisse",def:"to remember",context:"haec olim meminisse iuvabit",distractors:["to forget","to regret","to tell"]},
  {word:"iuvabit",def:"it will please, delight",context:"meminisse iuvabit",distractors:["it will hurt","it will bore","it will shame"]},
  {word:"casus",def:"misfortunes, chances",context:"Per varios casus",distractors:["victories","journeys","days"]},
  {word:"discrimina",def:"crises, dangers",context:"per tot discrimina rerum",distractors:["joys","victories","questions"]},
  {word:"tendimus",def:"we press on, strive",context:"tendimus in Latium",distractors:["we sail","we arrive","we flee"]},
  {word:"sedes",def:"seats, homes, resting place",context:"sedes ubi fata quietas ostendunt",distractors:["gods","shores","battles"]},
  {word:"quietas",def:"peaceful, calm",context:"sedes quietas",distractors:["glorious","ancient","distant"]},
  {word:"ostendunt",def:"they show, point out",context:"ubi fata quietas ostendunt",distractors:["they hide","they deny","they promise"]},
  {word:"fas",def:"divine law, what is right",context:"illic fas regna resurgere Troiae",distractors:["fate","hope","land"]},
  {word:"resurgere",def:"to rise again",context:"fas regna resurgere Troiae",distractors:["to fall","to begin","to end"]},
  {word:"durate",def:"endure! hold on!",context:"Durate, et vosmet rebus servate secundis",distractors:["hurry!","fight!","weep!"]},
  {word:"secundis",def:"favorable, prosperous",context:"rebus servate secundis",distractors:["difficult","ancient","final"]}
];

var roots = {
  "socii":"from socius (partner)","ignari":"from gnarus (knowing)","graviora":"from gravis (heavy)",
  "finem":"from finis (end)","rabiem":"from rabies (madness)","penitus":"from penus (inner)",
  "scopulos":"from scopulus (rock)","revocate":"from vocare (to call)","animos":"from animus (spirit)",
  "maestum":"from maestus (sad)","timorem":"from timor (fear)","mittite":"from mittere (to send)",
  "forsan":"from fors (chance)","meminisse":"from memini (I remember)","iuvabit":"from iuvare (to please)",
  "casus":"from cadere (to fall)","discrimina":"from discernere (to separate)","tendimus":"from tendere (to stretch)",
  "sedes":"from sedere (to sit)","quietas":"from quies (rest)","ostendunt":"from ostendere (to show)",
  "fas":"untranslatable divine concept","resurgere":"from surgere (to rise)","durate":"from durare (to endure)",
  "secundis":"from sequi (to follow)"
};

var shopItems = [
  {id:"double",name:"Double cash",desc:"2x earnings per correct answer",price:200,owned:false},
  {id:"streak",name:"Streak saver",desc:"Keep your streak on one wrong answer",price:150,owned:false},
  {id:"hint",name:"Latin root hint",desc:"See the word's root before answering",price:100,owned:false}
];

var state = {};

function shuffle(arr) {
  var a = arr.slice(), i, j, t;
  for (i = a.length - 1; i > 0; i--) {
    j = Math.floor(Math.random() * (i + 1));
    t = a[i]; a[i] = a[j]; a[j] = t;
  }
  return a;
}

function getItem(id) {
  for (var i = 0; i < shopItems.length; i++) if (shopItems[i].id === id) return shopItems[i];
  return null;
}

function show(id) {
  var ss = document.querySelectorAll('.screen');
  for (var i = 0; i < ss.length; i++) ss[i].classList.remove('active');
  document.getElementById(id).classList.add('active');
}

function startGame() {
  state = {cash:0,streak:0,multiplier:1,streakSaved:false,qIndex:0,total:0,correct:0,missed:[],queue:shuffle(vocab).slice(0,15),answered:false};
  for (var i = 0; i < shopItems.length; i++) shopItems[i].owned = false;
  show('game-screen');
  renderQuestion();
}

function restartGame() { startGame(); }

function renderQuestion() {
  var q = state.queue[state.qIndex];
  state.answered = false;
  document.getElementById('q-display').textContent = (state.qIndex+1)+'/'+state.queue.length;
  document.getElementById('cash-display').textContent = '$'+state.cash;
  document.getElementById('streak-display').textContent = state.streak;
  document.getElementById('progress-fill').style.width = (state.qIndex/state.queue.length*100)+'%';
  document.getElementById('question-word').textContent = q.word;
  var hint = getItem('hint');
  document.getElementById('question-context').textContent = (hint && hint.owned && roots[q.word]) ? roots[q.word]+' \u00b7 '+q.context : q.context;
  var fb = document.getElementById('feedback');
  fb.className = 'feedback'; fb.textContent = '';
  document.getElementById('next-btn').style.display = 'none';
  var div = document.getElementById('choices');
  div.innerHTML = '';
  var choices = shuffle([q.def].concat(q.distractors));
  for (var c = 0; c < choices.length; c++) {
    (function(ch) {
      var btn = document.createElement('button');
      btn.className = 'choice-btn';
      btn.textContent = ch;
      btn.onclick = function() { handleAnswer(ch, q, btn); };
      div.appendChild(btn);
    })(choices[c]);
  }
}

function handleAnswer(chosen, q, btn) {
  if (state.answered) return;
  state.answered = true;
  state.total++;
  var ok = chosen === q.def;
  var fb = document.getElementById('feedback');
  var btns = document.querySelectorAll('.choice-btn');
  for (var i = 0; i < btns.length; i++) {
    btns[i].disabled = true;
    if (btns[i].textContent === q.def) btns[i].className = 'choice-btn correct';
  }
  if (ok) {
    state.correct++;
    state.streak++;
    var earned = Math.round(50 * state.multiplier * (1 + Math.min(state.streak-1,4)*0.1));
    state.cash += earned;
    btn.className = 'choice-btn correct';
    fb.className = 'feedback correct show';
    fb.textContent = '+$'+earned+(state.streak>1 ? '  \u00b7  streak \u00d7'+state.streak : '')+'  \u2014  correct!';
  } else {
    btn.className = 'choice-btn wrong';
    var saver = getItem('streak');
    if (saver && saver.owned && !state.streakSaved) {
      state.streakSaved = true;
      fb.className = 'feedback wrong show';
      fb.textContent = 'Wrong \u2014 streak saver used! Correct: '+q.def;
    } else {
      state.streak = 0; state.streakSaved = false;
      fb.className = 'feedback wrong show';
      fb.textContent = 'Not quite. Correct: '+q.def;
    }
    state.missed.push(q);
  }
  document.getElementById('cash-display').textContent = '$'+state.cash;
  document.getElementById('streak-display').textContent = state.streak;
  document.getElementById('next-btn').style.display = 'block';
}

function nextQuestion() {
  state.qIndex++;
  if (state.qIndex >= state.queue.length) { endGame(); return; }
  renderQuestion();
}

function endGame() {
  show('end-screen');
  document.getElementById('final-cash').textContent = '$'+state.cash;
  document.getElementById('final-stats').textContent = state.correct+' correct out of '+state.total+' questions';
  var rev = document.getElementById('review-list');
  if (!state.missed.length) {
    rev.innerHTML = '<p class="sans" style="color:var(--text2);font-size:14px;">Perfect score \u2014 no words to review!</p>';
  } else {
    var h = '';
    for (var i = 0; i < state.missed.length; i++)
      h += '<div class="review-row"><span class="review-word">'+state.missed[i].word+'</span><span class="sans" style="color:var(--text2);">'+state.missed[i].def+'</span></div>';
    rev.innerHTML = h;
  }
}

function openShop() {
  document.getElementById('shop-cash').textContent = '$'+state.cash;
  var h = '';
  for (var i = 0; i < shopItems.length; i++) {
    var it = shopItems[i];
    var canBuy = !it.owned && state.cash >= it.price;
    h += '<div class="shop-item">'+
      '<div><div style="font-weight:500;margin-bottom:2px;">'+it.name+'</div>'+
      '<div style="font-size:13px;color:var(--text2);">'+it.desc+'</div></div>'+
      '<button class="btn '+(it.owned?'':'btn-primary')+'" onclick="buyItem(\''+it.id+'\')" '+((!canBuy||it.owned)?'disabled':'')+' style="font-size:13px;padding:7px 14px;white-space:nowrap;">'+
      (it.owned?'Owned':'$'+it.price)+'</button></div>';
  }
  document.getElementById('shop-items').innerHTML = h;
  show('shop-screen');
}

function buyItem(id) {
  var it = getItem(id);
  if (!it || it.owned || state.cash < it.price) return;
  state.cash -= it.price; it.owned = true;
  if (id === 'double') state.multiplier = 2;
  openShop();
}

function closeShop() { show('game-screen'); renderQuestion(); }

var wl = document.getElementById('word-list');
for (var i = 0; i < vocab.length; i++) {
  var t = document.createElement('span');
  t.className = 'tag'; t.textContent = vocab[i].word;
  wl.appendChild(t);
}
</script>
</body>
</html>
