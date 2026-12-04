[Control de Finanzas Personales.html](https://github.com/user-attachments/files/35892441/Control.de.Finanzas.Personales.html)

<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Control de Finanzas Personales</title>
<style>
  :root {
    --bg: #0f1117;
    --surface: #1a1d27;
    --surface2: #22263a;
    --border: #2e3350;
    --accent: #6c63ff;
    --accent2: #4fc3f7;
    --danger: #ef5350;
    --success: #66bb6a;
    --warning: #ffa726;
    --text: #e8eaf6;
    --muted: #8c90b0;
    --radius: 12px;
    --font: 'Segoe UI', system-ui, sans-serif;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { background: var(--bg); color: var(--text); font-family: var(--font); min-height: 100vh; }
  @media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>

<!-- Header -->
<style>
  .header { background: var(--surface); border-bottom: 1px solid var(--border); padding: 14px 20px; display: flex; align-items: center; justify-content: space-between; gap: 10px; position: sticky; top: 0; z-index: 100; flex-wrap: wrap; }
  .header h1 { font-size: 1.1rem; font-weight: 700; letter-spacing: -0.3px; white-space: nowrap; }
  .header h1 span { color: var(--accent); }
  .month-nav { display: flex; align-items: center; gap: 8px; }
  .month-nav button { background: var(--surface2); border: 1px solid var(--border); color: var(--text); border-radius: 8px; width: 32px; height: 32px; cursor: pointer; font-size: 1rem; display: flex; align-items: center; justify-content: center; }
  .month-nav button:hover { border-color: var(--accent); }
  .month-label { font-size: 0.9rem; font-weight: 600; min-width: 110px; text-align: center; }
  .tab-bar { display: flex; gap: 4px; }
  .tab-bar button { background: none; border: none; color: var(--muted); padding: 6px 10px; border-radius: 8px; cursor: pointer; font-size: 0.82rem; font-weight: 500; transition: all 0.15s; white-space: nowrap; }
  .tab-bar button.active { background: var(--accent); color: #fff; }
  .tab-bar button:hover:not(.active) { background: var(--surface2); color: var(--text); }
  .sync-btn { background: none; border: 1px solid var(--border); color: var(--muted); border-radius: 8px; padding: 5px 10px; font-size: 0.75rem; cursor: pointer; white-space: nowrap; display: flex; align-items: center; gap: 4px; }
  .sync-btn:hover { border-color: var(--accent); color: var(--text); }
  .sync-btn.syncing { color: var(--accent); border-color: var(--accent); }
  .sync-btn.ok { color: var(--success); border-color: var(--success); }
  .sync-btn.err { color: var(--danger); border-color: var(--danger); }
</style>
<header class="header">
  <h1>💸 <span>Mis</span> Finanzas</h1>
  <div class="tab-bar">
    <button class="active" onclick="showTab('dashboard')">Resumen</button>
    <button onclick="showTab('gastos')">Movimientos</button>
    <button onclick="showTab('categorias')">Categorías</button>
    <button onclick="showTab('cuentas')">Cuentas</button>
    <button onclick="showTab('config')">⚙️</button>
  </div>
  <div style="display:flex;align-items:center;gap:8px">
    <button class="sync-btn" id="sync-btn" onclick="syncNow()">🔄 Sync</button>
    <div class="month-nav">
      <button onclick="changeMonth(-1)">‹</button>
      <span class="month-label" id="monthLabel"></span>
      <button onclick="changeMonth(1)">›</button>
    </div>
  </div>
</header>

<!-- Main -->
<style>
  .main { max-width: 960px; margin: 0 auto; padding: 20px 16px; }
  .tab-content { display: none; }
  .tab-content.active { display: block; }
  .section-title { font-size: 0.78rem; font-weight: 600; color: var(--muted); text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 10px; }
  .empty-state { text-align: center; padding: 40px 20px; color: var(--muted); font-size: 0.9rem; }
</style>
<main class="main">

  <!-- DASHBOARD -->
  <style>
    .kpi-row { display: grid; grid-template-columns: repeat(4,1fr); gap: 10px; margin-bottom: 20px; }
    @media(max-width:640px){ .kpi-row { grid-template-columns: 1fr 1fr; } }
    .kpi { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 14px 16px; }
    .kpi .label { font-size: 0.7rem; color: var(--muted); margin-bottom: 4px; text-transform: uppercase; letter-spacing: 0.5px; }
    .kpi .value { font-size: 1.25rem; font-weight: 700; }
    .kpi .value.red { color: var(--danger); }
    .kpi .value.green { color: var(--success); }
    .kpi .value.blue { color: var(--accent2); }
    .kpi .value.yellow { color: var(--warning); }
    .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
    @media(max-width:640px){ .two-col { grid-template-columns: 1fr; } }
    .panel { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 16px; margin-bottom: 16px; }
    .cat-bar-row { display: flex; align-items: center; gap: 8px; margin-bottom: 9px; }
    .cat-bar-row:last-child { margin-bottom: 0; }
    .cat-name { font-size: 0.8rem; min-width: 110px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    .cat-track { flex: 1; height: 7px; background: var(--surface2); border-radius: 99px; overflow: hidden; }
    .cat-fill { height: 100%; border-radius: 99px; transition: width 0.4s ease; }
    .cat-amt { font-size: 0.78rem; color: var(--muted); min-width: 72px; text-align: right; }
    .recent-item { display: flex; align-items: center; gap: 10px; padding: 10px 14px; border-bottom: 1px solid var(--border); }
    .recent-item:last-child { border-bottom: none; }
    .cat-dot { width: 9px; height: 9px; border-radius: 50%; flex-shrink: 0; }
    .recent-desc { flex: 1; font-size: 0.85rem; }
    .recent-meta { font-size: 0.72rem; color: var(--muted); }
    .recent-amt-neg { font-size: 0.9rem; font-weight: 600; color: var(--danger); }
    .recent-amt-pos { font-size: 0.9rem; font-weight: 600; color: var(--success); }
  </style>
  <div id="tab-dashboard" class="tab-content active">
    <div class="kpi-row">
      <div class="kpi"><div class="label">Ingresos</div><div class="value green" id="kpi-inc">$0</div></div>
      <div class="kpi"><div class="label">Gastos</div><div class="value red" id="kpi-exp">$0</div></div>
      <div class="kpi"><div class="label">Balance</div><div class="value" id="kpi-bal">$0</div></div>
      <div class="kpi"><div class="label">Movimientos</div><div class="value blue" id="kpi-count">0</div></div>
    </div>
    <div class="two-col">
      <div>
        <div class="section-title">Top Gastos por Categoría</div>
        <div class="panel" id="cat-bars-exp"></div>
      </div>
      <div>
        <div class="section-title">Ingresos por Fuente</div>
        <div class="panel" id="cat-bars-inc"></div>
      </div>
    </div>
    <div class="section-title" style="margin-top:4px">Últimos Movimientos</div>
    <div class="panel" style="padding:0;overflow:hidden" id="recent-list"></div>
  </div>

  <!-- MOVIMIENTOS -->
  <style>
    .form-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 20px; margin-bottom: 20px; }
    .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    @media(max-width:500px){ .form-grid { grid-template-columns: 1fr; } }
    .form-group { display: flex; flex-direction: column; gap: 5px; }
    .form-group label { font-size: 0.75rem; color: var(--muted); font-weight: 500; }
    .form-group input, .form-group select, .form-group textarea { background: var(--surface2); border: 1px solid var(--border); color: var(--text); border-radius: 8px; padding: 9px 12px; font-size: 0.88rem; outline: none; font-family: var(--font); }
    .form-group input:focus, .form-group select:focus, .form-group textarea:focus { border-color: var(--accent); }
    .btn-row { display: flex; gap: 8px; margin-top: 6px; }
    .btn-primary { background: var(--accent); color: #fff; border: none; border-radius: 8px; padding: 10px 20px; font-size: 0.88rem; font-weight: 600; cursor: pointer; flex: 1; transition: opacity 0.15s; }
    .btn-primary:hover { opacity: 0.85; }
    .type-toggle { display: flex; gap: 0; border: 1px solid var(--border); border-radius: 8px; overflow: hidden; margin-bottom: 14px; }
    .type-toggle button { flex: 1; background: none; border: none; color: var(--muted); padding: 9px; font-size: 0.85rem; font-weight: 600; cursor: pointer; }
    .type-toggle button.active-exp { background: rgba(239,83,80,.15); color: var(--danger); }
    .type-toggle button.active-inc { background: rgba(102,187,106,.15); color: var(--success); }
    .mov-table { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); overflow: hidden; }
    .mov-table table { width: 100%; border-collapse: collapse; }
    .mov-table th { font-size: 0.72rem; color: var(--muted); text-transform: uppercase; letter-spacing: 0.5px; padding: 9px 12px; text-align: left; border-bottom: 1px solid var(--border); background: var(--surface2); }
    .mov-table td { padding: 9px 12px; border-bottom: 1px solid var(--border); font-size: 0.84rem; }
    .mov-table tr:last-child td { border-bottom: none; }
    .mov-table tr:hover td { background: rgba(255,255,255,.025); }
    .btn-del { background: none; border: none; color: var(--muted); cursor: pointer; font-size: 0.95rem; padding: 2px 5px; border-radius: 6px; }
    .btn-del:hover { color: var(--danger); background: rgba(239,83,80,.1); }
    .btn-edit { background: none; border: none; color: var(--muted); cursor: pointer; font-size: 0.9rem; padding: 2px 5px; border-radius: 6px; }
    .btn-edit:hover { color: var(--accent); background: rgba(108,99,255,.12); }
    .balance-cell { font-size: 0.78rem; font-weight: 600; white-space: nowrap; }
    .balance-pos { color: var(--success); }
    .balance-neg { color: var(--danger); }
    .amount-neg { color: var(--danger); font-weight: 600; }
    .amount-pos { color: var(--success); font-weight: 600; }
    .filter-row { display: flex; gap: 8px; margin-bottom: 12px; flex-wrap: wrap; }
    .filter-row select, .filter-row input { background: var(--surface); border: 1px solid var(--border); color: var(--text); border-radius: 8px; padding: 7px 10px; font-size: 0.82rem; }
    .pill { display: inline-flex; align-items: center; gap: 4px; font-size: 0.75rem; padding: 2px 8px; border-radius: 99px; }
  </style>
  <!-- MODAL EDITAR MOV -->
  <style>
    .modal-edit { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 24px; width: 94%; max-width: 520px; max-height: 90vh; overflow-y: auto; }
  </style>
  <div class="modal-overlay" id="modal-edit-mov">
    <div class="modal-edit">
      <h3 style="margin-bottom:16px">✏️ Editar Movimiento</h3>
      <div class="type-toggle" style="margin-bottom:14px">
        <button id="edit-btn-exp" onclick="setEditType('gasto')">📤 Gasto</button>
        <button id="edit-btn-inc" onclick="setEditType('ingreso')">📥 Ingreso</button>
      </div>
      <div class="form-grid">
        <div class="form-group"><label>Descripción *</label><input type="text" id="edit-desc"></div>
        <div class="form-group"><label>Monto (CLP) *</label><input type="number" id="edit-amount" min="0"></div>
        <div class="form-group"><label>Categoría *</label><select id="edit-cat"></select></div>
        <div class="form-group"><label>Cuenta</label><select id="edit-account"></select></div>
        <div class="form-group"><label>Fecha *</label><input type="date" id="edit-date"></div>
        <div class="form-group"><label>Nota</label><input type="text" id="edit-note"></div>
      </div>
      <div class="modal-actions" style="margin-top:18px">
        <button class="btn-secondary" onclick="closeEditModal()">Cancelar</button>
        <button class="btn-primary" style="max-width:140px" onclick="saveEditMov()">💾 Guardar</button>
      </div>
    </div>
  </div>

  <div id="tab-gastos" class="tab-content">
    <div class="form-card">
      <div class="section-title" style="margin-bottom:12px">Registrar Movimiento</div>
      <div class="type-toggle">
        <button id="btn-exp" class="active-exp" onclick="setType('gasto')">📤 Gasto</button>
        <button id="btn-inc" onclick="setType('ingreso')">📥 Ingreso</button>
      </div>
      <div class="form-grid">
        <div class="form-group"><label>Descripción *</label><input type="text" id="f-desc" placeholder="Ej: Supermercado Líder"></div>
        <div class="form-group"><label>Monto (CLP) *</label><input type="number" id="f-amount" placeholder="0" min="0"></div>
        <div class="form-group"><label>Categoría *</label><select id="f-cat"></select></div>
        <div class="form-group"><label>Cuenta</label><select id="f-account"></select></div>
        <div class="form-group"><label>Fecha *</label><input type="date" id="f-date"></div>
        <div class="form-group"><label>Nota (opcional)</label><input type="text" id="f-note" placeholder="Detalle adicional..."></div>
      </div>
      <div class="btn-row">
        <button class="btn-primary" id="btn-add" onclick="addMov()">+ Registrar</button>
      </div>
    </div>
    <div class="filter-row">
      <select id="filter-type" onchange="renderMovimientos()">
        <option value="">Todos</option>
        <option value="gasto">Solo Gastos</option>
        <option value="ingreso">Solo Ingresos</option>
      </select>
      <select id="filter-cat" onchange="renderMovimientos()"><option value="">Todas las categorías</option></select>
      <select id="filter-account" onchange="renderMovimientos()"><option value="">Todas las cuentas</option></select>
      <input type="text" id="filter-search" placeholder="Buscar..." oninput="renderMovimientos()" style="flex:1;min-width:120px">
    </div>
    <div id="mov-table"></div>
  </div>

  <!-- CATEGORÍAS -->
  <style>
    .cat-section { margin-bottom: 20px; }
    .cat-grid { display: grid; grid-template-columns: repeat(auto-fill,minmax(190px,1fr)); gap: 10px; }
    .cat-card { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 12px 14px; display: flex; align-items: center; gap: 10px; }
    .cat-icon-big { font-size: 1.4rem; flex-shrink: 0; }
    .cat-info { flex: 1; min-width: 0; }
    .cat-info .name { font-size: 0.85rem; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    .cat-info .meta { font-size: 0.72rem; color: var(--muted); margin-top: 2px; }
    .cat-actions { display: flex; gap: 2px; flex-shrink: 0; }
    .btn-icon { background: none; border: none; color: var(--muted); cursor: pointer; font-size: 0.85rem; padding: 3px 5px; border-radius: 6px; }
    .btn-icon:hover { color: var(--text); background: var(--surface2); }
    .btn-icon.danger:hover { color: var(--danger); background: rgba(239,83,80,.1); }
    .add-cat-form { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 18px; }
    .btn-secondary { background: var(--surface2); color: var(--text); border: 1px solid var(--border); border-radius: 8px; padding: 9px 14px; font-size: 0.85rem; font-weight: 500; cursor: pointer; }
    .btn-secondary:hover { border-color: var(--accent); }
    .color-pick { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 5px; }
    .color-swatch { width: 20px; height: 20px; border-radius: 50%; cursor: pointer; border: 2px solid transparent; transition: transform 0.1s; }
    .color-swatch:hover, .color-swatch.selected { transform: scale(1.25); border-color: #fff; }
  </style>
  <div id="tab-categorias" class="tab-content">
    <div class="cat-section">
      <div class="section-title" style="margin-bottom:10px">Categorías de Gasto</div>
      <div class="cat-grid" id="cat-grid-exp"></div>
    </div>
    <div class="cat-section">
      <div class="section-title" style="margin-bottom:10px">Categorías de Ingreso</div>
      <div class="cat-grid" id="cat-grid-inc"></div>
    </div>
    <div class="section-title" id="cat-form-title" style="margin-bottom:10px">Nueva Categoría</div>
    <div class="add-cat-form">
      <div class="form-grid">
        <div class="form-group"><label>Nombre *</label><input type="text" id="cat-name" placeholder="Ej: Educación"></div>
        <div class="form-group"><label>Emoji</label><input type="text" id="cat-emoji" placeholder="📚" maxlength="2" style="width:70px;text-align:center;font-size:1.2rem"></div>
        <div class="form-group"><label>Tipo</label><select id="cat-type"><option value="gasto">Gasto</option><option value="ingreso">Ingreso</option></select></div>
      </div>
      <div class="form-group" style="margin-top:12px"><label>Color</label><div class="color-pick" id="color-pick"></div></div>
      <div style="display:flex;gap:8px;margin-top:14px">
        <button class="btn-primary" style="max-width:160px" onclick="saveCat()">Guardar</button>
        <button class="btn-secondary" id="cat-cancel-btn" style="display:none" onclick="cancelEditCat()">Cancelar</button>
      </div>
    </div>
  </div>

  <!-- CUENTAS -->
  <style>
    .account-grid { display: grid; grid-template-columns: repeat(auto-fill,minmax(220px,1fr)); gap: 12px; margin-bottom: 20px; }
    .account-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 16px; }
    .account-card .acc-name { font-size: 0.95rem; font-weight: 600; margin-bottom: 4px; }
    .account-card .acc-count { font-size: 0.75rem; color: var(--muted); }
    .account-card .acc-actions { display: flex; gap: 4px; margin-top: 10px; }
  </style>
  <div id="tab-cuentas" class="tab-content">
    <div class="section-title" style="margin-bottom:12px">Tus Cuentas / Medios de Pago</div>
    <div class="account-grid" id="account-grid"></div>
    <div class="section-title" id="acc-form-title" style="margin-bottom:10px">Nueva Cuenta</div>
    <div class="add-cat-form">
      <div class="form-grid">
        <div class="form-group"><label>Nombre *</label><input type="text" id="acc-name" placeholder="Ej: CC Richi"></div>
        <div class="form-group"><label>Emoji</label><input type="text" id="acc-emoji" placeholder="💳" maxlength="2" style="width:70px;text-align:center;font-size:1.2rem"></div>
      </div>
      <div style="display:flex;gap:8px;margin-top:14px">
        <button class="btn-primary" style="max-width:160px" onclick="saveAccount()">Guardar</button>
        <button class="btn-secondary" id="acc-cancel-btn" style="display:none" onclick="cancelEditAcc()">Cancelar</button>
      </div>
    </div>
  </div>

  <!-- CONFIG -->
  <style>
    .config-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 24px; max-width: 580px; }
    .config-card h2 { font-size: 1rem; margin-bottom: 6px; }
    .config-card p { font-size: 0.85rem; color: var(--muted); margin-bottom: 18px; line-height: 1.6; }
    .config-card input[type=text] { width: 100%; background: var(--surface2); border: 1px solid var(--border); color: var(--text); border-radius: 8px; padding: 10px 14px; font-size: 0.88rem; font-family: monospace; }
    .config-card input[type=text]:focus { outline: none; border-color: var(--accent); }
    .status-row { display: flex; align-items: center; gap: 10px; margin-top: 14px; flex-wrap: wrap; }
    .badge { display: inline-flex; align-items: center; gap: 5px; font-size: 0.78rem; padding: 4px 10px; border-radius: 99px; border: 1px solid; }
    .badge.green { color: var(--success); border-color: var(--success); background: rgba(102,187,106,.08); }
    .badge.red { color: var(--danger); border-color: var(--danger); background: rgba(239,83,80,.08); }
    .badge.yellow { color: var(--warning); border-color: var(--warning); background: rgba(255,167,38,.08); }
    .steps-list { margin: 0; padding-left: 20px; font-size: 0.84rem; color: var(--muted); line-height: 2; }
    .steps-list strong { color: var(--text); }
    .steps-list code { background: var(--surface2); padding: 1px 6px; border-radius: 4px; font-size: 0.8rem; color: var(--accent2); }
    .danger-zone { margin-top: 20px; padding-top: 20px; border-top: 1px solid var(--border); }
    .danger-zone p { color: var(--muted); font-size: 0.82rem; margin-bottom: 10px; }
  </style>
  <div id="tab-config" class="tab-content">
    <div class="config-card">
      <h2>🔗 Conexión con Google Sheets</h2>
      <p>Para sincronizar datos entre PC y Android, pega aquí la URL de tu Apps Script desplegado. Los datos se guardarán en tu Sheet de forma automática.</p>

      <div class="form-group" style="margin-bottom:14px">
        <label>URL del Apps Script Web App</label>
        <input type="text" id="cfg-url" placeholder="https://script.google.com/macros/s/…/exec">
      </div>

      <div class="status-row">
        <button class="btn-primary" style="max-width:160px;flex:none" onclick="saveConfig()">Guardar URL</button>
        <button class="btn-secondary" onclick="testConnection()">🧪 Probar conexión</button>
        <span id="conn-status"></span>
      </div>

      <div style="margin-top:24px">
        <div class="section-title" style="margin-bottom:12px">📋 Cómo configurar (5 pasos)</div>
        <ol class="steps-list">
          <li>Abre tu Sheet en Google Sheets</li>
          <li>Menú <strong>Extensions → Apps Script</strong></li>
          <li>Borra el código existente, pega el contenido de <code>apps-script.js</code></li>
          <li>Clic <strong>Deploy → New deployment</strong><br>
              Tipo: <strong>Web app</strong> · Execute as: <strong>Me</strong> · Who has access: <strong>Anyone</strong></li>
          <li>Copia la URL que aparece y pégala arriba</li>
        </ol>
      </div>

      <div class="danger-zone">
        <div class="section-title" style="margin-bottom:8px">Acciones de datos</div>
        <p>Enviar todos tus datos locales al Sheet (sobreescribe lo que esté allá):</p>
        <div style="display:flex;gap:8px;flex-wrap:wrap">
          <button class="btn-secondary" onclick="pushAllToSheet()">⬆️ Subir local → Sheet</button>
          <button class="btn-secondary" onclick="pullAllFromSheet()">⬇️ Bajar Sheet → local</button>
        </div>
        <div id="sync-log" style="margin-top:12px;font-size:0.78rem;color:var(--muted)"></div>
      </div>
    </div>
  </div>
</main>

<!-- Modal confirmación -->
<style>
  .modal-overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,.7); z-index: 200; align-items: center; justify-content: center; }
  .modal-overlay.open { display: flex; }
  .modal { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 24px; width: 90%; max-width: 380px; }
  .modal h3 { margin-bottom: 10px; font-size: 1rem; }
  .modal p { font-size: 0.85rem; color: var(--muted); }
  .modal-actions { display: flex; gap: 8px; margin-top: 16px; justify-content: flex-end; }
  .btn-danger { background: var(--danger); color: #fff; border: none; border-radius: 8px; padding: 9px 18px; font-size: 0.85rem; font-weight: 600; cursor: pointer; }
  /* Toast */
  .toast { position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%); background: var(--surface); border: 1px solid var(--border); color: var(--text); padding: 10px 18px; border-radius: 99px; font-size: 0.85rem; z-index: 999; opacity: 0; transition: opacity 0.3s; pointer-events: none; }
  .toast.show { opacity: 1; }
</style>
<div class="modal-overlay" id="modal-del">
  <div class="modal">
    <h3 id="modal-title">¿Eliminar?</h3>
    <p id="modal-msg"></p>
    <div class="modal-actions">
      <button class="btn-secondary" onclick="closeModal()">Cancelar</button>
      <button class="btn-danger" id="modal-confirm-btn">Eliminar</button>
    </div>
  </div>
</div>
<div class="toast" id="toast"></div>

<script>
// ═══════════════════════════════════════════════════════════════════════════
// DEFAULTS
// ═══════════════════════════════════════════════════════════════════════════
const PALETTE = ['#6c63ff','#4fc3f7','#66bb6a','#ffa726','#ef5350','#ec407a','#ab47bc','#26c6da','#8d6e63','#78909c','#ffca28','#42a5f5','#ff7043','#26a69a','#d4e157'];

const DEFAULT_CATS = [
  {id:'c_sup',   type:'gasto',   name:'Supermercado',        emoji:'🛒', color:'#66bb6a'},
  {id:'c_din',   type:'gasto',   name:'Dining',              emoji:'🍽️', color:'#ffa726'},
  {id:'c_ben',   type:'gasto',   name:'Bencina',             emoji:'⛽', color:'#ff7043'},
  {id:'c_ubi',   type:'gasto',   name:'Uber',                emoji:'🚗', color:'#4fc3f7'},
  {id:'c_bip',   type:'gasto',   name:'Bip',                 emoji:'🚌', color:'#26c6da'},
  {id:'c_lim',   type:'gasto',   name:'Lime',                emoji:'🛴', color:'#d4e157'},
  {id:'c_arr',   type:'gasto',   name:'Arriendo',            emoji:'🏠', color:'#42a5f5'},
  {id:'c_luz',   type:'gasto',   name:'Luz',                 emoji:'💡', color:'#ffca28'},
  {id:'c_gas',   type:'gasto',   name:'Gas',                 emoji:'🔥', color:'#ff7043'},
  {id:'c_agu',   type:'gasto',   name:'Agua',                emoji:'💧', color:'#26c6da'},
  {id:'c_wif',   type:'gasto',   name:'Wifi',                emoji:'📶', color:'#6c63ff'},
  {id:'c_cel',   type:'gasto',   name:'Plan Celular',        emoji:'📱', color:'#8d6e63'},
  {id:'c_sus',   type:'gasto',   name:'Suscripciones',       emoji:'▶️', color:'#ec407a'},
  {id:'c_sal',   type:'gasto',   name:'Seguros de Salud',    emoji:'🏥', color:'#ef5350'},
  {id:'c_rem',   type:'gasto',   name:'Remedios',            emoji:'💊', color:'#ef5350'},
  {id:'c_doc',   type:'gasto',   name:'Doctor / Dentist',    emoji:'🩺', color:'#ef5350'},
  {id:'c_rop',   type:'gasto',   name:'Ropa',                emoji:'👕', color:'#ab47bc'},
  {id:'c_edu',   type:'gasto',   name:'Educación',           emoji:'📚', color:'#42a5f5'},
  {id:'c_fun',   type:'gasto',   name:'Fun / Entertainment', emoji:'🎬', color:'#ec407a'},
  {id:'c_car',   type:'gasto',   name:'Carrete',             emoji:'🥂', color:'#ec407a'},
  {id:'c_cop',   type:'gasto',   name:'Copete',              emoji:'🍺', color:'#ffa726'},
  {id:'c_res',   type:'gasto',   name:'Restaurante / Bar',   emoji:'🍴', color:'#ffa726'},
  {id:'c_rap',   type:'gasto',   name:'Rappi',               emoji:'🛵', color:'#ff7043'},
  {id:'c_ver',   type:'gasto',   name:'Verdulería',          emoji:'🥦', color:'#66bb6a'},
  {id:'c_pic',   type:'gasto',   name:'Picoteo',             emoji:'🍿', color:'#ffa726'},
  {id:'c_nan',   type:'gasto',   name:'Nana',                emoji:'👶', color:'#26c6da'},
  {id:'c_bianc', type:'gasto',   name:'Cuidados Bianca',     emoji:'🍼', color:'#ec407a'},
  {id:'c_cui',   type:'gasto',   name:'Cuidado personal',    emoji:'💆', color:'#ab47bc'},
  {id:'c_reg',   type:'gasto',   name:'Regalos',             emoji:'🎁', color:'#ec407a'},
  {id:'c_viaj',  type:'gasto',   name:'Viaje',               emoji:'✈️', color:'#4fc3f7'},
  {id:'c_ahp',   type:'gasto',   name:'Ahorro Personal',     emoji:'🐷', color:'#66bb6a'},
  {id:'c_ahg',   type:'gasto',   name:'Ahorro Grupal',       emoji:'👫', color:'#66bb6a'},
  {id:'c_afp',   type:'gasto',   name:'AFP',                 emoji:'📋', color:'#78909c'},
  {id:'c_apv',   type:'gasto',   name:'APV',                 emoji:'📊', color:'#78909c'},
  {id:'c_fem',   type:'gasto',   name:'Fondo de Emergencia', emoji:'🆘', color:'#ef5350'},
  {id:'c_ban',   type:'gasto',   name:'Costos Bancarios',    emoji:'🏦', color:'#78909c'},
  {id:'c_seg',   type:'gasto',   name:'Seguros Bancarios',   emoji:'🛡️', color:'#78909c'},
  {id:'c_awto',  type:'gasto',   name:'Awto',                emoji:'🚘', color:'#42a5f5'},
  {id:'c_est',   type:'gasto',   name:'Estacionamiento',     emoji:'🅿️', color:'#8d6e63'},
  {id:'c_tag',   type:'gasto',   name:'Tag',                 emoji:'🛣️', color:'#8d6e63'},
  {id:'c_jue',   type:'gasto',   name:'Juegos',              emoji:'🎮', color:'#ab47bc'},
  {id:'c_hom',   type:'gasto',   name:'Home Supplies',       emoji:'🏡', color:'#8d6e63'},
  {id:'c_lim2',  type:'gasto',   name:'Limpieza',            emoji:'🧹', color:'#26c6da'},
  {id:'c_mis',   type:'gasto',   name:'Miscellaneous',       emoji:'📦', color:'#78909c'},
  {id:'c_efe',   type:'gasto',   name:'Efectivo',            emoji:'💵', color:'#66bb6a'},
  {id:'c_deu',   type:'gasto',   name:'Deuda Cel',           emoji:'📲', color:'#8d6e63'},
  {id:'c_pag',   type:'gasto',   name:'Pago TC',             emoji:'💳', color:'#6c63ff'},
  {id:'i_sr',    type:'ingreso', name:'Sueldo Richi',        emoji:'💼', color:'#66bb6a'},
  {id:'i_sp',    type:'ingreso', name:'Sueldo Paski',        emoji:'💼', color:'#4fc3f7'},
  {id:'i_or',    type:'ingreso', name:'Otros ingresos Richi',emoji:'💰', color:'#ffa726'},
  {id:'i_op',    type:'ingreso', name:'Otros ingresos Paski',emoji:'💰', color:'#ffca28'},
  {id:'i_pc',    type:'ingreso', name:'Pagos compartidos',   emoji:'🤝', color:'#ab47bc'},
];

const DEFAULT_ACCOUNTS = [
  {id:'a1', name:'CC Richi',     emoji:'💳'},
  {id:'a2', name:'TC Richi BCh', emoji:'💳'},
  {id:'a3', name:'Fondo KPN',    emoji:'🏢'},
  {id:'a4', name:'TC Paski',     emoji:'💳'},
  {id:'a5', name:'Efectivo',     emoji:'💵'},
];

// ═══════════════════════════════════════════════════════════════════════════
// STORAGE (localStorage + Google Sheets sync)
// ═══════════════════════════════════════════════════════════════════════════
function lsLoad(key, def) { try { const v = localStorage.getItem(key); return v ? JSON.parse(v) : def; } catch { return def; } }
function lsSave(key, val) { try { localStorage.setItem(key, JSON.stringify(val)); } catch {} }

let cats     = lsLoad('fp2_cats', DEFAULT_CATS);
let accounts = lsLoad('fp2_accs', DEFAULT_ACCOUNTS);
let movs     = lsLoad('fp2_movs', []);
let scriptUrl = lsLoad('fp2_url', '');

let currentYear  = new Date().getFullYear();
let currentMonth = new Date().getMonth();
let currentType  = 'gasto';
let editingCatId = null;
let editingAccId = null;
let selectedColor = PALETTE[0];

// ─── Apps Script API ────────────────────────────────────────────────────────
// Apps Script hace redirect 302 → usamos JSONP para GETs (evita CORS/redirect)
// y no-cors FormData para POSTs.
async function gasPost(body) {
  if (!scriptUrl) return null;
  const form = new FormData();
  form.append('payload', JSON.stringify(body));
  await fetch(scriptUrl, { method: 'POST', body: form, mode: 'no-cors' });
  return {ok: true};
}

function gasGet(action) {
  return new Promise((resolve, reject) => {
    if (!scriptUrl) { resolve(null); return; }
    const cb = '__gas_cb_' + Date.now();
    const script = document.createElement('script');
    let done = false;
    const cleanup = () => {
      done = true;
      delete window[cb];
      try { document.head.removeChild(script); } catch {}
      clearTimeout(timer);
    };
    const timer = setTimeout(() => {
      if (!done) { cleanup(); reject(new Error('Timeout — sin respuesta del Script')); }
    }, 10000);
    window[cb] = (data) => { cleanup(); resolve(data); };
    script.src = `${scriptUrl}?action=${action}&callback=${cb}`;
    script.onerror = () => { cleanup(); reject(new Error('Error cargando script')); };
    document.head.appendChild(script);
  });
}

// ─── Sync button ────────────────────────────────────────────────────────────
function normalizeMov(m) {
  // Asegura que cada campo tenga el tipo correcto aunque venga del Sheet como string
  return {
    id:      String(m.id      || m.ID      || 'm_' + Math.random().toString(36).slice(2)),
    type:    String(m.type    || m.Tipo    || m.tipo    || 'gasto').toLowerCase().trim(),
    desc:    String(m.desc    || m.Desc    || m.descripcion || m.Descripcion || ''),
    amount:  Math.abs(Number( m.amount  || m.Amount  || m.monto    || m.Monto    || 0)),
    catId:   String(m.catId   || m.CatId   || m.catid   || ''),
    catName: String(m.catName || m.CatName || m.catname || m.categoria || ''),
    accId:   String(m.accId   || m.AccId   || m.accid   || ''),
    accName: String(m.accName || m.AccName || m.accname || m.cuenta || ''),
    date:    String(m.date    || m.Date    || m.fecha    || '').trim(),
    note:    String(m.note    || m.Note    || m.nota     || ''),
  };
}

async function syncNow() {
  if (!scriptUrl) { showTab('config'); return; }
  const btn = document.getElementById('sync-btn');
  btn.className = 'sync-btn syncing'; btn.textContent = '🔄 Syncing…';
  try {
    const data = await gasGet('getAll');
    if (data && !data.error) {
      let changed = false;
      if (data.categorias  && data.categorias.length)  { cats     = data.categorias;  lsSave('fp2_cats', cats);     changed = true; }
      if (data.cuentas     && data.cuentas.length)     { accounts = data.cuentas;     lsSave('fp2_accs', accounts); changed = true; }
      if (data.movimientos && data.movimientos.length) {
        movs = data.movimientos.map(normalizeMov).filter(m => m.desc && m.amount > 0);
        lsSave('fp2_movs', movs);
        changed = true;
      }
      btn.className = 'sync-btn ok'; btn.textContent = '✅ Synced';
      showToast(`✅ Sync OK — ${movs.length} movimientos`);
      if (changed) refreshView();
    } else {
      throw new Error(data?.error || 'Sin respuesta válida del Sheet');
    }
  } catch(e) {
    btn.className = 'sync-btn err'; btn.textContent = '❌ Error';
    showToast('❌ Error de sync: ' + e.message);
    console.error('syncNow error:', e);
  }
  setTimeout(() => { btn.className='sync-btn'; btn.innerHTML='🔄 Sync'; }, 4000);
}

// ─── Auto-push on write ─────────────────────────────────────────────────────
async function pushMov(m) {
  const c = getCat(m.catId); const a = getAcc(m.accId);
  await gasPost({action:'saveMov', data:{...m, catName: c.name, accName: a.name}});
}
async function pushDelMov(id)  { await gasPost({action:'deleteMov', id}); }
async function pushCat(c)      { await gasPost({action:'saveCat',  data: c}); }
async function pushDelCat(id)  { await gasPost({action:'deleteCat', id}); }
async function pushAcc(a)      { await gasPost({action:'saveAcc',  data: a}); }
async function pushDelAcc(id)  { await gasPost({action:'deleteAcc', id}); }

async function pushAllToSheet() {
  if (!scriptUrl) { showToast('Primero configura la URL del script'); return; }
  log('Subiendo datos al Sheet…');
  const data = {
    categorias: cats,
    cuentas: accounts,
    movimientos: movs.map(m => {
      const c = getCat(m.catId); const a = getAcc(m.accId);
      return {...m, catName: c.name, accName: a.name};
    })
  };
  const res = await gasPost({action:'saveAll', data});
  log(res?.ok ? '✅ Subida completa' : '❌ Error: ' + (res?.error||'?'));
}

async function pullAllFromSheet() {
  if (!scriptUrl) { showToast('Primero configura la URL del script'); return; }
  log('⏳ Descargando datos del Sheet…');
  try {
    const data = await gasGet('getAll');
    if (!data || data.error) { log('❌ Error: ' + (data?.error||'Sin respuesta')); return; }
    let n = 0;
    if (data.categorias?.length)  { cats     = data.categorias;  lsSave('fp2_cats', cats); }
    if (data.cuentas?.length)     { accounts = data.cuentas;     lsSave('fp2_accs', accounts); }
    if (data.movimientos?.length) {
      movs = data.movimientos.map(normalizeMov).filter(m => m.desc && m.amount > 0);
      lsSave('fp2_movs', movs);
      n = movs.length;
    }
    log(`✅ Descarga completa — ${n} movimientos, ${cats.length} categorías, ${accounts.length} cuentas.`);
    refreshView();
    showToast(`✅ ${n} movimientos cargados del Sheet`);
  } catch(e) {
    log('❌ Error: ' + e.message);
    console.error('pullAllFromSheet:', e);
  }
}

function log(msg) {
  const el = document.getElementById('sync-log');
  if (el) el.textContent = msg;
}

// ─── Config ──────────────────────────────────────────────────────────────────
function saveConfig() {
  const url = document.getElementById('cfg-url').value.trim();
  scriptUrl = url;
  lsSave('fp2_url', url);
  showToast(url ? '✅ URL guardada' : 'URL eliminada');
}

async function testConnection() {
  const url = document.getElementById('cfg-url').value.trim();
  if (!url) { showToast('Ingresa la URL primero'); return; }
  const el = document.getElementById('conn-status');
  el.innerHTML = '<span class="badge yellow">⏳ Probando…</span>';
  // Guardamos la URL temporal para que gasGet la use
  const prevUrl = scriptUrl;
  scriptUrl = url;
  try {
    const data = await gasGet('ping');
    scriptUrl = prevUrl;
    el.innerHTML = data?.ok
      ? '<span class="badge green">✅ Conexión OK</span>'
      : '<span class="badge red">❌ ' + (data?.error||'Sin respuesta OK') + '</span>';
  } catch(e) {
    scriptUrl = prevUrl;
    el.innerHTML = '<span class="badge red">❌ ' + e.message + '</span>';
  }
}

// ═══════════════════════════════════════════════════════════════════════════
// UTILS
// ═══════════════════════════════════════════════════════════════════════════
function fmt(n) { return '$' + Math.round(Math.abs(Number(n)||0)).toLocaleString('es-CL'); }
function getCat(id) { return cats.find(c => c.id === id) || {name:'Sin cat', emoji:'❓', color:'#78909c', type:'gasto'}; }
function getAcc(id) { return accounts.find(a => a.id === id) || {name:'—', emoji:'💳'}; }
function monthMovs() {
  return movs.filter(m => {
    const d = new Date(m.date + 'T00:00:00');
    return d.getFullYear() === currentYear && d.getMonth() === currentMonth;
  });
}
function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg; t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2800);
}
function refreshView() {
  const tabs = ['dashboard','gastos','categorias','cuentas','config'];
  const active = tabs.find(t => document.getElementById('tab-'+t)?.classList.contains('active'));
  if (active) showTab(active);
}
const MONTHS = ['Enero','Febrero','Marzo','Abril','Mayo','Junio','Julio','Agosto','Septiembre','Octubre','Noviembre','Diciembre'];

