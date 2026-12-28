# Biomedical-
smart mobile medical waste collection and segregation system
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>MediTrace AI - Smart Biomedical Waste Management & GPS Tracking</title>
<!-- Google Fonts: Inter -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<!-- Leaflet Map CSS -->
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
<style>
/* ================= PURE SLEEK DARK MODE THEME ================= */
:root {
  box-sizing: border-box;
  --bg: #080d1a;
  --card: #0f172a;
  --card-glass: rgba(15, 23, 42, 0.9);
  --tx: #f8fafc;
  --mu: #94a3b8;
  --bd: #1e293b;
  --pr: #06b6d4;
  --prt: #02131e;
  --pr-glow: rgba(6, 182, 212, 0.35);
  --bad: #f43f5e;
  --badbg: rgba(244, 63, 94, 0.14);
  --ok: #10b981;
  --okbg: rgba(16, 185, 129, 0.14);
  --wn: #f59e0b;
  color-scheme: dark;
}

* { box-sizing: border-box; }
body {
  margin: 0;
  background: var(--bg);
  background-image: radial-gradient(circle at 15% 15%, rgba(6, 182, 212, 0.08) 0%, transparent 40%),
                    radial-gradient(circle at 85% 80%, rgba(16, 185, 129, 0.06) 0%, transparent 40%);
  color: var(--tx);
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
  font-size: 14.5px;
  line-height: 1.5;
  min-height: 100vh;
}

header {
  padding: 22px 24px 0;
  max-width: 1250px;
  margin: auto;
}
.header-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
}
h1 {
  font-size: 25px;
  font-weight: 800;
  margin: 0;
  letter-spacing: -0.5px;
  display: flex;
  align-items: center;
  gap: 10px;
  color: #ffffff;
}
h1 .badge-glow {
  background: linear-gradient(135deg, #06b6d4, #10b981);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
h1 small {
  font-size: 13.5px;
  font-weight: 500;
  color: var(--mu);
  display: block;
  margin-top: 2px;
}
h2 {
  font-size: 17px;
  font-weight: 700;
  margin: 0 0 12px;
  color: #f1f5f9;
}

/* Nav Tabs */
nav {
  display: flex;
  gap: 6px;
  overflow-x: auto;
  margin-top: 18px;
  border-bottom: 1px solid var(--bd);
  padding-bottom: 2px;
}
nav button {
  background: transparent;
  border: 0;
  border-bottom: 3px solid transparent;
  color: var(--mu);
  padding: 10px 16px;
  font: inherit;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.2s ease;
  border-radius: 6px 6px 0 0;
}
nav button:hover {
  color: #e2e8f0;
  background: rgba(255, 255, 255, 0.03);
}
nav button.on {
  color: var(--pr);
  border-color: var(--pr);
  background: rgba(6, 182, 212, 0.08);
}

main {
  max-width: 1250px;
  margin: auto;
  padding: 20px 24px 70px;
}
section { display: none; }
section.on { display: block; animation: fadeIn 0.25s ease; }
@keyframes fadeIn { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: translateY(0); } }

/* Cards & Layout */
.card {
  background: var(--card);
  border: 1px solid var(--bd);
  border-radius: 12px;
  padding: 18px;
  margin-bottom: 18px;
  box-shadow: 0 4px 20px -2px rgba(0, 0, 0, 0.45);
  backdrop-filter: blur(10px);
}
.grid {
  display: grid;
  gap: 16px;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
}
.kpi {
  position: relative;
  overflow: hidden;
}
.kpi::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0; height: 3px;
  background: linear-gradient(90deg, var(--pr), transparent);
}
.kpi b {
  display: block;
  font-size: 30px;
  font-weight: 800;
  line-height: 1.1;
  margin-top: 6px;
  color: #ffffff;
}
.kpi span {
  color: var(--mu);
  font-size: 13px;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}
.sim {
  font-size: 12px;
  color: var(--wn);
  display: inline-flex;
  align-items: center;
  gap: 4px;
}

/* Tables */
table {
  width: 100%;
  border-collapse: collapse;
  font-size: 13.5px;
}
th, td {
  text-align: left;
  padding: 10px 8px;
  border-bottom: 1px solid var(--bd);
  vertical-align: middle;
}
th {
  color: var(--mu);
  font-weight: 600;
  font-size: 12.5px;
  text-transform: uppercase;
  letter-spacing: 0.4px;
  background: rgba(15, 23, 42, 0.6);
}
tbody tr:hover {
  background: rgba(255, 255, 255, 0.02);
}
.sc { overflow-x: auto; }

/* Color Badges & Progress Bars */
.bd i {
  display: inline-block;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  border: 1px solid rgba(255, 255, 255, 0.3);
  margin-right: 6px;
}
.bar {
  display: inline-block;
  width: 85px;
  height: 7px;
  background: #1e293b;
  border-radius: 4px;
  vertical-align: middle;
  margin-right: 8px;
  overflow: hidden;
}
.bar span {
  display: block;
  height: 100%;
  background: var(--pr);
  border-radius: 4px;
}
.bar.w span { background: var(--wn); }
.bar.c span { background: var(--bad); }

/* Buttons & Inputs */
button.p, button.s, button.d {
  font: inherit;
  font-size: 13.5px;
  font-weight: 600;
  border-radius: 8px;
  padding: 9px 16px;
  cursor: pointer;
  transition: all 0.2s ease;
  border: 1px solid transparent;
}
button.p {
  background: var(--pr);
  color: var(--prt);
  box-shadow: 0 0 15px var(--pr-glow);
}
button.p:hover {
  background: #22d3ee;
  box-shadow: 0 0 20px rgba(6, 182, 212, 0.6);
}
button.s {
  background: rgba(255, 255, 255, 0.05);
  color: #38bdf8;
  border-color: #0284c7;
}
button.s:hover {
  background: rgba(56, 189, 248, 0.12);
}
button.d {
  background: rgba(244, 63, 94, 0.1);
  border-color: var(--bad);
  color: #fda4af;
}
button.d:hover {
  background: rgba(244, 63, 94, 0.2);
}
button:focus-visible, select:focus-visible, input:focus-visible {
  outline: 2px solid var(--pr);
  outline-offset: 2px;
}
label {
  display: block;
  font-size: 13px;
  color: var(--mu);
  font-weight: 500;
  margin-bottom: 12px;
}
select, input[type=number], input[type=text] {
  display: block;
  width: 100%;
  margin-top: 5px;
  padding: 10px 12px;
  font: inherit;
  background: #090e1a;
  color: #f8fafc;
  border: 1px solid var(--bd);
  border-radius: 8px;
  transition: border-color 0.2s;
}
select:focus, input:focus {
  border-color: var(--pr);
}

/* Results & Alerts */
.res {
  padding: 14px;
  border-radius: 8px;
  margin-top: 14px;
  font-weight: 600;
  font-size: 14px;
}
.res.ok { background: var(--okbg); color: #34d399; border: 1px solid rgba(16, 185, 129, 0.3); }
.res.no { background: var(--badbg); color: #fb7185; border: 1px solid rgba(244, 63, 94, 0.3); }
.al {
  padding: 10px 12px;
  border-left: 4px solid var(--wn);
  background: rgba(15, 23, 42, 0.8);
  margin-bottom: 8px;
  font-size: 13.5px;
  border-radius: 0 6px 6px 0;
  border-top: 1px solid var(--bd);
  border-bottom: 1px solid var(--bd);
  border-right: 1px solid var(--bd);
}
.al.bad { border-left-color: var(--bad); }
.row {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  align-items: center;
  margin-bottom: 14px;
}
.chain { max-height: 320px; overflow: auto; }
tr.brk td { background: var(--badbg); color: #fda4af; }
code {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 12px;
  background: #090e1a;
  padding: 2px 6px;
  border-radius: 4px;
  border: 1px solid var(--bd);
  color: #38bdf8;
}
footer {
  max-width: 1250px;
  margin: auto;
  padding: 0 24px 30px;
  color: var(--mu);
  font-size: 12px;
  border-top: 1px solid var(--bd);
  padding-top: 16px;
}

/* Map Elements in Dark Mode */
#mapContainer {
  width: 100%;
  height: 480px;
  border-radius: 12px;
  border: 1px solid var(--bd);
  margin-top: 14px;
  z-index: 1;
  background: #0b1120;
}
.map-ctrl-bar {
  background: #090e1a;
  border: 1px solid var(--bd);
  border-radius: 10px;
  padding: 14px;
  margin-bottom: 14px;
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
  align-items: center;
}
.map-legend {
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
  margin-top: 10px;
  font-size: 13px;
  color: var(--mu);
}
.legend-item { display: flex; align-items: center; gap: 6px; }
.legend-dot { width: 11px; height: 11px; border-radius: 50%; display: inline-block; }
.custom-pin {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  border: 2px solid #ffffff;
  box-shadow: 0 0 12px rgba(0, 0, 0, 0.8), 0 0 8px currentColor;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 11px;
  font-weight: 800;
  color: #ffffff;
}
.truck-pin {
  font-size: 26px;
  filter: drop-shadow(0 0 8px rgba(6, 182, 212, 0.8));
}
.pulse-marker { animation: neonPulse 1.4s infinite; }
@keyframes neonPulse {
  0% { box-shadow: 0 0 0 0 rgba(244, 63, 94, 0.8); }
  70% { box-shadow: 0 0 0 16px rgba(244, 63, 94, 0); }
  100% { box-shadow: 0 0 0 0 rgba(244, 63, 94, 0); }
}

/* ================= BILINGUAL AI CHATBOX: ASSISTANT AI ================= */
#chatTriggerBtn {
  position: fixed;
  bottom: 24px;
  right: 24px;
  z-index: 9999;
  background: linear-gradient(135deg, #06b6d4, #0891b2);
  color: #02131e;
  border: none;
  border-radius: 30px;
  padding: 12px 20px;
  font-family: inherit;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  box-shadow: 0 8px 25px rgba(6, 182, 212, 0.45);
  display: flex;
  align-items: center;
  gap: 8px;
  transition: transform 0.2s, box-shadow 0.2s;
}
#chatTriggerBtn:hover {
  transform: translateY(-3px) scale(1.02);
  box-shadow: 0 12px 30px rgba(6, 182, 212, 0.6);
}
#chatWidget {
  position: fixed;
  bottom: 84px;
  right: 24px;
  width: 400px;
  max-width: calc(100vw - 32px);
  height: 570px;
  max-height: calc(100vh - 120px);
  background: #0f172a;
  border: 1px solid #334155;
  border-radius: 16px;
  box-shadow: 0 20px 45px rgba(0, 0, 0, 0.7);
  z-index: 9999;
  display: none;
  flex-direction: column;
  overflow: hidden;
  backdrop-filter: blur(15px);
  animation: slideUp 0.25s ease;
}
@keyframes slideUp { from { opacity: 0; transform: translateY(15px); } to { opacity: 1; transform: translateY(0); } }

