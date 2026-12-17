

<!doctype html>

<html lang="ja">

<head>

<meta charset="utf-8">

<meta name="viewport" content="width=device-width,initial-scale=1">

<title>Face Overlay Studio - AIなし</title>

<style>

:root{color-scheme:dark}

*{box-sizing:border-box}

body{margin:0;padding:16px;background:#10141c;color:#eef3fb;font:15px system-ui,sans-serif}

main{max-width:900px;margin:auto}

h1{font-size:22px}

section{background:#1b2330;border:1px solid #344155;border-radius:12px;padding:15px;margin:14px 0}

label{display:block;margin:12px 0 5px;color:#cbd5e1}

input,button{width:100%;font:inherit;border-radius:8px;border:1px solid #46556b;padding:10px;background:#0e1520;color:#fff}

button{background:#2563eb;border:0;font-weight:700;margin-top:12px}

.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}

canvas{display:block;width:100%;max-height:65vh;object-fit:contain;background:#080b10;border-radius:8px}

.muted{color:#aab7c8;font-size:13px;line-height:1.5}

.controls{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}

input[type=range]{padding:0}

@media(max-width:560px){.grid,.controls{grid-template-columns:1fr}}

</style>

</head>

<body>

<main>

<h1>Face Overlay Studio</h1>

<p class="muted">AI不使用・ブラウザ内処理の試作版。顔写真を動画に重ね、位置や大きさを手動調整します。</p>

<section>

<label>元動画（MP4など）</label>

<input id="videoFile" type="file" accept="video/*">

<label>差し替え用の顔写真</label>

<input id="faceFile" type="file" accept="image/*">

<div class="grid">

<div>

<label>動画再生</label>

<button id="play">再生 / 一時停止</button>

</div>

<div>

<label>顔写真の表示</label>

<button id="toggle">表示 / 非表示</button>

</div>

</div>

</section>

<section>

<canvas id="view" width="960" height="540"></canvas>

<p class="muted">動画を読み込むと表示されます。顔写真は丸く切り抜いて重ねます。スライダーで位置・サイズ・角度を調整してください。</p>

<div class="controls">

<div>

<label>X位置 <span id="xv">50</span>%</label>

<input id="x" type="range" min="0" max="100" value="50">

</div>

<div>

<label>Y位置 <span id="yv">50</span>%</label>

<input id="y" type="range" min="0" max="100" value="50">

</div>

<div>

<label>サイズ <span id="sv">30</span>%</label>

<input id="size" type="range" min="5" max="90" value="30">

</div>

<div>

<label>角度 <span id="rv">0</span>°</label>

<input id="rot" type="range" min="-180" max="180" value="0">

</div>

<div>

<label>透明度 <span id="av">100</span>%</label>

<input id="alpha" type="range" min="10" max="100" value="100">

</div>

</div>

<button id="export">合成動画を書き出す（WebM）</button>

<p id="status" class="muted">動画と写真を選択してください。</p>

</section>

<section>

<b>使い方・制限</b>

<p class="muted">これは顔認識・自動追従をしない簡易合成です。動画内で顔が動く場合は、再生しながら位置を合わせても追従しません。書き出しはブラウザが対応するWebM形式です。Safari/iPhoneでは録画機能が利用できない場合があります。</p>

</section>

<video id="video" playsinline muted style="display:none"></video>

<img id="face" alt="" style="display:none">

</main>

<script>

const $=id=>document.getElementById(id),

video=$('video'),

face=$('face'),

canvas=$('view'),

ctx=canvas.getContext('2d');

let showFace=true,raf=0;

function draw(){

 const w=canvas.width,h=canvas.height;

 ctx.clearRect(0,0,w,h);

 ctx.fillStyle='#080b10';

 ctx.fillRect(0,0,w,h);

 if(video.readyState>=2){

  const scale=Math.min(w/video.videoWidth,h/video.videoHeight);

  const dw=video.videoWidth*scale;

  const dh=video.videoHeight*scale;

  ctx.drawImage(video,(w-dw)/2,(h-dh)/2,dw,dh);

 }

 if(showFace&&face.complete&&face.naturalWidth){

  const diameter=Math.min(w,h)*Number($('size').value)/100;

  const cx=w*Number($('x').value)/100;

  const cy=h*Number($('y').value)/100;

  ctx.save();

  ctx.globalAlpha=Number($('alpha').value)/100;

  ctx.translate(cx,cy);

  ctx.rotate(Number($('rot').value)*Math.PI/180);

  ctx.beginPath();

  ctx.arc(0,0,diameter/2,0,Math.PI*2);

  ctx.clip();

  const s=Math.max(

   diameter/face.naturalWidth,

   diameter/face.naturalHeight

  );

  const fw=face.naturalWidth*s;

  const fh=face.naturalHeight*s;

  ctx.drawImage(face,-fw/2,-fh/2,fw,fh);

  ctx.restore();

 }

 raf=requestAnimationFrame(draw);

}

function updateLabels(){

 for(const [id,suffix] of [

  ['xv','%'],['yv','%'],['sv','%'],['rv','°'],['av','%']

 ]){

  const inputId={

   xv:'x',yv:'y',sv:'size',rv:'rot',av:'alpha'

  }[id];

  $(id).textContent=$(inputId).value+suffix;

 }

}

['x','y','size','rot','alpha'].forEach(id=>{

 $(id).addEventListener('input',updateLabels);

});

$('videoFile').addEventListener('change',e=>{

 const f=e.target.files[0];

 if(f){

  video.src=URL.createObjectURL(f);

  video.load();

  $('status').textContent='動画を読み込みました。';

 }

});

$('faceFile').addEventListener('change',e=>{

 const f=e.target.files[0];

 if(f){

  face.src=URL.createObjectURL(f);

  $('status').textContent='顔写真を読み込みました。';

 }

});

$('play').onclick=()=>{

 video.paused?video.play():video.pause();

};

$('toggle').onclick=()=>{

 showFace=!showFace;

};

$('export').onclick=()=>{

 if(!video.src){

  $('status').textContent='先に動画を選択してください。';

  return;

 }

 if(!canvas.captureStream||!window.MediaRecorder){

  $('status').textContent='このブラウザは動画書き出しに対応していません。PC版Chrome/Edgeをお試しください。';

  return;

 }

 const stream=canvas.captureStream(30);

 if(video.captureStream){

  try{

   video.captureStream().getAudioTracks().forEach(t=>stream.addTrack(t));

  }catch(e){}

 }

 let recorder;

 try{

  recorder=new MediaRecorder(stream,{mimeType:'video/webm'});

 }catch(e){

  recorder=new MediaRecorder(stream);

 }

 const chunks=[];

 recorder.ondataavailable=e=>{

  if(e.data.size)chunks.push(e.data);

 };

 recorder.onstop=()=>{

  const blob=new Blob(chunks,{

   type:recorder.mimeType||'video/webm'

  });

  const url=URL.createObjectURL(blob);

  const a=document.createElement('a');

  a.href=url;

  a.download='face-overlay.webm';

  a.click();

  setTimeout(()=>URL.revokeObjectURL(url),30000);

  $('status').textContent='書き出しが完了しました。';

 };

 video.currentTime=0;

 video.play();

 recorder.start();

 $('status').textContent='録画中…動画が終わると自動保存します。';

 video.onended=()=>{

  if(recorder.state!=='inactive')recorder.stop();

 };

};

draw();

updateLabels();

</script>

</body>

</html>
