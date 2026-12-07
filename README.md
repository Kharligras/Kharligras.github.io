# Kharligras.github.io

<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Diagramme de Gantt</title>
<style>
:root{--bg:#f3f4f1;--sf:#fff;--tx:#1b2320;--mu:#68716c;--bd:#dde1dc;--wk:#eef0ec;--ac:#1f6f5c;--td:#d6336c;--lw:190px;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#151a18;--sf:#1d2421;--tx:#e8ede9;--mu:#929d96;--bd:#2d3733;--wk:#19201d;--ac:#4cc3a4;--td:#ff7aa8;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#151a18;--sf:#1d2421;--tx:#e8ede9;--mu:#929d96;--bd:#2d3733;--wk:#19201d;--ac:#4cc3a4;--td:#ff7aa8;color-scheme:dark}
*{box-sizing:border-box}
html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--tx);font:14px/1.4 "Segoe UI",system-ui,-apple-system,sans-serif}
.app{display:flex;flex-direction:column;height:100%}
.bar0{display:flex;flex-wrap:wrap;gap:8px;align-items:center;padding:12px 14px;border-bottom:1px solid var(--bd);background:var(--sf)}
#title{font:700 20px Georgia,"Times New Roman",serif;border:0;background:transparent;color:var(--tx);min-width:0;flex:1 1 180px;padding:4px 2px;border-bottom:2px solid transparent}
#title:focus{outline:none;border-color:var(--ac)}
.btns{display:flex;gap:6px;flex-wrap:wrap}
button{font:inherit;color:var(--tx);background:var(--sf);border:1px solid var(--bd);border-radius:8px;padding:6px 11px;cursor:pointer}
button:hover{border-color:var(--ac)}
button:focus-visible,input:focus-visible,textarea:focus-visible{outline:2px solid var(--ac);outline-offset:1px}
.pri{background:var(--ac);border-color:var(--ac);color:#fff;font-weight:600}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) .pri{color:#0c1512}}
.stats{padding:7px 14px;color:var(--mu);font-size:13px;border-bottom:1px solid var(--bd)}
.tab.active{background:var(--ac);border-color:var(--ac);color:#fff}
.chart.queue{background:var(--bg)}
.queue-list{max-width:900px;margin:0 auto;padding:18px;display:grid;gap:8px}
.queue-item{display:flex;align-items:center;gap:12px;padding:13px 15px;background:var(--sf);border:1px solid var(--bd);border-left:4px solid var(--c);border-radius:8px;cursor:pointer}
.queue-item:hover{border-color:var(--ac)}
.queue-item b{flex:1}
.queue-item small{color:var(--mu)}
.chart{flex:1;overflow:auto;position:relative;background:var(--sf)}
.inner{position:relative;min-height:100%}
.head{display:flex;position:sticky;top:0;z-index:6;background:var(--sf);border-bottom:1px solid var(--bd)}
.corner{position:sticky;left:0;z-index:7;width:var(--lw);flex:none;background:var(--sf);border-right:1px solid var(--bd);padding:8px 12px;font-weight:600;display:flex;align-items:flex-end;position:sticky}
.col-resize{position:absolute;right:-4px;top:0;bottom:0;width:9px;z-index:9;cursor:col-resize;touch-action:none}
.col-resize::after{content:"";position:absolute;top:0;bottom:0;left:4px;width:1px;background:var(--bd)}
.col-resize:hover::after,.col-resize:focus-visible::after{width:3px;left:3px;background:var(--ac)}
.mos,.dys{display:flex}
.mo{flex:none;padding:4px 8px;font-weight:600;border-left:1px solid var(--bd);white-space:nowrap;overflow:hidden}
.dy{flex:none;text-align:center;font-size:11px;color:var(--mu);height:22px;line-height:22px;overflow:hidden}
.dy.we{background:var(--wk)}
.dy.td{color:#fff;background:var(--td);font-weight:700;border-radius:4px}
.body{position:relative}
.grid{position:absolute;top:0;bottom:0;left:var(--lw);z-index:0;pointer-events:none}
.grid i{position:absolute;top:0;bottom:0;background:var(--wk)}
.grid b{position:absolute;top:0;bottom:0;width:2px;margin-left:-1px;background:var(--td);opacity:.8}
.row{display:flex;height:44px;border-bottom:1px solid var(--bd);position:relative}
.lbl{position:sticky;left:0;z-index:3;width:var(--lw);flex:none;background:var(--sf);border-right:1px solid var(--bd);display:flex;align-items:center;gap:4px;padding:0 6px 0 12px}
.nm{flex:1;min-width:0;cursor:pointer}
.nm b{display:block;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.nm small{color:var(--mu);font-size:11px}
.mv{display:flex;flex-direction:column}
.mv button{padding:0 5px;font-size:10px;line-height:15px;border-radius:4px;border-color:transparent;color:var(--mu)}
.track{position:relative;flex:none}
.gb{position:absolute;top:8px;height:28px;border-radius:7px;z-index:2;cursor:grab;touch-action:none;overflow:hidden;color:#fff;font-size:12px;font-weight:600;display:flex;align-items:center;padding:0 10px;user-select:none;box-shadow:0 1px 2px rgba(0,0,0,.25)}
.gb:active{cursor:grabbing}
.pg{position:absolute;left:0;top:0;bottom:0;background:rgba(0,0,0,.28);pointer-events:none}
.gb span{position:relative;pointer-events:none;white-space:nowrap}
.gb i{position:absolute;top:0;bottom:0;width:9px;cursor:ew-resize}
.gb i.l{left:0}.gb i.r{right:0}
.gb i:hover{background:rgba(255,255,255,.35)}
.empty{padding:28px 16px;color:var(--mu)}
.ar{position:absolute;top:0;left:var(--lw);z-index:4;pointer-events:none;fill:var(--tx);stroke:var(--tx);stroke-width:1.5}
.nd{position:sticky;left:calc(var(--lw) + 12px);display:inline-block;margin-top:13px;color:var(--mu);font-size:12px;cursor:pointer;white-space:nowrap}
dialog{border:1px solid var(--bd);border-radius:14px;background:var(--sf);color:var(--tx);padding:18px;width:min(420px,92vw)}
dialog::backdrop{background:rgba(0,0,0,.45)}
dialog h2{margin:0 0 12px;font:700 18px Georgia,serif}
.f{display:grid;gap:10px}
.f label{display:grid;gap:3px;color:var(--mu);font-size:12px}
.f input,.f textarea,.f select{font:inherit;color:var(--tx);background:var(--bg);border:1px solid var(--bd);border-radius:8px;padding:7px 9px;width:100%}
.f input[type=color]{padding:2px;height:36px}
.two{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.act{display:flex;gap:8px;margin-top:14px;justify-content:flex-end;flex-wrap:wrap}
.dng{color:#c92a2a;margin-right:auto}
.lt{color:var(--mu);font-size:12px;margin-bottom:3px}
.chk{max-height:128px;overflow:auto;border:1px solid var(--bd);border-radius:8px;padding:6px 9px;background:var(--bg);display:grid;gap:4px}
.f .ck{display:flex;gap:8px;align-items:center;color:var(--tx);font-size:14px;cursor:pointer}
.f .ck input{width:auto;padding:0}
.chart.bk{background-image:radial-gradient(var(--bd) 1px,transparent 1px);background-size:22px 22px}
.bv{position:relative}
.bv svg{position:absolute;left:0;top:0;pointer-events:none;overflow:visible}
.bv path{fill:none;stroke:var(--mu);stroke-width:1.6}
.bv path.hd{fill:var(--mu);stroke:none}
.nb{position:absolute;z-index:1;background:var(--sf);border:1px solid var(--bd);border-left:6px solid var(--c);border-radius:10px;padding:8px 10px;cursor:pointer;display:flex;flex-direction:column;justify-content:center;gap:2px;box-shadow:0 1px 3px rgba(0,0,0,.12)}
.nb:hover{box-shadow:0 0 0 2px var(--c)}
.nb b{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.nb small{color:var(--mu);font-size:11px}
.nb .pr{display:flex;align-items:center;gap:6px;margin-top:3px}
.nb .pb{flex:1;height:5px;border-radius:3px;background:var(--wk);overflow:hidden}
.nb .pb i{display:block;height:100%;background:var(--c)}
.nb em{font-style:normal;font-size:11px;color:var(--mu)}
.nb .rz{position:absolute;right:3px;bottom:3px;width:16px;height:16px;cursor:nwse-resize;touch-action:none;background:linear-gradient(135deg,transparent 45%,var(--mu) 45% 55%,transparent 55% 70%,var(--mu) 70% 80%,transparent 80%)}
.gr{cursor:grab;touch-action:none;color:var(--mu);user-select:none;padding:6px 2px;font-size:12px;letter-spacing:-2px}
.row{transition:transform .12s}
.prow{display:flex;align-items:center;border-bottom:1px solid var(--bd);background:var(--wk);min-height:36px}
.prow .pwrap{position:sticky;left:0;display:flex;align-items:center;gap:8px;padding:5px 12px;white-space:nowrap}
.pc{cursor:pointer;width:14px;display:inline-block;text-align:center;color:var(--mu);user-select:none}
.pn{cursor:pointer;font-weight:700}
.pn:hover{text-decoration:underline}
.prow small{color:var(--mu)}
.padd{margin-left:4px;padding:2px 9px;font-size:12px;border-radius:6px}
.qprow{background:var(--wk);border:1px solid var(--bd);border-radius:8px;padding:9px 12px;display:flex;align-items:center;gap:8px;font-weight:700;cursor:default}
.qprow small{font-weight:400}
.row.lift{transition:none;z-index:8;background:var(--sf);box-shadow:0 4px 14px rgba(0,0,0,.25)}
.err{color:#c92a2a;font-size:12px;min-height:16px;margin-top:6px}
@media (max-width:640px){:root{--lw:128px}.nm small{display:none}.mv{display:none}}
.calpop{position:fixed;z-index:50;background:var(--sf);border:1px solid var(--bd);border-radius:10px;box-shadow:0 8px 24px rgba(0,0,0,.3);padding:8px;width:220px}
.calhd{display:flex;align-items:center;justify-content:space-between;margin-bottom:6px;font-weight:700}
.calnav{border:0;background:transparent;font-size:16px;line-height:1;padding:2px 9px;cursor:pointer;border-radius:6px;color:var(--tx)}
.calnav:hover{background:var(--wk)}
.calwd{display:grid;grid-template-columns:repeat(7,1fr);text-align:center;font-size:11px;color:var(--mu);margin-bottom:2px}
.calgrid{display:grid;grid-template-columns:repeat(7,1fr);gap:2px}
.calgrid .cd{border:0;background:transparent;padding:5px 0;border-radius:6px;cursor:pointer;color:var(--tx);font:inherit}
.calgrid .cd:hover{background:var(--wk)}
.calgrid .cd.sel{background:var(--ac);color:#fff;font-weight:700}
.calgrid .cd.tdy:not(.sel){outline:1px solid var(--ac);outline-offset:-1px}
.calgrid .cde{visibility:hidden}
#fs,#fe{cursor:pointer}
</style>
</head>
<body>
<div class="app">
  <div class="bar0">
    <input id="title" aria-label="Nom du projet" value="Mon projet">
    <div class="btns">
      <button class="pri" id="add">+ Tâche</button>
      <button id="projects">Projets</button>
      <button class="tab active" id="viewGantt" type="button">Vue Gantt</button>
      <button class="tab" id="viewBlocks" type="button">Vue blocs</button>
      <input type="range" id="zs" min="6" max="64" title="Largeur des jours" aria-label="Largeur des jours" style="width:90px">
      <button id="zo" aria-label="Zoom arrière">−</button>
      <button id="zi" aria-label="Zoom avant">+</button>
      <button id="now">Aujourd’hui</button>
      <button id="data">Données</button>
    </div>
  </div>
  <div class="stats" id="stats"></div>
  <div class="chart" id="chart"></div>
</div>

<dialog id="dlg">
  <h2 id="dh">Tâche</h2>
  <div class="f">
    <label>Nom<input id="fn" maxlength="80"></label>
    <div class="two">
      <label>Début<input id="fs" type="text" readonly placeholder="jj/mm/aaaa" autocomplete="off"></label>
      <label>Fin<input id="fe" type="text" readonly placeholder="jj/mm/aaaa" autocomplete="off"></label>
    </div>
    <div id="calpop" class="calpop" hidden></div>
    <label>Projet<select id="fpj"></select></label>
    <div><div class="lt">Commence après la fin de (une ou plusieurs tâches)</div><div id="fd" class="chk"></div></div>
    <div class="two">
      <label>Avancement : <span id="pv">0</span> %<input id="fp" type="range" min="0" max="100" step="5"></label>
      <label>Couleur<input id="fc" type="color"></label>
    </div>
  </div>
  <div class="err" id="er"></div>
  <div class="act">
    <button class="dng" id="del">Supprimer</button>
    <button id="nd">Retirer les dates</button>
    <button id="cx">Annuler</button>
    <button class="pri" id="ok">Enregistrer</button>
  </div>
</dialog>

<dialog id="pdlg">
  <h2>Projets</h2>
  <div class="f">
    <label>Nouveau projet<input id="pnn" maxlength="60" placeholder="Nom du projet"></label>
  </div>
  <div class="err" id="per"></div>
  <div class="act"><button id="pcx">Fermer</button><button class="pri" id="pok">Ajouter</button></div>
  <div id="plist" class="chk" style="margin-top:10px"></div>
</dialog>

<dialog id="dd">
  <h2>Sauvegarde du projet</h2>
  <div class="f">
    <label>Copiez ce texte pour sauvegarder, ou collez-en un pour importer
      <textarea id="js" rows="9" spellcheck="false"></textarea>
    </label>
  </div>
  <div class="err" id="er2"></div>
  <div class="act">
    <button id="cp">Copier</button>
    <button id="im" class="pri">Importer</button>
    <button id="cd">Fermer</button>
  </div>
</dialog>

<script>
const $=s=>document.querySelector(s);
const D=864e5,KEY="gantt-v1";
const MOIS=["janv.","févr.","mars","avr.","mai","juin","juil.","août","sept.","oct.","nov.","déc."];
const pd=s=>{const[y,m,d]=s.split("-").map(Number);return Date.UTC(y,m-1,d)/D};
const fd=n=>new Date(n*D).toISOString().slice(0,10);
const fmt=n=>{const d=new Date(n*D),dd=String(d.getUTCDate()).padStart(2,"0"),mm=String(d.getUTCMonth()+1).padStart(2,"0");return dd+"/"+mm+"/"+d.getUTCFullYear()};
const esc=s=>String(s).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const uid=()=>Math.random().toString(36).slice(2,9);
const okd=v=>/^\d{4}-\d{2}-\d{2}$/.test(v)?v:"";
const rng=t=>{if(!t.start&&!t.end)return null;const s=t.start?pd(t.start):pd(t.end),e=t.end?pd(t.end):s;return[Math.min(s,e),Math.max(s,e)]};
const today=Math.floor((Date.now()-new Date().getTimezoneOffset()*6e4)/D);
let MIN=0,editing=null,S=load();
let curProj=S.projects[0].id;

function seed(){
  const t=(n,a,b,p,c)=>({id:uid(),name:n,start:fd(today+a),end:fd(today+b),progress:p,color:c,projectId:"p0"});
  return{title:"Mon projet",zoom:28,projects:[{id:"p0",name:"Projet principal",collapsed:false}],tasks:[
    t("Cadrage et objectifs",-4,0,100,"#1f6f5c"),
    t("Conception",1,8,60,"#3b6fd4"),
    t("Réalisation",6,20,25,"#c9680a"),
    t("Tests et corrections",18,25,0,"#8e44ad"),
    t("Livraison",26,28,0,"#d6336c")]};
}
function load(){
  try{const r=localStorage.getItem(KEY);if(r){const o=JSON.parse(r);if(o&&Array.isArray(o.tasks)){
    o.tasks.forEach(t=>{if(!Array.isArray(t.deps))t.deps=t.dep?[t.dep]:[];delete t.dep});
    if(!Array.isArray(o.projects)||!o.projects.length)o.projects=[{id:"p0",name:"Projet principal",collapsed:false}];
    o.projects.forEach(p=>{if(typeof p.collapsed!=="boolean")p.collapsed=false});
    o.tasks.forEach(t=>{if(!o.projects.find(p=>p.id===t.projectId))t.projectId=o.projects[0].id});
    return o;
  }}}catch(e){}
  return seed();
}
function save(){try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}}

function visibleTasks(){
  if(S.projects.length<=1)return S.tasks.slice().sort(byDate);
  const hidden=new Set(S.projects.filter(p=>p.collapsed).map(p=>p.id));
  return S.tasks.filter(t=>!hidden.has(t.projectId||S.projects[0].id)).sort(byDate);
}
function queueItemHtml(t){
  return `<div class="queue-item" data-e="${t.id}" style="--c:${esc(t.color)}"><b>${esc(t.name)}</b><small>${t.progress}% terminé${(t.deps||[]).length?" · avec dépendance":""}</small></div>`;
}
function byDate(a,b){return ganttDay(a)-ganttDay(b)}
function render(){
  sched();save();syncView();
  const T=S.tasks,w=S.zoom;
  if(S.view==="queue"){
    const pending=T.filter(t=>!rng(t));
    let html="";
    if(S.projects.length>1){
      S.projects.forEach(p=>{
        const items=pending.filter(t=>(t.projectId||S.projects[0].id)===p.id);
        html+=`<div class="qprow"><span class="pc" data-pc="${p.id}">${p.collapsed?"▸":"▾"}</span><b class="pn" data-pe="${p.id}">${esc(p.name)}</b><small>${items.length} tâche${items.length>1?"s":""} à planifier</small><button class="padd" data-pa="${p.id}" type="button">+ Tâche</button></div>`;
        if(!p.collapsed)html+=items.map(queueItemHtml).join("");
      });
    }else{
      html=pending.map(queueItemHtml).join("");
    }
    $("#chart").innerHTML=html?`<div class="queue-list">${html}</div>`:'<div class="empty">Aucune tâche à planifier. Cliquez sur « + Tâche » pour en ajouter une.</div>';
    $("#stats").textContent=`${pending.length} tâche${pending.length===1?"":"s"} à planifier`;
    return;
  }
  let min=today-3,max=today+27;
  T.forEach(t=>{const r=rng(t);if(r){min=Math.min(min,r[0]-3);max=Math.max(max,r[1]+7)}else{const d=ganttDay(t);min=Math.min(min,d-3);max=Math.max(max,d+7)}});
  MIN=min;
  const n=max-min+1,W=n*w;
  let mh="",dh="",wk="";
  for(let i=0;i<n;){
    const m=new Date((min+i)*D).getUTCMonth(),y=new Date((min+i)*D).getUTCFullYear();
    let j=i;while(j<n&&new Date((min+j)*D).getUTCMonth()===m)j++;
    mh+=`<div class="mo" style="width:${(j-i)*w}px">${MOIS[m]} ${y}</div>`;i=j;
  }
  for(let i=0;i<n;i++){
    const d=new Date((min+i)*D),dow=d.getUTCDay(),we=dow===0||dow===6;
    dh+=`<div class="dy${we?" we":""}${min+i===today?" td":""}" style="width:${w}px">${w>=20?d.getUTCDate():""}</div>`;
    if(we)wk+=`<i style="left:${i*w}px;width:${w}px"></i>`;
  }
  wk+=`<b style="left:${(today-min+.5)*w}px"></b>`;
  const grouped=S.projects.length>1;
  let seq=[];
  if(grouped){
    S.projects.forEach(p=>{
      const pts=S.tasks.filter(t=>(t.projectId||S.projects[0].id)===p.id).sort(byDate);
      seq.push({kind:"header",p,count:pts.length});
      if(!p.collapsed)pts.forEach(t=>seq.push({kind:"task",t}));
    });
  }else{
    T.slice().sort(byDate).forEach(t=>seq.push({kind:"task",t}));
  }
  let y=0;const topY={};
  seq.forEach(it=>{if(it.kind==="task"){topY[it.t.id]=y;y+=44}else{y+=36}});
  const totalH=y;
  let rows=seq.map(it=>{
    if(it.kind==="header"){
      const p=it.p;
      return `<div class="prow"><div class="pwrap"><span class="pc" data-pc="${p.id}" title="Afficher/masquer les tâches">${p.collapsed?"▸":"▾"}</span><b class="pn" data-pe="${p.id}" title="Gérer les projets">${esc(p.name)}</b><small>${it.count} tâche${it.count>1?"s":""}</small><button class="padd" data-pa="${p.id}" type="button">+ Tâche</button></div></div>`;
    }
    const t=it.t,r=rng(t),v=r||[ganttDay(t),ganttDay(t)],s=v[0],e=v[1];
    return`<div class="row" data-t="${t.id}"><div class="lbl"><div class="nm" data-e="${t.id}"><b>${(t.deps||[]).length?"↳ ":""}${esc(t.name)}</b><small id="d-${t.id}">${r?fmt(s)+" → "+fmt(e):"Sans dates"}</small></div></div><div class="track" style="width:${W}px"><div class="gb${r?"":" undated"}" data-id="${t.id}" title="${r?"":"Tâche sans date (affichage sur aujourd’hui)"}" style="left:${(s-min)*w}px;width:${(e-s+1)*w}px;background:${esc(t.color)}"><div class="pg" style="width:${t.progress}%"></div><i class="l"></i><span>${t.progress}%</span><i class="r"></i></div></div></div>`;
  }).join("");
  if(!seq.length)rows=`<div class="empty">Aucune tâche pour l’instant. Ajoutez-en une avec « + Tâche ».</div>`;
  let ar="";
  seq.forEach(it=>{
    if(it.kind!=="task")return;
    const t=it.t,b=rng(t);if(!b)return;
    const i=topY[t.id];
    (t.deps||[]).forEach(d=>{
      if(!(d in topY))return;
      const src=S.tasks.find(x=>x.id===d);const a=src&&rng(src);if(!a)return;
      const j=topY[d];
      const x1=(a[1]-min+1)*w-6,x2=(b[0]-min)*w,y2=i+22,y1=j+(i>j?36:8);
      ar+=`<path fill="none" d="M${x1} ${y1}V${y2}H${x2}"/><path stroke="none" d="M${x2} ${y2}l-5 -3.5v7z"/>`;
    });
  });
  $("#chart").innerHTML=S.view==="blocks"?blocksHTML(visibleTasks()):`<div class="inner" style="width:calc(var(--lw) + ${W}px)"><div class="head"><div class="corner">Tâches<div class="col-resize" role="separator" aria-orientation="vertical" aria-label="Redimensionner la colonne des tâches" aria-valuemin="140" aria-valuemax="520" tabindex="0"></div></div><div><div class="mos">${mh}</div><div class="dys">${dh}</div></div></div><div class="body"><div class="grid" style="width:${W}px">${wk}</div>${rows}<svg class="ar" width="${W}" height="${totalH}">${ar}</svg></div></div>`;
  let tot=0,done=0,a=1e9,b=-1e9;
  T.forEach(t=>{const r=rng(t);if(!r)return;const s=r[0],e=r[1],l=e-s+1;tot+=l;done+=l*t.progress/100;a=Math.min(a,s);b=Math.max(b,e)});
  $("#stats").textContent=tot?`${T.length} tâche${T.length>1?"s":""} · avancement global ${Math.round(done/tot*100)} % · du ${fmt(a)} au ${fmt(b)} (${b-a+1} jours)`:T.length?`${T.length} tâche${T.length>1?"s":""}, aucune planifiée`:"Projet vide";
}
function goToday(){if(S.view==="blocks"){$("#chart").scrollLeft=0;return}$("#chart").scrollLeft=Math.max(0,(today-MIN)*S.zoom-120)}

/* Liens entre tâches */
function sched(){
  for(let k=0;k<=S.tasks.length;k++){
    let ch=false;
    S.tasks.forEach(t=>{
      const m=depEnd(t);
      if(m===null)return;
      const r=rng(t);
      if(!r)return;
      if(r[0]<m){t.start=fd(m);t.end=fd(m+r[1]-r[0]);ch=true}
    });
    if(!ch)break;
  }
}
function depEnd(t){
  let m=null;
  (t.deps||[]).forEach(d=>{const p=S.tasks.find(x=>x.id===d),r=p&&rng(p);if(r&&(m===null||r[1]+1>m))m=r[1]+1});
  return m;
}
function ganttDay(t,seen=new Set()){
  const r=rng(t);if(r)return r[0];
  if(seen.has(t.id))return today;
  seen.add(t.id);
  let day=today;
  (t.deps||[]).forEach(d=>{
    const p=S.tasks.find(x=>x.id===d);if(!p)return;
    const pr=rng(p),end=pr?pr[1]:ganttDay(p,seen);
    day=Math.max(day,end+1);
  });
  seen.delete(t.id);
  return day;
}
function syncView(){
  const gantt=S.view==="gantt",blocks=S.view==="blocks";
  const fallback=matchMedia("(max-width:640px)").matches?140:190;
  const lw=Math.max(140,Math.min(520,Number(S.taskWidth)||fallback));
  document.documentElement.style.setProperty("--lw",lw+"px");
  $("#chart").classList.toggle("bk",blocks);
  $("#chart").classList.toggle("queue",S.view==="queue");
  [["viewGantt","gantt"],["viewBlocks","blocks"]].forEach(([id,v])=>$("#"+id).classList.toggle("active",S.view===v));
  ["zo","zi","now","zs"].forEach(i=>$("#"+i).style.display=gantt?"":"none");
  $("#zs").value=S.zoom;
}
function blayout(T){
  const P=24,GY=22,DH=16,lv={};
  const lev=(t,s)=>{
    if(lv[t.id]!==undefined)return lv[t.id];
    if(s.has(t.id))return 0;
    s.add(t.id);let m=0;
    (t.deps||[]).forEach(d=>{const p=T.find(x=>x.id===d);if(p)m=Math.max(m,lev(p,s)+1)});
    s.delete(t.id);return lv[t.id]=m;
  };
  T.forEach(t=>lev(t,new Set()));
  const nc=Math.max(...T.map(t=>lv[t.id]))+1,cols=Array.from({length:nc},()=>[]),it={},chains=[];
  T.forEach((t,i)=>{const o={t,w:t.bw||190,h:t.bh||74,c:lv[t.id],ord:i,pre:[]};it[t.id]=o;cols[o.c].push(o)});
  T.forEach(t=>(t.deps||[]).forEach(d=>{
    const p=it[d],q=it[t.id];if(!p||p.c>=q.c)return;
    const cn=[p];let prev=p;
    for(let c=p.c+1;c<q.c;c++){const m={dummy:1,w:0,h:DH,c,ord:1e6,pre:[prev]};cols[c].push(m);cn.push(m);prev=m}
    q.pre.push(prev);cn.push(q);chains.push(cn);
  }));
  let H=0;
  cols.forEach(col=>{
    col.forEach(o=>{o.k=o.pre.length?o.pre.reduce((s,q)=>s+q.y+q.h/2,0)/o.pre.length:o.ord*1000});
    let y=P;
    col.sort((a,b)=>a.k-b.k||a.ord-b.ord).forEach(o=>{o.y=y;y+=o.h+GY});
    H=Math.max(H,y-GY+P);
  });
  const colW=cols.map(col=>Math.max(24,...col.map(o=>o.w))),hops=cols.map(()=>[]);
  chains.forEach(cn=>{cn.xs=[];for(let i=0;i<cn.length-1;i++)hops[cn[i].c].push({cn,i,y:cn[i].y+cn[i].h/2})});
  const gap=hops.map(h=>Math.max(70,30+h.length*14)),colX=[];
  let x=P;
  cols.forEach((_,c)=>{colX[c]=x;x+=colW[c]+gap[c]});
  const W=x-gap[nc-1]+P;
  hops.forEach((hs,c)=>{hs.sort((a,b)=>a.y-b.y).forEach((h,k)=>{h.cn.xs[h.i]=colX[c]+colW[c]+gap[c]*(k+1)/(hs.length+1)})});
  const pos={};
  cols.forEach((col,c)=>col.forEach(o=>{o.x=colX[c];if(!o.dummy)pos[o.t.id]={x:o.x,y:o.y,w:o.w,h:o.h}}));
  let svg="";
  chains.forEach(cn=>{
    const col=esc(cn[0].t.color);let d="";
    for(let i=0;i<cn.length-1;i++){
      const u=cn[i],v=cn[i+1];
      d+=(i?`H${colX[u.c]+colW[u.c]}`:`M${u.x+u.w} ${u.y+u.h/2}`)+`H${cn.xs[i]}V${v.y+v.h/2}H${v.x}`;
    }
    const e=cn[cn.length-1];
    svg+=`<path d="${d}" style="stroke:${col}"/><path class="hd" d="M${e.x} ${e.y+e.h/2}l-9 -5v10z" style="fill:${col}"/>`;
  });
  return{W,H,pos,svg};
}
function blocksHTML(T){
  if(!T.length)return'<div class="empty">Aucune tâche pour l’instant. Ajoutez-en une avec « + Tâche ».</div>';
  const L=blayout(T);let nd="";
  T.forEach(t=>{
    const b=L.pos[t.id],r=rng(t);
    nd+=`<div class="nb" data-e="${t.id}" style="left:${b.x}px;top:${b.y}px;width:${b.w}px;height:${b.h}px;--c:${esc(t.color)}"><b>${esc(t.name)}</b><small>${r?fmt(r[0])+" → "+fmt(r[1]):"Sans dates"}</small><div class="pr"><div class="pb"><i style="width:${t.progress}%"></i></div><em>${t.progress} %</em></div><span class="rz" title="Glisser pour redimensionner"></span></div>`;
  });
  return`<div class="bv" style="width:${L.W}px;height:${L.H}px"><svg width="${L.W}" height="${L.H}">${L.svg}</svg>${nd}</div>`;
}
function applyBlocks(){
  const bv=$("#chart .bv");if(!bv)return;
  const VT=visibleTasks();
  const L=blayout(VT),sv=bv.querySelector("svg");
  bv.style.width=L.W+"px";bv.style.height=L.H+"px";
  sv.setAttribute("width",L.W);sv.setAttribute("height",L.H);sv.innerHTML=L.svg;
  VT.forEach(t=>{
    const n=bv.querySelector(`.nb[data-e="${t.id}"]`),p=L.pos[t.id];if(!n||!p)return;
    n.style.left=p.x+"px";n.style.top=p.y+"px";n.style.width=p.w+"px";n.style.height=p.h+"px";
  });
}
function descends(x,id){
  const seen=new Set(),st=[x];
  while(st.length){
    const c=st.pop();
    if(!c||seen.has(c.id))continue;
    if(c.id===id)return true;
    seen.add(c.id);
    (c.deps||[]).forEach(d=>st.push(S.tasks.find(y=>y.id===d)));
  }
  return false;
}
function fillDep(id,cur,pj){
  const l=S.tasks.filter(x=>x.id!==id&&!(id&&descends(x,id))&&(x.projectId||S.projects[0].id)===pj);
  $("#fd").innerHTML=l.length?l.map(x=>`<label class="ck"><input type="checkbox" value="${x.id}"${cur.includes(x.id)?" checked":""}>${esc(x.name)}</label>`).join(""):'<small>Aucune autre tâche dans ce projet.</small>';
}

/* Glisser-déposer des barres */
let drag=null;
const ch=$("#chart");
ch.addEventListener("pointerdown",e=>{
  const b=e.target.closest(".gb");if(!b)return;
  const t=S.tasks.find(x=>x.id===b.dataset.id),q=rng(t)||[today,today];
  drag={t,x:e.clientX,s:q[0],e:q[1],moved:false,m:e.target.classList.contains("l")?"l":e.target.classList.contains("r")?"r":"m"};
  b.setPointerCapture(e.pointerId);
});
ch.addEventListener("pointermove",e=>{
  if(!drag)return;
  const dx=e.clientX-drag.x;
  if(Math.abs(dx)>3)drag.moved=true;
  if(!drag.moved)return;
  const dd=Math.round(dx/S.zoom);let s=drag.s,en=drag.e;
  if(drag.m==="m"){s+=dd;en+=dd}else if(drag.m==="l")s=Math.min(s+dd,en);else en=Math.max(en+dd,s);
  const dm=depEnd(drag.t);
  if(dm!==null&&s<dm){if(drag.m==="m")en+=dm-s;s=dm}
  drag.t.start=fd(s);drag.t.end=fd(en);
  const b=ch.querySelector(`.gb[data-id="${drag.t.id}"]`);
  b.style.left=(s-MIN)*S.zoom+"px";b.style.width=(en-s+1)*S.zoom+"px";
  $("#d-"+drag.t.id).textContent=fmt(s)+" → "+fmt(en);
});
ch.addEventListener("pointerup",()=>{
  if(!drag)return;const d=drag;drag=null;
  if(d.moved){save();render()}else openEdit(d.t.id);
});
ch.addEventListener("click",e=>{
  const pc=e.target.closest("[data-pc]");
  if(pc){const p=S.projects.find(x=>x.id===pc.dataset.pc);if(p){p.collapsed=!p.collapsed;save();render()}return;}
  const pa=e.target.closest("[data-pa]");
  if(pa){curProj=pa.dataset.pa;openEdit(null);return;}
  const pe=e.target.closest("[data-pe]");
  if(pe){openProjects();return;}
  const g=e.target.closest("[data-e],[data-u],[data-d]");if(!g)return;
  const i=S.tasks.findIndex(t=>t.id===(g.dataset.e||g.dataset.u||g.dataset.d));
  if(g.dataset.e)return openEdit(S.tasks[i].id);
  const j=g.dataset.u?i-1:i+1;
  if(j<0||j>=S.tasks.length)return;
  [S.tasks[i],S.tasks[j]]=[S.tasks[j],S.tasks[i]];save();render();
});

/* Édition d'une tâche */
const COLORS=["#1f6f5c","#3b6fd4","#c9680a","#8e44ad","#d6336c","#2b8a3e"];

/* Calendrier (FR, semaine commençant le lundi) */
const WD=["lun","mar","mer","jeu","ven","sam","dim"];
const setDateInput=(id,iso)=>{const el=$(id);el.dataset.iso=iso||"";el.value=iso?fmtFR(iso):""};
const getDateInput=id=>$(id).dataset.iso||"";
const fmtFR=iso=>{const[y,m,d]=iso.split("-");return`${d}/${m}/${y}`};
let calTarget=null,calY=0,calM=0;
function calHTML(y,m,sel){
  const dow=(new Date(Date.UTC(y,m,1)).getUTCDay()+6)%7;
  const dim=new Date(Date.UTC(y,m+1,0)).getUTCDate();
  let cells="";
  for(let i=0;i<dow;i++)cells+=`<span class="cde"></span>`;
  for(let d=1;d<=dim;d++){
    const iso=`${y}-${String(m+1).padStart(2,"0")}-${String(d).padStart(2,"0")}`;
    const dayIdx=Math.floor(Date.UTC(y,m,d)/D);
    const cls=["cd"];if(iso===sel)cls.push("sel");if(dayIdx===today)cls.push("tdy");
    cells+=`<button type="button" class="${cls.join(" ")}" data-iso="${iso}">${d}</button>`;
  }
  return`<div class="calhd"><button type="button" class="calnav" data-nav="-1" aria-label="Mois précédent">‹</button><b>${MOIS[m]} ${y}</b><button type="button" class="calnav" data-nav="1" aria-label="Mois suivant">›</button></div><div class="calwd">${WD.map(w=>`<span>${w}</span>`).join("")}</div><div class="calgrid">${cells}</div>`;
}
function renderCal(){$("#calpop").innerHTML=calHTML(calY,calM,getDateInput(calTarget))}
function openCalendar(id){
  calTarget=id;
  const iso=getDateInput(id),base=iso?pd(iso):today,dt=new Date(base*D);
  calY=dt.getUTCFullYear();calM=dt.getUTCMonth();
  renderCal();
  const el=$(id),r=el.getBoundingClientRect(),pop=$("#calpop");
  pop.hidden=false;
  pop.style.left=Math.max(4,Math.min(r.left,window.innerWidth-232))+"px";
  pop.style.top=(r.bottom+4)+"px";
}
$("#calpop").addEventListener("click",e=>{
  const nav=e.target.closest("[data-nav]");
  if(nav){calM+=+nav.dataset.nav;if(calM<0){calM=11;calY--}if(calM>11){calM=0;calY++}renderCal();return}
  const d=e.target.closest("[data-iso]");
  if(d){setDateInput(calTarget,d.dataset.iso);$("#calpop").hidden=true}
});
$("#fs").addEventListener("click",()=>openCalendar("#fs"));
$("#fe").addEventListener("click",()=>openCalendar("#fe"));
document.addEventListener("click",e=>{
  const pop=$("#calpop");if(pop.hidden)return;
  if(pop.contains(e.target))return;
  if(calTarget&&e.target===$(calTarget))return;
  pop.hidden=true;
});
function openEdit(id){
  editing=id;$("#calpop").hidden=true;
  const t=id?S.tasks.find(x=>x.id===id):{name:"",start:"",end:"",progress:0,color:COLORS[S.tasks.length%COLORS.length],projectId:curProj};
  $("#dh").textContent=id?"Modifier la tâche":"Nouvelle tâche";
  $("#fn").value=t.name;setDateInput("#fs",t.start);setDateInput("#fe",t.end);
  $("#fp").value=t.progress;$("#pv").textContent=t.progress;$("#fc").value=t.color;
  $("#fpj").innerHTML=S.projects.map(p=>`<option value="${p.id}">${esc(p.name)}</option>`).join("");
  $("#fpj").value=t.projectId||S.projects[0].id;
  fillDep(id,t.deps||[],t.projectId||S.projects[0].id);
  $("#del").style.display=id?"":"none";$("#er").textContent="";
  $("#dlg").showModal();$("#fn").focus();
}
$("#fpj").onchange=()=>fillDep(editing,[],$("#fpj").value);
$("#fp").oninput=e=>$("#pv").textContent=e.target.value;
$("#add").onclick=()=>openEdit(null);
$("#cx").onclick=()=>$("#dlg").close();
$("#nd").onclick=()=>{setDateInput("#fs","");setDateInput("#fe","")};
$("#ok").onclick=()=>{
  const name=$("#fn").value.trim(),s=getDateInput("#fs"),e=getDateInput("#fe");
  if(!name)return $("#er").textContent="Donnez un nom à la tâche.";
  if(s&&e&&e<s)return $("#er").textContent="La date de fin doit suivre la date de début.";
  const pj=$("#fpj").value||S.projects[0].id;
  const v={name,start:s,end:e,progress:+$("#fp").value,color:$("#fc").value,projectId:pj,deps:[...document.querySelectorAll("#fd input:checked")].map(i=>i.value)};
  if(editing)Object.assign(S.tasks.find(x=>x.id===editing),v);else S.tasks.push({id:uid(),...v});
  curProj=pj;
  save();render();$("#dlg").close();
};
$("#del").onclick=()=>{S.tasks.forEach(x=>{x.deps=(x.deps||[]).filter(d=>d!==editing)});S.tasks=S.tasks.filter(x=>x.id!==editing);save();render();$("#dlg").close()};

/* Gestion des projets */
function renderPList(){
  $("#plist").innerHTML=S.projects.map(p=>`<div class="ck" style="display:flex;gap:6px;align-items:center"><input data-rn="${p.id}" value="${esc(p.name)}" style="flex:1;font:inherit;padding:5px 7px;border:1px solid var(--bd);border-radius:6px;background:var(--bg);color:var(--tx)"><button data-dp="${p.id}" title="Supprimer ce projet" ${S.projects.length<=1?"disabled":""}>✕</button></div>`).join("");
}
function openProjects(){$("#pnn").value="";$("#per").textContent="";renderPList();$("#pdlg").showModal();$("#pnn").focus()}
$("#projects").onclick=openProjects;
$("#pcx").onclick=()=>$("#pdlg").close();
$("#pok").onclick=()=>{
  const name=$("#pnn").value.trim();
  if(!name)return $("#per").textContent="Donnez un nom au projet.";
  const p={id:uid(),name,collapsed:false};
  S.projects.push(p);curProj=p.id;$("#pnn").value="";$("#per").textContent="";
  save();renderPList();render();
};
$("#plist").addEventListener("change",e=>{
  const i=e.target.closest("[data-rn]");if(!i)return;
  const p=S.projects.find(x=>x.id===i.dataset.rn);
  if(p){p.name=i.value.trim()||p.name;i.value=p.name;save();render()}
});
$("#plist").addEventListener("click",e=>{
  const b=e.target.closest("[data-dp]");if(!b||S.projects.length<=1)return;
  const id=b.dataset.dp,fallback=S.projects.find(x=>x.id!==id).id;
  S.tasks.forEach(t=>{if((t.projectId||S.projects[0].id)===id)t.projectId=fallback});
  S.projects=S.projects.filter(x=>x.id!==id);
  if(curProj===id)curProj=fallback;
  save();renderPList();render();
});

/* Barre d'outils */
$("#title").oninput=e=>{S.title=e.target.value;save()};
const zoom=k=>{S.zoom=Math.max(6,Math.min(64,Math.round(S.zoom*k)));save();render()};
$("#zi").onclick=()=>zoom(1.3);$("#zo").onclick=()=>zoom(1/1.3);
$("#now").onclick=goToday;
$("#viewGantt").onclick=()=>{S.view="gantt";render();goToday()};
$("#viewBlocks").onclick=()=>{S.view="blocks";render()};
$("#zs").oninput=e=>{S.zoom=+e.target.value;render()};

/* Déplacement vertical des lignes et redimensionnement des blocs */
let op=null,skipUntil=0;
ch.addEventListener("click",e=>{if(Date.now()<skipUntil){e.stopPropagation();e.preventDefault()}},true);
ch.addEventListener("pointerdown",e=>{
  const c=e.target.closest(".col-resize"),z=e.target.closest(".rz"),g=e.target.closest(".gr");
  if(c){op={k:"col",x:e.clientX,w:parseFloat(getComputedStyle(document.documentElement).getPropertyValue("--lw"))||190,el:c}}
  else if(z){const t=S.tasks.find(x=>x.id===z.parentNode.dataset.e);op={k:"rz",t,x:e.clientX,y:e.clientY,w:t.bw||190,h:t.bh||74}}
  else if(g){const row=g.closest(".row"),rows=[...ch.querySelectorAll(".row")],i=rows.indexOf(row);op={k:"mv",row,rows,from:i,to:i,y:e.clientY};row.classList.add("lift")}
  else return;
  e.preventDefault();(c||z||g).setPointerCapture(e.pointerId);
});
ch.addEventListener("pointermove",e=>{
  if(!op)return;
  if(op.k==="col"){
    const lw=Math.max(140,Math.min(520,Math.round(op.w+e.clientX-op.x)));
    S.taskWidth=lw;document.documentElement.style.setProperty("--lw",lw+"px");
    op.el.setAttribute("aria-valuenow",lw);return;
  }
  if(op.k==="rz"){
    op.t.bw=Math.max(120,Math.min(420,Math.round(op.w+e.clientX-op.x)));
    op.t.bh=Math.max(56,Math.min(260,Math.round(op.h+e.clientY-op.y)));
    applyBlocks();return;
  }
  const dy=e.clientY-op.y,H=op.row.offsetHeight;
  op.to=Math.max(0,Math.min(op.rows.length-1,op.from+Math.round(dy/H)));
  op.rows.forEach((r,i)=>{
    const s=r===op.row?dy:(op.from<op.to&&i>op.from&&i<=op.to?-H:(op.from>op.to&&i>=op.to&&i<op.from?H:0));
    r.style.transform=s?`translateY(${s}px)`:"";
  });
});
ch.addEventListener("pointerup",()=>{
  if(!op)return;
  const o=op;op=null;skipUntil=Date.now()+400;
  if(o.k==="col"||o.k==="rz"){save();return}
  if(o.to!==o.from){
    const ids=o.rows.map(r=>r.dataset.t);
    const idxs=[];S.tasks.forEach((t,i)=>{if(ids.includes(t.id))idxs.push(i)});
    const byId=Object.fromEntries(S.tasks.map(t=>[t.id,t]));
    const moved=ids.splice(o.from,1)[0];ids.splice(o.to,0,moved);
    ids.forEach((id,k)=>{S.tasks[idxs[k]]=byId[id]});
  }
  render();
});
ch.addEventListener("keydown",e=>{
  const h=e.target.closest(".col-resize");if(!h||!(e.key==="ArrowLeft"||e.key==="ArrowRight"))return;
  e.preventDefault();const dir=e.key==="ArrowRight"?1:-1;
  const lw=Math.max(140,Math.min(520,(Number(S.taskWidth)||190)+dir*12));
  S.taskWidth=lw;document.documentElement.style.setProperty("--lw",lw+"px");
  h.setAttribute("aria-valuenow",lw);save();
});

/* Sauvegarde / import */
$("#data").onclick=()=>{$("#js").value=JSON.stringify(S,null,1);$("#er2").textContent="";$("#dd").showModal()};
$("#cd").onclick=()=>$("#dd").close();
$("#cp").onclick=async()=>{
  const el=$("#js");el.select();
  try{await navigator.clipboard.writeText(el.value);$("#er2").textContent="Copié."}
  catch(e){$("#er2").textContent="Sélectionnez le texte puis copiez-le manuellement."}
};
$("#im").onclick=()=>{
  try{
    const o=JSON.parse($("#js").value);
    if(!o||!Array.isArray(o.tasks))throw 0;
    let projects=Array.isArray(o.projects)&&o.projects.length?o.projects.filter(p=>p&&p.name).map(p=>({id:String(p.id||uid()),name:String(p.name),collapsed:!!p.collapsed})):[];
    if(!projects.length)projects=[{id:"p0",name:"Projet principal",collapsed:false}];
    o.tasks=o.tasks.filter(t=>t&&t.name).map(t=>({id:t.id||uid(),name:String(t.name),start:okd(t.start),end:okd(t.end),projectId:projects.find(p=>p.id===String(t.projectId))?String(t.projectId):projects[0].id,deps:Array.isArray(t.deps)?t.deps.map(String):(t.dep?[String(t.dep)]:[]),bw:Math.max(0,Math.min(420,+t.bw||0)),bh:Math.max(0,Math.min(260,+t.bh||0)),progress:Math.max(0,Math.min(100,+t.progress||0)),color:/^#[0-9a-f]{6}$/i.test(t.color)?t.color:"#1f6f5c"}));
    S={title:String(o.title||"Mon projet"),zoom:+o.zoom||28,taskWidth:Math.max(140,Math.min(520,+o.taskWidth||190)),view:["blocks","queue"].includes(o.view)?o.view:"gantt",projects,tasks:o.tasks};
    curProj=S.projects[0].id;
    $("#title").value=S.title;save();render();$("#dd").close();
  }catch(e){$("#er2").textContent="Ce texte n’est pas une sauvegarde valide."}
};

$("#title").value=S.title||"Mon projet";
render();goToday();
</script>
</body>
</html>