// ═══════════════════════════════════════════════════════════════════════════
// NAVIGATION
// ═══════════════════════════════════════════════════════════════════════════
function showTab(t) {
  document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
  const tabs = ['dashboard','gastos','categorias','cuentas','config'];
  document.querySelectorAll('.tab-bar button').forEach((btn,i) => btn.classList.toggle('active', tabs[i] === t));
  document.getElementById('tab-'+t).classList.add('active');
  if (t==='dashboard')  renderDashboard();
  if (t==='gastos')     { refreshAllSelects(); renderMovimientos(); }
  if (t==='categorias') renderCategorias();
  if (t==='cuentas')    renderCuentas();
  if (t==='config')     { document.getElementById('cfg-url').value = scriptUrl || ''; }
}

function changeMonth(d) {
  currentMonth += d;
  if (currentMonth < 0)  { currentMonth = 11; currentYear--; }
  if (currentMonth > 11) { currentMonth = 0;  currentYear++; }
  updateMonthLabel();
  refreshView();
}

function updateMonthLabel() {
  document.getElementById('monthLabel').textContent = MONTHS[currentMonth] + ' ' + currentYear;
}

// ═══════════════════════════════════════════════════════════════════════════
// DASHBOARD
// ═══════════════════════════════════════════════════════════════════════════
function renderDashboard() {
  const mm = monthMovs();
  const inc = mm.filter(m=>m.type==='ingreso').reduce((s,m)=>s+Number(m.amount),0);
  const exp = mm.filter(m=>m.type==='gasto').reduce((s,m)=>s+Number(m.amount),0);
  const bal = inc - exp;
  document.getElementById('kpi-inc').textContent = fmt(inc);
  document.getElementById('kpi-exp').textContent = fmt(exp);
  const balEl = document.getElementById('kpi-bal');
  balEl.textContent = (bal < 0 ? '-' : '') + fmt(bal);
  balEl.className = 'value ' + (bal >= 0 ? 'green' : 'red');
  document.getElementById('kpi-count').textContent = mm.length;

  const expMovs = mm.filter(m=>m.type==='gasto');
  const bycat = {};
  expMovs.forEach(m => { bycat[m.catId] = (bycat[m.catId]||0) + Number(m.amount); });
  const sortedExp = Object.entries(bycat).sort((a,b)=>b[1]-a[1]).slice(0,8);
  const maxE = sortedExp[0]?.[1] || 1;
  document.getElementById('cat-bars-exp').innerHTML = sortedExp.length
    ? sortedExp.map(([cid,amt]) => { const c=getCat(cid); return `<div class="cat-bar-row"><span class="cat-name">${c.emoji} ${c.name}</span><div class="cat-track"><div class="cat-fill" style="width:${Math.round(amt/maxE*100)}%;background:${c.color}"></div></div><span class="cat-amt">${fmt(amt)}</span></div>`; }).join('')
    : '<div class="empty-state" style="padding:20px">Sin gastos</div>';

  const incMovs = mm.filter(m=>m.type==='ingreso');
  const byinc = {};
  incMovs.forEach(m => { byinc[m.catId] = (byinc[m.catId]||0) + Number(m.amount); });
  const sortedInc = Object.entries(byinc).sort((a,b)=>b[1]-a[1]);
  const maxI = sortedInc[0]?.[1] || 1;
  document.getElementById('cat-bars-inc').innerHTML = sortedInc.length
    ? sortedInc.map(([cid,amt]) => { const c=getCat(cid); return `<div class="cat-bar-row"><span class="cat-name">${c.emoji} ${c.name}</span><div class="cat-track"><div class="cat-fill" style="width:${Math.round(amt/maxI*100)}%;background:${c.color}"></div></div><span class="cat-amt">${fmt(amt)}</span></div>`; }).join('')
    : '<div class="empty-state" style="padding:20px">Sin ingresos</div>';

  const recent = [...mm].sort((a,b)=>new Date(b.date)-new Date(a.date)).slice(0,10);
  document.getElementById('recent-list').innerHTML = recent.length
    ? recent.map(m => { const c=getCat(m.catId); const a=getAcc(m.accId); const d=new Date(m.date+'T00:00:00').toLocaleDateString('es-CL',{day:'2-digit',month:'short'}); const isInc=m.type==='ingreso'; return `<div class="recent-item"><span class="cat-dot" style="background:${c.color}"></span><div style="flex:1"><div class="recent-desc">${m.desc}</div><div class="recent-meta">${c.emoji} ${c.name} · ${a.emoji} ${a.name} · ${d}</div></div><span class="${isInc?'recent-amt-pos':'recent-amt-neg'}">${isInc?'+':'-'}${fmt(m.amount)}</span></div>`; }).join('')
    : '<div class="empty-state">Sin movimientos este mes.</div>';
}

