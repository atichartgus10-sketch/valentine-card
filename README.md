[valentine.html](https://github.com/user-attachments/files/25261036/valentine.html)
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Valentine Day 💖</title>

<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Poppins:wght@300;500&display=swap" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    height:100vh;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    background: radial-gradient(circle at top,#ffd6e8,#ff7eb3);
    overflow:hidden;
    font-family:'Poppins',sans-serif;
}

.title{
    font-family:'Great Vibes',cursive;
    font-size:60px;
    color:white;
    margin-bottom:40px;
    text-shadow:0 5px 15px rgba(0,0,0,0.2);
}

/* ซอง */
.scene{
    perspective:1200px;
}

.card{
    width:360px;
    height:230px;
    position:relative;
    transform-style:preserve-3d;
    transition:transform 1s, opacity 0.6s;
    cursor:pointer;
}

.card.flip{
    transform:rotateY(180deg);
    opacity:0;
}

.face{
    position:absolute;
    width:100%;
    height:100%;
    backface-visibility:hidden;
    border-radius:20px;
    box-shadow:0 20px 50px rgba(0,0,0,0.4);
}

.front{
    background:linear-gradient(145deg,#ff4d88,#ff7eb3);
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:45px;
    color:white;
    position:relative;
}

.front::after{
    content:"";
    position:absolute;
    top:0;
    width:100%;
    height:100%;
    background:linear-gradient(145deg,#ff9ac2,#ff4d88);
    clip-path:polygon(0 0,50% 65%,100% 0);
    border-radius:20px 20px 0 0;
}

/* กล่องข้อความ */
.message-center{
    position:fixed;
    top:50%;
    left:50%;
    transform:translate(-50%, -50%) scale(0.5);
    width:420px;
    background:white;
    padding:40px;
    border-radius:20px;
    box-shadow:0 30px 70px rgba(0,0,0,0.4);
    text-align:center;
    opacity:0;
    transition:all 0.8s ease;
    z-index:10;
}

.message-center.show{
    transform:translate(-50%, -50%) scale(1);
    opacity:1;
}

.close-btn{
    margin-top:20px;
    padding:8px 20px;
    border:none;
    border-radius:20px;
    background:#ff4d88;
    color:white;
    cursor:pointer;
    transition:0.3s;
}

.close-btn:hover{
    background:#ff2f75;
}

/* กลีบดอกไม้ */
.petal{
    position:fixed;
    top:-20px;
    font-size:20px;
    animation:fall linear forwards;
}

@keyframes fall{
    to{
        transform:translateY(110vh) rotate(360deg);
        opacity:0;
    }
}
</style>
</head>

<body>

<div class="title">Valentine Day 💖</div>

<div class="scene">
    <div class="card" id="card" onclick="flipCard()">
        <div class="face front">
            💌
        </div>
    </div>
</div>

<div class="message-center" id="messageBox">
    <p>
        ขอให้ทุกช่วงเวลาของวันนี้  
        เต็มไปด้วยความรักและรอยยิ้ม 💕  
        ขอบคุณที่เป็นความสุขของกันและกัน ✨
    </p>

    <button class="close-btn" onclick="closeLetter()">Close</button>
</div>

<audio id="song">
    <source src="fellow .mp3" type="audio/mp3">
</audio>

<script>
let flipped=false;
let petalInterval;

function flipCard(){
    if(flipped) return;

    const card=document.getElementById("card");
    const message=document.getElementById("messageBox");
    const song=document.getElementById("song");

    card.classList.add("flip");

    setTimeout(()=>{
        message.classList.add("show");
    },600);

    song.play();
    startPetals();

    flipped=true;
}

function closeLetter(){
    const card=document.getElementById("card");
    const message=document.getElementById("messageBox");
    const song=document.getElementById("song");

    message.classList.remove("show");

    setTimeout(()=>{
        card.classList.remove("flip");
    },400);

    song.pause();
    song.currentTime=0;

    clearInterval(petalInterval);
    flipped=false;
}

function startPetals(){
    petalInterval=setInterval(()=>{
        const petal=document.createElement("div");
        petal.classList.add("petal");
        petal.innerHTML="🌹";
        petal.style.left=Math.random()*window.innerWidth+"px";
        petal.style.animationDuration=(4+Math.random()*4)+"s";
        document.body.appendChild(petal);
        setTimeout(()=>petal.remove(),8000);
    },400);
}
</script>

</body>
</html>
