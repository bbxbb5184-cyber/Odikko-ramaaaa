<!DOCTYPE html>
<html lang="ml"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover,user-scalable=no">
<title>Odikko Rama</title>
<meta name="claude:search" content="Odikko Rama is a colourful side-scrolling endless runner with Malayalam subtitles. Rama jumps, slides and dodges through ten levels while chasers run after him, using touch or keyboard controls.">
<style>
*{box-sizing:border-box;margin:0;user-select:none;-webkit-tap-highlight-color:transparent}
body{overflow:hidden;background:#12356b;font-family:'Noto Sans Malayalam',system-ui,sans-serif;color:#2a1608;touch-action:none}
canvas#c{position:fixed;inset:0;width:100%;height:100%}
button{font:900 17px system-ui;background:#ffd21f;border:0;border-radius:12px;padding:12px 18px;color:#2a1608}
button:active{opacity:.7}
.scr{position:fixed;inset:0;display:none;flex-direction:column;align-items:center;gap:14px;padding:24px 16px;overflow:auto;touch-action:pan-y;background:rgba(18,53,107,.88);color:#fff;justify-content:safe center}
.scr.on{display:flex}
#menu{background:rgba(18,53,107,.45)}
h1{font:italic 900 clamp(44px,13vmin,90px)/.9 Impact,system-ui;color:#ffd21f;text-shadow:3px 3px 0 #2a1608;text-align:center;margin-bottom:12px}
.scr button{min-width:220px;flex:none}
p{max-width:520px;line-height:1.6;text-align:center}
label{display:flex;gap:10px;align-items:center;justify-content:space-between;width:min(320px,90vw)}
#grid,#grid2{display:flex;flex-wrap:wrap;gap:8px;justify-content:center}
#grid figure,#grid2 figure{background:#bfe4ff;color:#2a1608;border-radius:12px;width:110px;text-align:center;font-size:12px;padding:4px}
.pad{position:fixed;bottom:calc(14px + env(safe-area-inset-bottom));display:none;gap:10px}
.pad button{width:66px;height:66px;padding:0;font-size:15px;opacity:.85}
#L{left:12px}#R{right:12px}
#pb{position:fixed;right:10px;top:calc(8px + env(safe-area-inset-top));display:none;padding:8px 14px}
body.play .pad{display:flex}body.play #pb{display:block}
#menu{background:linear-gradient(rgba(18,53,107,.1),rgba(18,53,107,.92) 70%)}
#menu.on{display:grid;grid-template-columns:repeat(2,minmax(0,160px));justify-content:center;align-content:safe center}
#menu h1,#menu p,#menu [data-a=play],#menu [data-a=cont]{grid-column:1/-1}
#menu p{font-weight:900;background:rgba(0,0,0,.35);border-radius:99px;padding:4px 12px;justify-self:center}
#menu button{min-width:0;border-radius:20px;font-size:14px;padding:14px 6px;background:linear-gradient(#fff,#d6e8ff);box-shadow:0 4px 0 rgba(0,0,0,.35)}
#menu [data-a=play]{font-size:28px;background:linear-gradient(#ffe866,#ffa600)}
#menu [data-a=cont]{background:linear-gradient(#b9f27c,#5cbf3a)}
#pw{position:fixed;left:0;right:0;bottom:calc(10px + env(safe-area-inset-bottom));display:none;justify-content:center;gap:8px;pointer-events:none}
body.play #pw{display:flex}#pw button{pointer-events:auto;font-size:13px;padding:7px 12px;border-radius:99px;color:#fff;background:linear-gradient(rgba(45,75,140,.85),rgba(15,28,60,.85));border:1.5px solid rgba(255,215,80,.9);box-shadow:0 3px 8px rgba(0,0,0,.35)}#pw button:active{transform:scale(.92)}
#hitb{position:fixed;right:10px;top:48%;display:none;font-size:14px;padding:12px;border-radius:99px;background:#ff5a36;color:#fff;border:2px solid #ffe066}
body.play #hitb.ready{display:block;animation:pulse .6s infinite alternate}@keyframes pulse{to{transform:scale(1.18)}}
</style></head><body>
<canvas id="c"></canvas>
<div id="pw"></div>
<button id="hitb">🏏 HIT</button>
<button id="pb" aria-label="Pause">II</button>
<div class="scr on" id="menu"><h1>ODIKKO<br>RAMA</h1><p id="stat"></p><button data-a="cont" id="cont">⏩ CONTINUE</button><button data-a="play">▶ PLAY</button><button data-a="board">🏆 LEADERS</button><button data-a="shop">🛒 SHOP</button><button data-a="settings">⚙️ SETTINGS</button><button data-a="how">ℹ️ INFO</button></div>
<div class="scr" id="shop"><h2>Shop</h2><p id="wal"></p><div id="items" style="display:flex;flex-direction:column;gap:12px"></div><button data-a="menu">BACK</button></div>
<div class="scr" id="board"><h2>Leaderboard</h2><div style="display:flex;gap:8px"><button id="ts" style="min-width:0">⭐ Most score</button><button id="tc" style="min-width:0">🪙 Most coins</button></div><p id="bmsg"></p><ol id="rank" style="width:min(320px,90vw);line-height:2"></ol><button data-a="menu">BACK</button></div>
<div class="scr" id="chars"><h2>Characters</h2><div id="grid"></div><button data-a="menu">BACK</button></div>
<div class="scr" id="settings"><h2>Settings</h2><button id="mood"></button>
<label>Music<input type="range" id="vm" max="1" step=".05"></label>
<label>Sound effects<input type="range" id="vs" max="1" step=".05"></label>
<label>Dialogue<input type="range" id="vv" max="1" step=".05"></label>
<p>Choose your licensed MP3 clips (run1.mp3, jump1.mp3, police1.mp3 and so on). Choose them again after reopening the game.</p>
<input type="file" id="files" accept="audio/*" multiple><p id="fc"></p><button data-a="menu">BACK</button></div>
<div class="scr" id="how"><h2>Info</h2><h3>Characters</h3><div id="grid2"></div><p>Now in the game: tap to jump, new obstacles, a power-up look, new voices, music and a coin shop. Coins you collect are saved for the shop. To use an item, tap its button at the bottom of the screen while playing.</p><p><b>Tap the screen</b> to jump. Tap twice for a double jump.<br>Keyboard: Space or up arrow; P to pause.</p><p>Each hit brings the chaser closer. The third hit gets you caught. Pass all 10 levels (250 m each) to escape, then keep running.<br>🛡️ blocks one hit, 🧲 pulls coins, ⚡ makes you fast and unstoppable.</p><button data-a="menu">BACK</button></div>
<div class="scr" id="pause"><h2>Paused</h2><button data-a="resume">RESUME</button><button data-a="play">RESTART</button><button data-a="menu">MAIN MENU</button></div>
<div class="scr" id="over"><h2>പിടിച്ചേ! Caught!</h2><p id="res"></p><button data-a="play">PLAY AGAIN</button><button data-a="menu">MAIN MENU</button></div>
<script>
"use strict";
const $=id=>document.getElementById(id),cv=$('c'),x=cv.getContext('2d'),R=Math.random,pick=a=>a[R()*a.length|0];
const store={get(k,d){try{const v=localStorage.getItem(k);return v===null?d:+v}catch(e){return d}},set(k,v){try{localStorage.setItem(k,v)}catch(e){}}};
/* name, shirt, lower, skin, extra */
const C={rama:['Rama','#fff','#181820','#f0b58a','jacket'],
pap:['Pappachan (festival)','#f7f2e0','#e09a1c','#c98a62','turban'],
kut:['Kuttappan (conductor)','#b89b62','#8a7444','#b97b55','cap'],
sha:['Shashankan (shop)','#43a84a','#3563a8','#a96c48','apron'],
cli:['Clicks Babu (photo)','#8a3fc0','#333','#d49a70','camera'],
tte:['Unnithan TTE','#222a44','#eee','#c48a60','glasses'],
grd:['Forest Guard','#4d6b2f','#3a4a22','#a56b47','hat'],
idi:['Idivettu Johny (mass)','#c4261d','#f4f4f4','#b97b55','shades'],
gam:['Gambheeran Sir (director)','#e8e8ee','#5a5a66','#cf9468','scarf'],
pol:['SI Thomas (police)','#b59a5b','#a08647','#b97b55','police']};
/* name, chaser, sky, ground, scenery, low obstacles, high label, vehicle, falling, root note, event */
const LV=[
['Kerala village','pap','#8fd8ff','#5aa84a','🌴🛖🌴🐘','🐄🥥🪣','തോരണം','🚲','🥥','262','Coconuts falling!'],
['Town road','kut','#b8d4ee','#555b66','🏢🏪🌳🚏','🚧🛢️🐕','BOARD','🚌','📦','294','Traffic rush!'],
['Market','sha','#ffd9a0','#b5835a','🏪⛱️🏬🧺','🍌🧺🎃','തുണി','🛺','🍅','330','Tomato rain!'],
['Wedding','cli','#ffc6dc','#b8324f','💐🎪🌸🎊','🎂🪑🎁','പൂമാല','🚗','💐','349','Camera flash!'],
['Railway station','tte','#c9d2da','#77706a','🚉🚃🕰️🚃','🧳📦🛢️','SIGNAL','🚂','🧳','220','Train coming!'],
['Jungle','grd','#9fdcb0','#3d6b2a','🌳🌲🌿🐒','🪨🪵🐍','വള്ളി','🐗','🥭','196','Wild boar charge!'],
['Football stadium','idi','#7fb8ff','#2f9b45','🏟️🚩🥅📣','⚽🚧🥤','BANNER','🚜','⚽','392','Fans throwing balls!'],
['Film set','gam','#3b2f63','#6d5a48','🎬🎥💡🎪','🎥📦🪜','BOOM MIC','🚐','💡','277','Lights falling!'],
['City night','pol','#142450','#30333d','🏙️🏢🌃🏦','🚧🗑️🛑','BARRIER','🚓','📰','247','Police alert!'],
['Final escape','pap','#ff8a4c','#7a3b2e','🌋🌴🏚️🌪️','🪨🛢️🔥','ROPE','🚒','🥥','165','Everyone is back!']];
const T={start:['എന്റെ കുട്ടാ, എവിടെന്നൊക്കെ അടി വരുന്നു!'],run:['ഓടിക്കോ രാമാ!'],jump:['ഹോപ്പ്!','ആകാശം തൊട്ടേ!'],fall:['അയ്യോ എന്റെ നടു!','തീർന്നു മോനേ!'],chase:['എടാ നിൽക്കെടാ!','പിടിയെടാ അവനെ!'],coin:['കാശ് കിട്ടി!','ലോട്ടറി അടിച്ചു!'],near:['ഹമ്മോ, രക്ഷപ്പെട്ടു!','ജസ്റ്റ് മിസ്സ്!'],police:['പോലീസ് വരുന്നേ!','വണ്ടി വിട്ടോ!'],boss:['ദേ വലിയ ആള് വന്നു!','ഇനി കളി മാറും!'],win:['രക്ഷപ്പെട്ടേ!','രാമൻ സൂപ്പറാ!'],over:['കാവടി കളിച്ചു പോയ ആളാ!']};
/* shop */
let wallet=store.get('or_coins',0);
const SHOP={life:['❤️ Extra life',50],shield:['🛡️ Strength',30],boost:['⚡ Speed',30],magnet:['🧲 Magnet',20]},owned=k=>store.get('or_i_'+k,0);
function renderShop(){
 $('wal').textContent='🪙 '+wallet+' coins';$('items').textContent='';
 for(const k in SHOP){const [n,c]=SHOP[k],b=document.createElement('button');b.textContent=n+': '+c+' coins (have '+owned(k)+')';b.style.opacity=wallet<c?.5:1;
  b.onclick=()=>{if(wallet<c)return;wallet-=c;store.set('or_coins',wallet);store.set('or_i_'+k,owned(k)+1);audioOn();sfx(900,.2,'square',1500);renderShop()};$('items').append(b)}
}
function powers(){
 const d=$('pw');d.textContent='';
 for(const k in SHOP){const n=owned(k);if(n<1)continue;const b=document.createElement('button');b.textContent=SHOP[k][0].split(' ')[0]+' × '+n;b.setAttribute('aria-label',SHOP[k][0]);b.onpointerdown=e=>{e.preventDefault();usePower(k)};d.append(b)}
}
function usePower(k){
 if(state!='play'||owned(k)<1)return;
 if(k=='life'){if(lives>=4)return;lives++}else if(k=='shield')shield=10;else if(k=='boost')boost=5;else magnet=10;
 store.set('or_i_'+k,owned(k)-1);sfx(600,.3,'triangle',1500);powers();
}
/* saved game */
function loadSave(){try{return JSON.parse(localStorage.getItem('or_save'))}catch(e){return null}}
function saveGame(){if(state=='play'||state=='pause')try{localStorage.setItem('or_save',JSON.stringify({dist,coins,lives}))}catch(e){}}
function clearSave(){try{localStorage.removeItem('or_save')}catch(e){}}
function contBtn(){$('stat').textContent='⭐ Best '+store.get('or_best',0)+'   🪙 '+store.get('or_coins',0);$('cont').style.display=loadSave()?'':'none'}
/* leaderboard: one entry per signed-in person */
let db,user;
const cloud=(async()=>{try{if(window.claude&&claude.use)[db,user]=await Promise.all([claude.use('db'),claude.use('user')])}catch(e){}})();
async function submit(){
 await cloud;const score=store.get('or_best',0),coins=store.get('or_bc',0);if(!db||!user||!(score>0))return;
 try{const id=await user.id();if(!id)return;const ref=db.doc('scores/'+id),n=await ref.get(),o=n.exists?n.data():{},v={score:Math.max(score,+o.score||0),coins:Math.max(coins,+o.coins||0)};
  if(v.score!==o.score||v.coins!==o.coins)await ref.set(v)}catch(e){}
}
async function board(by='score'){
 show('board');const msg=$('bmsg'),list=$('rank');list.textContent='';msg.textContent='Loading...';
 $('ts').style.opacity=by=='score'?1:.55;$('tc').style.opacity=by=='coins'?1:.55;
 await cloud;
 const local='Your best score: '+store.get('or_best',0)+', most coins in a run: '+store.get('or_bc',0);
 if(!db||!user){msg.textContent='The online leaderboard is not available here. '+local;return}
 try{await submit();const me=await user.id(),q=await db.collection('scores').orderBy(by,'desc').limit(20).get(),ps=await user.profiles(q.docs.map(d=>d.id));
  list.textContent='';for(const d of q.docs){const li=document.createElement('li');li.textContent=((ps[d.id]&&ps[d.id].name)||'Player')+(d.id==me?' (you)':'')+': '+(+d.data()[by]||0)+(by=='coins'?' 🪙':'');list.append(li)}
  msg.textContent=q.docs.length?'':'No scores yet. Play a game!'}catch(e){msg.textContent='Could not load scores. '+local}
}
$('ts').onclick=()=>board('score');$('tc').onclick=()=>board('coins');
/* colour mood */
const MOODS=[['Normal','none'],['Bright','saturate(1.7) contrast(1.08)'],['Sunset','sepia(.45) saturate(1.6) hue-rotate(-15deg)'],['Night','brightness(.6) saturate(1.2) hue-rotate(20deg)'],['Black & white','grayscale(1)']];
let mood=store.get('or_mood',0)%MOODS.length||0;
function setMood(){cv.style.filter=MOODS[mood][1];$('mood').textContent='🎨 Colour mood: '+MOODS[mood][0]}
$('mood').onclick=()=>{mood=(mood+1)%MOODS.length;store.set('or_mood',mood);setMood()};setMood();
/* hit button: once every minute */
let playT=0,stun=0,swing=0;
$('hitb').onpointerdown=e=>{e.preventDefault();if(state!='play')return;$('hitb').classList.remove('ready');stun=10;swing=1.2;lives=Math.min(3,lives+1)>lives?lives+1:lives;sfx(500,.2,'triangle',900)};
/* audio */
const vol={m:store.get('or_m',.5),s:store.get('or_s',.7),v:store.get('or_v',1)},clips={over1:'data:audio/mpeg;base64,//uUBAAP8AAAaQAAAAgAAA0gAAABAAABpAAAACAAADSAAAAETEFNRQMACQgABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA//uUBAAP8AAAaQAAAAgAAA0gAAABAAABpAAAACAAADSAAAAETEFNRQMACQgABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA//uUBAAP8AAAaQAAAAgAAA0gAAABAAABpAAAACAAADSAAAAETEFNRQMACQgABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA//uUBAAP8AAAaQAAAAgAAA0gAAABAAABpAAAACAAADSAAAAETEFNRQMACQgABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA//uUBAAP8AAAaQAAAAgAAA0gAAABAAABpAAAACAAADSAAAAETEFNRQMACQgABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA//uUBAAP8AAAaQAAAAgAAA0gAAABAAABpAAAACAAADSAAAAETEFNRQMACQgABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA//uUBAAP8AAAaQAAAAgAAA0gAAABAAABpAAAACAAADSAAAAETEFNRQMACQgABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA//uUBAAP8AAAaQAAAAgAAA0gAAABAAABpAAAACAAADSAAAAETEFNRQMACQgABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA//uUBAAP8AAAaQAAAAgAAA0gAAABAAABpAAAACAAADSAAAAETEFNRQMACQgABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA//uUBAAP8AAAaQAAAAgAAA0gAAABAAABpAAAACAAADSAAAAETEFNRQMACQgABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA//uUBAAP8AAAaQAAAAgAAA0gAAABAAABpAAAACAAADSAAAAETEFNRQMACQgABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA//uUBAAP8AAAaQAAAAgAAA0gAAABAAABpAAAACAAADSAAAAETEFNRQMACQgABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA//uUBAAP8AAAaQAAAAgAAA0gAAABAAABpAAAACAAADSAAAAETEFNRQMACQgABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA//uUBAAP8AAAaQAAAAgAAA0gAAABAAABpAAAACAAADSAAAAETEFNRQMACQgABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA//uUBAAP8AAAaQAAAAgAAA0gAAABAAABpAAAACAAADSAAAAETEFNRQMACQgABAAAAAAAAAA
