 <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy New Year ritika  2027</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,600;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-top: #150c2b;
      --bg-mid: #2b1554;
      --bg-glow: #5b2c6f;
      --gold: #f5c451;
      --gold-soft: #fde6a7;
      --text: #f8f6ff;
      --muted: rgba(248, 246, 255, 0.78);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: radial-gradient(circle at 50% 95%, var(--bg-glow) 0%, var(--bg-mid) 45%, var(--bg-top) 100%);
      color: var(--text);
      font-family: "Plus Jakarta Sans", system-ui, sans-serif;
    }

    canvas#sky {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 0;
      pointer-events: none;
    }

    .topbar {
      position: fixed;
      top: 28px;
      left: 36px;
      z-index: 5;
      font-size: 12px;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--muted);
    }

    .stage {
      position: relative;
      z-index: 2;
      width: 100%;
      height: 100%;
      display: grid;
      place-items: center;
      padding: 32px;
      text-align: center;
    }

    .scene {
      position: absolute;
      width: min(760px, 92vw);
      opacity: 0;
      transform: translateY(18px) scale(0.98);
      pointer-events: none;
      transition: opacity 0.65s ease, transform 0.65s ease;
    }

    .scene.active {
      opacity: 1;
      transform: translateY(0) scale(1);
      pointer-events: auto;
    }

    .eyebrow {
      font-size: 12px;
      letter-spacing: 0.22em;
      text-transform: uppercase;
      color: var(--gold-soft);
      margin-bottom: 14px;
    }

    h1 {
      font-size: clamp(2.4rem, 6vw, 4.4rem);
      line-height: 1.08;
      font-weight: 700;
      letter-spacing: -0.02em;
    }

    .script-name {
      display: block;
      font-family: "Cormorant Garamond", Georgia, serif;
      font-style: italic;
      font-weight: 600;
      color: var(--gold);
      font-size: clamp(3rem, 7.5vw, 5.4rem);
      margin-top: 4px;
    }

    .sub {
      margin: 22px auto 0;
      max-width: 540px;
      font-size: clamp(1rem, 2vw, 1.2rem);
      line-height: 1.65;
      color: var(--muted);
      min-height: 3.3em;
    }

    .btn-gold {
      margin-top: 30px;
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 14px 28px;
      border: 0;
      border-radius: 999px;
      background: linear-gradient(135deg, #ffe08a, #f3b53f);
      color: #241304;
      font-weight: 700;
      font-size: 0.98rem;
      cursor: pointer;
      box-shadow: 0 12px 35px rgba(245, 196, 81, 0.35);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .btn-gold:hover {
      transform: translateY(-2px);
      box-shadow: 0 16px 42px rgba(245, 196, 81, 0.5);
    }

    /* Lantern scene */
    .lantern-hero {
      width: 150px;
      margin: 0 auto;
      animation: floatLantern 4.5s ease-in-out infinite;
      filter: drop-shadow(0 0 28px rgba(255, 185, 80, 0.65));
    }

    @keyframes floatLantern {
      0%, 100% { transform: translateY(10px); }
      50% { transform: translateY(-18px); }
    }

    /* Note scene */
    .note-box {
      text-align: left;
      max-width: 620px;
      margin: 0 auto;
    }

    .note-box h2 {
      font-size: clamp(2rem, 4.5vw, 3rem);
      margin-bottom: 18px;
    }

    .note-line {
      font-size: clamp(1.15rem, 2.3vw, 1.5rem);
      line-height: 1.65;
      color: var(--text);
      margin-bottom: 14px;
      min-height: 1.6em;
    }

    /* Promises card */
    .promise-card {
      margin: 28px auto 0;
      width: min(460px, 88vw);
      background: linear-gradient(160deg, #fff5d6, #f2d58d);
      color: #2c1d08;
      border-radius: 18px;
      padding: 40px 28px 28px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.45);
      cursor: pointer;
      transition: transform 0.35s ease;
    }

    .promise-card:hover { transform: scale(1.02); }
    .promise-heart { color: #d49b1a; font-size: 18px; margin-bottom: 12px; }
    .promise-text {
      font-family: "Cormorant Garamond", serif;
      font-size: clamp(1.8rem, 4vw, 2.5rem);
      font-weight: 600;
      min-height: 3.1em;
      display: grid;
      place-items: center;
    }

    .dots { display: flex; justify-content: center; gap: 8px; margin-top: 18px; }
    .dot { width: 8px; height: 8px; border-radius: 50%; background: rgba(44,29,8,0.25); }
    .dot.active { background: #2c1d08; }

    /* Toast */
    .toast-layout {
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      align-items: center;
      gap: 24px;
      text-align: left;
    }

    .glasses { display: flex; justify-content: center; gap: 18px; }
    .glass {
      width: 56px;
      height: 170px;
      position: relative;
      transform-origin: bottom center;
      animation: clink 2.6s ease-in-out infinite;
    }
    .glass:nth-child(2) { animation-delay: 0.2s; }
    .glass::before {
      content: "";
      position: absolute;
      top: 0; left: 4px; right: 4px; height: 92px;
      border: 2px solid rgba(255,255,255,0.65);
      border-top: 0;
      border-radius: 0 0 18px 18px;
      background: linear-gradient(to top, rgba(255, 198, 76, 0.88) 72%, transparent 72%);
    }
    .glass::after {
      content: "";
      position: absolute;
      bottom: 0; left: 50%; width: 3px; height: 78px;
      transform: translateX(-50%);
      background: rgba(255,255,255,0.55);
      box-shadow: -22px 76px 0 10px rgba(255,255,255,0.55);
    }

    @keyframes clink {
      0%, 100% { transform: rotate(0deg); }
      45% { transform: rotate(8deg); }
      55% { transform: rotate(-8deg); }
    }

    .polaroid-stack {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 15px;
    flex-wrap: wrap;
}

.polaroid {
    position: relative;
    width: 150px;
    padding: 8px 8px 25px;
    background: white;
    border-radius: 5px;
    box-shadow: 0 5px 15px #0005;
}

.polaroid img {
    width: 100%;
    height: 130px;
    object-fit: cover;
    display: block;
}

.polaroid p {
    color: #222;
    text-align: center;
    margin: 8px 0 0;
    font-size: 12px;
}

    .finale-gold {
      font-family: "Cormorant Garamond", serif;
      font-style: italic;
      color: var(--gold);
      font-size: clamp(2.4rem, 5.5vw, 4rem);
      margin-top: 6px;
    }

    .signature {
      margin-top: 18px;
      color: var(--gold-soft);
      font-style: italic;
      font-size: 1.25rem;
    }

    @media (max-width: 700px) {
      .toast-layout { grid-template-columns: 1fr; text-align: center; }
    }
  </style>
</head>
<body>
  <canvas id="sky"></canvas>
  <div class="topbar">FROM Manish</div>
  <audio id="mysong" autoplay loop preload="auto" playsinline>
    <source src="WhatsApp%20Audio%202026-12-31%20at%204.18.11%20PM.aac" type="audio/aac">
  </audio>

  <main class="stage">
    <!-- 0: Hero -->
    <section class="scene active" data-scene="0">
      <h1>Happy New Year, <span class="script-name">Ritika</span></h1>
      <p class="sub" id="hero-type"></p>
      <button class="btn-gold" onclick="goTo(1)">See how I'm wishing you →</button>
    </section>

    <!-- 1: Lantern -->
    <section class="scene" data-scene="1">
      <svg class="lantern-hero" viewBox="0 0 160 220">
        <defs>
          <linearGradient id="lg" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0%" stop-color="#ffe799"/>
            <stop offset="55%" stop-color="#ff9b3d"/>
            <stop offset="100%" stop-color="#c84b31"/>
          </linearGradient>
        </defs>
        <path d="M26 42 Q80 6 134 42 L116 188 Q80 206 44 188 Z" fill="url(#lg)"/>
        <path d="M80 96 C70 84 54 94 64 112 L80 128 L96 112 C106 94 90 84 80 96 Z" fill="#fff0c2" opacity="0.85"/>
      </svg>
      <p class="sub" style="margin-top:26px;">Sending a lantern up with every wish for you.</p>
      <button class="btn-gold" onclick="goTo(2)">Read my note →</button>
    </section>

    <!-- 2: Note -->
    <section class="scene" data-scene="2">
      <div class="note-box">
        <h2>A note for you</h2>
        <p class="note-line" id="note-1"></p>
        <p class="note-line" id="note-2"></p>
        <p class="note-line" id="note-3"></p>
        <button class="btn-gold" onclick="goTo(3)">Light the rockets →</button>
      </div>
    </section>

    <!-- 3: Joy / Rockets -->
    <section class="scene" data-scene="3">
      <p class="eyebrow">2027 Sparks</p>
      <h2 style="font-size:clamp(2rem,4.5vw,3.1rem);">Joy in every little thing you do</h2>
      <button class="btn-gold" onclick="goTo(4)">My promise to you →</button>
    </section>

    <!-- 4: Promises -->
    <section class="scene" data-scene="4">
      <p class="eyebrow">What I promise you</p>
      <h2 style="font-family:'Cormorant Garamond',serif;font-style:italic;font-size:clamp(2.2rem,5vw,3.4rem);">in 2027</h2>
      <div class="promise-card" onclick="nextPromise()">
        <div class="promise-heart">♥</div>
        <div class="promise-text" id="promise-text">"you will always stay by my side, won't you? will never leave me."</div>
        <div class="dots" id="promise-dots"></div>
      </div>
      <button class="btn-gold" onclick="goTo(5)">My toast to you →</button>
    </section>

    <!-- 5: Toast -->
    <section class="scene" data-scene="5">
      <div class="toast-layout">
        <div>
          <h2 style="font-size:clamp(2rem,4.2vw,3rem);line-height:1.15;">
            My first toast of 2027 <span style="color:var(--gold);">is to you, Ritika.</span>
          </h2>
          <p class="sub" style="margin-left:0;">And to every dream I have for us in 2027.</p>
          <button class="btn-gold" onclick="goTo(6)">What I'm manifesting →</button>
        </div>
        <div class="glasses">
          <div class="glass"></div>
          <div class="glass"></div>
        </div>
      </div>
    </section>

    <!-- 6: Manifesting / Polaroids -->
    <section class="scene" data-scene="6">
      <p class="eyebrow">What I'm manifesting</p>
      <h2 style="font-size:clamp(2rem,4.5vw,3rem);">More of these, <span style="font-family:'Cormorant Garamond',serif;font-style:italic;color:var(--gold);">in 2027</span></h2>
      <div class="polaroid-stack" id="polaroids" onclick="cyclePolaroid()">
        <!-- Replace src with your own images -->
        <div class="polaroid" style="transform:rotate(-7deg)"><img src="photo (2).jpg" alt="soulmate"><p>soulmate</p></div>
        <div class="polaroid" style="transform:rotate(5deg)"><img src="photo (3).jpg" alt="future wife"><p>future wife</p></div>
        <div class="polaroid" style="transform:rotate(-2deg)"><img src="photo(1)(1).jpg" alt="Madam ji "><p>Madam ji </p></div>
      </div>
      <button class="btn-gold" onclick="goTo(7)">Final wish →</button>
    </section>

    <!-- 7: Finale -->
    <section class="scene" data-scene="7">
      <p class="sub" style="margin-bottom:10px;">Every wish, every promise, every dream, ...and they all lead back to you.</p>
      <h2 style="font-size:clamp(2.2rem,5vw,3.6rem);">You are my 2027.</h2>
      <div class="finale-gold">You are my love.</div>
      <p class="sub">Walking into 2027 by your side is the best thing on my list.</p>
      <div class="signature">— Manish
      </div>
      <button class="btn-gold" onclick="goTo(0)">Replay ↻</button>
    </section>
  </main>

  <script>
    // Stars, lanterns & confetti canvas
    const canvas = document.getElementById("sky");
    const ctx = canvas.getContext("2d");
    let w, h, stars = [], lanterns = [], confetti = [];

    function resize() {
      w = canvas.width = window.innerWidth;
      h = canvas.height = window.innerHeight;
    }
    window.addEventListener("resize", resize);
    resize();

    stars = Array.from({ length: 140 }, () => ({
      x: Math.random() * w,
      y: Math.random() * h,
      r: Math.random() * 1.6 + 0.4,
      a: Math.random(),
      da: (Math.random() - 0.5) * 0.02
    }));

    lanterns = Array.from({ length: 18 }, () => ({
      x: Math.random() * w,
      y: Math.random() * h,
      s: Math.random() * 10 + 8,
      vy: Math.random() * 0.5 + 0.25,
      op: Math.random() * 0.45 + 0.2
    }));

    function spawnConfetti(count = 120) {
      const colors = ["#f5c451", "#ff7eb6", "#7afcff", "#fff0b3", "#c084fc"];
      for (let i = 0; i < count; i++) {
        confetti.push({
          x: Math.random() * w,
          y: -20 - Math.random() * h * 0.4,
          w: Math.random() * 8 + 4,
          h: Math.random() * 5 + 3,
          vy: Math.random() * 3 + 2,
          vx: (Math.random() - 0.5) * 2,
          rot: Math.random() * Math.PI,
          vr: (Math.random() - 0.5) * 0.15,
          color: colors[i % colors.length]
        });
      }
    }

    function drawSky() {
      ctx.clearRect(0, 0, w, h);

      for (const s of stars) {
        s.a = Math.max(0.15, Math.min(1, s.a + s.da));
        ctx.fillStyle = `rgba(255,255,255,${s.a})`;
        ctx.beginPath();
        ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
        ctx.fill();
      }

      for (const l of lanterns) {
        l.y -= l.vy;
        if (l.y < -40) { l.y = h + 40; l.x = Math.random() * w; }
        ctx.fillStyle = `rgba(255, 184, 77, ${l.op})`;
        ctx.fillRect(l.x, l.y, l.s, l.s * 1.3);
      }

      confetti = confetti.filter(c => c.y < h + 30);
      for (const c of confetti) {
        c.y += c.vy;
        c.x += c.vx;
        c.rot += c.vr;
        ctx.save();
        ctx.translate(c.x, c.y);
        ctx.rotate(c.rot);
        ctx.fillStyle = c.color;
        ctx.fillRect(-c.w / 2, -c.h / 2, c.w, c.h);
        ctx.restore();
      }

      requestAnimationFrame(drawSky);
    }
    drawSky();

    // Typewriter helper
    let typeTimer;
    function typeText(el, text, speed = 32) {
      clearInterval(typeTimer);
      el.textContent = "";
      let i = 0;
      return new Promise(resolve => {
        typeTimer = setInterval(() => {
          el.textContent += text[i++];
          if (i >= text.length) {
            clearInterval(typeTimer);
            resolve();
          }
        }, speed);
      });
    }

    const scenes = [...document.querySelectorAll(".scene")];
    async function goTo(index) {
      scenes.forEach((s, i) => s.classList.toggle("active", i === index));

      if (index === 0) {
        typeText(document.getElementById("hero-type"), "I wanted to be the first to wish you this year, because my 2027 starts with you.");
      }
      if (index === 2) {
        await typeText(document.getElementById("note-1"), "Ritika, thank you for making 2026 so happy.", 24);
        await typeText(document.getElementById("note-2"), "Loving you is my favourite thing in the world.", 24);
        await typeText(document.getElementById("note-3"), "In 2027 I just want more of us: same love, and me right next to you.", 24);
      }
      if (index === 3 || index === 7) {
        spawnConfetti(140);
      }
    }

    // Promises
    const promises = [
      "you will always stay by my side, won't you? will never leave me.",
      "Ritika, you will never betray me, will you? will always be mine.",
      "Ritka, you will never leave me alone. You will always stay by my side  in the future and support me through everythink. i too love yu, ritika"
    ];
    let pIdx = 0;
    const dotsEl = document.getElementById("promise-dots");
    promises.forEach((_, i) => {
      const d = document.createElement("span");
      d.className = "dot" + (i === 0 ? " active" : "");
      dotsEl.appendChild(d);
    });
    function nextPromise() {
      pIdx = (pIdx + 1) % promises.length;
      document.getElementById("promise-text").textContent = promises[pIdx];
      [...dotsEl.children].forEach((d, i) => d.classList.toggle("active", i === pIdx));
    }

    // Polaroids
    function cyclePolaroid() {
      const stack = document.getElementById("polaroids");
      const first = stack.firstElementChild;
      stack.appendChild(first);
    }
  
    // Initial typewriter
    goTo(0);

    const song = document.getElementById("mysong");
    const playSong = () => {
      song.muted = false;
      song.play().catch(() => {});
    };

    window.addEventListener("load", playSong);
    song.addEventListener("canplay", playSong, { once: true });
    document.addEventListener("pointerdown", playSong, { once: true });
    document.addEventListener("keydown", playSong, { once: true });
  </script>
  </body>
</html>
