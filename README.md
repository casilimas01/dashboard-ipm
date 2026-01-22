<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Dashboard IPM</title>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script src="https://cdn.jsdelivr.net/npm/papaparse@5.4.1/papaparse.min.js"></script>

<style>
body { font-family: Arial; background:#f4f6f8; margin:0; }
header { background:#1f7a4d; color:white; padding:15px 25px; }
.container { padding:20px; }

.filters {
  display:flex; gap:15px; flex-wrap:wrap; margin-bottom:20px;
}
.filters label { font-size:13px; font-weight:600; }
.filters select { padding:8px; min-width:180px; }

.kpis {
  display:grid; grid-template-columns:repeat(4,1fr);
  gap:15px; margin-bottom:20px;
}
.kpi {
  background:white; padding:20px; border-radius:12px;
  box-shadow:0 4px 10px rgba(0,0,0,.08);
}
.kpi p { font-size:22px; font-weight:bold; margin:6px 0 0; }

.kpi.ok { border-left:6px solid #2ecc71; }
.kpi.warn { border-left:6px solid #f1c40f; }
.kpi.action { border-left:6px solid #e74c3c; }

canvas {
  background:white;
  padding:15px;
  border-radius:12px;
  height:420px;
}

/* ===== TABLE ===== */
#ipmTable {
  width:100%;
  border-collapse:collapse;
  background:white;
  margin-top:10px;
}
#ipmTable th, #ipmTable td {
  border:1px solid #ddd;
  padding:8px;
  font-size:13px;
  text-align:center;
}
#ipmTable th {
  background:#1f7a4d;
  color:white;
}

.ipm-ok { background:#eafaf1; color:#1e8449; font-weight:bold; }
.ipm-warn { background:#fff9e6; color:#b7950b; font-weight:bold; }
.ipm-action { background:#fdecea; color:#922b21; font-weight:bold; }
</style>
</head>

<body>

<header>
  <h2>📊 Dashboard IPM</h2>
</header>

<div class="container">

<!-- MAIN FILTERS -->
<div class="filters">
  <div><label>Year</label><br><select id="year"></select></div>
  <div><label>Zone</label><br><select id="zone"></select></div>
  <div><label>Crop</label><br><select id="crop"></select></div>
  <div><label>Item 1</label><br><select id="item1"></select></div>
  <div><label>Item 2</label><br><select id="item2"></select></div>
</div>

<!-- KPIs -->
<div class="kpis">
  <div class="kpi"><div>Avg Incidence (%)</div><p id="kpiInc">–</p></div>
  <div class="kpi"><div>Avg / Plant</div><p id="kpiAvg">–</p></div>
  <div class="kpi"><div>No Week scouting</div><p id="kpiCount">–</p></div>
  <div class="kpi" id="kpiStatusBox"><div>IPM Status</div><p id="kpiStatus">–</p></div>
</div>

<!-- CHART -->
<canvas id="chart"></canvas>

<!-- TABLE FILTERS -->
<h3 style="margin-top:30px">📋 Weekly IPM Diagnostic Table</h3>

<div style="display:flex; gap:15px; margin:15px 0;">
  <div>
    <label><b>Week</b></label><br>
    <select id="tableWeek"></select>
  </div>
  <div>
    <label><b>Item</b></label><br>
    <select id="tableItem"></select>
  </div>
</div>

<div style="margin-bottom:12px;">
  <button onclick="exportIPMTable()"
    style="
      padding:8px 14px;
      background:#1f7a4d;
      color:white;
      border:none;
      border-radius:6px;
      cursor:pointer;
      font-weight:bold;
    ">
    ⬇️ Export table (CSV)
  </button>
</div>

<!-- TABLE -->
<table id="ipmTable">
  <thead>
    <tr>
      <th>Week</th>
      <th>Zone</th>
      <th>Item</th>
      <th>Avg Incidence (%)</th>
      <th>Avg / Plant</th>
      <th>Plants scouted</th>
      <th>IPM Status</th>
    </tr>
  </thead>
  <tbody></tbody>
</table>

</div>

<script>
/* ================= CONFIG ================= */
const URL =
"https://docs.google.com/spreadsheets/d/e/2PACX-1vQ_m-AVFC1q3WBVe3vYcvugvd5NcvVkiVmS0l-N567QZAT3Ub0w5ywLZPChirLEEmM0nVL9Otf1Ojfq/pub?gid=0&single=true&output=csv";

const OBS_COLS = ["1","2","3","4","5","6","7","8","9","10","11","12"];

const THRESHOLD = {
  "Thrips": 2.5,
  "Mouche Blanche": 3.0,
  "Pucerons": 5.0
};

let rawData = [];
let chart = null;

/* ================= LOAD DATA ================= */
Papa.parse(URL,{
  download:true,
  header:true,
  skipEmptyLines:true,
  complete:r=>{
    rawData = r.data.map(d=>{
      const date = new Date(d["Gyōza"]);
      if (isNaN(date)) return null;

      return {
        year: date.getFullYear(),
        weekLabel: `${date.getFullYear()} - S${getWeek(date)}`,
        zone: (d["Zone"]||"").trim(),
        crop: (d["Culture"]||"").trim(),
        item: (d["Produit/Insecte"]||"").trim(),
        raw: d
      };
    }).filter(Boolean);

    initFilters();
  }
});

/* ================= FILTERS ================= */
function initFilters(){
  fill("year", unique(rawData.map(d=>d.year)));
  fill("zone", unique(rawData.map(d=>d.zone)));
  fill("crop", unique(rawData.map(d=>d.crop)));

  const items = unique(rawData.map(d=>d.item));
  fill("item1", items);
  fill("item2", ["None", ...items]);

  document.querySelectorAll("select").forEach(s=>s.onchange=update);
  update();
}

function fill(id, arr){
  const s = document.getElementById(id);
  s.innerHTML="";
  arr.forEach(v=>{
    const o=document.createElement("option");
    o.value=v;
    o.textContent=v;
    s.appendChild(o);
  });
}

function unique(arr){
  return [...new Set(arr.filter(v=>v))];
}

/* ================= UPDATE ================= */
function update(){
  const base = rawData.filter(d =>
    d.year == year.value &&
    d.crop == crop.value
  );

  const zoneFiltered = base.filter(d=>d.zone == zone.value);

  const i1 = item1.value;
  const i2 = item2.value;

  const s1 = buildWeekly(zoneFiltered.filter(d=>d.item === i1));
  if(Object.keys(s1).length === 0){
    destroyChart();
    return;
  }

  const s2 = (i2 && i2 !== "None")
    ? buildWeekly(zoneFiltered.filter(d=>d.item === i2))
    : null;

  const labels = Object.keys(s1);
  const inc1 = labels.map(l=>s1[l].inc);
  const avg1 = labels.map(l=>s1[l].avg);
  const avg2 = s2 ? labels.map(l=>s2[l]?.avg ?? null) : [];

  kpiInc.textContent = avg(inc1,1) + " %";
  kpiAvg.textContent = avg(avg1,2);
  kpiCount.textContent = labels.length;

  updateIPMStatus(avg1, i1);
  drawChart(labels, inc1, avg1, avg2, i1, i2);

  initTableFilters(base);
  buildIPMTable(base);
}

/* ================= TABLE FILTERS ================= */
function initTableFilters(data){
  const weeks = unique(data.map(d=>d.weekLabel))
    .sort((a,b)=>weekKey(a)-weekKey(b));
  const items = unique(data.map(d=>d.item));

  fill("tableWeek", ["All", ...weeks]);
  fill("tableItem", ["All", ...items]);

  tableWeek.onchange = buildIPMTable.bind(null, data);
  tableItem.onchange = buildIPMTable.bind(null, data);
}

/* ================= TABLE ================= */
function buildIPMTable(data){
  const tbody = document.querySelector("#ipmTable tbody");
  tbody.innerHTML = "";

  const wkFilter = tableWeek.value;
  const itemFilter = tableItem.value;

  const grouped = {};

  data.forEach(d=>{
    if(wkFilter !== "All" && d.weekLabel !== wkFilter) return;
    if(itemFilter !== "All" && d.item !== itemFilter) return;

    const key = `${d.weekLabel}|${d.zone}|${d.item}`;
    let c=0,s=0;

    OBS_COLS.forEach(col=>{
      const v=d.raw[col];
      if(v!=="" && v!==undefined){
        c++;
        if(!isNaN(v)) s+=Number(v);
      }
    });

    grouped[key] ??= {
      week:d.weekLabel, zone:d.zone, item:d.item,
      inc:[], avg:[], plants:0
    };

    grouped[key].inc.push((c/12)*100);
    grouped[key].avg.push(s/12);
    grouped[key].plants += 12;
  });

  Object.values(grouped)
    .sort((a,b)=>weekKey(a.week)-weekKey(b.week))
    .forEach(r=>{
      const inc = avg(r.inc,1);
      const avgP = avg(r.avg,2);
      const th = THRESHOLD[r.item];

      let status="OK", cls="ipm-ok";
      if(th){
        if(avgP>=th){ status="Action"; cls="ipm-action"; }
        else if(avgP>=th*0.8){ status="Warning"; cls="ipm-warn"; }
      }

      const tr=document.createElement("tr");
      tr.innerHTML=`
        <td>${r.week}</td>
        <td>${r.zone}</td>
        <td>${r.item}</td>
        <td>${inc}</td>
        <td>${avgP}</td>
        <td>${r.plants}</td>
        <td class="${cls}">${status}</td>`;
      tbody.appendChild(tr);
    });
}

/* ================= IPM STATUS KPI ================= */
function updateIPMStatus(avgSeries, item){
  const box=document.getElementById("kpiStatusBox");
  const label=document.getElementById("kpiStatus");
  box.className="kpi";
  const th=THRESHOLD[item];
  if(!th){ label.textContent="No threshold"; return; }
  const last=avgSeries[avgSeries.length-1];
  if(last>=th){ box.classList.add("action"); label.textContent="🔴 Action required"; }
  else if(last>=th*0.8){ box.classList.add("warn"); label.textContent="🟡 Warning"; }
  else{ box.classList.add("ok"); label.textContent="🟢 OK"; }
}

/* ================= CHART ================= */
const drawLineValues={
  id:'drawLineValues',
  afterDatasetsDraw(chart){
    const ctx=chart.ctx; ctx.save();
    chart.data.datasets.forEach((ds,i)=>{
      if(ds.type!=='line')return;
      chart.getDatasetMeta(i).data.forEach((p,idx)=>{
        const v=ds.data[idx];
        if(v!=null) ctx.fillText(v,p.x,p.y-8);
      });
    });
    ctx.restore();
  }
};

function drawChart(labels,inc1,avg1,avg2,i1,i2){
  destroyChart();
  const th=THRESHOLD[i1];
  const datasets=[
    {type:"bar",label:`Avg Incidence (%) - ${i1}`,data:inc1,yAxisID:"yInc"},
    {type:"line",label:`Avg / Plant - ${i1}`,data:avg1,yAxisID:"yAvg",
     borderColor:"#1f77b4",backgroundColor:"#1f77b4",tension:.3}
  ];
  if(avg2.length){
    datasets.push({type:"line",label:`Avg / Plant - ${i2}`,data:avg2,yAxisID:"yAvg",
      borderDash:[6,4],borderColor:"#ff7f0e",backgroundColor:"#ff7f0e",tension:.3});
  }
  if(th){
    datasets.push({type:"line",label:"IPM Action Threshold",
      data:labels.map(()=>th),yAxisID:"yAvg",
      borderColor:"#e74c3c",borderWidth:2,pointRadius:0});
  }
  chart=new Chart(document.getElementById("chart"),{
    plugins:[drawLineValues],
    data:{labels,datasets},
    options:{
      responsive:true,
      scales:{
        yInc:{beginAtZero:true,max:100,position:"left",
          title:{display:true,text:"Avg Incidence (%)"}},
        yAvg:{beginAtZero:true,position:"right",
          title:{display:true,text:"Avg / Plant"},
          grid:{drawOnChartArea:false}}
      }
    }
  });
}

function destroyChart(){ if(chart){chart.destroy();chart=null;} }

/* ================= HELPERS ================= */
function buildWeekly(rows){
  let w={};
  rows.forEach(d=>{
    let c=0,s=0;
    OBS_COLS.forEach(col=>{
      const v=d.raw[col];
      if(v!==""&&v!==undefined){ c++; if(!isNaN(v)) s+=Number(v); }
    });
    w[d.weekLabel] ??= {inc:[],avg:[]};
    w[d.weekLabel].inc.push((c/12)*100);
    w[d.weekLabel].avg.push(s/12);
  });
  Object.keys(w).forEach(k=>w[k]={inc:avg(w[k].inc,1),avg:avg(w[k].avg,2)});
  return w;
}

function avg(arr,d){return(arr.reduce((a,b)=>+a+ +b,0)/arr.length).toFixed(d);}

function getWeek(d){
  d=new Date(Date.UTC(d.getFullYear(),d.getMonth(),d.getDate()));
  d.setUTCDate(d.getUTCDate()+4-(d.getUTCDay()||7));
  const y=new Date(Date.UTC(d.getUTCFullYear(),0,1));
  return Math.ceil((((d-y)/86400000)+1)/7);
}

function weekKey(label){
  const [y,s]=label.split(" - S");
  return Number(y)*100 + Number(s);
}
function exportIPMTable(){

  const table = document.getElementById("ipmTable");
  const rows = [];

  // --- validar que haya datos ---
  const bodyRows = table.querySelectorAll("tbody tr");
  if(bodyRows.length === 0){
    alert("No data to export");
    return;
  }

  // Header
  const headers = Array.from(table.querySelectorAll("thead th"))
    .map(th => th.innerText);
  rows.push(headers);

  // Body
  bodyRows.forEach(tr=>{
    const row = Array.from(tr.querySelectorAll("td"))
      .map(td => td.innerText);
    rows.push(row);
  });

  // CSV
  const csv = rows.map(r =>
    r.map(v => `"${v.replace(/"/g,'""')}"`).join(";")
  ).join("\n");

  const wk = document.getElementById("tableWeek").value;
  const it = document.getElementById("tableItem").value;

  const filename =
    `IPM_Table_${wk !== "All" ? wk : "AllWeeks"}_${it !== "All" ? it : "AllItems"}.csv`;

  // --- MÉTODO ROBUSTO: DATA URI ---
  const csvData =
    "data:text/csv;charset=utf-8,\uFEFF" + encodeURIComponent(csv);

  const link = document.createElement("a");
  link.setAttribute("href", csvData);
  link.setAttribute("download", filename);

  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
}

</script>

</body>
</html>
