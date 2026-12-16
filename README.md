/* ===== language ===== */
const T={
ar:{nameTitle:'أهلاً بيك في موقع Elsisyy',nameSub:'اكتب اسمك عشان تدخل',namePh:'اسمك هنا',enter:'دخول',
nLive:'البث',nAbout:'المعلومات',nMusic:'الأغنية',nSocial:'الحسابات',playsOn:'يلعب على سيرفر',watchKick:'شاهد على Kick',joinDc:'انضم للديسكورد',
secLive:'البث المباشر',secAbout:'معلومات الاستريمر',secMusic:'أغنية الموقع',secSocial:'تابعني على',
bChk:'جاري التحقق...',bOn:'LIVE الآن',bOff:'غير متصل حالياً',bUnk:'البث',
lName:'اسم الاستريمر',lReal:'الاسم الحقيقي',lLoc:'مكان الإقامة',lField:'المجال',lGame:'اللعبة الأساسية',lSrv:'سيرفر اللعب',
vReal:'عبد الرحمن عمرو',vLoc:'الإسكندرية – مصر',vbSmall:'السيرفر الأساسي',dcSub:'انضم للسيرفر',
nowPlaying:'يتم التشغيل الآن',joinSrv:'انضم للسيرفر',songFail:'يوتيوب بيمنع تشغيل الأغنية لما الصفحة تتفتح من الملف مباشرة. ارفع الموقع على استضافة وهتشتغل.',openYtBtn:'افتح الأغنية على يوتيوب',openYt:'لو الأغنية مش شغالة افتحها على يوتيوب',welcome:['أهلاً يا ',' 👋'],btn:'EN'},
en:{nameTitle:"Welcome to Elsisyy's website",nameSub:'Enter your name to continue',namePh:'Your name',enter:'Enter',
nLive:'Live',nAbout:'About',nMusic:'Music',nSocial:'Socials',playsOn:'Plays on server',watchKick:'Watch on Kick',joinDc:'Join Discord',
secLive:'Live Stream',secAbout:'Streamer Info',secMusic:'Site Song',secSocial:'Follow me on',
bChk:'Checking...',bOn:'LIVE NOW',bOff:'Offline',bUnk:'Stream',
lName:'Streamer name',lReal:'Real name',lLoc:'Location',lField:'Field',lGame:'Main game',lSrv:'Game server',
vReal:'Abdelrahman Amr',vLoc:'Alexandria – Egypt',vbSmall:'Main server',dcSub:'Join the server',
nowPlaying:'NOW PLAYING',joinSrv:'Join the server',songFail:'YouTube blocks playback when the page is opened directly from a file. Host the site online and it will work.',openYtBtn:'Open song on YouTube',openYt:"If the song doesn't play, open it on YouTube",welcome:['Welcome, ',' 👋'],btn:'عربي'}
};
let lang='ar',userName='',badgeKey='bChk';
try{const s=localStorage.getItem('lang');if(s==='en'||s==='ar')lang=s}catch(e){}
function renderWelcome(){
  const w=document.getElementById('welcome');w.textContent='';
  if(!userName)return;
  w.append(T[lang].welcome[0]);const b=document.createElement('b');b.textContent=userName;w.append(b);w.append(T[lang].welcome[1]);
}
function applyLang(){
  const d=T[lang];
  document.documentElement.lang=lang;document.documentElement.dir=lang==='ar'?'rtl':'ltr';
  document.querySelectorAll('[data-i]').forEach(e=>{e.textContent=d[e.dataset.i]});
  document.getElementById('nameIn').placeholder=d.namePh;
  document.querySelectorAll('.langbtn').forEach(b=>b.textContent=d.btn);
  document.getElementById('badge').textContent=d[badgeKey];
  renderWelcome();
}
document.querySelectorAll('.langbtn').forEach(b=>b.addEventListener('click',()=>{
  lang=lang==='ar'?'en':'ar';try{localStorage.setItem('lang',lang)}catch(e){}applyLang();
}));

