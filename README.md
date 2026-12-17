

<!DOCTYPE html>

<html lang="ja">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">

<title>Face Tracking Studio</title>

<style>

:root{color-scheme:dark}

*{box-sizing:border-box}

body{

 margin:0;padding:16px;background:#10141c;color:#eef3fb;

 font:15px system-ui,sans-serif

}

main{max-width:950px;margin:auto}

h1{font-size:23px}

section{

 background:#1b2330;border:1px solid #344155;

 border-radius:12px;padding:16px;margin:14px 0

}

label{display:block;margin:12px 0 5px;color:#cbd5e1}

input,button{

 width:100%;font:inherit;border-radius:8px;

 border:1px solid #46556b;padding:10px;

 background:#0e1520;color:white

}

button{

 background:#2563eb;border:0;font-weight:700;

 margin-top:12px;cursor:pointer

}

button:disabled{opacity:.5}

.grid,.controls{

 display:grid;grid-template-columns:repeat(2,minmax(0,1fr));

 gap:12px

}

input[type=range]{padding:0}

canvas{

 display:block;width:100%;max-height:65vh;

 object-fit:contain;background:#080b10;border-radius:8px

}

.muted{color:#aab7c8;font-size:13px;line-height:1.6}

.status{white-space:pre-wrap;line-height:1.6}

.good{color:#75e0a0}

.warn{color:#ffd38a}

@media(max-width:560px){

 .grid,.controls{grid-template-columns:1fr}

}

</style>

</head>

<body>

<main>

<h1>Face Tracking Studio</h1>

<p class="muted">

MediaPipeによる顔認識・輪郭追跡スタジオ

</p>

<section>

<label>元動画</label>

<input id="videoFile" type="file" accept="video/*">

<div class="grid">

 <button id="loadAI">AI顔認識を読み込む</button>

 <button id="play">再生 / 一時停止</button>

</div>

<div class="grid">

 <button id="autoToggle">自動追跡 ON / OFF</button>

 <button id="reset">調整をリセット</button>

</div>

<p id="aiStatus" class="muted">AIモデル未読み込み</p>

</section>

<section>

<canvas id="view" width="960" height="540"></canvas>

<p class="muted">

顔の輪郭・位置・角度を自動認識します。

</p>

<div class="controls">

<div>

<label>X位置補正 <span id="xv">0</span></label>

<input id="x" type="range" min="-200" max="200" value="0">

</div>

<div>

<label>Y位置補正 <span id="yv">0</span></label>

<input id="y" type="range" min="-200" max="200" value="0">

</div>

<div>

<label>サイズ調整 <span id="sv">100</span>%</label>

<input id="size" type="range" min="50" max="180" value="100">

</div>

<div>

<label>角度補正 <span id="rv">0</span>°</label>

<input id="rot" type="range" min="-180" max="180" value="0">

</div>

<div>

<label>表示透明度 <span id="av">100</span>%</label>

<input id="alpha" type="range" min="10" max="100" value="100">

</div>

</div>

<div class="grid">

 <button id="export">動画を書き出す（WebM）</button>

 <button id="stopExport">書き出し停止</button>

</div>

<p id="status" class="muted status">動画を選択してください。</p>

</section>

<section>

<b>認識情報</b>

<p id="trackingInfo" class="muted">顔を検出していません。</p>

<p class="warn">

このアプリは顔の認識・追跡・輪郭表示を行います。

別人の顔への置き換えは行いません。

</p>

</section>

<video id="video" playsinline muted style="display:none"></video>

</main>

<script type="module">

import {

 FilesetResolver,

 FaceLandmarker

} from "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision/vision_bundle.mjs";

const $=id=>document.getElementById(id);

const video=$("video");

const canvas=$("view");

const ctx=canvas.getContext("2d");

let landmarker=null;

let autoTrack=true;

let detected=null;

let smooth=null;

let lastDetect=0;

let lastVideoTime=-1;

let raf=0;

let videoURL=null;

let recorder=null;

let recordingStream=null;

let recordingChunks=[];

let exporting=false;

function status(s){

 $("status").textContent=s;

}

function aiStatus(s){

 $("aiStatus").textContent=s;

}

function getLayout(){

 const scale=Math.min(

  canvas.width/video.videoWidth,

  canvas.height/video.videoHeight

 );

 const w=video.videoWidth*scale;

 const h=video.videoHeight*scale;

 return {

  scale,x:(canvas.width-w)/2,

  y:(canvas.height-h)/2,w,h

 };

}

async function loadAI(){

 if(landmarker)return;

 $("loadAI").disabled=true;

 aiStatus("AIモデルを読み込み中...");

 try{

  const vision=await FilesetResolver.forVisionTasks(

   "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision/wasm"

  );

  landmarker=await FaceLandmarker.createFromOptions(

   vision,{

    baseOptions:{

     modelAssetPath:

      "https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task",

     delegate:"GPU"

    },

    runningMode:"VIDEO",

    numFaces:1,

    minFaceDetectionConfidence:0.5,

    minFacePresenceConfidence:0.5,

    minTrackingConfidence:0.5,

    outputFaceBlendshapes:false

   }

  );

  aiStatus("AI顔認識の準備完了！");

  status("顔認識が使用できます。");

 }catch(e){

  console.error(e);

  aiStatus("読み込み失敗："+e.message);

  status("AIモデルを読み込めませんでした。");

 }finally{

  $("loadAI").disabled=false;

 }

}

function smoothAngle(a,b,k){

 let d=a-b;

 while(d>Math.PI)d-=Math.PI*2;

 while(d< -Math.PI)d+=Math.PI*2;

 return b+d*k;

}

function detectFace(now){

 if(!landmarker||!autoTrack)return;

 if(video.readyState<2)return;

 if(video.currentTime===lastVideoTime)return;

 if(now-lastDetect<50)return;

 lastDetect=now;

 lastVideoTime=video.currentTime;

 try{

  const result=landmarker.detectForVideo(video,now);

  const lm=result.faceLandmarks?.[0];

  if(!lm){

   detected=null;

   smooth=null;

   $("trackingInfo").textContent="顔を検出していません。";

   return;

  }

  const xs=lm.map(p=>p.x);

  const ys=lm.map(p=>p.y);

  const minX=Math.min(...xs);

  const maxX=Math.max(...xs);

  const minY=Math.min(...ys);

  const maxY=Math.max(...ys);

  const leftEye=lm[33];

  const rightEye=lm[263];

  const angle=Math.atan2(

   rightEye.y-leftEye.y,

   rightEye.x-leftEye.x

  );

  const target={

   x:(minX+maxX)/2,

   y:(minY+maxY)/2,

   w:maxX-minX,

   h:maxY-minY,

   angle,

   landmarks:lm.map(p=>({x:p.x,y:p.y}))

  };

  if(!smooth){

   smooth={...target};

  }else{

   const k=0.35;

   smooth.x+=(target.x-smooth.x)*k;

   smooth.y+=(target.y-smooth.y)*k;

   smooth.w+=(target.w-smooth.w)*k;

   smooth.h+=(target.h-smooth.h)*k;

   smooth.angle=smoothAngle(

    target.angle,smooth.angle,k

   );

   smooth.landmarks=target.landmarks;

  }

  detected=smooth;

  $("trackingInfo").textContent=

   "顔を検出中\n"+

   "ランドマーク数："+lm.length+"\n"+

   "中心位置："+Math.round(target.x*100)+"% / "+

   Math.round(target.y*100)+"%\n"+

   "追跡状態：正常";

 }catch(e){

  console.warn(e);

 }

}

function drawOutline(layout){

 if(!detected)return;

 const points=detected.landmarks;

 if(!points||points.length<468)return;

 ctx.save();

 ctx.strokeStyle="#42e8b4";

 ctx.lineWidth=2;

 ctx.beginPath();

 // 顔の外周ランドマークを順番に結ぶ

 const outline=[

  10,338,297,332,284,251,389,356,

  454,323,361,288,397,365,379,378,

  400,377,152,148,176,149,150,136,

  172,58,132,93,234,127,162,21,

  54,103,67,109

 ];

 outline.forEach((index,i)=>{

  const p=points[index];

  const x=layout.x+p.x*video.videoWidth*layout.scale;

  const y=layout.y+p.y*video.videoHeight*layout.scale;

  if(i===0)ctx.moveTo(x,y);

  else ctx.lineTo(x,y);

 });

 ctx.closePath();

 ctx.stroke();

 ctx.restore();

}

function draw(){

 ctx.clearRect(0,0,canvas.width,canvas.height);

 ctx.fillStyle="#080b10";

 ctx.fillRect(0,0,canvas.width,canvas.height);

 if(video.readyState>=2&&video.videoWidth){

  const layout=getLayout();

  ctx.drawImage(

   video,layout.x,layout.y,layout.w,layout.h

  );

  detectFace(performance.now());

  if(detected){

   drawOutline(layout);

  }

 }

 raf=requestAnimationFrame(draw);

}

function updateLabels(){

 const map={

  xv:["x",""],

  yv:["y",""],

  sv:["size","%"],

  rv:["rot","°"],

  av:["alpha","%"]

 };

 for(const id in map){

  const [input,suffix]=map[id];

  $(id).textContent=$(input).value+suffix;

 }

}

["x","y","size","rot","alpha"].forEach(id=>{

 $(id).addEventListener("input",updateLabels);

});

$("loadAI").onclick=loadAI;

$("videoFile").onchange=e=>{

 const file=e.target.files[0];

 if(!file)return;

 if(videoURL)URL.revokeObjectURL(videoURL);

 videoURL=URL.createObjectURL(file);

 video.src=videoURL;

 video.load();

 detected=null;

 smooth=null;

 lastVideoTime=-1;

 status("動画を読み込みました。");

};

$("play").onclick=()=>{

 if(!video.src){

  status("先に動画を選択してください。");

  return;

 }

 if(video.paused){

  video.play().catch(e=>status(e.message));

 }else{

  video.pause();

 }

};

$("autoToggle").onclick=()=>{

 autoTrack=!autoTrack;

 if(!autoTrack){

  detected=null;

  smooth=null;

  aiStatus("自動追跡 OFF");

 }else{

  lastVideoTime=-1;

  aiStatus("自動追跡 ON");

 }

};

$("reset").onclick=()=>{

 ["x","y","rot"].forEach(id=>$(id).value=0);

 $("size").value=100;

 $("alpha").value=100;

 updateLabels();

};

$("stopExport").onclick=()=>{

 if(recorder&&recorder.state!=="inactive"){

  recorder.stop();

 }

};

$("export").onclick=async()=>{

 if(!video.src){

  status("動画を選択してください。");

  return;

 }

 if(!canvas.captureStream||!window.MediaRecorder){

  status("このブラウザは動画書き出しに対応していません。");

  return;

 }

 try{

  if(exporting)return;

  exporting=true;

  video.pause();

  video.currentTime=0;

  await new Promise(resolve=>{

   if(video.readyState>=2)resolve();

   else video.onloadeddata=resolve;

  });

  recordingStream=canvas.captureStream(30);

  recordingChunks=[];

  // ブラウザが対応している場合のみ音声を追加

  if(typeof video.captureStream==="function"){

   try{

    const audioStream=video.captureStream();

    audioStream.getAudioTracks().forEach(track=>{

     recordingStream.addTrack(track);

    });

   }catch(e){

    console.warn("音声取得不可",e);

   }

  }

  const types=[

   "video/webm;codecs=vp9",

   "video/webm;codecs=vp8",

   "video/webm"

  ];

  const mime=types.find(t=>MediaRecorder.isTypeSupported(t));

  recorder=new MediaRecorder(

   recordingStream,

   mime?{mimeType:mime}:{}

  );

  recorder.ondataavailable=e=>{

   if(e.data.size)recordingChunks.push(e.data);

  };

  recorder.onstop=()=>{

   const blob=new Blob(recordingChunks,{

    type:recorder.mimeType||"video/webm"

   });

   const url=URL.createObjectURL(blob);

   const a=document.createElement("a");

   a.href=url;

   a.download="face-tracking-video.webm";

   a.click();

   setTimeout(()=>URL.revokeObjectURL(url),30000);

   recordingStream?.getTracks().forEach(t=>t.stop());

   recordingStream=null;

   exporting=false;

   status("書き出しが完了しました。");

  };

  video.onended=()=>{

   if(recorder&&recorder.state!=="inactive"){

    recorder.stop();

   }

  };

  recorder.start();

  await video.play();

  status("録画中です。動画終了時に自動保存します。");

 }catch(e){

  console.error(e);

  exporting=false;

  status("書き出しエラー："+e.message);

 }

};

draw();

updateLabels();

</script>

</body>

</html>
