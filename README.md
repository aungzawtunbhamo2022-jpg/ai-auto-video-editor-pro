# ai-auto-video-editor-pro
Professional AI Auto Video Editor

async function exportVideo(){
 const v=document.getElementById('video');
 const result=document.getElementById('exportStatus');
 const link=document.getElementById('downloadLink');

 if(!v.src || !v.captureStream){
  result.textContent='Video export is not supported in this browser.';
  return;
 }

 if(!window.MediaRecorder){
  result.textContent='MediaRecorder is not supported.';
  return;
 }

 const stream=v.captureStream();
 const recorder=new MediaRecorder(stream,{
  mimeType: MediaRecorder.isTypeSupported('video/webm;codecs=vp8') ?
  'video/webm;codecs=vp8' : 'video/webm',
  videoBitsPerSecond:Number(document.getElementById('quality').value)
 });

 const chunks=[];
 recorder.ondataavailable=e=>{
  if(e.data.size)chunks.push(e.data);
 };

 recorder.onstop=()=>{
  const blob=new Blob(chunks,{type:'video/webm'});
  const url=URL.createObjectURL(blob);
  link.href=url;
  link.style.display='block';
  result.textContent='Export finished! Download below.';
 };

 recorder.start();
 v.currentTime=0;
 await v.play();
 result.textContent='Recording video...';

 v.onended=()=>recorder.stop();
}
