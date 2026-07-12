<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<meta name="description" content="Dashboard de qualidade e produção da Linha 56 - FB Qualidade" />
<meta name="theme-color" content="#07111f" />
<title>FB Qualidade · Produção Linha 56</title>
<style>
/* ============================================================
   1. DESIGN TOKENS
   ============================================================ */
:root{
  --bg:#07111f; --bg-2:#0f172a;
  --panel:#111c2f; --panel-2:#17253d; --panel-3:rgba(2,6,23,.78);
  --border:#243449; --border-soft:rgba(255,255,255,.08);
  --text:#f8fafc; --muted:#8da0b8; --text-soft:#dbeafe;
  --accent:#38bdf8; --accent-2:#2563eb;
  --success:#34d399; --danger:#f87171; --warning:#f59e0b;
  --radius-sm:10px; --radius-md:14px; --radius-lg:18px; --radius-xl:20px;
  --shadow-md:0 8px 28px rgba(0,0,0,.25);
  --shadow-lg:0 10px 30px rgba(0,0,0,.3);
  --grad-primary:linear-gradient(135deg,var(--accent-2),#3b82f6);
  --grad-danger:linear-gradient(135deg,var(--danger),#ef4444);
  --grad-bg:linear-gradient(135deg,#07111f 0%,#0f172a 100%);
  --grad-hero:linear-gradient(90deg,rgba(37,99,235,.18),rgba(56,189,248,.12));
  --grad-box:linear-gradient(180deg,#1d4ed8,#38bdf8);
  --grad-box-broken:linear-gradient(180deg,#7f1d1d,#ef4444);
  --focus-ring:0 0 0 2px rgba(56,189,248,.35);
}

/* ============================================================
   2. RESET & BASE
   ============================================================ */
*,*::before,*::after{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;font-family:'Segoe UI',system-ui,-apple-system,Arial,sans-serif;
  background:var(--grad-bg);color:var(--text);min-height:100vh;-webkit-font-smoothing:antialiased}
button,input{font:inherit;color:inherit}
button{cursor:pointer;border:0;background:none}
:focus-visible{outline:none;box-shadow:var(--focus-ring);border-radius:8px}

/* ============================================================
   3. LAYOUT SHELL
   ============================================================ */
.app-shell{display:flex;min-height:100vh}
.sidebar{width:260px;background:rgba(2,6,23,.9);padding:24px 18px;border-right:1px solid var(--border);position:sticky;top:0;height:100vh;overflow-y:auto}
.main-panel{flex:1;padding:24px;display:flex;flex-direction:column;gap:20px;min-width:0}

/* Brand */
.brand{display:flex;align-items:center;gap:12px;margin-bottom:30px}
.brand-icon{width:46px;height:46px;border-radius:12px;background:linear-gradient(135deg,var(--accent),var(--accent-2));
  display:grid;place-items:center;font-weight:700;font-size:18px;letter-spacing:.5px}
.brand h3{margin:0;font-size:16px}
.brand p{margin:4px 0 0;font-size:12px;color:var(--muted)}

/* Nav */
.nav-links{display:flex;flex-direction:column;gap:6px}
.nav-links button{width:100%;text-align:left;padding:12px 14px;border-radius:var(--radius-sm);
  color:var(--muted);font-weight:600;font-size:14px;transition:background .15s,color .15s}
.nav-links button:hover{background:rgba(56,189,248,.08);color:var(--text)}
.nav-links button.active{background:rgba(56,189,248,.14);color:var(--text)}

/* Topbar */
.topbar{display:flex;justify-content:space-between;align-items:center;gap:16px;flex-wrap:wrap;
  padding:20px 24px;border:1px solid var(--border);background:rgba(17,28,47,.95);
  border-radius:var(--radius-xl);box-shadow:var(--shadow-lg)}
.eyebrow{margin:0 0 6px;text-transform:uppercase;letter-spacing:.24em;color:var(--accent);font-size:11px;font-weight:700}
.topbar h1{margin:0;font-size:22px}
.topbar-actions{display:flex;gap:10px;flex-wrap:wrap}
.pill{padding:8px 12px;border-radius:999px;background:rgba(56,189,248,.12);color:#c7f5ff;
  font-size:13px;border:1px solid rgba(56,189,248,.2);font-weight:600}

/* ============================================================
   4. COMPONENTS
   ============================================================ */
.card{background:rgba(17,28,47,.95);border:1px solid var(--border);border-radius:var(--radius-lg);
  padding:20px;box-shadow:var(--shadow-md)}
.card h2,.card h3{color:var(--text-soft);margin:0 0 12px;font-size:18px}

/* Inputs */
.input,input{padding:10px 12px;border-radius:var(--radius-sm);border:1px solid var(--border);
  background:#0b1424;color:var(--text);font-size:14px;transition:border-color .15s,box-shadow .15s}
input:focus{outline:none;border-color:var(--accent);box-shadow:var(--focus-ring)}
input.flex1{flex:1;min-width:180px}
input.num{width:110px}

/* Buttons */
.btn{padding:10px 14px;border-radius:var(--radius-sm);color:#fff;font-weight:600;
  font-size:14px;transition:filter .15s,transform .05s;display:inline-flex;align-items:center;gap:6px}
.btn:hover{filter:brightness(1.08)}
.btn:active{transform:translateY(1px)}
.btn-primary{background:var(--grad-primary)}
.btn-danger{background:var(--grad-danger)}
.btn-ghost{background:rgba(255,255,255,.06);border:1px solid var(--border)}
.btn-sm{padding:7px 10px;font-size:12px;border-radius:8px}

.row{display:flex;flex-wrap:wrap;gap:10px;align-items:center}

/* ============================================================
   5. HERO / EXPEDIÇÃO
   ============================================================ */
.hero{display:flex;flex-direction:column;gap:16px;padding:20px 24px;border-radius:var(--radius-xl);
  background:var(--grad-hero);border:1px solid var(--border)}
.hero-top{display:flex;justify-content:space-between;align-items:center;gap:16px;flex-wrap:wrap}
.hero h2{margin:0 0 6px;font-size:20px}
.hero p{margin:0;color:var(--muted)}
.hero-badge{padding:10px 14px;border-radius:999px;background:rgba(52,211,153,.15);
  color:#bbf7d0;border:1px solid rgba(52,211,153,.25);font-weight:700;font-size:13px}
.hero-panel{display:grid;grid-template-columns:1.1fr .9fr;gap:16px;align-items:start}
.hero-card{background:rgba(7,17,31,.65);border:1px solid var(--border-soft);
  border-radius:var(--radius-md);padding:14px}
.hero-form{display:flex;flex-wrap:wrap;gap:10px;align-items:end}
.hero-form input{min-width:100px}
.hero-form .flex1{min-width:140px}
.hero-summary{margin-top:10px;color:#c7f5ff;font-size:13px;font-weight:500}

.expedicao-list{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:12px;max-height:520px;overflow-y:auto;padding-right:4px}
.expedicao-item{background:var(--panel-3);border:1px solid var(--border-soft);
  border-radius:var(--radius-md);padding:12px}
.expedicao-item-header{display:flex;justify-content:space-between;align-items:center;gap:8px;margin-bottom:6px}
.expedicao-item-header strong{font-size:14px}
.expedicao-item small{color:var(--muted);display:block}
.box-stack{display:flex;flex-direction:column;gap:6px;margin-top:10px}
.box-group{display:flex;gap:6px;align-items:flex-end;flex-wrap:wrap}
.box-card{width:46px;height:54px;border-radius:8px;border:1px solid rgba(56,189,248,.35);
  background:var(--grad-box);box-shadow:0 6px 12px rgba(0,0,0,.24);
  display:flex;flex-direction:column;justify-content:center;align-items:center;
  font-weight:700;color:#fff;position:relative;transition:transform .1s}
.box-card:hover{transform:translateY(-2px)}
.box-card::after{content:'';position:absolute;inset:4px;border:1px dashed rgba(255,255,255,.4);border-radius:6px;pointer-events:none}
.box-card .box-label{font-size:9px;opacity:.85}
.box-card .box-pairs{font-size:11px}
.box-card.broken{background:var(--grad-box-broken)}
.expedicao-actions{display:flex;gap:8px;margin-top:10px}
.expedicao-empty{color:var(--muted);font-size:13px;padding:8px 0;text-align:center}

/* ============================================================
   6. KPIS
   ============================================================ */
.kpis{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px}
.kpi-label{font-size:13px;color:var(--muted);display:flex;align-items:center;gap:6px}
.kpi-value{font-size:34px;font-weight:700;color:var(--accent);margin-top:8px;font-variant-numeric:tabular-nums}
.kpi-delta{font-size:12px;color:var(--muted);margin-top:4px}

/* ============================================================
   7. WORKSPACE / TABLE
   ============================================================ */
.workspace-grid{display:grid;grid-template-columns:1.4fr .6fr;gap:20px}

.table-wrap{overflow-x:auto}
table{width:100%;border-collapse:separate;border-spacing:0;margin-top:10px;font-size:14px}
th{background:rgba(37,99,235,.25);padding:10px;border-bottom:1px solid var(--border);
  text-align:left;color:var(--text-soft);font-weight:600;position:sticky;top:0;user-select:none}
th.sortable{cursor:pointer}
th.sortable:hover{background:rgba(37,99,235,.4)}
th .sort-ind{opacity:.5;margin-left:4px;font-size:10px}
td{padding:10px;border-bottom:1px solid var(--border);color:#e2e8f0}
tbody tr:hover{background:rgba(56,189,248,.05)}
.empty{color:var(--muted);text-align:center;padding:20px}
.table-footer{display:flex;justify-content:space-between;gap:8px;margin-top:10px;
  padding-top:10px;border-top:1px solid var(--border);color:var(--muted);font-size:13px}

/* ============================================================
   8. CHARTS
   ============================================================ */
.charts{display:grid;grid-template-columns:1fr 1fr;gap:20px}
.chart-visual{min-height:220px}
.bar-chart{display:flex;align-items:flex-end;gap:10px;height:220px;padding-top:10px}
.bar-item{flex:1;display:flex;flex-direction:column;align-items:center;gap:8px;min-width:0}
.bar-track{width:100%;max-width:36px;height:150px;background:rgba(255,255,255,.08);
  border-radius:999px;overflow:hidden;display:flex;align-items:flex-end}
.bar-fill{width:100%;background:linear-gradient(180deg,var(--accent),var(--accent-2));
  border-radius:999px;min-height:4px;transition:height .4s cubic-bezier(.4,0,.2,1)}
.bar-label{font-size:11px;color:var(--muted);text-align:center;line-height:1.2;
  overflow:hidden;text-overflow:ellipsis;white-space:nowrap;max-width:100%}
.bar-value{font-size:12px;color:var(--text-soft);font-weight:600;font-variant-numeric:tabular-nums}
.pie-shell{display:grid;place-items:center;min-height:220px}
.pie-donut{width:180px;height:180px;border-radius:50%;position:relative;
  box-shadow:inset 0 0 0 12px rgba(255,255,255,.04);transition:background .4s}
.pie-donut::after{content:'';position:absolute;inset:34px;background:var(--panel);border-radius:50%}
.pie-legend{display:flex;flex-wrap:wrap;gap:8px;margin-top:10px;justify-content:center}
.pie-chip{display:flex;align-items:center;gap:6px;font-size:12px;color:var(--muted)}
.pie-swatch{width:10px;height:10px;border-radius:50%}

/* ============================================================
   9. UTILITIES / TOAST
   ============================================================ */
.view-hidden{display:none !important}
.section{margin:0}

#toast{position:fixed;bottom:20px;right:20px;background:var(--panel-2);color:var(--text);
  padding:12px 16px;border-radius:var(--radius-sm);border:1px solid var(--border);
  box-shadow:var(--shadow-lg);opacity:0;transform:translateY(10px);transition:all .25s;
  pointer-events:none;z-index:1000;font-size:14px;max-width:320px}
#toast.show{opacity:1;transform:translateY(0)}
#toast.success{border-color:rgba(52,211,153,.4)}
#toast.error{border-color:rgba(248,113,113,.4)}

/* ============================================================
   10. RESPONSIVE
   ============================================================ */
@media(max-width:1100px){
  .hero-panel,.workspace-grid,.charts{grid-template-columns:1fr}
}
@media(max-width:900px){
  .app-shell{flex-direction:column}
  .sidebar{width:100%;height:auto;position:static;border-right:0;border-bottom:1px solid var(--border)}
  .nav-links{flex-direction:row;overflow-x:auto}
  .nav-links button{white-space:nowrap}
  .main-panel{padding:16px}
  .topbar h1{font-size:18px}
  table{font-size:12px}
}

@media(prefers-reduced-motion:reduce){
  *{transition:none !important;animation:none !important}
}
</style>
</head>
<body>

<div class="app-shell">

  <!-- ===== SIDEBAR ===== -->
  <aside class="sidebar">
    <div class="brand">
      <div class="brand-icon" aria-hidden="true">FB</div>
      <div>
        <h3>FB Qualidade</h3>
        <p>Dashboard de produção</p>
      </div>
    </div>
    <nav class="nav-links" aria-label="Navegação principal">
      <button type="button" class="active" data-view="overview">Visão Geral</button>
      <button type="button" data-view="products">Expedição</button>
      <button type="button" data-view="production">Produção</button>
      <button type="button" data-view="quality">Qualidade</button>
      <button type="button" data-view="report">Relatórios</button>
    </nav>
  </aside>

  <!-- ===== MAIN ===== -->
  <main class="main-panel">

    <header class="topbar">
      <div>
        <p class="eyebrow">Segundo Turno</p>
        <h1>Relatório de Qualidade · Produção · Linha 56</h1>
      </div>
      <div class="topbar-actions">
        <span class="pill" id="clockPill" aria-live="polite">--:--</span>
      </div>
    </header>

    <!-- HERO / EXPEDIÇÃO -->
    <section id="heroSection" class="hero" aria-labelledby="heroTitle">
      <div class="hero-top">
        <div>
          <h2 id="heroTitle">Rua 12 de Expedição</h2>
          <p>Controle manual das caixas finalizadas por produto, com visualização em grupos de 5 caixas.</p>
        </div>
        <div class="hero-badge" id="expBadge">0 caixas</div>
      </div>
      <div class="hero-panel">
        <div class="hero-card">
          <form class="hero-form" id="expForm" autocomplete="off">
            <input id="expProduto" class="flex1" placeholder="Produto finalizado" required aria-label="Produto" />
            <input id="expCaixas" type="number" min="1" placeholder="Caixas" required aria-label="Caixas" />
            <input id="expPares" type="number" min="1" max="15" placeholder="Pares/caixa" required aria-label="Pares por caixa" />
            <input id="expQuebradas" type="number" min="0" placeholder="Quebradas" aria-label="Caixas quebradas" />
            <button type="submit" class="btn btn-primary">Salvar</button>
          </form>
          <div id="expResumo" class="hero-summary" aria-live="polite"></div>
        </div>
        <div class="hero-card">
          <div id="expedicaoLista" class="expedicao-list" aria-live="polite"></div>
        </div>
      </div>
    </section>

    <!-- KPIS -->
    <section id="kpisSection" class="kpis" aria-label="Indicadores">
      <div class="card"><div class="kpi-label">Total Caixas</div><div class="kpi-value" id="kCaixas">0</div></div>
      <div class="card"><div class="kpi-label">Calçados Soltos</div><div class="kpi-value" id="kSoltos">0</div></div>
      <div class="card"><div class="kpi-label">Total Unidades</div><div class="kpi-value" id="kUnidades">0</div></div>
      <div class="card"><div class="kpi-label">Produtos</div><div class="kpi-value" id="kProdutos">0</div></div>
    </section>

    <!-- WORKSPACE -->
    <section id="workspaceSection" class="workspace-grid">
      <div class="section card">
        <h2>Cadastro de Produção</h2>
        <form class="row" id="prodForm" autocomplete="off">
          <input id="produto" class="flex1" placeholder="Produto" required aria-label="Produto" />
          <input id="caixas" class="num" type="number" min="0" placeholder="Caixas" aria-label="Caixas" />
          <input id="soltos" class="num" type="number" min="0" placeholder="Soltos" aria-label="Soltos" />
          <input id="upc" class="num" type="number" min="1" placeholder="Un/Caixa" value="12" aria-label="Unidades por caixa" />
          <button type="submit" class="btn btn-primary">Adicionar</button>
          <button type="button" class="btn btn-ghost" data-action="export">Exportar CSV</button>
          <button type="button" class="btn btn-ghost" data-action="import">Importar CSV</button>
          <input type="file" id="csvFile" accept=".csv" hidden />
          <button type="button" class="btn btn-danger" data-action="clear">Limpar</button>
        </form>
      </div>

      <div class="section card">
        <h2>Pesquisa</h2>
        <input id="search" style="width:100%" placeholder="Buscar produto..." aria-label="Buscar produto" />
      </div>
    </section>

    <!-- REPORT -->
    <div id="reportSection">
      <div class="section card table-wrap">
        <h2>Dados de Produção</h2>
        <table>
          <thead><tr>
            <th class="sortable" data-sort="produto">Produto <span class="sort-ind"></span></th>
            <th class="sortable" data-sort="caixas">Caixas <span class="sort-ind"></span></th>
            <th class="sortable" data-sort="soltos">Soltos <span class="sort-ind"></span></th>
            <th class="sortable" data-sort="unidadesPorCaixa">Un/Caixa <span class="sort-ind"></span></th>
            <th class="sortable" data-sort="total">Total <span class="sort-ind"></span></th>
            <th>Ações</th>
          </tr></thead>
          <tbody id="tbody"></tbody>
        </table>
        <div class="table-footer">
          <span id="tableInfo">0 itens</span>
          <span id="tableTotal">Total geral: 0</span>
        </div>
      </div>

      <div class="charts">
        <div class="card"><h3>Produção por Produto</h3><div id="barChart" class="chart-visual"></div></div>
        <div class="card"><h3>Distribuição</h3><div id="pieChart" class="chart-visual"></div></div>
      </div>
    </div>
  </main>
</div>

<div id="toast" role="status" aria-live="polite"></div>

<script>
'use strict';
/* ============================================================
   FB QUALIDADE — DASHBOARD
   Estrutura modular: state → storage → utils → render → events
   ============================================================ */
(() => {

  // ---------- Configuração ----------
  const CFG = {
    STORAGE_ITEMS: 'wurth_v11_items',
    STORAGE_EXPED: 'wurth_expedicao_v1',
    STORAGE_SORT:  'fb_sort_v1',
    COLORS: ['#38bdf8','#2563eb','#8b5cf6','#f59e0b','#10b981','#ef4444','#ec4899','#14b8a6'],
    VIEWS: {
      overview:   ['heroSection','kpisSection','workspaceSection','reportSection'],
      products:   ['heroSection'],
      production: ['kpisSection','workspaceSection'],
      quality:    ['reportSection'],
      report:     ['reportSection'],
    },
  };

  // ---------- State ----------
  const state = {
    items:    loadJSON(CFG.STORAGE_ITEMS, []),
    exped:    loadJSON(CFG.STORAGE_EXPED, []),
    sort:     loadJSON(CFG.STORAGE_SORT, {key:'produto', dir:'asc'}),
    search:   '',
  };

  // ---------- Storage helpers ----------
  function loadJSON(key, fallback){
    try{ return JSON.parse(localStorage.getItem(key)) ?? fallback; }
    catch{ return fallback; }
  }
  const persistItems = () => localStorage.setItem(CFG.STORAGE_ITEMS, JSON.stringify(state.items));
  const persistExped = () => localStorage.setItem(CFG.STORAGE_EXPED, JSON.stringify(state.exped));
  const persistSort  = () => localStorage.setItem(CFG.STORAGE_SORT, JSON.stringify(state.sort));

  // ---------- Utils ----------
  const $  = (sel, root=document) => root.querySelector(sel);
  const $$ = (sel, root=document) => root.querySelectorAll(sel);
  const fmt = n => Number(n||0).toLocaleString('pt-BR');
  const totalUn = i => i.caixas * i.unidadesPorCaixa + i.soltos;
  const escapeHTML = s => String(s).replace(/[&<>"']/g, c =>
    ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
  const debounce = (fn, ms=200) => { let t; return (...a) => { clearTimeout(t); t=setTimeout(()=>fn(...a),ms); }; };

  // DOM cache (elementos usados repetidamente)
  const dom = {};
  function cacheDom(){
    ['kCaixas','kSoltos','kUnidades','kProdutos','tbody','tableInfo','tableTotal',
     'barChart','pieChart','expedicaoLista','expResumo','expBadge','search',
     'produto','caixas','soltos','upc','expProduto','expCaixas','expPares','expQuebradas',
     'clockPill','toast'].forEach(id => dom[id] = document.getElementById(id));
  }

  // ---------- Toast ----------
  let toastTimer;
  function toast(msg, type='success'){
    const el = dom.toast;
    el.textContent = msg;
    el.className = 'show ' + type;
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => el.className = '', 2200);
  }

  // ---------- Produção (items) ----------
  function addItem(e){
    e.preventDefault();
    const nome = dom.produto.value.trim();
    if(!nome) return;
    const c = Number(dom.caixas.value)||0;
    const s = Number(dom.soltos.value)||0;
    const u = Number(dom.upc.value)||0;
    const idx = state.items.findIndex(i => i.produto.toLowerCase() === nome.toLowerCase());
    if(idx >= 0){
      state.items[idx].caixas += c;
      state.items[idx].soltos += s;
      if(u) state.items[idx].unidadesPorCaixa = u;
    } else {
      state.items.push({id:crypto.randomUUID?.() || Date.now()+Math.random(),
        produto:nome, caixas:c, soltos:s, unidadesPorCaixa:u});
    }
    dom.produto.value = dom.caixas.value = dom.soltos.value = '';
    dom.produto.focus();
    persistItems(); renderProduction();
    toast('Produto salvo');
  }

  function removeItem(id){
    state.items = state.items.filter(i => String(i.id) !== String(id));
    persistItems(); renderProduction();
    toast('Removido');
  }

  function clearAll(){
    if(!confirm('Limpar todos os dados de produção?')) return;
    state.items = [];
    persistItems(); renderProduction();
    toast('Dados limpos');
  }

  function exportCSV(){
    if(!state.items.length){ toast('Nada para exportar','error'); return; }
    const header = 'Produto,Caixas,Soltos,UnidadesPorCaixa,TotalUnidades\n';
    const rows = state.items.map(i =>
      `"${i.produto.replace(/"/g,'""')}",${i.caixas},${i.soltos},${i.unidadesPorCaixa},${totalUn(i)}`
    ).join('\n');
    const blob = new Blob([header+rows], {type:'text/csv;charset=utf-8'});
    const url = URL.createObjectURL(blob);
    const a = Object.assign(document.createElement('a'),
      {href:url, download:`producao_${new Date().toISOString().slice(0,10)}.csv`});
    a.click();
    URL.revokeObjectURL(url);
    toast('CSV exportado');
  }

  function importCSV(file){
    const reader = new FileReader();
    reader.onload = () => {
      try{
        const lines = reader.result.split(/\r?\n/).filter(Boolean).slice(1);
        let added = 0;
        lines.forEach(line => {
          const parts = line.match(/(".*?"|[^,]+)/g);
          if(!parts || parts.length < 4) return;
          const produto = parts[0].replace(/^"|"$/g,'').replace(/""/g,'"');
          const caixas = Number(parts[1])||0;
          const soltos = Number(parts[2])||0;
          const upc = Number(parts[3])||1;
          if(!produto) return;
          state.items.push({id:crypto.randomUUID?.() || Date.now()+Math.random()+added,
            produto, caixas, soltos, unidadesPorCaixa:upc});
          added++;
        });
        persistItems(); renderProduction();
        toast(`${added} itens importados`);
      } catch { toast('Erro ao importar','error'); }
    };
    reader.readAsText(file);
  }

  // ---------- Render: KPIs ----------
  function renderKpis(){
    let tc=0, ts=0, tu=0;
    for(const i of state.items){ tc+=i.caixas; ts+=i.soltos; tu+=totalUn(i); }
    dom.kCaixas.textContent   = fmt(tc);
    dom.kSoltos.textContent   = fmt(ts);
    dom.kUnidades.textContent = fmt(tu);
    dom.kProdutos.textContent = fmt(state.items.length);
  }

  // ---------- Render: Tabela ----------
  function sortedItems(){
    const q = state.search.toLowerCase();
    const list = q ? state.items.filter(i => i.produto.toLowerCase().includes(q)) : state.items.slice();
    const {key, dir} = state.sort;
    const mult = dir === 'asc' ? 1 : -1;
    list.sort((a,b) => {
      const va = key==='total' ? totalUn(a) : a[key];
      const vb = key==='total' ? totalUn(b) : b[key];
      if(typeof va === 'string') return va.localeCompare(vb,'pt-BR')*mult;
      return (va-vb)*mult;
    });
    return list;
  }

  function renderTabela(){
    const list = sortedItems();
    if(!list.length){
      dom.tbody.innerHTML = '<tr><td class="empty" colspan="6">Nenhum produto cadastrado.</td></tr>';
    } else {
      const frag = document.createDocumentFragment();
      for(const i of list){
        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td>${escapeHTML(i.produto)}</td>
          <td>${fmt(i.caixas)}</td>
          <td>${fmt(i.soltos)}</td>
          <td>${fmt(i.unidadesPorCaixa)}</td>
          <td><strong>${fmt(totalUn(i))}</strong></td>
          <td><button class="btn btn-danger btn-sm" data-remove="${i.id}">Excluir</button></td>`;
        frag.appendChild(tr);
      }
      dom.tbody.replaceChildren(frag);
    }
    dom.tableInfo.textContent = `${list.length} ${list.length===1?'item':'itens'}`;
    const total = list.reduce((s,i)=>s+totalUn(i),0);
    dom.tableTotal.textContent = `Total exibido: ${fmt(total)} un.`;

    // sort indicators
    $$('th.sortable').forEach(th => {
      const ind = th.querySelector('.sort-ind');
      ind.textContent = th.dataset.sort === state.sort.key ? (state.sort.dir==='asc'?'▲':'▼') : '';
    });
  }

  // ---------- Render: Charts ----------
  function renderCharts(){
    const labels = state.items.map(i => i.produto);
    const data   = state.items.map(totalUn);
    const max = Math.max(...data, 1);

    // Bar chart
    if(!labels.length){
      dom.barChart.innerHTML = '<div class="empty">Sem dados</div>';
    } else {
      dom.barChart.innerHTML = `<div class="bar-chart">${labels.map((label,idx)=>{
        const h = Math.max(6, Math.round((data[idx]/max)*100));
        return `<div class="bar-item" title="${escapeHTML(label)}: ${fmt(data[idx])}">
          <div class="bar-track"><div class="bar-fill" style="height:${h}%"></div></div>
          <div class="bar-label">${escapeHTML(label)}</div>
          <div class="bar-value">${fmt(data[idx])}</div>
        </div>`;
      }).join('')}</div>`;
    }

    // Pie chart
    const total = data.reduce((s,v)=>s+v,0);
    if(!total){
      dom.pieChart.innerHTML = '<div class="empty">Sem dados</div>';
      return;
    }
    let start = 0;
    const segments = data.map((v,idx) => {
      const pct = (v/total)*100;
      const seg = `${CFG.COLORS[idx%CFG.COLORS.length]} ${start}% ${start+pct}%`;
      start += pct;
      return seg;
    }).join(', ');
    const legend = labels.map((label,idx) =>
      `<div class="pie-chip"><span class="pie-swatch" style="background:${CFG.COLORS[idx%CFG.COLORS.length]}"></span>${escapeHTML(label)}</div>`
    ).join('');
    dom.pieChart.innerHTML =
      `<div class="pie-shell"><div class="pie-donut" style="background:conic-gradient(${segments})"></div></div>
       <div class="pie-legend">${legend}</div>`;
  }

  // ---------- Expedição ----------
  function saveExped(e){
    e.preventDefault();
    const produto = dom.expProduto.value.trim();
    if(!produto) return;
    const caixas = Number(dom.expCaixas.value)||0;
    const pares  = Number(dom.expPares.value)||0;
    const quebradas = Number(dom.expQuebradas.value)||0;
    if(!caixas || !pares){ toast('Preencha caixas e pares','error'); return; }
    const idx = state.exped.findIndex(i => i.produto.toLowerCase() === produto.toLowerCase());
    const entry = {produto, caixas, paresPorCaixa:pares, caixasQuebradas:quebradas};
    if(idx >= 0){
      state.exped[idx] = {...state.exped[idx], ...entry};
    } else {
      state.exped.push({id:crypto.randomUUID?.() || Date.now()+Math.random(), ...entry});
    }
    dom.expProduto.value = dom.expCaixas.value = dom.expPares.value = dom.expQuebradas.value = '';
    dom.expProduto.focus();
    persistExped(); renderExpedicao();
    toast('Expedição atualizada');
  }

  function removeExped(id){
    state.exped = state.exped.filter(i => String(i.id) !== String(id));
    persistExped(); renderExpedicao();
  }

  function renderExpedicao(){
    let totalCaixas=0, totalPares=0, totalQuebradas=0;
    for(const i of state.exped){
      totalCaixas += i.caixas;
      totalPares  += i.caixas * i.paresPorCaixa;
      totalQuebradas += (i.caixasQuebradas||0);
    }
    dom.expResumo.textContent = `${fmt(totalCaixas)} caixas • ${fmt(totalPares)} pares • ${fmt(totalQuebradas)} quebradas`;
    dom.expBadge.textContent  = `${fmt(totalCaixas)} caixas`;

    if(!state.exped.length){
      dom.expedicaoLista.innerHTML = '<div class="expedicao-empty">Nenhum produto finalizado.</div>';
      return;
    }
    dom.expedicaoLista.innerHTML = state.exped.map(item => {
      const quebradas = item.caixasQuebradas||0;
      const grupos = [];
      for(let g=0; g < Math.ceil(item.caixas/5); g++){
        const start = g*5;
        const end = Math.min(start+5, item.caixas);
        let group = '';
        for(let idx=start; idx<end; idx++){
          const broken = idx < quebradas;
          group += `<div class="box-card ${broken?'broken':''}" title="Caixa ${idx+1}${broken?' (quebrada)':''}">
            <span class="box-label">Cx ${idx+1}</span>
            <span class="box-pairs">${item.paresPorCaixa}</span>
          </div>`;
        }
        grupos.push(`<div class="box-group">${group}</div>`);
      }
      return `<div class="expedicao-item">
        <div class="expedicao-item-header">
          <strong>${escapeHTML(item.produto)}</strong>
          <span class="hero-badge">${item.caixas} cx</span>
        </div>
        <small>${item.paresPorCaixa} pares/cx • ${quebradas} quebradas • ${fmt(item.caixas*item.paresPorCaixa)} pares</small>
        <div class="box-stack">${grupos.join('')}</div>
        <div class="expedicao-actions">
          <button class="btn btn-danger btn-sm" data-remove-exp="${item.id}">Excluir</button>
        </div>
      </div>`;
    }).join('');
  }

  // ---------- Views ----------
  function showView(view){
    const active = CFG.VIEWS[view] || CFG.VIEWS.overview;
    ['heroSection','kpisSection','workspaceSection','reportSection'].forEach(id => {
      document.getElementById(id).classList.toggle('view-hidden', !active.includes(id));
    });
    $$('.nav-links button').forEach(b => b.classList.toggle('active', b.dataset.view === view));
    history.replaceState(null, '', '#'+view);
  }

  // ---------- Clock ----------
  function tickClock(){
    dom.clockPill.textContent = new Date().toLocaleTimeString('pt-BR',{hour:'2-digit',minute:'2-digit'});
  }

  // ---------- Render all ----------
  function renderProduction(){ renderKpis(); renderTabela(); renderCharts(); }
  function renderAll(){ renderProduction(); renderExpedicao(); }

  // ---------- Events ----------
  function bindEvents(){
    // Nav
    $$('.nav-links button').forEach(b =>
      b.addEventListener('click', () => showView(b.dataset.view)));

    // Formulários
    $('#prodForm').addEventListener('submit', addItem);
    $('#expForm').addEventListener('submit', saveExped);

    // Ações do toolbar (delegado)
    $('#prodForm').addEventListener('click', e => {
      const action = e.target.closest('[data-action]')?.dataset.action;
      if(action === 'export') exportCSV();
      else if(action === 'import') $('#csvFile').click();
      else if(action === 'clear') clearAll();
    });
    $('#csvFile').addEventListener('change', e => {
      const f = e.target.files[0];
      if(f) importCSV(f);
      e.target.value = '';
    });

    // Tabela: remover + sort
    dom.tbody.addEventListener('click', e => {
      const id = e.target.closest('[data-remove]')?.dataset.remove;
      if(id) removeItem(id);
    });
    $$('th.sortable').forEach(th =>
      th.addEventListener('click', () => {
        const key = th.dataset.sort;
        state.sort = {key, dir: state.sort.key===key && state.sort.dir==='asc' ? 'desc' : 'asc'};
        persistSort(); renderTabela();
      })
    );

    // Expedição: remover (delegado)
    dom.expedicaoLista.addEventListener('click', e => {
      const id = e.target.closest('[data-remove-exp]')?.dataset.removeExp;
      if(id) removeExped(id);
    });

    // Busca (debounced)
    dom.search.addEventListener('input', debounce(e => {
      state.search = e.target.value;
      renderTabela();
    }, 150));

    // Atalhos
    document.addEventListener('keydown', e => {
      if(e.key === '/' && document.activeElement.tagName !== 'INPUT'){
        e.preventDefault(); dom.search.focus();
      }
    });
  }

  // ---------- Init ----------
  document.addEventListener('DOMContentLoaded', () => {
    cacheDom();
    bindEvents();
    renderAll();
    const initialView = (location.hash.slice(1) in CFG.VIEWS) ? location.hash.slice(1) : 'overview';
    showView(initialView);
    tickClock(); setInterval(tickClock, 30000);
  });

})();
</script>
</body>
</html>