// ═══════════════════════════════════════════════════════════════════════════
// MOVIMIENTOS
// ═══════════════════════════════════════════════════════════════════════════
function setType(t) {
  currentType = t;
  document.getElementById('btn-exp').className = t==='gasto' ? 'active-exp' : '';
  document.getElementById('btn-inc').className = t==='ingreso' ? 'active-inc' : '';
  refreshCatSelect();
}

function refreshCatSelect() {
  const sel = document.getElementById('f-cat');
  const prev = sel.value;
  const filtered = cats.filter(c => c.type === currentType);
  sel.innerHTML = filtered.map(c => `<option value="${c.id}">${c.emoji} ${c.name}</option>`).join('');
  if (prev && filtered.find(c=>c.id===prev)) sel.value = prev;
}

function refreshAllSelects() {
  refreshCatSelect();
  const accSel = document.getElementById('f-account');
  const prev = accSel.value;
  accSel.innerHTML = accounts.map(a => `<option value="${a.id}">${a.emoji} ${a.name}</option>`).join('');
  if (prev) accSel.value = prev;
  document.getElementById('filter-cat').innerHTML = '<option value="">Todas las categorías</option>' + cats.map(c=>`<option value="${c.id}">${c.emoji} ${c.name}</option>`).join('');
  document.getElementById('filter-account').innerHTML = '<option value="">Todas las cuentas</option>' + accounts.map(a=>`<option value="${a.id}">${a.emoji} ${a.name}</option>`).join('');
}

