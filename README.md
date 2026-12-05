<title>Liquid Leak Calculator</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600;700&family=IBM+Plex+Sans+Condensed:wght@500;600;700&family=IBM+Plex+Mono:wght@400;500&display=swap">
<style>
/* Layout: process-safety worksheet — numbered input blocks on the left, live result sheet on the right; stacks to one column on phones */
:root{
  --bg:#f3f4f2; --panel:#ffffff; --ink:#1b2229; --ink-2:#4b5560; --ink-3:#7c8690;
  --line:#d9ddd8; --line-2:#e9ece8; --field:#fbfbfa;
  --accent:#b4531a; --accent-soft:#f6e6da; --accent-ink:#8a3c0f;
  --steel:#2f4a5e; --steel-soft:#e3eaef;
  --ok:#2f7a4b; --ok-soft:#e1f1e6; --warn:#a66a00; --warn-soft:#fbefd6; --bad:#b42f2f; --bad-soft:#f8e1e0;
  --f-display:"IBM Plex Sans Condensed","Arial Narrow",system-ui,sans-serif;
  --f-body:"IBM Plex Sans",system-ui,-apple-system,"Segoe UI",sans-serif;
  --f-mono:"IBM Plex Mono",ui-monospace,"SFMono-Regular",Consolas,monospace;
}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]){
  --bg:#14181c; --panel:#1b2026; --ink:#e7eaec; --ink-2:#b2bac2; --ink-3:#86909a;
  --line:#2e363e; --line-2:#252c33; --field:#161b20;
  --accent:#e58a4e; --accent-soft:#3a271b; --accent-ink:#f2b088;
  --steel:#9cc0d8; --steel-soft:#1f2c36;
  --ok:#6cc48d; --ok-soft:#183024; --warn:#e5b14d; --warn-soft:#332710; --bad:#ef7b7b; --bad-soft:#3a1d1d;
  color-scheme:dark}}
:root[data-theme="dark"]{
  --bg:#14181c; --panel:#1b2026; --ink:#e7eaec; --ink-2:#b2bac2; --ink-3:#86909a;
  --line:#2e363e; --line-2:#252c33; --field:#161b20;
  --accent:#e58a4e; --accent-soft:#3a271b; --accent-ink:#f2b088;
  --steel:#9cc0d8; --steel-soft:#1f2c36;
  --ok:#6cc48d; --ok-soft:#183024; --warn:#e5b14d; --warn-soft:#332710; --bad:#ef7b7b; --bad-soft:#3a1d1d;
  color-scheme:dark}
