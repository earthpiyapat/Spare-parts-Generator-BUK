# Spare-parts-Generator-BUK
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="utf-8">
<title>อะไหล่ Gen 1000</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f4f6fa;--card:#fff;--tx:#1b2433;--mu:#6b778c;--ac:#1f4fd8;--bd:#dde3ee;--warn:#fff1e6;--wb:#f0a060;--ok:#1a7f4b;--bad:#c62828;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#10141c;--card:#1a2130;--tx:#e8edf6;--mu:#93a0b8;--ac:#6d93ff;--bd:#2c364a;--warn:#3a2a1c;--wb:#b87333;--ok:#4cc38a;--bad:#ff7b7b}}
:root[data-theme="dark"]{--bg:#10141c;--card:#1a2130;--tx:#e8edf6;--mu:#93a0b8;--ac:#6d93ff;--bd:#2c364a;--warn:#3a2a1c;--wb:#b87333;--ok:#4cc38a;--bad:#ff7b7b}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font-family:"Sarabun","Noto Sans Thai",Arial,sans-serif;max-width:720px;margin:0 auto;padding:12px 12px 40px}
h1{font-size:18px;margin:4px 0 2px}.sub{color:var(--mu);font-size:12px;margin-bottom:10px}
.tabs{display:flex;gap:6px;margin:10px 0}.tabs button{flex:1;padding:9px 4px;border:1px solid var(--bd);background:var(--card);color:var(--tx);border-radius:10px;font:inherit;font-size:13px}
.tabs button.on{background:var(--ac);color:#fff;border-color:var(--ac)}
input,button{font:inherit;color:var(--tx)}
.srch{width:100%;padding:10px;border:1px solid var(--bd);border-radius:10px;background:var(--card);margin-bottom:8px}
.item{background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:10px;margin-bottom:8px}
.item.f{background:var(--warn);border-color:var(--wb)}
.top{display:flex;justify-content:space-between;gap:8px}
.nm{font-weight:600;font-size:14px}.pn{color:var(--mu);font-size:12px}
.del{border:none;background:none;color:var(--mu);font-size:18px;padding:0 4px}
.row{display:flex;gap:10px;margin-top:8px;align-items:end}
.fld{flex:1;font-size:11px;color:var(--mu)}
.st{display:flex;align-items:center;margin-top:3px}
.st button{width:34px;height:36px;border:1px solid var(--bd);background:var(--card);font-size:18px}
.st button:first-child{border-radius:8px 0 0 8px}.st button:last-child{border-radius:0 8px 8px 0}
.st input{width:100%;min-width:0;height:36px;text-align:center;border:1px solid var(--bd);border-left:0;border-right:0;background:var(--card);font-weight:600;color:var(--ac)}
.rem{flex:1;text-align:center;font-size:11px;color:var(--mu)}.rem b{display:block;font-size:20px;color:var(--ok);margin-top:1px}.rem b.neg{color:var(--bad)}
.badge{font-size:11px;color:#b45a00;margin-top:4px}
.add{display:flex;flex-wrap:wrap;gap:6px;background:var(--card);border:1px dashed var(--bd);border-radius:12px;padding:10px;margin-top:10px}
.add input{flex:1 1 120px;padding:8px;border:1px solid var(--bd);border-radius:8px;background:var(--bg)}
.btn{padding:9px 14px;border-radius:10px;border:1px solid var(--ac);background:var(--ac);color:#fff}
.btn.g{background:none;color:var(--ac)}
.tbl{width:100%;border-collapse:collapse;font-size:13px}.tbl td,.tbl th{padding:6px 4px;border-bottom:1px solid var(--bd);text-align:center}.tbl th{font-size:11px;color:var(--mu)}
.tbl input{width:70px;padding:6px;border:1px solid var(--bd);border-radius:6px;text-align:center;background:var(--card)}
.sec{font-weight:600;margin:14px 0 6px;font-size:14px}
.note{color:var(--mu);font-size:11px;margin-top:8px;line-height:1.5}
.sum{font-size:12px;color:var(--mu);margin:2px 2px 8px}
</style>
</head>
<body>
<h1>อะไหล่ Gen 1000</h1>
<div class="sub">ข้อมูลจากกระดาน Day 1 Portable gen. 4 June 26 • <span id="st"></span></div>
<div class="tabs" id="tabs"></div>
<div id="view"></div>
<div class="add" style="margin-top:14px"><button class="btn g" id="exp">⬇ สำรองข้อมูล (JSON)</button><label class="btn g" style="cursor:pointer">⬆ นำเข้าข้อมูล<input type="file" id="imp" accept=".json,application/json" hidden></label></div>
<script>
var KEY="spare_gen1000_v2",db=null,mode="load";
var D={
gen:[["Lube oil filter Return","B7577 / Baldwin",8,"ea",0],["Lube oil filter","P551670 / Donaldson",16,"ea",0],["Water separator fuel filter","2020V30-C / Perkins",null,"ea",1],["Fuel filter","P550202 / Donaldson",12,"ea",1],["Coolant filter","WF2053 / Fleetguard",null,"ea",1],["Air filter","-",8,"ea",1],["AVR","-",1,"ea",0],["Belt Alternator","-",1,"ea",0],["Oil 15W40","-",4.5,"drum",0],["Crank seal","FP-3016792",1,"ea",0],["Rear crank shaft seal","FP-3630?-1",1,"ea",1],["ปะเก็นฝาครอบวาล์ว","-",6,"ea",1],["…over gasket","FP-3175856",3,"ea",1],["Gasket filter hand","3629389",1,"ea",0],["แทนหัวกรองน้ำมัน","-",1,"ea",1],["Clamp Exhaust","2014?9-2YD",2,"ea",1],["Pressure gauge 10 bar (140 psi)","-",1,"ea",0],["Fiber Glass filter","-",13,"pack",0],["น้ำกลั่น","-",21,"ขวด",0],["Coolant","-",300,"L",0]],
atlas:[["Fuel filter","24603189",2,"ea",0],["Fuel pre-filter","2?11?8?960",2,"ea",1],["(อ่านไม่ชัด)","2?73?4769",2,"ea",1],["Lube oil","…75366",4,"ea",1],["Lube oil","(รหัสอ่านไม่ชัด)",2,"ea",1],["Lube oil","23075367",4,"ea",1],["Air filter","C30210/3",4,"ea",0],["Air filter","CF810",2,"ea",1],["AVR","D350",null,"ea",1],["Spark Arrestor","-",2,"ea",0]]};
function seedDocs(sec){return D[sec].map(function(r,i){var n=i+1;return{id:sec+(n<10?"0":"")+n,sec:sec,n:r[0],p:r[1],q:r[2],u:r[3],used:0,f:r[4],ord:i}})}
var META0={fl:[{n:"Engine lube oil",q:114,u:"Liter"},{n:"Coolant water",q:118,u:"Liter"}],iv:[{h:1500,t:"≈ 3 month / 2 day"},{h:6000,t:"≈ 1 Years / 2 day"},{h:40000,t:"≈ 4 Years / 4 month"},{h:2000,t:"PM Coolant system 2,000–2,500 hr (≈ October)"}],hpd:24};
var S={parts:[],meta:JSON.parse(JSON.stringify(META0)),tab:"gen",q:""};
function esc(s){return String(s==null?"":s).replace(/[&<>"']/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]})}
function num(v){var x=parseFloat(v);return isNaN(x)?0:x}
function fmt(x){return Math.round(x*100)/100}
function lsave(){try{localStorage.setItem(KEY,JSON.stringify({parts:S.parts,meta:S.meta}))}catch(e){}}
function setSt(t){document.getElementById("st").textContent=t}
function localMode(){mode="local";try{var o=JSON.parse(localStorage.getItem(KEY)||"null");if(o){S.parts=o.parts;S.meta=o.meta}else{S.parts=seedDocs("gen").concat(seedDocs("atlas"))}}catch(e){S.parts=seedDocs("gen").concat(seedDocs("atlas"))}setSt("ข้อมูลเก็บในเบราว์เซอร์เครื่องนี้");render()}
function byId(id){return S.parts.filter(function(p){return p.id==id})[0]}
function put(r){ // write whole doc
 if(mode=="db"){var o=Object.assign({},r);delete o.id;db.doc("parts/"+r.id).set(o).catch(function(){setSt("บันทึกไม่ได้ (ไม่มีสิทธิ์แก้ไข?)")})}else lsave()}
function putMeta(){if(mode=="db"){db.doc("meta/main").set(S.meta).catch(function(){setSt("บันทึกไม่ได้ (ไม่มีสิทธิ์แก้ไข?)")})}else lsave()}
function rm(id){if(mode=="db")db.doc("parts/"+id).delete();else{S.parts=S.parts.filter(function(p){return p.id!=id});lsave()}}
var TABS=[["gen","Gen 1000"],["atlas","Atlas Copco"],["fl","ของเหลว/รอบ"]];
function renderTabs(){document.getElementById("tabs").innerHTML=TABS.map(function(t){return '<button data-tab="'+t[0]+'" class="'+(S.tab==t[0]?"on":"")+'">'+t[1]+'</button>'}).join("")}
function secList(){return S.parts.filter(function(p){return p.sec==S.tab}).sort(function(a,b){return a.ord-b.ord})}
function list(){
 var a=secList(),q=S.q.toLowerCase(),h='<input class="srch" id="q" placeholder="ค้นหารายการ / รหัส" value="'+esc(S.q)+'">';
 var low=a.filter(function(r){return r.q!=null&&r.q-r.used<=0}).length;
 h+='<div class="sum">'+a.length+' รายการ'+(low?' • หมดแล้ว '+low+' รายการ':'')+'</div>';
 if(!a.length)h+='<div class="note">'+(mode=="load"?"กำลังโหลด…":"ยังไม่มีรายการ — กด \"คืนค่าตามกระดาน\" ด้านล่างเพื่อใส่ข้อมูลเริ่มต้น")+'</div>';
 a.forEach(function(r){
  if(q&&(r.n+" "+r.p).toLowerCase().indexOf(q)<0)return;
  var rem=(r.q==null?0:r.q)-r.used;
  h+='<div class="item'+(r.f?' f':'')+'" data-id="'+esc(r.id)+'"><div class="top"><div><div class="nm">'+esc(r.n)+'</div><div class="pn">'+esc(r.p)+'</div></div><button class="del" data-act="del" title="ลบ">×</button></div>'
  +(r.f?'<div class="badge">⚠ อ่านจากกระดานไม่ชัด โปรดตรวจสอบ</div>':'')
  +'<div class="row"><div class="fld">จำนวน ('+esc(r.u)+')<div class="st"><button data-act="qm">−</button><input type="number" inputmode="decimal" step="any" data-f="q" value="'+(r.q==null?'':r.q)+'"><button data-act="qp">+</button></div></div>'
  +'<div class="fld">ใช้ไปแล้ว<div class="st"><button data-act="um">−</button><input type="number" inputmode="decimal" step="any" data-f="used" value="'+r.used+'"><button data-act="up">+</button></div></div>'
  +'<div class="rem">คงเหลือ<b class="'+(rem<0?'neg':'')+'">'+fmt(rem)+'</b></div></div></div>'});
 h+='<div class="add"><input id="an" placeholder="ชื่อรายการ"><input id="ap" placeholder="รหัส/ยี่ห้อ"><input id="aq" type="number" inputmode="decimal" placeholder="จำนวน"><input id="au" placeholder="หน่วย" value="ea"><button class="btn" data-act="add">+ เพิ่ม</button></div>';
 h+='<div style="margin-top:10px"><button class="btn g" data-act="reset">คืนค่าตามกระดาน</button></div>';
 return h}
function fluids(){
 var m=S.meta,h='<div class="sec">ของเหลว</div><table class="tbl"><tr><th style="text-align:left">รายการ</th><th>จำนวน</th><th>หน่วย</th></tr>';
 m.fl.forEach(function(r,i){h+='<tr><td style="text-align:left">'+esc(r.n)+'</td><td><input type="number" inputmode="decimal" data-fl="'+i+'" value="'+r.q+'"></td><td>'+esc(r.u)+'</td></tr>'});
 h+='</table><div class="sec">รอบบำรุงรักษา</div><div class="fld" style="margin-bottom:6px">เดินเครื่องวันละ (ชม.) <input type="number" inputmode="decimal" id="hpd" value="'+m.hpd+'" style="width:70px;padding:6px;border:1px solid var(--bd);border-radius:6px;background:var(--card);text-align:center"></div><table class="tbl"><tr><th>ชั่วโมง</th><th>วัน</th><th>เดือน</th><th>ปี</th></tr>';
 m.iv.forEach(function(r,i){h+='<tr><td><input type="number" inputmode="decimal" data-iv="'+i+'" value="'+r.h+'"></td><td id="d'+i+'"></td><td id="m'+i+'"></td><td id="y'+i+'"></td></tr><tr><td colspan="4" class="pn" style="text-align:left;border:0">กระดาน: '+esc(r.t)+'</td></tr>'});
 return h+'</table><div class="note">วัน = ชั่วโมง ÷ ชม.ต่อวัน • เดือน = วัน ÷ 30.4 • ค่าบนกระดานอาจไม่ตรงกับการคำนวณ</div>'}
function calc(){S.meta.iv.forEach(function(r,i){var d=num(r.h)/(num(S.meta.hpd)||24);[["d",d],["m",d/30.4],["y",d/365]].forEach(function(p){var x=document.getElementById(p[0]+i);if(x)x.textContent=fmt(p[1])})})}
function render(){renderTabs();var v=document.getElementById("view");v.innerHTML=S.tab=="fl"?fluids():list();if(S.tab=="fl")calc();var q=document.getElementById("q");if(q&&S.fq){q.focus();q.setSelectionRange(q.value.length,q.value.length)}}
function remoteRefresh(){ // patch in place if someone is typing
 var ae=document.activeElement,v=document.getElementById("view");
 if(!(ae&&v.contains(ae)&&ae.tagName=="INPUT")){render();return}
 if(S.tab=="fl"){return}
 v.querySelectorAll(".item").forEach(function(it){var r=byId(it.dataset.id);if(!r)return;
  ["q","used"].forEach(function(f){var inp=it.querySelector('[data-f="'+f+'"]');if(inp!==ae)inp.value=r[f]==null?"":r[f]});upd(it,r)})}
function upd(it,r){r=r||byId(it.dataset.id);var rem=(r.q==null?0:r.q)-r.used,b=it.querySelector(".rem b");b.textContent=fmt(rem);b.className=rem<0?"neg":""}
document.addEventListener("click",function(e){
 var t=e.target;if(t.dataset.tab){S.tab=t.dataset.tab;S.q="";S.fq=0;render();return}
 var a=t.dataset.act;if(!a)return;
 if(a=="add"){var n=document.getElementById("an").value.trim();if(!n)return;var qv=document.getElementById("aq").value;
  var r={sec:S.tab,n:n,p:document.getElementById("ap").value||"-",q:qv===""?null:num(qv),u:document.getElementById("au").value||"ea",used:0,f:0,ord:Date.now()};
  r.id=mode=="db"?db.collection("parts").doc().id:"l"+r.ord;if(mode!="db")S.parts.push(r);put(r);render();return}
 if(a=="reset"){if(t.dataset.sure){var sec=S.tab,ds=seedDocs(sec);secList().forEach(function(p){if(!ds.some(function(d){return d.id==p.id}))rm(p.id)});
   if(mode!="db")S.parts=S.parts.filter(function(p){return p.sec!=sec}).concat(ds);ds.forEach(put);render()}else{t.dataset.sure=1;t.textContent="กดอีกครั้งเพื่อยืนยัน (ข้อมูลที่แก้จะหาย)"}return}
 var it=t.closest(".item");if(!it)return;var r=byId(it.dataset.id);if(!r)return;
 if(a=="del"){if(t.dataset.sure){rm(r.id);if(mode!="db")render()}else{t.dataset.sure=1;t.textContent="ลบ?";t.style.color="var(--bad)"}return}
 if(a=="qm")r.q=Math.max(0,num(r.q)-1);if(a=="qp")r.q=num(r.q)+1;
 if(a=="um")r.used=Math.max(0,r.used-1);if(a=="up")r.used=r.used+1;
 it.querySelector('[data-f="q"]').value=r.q==null?"":r.q;it.querySelector('[data-f="used"]').value=r.used;upd(it,r);put(r)});
document.addEventListener("input",function(e){var t=e.target;
 if(t.id=="q"){S.q=t.value;S.fq=1;render();return}
 if(t.dataset.f){var it=t.closest(".item"),r=byId(it.dataset.id);r[t.dataset.f]=t.value===""&&t.dataset.f=="q"?null:num(t.value);upd(it,r)}
 if(t.dataset.fl!=null)S.meta.fl[t.dataset.fl].q=num(t.value);
 if(t.dataset.iv!=null){S.meta.iv[t.dataset.iv].h=num(t.value);calc()}
 if(t.id=="hpd"){S.meta.hpd=num(t.value);calc()}});
document.addEventListener("change",function(e){var t=e.target;
 if(t.dataset.f){var it=t.closest(".item");put(byId(it.dataset.id))}
 else if(t.dataset.fl!=null||t.dataset.iv!=null||t.id=="hpd")putMeta()});
render();
localMode();
function toast(t){setSt(t)}
document.getElementById("exp").onclick=function(){
 var blob=new Blob([JSON.stringify({parts:S.parts,meta:S.meta},null,1)],{type:"application/json"});
 var u=URL.createObjectURL(blob),l=document.createElement("a");l.href=u;l.download="spare-parts-backup.json";document.body.appendChild(l);l.click();l.remove();setTimeout(function(){URL.revokeObjectURL(u)},1000)};
document.getElementById("imp").onchange=function(e){var f=e.target.files[0];if(!f)return;var rd=new FileReader();
 rd.onload=function(){try{var o=JSON.parse(rd.result);if(!o.parts||!o.meta)throw 0;S.parts=o.parts;S.meta=o.meta;lsave();render();toast("นำเข้าข้อมูลแล้ว")}catch(x){toast("ไฟล์ไม่ถูกต้อง")}};rd.readAsText(f);e.target.value=""};
</script>
</body>
</html>