async function addMov() {
  const desc   = document.getElementById('f-desc').value.trim();
  const amount = parseFloat(document.getElementById('f-amount').value);
  const catId  = document.getElementById('f-cat').value;
  const accId  = document.getElementById('f-account').value;
  const date   = document.getElementById('f-date').value;
  const note   = document.getElementById('f-note').value.trim();
  if (!desc)              { showToast('⚠️ Ingresa una descripción.'); return; }
  if (!amount || amount<=0){ showToast('⚠️ Ingresa un monto válido.'); return; }
  if (!catId)             { showToast('⚠️ Selecciona una categoría.'); return; }
  if (!date)              { showToast('⚠️ Selecciona una fecha.'); return; }

  const m = { id:'m'+Date.now(), type:currentType, desc, amount, catId, accId, date, note };
  movs.push(m);
  lsSave('fp2_movs', movs);
  document.getElementById('f-desc').value = '';
  document.getElementById('f-amount').value = '';
  document.getElementById('f-note').value = '';
  renderMovimientos();
  if (scriptUrl) { pushMov(m).catch(()=>{}); }
}

function renderMovimientos() {
  const mm = monthMovs();
  const typeF  = document.getElementById('filter-type')?.value || '';
  const catF   = document.getElementById('filter-cat')?.value || '';
  const accF   = document.getElementById('filter-account')?.value || '';
  const search = (document.getElementById('filter-search')?.value || '').toLowerCase();
  let filtered = mm.filter(m => {
    if (typeF && m.type !== typeF) return false;
    if (catF && m.catId !== catF) return false;
    if (accF && m.accId !== accF) return false;
    if (search && !m.desc.toLowerCase().includes(search) && !(m.note||'').toLowerCase().includes(search)) return false;
    return true;
  }).sort((a,b)=>new Date(b.date)-new Date(a.date) || a.id.localeCompare(b.id));

  // Balance acumulado de CC Richi (a1): calcula desde el inicio de los datos
  // Ordenar todos los movs de CC Richi por fecha asc para acumular
  const CC_ID = 'a1';
  const allCC = movs
    .filter(m => m.accId === CC_ID)
    .sort((a,b) => new Date(a.date)-new Date(b.date) || a.id.localeCompare(b.id));
  const balanceMap = {};
  let running = 0;
  allCC.forEach(m => {
    running += m.type === 'ingreso' ? Number(m.amount) : -Number(m.amount);
    balanceMap[m.id] = running;
  });

  const totExp = filtered.filter(m=>m.type==='gasto').reduce((s,m)=>s+Number(m.amount),0);
  const totInc = filtered.filter(m=>m.type==='ingreso').reduce((s,m)=>s+Number(m.amount),0);
  const el = document.getElementById('mov-table');
  if (!filtered.length) { el.innerHTML = '<div class="empty-state">Sin movimientos para mostrar.</div>'; return; }

  // Mostrar columna balance sólo si algún mov filtrado es de CC Richi
  const showBalance = filtered.some(m => m.accId === CC_ID);

  el.innerHTML = `<div class="mov-table"><table><thead><tr>
    <th>Fecha</th><th>Descripción</th><th>Categoría</th><th>Cuenta</th><th>Nota</th><th style="text-align:right">Monto</th>${showBalance?'<th style="text-align:right">Saldo CC</th>':''}<th></th>
  </tr></thead><tbody>` + filtered.map(m => {
    const c=getCat(m.catId); const a=getAcc(m.accId);
    const d=new Date(m.date+'T00:00:00').toLocaleDateString('es-CL',{day:'2-digit',month:'2-digit',year:'2-digit'});
    const isInc = m.type==='ingreso';
    const balCell = showBalance
      ? (m.accId === CC_ID && balanceMap[m.id] !== undefined
          ? `<td style="text-align:right"><span class="balance-cell ${balanceMap[m.id]>=0?'balance-pos':'balance-neg'}">${fmt(balanceMap[m.id])}</span></td>`
          : '<td></td>')
      : '';
    return `<tr>
      <td style="color:var(--muted);font-size:0.8rem">${d}</td>
      <td>${m.desc}</td>
      <td><span class="pill" style="background:${c.color}22;color:${c.color}">${c.emoji} ${c.name}</span></td>
      <td style="font-size:0.8rem;color:var(--muted)">${a.emoji} ${a.name}</td>
      <td style="color:var(--muted);font-size:0.78rem">${m.note||'—'}</td>
      <td style="text-align:right"><span class="${isInc?'amount-pos':'amount-neg'}">${isInc?'+':'-'}${fmt(m.amount)}</span></td>
      ${balCell}
      <td style="display:flex;gap:2px">
        <button class="btn-edit" onclick="openEditMov('${m.id}')">✏️</button>
        <button class="btn-del" onclick="confirmDeleteMov('${m.id}','${m.desc.replace(/'/g,"\\'")}')">🗑</button>
      </td>
    </tr>`;
  }).join('') + `</tbody><tfoot><tr style="border-top:2px solid var(--border)">
    <td colspan="${showBalance?6:5}" style="padding:10px 12px;font-size:0.8rem;color:var(--muted)">Total filtrado</td>
    <td style="text-align:right;padding:10px 12px">${totInc>0?`<span class="amount-pos" style="font-size:0.8rem;margin-right:8px">+${fmt(totInc)}</span>`:''}${totExp>0?`<span class="amount-neg" style="font-size:0.8rem">-${fmt(totExp)}</span>`:''}</td>
    ${showBalance?'<td></td>':''}<td></td>
  </tr></tfoot></table></div>`;
}

