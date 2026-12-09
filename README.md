# my-one-and-only
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Happy Birthday!</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;700&family=Caveat:wght@600&display=swap" rel="stylesheet">
<style>
:root{
  color-scheme: light;
  --bg1:#ffe3f1; --bg2:#eadcff; --ink:#4a1d6b; --rose:#ff6fae; --orchid:#a96bff;
  --card:#fff7fc; --petal-a:#ff7eb6; --petal-b:#b57bff; --line:#4a1d6b;
  box-sizing:border-box; padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){ color-scheme:dark; --bg1:#2a1040; --bg2:#431a63; --ink:#ffe3f5; --card:#3a1856; --line:#ffd0ec; }
}
:root[data-theme="dark"]{ color-scheme:dark; --bg1:#2a1040; --bg2:#431a63; --ink:#ffe3f5; --card:#3a1856; --line:#ffd0ec; }
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;color:var(--ink);font-family:"Fredoka",system-ui,sans-serif;
  background:linear-gradient(160deg,var(--bg1),var(--bg2));overflow-x:hidden}
main{max-width:900px;margin:0 auto;padding:28px 18px 0;text-align:center}
.initials{display:flex;justify-content:center;align-items:center;gap:14px}
.letter{width:92px;height:92px;border-radius:28px;display:grid;place-items:center;font-size:62px;font-weight:700;color:#fff;
  box-shadow:0 6px 0 rgba(74,29,107,.25);animation:bob 3.2s ease-in-out infinite}
.letter.m{background:var(--rose);transform:rotate(-6deg)}
.letter.l{background:var(--orchid);transform:rotate(6deg);animation-delay:-1.6s}
.heart{font-size:34px;color:var(--rose)}
h1{font-size:clamp(38px,9vw,70px);line-height:1.05;margin:18px 0 4px;font-weight:700}
.sub{margin:0 0 6px;font-size:18px;opacity:.85}
.stage{display:grid;grid-template-columns:1fr 1.3fr 1fr;align-items:end;gap:6px;margin-top:10px}
.stage svg{width:100%;height:auto;display:block}
.pet{animation:bob 4s ease-in-out infinite}
.pet.cat{animation-delay:-2s}
.flame{transform-origin:center bottom;transform-box:fill-box;animation:flick .35s ease-in-out infinite alternate}
.out .flame{display:none}
button{font:inherit;font-weight:700;font-size:18px;color:#fff;background:var(--orchid);border:0;border-radius:999px;
  padding:13px 26px;cursor:pointer;box-shadow:0 5px 0 rgba(74,29,107,.3)}
