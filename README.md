# grand-theft-siti-Moscow-City
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>GRAND THEFT SITI: THE MOSCVA SITI</title>
<style>
:root{--lime:#d7ff45;--ink:#11151a;--panel:#202832;--cream:#f1e8c9}
*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#10151a;color:var(--cream);font-family:Arial,Helvetica,sans-serif;touch-action:none}
#game{display:block;width:100vw;height:100vh;image-rendering:pixelated;background:#26342e}
#hud{position:fixed;inset:0;pointer-events:none}
.panel{background:rgba(12,16,19,.88);border:2px solid #7b825e;box-shadow:4px 4px 0 #090c0d;padding:8px 10px}
#brand{position:absolute;left:10px;top:10px;max-width:70%;font-weight:900;letter-spacing:1px;font-size:clamp(11px,2.8vw,16px);color:var(--lime);text-shadow:2px 2px #000}
#stats{position:absolute;right:10px;top:10px;text-align:right;font-weight:bold;font-size:12px;line-height:1.5}
#mission{position:absolute;left:10px;top:76px;max-width:min(300px,70vw);font-size:12px;line-height:1.35}
#prompt{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);font-size:13px;text-align:center;display:none;max-width:85vw}
#toast{position:absolute;left:50%;top:16%;transform:translateX(-50%);font-weight:bold;color:var(--lime);text-shadow:2px 2px #000;text-align:center;font-size:14px}
#controls{position:absolute;inset:auto 0 0;height:190px;pointer-events:none}
#stick{position:absolute;left:20px;bottom:20px;width:130px;height:130px;border-radius:50%;background:#101820aa;border:3px solid #c6d18a88;pointer-events:auto;touch-action:none}
#nub{position:absolute;width:48px;height:48px;left:38px;top:38px;border-radius:50%;background:#d7ff45bb;border:2px solid #fff}
.btn{position:absolute;pointer-events:auto;touch-action:none;border:2px solid #d7ff45;background:#172027dd;color:#fff;font-weight:900;border-radius:10px;min-width:64px;min-height:58px;padding:7px;font-size:11px;box-shadow:3px 3px #080b0c}
#action{right:18px;bottom:24px}#run{right:94px;bottom:92px;min-width:58px;min-height:48px}#mapbtn{right:18px;bottom:98px;min-width:64px;min-height:48px}
#help{position:absolute;right:10px;top:76px;font-size:10px;max-width:120px;text-align:right;opacity:.8}
#overlay{position:fixed;inset:0;background:rgba(5,8,10,.94);display:flex;align-items:center;justify-content:center;padding:18px;z-index:5}
#box{width:min(560px,100%);max-height:95vh;overflow:auto;background:#202832;border:3px solid #d7ff45;box-shadow:8px 8px #07090a;padding:18px}
h1{font-size:clamp(25px,7vw,42px);line-height:.95;margin:0 0 8px;color:#d7ff45;text-shadow:3px 3px #000}
h2{margin:8px 0;color:#d7ff45;font-size:17px}
p,li{font-size:13px;line-height:1.45}
.menuBtn{display:block;width:100%;margin:10px 0;padding:13px;background:#d7ff45;color:#10151a;border:0;font-weight:900;font-size:15px}
.small{font-size:10px;color:#c4c9b6}
#missionList{padding-left:18px}
@media(min-width:800px){#stick{width:145px;height:145px}#nub{left:46px;top:46px}#controls{height:200px}}
</style>
</head>
<body>
<canvas id="game"></canvas>
<div id="hud">
 <div id="brand" class="panel">GRAND THEFT SITI<br><span style="color:#f1e8c9">THE MOSCVA SITI</span></div>
 <div id="stats" class="panel"><div>₽ <span id="money">350</span></div><div>РОЗЫСК: <span id="wanted">☆☆☆☆☆</span></div><div id="district">МОСКВА-СИТИ</div></div>
 <div id="mission" class="panel">ЗАДАНИЕ: <b id="missionName">Первый день</b><br><span id="missionDesc">Подойди к жёлтому маркеру.</span></div>
 <div id="help" class="panel">ЛЕВЫЙ СТИК — ДВИЖЕНИЕ<br>ДЕЙСТВИЕ — ВЗАИМОДЕЙСТВИЕ</div>
 <div id="prompt" class="panel"></div><div id="toast"></div>
 <div id="controls"><div id="stick"><div id="nub"></div></div><button id="action" class="btn">ДЕЙСТВИЕ</button><button id="run" class="btn">БЕГ</button><button id="mapbtn" class="btn">КАРТА</button></div>
</div>
<div id="overlay"><div id="box">
<h1>GRAND THEFT SITI</h1><h2>THE MOSCVA SITI</h2>
<p><b>Ретро-криминальная песочница в духе классических игр с видом сверху.</b> Исследуй районы, выполняй задания, зарабатывай деньги и уходи от аркадной полиции.</p>
<p>Мир включает Москва-Сити, центр Москвы, дворы, магазины, заправку и банк. На карте есть сюжетные задания и свободное перемещение.</p>
<button class="menuBtn" id="start">НАЧАТЬ ИГРУ</button>
<h2>Дисклеймер</h2>
<p class="small">Эта игра — вымышленное развлекательное произведение и не принадлежит Rockstar Games. Она не является официальной частью Grand Theft Auto. Все персонажи, места действия и события представлены в художественном игровом контексте. Разработчик осуждает терроризм, экстремизм и реальные преступления. Игра не предназначена для подражания опасным или незаконным действиям.</p>
<p class="small">Управление: левый виртуальный стик — ходьба; «Действие» — начать задание, сесть в машину или выполнить цель; «Бег» — ускорение; «Карта» — обзор районов. На компьютере также работают WASD/стрелки и E.</p>
</div></div>
<script>
(()=>{
const canvas=document.getElementById('game'),ctx=canvas.getContext('2d');
const $=id=>document.getElementById(id);
let W=0,H=0,scale=1,started=false,mapMode=false,last=0,toastTimer=0;
function resize(){W=canvas.width=Math.floor(innerWidth*devicePixelRatio);H=canvas.height=Math.floor(innerHeight*devicePixelRatio);scale=devicePixelRatio;ctx.setTransform(scale,0,0,scale,0,0);W=innerWidth;H=innerHeight}
addEventListener('resize',resize);resize();
const world={w:2200,h:1700};
const roads=[
{x:0,y:430,w:2200,h:150},{x:0,y:1050,w:2200,h:145},{x:510,y:0,w:150,h:1700},{x:1420,y:0,w:150,h:1700},
{x:930,y:0,w:110,h:1700}
];
const buildings=[
{x:90,y:80,w:300,h:260,c:'#6d7475',n:'БИЗНЕС-ЦЕНТР'}, {x:760,y:65,w:400,h:290,c:'#59666d',n:'МОСКВА-СИТИ'},
{x:1700,y:80,w:370,h:270,c:'#77716a',n:'ОФИСЫ'}, {x:80,y:650,w:300,h:290,c:'#8b765f',n:'ЖИЛОЙ ДОМ'},
{x:760,y:650,w:420,h:280,c:'#777b73',n:'ТОРГОВЫЙ ЦЕНТР'}, {x:1690,y:650,w:390,h:280,c:'#8b765f',n:'КВАРТАЛ'},
{x:80,y:1260,w:310,h:300,c:'#6c7474',n:'АВТОСЕРВИС'}, {x:760,y:1260,w:400,h:300,c:'#6e6660',n:'СКЛАД'},
{x:1690,y:1260,w:390,h:300,c:'#6a7770',n:'СТАРЫЙ ЦЕНТР'}
];
const spots=[
{x:840,y:385,name:'БАНК «СТОЛИЧНЫЙ»',type:'bank',color:'#e3d26b'},
{x:1770,y:385,name:'МАГАЗИН 24/7',type:'shop',color:'#e7a85b'},
{x:1180,y:1115,name:'ЗАПРАВКА',type:'fuel',color:'#db765c'},
{x:780,y:1110,name:'АВТОСТАНЦИЯ',type:'garage',color:'#7bc3c8'},
{x:1880,y:1110,name:'МЕТРО',type:'metro',color:'#a68bda'}
];
const missions=[
{title:'Первый день',desc:'Доберись до жёлтого маркера у торгового центра.',x:1280,y:790,reward:100,kind:'go',done:'Ты освоился в городе. +100 ₽'},
{title:'Ночная доставка',desc:'Забери посылку у магазина 24/7 и отвези её к гаражу.',x:1770,y:385,second:{x:780,y:1110},reward:250,kind:'deliver',done:'Доставка выполнена. +250 ₽'},
{title:'Дело в банке',desc:'Доберись до банка и запусти вымышленную сюжетную миссию.',x:840,y:385,reward:400,kind:'bank',done:'Ты завершил миссию банка. +400 ₽'},
{title:'Уличный заезд',desc:'Доберись до старого центра на востоке.',x:1880,y:1420,reward:300,kind:'race',done:'Финиш! +300 ₽'},
{title:'Тревога на заправке',desc:'Найди заправку. Смотри короткую постановочную сцену и покинь район.',x:1180,y:1115,reward:350,kind:'fuel',done:'Сцена завершена. +350 ₽'},
{title:'Запрещённый груз',desc:'Найди подозрительный тайник на складе, осмотри улики и передай информацию детективу.',x:1010,y:1430,second:{x:1880,y:1110},reward:500,kind:'evidence',done:'Улики переданы детективу. +500 ₽'}
];
let player={x:1120,y:820,r:13,speed:145,angle:0,inCar:false};
let cars=[{x:710,y:510,a:0,c:'#bd3935'},{x:1100,y:510,a:0,c:'#d3c6a0'},{x:1640,y:1125,a:Math.PI/2,c:'#4d7b9b'},{x:1310,y:970,a:Math.PI,c:'#b7a24c'}];
let cops=[],money=350,wanted=0,missionIndex=0,stage=0,missionMarker={x:missions[0].x,y:missions[0].y};
let keys={},stick={x:0,y:0},running=false;
function clamp(v,a,b){return Math.max(a,Math.min(b,v))}
function dist(a,b){return Math.hypot(a.x-b.x,a.y-b.y)}
function say(t){$('toast').textContent=t;toastTimer=2.6}
function setMission(){let m=missions[missionIndex%missions.length];stage=0;missionMarker={x:m.x,y:m.y};$('missionName').textContent=m.title;$('missionDesc').textContent=m.desc}
function finishMission(){let m=missions[missionIndex%missions.length];money+=m.reward;$('money').textContent=money;say(m.done);missionIndex++;wanted=Math.max(0,wanted-1);setMission()}
function nearSpot(){return spots.find(s=>Math.hypot(player.x-s.x,player.y-s.y)<75)}
function interact(){
 let m=missions[missionIndex%missions.length];
 if((m.kind==='deliver'||m.kind==='evidence')&&stage===1){if(dist(player,m.second)<75){finishMission();return}}
 if(m.kind==='deliver'&&stage===0&&dist(player,m.x)<75){stage=1;missionMarker=m.second;say('Посылка получена. Теперь к гаражу.');return}
 if(m.kind==='evidence'&&stage===0&&dist(player,m.x)<75){stage=1;missionMarker=m.second;say('Ты отметил место тайника и собрал улики. Отправляйся к детективу.');return}
 if(m.kind!=='deliver'&&dist(player,missionMarker)<85){if(m.kind==='bank'||m.kind==='fuel'){wanted=Math.min(5,wanted+1);$('wanted').textContent='★'.repeat(wanted)+'☆'.repeat(5-wanted);say(m.kind==='bank'?'Сюжетная сцена: тревога! Уходи от полиции.':'Постановочная сцена! Покинь район.');setTimeout(()=>{if(started)finishMission()},1600)}else finishMission();return}
 let c=cars.find(v=>Math.hypot(player.x-v.x,player.y-v.y)<48);
 if(c){player.inCar=!player.inCar;say(player.inCar?'Ты сел в автомобиль.':'Ты вышел из автомобиля.');return}
 let s=nearSpot();if(s)say(s.name+': здесь появится дополнительная активность.');
}
function update(dt){
 if(!started)return;
 let dx=stick.x+(keys.ArrowRight||keys.d?1:0)-(keys.ArrowLeft||keys.a?1:0);
 let dy=stick.y+(keys.ArrowDown||keys.s?1:0)-(keys.ArrowUp||keys.w?1:0);
 let len=Math.hypot(dx,dy);if(len>1){dx/=len;dy/=len}
 let speed=player.speed*(running?1.55:1)*(player.inCar?2.1:1);
 player.x=clamp(player.x+dx*speed*dt,20,world.w-20);player.y=clamp(player.y+dy*speed*dt,20,world.h-20);
 if(len>.1)player.angle=Math.atan2(dy,dx);
 if(player.inCar){let c=cars[0];c.x=player.x;c.y=player.y;c.a=player.angle}
 if(wanted>0){if(Math.random()<dt*.55&&cops.length< wanted+1)cops.push({x:clamp(player.x+(Math.random()-.5)*500,30,world.w-30),y:clamp(player.y+(Math.random()-.5)*500,30,world.h-30)});cops.forEach(c=>{let d=dist(c,player);if(d>1){c.x+=(player.x-c.x)/d*55*dt;c.y+=(player.y-c.y)/d*55*dt}if(d<25){player.x=clamp(player.x-80*dt,20,world.w-20);player.y=clamp(player.y-80*dt,20,world.h-20)}});if(cops.length&&Math.random()<dt*.08){wanted=Math.max(0,wanted-1);$('wanted').textContent='★'.repeat(wanted)+'☆'.repeat(5-wanted);cops.pop()}}
 let m=missions[missionIndex%missions.length];if((m.kind==='deliver'||m.kind==='evidence')&&stage===1)missionMarker=m.second;
 $('district').textContent=player.x>1600?'ВОСТОЧНЫЙ ЦЕНТР':player.y>1000?'ЮЖНЫЙ РАЙОН':'МОСКВА-СИТИ';
 if(toastTimer>0){toastTimer-=dt;if(toastTimer<=0)$('toast').textContent=''}
}
function draw(){
 ctx.clearRect(0,0,W,H);
 let camX=clamp(player.x-W/2,0,world.w-W),camY=clamp(player.y-H/2,0,world.h-H);
 ctx.save();ctx.translate(-camX,-camY);
 ctx.fillStyle='#53634c';ctx.fillRect(0,0,world.w,world.h);
 // blocks and sidewalks
 for(let x=0;x<world.w;x+=90)for(let y=0;y<world.h;y+=90){ctx.fillStyle=((x+y)/90)%2?'#526149':'#59674e';ctx.fillRect(x,y,86,86)}
 roads.forEach(r=>{ctx.fillStyle='#393d40';ctx.fillRect(r.x,r.y,r.w,r.h);ctx.fillStyle='#b3aa87';if(r.w>r.h){for(let x=r.x;x<r.x+r.w;x+=65)ctx.fillRect(x,r.y+r.h/2-2,32,4)}else{for(let y=r.y;y<r.y+r.h;y+=65)ctx.fillRect(r.x+r.w/2-2,y,4,32)}});
 buildings.forEach((b,i)=>{ctx.fillStyle='#292d2e';ctx.fillRect(b.x+9,b.y+10,b.w,b.h);ctx.fillStyle=b.c;ctx.fillRect(b.x,b.y,b.w,b.h);ctx.fillStyle='#a6a18a';ctx.fillRect(b.x+10,b.y+10,b.w-20,8);ctx.fillStyle='#343e43';for(let x=b.x+22;x<b.x+b.w-15;x+=38)for(let y=b.y+32;y<b.y+b.h-15;y+=42)ctx.fillRect(x,y,17,20);ctx.fillStyle='#f3e7c6';ctx.font='bold 13px Arial';ctx.fillText(b.n,b.x+12,b.y+b.h-18)});
 spots.forEach(s=>{ctx.fillStyle=s.color;ctx.fillRect(s.x-34,s.y-22,68,44);ctx.fillStyle='#161a1c';ctx.font='bold 10px Arial';ctx.fillText(s.type.toUpperCase(),s.x-25,s.y+4)});
 // mission marker
 ctx.fillStyle='#eaff39';ctx.beginPath();ctx.arc(missionMarker.x,missionMarker.y,22+Math.sin(performance.now()/170)*4,0,Math.PI*2);ctx.fill();ctx.fillStyle='#171b1c';ctx.beginPath();ctx.arc(missionMarker.x,missionMarker.y,8,0,Math.PI*2);ctx.fill();
 cars.forEach(c=>{ctx.save();ctx.translate(c.x,c.y);ctx.rotate(c.a);ctx.fillStyle='#15191b';ctx.fillRect(-23,-13,48,28);ctx.fillStyle=c.c;ctx.fillRect(-21,-11,42,22);ctx.fillStyle='#b6c8c4';ctx.fillRect(-8,-9,15,18);ctx.fillStyle='#f5e5a8';ctx.fillRect(17,-8,4,5);ctx.fillRect(17,4,4,5);ctx.restore()});
 cops.forEach(c=>{ctx.fillStyle='#4269a2';ctx.fillRect(c.x-10,c.y-12,20,24);ctx.fillStyle='#e6d7b1';ctx.fillRect(c.x-6,c.y-17,12,8)});
 // player
 ctx.save();ctx.translate(player.x,player.y);ctx.rotate(player.angle);ctx.fillStyle='#171a1c';ctx.fillRect(-12,-12,25,25);ctx.fillStyle='#e7c69a';ctx.fillRect(-7,-10,14,20);ctx.fillStyle='#d7ff45';ctx.fillRect(2,-8,10,16);ctx.restore();
 ctx.restore();
 if(mapMode){ctx.fillStyle='#070a0cdd';ctx.fillRect(0,0,W,H);let s=Math.min((W-40)/world.w,(H-100)/world.h);let ox=(W-world.w*s)/2,oy=(H-world.h*s)/2;ctx.fillStyle='#55644d';ctx.fillRect(ox,oy,world.w*s,world.h*s);roads.forEach(r=>{ctx.fillStyle='#353b40';ctx.fillRect(ox+r.x*s,oy+r.y*s,r.w*s,r.h*s)});buildings.forEach(b=>{ctx.fillStyle=b.c;ctx.fillRect(ox+b.x*s,oy+b.y*s,b.w*s,b.h*s)});ctx.fillStyle='#eaff39';ctx.beginPath();ctx.arc(ox+player.x*s,oy+player.y*s,6,0,7);ctx.fill();ctx.fillStyle='white';ctx.font='bold 14px Arial';ctx.fillText('КАРТА ГОРОДА — нажми «КАРТА», чтобы закрыть',15,25)}
}
function loop(t){let dt=Math.min(.04,(t-last)/1000||0);last=t;update(dt);draw();requestAnimationFrame(loop)}requestAnimationFrame(loop);
$('start').onclick=()=>{$('overlay').style.display='none';started=true;say('Добро пожаловать в Москву. Найди жёлтый маркер.')};
$('action').addEventListener('pointerdown',e=>{e.preventDefault();interact()});
$('run').addEventListener('pointerdown',e=>{e.preventDefault();running=true});['pointerup','pointercancel','pointerleave'].forEach(ev=>$('run').addEventListener(ev,()=>running=false));
$('mapbtn').onclick=()=>mapMode=!mapMode;
addEventListener('keydown',e=>{keys[e.key]=true;if(e.key==='e'||e.key==='E')interact();if(e.key==='Shift')running=true;if(e.key==='m'||e.key==='M')mapMode=!mapMode});
addEventListener('keyup',e=>{keys[e.key]=false;if(e.key==='Shift')running=false});
const stickEl=$('stick'),nub=$('nub');let active=false;
function stickMove(e){let r=stickEl.getBoundingClientRect(),cx=r.left+r.width/2,cy=r.top+r.height/2,dx=e.clientX-cx,dy=e.clientY-cy,max=r.width*.34,l=Math.hypot(dx,dy);if(l>max){dx=dx/l*max;dy=dy/l*max}stick.x=dx/max;stick.y=dy/max;nub.style.transform=`translate(${dx}px,${dy}px)`}
stickEl.addEventListener('pointerdown',e=>{active=true;stickEl.setPointerCapture(e.pointerId);stickMove(e)});
stickEl.addEventListener('pointermove',e=>{if(active)stickMove(e)});
['pointerup','pointercancel'].forEach(ev=>stickEl.addEventListener(ev,()=>{active=false;stick.x=stick.y=0;nub.style.transform='translate(0,0)'}));
setMission();
})();
</script>
</body></html>
