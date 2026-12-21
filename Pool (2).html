<!doctype html>
<html lang="es"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Pool</title>
<meta name="claude:search" content="Juego de pool (billar) en español para el teléfono y el navegador. Se juega solo o de a dos arrastrando hacia atrás para apuntar y soltando para tirar; muestra la línea de puntería y la trayectoria de la bola golpeada. Incluye modos clásicos y modos donde hay que embocar las bolas en orden numérico, con lisas contra rayadas.">
<style>
:root{--bg:#efece4;--ink:#1c2824;--card:#fff;--acc:#0f6b57;--btn:#0f6b57;--btnink:#fff;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0e1614;--ink:#e6efeb;--card:#19251f;--acc:#3fc3a0;--btn:#3fc3a0;--btnink:#08211a}}
:root[data-theme="dark"]{--bg:#0e1614;--ink:#e6efeb;--card:#19251f;--acc:#3fc3a0;--btn:#3fc3a0;--btnink:#08211a}
html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--ink);font-family:'Bricolage Grotesque',system-ui,sans-serif;display:flex;flex-direction:column;overflow:hidden;-webkit-user-select:none;user-select:none}
#hud{display:flex;gap:8px;padding:8px 10px 4px}
.pl{flex:1;padding:6px 10px;border-radius:10px;background:var(--card);border:2px solid transparent;font-size:14px;line-height:1.3}
.pl.on{border-color:var(--acc)}
.pl b{font-weight:700}
#msg{text-align:center;font-size:14px;min-height:20px;padding:2px 10px}
#pw{height:5px;margin:2px 10px;border-radius:3px;background:var(--card)}
#pw i{display:block;height:100%;width:0;background:var(--acc);border-radius:3px}
canvas{flex:1;width:100%;min-height:0;display:block;touch-action:none}
#bar{display:flex;gap:8px;padding:6px 10px 10px}
button{font:inherit;font-weight:700;font-size:16px;border:0;border-radius:12px;padding:12px 16px;background:var(--btn);color:var(--btnink);cursor:pointer}
#bar button{flex:1;background:var(--card);color:var(--ink)}
#menu{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;background:var(--bg);padding:24px;text-align:center;z-index:5;overflow:auto}
#menu h1{margin:0;font-size:44px}
#menu p{margin:0 0 8px;max-width:320px;font-size:15px;line-height:1.4}
#bs{display:grid;grid-template-columns:1fr 1fr;gap:10px;width:100%;max-width:380px}#menu button{width:100%}#mo{font-size:13px;opacity:.8}
#toast{position:fixed;left:50%;top:40%;transform:translate(-50%,-50%);padding:10px 20px;border-radius:14px;background:var(--acc);color:var(--btnink);font-weight:700;font-size:24px;pointer-events:none;opacity:0;z-index:4;white-space:nowrap}
#toast.bad{background:#d8402f;color:#fff}
#toast.show{animation:pop 1.2s ease-out}
@keyframes pop{0%{opacity:0;transform:translate(-50%,-30%) scale(.8)}15%{opacity:1;transform:translate(-50%,-50%) scale(1.05)}75%{opacity:1}100%{opacity:0;transform:translate(-50%,-70%)}}
@media (prefers-reduced-motion:reduce){#toast.show{animation-duration:.01s}}
</style></head><body>
<div id="hud"><div class="pl" id="p1"></div><div class="pl" id="p2"></div></div>
<div id="msg"></div><div id="pw"><i id="pwi"></i></div>
<canvas id="c"></canvas><div id="toast"></div>
<div id="bar"><button id="mn">Menú</button><button id="sn">Sonido: sí</button></div>
<div id="menu"><h1 id="mt">Pool</h1><p id="ms">Arrastra hacia atrás desde cualquier punto de la pantalla y suelta para tirar. Mientras más largo el arrastre, más fuerte el golpe.</p>
<div id="bs"><button id="b1">Solo</button><button id="b2">Dos jugadores</button><button id="b3">Solo en orden</button><button id="b4">Dos en orden</button></div><p id="mo">En orden: emboca de la 1 a la 15 según el número; si embocas una fuera de orden, vuelve a la mesa. De a dos, quien emboque primero la 1 (lisas) o la 9 (rayadas) se queda con ese grupo y el rival con el otro; cada uno en orden y la 8 al final.</p></div>
<script>
const W=800,H=400,R=10,M=34,TW=W+2*M,TH=H+2*M;
const cv=document.getElementById('c'),ctx=cv.getContext('2d'),$=id=>document.getElementById(id);
const COL=['#e8b923','#2563c9','#d33a2c','#6b3fa0','#e8742a','#1f8a4c','#8c2f39','#111'];
const POCK=[[0,0,22],[W/2,0,20],[W,0,22],[0,H,22],[W/2,H,20],[W,H,22]];
let fx=[],mute=false;
let AC;function snd(f,d,t,v,fe){if(mute)return;try{AC=AC||new(window.AudioContext||window.webkitAudioContext)();if(AC.state==='suspended')AC.resume();const o=AC.createOscillator(),g=AC.createGain(),n=AC.currentTime;o.type=t||'sine';o.frequency.setValueAtTime(f,n);if(fe)o.frequency.exponentialRampToValueAtTime(fe,n+d);g.gain.setValueAtTime(v||.15,n);g.gain.exponentialRampToValueAtTime(.001,n+d);o.connect(g);g.connect(AC.destination);o.start(n);o.stop(n+d)}catch(e){}}
function wall(v){const a=Math.abs(v);if(a>1.5)snd(110,.07,'triangle',Math.min(.3,a/30))}
function shake(a){cv.animate([{transform:'translate(0,0)'},{transform:'translate('+a+'px,'+(-a*.7)+'px)'},{transform:'translate('+(-a)+'px,'+(a*.5)+'px)'},{transform:'translate(0,0)'}],{duration:220})}
function toast(t,c){const e=$('toast');e.textContent=t;e.className=c||'';void e.offsetWidth;e.classList.add('show')}
$('sn').onclick=()=>{mute=!mute;$('sn').textContent='Sonido: '+(mute?'no':'sí')};
let nxt=1,idx=[0,0],balls=[],mode='solo',turn=0,groups=[null,null],state='over',shots=0,potted=[],scratch=false,drag=null,cw=1,ch=1,s=1,ox=0,oy=0,portrait=false,dpr=1,last=0,acc=0;
function layout(){dpr=window.devicePixelRatio||1;cw=cv.clientWidth;ch=cv.clientHeight;cv.width=cw*dpr;cv.height=ch*dpr;portrait=ch>cw;const aw=portrait?TH:TW,ah=portrait?TW:TH;s=Math.min(cw/aw,ch/ah);ox=(cw-aw*s)/2;oy=(ch-ah*s)/2}
function inv(px,py){const a=portrait?(py-oy)/s:(px-ox)/s,b=portrait?(px-ox)/s:(py-oy)/s;return[a-M,b-M]}
function mk(n,x,y){return{n,x,y,vx:0,vy:0,alive:true}}
function rack(){balls=[mk(0,200,200)];let nums=[1,2,3,4,5,6,7,9,10,11,12,13,14,15].sort(()=>Math.random()-.5);nums.splice(4,0,8);let i=0;for(let r=0;r<5;r++)for(let c=0;c<=r;c++){balls.push(mk(nums[i++],560+r*17.9,200+(c-r/2)*20.3))}}
function grp(n){return n<8?'s':'p'}
function left(g){return balls.filter(b=>b.alive&&b.n&&b.n!==8&&grp(b.n)===g).length}
function hud(){const a=$('p1'),b=$('p2');if(mode==='solo'){a.className='pl on';b.className='pl';a.innerHTML='Tiros: <b>'+shots+'</b>';b.innerHTML='En mesa: <b>'+balls.filter(x=>x.alive&&x.n).length+'</b>';return}
if(mode==='osolo'){a.className='pl on';b.className='pl';a.innerHTML='Tiros: <b>'+shots+'</b>';b.innerHTML='Siguiente: <b>'+Math.min(nxt,15)+'</b>';return}
[a,b].forEach((e,i)=>{e.className='pl'+(turn===i?' on':'');const g=groups[i];e.innerHTML='Jugador <b>'+(i+1)+'</b><br>'+(g?(g==='s'?'Lisas':'Rayadas')+(mode==='oduo'?' · sigue la <b>'+SEQ[g][idx[i]]+'</b>':' · quedan '+left(g)):'Sin asignar')})}
function say(t){$('msg').textContent=t}
function start(m){mode=m;turn=0;nxt=1;idx=[0,0];groups=[null,null];shots=0;potted=[];scratch=false;drag=null;rack();state='aim';$('menu').style.display='none';hud();say(MSG[m])}
function finish(t,lose){(lose?[392,330,262,196]:[523,659,784,1047]).forEach((f,i)=>setTimeout(()=>snd(f,.3,'triangle',.2),i*130));state='over';$('mt').textContent='Fin del juego';$('ms').textContent=t;$('menu').style.display='flex';hud()}
function free(c){return balls.every(b=>b===c||!b.alive||Math.hypot(b.x-c.x,b.y-c.y)>=2*R)}
function toPlace(){toast('¡Falta!','bad');shake(6);const c=balls[0];c.alive=true;c.vx=c.vy=0;c.x=200;c.y=200;state='place'}
function resolve(){state='aim';if(mode==='osolo')return resolveOS();if(mode==='oduo')return resolveOD();const pots=potted.filter(b=>b.n),eight=pots.find(b=>b.n===8),c=balls[0];
if(mode==='solo'){if(eight&&balls.some(b=>b.alive&&b.n)){eight.alive=true;eight.x=560;eight.y=200;while(!free(eight))eight.x+=4;say('La 8 va al final. Vuelve a la mesa.')}
else if(!balls.some(b=>b.alive&&b.n)){return finish('¡Limpiaste la mesa en '+shots+' tiros!')}
else{say(pots.length?'¡Bien! Sigue.':'Sigue tirando.');if(pots.length)toast('¡Embocada!')}
if(scratch){toPlace();say('Blanca embocada. Toca y arrastra para colocarla.')}hud();return}
const me=turn,ot=1-turn,g=groups[me],inG=b=>g&&grp(b.n)===g;
if(eight){const ok=g&&left(g)===0&&!scratch&&!pots.some(b=>b.n!==8&&inG(b));return finish('Gana el Jugador '+((ok?me:ot)+1)+(ok?'.':' (la 8 se embocó antes de tiempo).'))}
if(!g&&!scratch){const f=pots.find(b=>b.n!==8);if(f){groups[me]=grp(f.n);groups[ot]=groups[me]==='s'?'p':'s'}}
const keep=!scratch&&pots.some(b=>b.n!==8&&groups[me]&&grp(b.n)===groups[me]);
if(!keep)turn=ot;
if(scratch){toPlace();say('Falta del Jugador '+(me+1)+'. Jugador '+(turn+1)+': coloca la blanca.')}
else{say(keep?'¡Sigue el Jugador '+(turn+1)+'!':'Turno del Jugador '+(turn+1)+'.');toast(keep?'¡Embocada! Sigues':'Turno del Jugador '+(turn+1))}hud()}
const SEQ={s:[1,2,3,4,5,6,7,8],p:[9,10,11,12,13,14,15,8]};
const MSG={solo:'Emboca las 15 bolas, la 8 al final.',duo:'Turno del Jugador 1. Abre la partida.',osolo:'Emboca en orden, de la 1 a la 15. Empieza con la 1. Una bola fuera de orden vuelve a la mesa.',oduo:'Mesa abierta: quien emboque primero la 1 (lisas) o la 9 (rayadas) se queda con ese grupo y el rival con el otro. Cada uno en orden y la 8 al final. Una bola fuera de orden vuelve a la mesa.'};
function respot(b){b.alive=true;b.vx=b.vy=0;b.y=200;for(let x=560;x<=W-R;x+=4){b.x=x;if(free(b))return}for(let x=556;x>=R;x-=4){b.x=x;if(free(b))return}}
function resolveOS(){let ok=0,bad=0;for(const b of potted.filter(b=>b.n)){if(b.n===nxt){nxt++;ok++}else{respot(b);bad++}}
if(nxt>15)return finish('¡Las metiste todas en orden en '+shots+' tiros!');
const tail=(bad?' Bola fuera de orden: vuelve a la mesa.':'')+' Siguiente: la '+nxt+'.';
if(scratch){toPlace();say('Blanca embocada. Toca y arrastra para colocarla.'+tail)}
else{say((ok?'¡Bien!':'Sigue tirando.')+tail);if(ok)toast('¡Bien! Ahora la '+nxt);else if(bad)toast('Fuera de orden','bad')}
hud()}
function resolveOD(){const me=turn,ot=1-turn;let ok=0,bad=0;
for(const b of potted.filter(b=>b.n)){
if(b.n===8){if(idx[me]===7)return finish(scratch?'Gana el Jugador '+(ot+1)+' (falta al embocar la 8).':'Gana el Jugador '+(me+1)+'.');return finish('Gana el Jugador '+(ot+1)+' (la 8 se embocó antes de tiempo).')}
if(!groups[me]){if(b.n===1||b.n===9){if(scratch)respot(b);else{groups[me]=b.n===1?'s':'p';groups[ot]=b.n===1?'p':'s';idx[me]=1;ok++}}else{respot(b);bad++}}
else if(b.n===SEQ[groups[me]][idx[me]]){idx[me]++;ok++}else{respot(b);bad++}}
const keep=ok>0&&!scratch;if(!keep)turn=ot;
const tail=(bad?' Bola fuera de orden: vuelve a la mesa.':'')+(groups[turn]?' Le toca la '+SEQ[groups[turn]][idx[turn]]+'.':' Mesa abierta: emboca la 1 (lisas) o la 9 (rayadas).');
if(scratch){toPlace();say('Falta del Jugador '+(me+1)+'. Jugador '+(turn+1)+': coloca la blanca.'+tail)}
else{say((keep?'¡Sigue el Jugador ':'Turno del Jugador ')+(turn+1)+'.'+tail);toast(keep?'¡Bien! Sigues':'Turno del Jugador '+(turn+1))}
hud()}
function shoot(dx,dy,p){const c=balls[0],d=Math.hypot(dx,dy);c.vx=dx/d*p*28;c.vy=dy/d*p*28;snd(240,.1,'triangle',.12+p*.3,80);navigator.vibrate&&navigator.vibrate(10);if(p>.7)shake(p*6);state='roll';potted=[];scratch=false;shots++;hud()}
function step(){const A=balls.filter(b=>b.alive);
for(let k=0;k<4;k++){for(const b of A)if(b.alive){b.x+=b.vx/4;b.y+=b.vy/4}
for(let i=0;i<A.length;i++)for(let j=i+1;j<A.length;j++){const a=A[i],b=A[j];if(!a.alive||!b.alive)continue;const dx=b.x-a.x,dy=b.y-a.y,d=Math.hypot(dx,dy);if(d<2*R&&d>0){const nx=dx/d,ny=dy/d,ov=(2*R-d)/2;a.x-=nx*ov;a.y-=ny*ov;b.x+=nx*ov;b.y+=ny*ov;const rv=(a.vx-b.vx)*nx+(a.vy-b.vy)*ny;if(rv>0){if(rv>1.2){snd(700+Math.random()*500,.06,'sine',Math.min(.3,rv/25));if(rv>4)fx.push({t:'ring',x:(a.x+b.x)/2,y:(a.y+b.y)/2,life:1,col:'255,255,255'})}a.vx-=rv*nx;a.vy-=rv*ny;b.vx+=rv*nx;b.vy+=rv*ny}}}
for(const b of A){if(!b.alive)continue;for(const p of POCK)if(Math.hypot(b.x-p[0],b.y-p[1])<p[2]){fx.push({t:'sink',x:b.x,y:b.y,px:p[0],py:p[1],n:b.n,life:1});fx.push({t:'ring',x:p[0],y:p[1],life:1,col:b.n?'255,220,120':'255,90,70'});snd(b.n?320:150,.28,b.n?'sine':'sawtooth',.25,70);navigator.vibrate&&navigator.vibrate(b.n?15:40);b.alive=false;b.vx=b.vy=0;potted.push(b);if(!b.n)scratch=true;break}
if(!b.alive)continue;if(b.x<R){b.x=R;wall(b.vx);b.vx=Math.abs(b.vx)*.9}if(b.x>W-R){b.x=W-R;wall(b.vx);b.vx=-Math.abs(b.vx)*.9}if(b.y<R){b.y=R;wall(b.vy);b.vy=Math.abs(b.vy)*.9}if(b.y>H-R){b.y=H-R;wall(b.vy);b.vy=-Math.abs(b.vy)*.9}}}
let mv=false;for(const b of A){if(!b.alive)continue;b.vx*=.988;b.vy*=.988;if(Math.hypot(b.vx,b.vy)<.05)b.vx=b.vy=0;else mv=true}
if(!mv)resolve()}
function ray(c,dx,dy,mx){let x=c.x,y=c.y;for(let i=0;i<(mx||800);i++){x+=dx*1.5;y+=dy*1.5;if(x<R||x>W-R||y<R||y>H-R)return[x,y,null];for(const b of balls)if(b!==c&&b.n&&b.alive&&Math.hypot(b.x-x,b.y-y)<2*R)return[x,y,b]}return[x,y,null]}
function aimVec(){if(!drag)return null;const L=Math.hypot(drag.cx-drag.sx,drag.cy-drag.sy);if(L<12)return null;const a=inv(drag.sx,drag.sy),b=inv(drag.cx,drag.cy),dx=a[0]-b[0],dy=a[1]-b[1],d=Math.hypot(dx,dy);return{dx:dx/d,dy:dy/d,p:Math.min(L/150,1)}}
function ball(b,sc=1){const col=b.n?COL[b.n<8?b.n-1:b.n===8?7:b.n-9]:'#f6f3ea';ctx.save();ctx.translate(b.x,b.y);ctx.scale(sc,sc);if(portrait)ctx.transform(0,1,1,0,0,0);ctx.fillStyle=b.n>8?'#f6f3ea':col;ctx.beginPath();ctx.arc(0,0,R,0,7);ctx.fill();
if(b.n>8){ctx.save();ctx.clip();ctx.fillStyle=col;ctx.fillRect(-R,-R*.55,2*R,R*1.1);ctx.restore()}
if(b.n){ctx.fillStyle='#fff';ctx.beginPath();ctx.arc(0,0,4.8,0,7);ctx.fill();ctx.fillStyle='#111';ctx.font='700 7px system-ui,sans-serif';ctx.textAlign='center';ctx.textBaseline='middle';ctx.fillText(b.n,0,.6)}
ctx.fillStyle='rgba(255,255,255,.55)';ctx.beginPath();ctx.arc(-3,-3.5,2.2,0,7);ctx.fill();ctx.restore()}
function draw(){const k=dpr*s;ctx.setTransform(1,0,0,1,0,0);ctx.clearRect(0,0,cv.width,cv.height);
if(portrait)ctx.setTransform(0,k,k,0,ox*dpr,oy*dpr);else ctx.setTransform(k,0,0,k,ox*dpr,oy*dpr);
ctx.fillStyle='#4a2f1d';ctx.beginPath();ctx.roundRect(0,0,TW,TH,26);ctx.fill();
ctx.translate(M,M);ctx.fillStyle='#14705a';ctx.fillRect(0,0,W,H);ctx.strokeStyle='#0c4a3b';ctx.lineWidth=6;ctx.strokeRect(-3,-3,W+6,H+6);
ctx.strokeStyle='rgba(255,255,255,.12)';ctx.lineWidth=1.5;ctx.beginPath();ctx.moveTo(200,0);ctx.lineTo(200,H);ctx.stroke();
ctx.fillStyle='#090e0c';for(const p of POCK){ctx.beginPath();ctx.arc(p[0],p[1],p[2]*.85,0,7);ctx.fill()}
const c=balls[0];let pw=0;
if(state==='aim'){const v=aimVec();if(v){pw=v.p;const e=ray(c,v.dx,v.dy);ctx.setLineDash([6,6]);ctx.strokeStyle='rgba(255,255,255,.8)';ctx.lineWidth=2;ctx.beginPath();ctx.moveTo(c.x,c.y);ctx.lineTo(e[0],e[1]);ctx.stroke();ctx.setLineDash([]);ctx.beginPath();ctx.arc(e[0],e[1],R,0,7);ctx.stroke();
const t=e[2];if(t){const tx=t.x-e[0],ty=t.y-e[1],td=Math.hypot(tx,ty)||1,f=ray(t,tx/td,ty/td,Math.round((50+v.p*130)/1.5));ctx.setLineDash([4,5]);ctx.strokeStyle='#ffd34d';ctx.lineWidth=2;ctx.beginPath();ctx.moveTo(t.x,t.y);ctx.lineTo(f[0],f[1]);ctx.stroke();ctx.setLineDash([]);ctx.beginPath();ctx.arc(f[0],f[1],R*.5,0,7);ctx.stroke()}
const o=14+v.p*50;ctx.strokeStyle='#d9b27c';ctx.lineWidth=5;ctx.lineCap='round';ctx.beginPath();ctx.moveTo(c.x-v.dx*o,c.y-v.dy*o);ctx.lineTo(c.x-v.dx*(o+170),c.y-v.dy*(o+170));ctx.stroke()}}
for(const b of balls)if(b.alive)ball(b);
if(state!=='over'){const ws=mode==='osolo'?[nxt]:mode==='oduo'?(groups[turn]?[SEQ[groups[turn]][idx[turn]]]:[1,9]):[];for(const w of ws){const t=balls.find(b=>b.n===w&&b.alive);if(t){ctx.strokeStyle='#ffd34d';ctx.lineWidth=2;ctx.beginPath();ctx.arc(t.x,t.y,R+3.5,0,7);ctx.stroke()}}}
if(state==='place'){ctx.strokeStyle=free(c)?'#fff':'#ff6b5a';ctx.lineWidth=2.5;ctx.beginPath();ctx.arc(c.x,c.y,R+5,0,7);ctx.stroke()}
for(const f of fx){f.life-=f.t==='sink'?.05:.06;const u=Math.max(f.life,0);if(f.t==='sink')ball({n:f.n,x:f.x+(f.px-f.x)*(1-u),y:f.y+(f.py-f.y)*(1-u)},u);else{ctx.strokeStyle='rgba('+f.col+','+u+')';ctx.lineWidth=3;ctx.beginPath();ctx.arc(f.x,f.y,6+(1-u)*30,0,7);ctx.stroke()}}
fx=fx.filter(f=>f.life>0);
$('pwi').style.width=pw*100+'%';$('pwi').style.background='hsl('+(150-pw*150)+',70%,50%)'}
function loop(t){const dt=Math.min(t-last,50);last=t;if(state==='roll'){acc+=dt;while(acc>=16.67&&state==='roll'){step();acc-=16.67}}draw();requestAnimationFrame(loop)}
function pos(e){const r=cv.getBoundingClientRect();return[e.clientX-r.left,e.clientY-r.top]}
function mvPlace(e){const p=inv(...pos(e)),c=balls[0];c.x=Math.max(R,Math.min(W-R,p[0]));c.y=Math.max(R,Math.min(H-R,p[1]))}
cv.addEventListener('pointerdown',e=>{cv.setPointerCapture(e.pointerId);const p=pos(e);if(state==='aim')drag={sx:p[0],sy:p[1],cx:p[0],cy:p[1]};else if(state==='place')mvPlace(e)});
cv.addEventListener('pointermove',e=>{const p=pos(e);if(state==='aim'&&drag){drag.cx=p[0];drag.cy=p[1]}else if(state==='place'&&e.buttons)mvPlace(e)});
cv.addEventListener('pointerup',e=>{if(state==='aim'&&drag){const v=aimVec();drag=null;if(v)shoot(v.dx,v.dy,v.p)}else if(state==='place'){mvPlace(e);if(free(balls[0])){state='aim';say(mode==='solo'?'Sigue tirando.':'Turno del Jugador '+(turn+1)+'.')}}});
cv.addEventListener('pointercancel',()=>{drag=null});
$('b1').onclick=()=>start('solo');$('b2').onclick=()=>start('duo');$('b3').onclick=()=>start('osolo');$('b4').onclick=()=>start('oduo');
$('mn').onclick=()=>{$('mt').textContent='Pool';$('ms').textContent='Elige un modo para empezar una partida nueva.';$('menu').style.display='flex'};
new ResizeObserver(layout).observe(cv);layout();rack();hud();requestAnimationFrame(loop);
</script></body></html>