/* Chat Header */
.chat-header {
  padding: 14px 16px;
  background: #090e1a;
  border-bottom: 1px solid var(--bd);
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.chat-title {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 700;
  font-size: 15px;
  color: #fff;
}
.chat-title small {
  display: block;
  font-size: 11px;
  font-weight: 500;
  color: #10b981;
}
.chat-header-actions {
  display: flex;
  align-items: center;
  gap: 6px;
}
.lang-btn {
  background: #1e293b;
  color: #cbd5e1;
  border: 1px solid #334155;
  border-radius: 6px;
  padding: 4px 8px;
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
}
.lang-btn.active {
  background: #06b6d4;
  color: #02131e;
  border-color: #06b6d4;
}
.voice-toggle-btn {
  background: #1e293b;
  border: 1px solid #334155;
  color: #94a3b8;
  border-radius: 6px;
  padding: 4px 8px;
  font-size: 12px;
  cursor: pointer;
}
.voice-toggle-btn.on {
  color: #38bdf8;
  border-color: #06b6d4;
}
.close-chat-btn {
  background: none;
  border: none;
  color: #94a3b8;
  font-size: 18px;
  cursor: pointer;
  padding: 0 4px;
}
.close-chat-btn:hover { color: #fff; }

/* Chat Quick Chips */
.chat-chips {
  padding: 8px 12px;
  background: rgba(15, 23, 42, 0.95);
  border-bottom: 1px solid var(--bd);
  display: flex;
  gap: 6px;
  overflow-x: auto;
  white-space: nowrap;
}
.chip {
  background: #1e293b;
  color: #38bdf8;
  border: 1px solid #334155;
  padding: 4px 10px;
  border-radius: 14px;
  font-size: 11.5px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.15s;
}
.chip:hover {
  background: rgba(6, 182, 212, 0.2);
  border-color: #06b6d4;
}

/* Chat Messages */
.chat-messages {
  flex: 1;
  padding: 14px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.msg {
  max-width: 86%;
  padding: 10px 14px;
  border-radius: 12px;
  font-size: 13.5px;
  line-height: 1.45;
  position: relative;
}
.msg.user {
  align-self: flex-end;
  background: #0284c7;
  color: #ffffff;
  border-bottom-right-radius: 3px;
}
.msg.bot {
  align-self: flex-start;
  background: #1e293b;
  color: #f1f5f9;
  border: 1px solid #334155;
  border-bottom-left-radius: 3px;
}
.msg-speak-btn {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  margin-top: 6px;
  padding: 3px 8px;
  font-size: 11px;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 6px;
  color: #38bdf8;
  cursor: pointer;
}
.msg-speak-btn:hover { background: rgba(56, 189, 248, 0.2); }

/* Chat Input Area */
.chat-input-bar {
  padding: 12px;
  background: #090e1a;
  border-top: 1px solid var(--bd);
  display: flex;
  gap: 8px;
  align-items: center;
}
.chat-mic-btn {
  background: #1e293b;
  border: 1px solid #334155;
  color: #38bdf8;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  font-size: 16px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  flex-shrink: 0;
}
.chat-mic-btn.listening {
  background: #f43f5e;
  color: #fff;
  border-color: #f43f5e;
  animation: micPulse 1s infinite;
}
@keyframes micPulse { 0% { box-shadow: 0 0 0 0 rgba(244, 63, 94, 0.7); } 70% { box-shadow: 0 0 0 10px rgba(244, 63, 94, 0); } 100% { box-shadow: 0 0 0 0 rgba(244, 63, 94, 0); } }

.chat-input-box {
  flex: 1;
  background: #1e293b;
  border: 1px solid #334155;
  border-radius: 8px;
  padding: 10px 12px;
  color: #f8fafc;
  font: inherit;
  font-size: 13.5px;
}
.chat-input-box:focus {
  outline: none;
  border-color: #06b6d4;
}
.chat-send-btn {
  background: #06b6d4;
  color: #02131e;
  border: none;
  width: 40px;
  height: 40px;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.chat-send-btn:hover { background: #22d3ee; }

/* Dark Leaflet Popup Styling */
.leaflet-popup-content-wrapper {
  background: #0f172a !important;
  color: #f8fafc !important;
  border: 1px solid #334155 !important;
  box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.7) !important;
  border-radius: 10px !important;
}
.leaflet-popup-tip {
  background: #0f172a !important;
  border: 1px solid #334155 !important;
}

@media print {
  body { background: #fff; color: #000; }
  nav, header small, button, footer, .map-ctrl-bar, #chatTriggerBtn, #chatWidget { display: none; }
  section { display: none; }
  #rep { display: block; }
}
</style>
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
</head>
<body>

<header>
  <div class="header-top">
    <h1>
      <span class="badge-glow">MediTrace AI</span> 
      <span style="font-size:22px">🛰️</span>
      <span style="font-size:11px;background:#065f46;color:#6ee7b7;padding:3px 8px;border-radius:12px;font-weight:700;letter-spacing:0.5px">DARK MODE ACTIVE</span>
    </h1>
  </div>
  <small>Next-Gen Computer Vision Segregation, Cryptographic SHA-256 Ledger & Live GPS Medical Waste Telemetry</small>
  
  <nav id="nav">
    <button data-t="dash" class="on">Dashboard</button>
    <button data-t="mapview">🛰️ Live GPS Waste Tracker</button>
    <button data-t="ai">AI Segregation Guard</button>
    <button data-t="bags">Bags & Cryptographic Log</button>
    <button data-t="bins">Bins & Route Logic</button>
    <button data-t="rep">Compliance Report</button>
  </nav>
</header>

<main>
  <!-- 1. DASHBOARD -->
  <section id="dash" class="on">
    <div class="grid" id="kpi"></div>
    <div class="grid" style="margin-top:18px">
      <div class="card">
        <h2>Fullest Bins <span class="sim">● Live IoT Telemetry</span></h2>
        <div class="sc"><table id="top"></table></div>
      </div>
      <div class="card">
        <h2>Live System Alerts</h2>
        <div id="alerts"></div>
      </div>
    </div>
  </section>

  <!-- 2. LIVE GPS WASTE TRACKER (DARK MODE GIS MAP) -->
  <section id="mapview">
    <div class="card">
      <div class="row" style="justify-content:space-between">
        <h2 style="margin:0">🛰️ Real-Time GPS Medical Waste & Transit Vehicle Tracking</h2>
        <span class="sim">● Dark High-Resolution Satellite & GIS Fleet Telemetry</span>
      </div>

      <!-- Google Maps API Key Input Bar -->
      <div class="map-ctrl-bar">
        <div style="flex:2;min-width:280px">
          <label style="margin:0"><b>Google Maps API Key (Optional)</b>
            <div style="display:flex;gap:6px;margin-top:5px">
              <input type="text" id="gKeyInput" placeholder="Paste your Google Maps API Key here..." style="margin:0">
              <button class="p" id="applyGKey">Activate Google Map</button>
            </div>
          </label>
        </div>
        <div style="flex:1;min-width:220px">
          <label style="margin:0"><b>🔍 Track Specific Medical Waste Bag</b>
            <select id="bagTrackerSelect" style="margin-top:5px">
              <option value="">-- Choose Bag ID to Locate --</option>
            </select>
          </label>
        </div>
        <div style="display:flex;align-items:flex-end">
          <button class="s" id="recenterBtn" style="height:42px">📍 Center Map</button>
        </div>
      </div>

      <!-- Map Legend -->
      <div class="map-legend">
        <div class="legend-item"><span class="legend-dot" style="background:#EAB308"></span> Yellow (Infectious Anatomical)</div>
        <div class="legend-item"><span class="legend-dot" style="background:#DC2626"></span> Red (Contaminated Plastics)</div>
        <div class="legend-item"><span class="legend-dot" style="background:#94A3B8"></span> White (Sharps / Needles)</div>
        <div class="legend-item"><span class="legend-dot" style="background:#38BDF8"></span> Blue (Glassware / Implants)</div>
        <div class="legend-item"><span>🚚</span> Live GPS Waste Transit Truck</div>
        <div class="legend-item"><span>🏭</span> Central Treatment Facility (Incinerator)</div>
      </div>

      <!-- The Live Dark Map Container -->
      <div id="mapContainer"></div>

      <!-- Live GPS Telemetry Status -->
      <div class="grid" style="margin-top:16px">
        <div class="card" style="margin:0;background:#090e1a">
          <h3 style="margin:0 0 6px;font-size:14px;color:#38bdf8">🚚 Live Vehicle Telemetry (Truck TN-01-MW-429)</h3>
          <div id="truckInfo" style="font-size:13.5px;color:var(--mu)">Calculating transit route...</div>
        </div>
        <div class="card" style="margin:0;background:#090e1a">
          <h3 style="margin:0 0 6px;font-size:14px;color:#34d399">📍 Located Waste Details</h3>
          <div id="wasteLocInfo" style="font-size:13.5px;color:var(--mu)">Click any waste bin on the map or select a bag to inspect location.</div>
        </div>
      </div>
    </div>
  </section>

  <!-- 3. AI SEGREGATION GUARD -->
  <section id="ai">
    <div class="grid">
      <div class="card">
        <h2>AI Segregation Verification</h2>
        <label>Hospital Ward<select id="cw"></select></label>
        <label>Waste Item Presented to Edge Camera<select id="it"></select></label>
        <label>Intended Bin Colour<select id="cb"></select></label>
        <button class="p" id="run" style="width:100%">Run AI Segregation Check</button>
        <div id="out"></div>
        <p class="sim" style="margin-top:12px">● Simulated computer-vision inference showcasing real-time edge alerts before lid closure.</p>
      </div>
      <div class="card">
        <h2>Recent AI Segregation Audits</h2>
        <div class="sc"><table id="chk"></table></div>
      </div>
    </div>
  </section>

  <!-- 4. BAGS & CRYPTOGRAPHIC LOG -->
  <section id="bags">
    <div class="grid">
      <div class="card">
        <h2>Generate Bag with QR Code</h2>
        <label>Ward<select id="bw"></select></label>
        <label>Waste Category<select id="bc"></select></label>
        <label>Weight (kg)<input type="number" id="bk" value="2.5" min="0.1" step="0.1"></label>
        <button class="p" id="mk" style="width:100%">Create Waste Bag</button>
      </div>
      <div class="card">
        <h2>Cryptographic Audit Integrity</h2>
        <div class="row">
          <button class="p" id="ver">Verify SHA-256 Chain</button>
          <button class="d" id="tam">Simulate Tampering</button>
          <button class="s" id="res">Restore Record</button>
        </div>
        <div id="vs" class="res ok">Not verified yet</div>
        <p class="sim" style="margin-top:12px">● Every event is cryptographically linked using SHA-256 hashes. Tampering breaks all following links.</p>
      </div>
    </div>
    <div class="card"><h2>Tracked Bags</h2><div class="sc"><table id="bt"></table></div></div>
    <div class="card"><h2>Cryptographic Audit Ledger</h2><div class="chain sc"><table id="ct"></table></div></div>
  </section>

  <!-- 5. BINS & ROUTE -->
  <section id="bins">
    <div class="card">
      <div class="row">
        <label style="margin:0;flex:1;min-width:220px">Pickup Threshold: <b id="tv" style="color:var(--pr)">80</b>%
          <input type="range" id="thr" min="50" max="100" value="80" style="width:100%;accent-color:var(--pr)">
        </label>
        <button class="p" id="col">Mark Route as Collected</button>
      </div>
      <div id="rs" style="margin-bottom:12px;font-size:14px;color:#e2e8f0"></div>
    </div>
    <div class="card">
      <h2>All Hospital Waste Bins <span class="sim">● IoT Fill Level Telemetry</span></h2>
      <div class="sc"><table id="bn"></table></div>
    </div>
  </section>

  <!-- 6. COMPLIANCE REPORT -->
  <section id="rep">
    <div class="card">
      <div class="row">
        <h2 style="margin:0;flex:1">CPCB Monthly Bio-Medical Waste Return (Form-IV)</h2>
        <button class="p" onclick="window.print()">Print or Export PDF</button>
      </div>
      <p id="rh" style="color:var(--mu)"></p>
      <div class="sc"><table id="rt"></table></div>
      <p id="rf" style="margin-top:14px;font-size:14px"></p>
      <p class="sim">● Format strictly structured per Schedule III of Bio-Medical Waste Management Rules, 2016.</p>
    </div>
  </section>
</main>

<footer>MediTrace AI Prototype — Ultra-Dark Mode, Real-Time GPS Tracking, 2-Opt Optimization, SHA-256 Ledger & Bilingual Assistant AI.</footer>

<!-- ================= ASSISTANT AI FLOATING TRIGGER & WIDGET ================= -->
<button id="chatTriggerBtn" title="Open Bilingual Assistant AI">
  <span style="font-size:20px">🤖</span>
  <span>Assistant AI</span>
  <span style="font-size:11px;background:#0369a1;color:#e0f2fe;padding:2px 7px;border-radius:10px">EN / தமிழ்</span>
</button>

<div id="chatWidget">
  <div class="chat-header">
    <div class="chat-title">
      <span style="font-size:22px">🤖</span>
      <div>
        <span>Assistant AI</span>
        <small>● Online (Biomedical Waste Expert)</small>
      </div>
    </div>
    <div class="chat-header-actions">
      <button class="voice-toggle-btn" id="btnToggleApiKey" title="Connect Google Gemini AI API Key">⚡ AI Tool (API)</button>
      <button class="lang-btn active" id="btnLangEn">English</button>
      <button class="lang-btn" id="btnLangTa">தமிழ்</button>
      <button class="voice-toggle-btn on" id="btnVoiceToggle" title="Toggle Voice Response">🔊</button>
      <button class="close-chat-btn" id="btnCloseChat">✕</button>
    </div>
  </div>

  <!-- Google Gemini AI API Key Drawer -->
  <div id="chatApiSettings" style="display:none;background:#090e1a;padding:12px 14px;border-bottom:1px solid #1e293b">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:6px">
      <span style="font-size:12px;font-weight:700;color:#38bdf8">⚡ Connect Google Gemini AI Tool:</span>
      <span style="font-size:11px;color:#10b981;font-weight:600" id="apiStatusBadge">● Auto-Analyzer Active</span>
    </div>
    <div style="display:flex;gap:6px">
      <input type="password" id="geminiApiKeyInput" placeholder="Paste your Gemini API Key (AIzaSy...)" style="margin:0;padding:7px 10px;font-size:12px;flex:1;background:#0f172a">
      <button class="p" id="saveApiKeyBtn" style="padding:7px 12px;font-size:12px">Save Key</button>
      <button class="s" id="clearApiKeyBtn" style="padding:7px 8px;font-size:12px">Clear</button>
    </div>
    <div style="font-size:11px;color:var(--mu);margin-top:6px;display:flex;justify-content:space-between;align-items:center">
      <span>Analyzes questions deeply in English & தமிழ்.</span>
      <a href="https://aistudio.google.com/app/apikey" target="_blank" style="color:#06b6d4;text-decoration:none">Get Free Key ↗</a>
    </div>
  </div>

  <!-- Quick Questions Chips -->
  <div class="chat-chips" id="chatChips"></div>

  <!-- Messages Scroll Area -->
  <div class="chat-messages" id="chatMessages"></div>

  <!-- Input Bar with Mic & Send -->
  <div class="chat-input-bar">
    <button class="chat-mic-btn" id="chatMicBtn" title="Speak in English or Tamil">🎙️</button>
    <input type="text" class="chat-input-box" id="chatInputBox" placeholder="Ask question in English or தமிழில் கேளுங்கள்...">
    <button class="chat-send-btn" id="chatSendBtn">➤</button>
  </div>
</div>

<script>
const $ = s => document.querySelector(s);
const CATS = ["yellow", "red", "white", "blue"];
const CC = { yellow: "#EAB308", red: "#DC2626", white: "#94A3B8", blue: "#38BDF8" };
const WARDS = ["ICU Block", "Surgery Ward", "Pediatrics", "Emergency Trauma", "Pathology Lab"];
const ITEMS = [
  ["Soiled dressing", "yellow"],
  ["Expired medicine", "yellow"],
  ["IV tubing", "red"],
  ["Used gloves", "red"],
  ["Syringe with needle", "white"],
  ["Scalpel blade", "white"],
  ["Broken glass vial", "blue"],
  ["Metal implant", "blue"]
];
const STAGES = ["Created at ward", "Collected", "Received at facility", "Disposed"];
const USERS = ["Nurse A. Rao", "Collector M. Iqbal", "Operator S. Nair", "Operator S. Nair"];
const cap = s => s[0].toUpperCase() + s.slice(1);
const badge = c => `<span class="bd"><i style="background:${CC[c]}"></i>${cap(c)}</span>`;

// Central Hospital & Facility GPS Coordinates
const CENTER_LAT = 13.0827, CENTER_LNG = 80.2707;
const DEPOT_COORDS = [13.0810, 80.2660];

// 12 Hospital Ward Bins with Real-World GPS Coordinates
const bins = [
  { id: "B01", ward: "Surgery Ward A", cat: "yellow", lat: 13.0845, lng: 80.2690, fill: 88, rate: 1.2, ov: 0, weight: 6.4 },
  { id: "B02", ward: "Emergency Trauma", cat: "red",    lat: 13.0835, lng: 80.2725, fill: 92, rate: 1.4, ov: 0, weight: 8.1 },
  { id: "B03", ward: "ICU Block 1",     cat: "white",  lat: 13.0855, lng: 80.2715, fill: 82, rate: 0.9, ov: 0, weight: 3.2 },
  { id: "B04", ward: "Pathology Lab",   cat: "blue",   lat: 13.0818, lng: 80.2730, fill: 65, rate: 0.8, ov: 0, weight: 4.5 },
  { id: "B05", ward: "Pediatric Ward",  cat: "yellow", lat: 13.0825, lng: 80.2680, fill: 74, rate: 0.7, ov: 0, weight: 5.0 },
  { id: "B06", ward: "Dialysis Unit",   cat: "red",    lat: 13.0860, lng: 80.2685, fill: 85, rate: 1.1, ov: 0, weight: 7.2 },
  { id: "B07", ward: "Operation Theatre",cat: "white", lat: 13.0840, lng: 80.2670, fill: 94, rate: 1.5, ov: 0, weight: 4.1 },
  { id: "B08", ward: "Oncology Lab",    cat: "blue",   lat: 13.0805, lng: 80.2710, fill: 58, rate: 0.6, ov: 0, weight: 3.8 },
  { id: "B09", ward: "Maternity Ward",  cat: "yellow", lat: 13.0830, lng: 80.2740, fill: 81, rate: 1.0, ov: 0, weight: 6.0 },
  { id: "B10", ward: "Outpatient Clinic",cat: "red",   lat: 13.0815, lng: 80.2695, fill: 70, rate: 0.8, ov: 0, weight: 5.4 },
  { id: "B11", ward: "Injection Room",  cat: "white",  lat: 13.0850, lng: 80.2735, fill: 89, rate: 1.3, ov: 0, weight: 3.9 },
  { id: "B12", ward: "Central Pharmacy",cat: "blue",   lat: 13.0820, lng: 80.2675, fill: 60, rate: 0.5, ov: 0, weight: 4.0 }
];

let alerts = [], checks = [], bags = [], chain = [], brokenAt = -1;
let leafletMap = null, binMarkers = {}, truckMarker = null, routePolyline = null, facilityMarker = null;
let truckPath = [], truckStep = 0;

function note(m, l) { alerts.unshift({ m, l }); alerts = alerts.slice(0, 30); }
const eta = b => {
  if (b.fill >= 100) return "Full";
  const m = Math.round((100 - b.fill) / b.rate * 10);
  return Math.floor(m / 60) + "h " + (m % 60) + "m";
};
const risk = b => b.fill >= 90 ? ["Critical", "c", "▲"] : b.fill >= 75 ? ["Soon", "w", "●"] : ["Normal", "", "○"];

/* --- SHA-256 HASH CHAIN --- */
async function sha(s) {
  if (window.crypto && crypto.subtle) {
    const b = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(s));
    return [...new Uint8Array(b)].map(x => x.toString(16).padStart(2, "0")).join("");
  }
  let h = 2166136261;
  for (const c of s) { h ^= c.charCodeAt(0); h = Math.imul(h, 16777619); }
  return ("00000000" + (h >>> 0).toString(16)).repeat(8);
}
const payload = (p, e) => p + e.type + e.bag + e.user + e.note + e.ts;

async function addEvent(type, bag, user, n) {
  const prev = chain.length ? chain[chain.length - 1].hash : "0".repeat(64);
  const e = { i: chain.length, type, bag, user, note: n, ts: new Date().toISOString().slice(0, 19).replace("T", " "), prev };
  e.hash = await sha(payload(prev, e));
  chain.push(e);
}

async function verify() {
  let prev = "0".repeat(64);
  for (const e of chain) {
    if (e.prev !== prev || e.hash !== await sha(payload(prev, e))) return e.i;
    prev = e.hash;
  }
  return -1;
}

/* --- 2-OPT ROUTE OPTIMIZATION --- */
const dist = (a, b) => Math.hypot(a.lat - b.lat, a.lng - b.lng);
const len = p => p.slice(1).reduce((s, q, i) => s + dist(p[i], q), 0);

function calculateRoute(stops) {
  const depObj = { lat: DEPOT_COORDS[0], lng: DEPOT_COORDS[1] };
  let p = [depObj], r = [...stops];
  while (r.length) {
    const l = p[p.length - 1];
    let k = 0;
    r.forEach((q, i) => { if (dist(l, q) < dist(l, r[k])) k = i; });
    p.push(r.splice(k, 1)[0]);
  }
  p.push(depObj);
  let imp = true;
  while (imp) {
    imp = false;
    for (let i = 1; i < p.length - 2; i++) {
      for (let j = i + 1; j < p.length - 1; j++) {
        const n = [...p.slice(0, i), ...p.slice(i, j + 1).reverse(), ...p.slice(j + 1)];
        if (len(n) < len(p) - 1e-9) { p = n; imp = true; }
      }
    }
  }
  return p;
}

/* --- LEAFLET DARK MAP --- */
function initInteractiveMap() {
  if (leafletMap) return;
  const container = document.getElementById("mapContainer");
  if (!container) return;

  leafletMap = L.map("mapContainer").setView([CENTER_LAT, CENTER_LNG], 16);

  L.tileLayer("https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png", {
    maxZoom: 19,
    subdomains: 'abcd',
    attribution: '&copy; OpenStreetMap &copy; CARTO | MediTrace AI Dark GPS'
  }).addTo(leafletMap);

  const facilityIcon = L.divIcon({
    className: "custom-div-icon",
    html: `<div style="font-size:28px;filter:drop-shadow(0 0 10px rgba(6,182,212,0.9))">🏭</div>`,
    iconSize: [32, 32],
    iconAnchor: [16, 16]
  });
  facilityMarker = L.marker(DEPOT_COORDS, { icon: facilityIcon }).addTo(leafletMap);
  facilityMarker.bindPopup(`
    <div style="font-family:sans-serif;font-size:13px">
      <b style="color:#38bdf8">🏭 Central Bio-Medical Waste Facility (CBWTF)</b><br>
      High-Temp Incinerator & Autoclave Unit<br>
      <span style="color:#34d399">● Operational & Connected</span>
    </div>
  `);

  bins.forEach(b => updateBinMarker(b));

  const truckIcon = L.divIcon({
    className: "truck-pin",
    html: `🚚`,
    iconSize: [32, 32],
    iconAnchor: [16, 16]
  });
  truckMarker = L.marker(DEPOT_COORDS, { icon: truckIcon }).addTo(leafletMap);
  truckMarker.bindPopup(`
    <div style="font-family:sans-serif;font-size:13px">
      <b style="color:#38bdf8">🚚 Waste Collection Transit Truck</b><br>
      Vehicle ID: <b>TN-01-MW-429</b><br>
      Driver: M. Iqbal | GPS Active<br>
      <span style="color:#fbbf24">● En Route - Optimised Path</span>
    </div>
  `);

  updateMapRoute();
  startTruckMovement();
}

function updateBinMarker(b) {
  if (!leafletMap) return;
  const thr = +$("#thr").value;
  const isCritical = b.fill >= thr;
  const pinHtml = `<div class="custom-pin ${isCritical ? 'pulse-marker' : ''}" style="background:${CC[b.cat]};color:#000">${b.id}</div>`;

  const pinIcon = L.divIcon({
    className: "custom-div-icon",
    html: pinHtml,
    iconSize: [28, 28],
    iconAnchor: [14, 14]
  });

  if (binMarkers[b.id]) {
    binMarkers[b.id].setIcon(pinIcon);
  } else {
    const marker = L.marker([b.lat, b.lng], { icon: pinIcon }).addTo(leafletMap);
    marker.on("click", () => inspectWasteLocation(b));
    binMarkers[b.id] = marker;
  }

  binMarkers[b.id].bindPopup(`
    <div style="font-family:sans-serif;font-size:13px;min-width:190px">
      <h4 style="margin:0 0 6px;color:${CC[b.cat]}">🗑️ Bin ${b.id}: ${cap(b.cat)} Waste</h4>
      <b>Location:</b> ${b.ward}<br>
      <b>Fill Level:</b> <b style="color:${isCritical ? '#f43f5e' : '#34d399'}">${Math.round(b.fill)}%</b> (${b.weight.toFixed(1)} kg)<br>
      <b>Risk:</b> ${risk(b)[0]}<br>
      <b>ETA to Full:</b> ${eta(b)}<br>
      <b>GPS:</b> <code>${b.lat.toFixed(4)}, ${b.lng.toFixed(4)}</code>
    </div>
  `);
}

function inspectWasteLocation(b) {
  $("#wasteLocInfo").innerHTML = `
    <b>Bin ${b.id} [${badge(b.cat)}]</b> located at <b style="color:#fff">${b.ward}</b>.<br>
    Coordinates: <code>${b.lat.toFixed(5)}, ${b.lng.toFixed(5)}</code> | Weight: <b>${b.weight.toFixed(1)} kg</b> | Fill: <b style="color:${b.fill>=80?'#f43f5e':'#34d399'}">${Math.round(b.fill)}%</b> (${risk(b)[0]}).
  `;
}

function updateMapRoute() {
  if (!leafletMap) return;
  const thr = +$("#thr").value;
  const stops = bins.filter(b => b.fill >= thr);
  const p = stops.length ? calculateRoute(stops) : [{ lat: DEPOT_COORDS[0], lng: DEPOT_COORDS[1] }, { lat: DEPOT_COORDS[0], lng: DEPOT_COORDS[1] }];

  const latlngs = p.map(pt => [pt.lat, pt.lng]);

  if (routePolyline) {
    routePolyline.setLatLngs(latlngs);
  } else {
    routePolyline = L.polyline(latlngs, {
      color: "#06b6d4",
      weight: 4,
      dashArray: "8, 6",
      opacity: 0.9
    }).addTo(leafletMap);
  }

  truckPath = latlngs;
  truckStep = 0;

  const naiveDist = bins.length * 420;
  const optDist = Math.round(len(p) * 111000);
  const pct = Math.max(10, Math.min(65, Math.round((1 - optDist / naiveDist) * 100)));

  $("#rs").innerHTML = stops.length ?
    `<b>${stops.length}</b> full bins to collect, <b>${bins.length - stops.length}</b> empty stops avoided. Dynamic GPS Route: <b style="color:#06b6d4">${optDist} m</b> vs <b>${naiveDist} m</b> naive run (<b style="color:#10b981">${pct}% fuel and distance saved</b>).` :
    "All bins are currently below threshold. Waste transit truck standing by at Central Facility.";
}

function startTruckMovement() {
  setInterval(() => {
    if (!truckMarker || !truckPath || truckPath.length < 2) return;
    truckStep = (truckStep + 1) % truckPath.length;
    const target = truckPath[truckStep];
    truckMarker.setLatLng(target);

    const isDepot = target[0] === DEPOT_COORDS[0] && target[1] === DEPOT_COORDS[1];
    $("#truckInfo").innerHTML = isDepot ?
      `🚚 <b style="color:#38bdf8">Waste Truck TN-01-MW-429:</b> At Central Treatment Facility. Offloading collected biomedical waste bags for incineration.` :
      `🚚 <b style="color:#38bdf8">Waste Truck TN-01-MW-429:</b> Collecting waste at GPS <code>${target[0].toFixed(4)}, ${target[1].toFixed(4)}</code>. Speed: 22 km/h. Fuel optimization active.`;
  }, 4000);
}

$("#applyGKey").onclick = () => {
  const key = $("#gKeyInput").value.trim();
  if (!key) { alert("Please enter a valid Google Maps API Key."); return; }
  const script = document.createElement("script");
  script.src = `https://maps.googleapis.com/maps/api/js?key=${key}&callback=onGoogleMapsLoaded`;
  script.async = true;
  script.defer = true;
  document.head.appendChild(script);
  alert("Loading official Google Maps API with your Key...");
};

window.onGoogleMapsLoaded = () => {
  const container = document.getElementById("mapContainer");
  container.innerHTML = "";
  const gMap = new google.maps.Map(container, {
    center: { lat: CENTER_LAT, lng: CENTER_LNG },
    zoom: 16,
    styles: [
      { elementType: "geometry", stylers: [{ color: "#242f3e" }] },
      { elementType: "labels.text.stroke", stylers: [{ color: "#242f3e" }] },
      { elementType: "labels.text.fill", stylers: [{ color: "#746855" }] }
    ]
  });

  new google.maps.Marker({ position: { lat: DEPOT_COORDS[0], lng: DEPOT_COORDS[1] }, map: gMap, title: "Central Treatment Facility" });
  bins.forEach(b => {
    new google.maps.Marker({ position: { lat: b.lat, lng: b.lng }, map: gMap, title: `Bin ${b.id} (${b.ward})` });
  });
  alert("Official Google Maps (Dark Mode) initialized successfully!");
};

$("#recenterBtn").onclick = () => { if (leafletMap) leafletMap.setView([CENTER_LAT, CENTER_LNG], 16); };

$("#bagTrackerSelect").onchange = e => {
  const bagId = e.target.value;
  if (!bagId) return;
  const bag = bags.find(b => b.id === bagId);
  if (!bag) return;

  const binMatch = bins.find(b => b.ward.includes(bag.ward) || bag.ward.includes(b.ward)) || bins[0];

  if (bag.stage === 0) {
    if (leafletMap) leafletMap.setView([binMatch.lat, binMatch.lng], 18);
    $("#wasteLocInfo").innerHTML = `📍 <b>${bag.id}</b> is located in <b style="color:#fff">${bag.ward}</b> (${badge(bag.cat)} - ${bag.kg} kg). Awaiting pickup.`;
  } else if (bag.stage === 1) {
    if (truckMarker && leafletMap) leafletMap.setView(truckMarker.getLatLng(), 18);
    $("#wasteLocInfo").innerHTML = `🚚 <b>${bag.id}</b> is <b style="color:#fbbf24">In-Transit</b> on Waste Truck TN-01-MW-429 en route to Treatment Facility.`;
  } else {
    if (leafletMap) leafletMap.setView(DEPOT_COORDS, 18);
    $("#wasteLocInfo").innerHTML = `🏭 <b>${bag.id}</b> has reached <b style="color:#34d399">Central Treatment Facility</b>. Status: ${STAGES[bag.stage]}.`;
  }
};

function binRows(list) {
  return "<tr><th>Bin</th><th>Ward</th><th>Type</th><th>Fill</th><th>Full in</th><th>Risk</th></tr>" + list.map(b => {
    const r = risk(b);
    return `<tr><td><b>${b.id}</b></td><td>${b.ward}</td><td>${badge(b.cat)}</td><td><span class="bar ${r[1]}"><span style="width:${b.fill}%"></span></span>${Math.round(b.fill)}%</td><td>${eta(b)}</td><td>${r[2]} ${r[0]}</td></tr>`;
  }).join("");
}

function drawDash() {
  const thr = +$("#thr").value, full = bins.filter(b => b.fill >= thr).length;
  const inc = checks.filter(c => !c.ok).length;
  $("#kpi").innerHTML = [
    ["Bins Ready for Pickup", full + " of " + bins.length],
    ["Bags Tracked via GPS & QR", bags.length],
    ["Mis-segregation Incidents", inc],
    ["Cryptographic Ledger", brokenAt < 0 ? "✓ Intact (SHA-256)" : "✕ Broken at #" + brokenAt]
  ].map(k => `<div class="card kpi"><span>${k[0]}</span><b>${k[1]}</b></div>`).join("");
  $("#top").innerHTML = binRows([...bins].sort((a, b) => b.fill - a.fill).slice(0, 5));
  $("#alerts").innerHTML = alerts.length ? alerts.slice(0, 7).map(a => `<div class="al ${a.l}">${a.m}</div>`).join("") : "No alerts yet. System operating normally.";
}

function drawChain() {
  $("#bt").innerHTML = "<tr><th>Bag</th><th>Ward</th><th>Type</th><th>kg</th><th>Status</th><th>Action</th></tr>" + bags.map(b => `<tr><td><b>${b.id}</b></td><td>${b.ward}</td><td>${badge(b.cat)}</td><td>${b.kg}</td><td><span style="color:#38bdf8">${STAGES[b.stage]}</span></td><td>${b.stage < 3 ? `<button class="s" data-b="${b.id}">Scan: ${STAGES[b.stage + 1]}</button>` : "<span style='color:#34d399'>Completed</span>"}</td></tr>`).join("");
  $("#ct").innerHTML = "<tr><th>#</th><th>Time</th><th>Event</th><th>Bag</th><th>By</th><th>Detail</th><th>Hash</th></tr>" + [...chain].reverse().map(e => `<tr class="${e.i === brokenAt ? "brk" : ""}"><td>${e.i}</td><td>${e.ts}</td><td><b>${e.type}</b></td><td>${e.bag}</td><td>${e.user}</td><td>${e.note}</td><td><code>${e.hash.slice(0, 10)}</code></td></tr>`).join("");
  $("#bagTrackerSelect").innerHTML = `<option value="">-- Choose Bag ID to Locate --</option>` + bags.map(b => `<option value="${b.id}">${b.id} (${b.ward} - ${cap(b.cat)} - ${STAGES[b.stage]})</option>`).join("");
}

function drawAI() {
  $("#chk").innerHTML = checks.length ? "<tr><th>Time</th><th>Ward</th><th>Item</th><th>Bin</th><th>Result</th></tr>" + checks.slice(0, 8).map(c => `<tr><td>${c.ts}</td><td>${c.ward}</td><td>${c.item}</td><td>${badge(c.bin)}</td><td><span style="color:${c.ok?'#34d399':'#fb7185'}">${c.ok ? "✓ Correct" : "✕ Wrong bin"} (${c.conf}%)</span></td></tr>`).join("") : "<tr><td>No checks performed yet.</td></tr>";
}

function drawRep() {
  const now = new Date(), inc = checks.filter(c => !c.ok).length;
  $("#rh").textContent = "Apollo-Gleneagles Healthcare Campus, " + now.toLocaleString("en", { month: "long", year: "numeric" });
  let tk = 0, tb = 0;
  $("#rt").innerHTML = "<tr><th>Category</th><th>Bags</th><th>Weight (kg)</th><th>Disposed</th></tr>" + CATS.map(c => {
    const l = bags.filter(b => b.cat === c), k = l.reduce((s, b) => s + b.kg, 0);
    tk += k; tb += l.length;
    return `<tr><td>${badge(c)}</td><td>${l.length}</td><td>${k.toFixed(1)}</td><td>${l.filter(b => b.stage === 3).length}</td></tr>`;
  }).join("") + `<tr><th>Total</th><th>${tb}</th><th>${tk.toFixed(1)}</th><th>${bags.filter(b => b.stage === 3).length}</th></tr>`;
  $("#rf").innerHTML = `Mis-segregation incidents recorded: <b style="color:#fb7185">${inc}</b> of ${checks.length} checks. Cryptographic chain status: <b>${brokenAt < 0 ? "<span style='color:#34d399'>Verified Authentic (0 alterations)</span>" : "<span style='color:#fb7185'>BROKEN at event #" + brokenAt + "</span>"}</b>.`;
}

const drawLive = () => {
  drawDash();
  $("#tv").textContent = $("#thr").value;
  $("#bn").innerHTML = binRows(bins);
  drawRep();
  bins.forEach(b => updateBinMarker(b));
  updateMapRoute();
};

async function newBag(ward, cat, kg, stage) {
  const id = "BG-" + (1001 + bags.length); const b = { id, ward, cat, kg: +kg, stage: 0 }; bags.push(b);
  await addEvent(STAGES[0], id, USERS[0], ward + ", " + kg + " kg, " + cat + " bag");
  for (let s = 1; s <= stage; s++) { b.stage = s; await addEvent(STAGES[s], id, USERS[s], "Scanned"); }
}

function fill(sel, arr, f) { $(sel).innerHTML = arr.map(f).join(""); }

/* ================= BILINGUAL ASSISTANT AI LOGIC (VOICE & TEXT) ================= */
let chatLang = 'en'; // 'en' or 'ta'
let voiceActive = true;
let isListening = false;

const CHIPS_DATA = {
  en: [
    "💉 Where do needles go?",
    "🗑️ Which bin is full right now?",
    "🧤 What bin for gloves & IV tubes?",
    "🔒 How does bag tracking work?",
    "🚚 How much fuel does routing save?"
  ],
  ta: [
    "💉 ஊசி (Needle) எந்த பின்-ல போடணும்?",
    "🗑️ எந்த பின் இப்போ ரொம்பிடுச்சு?",
    "🧤 கையுறை (Gloves) எந்த பின்-ல போடணும்?",
    "🔒 பேக் டிராக்கிங் எப்படி வேலை செய்யுது?",
    "🚚 வாகன ரூட் எப்படி எரிபொருள் மிச்சப்படுத்துது?"
  ]
};

function renderChips() {
  const container = $("#chatChips");
  container.innerHTML = CHIPS_DATA[chatLang].map(q => `<div class="chip" onclick="handleChipClick('${q}')">${q}</div>`).join("");
}

function handleChipClick(qText) {
  $("#chatInputBox").value = qText;
  sendChatMessage();
}

// Speak response via browser SpeechSynthesis
function speakAssistantResponse(text, lang) {
  if (!voiceActive || !window.speechSynthesis) return;
  window.speechSynthesis.cancel(); // Stop any previous speech
  const utter = new SpeechSynthesisUtterance(text);
  utter.rate = 1.0;
  utter.pitch = 1.0;
  utter.lang = (lang === 'ta' || chatLang === 'ta') ? 'ta-IN' : 'en-US';
  
  // Try to find matching voice
  const voices = window.speechSynthesis.getVoices();
  const matched = voices.find(v => v.lang.startsWith((lang === 'ta' || chatLang === 'ta') ? 'ta' : 'en'));
  if (matched) utter.voice = matched;
  window.speechSynthesis.speak(utter);
}

// Assistant AI Response Generator (Understands English, Tamil & Tanglish)
function generateAssistantAnswer(userQuery) {
  const q = userQuery.toLowerCase();
  const isTamil = chatLang === 'ta' || /[அ-ஹ]/.test(userQuery) || q.includes('enga') || q.includes('podanum') || q.includes('eppadi');

  // Find live fullest bin for real-time state answers
  const sortedBins = [...bins].sort((a,b) => b.fill - a.fill);
  const topBin = sortedBins[0];
  const fullCount = bins.filter(b => b.fill >= +$("#thr").value).length;

  // 1. Needles / Sharps
  if (q.includes("needle") || q.includes("syringe") || q.includes("scalpel") || q.includes("blade") || q.includes("ஊசி") || q.includes("பிளேடு")) {
    if (isTamil) {
      return "பயன்படுத்திய ஊசிகள் (Needles), சிரிஞ்சுகள் மற்றும் கூர்மையான பிளேடுகள் **White (Sharps) Container**-ல் தான் போட வேண்டும். இவற்றை மஞ்சள் அல்லது சிவப்பு பைகளில் ஒருபோதும் போடக்கூடாது, அது சுகாதார பணியாளர்களுக்கு தொற்று ஏற்படுத்தும்!";
    }
    return "Used needles, syringes, and scalpel blades MUST go into the **White Puncture-Proof Sharps Container**. Never discard sharps into yellow or red bags to prevent needle-stick injury!";
  }

  // 2. Gloves / IV Tubes / Plastic
  if (q.includes("glove") || q.includes("tubing") || q.includes("plastic") || q.includes("catheter") || q.includes("கையுறை") || q.includes("டியூப்") || q.includes("பிளாஸ்டிக்")) {
    if (isTamil) {
      return "பயன்படுத்திய கையுறைகள் (Used Gloves), IV டியூப்கள் மற்றும் கதீட்டர்கள் போன்ற அசுத்தமான பிளாஸ்டிக் கழிவுகள் **Red Bin**-னில் போட வேண்டும். இவை மறுசுழற்சிக்கு (Autoclave & Recycling) அனுப்பப்படும்.";
    }
    return "Used gloves, IV tubing, catheters, and contaminated plastic waste belong in the **Red Bin**. These items are sterilized via autoclaving and sent for authorized recycling.";
  }

  // 3. Dressings / Cotton / Anatomical / Expired medicine
  if (q.includes("dressing") || q.includes("cotton") || q.includes("blood") || q.includes("medicine") || q.includes("மருந்து") || q.includes("துணி") || q.includes("ரத்தம்")) {
    if (isTamil) {
      return "ரத்தம் தோய்ந்த துணிகள் (Soiled dressings), மனித உடல் கழிவுகள் மற்றும் காலாவதியான மருந்துகள் **Yellow Bin**-னில் போட வேண்டும். இவை அதிக வெப்பநிலைக் கொண்ட Incinerator (எரிப்பான்)-ல் அழிக்கப்படும்.";
    }
    return "Soiled dressings, cotton swabs with blood, anatomical waste, and expired medications must go into the **Yellow Bin** for high-temperature incineration.";
  }

  // 4. Glass vials / Ampoules
  if (q.includes("glass") || q.includes("vial") || q.includes("ampoule") || q.includes("implant") || q.includes("கண்ணாடி") || q.includes("குப்பி")) {
    if (isTamil) {
      return "உடைந்த கண்ணாடி மருந்துக் குப்பிகள் (Glass Vials), ஆம்பூல்கள் மற்றும் மெட்டாலிக் இம்ப்ளான்ட்ஸ் **Blue Cardboard Box / Bin**-னில் போட வேண்டும்.";
    }
    return "Broken glass vials, medicine ampoules, and metallic orthopedic implants belong in the **Blue Cardboard / Blue Bin** for disinfection.";
  }

  // 5. Fullest bin right now (Live IoT status)
  if (q.includes("full") || q.includes("status") || q.includes("ரொம்பி") || q.includes("எந்த பின்") || q.includes("which bin")) {
    if (isTamil) {
      return `தற்போது **${topBin.ward}**-ல் உள்ள **Bin ${topBin.id} (${cap(topBin.cat)}) ${Math.round(topBin.fill)}%** ரொம்பிவிட்டது! மொத்தம் **${fullCount} பின்கள்** சேகரிக்கத் தயாராக உள்ளன. கழிவு வண்டி TN-01-MW-429 அங்கே விரைந்து கொண்டிருக்கிறது!`;
    }
    return `Right now, **Bin ${topBin.id} (${cap(topBin.cat)})** in **${topBin.ward}** is at **${Math.round(topBin.fill)}% capacity**! There are currently **${fullCount} bins** ready for collection. Waste Truck TN-01-MW-429 is en route.`;
  }

  // 6. Bag tracking / SHA-256 Ledger
  if (q.includes("tracking") || q.includes("hash") || q.includes("tamper") || q.includes("blockchain") || q.includes("டிராக்கிங்") || q.includes("ஹாஷ்")) {
    if (isTamil) {
      return "MediTrace AI-ல் ஒவ்வொரு கழிவுப் பையும் QR குறியீடு மற்றும் **SHA-256 Cryptographic Hash** மூலம் பாதுகாக்கப்படுகிறது. வார்டில் இருந்து எரிப்பான் வரை 4 நிலைகளில் ஸ்கேன் செய்யப்படுகிறது. யாராவது எடையை மாற்றினால் 'Tampering detected' என்று கணினி உடனே கண்டறிந்துவிடும்!";
    }
    return "MediTrace AI tracks every waste bag across 4 lifecycle stages with QR codes and a **SHA-256 Cryptographic Hash Chain**. Any retroactive weight modification breaks downstream hashes, providing indisputable tamper-evident audit proof for the Pollution Control Board!";
  }

  // 7. Route & Fuel savings
  if (q.includes("route") || q.includes("fuel") || q.includes("truck") || q.includes("ரூட்") || q.includes("வாகனம்") || q.includes("வண்டி") || q.includes("எரிபொருள்")) {
    if (isTamil) {
      return "எங்களின் **2-Opt Travelling Salesperson Algorithm** காலியான பின்களைத் தவிர்த்து, 80%-க்கு மேல் ரொம்பிய பின்களை மட்டும் இணைத்து குறுகிய பாதையை திட்டமிடுகிறது. இதனால் **40% முதல் 60% வரை எரிபொருளும் பயண தூரமும் மிச்சமாகிறது**!";
    }
    return "Our dynamic **2-Opt Route Optimizer** filters only bins at or above the pickup threshold (80%), calculating the shortest path. This avoids unnecessary empty stops and saves **40% to 60% in collection distance and fuel**!";
  }

  // General Fallback
  if (isTamil) {
    return "வணக்கம்! நான் உங்கள் Assistant AI. மருத்துவ கழிவுகளை எந்த கலர் பின்-னில் போட வேண்டும், எந்த பின் ரொம்பிவிட்டது, கழிவுப் பை எங்கே இருக்கிறது என்று தமிழில் அல்லது English-ல் என்னிடம் கேட்கலாம்!";
  }
  return "Hello! I am Assistant AI. You can ask me which bin a medical item belongs to, check real-time IoT bin levels, inspect the live GPS transit truck, or ask about our SHA-256 audit ledger in English or Tamil!";
}

function appendChatMessage(sender, text, isTamilResponse = false) {
  const container = $("#chatMessages");
  const msgDiv = document.createElement("div");
  msgDiv.className = `msg ${sender}`;
  
  if (sender === "bot") {
    const langToSpeak = isTamilResponse ? 'ta' : 'en';
    msgDiv.innerHTML = `
      <div>${text}</div>
      <button class="msg-speak-btn" onclick="speakAssistantResponse(\`${text.replace(/[`*]/g, '')}\`, '${langToSpeak}')">
        🔊 ${isTamilResponse ? 'கேள் (Listen)' : 'Listen'}
      </button>
    `;
    if (voiceActive) {
      speakAssistantResponse(text.replace(/[*_`]/g, ''), langToSpeak);
    }
  } else {
    msgDiv.textContent = text;
  }
  
  container.appendChild(msgDiv);
  container.scrollTop = container.scrollHeight;
}

// Google Gemini AI Tool Integration (Deep Question Analysis)
async function callGeminiApi(userQuery, isTamil) {
  const apiKey = localStorage.getItem("meditrace_gemini_api_key") || "";
  if (!apiKey) return null;

  const sortedBins = [...bins].sort((a,b) => b.fill - a.fill);
  const topBin = sortedBins[0];
  const fullCount = bins.filter(b => b.fill >= +$("#thr").value).length;

  const contextData = `
Hospital Real-Time Telemetry:
- Fullest Bin: Bin ${topBin.id} (${topBin.ward}) at ${Math.round(topBin.fill)}% capacity. Category: ${topBin.cat}.
- Total Bins ready for collection: ${fullCount} bins.
- Waste Collection Truck TN-01-MW-429 active on 2-Opt optimized path.
- Biomedical Waste Rules 2016 categories:
  * Yellow: Human anatomical, blood dressings, expired medicine (Incineration).
  * Red: Contaminated plastic, gloves, IV tubing, catheter (Autoclave & Recycling).
  * White: Sharps, needles, syringes, scalpel blades (Puncture-proof, shredding).
  * Blue: Glass vials, ampoules, orthopedic metallic implants (Disinfection/Autoclave).
  * Security: SHA-256 tamper-evident hash chain tracking across 4 stages.
`;

  const systemPrompt = `You are "Assistant AI", an expert Senior Biomedical Waste Management & Infection Control Specialist inside MediTrace AI.
Your job: Analyze the user's question deeply and give an accurate, highly practical, and compliant solution.
LANGUAGE REQUIREMENT:
- If the question or context is in Tamil (தமிழ்) or Tanglish, answer in clear, natural, professional Tamil (with medical/technical terms in English brackets).
- If the question is in English, answer in fluent, concise English.
Format your response with bold headings and clean bullet points.`;

  const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=${apiKey}`;
  const resp = await fetch(url, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      contents: [{
        role: "user",
        parts: [{ text: `${systemPrompt}\n\nContext:\n${contextData}\n\nUser Question:\n${userQuery}` }]
      }],
      generationConfig: { temperature: 0.25, maxOutputTokens: 800 }
    })
  });

  if (!resp.ok) {
    const errData = await resp.json().catch(() => ({}));
    throw new Error(errData.error?.message || `HTTP ${resp.status}`);
  }

  const data = await resp.json();
  const resText = data.candidates?.[0]?.content?.parts?.[0]?.text;
  if (!resText) throw new Error("Empty candidate response");
  return resText;
}

async function sendChatMessage() {
  const input = $("#chatInputBox");
  const text = input.value.trim();
  if (!text) return;
  
  appendChatMessage("user", text);
  input.value = "";
  
  const isTa = chatLang === 'ta' || /[அ-ஹ]/.test(text) || text.toLowerCase().includes('enga') || text.toLowerCase().includes('podanum') || text.toLowerCase().includes('eppadi');
  
  // Show thinking indicator
  const thinkingText = isTa ? "🤖 AI உங்கள் கேள்வியை தீவிரமாக ஆராய்கிறது..." : "🤖 Assistant AI is deeply analyzing your question...";
  const container = $("#chatMessages");
  const thinkingDiv = document.createElement("div");
  thinkingDiv.className = "msg bot";
  thinkingDiv.id = "assistantThinking";
  thinkingDiv.innerHTML = `<span style="display:inline-flex;align-items:center;gap:6px;color:#38bdf8"><span>⏳</span> <i>${thinkingText}</i></span>`;
  container.appendChild(thinkingDiv);
  container.scrollTop = container.scrollHeight;

  try {
    let finalAnswer = "";
    const apiKey = localStorage.getItem("meditrace_gemini_api_key") || "";
    
    if (apiKey) {
      try {
        finalAnswer = await callGeminiApi(text, isTa);
      } catch (apiErr) {
        console.warn("API Error, falling back to internal expert AI:", apiErr);
        finalAnswer = generateAssistantAnswer(text) + (isTa ? "\n\n*(குறிப்பு: ஆன்லைன் API இணைப்பு கிடைக்காததால், உள்ளமைக்கப்பட்ட மருத்துவ நிபுணர் AI மூலம் பதில் வழங்கப்பட்டுள்ளது.)*" : "\n\n*(Note: Instant response provided by internal biomedical expert engine.)*");
      }
    } else {
      finalAnswer = generateAssistantAnswer(text);
    }
    
    // Remove thinking indicator
    const el = document.getElementById("assistantThinking");
    if (el) el.remove();
    
    appendChatMessage("bot", finalAnswer, isTa);
  } catch (err) {
    console.error("Chat error:", err);
    const el = document.getElementById("assistantThinking");
    if (el) el.remove();
    const fallback = generateAssistantAnswer(text);
    appendChatMessage("bot", fallback, isTa);
  }
}

// Voice Recognition (Speech-to-Text)
function initSpeechRecognition() {
  const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
  if (!SpeechRecognition) {
    alert("Speech recognition is not supported in this browser. Please use Google Chrome or Microsoft Edge.");
    return;
  }
  
  const recognition = new SpeechRecognition();
  recognition.continuous = false;
  recognition.interimResults = false;
  recognition.lang = chatLang === 'ta' ? 'ta-IN' : 'en-US';
  
  recognition.onstart = () => {
    isListening = true;
    $("#chatMicBtn").classList.add("listening");
    $("#chatInputBox").placeholder = chatLang === 'ta' ? "பேசுங்கள்... கேட்கிறது (Tamil)..." : "Listening... speak now (English)...";
  };
  
  recognition.onresult = e => {
    const transcript = e.results[0][0].transcript;
    $("#chatInputBox").value = transcript;
    sendChatMessage();
  };
  
  recognition.onerror = e => {
    console.warn("Speech error:", e.error);
    isListening = false;
    $("#chatMicBtn").classList.remove("listening");
    $("#chatInputBox").placeholder = chatLang === 'ta' ? "Ask in English or தமிழில் கேளுங்கள்..." : "Ask in English or தமிழில் கேளுங்கள்...";
  };
  
  recognition.onend = () => {
    isListening = false;
    $("#chatMicBtn").classList.remove("listening");
    $("#chatInputBox").placeholder = chatLang === 'ta' ? "Ask in English or தமிழில் கேளுங்கள்..." : "Ask in English or தமிழில் கேளுங்கள்...";
  };
  
  recognition.start();
}

/* ================= INITIALIZATION & EVENT LISTENERS ================= */
function init() {
  fill("#cw", WARDS, w => `<option>${w}</option>`);
  fill("#bw", WARDS, w => `<option>${w}</option>`);
  fill("#it", ITEMS, (x, i) => `<option value="${i}">${x[0]}</option>`);
  fill("#cb", CATS, c => `<option value="${c}">${cap(c)}</option>`);
  fill("#bc", CATS, c => `<option value="${c}">${cap(c)}</option>`);

  document.querySelectorAll("#nav button").forEach(b => b.onclick = () => {
    document.querySelectorAll("#nav button, main>section").forEach(e => e.classList.remove("on"));
    b.classList.add("on"); $("#" + b.dataset.t).classList.add("on");
    if (b.dataset.t === "mapview") {
      setTimeout(() => { if (leafletMap) leafletMap.invalidateSize(); else initInteractiveMap(); }, 200);
    }
  });

  $("#thr").oninput = drawLive;

  $("#run").onclick = async () => {
    const it = ITEMS[+$("#it").value], bin = $("#cb").value, ward = $("#cw").value;
    const conf = Math.round(84 + Math.random() * 14), ok = it[1] === bin;
    checks.unshift({ ts: new Date().toTimeString().slice(0, 8), ward, item: it[0], bin, ok, conf });
    $("#out").innerHTML = ok ?
      `<div class="res ok">✓ Correct Bin. ${it[0]} verified for ${it[1]} bin (${conf}% confidence).</div>` :
      `<div class="res no">✕ Critical Mis-Segregation! ${it[0]} belongs in the ${it[1]} bin, NOT ${bin} bin (${conf}% confidence). Re-route before lid lock.</div>`;
    if (!ok) {
      note(`Mis-segregation in ${ward}: ${it[0]} placed in ${bin} bin`, "bad");
      await addEvent("Mis-segregation", "-", USERS[0], it[0] + " in " + bin + " bin, " + ward);
    }
    drawAI(); drawLive(); drawChain();
  };

  $("#mk").onclick = async () => {
    await newBag($("#bw").value, $("#bc").value, Math.max(0.1, +$("#bk").value || 1), 0);
    drawChain(); drawLive();
  };

  $("#bt").onclick = async e => {
    const id = e.target.dataset.b; if (!id) return;
    const b = bags.find(x => x.id === id);
    b.stage++;
    await addEvent(STAGES[b.stage], id, USERS[b.stage], "Scanned");
    drawChain(); drawLive();
  };

  $("#ver").onclick = async () => {
    brokenAt = await verify();
    const v = $("#vs");
    v.className = "res " + (brokenAt < 0 ? "ok" : "no");
    v.textContent = brokenAt < 0 ? `✓ Chain intact: all ${chain.length} events match their SHA-256 hashes.` : `✕ Tampering detected! Event #${brokenAt} altered. Downstream chain untrusted.`;
    if (brokenAt >= 0) note("Audit log failed verification at event #" + brokenAt, "bad");
    drawChain(); drawLive();
  };

  $("#tam").onclick = () => {
    const e = chain[Math.min(3, chain.length - 1)];
    if (e._o === undefined) e._o = e.note;
    e.note = "Weight tampered from 2.5 kg to 0.4 kg";
    $("#vs").className = "res no";
    $("#vs").textContent = `Record #${e.i} note was forged directly in DB. Click 'Verify SHA-256 Chain' to detect breakage.`;
    drawChain();
  };

  $("#res").onclick = () => {
    const e = chain[Math.min(3, chain.length - 1)];
    if (e._o !== undefined) { e.note = e._o; delete e._o; }
    brokenAt = -1;
    $("#vs").className = "res ok";
    $("#vs").textContent = "Original record restored. Click verify to confirm.";
    drawChain(); drawLive();
  };

  $("#col").onclick = async () => {
    const thr = +$("#thr").value, s = bins.filter(b => b.fill >= thr);
    if (!s.length) return;
    s.forEach(b => { b.fill = 10; b.ov = 0; b.weight = 1.2; });
    note("Waste Transit Truck collected " + s.length + " bins", "");
    await addEvent("Bins emptied", s.map(b => b.id).join(" "), USERS[1], "Route completed & delivered to CBWTF");
    drawChain(); drawLive();
  };

  // Assistant AI Widget Events
  $("#chatTriggerBtn").onclick = () => {
    const w = $("#chatWidget");
    const isShowing = w.style.display === "flex";
    w.style.display = isShowing ? "none" : "flex";
    if (!isShowing && !$("#chatMessages").children.length) {
      appendChatMessage("bot", "Hello! I am **Assistant AI**. Ask me about hospital waste segregation, live bin fill levels, bag tracking or GPS routes in **English** or **தமிழ்**!", false);
    }
  };

  $("#btnCloseChat").onclick = () => { $("#chatWidget").style.display = "none"; };

  $("#btnLangEn").onclick = () => {
    chatLang = 'en';
    $("#btnLangEn").classList.add("active");
    $("#btnLangTa").classList.remove("active");
    renderChips();
    appendChatMessage("bot", "Switched to **English**. How can I assist you with biomedical waste tracking?", false);
  };

  $("#btnLangTa").onclick = () => {
    chatLang = 'ta';
    $("#btnLangTa").classList.add("active");
    $("#btnLangEn").classList.remove("active");
    renderChips();
    appendChatMessage("bot", "வணக்கம்! நான் உங்கள் **Assistant AI**. மருத்துவக் கழிவுகளைப் பிரிப்பது அல்லது ட்ராக்கிங் பற்றி நீங்கள் தமிழில் கேட்கலாம்!", true);
  };

  $("#btnVoiceToggle").onclick = () => {
    voiceActive = !voiceActive;
    $("#btnVoiceToggle").classList.toggle("on", voiceActive);
    $("#btnVoiceToggle").textContent = voiceActive ? "🔊" : "🔇";
    if (!voiceActive && window.speechSynthesis) window.speechSynthesis.cancel();
  };

  $("#chatSendBtn").onclick = sendChatMessage;
  $("#chatInputBox").onkeydown = e => { if (e.key === "Enter") sendChatMessage(); };
  $("#chatMicBtn").onclick = initSpeechRecognition;

  // Google Gemini AI Tool Event Listeners
  const savedKey = localStorage.getItem("meditrace_gemini_api_key") || "";
  if (savedKey) {
    $("#geminiApiKeyInput").value = savedKey;
    $("#apiStatusBadge").textContent = "● Gemini AI Connected";
    $("#apiStatusBadge").style.color = "#34d399";
  }

  $("#btnToggleApiKey").onclick = () => {
    const bar = $("#chatApiSettings");
    bar.style.display = bar.style.display === "none" ? "block" : "none";
  };

  $("#saveApiKeyBtn").onclick = () => {
    const val = $("#geminiApiKeyInput").value.trim();
    if (!val) {
      alert("Please enter a valid Gemini API Key.");
      return;
    }
    localStorage.setItem("meditrace_gemini_api_key", val);
    $("#apiStatusBadge").textContent = "● Gemini AI Connected";
    $("#apiStatusBadge").style.color = "#34d399";
    $("#chatApiSettings").style.display = "none";
    appendChatMessage("bot", "⚡ **Google Gemini AI Tool Connected!** Every question will now be deeply analyzed with Google's advanced LLM in English & Tamil.", false);
  };

  $("#clearApiKeyBtn").onclick = () => {
    localStorage.removeItem("meditrace_gemini_api_key");
    $("#geminiApiKeyInput").value = "";
    $("#apiStatusBadge").textContent = "● Auto-Analyzer Active";
    $("#apiStatusBadge").style.color = "#38bdf8";
    alert("API key removed. Running on built-in expert AI engine.");
  };

  renderChips();

  (async () => {
    for (let i = 0; i < 6; i++) await newBag(WARDS[i % 5], CATS[i % 4], (1.4 + i * 0.8).toFixed(1), i % 4);
    note("MediTrace Dark Mode GPS Telemetry & Assistant AI online.", "");
    drawChain(); drawAI(); drawLive();
    setTimeout(initInteractiveMap, 500);
  })();

  setInterval(() => {
    bins.forEach(b => {
      b.fill = Math.min(100, b.fill + b.rate * (0.4 + Math.random() * 0.6));
      b.weight = (b.fill * 0.08);
      if (b.fill >= 100 && !b.ov) {
        b.ov = 1;
        note(`Overflow Alert: Bin ${b.id} at ${b.ward} is 100% full!`, "bad");
      }
    });
    drawLive();
  }, 3000);
}

init();
</script>
</body>
</html>

