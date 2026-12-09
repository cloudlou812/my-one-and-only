<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Happy Birthday, Lolo!</title>
<meta name="claude:search" content="A birthday greeting page with a 3D voxel-art cake, bunny and cat built from many small cubes. Floating balloons and a wish after the candles go out. Drag to spin the scene and see it from behind, blow out the candles, play a song. Looks like pixel-art Minecraft-style dioramas with flowers and pastel pink and purple colors.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;700&family=Caveat:wght@600&family=Great+Vibes&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<style>
:root{
  color-scheme: light;
  --bg1:#ffe3f1; --bg2:#eadcff; --ink:#4a1d6b; --rose:#ff6fae; --orchid:#a96bff;
  --card:#fff7fc; --line:#4a1d6b; --glow:rgba(255,255,255,.85);
  box-sizing:border-box; padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){ color-scheme:dark; --bg1:#2a1040; --bg2:#431a63; --ink:#ffe3f5; --card:#3a1856; --line:#ffd0ec; --glow:rgba(255,190,235,.14); }
}
:root[data-theme="dark"]{ color-scheme:dark; --bg1:#2a1040; --bg2:#431a63; --ink:#ffe3f5; --card:#3a1856; --line:#ffd0ec; --glow:rgba(255,190,235,.14); }
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;color:var(--ink);font-family:"Fredoka",system-ui,sans-serif;
  background:radial-gradient(ellipse at 50% -5%,var(--glow),transparent 60%),linear-gradient(160deg,var(--bg1),var(--bg2));overflow-x:hidden}
