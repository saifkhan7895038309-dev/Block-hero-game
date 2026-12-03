<!DOCTYPE html>
<html><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,user-scalable=no">
<title>Block Hero</title>
<style>
body{margin:0;background:#222;font-family:sans-serif;user-select:none}
canvas{display:block;width:100%;height:auto}
#c{display:flex;gap:2vw;padding:2vw}
button{flex:1;height:16vh;font-size:24px;font-weight:bold;border:0;border-radius:14px;background:#f90;color:#fff;touch-action:none}
#J{flex:1.5;background:#e22}
</style></head><body>
<canvas id="g" width="640" height="360"></canvas>
<div id="c"><button id="L">◀</button><button id="R">▶</button><button id="J">JUMP</button></div>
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
const K={l:0,r:0,j:0};
for(const [id,k] of [['L','l'],['R','r'],['J','j']]){
 const b=document.getElementById(id);
 b.onpointerdown=e=>{e.preventDefault();K[k]=1};
 b.onpointerup=b.onpointerout=b.onpointercancel=()=>K[k]=0;
}
onkeydown=e=>{if(e.key=='ArrowLeft')K.l=1;if(e.key=='ArrowRight')K.r=1;if(e.key==' '||e.key=='ArrowUp')K.j=1};
onkeyup=e=>{if(e.key=='ArrowLeft')K.l=0;if(e.key=='ArrowRight')K.r=0;if(e.key==' '||e.key=='ArrowUp')K.j=0};
let li=0,P,E,C,L,won=0,F=1,f=0,S=0,score=0;
try{li=+localStorage.getItem('bh')||0}catch(e){}
const H=parseInt(location.hash.slice(1));if(H)li=H-1;
li=Math.max(0,Math.min(N-1,li));
function load(){
 L=gen(li);
 P={x:50,y:200,w:24,h:28,vy:0};
 E=L.e.map(([a,b,y])=>({x:a,y,a,b,d:1,alive:1,s:Math.min(1.2+li*.03,2.6)}));
 C=L.c.map(([x,y])=>({x,y,got:0}));
 score=S;
}
function step(){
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
 if(P.y>420){load();return}
 for(const c of C){
  if(!c.got&&Math.abs(P.x+12-c.x)<18&&Math.abs(P.y+14-c.y)<22){c.got=1;score++}
 }
 for(const e of E){
  if(!e.alive)continue;
  e.x+=e.d*e.s;
  if(e.x<e.a||e.x>e.b-28)e.d*=-1;
  if(P.x<e.x+28&&P.x+P.w>e.x&&P.y<e.y+28&&P.y+P.h>e.y){
   if(P.vy>0&&pb<=e.y+10){e.alive=0;P.vy=-8}
   else{load();return}
  }
 }
 if(P.x>L.g){
  if(li<N-1){S=score;li++;try{localStorage.setItem('bh',li)}catch(e){}load()}else won=1;
 }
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
function draw(){
 const c=Math.max(0,Math.min(P.x-200,L.w-640));
 t.fillStyle=SKY[Math.floor(li/10)%5];t.fillRect(0,0,640,360);
 t.save();t.translate(-c,0);
 for(const [a,b,w,h] of L.p){
  t.fillStyle='#963';t.fillRect(a,b,w,h);
  t.fillStyle='#4b3';t.fillRect(a,b,w,8);
 }
 for(const k of C){
  if(k.got)continue;
  const w=Math.abs(Math.cos(f/12))*9+2;
  t.fillStyle='#fc0';t.beginPath();t.ellipse(k.x,k.y,w,10,0,0,7);t.fill();
  t.strokeStyle='#c90';t.lineWidth=2;t.stroke();
 }
 for(const e of E)if(e.alive)mon(e);
 t.fillStyle='#fd0';t.fillRect(L.g,L.gy-100,6,100);t.fillRect(L.g+6,L.gy-100,34,22);
 hero();
 t.restore();
 t.fillStyle='#fff';t.font='bold 20px sans-serif';
 t.fillText('Level '+(li+1)+'/'+N+'   Coins: '+score,10,26);
 if(won){t.font='bold 44px sans-serif';t.fillText('YOU WIN! 🎉',170,190)}
}
function loop(){f++;step();draw();requestAnimationFrame(loop)}
load();loop();
</script></body></html>
