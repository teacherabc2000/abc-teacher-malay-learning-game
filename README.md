# abc-teacher-malay-learning-game
Interactive Bahasa Melayu and Numbers learning game for preschool children aged 3-5 years old.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Jom Belajar Bahasa Melayu & Nombor</title>
<style>
body{font-family:Arial,sans-serif;background:#f7f0ff;margin:0;text-align:center}
.card{max-width:900px;margin:20px auto;background:white;padding:20px;border-radius:16px;box-shadow:0 2px 10px rgba(0,0,0,.15)}
button{padding:12px 20px;font-size:18px;border:none;border-radius:10px;cursor:pointer}
input{padding:10px;font-size:18px}
.progress{height:20px;background:#ddd;border-radius:10px;overflow:hidden}
.bar{height:100%;background:#4caf50;width:0%}
.hidden{display:none}
.choice{display:block;margin:10px auto;padding:10px;background:#e8f5ff;width:60%}
#feedback{font-size:28px;font-weight:bold;margin:10px}
</style>
</head>
<body>
<div class="card" id="setup">
<h1>Jom Belajar Bahasa Melayu & Nombor</h1>
<input id="name" placeholder="Nama Murid"><br><br>
<label>Game Time (minutes): </label>
<input id="mins" type="number" value="15"><br><br>
<button onclick="startGame()">Mula</button>
</div>

<div class="card hidden" id="game">
<h2 id="welcome"></h2>
<div>Soalan <span id="qnum"></span>/30 | Markah: <span id="score">0</span> | Masa: <span id="time"></span></div>
<div class="progress"><div class="bar" id="bar"></div></div>
<h3 id="question"></h3>
<div id="answers"></div>
<div id="feedback"></div>
</div>

<div class="card hidden" id="end">
<h1>Tamat!</h1>
<h2 id="final"></h2>
<button onclick="location.reload()">Main Lagi</button>
<button onclick="window.print()">Print Certificate</button>
</div>

<script>
let score=0,current=0,timer;
const questions=[];
const vocab=[["Kucing","Cat"],["Ayam","Chicken"],["Burung","Bird"],["Ikan","Fish"],["Gajah","Elephant"]];

for(let i=1;i<=20;i++){
 let next=i<20?i+1:i-1;
 questions.push({q:`Apakah nombor selepas ${i}?`,a:String(i+1<=20?i+1:20),c:[String(i),String(next),String(i+2>20?20:i+2)]});
}
vocab.forEach(v=>questions.push({q:`Apakah maksud "${v[0]}"?`,a:v[1],c:["Dog","Book","Car"]}));
while(questions.length<30){
 questions.push({q:"Warna manakah ini? (Merah = Red)",a:"Red",c:["Blue","Green","Yellow"]});
}
questions.sort(()=>Math.random()-0.5);

function startGame(){
 document.getElementById("setup").classList.add("hidden");
 document.getElementById("game").classList.remove("hidden");
 document.getElementById("welcome").innerText="Selamat Datang, "+document.getElementById("name").value+"!";
 let sec=(+document.getElementById("mins").value||15)*60;
 timer=setInterval(()=>{
   sec--;
   document.getElementById("time").innerText=Math.floor(sec/60)+":"+String(sec%60).padStart(2,"0");
   if(sec<=0){finish();}
 },1000);
 showQ();
}

function showQ(){
 if(current>=30){finish();return;}
 let q=questions[current];
 document.getElementById("qnum").innerText=current+1;
 document.getElementById("question").innerText=q.q;
 document.getElementById("bar").style.width=((current)/30*100)+"%";
 let opts=[q.a,...q.c].sort(()=>Math.random()-0.5);
 let a=document.getElementById("answers");
 a.innerHTML="";
 opts.forEach(o=>{
   let b=document.createElement("button");
   b.className="choice";
   b.innerText=o;
   b.onclick=()=>answer(o===q.a);
   a.appendChild(b);
 });
}

function answer(correct){
 let f=document.getElementById("feedback");
 if(correct){
   score++;
   document.getElementById("score").innerText=score;
   f.innerText="🎉 Hebat!";
 }else{
   f.innerText="🙂 Cuba Lagi!";
 }
 setTimeout(()=>{
   f.innerText="";
   current++;
   showQ();
 },800);
}

function finish(){
 clearInterval(timer);
 document.getElementById("game").classList.add("hidden");
 document.getElementById("end").classList.remove("hidden");
 let pct=Math.round(score/30*100);
 let stars=pct>=90?"⭐⭐⭐⭐⭐":pct>=80?"⭐⭐⭐⭐":pct>=70?"⭐⭐⭐":pct>=60?"⭐⭐":"⭐";
 document.getElementById("final").innerHTML=`Nama: ${document.getElementById("name").value}<br>Markah: ${score}/30<br>${pct}%<br>${stars}`;
}
</script>
</body>
</html>