button:active{transform:translateY(3px);box-shadow:0 2px 0 rgba(74,29,107,.3)}
button:focus-visible{outline:3px solid var(--rose);outline-offset:3px}
.card{background:var(--card);border:3px solid var(--line);border-radius:30px;max-width:560px;margin:34px auto 0;padding:26px 24px}
.card p{font-family:"Caveat",cursive,"Comic Sans MS";font-size:clamp(25px,5.5vw,31px);line-height:1.3;margin:0 0 10px}
.card .sign{text-align:right;margin:0}
.flowers{margin:26px -18px 0;display:block;width:calc(100% + 36px);height:auto}
.sway{transform-box:fill-box;transform-origin:center bottom;animation:sway 3.6s ease-in-out infinite}
.fall{position:fixed;top:-30px;pointer-events:none;font-size:26px;animation:fall linear forwards;z-index:5}
@keyframes bob{0%,100%{translate:0 0}50%{translate:0 -8px}}
@keyframes flick{from{scale:1 1}to{scale:.88 1.12}}
@keyframes sway{0%,100%{rotate:-4deg}50%{rotate:4deg}}
@keyframes fall{to{transform:translateY(110vh) rotate(360deg);opacity:.8}}
@media (max-width:560px){
  .stage{grid-template-columns:1fr 1fr}
  .cake{grid-column:1/-1;grid-row:1;max-width:300px;margin:0 auto}
  .letter{width:76px;height:76px;font-size:50px}
}
@media (prefers-reduced-motion:reduce){*{animation:none!important}}
</style>
</head>
<body>
<main>
  <div class="initials" aria-label="M and L">
    <div class="letter m">M</div><div class="heart">♥</div><div class="letter l">L</div>
  </div>
  <h1>Happy Birthday!</h1>
  <p class="sub">Make a wish, then blow out the candles ✨</p>

  <div class="stage" id="stage">
    <!-- BUNNY -->
    <svg class="pet" viewBox="0 0 160 190" role="img" aria-label="A bunny">
      <g stroke="#4a1d6b" stroke-width="3" stroke-linejoin="round">
        <ellipse cx="80" cy="150" rx="46" ry="34" fill="#fff"/>
        <ellipse cx="56" cy="46" rx="14" ry="42" fill="#fff" transform="rotate(-10 56 46)"/>
        <ellipse cx="104" cy="46" rx="14" ry="42" fill="#fff" transform="rotate(10 104 46)"/>
        <ellipse cx="56" cy="48" rx="6" ry="30" fill="#ffb3d4" stroke="none" transform="rotate(-10 56 48)"/>
        <ellipse cx="104" cy="48" rx="6" ry="30" fill="#ffb3d4" stroke="none" transform="rotate(10 104 48)"/>
        <circle cx="80" cy="102" r="40" fill="#fff"/>
      </g>
      <circle cx="66" cy="98" r="5" fill="#4a1d6b"/><circle cx="94" cy="98" r="5" fill="#4a1d6b"/>
      <circle cx="52" cy="112" r="8" fill="#ff9cc8" opacity=".7"/><circle cx="108" cy="112" r="8" fill="#ff9cc8" opacity=".7"/>
      <path d="M74 108 h12 l-6 7z" fill="#ff6fae"/>
      <path d="M80 115 v5 M72 124 q8 6 16 0" stroke="#4a1d6b" stroke-width="3" fill="none" stroke-linecap="round"/>
    </svg>

    <!-- CAKE -->
    <svg class="cake" viewBox="0 0 260 250" role="img" aria-label="A birthday cake with three candles">
      <ellipse cx="130" cy="226" rx="120" ry="14" fill="#a96bff" opacity=".5"/>
      <rect x="22" y="136" width="216" height="84" rx="16" fill="#ff8cc2" stroke="#4a1d6b" stroke-width="3"/>
      <rect x="56" y="84" width="148" height="62" rx="14" fill="#c9a2ff" stroke="#4a1d6b" stroke-width="3"/>
      <path d="M22 150 q0-14 14-14 h188 q14 0 14 14 q-14 14-27 0 q-13 16-26 0 q-13 16-26 0 q-13 16-26 0 q-13 16-26 0 q-13 16-26 0 q-13 16-27 0z" fill="#fff" stroke="#4a1d6b" stroke-width="3" stroke-linejoin="round"/>
      <path d="M56 96 q0-12 14-12 h120 q14 0 14 12 q-12 12-24 0 q-12 14-24 0 q-12 14-24 0 q-12 14-24 0 q-12 14-24 0 q-12 12-24 0z" fill="#fff" stroke="#4a1d6b" stroke-width="3" stroke-linejoin="round"/>
      <path d="M130 196 c-22-14-18-30-6-30 c5 0 6 3 6 5 c0-2 1-5 6-5 c12 0 16 16-6 30z" fill="#fff" opacity=".95"/>
      <g fill="#fff"><circle cx="50" cy="182" r="3.5"/><circle cx="84" cy="200" r="3.5"/><circle cx="178" cy="202" r="3.5"/><circle cx="212" cy="180" r="3.5"/></g>
      <g id="candles">
        <rect x="96" y="48" width="9" height="38" rx="3" fill="#ffd84d" stroke="#4a1d6b" stroke-width="2.5"/>
        <rect x="126" y="48" width="9" height="38" rx="3" fill="#ff6fae" stroke="#4a1d6b" stroke-width="2.5"/>
        <rect x="156" y="48" width="9" height="38" rx="3" fill="#7fd6ff" stroke="#4a1d6b" stroke-width="2.5"/>
        <g class="flames">
          <ellipse class="flame" cx="100.5" cy="36" rx="6" ry="10" fill="#ffb02e"/>
          <ellipse class="flame" cx="130.5" cy="36" rx="6" ry="10" fill="#ffb02e" style="animation-delay:-.15s"/>
          <ellipse class="flame" cx="160.5" cy="36" rx="6" ry="10" fill="#ffb02e" style="animation-delay:-.25s"/>
        </g>
      </g>
    </svg>

    <!-- CAT -->
    <svg class="pet cat" viewBox="0 0 160 190" role="img" aria-label="A cat">
      <g stroke="#4a1d6b" stroke-width="3" stroke-linejoin="round" stroke-linecap="round">
        <path d="M122 160 q38-4 24-46" fill="none" stroke-width="14" stroke="#4a1d6b"/>
        <path d="M122 160 q38-4 24-46" fill="none" stroke-width="8" stroke="#c9a2ff"/>
        <ellipse cx="80" cy="150" rx="46" ry="34" fill="#c9a2ff"/>
        <path d="M44 92 L42 46 L72 70z" fill="#c9a2ff"/>
        <path d="M116 92 L118 46 L88 70z" fill="#c9a2ff"/>
        <path d="M50 76 L49 58 L62 70z" fill="#ffb3d4" stroke="none"/>
        <path d="M110 76 L111 58 L98 70z" fill="#ffb3d4" stroke="none"/>
        <circle cx="80" cy="102" r="40" fill="#c9a2ff"/>
      </g>
      <ellipse cx="66" cy="98" rx="5" ry="6.5" fill="#4a1d6b"/><ellipse cx="94" cy="98" rx="5" ry="6.5" fill="#4a1d6b"/>
      <circle cx="68" cy="95" r="1.8" fill="#fff"/><circle cx="96" cy="95" r="1.8" fill="#fff"/>
      <circle cx="52" cy="112" r="8" fill="#ff9cc8" opacity=".7"/><circle cx="108" cy="112" r="8" fill="#ff9cc8" opacity=".7"/>
      <path d="M75 108 h10 l-5 6z" fill="#ff6fae"/>
      <path d="M80 114 v4 M72 121 q4 4 8-3 q4 7 8 3" stroke="#4a1d6b" stroke-width="2.8" fill="none" stroke-linecap="round"/>
      <g stroke="#4a1d6b" stroke-width="2.4" stroke-linecap="round"><path d="M44 110 h-22 M44 116 l-20 6"/><path d="M116 110 h22 M116 116 l20 6"/></g>
    </svg>
  </div>

  <!-- 🎵 Put your song file in the same folder as this page and name it destiny.mp3 -->
  <audio id="song" src="destiny.mp3" loop preload="auto"></audio>
  <p style="margin:18px 0 0;display:flex;gap:12px;justify-content:center;flex-wrap:wrap">
    <button id="blow" type="button">Blow out the candles</button>
    <button id="music" type="button" style="background:var(--rose)">♫ Play our song</button>
  </p>
  <p id="musicnote" class="sub" style="font-size:15px;min-height:1.4em"></p>

  <section class="card" aria-label="Birthday message">
    <!-- ✏️ EDIT YOUR MESSAGE HERE -->
    <p>Happy birthday, L!</p>
    <p>I hope your day is full of cake, flowers, and everything you love. Thank you for being you. I’m so glad you’re in my world.</p>
    <p class="sign">With love, M ♥</p>
  </section>

  <svg class="flowers" viewBox="0 0 700 150" aria-hidden="true">
    <defs>
      <symbol id="fl" viewBox="-50 -50 100 100">
        <g fill="currentColor">
          <ellipse cx="0" cy="-24" rx="14" ry="22"/>
          <ellipse cx="0" cy="-24" rx="14" ry="22" transform="rotate(72)"/>
          <ellipse cx="0" cy="-24" rx="14" ry="22" transform="rotate(144)"/>
          <ellipse cx="0" cy="-24" rx="14" ry="22" transform="rotate(216)"/>
          <ellipse cx="0" cy="-24" rx="14" ry="22" transform="rotate(288)"/>
        </g>
        <circle r="13" fill="#ffd84d" stroke="#4a1d6b" stroke-width="2.5"/>
      </symbol>
    </defs>
    <g stroke="#3fa86b" stroke-width="5" stroke-linecap="round">
      <path d="M50 150 V80"/><path d="M150 150 V62"/><path d="M255 150 V86"/><path d="M350 150 V54"/>
      <path d="M445 150 V84"/><path d="M550 150 V64"/><path d="M650 150 V82"/>
    </g>
    <g>
      <use class="sway" href="#fl" x="14" y="44" width="72" height="72" style="color:#ff7eb6"/>
      <use class="sway" href="#fl" x="106" y="22" width="88" height="88" style="color:#b57bff;animation-delay:-.8s"/>
      <use class="sway" href="#fl" x="219" y="50" width="72" height="72" style="color:#ff9ccb;animation-delay:-1.6s"/>
      <use class="sway" href="#fl" x="300" y="6" width="100" height="100" style="color:#ff7eb6;animation-delay:-.4s"/>
      <use class="sway" href="#fl" x="409" y="48" width="72" height="72" style="color:#c9a2ff;animation-delay:-2.2s"/>
      <use class="sway" href="#fl" x="506" y="24" width="88" height="88" style="color:#ff9ccb;animation-delay:-1.2s"/>
      <use class="sway" href="#fl" x="614" y="46" width="72" height="72" style="color:#b57bff;animation-delay:-2.8s"/>
    </g>
  </svg>
