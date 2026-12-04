<!DOCTYPE html>
<html><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,user-scalable=no">
<title>Block Hero</title>
<style>
body{margin:0;background:#222;font-family:sans-serif;user-select:none}
canvas{display:block;width:100%;height:auto}
#c,#d{display:flex;gap:2vw;padding:1vw 2vw}
button{flex:1;height:14vh;font-size:22px;font-weight:bold;border:0;border-radius:14px;background:#f90;color:#fff;touch-action:none}
#J{flex:1.5;background:#e22}
#A{background:#a3f;font-size:15px}
#d button{height:9vh;font-size:14px;background:#2a9}
#W{background:#a62}
</style></head><body>
<canvas id="g" width="640" height="360"></canvas>
<div id="c"><button id="L">◀</button><button id="R">▶</button><button id="A">⚔️<br>ATK</button><button id="J">JUMP</button></div>
<div id="d"><button id="B">BUY ❤❤<br>300</button><button id="W">⚔️🗡️🔫<br>5000</button></div>
<script>
const cv=document.getElementById('g'),t=cv.getContext('2d');
const N=50,SKY=['#7ad','#fa7','#8b9','#a8d','#468'];
function rng(a){return()=>{let q=a+=0x6D2B79F5;q=Math.imul(q^q>>>15,q|1);q^=q+Math.imul(q^q>>>7,q|61);return((q^q>>>14)>>>0)/4294967296}}
function gen(i){
 const R=rng(i*7919+13),p=[],e=[],c=[];
 const n=Math.min(8+Math.floor(i*.4),26);
 let x=0,y=320;
 for(let k=0;k<n;k++){
  const a=k==0,z=k==n-1;
  const w=(a||z)?300:130+Math.floor(R()*150);
  let ny=320;
  if(!a){
   const gm=Math.min(60+i*1.2,105),g=Math.floor(50+R()*(gm-35));
   ny=Math.max(260,Math.min(320,y+(R()<.4?(R()<.5?-30:30):0)));
   if(g>85&&R()<.3){const sy=Math.min(y,ny)-60;p.push([x+g/2-35,sy,70,16]);c.push([x+g/2,sy-40])}
   x+=g;
  }
  p.push([x,ny,w,360-ny]);
  c.push([x+w*.3,ny-40],[x+w*.7,ny-40]);
  if(!a&&!z&&w>=150){
   let m=R()<Math.min(.5+i*.008,.9)?1:0;
   if(m&&w>=250&&i>10&&R()<.5)m=2;
   for(let q=0;q<m;q++){const s=w/m;e.push([x+q*s+10,x+(q+1)*s-10,ny-28])}
  }
  x+=w;y=ny;
 }
 return{w:x+60,g:x-60,gy:y,p,e,c};
}
const K={l:0,r:0,a:0,j:0};
for(const [id,k] of [['L','l'],['R','r'],['A','a'],['J','j']]){
 const b=document.getElementById(id);
 b.onpointerdown=e=>{e.preventDefault();K[k]=1};
 b.onpointerup=b.onpointerout=b.onpointercancel=()=>K[k]=0;
}
onkeydown=e=>{if(e.key=='ArrowLeft')K.l=1;if(e.key=='ArrowRight')K.r=1;if(e.key=='x')K.a=1;if(e.key==' '||e.key=='ArrowUp')K.j=1};
onkeyup=e=>{if(e.key=='ArrowLeft')K.l=0;if(e.key=='ArrowRight')K.r=0;if(e.key=='x')K.a=0;if(e.key==' '||e.key=='ArrowUp')K.j=0};
let li=0,P,E,C,L,D=null,FB=[],BL=[],won=0,F=1,f=0,score=0,lives=3,weapon=0,shop=0,cd=0,fl=0,over=0,ot=0,msg='',mt=0,scene=null,st=0,fx=0,fy=0;
const taken=new Set();
try{const s=JSON.parse(localStorage.getItem('bh2'));if(s){li=s.li|0;score=s.score|0;weapon=s.weapon|0;lives=s.lives||3;(s.taken||[]).forEach(k=>taken.add(k))}}catch(e){}
const H=parseInt(location.hash.slice(1));if(H)li=H-1;
li=Math.max(0,Math.min(N-1,li));
function save(){try{localStorage.setItem('bh2',JSON.stringify({li,score,weapon,lives,taken:[...taken]}))}catch(e){}}
function sc(){
 const T={
  9:['LEVEL 10','Tumhari dost ko rakshason ne pakad liya!','Use bachao!'],
  10:['Dost bach gayi! 💖','Ab wo tumhare saath chalegi.'],
  19:['LEVEL 20','Hero apne ghar pahunch gaya.','Dost ko ghar par chhod diya.','Ab akele aage badho!'],
  49:['LEVEL 50','Aakhri ladai: DRAGON! 🐉','Use haraao!']
 };
 scene=T[li]||null;st=0;
}
function buy(){
 if(over||won||shop||scene)return;
 if(score>=300){score-=300;lives+=2;msg='+2 jaan! ❤❤';save()}
 else msg='300 coins chahiye';
 mt=90;
}
document.getElementById('B').onpointerdown=e=>{e.preventDefault();buy()};
document.getElementById('W').onpointerdown=e=>{
 e.preventDefault();
 if(over||won||scene)return;
 if(weapon){msg='Tumhare paas weapon hai';mt=80}
 else if(score>=5000)shop=1;
 else{msg='5000 coins chahiye';mt=90}
};
cv.onpointerdown=e=>{
 if(!shop)return;
 const r=cv.getBoundingClientRect(),x=(e.clientX-r.left)*640/r.width,y=(e.clientY-r.top)*360/r.height;
 for(let i=0;i<3;i++){
  const bx=30+i*200;
  if(x>bx&&x<bx+180&&y>120&&y<260){weapon=i+1;score-=5000;msg='Weapon mil gaya! ATK dabao';mt=120;save();break}
 }
 shop=0;
};
function load(){
 L=gen(li);
 P={x:50,y:200,w:24,h:28,vy:0};
 fx=25;fy=200;FB=[];BL=[];D=null;
 if(li==N-1){L.g=1e9;D={x:L.w-190,y:L.gy-70,hp:20,max:20,t:0}}
 E=L.e.map(([a,b,y])=>({x:a,y,a,b,d:1,alive:1,s:Math.min(1.2+li*.03,2.6)}));
 C=L.c.map(([x,y],i)=>({x,y,i,got:taken.has(li+'_'+i)}));
}
function die(){lives--;if(lives<=0){over=1;ot=0}else load()}
function hitD(n){
 D.hp-=n;
 if(D.hp<=0){
  D=null;FB=[];
  scene=['DRAGON MAR GAYA! 🐉','Hero apne ghar laut aaya, dost ke paas. 💖','THE END'];
  st=0;won=1;
 }
}
function attack(){
 if(weapon==3){cd=14;fl=4;BL.push({x:F>0?P.x+P.w:P.x-6,y:P.y+13,vx:F*9,life:50});return}
 const rg=weapon==1?55:35,dm=weapon==1?3:2;
 cd=weapon==1?25:10;fl=weapon==1?10:6;
 const hx=F>0?P.x+P.w:P.x-rg,hy=P.y-8,hh=P.h+16;
 for(const e of E)if(e.alive&&hx<e.x+28&&hx+rg>e.x&&hy<e.y+28&&hy+hh>e.y)e.alive=0;
 if(D&&hx<D.x+90&&hx+rg>D.x-25&&hy<D.y+70&&hy+hh>D.y+10)hitD(dm);
}
function step(){
 if(over){
  ot++;
  if(K.j&&ot>40){
   li=Math.floor(li/10)*10;score=0;taken.clear();lives=3;over=0;
   save();load();sc();
  }
  return;
 }
 if(shop)return;
 if(scene){st++;if(K.j&&st>40)scene=null;return}
 if(won)return;
 if(K.r)F=1;
 if(K.l)F=-1;
 P.x+=(K.r-K.l)*4;
 if(P.x<0)P.x=0;
 const pb=P.y+P.h;
 P.vy+=0.6;P.y+=P.vy;
 let ground=0;
 for(const [a,b,c] of L.p){
  if(P.vy>=0&&pb<=b+1&&P.y+P.h>=b&&P.x+P.w>a&&P.x<a+c){P.y=b-P.h;P.vy=0;ground=1}
 }
 if(K.j&&ground)P.vy=-12.5;
 if(P.y>420){die();return}
 if(li>=10&&li<19){fx+=(P.x-F*30-fx)*.12;fy+=(P.y-fy)*.25}
 if(cd>0)cd--;
 if(fl>0)fl--;
 if(K.a&&weapon&&cd<=0)attack();
 else if(K.a&&!weapon&&mt<=0){msg='Pehle weapon lo (5000 coins)';mt=70}
 for(let i=BL.length-1;i>=0;i--){
  const b=BL[i];b.x+=b.vx;b.life--;let hit=0;
  for(const e of E)if(e.alive&&b.x>e.x&&b.x<e.x+28&&b.y>e.y&&b.y<e.y+28){e.alive=0;hit=1}
  if(!hit&&D&&b.x>D.x-25&&b.x<D.x+90&&b.y>D.y+10&&b.y<D.y+70){hitD(1);hit=1}
  if(hit||b.life<=0)BL.splice(i,1);
 }
 if(D){
  D.t++;
  if(D.t%90==0)FB.push({x:D.x-25,y:L.gy-18,vx:-4.5});
  const dx=D.x-25,dw=115,dy=D.y+10,dh=60;
  if(P.x<dx+dw&&P.x+P.w>dx&&P.y<dy+dh&&P.y+P.h>dy){
   if(P.vy>0&&pb<=D.y+30){P.vy=-10;hitD(1)}
   else{die();return}
  }
 }
 for(let i=FB.length-1;i>=0;i--){
  const q=FB[i];q.x+=q.vx;
  if(P.x<q.x+9&&P.x+P.w>q.x-9&&P.y<q.y+9&&P.y+P.h>q.y-9){die();return}
  if(q.x<0)FB.splice(i,1);
 }
 for(const c of C){
  if(!c.got&&Math.abs(P.x+12-c.x)<18&&Math.abs(P.y+14-c.y)<22){
   c.got=1;score+=10;taken.add(li+'_'+c.i);
  }
 }
 for(const e of E){
  if(!e.alive)continue;
  e.x+=e.d*e.s;
  if(e.x<e.a||e.x>e.b-28)e.d*=-1;
  if(P.x<e.x+28&&P.x+P.w>e.x&&P.y<e.y+28&&P.y+P.h>e.y){
   if(P.vy>0&&pb<=e.y+10){e.alive=0;P.vy=-8}
   else{die();return}
  }
 }
 if(P.x>L.g&&li<N-1){li++;save();load();sc()}
}
function mon(e){
 const x=e.x,y=e.y,s=Math.floor(f/8)%2;
 t.fillStyle='#a52';t.beginPath();t.arc(x+14,y+14,14,Math.PI,0);t.fill();
 t.fillRect(x+2,y+14,24,8);
 t.fillStyle='#fff';t.fillRect(x+5,y+9,7,7);t.fillRect(x+16,y+9,7,7);
 t.fillStyle='#000';t.fillRect(x+(e.d>0?8:5),y+11,4,5);t.fillRect(x+(e.d>0?19:16),y+11,4,5);
 t.strokeStyle='#000';t.lineWidth=2;t.beginPath();
 t.moveTo(x+4,y+6);t.lineTo(x+12,y+10);t.moveTo(x+24,y+6);t.lineTo(x+16,y+10);t.stroke();
 t.fillStyle='#fdb';t.fillRect(x+9,y+18,10,4);
 t.fillStyle='#432';t.fillRect(x+(s?0:3),y+22,10,6);t.fillRect(x+(s?18:15),y+22,10,6);
}
function hero(){
 const x=P.x,y=P.y;
 t.fillStyle='#38f';t.fillRect(x+2,y+16,20,10);
 t.fillStyle='#fc9';t.fillRect(x+3,y+5,18,12);
 t.fillStyle='#e22';t.fillRect(x+1,y,22,6);t.fillRect(F>0?x+10:x-2,y+3,16,3);
 t.fillStyle='#000';t.fillRect(F>0?x+14:x+7,y+8,3,4);
 t.fillStyle='#543';t.fillRect(x+2,y+25,8,3);t.fillRect(x+14,y+25,8,3);
}
function girl(x,y){
 t.fillStyle='#e6a';t.beginPath();t.moveTo(x+12,y+14);t.lineTo(x+2,y+28);t.lineTo(x+22,y+28);t.fill();
 t.fillStyle='#fc9';t.fillRect(x+4,y+4,16,12);
 t.fillStyle='#531';t.fillRect(x+2,y,20,6);t.fillRect(x+2,y+4,4,12);t.fillRect(x+18,y+4,4,12);
 t.fillStyle='#f35';t.fillRect(x+9,y-3,6,4);
 t.fillStyle='#000';t.fillRect(x+8,y+9,2,3);t.fillRect(x+14,y+9,2,3);
}
function dragon(){
 const x=D.x,y=D.y,s=Math.sin(f/10)*4;
 t.fillStyle='#183';t.beginPath();t.moveTo(x+30,y+20);t.lineTo(x+60,y-25+s);t.lineTo(x+85,y+20);t.fill();
 t.fillStyle='#2a4';t.fillRect(x,y+20,90,50);t.fillRect(x-25,y+10,35,25);
 t.fillRect(x+10,y+60,18,10);t.fillRect(x+60,y+60,18,10);
 t.fillStyle='#f33';t.fillRect(x-18,y+16,7,7);
 t.fillStyle='#fc0';t.fillRect(x-25,y+28,12,5);
 t.fillStyle='#600';t.fillRect(x,y-32,90,8);
 t.fillStyle='#e22';t.fillRect(x,y-32,90*D.hp/D.max,8);
}
function slash(){
 if(fl<=0)return;
 const cx=P.x+12,cy=P.y+14;
 t.strokeStyle='#fff';t.lineWidth=5;t.beginPath();
 if(weapon==1){
  if(F>0)t.arc(cx+14,cy,30,-1.2,1.2);else t.arc(cx-14,cy,30,Math.PI-1.2,Math.PI+1.2);
  t.stroke();
 }else if(weapon==2){
  t.moveTo(cx+F*10,cy);t.lineTo(cx+F*38,cy);t.stroke();
 }else{
  t.fillStyle='#ff6';t.fillRect(cx+F*16-(F<0?8:0),cy-4,8,8);
 }
}
function draw(){
 const c=Math.max(0,Math.min(P.x-200,L.w-640));
 t.fillStyle=SKY[Math.floor(li/10)%5];t.fillRect(0,0,640,360);
 t.save();t.translate(-c,0);
 for(const [a,b,w,h] of L.p){
  t.fillStyle='#963';t.fillRect(a,b,w,h);
  t.fillStyle='#4b3';t.fillRect(a,b,w,8);
 }
 if(li==19){
  t.fillStyle='#c85';t.fillRect(110,250,100,70);
  t.fillStyle='#b33';t.beginPath();t.moveTo(100,250);t.lineTo(160,200);t.lineTo(220,250);t.fill();
  t.fillStyle='#531';t.fillRect(150,280,22,40);
  t.fillStyle='#8cf';t.fillRect(120,265,20,18);t.fillRect(185,265,20,18);
  girl(232,292);
 }
 for(const k of C){
  if(k.got)continue;
  const w=Math.abs(Math.cos(f/12))*9+2;
  t.fillStyle='#fc0';t.beginPath();t.ellipse(k.x,k.y,w,10,0,0,7);t.fill();
  t.strokeStyle='#c90';t.lineWidth=2;t.stroke();
 }
 for(const e of E)if(e.alive)mon(e);
 if(D)dragon();
 if(li==9){
  const gx=L.g,gy=L.gy;
  girl(gx+8,gy-30);
  t.strokeStyle='#ccc';t.lineWidth=3;t.strokeRect(gx,gy-70,40,70);
  for(let q=1;q<4;q++){t.beginPath();t.moveTo(gx+q*10,gy-70);t.lineTo(gx+q*10,gy);t.stroke()}
 }else if(li<N-1){
  t.fillStyle='#fd0';t.fillRect(L.g,L.gy-100,6,100);t.fillRect(L.g+6,L.gy-100,34,22);
 }
 if(li>=10&&li<19)girl(fx,fy);
 for(const q of FB){
  t.fillStyle='#f60';t.beginPath();t.arc(q.x,q.y,9,0,7);t.fill();
  t.fillStyle='#fd0';t.beginPath();t.arc(q.x,q.y,4,0,7);t.fill();
 }
 for(const b of BL){t.fillStyle='#ff6';t.fillRect(b.x-4,b.y-2,8,4)}
 hero();
 slash();
 t.restore();
 t.fillStyle='#fff';t.font='bold 20px sans-serif';
 t.fillText('Level '+(li+1)+'/'+N+'   ❤ '+lives+'   Coins: '+score+'   '+['','⚔️','🗡️','🔫'][weapon],10,26);
 if(mt>0){mt--;t.fillText(msg,10,52)}
 if(scene){
  t.fillStyle='rgba(0,0,0,.7)';t.fillRect(0,0,640,360);
  t.fillStyle='#fff';t.textAlign='center';
  scene.forEach((s,i)=>{t.font=i?'20px sans-serif':'bold 36px sans-serif';t.fillText(s,320,110+i*42)});
  t.font='18px sans-serif';t.fillText('JUMP dabao',320,320);
  t.textAlign='left';
 }
 if(shop){
  t.fillStyle='rgba(0,0,0,.85)';t.fillRect(0,0,640,360);
  t.fillStyle='#fff';t.textAlign='center';t.font='bold 26px sans-serif';
  t.fillText('Ek weapon chuno (5000 coins)',320,70);
  [['⚔️','Talwar','Paas, zor se'],['🗡️','Khanjar','Paas, bahut tez'],['🔫','Bandook','Door se']].forEach((w,i)=>{
   const x=30+i*200;
   t.fillStyle='#345';t.fillRect(x,120,180,140);
   t.fillStyle='#fff';t.font='56px sans-serif';t.fillText(w[0],x+90,185);
   t.font='bold 20px sans-serif';t.fillText(w[1],x+90,220);
   t.font='15px sans-serif';t.fillText(w[2],x+90,245);
  });
  t.font='16px sans-serif';t.fillText('Bahar tap karo = band',320,320);
  t.textAlign='left';
 }
 if(over){
  t.fillStyle='rgba(0,0,0,.65)';t.fillRect(0,0,640,360);
  t.fillStyle='#fff';t.font='bold 48px sans-serif';t.fillText('GAME OVER',165,170);
  t.font='bold 22px sans-serif';t.fillText('JUMP dabao, phir se khelo',170,215);
 }
 if(won&&!scene){
  t.fillStyle='rgba(0,0,0,.5)';t.fillRect(0,0,640,360);
  t.fillStyle='#fff';t.font='bold 54px sans-serif';t.fillText('THE END 🎉',170,190);
 }
}
function loop(){f++;step();draw();requestAnimationFrame(loop)}
load();sc();loop();
</script></body></html>
