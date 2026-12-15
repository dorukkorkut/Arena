<!DOCTYPE html>
<html lang="tr"><head><meta charset="utf-8"><title>Blok Arena FPS</title>
<meta name="claude:search" content="Krunker tarzı, tarayıcıda oynanan blok grafikli birinci şahıs nişancı oyunu. Büyük harita, radar, dört silah: tüfek, pompalı, keskin nişancı, tabanca. Botlara karşı arena atıcısı.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
html,body{margin:0;height:100%;overflow:hidden;background:#111;font-family:system-ui,sans-serif;color:#fff}
canvas{display:block}
#ov{position:fixed;inset:0;background:rgba(10,15,25,.85);display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;cursor:pointer;z-index:5}
#ov h1{font-size:44px;margin:0 0 10px;letter-spacing:2px}#ov p{margin:4px;opacity:.85}
#cross{position:fixed;left:50%;top:50%;width:18px;height:18px;margin:-9px;pointer-events:none}
#cross:before,#cross:after{content:"";position:absolute;background:#fff;box-shadow:0 0 2px #000}
#cross:before{left:8px;top:0;width:2px;height:18px}#cross:after{top:8px;left:0;height:2px;width:18px}
#cross.hit:before,#cross.hit:after{background:#f33}
.hud{position:fixed;font-weight:700;text-shadow:0 0 4px #000;pointer-events:none}
#hp{left:20px;bottom:20px;font-size:28px}#am{right:20px;bottom:20px;font-size:28px}#sc{right:20px;top:20px;font-size:20px}
#wb{position:fixed;left:50%;bottom:16px;transform:translateX(-50%);display:flex;gap:6px;pointer-events:none}
#wb div{padding:6px 12px;border-radius:8px;background:rgba(0,0,0,.45);border:2px solid transparent;font-size:14px;font-weight:600}
#wb div.on{border-color:#ffd24a;background:rgba(255,210,74,.25)}
#mm{position:fixed;left:14px;top:14px;width:150px;height:150px;border:2px solid #fff;border-radius:8px;opacity:.9;pointer-events:none}
#dm{position:fixed;inset:0;box-shadow:inset 0 0 120px 40px rgba(255,0,0,.7);opacity:0;pointer-events:none;transition:opacity .3s}
#scope{position:fixed;inset:0;background:radial-gradient(circle at center,transparent 24%,#000 25%);display:none;pointer-events:none}
</style></head><body>
<div id="ov"><h1>BLOK ARENA</h1><p>Başlamak için tıkla</p>
<p>WASD: Hareket &nbsp;|&nbsp; Boşluk: Zıpla &nbsp;|&nbsp; Shift: Koş &nbsp;|&nbsp; Sol tık: Ateş &nbsp;|&nbsp; R: Şarjör</p>
<p>1-4 ya da fare tekerleği: Silah değiştir &nbsp;|&nbsp; Sağ tık: Dürbün (keskin nişancı)</p>
<p id="msg" style="font-size:20px;color:#ffd24a"></p></div>
<div id="scope"></div><div id="cross"></div><div id="dm"></div><canvas id="mm" width="150" height="150"></canvas>
<div class="hud" id="hp"></div><div class="hud" id="am"></div><div class="hud" id="sc"></div><div id="wb"></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=id=>document.getElementById(id);
const R=new THREE.WebGLRenderer({antialias:true});R.setSize(innerWidth,innerHeight);R.setPixelRatio(Math.min(devicePixelRatio,2));document.body.appendChild(R.domElement);
const S=new THREE.Scene();S.background=new THREE.Color(0x87ceeb);S.fog=new THREE.Fog(0x87ceeb,40,120);
const C=new THREE.PerspectiveCamera(75,innerWidth/innerHeight,.1,250);C.rotation.order='YXZ';S.add(C);
S.add(new THREE.HemisphereLight(0xffffff,0x667788,.9));
const sun=new THREE.DirectionalLight(0xffffff,.6);sun.position.set(20,40,10);S.add(sun);
const fl=new THREE.Mesh(new THREE.PlaneGeometry(260,260),new THREE.MeshLambertMaterial({color:0x6a8f5a}));fl.rotation.x=-Math.PI/2;S.add(fl);
const solids=[],meshes=[];
function box(x,y,z,w,h,d,col){const m=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),new THREE.MeshLambertMaterial({color:col}));m.position.set(x,y+h/2,z);S.add(m);meshes.push(m);solids.push({a:x-w/2,b:x+w/2,c:y,d:y+h,e:z-d/2,f:z+d/2,col});}
// BÜYÜK HARİTA (104x104)
const SP={x:-42,z:42},cols=[0xc0504d,0x4f81bd,0xf2b134,0x8064a2,0x9bbb59,0xaaaaaa];
box(0,0,-51,104,10,2,0x556677);box(0,0,51,104,10,2,0x556677);box(-51,0,0,2,10,100,0x556677);box(51,0,0,2,10,100,0x556677);
box(0,0,0,12,1.4,12,0xdddddd);box(0,1.4,0,7,1.4,7,0xffffff);box(0,2.8,0,3.5,1.4,3.5,0xffd24a);
for(const sx of[-1,1])for(const sz of[-1,1]){box(sx*32,0,sz*32,11,1.4,11,0xb8a07a);box(sx*32,1.4,sz*32,3,1.4,3,0x7a5c3a);box(sx*32,0,sz*18,10,3,1.5,0x8a8f99);box(sx*18,0,sz*32,1.5,3,10,0x8a8f99)}
let sd=11;const rnd=()=>{sd=(sd*16807)%2147483647;return sd/2147483647};
for(let i=0;i<38;i++){const w=2+rnd()*4,d=2+rnd()*4,h=1+rnd()*4,x=(rnd()-.5)*92,z=(rnd()-.5)*92;
if(Math.hypot(x-SP.x,z-SP.z)<9||Math.hypot(x,z)<10)continue;box(x,0,z,w,h,d,cols[i%6]);}
function hit(x,y,z,r){for(const s of solids)if(x+r>s.a&&x-r<s.b&&z+r>s.e&&z-r<s.f&&y+1.8>s.c&&y<s.d)return s;return null}
// SİLAHLAR
const W=[
{n:'1 Tüfek',mag:30,rate:.1,dmg:28,head:80,pel:1,spr:.006,rl:1.5,auto:1,sz:[.12,.14,.6],col:0x333333},
{n:'2 Pompalı',mag:6,rate:.85,dmg:16,head:30,pel:8,spr:.07,rl:2,auto:0,range:30,sz:[.16,.16,.5],col:0x6b3f1d},
{n:'3 Keskin',mag:5,rate:1.1,dmg:100,head:200,pel:1,spr:0,rl:2.2,auto:0,zoom:1,sz:[.08,.1,.95],col:0x1f3d2b},
{n:'4 Tabanca',mag:12,rate:.22,dmg:36,head:100,pel:1,spr:.004,rl:1.1,auto:0,sz:[.1,.12,.35],col:0x555555}];
const ammo=W.map(w=>w.mag);let cur=0,zoom=false,want=false;
const gun=new THREE.Mesh(new THREE.BoxGeometry(1,1,1),new THREE.MeshLambertMaterial({color:0x333333}));C.add(gun);
const wb=$('wb');W.forEach(w=>{const d=document.createElement('div');d.textContent=w.n;wb.appendChild(d)});
function sw(i){cur=i;P.rl=0;P.cd=.3;zoom=false;const w=W[i];gun.scale.set(...w.sz);gun.material.color.setHex(w.col);gun.position.set(.3,-.25,-.6);[...wb.children].forEach((d,j)=>d.classList.toggle('on',j==i))}
// OYUNCU
const P={x:SP.x,y:0,z:SP.z,vy:0,g:true,hp:100,rl:0,cd:0,kills:0,dead:false};let yaw=-Math.PI/4,pit=0;
// BOTLAR
const bots=[];const bm=new THREE.MeshLambertMaterial({color:0xd9433b}),hm=new THREE.MeshLambertMaterial({color:0xffd9a0});
function spawn(){let x,z,t=0;do{x=(rnd()-.5)*92;z=(rnd()-.5)*92;t++}while((hit(x,0,z,.7)||Math.hypot(x-P.x,z-P.z)<22)&&t<60);
const g=new THREE.Group();const b=new THREE.Mesh(new THREE.BoxGeometry(.8,1.3,.5),bm);b.position.y=.65;const h=new THREE.Mesh(new THREE.BoxGeometry(.45,.45,.45),hm);h.position.y=1.55;
b.userData={bot:g};h.userData={bot:g,head:true};g.add(b,h);g.position.set(x,0,z);g.hp=100;g.cd=1+rnd()*2;g.st=rnd()<.5?1:-1;g.parts=[b,h];S.add(g);bots.push(g)}
function reset(){P.x=SP.x;P.z=SP.z;P.y=0;P.vy=0;P.hp=100;P.rl=0;P.kills=0;P.dead=false;ammo.forEach((_,i)=>ammo[i]=W[i].mag);bots.forEach(b=>S.remove(b));bots.length=0;for(let i=0;i<9;i++)spawn();sw(0)}
reset();
// RADAR
const mc=$('mm').getContext('2d'),st=document.createElement('canvas');st.width=st.height=150;const sc=150/104,sx=st.getContext('2d');
const mX=x=>(x+52)*sc;sx.fillStyle='#3d5a35';sx.fillRect(0,0,150,150);
solids.forEach(s=>{sx.fillStyle='#'+s.col.toString(16).padStart(6,'0');sx.fillRect(mX(s.a),mX(s.e),(s.b-s.a)*sc,(s.f-s.e)*sc)});
function radar(){mc.drawImage(st,0,0);mc.fillStyle='#f33';for(const b of bots){mc.beginPath();mc.arc(mX(b.position.x),mX(b.position.z),3,0,7);mc.fill()}
const px=mX(P.x),pz=mX(P.z),dx=-Math.sin(yaw),dz=-Math.cos(yaw);mc.fillStyle='#fff';mc.beginPath();mc.moveTo(px+dx*8,pz+dz*8);mc.lineTo(px-dz*4-dx*4,pz+dx*4-dz*4);mc.lineTo(px+dz*4-dx*4,pz-dx*4-dz*4);mc.fill()}
// GİRDİ
const K={};let down=false;const ov=$('ov'),msg=$('msg'),cr=$('cross'),dm=$('dm'),scp=$('scope');
addEventListener('keydown',e=>{K[e.code]=true;if(e.code==='KeyR'&&P.rl<=0&&ammo[cur]<W[cur].mag)P.rl=W[cur].rl;const n=+e.key;if(n>=1&&n<=4)sw(n-1)});addEventListener('keyup',e=>K[e.code]=false);
addEventListener('mousedown',e=>{if(e.button===0){down=true;want=true}if(e.button===2&&W[cur].zoom)zoom=true});
addEventListener('mouseup',e=>{if(e.button===0)down=false;if(e.button===2)zoom=false});
addEventListener('contextmenu',e=>e.preventDefault());
addEventListener('wheel',e=>{if(document.pointerLockElement===R.domElement)sw((cur+(e.deltaY>0?1:3))%4)});
ov.addEventListener('click',()=>{if(P.dead)reset();R.domElement.requestPointerLock()});
document.addEventListener('pointerlockchange',()=>{const l=document.pointerLockElement===R.domElement;ov.style.display=l?'none':'flex';if(!l){down=false;zoom=false}});
addEventListener('mousemove',e=>{if(document.pointerLockElement!==R.domElement)return;const k=.0022*(C.fov/75);yaw-=e.movementX*k;pit=Math.max(-1.5,Math.min(1.5,pit-e.movementY*k))});
addEventListener('resize',()=>{R.setSize(innerWidth,innerHeight);C.aspect=innerWidth/innerHeight;C.updateProjectionMatrix()});
// ATEŞ
const RC=new THREE.Raycaster();
function spark(p){const m=new THREE.Mesh(new THREE.SphereGeometry(.12),new THREE.MeshBasicMaterial({color:0xffee66}));m.position.copy(p);S.add(m);setTimeout(()=>S.remove(m),90)}
function dmgBot(bg,a){if(!bots.includes(bg))return;bg.hp-=a;cr.classList.add('hit');setTimeout(()=>cr.classList.remove('hit'),120);
if(bg.hp<=0){S.remove(bg);bots.splice(bots.indexOf(bg),1);P.kills++;P.hp=Math.min(100,P.hp+10);setTimeout(spawn,2000)}}
function shoot(){const w=W[cur];P.cd=w.rate;ammo[cur]--;gun.position.z=-.6+(w.pel>1?.2:.12);
const sp=zoom?w.spr*.2:w.spr,tg=meshes.concat(...bots.map(b=>b.parts));
for(let i=0;i<w.pel;i++){RC.setFromCamera({x:(Math.random()-.5)*2*sp,y:(Math.random()-.5)*2*sp},C);const h=RC.intersectObjects(tg)[0];if(!h)continue;if(w.range&&h.distance>w.range)continue;spark(h.point);
const bg=h.object.userData.bot;if(bg)dmgBot(bg,h.object.userData.head?w.head:w.dmg)}}
function hurt(n){P.hp-=n;dm.style.opacity=1;setTimeout(()=>dm.style.opacity=0,150);if(P.hp<=0){P.dead=true;document.exitPointerLock();msg.textContent='Öldün! Skor: '+P.kills+' – tekrar başlamak için tıkla'}}
// DÖNGÜ
const clk=new THREE.Clock(),ray2=new THREE.Raycaster();
function loop(){requestAnimationFrame(loop);const dt=Math.min(clk.getDelta(),.05);
if(document.pointerLockElement===R.domElement&&!P.dead){
const w=W[cur];
let fx=(K.KeyW?1:0)-(K.KeyS?1:0),sx2=(K.KeyD?1:0)-(K.KeyA?1:0);const l=Math.hypot(fx,sx2)||1;const sp=(zoom?3:K.ShiftLeft?10:7)/l;
const vx=(-Math.sin(yaw)*fx+Math.cos(yaw)*sx2)*sp,vz=(-Math.cos(yaw)*fx-Math.sin(yaw)*sx2)*sp;
P.x+=vx*dt;if(hit(P.x,P.y,P.z,.4))P.x-=vx*dt;P.z+=vz*dt;if(hit(P.x,P.y,P.z,.4))P.z-=vz*dt;
if(K.Space&&P.g){P.vy=9;P.g=false}
P.vy-=25*dt;P.y+=P.vy*dt;P.g=false;const s=hit(P.x,P.y,P.z,.4);
if(s){if(P.vy<0){P.y=s.d;P.g=true}else P.y-=P.vy*dt;P.vy=0}
if(P.y<=0){P.y=0;P.vy=0;P.g=true}
P.cd-=dt;if(P.rl>0){P.rl-=dt;if(P.rl<=0)ammo[cur]=w.mag}
if(((w.auto&&down)||want)&&P.cd<=0&&P.rl<=0){if(ammo[cur]>0)shoot();else P.rl=w.rl}want=false;
gun.position.z+=(-.6-gun.position.z)*10*dt;
const tf=zoom?18:75;if(Math.abs(C.fov-tf)>.2){C.fov+=(tf-C.fov)*Math.min(1,14*dt);C.updateProjectionMatrix()}
for(const b of bots){const dx=P.x-b.position.x,dz=P.z-b.position.z,d=Math.hypot(dx,dz);b.rotation.y=Math.atan2(dx,dz);
let mx,mz;if(d>14){mx=dx/d*3;mz=dz/d*3}else{mx=dz/d*2*b.st;mz=-dx/d*2*b.st}
const ox=b.position.x,oz=b.position.z;b.position.x+=mx*dt;if(hit(b.position.x,0,oz,.5)){b.position.x=ox;b.st*=-1}b.position.z+=mz*dt;if(hit(b.position.x,0,b.position.z,.5)){b.position.z=oz;b.st*=-1}
b.cd-=dt;if(b.cd<=0&&d<45){b.cd=1+rnd()*.9;const o=new THREE.Vector3(b.position.x,1.5,b.position.z),t=new THREE.Vector3(P.x,P.y+1.2,P.z),dir=t.clone().sub(o),dist=dir.length();ray2.set(o,dir.normalize());
const q=ray2.intersectObjects(meshes)[0];if((!q||q.distance>dist)&&rnd()<.4)hurt(8)}}
}
const w=W[cur],zs=zoom&&w.zoom&&C.fov<40;scp.style.display=zs?'block':'none';gun.visible=!zs;cr.style.display=zs?'none':'block';
C.position.set(P.x,P.y+1.7,P.z);C.rotation.set(pit,yaw,0);
$('hp').textContent='❤ '+Math.max(0,Math.ceil(P.hp));
$('am').textContent=P.rl>0?'Şarjör...':ammo[cur]+' / '+w.mag;
$('sc').textContent='Öldürme: '+P.kills;
radar();R.render(S,C)}
loop();
</script></body></html>
