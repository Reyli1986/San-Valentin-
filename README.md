<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Mi Niña Hermosa</title>

  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background: linear-gradient(-45deg, #ffebee, #fff0f5, #fce4ec, #f8bbd0);
      background-size: 400% 400%;
      animation: gradient 25s ease infinite;
      min-height: 100vh;
      color: #333;
      overflow-x: hidden;
      position: relative;
      text-align: center;
    }

    @keyframes gradient {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    .container {
      position: relative;
      z-index: 10;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      padding: 30px 20px;
      transition: opacity 1.2s ease;
    }

    .hidden {
      opacity: 0;
      pointer-events: none;
    }

    .page2 {
      position: absolute;
      inset: 0;
      background: rgba(255, 245, 247, 0.98);
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      opacity: 0;
      transition: opacity 1.5s ease;
      z-index: 20;
      padding: 20px;
    }

    .page2.visible {
      opacity: 1;
    }

    h1 {
      color: #c62828;
      font-size: 2.4em;
      margin: 0.4em 0 0.8em;
      line-height: 1.2;
      text-shadow: 1px 1px 6px rgba(0,0,0,0.15);
    }

    .foto {
      max-width: 90%;
      max-height: 55vh;
      border-radius: 16px;
      box-shadow: 0 12px 35px rgba(0,0,0,0.25);
      margin: 20px auto 35px;
      object-fit: cover;
    }

    .final-message {
      font-size: 2.1em;
      font-weight: bold;
      color: #b71c1c;
      line-height: 1.3;
      max-width: 90%;
    }

    .buttons {
      margin: 40px 0 30px;
    }

    button {
      padding: 16px 48px;
      font-size: 1.4em;
      margin: 15px;
      border: none;
      border-radius: 50px;
      cursor: pointer;
      box-shadow: 0 5px 18px rgba(0,0,0,0.2);
      transition: all 0.25s;
    }

    #yesBtn {
      background: #e53935;
      color: white;
    }

    #yesBtn:hover {
      background: #c62828;
      transform: scale(1.07);
    }

    #noBtn {
      background: #757575;
      color: white;
      position: relative;
    }

    /* Corazones cayendo - muy suaves y lentos */
    .heart {
      position: absolute;
      font-size: 1.8em;
      color: #e53935;
      opacity: 0.35;
      pointer-events: none;
      z-index: 1;
      animation: fall linear infinite;
      will-change: transform, opacity;
    }

    @keyframes fall {
      0%   { transform: translateY(-15vh) rotate(0deg); opacity: 0.35; }
      100% { transform: translateY(115vh) rotate(720deg); opacity: 0; }
    }
  </style>
</head>
<body>

  <div id="hearts-container"></div>

  <!-- Página 1 -->
  <div id="page1" class="container">
    <h1>Mi Niña Hermosa<br>¿Quieres ser mi San Valentín? 💕</h1>

    <!-- Cambia esta URL por tu foto real -->
    <img src="https://images.unsplash.com/photo-1519741497674-281482ba4a96?w=600" class="foto" alt="Nosotros">

    <div class="buttons">
      <button id="yesBtn">SÍ 😍❤️</button>
      <button id="noBtn">No... 😔</button>
    </div>
  </div>

  <!-- Página 2 (se muestra al presionar SÍ) -->
  <div id="page2" class="page2">
    <!-- Cambia esta URL por TU foto especial -->

    <div class="final-message">
      Eres lo mejor que me ha pasado Karina<br>¡FELIZ SAN VALENTÍN!
    </div>
  </div>

  <script>
    const yesBtn = document.getElementById('yesBtn');
    const noBtn = document.getElementById('noBtn');
    const page1 = document.getElementById('page1');
    const page2 = document.getElementById('page2');

    // Al presionar SÍ → cambia de página
    yesBtn.addEventListener('click', () => {
      page1.classList.add('hidden');
      setTimeout(() => {
        page2.classList.add('visible');
      }, 800);
    });

    // Botón NO muy escurridizo
    function moveNoButton() {
      const maxX = window.innerWidth - 220;
      const maxY = window.innerHeight - 180;
      const x = Math.random() * maxX;
      const y = Math.random() * maxY;
      noBtn.style.position = 'absolute';
      noBtn.style.left = x + 'px';
      noBtn.style.top = y + 'px';
    }

    noBtn.addEventListener('mouseover', moveNoButton);
    noBtn.addEventListener('mouseenter', moveNoButton);
    noBtn.addEventListener('mousemove', moveNoButton);
    noBtn.addEventListener('touchstart', (e) => { e.preventDefault(); moveNoButton(); });
    noBtn.addEventListener('touchmove', (e) => { e.preventDefault(); moveNoButton(); });

    // Corazones cayendo muy lentos y sutiles
    function createHeart() {
      const heart = document.createElement('div');
      heart.classList.add('heart');
      heart.innerHTML = '❤️';

      heart.style.left = Math.random() * 100 + 'vw';
      heart.style.fontSize = (Math.random() * 1.2 + 1.3) + 'em';
      heart.style.animationDuration = (Math.random() * 20 + 35) + 's'; // muy lento: 35–55 segundos
      heart.style.animationDelay = Math.random() * 15 + 's';

      document.getElementById('hearts-container').appendChild(heart);

      setTimeout(() => heart.remove(), 60000);
    }

    // Creamos corazones cada 4–6 segundos (muy pocos)
    setInterval(createHeart, Math.random() * 2000 + 4000);
  </script>

</body>
</html>
