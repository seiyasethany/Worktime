# Worktime
Application to monitor the time of working and calculate the monthly payment of a freelance job
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="TJM Tracker" />
  <meta name="theme-color" content="#0F172A" />
  <title>TJM Tracker — Suivi Présence & Revenus</title>
  <link id="apple-touch-icon-link" rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0' y1='0' x2='1' y2='1'%3E%3Cstop offset='0%25' stop-color='%232563EB'/%3E%3Cstop offset='100%25' stop-color='%230F172A'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='180' height='180' rx='40' fill='url(%23g)'/%3E%3Ctext x='90' y='84' text-anchor='middle' font-family='-apple-system,sans-serif' font-weight='800' font-size='44' fill='%23FFFFFF'%3ETJM%3C/text%3E%3Crect x='36' y='104' width='108' height='10' rx='5' fill='%2338BDF8'/%3E%3Crect x='36' y='124' width='76' height='10' rx='5' fill='%2334D399'/%3E%3C/svg%3E" />
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='14' fill='%232563EB'/%3E%3Ctext x='32' y='40' text-anchor='middle' font-family='-apple-system,sans-serif' font-weight='800' font-size='20' fill='white'%3ETJM%3C/text%3E%3C/svg%3E" />
  <style>
    :root {
      --bg: #F1F5F9;
      --surface: #FFFFFF;
      --surface-alt: #F8FAFC;
      --text: #0F172A;
      --text-muted: #64748B;
      --border: #E2E8F0;
      --primary: #2563EB;
      --primary-dark: #1D4ED8;
      --primary-soft: #EFF6FF;
      --success: #059669;
      --success-soft: #ECFDF5;
      --warning: #D97706;
      --warning-soft: #FFFBEB;
      --danger: #DC2626;
      --danger-soft: #FEF2F2;
      --purple: #7C3AED;
      --purple-soft: #F5F3FF;
      --radius: 16px;
      --radius-sm: 10px;
      --shadow: 0 2px 10px rgba(15, 23, 42, 0.06);
      --safe-top: env(safe-area-inset-top, 0px);
      --safe-bottom: env(safe-area-inset-bottom, 0px);
    }

    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

    html, body {
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", "SF Pro Display", "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100%;
      line-height: 1.4;
      -webkit-font-smoothing: antialiased;
    }

    /* Desktop shell wrapper */
    .desktop-toolbar {
      display: none;
    }

    .app-shell {
      width: 100%;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      background: var(--bg);
      position: relative;
    }

    @media (min-width: 768px) {
      body {
        background: linear-gradient(135deg, #0F172A 0%, #1E293B 100%);
        padding: 18px 20px 30px;
      }
      .desktop-toolbar {
        display: flex;
        align-items: center;
        justify-content: space-between;
        max-width: 1180px;
        margin: 0 auto 14px;
        color: #E2E8F0;
        font-size: 13px;
      }
      .desktop-toolbar .brand-pill {
        display: flex;
        align-items: center;
        gap: 10px;
        font-weight: 600;
      }
      .desktop-toolbar .brand-badge {
        background: rgba(56, 189, 248, 0.16);
        color: #7DD3FC;
        border: 1px solid rgba(56, 189, 248, 0.3);
        padding: 3px 9px;
        border-radius: 999px;
        font-size: 11px;
        font-weight: 600;
      }
      .view-switcher {
        display: inline-flex;
        background: rgba(255, 255, 255, 0.1);
        padding: 3px;
        border-radius: 10px;
        gap: 4px;
      }
      .view-switcher button {
        border: none;
        background: transparent;
        color: #CBD5E1;
        padding: 6px 12px;
        border-radius: 7px;
        font-size: 12px;
        font-weight: 600;
        cursor: pointer;
        transition: 0.15s;
      }
      .view-switcher button.active {
        background: #FFFFFF;
        color: #0F172A;
      }

      body.mode-phone .app-shell {
        width: 412px;
        min-height: 820px;
        max-height: 88vh;
        margin: 0 auto;
        border-radius: 38px;
        overflow: hidden;
        box-shadow: 0 25px 60px rgba(0, 0, 0, 0.45), 0 0 0 10px #0B1120;
      }
      body.mode-phone .app-main {
        overflow-y: auto;
        flex: 1;
      }
      body.mode-wide .app-shell {
        max-width: 1180px;
        min-height: 82vh;
        margin: 0 auto;
        border-radius: 22px;
        overflow: hidden;
        box-shadow: 0 25px 60px rgba(0, 0, 0, 0.38);
      }
      body.mode-wide .tab-bar {
        position: sticky;
        bottom: 0;
      }
    }

    /* Header */
    .app-header {
      background: linear-gradient(135deg, #0F172A 0%, #1E3A8A 100%);
      color: #FFFFFF;
      padding: calc(14px + var(--safe-top)) 18px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      position: sticky;
      top: 0;
      z-index: 20;
    }
    .header-title {
      font-size: 19px;
      font-weight: 800;
      letter-spacing: -0.02em;
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .header-subtitle {
      font-size: 12px;
      color: #BFDBFE;
      margin-top: 1px;
    }
    .status-chip {
      font-size: 11px;
      font-weight: 700;
      padding: 5px 10px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.14);
      color: #E0F2FE;
      white-space: nowrap;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }
    .status-chip.live {
      background: rgba(16, 185, 129, 0.25);
      color: #A7F3D0;
      border: 1px solid rgba(52, 211, 153, 0.4);
    }
    .status-chip.paused {
      background: rgba(245, 158, 11, 0.25);
      color: #FDE68A;
      border: 1px solid rgba(251, 191, 36, 0.4);
    }
    .pulse-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: #34D399;
      animation: pulse 1.4s infinite;
    }
    @keyframes pulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.4; transform: scale(1.3); }
    }

    /* Main content */
    .app-main {
      flex: 1;
      padding: 14px 14px calc(86px + var(--safe-bottom));
      overflow-x: hidden;
    }
    body.mode-wide .app-main {
      padding: 20px 24px 90px;
    }
    .view-panel { display: none; }
    .view-panel.active { display: block; }

    /* Cards & Grids */
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 15px;
      margin-bottom: 13px;
      box-shadow: var(--shadow);
    }
    .card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 12px;
    }
    .card-title {
      font-size: 14px;
      font-weight: 700;
      color: var(--text);
      display: flex;
      align-items: center;
      gap: 7px;
    }
    .muted { color: var(--text-muted); font-size: 12px; }

    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }
    .grid-4 { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; }
    body.mode-wide .grid-4 { grid-template-columns: repeat(4, 1fr); }
    body.mode-wide .two-col-wide {
      display: grid;
      grid-template-columns: 1.05fr 1fr;
      gap: 16px;
      align-items: start;
    }

    /* Chrono widget */
    .chrono-card {
      background: linear-gradient(135deg, #0F172A 0%, #1E293B 100%);
      color: #FFFFFF;
      border: none;
    }
    .chrono-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }
    .chrono-time {
      font-size: 34px;
      font-weight: 800;
      font-variant-numeric: tabular-nums;
      letter-spacing: -0.02em;
      line-height: 1.1;
    }
    .chrono-meta {
      font-size: 12px;
      color: #94A3B8;
      margin-top: 4px;
    }
    .chrono-actions {
      display: flex;
      gap: 8px;
      margin-top: 13px;
      flex-wrap: wrap;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      border: none;
      border-radius: var(--radius-sm);
      padding: 10px 14px;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.08s, background 0.15s, opacity 0.15s;
      font-family: inherit;
    }
    .btn:active { transform: scale(0.97); }
    .btn-block { width: 100%; }
    .btn-sm { padding: 7px 11px; font-size: 12px; border-radius: 8px; }
    .btn-primary { background: var(--primary); color: #FFFFFF; }
    .btn-primary:hover { background: var(--primary-dark); }
    .btn-success { background: var(--success); color: #FFFFFF; }
    .btn-warning { background: var(--warning); color: #FFFFFF; }
    .btn-danger { background: var(--danger); color: #FFFFFF; }
    .btn-danger-soft { background: var(--danger-soft); color: var(--danger); }
    .btn-ghost { background: var(--surface-alt); color: var(--text); border: 1px solid var(--border); }
    .btn-dark-ghost { background: rgba(255, 255, 255, 0.12); color: #FFFFFF; }

    /* Form elements */
    .field { margin-bottom: 11px; }
    .field:last-child { margin-bottom: 0; }
    .field label {
      display: block;
      font-size: 12px;
      font-weight: 600;
      color: var(--text-muted);
      margin-bottom: 5px;
    }
    .input, select, textarea {
      width: 100%;
      border: 1px solid var(--border);
      background: var(--surface-alt);
      color: var(--text);
      border-radius: var(--radius-sm);
      padding: 10px 11px;
      font-size: 15px;
      font-family: inherit;
      outline: none;
      transition: border-color 0.15s, background 0.15s;
    }
    .input:focus, select:focus, textarea:focus {
      border-color: var(--primary);
      background: #FFFFFF;
    }
    textarea { resize: vertical; min-height: 60px; }

    /* Segmented selector (1j / 0.5j / 0j) */
    .seg-group {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
      background: var(--surface-alt);
      padding: 4px;
      border-radius: 12px;
      border: 1px solid var(--border);
    }
    .seg-btn {
      border: none;
      background: transparent;
      padding: 9px 6px;
      border-radius: 9px;
      font-size: 13px;
      font-weight: 700;
      color: var(--text-muted);
      cursor: pointer;
      font-family: inherit;
      transition: 0.15s;
    }
    .seg-btn.active {
      background: var(--primary);
      color: #FFFFFF;
      box-shadow: 0 2px 6px rgba(37, 99, 235, 0.25);
    }
    .seg-btn[data-val="0"].active { background: #475569; box-shadow: none; }

    .seg-2 { grid-template-columns: 1fr 1fr; }

    /* Instant calc banner */
    .calc-banner {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 6px;
      background: linear-gradient(135deg, #EFF6FF 0%, #F0FDF4 100%);
      border: 1px solid #BFDBFE;
      border-radius: 12px;
      padding: 10px 8px;
      margin: 12px 0;
      text-align: center;
    }
    .calc-item .lbl {
      font-size: 10px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.03em;
      color: var(--text-muted);
    }
    .calc-item .val {
      font-size: 14px;
      font-weight: 800;
      color: var(--text);
      margin-top: 2px;
      font-variant-numeric: tabular-nums;
    }
    .calc-item .val.green { color: var(--success); }
    .calc-item .val.blue { color: var(--primary); }

    /* KPI tiles */
    .kpi {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px 13px;
      box-shadow: var(--shadow);
    }
    .kpi .kpi-lbl { font-size: 11px; font-weight: 600; color: var(--text-muted); }
    .kpi .kpi-val {
      font-size: 20px;
      font-weight: 800;
      margin-top: 3px;
      font-variant-numeric: tabular-nums;
      letter-spacing: -0.02em;
    }
    .kpi .kpi-sub { font-size: 11px; color: var(--text-muted); margin-top: 3px; }
    .progress-bar {
      height: 7px;
      background: #E2E8F0;
      border-radius: 999px;
      overflow: hidden;
      margin-top: 7px;
    }
    .progress-fill {
      height: 100%;
      background: linear-gradient(90deg, #2563EB, #10B981);
      border-radius: 999px;
      transition: width 0.3s;
    }

    /* Period Navigator */
    .period-nav {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }
    .period-label {
      font-size: 16px;
      font-weight: 800;
      text-transform: capitalize;
    }

    /* Bar Chart */
    .chart-wrap {
      display: flex;
      align-items: flex-end;
      gap: 4px;
      height: 148px;
      padding: 14px 4px 4px;
      overflow-x: auto;
    }
    .bar-col {
      flex: 1;
      min-width: 14px;
      display: flex;
      flex-direction: column;
      align-items: center;
      height: 100%;
      justify-content: flex-end;
      cursor: pointer;
    }
    .bar-track {
      width: 100%;
      max-width: 26px;
      flex: 1;
      display: flex;
      align-items: flex-end;
      justify-content: center;
    }
    .bar-fill {
      width: 100%;
      border-radius: 5px 5px 2px 2px;
      background: var(--primary);
      min-height: 2px;
      transition: height 0.25s, opacity 0.15s;
    }
    .bar-fill.empty { background: #E2E8F0; height: 3px !important; }
    .bar-fill.half { background: #38BDF8; }
    .bar-fill.off { background: #CBD5E1; }
    .bar-col:hover .bar-fill { opacity: 0.8; }
    .bar-lbl {
      font-size: 9px;
      font-weight: 600;
      color: var(--text-muted);
      margin-top: 4px;
      white-space: nowrap;
    }
    .chart-tooltip {
      font-size: 12px;
      background: #0F172A;
      color: #FFFFFF;
      padding: 6px 10px;
      border-radius: 8px;
      margin-top: 8px;
      display: none;
    }
    .chart-tooltip.show { display: block; }

    /* Client breakdown & lists */
    .row-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 10px 0;
      border-bottom: 1px solid var(--border);
    }
    .row-item:last-child { border-bottom: none; padding-bottom: 0; }
    .row-item.clickable { cursor: pointer; }
    .row-item.clickable:hover { background: var(--surface-alt); margin: 0 -8px; padding: 10px 8px; border-radius: 8px; }
    .dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      flex-shrink: 0;
    }
    .badge {
      display: inline-block;
      font-size: 11px;
      font-weight: 700;
      padding: 2px 8px;
      border-radius: 999px;
      background: var(--primary-soft);
      color: var(--primary);
    }
    .badge-gray { background: #E2E8F0; color: #475569; }
    .badge-green { background: var(--success-soft); color: var(--success); }
    .badge-purple { background: var(--purple-soft); color: var(--purple); }

    /* Subtabs in Base */
    .subtabs {
      display: flex;
      gap: 6px;
      margin-bottom: 12px;
      overflow-x: auto;
    }
    .subtab {
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text-muted);
      padding: 8px 12px;
      border-radius: 10px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      white-space: nowrap;
      font-family: inherit;
    }
    .subtab.active {
      background: #0F172A;
      color: #FFFFFF;
      border-color: #0F172A;
    }
    .subpanel { display: none; }
    .subpanel.active { display: block; }

    /* Spreadsheet table */
    .table-scroll {
      overflow-x: auto;
      border: 1px solid var(--border);
      border-radius: 12px;
      background: #FFFFFF;
    }
    table.sheet {
      width: 100%;
      border-collapse: collapse;
      font-size: 12px;
      white-space: nowrap;
    }
    table.sheet th {
      background: #F8FAFC;
      color: #334155;
      font-weight: 700;
      text-align: left;
      padding: 9px 10px;
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
    }
    table.sheet th.fx {
      background: #EFF6FF;
      color: #1D4ED8;
    }
    table.sheet td {
      padding: 8px 10px;
      border-bottom: 1px solid #F1F5F9;
      font-variant-numeric: tabular-nums;
    }
    table.sheet tr:hover td { background: #F8FAFC; }
    table.sheet td.num { text-align: right; font-weight: 600; }

    /* Chips */
    .chips { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 6px; }
    .chip {
      border: 1px solid var(--border);
      background: var(--surface-alt);
      color: var(--text);
      padding: 5px 10px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
      font-family: inherit;
    }
    .chip:hover { border-color: var(--primary); color: var(--primary); }

    /* Custom checkbox row */
    .check-row {
      display: flex;
      align-items: center;
      gap: 9px;
      padding: 9px 11px;
      background: var(--surface-alt);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      cursor: pointer;
    }
    .check-row input { width: 18px; height: 18px; accent-color: var(--primary); }

    /* Bottom Navigation */
    .tab-bar {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      background: rgba(255, 255, 255, 0.94);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-top: 1px solid var(--border);
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      padding: 6px 6px calc(6px + var(--safe-bottom));
      z-index: 30;
    }
    @media (min-width: 768px) {
      .tab-bar {
        position: sticky;
        bottom: 0;
      }
    }
    .tab-btn {
      border: none;
      background: transparent;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 3px;
      padding: 6px 4px;
      color: var(--text-muted);
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
      font-family: inherit;
    }
    .tab-btn svg { width: 21px; height: 21px; stroke: currentColor; fill: none; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }
    .tab-btn.active { color: var(--primary); }

    /* Toast */
    .toast {
      position: fixed;
      top: calc(16px + var(--safe-top));
      left: 50%;
      transform: translateX(-50%) translateY(-80px);
      background: #0F172A;
      color: #FFFFFF;
      padding: 10px 16px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 600;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.25);
      z-index: 100;
      transition: transform 0.25s ease;
      pointer-events: none;
      max-width: 90vw;
      text-align: center;
    }
    .toast.show { transform: translateX(-50%) translateY(0); }

    /* Modal (CRA PDF) */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.65);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 14px;
      z-index: 60;
    }
    .modal-backdrop.open { display: flex; }
    .modal-box {
      background: #FFFFFF;
      border-radius: 18px;
      width: 100%;
      max-width: 760px;
      max-height: 90vh;
      display: flex;
      flex-direction: column;
      overflow: hidden;
      box-shadow: 0 25px 60px rgba(0, 0, 0, 0.35);
    }
    .modal-head {
      padding: 14px 18px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }
    .modal-body {
      padding: 18px;
      overflow-y: auto;
      flex: 1;
    }
    .cra-sheet {
      background: #FFFFFF;
      color: #0F172A;
      font-size: 13px;
    }
    .cra-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 16px;
      border-bottom: 2px solid #0F172A;
      padding-bottom: 12px;
      margin-bottom: 14px;
    }
    .cra-summary {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      margin-bottom: 14px;
    }
    .cra-box {
      border: 1px solid #CBD5E1;
      border-radius: 8px;
      padding: 10px;
      background: #F8FAFC;
    }
    .cra-sigs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
      margin-top: 22px;
    }
    .sig-box {
      border: 1px dashed #94A3B8;
      border-radius: 8px;
      padding: 12px;
      min-height: 82px;
    }

    /* Print rules for CRA PDF */
    @media print {
      body { background: #FFFFFF !important; padding: 0 !important; }
      .desktop-toolbar, .app-shell, .toast, .no-print { display: none !important; }
      .modal-backdrop {
        position: static !important;
        display: block !important;
        background: none !important;
        padding: 0 !important;
      }
      .modal-box {
        box-shadow: none !important;
        max-height: none !important;
        max-width: 100% !important;
        border-radius: 0 !important;
      }
      .modal-head { display: none !important; }
      .modal-body { padding: 0 !important; overflow: visible !important; }
    }
  </style>
</head>
<body class="mode-phone">

  <!-- Desktop View Switcher -->
  <div class="desktop-toolbar no-print">
    <div class="brand-pill">
      <span>TJM Tracker</span>
      <span class="brand-badge">100 % Hors-ligne &amp; PWA iOS</span>
    </div>
    <div class="view-switcher">
      <button type="button" id="btnModePhone" class="active" onclick="setDesktopMode('phone')">Vue iPhone</button>
      <button type="button" id="btnModeWide" onclick="setDesktopMode('wide')">Vue Large (Tableur)</button>
    </div>
  </div>

  <div class="app-shell">
    <!-- Top Header -->
    <header class="app-header">
      <div>
        <div class="header-title">TJM Tracker</div>
        <div class="header-subtitle" id="headerSubtitle">Suivi présence &amp; revenus</div>
      </div>
      <div id="headerChronoBadge" class="status-chip">Hors-ligne prêt</div>
    </header>

    <!-- Main Views -->
    <main class="app-main">

      <!-- ==================== ONGLET 1 : POINTAGE ==================== -->
      <section id="view-pointage" class="view-panel active">
        <div class="two-col-wide">
          <div>
            <!-- Live Chrono -->
            <div class="card chrono-card">
              <div class="chrono-top">
                <div>
                  <div style="font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:0.06em;color:#94A3B8;">Pointage en direct</div>
                  <div class="chrono-time" id="chronoDisplay">00:00:00</div>
                  <div class="chrono-meta" id="chronoMeta">Prêt à démarrer votre journée</div>
                </div>
                <div style="text-align:right;font-size:11px;color:#94A3B8;" id="chronoBreakInfo"></div>
              </div>
              <div class="chrono-actions">
                <button type="button" class="btn btn-success" id="btnChronoStart" onclick="chronoStart()">▶ Pointer Arrivée</button>
                <button type="button" class="btn btn-warning" id="btnChronoPause" onclick="chronoTogglePause()" style="display:none;">⏸ Pause</button>
                <button type="button" class="btn btn-danger" id="btnChronoStop" onclick="chronoStop()" style="display:none;">■ Pointer Départ</button>
                <button type="button" class="btn btn-dark-ghost btn-sm" id="btnChronoCancel" onclick="chronoCancel()" style="display:none;">Annuler</button>
              </div>
            </div>

            <!-- Instant Calc Summary -->
            <div class="calc-banner">
              <div class="calc-item">
                <div class="lbl">Présence</div>
                <div class="val" id="calcHours">0h00</div>
              </div>
              <div class="calc-item">
                <div class="lbl">CA Brut</div>
                <div class="val blue" id="calcGross">0 €</div>
              </div>
              <div class="calc-item">
                <div class="lbl">Net Est.</div>
                <div class="val green" id="calcNet">0 €</div>
              </div>
              <div class="calc-item">
                <div class="lbl">Taux / h</div>
                <div class="val" id="calcHourly">—</div>
              </div>
            </div>
          </div>

          <!-- Entry Form -->
          <div class="card">
            <div class="card-header">
              <div class="card-title">Saisie de la journée</div>
              <span class="badge" id="entryStatusBadge">Nouvelle saisie</span>
            </div>

            <div class="grid-2">
              <div class="field">
                <label for="fDate">Date</label>
                <input type="date" id="fDate" class="input" onchange="loadEntryForDate(this.value)" />
              </div>
              <div class="field">
                <label for="fClient">Client / Mission</label>
                <select id="fClient" onchange="onClientChange()"></select>
              </div>
            </div>

            <div class="field">
              <label>Jour facturable</label>
              <div class="seg-group" id="dayFactorGroup">
                <button type="button" class="seg-btn active" data-val="1" onclick="setDayFactor(1)">1 j (Plein)</button>
                <button type="button" class="seg-btn" data-val="0.5" onclick="setDayFactor(0.5)">0,5 j (Demi)</button>
                <button type="button" class="seg-btn" data-val="0" onclick="setDayFactor(0)">0 j (Off)</button>
              </div>
            </div>

            <div class="grid-3">
              <div class="field">
                <label for="fStart">Arrivée</label>
                <input type="time" id="fStart" class="input" oninput="updateLiveCalc()" />
              </div>
              <div class="field">
                <label for="fEnd">Départ</label>
                <input type="time" id="fEnd" class="input" oninput="updateLiveCalc()" />
              </div>
              <div class="field">
                <label for="fBreak">Pause (min)</label>
                <input type="number" id="fBreak" class="input" min="0" max="480" step="5" oninput="updateLiveCalc()" />
              </div>
            </div>

            <div class="grid-2">
              <div class="field">
                <label for="fTjm">TJM du jour (€)</label>
                <input type="number" id="fTjm" class="input" min="0" step="10" oninput="updateLiveCalc()" />
              </div>
              <div class="field">
                <label for="fPlace">Mode / Lieu</label>
                <select id="fPlace">
                  <option value="Bureau">Bureau / Client</option>
                  <option value="Télétravail">Télétravail</option>
                  <option value="Déplacement">Déplacement</option>
                  <option value="Congé / Off">Congé / Off</option>
                </select>
              </div>
            </div>

            <!-- Dynamic custom fields container -->
            <div id="customFieldsForm"></div>

            <div class="field">
              <label for="fNote">Notes / Tâches réalisées</label>
              <textarea id="fNote" placeholder="Ex: Atelier architecture, livraison sprint 4..."></textarea>
            </div>

            <div style="display:flex;gap:8px;margin-top:12px;">
              <button type="button" class="btn btn-primary btn-block" onclick="saveCurrentEntry()">Enregistrer la journée</button>
              <button type="button" class="btn btn-danger-soft" id="btnDeleteEntry" onclick="deleteCurrentEntry()" style="display:none;">Supprimer</button>
            </div>
          </div>
        </div>
      </section>

      <!-- ==================== ONGLET 2 : MOIS / ANNÉE ==================== -->
      <section id="view-dashboard" class="view-panel">
        <div class="card">
          <div style="display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:10px;">
            <div class="seg-group seg-2" style="width:200px;">
              <button type="button" class="seg-btn active" id="btnPeriodMonth" onclick="setDashMode('month')">Mois</button>
              <button type="button" class="seg-btn" id="btnPeriodYear" onclick="setDashMode('year')">Année</button>
            </div>
            <div class="period-nav">
              <button type="button" class="btn btn-ghost btn-sm" onclick="shiftPeriod(-1)">◀</button>
              <span class="period-label" id="dashPeriodLabel">—</span>
              <button type="button" class="btn btn-ghost btn-sm" onclick="shiftPeriod(1)">▶</button>
            </div>
          </div>
        </div>

        <!-- KPIs -->
        <div class="grid-4" style="margin-bottom:13px;">
          <div class="kpi">
            <div class="kpi-lbl">Jours travaillés</div>
            <div class="kpi-val" id="kpiDays">0 j</div>
            <div class="kpi-sub" id="kpiDaysSub">Objectif : 20 j</div>
            <div class="progress-bar"><div class="progress-fill" id="kpiDaysBar" style="width:0%;"></div></div>
          </div>
          <div class="kpi">
            <div class="kpi-lbl">CA Brut période</div>
            <div class="kpi-val" style="color:var(--primary);" id="kpiGross">0 €</div>
            <div class="kpi-sub" id="kpiBonusSub">Dont frais/bonus : 0 €</div>
          </div>
          <div class="kpi">
            <div class="kpi-lbl">Net estimé</div>
            <div class="kpi-val" style="color:var(--success);" id="kpiNet">0 €</div>
            <div class="kpi-sub" id="kpiTaxSub">Charges : 23 %</div>
          </div>
          <div class="kpi">
            <div class="kpi-lbl">Présence &amp; Taux réel</div>
            <div class="kpi-val" id="kpiHours">0h00</div>
            <div class="kpi-sub" id="kpiHourlySub">— €/h · — h/j</div>
          </div>
        </div>

        <div class="two-col-wide">
          <!-- Chart -->
          <div class="card">
            <div class="card-header">
              <div class="card-title" id="chartTitle">Activité journalière</div>
              <span class="muted">Touchez une barre pour le détail</span>
            </div>
            <div class="chart-wrap" id="dashChart"></div>
            <div class="chart-tooltip" id="chartTooltip"></div>
          </div>

          <!-- Client breakdown & Export actions -->
          <div>
            <div class="card">
              <div class="card-header">
                <div class="card-title">Répartition par client</div>
              </div>
              <div id="clientBreakdown"></div>
            </div>

            <div class="card">
              <div class="card-header">
                <div class="card-title">Exports &amp; Facturation</div>
              </div>
              <div class="grid-2">
                <button type="button" class="btn btn-primary" onclick="openCraModal()">Générer CRA (PDF)</button>
                <button type="button" class="btn btn-ghost" onclick="exportCSV()">Exporter Excel (.csv)</button>
              </div>
            </div>
          </div>
        </div>

        <!-- History -->
        <div class="card">
          <div class="card-header">
            <div class="card-title">Historique de la période</div>
            <span class="muted" id="historyCount">0 entrée</span>
          </div>
          <div id="dashHistory"></div>
        </div>
      </section>

      <!-- ==================== ONGLET 3 : BASE (APPSHEET / GLIDE) ==================== -->
      <section id="view-base" class="view-panel">
        <div class="subtabs">
          <button type="button" class="subtab active" data-sub="journal" onclick="setBaseTab('journal')">Journal_Presence</button>
          <button type="button" class="subtab" data-sub="clients" onclick="setBaseTab('clients')">Clients_Missions</button>
          <button type="button" class="subtab" data-sub="columns" onclick="setBaseTab('columns')">Colonnes +</button>
        </div>

        <!-- Subpanel 1: Journal Table -->
        <div id="sub-journal" class="subpanel active">
          <div class="card">
            <div class="card-header" style="flex-wrap:wrap;">
              <div class="card-title">Table Journal_Presence <span class="badge badge-purple" id="tableRowCount">0</span></div>
              <div style="display:flex;gap:6px;flex:1;justify-content:flex-end;min-width:200px;">
                <input type="text" id="tableSearch" class="input" placeholder="Filtrer par date, client, note..." style="padding:7px 10px;font-size:13px;max-width:240px;" oninput="renderJournalTable()" />
                <button type="button" class="btn btn-ghost btn-sm" onclick="exportCSV()">CSV</button>
              </div>
            </div>
            <div class="table-scroll">
              <table class="sheet" id="journalTable"></table>
            </div>
            <div class="muted" style="margin-top:8px;">Les colonnes bleues <strong>f(x)</strong> sont recalculées automatiquement. Cliquez sur une ligne pour la modifier.</div>
          </div>
        </div>

        <!-- Subpanel 2: Clients -->
        <div id="sub-clients" class="subpanel">
          <div class="two-col-wide">
            <div class="card">
              <div class="card-header">
                <div class="card-title" id="clientFormTitle">Ajouter un client / mission</div>
              </div>
              <input type="hidden" id="cEditId" value="" />
              <div class="field">
                <label for="cName">Nom du client ou de la mission</label>
                <input type="text" id="cName" class="input" placeholder="Ex: Acme Corp — Audit" />
              </div>
              <div class="grid-2">
                <div class="field">
                  <label for="cTjm">TJM par défaut (€)</label>
                  <input type="number" id="cTjm" class="input" min="0" step="10" placeholder="600" />
                </div>
                <div class="field">
                  <label for="cColor">Couleur</label>
                  <input type="color" id="cColor" class="input" value="#2563EB" style="height:42px;padding:4px;" />
                </div>
              </div>
              <div style="display:flex;gap:8px;">
                <button type="button" class="btn btn-primary btn-block" onclick="saveClient()">Enregistrer client</button>
                <button type="button" class="btn btn-ghost" id="btnCancelClientEdit" onclick="resetClientForm()" style="display:none;">Annuler</button>
              </div>
            </div>

            <div class="card">
              <div class="card-header">
                <div class="card-title">Table Clients_Missions</div>
              </div>
              <div id="clientsList"></div>
            </div>
          </div>
        </div>

        <!-- Subpanel 3: Custom Columns -->
        <div id="sub-columns" class="subpanel">
          <div class="two-col-wide">
            <div class="card">
              <div class="card-header">
                <div class="card-title">Nouvelle colonne personnalisée</div>
              </div>
              <div class="muted" style="margin-bottom:10px;">Chaque colonne ajoutée ici apparaît immédiatement dans le formulaire <strong>Pointage</strong>, la table <strong>Journal_Presence</strong> et l'export <strong>CSV</strong>.</div>
              <div class="field">
                <label for="colName">Nom de la colonne</label>
                <input type="text" id="colName" class="input" placeholder="Ex: Frais repas, Astreinte, Ticket..." />
              </div>
              <div class="field">
                <label for="colType">Type de données</label>
                <select id="colType" onchange="toggleColOptionsField()">
                  <option value="text">Texte</option>
                  <option value="number">Nombre</option>
                  <option value="money">Frais / Bonus (€ ajouté au CA)</option>
                  <option value="select">Liste déroulante</option>
                  <option value="boolean">Case à cocher (Oui/Non)</option>
                </select>
              </div>
              <div class="field" id="colOptionsWrap" style="display:none;">
                <label for="colOptions">Options (séparées par des virgules)</label>
                <input type="text" id="colOptions" class="input" placeholder="Ex: Standard, Urgent, Astreinte" />
              </div>
              <button type="button" class="btn btn-primary btn-block" onclick="addCustomColumn()">+ Ajouter la colonne</button>
            </div>

            <div class="card">
              <div class="card-header">
                <div class="card-title">Colonnes actives</div>
              </div>
              <div id="customColsList"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- ==================== ONGLET 4 : RÉGLAGES ==================== -->
      <section id="view-settings" class="view-panel">
        <div class="two-col-wide">
          <div class="card">
            <div class="card-header">
              <div class="card-title">Paramètres financiers &amp; horaires</div>
            </div>
            <div class="field">
              <label for="sOwner">Votre nom / Société (pour le CRA PDF)</label>
              <input type="text" id="sOwner" class="input" placeholder="Ex: Alex Martin — Consultant Indépendant" />
            </div>
            <div class="grid-2">
              <div class="field">
                <label for="sDefaultTjm">TJM par défaut (€)</label>
                <input type="number" id="sDefaultTjm" class="input" min="0" step="10" />
              </div>
              <div class="field">
                <label for="sGoalDays">Objectif jours / mois</label>
                <input type="number" id="sGoalDays" class="input" min="1" max="31" step="0.5" />
              </div>
            </div>
            <div class="field">
              <label for="sTaxRate">Taux estimé de charges (%)</label>
              <input type="number" id="sTaxRate" class="input" min="0" max="80" step="0.5" />
              <div class="chips">
                <button type="button" class="chip" onclick="setTaxPreset(0)">0 % Brut</button>
                <button type="button" class="chip" onclick="setTaxPreset(23)">23 % Micro</button>
                <button type="button" class="chip" onclick="setTaxPreset(45)">45 % Société</button>
              </div>
            </div>
            <div class="grid-3">
              <div class="field">
                <label for="sDefStart">Arrivée défaut</label>
                <input type="time" id="sDefStart" class="input" />
              </div>
              <div class="field">
                <label for="sDefEnd">Départ défaut</label>
                <input type="time" id="sDefEnd" class="input" />
              </div>
              <div class="field">
                <label for="sDefBreak">Pause (min)</label>
                <input type="number" id="sDefBreak" class="input" min="0" step="5" />
              </div>
            </div>
            <button type="button" class="btn btn-primary btn-block" onclick="saveSettings()">Enregistrer les réglages</button>
          </div>

          <div>
            <div class="card">
              <div class="card-header">
                <div class="card-title">Sauvegarde &amp; Restauration (JSON)</div>
              </div>
              <div class="muted" style="margin-bottom:10px;">Toutes vos données restent stockées localement sur votre appareil. Exportez régulièrement une sauvegarde `.json` pour ne jamais rien perdre.</div>
              <div class="grid-2" style="margin-bottom:10px;">
                <button type="button" class="btn btn-primary" onclick="exportBackupJSON()">Télécharger sauvegarde</button>
                <label class="btn btn-ghost" style="cursor:pointer;">
                  Restaurer JSON
                  <input type="file" accept=".json,application/json" style="display:none;" onchange="importBackupJSON(event)" />
                </label>
              </div>
              <div style="display:flex;gap:8px;flex-wrap:wrap;padding-top:10px;border-top:1px solid var(--border);">
                <button type="button" class="btn btn-ghost btn-sm" onclick="loadDemoData()">Charger données démo</button>
                <button type="button" class="btn btn-danger-soft btn-sm" onclick="clearAllEntries()">Effacer le journal</button>
              </div>
            </div>

            <div class="card">
              <div class="card-header">
                <div class="card-title">Installer sur l'écran d'accueil iPhone</div>
              </div>
              <ol style="margin:0;padding-left:18px;font-size:13px;color:var(--text-muted);line-height:1.6;">
                <li>Hébergez ce fichier <strong>tjm_tracker.html</strong> gratuitement (ex: <em>Netlify Drop</em> ou <em>GitHub Pages</em>) afin de disposer d'une adresse HTTPS.</li>
                <li>Ouvrez le lien dans <strong>Safari</strong> sur votre iPhone.</li>
                <li>Touchez l'icône <strong>Partager</strong> (carré avec flèche vers le haut) puis <strong>Sur l'écran d'accueil</strong>.</li>
                <li>L'app se lance ensuite en plein écran comme une vraie app iPhone, même sans connexion internet.</li>
              </ol>
            </div>
          </div>
        </div>
      </section>

    </main>

    <!-- Bottom Tab Bar -->
    <nav class="tab-bar no-print">
      <button type="button" class="tab-btn active" data-tab="pointage" onclick="switchTab('pointage')">
        <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><polyline points="12 7 12 12 15 15"/></svg>
        <span>Pointage</span>
      </button>
      <button type="button" class="tab-btn" data-tab="dashboard" onclick="switchTab('dashboard')">
        <svg viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
        <span>Mois</span>
      </button>
      <button type="button" class="tab-btn" data-tab="base" onclick="switchTab('base')">
        <svg viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="2"/><line x1="3" y1="9" x2="21" y2="9"/><line x1="3" y1="15" x2="21" y2="15"/><line x1="9" y1="3" x2="9" y2="21"/></svg>
        <span>Base</span>
      </button>
      <button type="button" class="tab-btn" data-tab="settings" onclick="switchTab('settings')">
        <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09a1.65 1.65 0 0 0-1-1.51 1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09a1.65 1.65 0 0 0 1.51-1 1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33h.01a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51h.01a1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82v.01a1.65 1.65 0 0 0 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>
        <span>Réglages</span>
      </button>
    </nav>
  </div>

  <!-- Toast -->
  <div class="toast" id="toast"></div>

  <!-- CRA PDF Modal -->
  <div class="modal-backdrop" id="craModal" onclick="if(event.target===this) closeCraModal()">
    <div class="modal-box">
      <div class="modal-head no-print">
        <div style="display:flex;align-items:center;gap:10px;flex-wrap:wrap;">
          <strong>Aperçu CRA (Compte Rendu d'Activité)</strong>
          <select id="craClientFilter" class="input" style="width:auto;padding:5px 9px;font-size:12px;" onchange="renderCraContent()"></select>
        </div>
        <div style="display:flex;gap:8px;">
          <button type="button" class="btn btn-primary btn-sm" onclick="window.print()">Imprimer / PDF</button>
          <button type="button" class="btn btn-ghost btn-sm" onclick="closeCraModal()">Fermer</button>
        </div>
      </div>
      <div class="modal-body">
        <div class="cra-sheet" id="craSheetContent"></div>
      </div>
    </div>
  </div>

  <script>
    const STORAGE_KEY = 'tjm_tracker_v2_data';

    const DEFAULT_STATE = {
      settings: {
        ownerName: 'Consultant Indépendant',
        defaultTjm: 600,
        taxRate: 23,
        goalDays: 20,
        defaultStart: '09:00',
        defaultEnd: '18:00',
        defaultBreak: 60
      },
      clients: [
        { id: 'c1', name: 'Client Principal', tjm: 600, color: '#2563EB' },
        { id: 'c2', name: 'Mission Conseil', tjm: 750, color: '#059669' }
      ],
      customColumns: [
        { id: 'col_frais', name: 'Frais / Bonus', type: 'money', options: [] }
      ],
      entries: [],
      chrono: {
        running: false,
        paused: false,
        startTs: null,
        pauseStartTs: null,
        totalPauseMs: 0,
        dateStr: null
      }
    };

    let state = loadState();
    let currentDayFactor = 1;
    let dashMode = 'month'; // 'month' | 'year'
    let dashDate = new Date();
    let chronoInterval = null;

    // ==================== PERSISTENCE ====================
    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) {
          const init = JSON.parse(JSON.stringify(DEFAULT_STATE));
          return init;
        }
        const parsed = JSON.parse(raw);
        return {
          settings: Object.assign({}, DEFAULT_STATE.settings, parsed.settings || {}),
          clients: Array.isArray(parsed.clients) && parsed.clients.length ? parsed.clients : JSON.parse(JSON.stringify(DEFAULT_STATE.clients)),
          customColumns: Array.isArray(parsed.customColumns) ? parsed.customColumns : [],
          entries: Array.isArray(parsed.entries) ? parsed.entries : [],
          chrono: Object.assign({}, DEFAULT_STATE.chrono, parsed.chrono || {})
        };
      } catch (e) {
        return JSON.parse(JSON.stringify(DEFAULT_STATE));
      }
    }

    function persist() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        showToast('Impossible de sauvegarder (stockage plein)');
      }
    }

    // ==================== UTILS ====================
    function todayStr() {
      const d = new Date();
      return d.getFullYear() + '-' + String(d.getMonth() + 1).padStart(2, '0') + '-' + String(d.getDate()).padStart(2, '0');
    }

    function fmtTimeFromDate(d) {
      return String(d.getHours()).padStart(2, '0') + ':' + String(d.getMinutes()).padStart(2, '0');
    }

    function parseMinutes(hhmm) {
      if (!hhmm || !hhmm.includes(':')) return 0;
      const [h, m] = hhmm.split(':').map(Number);
      return (h || 0) * 60 + (m || 0);
    }

    function calcPresenceMinutes(start, end, breakMin) {
      if (!start || !end) return 0;
      let diff = parseMinutes(end) - parseMinutes(start);
      if (diff < 0) diff += 24 * 60;
      return Math.max(0, diff - (Number(breakMin) || 0));
    }

    function fmtHours(mins) {
      const m = Math.max(0, Math.round(mins));
      const h = Math.floor(m / 60);
      const r = m % 60;
      return h + 'h' + String(r).padStart(2, '0');
    }

    function fmtEuro(val) {
      return new Intl.NumberFormat('fr-FR', { style: 'currency', currency: 'EUR', maximumFractionDigits: 0 }).format(val || 0);
    }

    function fmtNum(val, dec = 1) {
      return new Intl.NumberFormat('fr-FR', { maximumFractionDigits: dec }).format(val || 0);
    }

    function escapeHtml(str) {
      return String(str == null ? '' : str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function getClient(id) {
      return state.clients.find(c => c.id === id) || state.clients[0] || { id: '', name: 'Sans client', tjm: state.settings.defaultTjm, color: '#64748B' };
    }

    function computeEntryMetrics(entry) {
      const mins = entry.dayFactor === 0 && !entry.startTime ? 0 : calcPresenceMinutes(entry.startTime, entry.endTime, entry.breakMin);
      const hours = mins / 60;
      const baseGross = (Number(entry.dayFactor) || 0) * (Number(entry.tjm) || 0);
      let bonus = 0;
      const cf = entry.custom || {};
      state.customColumns.forEach(col => {
        if (col.type === 'money') {
          bonus += Number(cf[col.id]) || 0;
        }
      });
      const gross = baseGross + bonus;
      const taxRate = Number(state.settings.taxRate) || 0;
      const net = gross * (1 - taxRate / 100);
      const hourly = hours > 0 ? gross / hours : 0;
      return { mins, hours, baseGross, bonus, gross, net, hourly };
    }

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.add('show');
      clearTimeout(el._t);
      el._t = setTimeout(() => el.classList.remove('show'), 2500);
    }

    // ==================== NAVIGATION & LAYOUT ====================
    function setDesktopMode(mode) {
      document.body.classList.remove('mode-phone', 'mode-wide');
      document.body.classList.add(mode === 'wide' ? 'mode-wide' : 'mode-phone');
      document.getElementById('btnModePhone').classList.toggle('active', mode !== 'wide');
      document.getElementById('btnModeWide').classList.toggle('active', mode === 'wide');
    }

    function switchTab(tab) {
      document.querySelectorAll('.view-panel').forEach(p => p.classList.remove('active'));
      document.getElementById('view-' + tab).classList.add('active');
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.toggle('active', b.dataset.tab === tab));

      if (tab === 'dashboard') renderDashboard();
      if (tab === 'base') {
        renderJournalTable();
        renderClientsList();
        renderCustomColsList();
      }
      if (tab === 'settings') populateSettingsForm();
    }

    function setBaseTab(sub) {
      document.querySelectorAll('.subtab').forEach(b => b.classList.toggle('active', b.dataset.sub === sub));
      document.querySelectorAll('.subpanel').forEach(p => p.classList.remove('active'));
      document.getElementById('sub-' + sub).classList.add('active');
    }

    // ==================== PERSISTENT CHRONO ====================
    function chronoStart() {
      const now = Date.now();
      state.chrono = {
        running: true,
        paused: false,
        startTs: now,
        pauseStartTs: null,
        totalPauseMs: 0,
        dateStr: todayStr()
      };
      persist();
      document.getElementById('fDate').value = state.chrono.dateStr;
      loadEntryForDate(state.chrono.dateStr);
      document.getElementById('fStart').value = fmtTimeFromDate(new Date(now));
      updateLiveCalc();
      updateChronoUI();
      showToast('Arrivée pointée à ' + fmtTimeFromDate(new Date(now)));
    }

    function chronoTogglePause() {
      if (!state.chrono.running) return;
      const now = Date.now();
      if (!state.chrono.paused) {
        state.chrono.paused = true;
        state.chrono.pauseStartTs = now;
        showToast('Pause démarrée');
      } else {
        state.chrono.totalPauseMs += Math.max(0, now - (state.chrono.pauseStartTs || now));
        state.chrono.paused = false;
        state.chrono.pauseStartTs = null;
        showToast('Reprise du travail');
      }
      persist();
      updateChronoUI();
    }

    function chronoStop() {
      if (!state.chrono.running) return;
      const now = Date.now();
      let totalPauseMs = state.chrono.totalPauseMs || 0;
      if (state.chrono.paused && state.chrono.pauseStartTs) {
        totalPauseMs += Math.max(0, now - state.chrono.pauseStartTs);
      }
      const startD = new Date(state.chrono.startTs);
      const endD = new Date(now);
      const breakMins = Math.round(totalPauseMs / 60000);
      const dateStr = state.chrono.dateStr || todayStr();

      state.chrono = Object.assign({}, DEFAULT_STATE.chrono);
      persist();

      document.getElementById('fDate').value = dateStr;
      loadEntryForDate(dateStr);
      document.getElementById('fStart').value = fmtTimeFromDate(startD);
      document.getElementById('fEnd').value = fmtTimeFromDate(endD);
      document.getElementById('fBreak').value = breakMins;
      updateLiveCalc();
      updateChronoUI();
      showToast('Départ pointé — pensez à enregistrer la journée !');
    }

    function chronoCancel() {
      if (!confirm('Annuler le chronomètre en cours ?')) return;
      state.chrono = Object.assign({}, DEFAULT_STATE.chrono);
      persist();
      updateChronoUI();
      showToast('Chronomètre annulé');
    }

    function updateChronoUI() {
      const c = state.chrono;
      const display = document.getElementById('chronoDisplay');
      const meta = document.getElementById('chronoMeta');
      const breakInfo = document.getElementById('chronoBreakInfo');
      const badge = document.getElementById('headerChronoBadge');

      const bStart = document.getElementById('btnChronoStart');
      const bPause = document.getElementById('btnChronoPause');
      const bStop = document.getElementById('btnChronoStop');
      const bCancel = document.getElementById('btnChronoCancel');

      if (!c.running || !c.startTs) {
        display.textContent = '00:00:00';
        meta.textContent = 'Prêt à démarrer votre journée';
        breakInfo.textContent = '';
        bStart.style.display = 'inline-flex';
        bPause.style.display = 'none';
        bStop.style.display = 'none';
        bCancel.style.display = 'none';
        badge.className = 'status-chip';
        badge.innerHTML = 'Hors-ligne prêt';
        return;
      }

      const now = Date.now();
      const currentPauseMs = (c.totalPauseMs || 0) + (c.paused && c.pauseStartTs ? Math.max(0, now - c.pauseStartTs) : 0);
      const workedMs = Math.max(0, now - c.startTs - currentPauseMs);

      const totalSec = Math.floor(workedMs / 1000);
      const h = Math.floor(totalSec / 3600);
      const m = Math.floor((totalSec % 3600) / 60);
      const s = totalSec % 60;
      display.textContent = String(h).padStart(2, '0') + ':' + String(m).padStart(2, '0') + ':' + String(s).padStart(2, '0');

      const startStr = fmtTimeFromDate(new Date(c.startTs));
      meta.textContent = c.paused ? 'En pause (démarré à ' + startStr + ')' : 'En cours depuis ' + startStr;
      breakInfo.textContent = currentPauseMs >= 60000 ? 'Pause : ' + Math.round(currentPauseMs / 60000) + ' min' : '';

      bStart.style.display = 'none';
      bPause.style.display = 'inline-flex';
      bPause.textContent = c.paused ? '▶ Reprendre' : '⏸ Pause';
      bStop.style.display = 'inline-flex';
      bCancel.style.display = 'inline-flex';

      if (c.paused) {
        badge.className = 'status-chip paused';
        badge.innerHTML = '⏸ En pause';
      } else {
        badge.className = 'status-chip live';
        badge.innerHTML = '<span class="pulse-dot"></span> ' + String(h).padStart(2, '0') + ':' + String(m).padStart(2, '0');
      }
    }

    // ==================== POINTAGE FORM ====================
    function populateClientSelect() {
      const sel = document.getElementById('fClient');
      const prev = sel.value;
      sel.innerHTML = state.clients.map(c =>
        '<option value="' + escapeHtml(c.id) + '">' + escapeHtml(c.name) + ' (' + c.tjm + ' €)</option>'
      ).join('');
      if (prev && state.clients.some(c => c.id === prev)) sel.value = prev;
    }

    function renderCustomFieldsForm(values = {}) {
      const wrap = document.getElementById('customFieldsForm');
      if (!state.customColumns.length) {
        wrap.innerHTML = '';
        return;
      }
      wrap.innerHTML = state.customColumns.map(col => {
        const val = values[col.id] != null ? values[col.id] : '';
        if (col.type === 'boolean') {
          return `<div class="field">
            <label class="check-row">
              <input type="checkbox" data-cf="${escapeHtml(col.id)}" ${val ? 'checked' : ''} onchange="updateLiveCalc()" />
              <span style="font-size:13px;font-weight:600;color:var(--text);">${escapeHtml(col.name)}</span>
            </label>
          </div>`;
        }
        if (col.type === 'select') {
          const opts = ['<option value="">— Sélectionner —</option>']
            .concat((col.options || []).map(o => `<option value="${escapeHtml(o)}" ${val === o ? 'selected' : ''}>${escapeHtml(o)}</option>`));
          return `<div class="field">
            <label>${escapeHtml(col.name)}</label>
            <select data-cf="${escapeHtml(col.id)}" onchange="updateLiveCalc()">${opts.join('')}</select>
          </div>`;
        }
        const inputType = (col.type === 'number' || col.type === 'money') ? 'number' : 'text';
        const suffix = col.type === 'money' ? ' (€ ajouté au CA)' : '';
        return `<div class="field">
          <label>${escapeHtml(col.name)}${suffix}</label>
          <input type="${inputType}" step="any" class="input" data-cf="${escapeHtml(col.id)}" value="${escapeHtml(val)}" placeholder="${col.type === 'money' ? '0' : ''}" oninput="updateLiveCalc()" />
        </div>`;
      }).join('');
    }

    function readCustomFieldValues() {
      const out = {};
      state.customColumns.forEach(col => {
        const el = document.querySelector('[data-cf="' + col.id + '"]');
        if (!el) return;
        if (col.type === 'boolean') out[col.id] = el.checked;
        else if (col.type === 'number' || col.type === 'money') out[col.id] = el.value === '' ? 0 : Number(el.value);
        else out[col.id] = el.value.trim();
      });
      return out;
    }

    function setDayFactor(val) {
      currentDayFactor = val;
      document.querySelectorAll('#dayFactorGroup .seg-btn').forEach(b => {
        b.classList.toggle('active', Number(b.dataset.val) === val);
      });
      if (val === 0) {
        document.getElementById('fPlace').value = 'Congé / Off';
      } else if (document.getElementById('fPlace').value === 'Congé / Off') {
        document.getElementById('fPlace').value = 'Bureau';
      }
      updateLiveCalc();
    }

    function onClientChange() {
      const client = getClient(document.getElementById('fClient').value);
      if (client) document.getElementById('fTjm').value = client.tjm;
      updateLiveCalc();
    }

    function loadEntryForDate(dateStr) {
      populateClientSelect();
      const existing = state.entries.find(e => e.date === dateStr);
      const badge = document.getElementById('entryStatusBadge');
      const delBtn = document.getElementById('btnDeleteEntry');

      if (existing) {
        badge.textContent = 'Enregistré';
        badge.className = 'badge badge-green';
        delBtn.style.display = 'inline-flex';
        document.getElementById('fClient').value = existing.clientId || (state.clients[0] ? state.clients[0].id : '');
        setDayFactor(Number(existing.dayFactor));
        document.getElementById('fStart').value = existing.startTime || '';
        document.getElementById('fEnd').value = existing.endTime || '';
        document.getElementById('fBreak').value = existing.breakMin != null ? existing.breakMin : state.settings.defaultBreak;
        document.getElementById('fTjm').value = existing.tjm != null ? existing.tjm : state.settings.defaultTjm;
        document.getElementById('fPlace').value = existing.place || 'Bureau';
        document.getElementById('fNote').value = existing.note || '';
        renderCustomFieldsForm(existing.custom || {});
      } else {
        badge.textContent = 'Nouvelle saisie';
        badge.className = 'badge';
        delBtn.style.display = 'none';
        const defClient = state.clients[0];
        if (defClient) document.getElementById('fClient').value = defClient.id;
        setDayFactor(1);
        document.getElementById('fStart').value = state.settings.defaultStart;
        document.getElementById('fEnd').value = state.settings.defaultEnd;
        document.getElementById('fBreak').value = state.settings.defaultBreak;
        document.getElementById('fTjm').value = defClient ? defClient.tjm : state.settings.defaultTjm;
        document.getElementById('fPlace').value = 'Bureau';
        document.getElementById('fNote').value = '';
        renderCustomFieldsForm({});
      }
      updateLiveCalc();
    }

    function updateLiveCalc() {
      const draft = {
        dayFactor: currentDayFactor,
        startTime: document.getElementById('fStart').value,
        endTime: document.getElementById('fEnd').value,
        breakMin: Number(document.getElementById('fBreak').value) || 0,
        tjm: Number(document.getElementById('fTjm').value) || 0,
        custom: readCustomFieldValues()
      };
      const m = computeEntryMetrics(draft);
      document.getElementById('calcHours').textContent = fmtHours(m.mins);
      document.getElementById('calcGross').textContent = fmtEuro(m.gross);
      document.getElementById('calcNet').textContent = fmtEuro(m.net);
      document.getElementById('calcHourly').textContent = m.hourly > 0 ? Math.round(m.hourly) + ' €/h' : '—';
    }

    function saveCurrentEntry() {
      const date = document.getElementById('fDate').value;
      if (!date) return showToast('Choisissez une date');
      const entry = {
        date,
        clientId: document.getElementById('fClient').value,
        dayFactor: currentDayFactor,
        startTime: document.getElementById('fStart').value,
        endTime: document.getElementById('fEnd').value,
        breakMin: Number(document.getElementById('fBreak').value) || 0,
        tjm: Number(document.getElementById('fTjm').value) || 0,
        place: document.getElementById('fPlace').value,
        note: document.getElementById('fNote').value.trim(),
        custom: readCustomFieldValues()
      };
      const idx = state.entries.findIndex(e => e.date === date);
      if (idx >= 0) state.entries[idx] = entry;
      else state.entries.push(entry);
      state.entries.sort((a, b) => b.date.localeCompare(a.date));
      persist();
      loadEntryForDate(date);
      showToast('Journée du ' + date.split('-').reverse().join('/') + ' enregistrée');
    }

    function deleteCurrentEntry() {
      const date = document.getElementById('fDate').value;
      if (!confirm('Supprimer la saisie du ' + date.split('-').reverse().join('/') + ' ?')) return;
      state.entries = state.entries.filter(e => e.date !== date);
      persist();
      loadEntryForDate(date);
      showToast('Entrée supprimée');
    }

    function openEntryToEdit(dateStr) {
      switchTab('pointage');
      document.getElementById('fDate').value = dateStr;
      loadEntryForDate(dateStr);
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // ==================== DASHBOARD (MONTH / YEAR) ====================
    function setDashMode(mode) {
      dashMode = mode;
      document.getElementById('btnPeriodMonth').classList.toggle('active', mode === 'month');
      document.getElementById('btnPeriodYear').classList.toggle('active', mode === 'year');
      renderDashboard();
    }

    function shiftPeriod(delta) {
      if (dashMode === 'month') {
        dashDate = new Date(dashDate.getFullYear(), dashDate.getMonth() + delta, 1);
      } else {
        dashDate = new Date(dashDate.getFullYear() + delta, dashDate.getMonth(), 1);
      }
      renderDashboard();
    }

    function getFilteredPeriodEntries() {
      const y = dashDate.getFullYear();
      const m = dashDate.getMonth() + 1;
      const prefix = dashMode === 'month' ? (y + '-' + String(m).padStart(2, '0')) : String(y);
      return state.entries.filter(e => e.date.startsWith(prefix)).sort((a, b) => a.date.localeCompare(b.date));
    }

    function renderDashboard() {
      const y = dashDate.getFullYear();
      const m = dashDate.getMonth();
      const label = dashMode === 'month'
        ? dashDate.toLocaleDateString('fr-FR', { month: 'long', year: 'numeric' })
        : 'Année ' + y;
      document.getElementById('dashPeriodLabel').textContent = label;
      document.getElementById('headerSubtitle').textContent = label;

      const entries = getFilteredPeriodEntries();
      let totalDays = 0, totalMins = 0, totalGross = 0, totalBonus = 0, totalNet = 0, workedEntriesCount = 0;

      entries.forEach(e => {
        const met = computeEntryMetrics(e);
        totalDays += Number(e.dayFactor) || 0;
        totalMins += met.mins;
        totalGross += met.gross;
        totalBonus += met.bonus;
        totalNet += met.net;
        if (met.mins > 0) workedEntriesCount++;
      });

      const goal = dashMode === 'month' ? state.settings.goalDays : state.settings.goalDays * 11;
      const pct = goal > 0 ? Math.min(100, Math.round((totalDays / goal) * 100)) : 0;
      const avgHourly = totalMins > 0 ? totalGross / (totalMins / 60) : 0;
      const avgHoursDay = workedEntriesCount > 0 ? (totalMins / 60) / workedEntriesCount : 0;

      document.getElementById('kpiDays').textContent = fmtNum(totalDays, 1) + ' j';
      document.getElementById('kpiDaysSub').textContent = 'Objectif : ' + fmtNum(goal, 1) + ' j (' + pct + ' %)';
      document.getElementById('kpiDaysBar').style.width = pct + '%';

      document.getElementById('kpiGross').textContent = fmtEuro(totalGross);
      document.getElementById('kpiBonusSub').textContent = 'Dont frais/bonus : ' + fmtEuro(totalBonus);

      document.getElementById('kpiNet').textContent = fmtEuro(totalNet);
      document.getElementById('kpiTaxSub').textContent = 'Charges estimées : ' + state.settings.taxRate + ' %';

      document.getElementById('kpiHours').textContent = fmtHours(totalMins);
      document.getElementById('kpiHourlySub').textContent = (avgHourly ? Math.round(avgHourly) + ' €/h' : '— €/h') + ' · ' + (avgHoursDay ? fmtNum(avgHoursDay, 1) + ' h/j' : '—');

      renderDashChart(entries, y, m);
      renderClientBreakdown(entries, totalGross);
      renderDashHistory(entries);
    }

    function renderDashChart(entries, y, m) {
      const chart = document.getElementById('dashChart');
      const tooltip = document.getElementById('chartTooltip');
      tooltip.classList.remove('show');
      const bars = [];

      if (dashMode === 'month') {
        document.getElementById('chartTitle').textContent = 'Revenus & jours par date';
        const daysInMonth = new Date(y, m + 1, 0).getDate();
        const byDate = {};
        entries.forEach(e => byDate[e.date] = e);
        for (let d = 1; d <= daysInMonth; d++) {
          const ds = y + '-' + String(m + 1).padStart(2, '0') + '-' + String(d).padStart(2, '0');
          const e = byDate[ds];
          const met = e ? computeEntryMetrics(e) : null;
          bars.push({
            lbl: String(d),
            val: met ? met.gross : 0,
            cls: !e ? 'empty' : (e.dayFactor === 0 ? 'off' : (e.dayFactor < 1 ? 'half' : '')),
            tip: e
              ? ds.split('-').reverse().join('/') + ' · ' + getClient(e.clientId).name + ' · ' + e.dayFactor + ' j · ' + fmtHours(met.mins) + ' · ' + fmtEuro(met.gross)
              : ds.split('-').reverse().join('/') + ' · Aucune saisie'
          });
        }
      } else {
        document.getElementById('chartTitle').textContent = 'CA Brut par mois';
        const months = ['Jan', 'Fév', 'Mar', 'Avr', 'Mai', 'Juin', 'Juil', 'Août', 'Sep', 'Oct', 'Nov', 'Déc'];
        for (let i = 0; i < 12; i++) {
          const pref = y + '-' + String(i + 1).padStart(2, '0');
          const list = entries.filter(e => e.date.startsWith(pref));
          let sum = 0, days = 0, mins = 0;
          list.forEach(e => { const met = computeEntryMetrics(e); sum += met.gross; days += Number(e.dayFactor) || 0; mins += met.mins; });
          bars.push({
            lbl: months[i],
            val: sum,
            cls: sum === 0 ? 'empty' : '',
            tip: months[i] + ' ' + y + ' · ' + fmtNum(days, 1) + ' j · ' + fmtHours(mins) + ' · ' + fmtEuro(sum)
          });
        }
      }

      const maxVal = Math.max(1, ...bars.map(b => b.val));
      chart.innerHTML = bars.map((b, idx) => {
        const hPct = b.val > 0 ? Math.max(8, Math.round((b.val / maxVal) * 100)) : 2;
        return `<div class="bar-col" onclick="showChartTip(${idx})" data-tip="${escapeHtml(b.tip)}">
          <div class="bar-track"><div class="bar-fill ${b.cls}" style="height:${hPct}%;"></div></div>
          <div class="bar-lbl">${b.lbl}</div>
        </div>`;
      }).join('');
    }

    function showChartTip(idx) {
      const cols = document.querySelectorAll('#dashChart .bar-col');
      const tip = document.getElementById('chartTooltip');
      if (!cols[idx]) return;
      tip.textContent = cols[idx].dataset.tip;
      tip.classList.add('show');
    }

    function renderClientBreakdown(entries, totalGross) {
      const box = document.getElementById('clientBreakdown');
      if (!entries.length) {
        box.innerHTML = '<div class="muted">Aucune saisie sur cette période.</div>';
        return;
      }
      const map = {};
      entries.forEach(e => {
        const cid = e.clientId || '_none';
        if (!map[cid]) map[cid] = { client: getClient(cid), days: 0, mins: 0, gross: 0 };
        const met = computeEntryMetrics(e);
        map[cid].days += Number(e.dayFactor) || 0;
        map[cid].mins += met.mins;
        map[cid].gross += met.gross;
      });
      const rows = Object.values(map).sort((a, b) => b.gross - a.gross);
      box.innerHTML = rows.map(r => {
        const share = totalGross > 0 ? Math.round((r.gross / totalGross) * 100) : 0;
        return `<div class="row-item">
          <div style="display:flex;align-items:center;gap:9px;min-width:0;">
            <span class="dot" style="background:${escapeHtml(r.client.color)};"></span>
            <div style="min-width:0;">
              <div style="font-weight:700;font-size:13px;overflow:hidden;text-overflow:ellipsis;">${escapeHtml(r.client.name)}</div>
              <div class="muted">${fmtNum(r.days, 1)} j · ${fmtHours(r.mins)}</div>
            </div>
          </div>
          <div style="text-align:right;">
            <div style="font-weight:800;font-size:14px;">${fmtEuro(r.gross)}</div>
            <div class="muted">${share} %</div>
          </div>
        </div>`;
      }).join('');
    }

    function renderDashHistory(entries) {
      const box = document.getElementById('dashHistory');
      document.getElementById('historyCount').textContent = entries.length + (entries.length > 1 ? ' entrées' : ' entrée');
      if (!entries.length) {
        box.innerHTML = '<div class="muted">Aucune journée enregistrée sur cette période.</div>';
        return;
      }
      const sorted = [...entries].sort((a, b) => b.date.localeCompare(a.date));
      box.innerHTML = sorted.map(e => {
        const c = getClient(e.clientId);
        const m = computeEntryMetrics(e);
        const dateFr = e.date.split('-').reverse().join('/');
        return `<div class="row-item clickable" onclick="openEntryToEdit('${e.date}')">
          <div style="display:flex;align-items:center;gap:10px;min-width:0;">
            <span class="dot" style="background:${escapeHtml(c.color)};"></span>
            <div style="min-width:0;">
              <div style="font-weight:700;font-size:13px;">${dateFr} · ${escapeHtml(c.name)}</div>
              <div class="muted">${e.startTime || '—'}–${e.endTime || '—'} (${fmtHours(m.mins)}) · ${escapeHtml(e.place || '')}${e.note ? ' · ' + escapeHtml(e.note.slice(0, 42)) : ''}</div>
            </div>
          </div>
          <div style="text-align:right;white-space:nowrap;">
            <div style="font-weight:800;font-size:13px;">${fmtEuro(m.gross)}</div>
            <span class="badge ${e.dayFactor === 0 ? 'badge-gray' : ''}">${e.dayFactor} j</span>
          </div>
        </div>`;
      }).join('');
    }

    // ==================== BASE (SPREADSHEET / CLIENTS / COLUMNS) ====================
    function renderJournalTable() {
      const q = (document.getElementById('tableSearch').value || '').toLowerCase().trim();
      const rows = state.entries.filter(e => {
        if (!q) return true;
        const c = getClient(e.clientId);
        return e.date.includes(q) || c.name.toLowerCase().includes(q) || (e.note || '').toLowerCase().includes(q) || (e.place || '').toLowerCase().includes(q);
      });
      document.getElementById('tableRowCount').textContent = rows.length + ' lignes';

      const customHeaders = state.customColumns.map(col => `<th>${escapeHtml(col.name)}</th>`).join('');
      const thead = `<thead><tr>
        <th>Date</th>
        <th>Client</th>
        <th>Jours</th>
        <th>Horaires</th>
        <th>Pause</th>
        <th>TJM</th>
        ${customHeaders}
        <th class="fx">f(x) Présence</th>
        <th class="fx">f(x) CA Brut</th>
        <th class="fx">f(x) Net</th>
        <th class="fx">f(x) €/h</th>
        <th>Notes</th>
      </tr></thead>`;

      const tbody = rows.length ? rows.map(e => {
        const c = getClient(e.clientId);
        const m = computeEntryMetrics(e);
        const cfCells = state.customColumns.map(col => {
          const v = (e.custom || {})[col.id];
          if (col.type === 'boolean') return `<td>${v ? 'Oui' : 'Non'}</td>`;
          if (col.type === 'money') return `<td class="num">${v ? fmtEuro(v) : '—'}</td>`;
          return `<td>${escapeHtml(v || '—')}</td>`;
        }).join('');
        return `<tr style="cursor:pointer;" onclick="openEntryToEdit('${e.date}')">
          <td><strong>${e.date}</strong></td>
          <td><span class="dot" style="display:inline-block;background:${escapeHtml(c.color)};margin-right:6px;"></span>${escapeHtml(c.name)}</td>
          <td class="num">${e.dayFactor}</td>
          <td>${e.startTime || '—'}–${e.endTime || '—'}</td>
          <td class="num">${e.breakMin || 0}m</td>
          <td class="num">${fmtEuro(e.tjm)}</td>
          ${cfCells}
          <td class="num">${fmtHours(m.mins)}</td>
          <td class="num" style="color:var(--primary);">${fmtEuro(m.gross)}</td>
          <td class="num" style="color:var(--success);">${fmtEuro(m.net)}</td>
          <td class="num">${m.hourly > 0 ? Math.round(m.hourly) + ' €' : '—'}</td>
          <td style="max-width:180px;overflow:hidden;text-overflow:ellipsis;">${escapeHtml(e.note || '')}</td>
        </tr>`;
      }).join('') : `<tr><td colspan="${11 + state.customColumns.length}" style="text-align:center;padding:24px;color:var(--text-muted);">Aucune donnée trouvée.</td></tr>`;

      document.getElementById('journalTable').innerHTML = thead + '<tbody>' + tbody + '</tbody>';
    }

    function renderClientsList() {
      const box = document.getElementById('clientsList');
      box.innerHTML = state.clients.map(c => `
        <div class="row-item">
          <div style="display:flex;align-items:center;gap:10px;">
            <span class="dot" style="background:${escapeHtml(c.color)};width:13px;height:13px;"></span>
            <div>
              <div style="font-weight:700;font-size:13px;">${escapeHtml(c.name)}</div>
              <div class="muted">TJM par défaut : ${fmtEuro(c.tjm)}</div>
            </div>
          </div>
          <div style="display:flex;gap:6px;">
            <button type="button" class="btn btn-ghost btn-sm" onclick="editClient('${c.id}')">Éditer</button>
            <button type="button" class="btn btn-danger-soft btn-sm" onclick="deleteClient('${c.id}')">✕</button>
          </div>
        </div>
      `).join('');
    }

    function saveClient() {
      const id = document.getElementById('cEditId').value;
      const name = document.getElementById('cName').value.trim();
      const tjm = Number(document.getElementById('cTjm').value) || state.settings.defaultTjm;
      const color = document.getElementById('cColor').value || '#2563EB';
      if (!name) return showToast('Indiquez un nom de client');

      if (id) {
        const c = state.clients.find(x => x.id === id);
        if (c) { c.name = name; c.tjm = tjm; c.color = color; }
        showToast('Client mis à jour');
      } else {
        state.clients.push({ id: 'c_' + Date.now(), name, tjm, color });
        showToast('Client ajouté');
      }
      persist();
      resetClientForm();
      renderClientsList();
      populateClientSelect();
    }

    function editClient(id) {
      const c = state.clients.find(x => x.id === id);
      if (!c) return;
      document.getElementById('cEditId').value = c.id;
      document.getElementById('cName').value = c.name;
      document.getElementById('cTjm').value = c.tjm;
      document.getElementById('cColor').value = c.color;
      document.getElementById('clientFormTitle').textContent = 'Modifier le client';
      document.getElementById('btnCancelClientEdit').style.display = 'inline-flex';
    }

    function resetClientForm() {
      document.getElementById('cEditId').value = '';
      document.getElementById('cName').value = '';
      document.getElementById('cTjm').value = state.settings.defaultTjm;
      document.getElementById('cColor').value = '#2563EB';
      document.getElementById('clientFormTitle').textContent = 'Ajouter un client / mission';
      document.getElementById('btnCancelClientEdit').style.display = 'none';
    }

    function deleteClient(id) {
      if (state.clients.length <= 1) return showToast('Conservez au moins un client');
      if (!confirm('Supprimer ce client ?')) return;
      state.clients = state.clients.filter(c => c.id !== id);
      persist();
      renderClientsList();
      populateClientSelect();
      showToast('Client supprimé');
    }

    function toggleColOptionsField() {
      const t = document.getElementById('colType').value;
      document.getElementById('colOptionsWrap').style.display = t === 'select' ? 'block' : 'none';
    }

    function addCustomColumn() {
      const name = document.getElementById('colName').value.trim();
      const type = document.getElementById('colType').value;
      const optsRaw = document.getElementById('colOptions').value;
      if (!name) return showToast('Indiquez un nom de colonne');
      const options = type === 'select' ? optsRaw.split(',').map(s => s.trim()).filter(Boolean) : [];
      if (type === 'select' && !options.length) return showToast('Ajoutez au moins une option pour la liste');

      state.customColumns.push({ id: 'col_' + Date.now(), name, type, options });
      persist();
      document.getElementById('colName').value = '';
      document.getElementById('colOptions').value = '';
      renderCustomColsList();
      renderJournalTable();
      loadEntryForDate(document.getElementById('fDate').value || todayStr());
      showToast('Colonne « ' + name + ' » ajoutée');
    }

    function moveCustomCol(idx, dir) {
      const target = idx + dir;
      if (target < 0 || target >= state.customColumns.length) return;
      const arr = state.customColumns;
      [arr[idx], arr[target]] = [arr[target], arr[idx]];
      persist();
      renderCustomColsList();
      renderJournalTable();
      loadEntryForDate(document.getElementById('fDate').value || todayStr());
    }

    function deleteCustomCol(id) {
      if (!confirm('Supprimer cette colonne personnalisée ?')) return;
      state.customColumns = state.customColumns.filter(c => c.id !== id);
      persist();
      renderCustomColsList();
      renderJournalTable();
      loadEntryForDate(document.getElementById('fDate').value || todayStr());
      showToast('Colonne supprimée');
    }

    function renderCustomColsList() {
      const box = document.getElementById('customColsList');
      const labels = { text: 'Texte', number: 'Nombre', money: 'Frais/Bonus (€)', select: 'Liste', boolean: 'Case à cocher' };
      if (!state.customColumns.length) {
        box.innerHTML = '<div class="muted">Aucune colonne personnalisée. Ajoutez-en une à gauche.</div>';
        return;
      }
      box.innerHTML = state.customColumns.map((col, idx) => `
        <div class="row-item">
          <div>
            <div style="font-weight:700;font-size:13px;">${escapeHtml(col.name)}</div>
            <div class="muted">${labels[col.type] || col.type}${col.options && col.options.length ? ' · ' + escapeHtml(col.options.join(', ')) : ''}</div>
          </div>
          <div style="display:flex;gap:5px;">
            <button type="button" class="btn btn-ghost btn-sm" onclick="moveCustomCol(${idx}, -1)" ${idx === 0 ? 'disabled' : ''}>▲</button>
            <button type="button" class="btn btn-ghost btn-sm" onclick="moveCustomCol(${idx}, 1)" ${idx === state.customColumns.length - 1 ? 'disabled' : ''}>▼</button>
            <button type="button" class="btn btn-danger-soft btn-sm" onclick="deleteCustomCol('${col.id}')">✕</button>
          </div>
        </div>
      `).join('');
    }

    // ==================== CRA PDF & EXPORTS ====================
    function openCraModal() {
      const sel = document.getElementById('craClientFilter');
      sel.innerHTML = '<option value="ALL">Tous les clients</option>' +
        state.clients.map(c => `<option value="${escapeHtml(c.id)}">${escapeHtml(c.name)}</option>`).join('');
      renderCraContent();
      document.getElementById('craModal').classList.add('open');
    }

    function closeCraModal() {
      document.getElementById('craModal').classList.remove('open');
    }

    function renderCraContent() {
      const filterId = document.getElementById('craClientFilter').value;
      const periodLabel = document.getElementById('dashPeriodLabel').textContent;
      let entries = getFilteredPeriodEntries();
      if (filterId !== 'ALL') entries = entries.filter(e => e.clientId === filterId);

      let totalDays = 0, totalMins = 0, totalGross = 0;
      entries.forEach(e => {
        const m = computeEntryMetrics(e);
        totalDays += Number(e.dayFactor) || 0;
        totalMins += m.mins;
        totalGross += m.gross;
      });

      const clientTitle = filterId === 'ALL' ? 'Tous clients confondus' : getClient(filterId).name;
      const rowsHtml = entries.length ? entries.map(e => {
        const m = computeEntryMetrics(e);
        const c = getClient(e.clientId);
        return `<tr>
          <td>${e.date.split('-').reverse().join('/')}</td>
          <td>${escapeHtml(c.name)}</td>
          <td class="num">${e.dayFactor} j</td>
          <td>${e.startTime || '—'}–${e.endTime || '—'}</td>
          <td class="num">${fmtHours(m.mins)}</td>
          <td class="num">${fmtEuro(m.gross)}</td>
          <td>${escapeHtml(e.note || e.place || '')}</td>
        </tr>`;
      }).join('') : '<tr><td colspan="7" style="text-align:center;padding:18px;color:#64748B;">Aucune journée sur cette période.</td></tr>';

      document.getElementById('craSheetContent').innerHTML = `
        <div class="cra-top">
          <div>
            <div style="font-size:20px;font-weight:800;">COMPTE RENDU D'ACTIVITÉ (CRA)</div>
            <div style="color:#475569;margin-top:3px;">Période : <strong style="text-transform:capitalize;">${escapeHtml(periodLabel)}</strong></div>
          </div>
          <div style="text-align:right;">
            <div style="font-weight:700;">${escapeHtml(state.settings.ownerName)}</div>
            <div style="color:#475569;">Client : ${escapeHtml(clientTitle)}</div>
            <div style="color:#64748B;font-size:11px;">Édité le ${new Date().toLocaleDateString('fr-FR')}</div>
          </div>
        </div>
        <div class="cra-summary">
          <div class="cra-box"><div class="muted">Total Jours Facturables</div><div style="font-size:18px;font-weight:800;margin-top:2px;">${fmtNum(totalDays, 1)} j</div></div>
          <div class="cra-box"><div class="muted">Temps de présence</div><div style="font-size:18px;font-weight:800;margin-top:2px;">${fmtHours(totalMins)}</div></div>
          <div class="cra-box"><div class="muted">Montant HT / Brut</div><div style="font-size:18px;font-weight:800;margin-top:2px;color:#1D4ED8;">${fmtEuro(totalGross)}</div></div>
        </div>
        <table class="sheet" style="border:1px solid #CBD5E1;">
          <thead><tr>
            <th>Date</th><th>Client</th><th style="text-align:right;">Unités</th><th>Horaires</th><th style="text-align:right;">Présence</th><th style="text-align:right;">Montant</th><th>Commentaire</th>
          </tr></thead>
          <tbody>${rowsHtml}</tbody>
        </table>
        <div class="cra-sigs">
          <div class="sig-box">
            <div style="font-weight:700;font-size:12px;">Signature Prestataire</div>
            <div class="muted">${escapeHtml(state.settings.ownerName)}</div>
          </div>
          <div class="sig-box">
            <div style="font-weight:700;font-size:12px;">Validation Client</div>
            <div class="muted">Nom, date et cachet</div>
          </div>
        </div>
      `;
    }

    function exportCSV() {
      const headers = ['Date', 'Client', 'Jours', 'Arrivee', 'Depart', 'Pause_min', 'TJM', 'Lieu', 'Presence_heures', 'CA_Brut', 'Net_Estime', 'Taux_Horaire']
        .concat(state.customColumns.map(c => c.name))
        .concat(['Notes']);

      const esc = v => '"' + String(v == null ? '' : v).replace(/"/g, '""') + '"';
      const lines = [headers.map(esc).join(';')];
      const sorted = [...state.entries].sort((a, b) => a.date.localeCompare(b.date));

      sorted.forEach(e => {
        const c = getClient(e.clientId);
        const m = computeEntryMetrics(e);
        const row = [
          e.date,
          c.name,
          String(e.dayFactor).replace('.', ','),
          e.startTime || '',
          e.endTime || '',
          e.breakMin || 0,
          e.tjm || 0,
          e.place || '',
          m.hours.toFixed(2).replace('.', ','),
          m.gross.toFixed(2).replace('.', ','),
          m.net.toFixed(2).replace('.', ','),
          m.hourly.toFixed(2).replace('.', ',')
        ];
        state.customColumns.forEach(col => {
          const val = (e.custom || {})[col.id];
          if (col.type === 'boolean') row.push(val ? 'Oui' : 'Non');
          else row.push(val != null ? val : '');
        });
        row.push(e.note || '');
        lines.push(row.map(esc).join(';'));
      });

      const blob = new Blob(['\uFEFF' + lines.join('\n')], { type: 'text/csv;charset=utf-8;' });
      downloadBlob(blob, 'tjm_tracker_export_' + todayStr() + '.csv');
      showToast('Export CSV téléchargé');
    }

    function downloadBlob(blob, filename) {
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      setTimeout(() => URL.revokeObjectURL(url), 1000);
    }

    // ==================== SETTINGS & BACKUP ====================
    function populateSettingsForm() {
      document.getElementById('sOwner').value = state.settings.ownerName || '';
      document.getElementById('sDefaultTjm').value = state.settings.defaultTjm;
      document.getElementById('sGoalDays').value = state.settings.goalDays;
      document.getElementById('sTaxRate').value = state.settings.taxRate;
      document.getElementById('sDefStart').value = state.settings.defaultStart;
      document.getElementById('sDefEnd').value = state.settings.defaultEnd;
      document.getElementById('sDefBreak').value = state.settings.defaultBreak;
    }

    function setTaxPreset(rate) {
      document.getElementById('sTaxRate').value = rate;
    }

    function saveSettings() {
      state.settings.ownerName = document.getElementById('sOwner').value.trim() || 'Consultant Indépendant';
      state.settings.defaultTjm = Number(document.getElementById('sDefaultTjm').value) || 0;
      state.settings.goalDays = Number(document.getElementById('sGoalDays').value) || 20;
      state.settings.taxRate = Number(document.getElementById('sTaxRate').value) || 0;
      state.settings.defaultStart = document.getElementById('sDefStart').value || '09:00';
      state.settings.defaultEnd = document.getElementById('sDefEnd').value || '18:00';
      state.settings.defaultBreak = Number(document.getElementById('sDefBreak').value) || 0;
      persist();
      updateLiveCalc();
      showToast('Réglages enregistrés');
    }

    function exportBackupJSON() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      downloadBlob(blob, 'tjm_tracker_backup_' + todayStr() + '.json');
      showToast('Sauvegarde JSON téléchargée');
    }

    function importBackupJSON(ev) {
      const file = ev.target.files && ev.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(reader.result);
          if (!parsed || !Array.isArray(parsed.entries)) throw new Error('Format invalide');
          state = Object.assign({}, JSON.parse(JSON.stringify(DEFAULT_STATE)), parsed);
          persist();
          initUI();
          showToast('Sauvegarde restaurée (' + state.entries.length + ' entrées)');
        } catch (err) {
          showToast('Fichier JSON invalide');
        }
      };
      reader.readAsText(file);
      ev.target.value = '';
    }

    function loadDemoData() {
      const now = new Date();
      const y = now.getFullYear();
      const m = now.getMonth();
      const demo = [];
      const notes = ['Atelier cadrage client', 'Développement module principal', 'Revue architecture & tests', 'Livraison sprint & démo', 'Support & documentation'];
      let added = 0;
      for (let d = 1; d <= Math.min(now.getDate(), 25); d++) {
        const dt = new Date(y, m, d);
        const dow = dt.getDay();
        if (dow === 0 || dow === 6) continue;
        const ds = y + '-' + String(m + 1).padStart(2, '0') + '-' + String(d).padStart(2, '0');
        const isSecond = added % 4 === 3;
        const client = isSecond ? state.clients[Math.min(1, state.clients.length - 1)] : state.clients[0];
        const isHalf = added % 7 === 6;
        demo.push({
          date: ds,
          clientId: client.id,
          dayFactor: isHalf ? 0.5 : 1,
          startTime: '09:00',
          endTime: isHalf ? '13:00' : (added % 2 === 0 ? '18:15' : '17:45'),
          breakMin: isHalf ? 0 : 60,
          tjm: client.tjm,
          place: added % 3 === 0 ? 'Bureau' : 'Télétravail',
          note: notes[added % notes.length],
          custom: state.customColumns[0] && state.customColumns[0].type === 'money' ? { [state.customColumns[0].id]: added % 3 === 0 ? 18 : 0 } : {}
        });
        added++;
      }
      state.entries = demo.sort((a, b) => b.date.localeCompare(a.date));
      persist();
      initUI();
      showToast('Données de démonstration chargées (' + demo.length + ' jours)');
    }

    function clearAllEntries() {
      if (!confirm('Effacer toutes les saisies du journal ? Vos clients et réglages seront conservés.')) return;
      state.entries = [];
      persist();
      initUI();
      showToast('Journal vidé');
    }

    // ==================== INIT ====================
    function initUI() {
      populateClientSelect();
      const t = todayStr();
      document.getElementById('fDate').value = t;
      loadEntryForDate(t);
      populateSettingsForm();
      renderDashboard();
      renderJournalTable();
      renderClientsList();
      renderCustomColsList();
      updateChronoUI();
    }

    initUI();
    chronoInterval = setInterval(updateChronoUI, 1000);
  </script>
</body>
</html>