main{max-width:900px;margin:0 auto;padding:28px 18px 0;text-align:center;position:relative;z-index:1}
body::before{content:"";position:fixed;inset:0;pointer-events:none;background-image:radial-gradient(2px 2px at 12% 18%,#fff,transparent),radial-gradient(2px 2px at 82% 12%,#fff,transparent),radial-gradient(3px 3px at 70% 40%,#fff,transparent),radial-gradient(2px 2px at 25% 55%,#fff,transparent),radial-gradient(2px 2px at 92% 72%,#fff,transparent),radial-gradient(3px 3px at 6% 82%,#fff,transparent);animation:tw 3.5s ease-in-out infinite alternate}
#wish{font-family:"Caveat",cursive,"Comic Sans MS";font-size:clamp(25px,5.5vw,31px);line-height:1.3;margin:6px 0 0;min-height:1.3em;opacity:0;transition:opacity 1.4s}
#wish.on{opacity:1}
.initials{display:flex;justify-content:center;align-items:center;gap:14px}
.letter{width:92px;height:92px;border-radius:28px;display:grid;place-items:center;font-size:62px;font-weight:700;color:#fff;
  box-shadow:0 6px 0 rgba(74,29,107,.25);animation:bob 3.2s ease-in-out infinite}
.letter.m{background:var(--rose);transform:rotate(-6deg)}
.letter.l{background:var(--orchid);transform:rotate(6deg);animation-delay:-1.6s}
.heart{font-size:34px;color:var(--rose)}
h1{font-family:"Great Vibes","Snell Roundhand",cursive;font-size:clamp(46px,12vw,92px);line-height:1.1;margin:14px 0 2px;font-weight:400;text-shadow:0 0 22px rgba(255,255,255,.9),0 3px 14px rgba(169,107,255,.4)}
.sub{margin:0 0 6px;font-size:18px;opacity:.85}
#view{width:100%;height:clamp(340px,62vh,580px);margin-top:6px;cursor:grab;touch-action:pan-y;position:relative}
#view:active{cursor:grabbing}
#view canvas{display:block;width:100%;height:100%}
.hint{font-size:15px;opacity:.75;margin:2px 0 0}
button{font:inherit;font-weight:700;font-size:18px;color:#fff;background:var(--orchid);border:0;border-radius:999px;
  padding:13px 26px;cursor:pointer;box-shadow:0 5px 0 rgba(74,29,107,.3)}
button:active{transform:translateY(3px);box-shadow:0 2px 0 rgba(74,29,107,.3)}
button:focus-visible{outline:3px solid var(--rose);outline-offset:3px}
.card{background:var(--card);border:3px solid var(--line);border-radius:30px;max-width:560px;margin:34px auto 0;padding:26px 24px}
.card p{font-family:"Caveat",cursive,"Comic Sans MS";font-size:clamp(25px,5.5vw,31px);line-height:1.3;margin:0 0 10px}
.card .sign{text-align:right;margin:0}
.st{fill:none;stroke:#4fae7d;stroke-width:4;stroke-linecap:round}
.flowers{margin:26px -18px 0;display:block;width:calc(100% + 36px);height:auto}
.sway{transform-box:fill-box;transform-origin:center bottom;animation:sway 3.6s ease-in-out infinite}
.fall{position:fixed;top:-30px;pointer-events:none;font-size:26px;animation:fall linear forwards;z-index:5}
@keyframes tw{from{opacity:.25}to{opacity:1}}
@keyframes bob{0%,100%{translate:0 0}50%{translate:0 -8px}}
@keyframes sway{0%,100%{rotate:-4deg}50%{rotate:4deg}}
@keyframes fall{to{transform:translateY(110vh) rotate(360deg);opacity:.8}}
@media (max-width:560px){.letter{width:76px;height:76px;font-size:50px}}
@media (prefers-reduced-motion:reduce){*{animation:none!important}}
</style>
</head>
<body>
<main>
  <div class="initials" aria-label="M and L">
    <div class="letter m">M</div><div class="heart">♥</div><div class="letter l">L</div>
  </div>
  <h1>Happy Birthday, Lolo!</h1>
  <p class="sub">Make a wish, then blow out the candles ✨</p>

  <div id="view" role="img" aria-label="A 3D pixel-art birthday cake with a bunny and a cat. Drag to rotate."></div>
  <p class="hint">↔ Drag to spin around and see them from behind</p>

  <!-- 🎵 Put your song file in the same folder as this page and name it 7457913129_tk.mp3 -->
  <audio id="song" src="7457913129_tk.mp3" loop preload="auto"></audio>
  <p style="margin:14px 0 0;display:flex;gap:12px;justify-content:center;flex-wrap:wrap">
    <button id="blow" type="button">Blow out the candles</button>
    <button id="music" type="button" style="background:var(--rose)">♫ Play our song</button>
  </p>
  <p id="musicnote" class="sub" style="font-size:15px;min-height:1.4em"></p>
  <p id="wish" aria-live="polite">Your wish is on its way ✨ May every single one come true, Lolo.</p>

  <section class="card" aria-label="Birthday message">
    <!-- ✏️ EDIT YOUR MESSAGE HERE -->
    <p>Happy birthday, Lolo!</p>
    <p>I hope your day is full of cake, flowers, and everything you love. Thank you for being you. I’m so glad you’re in my world.</p>
    <p class="sign">With love, M ♥</p>
  </section>

  <svg class="flowers" viewBox="0 0 700 170" aria-hidden="true"><defs><ellipse id="p1" cx="0" cy="-26" rx="15" ry="22"/><ellipse id="p2" cx="0" cy="-17" rx="12" ry="17"/><ellipse id="p3" cx="0" cy="-9" rx="8" ry="11"/><ellipse id="p4" cx="0" cy="-19" rx="4.5" ry="17"/><path id="lf" d="M0 0C12-16 30-14 40-26 32-4 14 8 0 0Z"/><symbol id="pe" viewBox="-50 -50 100 100"><g fill="currentColor" stroke="#fff" stroke-opacity=".6" stroke-width="1.2"><g opacity=".85"><use href="#p1" transform="rotate(0)"/><use href="#p1" transform="rotate(45)"/><use href="#p1" transform="rotate(90)"/><use href="#p1" transform="rotate(135)"/><use href="#p1" transform="rotate(180)"/><use href="#p1" transform="rotate(225)"/><use href="#p1" transform="rotate(270)"/><use href="#p1" transform="rotate(315)"/></g><g opacity=".95"><use href="#p2" transform="rotate(20)"/><use href="#p2" transform="rotate(80)"/><use href="#p2" transform="rotate(140)"/><use href="#p2" transform="rotate(200)"/><use href="#p2" transform="rotate(260)"/><use href="#p2" transform="rotate(320)"/></g></g><g fill="#fff" fill-opacity=".45" stroke="currentColor" stroke-opacity=".7" stroke-width="1.2"><use href="#p3" transform="rotate(10)"/><use href="#p3" transform="rotate(82)"/><use href="#p3" transform="rotate(154)"/><use href="#p3" transform="rotate(226)"/><use href="#p3" transform="rotate(298)"/></g><circle r="4.5" fill="#fff" opacity=".6"/></symbol><symbol id="dz" viewBox="-50 -50 100 100"><g fill="#fff" stroke="currentColor" stroke-opacity=".5" stroke-width="1.2"><use href="#p4" transform="rotate(0)"/><use href="#p4" transform="rotate(30)"/><use href="#p4" transform="rotate(60)"/><use href="#p4" transform="rotate(90)"/><use href="#p4" transform="rotate(120)"/><use href="#p4" transform="rotate(150)"/><use href="#p4" transform="rotate(180)"/><use href="#p4" transform="rotate(210)"/><use href="#p4" transform="rotate(240)"/><use href="#p4" transform="rotate(270)"/><use href="#p4" transform="rotate(300)"/><use href="#p4" transform="rotate(330)"/></g><circle r="8" fill="#ffd84d" stroke="#e8a92c" stroke-width="1.5"/><circle r="3" cx="-2" cy="-2" fill="#fff3a8"/></symbol><symbol id="tl" viewBox="-50 -50 100 100"><path d="M-15-6C-20-30-7-40 0-47 7-40 20-30 15-6 9 5-9 5-15-6Z" fill="currentColor" stroke="#fff" stroke-opacity=".6" stroke-width="1.2"/><path d="M-3-44C-14-28-12-8-4 3 4-8 4-28-3-44Z" fill="#fff" fill-opacity=".3"/><path d="M0-47C-5-30-5-12 0 4" fill="none" stroke="#fff" stroke-opacity=".7" stroke-width="1.3"/></symbol></defs><g class="sway"><path class="st" d="M60 170C54 140 66 120 60 96"/><use href="#lf" transform="translate(58 152) rotate(-8)" fill="#6cc79a"/><use href="#lf" transform="translate(60 132) scale(-1 1) rotate(-8)" fill="#82d8a8"/><use href="#pe" x="14.0" y="50.0" width="92" height="92" style="color:#ff7eb6"/></g><g class="sway"><path class="st" d="M150 170C146 140 152 110 150 82"/><use href="#lf" transform="translate(148 150) rotate(-8)" fill="#6cc79a"/><use href="#lf" transform="translate(150 128) scale(-1 1) rotate(-8)" fill="#82d8a8"/><use href="#tl" x="110.0" y="34.0" width="80" height="80" style="color:#b57bff"/></g><g class="sway"><path class="st" d="M240 170C236 150 244 130 240 108"/><use href="#lf" transform="translate(238 156) rotate(-8)" fill="#6cc79a"/><use href="#lf" transform="translate(240 138) scale(-1 1) rotate(-8)" fill="#82d8a8"/><use href="#dz" x="204.0" y="72.0" width="72" height="72" style="color:#ffb3d4"/></g><g class="sway"><path class="st" d="M350 170C344 130 356 100 350 74"/><use href="#lf" transform="translate(348 156) rotate(-8)" fill="#6cc79a"/><use href="#lf" transform="translate(350 124) scale(-1 1) rotate(-8)" fill="#82d8a8"/><use href="#pe" x="290.0" y="14.0" width="120" height="120" style="color:#ff9ccb"/></g><g class="sway"><path class="st" d="M460 170C466 150 456 128 460 112"/><use href="#lf" transform="translate(458 158) rotate(-8)" fill="#6cc79a"/><use href="#lf" transform="translate(460 140) scale(-1 1) rotate(-8)" fill="#82d8a8"/><use href="#dz" x="426.0" y="78.0" width="68" height="68" style="color:#c9a2ff"/></g><g class="sway"><path class="st" d="M550 170C555 140 546 110 550 88"/><use href="#lf" transform="translate(548 152) rotate(-8)" fill="#6cc79a"/><use href="#lf" transform="translate(550 126) scale(-1 1) rotate(-8)" fill="#82d8a8"/><use href="#tl" x="510.0" y="40.0" width="80" height="80" style="color:#ff9ccb"/></g><g class="sway"><path class="st" d="M645 170C651 140 639 120 645 100"/><use href="#lf" transform="translate(643 154) rotate(-8)" fill="#6cc79a"/><use href="#lf" transform="translate(645 134) scale(-1 1) rotate(-8)" fill="#82d8a8"/><use href="#pe" x="600.0" y="55.0" width="90" height="90" style="color:#c9a2ff"/></g><g fill="#fff" opacity=".85"><circle cx="112" cy="34" r="2.2"/><circle cx="205" cy="52" r="1.6"/><circle cx="300" cy="20" r="2"/><circle cx="410" cy="30" r="2.4"/><circle cx="505" cy="58" r="1.6"/><circle cx="600" cy="26" r="2"/><circle cx="680" cy="64" r="1.8"/></g></svg>
</main>

<script>
(function(){
  /* ---------- voxel helpers ---------- */
  function Grid(){ this.m = new Map(); }
  Grid.prototype.set = function(x,y,z,c){ this.m.set(x+','+y+','+z,[x,y,z,c]); };
  Grid.prototype.ell = function(cx,cy,cz,rx,ry,rz,c){
    for (var x=Math.floor(cx-rx); x<=cx+rx; x++)
    for (var y=Math.floor(cy-ry); y<=cy+ry; y++)
    for (var z=Math.floor(cz-rz); z<=cz+rz; z++){
      var a=(x-cx)/rx, b=(y-cy)/ry, d=(z-cz)/rz;
      if (a*a+b*b+d*d<=1) this.set(x,y,z,c);
    }
  };
  Grid.prototype.cyl = function(y0,y1,r,c){
    for (var y=y0; y<=y1; y++)
    for (var x=-r; x<=r; x++)
    for (var z=-r; z<=r; z++)
      if (x*x+z*z<=r*r) this.set(x,y,z,typeof c==='function'?c(x,y,z):c);
  };
  function mesh(grid, mat){
    var a = Array.from(grid.m.values());
    var im = new THREE.InstancedMesh(new THREE.BoxGeometry(.95,.95,.95), mat, a.length);
    var o = new THREE.Object3D(), col = new THREE.Color();
    a.forEach(function(v,i){
      o.position.set(v[0],v[1],v[2]); o.updateMatrix(); im.setMatrixAt(i,o.matrix);
      col.set(v[3]).multiplyScalar(.88+Math.random()*.12); im.setColorAt(i,col);
    });
    im.instanceMatrix.needsUpdate = true; im.instanceColor.needsUpdate = true;
    return im;
  }

  /* ---------- build the scene data ---------- */
  var g = new Grid(), fl = new Grid(), i, a;
  var DARK = '#4a1d6b', PINK = '#ff8cc2', WHITE = '#ffffff';

  // cake
  g.cyl(0,0,17,'#a96bff');
  g.cyl(1,10,14,function(x,y,z){
    if (x*x+z*z>150 && Math.random()<.05) return ['#ffd84d','#7fd6ff','#ffffff'][(x+z+20)%3];
    return y===10 ? WHITE : PINK;
  });
  for (a=0; a<6.28; a+=.1){
    var L = 2+Math.floor(Math.random()*3);
    for (i=0;i<L;i++) g.set(Math.round(14*Math.cos(a)), 10-i, Math.round(14*Math.sin(a)), WHITE);
  }
  g.cyl(11,17,9,function(x,y){ return y===17 ? WHITE : '#c9a2ff'; });
  for (a=0; a<6.28; a+=.15){
    var L2 = 2+Math.floor(Math.random()*2);
    for (i=0;i<L2;i++) g.set(Math.round(9*Math.cos(a)), 17-i, Math.round(9*Math.sin(a)), WHITE);
  }
  [[-4,'#ffd84d'],[0,'#ff6fae'],[4,'#7fd6ff']].forEach(function(c){
    for (var y=18; y<=22; y++) g.set(c[0],y,0,c[1]);
    fl.set(c[0],23,0,'#ff9a1f'); fl.set(c[0],24,0,'#ffb02e'); fl.set(c[0],25,0,'#ffe27a');
  });

  // bunny (left)
  var bx = -29;
  g.ell(bx,5,0,6,4.5,5.5,WHITE);
  g.ell(bx,13,2,5,4.5,4.5,WHITE);
  [-2.5,2.5].forEach(function(s){
    g.ell(bx+s,22,1,1.7,5.5,1.3,WHITE);
    g.ell(bx+s,22,2,.9,4.5,.6,'#ffb3d4');
  });
  g.ell(bx-3,1,4,2,1,2.5,WHITE); g.ell(bx+3,1,4,2,1,2.5,WHITE);
  g.ell(bx,5,-6,2,2,2,WHITE);
  g.set(bx-2,14,6,DARK); g.set(bx+2,14,6,DARK);
  g.set(bx,12,7,'#ff6fae'); g.set(bx-4,12,5,'#ff9cc8'); g.set(bx+4,12,5,'#ff9cc8');

  // cat (right)
  var cx = 29, LIL = '#c9a2ff';
  g.ell(cx,5,0,6,4.5,5.5,LIL);
  g.ell(cx,13,2,5.5,4.5,4.5,LIL);
  g.ell(cx-3,1,4,2,1,2.5,LIL); g.ell(cx+3,1,4,2,1,2.5,LIL);
  [-1,1].forEach(function(s){
    for (var k=0;k<5;k++){
      var w = Math.max(0, 2-Math.floor(k*.6));
      for (var dx=-w; dx<=w; dx++) for (var dz=0; dz<2; dz++)
        g.set(cx+s*3+dx, 16+k, 1+dz, (dz===1&&k<3)?'#ffb3d4':LIL);
    }
    g.set(cx+s*2,14,6,DARK); g.set(cx+s*2,13,6,DARK);
    g.set(cx+s*4,12,5,'#ff9cc8');
    for (var w2=0; w2<4; w2++){ g.set(cx+s*(6+w2),12,5,DARK); g.set(cx+s*(6+w2),11+(w2>1?-1:0),4,DARK); }
  });
  g.set(cx,12,7,'#ff6fae');
  for (i=0;i<=11;i++){
    var tx = cx+7+Math.round(2.5*Math.sin(i/3));
    [0,1].forEach(function(d){ [0,1].forEach(function(e){ g.set(tx+d,2+i,-4+e,i>9?'#8f5fd6':LIL); }); });
  }

  /* ---------- three.js ---------- */
  var host = document.getElementById('view');
  var renderer, scene, cam, root;
  try {
    renderer = new THREE.WebGLRenderer({antialias:true, alpha:true});
  } catch(e){
    host.innerHTML = '<p class="sub" style="padding:40px 10px">Your browser can’t show the 3D scene.</p>'; return;
  }
  renderer.setPixelRatio(Math.min(window.devicePixelRatio||1, 2));
  host.appendChild(renderer.domElement);
  scene = new THREE.Scene();
  scene.add(new THREE.AmbientLight(0xffffff,.78));
  var l1 = new THREE.DirectionalLight(0xffffff,.65); l1.position.set(30,60,50); scene.add(l1);
  var l2 = new THREE.DirectionalLight(0xffeaf6,.45); l2.position.set(-30,40,-50); scene.add(l2);
  cam = new THREE.PerspectiveCamera(35,1,1,600);
  root = new THREE.Group(); scene.add(root);
  root.add(mesh(g, new THREE.MeshLambertMaterial()));
  var flames = mesh(fl, new THREE.MeshBasicMaterial());
  root.add(flames);
  var balloons = [];
  [[-18,30,6,'#ff7eb6'],[18,34,4,'#b57bff'],[0,37,-15,'#ffd84d'],[-12,33,-19,'#7fd6ff']].forEach(function(b,i){
    var q = new Grid(); q.ell(0,0,0,4,5,4,b[3]);
    q.set(-2,3,2,'#ffffff'); q.set(-2,4,1,'#ffffff'); q.set(0,-6,0,b[3]);
    for (var k=1;k<=10;k++) q.set(Math.round(Math.sin(k/2)),-6-k,0,'#ffffff');
    var m = mesh(q, new THREE.MeshLambertMaterial()); m.position.set(b[0],b[1],b[2]); root.add(m);
    balloons.push({mesh:m,y:b[1],p:i*1.7});
  });

  function resize(){
    var w = host.clientWidth, h = host.clientHeight;
    renderer.setSize(w,h,false); cam.aspect = w/h; cam.updateProjectionMatrix();
    var d = Math.max(90, 124/cam.aspect);
    cam.position.set(0, 26+d*.14, d); cam.lookAt(0,11,0);
  }
  window.addEventListener('resize', resize); resize();

  /* drag to rotate (horizontal), auto-spin when idle */
  var reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  var drag=false, lastX=0, idleAt=0;
  root.rotation.y = -.35;
  host.addEventListener('pointerdown', function(e){ drag=true; lastX=e.clientX; host.setPointerCapture(e.pointerId); });
  host.addEventListener('pointermove', function(e){ if(!drag) return; root.rotation.y += (e.clientX-lastX)*.012; lastX=e.clientX; });
  function up(){ drag=false; idleAt=performance.now()+2500; }
  host.addEventListener('pointerup', up); host.addEventListener('pointercancel', up);
  (function loop(t){
    requestAnimationFrame(loop);
    if (!drag && !reduce && t>idleAt) root.rotation.y += .0045;
    balloons.forEach(function(b){ b.mesh.position.y = b.y + Math.sin(t/700+b.p)*1.6; });
    flames.position.y = Math.sin(t/90)*.25;
    renderer.render(scene,cam);
  })(0);

  /* ---------- buttons ---------- */
  var btn = document.getElementById('blow'), out = false;
  var bits = ['❀','♥','✿','💗','🌸'];
  function burst(){
    if (reduce) return;
    for (var i=0;i<32;i++){
      var s = document.createElement('span');
      s.className='fall'; s.textContent=bits[i%bits.length];
      s.style.left=Math.random()*100+'vw';
      s.style.animationDuration=(3+Math.random()*3)+'s';
      s.style.animationDelay=(Math.random()*.8)+'s';
      s.style.color=i%2?'#ff6fae':'#a96bff';
      document.body.appendChild(s);
      setTimeout(function(el){ el.remove(); },7500,s);
    }
  }
  btn.addEventListener('click', function(){
    out = !out; flames.visible = !out;
    btn.textContent = out ? 'Light them again' : 'Blow out the candles';
    document.getElementById("wish").classList.toggle("on", out);
    if (out) burst();
  });
  var song = document.getElementById('song'), mbtn = document.getElementById('music'), note = document.getElementById('musicnote');
  mbtn.addEventListener('click', function(){
    if (song.paused){
      song.play().then(function(){ mbtn.textContent='❚❚ Pause our song'; note.textContent=''; })
      .catch(function(){ note.textContent='Song not found. Put 7457913129_tk.mp3 in the same folder as this page.'; });
    } else { song.pause(); mbtn.textContent='♫ Play our song'; }
  });
  song.addEventListener('error', function(){ note.textContent='Song not found. Put 7457913129_tk.mp3 in the same folder as this page.'; });
})();
</script>
</body>
</html>