/* ===== sounds ===== */
let ac;
function beep(f,v){
  try{
    ac=ac||new (window.AudioContext||window.webkitAudioContext)();
    if(ac.state==='suspended')ac.resume();
    const o=ac.createOscillator(),g=ac.createGain();
    o.type='square';o.frequency.value=f||660;
    g.gain.setValueAtTime(v||.1,ac.currentTime);
    g.gain.exponentialRampToValueAtTime(.001,ac.currentTime+.15);
    o.frequency.exponentialRampToValueAtTime((f||660)*1.6,ac.currentTime+.1);
    o.connect(g);g.connect(ac.destination);o.start();o.stop(ac.currentTime+.15);
  }catch(e){}
}
document.addEventListener('pointerdown',e=>{beep(e.target.closest('a,button,.btn,.soc,.tile,.vbanner')?760:520)});
let lastH=0;
document.addEventListener('mouseover',e=>{
  const el=e.target.closest('a,button,.btn,.soc,.tile'),n=Date.now();
  if(el&&n-lastH>120&&!el.contains(e.relatedTarget)){lastH=n;beep(1100,.025)}
});

/* ===== mouse glow ===== */
const glow=document.getElementById('glow');
function mv(x,y){glow.style.left=x+'px';glow.style.top=y+'px'}
document.addEventListener('mousemove',e=>mv(e.clientX,e.clientY));
document.addEventListener('touchmove',e=>mv(e.touches[0].clientX,e.touches[0].clientY),{passive:true});

/* ===== loader ===== */
applyLang();
let p=0;const fill=document.getElementById('fill'),pct=document.getElementById('pct');
const t=setInterval(()=>{
  p+=Math.random()*9+2;
  if(p>=100){p=100;clearInterval(t);
    setTimeout(()=>{const l=document.getElementById('loader');l.style.opacity=0;
      setTimeout(()=>{l.style.display='none';document.getElementById('nameScreen').style.display='flex';document.getElementById('nameIn').focus()},600)},300);}
  fill.style.width=p+'%';pct.textContent='LOADING '+Math.floor(p)+'%';
},120);

/* ===== enter ===== */
function enterSite(){
  const v=document.getElementById('nameIn').value.trim();
  if(!v){beep(200);document.getElementById('nameIn').focus();return}
  userName=v;renderWelcome();
  const n=document.getElementById('nameScreen');n.style.opacity=0;
  setTimeout(()=>{n.style.display='none';document.getElementById('site').style.display='block';document.getElementById('fab').style.display='flex';checkLive()},500);
  startSong();
}
document.getElementById('enter').addEventListener('click',enterSite);
document.getElementById('nameIn').addEventListener('keydown',e=>{if(e.key==='Enter'){beep(660);enterSite()}});

/* ===== live status ===== */
function setBadge(k){badgeKey=k;const b=document.getElementById('badge');b.textContent=T[lang][k];b.classList.toggle('on',k==='bOn')}
async function checkLive(){
  try{const r=await fetch('https://kick.com/api/v2/channels/elsisyy');const d=await r.json();setBadge(d&&d.livestream?'bOn':'bOff')}
  catch(e){setBadge('bUnk')}
}
setBadge('bChk');
setInterval(()=>{if(document.getElementById('site').style.display==='block')checkLive()},60000);

