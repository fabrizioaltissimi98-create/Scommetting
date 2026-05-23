<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover"/>
<meta name="apple-mobile-web-app-capable" content="yes"/>
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent"/>
<meta name="apple-mobile-web-app-title" content="Tipster Pro"/>
<meta name="theme-color" content="#0a0a0f"/>
<title>Tipster Pro</title>
<link rel="manifest" href="data:application/json;charset=utf-8,%7B%22name%22%3A%22Tipster%20Pro%22%2C%22short_name%22%3A%22Tipster%22%2C%22start_url%22%3A%22.%22%2C%22display%22%3A%22standalone%22%2C%22background_color%22%3A%22%230a0a0f%22%2C%22theme_color%22%3A%22%2322c55e%22%7D"/>
<style>
@import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Mono:wght@300;400;500&display=swap');
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html,body{height:100%;background:#0a0a0f;color:#e2e8f0;font-family:'DM Mono','Courier New',monospace;overscroll-behavior:none}
::-webkit-scrollbar{width:3px}::-webkit-scrollbar-track{background:#0a0a0f}::-webkit-scrollbar-thumb{background:#22c55e44;border-radius:2px}
.tk{font-family:'Bebas Neue',cursive;letter-spacing:.05em}
.glow{text-shadow:0 0 20px #22c55e88}
.card{background:#0f1117;border:1px solid #1e2533;border-radius:12px}
input,select{background:#0a0a0f;border:1px solid #1e2533;color:#e2e8f0;border-radius:8px;padding:11px 14px;font-family:inherit;font-size:14px;outline:none;width:100%;transition:border-color .2s;-webkit-appearance:none}
input:focus,select:focus{border-color:#22c55e66}
select{background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%2364748b' d='M6 8L1 3h10z'/%3E%3C/svg%3E");background-repeat:no-repeat;background-position:right 12px center;padding-right:32px}
.btn{border:none;border-radius:10px;padding:12px 20px;cursor:pointer;font-family:inherit;font-size:12px;font-weight:600;transition:all .2s;letter-spacing:.08em;text-transform:uppercase;-webkit-appearance:none}
.btng{background:#22c55e;color:#0a0a0f}
.btng:active{background:#16a34a;transform:scale(.97)}
.btns{background:transparent;color:#64748b;border:1px solid #1e2533}
.btns:active{background:#ffffff08}
.tag{display:inline-flex;align-items:center;padding:3px 10px;border-radius:20px;font-size:10px;font-weight:600;letter-spacing:.06em}
.pb{height:8px;background:#1e2533;border-radius:4px;overflow:hidden}
.pbf{height:100%;background:linear-gradient(90deg,#22c55e,#86efac);border-radius:4px;transition:width 1.2s cubic-bezier(.4,0,.2,1);position:relative;overflow:hidden}
.pbf::after{content:'';position:absolute;top:0;left:-100%;width:100%;height:100%;background:linear-gradient(90deg,transparent,rgba(255,255,255,.25),transparent);animation:sh 2.5s infinite}
@keyframes sh{to{left:100%}}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.35}}
@keyframes fadeup{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}
.fadeup{animation:fadeup .3s ease-out}
.overlay{position:fixed;inset:0;background:rgba(0,0,0,.8);backdrop-filter:blur(8px);-webkit-backdrop-filter:blur(8px);z-index:100;display:flex;align-items:flex-end;justify-content:center;padding:0}
.modal{background:#0f1117;border:1px solid #22c55e22;border-radius:20px 20px 0 0;padding:24px 20px 40px;width:100%;max-width:600px;max-height:92vh;overflow-y:auto}
.modal-handle{width:40px;height:4px;background:#1e2533;border-radius:2px;margin:0 auto 20px}
.lbl{font-size:10px;color:#64748b;letter-spacing:.12em;text-transform:uppercase;margin-bottom:6px}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.section{padding:0 16px 24px}

/* BOTTOM NAV */
.bnav{position:fixed;bottom:0;left:0;right:0;background:#0c0e14;border-top:1px solid #1e2533;display:flex;z-index:50;padding-bottom:env(safe-area-inset-bottom)}
.bnav-btn{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:10px 0;cursor:pointer;border:none;background:transparent;color:#475569;font-family:inherit;font-size:9px;letter-spacing:.08em;text-transform:uppercase;gap:4px;transition:color .2s}
.bnav-btn.active{color:#22c55e}
.bnav-btn .ico{font-size:20px;line-height:1}

/* HEADER */
.header{background:linear-gradient(180deg,#0f1117,#0a0a0f);border-bottom:1px solid #1e2533;padding:16px 16px 12px;padding-top:calc(16px + env(safe-area-inset-top))}

/* CONTENT */
.content{padding-bottom:calc(80px + env(safe-area-inset-bottom));min-height:100vh}

/* STAT GRID */
.stat-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;padding:0 16px;margin-bottom:12px}
.stat-card{background:#0f1117;border:1px solid #1e2533;border-radius:12px;padding:16px}

/* BET ROW */
.bet-row{padding:14px 16px;border-bottom:1px solid #1e253866}
.bet-row:last-child{border-bottom:none}
.bet-row:active{background:#ffffff03}
.action-btn{border:none;border-radius:8px;padding:8px 14px;font-family:inherit;font-size:11px;font-weight:700;cursor:pointer;letter-spacing:.06em}

/* TOAST */
.toast{position:fixed;top:calc(20px + env(safe-area-inset-top));left:50%;transform:translateX(-50%);background:#22c55e;color:#0a0a0f;padding:10px 20px;border-radius:20px;font-size:12px;font-weight:700;letter-spacing:.06em;z-index:200;animation:fadeup .3s ease-out;white-space:nowrap}
</style>
</head>
<body>

<div id="app"></div>

<script>
// ── DATA ──────────────────────────────────────────────────────────────────────
const GOAL = 150000;
const BASE_BK = 1000;
const CATS = {Calcio:"#22c55e",Tennis:"#f59e0b",Basket:"#f97316",Horse:"#8b5cf6","MMA/UFC":"#ef4444",Altro:"#64748b"};
const SAMPLE = [
  {id:1,date:"2025-01-10",description:"Juventus vs Milan — 1X",category:"Calcio",stake:200,odds:1.85,result:"win",matchDate:"",matchTime:""},
  {id:2,date:"2025-01-15",description:"Sinner vs Djokovic — Sinner",category:"Tennis",stake:500,odds:2.1,result:"win",matchDate:"",matchTime:""},
  {id:3,date:"2025-01-20",description:"Inter vs Napoli — Over 2.5",category:"Calcio",stake:300,odds:1.7,result:"loss",matchDate:"",matchTime:""},
  {id:4,date:"2025-02-05",description:"Lakers vs Warriors — Lakers",category:"Basket",stake:400,odds:2.4,result:"win",matchDate:"",matchTime:""},
  {id:5,date:"2025-02-18",description:"Roma vs Lazio — BTTS",category:"Calcio",stake:250,odds:1.9,result:"loss",matchDate:"",matchTime:""},
];

const fmt = n => new Intl.NumberFormat("it-IT",{style:"currency",currency:"EUR",minimumFractionDigits:2}).format(n);
const fmtDate = d => new Date(d).toLocaleDateString("it-IT",{day:"2-digit",month:"short",year:"numeric"});
const fmtCountdown = ms => {
  if(ms<=0) return "ORA IN CAMPO";
  const s=Math.floor(ms/1000),m=Math.floor(s/60)%60,h=Math.floor(s/3600)%24,d=Math.floor(s/86400);
  if(d>0) return `${d}g ${h}h ${m}m`;
  if(h>0) return `${h}h ${m}m`;
  return `${m}m ${s%60}s`;
};

// ── STATE ─────────────────────────────────────────────────────────────────────
let state = {
  bets: [],
  tab: 0, // 0=dashboard 1=scommesse 2=aggiungi
  filter: "all",
  showForm: false,
  editId: null,
  form: emptyForm(),
  toast: null,
  timers: {},
};

function emptyForm(){
  return {date:new Date().toISOString().split("T")[0],description:"",category:"Calcio",stake:"",odds:"",result:"pending",matchDate:"",matchTime:""};
}

// ── STORAGE ───────────────────────────────────────────────────────────────────
function load(){
  try{
    const raw = localStorage.getItem("tipster-bets-v2");
    if(raw){ const p=JSON.parse(raw); if(Array.isArray(p)&&p.length) return p; }
  }catch(_){}
  return [...SAMPLE];
}
function save(bets){
  try{ localStorage.setItem("tipster-bets-v2",JSON.stringify(bets)); }catch(_){}
}

state.bets = load();

// ── STATS ─────────────────────────────────────────────────────────────────────
function calcStats(bets){
  const closed=bets.filter(b=>b.result!=="pending");
  const staked=closed.reduce((s,b)=>s+b.stake,0);
  const ret=closed.reduce((s,b)=>b.result==="win"?s+b.stake*b.odds:s,0);
  const net=ret-staked;
  const wins=closed.filter(b=>b.result==="win").length;
  const losses=closed.filter(b=>b.result==="loss").length;
  const pending=bets.filter(b=>b.result==="pending").length;
  const roi=staked>0?((net/staked)*100).toFixed(2):0;
  const wr=closed.length>0?((wins/closed.length)*100).toFixed(1):0;
  const bankroll=BASE_BK+net;
  const progress=Math.min((Math.max(bankroll,0)/GOAL)*100,100);
  const pendStake=bets.filter(b=>b.result==="pending").reduce((s,b)=>s+b.stake,0);
  const pendPot=bets.filter(b=>b.result==="pending").reduce((s,b)=>s+b.stake*(b.odds-1),0);
  return{staked,net,wins,losses,pending,roi,wr,bankroll,progress,pendStake,pendPot,total:bets.length};
}

// ── COUNTDOWN TIMERS ──────────────────────────────────────────────────────────
let countdownInterval = null;
function startCountdowns(){
  if(countdownInterval) clearInterval(countdownInterval);
  countdownInterval = setInterval(()=>{
    const hasPending = state.bets.some(b=>b.result==="pending"&&b.matchDate);
    if(hasPending) render();
  },1000);
}
startCountdowns();

// ── TOAST ─────────────────────────────────────────────────────────────────────
function showToast(msg){
  state.toast=msg;
  render();
  setTimeout(()=>{state.toast=null;render();},2500);
}

// ── ACTIONS ───────────────────────────────────────────────────────────────────
function setResult(id,result){
  state.bets=state.bets.map(b=>b.id===id?{...b,result}:b);
  save(state.bets);
  showToast(result==="win"?"✓ WIN registrato!":"✗ LOSS registrato");
}
function deleteBet(id){
  if(!confirm("Eliminare questa scommessa?")) return;
  state.bets=state.bets.filter(b=>b.id!==id);
  save(state.bets);
  render();
}
function editBet(bet){
  state.form={...bet,stake:String(bet.stake),odds:String(bet.odds)};
  state.editId=bet.id;
  state.showForm=true;
  render();
}
function submitForm(){
  const f=state.form;
  if(!f.description||!f.stake||!f.odds) return;
  const entry={...f,stake:+f.stake,odds:+f.odds};
  if(state.editId!==null){
    state.bets=state.bets.map(b=>b.id===state.editId?{...entry,id:state.editId}:b);
  }else{
    state.bets=[...state.bets,{...entry,id:Date.now()}];
  }
  save(state.bets);
  state.form=emptyForm();
  state.editId=null;
  state.showForm=false;
  showToast(state.editId!==null?"✓ Scommessa aggiornata":"✓ Scommessa aggiunta");
}
function closeForm(){
  state.showForm=false;
  state.editId=null;
  state.form=emptyForm();
  render();
}

// ── RENDER ────────────────────────────────────────────────────────────────────
function render(){
  const app=document.getElementById("app");
  app.innerHTML="";
  app.appendChild(buildApp());
  // Attach events after render
  attachEvents();
}

function buildApp(){
  const frag=document.createDocumentFragment();
  frag.appendChild(buildHeader());
  frag.appendChild(buildContent());
  frag.appendChild(buildBottomNav());
  if(state.showForm) frag.appendChild(buildModal());
  if(state.toast){
    const t=el("div","toast",state.toast);
    frag.appendChild(t);
  }
  return frag;
}

// ── HEADER ────────────────────────────────────────────────────────────────────
function buildHeader(){
  const stats=calcStats(state.bets);
  const h=el("div","header");
  const row=el("div","","",[["display","flex"],["justifyContent","space-between"],["alignItems","center"]]);
  const left=el("div");
  left.appendChild(el("div","tk glow","TIPSTER PRO",[["fontSize","28px"],["color","#22c55e"],["lineHeight","1"]]));
  left.appendChild(el("div","","BANKROLL TRACKER",[["fontSize","9px"],["color","#334155"],["letterSpacing",".18em"],["marginTop","3px"]]));
  const right=el("div","",[["display","flex"],["gap","12px"],["alignItems","center"]]);
  const bkDiv=el("div","",[["textAlign","right"]]);
  bkDiv.appendChild(el("div","","BANKROLL",[["fontSize","9px"],["color","#475569"],["letterSpacing",".1em"]]));
  bkDiv.appendChild(el("div","tk",fmt(stats.bankroll),[["fontSize","20px"],["color",stats.bankroll>=BASE_BK?"#22c55e":"#ef4444"]]));
  const goalDiv=el("div","",[["textAlign","right"]]);
  goalDiv.appendChild(el("div","","GOAL",[["fontSize","9px"],["color","#475569"],["letterSpacing",".1em"]]));
  goalDiv.appendChild(el("div","tk glow",stats.progress.toFixed(1)+"%",[["fontSize","20px"],["color","#f59e0b"]]));
  right.appendChild(bkDiv);
  right.appendChild(goalDiv);
  row.appendChild(left);
  row.appendChild(right);
  h.appendChild(row);
  if(stats.pending>0){
    const pill=el("div","","● "+stats.pending+" PENDING",[["fontSize","10px"],["color","#f59e0b"],["background","#f59e0b11"],["border","1px solid #f59e0b33"],["borderRadius","8px"],["padding","5px 12px"],["marginTop","10px"],["display","inline-block"],["letterSpacing",".08em"],["animation","pulse 1.5s infinite"]]);
    h.appendChild(pill);
  }
  return h;
}

// ── CONTENT ───────────────────────────────────────────────────────────────────
function buildContent(){
  const div=el("div","content fadeup");
  if(state.tab===0) div.appendChild(buildDashboard());
  else if(state.tab===1) div.appendChild(buildBetList());
  else if(state.tab===2) div.appendChild(buildAddForm());
  return div;
}

// ── DASHBOARD ─────────────────────────────────────────────────────────────────
function buildDashboard(){
  const stats=calcStats(state.bets);
  const div=el("div");

  // Goal bar
  const goalCard=el("div","card",[["margin","16px"],["padding","20px"],["borderColor","#22c55e22"]]);
  const goalTop=el("div","",[["display","flex"],["justifyContent","space-between"],["alignItems","flex-end"],["marginBottom","12px"]]);
  const goalLeft=el("div");
  goalLeft.appendChild(el("div","","PROGRESSO OBIETTIVO",[["fontSize","9px"],["color","#475569"],["letterSpacing",".12em"],["marginBottom","6px"]]));
  goalLeft.appendChild(el("div","tk",fmt(Math.max(stats.bankroll,0)),[["fontSize","20px"]]));
  goalLeft.appendChild(el("div","","/ "+fmt(GOAL),[["fontSize","11px"],["color","#334155"],["marginTop","2px"]]));
  const pctEl=el("div","tk glow",stats.progress.toFixed(1)+"%",[["fontSize","40px"],["color","#22c55e"]]);
  goalTop.appendChild(goalLeft);
  goalTop.appendChild(pctEl);
  goalCard.appendChild(goalTop);
  const pb=el("div","pb");
  const pbf=el("div","pbf");
  pbf.style.width=stats.progress+"%";
  pb.appendChild(pbf);
  goalCard.appendChild(pb);
  goalCard.appendChild(el("div","","Mancano "+fmt(Math.max(GOAL-stats.bankroll,0))+" al traguardo",[["fontSize","11px"],["color","#475569"],["marginTop","8px"]]));
  div.appendChild(goalCard);

  // Stat grid
  const sg=el("div","stat-grid");
  [
    {label:"P/L Netto",value:(stats.net>=0?"+":"")+fmt(stats.net),color:stats.net>=0?"#22c55e":"#ef4444"},
    {label:"ROI",value:(+stats.roi>=0?"+":"")+stats.roi+"%",color:+stats.roi>=0?"#22c55e":"#ef4444"},
    {label:"Win Rate",value:stats.wr+"%",color:"#f59e0b"},
    {label:"Pending",value:String(stats.pending),color:"#f59e0b"},
  ].forEach(s=>{
    const sc=el("div","stat-card");
    sc.appendChild(el("div","",s.label,[["fontSize","9px"],["color","#475569"],["letterSpacing",".12em"],["textTransform","uppercase"],["marginBottom","8px"]]));
    sc.appendChild(el("div","tk",s.value,[["fontSize","24px"],["color",s.color],["lineHeight","1"]]));
    sg.appendChild(sc);
  });
  div.appendChild(sg);

  // Wins/Losses
  const wl=el("div","stat-grid");
  [{label:"Vittorie",val:stats.wins,col:"#22c55e",sub:"vinte"},{label:"Sconfitte",val:stats.losses,col:"#ef4444",sub:"perse"}].forEach(s=>{
    const sc=el("div","stat-card",[["display","flex"],["alignItems","center"],["gap","14px"]]);
    sc.appendChild(el("div","tk",String(s.val),[["fontSize","40px"],["color",s.col],["lineHeight","1"]]));
    const info=el("div");
    info.appendChild(el("div","",s.label,[["fontSize","13px"]]));
    info.appendChild(el("div","",s.sub,[["fontSize","11px"],["color","#475569"]]));
    sc.appendChild(info);
    wl.appendChild(sc);
  });
  div.appendChild(wl);

  // Pending section
  if(stats.pending>0){
    const pCard=el("div","card",[["margin","0 16px 16px"],["borderColor","#f59e0b44"],["overflow","hidden"]]);
    const pHead=el("div","",[["padding","12px 16px"],["borderBottom","1px solid #f59e0b22"],["display","flex"],["justifyContent","space-between"],["alignItems","center"],["flexWrap","wrap"],["gap","6px"]]);
    pHead.appendChild(el("div","","⏳ "+stats.pending+" SCOMMESSE PENDING",[["fontSize","10px"],["color","#f59e0b"],["letterSpacing",".1em"]]));
    pHead.appendChild(el("div","","Pot. +"+fmt(stats.pendPot),[["fontSize","11px"],["color","#22c55e"]]));
    pCard.appendChild(pHead);
    state.bets.filter(b=>b.result==="pending").forEach(b=>pCard.appendChild(buildBetRow(b)));
    div.appendChild(pCard);
  }

  return div;
}

// ── BET LIST ──────────────────────────────────────────────────────────────────
function buildBetList(){
  const div=el("div");

  // Filter bar
  const fb=el("div","",[["display","flex"],["gap","6px"],["padding","14px 16px 10px"],["overflowX","auto"]]);
  ["all","pending","win","loss"].forEach(f=>{
    const isActive=state.filter===f;
    const bg=isActive?(f==="win"?"#22c55e":f==="loss"?"#ef4444":f==="pending"?"#f59e0b":"#1e2533"):"transparent";
    const col=isActive?(f==="all"?"#e2e8f0":"#0a0a0f"):"#64748b";
    const label=f==="all"?"Tutte":f==="win"?"✓ Vinte":f==="loss"?"✗ Perse":"⏳ Pending";
    const btn=el("button","btn",label,[["background",bg],["color",col],["border","1px solid "+(isActive?"transparent":"#1e2533")],["padding","7px 14px"],["fontSize","10px"],["borderRadius","8px"],["flexShrink","0"]]);
    btn.dataset.filter=f;
    fb.appendChild(btn);
  });
  div.appendChild(fb);

  // List
  const listCard=el("div","card",[["margin","0 16px"],["overflow","hidden"]]);
  const filtered=state.filter==="all"?[...state.bets]:state.bets.filter(b=>b.result===state.filter);
  if(filtered.length===0){
    listCard.appendChild(el("div","","Nessuna scommessa",[["padding","40px"],["textAlign","center"],["color","#475569"],["fontSize","13px"]]));
  } else {
    [...filtered].reverse().forEach(b=>listCard.appendChild(buildBetRow(b)));
  }
  div.appendChild(listCard);
  div.appendChild(el("div","","DATI SALVATI • "+state.bets.length+" SCOMMESSE",[["textAlign","center"],["fontSize","9px"],["color","#1e293b"],["padding","14px"],["letterSpacing",".12em"]]));
  return div;
}

// ── BET ROW ───────────────────────────────────────────────────────────────────
function buildBetRow(bet){
  const isPending=bet.result==="pending";
  const catColor=CATS[bet.category]||"#64748b";
  const profit=bet.result==="win"?bet.stake*(bet.odds-1):bet.result==="loss"?-bet.stake:null;

  // Countdown
  let countdown=null,isLive=false;
  if(isPending&&bet.matchDate){
    const target=new Date(`${bet.matchDate}T${bet.matchTime||"00:00"}:00`);
    const diff=target-Date.now();
    countdown=Math.max(diff,0);
    isLive=diff<=0;
  }

  const row=el("div","bet-row");

  // Tags
  const tags=el("div","",[["display","flex"],["gap","6px"],["marginBottom","7px"],["flexWrap","wrap"],["alignItems","center"]]);
  const catTag=el("span","tag",bet.category,[["background",catColor+"22"],["color",catColor],["border","1px solid "+catColor+"44"]]);
  const resColor=bet.result==="win"?"#22c55e":bet.result==="loss"?"#ef4444":isLive?"#ef4444":"#f59e0b";
  const resLabel=bet.result==="win"?"✓ WIN":bet.result==="loss"?"✗ LOSS":isLive?"🔴 LIVE":"⏳ PENDING";
  const resTag=el("span","tag",resLabel,[["background",resColor+"11"],["color",resColor],["border","1px solid "+resColor+"33"]]);
  const dateEl=el("span","",fmtDate(bet.date),[["fontSize","10px"],["color","#475569"]]);
  tags.appendChild(catTag);tags.appendChild(resTag);tags.appendChild(dateEl);
  row.appendChild(tags);

  // Description
  row.appendChild(el("div","",bet.description,[["fontSize","14px"],["color","#cbd5e1"],["marginBottom","5px"]]));

  // Meta
  const meta=el("div","",[["fontSize","11px"],["color","#475569"]]);
  meta.innerHTML=`Stake: <span style="color:#94a3b8">${fmt(bet.stake)}</span> | Quota: <span style="color:#94a3b8">${bet.odds.toFixed(2)}</span>`;
  if(profit!==null){
    const pc=profit>=0?"#22c55e":"#ef4444";
    meta.innerHTML+=` | <span style="color:${pc};font-weight:700">${profit>=0?"+":""}${fmt(profit)}</span>`;
  }
  if(isPending){
    meta.innerHTML+=` | <span style="color:#22c55e">Pot. +${fmt(bet.stake*(bet.odds-1))}</span>`;
  }
  row.appendChild(meta);

  // Countdown
  if(isPending&&countdown!==null){
    const cdEl=el("div","",[["marginTop","6px"],["fontSize","11px"],["color",isLive?"#ef4444":"#f59e0b"],["display","flex"],["alignItems","center"],["gap","5px"]]);
    if(isLive){
      const dot=el("span","",[["width","7px"],["height","7px"],["borderRadius","50%"],["background","#ef4444"],["display","inline-block"],["animation","pulse 1s infinite"],["flexShrink","0"]]);
      cdEl.appendChild(dot);
      cdEl.appendChild(document.createTextNode(" Partita in corso — segna il risultato!"));
    } else {
      cdEl.textContent="⏰ Inizio tra: "+fmtCountdown(countdown);
    }
    row.appendChild(cdEl);
  }

  // Actions
  const actions=el("div","",[["display","flex"],["gap","7px"],["marginTop","12px"],["flexWrap","wrap"]]);
  if(isPending){
    const wBtn=el("button","action-btn","✓ WIN",[["background","#22c55e"],["color","#0a0a0f"],["padding","9px 16px"]]);
    wBtn.dataset.action="win";wBtn.dataset.id=bet.id;
    const lBtn=el("button","action-btn","✗ LOSS",[["background","#ef444422"],["color","#ef4444"],["border","1px solid #ef444444"],["padding","9px 16px"]]);
    lBtn.dataset.action="loss";lBtn.dataset.id=bet.id;
    actions.appendChild(wBtn);actions.appendChild(lBtn);
  }
  const eBtn=el("button","action-btn","Edit",[["background","transparent"],["color","#64748b"],["border","1px solid #1e2533"],["padding","9px 14px"]]);
  eBtn.dataset.action="edit";eBtn.dataset.id=bet.id;
  const dBtn=el("button","action-btn","✕",[["background","transparent"],["color","#ef444488"],["border","1px solid #ef444422"],["padding","9px 12px"]]);
  dBtn.dataset.action="delete";dBtn.dataset.id=bet.id;
  actions.appendChild(eBtn);actions.appendChild(dBtn);
  row.appendChild(actions);

  return row;
}

// ── ADD FORM (TAB) ────────────────────────────────────────────────────────────
function buildAddForm(){
  const div=el("div","",[["padding","16px"]]);
  div.appendChild(el("div","tk","Nuova Scommessa",[["fontSize","24px"],["color","#22c55e"],["marginBottom","20px"]]));

  // Descrizione
  div.appendChild(buildField("Descrizione","input",{type:"text",placeholder:"Es: Juventus vs Milan — 1X",id:"f-desc",value:state.form.description}));

  // Categoria + Data
  const r1=el("div","g2",[["marginBottom","12px"]]);
  r1.appendChild(buildField("Categoria","select",{id:"f-cat",options:Object.keys(CATS),value:state.form.category}));
  r1.appendChild(buildField("Data","input",{type:"date",id:"f-date",value:state.form.date}));
  div.appendChild(r1);

  // Stake + Quota
  const r2=el("div","g2",[["marginBottom","12px"]]);
  r2.appendChild(buildField("Stake (€)","input",{type:"number",placeholder:"200",id:"f-stake",value:state.form.stake}));
  r2.appendChild(buildField("Quota","input",{type:"number",placeholder:"1.85",id:"f-odds",value:state.form.odds,step:"0.01"}));
  div.appendChild(r2);

  // Risultato
  const resLabel=el("div","lbl","Risultato");
  div.appendChild(resLabel);
  const resRow=el("div","",[["display","flex"],["gap","8px"],["marginBottom","14px"]]);
  ["pending","win","loss"].forEach(r=>{
    const isActive=state.form.result===r;
    const bg=isActive?(r==="win"?"#22c55e":r==="loss"?"#ef4444":"#f59e0b"):"transparent";
    const col=isActive?"#0a0a0f":(r==="win"?"#22c55e":r==="loss"?"#ef4444":"#f59e0b");
    const label=r==="pending"?"⏳ Pending":r==="win"?"✓ WIN":"✗ LOSS";
    const btn=el("button","btn",label,[["flex","1"],["background",bg],["color",col],["border","1px solid "+(r==="win"?"#22c55e44":r==="loss"?"#ef444444":"#f59e0b44")],["padding","12px 0"],["fontSize","11px"]]);
    btn.dataset.result=r;
    resRow.appendChild(btn);
  });
  div.appendChild(resRow);

  // Timer (solo pending)
  if(state.form.result==="pending"){
    const timerBox=el("div","",[["background","#080b10"],["border","1px solid #f59e0b22"],["borderRadius","10px"],["padding","14px"],["marginBottom","14px"]]);
    timerBox.appendChild(el("div","","⏰ TIMER PARTITA (opzionale)",[["fontSize","10px"],["color","#f59e0b"],["letterSpacing",".12em"],["marginBottom","10px"]]));
    const tr=el("div","g2");
    tr.appendChild(buildField("Data partita","input",{type:"date",id:"f-matchDate",value:state.form.matchDate}));
    tr.appendChild(buildField("Orario","input",{type:"time",id:"f-matchTime",value:state.form.matchTime}));
    timerBox.appendChild(tr);
    timerBox.appendChild(el("div","","Diventerà 🔴 LIVE all'orario inserito",[["fontSize","10px"],["color","#475569"],["marginTop","8px"]]));
    div.appendChild(timerBox);
  }

  // Preview profit
  if(state.form.stake&&state.form.odds){
    const s=+state.form.stake,o=+state.form.odds,r=state.form.result;
    const preview=el("div","",[["background","#0a0a0f"],["border","1px solid #1e2533"],["borderRadius","8px"],["padding","12px 16px"],["fontSize","13px"],["marginBottom","14px"]]);
    if(r==="win"||r==="pending"){
      preview.innerHTML=`<span style="color:#475569">Vincita potenziale: </span><span style="color:#22c55e;font-weight:700">+${fmt(s*(o-1))}</span>`;
    } else {
      preview.innerHTML=`<span style="color:#475569">Perdita: </span><span style="color:#ef4444;font-weight:700">-${fmt(s)}</span>`;
    }
    div.appendChild(preview);
  }

  // Buttons
  const btns=el("div","",[["display","flex"],["gap","10px"]]);
  const sub=el("button","btn btng","Aggiungi Scommessa",[["flex","2"],["padding","14px 0"],["fontSize","13px"]]);
  sub.id="btn-submit";
  if(!state.form.description||!state.form.stake||!state.form.odds) sub.style.opacity=".45";
  btns.appendChild(sub);
  div.appendChild(btns);

  return div;
}

// ── MODAL (edit) ──────────────────────────────────────────────────────────────
function buildModal(){
  const ov=el("div","overlay");
  const modal=el("div","modal");
  modal.appendChild(el("div","modal-handle"));
  modal.appendChild(el("div","tk","Modifica Scommessa",[["fontSize","22px"],["color","#22c55e"],["marginBottom","18px"]]));

  modal.appendChild(buildField("Descrizione","input",{type:"text",id:"m-desc",value:state.form.description,placeholder:"Descrizione"}));
  const r1=el("div","g2",[["marginBottom","12px"]]);
  r1.appendChild(buildField("Categoria","select",{id:"m-cat",options:Object.keys(CATS),value:state.form.category}));
  r1.appendChild(buildField("Data","input",{type:"date",id:"m-date",value:state.form.date}));
  modal.appendChild(r1);
  const r2=el("div","g2",[["marginBottom","12px"]]);
  r2.appendChild(buildField("Stake (€)","input",{type:"number",id:"m-stake",value:state.form.stake,placeholder:"200"}));
  r2.appendChild(buildField("Quota","input",{type:"number",id:"m-odds",value:state.form.odds,placeholder:"1.85",step:"0.01"}));
  modal.appendChild(r2);

  // Result buttons
  modal.appendChild(el("div","lbl","Risultato"));
  const resRow=el("div","",[["display","flex"],["gap","8px"],["marginBottom","14px"]]);
  ["pending","win","loss"].forEach(r=>{
    const isA=state.form.result===r;
    const bg=isA?(r==="win"?"#22c55e":r==="loss"?"#ef4444":"#f59e0b"):"transparent";
    const col=isA?"#0a0a0f":(r==="win"?"#22c55e":r==="loss"?"#ef4444":"#f59e0b");
    const btn=el("button","btn",r==="pending"?"⏳ Pending":r==="win"?"✓ WIN":"✗ LOSS",[["flex","1"],["background",bg],["color",col],["border","1px solid "+(r==="win"?"#22c55e44":r==="loss"?"#ef444444":"#f59e0b44")],["padding","11px 0"],["fontSize","11px"]]);
    btn.dataset.mresult=r;
    resRow.appendChild(btn);
  });
  modal.appendChild(resRow);

  if(state.form.result==="pending"){
    const tb=el("div","",[["background","#080b10"],["border","1px solid #f59e0b22"],["borderRadius","10px"],["padding","14px"],["marginBottom","14px"]]);
    tb.appendChild(el("div","","⏰ TIMER PARTITA",[["fontSize","10px"],["color","#f59e0b"],["marginBottom","10px"]]));
    const tr=el("div","g2");
    tr.appendChild(buildField("Data","input",{type:"date",id:"m-matchDate",value:state.form.matchDate}));
    tr.appendChild(buildField("Orario","input",{type:"time",id:"m-matchTime",value:state.form.matchTime}));
    tb.appendChild(tr);
    modal.appendChild(tb);
  }

  const btns=el("div","",[["display","flex"],["gap","10px"]]);
  const cancel=el("button","btn btns","Annulla",[["flex","1"],["padding","13px 0"]]);
  cancel.id="btn-cancel";
  const save=el("button","btn btng","Salva",[["flex","2"],["padding","13px 0"]]);
  save.id="btn-save";
  btns.appendChild(cancel);btns.appendChild(save);
  modal.appendChild(btns);
  ov.appendChild(modal);
  ov.id="overlay";
  return ov;
}

function buildField(label,type,opts){
  const wrap=el("div","",[["marginBottom","12px"]]);
  wrap.appendChild(el("div","lbl",label));
  if(type==="select"){
    const sel=document.createElement("select");
    sel.id=opts.id;
    (opts.options||[]).forEach(o=>{
      const op=document.createElement("option");
      op.value=o;op.textContent=o;
      if(o===opts.value)op.selected=true;
      sel.appendChild(op);
    });
    wrap.appendChild(sel);
  } else {
    const inp=document.createElement("input");
    inp.type=opts.type||"text";
    inp.id=opts.id;
    if(opts.placeholder)inp.placeholder=opts.placeholder;
    if(opts.value!==undefined)inp.value=opts.value;
    if(opts.step)inp.step=opts.step;
    wrap.appendChild(inp);
  }
  return wrap;
}

// ── BOTTOM NAV ────────────────────────────────────────────────────────────────
function buildBottomNav(){
  const nav=el("div","bnav");
  const tabs=[{ico:"📊",label:"Dashboard",t:0},{ico:"🎯",label:"Scommesse",t:1},{ico:"➕",label:"Aggiungi",t:2}];
  tabs.forEach(tab=>{
    const btn=el("div","bnav-btn"+(state.tab===tab.t?" active":""));
    btn.appendChild(el("span","ico",tab.ico));
    btn.appendChild(el("span","",tab.label));
    btn.dataset.tab=tab.t;
    nav.appendChild(btn);
  });
  return nav;
}

// ── HELPERS ───────────────────────────────────────────────────────────────────
function el(tag,cls,text,styles){
  const e=document.createElement(tag||"div");
  if(cls) e.className=cls;
  if(text&&typeof text==="string") e.textContent=text;
  if(Array.isArray(text)) text.forEach(([k,v])=>e.style[k]=v);
  if(Array.isArray(styles)) styles.forEach(([k,v])=>e.style[k]=v);
  return e;
}

// ── EVENT DELEGATION ──────────────────────────────────────────────────────────
function attachEvents(){
  document.getElementById("app").addEventListener("click",e=>{
    const t=e.target;

    // Bottom nav
    if(t.closest(".bnav-btn")){
      const tab=+t.closest(".bnav-btn").dataset.tab;
      state.tab=tab;
      if(tab===2){state.editId=null;state.form=emptyForm();}
      render();return;
    }

    // Filter buttons
    if(t.dataset.filter){state.filter=t.dataset.filter;render();return;}

    // Result select in add form
    if(t.dataset.result){state.form.result=t.dataset.result;render();return;}

    // Result select in modal
    if(t.dataset.mresult){state.form.result=t.dataset.mresult;render();return;}

    // Bet actions
    if(t.dataset.action){
      const id=+t.dataset.id;
      if(t.dataset.action==="win"){setResult(id,"win");return;}
      if(t.dataset.action==="loss"){setResult(id,"loss");return;}
      if(t.dataset.action==="edit"){
        const bet=state.bets.find(b=>b.id===id);
        if(bet){state.form={...bet,stake:String(bet.stake),odds:String(bet.odds)};state.editId=id;state.showForm=true;render();}
        return;
      }
      if(t.dataset.action==="delete"){deleteBet(id);return;}
    }

    // Submit add form
    if(t.id==="btn-submit"){
      collectForm("f-");
      submitForm();return;
    }
    // Modal save
    if(t.id==="btn-save"){collectForm("m-");submitForm();return;}
    // Modal cancel
    if(t.id==="btn-cancel"){closeForm();return;}
    // Overlay close
    if(t.id==="overlay"){closeForm();return;}
  });

  document.getElementById("app").addEventListener("change",e=>{
    const id=e.target.id;
    // Live update form fields
    if(id==="f-desc"||id==="m-desc") state.form.description=e.target.value;
    if(id==="f-cat"||id==="m-cat") state.form.category=e.target.value;
    if(id==="f-date"||id==="m-date") state.form.date=e.target.value;
    if(id==="f-stake"||id==="m-stake") state.form.stake=e.target.value;
    if(id==="f-odds"||id==="m-odds") state.form.odds=e.target.value;
    if(id==="f-matchDate"||id==="m-matchDate") state.form.matchDate=e.target.value;
    if(id==="f-matchTime"||id==="m-matchTime") state.form.matchTime=e.target.value;
    // Re-render for preview updates
    if(id==="f-stake"||id==="f-odds"||id==="m-stake"||id==="m-odds") render();
  });

  document.getElementById("app").addEventListener("input",e=>{
    const id=e.target.id;
    if(id==="f-desc"){state.form.description=e.target.value;}
    if(id==="f-stake"){state.form.stake=e.target.value;render();}
    if(id==="f-odds"){state.form.odds=e.target.value;render();}
    if(id==="m-desc"){state.form.description=e.target.value;}
    if(id==="m-stake"){state.form.stake=e.target.value;}
    if(id==="m-odds"){state.form.odds=e.target.value;}
  });
}

function collectForm(prefix){
  const g=id=>document.getElementById(prefix+id);
  if(g("desc")) state.form.description=g("desc").value;
  if(g("cat")) state.form.category=g("cat").value;
  if(g("date")) state.form.date=g("date").value;
  if(g("stake")) state.form.stake=g("stake").value;
  if(g("odds")) state.form.odds=g("odds").value;
  if(g("matchDate")) state.form.matchDate=g("matchDate").value;
  if(g("matchTime")) state.form.matchTime=g("matchTime").value;
}

// ── BOOT ──────────────────────────────────────────────────────────────────────
render();
</script>
</body>
</html>
