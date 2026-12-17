# JYESHTATHA-BIRTHDAY19
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Happy Birthday Jyeshtatha ❤️</title>

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{
 background:#090510;color:white;
 font-family:Arial,sans-serif;
 text-align:center;overflow-x:hidden
}
.hero{
 min-height:100vh;display:flex;
 flex-direction:column;justify-content:center;
 align-items:center;padding:25px;
 background:radial-gradient(circle,#42145e,#090510 75%)
}
.small{letter-spacing:4px;color:#d9a8ff}
h1{
 font-size:clamp(42px,10vw,75px);
 color:#e7c1ff;margin:25px 0;
 text-shadow:0 0 25px #a855f7
}
.date{
 font-size:28px;letter-spacing:6px;
 color:#f5ce8b;margin-bottom:20px
}
p{color:#d9c9e8;line-height:1.9}
button{
 background:linear-gradient(90deg,#7727ad,#bd70ed);
 border:0;color:white;padding:14px 28px;
 border-radius:30px;margin-top:25px;
 font-size:15px
}
section{padding:65px 20px}
h2{font-size:30px;color:#e5baff;margin-bottom:25px}
.message{
 max-width:650px;margin:auto;
 font-size:17px;line-height:2;color:#eadcf7
}
.gallery{
 display:grid;grid-template-columns:1fr 1fr;
 gap:12px;max-width:750px;margin:auto
}
.gallery img{
 width:100%;aspect-ratio:1/1;
 object-fit:cover;border-radius:12px
}
.gallery img:last-child:nth-child(odd){
 grid-column:1/-1;width:55%;justify-self:center
}
.video video{
 width:min(85%,380px);
 max-height:75vh;
 object-fit:contain
}
.cake{font-size:90px;margin:25px}
footer{padding:35px;color:#b99acb}
.heart{
 position:fixed;bottom:-30px;
 animation:float 6s linear forwards;
 pointer-events:none
}
@keyframes float{
 to{transform:translateY(-110vh);opacity:0}
}
@media(max-width:450px){
 section{padding:50px 15px}
}
</style>
</head>

<body>

<div class="hero">
 <div class="small">✦ A SPECIAL DAY ✦</div>
 <h1>Happy Birthday<br>Jyeshtatha ❤️</h1>
 <div class="date">19 DECEMBER</div>
 <p>My Little Sister, My Forever Happiness.</p>
 <button onclick="surprise()">OPEN YOUR SURPRISE 🎁</button>
</div>

<section>
 <h2>💌 A Letter For You</h2>
 <div class="message">
 Dear Jyeshtatha ❤️<br><br>
 Happy Birthday to my sweetest little sister!
 May your life always be filled with happiness,
 love, success and beautiful memories.
 Keep smiling and keep shining.
 I'll always be there for you.<br><br>
 Love You Forever! ❤️
 </div>
</section>

<section>
 <h2>📸 Beautiful Memories</h2>
 <div class="gallery">
  <img src="photo1.jpg" alt="Memory 1">
  <img src="photo2.jpg" alt="Memory 2">
  <img src="photo3.jpg" alt="Memory 3">
  <img src="photo4.jpg" alt="Memory 4">
  <img src="photo5.jpg" alt="Memory 5">
 </div>
</section>

<section>
 <h2>🎬 Her Special Video</h2>
 <div class="video">
  <video controls playsinline preload="metadata">
   <source src="jyeshtatha.mp4" type="video/mp4">
   Your browser does not support video.
  </video>
 </div>
 <p>Every smile tells a beautiful story ❤️</p>
</section>

<section>
 <h2>🎂 Make A Wish</h2>
 <div class="cake" id="cake">🎂</div>
 <button onclick="blow()">BLOW THE CANDLE 🕯️</button>
 <p id="wish">May all your dreams come true!</p>
</section>

<footer>
 Made with ❤️ for Jyeshtatha<br>
 19 December
</footer>

<script>
function surprise(){
 document.querySelectorAll("section")[0]
 .scrollIntoView({behavior:"smooth"});
 for(let i=0;i<30;i++){
  let h=document.createElement("div");
  h.className="heart";
  h.innerHTML="💜";
  h.style.left=Math.random()*100+"vw";
  h.style.fontSize="22px";
  document.body.appendChild(h);
  setTimeout(()=>h.remove(),6000);
 }
}
function blow(){
 document.getElementById("cake").innerHTML="🎉🎂✨";
 document.getElementById("wish").innerHTML=
 "Happy Birthday Jyeshtatha! Love You Forever ❤️";
}
</script>

</body>
</html>