// ─── Editar movimiento ──────────────────────────────────────────────────────
let editingMovId = null;
let editingMovType = 'gasto';

function openEditMov(id) {
  const m = movs.find(x => x.id === id);
  if (!m) return;
  editingMovId = id;
  editingMovType = m.type;

  // Rellenar selects
  const catSel = document.getElementById('edit-cat');
  const accSel = document.getElementById('edit-account');
  catSel.innerHTML = cats.filter(c => c.type === editingMovType).map(c => `<option value="${c.id}">${c.emoji} ${c.name}</option>`).join('');
  accSel.innerHTML = accounts.map(a => `<option value="${a.id}">${a.emoji} ${a.name}</option>`).join('');

  document.getElementById('edit-desc').value   = m.desc;
  document.getElementById('edit-amount').value = m.amount;
  document.getElementById('edit-date').value   = m.date;
  document.getElementById('edit-note').value   = m.note || '';
  if (catSel.querySelector(`option[value="${m.catId}"]`)) catSel.value = m.catId;
  if (accSel.querySelector(`option[value="${m.accId}"]`)) accSel.value = m.accId;

  // Estilo botones tipo
  setEditType(m.type);
  document.getElementById('modal-edit-mov').classList.add('open');
}

function setEditType(t) {
  editingMovType = t;
  document.getElementById('edit-btn-exp').className = t==='gasto' ? 'active-exp' : '';
  document.getElementById('edit-btn-inc').className = t==='ingreso' ? 'active-inc' : '';
  const catSel = document.getElementById('edit-cat');
  const prev = catSel.value;
  catSel.innerHTML = cats.filter(c => c.type === t).map(c => `<option value="${c.id}">${c.emoji} ${c.name}</option>`).join('');
  if (catSel.querySelector(`option[value="${prev}"]`)) catSel.value = prev;
}

