# Spare-parts-Generator-BUK
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>รายการอะไหล่ Generator</title>
<style>
:root{--blue:#1e5aa8;--bg:#f4f6fa;--red:#d9363e;--green:#2e9b4f}
*{box-sizing:border-box}
body{margin:0;font-family:"Sarabun","Segoe UI",Tahoma,sans-serif;background:var(--bg);color:#222}
header{background:var(--blue);color:#fff;padding:16px 20px}
header h1{margin:0;font-size:1.3rem}
header small{opacity:.85}
.toolbar{display:flex;flex-wrap:wrap;gap:8px;padding:12px 20px;background:#fff;border-bottom:1px solid #ddd;position:sticky;top:0;z-index:5}
button{border:0;border-radius:6px;padding:8px 14px;cursor:pointer;font:inherit;background:#e8eef8;color:var(--blue)}
button.primary{background:var(--blue);color:#fff}
button.danger{background:#fdeaea;color:var(--red)}
.tabs{display:flex;gap:4px;padding:12px 20px 0;flex-wrap:wrap}
.tab{background:#dfe6f1;border-radius:8px 8px 0 0}
.tab.active{background:#fff;font-weight:bold}
main{background:#fff;margin:0 20px 20px;padding:16px;border-radius:0 8px 8px 8px;overflow-x:auto}
table{border-collapse:collapse;width:100%;min-width:780px}
th,td{border:1px solid #e1e5ec;padding:6px;text-align:left;vertical-align:middle}
th{background:#eef3fb;font-size:.9rem;white-space:nowrap}
input{width:100%;border:1px solid transparent;background:transparent;padding:4px;font:inherit;border-radius:4px}
input:hover{border-color:#ccd}
input:focus{border-color:var(--blue);background:#fff;outline:none}
input.num{text-align:right;background:#fffbe6;border-color:#f0e2a8;min-width:70px}
.order,.calc{text-align:right;font-weight:bold;white-space:nowrap}
.need{color:var(--red)}.ok{color:var(--green)}
.summary{display:flex;gap:12px;flex-wrap:wrap;margin-bottom:12px}
.card{flex:1;min-width:150px;background:#f7f9fc;border-left:4px solid var(--blue);padding:10px;border-radius:6px}
.card b{font-size:1.4rem;display:block}
.card.red{border-color:var(--red)}.card.green{border-color:var(--green)}
.del{background:none;color:#999;padding:2px 6px}
.add{margin-top:10px}
h3{margin:18px 0 8px;color:var(--blue)}
.toast{position:fixed;bottom:20px;left:50%;transform:translateX(-50%);background:#333;color:#fff;padding:10px 18px;border-radius:6px;display:none;z-index:10}
@media print{.toolbar,.tabs,.del,.add{display:none}main{margin:0}}
</style>
</head>
<body>
<header>
  <h1>รายการอะไหล่และวัสดุสิ้นเปลือง Generator</h1>
  <small id="saved">บันทึกอัตโนมัติในเครื่องนี้</small>
</header>
<div class="toolbar">
  <button class="primary" onclick="shareLink()">🔗 คัดลอกลิงก์แชร์</button>
  <button onclick="exportCSV()">⬇️ ดาวน์โหลด CSV</button>
  <button onclick="window.print()">🖨️ พิมพ์</button>
  <button class="danger" onclick="resetData()">↺ คืนค่าเริ่มต้น</button>
</div>
<div class="tabs" id="tabs"></div>
<main id="view"></main>
<div class="toast" id="toast"></div>

<script>
const R=(name,part,brand,req,unit,note)=>({name,part,brand,req,stock:0,unit,note});
const DEFAULT={
  atlas:[
    R("Fuel filter","24603189","",2,"ea",""),
    R("Fuel pre filter","2914879600","",2,"ea","ตรวจสอบ Part No. อีกครั้ง (ลายมืออ่านไม่ชัด)"),
    R("Fuel filter (ไม่ระบุชื่อชัดเจน)","20734769","",2,"ea","ตรวจสอบชื่อและ Part No."),
    R("Lube oil filter","23075368","",4,"ea","ตรวจสอบ Part No."),
    R("Lube oil filter","23075367","",2,"ea",""),
    R("Air filter","C30210/3 / CF810","",4,"ea","ตรวจสอบว่าแยกเป็น 2 รายการหรือไม่"),
    R("AVR","D350","",2,"ea",""),
    R("Spark Arrestor","","",2,"ea","")
  ],
  gen:[
    R("Lube oil filter Return","B7577","Baldwin",8,"ea",""),
    R("Lube oil filter","P551670","Donaldson",16,"ea",""),
    R("Water separator fuel filter","2020V30-C","Perkins",12,"ea","ตรวจสอบจำนวน (อ่านไม่ชัด)"),
    R("Fuel filter","P550202","Donaldson",12,"ea","ตรวจสอบจำนวน (อ่านไม่ชัด)"),
    R("Coolant filter","WF2053","Fleetguard",0,"ea","ไม่ได้ระบุจำนวนบนกระดาน"),
    R("Air filter","","",3,"ea",""),
    R("AVR","","",1,"ea",""),
    R("Belt Alternator","","",1,"ea",""),
    R("Oil 15W40","","",4.5,"Drum",""),
    R("Crank seal","FP-3016792","",1,"ea",""),
    R("Rear crank shaft seal","FP-3630?1","",1,"ea","ตรวจสอบ Part No. (อ่านไม่ชัด)"),
    R("ปะเก็นฝาครอบวาล์ว","","",6,"ea",""),
    R("Rocker cover gasket","FP-3175856","",3,"ea",""),
    R("Gasket filter head","3629387","",1,"ea","")
  ],
  cons:[
    R("ไส้กรองน้ำมัน","","",1,"ea","ข้อความบนกระดานเลือนลาง ตรวจสอบอีกครั้ง"),
    R("Clamp Exhaust","2019-2YD","",2,"ea","ตรวจสอบรหัส"),
    R("Pressure gauge","10 bar (140 psi)","",1,"ea",""),
    R("Fiber Glass filter","","",13,"pack",""),
    R("น้ำกลั่น","","",21,"ขวด",""),
    R("Coolant","","",300,"ลิตร","")
  ],
  pm:{
    date:"4 มิ.ย. 2026 (Day 1 Portable Gen.)", oil:114, coolant:118,
    rows:[
      {name:"PM 1,500 hr",hr:1500,perday:24,note:"บนกระดาน: ≈ 3 เดือน / 2 วัน"},
      {name:"PM 6,000 hr",hr:6000,perday:24,note:"บนกระดาน: ≈ 1 ปี / 2 วัน"},
      {name:"PM 40,000 hr",hr:40000,perday:24,note:"บนกระดาน: ≈ 4 ปี / 4 เดือน"},
      {name:"PM Coolant system",hr:2000,perday:24,note:"2,000–2,500 hr (ตุลาคม)"}
    ]
  }
};
const TABS=[["atlas","Atlas Copco"],["gen","Gen 1000"],["cons","วัสดุสิ้นเปลือง"],["pm","ข้อมูล PM"]];
const KEY="genPartsData";
let data, cur="atlas";

const esc=s=>String(s??"").replace(/&/g,"&amp;").replace(/"/g,"&quot;").replace(/</g,"&lt;");
const fmt=n=>Number(n||0).toLocaleString("th-TH",{maximumFractionDigits:2});
const order=r=>Math.max((+r.req||0)-(+r.stock||0),0);

function load(){
  const h=location.hash;
  if(h.startsWith("#d=")){
    try{
      let b=h.slice(3).replace(/-/g,"+").replace(/_/g,"/");
      while(b.length%4)b+="=";
      data=JSON.parse(decodeURIComponent(escape(atob(b))));
      save(); history.replaceState(null,"",location.pathname);
      toast("โหลดข้อมูลจากลิงก์แชร์แล้ว"); return;
    }catch(e){console.warn(e)}
  }
  const s=localStorage.getItem(KEY);
  data=s?JSON.parse(s):structuredClone(DEFAULT);
}
function save(){
  localStorage.setItem(KEY,JSON.stringify(data));
  document.getElementById("saved").textContent="บันทึกล่าสุด "+new Date().toLocaleTimeString("th-TH");
}
function toast(msg){
  const t=document.getElementById("toast"); t.textContent=msg; t.style.display="block";
  clearTimeout(t._t); t._t=setTimeout(()=>t.style.display="none",2500);
}

function renderTabs(){
  document.getElementById("tabs").innerHTML=TABS.map(([k,l])=>
    `<button class="tab ${k===cur?"active":""}" onclick="cur='${k}';render()">${l}</button>`).join("");
}
function render(){ renderTabs(); cur==="pm"?renderPM():renderParts(cur); }

function summaryHTML(k){
  const rows=data[k], need=rows.filter(r=>order(r)>0).length;
  return `<div class="card"><small>จำนวนรายการ</small><b>${rows.length}</b></div>
    <div class="card red"><small>รายการที่ต้องสั่งเพิ่ม</small><b>${need}</b></div>
    <div class="card green"><small>รายการที่ครบแล้ว</small><b>${rows.length-need}</b></div>`;
}
function renderParts(k){
  const brand=k==="gen";
  const txt=(i,f,v)=>`<input value="${esc(v)}" oninput="upd('${k}',${i},'${f}',this.value)">`;
  const num=(i,f,v)=>`<input class="num" type="number" step="any" min="0" value="${v}" oninput="upd('${k}',${i},'${f}',this.value)">`;
  const rows=data[k].map((r,i)=>{const o=order(r);return `<tr>
    <td>${i+1}</td><td>${txt(i,"name",r.name)}</td><td>${txt(i,"part",r.part)}</td>
    ${brand?`<td>${txt(i,"brand",r.brand)}</td>`:""}
    <td>${num(i,"req",r.req)}</td><td>${num(i,"stock",r.stock)}</td>
    <td class="order ${o>0?"need":"ok"}" id="o-${k}-${i}">${fmt(o)}</td>
    <td>${txt(i,"unit",r.unit)}</td><td>${txt(i,"note",r.note)}</td>
    <td><button class="del" title="ลบ" onclick="delRow('${k}',${i})">✕</button></td></tr>`}).join("");
  document.getElementById("view").innerHTML=`
    <div class="summary" id="sum">${summaryHTML(k)}</div>
    <table><thead><tr><th>#</th><th>รายการ</th><th>Part No. / รายละเอียด</th>${brand?"<th>ยี่ห้อ</th>":""}
    <th>จำนวนที่ต้องการ</th><th>คงเหลือในสต็อก</th><th>ต้องสั่งเพิ่ม</th><th>หน่วย</th><th>หมายเหตุ</th><th></th></tr></thead>
    <tbody>${rows}</tbody></table>
    <button class="add" onclick="addRow('${k}')">＋ เพิ่มรายการ</button>`;
}
function upd(k,i,f,v){
  const r=data[k][i]; r[f]=(f==="req"||f==="stock")?(parseFloat(v)||0):v;
  const o=order(r), c=document.getElementById(`o-${k}-${i}`);
  if(c){c.textContent=fmt(o); c.className="order "+(o>0?"need":"ok");}
  document.getElementById("sum").innerHTML=summaryHTML(k); save();
}
function addRow(k){data[k].push(R("","","",0,"ea",""));save();render();}
function delRow(k,i){if(confirm("ลบรายการ \""+(data[k][i].name||"ไม่มีชื่อ")+"\" ?")){data[k].splice(i,1);save();render();}}

function dur(hr,pd){
  if(!pd)return {d:0,m:0,y:0,t:"-"};
  const d=hr/pd, y=Math.floor(d/365), rem=d-y*365, m=Math.floor(rem/30), dd=Math.round(rem-m*30);
  const t=[y?y+" ปี":"",m?m+" เดือน":"",dd?dd+" วัน":""].filter(Boolean).join(" ")||"0 วัน";
  return {d,m:d/30.42,y:d/365,t};
}
function renderPM(){
  const p=data.pm;
  const rows=p.rows.map((r,i)=>{const x=dur(r.hr,r.perday);return `<tr>
    <td><input value="${esc(r.name)}" oninput="updPM(${i},'name',this.value)"></td>
    <td><input class="num" type="number" min="0" value="${r.hr}" oninput="updPM(${i},'hr',this.value)"></td>
    <td><input class="num" type="number" min="1" max="24" value="${r.perday}" oninput="updPM(${i},'perday',this.value)"></td>
    <td class="calc" id="pd-${i}">${fmt(x.d)}</td><td class="calc" id="pm-${i}">${fmt(x.m)}</td>
    <td class="calc" id="py-${i}">${fmt(x.y)}</td><td class="calc" id="pt-${i}">≈ ${x.t}</td>
    <td><input value="${esc(r.note)}" oninput="updPM(${i},'note',this.value)"></td>
    <td><button class="del" onclick="delPM(${i})">✕</button></td></tr>`}).join("");
  document.getElementById("view").innerHTML=`
    <h3>ข้อมูลน้ำมัน / น้ำหล่อเย็น</h3>
    <table style="min-width:400px;max-width:600px"><tr><th>วันที่</th><td><input value="${esc(p.date)}" oninput="data.pm.date=this.value;save()"></td></tr>
    <tr><th>Engine lube oil (ลิตร)</th><td><input class="num" type="number" value="${p.oil}" oninput="data.pm.oil=+this.value;save()"></td></tr>
    <tr><th>Coolant water (ลิตร)</th><td><input class="num" type="number" value="${p.coolant}" oninput="data.pm.coolant=+this.value;save()"></td></tr></table>
    <h3>รอบการบำรุงรักษา (คำนวณอัตโนมัติ)</h3>
    <table><thead><tr><th>รายการ PM</th><th>ชั่วโมงทำงาน (hr)</th><th>เดินเครื่อง (hr/วัน)</th><th>จำนวนวัน</th>
    <th>ประมาณ (เดือน)</th><th>ประมาณ (ปี)</th><th>ระยะเวลา</th><th>หมายเหตุ</th><th></th></tr></thead><tbody>${rows}</tbody></table>
    <button class="add" onclick="data.pm.rows.push({name:'',hr:0,perday:24,note:''});save();render()">＋ เพิ่มรายการ PM</button>`;
}
function updPM(i,f,v){
  const r=data.pm.rows[i]; r[f]=(f==="hr"||f==="perday")?(parseFloat(v)||0):v;
  const x=dur(r.hr,r.perday);
  document.getElementById("pd-"+i).textContent=fmt(x.d);
  document.getElementById("pm-"+i).textContent=fmt(x.m);
  document.getElementById("py-"+i).textContent=fmt(x.y);
  document.getElementById("pt-"+i).textContent="≈ "+x.t; save();
}
function delPM(i){if(confirm("ลบรายการ PM นี้?")){data.pm.rows.splice(i,1);save();render();}}

function shareLink(){
  if(location.protocol==="file:"){alert("ต้องอัปโหลดไฟล์นี้ขึ้นเว็บก่อน จึงจะได้ลิงก์ที่ส่งให้คนอื่นเปิดได้");}
  const b=btoa(unescape(encodeURIComponent(JSON.stringify(data)))).replace(/\+/g,"-").replace(/\//g,"_").replace(/=+$/,"");
  const url=location.href.split("#")[0]+"#d="+b;
  if(navigator.clipboard){navigator.clipboard.writeText(url).then(()=>toast("คัดลอกลิงก์แล้ว (รวมตัวเลขปัจจุบัน)"),()=>prompt("คัดลอกลิงก์นี้:",url));}
  else prompt("คัดลอกลิงก์นี้:",url);
}
function exportCSV(){
  const q=v=>`"${String(v??"").replace(/"/g,'""')}"`;
  let out=[];
  for(const [k,l] of TABS.slice(0,3)){
    out.push([q(l)],["ลำดับ","รายการ","Part No.","ยี่ห้อ","จำนวนที่ต้องการ","คงเหลือ","ต้องสั่งเพิ่ม","หน่วย","หมายเหตุ"].map(q));
    data[k].forEach((r,i)=>out.push([i+1,q(r.name),q(r.part),q(r.brand),r.req,r.stock,order(r),q(r.unit),q(r.note)]));
    out.push([]);
  }
  out.push([q("ข้อมูล PM")],["รายการ","ชั่วโมง","hr/วัน","จำนวนวัน","ระยะเวลา","หมายเหตุ"].map(q));
  data.pm.rows.forEach(r=>{const x=dur(r.hr,r.perday);out.push([q(r.name),r.hr,r.perday,x.d.toFixed(1),q(x.t),q(r.note)])});
  const blob=new Blob(["\uFEFF"+out.map(r=>r.join(",")).join("\n")],{type:"text/csv;charset=utf-8"});
  const a=document.createElement("a"); a.href=URL.createObjectURL(blob); a.download="Generator_Spare_Parts.csv"; a.click();
}
function resetData(){
  if(confirm("คืนค่าเริ่มต้นทั้งหมด? ตัวเลขที่แก้ไว้จะหายไป")){data=structuredClone(DEFAULT);save();render();}
}
load(); render();
</script>
</body>
</html>