/* ===== music player (YouTube) ===== */
const VID='Nq4Zz8jtwJ8';
let yt=null,ytReady=false,wantPlay=false,loopOn=false,dragging=false;
const $=id=>document.getElementById(id);
const fmt=s=>{s=Math.max(0,Math.floor(s||0));return Math.floor(s/60)+':'+String(s%60).padStart(2,'0')};
function setIcons(playing){
  $('playi').setAttribute('href',playing?'#i-pause':'#i-play');
  $('fabi').setAttribute('href',playing?'#i-pause':'#i-play');
  $('fab').classList.toggle('play',playing);
  document.querySelector('.music').classList.toggle('playing',playing);
}
if(location.protocol==='file:')setTimeout(()=>$('mnote').classList.add('show'),300);
window.onYouTubeIframeAPIReady=function(){
  const pv={controls:0,rel:0,modestbranding:1,playsinline:1,disablekb:1,iv_load_policy:3,enablejsapi:1};
  if(location.protocol.startsWith('http'))pv.origin=location.origin;
  yt=new YT.Player('ytp',{videoId:VID,width:'100%',height:'100%',playerVars:pv,events:{
    onReady:()=>{ytReady=true;yt.setVolume(+$('volr').value);if(wantPlay)yt.playVideo()},
    onStateChange:e=>{
      setIcons(e.data===1);
      if(e.data===0&&loopOn){yt.seekTo(0);yt.playVideo()}
    },
    onError:()=>{$('mnote').classList.add('show');$('ylink').style.color='var(--g)';$('ylink').style.fontWeight='700'}
  }});
};
function startSong(){if(ytReady)yt.playVideo();else wantPlay=true}
function toggle(){
  if(!ytReady){wantPlay=true;return}
  yt.getPlayerState()===1?yt.pauseVideo():yt.playVideo();
}
$('bPlay').addEventListener('click',toggle);
$('fab').addEventListener('click',toggle);
$('bRestart').addEventListener('click',()=>{if(ytReady){yt.seekTo(0,true);yt.playVideo()}});
$('bLoop').addEventListener('click',()=>{loopOn=!loopOn;$('bLoop').classList.toggle('on',loopOn)});
$('bMute').addEventListener('click',()=>{
  if(!ytReady)return;
  if(yt.isMuted()){yt.unMute();$('mutei').setAttribute('href','#i-vol')}
  else{yt.mute();$('mutei').setAttribute('href','#i-mute')}
});
$('volr').addEventListener('input',e=>{
  const v=+e.target.value;$('vnum').textContent=v;
  if(ytReady){yt.setVolume(v);if(v>0&&yt.isMuted()){yt.unMute()}$('mutei').setAttribute('href',v===0?'#i-mute':'#i-vol')}
});
const seek=$('seek');
seek.addEventListener('input',()=>{dragging=true;$('tcur').textContent=fmt(seek.value)});
seek.addEventListener('change',()=>{if(ytReady)yt.seekTo(+seek.value,true);dragging=false});
setInterval(()=>{
  if(!ytReady||dragging)return;
  try{
    const d=yt.getDuration(),c=yt.getCurrentTime();
    if(d){seek.max=Math.floor(d);$('tdur').textContent=fmt(d)}
    seek.value=Math.floor(c);$('tcur').textContent=fmt(c);
  }catch(e){}
},500);

/* ===== effects ===== */
const RM=window.matchMedia('(prefers-reduced-motion: reduce)').matches;
const cv=document.getElementById('fx'),cx=cv.getContext('2d');
let W=0,H=0,embers=[],sparks=[];
function fxSize(){W=cv.width=innerWidth;H=cv.height=innerHeight;
  const n=Math.min(70,Math.floor(W/18));embers=[];
  for(let i=0;i<n;i++)embers.push(mkEmber(true));}