*{box-sizing:border-box}
[hidden]{display:none!important}
body{background:var(--bg);color:var(--ink);font-family:var(--f-body);font-size:14px;line-height:1.45}
.wrap{max-width:1480px;margin:0 auto;padding-block:20px 48px;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
header.top{display:flex;flex-wrap:wrap;align-items:flex-end;justify-content:space-between;gap:12px 24px;border-bottom:2px solid var(--ink);padding-bottom:12px;margin-bottom:18px}
header.top h1{font-family:var(--f-display);font-weight:700;font-size:30px;letter-spacing:.01em;margin:0;text-wrap:balance}
header.top h1 span{color:var(--accent)}
header.top p{margin:4px 0 0;color:var(--ink-2);max-width:70ch}
.meta{font-family:var(--f-mono);font-size:12px;color:var(--ink-3);text-align:right}
.meta a{color:var(--steel)}
.grid{display:grid;grid-template-columns:minmax(0,430px) minmax(0,1fr);gap:18px;align-items:start}
@media (max-width:980px){.grid{grid-template-columns:minmax(0,1fr)}}
.col{display:flex;flex-direction:column;gap:14px;min-width:0}
.block{background:var(--panel);border:1px solid var(--line);border-radius:6px;min-width:0}
.block>h2{display:flex;align-items:center;gap:10px;margin:0;padding:10px 14px;border-bottom:1px solid var(--line);font-family:var(--f-display);font-weight:600;font-size:16px;letter-spacing:.02em}
.block>h2 .n{font-family:var(--f-mono);font-size:12px;color:var(--panel);background:var(--steel);border-radius:3px;padding:1px 6px}
.block>h2 .sub{margin-left:auto;font-family:var(--f-body);font-weight:400;font-size:12px;color:var(--ink-3)}
.bd{padding:12px 14px;display:flex;flex-direction:column;gap:10px}
.seg{display:flex;border:1px solid var(--line);border-radius:5px;overflow:hidden}
.seg button{flex:1;border:0;background:var(--field);color:var(--ink-2);font:500 13px var(--f-body);padding:8px 6px;cursor:pointer;border-right:1px solid var(--line)}
.seg button:last-child{border-right:0}
.seg button.on{background:var(--steel);color:var(--panel)}
.seg button:focus-visible{outline:2px solid var(--accent);outline-offset:-2px}
.fields{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px 12px}
.fields .full{grid-column:1/-1}
label.f{display:flex;flex-direction:column;gap:3px;font-size:12px;color:var(--ink-2);min-width:0}
label.f .u{color:var(--ink-3);font-family:var(--f-mono);font-size:11px}
input[type=number],input[type=text],select{width:100%;min-width:0;background:var(--field);color:var(--ink);border:1px solid var(--line);border-radius:4px;padding:6px 8px;font:14px var(--f-mono)}
select{font-family:var(--f-body);font-size:13px}
input:focus-visible,select:focus-visible,button:focus-visible{outline:2px solid var(--accent);outline-offset:1px}
.inrow{display:flex;gap:6px}
.inrow input{flex:1 1 auto}
.inrow select{flex:0 0 108px}
.chk{display:flex;align-items:center;gap:8px;font-size:13px;color:var(--ink-2)}
.hint{font-size:12px;color:var(--ink-3);margin:0}
.comp{width:100%;border-collapse:collapse;font-size:13px}
.comp td{padding:3px 4px;border-bottom:1px solid var(--line-2)}
.comp td.g{font-size:11px;text-transform:uppercase;letter-spacing:.06em;color:var(--ink-3);padding-top:8px}
.comp input[type=number]{padding:3px 6px;font-size:13px}
.comp tr.off td.nm{color:var(--ink-3)}
.compbox{max-height:300px;overflow:auto;border:1px solid var(--line);border-radius:4px}
.sum{font-family:var(--f-mono);font-size:12px}
.sum.err{color:var(--bad)}
.btn{border:1px solid var(--line);background:var(--field);color:var(--ink);border-radius:4px;padding:6px 10px;font:500 13px var(--f-body);cursor:pointer}
.btn:hover{border-color:var(--ink-3)}
.btn.primary{background:var(--accent);border-color:var(--accent);color:#fff;font-weight:600;padding:10px 14px;font-size:14px}
.btn.primary:hover{filter:brightness(1.07)}
.btn.sm{padding:3px 8px;font-size:12px}
.btnrow{display:flex;flex-wrap:wrap;gap:6px}
.cases{width:100%;border-collapse:collapse}
.cases th{font-size:11px;text-transform:uppercase;letter-spacing:.05em;color:var(--ink-3);text-align:left;font-weight:600;padding:2px 4px}
.cases td{padding:3px 4px}
.cases td.x{width:30px}
.cases .rm{border:0;background:none;color:var(--ink-3);cursor:pointer;font-size:16px;line-height:1}
.cases .rm:hover{color:var(--bad)}
/* properties */
.props{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:0;border:1px solid var(--line);border-radius:4px;overflow:hidden}
.props div{display:flex;justify-content:space-between;gap:8px;padding:5px 8px;border-bottom:1px solid var(--line-2);font-size:12.5px}
.props div:nth-child(odd){border-right:1px solid var(--line-2)}
.props b{font-family:var(--f-mono);font-weight:500;font-variant-numeric:tabular-nums;white-space:nowrap}
.props span{color:var(--ink-2)}
.tag{display:inline-block;font:600 11px var(--f-body);letter-spacing:.04em;text-transform:uppercase;padding:2px 7px;border-radius:3px}
.tag.ok{background:var(--ok-soft);color:var(--ok)} .tag.warn{background:var(--warn-soft);color:var(--warn)} .tag.bad{background:var(--bad-soft);color:var(--bad)} .tag.info{background:var(--steel-soft);color:var(--steel)}
.notes{margin:0;padding-left:18px;font-size:12.5px;color:var(--ink-2)}
.notes li{margin:2px 0}
.warnbox{background:var(--warn-soft);color:var(--ink);border-left:3px solid var(--warn);padding:8px 10px;font-size:12.5px;border-radius:3px}
/* results */
.summary{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:10px}
.sc{border:1px solid var(--line);border-radius:5px;padding:10px 12px;background:var(--panel);display:flex;flex-direction:column;gap:4px;min-width:0}
.sc .h{display:flex;justify-content:space-between;align-items:center;gap:6px;font-family:var(--f-display);font-weight:600;font-size:15px}
.sc .big{font-family:var(--f-mono);font-size:22px;font-weight:500;font-variant-numeric:tabular-nums}
.sc .big small{font-size:12px;color:var(--ink-3);margin-left:3px}
.sc .kv{display:flex;justify-content:space-between;font-size:12.5px;color:var(--ink-2)}
.sc .kv b{font-family:var(--f-mono);font-weight:500;color:var(--ink)}
.tblwrap{overflow-x:auto;border:1px solid var(--line);border-radius:4px}
table.res{border-collapse:collapse;width:100%;font-size:12.5px;font-variant-numeric:tabular-nums}
table.res th,table.res td{padding:5px 9px;border-bottom:1px solid var(--line-2);text-align:right;white-space:nowrap}
table.res th:first-child,table.res td:first-child{text-align:left;position:sticky;left:0;background:var(--panel);white-space:normal;min-width:190px}
table.res thead th{background:var(--steel-soft);color:var(--ink);font-family:var(--f-display);font-weight:600;font-size:13px;border-bottom:1px solid var(--line)}
table.res thead th:first-child{background:var(--steel-soft)}
table.res tr.sec td{background:var(--line-2);font-size:11px;text-transform:uppercase;letter-spacing:.06em;color:var(--ink-2);font-weight:600;text-align:left}
table.res tr.sec td:first-child{background:var(--line-2)}
table.res td .u{color:var(--ink-3);font-size:11px;margin-left:3px}
table.res td{font-family:var(--f-mono)}
table.res td:first-child{font-family:var(--f-body)}
.chart svg{display:block;width:100%;height:auto}
.chart text{font-family:var(--f-body);fill:var(--ink-2);font-size:11px}
.legend{display:flex;flex-wrap:wrap;gap:14px;font-size:12px;color:var(--ink-2)}
.legend i{display:inline-block;width:12px;height:10px;border-radius:2px;margin-right:5px;vertical-align:-1px}
.toast{font-size:12px;color:var(--ok)}
.toolbar{display:flex;flex-wrap:wrap;gap:6px;align-items:center;justify-content:flex-end;margin-top:8px}
.toolbar .btn{display:inline-flex;align-items:center;gap:6px}
.toolbar svg{width:14px;height:14px;stroke:currentColor;fill:none;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
.status{font-size:12px;color:var(--ink-2);min-height:1em;text-align:right;width:100%}
.status.err{color:var(--bad)}
details summary{cursor:pointer;color:var(--ink-2);font-size:13px}
.method{font-size:12.5px;color:var(--ink-2)}
.method h3{font-family:var(--f-display);font-size:14px;color:var(--ink);margin:12px 0 4px}
.method p{margin:4px 0;max-width:95ch}
code{font-family:var(--f-mono);font-size:12px;background:var(--line-2);padding:0 4px;border-radius:3px}
@media (prefers-reduced-motion:reduce){*{transition:none!important}}
</style>

<div class="wrap">
<header class="top">
  <div>
    <h1>Liquid Leak Calculator <span>·</span> Pipeline, Vessel &amp; Tank</h1>
    <p>Release rate for several hole sizes, fluid properties from the Thermocal PR-EOS engine, then flash, rain-out, pool spread and the flammable hydrocarbon area (LFL / ½ LFL cloud) for each case.</p>
  </div>
  <div class="meta">PR-EOS properties · <a href="https://gajuiitg.github.io/Thermocal/" target="_blank" rel="noopener">Thermocal ↗</a><br>Screening tool — not a substitute for PHAST / ALOHA
    <div class="toolbar">
      <button type="button" class="btn" id="btnSave" title="Save all inputs to a .json file you can open later"><svg viewBox="0 0 24 24"><path d="M5 3h11l3 3v15H5z"/><path d="M8 3v6h8V3"/><path d="M8 21v-7h8v7"/></svg>Save inputs</button>
      <button type="button" class="btn" id="btnOpen" title="Load inputs from a saved .json file"><svg viewBox="0 0 24 24"><path d="M3 7h6l2 2h10v10H3z"/></svg>Open saved</button>
      <button type="button" class="btn" id="btnReport" title="Save the full results as an HTML report"><svg viewBox="0 0 24 24"><path d="M6 2h9l5 5v15H6z"/><path d="M14 2v6h6"/><path d="M9 13h8M9 17h8"/></svg>Save report</button>
      <button type="button" class="btn" id="btnPrint" title="Print the report or save it as PDF"><svg viewBox="0 0 24 24"><path d="M6 9V3h12v6"/><rect x="3" y="9" width="18" height="8" rx="1"/><path d="M6 14h12v7H6z"/></svg>Print / PDF</button>
      <input type="file" id="fileIn" accept=".json,application/json" hidden>
      <div class="status" id="ioMsg" role="status"></div>
    </div>
  </div>
</header>

<div class="grid">
<!-- ================= INPUTS ================= -->
<div class="col">

<section class="block">
  <h2><span class="n">1</span>Leak source</h2>
  <div class="bd">
    <div class="fields">
      <label class="f">Study title / line or equipment tag<input type="text" id="study" value="Propylene transfer line — leak study"></label>
      <label class="f">Prepared by<input type="text" id="author" value=""></label>
    </div>
    <div class="seg" id="srcSeg">
      <button type="button" data-src="pipeline" class="on">Pipeline</button>
      <button type="button" data-src="vessel">Pressure vessel</button>
      <button type="button" data-src="tank">Atm. tank</button>
    </div>
    <div class="fields">
      <label class="f full"><span id="pLabel">Operating pressure at source</span>
        <div class="inrow"><input type="number" id="P1" value="18" step="0.1"><select id="Punit"><option value="barg">barg</option><option value="kgcm2g">kg/cm²g</option><option value="kPag">kPag</option><option value="psig">psig</option><option value="bara">bara</option></select></div></label>
      <label class="f">Liquid temperature <span class="u">°C</span><input type="number" id="T1" value="40" step="0.5"></label>
      <label class="f">Atmospheric pressure <span class="u">kPa abs</span><input type="number" id="Pa" value="101.325" step="0.1"></label>
    </div>
    <div class="fields" id="pipeFields">
      <label class="f">Pipe inside diameter <span class="u">mm</span><input type="number" id="ID" value="202.7" step="0.1"></label>
      <label class="f">Length, pressure source → leak <span class="u">m</span><input type="number" id="Lp" value="1000" step="10"></label>
      <label class="f">Wall roughness <span class="u">mm</span><input type="number" id="eps" value="0.046" step="0.001"></label>
      <label class="f">Fittings K (sum) <span class="u">–</span><input type="number" id="Kf" value="5" step="0.5"></label>
      <label class="f">Isolated section length <span class="u">m</span><input type="number" id="Liso" value="1000" step="10"></label>
      <label class="f">Inventory released after isolation <span class="u">%</span><input type="number" id="invFrac" value="100" step="5"></label>
      <label class="chk full"><input type="checkbox" id="dbl" checked> Full-bore rupture is double-ended (both pipe ends feed the leak)</label>
    </div>
    <div class="fields" id="vesFields" hidden>
      <label class="f">Geometry<select id="geo"><option value="sphere">Sphere</option><option value="horizontal">Horizontal bullet / drum</option><option value="vertical">Vertical cylinder</option></select></label>
      <label class="f">Diameter <span class="u">m</span><input type="number" id="vD" value="15" step="0.1"></label>
      <label class="f" id="vLwrap">Length / height <span class="u">m</span><input type="number" id="vL" value="30" step="0.1"></label>
      <label class="f">Liquid level from bottom <span class="u">m</span><input type="number" id="vLev" value="9" step="0.1"></label>
      <label class="f">Hole elevation from bottom <span class="u">m</span><input type="number" id="vHole" value="0.3" step="0.1"></label>
      <p class="hint full">Gas-space pressure is held constant while the liquid drains (vapour pressure keeps saturated liquid at pressure). Liquid head above the hole is added.</p>
    </div>
    <div class="fields">
      <label class="f">Discharge coefficient C<sub>d</sub> <span class="u">–</span><input type="number" id="Cd" value="0.61" step="0.01"></label>
      <label class="f">Release duration limit <span class="u">min</span><input type="number" id="tIso" value="10" step="1"></label>
      <label class="f full">Hole flow model
        <select id="holeModel">
          <option value="bernoulli">Hole in wall, L &lt; 0.1 m — Bernoulli to atmosphere (no flashing in hole)</option>
          <option value="erm">Short nozzle / pipe, L ≥ 0.1 m — equilibrium flashing (Fauske ERM)</option>
        </select></label>
      <p class="hint full">Duration limit = detection + isolation (pipeline) or time to stop the leak (vessel / tank). The vessel run stops earlier if the liquid above the hole drains out.</p>
    </div>
  </div>
</section>

<section class="block">
  <h2><span class="n">2</span>Leaking liquid<span class="sub">PR-EOS, ported from Thermocal</span></h2>
  <div class="bd">
    <div class="fields">
      <label class="f full">Preset
        <select id="preset">
          <option value="propylene">Propylene (polymer grade)</option>
          <option value="propane">Propane</option>
          <option value="ethylene">Ethylene (refrigerated)</option>
          <option value="lpg">LPG — propane / n-butane 50:50</option>
          <option value="c4">Mixed C4 (butadiene-rich, illustrative)</option>
          <option value="ethane">Ethane recycle</option>
          <option value="hexane">n-Hexane</option>
          <option value="benzene">Benzene</option>
          <option value="toluene">Toluene</option>
          <option value="methanol">Methanol</option>
          <option value="edc">EDC</option>
          <option value="custom">Custom — edit below</option>
        </select></label>
    </div>
    <div class="seg" id="basisSeg" style="max-width:220px"><button type="button" data-b="mol" class="on">mol %</button><button type="button" data-b="wt">wt %</button></div>
    <div class="compbox"><table class="comp" id="compTbl"><tbody></tbody></table></div>
    <div class="sum" id="compSum">Sum: 100.00 %</div>
    <div class="fields">
      <label class="f">Liquid density basis
        <select id="densM"><option value="pr">PR-EOS (Thermocal)</option><option value="rackett">Rackett (sat. liquid)</option><option value="user">User value</option></select></label>
      <label class="f">User density <span class="u">kg/m³</span><input type="number" id="rhoUser" value="" placeholder="optional" step="0.1"></label>
      <label class="f">Viscosity override <span class="u">cP</span><input type="number" id="muUser" value="" placeholder="estimate" step="0.01"></label>
    </div>
    <div class="props" id="propsBox"></div>
    <div id="fluidWarn"></div>
  </div>
</section>

<section class="block">
  <h2><span class="n">3</span>Leak cases<span class="sub">one column per hole size</span></h2>
  <div class="bd">
    <div class="btnrow">
      <button type="button" class="btn sm" id="psAPI">API 581: ¼″, 1″, 4″, rupture</button>
      <button type="button" class="btn sm" id="psIOGP">IOGP: 5, 25, 100 mm, rupture</button>
      <button type="button" class="btn sm" id="psSmall">Small leaks: 1, 3, 6, 10 mm</button>
    </div>
    <table class="cases" id="caseTbl"><thead><tr><th>Case</th><th>Hole dia, mm</th><th>Full bore</th><th></th></tr></thead><tbody></tbody></table>
    <div class="btnrow"><button type="button" class="btn sm" id="addCase">+ Add case</button></div>
  </div>
</section>

<section class="block">
  <h2><span class="n">4</span>Hydrocarbon area check</h2>
  <div class="bd">
    <div class="fields">
      <label class="f">Weather 1: wind <span class="u">m/s</span><input type="number" id="u1" value="5" step="0.5"></label>
      <label class="f">Stability<select id="s1"><option>A</option><option>B</option><option>C</option><option selected>D</option><option>E</option><option>F</option></select></label>
      <label class="f">Weather 2: wind <span class="u">m/s</span><input type="number" id="u2" value="1.5" step="0.5"></label>
      <label class="f">Stability<select id="s2"><option>A</option><option>B</option><option>C</option><option>D</option><option>E</option><option selected>F</option></select></label>
      <label class="f">Ambient air temperature <span class="u">°C</span><input type="number" id="Ta" value="30" step="1"></label>
      <label class="f">Ground temperature <span class="u">°C</span><input type="number" id="Tg" value="30" step="1"></label>
      <label class="f">Ground surface<select id="sub"></select></label>
      <label class="f">Min. pool depth <span class="u">mm</span><input type="number" id="hmin" value="" placeholder="by surface" step="1"></label>
      <label class="f">Bund / dyke area <span class="u">m²</span><input type="number" id="bund" value="0" step="10"></label>
      <label class="f">Distance to ignition source / boundary <span class="u">m</span><input type="number" id="dCheck" value="30" step="5"></label>
      <label class="f">API RP 754 Tier 1 threshold <span class="u">kg / 1 h</span><input type="number" id="t1" value="500" step="10"></label>
      <label class="f">API RP 754 Tier 2 threshold <span class="u">kg / 1 h</span><input type="number" id="t2" value="50" step="5"></label>
    </div>
    <p class="hint">Bund area 0 = unbunded spill. Tier thresholds default to the flammable gas / LPG category — set them for your fluid's category per the current edition of API RP 754.</p>
    <button type="button" class="btn primary" id="calc">Calculate all cases</button>
  </div>
</section>
</div>

<!-- ================= RESULTS ================= -->
<div class="col">
  <section class="block">
    <h2>Results summary<span class="sub" id="resStamp"></span></h2>
    <div class="bd">
      <div class="summary" id="summary"></div>
    </div>
  </section>
  <section class="block">
    <h2>Flammable cloud reach vs check distance</h2>
    <div class="bd">
      <div class="legend"><span><i style="background:var(--accent)"></i>LFL distance</span><span><i style="background:var(--accent-soft);border:1px solid var(--accent)"></i>½ LFL distance</span><span><i style="background:var(--bad);width:3px"></i>Ignition source / boundary</span><span id="chartWx"></span></div>
      <div class="chart" id="chart"></div>
    </div>
  </section>
  <section class="block">
    <h2>Case-by-case results
      <span class="sub"><button type="button" class="btn sm" id="copyTbl">Copy table for Excel</button> <span class="toast" id="copyMsg"></span></span></h2>
    <div class="bd">
      <div class="tblwrap"><table class="res" id="resTbl"></table></div>
      <div id="resWarn"></div>
    </div>
  </section>
  <section class="block">
    <h2>Method &amp; limits</h2>
    <div class="bd method">
      <h3>Fluid properties</h3>
      <p>Peng-Robinson (1978) with van der Waals mixing and the Thermocal k<sub>ij</sub> set and ideal-gas C<sub>p</sub> polynomials. The liquid root gives density, enthalpy and C<sub>p</sub>. Vapour pressure is the PR bubble-point pressure at the liquid temperature. The atmospheric boiling point is the PR bubble temperature at P<sub>atm</sub>. PR liquid density without volume translation usually reads 3–10 % high for light hydrocarbons, so the Rackett value is shown beside it as a cross-check. Viscosity uses Letsou–Stiel (valid for 0.76 &lt; T<sub>r</sub> &lt; 0.98) and only affects pipe friction.</p>
      <h3>Flash and rain-out</h3>
      <p>Adiabatic, isenthalpic flash from storage to P<sub>atm</sub>: lever rule at T<sub>sat</sub> for pure liquids, Rachford–Rice PT flash with an enthalpy search for mixtures. The airborne fraction (vapour + aerosol) is taken as twice the flash fraction, capped at 1 (CCPS rule). The remainder rains out to form a pool.</p>
      <h3>Discharge</h3>
      <p><b>Hole in wall:</b> <code>ṁ = C<sub>d</sub>·A·√(2ρ(P − P<sub>atm</sub>))</code>. There is no flashing inside a short hole (TNO Yellow Book), so this also applies to pressurised LPG. <b>Equilibrium flashing:</b> <code>G = √(C<sub>d</sub>²·2ρ(P − P<sub>sat</sub>) + G<sub>ERM</sub>²)</code>, with <code>G<sub>ERM</sub> = h<sub>fg</sub>/(v<sub>fg</sub>·√(T·c<sub>p</sub>))</code> (Fauske). <b>Pipeline:</b> the hole and the pipe run from the source are solved in series (Darcy–Weisbach, Swamee–Jain friction), so large holes and ruptures are limited by line friction. After isolation, the stated share of the isolated section's inventory is added to the released mass. It drains at no more than the initial rate, because saturated liquid holds close to its vapour pressure. <b>Vessel / tank:</b> time-stepped drain at constant gas-space pressure plus the liquid head above the hole, using true surface area versus level for a sphere, horizontal drum or vertical cylinder.</p>
      <h3>Pool and hydrocarbon area</h3>
      <p>Pool area is the smallest of: spilled volume ÷ minimum depth, the steady area where evaporation equals rain-out, and the bund area. A boiling pool evaporates by ground heat conduction, averaged over the release time. A non-boiling pool uses Mackay–Matsugu. The vapour source is flash vapour + aerosol + pool evaporation, treated as a continuous ground-level point source. The Gaussian plume (Briggs rural σ<sub>y</sub>, σ<sub>z</sub>) gives the centre-line distance to LFL and ½ LFL. The LFL footprint integrates the cloud width inside the LFL contour. LFL uses Le Chatelier's rule on the released vapour composition.</p>
      <h3>Limits</h3>
      <p>Screening-level only. A neutral-buoyancy Gaussian plume does not model jet momentum or heavy-gas slumping (propylene, propane and C4 vapours are denser than air). Real clouds can be wider and lower, and in F stability they can reach further. Use PHAST, ALOHA or an equivalent tool for QRA, siting and hazardous-area decisions. Supercritical or gas-phase storage is outside this liquid model. A warning appears if PR finds only a vapour-like root.</p>
    </div>
  </section>
</div>
</div>
</div>

<script>
// ============================================================
// LEAK CALCULATOR ENGINE
// Thermodynamics ported from Thermocal (gajuiitg.github.io/Thermocal):
// Peng-Robinson (1978), vdW one-fluid mixing, Thermocal kij, ideal-gas Cp polynomials.
// ============================================================
const R = 8.314462618;      // J/mol.K
const G_ACC = 9.80665;
const PATM = 101325;

const COMPONENTS = {
  Methane:   {Tc:190.56, Pc:4599000, omega:0.0115, MW:16.043},
  Ethane:    {Tc:305.32, Pc:4872000, omega:0.0995, MW:30.070},
  Ethylene:  {Tc:282.34, Pc:5041000, omega:0.0866, MW:28.054},
  Propane:   {Tc:369.83, Pc:4248000, omega:0.1523, MW:44.097},
  Propylene: {Tc:364.85, Pc:4600000, omega:0.1424, MW:42.081},
  Oxygen:    {Tc:154.581, Pc:5043000, omega:0.0222, MW:31.999},
  Nitrogen:  {Tc:126.192, Pc:3395800, omega:0.0372, MW:28.013},
  Hydrogen:  {Tc:33.145, Pc:1296400, omega:-0.2190, MW:2.016},
  Water:     {Tc:647.096, Pc:22064000, omega:0.3443, MW:18.015},
  "Carbon Dioxide (CO2)":      {Tc:304.13, Pc:7377000, omega:0.2239, MW:44.010},
  "1,3-Butadiene":              {Tc:425.0,  Pc:4330000, omega:0.195, MW:54.092},
  "n-Butane":                   {Tc:425.12, Pc:3796000, omega:0.200, MW:58.122},
  "C5H10 (1-Pentene)":          {Tc:464.7,  Pc:3529000, omega:0.245, MW:70.135},
  "Benzene":                    {Tc:562.05, Pc:4895000, omega:0.212, MW:78.114},
  "Toluene":                    {Tc:591.75, Pc:4108000, omega:0.264, MW:92.141},
  "Vinyl Chloride (VCM)":       {Tc:432.0,  Pc:5600000, omega:0.122, MW:62.499},
  "1,2-Dichloroethane (EDC)":   {Tc:561.6,  Pc:5400000, omega:0.269, MW:98.959},
  "Hydrogen Chloride (HCl)":    {Tc:324.65, Pc:8310000, omega:0.132, MW:36.461},
  "Chlorine":                   {Tc:417.15, Pc:7710000, omega:0.069, MW:70.906},
  "Ethylene Oxide (EO)":        {Tc:469.15, Pc:7190000, omega:0.202, MW:44.053},
  "Ethylene Glycol (EG)":       {Tc:719.7,  Pc:7700000, omega:0.500, MW:62.068},
  "n-Hexane":                   {Tc:507.6,  Pc:3025000, omega:0.301, MW:86.178},
  "Methanol":                   {Tc:512.6,  Pc:8084000, omega:0.565, MW:32.042}
};

const CP0 = {
  Methane:   {A:19.251, B:5.213e-2,  C:1.197e-5,  D:-1.132e-8},
  Ethane:    {A:5.409,  B:1.781e-1,  C:-6.938e-5, D:8.713e-9},
  Ethylene:  {A:3.806,  B:1.566e-1,  C:-8.348e-5, D:1.755e-8},
  Propane:   {A:-4.224, B:3.063e-1,  C:-1.586e-4, D:3.215e-8},
  Propylene: {A:3.710,  B:2.345e-1,  C:-1.160e-4, D:2.205e-8},
  Oxygen:    {A:29.6213, B:-8.120003e-03, C:3.058886e-05,  D:-1.737182e-08},
  Nitrogen:  {A:30.0153, B:-7.765822e-03, C:1.744816e-05,  D:-6.961427e-09},
  Hydrogen:  {A:18.3001, B:6.847923e-02,  C:-1.393455e-04, D:9.250750e-08},
  Water:     {A:33.6739, B:-6.446044e-03, C:2.402575e-05,  D:-1.004486e-08},
  "Carbon Dioxide (CO2)": {A:19.795, B:7.343e-02, C:-5.602e-05, D:1.715e-08},
  "1,3-Butadiene":            {A:12.9, B:0.2235, C:0, D:0},
  "n-Butane":                 {A:26.0, B:0.2400, C:0, D:0},
  "C5H10 (1-Pentene)":        {A:36.1, B:0.2815, C:0, D:0},
  "Benzene":                  {A:3.8,  B:0.2636, C:0, D:0},
  "Toluene":                  {A:15.4, B:0.2960, C:0, D:0},
  "Vinyl Chloride (VCM)":     {A:30.3, B:0.0762, C:0, D:0},
  "1,2-Dichloroethane (EDC)": {A:48.4, B:0.0993, C:0, D:0},
  "Hydrogen Chloride (HCl)":  {A:28.6, B:0.00166,C:0, D:0},
  "Chlorine":                 {A:31.2, B:0.00894,C:0, D:0},
  "Ethylene Oxide (EO)":      {A:11.5, B:0.1225, C:0, D:0},
  "Ethylene Glycol (EG)":     {A:31.0, B:0.2483, C:0, D:0},
  "n-Hexane":                 {A:35.3, B:0.3645, C:0, D:0},
  "Methanol":                 {A:12.6, B:0.1056, C:0, D:0}
};

// Lower flammability limit, vol% in air (Thermocal values for C1-C3/H2; others literature-typical)
const LFL = {
  Methane:5.0, Ethane:3.0, Ethylene:2.7, Propane:2.1, Propylene:2.0, Hydrogen:4.0,
  Oxygen:null, Nitrogen:null, Water:null, "Carbon Dioxide (CO2)":null,
  "1,3-Butadiene":2.0, "n-Butane":1.8, "C5H10 (1-Pentene)":1.5, "Benzene":1.2, "Toluene":1.1,
  "Vinyl Chloride (VCM)":3.6, "1,2-Dichloroethane (EDC)":6.2, "Hydrogen Chloride (HCl)":null,
  "Chlorine":null, "Ethylene Oxide (EO)":3.0, "Ethylene Glycol (EG)":3.2, "n-Hexane":1.1, "Methanol":6.0
};

const COMP_GROUPS = [
  {label:"Light gases (C1–C3)", items:["Methane","Ethane","Ethylene","Propane","Propylene"]},
  {label:"Inerts / utility",    items:["Hydrogen","Nitrogen","Oxygen","Water","Carbon Dioxide (CO2)"]},
  {label:"C4–C6",               items:["1,3-Butadiene","n-Butane","C5H10 (1-Pentene)","n-Hexane"]},
  {label:"Aromatics",           items:["Benzene","Toluene"]},
  {label:"Oxygenates",          items:["Methanol","Ethylene Oxide (EO)","Ethylene Glycol (EG)"]},
  {label:"Chlorinated / acid",  items:["Vinyl Chloride (VCM)","1,2-Dichloroethane (EDC)","Hydrogen Chloride (HCl)","Chlorine"]}
];

const KIJ = {
  "Methane|Ethane": -0.0026, "Methane|Ethylene": 0.0100, "Methane|Propane": 0.0140,
  "Methane|Propylene": 0.0090, "Ethane|Ethylene": 0.0030, "Ethane|Propane": 0.0011,
  "Ethane|Propylene": 0.0080, "Ethylene|Propane": 0.0080, "Ethylene|Propylene": 0.0020,
  "Propane|Propylene": 0.0030,
  "Nitrogen|Methane": 0.0311, "Nitrogen|Ethane": 0.0515, "Nitrogen|Ethylene": 0.0800,
  "Nitrogen|Propane": 0.0852, "Nitrogen|Propylene": 0.0800,
  "Oxygen|Methane": 0.0311, "Oxygen|Ethane": 0.0515, "Oxygen|Ethylene": 0.0800,
  "Oxygen|Propane": 0.0852, "Oxygen|Propylene": 0.0800,
  "Hydrogen|Methane": 0.0263, "Hydrogen|Ethane": 0.0463, "Hydrogen|Ethylene": 0.0500,
  "Hydrogen|Propane": 0.0533, "Hydrogen|Propylene": 0.0500,
  "Water|Methane": 0.4900, "Water|Ethane": 0.4800, "Water|Ethylene": 0.4800,
  "Water|Propane": 0.5000, "Water|Propylene": 0.4800,
  "Nitrogen|Oxygen": -0.0119, "Nitrogen|Hydrogen": 0.1030, "Nitrogen|Water": 0.3200,
  "Oxygen|Hydrogen": 0.1030, "Oxygen|Water": 0.3000, "Hydrogen|Water": -0.2000
};
function getKij(i,j){
  if(i===j) return 0;
  const a=KIJ[i+"|"+j], b=KIJ[j+"|"+i];
  return a!==undefined ? a : (b!==undefined ? b : 0);
}

function prParams(comp){
  const d = COMPONENTS[comp];
  const ac = 0.45724*R*R*d.Tc*d.Tc/d.Pc;
  const b = 0.07780*R*d.Tc/d.Pc;
  const w = d.omega;
  const kappa = (w<=0.491) ? 0.37464+1.54226*w-0.26992*w*w
                           : 0.379642+1.48503*w-0.164423*w*w+0.016666*w*w*w;
  return {ac,b,kappa,Tc:d.Tc};
}
function aOfT(comp,T){
  const p=prParams(comp);
  const s=1+p.kappa*(1-Math.sqrt(T/p.Tc));
  return {a:p.ac*s*s, b:p.b};
}
function mixAB(comps,z,T){
  const n=comps.length, ai=[], bi=[];
  for(let i=0;i<n;i++){const r=aOfT(comps[i],T); ai.push(r.a); bi.push(r.b);}
  let bm=0; for(let i=0;i<n;i++) bm+=z[i]*bi[i];
  let am=0; const aij=[];
  for(let i=0;i<n;i++){ aij.push([]);
    for(let j=0;j<n;j++){ const v=Math.sqrt(ai[i]*ai[j])*(1-getKij(comps[i],comps[j])); aij[i].push(v); am+=z[i]*z[j]*v; } }
  return {am,bm,ai,bi,aij};
}
function solveCubic(a,b,c){
  const p=b-a*a/3, q=2*a*a*a/27-a*b/3+c, disc=q*q/4+p*p*p/27, roots=[];
  if(disc>0){ const s=Math.sqrt(disc); roots.push(Math.cbrt(-q/2+s)+Math.cbrt(-q/2-s)-a/3); }
  else { const r=Math.sqrt(-p*p*p/27), phi=Math.acos(Math.max(-1,Math.min(1,-q/(2*r)))), m=2*Math.sqrt(-p/3);
    for(let k=0;k<3;k++) roots.push(m*Math.cos((phi+2*k*Math.PI)/3)-a/3); }
  return roots;
}
function zRoots(A,B){
  return solveCubic(-(1-B), A-3*B*B-2*B, -(A*B-B*B-B*B*B)).filter(r=>r>B&&isFinite(r)).sort((x,y)=>x-y);
}
function mixMW(comps,z){ let m=0; for(let i=0;i<comps.length;i++) m+=z[i]*COMPONENTS[comps[i]].MW; return m; }

// State point: Z, molar volume, density, enthalpy (J/mol, ideal-gas ref 298.15 K), Cp, Cv
function statePoint(comps,z,T,P,phase){
  const {am,bm}=mixAB(comps,z,T);
  const A=am*P/(R*T)**2, B=bm*P/(R*T);
  const roots=zRoots(A,B);
  if(!roots.length) throw new Error("No valid EOS root");
  const Z=(phase==="vapor")?roots[roots.length-1]:roots[0];
  const V=Z*R*T/P, MW=mixMW(comps,z), rho=(MW/1000)/V;
  const dT=0.05;
  const amP=mixAB(comps,z,T+dT).am, amM=mixAB(comps,z,T-dT).am;
  const da=(amP-amM)/(2*dT), d2a=(amP-2*am+amM)/(dT*dT);
  const s2=Math.SQRT2;
  const L=Math.log((Z+(1+s2)*B)/(Z+(1-s2)*B));
  const Hdep=R*T*(Z-1)+(T*da-am)/(2*s2*bm)*L;
  // ideal gas enthalpy from 298.15
  const T0=298.15; let Hig=0, Cp0=0;
  for(let i=0;i<comps.length;i++){ const c=CP0[comps[i]];
    Hig+=z[i]*(c.A*(T-T0)+c.B/2*(T*T-T0*T0)+c.C/3*(T**3-T0**3)+c.D/4*(T**4-T0**4));
    Cp0+=z[i]*(c.A+c.B*T+c.C*T*T+c.D*T**3); }
  const b=bm;
  const Lv=Math.log((V+(1+s2)*b)/(V+(1-s2)*b));
  const CvRes=(T*d2a)/(2*s2*b)*Lv;
  const dPdT=R/(V-b)-da/(V*V+2*b*V-b*b);
  const dPdV=-R*T/((V-b)**2)+am*(2*V+2*b)/Math.pow(V*V+2*b*V-b*b,2);
  const Cp=Cp0+CvRes-R+(T*dPdT*dPdT)/(-dPdV);
  return {Z,V,rho,MW,H:Hig+Hdep,Cp,Cv:Cp0-R+CvRes,roots,nRoots:roots.length};
}

function lnPhi(comps,w,T,P,phase){
  const n=comps.length, {am,bm,bi,aij}=mixAB(comps,w,T);
  const A=am*P/(R*T)**2, B=bm*P/(R*T), roots=zRoots(A,B);
  if(!roots.length) throw new Error("No EOS root");
  const Z=(phase==="vapor")?roots[roots.length-1]:roots[0], s2=Math.SQRT2, out=[];
  const L=Math.log((Z+(1+s2)*B)/(Z+(1-s2)*B));
  for(let i=0;i<n;i++){ let s=0; for(let j=0;j<n;j++) s+=w[j]*aij[i][j];
    out.push(bi[i]/bm*(Z-1)-Math.log(Z-B)-A/(2*s2*B)*(2*s/am-bi[i]/bm)*L); }
  return {lnphi:out,Z,nRoots:roots.length};
}

// Bubble-point pressure (= vapour pressure for a pure liquid) at T
function bubbleP(comps,x,T){
  let P=0; comps.forEach((c,i)=>{const d=COMPONENTS[c]; P+=x[i]*d.Pc*Math.exp(5.373*(1+d.omega)*(1-d.Tc/T));});
  P=Math.min(Math.max(P,1),5e7);
  let y=x.slice();
  for(let it=0;it<300;it++){
    let L,V;
    try{ L=lnPhi(comps,x,T,P,"liquid"); V=lnPhi(comps,y,T,P,"vapor"); }catch(e){ return null; }
    const K=L.lnphi.map((l,i)=>Math.exp(l-V.lnphi[i]));
    const yr=x.map((xi,i)=>xi*K[i]); const S=yr.reduce((a,b)=>a+b,0);
    y=yr.map(v=>v/S);
    // trivial solution check
    if(Math.abs(L.Z-V.Z)<1e-5 && it>2) return null;
    const Pn=P*S;
    if(Math.abs(S-1)<1e-9) return {P:Pn,y};
    P=Math.min(Math.max(Pn,1),2e8);
  }
  return null;
}
// Bubble T at pressure P (bisection)
function bubbleT(comps,x,P,Thi){
  let lo=40, hi=Thi;
  const f=T=>{const r=bubbleP(comps,x,T); return r?r.P-P:NaN;};
  // ensure hi has P>Patm
  let fh=f(hi); if(!(fh>0)) return null;
  // find a lo with f<0
  let fl=f(lo); let t=hi;
  if(!(fl<0)){ // scan down from hi
    lo=null; for(t=hi-5;t>30;t-=5){const v=f(t); if(v<0){lo=t;break;} }
    if(lo===null) return null;
  }
  for(let i=0;i<80;i++){ const m=(lo+hi)/2, v=f(m); if(isNaN(v)){hi=m;continue;} if(v>0) hi=m; else lo=m; if(hi-lo<1e-4) break; }
  return (lo+hi)/2;
}

// Rachford-Rice PT flash (Thermocal method)
function wilsonK(comps,T,P){ return comps.map(c=>{const d=COMPONENTS[c]; return d.Pc/P*Math.exp(5.373*(1+d.omega)*(1-d.Tc/T));}); }
function solveRR(z,K){
  const f=b=>{let s=0; for(let i=0;i<z.length;i++) s+=z[i]*(K[i]-1)/(1+b*(K[i]-1)); return s;};
  let lo=1e-10,hi=1-1e-10; if(f(lo)<=0) return 0; if(f(hi)>=0) return 1;
  for(let i=0;i<200;i++){ const m=(lo+hi)/2, v=f(m); if(Math.abs(v)<1e-13) return m; if(v>0) lo=m; else hi=m; }
  return (lo+hi)/2;
}
function ptFlash(comps,z,T,P){
  let K=wilsonK(comps,T,P), beta=0.5, x=z, y=z;
  for(let it=0;it<300;it++){
    beta=solveRR(z,K);
    x=z.map((zi,i)=>zi/(1+beta*(K[i]-1))); let s=x.reduce((a,b)=>a+b,0); x=x.map(v=>v/s);
    y=x.map((xi,i)=>K[i]*xi); s=y.reduce((a,b)=>a+b,0); y=y.map(v=>v/s);
    const L=lnPhi(comps,x,T,P,"liquid"), V=lnPhi(comps,y,T,P,"vapor");
    const Kn=L.lnphi.map((l,i)=>Math.exp(l-V.lnphi[i]));
    let e=0; for(let i=0;i<K.length;i++) e+=(Kn[i]/K[i]-1)**2;
    K=Kn; if(e<1e-11) break;
  }
  return {beta,x,y};
}
function hMix(comps,z,T,P){
  const fl=ptFlash(comps,z,T,P);
  if(fl.beta<=1e-7) return {H:statePoint(comps,z,T,P,"liquid").H,beta:0,y:z};
  if(fl.beta>=1-1e-7) return {H:statePoint(comps,z,T,P,"vapor").H,beta:1,y:z};
  const Hl=statePoint(comps,fl.x,T,P,"liquid").H, Hv=statePoint(comps,fl.y,T,P,"vapor").H;
  return {H:fl.beta*Hv+(1-fl.beta)*Hl,beta:fl.beta,y:fl.y};
}

// Pitzer-type heat of vaporization (cross-check / fallback), J/mol
function hvapPitzer(comps,z,T){
  let Tc=0,w=0; comps.forEach((c,i)=>{Tc+=z[i]*COMPONENTS[c].Tc; w+=z[i]*COMPONENTS[c].omega;});
  const Tr=Math.min(T/Tc,0.999);
  return R*Tc*(7.08*Math.pow(1-Tr,0.354)+10.95*w*Math.pow(1-Tr,0.456));
}
// Rackett (Spencer-Danner) saturated liquid density, Kay pseudo-criticals
function rackettRho(comps,z,T){
  let Tc=0,RTcPc=0,Zra=0; comps.forEach((c,i)=>{const d=COMPONENTS[c]; Tc+=z[i]*d.Tc; RTcPc+=z[i]*R*d.Tc/d.Pc; Zra+=z[i]*(0.29056-0.08775*d.omega);});
  const Tr=T/Tc; if(Tr>=0.99) return null;
  const V=RTcPc*Math.pow(Zra,1+Math.pow(1-Tr,2/7));
  return (mixMW(comps,z)/1000)/V;
}
// Letsou-Stiel liquid viscosity, mPa.s (valid ~0.76<Tr<0.98)
function viscLetsouStiel(comps,z,T){
  let Tc=0,Pc=0,w=0; comps.forEach((c,i)=>{const d=COMPONENTS[c]; Tc+=z[i]*d.Tc; Pc+=z[i]*d.Pc; w+=z[i]*d.omega;});
  const Tr=T/Tc, MW=mixMW(comps,z);
  const xi=2173.424*Math.pow(Tc,1/6)/(Math.sqrt(MW)*Math.pow(Pc,2/3));
  const m0=0.015174-0.02135*Tr+0.0075*Tr*Tr, m1=0.042552-0.07674*Tr+0.0340*Tr*Tr;
  return {mu:Math.max((m0+w*m1)/xi,0.02),Tr};
}
function lflMix(comps,y){
  let s=0,zc=0;
  comps.forEach((c,i)=>{ if(LFL[c]&&y[i]>1e-9){ zc+=y[i]; } });
  if(zc<=0) return null;
  comps.forEach((c,i)=>{ if(LFL[c]&&y[i]>1e-9) s+=(y[i]/zc)/LFL[c]; });
  const lflComb=1/s;          // vol% of combustible portion
  return lflComb/zc;          // vol% of total vapour (inerts dilute)
}

// ------------------------------------------------------------
// FLUID PROPERTIES at storage T,P plus atmospheric flash
// ------------------------------------------------------------
function fluidProps(comps,z,T1,P1,Pa,densMethod){
  const out={warnings:[]};
  const sp=statePoint(comps,z,T1,P1,"liquid");
  out.MW=sp.MW; out.rhoPR=sp.rho; out.CpL=sp.Cp/(sp.MW/1000); out.H1=sp.H;
  out.rhoRackett=rackettRho(comps,z,T1);
  out.rho = (densMethod==="rackett" && out.rhoRackett) ? out.rhoRackett : sp.rho;
  out.densMethodUsed = (densMethod==="rackett" && out.rhoRackett) ? "Rackett" : "PR-EOS";
  if(densMethod==="rackett" && !out.rhoRackett) out.warnings.push("Rackett not valid (Tr ≥ 0.99) — PR-EOS density used.");
  // single-root check: is the PR root really liquid-like?
  if(sp.nRoots===1 && sp.Z>0.3) out.warnings.push("PR-EOS gives a single vapour-like root at storage conditions (Z = "+sp.Z.toFixed(3)+"). Fluid may be supercritical or gas — liquid-leak model is not valid.");
  const vs=viscLetsouStiel(comps,z,T1); out.mu=vs.mu; out.muTr=vs.Tr;
  // vapour pressure (bubble point) at T1
  const bp=bubbleP(comps,z,T1);
  out.Psat = bp? bp.P : null;
  if(out.Psat && out.Psat>P1*1.001) out.warnings.push("Bubble-point pressure at storage T ("+(out.Psat/1e5).toFixed(2)+" bara) exceeds storage pressure — feed would be two-phase. Check T/P/composition.");
  // atmospheric bubble temperature
  out.Tb = bubbleT(comps,z,Pa,Math.max(T1,350)+150);
  out.flashing = !!(out.Psat && out.Psat>Pa);
  // isenthalpic flash to Pa
  out.xv=0; out.T2=T1; out.yVap=z.slice();
  if(out.flashing && out.Tb){
    const nonzero=z.filter(v=>v>1e-9).length;
    const HLb=statePoint(comps,z,out.Tb,Pa,"liquid").H;
    if(nonzero===1){
      const HVb=statePoint(comps,z,out.Tb,Pa,"vapor").H;
      let hfg=HVb-HLb; if(hfg<0.05*hvapPitzer(comps,z,out.Tb)) hfg=hvapPitzer(comps,z,out.Tb);
      out.xv=Math.min(1,Math.max(0,(out.H1-HLb)/hfg)); out.T2=out.Tb;
    } else {
      let lo=out.Tb, hi=T1, r;
      for(let i=0;i<70;i++){ const m=(lo+hi)/2; r=hMix(comps,z,m,Pa); if(r.H>out.H1) hi=m; else lo=m; if(hi-lo<1e-3) break; }
      r=hMix(comps,z,(lo+hi)/2,Pa); out.T2=(lo+hi)/2; out.xv=r.beta; out.yVap=r.y;
    }
  }
  // latent heat at Tb (for ERM / boiling pool)
  const Tl = out.Tb || T1;
  let hfgMol=hvapPitzer(comps,z,Tl), hsrc="Pitzer corresponding-states";
  try{ const a=statePoint(comps,z,Tl,Pa,"liquid"), b=statePoint(comps,z,Tl,Pa,"vapor");
       if(b.H-a.H>0.3*hfgMol){ hfgMol=b.H-a.H; hsrc="PR-EOS (H_vap − H_liq)"; } }catch(e){}
  out.hfg=hfgMol/(sp.MW/1000); out.hfgSrc=hsrc;
  // ERM (equilibrium rate model) mass flux for saturated liquid at T1
  if(out.flashing){
    const rhoV=(sp.MW/1000)*out.Psat/(R*T1);     // ideal-gas vapour density at Psat
    const hfg1=hvapPitzer(comps,z,T1)/(sp.MW/1000);
    const vfg=1/rhoV-1/out.rho;
    out.Germ=hfg1/(vfg*Math.sqrt(T1*out.CpL));
  } else out.Germ=0;
  // vapour MW and LFL (for released vapour/aerosol) — use flash vapour composition
  out.MWv=mixMW(comps,out.yVap);
  out.lfl=lflMix(comps,out.yVap);
  out.lflLiquid=lflMix(comps,z);
  return out;
}

// ------------------------------------------------------------
// DISCHARGE
// ------------------------------------------------------------
// Mass flux through the hole for liquid upstream pressure Ph (Pa abs)
function holeFlux(Ph,fp,Pa,Cd,holeModel){
  const dp=Math.max(Ph-Pa,0);
  if(holeModel==="erm" && fp.flashing){
    const sub=Math.max(Ph-fp.Psat,0);
    return Math.sqrt(Cd*Cd*2*fp.rho*sub+fp.Germ*fp.Germ);
  }
  return Cd*Math.sqrt(2*fp.rho*dp);
}
function frictionF(Re,eps,D){
  if(Re<2300) return 64/Math.max(Re,1);
  return 0.25/Math.pow(Math.log10(eps/(3.7*D)+5.74/Math.pow(Re,0.9)),2);
}
// Pipeline: series resistance pipe(L) + hole. Returns rate & hole pressure.
function pipelineRate(P1,dHole,pipe,fp,Pa,Cd,holeModel){
  const Ah=Math.PI*dHole*dHole/4, D=pipe.ID, Ap=Math.PI*D*D/4;
  if(pipe.L<=0) { const G=holeFlux(P1,fp,Pa,Cd,holeModel); return {m:G*Ah,Ph:P1,limited:false}; }
  const pipeM=dp=>{ // pipe flow for pressure drop dp
    let m=Ap*Math.sqrt(2*fp.rho*dp/(0.02*pipe.L/D+pipe.K+1));
    for(let i=0;i<30;i++){ const v=m/(fp.rho*Ap), Re=fp.rho*v*D/(fp.mu*1e-3), f=frictionF(Re,pipe.eps,D);
      const mn=Ap*Math.sqrt(2*fp.rho*dp/(f*pipe.L/D+pipe.K)); if(Math.abs(mn-m)<1e-9*m) {m=mn;break;} m=mn; }
    return m; };
  let lo=Pa, hi=P1;
  for(let i=0;i<100;i++){ const Ph=(lo+hi)/2, mH=holeFlux(Ph,fp,Pa,Cd,holeModel)*Ah, mP=pipeM(P1-Ph);
    if(mH>mP) hi=Ph; else lo=Ph; if(hi-lo<0.1) break; }
  const Ph=(lo+hi)/2, m=holeFlux(Ph,fp,Pa,Cd,holeModel)*Ah;
  const mOr=holeFlux(P1,fp,Pa,Cd,holeModel)*Ah;
  return {m,Ph,limited:(mOr-m)/mOr>0.05,mOrifice:mOr};
}
// Liquid surface area at level h for vessel geometry
function surfArea(geom,h){
  const D=geom.D;
  if(geom.type==="vertical") return Math.PI*D*D/4;
  if(geom.type==="horizontal"){ const hh=Math.min(Math.max(h,0.002*D),0.998*D); return geom.L*2*Math.sqrt(hh*(D-hh)); }
  if(geom.type==="sphere"){ const hh=Math.min(Math.max(h,0.002*D),0.998*D); return Math.PI*(D*hh-hh*hh); }
  return Math.PI*D*D/4;
}
function vesselHeight(geom){ return geom.type==="vertical"? geom.H : geom.D; }
function liquidVolume(geom,h){ // integrate
  const n=200; let V=0; for(let i=0;i<n;i++){ V+=surfArea(geom,(i+0.5)*h/n)*h/n; } return V; }
// Vessel / tank time-dependent drain with constant gas-space pressure Pg (Pa abs)
function vesselDrain(Pg,dHole,geom,fp,Pa,Cd,holeModel,tMax){
  const Ah=Math.PI*dHole*dHole/4;
  let h=geom.level, t=0, M=0, m0=null, dt;
  const hHole=geom.holeElev;
  const rate=hh=>holeFlux(Pg+fp.rho*G_ACC*Math.max(hh-hHole,0),fp,Pa,Cd,holeModel)*Ah;
  m0=rate(h);
  const invAbove=fp.rho*(liquidVolume(geom,h)-liquidVolume(geom,Math.min(hHole,h)));
  if(h<=hHole) return {m0:0,M:0,tEmpty:0,inv:invAbove,mAvg:0};
  const steps=4000;
  // estimate time to empty (initial rate) for dt
  dt=Math.max(Math.min(invAbove/Math.max(m0,1e-9)/steps*3, tMax/steps),1e-3);
  let tEmpty=null;
  while(t<tMax){
    const m=rate(h);
    if(m<=1e-12 || h<=hHole+1e-6){ tEmpty=t; break; }
    const dh=m*dt/(fp.rho*surfArea(geom,h));
    h-=dh; M+=m*dt; t+=dt;
    if(h<=hHole){ M-= (hHole-h)*surfArea(geom,hHole)*fp.rho; tEmpty=t; break; }
    if(t>1e7) break;
  }
  M=Math.min(M,invAbove);
  const tRel=tEmpty!==null? tEmpty : tMax;
  return {m0,M,tEmpty,inv:invAbove,mAvg:M/Math.max(tRel,1e-9),tRel,mEnd:rate(h)};
}

// ------------------------------------------------------------
// POOL + DISPERSION
// ------------------------------------------------------------
const BRIGGS = { // rural
  A:{y:[0.22,0.0001,-0.5], z:x=>0.20*x},
  B:{y:[0.16,0.0001,-0.5], z:x=>0.12*x},
  C:{y:[0.11,0.0001,-0.5], z:x=>0.08*x*Math.pow(1+0.0002*x,-0.5)},
  D:{y:[0.08,0.0001,-0.5], z:x=>0.06*x*Math.pow(1+0.0015*x,-0.5)},
  E:{y:[0.06,0.0001,-0.5], z:x=>0.03*x/(1+0.0003*x)},
  F:{y:[0.04,0.0001,-0.5], z:x=>0.016*x/(1+0.0003*x)}
};
function sig(stab,x){ const b=BRIGGS[stab]; return {sy:b.y[0]*x*Math.pow(1+b.y[1]*x,b.y[2]), sz:b.z(x)}; }
// distance (m) to vol-fraction target from ground-level continuous point source Q kg/s
function plumeDistance(Q,u,stab,MWv,Ta,Pa,target){
  if(!(Q>0)||!(target>0)) return {x:0,area:0,wMax:0};
  const conv=R*Ta/(Pa*MWv/1000); // m3/kg -> vol fraction per kg/m3
  const cvol=x=>{const s=sig(stab,x); return Q/(Math.PI*s.sy*s.sz*u)*conv;};
  const x0=1.0;
  if(cvol(x0)<target) return {x:0,area:0,wMax:0,below:true};
  let lo=x0, hi=x0; while(cvol(hi)>target && hi<1e6) hi*=2;
  for(let i=0;i<80;i++){ const m=Math.sqrt(lo*hi); if(cvol(m)>target) lo=m; else hi=m; if(hi/lo<1.0005) break; }
  const xT=(lo+hi)/2;
  // footprint: integrate width
  let area=0,wMax=0; const n=300;
  for(let i=0;i<n;i++){ const x=x0+(xT-x0)*(i+0.5)/n, c=cvol(x);
    if(c>target){ const s=sig(stab,x), w=2*s.sy*Math.sqrt(2*Math.log(c/target)); area+=w*(xT-x0)/n; if(w>wMax) wMax=w; } }
  return {x:xT,area,wMax};
}
const SUBSTRATES = {
  concrete:{label:"Concrete", k:1.1, a:5.7e-7, hmin:0.005},
  gravel:{label:"Gravel / stone", k:2.5, a:1.1e-6, hmin:0.01},
  soil:{label:"Moist soil", k:0.9, a:4.3e-7, hmin:0.02},
  sand:{label:"Dry sand", k:0.3, a:2.0e-7, hmin:0.025},
  water:{label:"Water surface", k:0.6, a:1.4e-7, hmin:0.002}
};
function poolCalc(rainRate,rainMass,tRel,fp,env,comps,z){
  const res={};
  const sub=SUBSTRATES[env.substrate];
  const hmin=env.hmin>0? env.hmin : sub.hmin;
  const Vspill=rainMass/fp.rho;
  let flux, mode;
  const tPool=Math.max(tRel,60);
  if(fp.flashing){ // boiling pool on ground: conduction-limited, averaged over release duration
    const dT=Math.max(env.Tg-(fp.Tb||fp.T2),0.5);
    flux=2*sub.k*dT/(fp.hfg*Math.sqrt(Math.PI*sub.a*tPool)); mode="Boiling pool (ground conduction, avg over release)";
  } else {
    const Tp=Math.min(fp.T2,350);
    const bp=bubbleP(comps,z,Tp); const Pv=bp?Math.min(bp.P,env.Pa):0;
    const Dab=0.24e-4*Math.sqrt(18/fp.MW)*Math.pow(env.Ta/298,1.75);
    const Sc=1.5e-5/Dab;
    const r=Math.max(Math.sqrt(Math.max(Vspill/hmin,1)/Math.PI),0.5);
    flux=0.004786*Math.pow(env.u,0.78)*Math.pow(2*r,-0.11)*Math.pow(Sc,-0.67)*Pv*fp.MW/(8314*Tp);
    mode="Non-boiling evaporation (Mackay–Matsugu), Sc = "+Sc.toFixed(2);
    res.Pv=Pv;
  }
  const Aspread=Vspill/hmin;
  const Aeq= flux>0 ? rainRate/flux : Infinity;
  let A=Math.min(Aspread,Aeq), limit=A===Aspread?"Min. film thickness":"Evaporation = rain-out";
  if(env.bundArea>0 && env.bundArea<A){ A=env.bundArea; limit="Bund / dyke area"; }
  if(rainRate<=0) { A=0; limit="No rain-out"; }
  res.area=A; res.diam=Math.sqrt(4*A/Math.PI); res.limit=limit; res.flux=flux; res.mode=mode;
  res.evap=flux*A;
  res.Vspill=Vspill;
  return res;
}

if(typeof module!=="undefined"&&module.exports) module.exports={COMPONENTS,fluidProps,pipelineRate,vesselDrain,poolCalc,plumeDistance,bubbleP,bubbleT,statePoint,liquidVolume,SUBSTRATES};

</script>
<script>
(function(){
const $=id=>document.getElementById(id);
const ORDER=COMP_GROUPS.flatMap(g=>g.items);
const PRESETS={
  propylene:{T:40,P:18,z:{Propylene:99.5,Propane:0.5}},
  propane:{T:35,P:14,z:{Propane:100}},
  ethylene:{T:-100,P:3,z:{Ethylene:99.9,Ethane:0.1}},
  lpg:{T:35,P:10,z:{Propane:50,"n-Butane":50}},
  c4:{T:35,P:6,z:{"1,3-Butadiene":45,"n-Butane":40,"C5H10 (1-Pentene)":15}},
  ethane:{T:-20,P:20,z:{Ethane:98,Ethylene:2}},
  hexane:{T:40,P:5,z:{"n-Hexane":100}},
  benzene:{T:40,P:5,z:{"Benzene":100}},
  toluene:{T:40,P:5,z:{"Toluene":100}},
  methanol:{T:35,P:5,z:{"Methanol":100}},
  edc:{T:40,P:5,z:{"1,2-Dichloroethane (EDC)":100}}
};
let src="pipeline", basis="mol";

// ---------- composition table ----------
function buildComp(zmap){
  const tb=$("compTbl").tBodies[0]; tb.innerHTML="";
  COMP_GROUPS.forEach(g=>{
    const h=document.createElement("tr"); h.innerHTML=`<td class="g" colspan="3">${g.label}</td>`; tb.appendChild(h);
    g.items.forEach(c=>{
      const v=zmap[c]||0, on=v>0;
      const tr=document.createElement("tr"); tr.className=on?"":"off";
      const id="z_"+ORDER.indexOf(c);
      tr.innerHTML=`<td style="width:26px"><input type="checkbox" ${on?"checked":""} aria-label="Include ${c}"></td><td class="nm">${c}</td><td style="width:96px"><input type="number" id="${id}" data-c="${c}" value="${on?v:0}" step="0.1" min="0" ${on?"":"disabled"} aria-label="${c} fraction"></td>`;
      const cb=tr.querySelector("input[type=checkbox]"), num=tr.querySelector("input[type=number]");
      cb.addEventListener("change",()=>{num.disabled=!cb.checked; tr.className=cb.checked?"":"off"; if(!cb.checked) num.value=0; $("preset").value="custom"; compSum();});
      num.addEventListener("input",()=>{$("preset").value="custom"; compSum();});
      tb.appendChild(tr);
    });
  });
  compSum();
}
function readComp(){
  const comps=[],v=[];
  $("compTbl").querySelectorAll("input[type=number]").forEach(n=>{const x=parseFloat(n.value)||0; if(!n.disabled&&x>0){comps.push(n.dataset.c); v.push(x);}});
  return {comps,v};
}
function compSum(){
  const {v}=readComp(); const s=v.reduce((a,b)=>a+b,0);
  const el=$("compSum"); el.textContent=`Sum: ${s.toFixed(2)} %`+(Math.abs(s-100)>0.01?" — will be normalised to 100 %":"");
  el.className="sum"+(Math.abs(s-100)>0.01?" err":"");
}
function applyPreset(k){
  const p=PRESETS[k]; if(!p) return;
  basis="mol"; setSeg("basisSeg","b","mol");
  buildComp(p.z); $("T1").value=p.T;
  if(src!=="tank"){ $("Punit").value="barg"; $("P1").value=p.P; }
}
function setSeg(id,attr,val){ $(id).querySelectorAll("button").forEach(b=>b.classList.toggle("on",b.dataset[attr]===val)); }

// ---------- cases ----------
function caseRow(name,d,fb){
  const tr=document.createElement("tr");
  tr.innerHTML=`<td><input type="text" value="${name}" aria-label="Case name"></td><td><input type="number" value="${d}" step="0.1" min="0.1" aria-label="Hole diameter mm"></td><td style="text-align:center"><input type="checkbox" ${fb?"checked":""} aria-label="Full bore"></td><td class="x"><button type="button" class="rm" title="Remove case" aria-label="Remove case">×</button></td>`;
  tr.querySelector(".rm").onclick=()=>{tr.remove();};
  const cb=tr.querySelectorAll("input")[2], dn=tr.querySelectorAll("input")[1];
  const sync=()=>{ dn.disabled=cb.checked; if(cb.checked) dn.value=fullBoreD(); };
  cb.addEventListener("change",sync); sync();
  $("caseTbl").tBodies[0].appendChild(tr);
}
function fullBoreD(){ return src==="pipeline" ? (parseFloat($("ID").value)||100) : 150; }
function setCases(list){ $("caseTbl").tBodies[0].innerHTML=""; list.forEach(c=>caseRow(...c)); }
function readCases(){
  return [...$("caseTbl").tBodies[0].rows].map(tr=>{const i=tr.querySelectorAll("input"); const fb=i[2].checked; return {name:i[0].value||"Case", d:fb?fullBoreD():parseFloat(i[1].value), fb};}).filter(c=>c.d>0);
}
$("psAPI").onclick=()=>setCases([["Small",6.35,false],["Medium",25.4,false],["Large",101.6,false],["Rupture",0,true]]);
$("psIOGP").onclick=()=>setCases([["Small",5,false],["Medium",25,false],["Large",100,false],["Full bore",0,true]]);
$("psSmall").onclick=()=>setCases([["Pinhole",1,false],["3 mm",3,false],["6 mm",6,false],["10 mm",10,false]]);
$("addCase").onclick=()=>caseRow("Case "+($("caseTbl").tBodies[0].rows.length+1),50,false);
$("ID").addEventListener("input",()=>document.querySelectorAll("#caseTbl tbody tr").forEach(tr=>{const i=tr.querySelectorAll("input"); if(i[2].checked) i[1].value=fullBoreD();}));

// ---------- source toggle ----------
function setSrc(s){
  src=s; setSeg("srcSeg","src",s);
  $("pipeFields").hidden=s!=="pipeline"; $("vesFields").hidden=s==="pipeline";
  $("pLabel").textContent= s==="pipeline"?"Pressure at upstream source (pump / header)": s==="vessel"?"Vessel gas-space pressure":"Tank vapour-space / blanket pressure";
  if(s==="tank"){ $("geo").value="vertical"; $("vD").value=20; $("vL").value=14; $("vLev").value=12; $("vHole").value=0.3; $("P1").value=0.02; $("Punit").value="barg"; $("holeModel").value="bernoulli"; if(["propylene","propane","ethylene","lpg","c4","ethane"].includes($("preset").value)){$("preset").value="hexane"; applyPreset("hexane"); $("P1").value=0.02;} $("bund").value=1500; }
  if(s==="vessel"){ $("geo").value="sphere"; $("vD").value=15; $("vL").value=30; $("vLev").value=9; $("vHole").value=0.3; $("bund").value=0; if(parseFloat($("P1").value)<1){ applyPreset($("preset").value==="custom"?"propylene":$("preset").value); } }
  geoSync();
  document.querySelectorAll("#caseTbl tbody tr").forEach(tr=>{const i=tr.querySelectorAll("input"); if(i[2].checked) i[1].value=fullBoreD();});
}
function geoSync(){ const g=$("geo").value; $("vLwrap").hidden=g==="sphere"; $("vLwrap").firstChild.textContent= g==="vertical"?"Shell height ":"Tan-tan length "; }
$("geo").addEventListener("change",geoSync);
$("srcSeg").querySelectorAll("button").forEach(b=>b.onclick=()=>setSrc(b.dataset.src));
$("basisSeg").querySelectorAll("button").forEach(b=>b.onclick=()=>{basis=b.dataset.b; setSeg("basisSeg","b",basis);});
$("preset").addEventListener("change",e=>applyPreset(e.target.value));
Object.entries(SUBSTRATES).forEach(([k,v])=>{const o=document.createElement("option"); o.value=k; o.textContent=`${v.label} (${(v.hmin*1000).toFixed(0)} mm)`; $("sub").appendChild(o);});

// ---------- helpers ----------
const num=id=>parseFloat($(id).value);
function toPaAbs(v,u,Pa){ return u==="barg"?v*1e5+Pa : u==="kgcm2g"?v*98066.5+Pa : u==="kPag"?v*1e3+Pa : u==="psig"?v*6894.757+Pa : v*1e5; }
const f=(x,d=1)=> (x===null||x===undefined||!isFinite(x))?"–":Number(x).toLocaleString("en-IN",{minimumFractionDigits:d,maximumFractionDigits:d});
const fs=(x)=>{ if(x===null||!isFinite(x)) return "–"; const a=Math.abs(x); return a>=1000?f(x,0):a>=100?f(x,1):a>=10?f(x,2):a>=1?f(x,3):f(x,4); };
function fmtT(s){ if(!isFinite(s)) return "–"; if(s<120) return f(s,0)+" s"; if(s<7200) return f(s/60,1)+" min"; return f(s/3600,1)+" h"; }
function sizeClass(dmm){ return dmm<=6.35?"Small":dmm<=25.4?"Medium":dmm<=101.6?"Large":"Rupture"; }

// ---------- main calc ----------
let lastRows=null;
function calculate(){
  const warns=[];
  const Pa=num("Pa")*1000, T1=num("T1")+273.15, P1=toPaAbs(num("P1"),$("Punit").value,Pa);
  let {comps,v}=readComp();
  if(!comps.length){ $("fluidWarn").innerHTML='<div class="warnbox">Select at least one component.</div>'; return; }
  if(basis==="wt"){ v=v.map((w,i)=>w/COMPONENTS[comps[i]].MW); }
  const s=v.reduce((a,b)=>a+b,0), z=v.map(x=>x/s);
  let fp;
  try{ fp=fluidProps(comps,z,T1,P1,Pa,$("densM").value==="rackett"?"rackett":"pr"); }
  catch(e){ $("fluidWarn").innerHTML=`<div class="warnbox">Property calculation failed: ${e.message}. Check temperature, pressure and composition.</div>`; return; }
  if($("densM").value==="user" && num("rhoUser")>0){ fp.rho=num("rhoUser"); fp.densMethodUsed="User"; }
  if(num("muUser")>0){ fp.mu=num("muUser"); fp.muSrc="User"; } else fp.muSrc="Letsou–Stiel";
  // recompute ERM with chosen density
  if(fp.flashing){ const rhoV=(fp.MW/1000)*fp.Psat/(8.314462618*T1); const hfg1=fp.hfg; fp.Germ=fp.Germ; }
  // props panel
  const P=(k,val)=>`<div><span>${k}</span><b>${val}</b></div>`;
  $("propsBox").innerHTML=[
    P("Mol. weight",f(fp.MW,2)+" kg/kmol"), P("Density used ("+fp.densMethodUsed+")",f(fp.rho,1)+" kg/m³"),
    P("ρ PR-EOS (Thermocal)",f(fp.rhoPR,1)+" kg/m³"), P("ρ Rackett",fp.rhoRackett?f(fp.rhoRackett,1)+" kg/m³":"n/a"),
    P("Vapour pressure @ T",fp.Psat?f(fp.Psat/1e5,3)+" bara":"–"), P("Normal boiling pt.",fp.Tb?f(fp.Tb-273.15,1)+" °C":"–"),
    P("Liquid C<sub>p</sub>",f(fp.CpL/1000,3)+" kJ/kg·K"), P("Viscosity ("+fp.muSrc+")",f(fp.mu,3)+" cP"),
    P("Latent heat @ T<sub>b</sub>",f(fp.hfg/1000,1)+" kJ/kg"), P("Flash fraction to atm",f(fp.xv*100,1)+" %"),
    P("Temp. after flash",f(fp.T2-273.15,1)+" °C"), P("LFL of released vapour",fp.lfl?f(fp.lfl,2)+" vol %":"non-flam."),
    P("State at source", fp.flashing?'<span class="tag warn">Flashing liquid</span>':'<span class="tag ok">Non-flashing</span>'),
    P("G<sub>ERM</sub> (sat. flashing)", fp.flashing?f(fp.Germ,0)+" kg/m²s":"–")
  ].join("");
  const fw=[...fp.warnings];
  if(fp.muTr && (fp.muTr<0.6||fp.muTr>0.98) && fp.muSrc!=="User") fw.push(`Viscosity correlation used outside its range (T<sub>r</sub> = ${fp.muTr.toFixed(2)}); it only affects pipe friction. Enter a value if known.`);
  if(fp.rhoRackett && Math.abs(fp.rhoPR/fp.rhoRackett-1)>0.05 && fp.densMethodUsed==="PR-EOS") fw.push(`PR-EOS density is ${f((fp.rhoPR/fp.rhoRackett-1)*100,1)} % from Rackett. Higher density gives a higher mass release rate. Choose the basis that matches plant data.`);
  $("fluidWarn").innerHTML=fw.map(w=>`<div class="warnbox">${w}</div>`).join("");

  // environment
  const env={substrate:$("sub").value, hmin:(num("hmin")>0?num("hmin")/1000:0), Tg:num("Tg")+273.15, Ta:num("Ta")+273.15, Pa, bundArea:num("bund")||0};
  const Cd=num("Cd"), model=$("holeModel").value, tLim=Math.max(num("tIso"),0.1)*60;
  const wx=[{u:num("u1"),s:$("s1").value},{u:num("u2"),s:$("s2").value}];
  const dCheck=num("dCheck");
  const Fa=Math.min(1,2*fp.xv);
  const MWv = fp.flashing? fp.MWv : fp.MW;
  const lflV = fp.flashing? fp.lfl : fp.lflLiquid;
  if(model==="erm" && !fp.flashing) warns.push("Equilibrium-flashing model selected but the liquid does not flash at atmospheric pressure, so Bernoulli was used.");

  const cases=readCases(); const rows=[];
  cases.forEach(c=>{
    const r={c}; const dh=c.d/1000;
    if(src==="pipeline"){
      const ID=num("ID")/1000; const d=Math.min(dh,ID);
      if(dh>ID) warns.push(`${c.name}: hole larger than pipe ID; limited to full bore.`);
      const pipe={ID,L:num("Lp"),eps:num("eps")/1000,K:num("Kf")||0};
      const pr=pipelineRate(P1,d,pipe,fp,Pa,Cd,model);
      const mult=(c.fb && $("dbl").checked)?2:1;
      r.m0=pr.m*mult; r.Ph=pr.Ph; r.limited=pr.limited; r.mOr=pr.mOrifice*mult; r.mult=mult;
      const inv=fp.rho*Math.PI*ID*ID/4*num("Liso")*(num("invFrac")/100);
      // after isolation the isolated section keeps draining (saturated LPG holds ~vapour pressure); bounded by the initial rate
      r.inv=inv; r.tPost=r.m0>0?inv/r.m0:0; r.tRel=tLim+r.tPost; r.Mtot=r.m0*tLim+inv; r.M1h=Math.min(r.m0*3600,r.Mtot);
      r.d=d;
    } else {
      const geom={type:$("geo").value,D:num("vD"),L:num("vL"),H:num("vL"),level:num("vLev"),holeElev:num("vHole")};
      if(geom.level>vesselHeight(geom)) warns.push("Liquid level is above the vessel height.");
      const dr=vesselDrain(P1,dh,geom,fp,Pa,Cd,model,tLim);
      r.m0=dr.m0; r.tRel=dr.tRel||0; r.Mtot=dr.M; r.inv=dr.inv; r.tEmpty=dr.tEmpty; r.mEnd=dr.mEnd;
      const dr1=vesselDrain(P1,dh,geom,fp,Pa,Cd,model,Math.min(tLim,3600)); r.M1h=dr1.M;
      r.d=dh; r.Ph=P1+fp.rho*G_ACC*Math.max(geom.level-geom.holeElev,0);
    }
    r.vel=r.m0/(fp.rho*Math.PI*r.d*r.d/4*(r.mult||1));
    r.flash=r.m0*fp.xv; r.air=r.m0*Fa; r.aer=r.air-r.flash; r.rain=r.m0*(1-Fa);
    r.pool=poolCalc(r.rain,r.Mtot*(1-Fa),Math.max(r.tRel,1),fp,Object.assign({},env,{u:wx[0].u}),comps,z);
    r.Q=r.air+r.pool.evap;
    r.wx=wx.map(w=>({lfl:plumeDistance(r.Q,Math.max(w.u,0.5),w.s,MWv,env.Ta,Pa,(lflV||0)/100), half:plumeDistance(r.Q,Math.max(w.u,0.5),w.s,MWv,env.Ta,Pa,(lflV||0)/200)}));
    r.maxLFL=Math.max(...r.wx.map(w=>w.lfl.x)); r.maxHalf=Math.max(...r.wx.map(w=>w.half.x));
    r.maxArea=Math.max(...r.wx.map(w=>w.lfl.area));
    r.tier = r.M1h>=num("t1")?"Tier 1": r.M1h>=num("t2")?"Tier 2":"Below Tier 2";
    rows.push(r);
  });
  if(!lflV) warns.push("No flammable component in the released vapour, so LFL distances are not applicable.");
  if(MWv>30) warns.push(`Released vapour (MW ${f(MWv,1)}) is denser than air. The neutral Gaussian plume is a screening estimate; dense clouds spread wider near the ground.`);
  render(rows,fp,wx,dCheck,warns);
  lastRows={rows,fp,wx};
  $("resStamp").textContent=`${cases.length} case${cases.length===1?"":"s"} · ${src==="pipeline"?"Pipeline":src==="vessel"?"Pressure vessel":"Atmospheric tank"} · ${f(num("T1"),1)} °C`;
}

function render(rows,fp,wx,dCheck,warns){
  // summary cards
  $("summary").innerHTML=rows.map(r=>{
    const exceed=r.maxLFL>dCheck, half=r.maxHalf>dCheck;
    const tag= !isFinite(r.maxLFL)||r.maxLFL===0 ? '<span class="tag ok">No LFL zone</span>' : exceed?'<span class="tag bad">LFL beyond '+f(dCheck,0)+' m</span>': half?'<span class="tag warn">½ LFL beyond</span>':'<span class="tag ok">Within '+f(dCheck,0)+' m</span>';
    const tierCls=r.tier==="Tier 1"?"bad":r.tier==="Tier 2"?"warn":"ok";
    return `<div class="sc"><div class="h"><span>${esc(r.c.name)}</span><span style="font-family:var(--f-mono);font-size:12px;color:var(--ink-3)">Ø ${f(r.d*1000,1)} mm</span></div>
      <div class="big">${fs(r.m0)}<small>kg/s</small></div>
      <div class="kv"><span>LFL reach (worst)</span><b>${f(r.maxLFL,0)} m</b></div>
      <div class="kv"><span>½ LFL reach</span><b>${f(r.maxHalf,0)} m</b></div>
      <div class="kv"><span>LFL cloud area</span><b>${f(r.maxArea,0)} m²</b></div>
      <div class="kv"><span>Pool area</span><b>${f(r.pool.area,0)} m²</b></div>
      <div style="display:flex;gap:6px;flex-wrap:wrap;margin-top:4px">${tag}<span class="tag ${tierCls}">API 754 ${r.tier}</span></div></div>`;}).join("");

  // chart
  drawChart(rows,dCheck);
  $("chartWx").textContent=`Worst of ${wx.map(w=>f(w.u,1)+" m/s "+w.s).join(" and ")}`;

  // table
  const H=rows.map(r=>`<th>${esc(r.c.name)}</th>`).join("");
  const row=(lab,fn,unit="")=>`<tr><td>${lab}${unit?` <span class="u" style="color:var(--ink-3);font-size:11px">${unit}</span>`:""}</td>${rows.map(r=>`<td>${fn(r)}</td>`).join("")}</tr>`;
  const sec=t=>`<tr class="sec"><td colspan="${rows.length+1}">${t}</td></tr>`;
  let h=`<thead><tr><th>Parameter</th>${H}</tr></thead><tbody>`;
  h+=sec("Hole & discharge");
  h+=row("Hole diameter",r=>f(r.d*1000,1),"mm");
  h+=row("Hole area",r=>fs(Math.PI*r.d*r.d/4*1e6),"mm²");
  h+=row("Size category (API 581)",r=>sizeClass(r.d*1000));
  h+=row("Pressure upstream of hole",r=>f((r.Ph-num("Pa")*1000)/1e5,2),"barg");
  if(src==="pipeline"){
    h+=row("Orifice-only rate (no line friction)",r=>fs(r.mOr),"kg/s");
    h+=row("Limited by line friction?",r=>r.limited?'<span class="tag warn">Yes</span>':"No");
    h+=row("Double-ended factor",r=>"× "+r.mult);
  }
  h+=row("<b>Initial release rate</b>",r=>"<b>"+fs(r.m0)+"</b>","kg/s");
  h+=row("Initial release rate",r=>f(r.m0*3600,0),"kg/h");
  h+=row("Liquid velocity at hole",r=>fs(r.vel),"m/s");
  if(src!=="pipeline"){
    h+=row("Rate at end of release",r=>fs(r.mEnd),"kg/s");
    h+=row("Liquid inventory above hole",r=>f(r.inv/1000,1),"t");
    h+=row("Time to drain to hole level",r=>r.tEmpty!==null&&r.tEmpty!==undefined?fmtT(r.tEmpty):"> limit");
  }
  if(src==="pipeline"){ h+=row("Release until isolation",r=>fmtT(num("tIso")*60)); h+=row("Isolated-section inventory released",r=>f(r.inv,0),"kg"); h+=row("Drain time after isolation (≤ initial rate)",r=>fmtT(r.tPost)); }
  h+=row("Total release duration",r=>fmtT(r.tRel));
  h+=row("<b>Total mass released</b>",r=>"<b>"+f(r.Mtot,0)+"</b>","kg");
  h+=row("Released in first hour",r=>f(r.M1h,0),"kg");
  h+=row("API RP 754 classification",r=>`<span class="tag ${r.tier==="Tier 1"?"bad":r.tier==="Tier 2"?"warn":"ok"}">${r.tier}</span>`);
  h+=sec("Flash, aerosol & rain-out (initial rate)");
  h+=row("Flash vapour",r=>fs(r.flash),"kg/s");
  h+=row("Aerosol (liquid carried with vapour)",r=>fs(r.aer),"kg/s");
  h+=row("Rain-out to pool",r=>fs(r.rain),"kg/s");
  h+=sec("Pool");
  h+=row("Spilled liquid volume",r=>fs(r.pool.Vspill),"m³");
  h+=row("Pool area",r=>f(r.pool.area,1),"m²");
  h+=row("Equivalent pool diameter",r=>f(r.pool.diam,1),"m");
  h+=row("Pool limited by",r=>r.pool.limit);
  h+=row("Evaporation flux",r=>r.pool.area>0?fs(r.pool.flux*1000):"–","g/m²·s");
  h+=row("Pool evaporation rate",r=>fs(r.pool.evap),"kg/s");
  h+=sec("Flammable hydrocarbon area");
  h+=row("Total vapour source to air",r=>fs(r.Q),"kg/s");
  wx.forEach((w,i)=>{
    const tag=`${f(w.u,1)} m/s ${w.s}`;
    h+=row(`LFL distance — ${tag}`,r=>f(r.wx[i].lfl.x,1),"m");
    h+=row(`½ LFL distance — ${tag}`,r=>f(r.wx[i].half.x,1),"m");
    h+=row(`LFL cloud max width — ${tag}`,r=>f(r.wx[i].lfl.wMax,1),"m");
    h+=row(`LFL cloud footprint — ${tag}`,r=>f(r.wx[i].lfl.area,0),"m²");
  });
  h+=row(`<b>Check vs ${f(dCheck,0)} m</b>`,r=> r.maxLFL>dCheck?'<span class="tag bad">LFL exceeds</span>': r.maxHalf>dCheck?'<span class="tag warn">½ LFL exceeds</span>':'<span class="tag ok">Within</span>');
  h+="</tbody>";
  $("resTbl").innerHTML=h;
  const notes=[...new Set(warns)];
  if(rows.length) notes.push(`Pool evaporation: ${rows[0].pool.mode}.`);
  $("resWarn").innerHTML=notes.length?`<ul class="notes">${notes.map(n=>`<li>${n}</li>`).join("")}</ul>`:"";
}
function esc(s){return String(s).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));}

function drawChart(rows,dCheck){
  const W=760, rowH=34, top=10, left=120, right=56, bottom=34;
  const Hh=top+rows.length*rowH+bottom;
  const maxV=Math.max(dCheck*1.15, ...rows.map(r=>isFinite(r.maxHalf)?r.maxHalf:0), 10);
  const nice=(()=>{const e=Math.pow(10,Math.floor(Math.log10(maxV))); const m=maxV/e; return (m<=2?2:m<=5?5:10)*e;})();
  const X=v=>left+(W-left-right)*v/nice;
  let s=`<svg viewBox="0 0 ${W} ${Hh}" role="img" aria-label="LFL and half-LFL distances per case">`;
  for(let i=0;i<=5;i++){ const v=nice*i/5, x=X(v); s+=`<line x1="${x}" x2="${x}" y1="${top}" y2="${Hh-bottom}" stroke="var(--line-2)" stroke-width="1"/><text x="${x}" y="${Hh-bottom+16}" text-anchor="middle">${f(v,0)}</text>`; }
  s+=`<text x="${(left+W-right)/2}" y="${Hh-4}" text-anchor="middle">Downwind distance, m</text>`;
  rows.forEach((r,i)=>{
    const y=top+i*rowH+6, h=rowH-12;
    s+=`<text x="${left-8}" y="${y+h/2+4}" text-anchor="end" style="fill:var(--ink)">${esc(r.c.name).slice(0,16)}</text>`;
    s+=`<rect x="${left}" y="${y}" width="${Math.max(X(r.maxHalf)-left,0)}" height="${h}" fill="var(--accent-soft)" stroke="var(--accent)" stroke-width="1" rx="2"/>`;
    s+=`<rect x="${left}" y="${y+4}" width="${Math.max(X(r.maxLFL)-left,0)}" height="${h-8}" fill="var(--accent)" rx="2"/>`;
    s+=`<text x="${Math.min(X(r.maxHalf)+6,W-right+4)}" y="${y+h/2+4}" style="font-family:var(--f-mono)">${f(r.maxLFL,0)} / ${f(r.maxHalf,0)}</text>`;
  });
  const xc=X(dCheck);
  s+=`<line x1="${xc}" x2="${xc}" y1="${top-4}" y2="${Hh-bottom}" stroke="var(--bad)" stroke-width="2"/>`;
  s+=`</svg>`;
  $("chart").innerHTML=s;
}

$("copyTbl").onclick=()=>{
  const t=[...$("resTbl").rows].map(tr=>[...tr.cells].map(c=>c.innerText.replace(/\s+/g," ").trim()).join("\t")).join("\n");
  const done=m=>{$("copyMsg").textContent=m; setTimeout(()=>$("copyMsg").textContent="",2500);};
  try{ navigator.clipboard.writeText(t).then(()=>done("Copied"),()=>{selectTbl(); done("Selected — press Ctrl+C");}); }catch(e){ selectTbl(); done("Selected — press Ctrl+C"); }
};
function selectTbl(){ const r=document.createRange(); r.selectNode($("resTbl")); const s=getSelection(); s.removeAllRanges(); s.addRange(r); }
// ---------- save / open / report / print ----------
const IO_IDS=["study","author","P1","Punit","T1","Pa","ID","Lp","eps","Kf","Liso","invFrac","dbl","geo","vD","vL","vLev","vHole","Cd","tIso","holeModel","preset","densM","rhoUser","muUser","u1","s1","u2","s2","Ta","Tg","sub","hmin","bund","dCheck","t1","t2"];
const LS_KEY="leakcalc.last.v1";
const inFrame=(()=>{try{return window.self!==window.top;}catch(e){return true;}})();
let dlApi=null;
try{ if(window.claude&&typeof window.claude.use==="function") window.claude.use("downloads").then(x=>{dlApi=x;}).catch(()=>{}); }catch(e){}

function ioMsg(m,err){ const el=$("ioMsg"); el.textContent=m; el.className="status"+(err?" err":""); clearTimeout(ioMsg.t); ioMsg.t=setTimeout(()=>{el.textContent="";},6000); }
function collectState(){
  const st={app:"Liquid Leak Calculator",version:1,savedAt:new Date().toISOString(),src,basis,fields:{},comp:{},cases:[]};
  IO_IDS.forEach(id=>{const el=$(id); if(!el) return; st.fields[id]= el.type==="checkbox"? el.checked : el.value;});
  $("compTbl").querySelectorAll("input[type=number]").forEach(n=>{const v=parseFloat(n.value)||0; if(!n.disabled&&v>0) st.comp[n.dataset.c]=v;});
  st.cases=[...$("caseTbl").tBodies[0].rows].map(tr=>{const i=tr.querySelectorAll("input"); return {name:i[0].value,d:parseFloat(i[1].value),fb:i[2].checked};});
  return st;
}
function applyState(st){
  if(!st||!st.fields) throw new Error("Not a leak-calculator file");
  setSrc(st.src||"pipeline");
  IO_IDS.forEach(id=>{const el=$(id); if(!el||!(id in st.fields)) return; if(el.type==="checkbox") el.checked=!!st.fields[id]; else el.value=st.fields[id];});
  geoSync();
  basis=st.basis||"mol"; setSeg("basisSeg","b",basis);
  buildComp(st.comp||{});
  if(st.fields.preset) $("preset").value=st.fields.preset;
  if(Array.isArray(st.cases)&&st.cases.length){ $("caseTbl").tBodies[0].innerHTML=""; st.cases.forEach(c=>caseRow(c.name,c.d,c.fb)); }
}
function remember(){ try{ localStorage.setItem(LS_KEY,JSON.stringify(collectState())); }catch(e){} }
function restoreLast(){ try{ const s=localStorage.getItem(LS_KEY); if(s){ applyState(JSON.parse(s)); ioMsg("Restored your last inputs."); } }catch(e){} }
function fileStem(){ const s=($("study").value||"Leak study").replace(/[^A-Za-z0-9 ._-]+/g," ").replace(/\s+/g," ").trim().slice(0,60)||"Leak study"; const d=new Date(); return s+" "+d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0")+"-"+String(d.getDate()).padStart(2,"0"); }

async function saveFile(filename,data,mime){
  const api=dlApi||(window.claude&&window.claude.use?await window.claude.use("downloads").catch(()=>null):null);
  if(api){
    try{ await api.save({filename,data}); ioMsg("Saved "+filename); return true; }
    catch(e){ const c=e&&e.code; if(c==="declined") ioMsg("Save cancelled."); else if(c==="rate_limited") ioMsg("A save prompt is already open.",true); else ioMsg("Saving isn't available in this view.",true); return false; }
  }
  try{
    const url=URL.createObjectURL(new Blob([data],{type:mime}));
    const a=document.createElement("a"); a.href=url; a.download=filename; document.body.appendChild(a); a.click(); a.remove();
    setTimeout(()=>URL.revokeObjectURL(url),4000); ioMsg("Saved "+filename); return true;
  }catch(e){ ioMsg("Saving isn't available in this view.",true); return false; }
}
$("btnSave").onclick=()=>{ remember(); saveFile(fileStem()+".json",JSON.stringify(collectState(),null,2),"application/json"); };
$("btnOpen").onclick=()=>$("fileIn").click();
$("fileIn").addEventListener("change",e=>{
  const fl=e.target.files&&e.target.files[0]; if(!fl) return;
  const rd=new FileReader();
  rd.onload=()=>{ try{ applyState(JSON.parse(rd.result)); calculate(); remember(); ioMsg("Loaded "+fl.name); }catch(err){ ioMsg("Couldn't read "+fl.name+": it isn't a saved leak-calculator file.",true); } e.target.value=""; };
  rd.readAsText(fl);
});

// ---------- report ----------
function inputPairs(scope){
  const out=[];
  scope.querySelectorAll("label.f, label.chk").forEach(l=>{
    if(l.closest("[hidden]")||l.hidden) return;
    const ctl=l.querySelector("input,select"); if(!ctl) return;
    const c=l.cloneNode(true); c.querySelectorAll("input,select,.inrow").forEach(x=>x.remove());
    let lab=c.textContent.replace(/\s+/g," ").trim(), val;
    if(ctl.type==="checkbox") val=ctl.checked?"Yes":"No";
    else if(l.querySelector(".inrow")){ const [i,s]=l.querySelectorAll(".inrow input,.inrow select"); val=i.value+" "+s.options[s.selectedIndex].text; }
    else if(ctl.tagName==="SELECT") val=ctl.options[ctl.selectedIndex].text;
    else val=ctl.value===""?(ctl.placeholder||"–"):ctl.value;
    out.push([lab,val]);
  });
  return out;
}
function reportHTML(){
  calculate();
  const secs=[...document.querySelectorAll(".grid > .col:first-child > section")];
  const pairs=t=>`<table class="kv">${t.map(([a,b])=>`<tr><td>${esc(a)}</td><td>${esc(b)}</td></tr>`).join("")}</table>`;
  const srcName=src==="pipeline"?"Pipeline":src==="vessel"?"Pressure vessel":"Atmospheric tank";
  const comp=Object.entries(collectState().comp).map(([k,v])=>`<tr><td>${esc(k)}</td><td>${f(v,2)} ${basis==="wt"?"wt":"mol"} %</td></tr>`).join("");
  const now=new Date();
  const css=`
:root{--bg:#fff;--panel:#fff;--ink:#1b2229;--ink-2:#4b5560;--ink-3:#7c8690;--line:#d9ddd8;--line-2:#e9ece8;--accent:#b4531a;--accent-soft:#f6e6da;--steel:#2f4a5e;--steel-soft:#e3eaef;--ok:#2f7a4b;--ok-soft:#e1f1e6;--warn:#a66a00;--warn-soft:#fbefd6;--bad:#b42f2f;--bad-soft:#f8e1e0;--f-display:"IBM Plex Sans Condensed","Arial Narrow",Arial,sans-serif;--f-body:"IBM Plex Sans",Arial,sans-serif;--f-mono:"IBM Plex Mono",Consolas,monospace;color-scheme:light}
*{box-sizing:border-box}body{margin:0;background:#fff;color:var(--ink);font:12px/1.45 var(--f-body)}
.page{max-width:1100px;margin:0 auto;padding:20px 16px}
h1{font-family:var(--f-display);font-size:24px;margin:0}h2{font-family:var(--f-display);font-size:15px;margin:18px 0 6px;border-bottom:1.5px solid var(--ink);padding-bottom:3px;break-after:avoid}
.hd{display:flex;justify-content:space-between;gap:16px;flex-wrap:wrap;border-bottom:2px solid var(--ink);padding-bottom:8px}.hd .m{font-family:var(--f-mono);font-size:11px;color:var(--ink-2);text-align:right}
.two{display:grid;grid-template-columns:1fr 1fr;gap:6px 20px}.two>div{min-width:0}
h3{font-size:12px;margin:8px 0 3px;color:var(--steel)}
table{border-collapse:collapse;width:100%}table.kv td{padding:2px 6px;border-bottom:1px solid var(--line-2)}table.kv td:last-child{text-align:right;font-family:var(--f-mono)}
.props{display:grid;grid-template-columns:1fr 1fr;border:1px solid var(--line)}.props div{display:flex;justify-content:space-between;gap:8px;padding:3px 7px;border-bottom:1px solid var(--line-2)}.props b{font-family:var(--f-mono);font-weight:500}
.tag{display:inline-block;font:600 10px var(--f-body);text-transform:uppercase;padding:1px 6px;border-radius:3px}.tag.ok{background:var(--ok-soft);color:var(--ok)}.tag.warn{background:var(--warn-soft);color:var(--warn)}.tag.bad{background:var(--bad-soft);color:var(--bad)}
table.res{font-size:11px;font-variant-numeric:tabular-nums}table.res th,table.res td{padding:3px 7px;border-bottom:1px solid var(--line-2);text-align:right;font-family:var(--f-mono)}table.res th:first-child,table.res td:first-child{text-align:left;font-family:var(--f-body)}table.res thead th{background:var(--steel-soft);font-family:var(--f-display)}table.res tr.sec td{background:var(--line-2);font-size:10px;text-transform:uppercase;letter-spacing:.05em;font-weight:600;text-align:left}table.res tr{break-inside:avoid}
.chart svg{width:100%;height:auto}.chart text{font-family:var(--f-body);fill:var(--ink-2);font-size:11px}
.notes{padding-left:16px}.method p{margin:3px 0}.method h3{margin:8px 0 2px}code{font-family:var(--f-mono)}
.warnbox{background:var(--warn-soft);border-left:3px solid var(--warn);padding:5px 8px;margin:4px 0}
.pbtn{position:fixed;right:16px;top:16px;background:var(--accent);color:#fff;border:0;border-radius:4px;padding:8px 14px;font:600 13px var(--f-body);cursor:pointer}
.foot{margin-top:18px;font-size:10.5px;color:var(--ink-3);border-top:1px solid var(--line);padding-top:6px}
@media print{.pbtn{display:none}.page{padding:0;max-width:none}@page{size:A4 landscape;margin:12mm}h2{break-after:avoid}.blk{break-inside:avoid}}
@media (max-width:640px){.two{grid-template-columns:1fr}}`;
  return `<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>${esc(fileStem())}</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;600&family=IBM+Plex+Sans+Condensed:wght@600;700&family=IBM+Plex+Mono:wght@400;500&display=swap"><style>${css}</style></head><body>
<button class="pbtn" onclick="window.print()">Print / Save as PDF</button>
<div class="page">
<div class="hd"><div><h1>${esc($("study").value||"Liquid leak study")}</h1><div>Liquid leak rate &amp; hydrocarbon area — ${srcName}</div></div>
<div class="m">Date: ${now.toLocaleString("en-IN",{dateStyle:"medium",timeStyle:"short"})}${$("author").value?`<br>Prepared by: ${esc($("author").value)}`:""}<br>Liquid Leak Calculator · PR-EOS (Thermocal)</div></div>
<h2>Inputs</h2>
<div class="two">
<div class="blk"><h3>Leak source — ${srcName}</h3>${pairs(inputPairs(secs[0]).filter(p=>!/Study title|Prepared by/.test(p[0])))}</div>
<div class="blk"><h3>Hydrocarbon area check</h3>${pairs(inputPairs(secs[3]))}
<h3>Leaking liquid — composition</h3><table class="kv">${comp}</table>${pairs(inputPairs(secs[1]).filter(p=>!/Preset/.test(p[0])))}</div>
</div>
<div class="blk"><h2>Fluid properties at source</h2><div class="props">${$("propsBox").innerHTML}</div>${$("fluidWarn").innerHTML}</div>
<div class="blk"><h2>Flammable cloud reach vs check distance (${esc($("chartWx").textContent)})</h2><div class="chart">${$("chart").innerHTML}</div>
<div style="font-size:11px;color:var(--ink-2)">Dark bar = LFL distance, light bar = ½ LFL distance, red line = ignition source / boundary at ${esc($("dCheck").value)} m.</div></div>
<h2>Case-by-case results</h2><table class="res">${$("resTbl").innerHTML}</table>
${$("resWarn").innerHTML}
<h2>Method &amp; limits</h2><div class="method">${document.querySelector(".method").innerHTML}</div>
<div class="foot">Screening-level estimate. Not a substitute for PHAST / ALOHA or a validated consequence study. Fluid properties: Peng-Robinson EOS as in Thermocal (gajuiitg.github.io/Thermocal).</div>
</div></body></html>`;
}
$("btnReport").onclick=()=>{ let h; try{ h=reportHTML(); }catch(e){ ioMsg("Calculate first, then save the report.",true); return; } saveFile(fileStem()+" report.html",h,"text/html"); };
$("btnPrint").onclick=()=>{
  let h; try{ h=reportHTML(); }catch(e){ ioMsg("Calculate first, then print.",true); return; }
  if(!inFrame){
    const w=window.open("","_blank");
    if(w){ w.document.open(); w.document.write(h.replace("</body>","<script>setTimeout(function(){window.print()},600)<\/script></body>")); w.document.close(); return; }
  }
  // Claude's viewer can't open the print dialog: save the printable report instead
  saveFile(fileStem()+" report.html",h,"text/html").then(ok=>{ if(ok) ioMsg("Report saved. Open it and press Ctrl+P (or tap Print / Save as PDF) to print."); });
};

$("calc").onclick=()=>{calculate(); remember();};

// init
applyPreset("propylene");
setCases([["Small",5,false],["Medium",25,false],["Large",100,false],["Full bore",0,true]]);
setSrc("pipeline");
restoreLast();
calculate();
})();
</script>
