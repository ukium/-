<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Для Кати 💖</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: radial-gradient(circle at 50% 30%, #2b0a1a 0%, #12030a 60%, #000 100%);
    font-family: 'Segoe UI', system-ui, sans-serif;
    overflow: hidden;
    user-select: none;
  }

  /* ---------- Сердечко ---------- */
  .heart-wrap {
    position: relative;
    cursor: pointer;
    transition: transform 0.3s ease, opacity 0.6s ease;
  }
  .heart-wrap:hover { transform: scale(1.1); }
  .heart-wrap.clicked {
    transform: scale(0);
    opacity: 0;
    pointer-events: none;
  }

  .heart {
    width: 140px;
    height: 140px;
    background: linear-gradient(135deg, #ff2e63, #ff6b9d);
    position: relative;
    transform: rotate(-45deg);
    animation: beat 1.2s ease-in-out infinite;
    box-shadow: 0 0 60px rgba(255, 46, 99, 0.7),
                0 0 120px rgba(255, 46, 99, 0.4);
  }
  .heart::before,
  .heart::after {
    content: '';
    width: 140px;
    height: 140px;
    background: inherit;
    border-radius: 50%;
    position: absolute;
  }
  .heart::before { top: -70px; left: 0; }
  .heart::after  { left: 70px; top: 0; }

  @keyframes beat {
    0%, 100% { transform: rotate(-45deg) scale(1); }
    25%      { transform: rotate(-45deg) scale(1.12); }
    50%      { transform: rotate(-45deg) scale(0.96); }
    75%      { transform: rotate(-45deg) scale(1.08); }
  }

  .hint {
    margin-top: 90px;
    color: #ff8fb1;
    font-size: 16px;
    letter-spacing: 2px;
    text-transform: uppercase;
    opacity: 0.8;
    animation: fade 2s ease-in-out infinite;
  }
  @keyframes fade {
    0%, 100% { opacity: 0.35; }
    50%      { opacity: 0.9; }
  }

  /* ---------- Имя ---------- */
  .name {
    position: absolute;
    font-size: clamp(60px, 18vw, 160px);
    font-weight: 800;
    letter-spacing: 4px;
    background: linear-gradient(135deg, #ffd6e7, #ff2e63, #ff6b9d);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    text-shadow: 0 0 40px rgba(255, 46, 99, 0.6);
    opacity: 0;
    transform: scale(0.3);
    transition: all 0.8s cubic-bezier(0.34, 1.56, 0.64, 1);
    pointer-events: none;
  }
  .name.show {
    opacity: 1;
    transform: scale(1);
    animation: float 3s ease-in-out infinite 0.8s;
  }
  @keyframes float {
    0%, 100% { transform: translateY(0) scale(1); }
    50%      { transform: translateY(-15px) scale(1.03); }
  }

  /* ---------- Взлетающие сердечки ---------- */
  .particle {
    position: fixed;
    font-size: 24px;
    pointer-events: none;
    animation: rise 3s ease-out forwards;
  }
  @keyframes rise {
    0%   { transform: translateY(0) scale(1) rotate(0deg); opacity: 1; }
    100% { transform: translateY(-100vh) scale(0.3) rotate(360deg); opacity: 0; }
  }
</style>
</head>
<body>

  <div class="heart-wrap" id="heartWrap">
    <div class="heart"></div>
    <div class="hint">нажми на сердечко</div>
  </div>

  <div class="name" id="name">Катя</div>

<script>
  const wrap = document.getElementById('heartWrap');
  const nameEl = document.getElementById('name');

  wrap.addEventListener('click', () => {
    wrap.classList.add('clicked');
    nameEl.classList.add('show');
    spawnHearts();
  });

  function spawnHearts() {
    for (let i = 0; i < 30; i++) {
      setTimeout(() => {
        const p = document.createElement('div');
        p.className = 'particle';
        p.textContent = ['💖','💕','❤️','💗','💓'][Math.floor(Math.random()*5)];
        p.style.left = Math.random() * 100 + 'vw';
        p.style.bottom = '-40px';
        p.style.fontSize = (16 + Math.random() * 28) + 'px';
        p.style.animationDuration = (2 + Math.random() * 2.5) + 's';
        document.body.appendChild(p);
        setTimeout(() => p.remove(), 5000);
      }, i * 80);
    }
  }
</script>

</body>
</html>