<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>压铸工厂模拟</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#111923;color:#eef5f8;font:15px system-ui,"Microsoft YaHei",sans-serif;touch-action:manipulation}
main{max-width:760px;margin:auto;padding:12px;padding-bottom:env(safe-area-inset-bottom)}
h1{font-size:20px;margin:4px 0 10px}
canvas{display:block;width:100%;height:auto;background:#26343c;border:1px solid #566872;border-radius:10px;touch-action:none}
.panel{margin-top:10px;padding:12px;background:#1b2730;border:1px solid #34444d;border-radius:10px}
#status{min-height:40px;color:#bce8c5}
.machines{display:grid;grid-template-columns:repeat(3,1fr);gap:7px}
button{min-height:46px;padding:9px 7px;background:#2c3b44;color:#edf5fa;border:1px solid #4a5c66;border-radius:9px;font:inherit;touch-action:manipulation}
button.active{border-color:#79d89a;box-shadow:0 0 0 1px #79d89a}
#actions{display:grid;grid-template-columns:1fr 1fr;gap:7px;margin-top:8px}
.controls{display:grid;grid-template-columns:repeat(3,58px);grid-template-rows:repeat(2,52px);gap:6px;justify-content:center;margin:12px auto 2px}
.controls button{font-size:20px;padding:0}
#up{grid-column:2;grid-row:1}
#left{grid-column:1;grid-row:2}
#down{grid-column:2;grid-row:2}
#right{grid-column:3;grid-row:2}
#use{grid-column:1/4;grid-row:3;font-size:15px}
.note{color:#aebdc5;font-size:12px;line-height:1.6;margin-top:8px}
</style>
</head>
<body>
<main>
  <h1>压铸工厂模拟</h1>
  <canvas id="game" width="700" height="440"></canvas>

  <section class="panel">
    <div id="status">用屏幕方向键走动，点机器选中，再按“操作”。</div>
    <div class="machines" id="machines"></div>
    <div id="actions"></div>
    <div class="controls">
      <button id="up">▲</button>
      <button id="left">◀</button>
      <button id="down">▼</button>
      <button id="right">▶</button>
      <button id="use">操作附近机器</button>
    </div>
    <div class="note">也可以直接点画面里的机器选中。机器可独立启动、停止；全部生产设备运行时会自动生产。</div>
  </section>
</main>

<script>
const canvas=document.querySelector("#game");
const ctx=canvas.getContext("2d");
const statusEl=document.querySelector("#status");
const machineBox=document.querySelector("#machines");
const actions=document.querySelector("#actions");

const machines=[
  {id:"cast",name:"压铸机",x:230,y:145,color:"#d87548",on:true},
  {id:"spray",name:"喷雾机",x:405,y:145,color:"#54a6ce",on:true},
  {id:"ladle",name:"给汤机",x:230,y:300,color:"#d3a84d",on:true},
  {id:"pick",name:"取件机",x:405,y:300,color:"#9a79cf",on:true},
  {id:"belt",name:"流水线",x:570,y:220,color:"#65aa72",on:true}
];
const player={x:78,y:220};
const keys={};
let selected="cast",products=[],productCount=0,speed=1,sprayLevel=1,lastCycle=0;

function machine(id){return machines.find(m=>m.id===id)}
function say(text){statusEl.textContent=text}
function addButton(parent,text,fn,active=false){
  const b=document.createElement("button");
  b.textContent=text;
  if(active)b.classList.add("active");
  b.onclick=fn;
  parent.appendChild(b);
}
function refresh(){
  machineBox.innerHTML="";
  machines.forEach(m=>addButton(machineBox,m.name+(m.on?" ·运行":" ·停止"),()=>{
    selected=m.id;refresh();say("已选中"+m.name);
  },m.id===selected));

  actions.innerHTML="";
  const m=machine(selected);
  addButton(actions,(m.on?"停止":"启动")+m.name,()=>{
    m.on=!m.on;refresh();say(m.name+(m.on?"已启动":"已停止"));
  });
  if(m.id==="belt"){
    addButton(actions,"流水线速度："+speed+"×",()=>{
      speed=speed%3+1;refresh();say("流水线速度调整为"+speed+"×");
    });
  }else if(m.id==="spray"){
    addButton(actions,"喷雾强度："+sprayLevel+"档",()=>{
      sprayLevel=sprayLevel%3+1;refresh();say("喷雾强度调整为"+sprayLevel+"档");
    });
  }else{
    addButton(actions,"手动操作"+m.name,()=>operate(m.id));
  }
}
function operate(id){
  const m=machine(id);
  if(!m.on){say(m.name+"已停止，请先启动机器");return}
  if(id==="cast"){
    products.push({x:480,y:220});productCount++;
    say("压铸完成，工件进入流水线");
  }else if(id==="spray"){
    say("喷雾机完成一次"+sprayLevel+"档喷雾");
  }else if(id==="ladle"){
    say("给汤机完成一次注汤");
  }else if(id==="pick"){
    if(products.length){products.shift();say("取件机已取走一个工件")}
    else say("流水线上没有可取的工件");
  }else{
    say("流水线正在运行");
  }
}
function interact(){
  const nearby=machines.find(m=>Math.hypot(player.x-m.x,player.y-m.y)<85);
  if(nearby){selected=nearby.id;refresh();operate(nearby.id)}
  else say("请走近机器，或点机器名称选中后手动操作");
}
document.querySelector("#use").onclick=interact;

function bindMove(id,key){
  const b=document.getElementById(id);
  const start=e=>{e.preventDefault();keys[key]=true;b.setPointerCapture?.(e.pointerId)};
  const stop=e=>{e.preventDefault();keys[key]=false};
  b.addEventListener("pointerdown",start);
  b.addEventListener("pointerup",stop);
  b.addEventListener("pointercancel",stop);
  b.addEventListener("lostpointercapture",stop);
}
bindMove("up","up");bindMove("down","down");
bindMove("left","left");bindMove("right","right");

document.addEventListener("keydown",e=>{
  const k=e.key.toLowerCase();
  if(k==="arrowup"||k==="w")keys.up=true;
  if(k==="arrowdown"||k==="s")keys.down=true;
  if(k==="arrowleft"||k==="a")keys.left=true;
  if(k==="arrowright"||k==="d")keys.right=true;
  if(k==="e")interact();
});
document.addEventListener("keyup",e=>{
  const k=e.key.toLowerCase();
  if(k==="arrowup"||k==="w")keys.up=false;
  if(k==="arrowdown"||k==="s")keys.down=false;
  if(k==="arrowleft"||k==="a")keys.left=false;
  if(k==="arrowright"||k==="d")keys.right=false;
});

canvas.addEventListener("pointerdown",e=>{
  const r=canvas.getBoundingClientRect();
  const x=(e.clientX-r.left)*canvas.width/r.width;
  const y=(e.clientY-r.top)*canvas.height/r.height;
  let nearest=null,dist=Infinity;
  machines.forEach(m=>{
    const d=Math.hypot(x-m.x,y-m.y);
    if(d<dist){dist=d;nearest=m}
  });
  if(nearest&&dist<75){selected=nearest.id;refresh();say("已选中"+nearest.name)}
});

function update(dt,now){
  let dx=(keys.right?1:0)-(keys.left?1:0);
  let dy=(keys.down?1:0)-(keys.up?1:0);
  const len=Math.hypot(dx,dy)||1;
  player.x=Math.max(18,Math.min(680,player.x+dx/len*180*dt));
  player.y=Math.max(48,Math.min(410,player.y+dy/len*180*dt));

  const allRunning=["cast","spray","ladle","pick","belt"].every(id=>machine(id).on);
  if(allRunning&&now-lastCycle>5000){
    products.push({x:480,y:220});productCount++;lastCycle=now;
    say("自动生产完成：工件进入流水线");
  }
  if(machine("belt").on)products.forEach(p=>p.x+=55*speed*dt);
  products=products.filter(p=>p.x<690);
}
function draw(){
  ctx.clearRect(0,0,700,440);
  ctx.fillStyle="#26343c";ctx.fillRect(0,0,700,440);
  ctx.strokeStyle="#34464c";ctx.lineWidth=1;
  for(let x=0;x<700;x+=35){ctx.beginPath();ctx.moveTo(x,0);ctx.lineTo(x,440);ctx.stroke()}
  for(let y=0;y<440;y+=35){ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(700,y);ctx.stroke()}

  // 流水线
  ctx.fillStyle="#263038";ctx.fillRect(455,195,225,50);
  ctx.fillStyle="#5b6970";ctx.fillRect(460,200,215,40);
  for(let x=470;x<675;x+=25){
    ctx.fillStyle="#34434a";ctx.beginPath();ctx.arc(x,220,7,0,Math.PI*2);ctx.fill();
  }

  machines.forEach(m=>{
    if(m.id==="belt")return;
    ctx.fillStyle="#162128";ctx.fillRect(m.x-43,m.y-34,86,68);
    ctx.fillStyle=m.on?m.color:"#515a5d";ctx.fillRect(m.x-39,m.y-30,78,60);
    ctx.fillStyle="#18232a";ctx.fillRect(m.x-22,m.y-16,44,32);
    ctx.fillStyle="#fff";ctx.font="12px sans-serif";ctx.textAlign="center";
    ctx.fillText(m.name,m.x,m.y+48);
    if(m.id===selected){ctx.strokeStyle="#f3e28b";ctx.lineWidth=2;ctx.strokeRect(m.x-46,m.y-37,92,92)}
  });

  products.forEach(p=>{
    ctx.fillStyle="#e7aa58";ctx.fillRect(p.x-7,p.y-7,14,14);
    ctx.fillStyle="#ffe0a1";ctx.fillRect(p.x-4,p.y-5,8,3);
  });

  ctx.fillStyle="#f0c796";ctx.beginPath();ctx.arc(player.x,player.y-7,7,0,Math.PI*2);ctx.fill();
  ctx.fillStyle="#4ca7c5";ctx.fillRect(player.x-8,player.y,16,17);
  ctx.fillStyle="#f5d763";ctx.fillRect(player.x-8,player.y+1,16,4);
  ctx.textAlign="left";ctx.fillStyle="#e0e8eb";ctx.font="12px sans-serif";
  ctx.fillText("工件："+productCount+"　流水线："+speed+"×",12,425);
}
let prev=performance.now();
function loop(now){
  const dt=Math.min(.04,(now-prev)/1000);prev=now;
  update(dt,now);draw();requestAnimationFrame(loop);
}
refresh();requestAnimationFrame(loop);
</script>
</body>
</html>