<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Piano automático con voz</title>

<style>
  body {
    font-family: Arial;
    text-align: center;
    background: #111;
    color: white;
  }

  #piano {
    display: flex;
    justify-content: center;
    margin-top: 40px;
  }

  .key {
    width: 60px;
    height: 220px;
    margin: 2px;
    background: white;
    border: 1px solid black;
    color: black;
    display: flex;
    align-items: flex-end;
    justify-content: center;
    font-weight: bold;
  }

  .active {
    background: #00ffcc !important;
  }

  button {
    margin-top: 20px;
    padding: 10px 20px;
    font-size: 16px;
  }

  #noteDisplay {
    margin-top: 20px;
    font-size: 24px;
  }
</style>
</head>

<body>

<h1>🎤 Piano automático</h1>
<button onclick="start()">Iniciar</button>
<div id="noteDisplay">Nota: -</div>

<div id="piano">
  <div class="key" id="C4">C</div>
  <div class="key" id="D4">D</div>
  <div class="key" id="E4">E</div>
  <div class="key" id="F4">F</div>
  <div class="key" id="G4">G</div>
  <div class="key" id="A4">A</div>
  <div class="key" id="B4">B</div>
</div>

<script>
let audioContext;
let analyser;
let lastNote = null;

const noteFrequencies = {
  C4: 261.63,
  D4: 293.66,
  E4: 329.63,
  F4: 349.23,
  G4: 392.00,
  A4: 440.00,
  B4: 493.88
};

async function start() {
  const stream = await navigator.mediaDevices.getUserMedia({ audio: true });

  audioContext = new (window.AudioContext || window.webkitAudioContext)();
  const source = audioContext.createMediaStreamSource(stream);

  analyser = audioContext.createAnalyser();
  analyser.fftSize = 2048;

  source.connect(analyser);

  detectPitch();
}

function detectPitch() {
  const buffer = new Float32Array(analyser.fftSize);
  analyser.getFloatTimeDomainData(buffer);

  let pitch = autoCorrelate(buffer, audioContext.sampleRate);

  if (pitch !== -1) {
    let note = getNote(pitch);

    if (note && note !== lastNote) {
      playNote(note);
      highlight(note);
      document.getElementById("noteDisplay").innerText = "Nota: " + note;
      lastNote = note;
    }
  }

  requestAnimationFrame(detectPitch);
}

function playNote(note) {
  const osc = audioContext.createOscillator();
  const gain = audioContext.createGain();

  osc.frequency.value = noteFrequencies[note];
  osc.type = "sine";

  gain.gain.setValueAtTime(0.3, audioContext.currentTime);
  gain.gain.exponentialRampToValueAtTime(0.001, audioContext.currentTime + 1);

  osc.connect(gain);
  gain.connect(audioContext.destination);

  osc.start();
  osc.stop(audioContext.currentTime + 1);
}

function autoCorrelate(buf, sampleRate) {
  let SIZE = buf.length;
  let bestOffset = -1;
  let bestCorrelation = 0;

  for (let offset = 8; offset < SIZE; offset++) {
    let correlation = 0;

    for (let i = 0; i < SIZE - offset; i++) {
      correlation += Math.abs(buf[i] - buf[i + offset]);
    }

    correlation = 1 - (correlation / (SIZE - offset));

    if (correlation > bestCorrelation) {
      bestCorrelation = correlation;
      bestOffset = offset;
    }
  }

  if (bestCorrelation > 0.9) {
    return sampleRate / bestOffset;
  }

  return -1;
}

function getNote(freq) {
  if (freq > 250 && freq < 270) return "C4";
  if (freq > 280 && freq < 300) return "D4";
  if (freq > 310 && freq < 330) return "E4";
  if (freq > 330 && freq < 350) return "F4";
  if (freq > 370 && freq < 400) return "G4";
  if (freq > 430 && freq < 460) return "A4";
  if (freq > 480 && freq < 510) return "B4";
  return null;
}

function highlight(note) {
  document.querySelectorAll(".key").forEach(k => k.classList.remove("active"));
  document.getElementById(note)?.classList.add("active");
}
</script>

</body>
</html>
