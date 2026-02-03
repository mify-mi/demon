<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>鬼滅×プログラミングタイピング</title>
<style>
body { background:#111; color:#0f0; font-family:monospace; text-align:center; }
#text { font-size:24px; margin:20px; word-break:break-all; }
.correct { color:#0f0; }
.wrong { color:#f33; }
</style>
</head>
<body>

<h1>🖥️ Typing Master × 鬼滅の刃</h1>
<p id="stage">Stage 1</p>
<p>Time: <span id="time"></span>s</p>
<div id="text"></div>
<input id="input" autofocus />

<p>Score: <span id="score">0</span> / Combo: <span id="combo">0</span></p>
<div id="result"></div>

<script>
// ステージごとの問題プール
const stages = [
  // Stage1: 名前＋短文＋簡単構文
  [
    "Tanjiro","Nezuko","Zenitsu","Inosuke",
    "全集中！水の呼吸","兄妹の絆は最強","let x = 10"
  ],
  // Stage2: if/for/while＋キャラ名＋セリフ
  [
    "if(condition)","for(let i=0;i<10;i++)","while(true)",
    "Kyojuro","Giyu","心を燃やせ！"
  ],
  // Stage3: 配列・オブジェクト＋キャラ＋セリフ
  [
    "array.push(item)","obj.key=value","arr.filter(x=>x>0)",
    "Shinobu","Mitsuri","仲間を守るのだ！"
  ],
  // Stage4: ES6構文＋キャラ＋セリフ
  [
    "async function fetchData()","const add = (a,b)=>a+b","await fetch(url)",
    "Rengoku","Tengen","心を燃やせ！死んでも後悔はない"
  ]
];

let stage = 0;
let time, timer;
let text = "", index = 0;
let score = 0, combo = 0, total = 0, correct = 0;

function nextWord(){
  const pool = stages[stage];
  text = pool[Math.floor(Math.random()*pool.length)];
  index = 0;
  render();
}

function startStage(){
  time = 60 - stage*5;
  document.getElementById("time").textContent = time;
  nextWord();
}

function render(){
  document.getElementById("text").innerHTML =
    text.split("").map((c,i)=>{
      if(i<index) return `<span class="correct">${c}</span>`;
      return c;
    }).join("");
}

document.getElementById("input").addEventListener("keydown", e=>{
  if(time<=0) return;
  if(!timer){
    timer = setInterval(()=>{
      time--;
      document.getElementById("time").textContent = time;
      if(time<=0) finishStage();
    },1000);
  }

  const key = e.key;
  total++;

  if(key === text[index]){
    index++;
    correct++;
    combo++;
    score += 10*combo;
    if(index===text.length) nextWord();
  }else{
    combo = 0;
  }

  document.getElementById("score").textContent = score;
  document.getElementById("combo").textContent = combo;
  render();
});

function finishStage(){
  clearInterval(timer);
  timer=null;
  const wpm = Math.floor((correct/5)/((60-time)/60));
  const acc = Math.floor(correct/total*100);
  let rank="C";
  if(wpm>=80 && acc>=98) rank="S";
  else if(wpm>=60 && acc>=95) rank="A";
  else if(wpm>=40 && acc>=90) rank="B";

  document.getElementById("result").innerHTML = `
    <h2>Stage ${stage+1} Clear!</h2>
    WPM: ${wpm}<br>
    Accuracy: ${acc}%<br>
    Rank: <b>${rank}</b><br>
    <button onclick="nextStage()">Next Stage</button>
  `;
}

function nextStage(){
  stage++;
  if(stage>=stages.length){
    document.getElementById("result").innerHTML="<h2>🎉 All Stages Clear!</h2>";
    return;
  }
  document.getElementById("result").innerHTML="";
  startStage();
}

startStage();
</script>
</body>
</html>
