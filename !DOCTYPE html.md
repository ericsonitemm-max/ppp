<!DOCTYPE html>

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Super Quiz 💙</title>



<style>

body{

&nbsp; margin:0;

&nbsp; font-family:Arial, sans-serif;

&nbsp; background:linear-gradient(135deg,#1e90ff,#00bfff);

&nbsp; display:flex;

&nbsp; justify-content:center;

&nbsp; align-items:center;

&nbsp; height:100vh;

&nbsp; color:white;

&nbsp; overflow:hidden;

&nbsp; transition:0.5s;

}



.card{

&nbsp; background:rgba(255,255,255,0.15);

&nbsp; backdrop-filter:blur(15px);

&nbsp; padding:30px;

&nbsp; border-radius:20px;

&nbsp; width:90%;

&nbsp; max-width:400px;

&nbsp; text-align:center;

&nbsp; box-shadow:0 0 25px rgba(0,0,0,0.2);

}



button{

&nbsp; width:100%;

&nbsp; padding:14px;

&nbsp; margin:10px 0;

&nbsp; border:none;

&nbsp; border-radius:12px;

&nbsp; font-size:16px;

&nbsp; font-weight:bold;

&nbsp; cursor:pointer;

&nbsp; transition:0.2s;

}



button:hover{transform:scale(1.05);}



.blue-btn{

&nbsp; background:white;

&nbsp; color:#1e90ff;

}



.error{

&nbsp; background:#ff4d4d !important;

&nbsp; color:white !important;

&nbsp; animation:shake 0.4s;

}



@keyframes shake{

&nbsp; 0%{transform:translateX(0);}

&nbsp; 25%{transform:translateX(-8px);}

&nbsp; 50%{transform:translateX(8px);}

&nbsp; 75%{transform:translateX(-8px);}

&nbsp; 100%{transform:translateX(0);}

}



.confetti{

&nbsp; position:fixed;

&nbsp; top:-20px;

&nbsp; font-size:20px;

&nbsp; animation:fall linear forwards;

}



@keyframes fall{

&nbsp; to{

&nbsp;   transform:translateY(110vh) rotate(1080deg);

&nbsp; }

}



.result{

&nbsp; font-size:22px;

&nbsp; font-weight:bold;

}

</style>

</head>

<body>



<div class="card" id="quiz">

&nbsp; <h2>1. Warna apel? 🍎💙</h2>

&nbsp; <button class="blue-btn" onclick="checkAnswer(this,1,'merah')">Merah</button>

&nbsp; <button class="blue-btn" onclick="checkAnswer(this,1,'biru')">Biru</button>

&nbsp; <button class="blue-btn" onclick="checkAnswer(this,1,'hitam')">Hitam</button>

</div>



<script>

let step=1;



function vibrate(){

&nbsp; if(navigator.vibrate){

&nbsp;   navigator.vibrate(200);

&nbsp; }

}



function smallConfetti(){

&nbsp; const emojis=\["🎉","✨","💙"];

&nbsp; for(let i=0;i<40;i++){

&nbsp;   let c=document.createElement("div");

&nbsp;   c.className="confetti";

&nbsp;   c.innerHTML=emojis\[Math.floor(Math.random()\*emojis.length)];

&nbsp;   c.style.left=Math.random()\*100+"vw";

&nbsp;   c.style.animationDuration=(Math.random()\*2+2)+"s";

&nbsp;   document.body.appendChild(c);

&nbsp;   setTimeout(()=>c.remove(),3000);

&nbsp; }

}



function megaConfetti(){

&nbsp; const emojis=\["🎉","💖","🎊","✨","💗","🌟"];

&nbsp; for(let i=0;i<150;i++){

&nbsp;   let c=document.createElement("div");

&nbsp;   c.className="confetti";

&nbsp;   c.innerHTML=emojis\[Math.floor(Math.random()\*emojis.length)];

&nbsp;   c.style.left=Math.random()\*100+"vw";

&nbsp;   c.style.fontSize=(Math.random()\*20+15)+"px";

&nbsp;   c.style.animationDuration=(Math.random()\*3+2)+"s";

&nbsp;   document.body.appendChild(c);

&nbsp;   setTimeout(()=>c.remove(),5000);

&nbsp; }

}



function checkAnswer(btn,q,val){

&nbsp; if((q===1 \&\& val==='merah')||(q===2 \&\& val==='singa')){

&nbsp;   smallConfetti();

&nbsp;   step++;

&nbsp;   setTimeout(render,500);

&nbsp; }else{

&nbsp;   btn.classList.add("error");

&nbsp;   vibrate();

&nbsp;   setTimeout(()=>btn.classList.remove("error"),400);

&nbsp; }

}



function render(){

&nbsp; const quiz=document.getElementById("quiz");



&nbsp; if(step===2){

&nbsp;   quiz.innerHTML=`

&nbsp;   <h2>2. Hewan pemakan daging? 🦁💙</h2>

&nbsp;   <button class="blue-btn" onclick="checkAnswer(this,2,'koala')">Koala</button>

&nbsp;   <button class="blue-btn" onclick="checkAnswer(this,2,'sapi')">Sapi</button>

&nbsp;   <button class="blue-btn" onclick="checkAnswer(this,2,'singa')">Singa</button>

&nbsp;   `;

&nbsp; }



&nbsp; if(step===3){

&nbsp;   document.body.style.background="linear-gradient(135deg,#ff69b4,#ff1493)";

&nbsp;   quiz.innerHTML=`

&nbsp;   <h2>Be my valentine? 💖💕</h2>

&nbsp;   <button onclick="sure()">Yes 💗</button>

&nbsp;   <button onclick="nope()">No 😏</button>

&nbsp;   `;

&nbsp; }

}



function nope(){

&nbsp; const quiz=document.getElementById("quiz");

&nbsp; quiz.innerHTML=`

&nbsp; <h2>Are you sure?? 💞</h2>

&nbsp; <button onclick="final()">Yes 💖</button>

&nbsp; <button onclick="final()">No 💘</button>

&nbsp; `;

}



function sure(){

&nbsp; final();

}



function final(){

&nbsp; const quiz=document.getElementById("quiz");

&nbsp; quiz.innerHTML=`

&nbsp; <div class="result">

&nbsp; OKAYYYYYYYYYY 💖🔥<br>

&nbsp; YOU MUST WIN THE PRIZE 🎁🎊

&nbsp; </div>

&nbsp; `;

&nbsp; megaConfetti();

}

</script>



</body>

</html>



