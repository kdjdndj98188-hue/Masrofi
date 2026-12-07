<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>حاسبة المصروف</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;800&display=swap">
<style>
:root{--bg:#f4f6fa;--ink:#0f1b2d;--muted:#64748b;--card:#fff;--line:#e2e8f0;--acc:#0e8f7e;--accsoft:#d9f3ee;--danger:#d64545;--warn:#e29a1a;--r:16px}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){color-scheme:dark;--bg:#0b1320;--ink:#e6edf7;--muted:#8a9bb3;--card:#131f31;--line:#22324a;--acc:#2fc9b2;--accsoft:#12332f}}
:root[data-theme="dark"]{color-scheme:dark;--bg:#0b1320;--ink:#e6edf7;--muted:#8a9bb3;--card:#131f31;--line:#22324a;--acc:#2fc9b2;--accsoft:#12332f}
*,*::before,*::after{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Cairo",system-ui,sans-serif;line-height:1.7}
.wrap{max-width:960px;margin:0 auto;padding:20px 16px 56px}
header{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;margin-bottom:16px}
h1{font-size:1.6rem;font-weight:800;margin:0}
.nav{display:flex;align-items:center;gap:6px;background:var(--card);border:1px solid var(--line);border-radius:999px;padding:3px}
.nav b{min-width:120px;text-align:center;font-weight:600}
button{font:inherit;cursor:pointer}
.ib{border:0;background:transparent;color:var(--ink);width:34px;height:34px;border-radius:50%;font-size:1.1rem}
.ib:hover{background:var(--accsoft)}
:focus-visible{outline:3px solid var(--acc);outline-offset:2px}
.grid{display:grid;gap:14px;grid-template-columns:repeat(3,1fr)}
.card{background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:16px}
.card small{color:var(--muted);display:block}
.big{font-size:1.7rem;font-weight:800;line-height:1.3}
.bar{height:10px;background:var(--line);border-radius:6px;overflow:hidden;margin-top:8px}
.bar i{display:block;height:100%;background:var(--acc);transition:width .3s}
.bud{display:flex;gap:6px;align-items:center;margin-top:6px}
.bud input{width:110px;padding:6px 8px}
.two{display:grid;gap:14px;grid-template-columns:1fr 1fr;margin-top:14px}
h2{font-size:1.05rem;margin:0 0 10px}
.form{display:grid;gap:10px;grid-template-columns:1fr 1fr}
.full{grid-column:1/-1}
input,select{width:100%;padding:11px 12px;border:1px solid var(--line);border-radius:12px;background:var(--bg);color:var(--ink);font:inherit}
.btn{border:0;border-radius:12px;padding:12px;font-weight:700;background:var(--acc);color:#04211d}
.btn.alt{background:transparent;color:var(--ink);border:1px solid var(--line)}
.row2{display:flex;gap:8px}
.row2 .btn{flex:1}
.donut{display:flex;gap:18px;align-items:center;flex-wrap:wrap}
.ring{width:150px;height:150px;border-radius:50%;flex:none;display:grid;place-items:center;background:var(--line)}
.ring span{width:96px;height:96px;border-radius:50%;background:var(--card);display:grid;place-items:center;font-weight:800;font-size:.95rem;text-align:center}
.leg{flex:1;min-width:150px;font-size:.92rem}
.leg div{display:flex;align-items:center;gap:8px;padding:2px 0}
.leg i{width:10px;height:10px;border-radius:3px;flex:none}
.leg em{margin-inline-start:auto;font-style:normal;color:var(--muted)}
.tools{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:8px}
.tools input{flex:1;min-width:140px}.tools select{width:auto}
ul{list-style:none;margin:0;padding:0}
li{display:flex;align-items:center;gap:12px;padding:11px 0;border-top:1px solid var(--line)}
li .dot{width:36px;height:36px;border-radius:12px;flex:none}
li .m{flex:1;min-width:0}
li .m small{color:var(--muted);display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
li .a{font-weight:700;white-space:nowrap}
.empty{color:var(--muted);padding:14px 0;text-align:center}
.warn{color:var(--warn)}.over{color:var(--danger)}
@media (max-width:720px){.grid{grid-template-columns:1fr}.two{grid-template-columns:1fr}}
</style>
</head>
<body>
<div class="wrap">
  <header>
    <h1>حاسبة المصروف</h1>
    <div class="nav">
      <button class="ib" id="next" aria-label="الشهر السابق">›</button>
      <b id="month"></b>
      <button class="ib" id="prev" aria-label="الشهر التالي">‹</button>
    </div>
  </header>

  <section class="grid">
    <div class="card"><small>إجمالي المصروف</small><div class="big" id="spent">0</div></div>
    <div class="card"><small>المتوسط اليومي</small><div class="big" id="avg">0</div></div>
    <div class="card">
      <small>الميزانية الشهرية</small>
      <div class="big" id="left">—</div>
      <div class="bar"><i id="pb" style="width:0"></i></div>
      <div class="bud"><input id="budget" type="number" inputmode="decimal" min="0" placeholder="حدّد الميزانية" aria-label="الميزانية"><input id="cur" maxlength="6" style="width:70px" aria-label="العملة"></div>
    </div>
  </section>

  <section class="two">
    <div class="card">
      <h2 id="ftitle">إضافة مصروف</h2>
      <div class="form">
        <input class="full" id="amt" type="number" inputmode="decimal" min="0" step="any" placeholder="المبلغ" aria-label="المبلغ">
        <select id="cat" aria-label="التصنيف"></select>
        <input id="date" type="date" aria-label="التاريخ">
        <input class="full" id="note" maxlength="60" placeholder="ملاحظة (اختياري)" aria-label="ملاحظة">
        <div class="full row2"><button class="btn" id="save">إضافة</button><button class="btn alt" id="cancel" hidden>إلغاء</button></div>
      </div>
    </div>
    <div class="card">
      <h2>التوزيع حسب التصنيف</h2>
      <div class="donut"><div class="ring" id="ring"><span id="rt">—</span></div><div class="leg" id="leg"></div></div>
    </div>
  </section>

  <section class="card" style="margin-top:14px">
    <h2>المصاريف</h2>
    <div class="tools">
      <input id="q" type="search" placeholder="بحث في الملاحظات" aria-label="بحث">
      <select id="fc" aria-label="تصفية"></select>
      <button class="btn alt" id="csv">تصدير CSV</button>
    </div>
    <ul id="list"></ul>
  </section>
</div>
<script>
var CATS=[["أكل","#e8743b"],["مواصلات","#3b82f6"],["فواتير","#8b5cf6"],["تسوق","#ec4899"],["ترفيه","#eab308"],["صحة","#10b981"],["أخرى","#94a3b8"]];
var KEY="expenses-v2",SKEY="expenses-settings-v2",items=[],S={budget:0,cur:"د.ل"},editId=null;
try{items=JSON.parse(localStorage.getItem(KEY)||"[]")}catch(e){}
try{S=Object.assign(S,JSON.parse(localStorage.getItem(SKEY)||"{}"))}catch(e){}
function persist(){try{localStorage.setItem(KEY,JSON.stringify(items));localStorage.setItem(SKEY,JSON.stringify(S))}catch(e){}}
var $=function(i){return document.getElementById(i)};
function iso(d){var m=d.getMonth()+1,x=d.getDate();return d.getFullYear()+"-"+(m<10?"0":"")+m+"-"+(x<10?"0":"")+x}
function fmt(n){return (Math.round(n*100)/100).toLocaleString("en")+" "+S.cur}
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})}
function color(c){for(var i=0;i<CATS.length;i++)if(CATS[i][0]===c)return CATS[i][1];return"#94a3b8"}
var view=new Date();view.setDate(1);
var MN=["يناير","فبراير","مارس","أبريل","مايو","يونيو","يوليو","أغسطس","سبتمبر","أكتوبر","نوفمبر","ديسمبر"];
$("cat").innerHTML=CATS.map(function(c){return"<option>"+c[0]+"</option>"}).join("");
$("fc").innerHTML="<option value=''>كل التصنيفات</option>"+$("cat").innerHTML;
$("date").value=iso(new Date());$("budget").value=S.budget||"";$("cur").value=S.cur;

function render(){
  var ym=iso(view).slice(0,7),now=new Date(),isNow=iso(now).slice(0,7)===ym;
  $("month").textContent=MN[view.getMonth()]+" "+view.getFullYear();
  var all=items.filter(function(e){return e.d.slice(0,7)===ym});
  var total=0,by={};all.forEach(function(e){total+=e.a;by[e.c]=(by[e.c]||0)+e.a});
  var days=isNow?now.getDate():new Date(view.getFullYear(),view.getMonth()+1,0).getDate();
  $("spent").textContent=fmt(total);$("avg").textContent=fmt(total/days);
  var pb=$("pb"),l=$("left");
  if(S.budget>0){
    var p=total/S.budget*100;pb.style.width=Math.min(p,100)+"%";
    pb.style.background=p>=100?"var(--danger)":p>=80?"var(--warn)":"var(--acc)";
    l.className="big"+(p>=100?" over":p>=80?" warn":"");
    l.textContent=p>=100?"تجاوزت بـ "+fmt(total-S.budget):"المتبقي "+fmt(S.budget-total);
  }else{pb.style.width="0";l.className="big";l.textContent="—"}
  var names=Object.keys(by).sort(function(a,b){return by[b]-by[a]}),acc=0,stops=[];
  names.forEach(function(n){var s=acc/total*100;acc+=by[n];stops.push(color(n)+" "+s+"% "+acc/total*100+"%")});
  $("ring").style.background=names.length?"conic-gradient("+stops.join(",")+")":"var(--line)";
  $("rt").textContent=names.length?names[0]:"—";
  $("leg").innerHTML=names.length?names.map(function(n){return'<div><i style="background:'+color(n)+'"></i>'+esc(n)+"<em>"+Math.round(by[n]/total*100)+"%</em></div>"}).join(""):'<div class="empty">لا توجد بيانات</div>';
  var q=$("q").value.trim(),fc=$("fc").value;
  var rows=all.filter(function(e){return(!fc||e.c===fc)&&(!q||e.n.indexOf(q)>-1)}).sort(function(a,b){return a.d<b.d?1:a.d>b.d?-1:b.id-a.id});
  $("list").innerHTML=rows.length?rows.map(function(e){
    return'<li><div class="dot" style="background:'+color(e.c)+'"></div><div class="m"><b>'+esc(e.c)+"</b><small>"+e.d+(e.n?" · "+esc(e.n):"")+'</small></div><span class="a">'+fmt(e.a)+'</span><button class="ib" data-e="'+e.id+'" aria-label="تعديل">✎</button><button class="ib" data-d="'+e.id+'" aria-label="حذف">✕</button></li>'
  }).join(""):'<div class="empty">لا توجد مصاريف في هذا الشهر.</div>';
}
function reset(){editId=null;$("amt").value="";$("note").value="";$("save").textContent="إضافة";$("ftitle").textContent="إضافة مصروف";$("cancel").hidden=true}
$("save").onclick=function(){
  var a=parseFloat($("amt").value);if(!(a>0)){$("amt").focus();return}
  var rec={a:a,c:$("cat").value,d:$("date").value||iso(new Date()),n:$("note").value.trim()};
  if(editId){items=items.map(function(e){return e.id===editId?Object.assign(e,rec):e})}else{rec.id=Date.now();items.push(rec)}
  var d=new Date(rec.d+"T00:00:00");view=new Date(d.getFullYear(),d.getMonth(),1);
  persist();reset();render();
};
$("cancel").onclick=reset;
$("list").onclick=function(ev){
  var t=ev.target,d=t.getAttribute("data-d"),e=t.getAttribute("data-e");
  if(d){items=items.filter(function(x){return String(x.id)!==d});persist();if(editId&&String(editId)===d)reset();render()}
  if(e){var it=items.filter(function(x){return String(x.id)===e})[0];if(!it)return;editId=it.id;
    $("amt").value=it.a;$("cat").value=it.c;$("date").value=it.d;$("note").value=it.n;
    $("save").textContent="حفظ التعديل";$("ftitle").textContent="تعديل مصروف";$("cancel").hidden=false;$("amt").focus()}
};
$("prev").onclick=function(){view=new Date(view.getFullYear(),view.getMonth()+1,1);render()};
$("next").onclick=function(){view=new Date(view.getFullYear(),view.getMonth()-1,1);render()};
$("budget").onchange=function(){S.budget=parseFloat(this.value)||0;persist();render()};
$("cur").onchange=function(){S.cur=this.value.trim()||"د.ل";this.value=S.cur;persist();render()};
$("q").oninput=render;$("fc").onchange=render;
$("csv").onclick=function(){
  var r=["التاريخ,التصنيف,المبلغ,ملاحظة"].concat(items.slice().sort(function(a,b){return a.d<b.d?1:-1}).map(function(e){return[e.d,e.c,e.a,'"'+e.n.replace(/"/g,'""')+'"'].join(",")}));
  var a=document.createElement("a");a.href=URL.createObjectURL(new Blob(["\ufeff"+r.join("\n")],{type:"text/csv;charset=utf-8"}));
  a.download="expenses.csv";document.body.appendChild(a);a.click();a.remove();
};
render();
</script>
</body>
</html>
