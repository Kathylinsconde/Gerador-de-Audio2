# Gerador-de-Audio2
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Texto para Voz Humana</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">
  <h1>Texto → Voz Humana</h1>
  <div class="subtitle">Grátis • Ouvir e Baixar Áudio</div>

  <select id="voz"></select>

  <textarea id="texto" placeholder="Digite ou cole o texto aqui..."></textarea>

  <button onclick="gerarVoz()">Ouvir Voz</button>
  <button class="secondary" id="downloadBtn" onclick="baixar()">Baixar Áudio</button>

  <footer>100% gratuito • Sem login • Sem API</footer>
</div>

<script>
const synth = window.speechSynthesis;
const selectVoz = document.getElementById("voz");
let mediaRecorder;
let audioChunks = [];
let audioBlob;

function carregarVozes() {
  const vozes = synth.getVoices();
  selectVoz.innerHTML = "";
  vozes.forEach((voz, i) => {
    if (voz.lang.includes("pt")) {
      const opt = document.createElement("option");
      opt.value = i;
      opt.textContent = `${voz.name} (${voz.lang})`;
      selectVoz.appendChild(opt);
    }
  });
}

speechSynthesis.onvoiceschanged = carregarVozes;

async function gerarVoz() {
  const texto = document.getElementById("texto").value;
  if (!texto) return alert("Digite um texto");

  const stream = await navigator.mediaDevices.getDisplayMedia({audio: true, video: false});
  mediaRecorder = new MediaRecorder(stream);
  audioChunks = [];
  mediaRecorder.ondataavailable = e => audioChunks.push(e.data);
  mediaRecorder.onstop = () => {
    audioBlob = new Blob(audioChunks, { type: "audio/webm" });
    document.getElementById("downloadBtn").style.display = "block";
  };
  mediaRecorder.start();

  const utterance = new SpeechSynthesisUtterance(texto);
  utterance.voice = synth.getVoices()[selectVoz.value];
  utterance.rate = 1;
  utterance.pitch = 1;

  utterance.onend = () => {
    mediaRecorder.stop();
    stream.getTracks().forEach(t => t.stop());
  };

  synth.cancel();
  synth.speak(utterance);
}

function baixar() {
  const url = URL.createObjectURL(audioBlob);
  const a = document.createElement("a");
  a.href = url;
  a.download = "voz-gerada.webm";
  a.click();
}
</script>

</body>
</html>
