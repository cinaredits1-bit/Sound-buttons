<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Çınar SoundButtons</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    height:100vh;
    background:linear-gradient(135deg,#0f0f0f,#1e1e2f);
    display:flex;
    flex-direction:column;
    align-items:center;
    justify-content:center;
    color:white;
}

h1{
    margin-bottom:40px;
    font-size:28px;
    letter-spacing:2px;
}

.container{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:20px;
}

.button{
    width:160px;
    height:100px;
    border:none;
    border-radius:20px;
    font-size:16px;
    font-weight:bold;
    cursor:pointer;
    color:white;
    transition:0.2s;
    box-shadow:0 0 15px rgba(255,0,100,0.4);
}

.button:active{
    transform:scale(0.92);
    box-shadow:0 0 30px rgba(255,0,100,0.9);
}

.btn1{background:#ff0055;}
.btn2{background:#6c5ce7;}
.btn3{background:#00b894;}
.btn4{background:#fdcb6e; color:black;}

.footer{
    position:absolute;
    bottom:15px;
    font-size:12px;
    opacity:0.5;
}
</style>
</head>

<body>

<h1>🔥 SOUND BUTTONS 🔥</h1>

<div class="container">
    <button class="button btn1" onclick="playSound('havanagilah')">Hava Nagilah</button>
    <button class="button btn2" onclick="playSound('efn')">EFN</button>
    <button class="button btn3" onclick="playSound('charliekirky')">Charlie Kirky</button>
    <button class="button btn4" onclick="playSound('uwu')">UWU</button>
</div>

<div class="footer">Çınar Edition</div>

<script>
function playSound(name){
    const audio = new Audio(name + ".mp3");
    audio.volume = 1.0;
    audio.play();
    navigator.vibrate?.(100);
}
</script>

</body>
</html>
