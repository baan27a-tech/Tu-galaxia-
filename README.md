<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Galaxia Estelar</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      overflow: hidden;
      background: radial-gradient(ellipse at bottom, #0b0015 0%, #000 100%);
      height: 100vh;
      font-family: Arial, sans-serif;
      color: #fff;
    }
    canvas { display: block; }
    #controls {
      position: absolute;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 10;
      background: rgba(0,0,0,0.4);
      padding: 10px 20px;
      border-radius: 30px;
      backdrop-filter: blur(5px);
    }
    button, select {
      padding: 8px 16px;
      margin: 0 5px;
      border: none;
      border-radius: 20px;
      background: rgba(255,255,255,0.15);
      color: white;
      cursor: pointer;
    }
    button:hover, select:hover { background: rgba(255,255,255,0.3); }
    audio { display: none; }
  </style>
</head>
<body>

  <canvas id="canvas"></canvas>

  <div id="controls">
    <button onclick="toggleMusic()">▶ Play / Pause</button>
    <select id="songSelect" onchange="changeSong()">
      <option value="">Sin música</option>
      <option value="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3">Canción demo 1</option>
      <option value="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3">Canción demo 2</option>
      <!-- Agrega tus propias URLs de MP3 aquí -->
    </select>
  </div>

  <audio id="bgMusic" loop></audio>

  <script>
    const canvas = document.getElementById('canvas');
    const ctx = canvas.getContext('2d');
    const audio = document.getElementById('bgMusic');

    let width, height;
    function resize() {
      width = canvas.width = window.innerWidth;
      height = canvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resize);
    resize();

    const particles = [];
    const numParticles = 400; // Más estrellas para que quede más bonito

    class Particle {
      constructor() { this.reset(); }
      reset() {
        this.x = Math.random() * width;
        this.y = Math.random() * height;
        this.size = Math.random() * 2 + 0.5;
        this.speed = Math.random() * 0.4 + 0.1;
        this.angle = Math.random() * Math.PI * 2;
        this.opacity = Math.random() * 0.6 + 0.4;
      }
      update() {
        this.x += Math.cos(this.angle) * this.speed;
        this.y += Math.sin(this.angle) * this.speed;
        if (this.x < 0) this.x = width;
        if (this.x > width) this.x = 0;
        if (this.y < 0) this.y = height;
        if (this.y > height) this.y = 0;
        if (Math.random() < 0.005) this.angle += (Math.random() - 0.5) * 0.4;
      }
      draw() {
        ctx.beginPath();
        ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(255, 255, 255, ${this.opacity})`;
        ctx.shadowBlur = 8;
        ctx.shadowColor = '#fff';
        ctx.fill();
      }
    }

    for (let i = 0; i < numParticles; i++) particles.push(new Particle());

    function animate() {
      ctx.fillStyle = 'rgba(0, 0, 0, 0.04)';
      ctx.fillRect(0, 0, width, height);
      particles.forEach(p => { p.update(); p.draw(); });
      requestAnimationFrame(animate);
    }
    animate();

    function toggleMusic() {
      if (audio.paused) audio.play().catch(e => console.log(e));
      else audio.pause();
    }

    function changeSong() {
      const select = document.getElementById('songSelect');
      const url = select.value;
      if (url) {
        audio.src = url;
        audio.play().catch(e => console.log(e));
      } else {
        audio.pause();
        audio.src = '';
      }
    }
  </script>

</body>
</html>
