
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>MOSQUITO VEGAS 3D</title>
<style>
*{box-sizing:border-box}
body{margin:0;overflow:hidden;background:#050510;color:white;font-family:Arial;touch-action:none}
canvas{display:block}
#hud{position:absolute;top:12px;left:12px;right:12px;pointer-events:none;text-shadow:0 2px 5px #000}
#title{font-size:18px;font-weight:bold;color:#ff4bd8}
#stats{margin-top:8px;font-size:13px;line-height:1.7}
#joy{position:absolute;bottom:35px;left:25px;width:120px;height:120px;border-radius:50%;background:#ffffff22;border:2px solid #ffffff88;touch-action:none}
#knob{position:absolute;width:48px;height:48px;border-radius:50%;background:#ffffffaa;left:34px;top:34px}
#dash{position:absolute;right:25px;bottom:42px;width:85px;height:85px;border-radius:50%;background:#ff3b8d99;border:2px solid white;color:white;font-weight:bold;font-size:16px}
#hint{position:absolute;bottom:12px;left:0;right:0;text-align:center;font-size:11px;color:#ddd;pointer-events:none}
</style>
</head>
<body>
<div id="hud">
<div id="title">MOSQUITO : VEGAS SURVIVAL</div>
<div id="stats">LEVEL 1　 BLOOD 0　 STAMINA 100</div>
</div>
<div id="joy"><div id="knob"></div></div>
<button id="dash">DASH</button>
<div id="hint">左スティック：移動　右側スワイプ：視点変更</div>
<script type="module">
import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js';

const scene=new THREE.Scene();
scene.background=new THREE.Color(0x08051b);
scene.fog=new THREE.Fog(0x08051b,25,100);
const camera=new THREE.PerspectiveCamera(75,innerWidth/innerHeight,.1,150);
const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,1.7));
renderer.shadowMap.enabled=true;
document.body.appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xaaaaff,0x221122,2));
const light=new THREE.DirectionalLight(0xffffff,2);
light.position.set(5,15,5);scene.add(light);

const floor=new THREE.Mesh(new THREE.PlaneGeometry(160,160),new THREE.MeshStandardMaterial({color:0x242033,roughness:.9}));
floor.rotation.x=-Math.PI/2;scene.add(floor);
const grid=new THREE.GridHelper(160,80,0x554477,0x332244);grid.position.y=.02;scene.add(grid);

function box(w,h,d,x,y,z,color,emissive=0){
 const m=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),new THREE.MeshStandardMaterial({color,emissive,emissiveIntensity:1}));
 m.position.set(x,y,z);scene.add(m);return m;
}
for(let i=0;i<18;i++){
 for(const side of [-1,1]){
  let x=side*(12+Math.random()*12),z=-i*8-10;
  let h=12+Math.random()*28,w=5+Math.random()*5;
  box(w,h,7,x,h/2,z,0x171c3b);
  for(let y=3;y<h-2;y+=3)for(let a=-1.5;a<2;a+=1.5){
   box(.45,.7,.08,x+a,y,z+3.55,Math.random()>.5?0xff36c9:0x22ddff,0.9);
  }
 }
}
for(let i=0;i<8;i++){
 let z=-12-i*17;
 box(12,18,5,0,9,z,0x28134a);
 box(10,1,5,0,18,z,0xff168d,1.5);
}
const sign=box(0.2,5,.2,0,22,-24,0xff00cc,2);
const stars=new THREE.Points(new THREE.BufferGeometry(),new THREE.PointsMaterial({color:0xffffff,size:.15}));
let positions=[];for(let i=0;i<500;i++)positions.push((Math.random()-.5)*150,Math.random()*45+10,-Math.random()*150);
stars.geometry.setAttribute('position',new THREE.Float32BufferAttribute(positions,3));scene.add(stars);

const people=[];
for(let i=0;i<35;i++){
 let x=(Math.random()-.5)*17,z=-8-Math.random()*100;
 let group=new THREE.Group();
 let body=new THREE.Mesh(new THREE.CapsuleGeometry(.42,1.1,4,8),new THREE.MeshStandardMaterial({color:[0x334477,0x774455,0x555555,0x226655][i%4]}));
 body.position.y=1.2;group.add(body);
 let head=new THREE.Mesh(new THREE.SphereGeometry(.35,12,12),new THREE.MeshStandardMaterial({color:0xd9a27c}));
 head.position.y=2.15;group.add(head);
 group.position.set(x,0,z);scene.add(group);
 people.push({group,hp:100,alive:true});
}