</main>

<script>
(function(){
  var btn = document.getElementById('blow');
  var stage = document.getElementById('stage');
  var out = false;
  var bits = ['❀','♥','✿','💗','🌸'];
  function burst(){
    if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
    for (var i = 0; i < 32; i++){
      var s = document.createElement('span');
      s.className = 'fall';
      s.textContent = bits[i % bits.length];
      s.style.left = Math.random() * 100 + 'vw';
      s.style.animationDuration = (3 + Math.random() * 3) + 's';
      s.style.animationDelay = (Math.random() * 0.8) + 's';
      s.style.color = i % 2 ? '#ff6fae' : '#a96bff';
      document.body.appendChild(s);
      setTimeout(function(el){ el.remove(); }, 7500, s);
    }
  }
  var song = document.getElementById('song');
  var mbtn = document.getElementById('music');
  var note = document.getElementById('musicnote');
  mbtn.addEventListener('click', function(){
    if (song.paused){
      song.play().then(function(){
        mbtn.textContent = '❚❚ Pause our song';
        note.textContent = '';
      }).catch(function(){
        note.textContent = 'Song not found. Put destiny.mp3 in the same folder as this page.';
      });
    } else {
      song.pause();
      mbtn.textContent = '♫ Play our song';
    }
  });
  song.addEventListener('error', function(){
    note.textContent = 'Song not found. Put destiny.mp3 in the same folder as this page.';
  });
  btn.addEventListener('click', function(){
    out = !out;
    stage.classList.toggle('out', out);
    btn.textContent = out ? 'Light them again' : 'Blow out the candles';
    if (out) burst();
  });
})();
</script>
</body>
</html>