function closeEditModal() {
  document.getElementById('modal-edit-mov').classList.remove('open');
  editingMovId = null;
}

async function saveEditMov() {
  const desc   = document.getElementById('edit-desc').value.trim();
  const amount = parseFloat(document.getElementById('edit-amount').value);
  const catId  = document.getElementById('edit-cat').value;
  const accId  = document.getElementById('edit-account').value;
  const date   = document.getElementById('edit-date').value;
  const note   = document.getElementById('edit-note').value.trim();
  if (!desc)               { showToast('⚠️ Ingresa una descripción.'); return; }
  if (!amount || amount<=0){ showToast('⚠️ Monto inválido.'); return; }
  if (!date)               { showToast('⚠️ Selecciona una fecha.'); return; }

  const idx = movs.findIndex(m => m.id === editingMovId);
  if (idx < 0) { closeEditModal(); return; }
  movs[idx] = { ...movs[idx], type: editingMovType, desc, amount, catId, accId, date, note };
  lsSave('fp2_movs', movs);
  closeEditModal();
  renderMovimientos();
  showToast('✅ Movimiento actualizado');
  if (scriptUrl) pushMov(movs[idx]).catch(()=>{});
}

function confirmDeleteMov(id, desc) {
  document.getElementById('modal-title').textContent = '¿Eliminar movimiento?';
  document.getElementById('modal-msg').textContent = `"${desc}" será eliminado permanentemente.`;
  document.getElementById('modal-confirm-btn').onclick = () => {
    movs = movs.filter(m => m.id !== id);
    lsSave('fp2_movs', movs);
    if (scriptUrl) pushDelMov(id).catch(()=>{});
    closeModal(); renderMovimientos();
  };
  document.getElementById('modal-del').classList.add('open');
}
function closeModal() { document.getElementById('modal-del').classList.remove('open'); }

