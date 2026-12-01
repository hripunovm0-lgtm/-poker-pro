
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>POKER PRO</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#08150f;color:white;font-family:Arial,sans-serif;padding:12px}
.container{max-width:750px;margin:auto}
header{text-align:center;padding:15px}
h1{font-size:34px;color:#e5c46b;margin:5px}
header p{color:#9eae9f}
.panel{background:#14271c;border:1px solid #31533b;border-radius:15px;padding:16px;margin-bottom:15px}
h2{font-size:17px;color:#e5c46b;margin:0 0 14px}
.slots{display:flex;gap:9px;flex-wrap:wrap;margin-bottom:13px}
.slot{width:53px;height:74px;border:1px dashed #66806c;border-radius:8px;background:#0b1c12;color:#718475;font-size:23px;display:flex;align-items:center;justify-content:center;position:relative}
.slot.filled{background:white;color:#111;border:0}
.slot.red{color:#d52222}
.slot button{position:absolute;top:-7px;right:-7px;background:#a83232;color:white;border:0;border-radius:50%;width:20px;height:20px;font-size:14px;padding:0}
.addbtn{background:#304c37;color:white;border:1px solid #69806a;border-radius:8px;padding:12px 15px;font-weight:bold;font-size:14px;cursor:pointer}
.controls{display:grid;grid-template-columns:1fr 1fr;gap:12px}
label{display:block;color:#bbb;font-size:13px;margin-bottom:7px}
select{width:100%;padding:12px;border-radius:8px;background:#0b1c12;color:white;border:1px solid #48614e;font-size:16px}
.deckbox{display:none;margin-top:16px;border-top:1px solid #425a47;padding-top:15px}
.deckbox.open{display:block}
.decktitle{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px}
.closebtn{background:#593232;color:white;border:0;border-radius:6px;padding:8px 12px}
.deck{display:grid;grid-template-columns:repeat(13,1fr);gap:4px}
.card{aspect-ratio:.72;border:0;border-radius:5px;background:white;color:#111;font-size:clamp(12px,3vw,19px);font-weight:bold;display:flex;align-items:center;justify-content:center;flex-direction:column;padding:0;cursor:pointer}
.card.red{color:#d52222}
.card:disabled{opacity:.13;cursor:not-allowed}
.result{display:none;background:#14271c;border:1px solid #b69a48;border-radius:15px;padding:20px;text-align:center;margin-top:15px}
.big{font-size:55px;font-weight:bold;color:#e9c65e}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:15px}
.stat{background:#0b1c12;border-radius:9px;padding:13px 3px}
.stat b{font-size:22px;display:block;margin-bottom:5px}
.green{color:#65df91}
.yellow{color:#e9c65e}
.redtext{color:#ff7373}
.note{font-size:12px;color:#9eae9f;line-height:1.5;margin-top:15px}
#status{color:#d8b653;font-size:13px;margin-top:12px}
#message{color:#ff7777;margin-top:10px;font-size:13px}
.resetbtn{width:100%;margin-top:16px;padding:15px;background:#a83232;color:white;border:0;border-radius:9px;font-weight:bold;font-size:15px;cursor:pointer}
@media(max-width:400px){
 .panel{padding:12px}
 .deck{gap:3px}
 .slot{width:48px;height:68px}
}
</style>
</head>
<body>
<div class="container">

<header>
<h1>♠ POKER PRO</h1>
<p>Texas Hold'em · Автоматический расчёт</p>
</header>

<div class="panel">
<h2>1. ТВОИ КАРТЫ</h2>
<div class="slots" id="handSlots"></div>
<button class="addbtn" onclick="openDeck('hand')">＋ Добавить карту</button>
</div>

<div class="panel">
<h2>2. КАРТЫ НА СТОЛЕ</h2>
<div class="slots" id="boardSlots"></div>
<button class="addbtn" onclick="openDeck('board')">＋ Добавить карту на стол</button>
</div>

<div class="panel deckbox" id="picker">
<div class="decktitle">
<h2 style="margin:0">ВЫБЕРИ КАРТУ</h2>
<button class="closebtn" onclick="closeDeck()">Закрыть ✕</button>
</div>
<div class="deck" id="deck"></div>
</div>

<div class="panel">
<h2>3. НАСТРОЙКИ</h2>
<div class="controls">
<div>
<label>Количество соперников</label>
<select id="opponents">
<option value="1">1 соперник</option>
<option value="2">2 соперника</option>
<option value="3">3 соперника</option>
<option value="4">4 соперника</option>
<option value="5">5 соперников</option>
<option value="6">6 соперников</option>
<option value="7">7 соперников</option>
<option value="8">8 соперников</option>
<option value="9">9 соперников</option>
</select>
</div>
<div>
<label>Количество симуляций</label>
<select id="runs">
<option value="5000">5 000</option>
<option value="10000" selected>10 000</option>
<option value="25000">25 000</option>
<option value="50000">50 000</option>
</select>
</div>
</div>

<button class="resetbtn" onclick="resetAll()">↻ СБРОСИТЬ ВСЕ КАРТЫ</button>

<div id="status">Добавь две свои карты для начала расчёта.</div>
<div id="message"></div>
</div>

<div class="result" id="result">
<h2>ТВОИ ШАНСЫ</h2>
<div>Эквити руки</div>
<div class="big" id="equity">0%</div>
<div class="stats">
<div class="stat"><b class="green" id="win">0%</b><small>Победа</small></div>
<div class="stat"><b class="yellow" id="tie">0%</b><small>Ничья</small></div>
<div class="stat"><b class="redtext" id="lose">0%</b><small>Поражение</small></div>
</div>
<p id="verdict"></p>
<p class="note" id="details"></p>
</div>

</div>

<script>
const suits=[
 {id:'s',symbol:'♠'},
 {id:'h',symbol:'♥'},
 {id:'d',symbol:'♦'},
 {id:'c',symbol:'♣'}
];

const ranks='23456789TJQKA';
let deck=[];

for(const s of suits)
 for(const r of ranks)
  deck.push({r,s:s.id});

let hand=[];
let board=[];
let target='hand';
let timer=null;
let calculationId=0;

const $=id=>document.getElementById(id);
const red=c=>c.s==='h'||c.s==='d';
const symbol=c=>suits.find(s=>s.id===c.s).symbol;
const cardName=c=>c.r+symbol(c);

function openDeck(where){
 target=where;

 if(where==='hand'&&hand.length>=2)return;
 if(where==='board'&&board.length>=5)return;

 $('picker').classList.add('open');
 renderDeck();
}

function closeDeck(){
 $('picker').classList.remove('open');
}

function render(){
 renderSlots();
 renderDeck();
 scheduleCalculation();
}

function renderSlots(){
 $('handSlots').innerHTML='';
 $('boardSlots').innerHTML='';

 for(let i=0;i<2;i++){
  const c=hand[i];
  const el=document.createElement('div');

  el.className='slot'+(c?' filled':'')+(c&&red(c)?' red':'');
  el.textContent=c?cardName(c):'+';

  if(c){
   const remove=document.createElement('button');
   remove.textContent='×';
   remove.onclick=()=>{
    hand.splice(i,1);
    render();
   };
   el.appendChild(remove);
  }

  $('handSlots').appendChild(el);
 }

 for(let i=0;i<5;i++){
  const c=board[i];
  const el=document.createElement('div');

  el.className='slot'+(c?' filled':'')+(c&&red(c)?' red':'');
  el.textContent=c?cardName(c):'+';

  if(c){
   const remove=document.createElement('button');
   remove.textContent='×';
   remove.onclick=()=>{
    board.splice(i,1);
    render();
   };
   el.appendChild(remove);
  }

  $('boardSlots').appendChild(el);
 }
}

function renderDeck(){
 $('deck').innerHTML='';
 const used=new Set(hand.concat(board).map(c=>c.r+c.s));

 for(const c of deck){
  const btn=document.createElement('button');
  btn.className='card'+(red(c)?' red':'');
  btn.disabled=used.has(c.r+c.s);
  btn.innerHTML=c.r+'<span>'+symbol(c)+'</span>';

  btn.onclick=()=>{
   if(target==='hand'&&hand.length<2)hand.push(c);
   else if(target==='board'&&board.length<5)board.push(c);
   else return;

   render();

   if((target==='hand'&&hand.length===2)||
      (target==='board'&&board.length===5)){
    closeDeck();
   }
  };

  $('deck').appendChild(btn);
 }
}

function straightHigh(counts){
 for(let h=14;h>=5;h--){
  let ok=true;
  for(let r=h;r>h-5;r--){
   if(!counts[r]){ok=false;break}
  }
  if(ok)return h;
 }
 if(counts[14]&&counts[2]&&counts[3]&&counts[4]&&counts[5])return 5;
 return 0;
}

function evaluate(cards){
 const counts=Array(15).fill(0);
 const suitRanks={s:[],h:[],d:[],c:[]};

 for(const c of cards){
  const r=ranks.indexOf(c.r)+2;
  counts[r]++;
  suitRanks[c.s].push(r);
 }

 const encode=(cat,arr)=>{
  let n=cat;
  for(let i=0;i<5;i++)n=n*15+(arr[i]||0);
  return n;
 };

 for(const s of suits){
  const sr=suitRanks[s.id];
  if(sr.length>=5){
   const unique=Array(15).fill(false);
   sr.forEach(r=>unique[r]=true);
   const sh=straightHigh(unique);
   if(sh)return encode(8,[sh]);
  }
 }

 let quads=[],trips=[],pairs=[];

 for(let r=14;r>=2;r--){
  if(counts[r]===4)quads.push(r);
  if(counts[r]>=3)trips.push(r);
  if(counts[r]>=2)pairs.push(r);
 }

 if(quads.length){
  let k=14;
  while(k>=2&&(k===quads[0]||!counts[k]))k--;
  return encode(7,[quads[0],k]);
 }

 if(trips.length&&(pairs.length>1||trips.length>1)){
  let p=trips.length>1?trips[1]:pairs.find(x=>x!==trips[0]);
  return encode(6,[trips[0],p]);
 }

 for(const s of suits){
  const sr=suitRanks[s.id];
  if(sr.length>=5){
   sr.sort((a,b)=>b-a);
   return encode(5,sr.slice(0,5));
  }
 }

 const sh=straightHigh(counts);
 if(sh)return encode(4,[sh]);

 if(trips.length){
  let k=[];
  for(let r=14;r>=2;r--)
   if(r!==trips[0]&&counts[r])k.push(r);
  return encode(3,[trips[0],...k.slice(0,2)]);
 }

 if(pairs.length>=2){
  let k=14;
  while(k>=2&&(k===pairs[0]||k===pairs[1]||!counts[k]))k--;
  return encode(2,[pairs[0],pairs[1],k]);
 }

 if(pairs.length){
  let k=[];
  for(let r=14;r>=2;r--)
   if(r!==pairs[0]&&counts[r])k.push(r);
  return encode(1,[pairs[0],...k.slice(0,3)]);
 }

 let high=[];
 for(let r=14;r>=2;r--)
  if(counts[r])high.push(r);

 return encode(0,high.slice(0,5));
}

function simulate(id){
 const opponents=+$('opponents').value;
 const runs=+$('runs').value;
 const used=new Set(hand.concat(board).map(c=>c.r+c.s));
 const remaining=deck.filter(c=>!used.has(c.r+c.s));
 const need=opponents*2+(5-board.length);

 if(remaining.length<need)return;

 let wins=0,ties=0,losses=0,equity=0;

 for(let n=0;n<runs;n++){
  const d=remaining.slice();

  for(let i=0;i<need;i++){
   const j=i+Math.floor(Math.random()*(d.length-i));
   [d[i],d[j]]=[d[j],d[i]];
  }

  const finalBoard=board.concat(
   d.slice(opponents*2,opponents*2+5-board.length)
  );

  const hero=evaluate(hand.concat(finalBoard));
  let best=hero;
  let winnerCount=1;
  let heroWins=true;

  for(let p=0;p<opponents;p++){
   const score=evaluate([
    d[p*2],d[p*2+1],...finalBoard
   ]);

   if(score>best){
    best=score;
    winnerCount=1;
    heroWins=false;
   }else if(score===best){
    winnerCount++;
   }
  }

  if(heroWins){
   if(winnerCount===1)wins++;
   else ties++;
   equity+=1/winnerCount;
  }else{
   losses++;
  }
 }

 // Не показываем результат устаревшего расчёта
 if(id!==calculationId)return;

 const pct=x=>(x/runs*100).toFixed(2)+'%';

 $('equity').textContent=pct(equity);
 $('win').textContent=pct(wins);
 $('tie').textContent=pct(ties);
 $('lose').textContent=pct(losses);

 $('verdict').textContent=
  equity/runs>=0.65?'🔥 Очень сильная позиция!':
  equity/runs>=0.45?'♠ Неплохие шансы!':
  equity/runs>=0.25?'⚠️ Будь осторожен!':
  '🃏 Слабая позиция!';

 $('details').textContent=
  'Симуляций: '+runs.toLocaleString('ru-RU')+
  ' · Соперников: '+opponents+
  ' · Учитывается разделение банка при ничьей.';

 $('result').style.display='block';
 $('status').textContent='Расчёт обновлён автоматически ✓';
}

function scheduleCalculation(){
 clearTimeout(timer);
 const id=++calculationId;

 $('message').textContent='';

 if(hand.length!==2){
  $('result').style.display='none';
  $('status').textContent='Добавь две свои карты для начала расчёта.';
  return;
 }

 $('status').textContent='Карты обновлены. Пересчитываем...';

 timer=setTimeout(()=>{
  $('status').textContent='Идёт расчёт вероятностей...';

  setTimeout(()=>{
   try{
    simulate(id);
   }catch(e){
    if(id===calculationId){
     $('message').textContent='Ошибка расчёта: '+e.message;
     $('status').textContent='Не удалось выполнить расчёт.';
    }
   }
  },20);

 },150);
}

function resetAll(){
 clearTimeout(timer);
 calculationId++;

 hand=[];
 board=[];

 closeDeck();

 $('result').style.display='none';
 $('message').textContent='';
 $('status').textContent='Все карты сброшены. Добавь новые карты.';

 renderSlots();
 renderDeck();
}

$('opponents').onchange=scheduleCalculation;
$('runs').onchange=scheduleCalculation;

render();
</script>
</body>
</html>
