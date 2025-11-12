<!DOCTYPE html>
<html lang="cs">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Team Quiz Challenge</title>
<meta name="author" content="Tomas">
<style>
body{font-family:Inter,Arial,sans-serif;background:linear-gradient(180deg,#dff6ff,#f7fbff);margin:0;padding:20px;display:flex;justify-content:center;align-items:center;min-height:100vh}
.wrap{max-width:900px;width:100%;background:white;padding:20px;border-radius:16px;box-shadow:0 12px 30px rgba(0,0,0,0.08)}
.teams{display:flex;justify-content:space-between;margin-bottom:20px}
.team{flex:1;text-align:center;background:#f0f8ff;padding:10px;border-radius:10px;margin:0 10px;font-size:14px}
.question{font-weight:700;margin-bottom:10px;font-size:26px}
.translation{font-weight:400;font-size:16px;color:#555;margin-bottom:10px;font-style:italic}
.choices, .custom-answer{display:flex;flex-direction:column;gap:12px;font-size:22px}
.choice, #submitAnswer{background:#fff;border:2px solid transparent;padding:12px;border-radius:10px;cursor:pointer;transition:0.3s}
.choice:hover, #submitAnswer:hover{transform:translateY(-3px)}
.correct{border-color:green;background:#eaffea}
.wrong{border-color:red;background:#ffeaea}
.timer{font-weight:700;margin-bottom:10px;color:#444;font-size:28px}
.team-name{font-size:26px;font-weight:700;margin-bottom:10px;text-align:center}
.score{font-size:14px}
.double-points{color:#ff0000;font-weight:bold;font-size:16px;margin-bottom:5px}
.triple-points{color:#ff4500;font-weight:bold;font-size:16px;margin-bottom:5px}
.question img{max-width:120px; display:inline-block; margin-left:10px; vertical-align:middle; border-radius:5px;}
input[type=text]{padding:10px;font-size:18px;border-radius:8px;border:1px solid #ccc;}
</style>
</head>
<body>
<!-- Tento quiz vytvořil Tomas -->
<div class="wrap">
  <div class="teams">
    <div class="team">
      <h2>Team A</h2>
      <div class="score">Score: <span id="scoreA">0</span></div>
    </div>
    <div class="team">
      <h2>Team B</h2>
      <div class="score">Score: <span id="scoreB">0</span></div>
    </div>
  </div>
  <div id="game"></div>
</div>
<script>
function shuffle(array){for(let i=array.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[array[i],array[j]]=[array[j],array[i]];} return array;}

const imageSets={
'Zeměpis':['https://upload.wikimedia.org/wikipedia/commons/thumb/a/af/Paris_vue_d%27ensemble_tour_Eiffel.jpg/120px-Paris_vue_d%27ensemble_tour_Eiffel.jpg'],
'Přírodopis':['https://upload.wikimedia.org/wikipedia/commons/thumb/0/02/OSIRIS_Mars_true_color.jpg/120px-OSIRIS_Mars_true_color.jpg'],
'Dějepis':['https://upload.wikimedia.org/wikipedia/commons/thumb/3/3d/Christopher_Columbus.jpg/120px-Christopher_Columbus.jpg'],
'Jazyky':['https://upload.wikimedia.org/wikipedia/commons/thumb/4/4f/Money_Icon.png/120px-Money_Icon.png'],
'Tělesná výchova':['https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Football_pictogram.svg/120px-Football_pictogram.svg.png']
};

const teamAQuestions=shuffle([
{q:"What is the capital of France? (Zeměpis)", translation:"Jaké je hlavní město Francie?", choices:["London","Berlin","Paris","Rome"], correct:2, points:5, double:false, time:25, subject:'Zeměpis'},
{q:"Write a sentence using the word 'although'. (Jazyky)", translation:"Napiš větu s použitím slova 'although'.", choices:null, correct:null, points:25, triple:true, time:40, subject:'Jazyky'},
{q:"Who invented football? (Tělesná výchova)", translation:"Kdo vynalezl fotbal?", choices:["FIFA","James Naismith","Camden","England"], correct:3, points:5, double:true, time:30, subject:'Tělesná výchova'}
]);

const teamBQuestions=shuffle([
{q:"Complete with the correct word: I don't have ___ money. (Jazyky)", translation:"Doplň správně: Nemám ___ peníze.", choices:["some","any","a few","an"], correct:1, points:5, double:false, time:25, subject:'Jazyky'},
{q:"Write a paragraph using past perfect tense. (Jazyky)", translation:"Napiš odstavec s použitím past perfect tense.", choices:null, correct:null, points:25, triple:true, time:40, subject:'Jazyky'},
{q:"Which player scored the most goals in 2020? (Tělesná výchova)", translation:"Který hráč vstřelil nejvíce gólů v roce 2020?", choices:["Messi","Ronaldo","Lewandowski","Mbappé"], correct:2, points:5, double:false, time:25, subject:'Tělesná výchova'}
]);

let teamTurn='A', idxA=0, idxB=0, scoreA=0, scoreB=0, timer;
const game=document.getElementById('game');

function renderQuestion(){
clearTimeout(timer);
const qSet=teamTurn==='A'?teamAQuestions:teamBQuestions;
const idx=teamTurn==='A'?idxA:idxB;
if(idx>=qSet.length){if(teamTurn==='A') teamTurn='B'; else teamTurn='A'; if(idxA>=teamAQuestions.length && idxB>=teamBQuestions.length){idxA=0; idxB=0;}}
const q=qSet[idx];
let timeLeft=q.time;
const doubleText=q.double?"<div class='double-points'>DOUBLE POINTS!</div>":"";
const tripleText=q.triple?"<div class='triple-points'>TRIPLE POINTS!</div>":"";
const imgs=imageSets[q.subject]||[];
const randomImg=imgs.length>0?imgs[Math.floor(Math.random()*imgs.length)]:'';
const imgTag=randomImg?`<img src='${randomImg}' alt='image'>`:'';

let content=`${doubleText}${tripleText}<div class='team-name'>${teamTurn}</div><div class='timer'>Time left: <span id='time'>${timeLeft}</span>s</div><div class='question'>${q.q}${imgTag}</div><div class='translation'>${q.translation}</div>`;
if(q.choices){content+=`<div class='choices'>${q.choices.map((c,i)=>`<div class='choice' data-i='${i}'>${c}</div>`).join('')}</div>`;}else{content+=`<div class='custom-answer'><input type='text' id='customAnswer' placeholder='Napiš odpověď'><button id='submitAnswer'>Odeslat</button></div>`;}
game.innerHTML=content;

const timeDisplay=document.getElementById('time');
timer=setInterval(()=>{timeLeft--; timeDisplay.textContent=timeLeft; if(timeLeft<=0){clearInterval(timer);markTimeout(q);}},1000);
setTimeout(()=>{if(timeLeft>0){clearInterval(timer);markTimeout(q);}},(q.time+5)*1000);

if(q.choices){document.querySelectorAll('.choice').forEach(el=>{el.addEventListener('click',()=>{clearInterval(timer); const chosen=Number(el.dataset.i); if(q.correct!==null && chosen===q.correct){el.classList.add('correct'); let pts=q.double?q.points*2:(q.triple?q.points*3:q.points); if(teamTurn==='A'){scoreA+=pts; document.getElementById('scoreA').textContent=scoreA;}else{scoreB+=pts; document.getElementById('scoreB').textContent=scoreB;}}else if(q.correct!==null){el.classList.add('wrong'); document.querySelector(`.choice[data-i='${q.correct}']`).classList.add('correct');} document.querySelectorAll('.choice').forEach(c=>c.style.pointerEvents='none'); setTimeout(nextQuestion,2000);});});}
else{document.getElementById('submitAnswer').addEventListener('click',()=>{clearInterval(timer); alert('Odpověď odeslána: '+document.getElementById('customAnswer').value); nextQuestion();});}}

function markTimeout(q){document.querySelectorAll('.choice').forEach(c=>c.style.pointerEvents='none'); if(q.correct!==null){document.querySelector(`.choice[data-i='${q.correct}']`).classList.add('correct');} setTimeout(nextQuestion,2000);}
function nextQuestion(){if(teamTurn==='A'){idxA++; teamTurn='B';}else{idxB++; teamTurn='A';} renderQuestion();}

renderQuestion();
</script>
</body>
</html>