// ═══════════════════════════════════════════════════════════════════════════
// CATEGORÍAS
// ═══════════════════════════════════════════════════════════════════════════
function renderColorPick() {
  document.getElementById('color-pick').innerHTML = PALETTE.map(c =>
    `<div class="color-swatch${c===selectedColor?' selected':''}" style="background:${c}" onclick="selectColor('${c}')"></div>`
  ).join('');
}
function selectColor(c) { selectedColor = c; renderColorPick(); }

function renderCategorias() {
  renderColorPick();
  ['exp','inc'].forEach(t => {
    const type = t==='exp'?'gasto':'ingreso';
    const filtered = cats.filter(c=>c.type===type);
    document.getElementById('cat-grid-'+t).innerHTML = filtered.map(c => {
      const count = movs.filter(m=>m.catId===c.id).length;
      return `<div class="cat-card"><span class="cat-icon-big">${c.emoji}</span><div class="cat-info"><div class="name" style="color:${c.color}">${c.name}</div><div class="meta">${count} movimiento${count!==1?'s':''}</div></div><div class="cat-actions"><button class="btn-icon" onclick="editCat('${c.id}')">✏️</button><button class="btn-icon danger" onclick="confirmDeleteCat('${c.id}','${c.name.replace(/'/g,"\\'")}')">🗑</button></div></div>`;
    }).join('') || '<div style="color:var(--muted);font-size:0.85rem;padding:4px">Sin categorías.</div>';
  });
}

