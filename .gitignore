
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport"
content="width=device-width, initial-scale=1">
<title>VR 360</title>

<style>
body {
  margin: 0;
  background: #080d18;
  color: white;
  font-family: Arial;
  text-align: center;
}
header {
  background: #111a2b;
  padding: 20px;
  color: #7bd4ff;
  font-size: 26px;
  font-weight: bold;
}
button {
  background: #152b48;
  color: white;
  border: 1px solid #30425e;
  border-radius: 15px;
  padding: 18px;
  margin: 8px;
  width: 85%;
  font-size: 17px;
}
button:active {
  background: #176a9a;
}
video {
  width: 100%;
  max-height: 75vh;
  object-fit: cover;
}
#camera {
  display: none;
}
#stereo {
  display: none;
  grid-template-columns: 1fr 1fr;
  gap: 3px;
}
#stereo video {
  width: 100%;
  height: 70vh;
}
</style>
</head>

<body>

<header>◉ VR 360</header>

<h2>Bem-vindo ao seu mundo VR!</h2>

<button onclick="camera()">📷 Câmera VR</button>

<button onclick="youtube()">▶ YouTube VR</button>

<button onclick="worlds()">🌎 Mundos 360</button>

<button onclick="games()">🎮 Jogos VR</button>

<button onclick="store()">🛍 Loja VR</button>

<button onclick="stereo()">🥽 Modo duas lentes</button>

<div id="camera">
  <video id="video" autoplay playsinline></video>
  <div id="stereo">
    <video id="left" autoplay playsinline></video>
    <video id="right" autoplay playsinline></video>
  </div>
  <button onclick="closeCamera()">Fechar câmera</button>
</div>

<div id="content"></div>

<script>
let stream;

async function camera() {
  try {
    stream = await navigator.mediaDevices.getUserMedia({
      video: {
        facingMode: "environment"
      },
      audio: false
    });

    document.getElementById("camera").style.display = "block";
    document.getElementById("video").srcObject = stream;
  } catch(e) {
    alert("Permita o acesso à câmera!");
  }
}

function closeCamera() {
  if(stream) {
    stream.getTracks().forEach(track => track.stop());
  }
  document.getElementById("camera").style.display = "none";
}

function stereo() {
  if(!stream) {
    alert("Abra a câmera primeiro!");
    return;
  }

  let video = document.getElementById("video");
  let dual = document.getElementById("stereo");

  video.style.display = "none";
  dual.style.display = "grid";

  document.getElementById("left").srcObject = stream;
  document.getElementById("right").srcObject = stream;
}

function youtube() {
  window.open(
    "https://www.youtube.com/results?search_query=videos+360+VR",
    "_blank"
  );
}

function worlds() {
  document.getElementById("content").innerHTML =
    "<h2>🌎 Mundos virtuais</h2>" +
    "<button onclick='alert(\"Montanhas em desenvolvimento\")'>🏔️ Montanhas</button>" +
    "<button onclick='alert(\"Espaço em desenvolvimento\")'>🌌 Espaço</button>" +
    "<button onclick='alert(\"Praia em desenvolvimento\")'>🏝️ Praia</button>";
}

function games() {
  document.getElementById("content").innerHTML =
    "<h2>🎮 Jogos VR</h2>" +
    "<p>Biblioteca de jogos em desenvolvimento.</p>";
}

function store() {
  window.open(
    "https://play.google.com/store",
    "_blank"
  );
}
</script>

</body>
</html>
