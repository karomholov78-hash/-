<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Ocean Power Race</title>
<style>
*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#061b2b;color:#fff;font-family:system-ui,-apple-system,Segoe UI,sans-serif}
canvas{display:block;width:100vw;height:100vh;touch-action:none}
#hud{position:fixed;inset:12px 12px auto;display:flex;justify-content:space-between;gap:8px;pointer-events:none;text-shadow:0 2px 5px #001}
.panel{background:#071d2dcc;border:1px solid #7bc8e455;border-radius:12px;padding:8px 12px;font-size:13px;backdrop-filter:blur(5px)}
#menu{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:linear-gradient(#041827bb,#041827ee);padding:18px}
.card{width:min(560px,100%);background:#0b2940;border:1px solid #65c9e877;border-radius:20px;padding:22px;box-shadow:0 20px 70px #0009}
h1{font-size:clamp(28px,6vw,42px);margin:0 0 6px}p{color:#c5dce9;margin:6px 0 16px}
.boats{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin:14px 0}
.boat{border:1px solid #47748c;background:#123750;border-radius:13px;padding:10px 8px;cursor:pointer;color:white;text-align:left}
.boat.active{border:2px solid #64e0ff;background:#14506a}
.boat b{display:block;font-size:14px}.boat small{display:block;color:#b9d8e6;font-size:11px;margin-top:5px}
button{border:0;border-radius:13px;background:#19bce4;color:#002132;font-weight:800;font-size:16px;padding:13px 18px;width:100%;cursor:pointer}
#touch{position:fixed;bottom:18px;left:18px;right:18px;display:none;justify-content:space-between;pointer-events:none}
.pad{display:flex;gap:10px}.ctrl{pointer-events:auto;width:64px;height:64px;border-radius:50%;background:#092a43bb;border:1px solid #a6eaffaa;color:white;font-size:25px;touch-action:none}
#boost{width:78px;height:78px;background:#d66b19dd;border-color:#ffd29b}
#finish{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:#031827bb;padding:20px}
@media (pointer:coarse){#touch{display:flex}}
</style>
</head>
<body>
<canvas id="game"></canvas>
<div id="hud">
 <div class="panel"><b>OCEAN POWER RACE</b><br><span id="boatname">—</span></div>
 <div class="panel">КРУГ <b id="lap">1/2</b> · <b id="time">00:00.0</b><br>СКОРОСТЬ <b id="speed">0</b> уз.</div>
</div>
<div id="menu"><div class="card">
<h1>🌊 Ocean Power Race</h1>
<p>Гонка на спортивных катерах в открытом океане. Обойди буи, держи курс и используй ускорение!</p>
<b>Выбери катер:</b>
<div class="boats">
<button class="boat active" data-boat="0"><b>Cigarette 515</b><small>Оффшорный powerboat<br>Макс. скорость ★★★★★</small></button>
<button class="boat" data-boat="1"><b>Fountain 38</b><small>Спортивный катер<br>Управление ★★★★☆</small></button>
<button class="boat" data-boat="2"><b>Yamaha 252X</b><small>Спортивный jet boat<br>Манёвренность ★★★★★</small></button>
</div>
<p><b>Управление:</b> ← → или A/D — поворот, ↑ / W — газ, ↓ / S — тормоз, Space — турбо. На телефоне — кнопки снизу.</p>
<button id="start">НАЧАТЬ ГОНКУ</button>
</div></div>
<div id="touch">
 <div class="pad"><button class="ctrl" data-key="left">◀</button><button class="ctrl" data-key="right">▶</button></div>
 <div class="pad"><button class="ctrl" data-key="brake">▼</button><button class="ctrl" data-key="gas">▲</button><button class="ctrl" id="boost" data-key="boost">⚡</button></div>
</div>
<div id="finish"><div class="card"><h1>Финиш! 🏁</h1><p id="result"></p><button id="again">ЕЩЁ ЗАЕЗД</button></div></div>
<script>
const canvas=document.getElementById('game'),ctx=canvas.getContext('2d');
let W,H,dpr,selected=0,running=false,last=0,elapsed=0,lap=1,check=0,boost=100;
let boat={x:0,y:0,a:0,v:0},keys={},track=[],buoys=[],particles=[],ai=[];
const specs=[
 {name:'Cigarette 515',max:8.7,acc:.105,turn:.047,color:'#ff5b42'},
 {name:'Fountain 38',max:8.0,acc:.12,turn:.054,color:'#f2f5f8'},
 {name:'Yamaha 252X',max:7.1,acc:.14,turn:.065,color:'#ffe04b'}
];
function resize(){dpr=Math.min(devicePixelRatio||1,2);W=canvas.width=innerWidth*dpr;H=canvas.height=innerHeight*dpr;ctx.setTransform(dpr,0,0,dpr,0,0);W=innerWidth;H=innerHeight}
addEventListener('resize',resize);resize();
document.querySelectorAll('.boat').forEach(b=>b.onclick=()=>{document.querySelectorAll('.boat').forEach(x=>x.classList.remove('active'));b.classList.add('active');selected=+b.dataset.boat});
function makeTrack(){
 track=[];buoys=[];
 const cx=0,cy=0,rx=Math.min(W,H)*.39,ry=Math.min(W,H)*.31;
 for(let i=0;i<180;i++){let t=i/180*Math.PI*2;let r=1+.13*Math.sin(3*t)+.06*Math.sin(5*t);track.push({x:cx+Math.cos(t)*rx*r,y:cy+Math.sin(t)*ry*r})}
 for(let i=0;i<8;i++){let p=track[Math.floor(i*track.length/8)];buoys.push({...p})}
}
function start(){makeTrack();boat={x:track[0].x,y:track[0].y+22,a:Math.atan2(track[1].y-track[0].y,track[1].x-track[0].x),v:0};elapsed=0;lap=1;check=0;boost=100;ai=[{x:boat.x-25,y:boat.y+32,a:boat.a,v:4.7,c:'#e4f5ff'},{x:boat.x+25,y:boat.y+50,a:boat.a,v:4.5,c:'#ffcf52'}];running=true;last=performance.now();document.getElementById('menu').style.display='none';document.getElementById('finish').style.display='none';document.getElementById('boatname').textContent=specs[selected].name;requestAnimationFrame(loop)}
document.getElementById('start').onclick=start;document.getElementById('again').onclick=start;
addEventListener('keydown',e=>{keys[e.code]=true;if(['ArrowUp','ArrowDown','ArrowLeft','ArrowRight','Space'].includes(e.code))e.preventDefault()});
addEventListener('keyup',e=>keys[e.code]=false);
document.querySelectorAll('[data-key]').forEach(b=>{let k=b.dataset.key;b.addEventListener('pointerdown',e=>{e.preventDefault();keys[k]=true;b.setPointerCapture(e.pointerId)});['pointerup','pointercancel','lostpointercapture'].forEach(ev=>b.addEventListener(ev,()=>keys[k]=false))});
function ocean(){
 ctx.fillStyle='#087a9a';ctx.fillRect(0,0,W,H);
 for(let y=0;y<H;y+=24){for(let x=0;x<W;x+=30){let v=Math.sin(x*.021+y*.034+elapsed*1.8)*.5+.5;ctx.strokeStyle=`rgba(180,239,244,${.05+v*.08})`;ctx.lineWidth=1;ctx.beginPath();ctx.moveTo(x,y);ctx.quadraticCurveTo(x+8,y-4-v*5,x+18,y);ctx.stroke()}}
}
function world(){
 const cx=W/2-boat.x,cy=H/2-boat.y;
 ctx.save();ctx.translate(cx,cy);
 ctx.beginPath();track.forEach((p,i)=>i?ctx.lineTo(p.x,p.y):ctx.moveTo(p.x,p.y));ctx.closePath();ctx.strokeStyle='#c8f5f2';ctx.lineWidth=4;ctx.setLineDash([14,12]);ctx.stroke();ctx.setLineDash([]);
 buoys.forEach((p,i)=>{ctx.fillStyle=i%2?'#ff634e':'#ffe05a';ctx.beginPath();ctx.arc(p.x,p.y,8,0,Math.PI*2);ctx.fill();ctx.strokeStyle='#fff';ctx.lineWidth=2;ctx.stroke()});
 ai.forEach(a=>drawBoat(a.x,a.y,a.a,a.c,.9));
 drawBoat(boat.x,boat.y,boat.a,specs[selected].color,1.08);
 ctx.restore();
}
function drawBoat(x,y,a,color,s=1){
 ctx.save();ctx.translate(x,y);ctx.rotate(a);ctx.scale(s,s);
 ctx.fillStyle='#001d2b88';ctx.beginPath();ctx.ellipse(-2,8,18,8,0,0,Math.PI*2);ctx.fill();
 ctx.fillStyle=color;ctx.beginPath();ctx.moveTo(23,0);ctx.lineTo(8,-8);ctx.lineTo(-16,-7);ctx.lineTo(-22,0);ctx.lineTo(-16,7);ctx.lineTo(8,8);ctx.closePath();ctx.fill();
 ctx.strokeStyle='#fff';ctx.lineWidth=1.5;ctx.stroke();
 ctx.fillStyle='#173b50';ctx.fillRect(-7,-5,12,10);ctx.fillStyle='#b9f4ff';ctx.fillRect(-4,-4,7,8);
 ctx.fillStyle='#fff';ctx.fillRect(14,-2,5,4);ctx.restore();
}
function loop(now){if(!running)return;let dt=Math.min((now-last)/16.67,2);last=now;elapsed+=dt/60;
 const s=specs[selected],left=keys.ArrowLeft||keys.KeyA||keys.left,right=keys.ArrowRight||keys.KeyD||keys.right,gas=keys.ArrowUp||keys.KeyW||keys.gas,brake=keys.ArrowDown||keys.KeyS||keys.brake,turbo=keys.Space||keys.boost;
 if(left)boat.a-=s.turn*(.4+boat.v/s.max)*dt;if(right)boat.a+=s.turn*(.4+boat.v/s.max)*dt;
 if(gas)boat.v+=s.acc*dt;else boat.v-=.018*dt;
 if(brake)boat.v-=.12*dt;
 if(turbo&&boost>0&&gas){boat.v+=.10*dt;boost=Math.max(0,boost-.7*dt)}else boost=Math.min(100,boost+.15*dt);
 boat.v=Math.max(0,Math.min(s.max+(turbo?1.8:0),boat.v));
 boat.x+=Math.cos(boat.a)*boat.v*dt;boat.y+=Math.sin(boat.a)*boat.v*dt;
 ai.forEach((a,i)=>{let target=track[(Math.floor(elapsed*18)+i*4)%track.length];let ang=Math.atan2(target.y-a.y,target.x-a.x);let diff=Math.atan2(Math.sin(ang-a.a),Math.cos(ang-a.a));a.a+=Math.max(-.035,Math.min(.035,diff));a.x+=Math.cos(a.a)*a.v*dt;a.y+=Math.sin(a.a)*a.v*dt});
 let target=track[(check+1)%track.length],dist=Math.hypot(boat.x-target.x,boat.y-target.y);if(dist<42){check++;if(check>=track.length){check=0;lap++;if(lap>2){finish();return}}}
 ocean();world();
 document.getElementById('lap').textContent=Math.min(lap,2)+'/2';document.getElementById('time').textContent=new Date(elapsed*1000).toISOString().slice(14,19)+'.'+Math.floor(elapsed*10%10);document.getElementById('speed').textContent=Math.round(boat.v*12);
 requestAnimationFrame(loop)}
function finish(){running=false;document.getElementById('result').textContent='Твоё время: '+elapsed.toFixed(1)+' сек. Турбо осталось: '+Math.round(boost)+'%. Попробуй улучшить результат!';document.getElementById('finish').style.display='flex'}
ocean();
</script>
</body></html>
