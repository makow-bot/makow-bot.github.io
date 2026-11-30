# makow-bot.github.io

<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>BeeTrack 🐝</title>
<style>
*{box-sizing:border-box}
:root{--yellow:#ffd43b;--honey:#f5ad18;--black:#10100d;--card:#1c1c16;--line:#39372a;--text:#fff9df;--muted:#aaa58d}
body{
 margin:0;padding:20px;background:
 radial-gradient(circle at 90% 5%,#55400f55,transparent 30%),
 #10100d;color:var(--text);font-family:Arial,sans-serif;
}
main{max-width:620px;margin:auto}
header{padding:15px 0 25px}
h1{font-size:36px;margin:0;color:var(--yellow)}
h2,h3{color:var(--yellow)}
.sub{color:var(--muted);margin-top:7px}
.card{
 background:linear-gradient(145deg,#242319,#191912);
 border:1px solid var(--line);border-radius:20px;
 padding:19px;margin:15px 0;
 box-shadow:0 8px 25px #0003;
}
.balance{font-size:36px;font-weight:800;color:var(--yellow);margin:12px 0 20px}
.stats{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.stat{background:#29271b;border:1px solid #45402a;border-radius:14px;padding:14px}
.stat strong{display:block;font-size:19px;margin-top:8px}
.green{color:#91d98b}.red{color:#ff8175}
.muted,.small{color:var(--muted)}
.small{font-size:12px}
input,select,button{
 width:100%;padding:14px;margin-top:10px;border-radius:12px;
 border:1px solid #49432b;background:#11110d;color:var(--text);
 font-size:15px;outline:none;
}
input:focus,select:focus{border-color:var(--yellow)}
button{
 background:var(--yellow);color:#211900;border:0;
 font-weight:800;cursor:pointer;transition:.15s;
}
button:active{transform:scale(.98)}
.types{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.types button{background:#373323;color:#ddd4b0}
.types button.active{background:var(--yellow);color:#211900}
.row{display:flex;justify-content:space-between;align-items:center;gap:10px}
.progress{height:11px;background:#383526;border-radius:20px;overflow:hidden;margin:14px 0}
#progress{height:100%;width:0;background:linear-gradient(90deg,#e89c0b,#ffe36b);transition:.3s}
.item{padding:13px 0;border-bottom:1px solid var(--line)}
.item:last-child{border:0}
.item .row button{width:38px;padding:8px;background:#44352a;color:#ffb6a6}
.honeycomb{
 background-image:radial-gradient(circle at 50% 50%,transparent 57%,#ffd43b12 59%,transparent 62%);
 background-size:35px 40px;
}
footer{text-align:center;color:var(--muted);font-size:12px;padding:20px}
</style>
</head>
<body>
<main>
<header>
<h1>🐝 BeeTrack</h1>
<div class="sub">Твоя финансовая пасека · Арланбек & Маргулан</div>
</header>

<div class="card honeycomb">
<div class="muted">🍯 Запас мёда (баланс)</div>
<div class="balance" id="balance">0 ₸</div>
<div class="stats">
<div class="stat"><span class="muted">🍯 Собрано</span><strong class="green" id="income">0 ₸</strong></div>
<div class="stat"><span class="muted">🐝 Потрачено</span><strong class="red" id="expense">0 ₸</strong></div>
</div>
</div>

<div class="card">
<h3>🍯 План пасеки</h3>
<div class="row"><span class="muted">Месячный запас</span><strong id="budgetLabel">0 ₸</strong></div>
<input id="budgetInput" type="number" min="0" placeholder="Сколько мёда планируешь сохранить?">
<button id="budgetBtn">Установить план</button>
<div class="progress"><div id="progress"></div></div>
<div class="small" id="budgetMessage">Пчёлы ждут план!</div>
</div>

<div class="card">
<h3>🐝 Новая запись в улей</h3>
<div class="types">
<button class="active" id="expenseType">🐝 Расход</button>
<button id="incomeType">🍯 Доход</button>
</div>
<input id="amount" type="number" min="1" placeholder="Количество мёда (₸)">
<input id="description" placeholder="Что произошло на пасеке?">
<select id="category"></select>
<input id="date" type="date">
<button id="addBtn">🍯 Добавить в улей</button>
<div id="error" class="small"></div>
</div>

<div class="card">
<div class="row"><h3>📦 Запасы улья</h3><span class="small" id="count">0 операций</span></div>
<div id="history" class="muted">Улей пока пуст...</div>
</div>

<div class="card">
<h3>📊 Аналитика пасеки</h3>
<div class="row"><span>🍯 Собрано мёда</span><strong class="green" id="totalIncome">0 ₸</strong></div>
<div class="row"><span>🐝 Потрачено мёда</span><strong class="red" id="totalExpense">0 ₸</strong></div>
<div class="row"><span>🌻 Чистый запас</span><strong id="monthlyResult">0 ₸</strong></div>
</div>

<div class="card">
<button id="resetBtn" style="background:#6b3925;color:white">⚠️ Очистить улей</button>
</div>
<footer>🐝 Кто пчёлок уважает — того они не жалят 🍯</footer>
</main>

<script>
(function(){
"use strict";
const $=id=>document.getElementById(id);
const categories={
 expense:["🍞 Еда","🚗 Транспорт","🛍 Покупки","🎮 Развлечения","📚 Учёба","💊 Здоровье","🐝 Другое"],
 income:["💼 Зарплата","🛠 Подработка","🎁 Подарок","💸 Перевод","🍯 Другое"]
};
let type="expense",operations=[],budget=0;

function load(){
 try{
 operations=JSON.parse(localStorage.getItem("bee_operations")||"[]");
 budget=Number(localStorage.getItem("bee_budget")||0);
 if(!Array.isArray(operations))operations=[];
 }catch(e){operations=[];budget=0}
}
function save(){
 try{
 localStorage.setItem("bee_operations",JSON.stringify(operations));
 localStorage.setItem("bee_budget",String(budget));
 }catch(e){$("error").textContent="Не удалось сохранить данные в этом браузере."}
}
function money(n){
 return new Intl.NumberFormat("ru-RU",{maximumFractionDigits:0}).format(n)+" ₸";
}
function setType(t){
 type=t;
 $("expenseType").classList.toggle("active",t==="expense");
 $("incomeType").classList.toggle("active",t==="income");
 $("category").innerHTML="";
 categories[t].forEach(c=>{
 let o=document.createElement("option");
 o.value=c;o.textContent=c;$("category").appendChild(o);
 });
}
function render(){
 const inc=operations.filter(x=>x.type==="income").reduce((s,x)=>s+x.amount,0);
 const exp=operations.filter(x=>x.type==="expense").reduce((s,x)=>s+x.amount,0);
 $("balance").textContent=money(inc-exp);
 $("income").textContent=money(inc);
 $("expense").textContent=money(exp);
 $("totalIncome").textContent=money(inc);
 $("totalExpense").textContent=money(exp);
 $("monthlyResult").textContent=money(inc-exp);
 $("budgetLabel").textContent=money(budget);
 const p=budget>0?Math.min(100,exp/budget*100):0;
 $("progress").style.width=p+"%";
 $("budgetMessage").textContent=budget>0?
 "Пасека использовала "+Math.round(p)+"% бюджета":
 "Пчёлы ждут план!";
 $("count").textContent=operations.length+" операций";
 $("history").innerHTML="";
 if(!operations.length){$("history").textContent="Улей пока пуст...";return}
 [...operations].reverse().forEach(op=>{
 const div=document.createElement("div");div.className="item";
 const left=document.createElement("div");
 const title=document.createElement("strong");
 title.textContent=op.description||op.category;
 const details=document.createElement("div");details.className="small";
 details.textContent=op.category+" · "+op.date;
 left.append(title,details);
 const right=document.createElement("div");
 right.className=op.type==="income"?"green":"red";
 right.textContent=(op.type==="income"?"+":"−")+money(op.amount);
 const del=document.createElement("button");
 del.textContent="×";del.setAttribute("aria-label","Удалить запись");
 del.onclick=()=>{operations=operations.filter(x=>x.id!==op.id);save();render()};
 const line=document.createElement("div");line.className="row";
 line.append(left,right,del);div.appendChild(line);
 $("history").appendChild(div);
 });
}
$("expenseType").onclick=()=>setType("expense");
$("incomeType").onclick=()=>setType("income");
$("date").value=new Date().toISOString().slice(0,10);
$("addBtn").onclick=()=>{
 const amount=Number($("amount").value);
 if(!Number.isFinite(amount)||amount<=0){
 $("error").textContent="🐝 Введи правильную сумму.";return;
 }
 operations.push({
 id:Date.now()+Math.random(),type,amount,
 description:$("description").value.trim(),
 category:$("category").value,
 date:$("date").value||new Date().toISOString().slice(0,10)
 });
 $("amount").value="";$("description").value="";
 $("error").textContent="";
 save();render();
};
$("budgetBtn").onclick=()=>{
 const n=Number($("budgetInput").value);
 if(!Number.isFinite(n)||n<0){
 $("budgetMessage").textContent="Укажи корректный бюджет.";return;
 }
 budget=n;save();render();
};
$("resetBtn").onclick=()=>{
 if(confirm("Точно очистить весь улей? Все записи будут удалены.")){
 operations=[];budget=0;save();render();$("budgetInput").value="";
 }
};
load();
$("budgetInput").value=budget||"";
setType("expense");
render();
})();
</script>
</body>
</html>