async function saveCat() {
  const name  = document.getElementById('cat-name').value.trim();
  const emoji = document.getElementById('cat-emoji').value.trim() || '📦';
  const type  = document.getElementById('cat-type').value;
  if (!name) { showToast('⚠️ Ingresa un nombre.'); return; }
  let cat;
  if (editingCatId) {
    const idx = cats.findIndex(c=>c.id===editingCatId);
    if (idx>=0) { cats[idx] = {...cats[idx], name, emoji, color:selectedColor, type}; cat = cats[idx]; }
    editingCatId = null;
  } else {
    cat = {id:'c'+Date.now(), name, emoji, color:selectedColor, type};
    cats.push(cat);
  }
  lsSave('fp2_cats', cats);
  document.getElementById('cat-name').value=''; document.getElementById('cat-emoji').value='';
  selectedColor = PALETTE[0];
  document.getElementById('cat-form-title').textContent='Nueva Categoría';
  document.getElementById('cat-cancel-btn').style.display='none';
  renderCategorias();
  if (scriptUrl && cat) pushCat(cat).catch(()=>{});
}

function editCat(id) {
  const c = cats.find(x=>x.id===id); if (!c) return;
  editingCatId = id;
  document.getElementById('cat-name').value  = c.name;
  document.getElementById('cat-emoji').value = c.emoji;
  document.getElementById('cat-type').value  = c.type;
  selectedColor = c.color;
  document.getElementById('cat-form-title').textContent = 'Editar Categoría';
  document.getElementById('cat-cancel-btn').style.display = 'inline-block';
  renderColorPick();
  document.getElementById('cat-name').scrollIntoView({behavior:'smooth',block:'center'});
}

function cancelEditCat() {
  editingCatId = null;
  document.getElementById('cat-name').value=''; document.getElementById('cat-emoji').value='';
  selectedColor = PALETTE[0]; document.getElementById('cat-form-title').textContent='Nueva Categoría';
  document.getElementById('cat-cancel-btn').style.display='none'; renderColorPick();
}

function confirmDeleteCat(id, name) {
  const count = movs.filter(m=>m.catId===id).length;
  document.getElementById('modal-title').textContent = '¿Eliminar categoría?';
  document.getElementById('modal-msg').textContent = count>0 ? `"${name}" tiene ${count} movimiento(s) asociado(s).` : `"${name}" será eliminada.`;
  document.getElementById('modal-confirm-btn').onclick = () => {
    cats = cats.filter(c=>c.id!==id); lsSave('fp2_cats', cats);
    if (scriptUrl) pushDelCat(id).catch(()=>{});
    closeModal(); renderCategorias();
  };
  document.getElementById('modal-del').classList.add('open');
}

// ═══════════════════════════════════════════════════════════════════════════
// CUENTAS
// ═══════════════════════════════════════════════════════════════════════════
function renderCuentas() {
  document.getElementById('account-grid').innerHTML = accounts.map(a => {
    const count = movs.filter(m=>m.accId===a.id).length;
    return `<div class="account-card"><div class="acc-name">${a.emoji} ${a.name}</div><div class="acc-count">${count} movimiento${count!==1?'s':''}</div><div class="acc-actions"><button class="btn-secondary" style="font-size:0.78rem;padding:5px 10px" onclick="editAcc('${a.id}')">✏️ Editar</button><button class="btn-secondary" style="font-size:0.78rem;padding:5px 10px;color:var(--danger)" onclick="confirmDeleteAcc('${a.id}','${a.name.replace(/'/g,"\\'")}')">🗑</button></div></div>`;
  }).join('');
}

async function saveAccount() {
  const name  = document.getElementById('acc-name').value.trim();
  const emoji = document.getElementById('acc-emoji').value.trim() || '💳';
  if (!name) { showToast('⚠️ Ingresa un nombre.'); return; }
  let acc;
  if (editingAccId) {
    const idx = accounts.findIndex(a=>a.id===editingAccId);
    if (idx>=0) { accounts[idx] = {...accounts[idx], name, emoji}; acc = accounts[idx]; }
    editingAccId = null;
  } else {
    acc = {id:'a'+Date.now(), name, emoji};
    accounts.push(acc);
  }
  lsSave('fp2_accs', accounts);
  document.getElementById('acc-name').value=''; document.getElementById('acc-emoji').value='';
  document.getElementById('acc-form-title').textContent='Nueva Cuenta';
  document.getElementById('acc-cancel-btn').style.display='none';
  renderCuentas();
  if (scriptUrl && acc) pushAcc(acc).catch(()=>{});
}

function editAcc(id) {
  const a = accounts.find(x=>x.id===id); if (!a) return;
  editingAccId = id;
  document.getElementById('acc-name').value  = a.name;
  document.getElementById('acc-emoji').value = a.emoji;
  document.getElementById('acc-form-title').textContent='Editar Cuenta';
  document.getElementById('acc-cancel-btn').style.display='inline-block';
  document.getElementById('acc-name').scrollIntoView({behavior:'smooth',block:'center'});
}

function cancelEditAcc() {
  editingAccId = null; document.getElementById('acc-name').value=''; document.getElementById('acc-emoji').value='';
  document.getElementById('acc-form-title').textContent='Nueva Cuenta'; document.getElementById('acc-cancel-btn').style.display='none';
}

function confirmDeleteAcc(id, name) {
  document.getElementById('modal-title').textContent = '¿Eliminar cuenta?';
  document.getElementById('modal-msg').textContent = `"${name}" será eliminada.`;
  document.getElementById('modal-confirm-btn').onclick = () => {
    accounts = accounts.filter(a=>a.id!==id); lsSave('fp2_accs', accounts);
    if (scriptUrl) pushDelAcc(id).catch(()=>{});
    closeModal(); renderCuentas();
  };
  document.getElementById('modal-del').classList.add('open');
}

// ═══════════════════════════════════════════════════════════════════════════
// INIT
// ═══════════════════════════════════════════════════════════════════════════
document.getElementById('f-date').value = new Date().toISOString().split('T')[0];
updateMonthLabel();
refreshAllSelects();
renderDashboard();
document.getElementById('modal-del').addEventListener('click', e => { if(e.target===e.currentTarget) closeModal(); });
document.getElementById('modal-edit-mov').addEventListener('click', e => { if(e.target===e.currentTarget) closeEditModal(); });
// Auto-sync on load if URL is configured
if (scriptUrl) syncNow();
</script>
</html>
