<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Quer sair comigo?</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap">
<style>
:root{
  --bg:#ffd6e8; --bg2:#ffb3d1; --ink:#3a1230; --card:#fff8fc; --pink:#ff4f9a; --red:#e8194f;
  --blue:#3b8bff; --yellow:#ffd23f; --white:#fff; --shadow:#3a1230;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){ --bg:#ffd6e8; --bg2:#ffb3d1; --ink:#3a1230; --card:#fff8fc; }
}
*,*::before,*::after{box-sizing:border-box}
html{height:100%;scroll-padding-top:env(safe-area-inset-top,0px)}
body{
  margin:0;min-height:100%;font-family:'Press Start 2P','Courier New',monospace;color:var(--ink);
  background:
    linear-gradient(45deg,var(--bg2) 25%,transparent 25%,transparent 75%,var(--bg2) 75%) 0 0/32px 32px,
    linear-gradient(45deg,var(--bg2) 25%,transparent 25%,transparent 75%,var(--bg2) 75%) 16px 16px/32px 32px,
    var(--bg);
  image-rendering:pixelated; overflow-x:hidden;
}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--bg);z-index:10}
main{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:20px 14px}
.box{
  width:100%;max-width:520px;background:var(--card);border:6px solid var(--shadow);
  box-shadow:0 0 0 4px var(--white) inset,8px 8px 0 var(--shadow);padding:24px 16px;text-align:center;position:relative;
}
.box::before,.box::after{content:"";position:absolute;width:12px;height:12px;background:var(--pink);top:6px}
.box::before{left:6px}.box::after{right:6px}
h1{font-size:clamp(16px,5vw,24px);line-height:1.6;margin:14px 0 18px}
p{font-size:11px;line-height:1.9;margin:0 0 16px}
.sprite{display:block;margin:0 auto;width:128px;height:128px;image-rendering:pixelated}
.sprite.small{width:96px;height:96px}
.float{animation:bob 1.2s steps(2) infinite}
@keyframes bob{50%{transform:translateY(-8px)}}
.btns{display:flex;gap:14px;justify-content:center;flex-wrap:wrap;position:relative;min-height:70px}
button{
  font-family:inherit;font-size:13px;color:var(--white);background:var(--pink);border:4px solid var(--shadow);
  box-shadow:0 6px 0 var(--shadow);padding:14px 18px;cursor:pointer;text-transform:none;
  transition:transform .08s steps(2),box-shadow .08s steps(2);
}
button:active{transform:translateY(6px);box-shadow:0 0 0 var(--shadow)}
button:focus-visible{outline:4px dashed var(--blue);outline-offset:3px}
button.no{background:var(--blue)}
button.yes{background:var(--red);transition:font-size .15s steps(3)}
.opt{display:block;width:100%;margin:0 0 16px;background:var(--white);color:var(--ink);font-size:11px;line-height:1.7;padding:14px 10px}
.opt:hover,.opt:focus-visible{background:var(--yellow)}
.hint{font-size:10px;color:var(--red);min-height:32px;line-height:1.8;margin-top:10px}
.friends{display:flex;justify-content:center;gap:10px;margin-top:22px}
.friends svg,.kiss svg{width:56px;height:56px;shape-rendering:crispEdges;image-rendering:pixelated;animation:bob 1.2s steps(2) infinite}
.friends svg:nth-child(2){animation-delay:.4s}.friends svg:nth-child(3){animation-delay:.8s}
.kiss{position:relative;display:flex;justify-content:center;align-items:flex-end;height:130px;margin:18px 0 8px}
.kiss svg{width:92px;height:92px;animation:none}
.kiss .k1{animation:lean1 1.2s steps(2) infinite}.kiss .k2{animation:lean2 1.2s steps(2) infinite}
@keyframes lean1{50%{transform:translateX(8px)}}@keyframes lean2{50%{transform:translateX(-8px)}}
.hearts{position:absolute;left:50%;bottom:62px;width:0;height:0}
.hearts i{position:absolute;left:-9px;bottom:0;width:18px;height:18px;opacity:0;image-rendering:pixelated;background:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 8 8' shape-rendering='crispEdges'%3E%3Cpath fill='%23ff4f9a' d='M1 1h2v1h2V1h2v2H6v1H5v1H4v1H3V5H2V4H1z'/%3E%3C/svg%3E") center/contain no-repeat;animation:rise 2.4s linear infinite}
.hearts i:nth-child(1){--x:-14px;animation-delay:0s}.hearts i:nth-child(2){--x:12px;animation-delay:.5s}.hearts i:nth-child(3){--x:-4px;animation-delay:1s}.hearts i:nth-child(4){--x:18px;animation-delay:1.5s}.hearts i:nth-child(5){--x:-20px;animation-delay:2s}
@keyframes rise{0%{opacity:0;transform:translate(var(--x),0) scale(.6)}20%{opacity:1}100%{opacity:0;transform:translate(var(--x),-100px) scale(1.2)}}
@media (prefers-reduced-motion:reduce){.friends svg,.kiss svg,.hearts i{animation:none}.hearts i{opacity:1}}
a.send{display:inline-block;font-family:inherit;font-size:11px;line-height:1.7;color:#fff;background:#e8194f;border:4px solid var(--shadow);box-shadow:0 6px 0 var(--shadow);padding:14px 16px;text-decoration:none}
a.send:active{transform:translateY(6px);box-shadow:none}
a.send:focus-visible{outline:4px dashed var(--blue);outline-offset:3px}
.hidden{display:none}
.big{font-size:clamp(14px,4.4vw,20px);line-height:1.7;color:var(--red);margin:10px 0}
.ticket{background:var(--white);border:4px solid var(--shadow);padding:14px 10px;margin:14px 0;font-size:11px;line-height:2.1;text-align:left}
.tiny{font-size:7px;line-height:1.8;opacity:.75;margin-top:18px}
#confetti{position:fixed;inset:0;pointer-events:none;z-index:50}
@media (prefers-reduced-motion:reduce){.float{animation:none}}
</style>
</head>
<body>
<canvas id="confetti"></canvas>
<svg width="0" height="0" style="position:absolute" aria-hidden="true"><defs>
<g id="kitty">
<rect x="3" y="2" width="3" height="3" fill="#3a1230"/><rect x="10" y="2" width="3" height="3" fill="#3a1230"/>
<rect x="3" y="3" width="2" height="2" fill="#fff"/><rect x="11" y="3" width="2" height="2" fill="#fff"/>
<rect x="2" y="5" width="12" height="8" fill="#3a1230"/><rect x="3" y="5" width="10" height="7" fill="#fff"/>
<rect x="4" y="8" width="1" height="2" fill="#3a1230"/><rect x="11" y="8" width="1" height="2" fill="#3a1230"/>
<rect x="7" y="9" width="2" height="1" fill="#ffd23f"/>
<rect x="1" y="9" width="2" height="1" fill="#3a1230"/><rect x="13" y="9" width="2" height="1" fill="#3a1230"/>
<rect x="9" y="2" width="5" height="3" fill="#3a1230"/><rect x="10" y="3" width="3" height="1" fill="#ff4f9a"/><rect x="9" y="2" width="1" height="3" fill="#ff4f9a"/><rect x="13" y="2" width="1" height="3" fill="#ff4f9a"/>
<rect x="11" y="3" width="1" height="1" fill="#e8194f"/>
<rect x="4" y="12" width="8" height="2" fill="#3a1230"/><rect x="5" y="12" width="6" height="1" fill="#ff4f9a"/>
</g>
<g id="pika">
<rect x="3" y="0" width="2" height="2" fill="#3a1230"/><rect x="11" y="0" width="2" height="2" fill="#3a1230"/>
<rect x="3" y="2" width="2" height="2" fill="#ffd23f"/><rect x="11" y="2" width="2" height="2" fill="#ffd23f"/>
<rect x="2" y="4" width="12" height="9" fill="#3a1230"/><rect x="3" y="4" width="10" height="8" fill="#ffd23f"/>
<rect x="5" y="6" width="1" height="2" fill="#3a1230"/><rect x="10" y="6" width="1" height="2" fill="#3a1230"/>
<rect x="3" y="9" width="2" height="2" fill="#e8194f"/><rect x="11" y="9" width="2" height="2" fill="#e8194f"/>
<rect x="7" y="9" width="2" height="1" fill="#3a1230"/>
<rect x="4" y="13" width="8" height="2" fill="#3a1230"/><rect x="5" y="13" width="6" height="1" fill="#ffd23f"/>
</g>
<g id="jiggly">
<rect x="2" y="4" width="12" height="10" fill="#3a1230"/><rect x="3" y="4" width="10" height="9" fill="#ffb3d1"/>
<rect x="3" y="2" width="3" height="3" fill="#3a1230"/><rect x="10" y="2" width="3" height="3" fill="#3a1230"/>
<rect x="4" y="3" width="1" height="2" fill="#ffb3d1"/><rect x="11" y="3" width="1" height="2" fill="#ffb3d1"/>
<rect x="6" y="1" width="4" height="1" fill="#3a1230"/><rect x="7" y="2" width="2" height="2" fill="#ffb3d1"/>
<rect x="4" y="6" width="3" height="4" fill="#3a1230"/><rect x="9" y="6" width="3" height="4" fill="#3a1230"/>
<rect x="5" y="7" width="1" height="2" fill="#3b8bff"/><rect x="10" y="7" width="1" height="2" fill="#3b8bff"/>
<rect x="7" y="11" width="2" height="1" fill="#3a1230"/>
</g>
<g id="mimi">
<rect x="3" y="0" width="2" height="2" fill="#3a1230"/><rect x="11" y="0" width="2" height="2" fill="#3a1230"/>
<rect x="3" y="2" width="2" height="2" fill="#f2d65a"/><rect x="11" y="2" width="2" height="2" fill="#f2d65a"/>
<rect x="2" y="4" width="12" height="10" fill="#3a1230"/><rect x="3" y="4" width="10" height="9" fill="#f2d65a"/>
<rect x="5" y="7" width="1" height="2" fill="#3a1230"/><rect x="10" y="7" width="1" height="2" fill="#3a1230"/>
<rect x="4" y="10" width="1" height="1" fill="#e8194f"/><rect x="11" y="10" width="1" height="1" fill="#e8194f"/>
<rect x="7" y="10" width="2" height="1" fill="#3a1230"/>
<rect x="4" y="14" width="2" height="1" fill="#3a1230"/><rect x="10" y="14" width="2" height="1" fill="#3a1230"/>
</g>
</defs></svg>
<main>
  <div class="box">

    <section id="s1">
      <svg class="sprite float" viewBox="0 0 16 16" shape-rendering="crispEdges" aria-label="Pixel Hello Kitty">
        <g id="kitty-s1">
          <rect x="3" y="2" width="3" height="3" fill="#3a1230"/><rect x="10" y="2" width="3" height="3" fill="#3a1230"/>
          <rect x="3" y="3" width="2" height="2" fill="#fff"/><rect x="11" y="3" width="2" height="2" fill="#fff"/>
          <rect x="2" y="5" width="12" height="8" fill="#3a1230"/>
          <rect x="3" y="5" width="10" height="7" fill="#fff"/>
          <rect x="4" y="8" width="1" height="2" fill="#3a1230"/><rect x="11" y="8" width="1" height="2" fill="#3a1230"/>
          <rect x="7" y="9" width="2" height="1" fill="#ffd23f"/>
          <rect x="1" y="9" width="2" height="1" fill="#3a1230"/><rect x="13" y="9" width="2" height="1" fill="#3a1230"/>
          <rect x="9" y="2" width="5" height="3" fill="#3a1230"/>
          <rect x="10" y="3" width="3" height="1" fill="#ff4f9a"/><rect x="9" y="2" width="1" height="3" fill="#ff4f9a"/><rect x="13" y="2" width="1" height="3" fill="#ff4f9a"/>
          <rect x="11" y="3" width="1" height="1" fill="#e8194f"/>
          <rect x="4" y="12" width="8" height="2" fill="#3a1230"/><rect x="5" y="12" width="6" height="1" fill="#ff4f9a"/>
        </g>
      </svg>
      <h1>quer sair comigo?</h1>
      <div class="btns" id="btns">
        <button class="yes" id="yes">sim 💖</button>
        <button class="no" id="no">não</button>
      </div>
      <div class="hint" id="hint"></div>
      <div class="friends"><svg viewBox="0 0 16 16"><use href="#pika"/></svg><svg viewBox="0 0 16 16"><use href="#kitty"/></svg><svg viewBox="0 0 16 16"><use href="#jiggly"/></svg></div>
    </section>

    <section id="s2" class="hidden">
      <svg class="sprite small float" viewBox="0 0 16 16" shape-rendering="crispEdges" aria-label="Pixel Pokébola">
        <rect x="4" y="1" width="8" height="1" fill="#3a1230"/><rect x="2" y="2" width="12" height="1" fill="#3a1230"/>
        <rect x="1" y="3" width="14" height="10" fill="#3a1230"/><rect x="2" y="13" width="12" height="1" fill="#3a1230"/><rect x="4" y="14" width="8" height="1" fill="#3a1230"/>
        <rect x="4" y="2" width="8" height="1" fill="#e8194f"/><rect x="2" y="3" width="12" height="4" fill="#e8194f"/>
        <rect x="2" y="9" width="12" height="4" fill="#fff"/><rect x="4" y="13" width="8" height="1" fill="#fff"/>
        <rect x="2" y="7" width="12" height="2" fill="#3a1230"/>
        <rect x="6" y="6" width="4" height="4" fill="#3a1230"/><rect x="7" y="7" width="2" height="2" fill="#fff"/>
        <rect x="3" y="4" width="2" height="1" fill="#ff8fb8"/>
      </svg>
      <h1 id="t2">selecione a data e o horário</h1>
      <div id="dates"></div>
      <div class="friends"><svg viewBox="0 0 16 16"><use href="#kitty"/></svg><svg viewBox="0 0 16 16"><use href="#pika"/></svg><svg viewBox="0 0 16 16"><use href="#mimi"/></svg></div>
    </section>

    <section id="s3" class="hidden">
      <svg class="sprite small float" viewBox="0 0 16 16" shape-rendering="crispEdges" aria-label="Pixel coração">
        <rect x="2" y="3" width="4" height="1" fill="#3a1230"/><rect x="10" y="3" width="4" height="1" fill="#3a1230"/>
        <rect x="1" y="4" width="6" height="4" fill="#3a1230"/><rect x="9" y="4" width="6" height="4" fill="#3a1230"/>
        <rect x="2" y="8" width="12" height="2" fill="#3a1230"/><rect x="3" y="10" width="10" height="1" fill="#3a1230"/>
        <rect x="4" y="11" width="8" height="1" fill="#3a1230"/><rect x="6" y="12" width="4" height="1" fill="#3a1230"/>
        <rect x="2" y="4" width="4" height="4" fill="#ff4f9a"/><rect x="10" y="4" width="4" height="4" fill="#ff4f9a"/>
        <rect x="3" y="8" width="10" height="2" fill="#ff4f9a"/><rect x="4" y="10" width="8" height="1" fill="#ff4f9a"/><rect x="6" y="11" width="4" height="1" fill="#ff4f9a"/>
        <rect x="3" y="5" width="2" height="1" fill="#fff"/>
      </svg>
      <h1>agora escolhe o lugar</h1>
      <div id="places"></div>
      <div class="friends"><svg viewBox="0 0 16 16"><use href="#mimi"/></svg><svg viewBox="0 0 16 16"><use href="#kitty"/></svg><svg viewBox="0 0 16 16"><use href="#jiggly"/></svg></div>
    </section>

    <section id="s4" class="hidden">
      <svg class="sprite float" viewBox="0 0 16 16" shape-rendering="crispEdges" aria-hidden="true">
        <use href="#kitty"/>
      </svg>
      <div class="big">UHUUU!!! 🎉<br>VOCÊ TEM UM DATE COM A DUDINHA!</div>
      <div class="ticket" id="ticket"></div>
      <a class="send" id="send" href="#" target="_blank" rel="noopener">mandar minha resposta 💌</a>
      <div class="kiss" aria-label="Hello Kitty e Mimikyu dando um beijinho"><svg class="k1" viewBox="0 0 16 16"><use href="#kitty"/></svg><div class="hearts"><i></i><i></i><i></i><i></i><i></i></div><svg class="k2" viewBox="0 0 16 16"><use href="#mimi"/></svg></div>
      <div class="tiny">(dinheiro não será necessário, eu chamo, eu pago)</div>
    </section>

  </div>
</main>

<script>
(function(){
  var $ = function(id){return document.getElementById(id)};
  // COLOQUE SEU WHATSAPP AQUI (só números, com 55 + DDD). Ex: "5511999999999". Vazio = ela escolhe o contato.
  var NUMERO = "";
  var chosen = {date:"", place:""};

  // ---- botão "não" nunca funciona
  var noMsgs = [
    "ops, o botão não está quebrado... clica no sim 💖",
    "tenta de novo? o sim é mais bonito 🥺",
    "esse botão é só de enfeite 😌 clica no sim!",
    "a Hello Kitty ficou triste... clica no sim 🎀",
    "nem o Pikachu aceita um não 🐭⚡ vai de sim!",
    "erro 404: opção 'não' não encontrada. tente o sim ✨"
  ];
  var n = 0, size = 13;
  function nudge(e){
    if(e){e.preventDefault();}
    $("hint").textContent = noMsgs[n % noMsgs.length]; n++;
    size = Math.min(size + 2, 26);
    $("yes").style.fontSize = size + "px";
    var no = $("no"), btns = $("btns");
    var maxX = Math.max(0, btns.clientWidth - no.offsetWidth);
    no.style.transform = "translate(" + Math.round((Math.random()-.5)*Math.min(160,maxX)) + "px," + Math.round((Math.random()-.5)*50) + "px)";
  }
  $("no").addEventListener("click", nudge);
  $("no").addEventListener("pointerenter", function(e){ if(e.pointerType==="mouse") nudge(); });

  // ---- confete
  var cv = $("confetti"), cx = cv.getContext("2d"), parts = [], raf;
  function size_(){cv.width = innerWidth; cv.height = innerHeight}
  size_(); addEventListener("resize", size_);
  var cols = ["#ff4f9a","#e8194f","#ffd23f","#3b8bff","#ffffff","#7be0a0"];
  function boom(){
    for(var i=0;i<140;i++){
      parts.push({x:innerWidth/2,y:innerHeight/2,vx:(Math.random()-.5)*16,vy:-Math.random()*14-3,
        s:6+Math.floor(Math.random()*3)*4,c:cols[i%cols.length],life:110+Math.random()*50});
    }
    cancelAnimationFrame(raf); loop();
  }
  function loop(){
    cx.clearRect(0,0,cv.width,cv.height);
    parts = parts.filter(function(p){return p.life>0 && p.y<cv.height+20});
    parts.forEach(function(p){
      p.vy += .35; p.x += p.vx; p.y += p.vy; p.life--;
      cx.fillStyle = p.c; cx.fillRect(Math.round(p.x),Math.round(p.y),p.s,p.s);
    });
    if(parts.length) raf = requestAnimationFrame(loop);
  }

  // ---- fluxo
  function show(id){
    ["s1","s2","s3","s4"].forEach(function(s){ $(s).classList.toggle("hidden", s!==id); });
  }
  function makeOptions(container, list, onPick){
    list.forEach(function(txt){
      var b = document.createElement("button");
      b.className = "opt"; b.textContent = txt;
      b.addEventListener("click", function(){ onPick(txt); });
      container.appendChild(b);
    });
  }

  $("yes").addEventListener("click", function(){
    show("s2");
    if(!matchMedia("(prefers-reduced-motion: reduce)").matches) boom();
  });

  makeOptions($("dates"), [
    "04/12/2026 às 19:00",
    "04/12/2026 às 20:00",
    "05/12/2026 às 20:00"
  ], function(txt){ chosen.date = txt; show("s3"); });

  makeOptions($("places"), [
    "República tomar uma cerveja 🍺",
    "Voya tomar um drink 🍸",
    "Tabacabeça tomar uma cerveja com tacos 🌮"
  ], function(txt){
    chosen.place = txt;
    var m = chosen.date.match(/^(\S+) às (.+)$/);
    var t = $("ticket");
    t.innerHTML = "";
    [["DIA", m[1]],["HORÁRIO", m[2]],["LOCAL", txt]].forEach(function(r){
      var d = document.createElement("div"); d.textContent = r[0] + ": " + r[1]; t.appendChild(d);
    });
    var msg = "UHUUU! Aceitei o date! 💖\nDIA: " + m[1] + "\nHORÁRIO: " + m[2] + "\nLOCAL: " + txt;
    $("send").href = "https://wa.me/" + NUMERO + "?text=" + encodeURIComponent(msg);
    show("s4");
    if(!matchMedia("(prefers-reduced-motion: reduce)").matches) boom();
  });
})();
</script>
</body>
</html>