function mkEmber(init){return{x:Math.random()*W,y:init?Math.random()*H:H+10,r:Math.random()*2.2+.6,vy:Math.random()*.7+.25,vx:(Math.random()-.5)*.35,a:Math.random()*.6+.2,ph:Math.random()*6.28}}
function burst(x,y,n,sp){for(let i=0;i<n;i++){const a=Math.random()*6.28,v=Math.random()*sp+1;sparks.push({x,y,vx:Math.cos(a)*v,vy:Math.sin(a)*v,r:Math.random()*2.2+.8,l:1})}}
function frame(){
  if(document.hidden){requestAnimationFrame(frame);return}
  cx.clearRect(0,0,W,H);
  for(const e of embers){
    e.y-=e.vy;e.ph+=.02;e.x+=e.vx+Math.sin(e.ph)*.3;
    if(e.y<-10){Object.assign(e,mkEmber(false))}
    cx.beginPath();cx.fillStyle='rgba(255,'+(60+Math.floor(e.a*60))+',70,'+e.a+')';cx.arc(e.x,e.y,e.r,0,6.28);cx.fill();
  }
  for(let i=sparks.length-1;i>=0;i--){
    const p=sparks[i];p.x+=p.vx;p.y+=p.vy;p.vy+=.08;p.vx*=.98;p.l-=.02;
    if(p.l<=0){sparks.splice(i,1);continue}
    cx.beginPath();cx.fillStyle='rgba(255,70,90,'+p.l+')';cx.arc(p.x,p.y,p.r*p.l+.3,0,6.28);cx.fill();
  }
  requestAnimationFrame(frame);
}
if(!RM){fxSize();addEventListener('resize',fxSize);requestAnimationFrame(frame);
  let lt=0;
  document.addEventListener('mousemove',e=>{const n=Date.now();if(n-lt>35){lt=n;burst(e.clientX,e.clientY,1,.8)}});
  document.addEventListener('pointerdown',e=>burst(e.clientX,e.clientY,16,5));
}

/* scroll progress */
const sp=document.getElementById('sp');
addEventListener('scroll',()=>{const h=document.documentElement.scrollHeight-innerHeight;sp.style.width=(h>0?scrollY/h*100:0)+'%'},{passive:true});

/* ripple */
document.addEventListener('pointerdown',e=>{
  const b=e.target.closest('button,.btn');if(!b)return;
  const r=b.getBoundingClientRect(),d=Math.max(r.width,r.height),sp2=document.createElement('span');
  sp2.className='ripple';sp2.style.width=sp2.style.height=d+'px';
  sp2.style.left=(e.clientX-r.left-d/2)+'px';sp2.style.top=(e.clientY-r.top-d/2)+'px';
  b.appendChild(sp2);setTimeout(()=>sp2.remove(),650);
});

/* reveal on scroll */
const io=new IntersectionObserver(es=>{es.forEach(en=>{
  if(en.isIntersecting){const el=en.target;io.unobserve(el);
    el.style.transitionDelay=(el._d||0)+'ms';el.classList.add('in');
    setTimeout(()=>{el.classList.remove('rv','in');el.style.transitionDelay=''},900+(el._d||0));}
})},{threshold:.12});
document.querySelectorAll('.sh,.player,.tile,.vbanner,.music,.soc').forEach(el=>{
  const sib=[...el.parentElement.children].indexOf(el);el._d=el.matches('.tile,.soc')?sib*90:0;
  el.classList.add('rv');io.observe(el);
});

/* 3D tilt */
document.querySelectorAll('.tile,.soc,.vbanner').forEach(el=>{
  el.addEventListener('pointermove',e=>{
    if(e.pointerType!=='mouse'||el.classList.contains('rv'))return;
    const r=el.getBoundingClientRect(),x=(e.clientX-r.left)/r.width-.5,y=(e.clientY-r.top)/r.height-.5;
    el.style.transition='transform .08s';
    el.style.transform='perspective(700px) rotateX('+(-y*10)+'deg) rotateY('+(x*10)+'deg) translateY(-4px)';
  });
  el.addEventListener('pointerleave',()=>{el.style.transition='';el.style.transform=''});
});

/* typewriter */
(function(){
  const words=['GAMER','STREAMER','FIVEM PLAYER','VISION RP'],tw=document.getElementById('tw');
  let w=0,c=0,del=false;
  function step(){
    const word=words[w];
    tw.textContent=word.slice(0,c);
    if(!del&&c===word.length){del=true;return setTimeout(step,1400)}
    if(del&&c===0){del=false;w=(w+1)%words.length}
    c+=del?-1:1;setTimeout(step,del?45:95);
  }
  step();
})();
