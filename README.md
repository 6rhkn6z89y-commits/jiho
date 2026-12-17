[fairy-cafe3.html](https://github.com/user-attachments/files/36487561/fairy-cafe3.html)
# jiho<!DOCTYPE html>
<html lang="ko"><head><meta charset="utf-8">
<title>동화 카페 🎄 Fairy Cafe</title>
<meta name="claude:search" content="친구들과 함께 하는 입체 동화 카페 경영 게임. 귀여운 동물 캐릭터를 조이스틱으로 움직이고, 주방에서 커피머신·시럽·허니보바로 음료를 만들고, 반죽과 감자 손질부터 빵을 굽고 식용 색소로 데코한다. 여러 손님 주문을 동시에 처리하고 2층 카페로 확장하며 정원에서 밀과 꽃을 키운다.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Jua&display=swap">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);color-scheme:light;--bg:#fff8ee;--card:#fffdf8;--ink:#5a3a2a;--mut:#9b7b68;--ac:#e0566b;--ac2:#4f9a5b;--line:#e9cfae}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){color-scheme:dark;--bg:#2a1f22;--card:#3a2b2f;--ink:#ffe9d6;--mut:#c9a995;--line:#59423f}}
:root[data-theme="dark"]{color-scheme:dark;--bg:#2a1f22;--card:#3a2b2f;--ink:#ffe9d6;--mut:#c9a995;--line:#59423f}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}html,body{margin:0;height:100%;overflow:hidden}
body{background:var(--bg);color:var(--ink);font-family:'Jua','Apple SD Gothic Neo','Malgun Gothic',sans-serif;font-size:16px;display:flex;flex-direction:column;user-select:none;-webkit-user-select:none}
button{font:inherit;color:var(--ink);background:var(--card);border:2px solid var(--line);border-radius:14px;padding:8px 12px;cursor:pointer}
button.p{background:var(--ac);border-color:var(--ac);color:#fff}button.g{background:var(--ac2);border-color:var(--ac2);color:#fff}button:disabled{opacity:.45}
input{font:inherit;width:100%;padding:10px;margin:4px 0;border:2px solid var(--line);border-radius:12px;background:var(--card);color:var(--ink);user-select:text;-webkit-user-select:text}
.row{display:flex;gap:6px;flex-wrap:wrap;align-items:center}.sp{justify-content:space-between}.mut{color:var(--mut);font-size:14px}
.card{background:var(--card);border:2px solid var(--line);border-radius:18px;padding:12px;margin:10px auto;max-width:480px}
#hud{display:flex;gap:5px;padding:5px 8px;align-items:center;flex-wrap:wrap;background:var(--card);border-bottom:2px solid var(--line)}
#ord{min-height:30px;padding:3px 8px;background:#fff3e0;color:#5a3a2a;font-size:15px;display:flex;gap:6px;flex-wrap:wrap;align-items:center;border-bottom:2px solid var(--line)}
.stat{background:var(--bg);border:2px solid var(--line);border-radius:99px;padding:1px 9px;font-size:15px}
.chip{background:#fff;border:2px solid #f0c9a0;border-radius:99px;padding:0 8px}
#wrap{flex:1;position:relative;min-height:0}canvas{width:100%;height:100%;display:block;touch-action:none}
#acts{position:absolute;left:8px;right:150px;bottom:10px;display:flex;gap:6px;flex-direction:column-reverse;align-items:flex-start}
#acts button{box-shadow:0 3px 0 #0003;font-size:15px;background:#fffdf8;color:#5a3a2a}#acts button.p{color:#fff}
#joy{position:absolute;right:12px;bottom:12px;width:128px;height:128px;border-radius:50%;background:#ffffffaa;border:3px solid #e9cfae;touch-action:none;box-shadow:0 3px 8px #0003}
#knob{position:absolute;left:36px;top:36px;width:56px;height:56px;border-radius:50%;background:radial-gradient(#fff,#f7c6d0);border:3px solid #e0566b;pointer-events:none}
#bar{display:flex;justify-content:center;gap:5px;padding:6px 6px calc(6px + env(safe-area-inset-bottom,0px));background:var(--card);border-top:2px solid var(--line);flex-wrap:wrap}
#modal{position:fixed;inset:0;background:#0006;display:flex;align-items:center;justify-content:center;z-index:9;padding:12px}
#modal>div{background:var(--card);border-radius:20px;padding:14px;max-width:480px;width:100%;max-height:80vh;overflow:auto;border:2px solid var(--line)}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(92px,1fr));gap:8px}.cell{border:2px solid var(--line);border-radius:14px;padding:6px;text-align:center}.big{font-size:30px}
#toast{position:fixed;top:calc(52px + env(safe-area-inset-top,0px));left:50%;transform:translateX(-50%);background:var(--ac2);color:#fff;border-radius:99px;padding:8px 18px;z-index:30;max-width:92vw;text-align:center}
.err{color:var(--ac);min-height:20px}
/* kitchen */
#kit{position:fixed;inset:0;z-index:20;overflow:auto;color:#5a3a2a;padding:calc(8px + env(safe-area-inset-top,0px)) 8px 20px;background:repeating-linear-gradient(90deg,#fdf3df 0 34px,#e9f1d6 34px 68px)}
#kit button{color:#5a3a2a;background:#fffdf8;border-color:#e0b98a}#kit button.p{color:#fff;background:#e0566b;border-color:#e0566b}#kit button.g{color:#fff}
.ctr{background:linear-gradient(#ffd08a,#f5a64a);border:3px solid #8a5a3a;border-radius:16px;padding:8px;margin:8px 0}
.shelf{display:grid;grid-template-columns:repeat(auto-fill,minmax(74px,1fr));gap:8px}
.it{background:#fffaf0;border:3px solid #8a5a3a;border-radius:16px;text-align:center;padding:4px 2px;font-size:13px;box-shadow:0 3px 0 #8a5a3a55;cursor:pointer;touch-action:manipulation}
.it:active{transform:translateY(2px)}.it .e{font-size:32px;line-height:40px;height:44px}.sk{animation:sk .3s}@keyframes sk{25%{transform:translateX(-6px)}75%{transform:translateX(6px)}}
.wk{display:inline-block;border:3px solid #8a5a3a;border-radius:14px;background:#fffaf0;padding:2px 6px;margin:2px;text-align:center;font-size:12px}.wk.on{border-color:#e0566b;background:#ffe3e8}
.pb{height:8px;background:#e8d8c0;border-radius:9px;overflow:hidden}.pb i{display:block;height:100%;background:#e0566b}
</style></head><body>
<div id="app" style="display:contents"></div><div id="toast" hidden></div>
<script>
const $=s=>document.querySelector(s);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
let db=null,me=null,S=null,C=null,cust=[],seen={},friends=null,myOrder=null,tmr=null,sv=null,tray=[],works=[],cur=0,bw=null,dc=null,kOpen=false,ktab='d',meF=0,stairCd=0,jx=0,jy=0;
const dbP=(typeof claude!=='undefined'?claude.use('db'):Promise.resolve(null)).then(d=>{db=d;const e=$('#st');if(e)e.textContent=d?'☁️ 친구들과 연결됨':'📴 이 기기에서만 저장돼요'}).catch(()=>{});
const ready=()=>Promise.race([dbP,new Promise(r=>setTimeout(r,6000))]);
async function getDoc(p){if(db){const s=await db.doc(p).get();return s.exists?s.data():null}try{return JSON.parse(localStorage.getItem(p))}catch(e){return null}}
async function setDoc(p,d){if(db)await db.doc(p).set(d);else try{localStorage.setItem(p,JSON.stringify(d))}catch(e){}}
async function sha(s){try{const b=await crypto.subtle.digest('SHA-256',new TextEncoder().encode(s));return[...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,'0')).join('')}catch(e){let h=5381;for(const c of s)h=(h*33^c.charCodeAt(0))>>>0;return''+h}}
const rnd=a=>a[Math.floor(Math.random()*a.length)];
function toast(t){const e=$('#toast');e.textContent=t;e.hidden=false;clearTimeout(tmr);tmr=setTimeout(()=>e.hidden=true,2200)}
function save(){clearTimeout(sv);sv=setTimeout(()=>{S.ts=Date.now();setDoc('cafes/'+me,S).catch(()=>{})},700)}
/* ---------- data ---------- */
const LV=[{n:'작은 오두막',c:0,pl:2},{n:'아담한 꽃 카페',c:300,pl:4},{n:'정원 카페',c:1200,pl:6},{n:'2층 동화 카페',c:4000,pl:8},{n:'눈의 성 카페',c:12000,pl:10}];
const MENU=[['am','아이스아메리카노','☕',20,0],['tea','아이스티','🧋',25,0],['rice','버터떡','🍘',40,1,1],['lem','레몬에이드','🍋',35,1],['don','도넛','🍩',55,1,1],['pot','감자빵','🥔',60,1,1],['stw','딸기라떼','🍓',50,2],['cho','초코라떼','🍫',50,2],['gra','자몽에이드','🍊',55,2],['boba','허니보바 밀크티','🧋',60,2],['cro','크루아상','🥐',70,2,1],['mat','말차라떼','🍵',65,3],['dac','다쿠아즈','🧁',80,3,1],['pc','조각케이크','🍰',95,3,1],['cake','케이크','🎂',220,4,1]].map(a=>({id:a[0],n:a[1],ic:a[2],p:a[3],lv:a[4],bk:!!a[5]}));
const MI=Object.fromEntries(MENU.map(m=>[m.id,m]));
const DR={am:['cup','ice','cof','hold'],tea:['cup','ice','tea','hold'],lem:['cup','ice','lem','soda','hold'],gra:['cup','ice','gra','soda','hold'],stw:['cup','ice','stw','milk','hold'],cho:['cup','ice','cho','milk','hold'],mat:['cup','ice','mat','milk','hold'],boba:['cup','boba','ice','tea','milk','hold']};
const DT={cup:['🥤','컵'],ice:['🧊','얼음통'],cof:['☕','커피머신'],tea:['🫖','홍차'],lem:['🍋','레몬청','#f7e04a'],gra:['🍊','자몽청','#ff9b7a'],stw:['🍓','딸기청','#ff7aa0'],cho:['🍫','초코시럽','#6b3a22'],mat:['🍃','말차','#8cc063'],milk:['🥛','우유'],soda:['🫧','탄산수'],boba:['⚫','허니보바'],hold:['🧤','컵홀더']};
const LC={ice:'#d7f0ff',cof:'#4a2c1b',tea:'#c77a2e',lem:'#f7e04a',gra:'#ff9b7a',stw:'#ff7aa0',cho:'#6b3a22',mat:'#8cc063',milk:'#fff7ee',soda:'#e8fbff',boba:'#2b1a14'};
const BR={rice:{ing:['ric','but','sug']},don:{ing:['flo','sug','egg','but']},pot:{ing:['flo','pot','but','sug'],peel:3,mash:3},cro:{ing:['flo','but','egg']},dac:{ing:['alm','egg','sug','cre']},pc:{ing:['flo','egg','cre','stw']},cake:{ing:['flo','egg','sug','cre','stw']}};
const BI={flo:['🌾','밀가루'],egg:['🥚','계란'],sug:['🍬','설탕'],but:['🧈','버터'],ric:['🍚','쌀가루'],alm:['🥜','아몬드'],cre:['🍦','크림'],stw:['🍓','딸기'],pot:['🥔','감자']};
const COL=[['분홍','#ffb3c7'],['하늘','#a9d8ff'],['연두','#c5e8a0'],['노랑','#ffe58a'],['보라','#d9c2ff'],['초코','#a0673f'],['하양','#ffffff']];
const TOP=['⭐','🎄','🍓','❄️','🍬','🎀','🔔','🍒','🍪','🌸'];
const DECO=[['pot','🪴','화분',40,0],['cand','🕯️','양초',45,0],['bell','🔔','종',50,0],['lamp','🏮','랜턴',60,0],['bear','🧸','곰인형',90,0],['gift','🎁','선물상자',100,0],['snow','⛄','눈사람',120,0],['tree','🎄','크리스마스 트리',150,0],['rose','🌹','장미 화병',30,5],['cot','🍄','버섯',160,3],['bf','🦋','나비',180,6],['star','🌟','별 장식',200,8],['deer','🦌','루돌프',350,0],['fo','⛲','분수',500,10]].map(a=>({id:a[0],ic:a[1],n:a[2],m:a[3],f:a[4]}));
const DI=Object.fromEntries(DECO.map(d=>[d.id,d]));
const AN=['dog','rabbit','bear','chick','dolphin','cat'],AE={dog:'🐶',rabbit:'🐰',bear:'🐻',chick:'🐥',dolphin:'🐬',cat:'🐱'},AK={dog:'모카',rabbit:'라일락',bear:'곰곰',chick:'삐약',dolphin:'파랑이',cat:'치즈'};
const STY=[{n:'럭키 정원 카페',wall:'#f7ecd6',w2:'#e6d2b0',f:['#eeae8e','#e29a7c'],tr:'#c8553d',cur:'#7fae6a',rug:'#d9695a'},{n:'로즈 카페',wall:'#fcdfe2',w2:'#f0bfc6',f:['#fff4ee','#f8dcd8'],tr:'#8fcfae',cur:'#f27ca0',rug:'#9fd3b5'},{n:'비터스위트 카페',wall:'#fbe9a8',w2:'#efd07c',f:['#e2b07a','#d29c63'],tr:'#ea9560',cur:'#c25b3a',rug:'#e8895a'}];
const GROW={w:35,f:25},GW=14;
const newCafe=id=>({id,name:'',animal:'rabbit',sty:Math.floor(Math.random()*3),money:100,lv:0,wheat:6,flower:0,plots:[],deco:[],stock:{},baked:[],oven:[],served:0});
/* ---------- layout ---------- */
let L=null;
function lay(c){const W=[8,8,10,11,13][c.lv],H=[5,7,7,9,9][c.lv],cols=[3,6,9,12],rows=[3,5,7],all=[];
 for(const y of rows)if(y<=H-2)for(const x of cols)if(x<W)all.push({x,y});
 const tb0=all,tb1=c.lv>=3?all.slice(0,c.lv==3?4:6):[],bl=[new Set(),new Set()];
 for(let x=0;x<W;x++)bl[0].add(x+',0');tb0.forEach(t=>bl[0].add(t.x+','+t.y));tb1.forEach(t=>bl[1].add(t.x+','+t.y));
 const seats=[];tb0.forEach(t=>{seats.push({f:0,x:t.x,y:t.y-1,tx:t.x,ty:t.y},{f:0,x:t.x-1,y:t.y,tx:t.x,ty:t.y})});tb1.forEach(t=>{seats.push({f:1,x:t.x,y:t.y-1,tx:t.x,ty:t.y},{f:1,x:t.x-1,y:t.y,tx:t.x,ty:t.y})});
 const pl=[];for(let i=0;i<LV[c.lv].pl;i++)pl.push({i,x:1+2*(i%5),y:H+2+2*Math.floor(i/5)});
 const pk=new Set(pl.map(p=>p.x+','+p.y)),sk=new Set(seats.filter(s=>!s.f).map(s=>s.x+','+s.y)),sl=[];
 for(const[x,y]of[[0,1],[0,2],[0,3],[W-1,2],[W-1,H-1],[0,H-1],[1,H-1],[W-1,3],[0,H+1],[2,H+1],[5,H+1],[W-1,H+1],[0,H+3],[13,H+2],[13,H+4],[7,H+1],[9,H+1],[0,H+5],[13,H+1]])if(!bl[0].has(x+','+y)&&!sk.has(x+','+y)&&!pk.has(x+','+y)&&!(c.lv>=3&&x==W-1&&y==1))sl.push({x,y});
 return{W,H,GH:H+6,tb0,tb1,bl,seats,pl,sl,st:c.lv>=3?{x:W-1,y:1}:null}}
const walk=(f,x,y)=>f?(x>=0&&y>=0&&x<L.W&&y<L.H&&!L.bl[1].has(x+','+y)):(x>=0&&y>=0&&x<GW&&y<L.GH&&!L.bl[0].has(x+','+y));
function bfs(f,sx,sy,tx,ty){const q=[[sx,sy]],pr={[sx+','+sy]:null},gs=walk(f,tx,ty)?[[tx,ty]]:[[tx+1,ty],[tx-1,ty],[tx,ty+1],[tx,ty-1]].filter(a=>walk(f,...a)),G=new Set(gs.map(a=>a[0]+','+a[1]));let end=null;
 for(let i=0;i<q.length;i++){const[x,y]=q[i];if(G.has(x+','+y)){end=[x,y];break}for(const[dx,dy]of[[1,0],[-1,0],[0,1],[0,-1]]){const nx=x+dx,ny=y+dy,k=nx+','+ny;if(!(k in pr)&&walk(f,nx,ny)){pr[k]=[x,y];q.push([nx,ny])}}}
 if(!end)return[];const r=[];let c=end;while(c){r.unshift(c);c=pr[c[0]+','+c[1]]}r.shift();return r.map(a=>({u:a[0]+.5,v:a[1]+.5}))}
/* ---------- characters (original kawaii SVG) ---------- */
const CHR={dog:['#fff1de','#d49a62'],rabbit:['#fffafa','#e5d3ff'],bear:['#f6dcc0','#b9854f'],chick:['#fff2a6','#ffb347'],dolphin:['#c4e5fb','#7fb9e6'],cat:['#fff7ec','#c9a58a']};
function charSVG(t,fr,sit,big){const[m,a]=CHR[t],o='#6b4636',lg=fr==1?-4:fr==2?4:0;
 const E=(x,y,rx,ry,f,r=0,ns)=>`<ellipse cx="${x}" cy="${y}" rx="${rx}" ry="${ry}" fill="${f}" ${ns?'':`stroke="${o}" stroke-width="3.2"`} transform="rotate(${r} ${x} ${y})"/>`;
 const Pa=(d,f)=>`<path d="${d}" fill="${f}" stroke="${o}" stroke-width="3.2" stroke-linejoin="round" stroke-linecap="round"/>`;
 let s='<ellipse cx="50" cy="113" rx="27" ry="6" fill="#0002"/>',h='';
 if(t=='dog')s+=E(80,88,6,5,a);if(t=='cat')s+=Pa('M72 96 Q92 92 88 72',a.replace(/^/,'none')).replace('fill="none"','fill="none"');
 if(t=='dolphin')s+=Pa('M70 98 Q88 94 90 82 Q80 88 70 90Z',a)+Pa('M44 26 Q52 8 62 28Z',a);
 if(t=='rabbit')s+=E(33,18,9,25,m,-6)+E(33,20,4,16,a,-6,1)+E(66,22,9,23,m,14)+E(66,24,4,15,a,14,1);
 if(t=='bear')s+=E(24,32,10,10,a)+E(76,32,10,10,a);
 if(t=='cat')s+=Pa('M22 40 L24 14 L44 28Z',m)+Pa('M78 40 L76 14 L56 28Z',m)+Pa('M26 34 L27 21 L37 28Z',a)+Pa('M74 34 L73 21 L63 28Z',a);
 if(!sit)s+=E(39,108+lg/2,9,6,t=='chick'?a:m)+E(61,108-lg/2,9,6,t=='chick'?a:m);
 s+=E(50,86,21,22,m)+E(50,92,12,13,'#fff',0,1)+E(29,84,6,10,m,24)+E(71,84,6,10,m,-24);
 if(t=='dog')h+=E(21,52,11,19,a,14)+E(79,52,11,19,a,-14);
 s+=E(50,52,33,30,m);
 s+=h;
 if(t=='chick')s+=Pa('M44 24 Q50 8 56 24',a)+Pa('M30 22 L36 12 L42 22 L50 10 L58 22 L66 12 L70 22Z','#fffdf5');
 if(t=='dog')s+=Pa('M44 73 L56 73 L50 82Z','#e0566b');
 if(t=='bear')s+=Pa('M30 74 Q50 84 70 74 L70 82 Q50 92 30 82Z','#9bd29b');
 if(t=='cat')s+=Pa('M60 24 L70 20 L68 32 L60 30 L52 32 L50 20Z','#ff8fb0');
 if(t=='rabbit')s+=E(70,12,4,4,'#ffd1e0')+E(76,16,4,4,'#ffd1e0')+E(66,18,4,4,'#ffd1e0')+E(72,20,3,3,'#ffe28a');
 if(t=='dolphin')s+=Pa('M30 28 l3 7 7 1 -5 5 1 7 -6 -4 -6 4 1 -7 -5 -5 7 -1Z','#ffe58a');
 s+=E(38,54,4.3,5.6,'#4a2c25',0,1)+E(62,54,4.3,5.6,'#4a2c25',0,1)+E(36.5,52,1.6,1.6,'#fff',0,1)+E(60.5,52,1.6,1.6,'#fff',0,1);
 s+=E(28,63,6,3.6,'#ff9db3aa',0,1)+E(72,63,6,3.6,'#ff9db3aa',0,1);
 if(t=='chick')s+=Pa('M44 62 L56 62 L50 69Z','#ff9a3a');
 else if(t=='dolphin')s+=E(50,66,10,6,'#e6f5ff')+`<path d="M44 68 Q50 72 56 68" stroke="${o}" stroke-width="2.6" fill="none" stroke-linecap="round"/>`;
 else{s+=E(50,61,3.2,2.4,'#6b4636',0,1)+`<path d="M44 66 Q47 70 50 66 Q53 70 56 66" stroke="${o}" stroke-width="2.4" fill="none" stroke-linecap="round"/>`}
 if(t=='cat')s+=`<path d="M14 58 L30 61 M14 66 L30 65 M86 58 L70 61 M86 66 L70 65" stroke="${o}" stroke-width="2" fill="none"/>`;
 return`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 120" width="${big||100}" height="${(big||100)*1.2}">${s}</svg>`}
const IMG={};function spr(t,fr,sit){const k=t+fr+sit;if(!IMG[k]){const i=new Image();i.src='data:image/svg+xml;utf8,'+encodeURIComponent(charSVG(t,fr,sit));IMG[k]=i}return IMG[k]}
/* ---------- bread / cup illustrations ---------- */
function breadSVG(it,col,tops,w=90){const g=col||'#ffe9cf',P=[[34,38],[62,40],[48,28],[28,56],[68,56],[48,50]],tp=(tops||[]).map((e,i)=>`<text x="${P[i%6][0]}" y="${P[i%6][1]}" font-size="14" text-anchor="middle">${e}</text>`).join('');
 const o='stroke="#8a5a3a" stroke-width="3"',sh={don:`<circle cx="50" cy="52" r="34" fill="#e0a35c" ${o}/><circle cx="50" cy="48" r="30" fill="${g}" ${o}/><circle cx="50" cy="48" r="9" fill="#fff8ee" ${o}/>`,
 cro:`<path d="M12 62 Q50 8 88 62 Q70 50 50 52 Q30 50 12 62Z" fill="#e0a35c" ${o}/><path d="M30 40 L36 56 M50 32 L50 52 M70 40 L64 56" stroke="#b9783a" stroke-width="3" fill="none"/><path d="M20 58 Q50 20 80 58 Q50 46 20 58Z" fill="${g}" opacity=".55"/>`,
 cake:`<rect x="14" y="44" width="72" height="36" rx="9" fill="#ffe0b5" ${o}/><rect x="14" y="30" width="72" height="22" rx="9" fill="${g}" ${o}/><path d="M18 52 q8 10 16 0 q8 10 16 0 q8 10 16 0 q8 10 16 0" fill="#fff" ${o}/>`,
 pc:`<path d="M12 74 L88 74 L88 40 Z" fill="#ffe0b5" ${o}/><path d="M12 74 L88 40 L88 30 Q50 40 12 66Z" fill="${g}" ${o}/>`,
 dac:`<ellipse cx="50" cy="68" rx="34" ry="12" fill="#e0a35c" ${o}/><ellipse cx="50" cy="52" rx="34" ry="10" fill="#fff0d6" ${o}/><ellipse cx="50" cy="38" rx="34" ry="12" fill="${g}" ${o}/>`,
 pot:`<path d="M10 56 Q14 24 52 26 Q92 28 90 58 Q86 80 50 80 Q14 80 10 56Z" fill="#e8b878" ${o}/><path d="M16 56 Q24 34 52 34 Q80 36 84 56 Q60 46 16 56Z" fill="${g}" opacity=".7"/>`,
 rice:`<rect x="14" y="26" width="72" height="52" rx="16" fill="#f6e3b8" ${o}/><rect x="20" y="30" width="60" height="30" rx="12" fill="${g}" opacity=".8"/>`};
 return`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 90" width="${w}" height="${w*.9}">${sh[it]||sh.rice}${tp}</svg>`}
function cupSVG(layers,hold,w=70){let y=100,r='';const hh=Math.min(16,64/Math.max(1,layers.length));
 for(const k of layers){y-=hh;r+=`<rect x="14" y="${y}" width="52" height="${hh+.5}" fill="${LC[k]||'#fff'}"/>`;if(k=='ice')r+=`<rect x="22" y="${y+2}" width="12" height="11" rx="2" fill="#fff" opacity=".7"/><rect x="42" y="${y+4}" width="12" height="11" rx="2" fill="#fff" opacity=".7"/>`;if(k=='boba')r+=`<circle cx="26" cy="${y+8}" r="5" fill="#120a07"/><circle cx="40" cy="${y+10}" r="5" fill="#120a07"/><circle cx="54" cy="${y+8}" r="5" fill="#120a07"/>`}
 return`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 80 112" width="${w}" height="${w*1.4}"><defs><clipPath id="cl"><path d="M12 28 L68 28 L62 104 Q40 110 18 104Z"/></clipPath></defs><g clip-path="url(#cl)"><rect x="0" y="0" width="80" height="112" fill="#e9f6ff"/>${r}</g><path d="M12 28 L68 28 L62 104 Q40 110 18 104Z" fill="none" stroke="#6b4636" stroke-width="3.4" stroke-linejoin="round"/>${hold?'<path d="M17 56 L63 56 L60 84 L20 84Z" fill="#c58a52" stroke="#6b4636" stroke-width="3"/><text x="40" y="76" font-size="16" text-anchor="middle">🎄</text>':''}<rect x="10" y="22" width="60" height="8" rx="4" fill="#fff" stroke="#6b4636" stroke-width="3"/><rect x="48" y="2" width="6" height="26" rx="3" fill="#ff8fa8" stroke="#6b4636" stroke-width="2"/></svg>`}
function bottleSVG(c,e){return`<svg viewBox="0 0 50 80" width="38" height="60"><rect x="21" y="2" width="8" height="10" rx="2" fill="#6b4636"/><rect x="14" y="8" width="22" height="5" rx="2" fill="#6b4636"/><path d="M14 16 H36 V70 Q36 76 30 76 H20 Q14 76 14 70Z" fill="#fffaf0" stroke="#6b4636" stroke-width="3"/><path d="M16 38 H34 V70 Q34 74 30 74 H20 Q16 74 16 70Z" fill="${c}"/><rect x="16" y="28" width="18" height="16" rx="3" fill="#fff" stroke="#6b4636" stroke-width="1.6"/><text x="25" y="41" font-size="11" text-anchor="middle">${e}</text></svg>`}
/* ---------- world / actors ---------- */
const me_p={u:3.5,v:3.5,path:[],ph:0,dir:1,mv:0};
let clock=0;const OPENT=60,CYC=300,isMorning=()=>clock%CYC<OPENT;
function enter(c){C=c;L=lay(C);me_p.u=3.5;me_p.v=L.H+.5;me_p.path=[];meF=0;cust=[];tray=[]}
function spawn(it,fr){const used=new Set(cust.map(c=>c.seat.f+':'+c.seat.x+','+c.seat.y)),free=L.seats.filter(s=>!used.has(s.f+':'+s.x+','+s.y));if(!free.length)return false;
 const s=rnd(free),c={u:3.5,v:L.H+3.5,f:0,an:fr?fr.animal:rnd(AN),o:it,seat:s,st:'in',ph:0,t0:Date.now(),fr,nm:fr?fr.name:''};
 c.path=s.f?bfs(0,3,L.H+3,L.st.x,L.st.y):bfs(0,3,L.H+3,s.x,s.y);cust.push(c);return true}
function step(o,dt,sp){if(!o.path.length){o.mv=0;return}const t=o.path[0],dx=t.u-o.u,dy=t.v-o.v,d=Math.hypot(dx,dy),s=sp*dt;o.mv=1;o.ph+=dt*9;if(d<=s){o.u=t.u;o.v=t.v;o.path.shift()}else{o.u+=dx/d*s;o.v+=dy/d*s}if(Math.abs(dx-dy)>.01)o.dir=(dx-dy)>=0?1:-1}
function toExit(c){c.st='out';c.sit=0;c.path=c.f?bfs(1,Math.floor(c.u),Math.floor(c.v),L.st.x,L.st.y):bfs(0,Math.floor(c.u),Math.floor(c.v),3,L.H+3)}
function upd(dt){clock+=dt;stairCd-=dt;const now=Date.now();
 if(jx||jy){const a=jx/32+jy/16,b=jy/16-jx/32,n=Math.hypot(a,b)||1,mg=Math.min(1,Math.hypot(jx,jy)),sp=3.4*mg,nu=me_p.u+a/n*sp*dt,nv=me_p.v+b/n*sp*dt;me_p.path=[];me_p.mv=1;me_p.ph+=dt*9;if(Math.abs(jx)>.05)me_p.dir=jx>=0?1:-1;
  if(walk(meF,Math.floor(nu),Math.floor(nv))){me_p.u=nu;me_p.v=nv}else if(walk(meF,Math.floor(nu),Math.floor(me_p.v)))me_p.u=nu;else if(walk(meF,Math.floor(me_p.u),Math.floor(nv)))me_p.v=nv}
 else step(me_p,dt,3.4);
 if(L.st&&stairCd<=0&&Math.floor(me_p.u)==L.st.x&&Math.floor(me_p.v)==L.st.y){meF=1-meF;stairCd=1.2;me_p.u=L.st.x-.5;me_p.v=L.st.y+.5;me_p.path=[];toast(meF?'🪜 2층이에요!':'🪜 1층이에요!')}
 if(C!==S)return;
 if(!isMorning()&&cust.length<Math.min(L.seats.length,8)&&Math.random()<dt/(11-S.lv)){const u=MENU.filter(m=>m.lv<=S.lv);spawn(rnd(u).id)}
 for(const c of cust){step(c,dt,2.4);
  if(c.st=='in'&&!c.path.length){if(c.f!=c.seat.f){c.f=c.seat.f;c.u=L.st.x+.5;c.v=L.st.y+.5;c.path=bfs(c.f,L.st.x,L.st.y,c.seat.x,c.seat.y)}else{c.st='sit';c.sit=1;c.u=c.seat.x+.5;c.v=c.seat.y+.5;c.t0=now}}
  else if(c.st=='sit'&&now-c.t0>95000){c.sad=1;toExit(c)}
  else if(c.st=='eat'&&now-c.t0>5000)toExit(c)
  else if(c.st=='out'&&!c.path.length){if(c.f){c.f=0;c.u=L.st.x+.5;c.v=L.st.y+.5;c.path=bfs(0,L.st.x,L.st.y,3,L.H+3)}else c.dead=1}}
 cust=cust.filter(c=>!c.dead)}
/* ---------- drawing ---------- */
let g,CW=0,CH=0,dpr=1,Z=.9,cam={x:0,y:0};const cvEl=()=>$('#cv');
const Pt=(u,v)=>[(u-v)*32,(u+v)*16];
function poly(pts,c){g.beginPath();pts.forEach((p,i)=>i?g.lineTo(p[0],p[1]):g.moveTo(p[0],p[1]));g.closePath();g.fillStyle=c;g.fill()}
const dia=(x,y,c,w=1,h=1)=>poly([Pt(x,y),Pt(x+w,y),Pt(x+w,y+h),Pt(x,y+h)],c);
function box(x,y,h,c,w=1){const b=Pt(x+w,y),d=Pt(x,y+1),e=Pt(x+w,y+1),a=Pt(x,y),u=p=>[p[0],p[1]-h];poly([d,e,u(e),u(d)],c);poly([d,e,u(e),u(d)],'#0002');poly([e,b,u(b),u(e)],c);poly([e,b,u(b),u(e)],'#0004');poly([u(a),u(b),u(e),u(d)],c)}
const em=(e,x,y,s)=>{g.font=s+'px sans-serif';g.textAlign='center';g.fillText(e,x,y)};
function txt(t,x,y,c='#5a3a2a'){g.font='11px Jua,sans-serif';g.textAlign='center';g.lineWidth=3;g.strokeStyle='#fff';g.strokeText(t,x,y);g.fillStyle=c;g.fillText(t,x,y)}
function bubble(t,x,y,col){g.font='16px sans-serif';const w=g.measureText(t).width+16;g.fillStyle=col||'#fff';g.strokeStyle='#d9a67a';g.lineWidth=2.5;g.beginPath();g.roundRect(x-w/2,y-28,w,26,12);g.fill();g.stroke();g.beginPath();g.moveTo(x-5,y-2);g.lineTo(x,y+5);g.lineTo(x+5,y-2);g.fill();g.fillStyle='#5a3a2a';g.textAlign='center';g.fillText(t,x,y-10)}
function wall(u0,v0,u1,v1,h,c,c2,sty,win){const a=Pt(u0,v0),b=Pt(u1,v1),n=Math.round(Math.hypot(u1-u0,v1-v0)),lx=i=>a[0]+(b[0]-a[0])*i,ly=i=>a[1]+(b[1]-a[1])*i;
 poly([a,b,[b[0],b[1]-h],[a[0],a[1]-h]],c);poly([a,b,[b[0],b[1]-h*.3],[a[0],a[1]-h*.3]],c2);
 for(let i=0;i<n;i++){const f0=(i+.18)/n,f1=(i+.82)/n,x0=lx(f0),y0=ly(f0),x1=lx(f1),y1=ly(f1);
  if(win&&i%2==1){poly([[x0,y0-h*.4],[x1,y1-h*.4],[x1,y1-h*.92],[x0,y0-h*.92]],'#7a5238');poly([[x0+3,y0-h*.43],[x1-3,y1-h*.43],[x1-3,y1-h*.89],[x0+3,y0-h*.89]],'#cfeaff');
   poly([[x0+3,y0-h*.43],[x0+12,y0-h*.43+1],[x0+12,y0-h*.89],[x0+3,y0-h*.89]],STY[sty].cur);poly([[x1-3,y1-h*.43],[x1-12,y1-h*.43],[x1-12,y1-h*.89],[x1-3,y1-h*.89]],STY[sty].cur);
   em('🪴',(x0+x1)/2,(y0+y1)/2-h*.85,18)}else if(i%2==0){const mx=(x0+x1)/2,my=(y0+y1)/2;g.fillStyle='#7a5238';g.fillRect(mx-11,my-h*.78,22,26);g.fillStyle='#fff6e6';g.fillRect(mx-8,my-h*.78+3,16,20);em(['🌷','🎄','🍰','⭐'][i%4],mx,my-h*.78+19,13)}}
 for(let i=0;i<n*5;i++){const f=i/(n*5),x=lx(f),y=ly(f)-h+8+Math.sin(f*n*3.14)*5;g.fillStyle=['#ff5b6b','#5bd16b','#ffd84a','#fff'][i%4];g.beginPath();g.arc(x,y,2.6,0,7);g.fill()}
 g.fillStyle=[STY[sty].tr,'#f27ca0','#ee8a4a'][sty];for(let i=0;i<n*2;i++){const f=i/(n*2),x=lx(f),y=ly(f)-h;g.beginPath();g.arc(x+5,y+3,sty==1?7:9,0,3.2);g.fill()}}
function room(f){const sty=STY[C.sty],{W,H}=L;
 if(!f)for(let y=0;y<L.GH;y++)for(let x=0;x<GW;x++){if(x<W&&y<H)continue;const pa=x>=3&&x<=4&&y>=H&&y<H+2;dia(x,y,pa?((x+y)&1?'#efe3cc':'#e4d6b8'):((x+y)&1?'#c4e79a':'#b5dd88'))}
 for(let y=0;y<H;y++)for(let x=0;x<W;x++){dia(x,y,f?((x+y)&1?'#e6bf8c':'#dba873'):sty.f[(x+y)&1]);g.strokeStyle='#0000001a';g.lineWidth=1;g.beginPath();const a=Pt(x,y),b=Pt(x+1,y);g.moveTo(a[0],a[1]);g.lineTo(b[0],b[1]);g.stroke()}
 const rc=Pt(W/2,H/2+.4);g.fillStyle=sty.rug;g.beginPath();g.ellipse(rc[0],rc[1],W*13,H*6.5,0,0,7);g.fill();g.strokeStyle='#fff9';g.lineWidth=3;g.setLineDash([6,5]);g.beginPath();g.ellipse(rc[0],rc[1],W*11.5,H*5.6,0,0,7);g.stroke();g.setLineDash([])
 wall(0,0,W,0,100,sty.wall,sty.w2,C.sty,1);wall(0,H,0,0,100,sty.w2,sty.wall,C.sty,1)}
function counter(){const sty=STY[C.sty];for(let x=1;x<L.W-1;x++){if(x==2)continue;box(x,0,20,'#c98f5a');const t=Pt(x,0);poly([[t[0],t[1]-20],[t[0]+32,t[1]-4],[t[0],t[1]+12],[t[0]-32,t[1]-4]].map(p=>[p[0]+0,p[1]]),'#fff3dc88')}
 g.fillStyle='#000';const cx=x=>Pt(x+.5,.5);
 em('☕',cx(1)[0],cx(1)[1]-18,24);em('🍩',cx(3)[0],cx(3)[1]-18,22);em('🧁',cx(4)[0],cx(4)[1]-18,22);em('💰',cx(6)[0],cx(6)[1]-18,22);
 const dr=Pt(2,0);g.fillStyle='#7a5238';g.beginPath();g.roundRect(dr[0]-2,dr[1]-62,36,66,[16,16,2,2]);g.fill();g.fillStyle='#b27b4e';g.beginPath();g.roundRect(dr[0]+3,dr[1]-56,26,58,[12,12,2,2]);g.fill();em('🍳',dr[0]+16,dr[1]-30,18);txt('주방',dr[0]+16,dr[1]+10)}
function chair(x,y,col){const[cx,cy]=Pt(x+.5,y+.5);g.fillStyle='#0002';g.beginPath();g.ellipse(cx,cy,15,7,0,0,7);g.fill();g.fillStyle='#b7794a';g.fillRect(cx-11,cy-30,22,24);g.fillStyle=col;g.beginPath();g.ellipse(cx,cy-8,14,7,0,0,7);g.fill()}
function table(t){const[cx,cy]=Pt(t.x+.5,t.y+.5);g.fillStyle='#8a5a38';g.fillRect(cx-3,cy-14,6,14);g.fillStyle='#0002';g.beginPath();g.ellipse(cx,cy,24,10,0,0,7);g.fill();g.fillStyle='#fffaf0';g.beginPath();g.ellipse(cx,cy-16,25,12,0,0,7);g.fill();g.fillStyle=['#e86a6a','#f4a8c0','#f2b04a'][C.sty];g.beginPath();g.ellipse(cx,cy-16,19,8.5,0,0,7);g.fill();em('🕯️',cx,cy-17,15)}
function drawChar(t,fr,sit,x,y,dir){const im=spr(t,fr,sit?1:0);if(!im.complete||!im.naturalWidth)return;g.save();g.translate(x,y);g.scale(dir,1);g.drawImage(im,-20,-47,40,48);g.restore()}
function draw(){if(!g||!C||!L)return;const sty=STY[C.sty],{W,H}=L;
 g.setTransform(1,0,0,1,0,0);const gr=g.createLinearGradient(0,0,0,CH*dpr);gr.addColorStop(0,'#bfe8ff');gr.addColorStop(1,'#f6fbe9');g.fillStyle=gr;g.fillRect(0,0,CW*dpr,CH*dpr);
 const t=Pt(me_p.u,me_p.v);cam.x+=(t[0]-cam.x)*.12;cam.y+=(t[1]-20-cam.y)*.12;
 g.setTransform(dpr*Z,0,0,dpr*Z,dpr*(CW/2-cam.x*Z),dpr*(CH/2-cam.y*Z));
 room(meF);if(!meF)counter();
 const sg=Pt(W/2-1,0);g.fillStyle='#7a5238';g.beginPath();g.roundRect(sg[0]-76,sg[1]-96,152,28,12);g.fill();g.fillStyle='#fff3dc';g.font='17px Jua,sans-serif';g.textAlign='center';g.fillText((meF?'2F ':'')+C.name.slice(0,12),sg[0],sg[1]-76);
 const En=[],B=[];
 const tb=meF?L.tb1:L.tb0;tb.forEach(x=>En.push({z:x.x+x.y+1,f:()=>table(x)}));
 L.seats.filter(s=>s.f==meF).forEach(s=>En.push({z:s.x+s.y+.5,f:()=>chair(s.x,s.y,['#e86a6a','#f4a8c0','#f2b04a'][C.sty])}));
 if(L.st)En.push({z:L.st.x+L.st.y+1,f:()=>{const[cx,cy]=Pt(L.st.x+.5,L.st.y+.5);box(L.st.x,L.st.y,8,'#c98f5a');em('🪜',cx,cy-6,28);txt(meF?'1층':'2층',cx,cy+12)}});
 if(!meF){L.pl.forEach(p=>En.push({z:p.x+p.y+1,f:()=>{dia(p.x,p.y,'#9a6b45');const q=C.plots[p.i],[cx,cy]=Pt(p.x+.5,p.y+.5);if(q){const r=Date.now()-q.t<GROW[q.k]*1000;em(r?'🌱':q.k=='w'?'🌾':'🌷',cx,cy+4,r?20:30)}}}));
  L.sl.slice(0,C.deco.length).forEach((s,i)=>En.push({z:s.x+s.y+.9,f:()=>{const[cx,cy]=Pt(s.x+.5,s.y+.5);em(DI[C.deco[i]].ic,cx,cy+4,30)}}));
  for(const[x,y]of[[8,H+3],[11,H+1],[13,H+5],[6,H+5],[1,H+4],[12,H+3]])if(x<GW&&y<L.GH)En.push({z:x+y+.9,f:()=>{const[cx,cy]=Pt(x+.5,y+.5);em('🌳',cx,cy+2,40)}});
  const[sx,sy]=Pt(5.5,.5);En.push({z:5.6,f:()=>{em('🍰',sx,sy-20,26);let o=0;for(const id in C.stock)if(C.stock[id].length)em(MI[id].ic,sx-20+(o++)*14,sy-6,13)}})}
 for(const c of cust)if(c.f==meF)En.push({z:c.u+c.v,f:()=>{const[x,y]=Pt(c.u,c.v);drawChar(c.an,c.mv?1+(Math.sin(c.ph)>0?1:0):0,c.sit,x,y+(c.sit?-2:0),c.dir||1);if(c.st=='sit')B.push(()=>bubble((c.nm?c.nm.slice(0,4)+' ':'')+MI[c.o].ic,x,y-52,c.fr?'#ffeaf2':'#fff'));if(c.st=='eat')B.push(()=>em('💖',x,y-52,18))}});
 En.push({z:me_p.u+me_p.v,f:()=>{const[x,y]=Pt(me_p.u,me_p.v);drawChar(S.animal,me_p.mv?1+(Math.sin(me_p.ph)>0?1:0):0,0,x,y,me_p.dir);g.fillStyle='#e0566b';g.beginPath();g.moveTo(x-5,y-54);g.lineTo(x+5,y-54);g.lineTo(x,y-48);g.fill();if(tray.length)B.push(()=>{g.font='15px sans-serif';em('🧺'+tray.map(i=>MI[i.it].ic).join(''),x,y-58,15)})}});
 En.sort((a,b)=>a.z-b.z);En.forEach(o=>o.f());B.forEach(f=>f())}
function resize(){const w=$('#wrap');if(!w)return;dpr=Math.min(2,window.devicePixelRatio||1);CW=w.clientWidth;CH=w.clientHeight;const c=cvEl();c.width=CW*dpr;c.height=CH*dpr;g=c.getContext('2d');Z=Math.max(.7,Math.min(1.1,CW/420))}
let last=0;function loop(t){requestAnimationFrame(loop);if(!C||!me||!L)return;const dt=Math.min(.05,(t-last)/1000||0);last=t;try{upd(dt);draw()}catch(e){console.error(e)}}
/* ---------- input ---------- */
const keys={};addEventListener('keydown',e=>{keys[e.key.toLowerCase()]=1;kj()});addEventListener('keyup',e=>{keys[e.key.toLowerCase()]=0;kj()});
function kj(){if(!me||jDrag)return;const x=(keys.arrowright||keys.d?1:0)-(keys.arrowleft||keys.a?1:0),y=(keys.arrowdown||keys.s?1:0)-(keys.arrowup||keys.w?1:0);jx=x;jy=y}
let jDrag=false;
function joyMove(e){const r=$('#joy').getBoundingClientRect(),cx=r.left+r.width/2,cy=r.top+r.height/2;let dx=(e.clientX-cx)/(r.width/2),dy=(e.clientY-cy)/(r.height/2);const m=Math.hypot(dx,dy);if(m>1){dx/=m;dy/=m}jx=Math.abs(dx)<.12?0:dx;jy=Math.abs(dy)<.12?0:dy;const k=$('#knob');k.style.left=(36+dx*36)+'px';k.style.top=(36+dy*36)+'px'}
function joyInit(){const j=$('#joy');j.addEventListener('pointerdown',e=>{jDrag=true;j.setPointerCapture(e.pointerId);joyMove(e);e.preventDefault()});j.addEventListener('pointermove',e=>{if(jDrag)joyMove(e)});const end=()=>{jDrag=false;jx=jy=0;const k=$('#knob');k.style.left='36px';k.style.top='36px'};j.addEventListener('pointerup',end);j.addEventListener('pointercancel',end)}
function tapAt(ev){const r=cvEl().getBoundingClientRect(),wx=(ev.clientX-r.left-CW/2)/Z+cam.x,wy=(ev.clientY-r.top-CH/2)/Z+cam.y,a=wx/32,b=wy/16;me_p.path=bfs(meF,Math.floor(me_p.u),Math.floor(me_p.v),Math.floor((a+b)/2),Math.floor((b-a)/2))}
/* ---------- context actions ---------- */
const near=(x,y,r=1.9)=>Math.hypot(me_p.u-(x+.5),me_p.v-(y+.5))<r;
const unl=()=>MENU.filter(m=>m.lv<=C.lv);
let acts=[];function A(i){try{acts[i].f()}catch(e){console.error(e)}refreshActs(1)}
function getActs(){const R=[];if(!C)return R;
 if(C!==S){for(const m of unl())R.push({t:m.ic+' '+m.n+' 주문 '+m.p+'💰',f:()=>order(m.id),k:'o'+m.id});if(myOrder)R.unshift({t:'⏳ 주문 대기 중…',f:()=>{},d:1,k:'w'});return R}
 if(!meF){if(near(2,0,2.2))R.push({t:'🍳 주방으로 들어가기',f:()=>openKit(),k:'kit',p:1});
  if(near(5,0,2.2))for(const id in S.stock)if(S.stock[id].length)R.push({t:MI[id].ic+' '+MI[id].n+' ×'+S.stock[id].length+' 쟁반에 담기',d:tray.length>=4,f:()=>{const b=S.stock[id].pop();tray.push({it:id,c:b.c,t:b.t});save()},k:'tk'+id+S.stock[id].length});
  const pl=L.pl.find(p=>near(p.x,p.y,1.7));if(pl){const q=S.plots[pl.i];if(!q){R.push({t:'🌷 꽃 심기 5💰',d:S.money<5,f:()=>{S.money-=5;S.plots[pl.i]={k:'f',t:Date.now()};save()},k:'pf'+S.money});R.push({t:'🌾 밀 심기 3💰',d:S.money<3,f:()=>{S.money-=3;S.plots[pl.i]={k:'w',t:Date.now()};save()},k:'pw'+S.money})}
   else if(Date.now()-q.t>=GROW[q.k]*1000)R.push({t:'✂️ 수확하기',f:()=>{if(q.k=='w'){S.wheat+=2;toast('🌾 밀 +2')}else{S.flower++;toast('🌷 꽃 +1')}S.plots[pl.i]=null;save()},k:'hv'+pl.i,p:1});else R.push({t:'🌱 자라는 중…',d:1,f:()=>{},k:'gw'+Math.floor(Date.now()/1000)})}
  if(S.flower&&me_p.v>L.H)R.push({t:'🌷 꽃 팔기 +'+S.flower*12,f:()=>{S.money+=S.flower*12;S.flower=0;save()},k:'sf'+S.flower})}
 for(const c of cust)if(c.st=='sit'&&c.f==meF&&near(Math.floor(c.u),Math.floor(c.v),2.2)){const i=tray.findIndex(x=>x.it==c.o);if(i>=0)R.push({t:'🍽️ '+(c.nm||'손님')+' '+MI[c.o].ic+' 서빙',f:()=>serve(c,i),k:'sv'+c.t0,p:1});else R.push({t:MI[c.o].ic+' '+MI[c.o].n+' 주문이에요',d:1,f:()=>{},k:'od'+c.t0})}
 if(tray.length)R.push({t:'🗑️ 쟁반 비우기',f:()=>tray=[],k:'tr'+tray.length});return R}
function serve(c,i){const it=tray.splice(i,1)[0],m=MI[c.o],pay=Math.round((m.p+(it.t?it.t.length*5:0)+(it.c?8:0))*(c.fr?1.5:1));S.money+=pay;S.served++;c.st='eat';c.sit=1;c.t0=Date.now();toast('💰 +'+pay+' 손님이 행복해요!');if(c.fr)setDoc('orders/'+c.fr.id,{...c.fr.d,status:'done'}).catch(()=>{});save()}
let sig='';function refreshActs(f){const a=$('#acts');if(!a)return;acts=getActs();const s=acts.map(x=>x.k+(x.d?'d':'')).join('|');if(s==sig&&!f)return;sig=s;a.innerHTML=acts.map((x,i)=>`<button class="${x.p?'p':''}" ${x.d?'disabled':''} onclick="A(${i})">${x.t}</button>`).join('');hud()}
function hud(){const e=$('#hud'),o=$('#ord');if(!e||!S)return;const m=isMorning();e.innerHTML=`<b>🎄 ${esc(C.name)}</b>${C!==S?'<span class="stat">방문 중</span>':''}<span class="stat">💰${S.money}</span><span class="stat">🌾${S.wheat}</span><span class="stat">🌷${S.flower}</span><span class="stat">${m?'🌅 아침 준비 '+Math.ceil(OPENT-clock%CYC)+'초':'🔔 영업 중'}</span>`;
 const w=cust.filter(c=>c.st=='sit');o.innerHTML=(C===S?'<span>📝 주문:</span>'+(w.map(c=>`<span class="chip">${MI[c.o].ic}${c.fr?'👭':''}</span>`).join('')||'<span class="mut">없음</span>')+' <span>🧺</span>'+(tray.map(x=>`<span class="chip">${MI[x.it].ic}</span>`).join('')||'<span class="mut">비어있음</span>'):'<span class="mut">친구 카페예요! 메뉴를 눌러 주문해 보세요 🍰</span>')}
/* ---------- friends ---------- */
async function order(id){const o={owner:C.id,guest:me,name:S.name,animal:S.animal,item:id,status:'new',ts:Date.now()};await setDoc('orders/'+C.id+'_'+me,o);myOrder={id:C.id+'_'+me};toast('주문 완료! 사장님이 만들어줄 거예요 🍰');refreshActs(1)}
async function poll(){if(!me||!S)return;try{
 if(C===S&&db){const ds=(await db.collection('orders').get()).docs.map(d=>d.data());for(const d of ds)if(d.owner==me&&d.status=='new'&&!seen[d.guest+d.ts]&&MI[d.item]){if(spawn(d.item,{id:me+'_'+d.guest,name:d.name,animal:AN.includes(d.animal)?d.animal:'dog',d})){seen[d.guest+d.ts]=1;toast('👭 '+d.name+' 님이 놀러왔어요!')}}}
 if(myOrder){const d=await getDoc('orders/'+myOrder.id);if(d&&d.status=='done'){S.money+=20;save();toast('🎁 주문한 음식을 받았어요! 방문 보너스 +20💰');myOrder=null;await setDoc('orders/'+d.owner+'_'+me,{...d,status:'closed'});refreshActs(1)}}}catch(e){}}
setInterval(poll,4000);
/* ---------- kitchen ---------- */
function openKit(){kOpen=true;kit()}function closeKit(){kOpen=false;const e=$('#kit');if(e)e.remove();refreshActs(1)}
const shk=k=>{const e=document.getElementById('i_'+k);if(e){e.classList.remove('sk');void e.offsetWidth;e.classList.add('sk')}};
function newWork(id){if(works.length>=4)return toast('컵은 최대 4개까지 동시에 만들 수 있어요!');works.push({it:id,rec:DR[id],step:0,layers:[],brew:null,hold:0});cur=works.length-1;kit()}
function useD(k){const w=works[cur];if(!w)return toast('먼저 만들 음료를 골라요');const need=w.rec[w.step];
 if(k!==need){shk(k);return toast('다음은 '+DT[need][0]+' '+DT[need][1]+' 순서예요!')}
 if(k=='cof'){if(!w.brew){w.brew=Date.now();toast('☕ 커피 내리는 중! 20초 걸려요. 그동안 다른 음료를 만들어도 돼요');return kit()}if(Date.now()-w.brew<20000)return toast('아직 내리는 중이에요 ⏳')}
 if(k=='hold'&&tray.length>=4)return toast('쟁반이 가득 찼어요! 먼저 서빙해요');
 w.step++;if(k=='hold')w.hold=1;else w.layers.push(k);
 if(w.step>=w.rec.length){tray.push({it:w.it});works.splice(cur,1);cur=Math.max(0,cur-1);toast('✨ '+MI[w.it].n+' 완성! 쟁반에 올렸어요')}kit()}
function selW(i){cur=i;kit()}
function startBake(id){if(!isMorning())return toast('빵은 아침 준비 시간에만 구울 수 있어요 🌅');if(S.wheat<1)return toast('밀이 필요해요! 정원에서 키워요 🌾');S.wheat--;bw={it:id,got:[],peel:0,mash:0,kn:0,sub:null,ph:'ing'};save();kit()}
function chkIng(){if(bw.got.length>=BR[bw.it].ing.length)bw.ph='knead'}
function tapIng(k){const r=BR[bw.it];if(bw.ph!='ing')return;if(!r.ing.includes(k)||bw.got.includes(k)){shk(k);return toast('이 반죽에는 필요 없는 재료예요! 🙅')}
 if(k=='pot'){bw.sub='peel';return kit()}bw.got.push(k);chkIng();kit()}
function tapPot(){if(bw.sub=='peel'){bw.peel++;if(bw.peel>=BR.pot.peel){bw.sub='mash';toast('감자 껍질 다 깠어요! 이제 으깨요 🥔')}}else if(bw.sub=='mash'){bw.mash++;if(bw.mash>=BR.pot.mash){bw.got.push('pot');bw.sub=null;chkIng();toast('감자 준비 완료!')}}kit()}
function knead(){bw.kn++;if(bw.kn>=10){bw.ph='oven';toast('반죽 완성! 오븐에 넣어요 🔥')}kit()}
function toOven(){const mx=S.lv>=3?4:2;if(S.oven.length>=mx)return toast('오븐이 가득 찼어요!');S.oven.push({it:bw.it,t:Date.now()});bw=null;save();kit()}
function takeOven(i){const o=S.oven[i];if(Date.now()-o.t<25000)return toast('아직 굽는 중이에요 🔥');S.oven.splice(i,1);S.baked.push(o.it);dc={i:S.baked.length-1,col:null,tops:[]};save();kit()}
function startDeco(i){dc={i,col:null,tops:[]};kit()}
function pickCol(c){dc.col=c;kit()}function pickTop(t){const j=dc.tops.indexOf(t);if(j>=0)dc.tops.splice(j,1);else if(dc.tops.length<6)dc.tops.push(t);kit()}
function finDeco(){const b=S.baked.splice(dc.i,1)[0];(S.stock[b]=S.stock[b]||[]).push({c:dc.col,t:dc.tops});dc=null;save();toast('🎂 진열대에 올렸어요! 손님이 오면 쟁반에 담아 서빙해요');kit()}
function kTab(t){ktab=t;kit()}
const itm=(k,e,l,fn,extra='')=>`<div class="it" id="i_${k}" onpointerdown="${fn}('${k}')">${e}<div>${l}</div>${extra}</div>`;
function kit(){if(!kOpen)return;let el=$('#kit');if(!el){el=document.createElement('div');el.id='kit';document.body.appendChild(el)}
 let h=`<div class="row sp"><b style="font-size:20px">🍳 우리 카페 주방</b><button onclick="closeKit()">✖ 나가기</button></div><div class="row" style="margin:6px 0"><button class="${ktab=='d'?'p':''}" onclick="kTab('d')">🥤 음료</button><button class="${ktab=='b'?'p':''}" onclick="kTab('b')">🍞 베이킹</button><span class="stat" style="color:#5a3a2a">🧺 ${tray.length}/4 · 🌾${S.wheat}</span></div>`;
 if(ktab=='d'){const tk=cust.filter(c=>c.st=='sit'&&!MI[c.o].bk),cnt={};tk.forEach(c=>cnt[c.o]=(cnt[c.o]||0)+1);
  h+=`<div class="ctr"><b>📝 들어온 음료 주문</b><div class="row" style="margin-top:4px">${Object.keys(cnt).map(id=>`<button onclick="newWork('${id}')">${MI[id].ic} ${MI[id].n} ×${cnt[id]} 만들기</button>`).join('')||'<span class="mut">지금은 음료 주문이 없어요</span>'}</div><div class="row" style="margin-top:6px"><span class="mut">직접 선택:</span>${MENU.filter(m=>m.lv<=S.lv&&!m.bk).map(m=>`<button style="padding:2px 8px" onclick="newWork('${m.id}')">${m.ic}</button>`).join('')}</div></div>`;
  h+=`<div class="ctr"><b>🥤 만드는 중 (${works.length}/4)</b><div>${works.map((w,i)=>{const bp=w.brew?Math.min(1,(Date.now()-w.brew)/20000):0;return`<span class="wk ${i==cur?'on':''}" onclick="selW(${i})">${cupSVG(w.layers,w.hold,40)}<div>${MI[w.it].ic}${w.brew&&w.rec[w.step]=='cof'?(bp>=1?' ✅':' ⏳'+Math.ceil(20-bp*20)+'s'):''}</div></span>`}).join('')||'<span class="mut">위에서 주문을 골라 시작해요!</span>'}</div></div>`;
  const w=works[cur];if(w){const need=w.rec[w.step],bp=w.brew?Math.min(1,(Date.now()-w.brew)/20000):0;
   h+=`<div class="ctr row" style="gap:12px"><div>${cupSVG(w.layers,w.hold,92)}</div><div style="flex:1"><b>${MI[w.it].ic} ${MI[w.it].n}</b><div>${w.rec.map((k,i)=>`<span style="opacity:${i<w.step?1:.35}">${DT[k][0]}</span>`).join(' → ')}</div><div style="margin-top:6px;font-size:17px">👉 다음: <b>${DT[need][0]} ${DT[need][1]}</b></div>${w.brew&&need=='cof'?`<div class="pb" style="margin-top:6px"><i style="width:${bp*100}%"></i></div><div>${bp>=1?'✅ 다 내렸어요! 머신을 눌러 따라요':'⏳ 커피 내리는 중…'}</div>`:''}</div></div>`}
  h+=`<div class="ctr"><b>🧊 재료대 (순서대로 눌러요)</b><div class="shelf" style="margin-top:6px">${Object.keys(DT).map(k=>{const d=DT[k];return itm(k,d[2]?bottleSVG(d[2],d[0]):k=='cof'?'<div class="e">☕</div>':`<div class="e">${d[0]}</div>`,d[1],'useD',k=='cof'&&w&&w.brew?`<div class="mut">${Date.now()-w.brew>=20000?'✅':'⏳'}</div>`:'')}).join('')}</div></div>`}
 else{
  if(dc){const b=S.baked[dc.i];h+=`<div class="ctr" style="text-align:center"><b>🎨 ${MI[b].n} 데코</b><div>${breadSVG(b,dc.col,dc.tops,170)}</div><div class="mut">식용 색소로 글레이즈를 칠하고 토핑을 올려요 (최대 6개)</div><div class="row" style="justify-content:center;margin:6px 0">${COL.map(c=>`<button style="background:${c[1]};padding:10px 12px;${dc.col==c[1]?'outline:3px solid #e0566b':''}" onclick="pickCol('${c[1]}')">${c[0]}</button>`).join('')}<button onclick="pickCol(null)">지우기</button></div><div class="row" style="justify-content:center">${TOP.map(t=>`<button style="font-size:22px;${dc.tops.includes(t)?'outline:3px solid #e0566b':''}" onclick="pickTop('${t}')">${t}</button>`).join('')}</div><button class="g" style="margin-top:10px" onclick="finDeco()">완성! 진열대에 올리기</button></div>`}
  else{
   h+=`<div class="ctr"><b>🔥 오븐 (${S.oven.length}/${S.lv>=3?4:2})</b><div class="row" style="margin-top:4px">${S.oven.map((o,i)=>{const r=Math.min(1,(Date.now()-o.t)/25000);return`<div class="wk" style="min-width:84px">${MI[o.it].ic}<div class="pb"><i style="width:${r*100}%"></i></div>${r>=1?`<button class="g" style="padding:2px 8px" onclick="takeOven(${i})">꺼내서 꾸미기</button>`:Math.ceil(25-r*25)+'초'}</div>`}).join('')||'<span class="mut">비어 있어요</span>'}</div>${S.baked.length?'<div class="row" style="margin-top:6px"><b>꾸미기 대기:</b>'+S.baked.map((b,i)=>`<button onclick="startDeco(${i})">${MI[b].ic} 꾸미기</button>`).join('')+'</div>':''}</div>`;
   if(bw){const r=BR[bw.it];h+=`<div class="ctr"><b>${MI[bw.it].ic} ${MI[bw.it].n} 만드는 중</b>`;
    if(bw.ph=='ing'){
     if(bw.sub){h+=`<div style="text-align:center"><div class="mut">${bw.sub=='peel'?'🥔 감자를 톡톡 눌러 껍질을 깎아요 ('+bw.peel+'/'+r.peel+')':'🔨 으깨기 도구로 톡톡! ('+bw.mash+'/'+r.mash+')'}</div><svg viewBox="0 0 100 80" width="150" onpointerdown="tapPot()"><ellipse cx="50" cy="44" rx="38" ry="28" fill="${bw.sub=='peel'?['#c9a46a','#d9bd86','#ead9a4'][Math.min(2,bw.peel)]:'#f4e6b0'}" stroke="#6b4636" stroke-width="3"/>${bw.sub=='mash'?'<text x="50" y="50" font-size="26" text-anchor="middle">🔨</text>':'<circle cx="34" cy="38" r="3" fill="#8a6a3a"/><circle cx="62" cy="52" r="3" fill="#8a6a3a"/>'}</svg></div>`}
     h+=`<div class="mut">필요한 재료를 모두 넣어요 (${bw.got.length}/${r.ing.length})</div><div class="row" style="margin:4px 0">${r.ing.map(k=>`<span class="chip">${BI[k][0]}${bw.got.includes(k)?'✔':''}</span>`).join('')}</div><div class="shelf">${Object.keys(BI).map(k=>itm(k,`<div class="e">${BI[k][0]}</div>`,BI[k][1],'tapIng')).join('')}</div>`}
    else if(bw.ph=='knead')h+=`<div style="text-align:center"><div class="mut">🤲 반죽을 톡톡 치대요! (${bw.kn}/10)</div><svg viewBox="0 0 120 90" width="190" onpointerdown="knead()"><ellipse cx="60" cy="52" rx="${42+bw.kn*1.4}" ry="${30-bw.kn*.8}" fill="#f9e3b4" stroke="#6b4636" stroke-width="3"/><ellipse cx="46" cy="44" rx="10" ry="5" fill="#fff8" /></svg></div>`;
    else h+=`<div style="text-align:center">${breadSVG(bw.it,null,[],100)}<div>반죽 완성!</div><button class="p" onclick="toOven()">🔥 오븐에 넣기</button></div>`;
    h+='</div>'}
   else h+=`<div class="ctr"><b>📖 레시피 ${isMorning()?'(🌅 지금 구울 수 있어요)':'(🌙 아침에만 구울 수 있어요)'}</b><div class="grid" style="margin-top:6px">${MENU.filter(m=>m.bk&&m.lv<=S.lv).map(m=>`<div class="cell" style="background:#fffaf0;border-color:#8a5a3a">${breadSVG(m.id,null,[],60)}<div>${m.n}</div><div class="mut">${BR[m.id].ing.map(k=>BI[k][0]).join('')}</div><button class="p" style="padding:4px 8px" onclick="startBake('${m.id}')">시작 🌾1</button></div>`).join('')}</div></div>`}}
 el.innerHTML=h}
setInterval(()=>{if(kOpen&&(works.some(w=>w.brew)||S.oven.length)&&!document.activeElement.matches?.('input'))kit()},1000);
/* ---------- modals ---------- */
function modal(h){let m=$('#modal');if(!h){if(m)m.remove();return}if(!m){m=document.createElement('div');m.id='modal';document.body.appendChild(m)}m.innerHTML=`<div>${h}<div style="margin-top:10px"><button onclick="modal()">닫기</button></div></div>`}
function shop(){const cap=L.sl.length;modal(`<h3>🎨 꾸미기 <span class="mut">${S.deco.length}/${cap}칸 · 💰${S.money} 🌷${S.flower}</span></h3><div class="mut">카페 안팎에 장식이 놓여요. 탭하면 팔 수 있어요.</div><div class="row" style="margin:6px 0">${S.deco.map((id,i)=>`<button onclick="sellD(${i})">${DI[id].ic}</button>`).join('')}</div><div class="grid">${DECO.map(d=>`<div class="cell"><div class="big">${d.ic}</div>${d.n}<div class="mut">${d.m}💰${d.f?' 🌷'+d.f:''}</div><button ${S.money>=d.m&&S.flower>=d.f&&S.deco.length<cap?'':'disabled'} onclick="buyD('${d.id}')">사기</button></div>`).join('')}</div>`)}
function buyD(id){const d=DI[id];S.money-=d.m;S.flower-=d.f;S.deco.push(id);save();shop()}
function sellD(i){S.money+=Math.floor(DI[S.deco[i]].m/2);S.deco.splice(i,1);save();shop()}
function doUp(){const n=LV[S.lv+1];S.money-=n.c;S.lv++;save();enter(S);modal();toast('🎉 '+LV[S.lv].n+' 으로 확장!');refreshActs(1)}
function expand(){const n=LV[S.lv+1];if(!n)return modal('<h3>🏗️ 최고 레벨이에요! 👑</h3>');const un=MENU.filter(m=>m.lv==S.lv+1);
 modal(`<h3>🏗️ 카페 확장</h3><div>지금: <b>${LV[S.lv].n}</b></div><div class="card" style="margin:8px 0"><b>다음: ${n.n}</b><div class="mut">${S.lv+1==3?'🪜 2층이 생겨서 손님을 더 받아요! ':''}테이블 · 정원 밭 · 오븐이 늘어나요</div><div class="big">${un.map(m=>m.ic).join(' ')}</div>${un.map(m=>m.n).join(', ')}<br><button class="p" style="margin-top:8px" ${S.money>=n.c?'':'disabled'} onclick="doUp()">${n.c}💰 확장하기</button></div>`)}
async function friendsM(){modal('<h3>👭 친구들 카페</h3>불러오는 중…');await ready();let l=[];try{l=db?(await db.collection('cafes').get()).docs.map(d=>d.data()).filter(f=>f&&f.name&&f.id!==me):[]}catch(e){}friends=l;
 modal(`<h3>👭 친구들 카페</h3>${l.map((f,i)=>`<div class="row sp card" style="margin:6px 0"><div>${AE[f.animal]||'🐰'} <b>${esc(f.name)}</b><div class="mut">${LV[f.lv||0].n}</div></div><button class="p" onclick="goF(${i})">놀러가기</button></div>`).join('')||'<div>'+(db?'아직 친구가 없어요. 링크를 공유해 보세요!':'📴 공유 링크로 열면 친구 기능을 쓸 수 있어요.')+'</div>'}`)}
function goF(i){modal();myOrder=null;enter({...newCafe(friends[i].id),...friends[i]});refreshActs(1);toast('친구 카페 방문! 메뉴를 주문해 보세요')}
function home(){myOrder=null;enter(S);refreshActs(1)}
/* ---------- screens ---------- */
async function auth(mode){const er=t=>$('#er').textContent=t,id=$('#i').value.trim().toLowerCase(),pw=$('#p').value;
 if(!/^[a-z0-9_]{3,16}$/.test(id)||pw.length<4)return er('아이디는 영문·숫자 3~16자, 비밀번호는 4자 이상이에요!');er('잠시만요… ☁️');await ready();
 const h=await sha(id+':'+pw),u=await getDoc('users/'+id);
 if(mode=='up'){if(u)return er('이미 있는 아이디예요 😢');await setDoc('users/'+id,{h});S=newCafe(id);await setDoc('cafes/'+id,S)}
 else{if(!u||u.h!==h)return er('아이디 또는 비밀번호가 달라요 🥺');S={...newCafe(id),...((await getDoc('cafes/'+id))||{})};if(!AN.includes(S.animal))S.animal='rabbit';if(!Array.isArray(S.baked))S.baked=[];if(!Array.isArray(S.oven))S.oven=[]}
 me=id;try{localStorage.setItem('cafeId',id)}catch(e){}scr()}
function pickA(a){S.animal=a;document.querySelectorAll('.mb').forEach(b=>b.style.borderColor=b.dataset.a==a?'var(--ac)':'var(--line)')}
function setName(){const n=$('#n').value.trim().slice(0,12);if(!n)return;S.name=n;save();scr()}
function logout(){me=S=C=L=null;works=[];bw=null;dc=null;kOpen=false;const k=$('#kit');if(k)k.remove();scr()}
function scr(){const a=$('#app');
 if(!me){let id='';try{id=localStorage.getItem('cafeId')||''}catch(e){}a.innerHTML=`<div class="card" style="text-align:center;margin-top:30px"><div style="font-size:54px">🏡🎄</div><h2>동화 카페</h2><div class="mut">귀여운 동물 사장님이 되어 나만의 카페를 키워요</div><input id="i" placeholder="아이디 (영문·숫자)" value="${esc(id)}"><input id="p" type="password" placeholder="비밀번호"><div class="err" id="er"></div><div class="row" style="justify-content:center"><button class="p" onclick="auth('in')">로그인</button><button class="g" onclick="auth('up')">회원가입</button></div><div class="mut" id="st" style="margin-top:10px">☁️ 연결 중…</div></div>`;dbP.then(()=>{const e=$('#st');if(e)e.textContent=db?'☁️ 친구들과 연결됨':'📴 이 기기에서만 저장돼요'});return}
 if(!S.name){a.innerHTML=`<div class="card" style="text-align:center;margin-top:20px"><h2>카페 이름과 캐릭터</h2><input id="n" maxlength="12" placeholder="예: 별빛 베이커리"><div class="mut">내 캐릭터를 골라요</div><div class="row" style="justify-content:center;margin:6px 0">${AN.map(x=>`<button class="mb" data-a="${x}" style="padding:4px;border-color:${S.animal==x?'var(--ac)':'var(--line)'}" onclick="pickA('${x}')">${charSVG(x,0,0,58)}<div style="font-size:12px">${AK[x]}</div></button>`).join('')}</div><div class="mut">카페 분위기는 랜덤으로 정해져요 (${STY[S.sty].n})</div><button class="p" style="margin-top:8px" onclick="setName()">카페 열기 🎉</button></div>`;return}
 a.innerHTML=`<div id="hud"></div><div id="ord"></div><div id="wrap"><canvas id="cv"></canvas><div id="acts"></div><div id="joy"><div id="knob"></div></div></div><div id="bar"><button onclick="shop()">🎨 꾸미기</button><button onclick="expand()">🏗️ 확장</button><button onclick="friendsM()">👭 친구</button><button onclick="home()">🏠 내 카페</button><button onclick="logout()">나가기</button></div>`;
 resize();enter(S);cvEl().addEventListener('pointerdown',tapAt);joyInit();refreshActs(1)}
addEventListener('resize',resize);setInterval(()=>{if(me&&C&&L)try{refreshActs()}catch(e){console.error(e)}},250);setInterval(()=>{if(me&&C&&S&&S.name&&$('#hud'))hud()},1000);
scr();requestAnimationFrame(loop);
</script></body></html>
