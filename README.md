

<!DOCTYPE html>

<html lang="ja">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width,initial-scale=1">

<title>Face Overlay Studio AUTO</title>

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

input,button,select{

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

<h1>Face Overlay Studio AUTO</h1>

<p class="muted">

MediaPipeによる顔認識・自動追跡対応版。

動画と顔写真を読み込んでください。

</p>

<section>

 <label>元動画</label>

 <input id="videoFile" type="file" accept="video/*">

 <label>差し替え用の顔写真</label>

 <input id="faceFile" type="file" accept="image/*">

 <div class="grid">

  <button id="loadAI">AI顔認識を読み込む</button>

  <button id="play">再生 / 一時停止</button>

 </div>

 <div class="grid">

  <button id="toggle">顔写真の表示 / 非表示</button>

  <button id="autoToggle">自動追跡 ON / OFF</button>

 </div>

 <p id="aiStatus" class="muted">AIモデル未読み込み</p>

</section>

<section>

 <canvas id="view" width="960" height="540"></canvas>

 <p class="muted">

 動画内の顔を認識し、顔写真を自動的に追従させます。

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

   <label>透明度 <span id="av">100</span>%</label>

   <input id="alpha" type="range" min="10" max="100" value="100">

  </div>

 </div>

 <button id="export">合成動画を書き出す（WebM）</button>

 <p id="status" class="muted status">

 動画と写真を選択してください。

 </p>

</section>

<section>

 <b>自動追跡について</b>

 <p class="muted">

 ・顔の位置を自動検出します。<br>

 ・顔の大きさに合わせて写真を調整します。<br>

 ・顔の傾きに合わせて写真を回転させます。<br>

 ・顔を見失った場合は、再検出を試みます。<br>

 ・手動の位置・サイズ調整も併用できます。

 </p>

 <p class="warn">

 注意：このバージョンは顔写真を楕円形に切り抜いて追従させる方式です。目・口・表情・顔の立体形状を変換する本格的な顔交換ではありません。

 </p>

</section>

<video id="video" playsinline muted style="display:none"></video>

<img id="face" alt="" style="display:none">

</main>

<script type="module">

import {

 FilesetResolver,

 FaceLandmarker

} from "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision/vision_bundle.mjs";

const $=id=>document.getElementById(id);

const video=$("video");

const face=$("face");

const canvas=$("view");

const ctx=canvas.getContext("2d");

let landmarker=null;

let showFace=true;

let autoTrack=true;

let detected=null;

let smooth=null;

let lastDetect=0;

let lastVideoTime=-1;

let raf=0;

let videoURL=null;

let faceURL=null;

let recorder=null;

function status(s){

 $("status").textContent=s;

}

function aiStatus(s){

 $("aiStatus").textContent=s;

}

function getVideoLayout(){

 const vw=video.videoWidth;

 const vh=video.videoHeight;

 const scale=Math.min(

  canvas.width/vw,

  canvas.height/vh

 );

 const dw=vw*scale;

 const dh=vh*scale;

 return {

  scale,

  x:(canvas.width-dw)/2,

  y:(canvas.height-dh)/2,

  w:dw,

  h:dh

 };

}

async function loadAI(){

 if(landmarker)return;

 $("loadAI").disabled=true;

 aiStatus("AIモデルを読み込み中です…");

 try{

  const vision=await FilesetResolver.forVisionTasks(

   "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision/wasm"

  );

  landmarker=await FaceLandmarker.createFromOptions(

   vision,

   {

    baseOptions:{

     modelAssetPath:

      "https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task",

     delegate:"GPU"

    },

    runningMode:"VIDEO",

    numFaces:1,

    minFaceDetectionConfidence:0.5,

    minFacePresenceConfidence:0.5,

    minTrackingConfidence:0.5

   }

  );

  aiStatus("AI顔認識の準備完了！");

  status("AI顔認識が使用できます。動画を再生してください。");

 }catch(e){

  console.error(e);

  aiStatus("読み込み失敗："+e.message);

  status("AI読み込みに失敗しました。通信環境を確認してください。");

 }finally{

  $("loadAI").disabled=false;

 }

}

function detectFace(now){

 if(!landmarker || !autoTrack)return;

 if(video.readyState<2)return;

 if(video.currentTime===lastVideoTime)return;

 if(now-lastDetect<66)return;

 lastDetect=now;

 lastVideoTime=video.currentTime;

 try{

  const result=landmarker.detectForVideo(video,now);

  const landmarks=result.faceLandmarks?.[0];

  if(!landmarks){

   detected=null;

   return;

  }

  let minX=1,minY=1,maxX=0,maxY=0;

  for(const p of landmarks){

   minX=Math.min(minX,p.x);

   minY=Math.min(minY,p.y);

   maxX=Math.max(maxX,p.x);

   maxY=Math.max(maxY,p.y);

  }

  const leftEye=landmarks[33];

  const rightEye=landmarks[263];

  const angle=Math.atan2(

   rightEye.y-leftEye.y,

   rightEye.x-leftEye.x

  );

  const cx=(minX+maxX)/2;

  const cy=(minY+maxY)/2;

  const width=maxX-minX;

  const height=maxY-minY;

  const target={

   x:cx,

   y:cy,

   w:width,

   h:height,

   angle

  };

  if(!smooth){

   smooth={...target};

  }else{

   const k=0.38;

   smooth.x+=(target.x-smooth.x)*k;

   smooth.y+=(target.y-smooth.y)*k;

   smooth.w+=(target.w-smooth.w)*k;

   smooth.h+=(target.h-smooth.h)*k;

   let diff=target.angle-smooth.angle;

   while(diff>Math.PI)diff-=Math.PI*2;

   while(diff< -Math.PI)diff+=Math.PI*2;

   smooth.angle+=diff*k;

  }

  detected=smooth;

 }catch(e){

  console.warn("顔検出エラー",e);

 }

}

function draw(){

 const w=canvas.width;

 const h=canvas.height;

 ctx.clearRect(0,0,w,h);

 ctx.fillStyle="#080b10";

 ctx.fillRect(0,0,w,h);

 if(video.readyState>=2){

  const layout=getVideoLayout();

  ctx.drawImage(

   video,

   layout.x,

   layout.y,

   layout.w,

   layout.h

  );

  detectFace(performance.now());

  if(showFace && face.complete && face.naturalWidth){

   let cx=w/2;

   let cy=h/2;

   let fw=150;

   let fh=180;

   let angle=0;

   if(autoTrack && detected){

    cx=layout.x+detected.x*video.videoWidth*layout.scale;

    cy=layout.y+detected.y*video.videoHeight*layout.scale;

    fw=detected.w*video.videoWidth*layout.scale*1.2;

    fh=detected.h*video.videoHeight*layout.scale*1.2;

    angle=detected.angle;

   }

   cx+=Number($("x").value);

   cy+=Number($("y").value);

   const factor=Number($("size").value)/100;

   fw*=factor;

   fh*=factor;

   angle+=Number($("rot").value)*Math.PI/180;

   ctx.save();

   ctx.globalAlpha=Number($("alpha").value)/100;

   ctx.translate(cx,cy);

   ctx.rotate(angle);

   ctx.beginPath();

   ctx.ellipse(0,0,fw/2,fh/2,0,0,Math.PI*2);

   ctx.clip();

   const scale=Math.max(

    fw/face.naturalWidth,

    fh/face.naturalHeight

   );

   const dw=face.naturalWidth*scale;

   const dh=face.naturalHeight*scale;

   ctx.drawImage(

    face,

    -dw/2,

    -dh/2,

    dw,

    dh

   );

   ctx.restore();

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

$("faceFile").onchange=e=>{

 const file=e.target.files[0];

 if(!file)return;

 if(faceURL)URL.revokeObjectURL(faceURL);

 faceURL=URL.createObjectURL(file);

 face.src=faceURL;

 status("顔写真を読み込みました。");

};

$("play").onclick=()=>{

 if(!video.src){

  status("先に動画を選択してください。");

  return;

 }

 if(video.paused){

  video.play().catch(e=>status("再生エラー："+e.message));

 }else{

  video.pause();

 }

};

$("toggle").onclick=()=>{

 showFace=!showFace;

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

$("export").onclick=async()=>{

 if(!video.src){

  status("動画を選択してください。");

  return;

 }

 if(!face.src){

  status("顔写真を選択してください。");

  return;

 }

 if(!canvas.captureStream || !window.MediaRecorder){

  status("このブラウザは動画書き出しに対応していません。");

  return;

 }

 try{

  video.pause();

  video.currentTime=0;

  await new Promise(resolve=>{

   if(video.readyState>=2)resolve();

   else video.onloadeddata=resolve;

  });

  const stream=canvas.captureStream(30);

  if(video.captureStream){

   try{

    video.captureStream().getAudioTracks().forEach(track=>{

     stream.addTrack(track);

    });

   }catch(e){

    console.warn("音声取得不可",e);

   }

  }

  const mimeTypes=[

   "video/webm;codecs=vp9",

   "video/webm;codecs=vp8",

   "video/webm"

  ];

  const mime=mimeTypes.find(t=>MediaRecorder.isTypeSupported(t));

  recorder=new MediaRecorder(

   stream,

   mime?{mimeType:mime}:{}

  );

  const chunks=[];

  recorder.ondataavailable=e=>{

   if(e.data.size)chunks.push(e.data);

  };

  recorder.onstop=()=>{

   const blob=new Blob(chunks,{

    type:recorder.mimeType||"video/webm"

   });

   const url=URL.createObjectURL(blob);

   const a=document.createElement("a");

   a.href=url;

   a.download="face-overlay-auto.webm";

   a.click();

   setTimeout(()=>URL.revokeObjectURL(url),30000);

   stream.getTracks().forEach(t=>t.stop());

   status("動画の書き出しが完了しました！");

  };

  video.onended=()=>{

   if(recorder && recorder.state!=="inactive"){

    recorder.stop();

   }

  };

  await video.play();

  recorder.start();

  status("録画中…動画が終了すると自動保存します。");

 }catch(e){

  console.error(e);

  status("書き出しエラー："+e.message);

 }

};

draw();

updateLabels();

</script>

</body>

</html>
