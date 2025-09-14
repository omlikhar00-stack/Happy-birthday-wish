# Happy-birthday-wish
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>🎂 Happy Birthday Vedika! 🎉</title>
  <style>
    body {
      margin: 0;
      background: #020202;
      cursor: crosshair;
      font-family: 'Arial', sans-serif;
    }
    canvas {
      display: block;
    }
    h1 {
      position: absolute;
      top: 20%;
      left: 50%;
      transform: translate(-50%, -50%);
      color: #fff;
      font-size: 5em;
      font-weight: 900;
      user-select: none;
    }
    #birthday-cake {
      position: absolute;
      bottom: 10%;
      left: 50%;
      transform: translateX(-50%);
      width: 300px;
      height: 300px;
      background: url('https://example.com/vedika-cake.jpg') no-repeat center center;
      background-size: cover;
      border-radius: 50%;
      box-shadow: 0 0 15px rgba(0, 0, 0, 0.5);
    }
  </style>
</head>
<body>
  <h1>🎉 Happy Birthday Vedika! 🎂</h1>
  <canvas id="birthday"></canvas>
  <div id="birthday-cake"></div>
  <script>
    // Helper functions
    const PI2 = Math.PI * 2;
    const random = (min, max) => Math.random() * (max - min + 1) + min | 0;
    const timestamp = () => new Date().getTime();

    // Firework class
    class Firework {
      constructor(x, y, color) {
        this.x = x;
        this.y = y;
        this.color = color;
        this.size = random(10, 20);
        this.speed = random(2, 5);
        this.angle = random(0, 360);
        this.life = 100;
      }
      update() {
        this.x += this.speed * Math.cos(this.angle);
        this.y += this.speed * Math.sin(this.angle);
        this.life -= 2;
        if (this.life <= 0) {
          this.reset();
        }
      }
      reset() {
        this.x = random(0, window.innerWidth);
        this.y = random(0, window.innerHeight);
        this.color = `hsl(${random(0, 360)}, 100%, 50%)`;
        this.size = random(10, 20);
        this.speed = random(2, 5);
        this.angle = random(0, 360);
        this.life = 100;
      }
    }

    // Birthday class
    class Birthday {
      constructor() {
        this.resize();
        this.fireworks = [];
        this.counter = 0;
      }
      resize() {
        this.width = canvas.width = window.innerWidth;
        this.height = canvas.height = window.innerHeight;
      }
      onClick(evt) {
        let x = evt.clientX || evt.touches && evt.touches[0].pageX;
        let y = evt.clientY || evt.touches && evt.touches[0].pageY;
        let count = random(3, 5);
        for (let i = 0; i < count; i++) {
          this.fireworks.push(new Firework(x, y, `hsl(${random(0, 360)}, 100%, 50%)`));
        }
        this.counter = -1;
      }
      update(delta) {
        ctx.globalCompositeOperation = 'hard-light';
        ctx.fillStyle = `rgba(20,20,20,${7 * delta})`;
        ctx.fillRect(0, 0, this.width, this.height);
        ctx.globalCompositeOperation = 'lighter';
        for (let firework of this.fireworks) {
          firework.update();
          ctx.beginPath();
          ctx.arc(firework.x, firework.y, firework.size, 0, PI2);
          ctx.fillStyle = firework.color;
          ctx.fill();
        }
      }
    }

    // Initialize
    const canvas = document.getElementById('birthday');
    const ctx = canvas.getContext('2d');
    const birthday = new Birthday();
    let lastTime = timestamp();
    window.addEventListener('resize', () => birthday.resize());
    window.addEventListener('click', (evt) => birthday.onClick(evt));
    function loop() {
      let now = timestamp();
      let delta = (now - lastTime) / 1000;
      lastTime = now;
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      birthday.update(delta);
      requestAnimationFrame(loop);
    }
    loop();
  </script>
</body>
</html>