const mosquito=new THREE.Group();scene.add(mosquito);
const black=new THREE.MeshStandardMaterial({color:0x17121a});
const red=new THREE.MeshStandardMaterial({color:0x991c35});
function sphere(r,x,y,z,mat){let m=new THREE.Mesh(new THREE.SphereGeometry(r,12,10),mat);m.position.set(x,y,z);mosquito.add(m);return m}
sphere(.16,0,0,0,black);sphere(.1,0,.02,-.23,red);
for(let s of [-1,1]){
 let wing=new THREE.Mesh(new THREE.SphereGeometry(.08,8,8),new THREE.MeshStandardMaterial({color:0x99ddff,transparent:true,opacity:.65}));
 wing.scale.set(2,.12,.6);wing.position.set(s*.23,.18,.05);mosquito.add(wing);
 let leg=new THREE.Mesh(new THREE.CylinderGeometry(.012,.012,.55),black);
 leg.position.set(s*.16,-.22,.1);leg.rotation.z=s*.7;mosquito.add(leg);
}
let needle=new THREE.Mesh(new THREE.CylinderGeometry(.012,.002,.65),red);
needle.rotation.x=Math.PI/2;needle.position.z=-.48;mosquito.add(needle);

let yaw=0,pitch=0,stamina=100,blood=0,level=1;
let joy={x:0,y:0,active:false};
let dash=false, sucking=null;
const joyEl=document.getElementById('joy'),knob=document.getElementById('knob');
function joyMove(e){
 const r=joyEl.getBoundingClientRect(),x=e.clientX-r.left-r.width/2,y=e.clientY-r.top-r.height/2;
 const len=Math.hypot(x,y),max=38,k=Math.min(1,max/Math.max(1,len));
 joy.x=x*k/max;joy.y=y*k/max;
 knob.style.transform=`translate(${joy.x*38}px,${joy.y*38}px)`;
}
joyEl.addEventListener('pointerdown',e=>{joy.active=true;joyEl.setPointerCapture(e.pointerId);joyMove(e)});
joyEl.addEventListener('pointermove',e=>{if(joy.active)joyMove(e)});
function joyEnd(){joy.active=false;joy.x=joy.y=0;knob.style.transform=''}
joyEl.addEventListener('pointerup',joyEnd);joyEl.addEventListener('pointercancel',joyEnd);
const dashBtn=document.getElementById('dash');
dashBtn.addEventListener('pointerdown',e=>{e.preventDefault();dash=true});
dashBtn.addEventListener('pointerup',()=>dash=false);
dashBtn.addEventListener('pointercancel',()=>dash=false);

let look=null;
renderer.domElement.addEventListener('pointerdown',e=>{if(e.clientX>innerWidth*.42)look={x:e.clientX,y:e.clientY}});
renderer.domElement.addEventListener('pointermove',e=>{
 if(look){yaw-=(e.clientX-look.x)*.006;pitch=Math.max(-.65,Math.min(.65,pitch+(e.clientY-look.y)*.004));look={x:e.clientX,y:e.clientY}}
});
renderer.domElement.addEventListener('pointerup',()=>look=null);
renderer.domElement.addEventListener('pointercancel',()=>look=null);

const clock=new THREE.Clock();
function animate(){
 requestAnimationFrame(animate);
 let dt=Math.min(clock.getDelta(),.04);
 let speed=dash&&stamina>0?13:6;
 if(dash&&stamina>0&&joy.active)stamina=Math.max(0,stamina-35*dt);
 else stamina=Math.min(100,stamina+20*dt);
 const forward=new THREE.Vector3(-Math.sin(yaw),0,-Math.cos(yaw));
 const right=new THREE.Vector3(Math.cos(yaw),0,-Math.sin(yaw));
 if(joy.active){
  mosquito.position.addScaledVector(forward,-joy.y*speed*dt);
  mosquito.position.addScaledVector(right,joy.x*speed*dt);
 }
 mosquito.position.y=1.1+Math.sin(performance.now()*.008)*.08;
 mosquito.rotation.y=yaw;
 camera.position.copy(mosquito.position).add(new THREE.Vector3(0,.45,0));
 camera.rotation.order='YXZ';camera.rotation.y=yaw;camera.rotation.x=pitch;
 let nearest=null,dist=4;
 for(const p of people){
  if(!p.alive)continue;
  let d=p.group.position.distanceTo(mosquito.position);
  if(d<dist){dist=d;nearest=p}
 }
 if(nearest&&dist<2.5){
  nearest.hp-=18*dt;
  if(nearest.hp<=0){nearest.alive=false;nearest.group.visible=false;blood+=1;level=1+Math.floor(blood/3)}
 }
 document.getElementById('stats').textContent=`LEVEL ${level}　 BLOOD ${blood}　 STAMINA ${Math.floor(stamina)}`;
 renderer.render(scene,camera);
}
animate();
addEventListener('resize',()=>{camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight)});
</script>
</body>
</html>
