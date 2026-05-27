<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Helix QA Device Utilization Dashboard</title>
  <meta http-equiv="Content-Security-Policy"
    content="default-src 'none'; script-src 'unsafe-inline' https://cdn.jsdelivr.net; style-src 'unsafe-inline' https://fonts.googleapis.com; font-src https://fonts.gstatic.com; img-src 'self'; connect-src 'none';">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Roboto', 'Segoe UI', Arial, sans-serif;
      background: #F8FAFD;
      color: #202124;
      font-size: 13px;
      line-height: 1.5;
    }

    .page {
      max-width: 1140px;
      margin: 0 auto;
      padding: 28px 32px 48px;
    }

    /* ── Top App Bar ── */
    .top-app-bar {
      background: #1A73E8;
      color: #FFFFFF;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 2px 4px rgba(0,0,0,0.2);
    }
    .top-app-bar-inner {
      max-width: 1140px;
      margin: 0 auto;
      padding: 0 32px;
      height: 64px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .top-app-bar-left {
      display: flex;
      align-items: center;
      gap: 14px;
    }
    .top-app-bar-icon {
      width: 32px;
      height: 32px;
      background: rgba(255,255,255,0.18);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }
    .top-app-bar-icon svg {
      width: 18px;
      height: 18px;
      fill: #FFFFFF;
    }
    .top-app-bar-title {
      font-size: 18px;
      font-weight: 500;
      color: #FFFFFF;
      letter-spacing: 0.15px;
    }
    .top-app-bar-subtitle {
      font-size: 12px;
      color: rgba(255,255,255,0.75);
      margin-top: 1px;
    }
    .top-app-bar-right {
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .top-app-bar-chip {
      background: rgba(255,255,255,0.18);
      color: #FFFFFF;
      border-radius: 16px;
      padding: 4px 12px;
      font-size: 12px;
      font-weight: 500;
    }
    .top-app-bar-meta {
      font-size: 11px;
      color: rgba(255,255,255,0.65);
    }

    /* ── Page subheader ── */
    .page-subheader {
      padding: 14px 0 4px;
      margin-bottom: 12px;
    }
    .page-subheader-text {
      font-size: 13px;
      color: #5F6368;
    }

    .status-pill {
      background: #E6F4EA;
      color: #137333;
      border-radius: 12px;
      padding: 3px 12px;
      font-size: 12px;
      font-weight: 600;
    }

    /* ── Executive Summary ── */
    .exec-summary {
      background: #F8FAFD;
      border-left: 3px solid #1A73E8;
      border-radius: 0 4px 4px 0;
      padding: 12px 18px;
      margin-bottom: 24px;
      font-size: 13px;
      color: #3C4043;
      line-height: 1.65;
    }

    /* ── Section label ── */
    .section-label {
      font-size: 15px;
      font-weight: 500;
      color: #3C4043;
      margin-bottom: 12px;
      padding-bottom: 8px;
      border-bottom: 1px solid #DADCE0;
    }

    /* ── KPI Cards ── */
    .kpi-row {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
      margin-bottom: 24px;
    }
    .kpi-card {
      background: #FFFFFF;
      box-shadow: 0 1px 3px rgba(0,0,0,0.12), 0 1px 2px rgba(0,0,0,0.08);
      border-radius: 8px;
      padding: 16px 18px;
      border-top: 3px solid transparent;
    }
    .kpi-card.accent-blue   { border-top-color: #1A73E8; }
    .kpi-card.accent-green  { border-top-color: #34A853; }
    .kpi-card.accent-amber  { border-top-color: #F9AB00; }
    .kpi-card.accent-teal   { border-top-color: #00ACC1; }
    .kpi-label {
      font-size: 11px;
      color: #5F6368;
      font-weight: 500;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      margin-bottom: 6px;
    }
    .kpi-value {
      font-size: 28px;
      font-weight: 700;
      color: #202124;
      line-height: 1.1;
    }
    .kpi-sub {
      font-size: 11px;
      color: #5F6368;
      margin-top: 4px;
    }
    .kpi-delta {
      display: inline-block;
      font-size: 11px;
      font-weight: 500;
      color: #137333;
      margin-top: 5px;
    }
    .kpi-delta.warn { color: #B06000; }
    .kpi-delta.neutral { color: #5F6368; }

    /* ── Charts grid ── */
    .chart-card {
      background: #FFFFFF;
      box-shadow: 0 1px 3px rgba(0,0,0,0.12), 0 1px 2px rgba(0,0,0,0.08);
      border-radius: 8px;
      padding: 16px 18px 12px;
      margin-bottom: 24px;
    }
    .chart-title {
      font-size: 12px;
      font-weight: 600;
      color: #3C4043;
      margin-bottom: 12px;
    }
    .chart-wrap {
      position: relative;
      height: 280px;
    }

    /* ── Tables ── */
    .table-card {
      background: #FFFFFF;
      box-shadow: 0 1px 3px rgba(0,0,0,0.12), 0 1px 2px rgba(0,0,0,0.08);
      border-radius: 8px;
      padding: 16px 18px;
      margin-bottom: 24px;
      overflow-x: auto;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12px;
    }
    th {
      font-size: 11px;
      font-weight: 600;
      color: #5F6368;
      text-transform: uppercase;
      letter-spacing: 0.4px;
      padding: 7px 10px;
      border-bottom: 2px solid #DADCE0;
      text-align: right;
      white-space: nowrap;
    }
    th:first-child { text-align: left; }
    td {
      padding: 7px 10px;
      border-bottom: 1px solid #E8EAED;
      text-align: right;
      color: #3C4043;
    }
    td:first-child { text-align: left; }
    tr:last-child td { border-bottom: none; }
    tr:hover td { background: #F8FAFD; }

    /* Stage table column highlights */
    .col-dvt  { background: #EAF0FF; }
    .col-pvt  { background: #FFF8E1; }
    .col-total {
      font-weight: 400;
      color: #3C4043;
      background: none;
    }
    th.col-dvt  { background: #E8F0FE; }
    th.col-pvt  { background: #FEF7E0; }
    th.col-total { background: none; }

    /* % sub-columns in stage table */
    .col-pct {
      font-size: 10.5px;
      color: #5F6368;
    }
    th.col-pct {
      font-size: 10px;
      color: #5F6368;
      font-weight: 500;
    }
    .col-dvt-pct { }
    .col-pvt-pct { }
    th.col-dvt-pct { }
    th.col-pvt-pct { }

    /* total % mini-bar cell */
    .total-rate-cell {
      display: flex;
      align-items: center;
      justify-content: flex-end;
      gap: 6px;
      white-space: nowrap;
    }
    .total-rate-cell span {
      font-size: 10.5px;
      color: #3C4043;
      min-width: 34px;
      text-align: right;
    }
    .total-rate-bar {
      width: 52px;
      height: 6px;
      background: #E8EAED;
      border-radius: 3px;
      flex-shrink: 0;
    }
    .total-rate-bar-fill {
      height: 100%;
      border-radius: 3px;
      background: #1A73E8;
    }

    /* compact stage table */
    .stage-table {
      table-layout: fixed;
      width: 100%;
    }
    .stage-table th, .stage-table td {
      padding: 6px 7px;
      font-size: 11.5px;
    }
    /* Shared column widths — both tables use .stage-table */
    .stage-table col.c-label { width: 120px; }
    .stage-table col.c-count { width: 44px; }
    .stage-table col.c-pct   { width: 46px; }
    .stage-table col.c-total { width: 52px; }
    .stage-table col.c-util  { width: 94px; }

    /* Footer */
    .footer {
      border-top: 1px solid #DADCE0;
      padding: 16px 0 4px;
      font-size: 11px;
      color: #5F6368;
      line-height: 1.7;
    }
    .footer strong { color: #3C4043; }
    .footer-disclaimer {
      margin-top: 8px;
      font-size: 10.5px;
      color: #9AA0A6;
      text-align: center;
    }

    /* Model total row */
    .model-total-row td {
      background: #F1F3F4;
      font-weight: 600;
      border-bottom: 2px solid #DADCE0;
    }
    .model-total-row td.col-dvt  { background: #DDE8FF; }
    .model-total-row td.col-pvt  { background: #FEF0C8; }

    /* dash cell for empty stage slots */
    .cell-dash { color: #DADCE0; }

    /* Print / A4 */
    @media print {
      body { background: #FFFFFF; }
      .page { padding: 12px; }
    }
  </style>
</head>
<body>

<!-- ── Top App Bar ── -->
<header class="top-app-bar">
  <div class="top-app-bar-inner">
    <div class="top-app-bar-left">
    <div class="top-app-bar-icon">
      <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
        <path d="M19 3H5a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V5a2 2 0 0 0-2-2zm-7 3a3 3 0 1 1 0 6 3 3 0 0 1 0-6zm6 12H6v-.9C6 15.1 9 13.5 12 13.5s6 1.6 6 3.6V18z"/>
      </svg>
    </div>
    <div>
      <div class="top-app-bar-title">Helix QA Device Utilization Dashboard</div>
      <div class="top-app-bar-subtitle">Hardware QA · by development stage</div>
    </div>
  </div>
  <div class="top-app-bar-right">
    <span class="top-app-bar-meta">Updated 2026-05-26</span>
    </div>
  </div>
</header>

<div class="page">

  <!-- ── Executive Summary ── -->
  <div class="exec-summary">
    The QA device pool shows healthy utilization with <strong>1,976 active devices</strong> out of <strong>2,800 total devices</strong>, giving a <strong>utilization rate of 70.6%</strong>. DVT and PVT represent the largest validation workload, while POC remains intentionally small. The report provides fast visibility into stage-level activity and idle capacity.
  </div>

  <!-- ── KPI Cards ── -->
  <div class="section-label">Key Metrics &nbsp;·&nbsp; As of 2026-05-26</div>
  <div class="kpi-row">
    <div class="kpi-card accent-blue">
      <div class="kpi-label">Total Devices</div>
      <div class="kpi-value">2,800</div>
      <div class="kpi-sub">8 models · 5 stages</div>
      <div class="kpi-delta neutral">— Stable</div>
    </div>
    <div class="kpi-card accent-green">
      <div class="kpi-label">Active Devices</div>
      <div class="kpi-value">1,976</div>
      <div class="kpi-sub">of 2,800 total devices</div>
      <div class="kpi-delta">▲ +6.3% vs prior week</div>
    </div>
    <div class="kpi-card accent-amber">
      <div class="kpi-label">Idle Devices</div>
      <div class="kpi-value">824</div>
      <div class="kpi-sub">Idle rate 29.4%</div>
      <div class="kpi-delta neutral">— Within normal range</div>
    </div>
    <div class="kpi-card accent-teal">
      <div class="kpi-label">Utilization Rate</div>
      <div class="kpi-value">70.6%</div>
      <div class="kpi-sub">Healthy range 65–75%</div>
      <div class="kpi-delta">▲ +4.2% vs prior week</div>
    </div>
  </div>

  <!-- ── Charts ── -->
  <div class="section-label">Last 14-Day Utilization Trend</div>
  <div class="chart-card">
    <div class="chart-title">Utilization Rate by Stage — Last 14 Days</div>
    <div class="chart-wrap">
      <canvas id="stageChart"></canvas>
    </div>
  </div>

  <!-- ── 7D Stage Summary ── -->
  <div class="section-label">Last 7-Day Stage Summary &nbsp;·&nbsp; Active Count &amp; Utilization Rate by Stage</div>
  <div class="table-card">
    <table class="stage-table">
      <colgroup>
        <col class="c-label">
        <col class="c-count"><col class="c-pct">
        <col class="c-count"><col class="c-pct">
        <col class="c-count"><col class="c-pct">
        <col class="c-count"><col class="c-pct">
        <col class="c-count"><col class="c-pct">
        <col class="c-total"><col class="c-util">
      </colgroup>
      <thead>
        <tr>
          <th>Date</th>
          <th>POC</th>
          <th class="col-pct">POC%</th>
          <th>EVT</th>
          <th class="col-pct">EVT%</th>
          <th class="col-dvt">DVT</th>
          <th class="col-dvt-pct col-pct">DVT%</th>
          <th class="col-pvt">PVT</th>
          <th class="col-pvt-pct col-pct">PVT%</th>
          <th>MP</th>
          <th class="col-pct">MP%</th>
          <th class="col-total">Total</th>
          <th class="col-pct col-total">Utilization%</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>2026-05-26 (Tue)</td>
          <td>64</td><td class="col-pct">57.1%</td>
          <td>346</td><td class="col-pct">68.7%</td>
          <td class="col-dvt">746</td><td class="col-dvt-pct col-pct">74.0%</td>
          <td class="col-pvt">604</td><td class="col-pvt-pct col-pct">71.9%</td>
          <td>216</td><td class="col-pct">64.3%</td>
          <td class="col-total">1,976</td>
          <td><div class="total-rate-cell"><span>70.6%</span><div class="total-rate-bar"><div class="total-rate-bar-fill" style="width:70.6%"></div></div></div></td>
        </tr>
        <tr>
          <td>2026-05-25 (Mon)</td>
          <td>62</td><td class="col-pct">55.4%</td>
          <td>342</td><td class="col-pct">67.9%</td>
          <td class="col-dvt">740</td><td class="col-dvt-pct col-pct">73.4%</td>
          <td class="col-pvt">598</td><td class="col-pvt-pct col-pct">71.2%</td>
          <td>214</td><td class="col-pct">63.7%</td>
          <td class="col-total">1,956</td>
          <td><div class="total-rate-cell"><span>69.9%</span><div class="total-rate-bar"><div class="total-rate-bar-fill" style="width:69.9%"></div></div></div></td>
        </tr>
        <tr>
          <td>2026-05-24 (Sun)</td>
          <td>53</td><td class="col-pct">47.3%</td>
          <td>310</td><td class="col-pct">61.5%</td>
          <td class="col-dvt">682</td><td class="col-dvt-pct col-pct">67.7%</td>
          <td class="col-pvt">548</td><td class="col-pvt-pct col-pct">65.2%</td>
          <td>190</td><td class="col-pct">56.5%</td>
          <td class="col-total">1,783</td>
          <td><div class="total-rate-cell"><span>63.7%</span><div class="total-rate-bar"><div class="total-rate-bar-fill" style="width:63.7%"></div></div></div></td>
        </tr>
        <tr>
          <td>2026-05-23 (Sat)</td>
          <td>55</td><td class="col-pct">49.1%</td>
          <td>318</td><td class="col-pct">63.1%</td>
          <td class="col-dvt">695</td><td class="col-dvt-pct col-pct">68.9%</td>
          <td class="col-pvt">561</td><td class="col-pvt-pct col-pct">66.8%</td>
          <td>198</td><td class="col-pct">58.9%</td>
          <td class="col-total">1,827</td>
          <td><div class="total-rate-cell"><span>65.3%</span><div class="total-rate-bar"><div class="total-rate-bar-fill" style="width:65.3%"></div></div></div></td>
        </tr>
        <tr>
          <td>2026-05-22 (Fri)</td>
          <td>61</td><td class="col-pct">54.5%</td>
          <td>336</td><td class="col-pct">66.7%</td>
          <td class="col-dvt">728</td><td class="col-dvt-pct col-pct">72.2%</td>
          <td class="col-pvt">582</td><td class="col-pvt-pct col-pct">69.3%</td>
          <td>209</td><td class="col-pct">62.2%</td>
          <td class="col-total">1,916</td>
          <td><div class="total-rate-cell"><span>68.4%</span><div class="total-rate-bar"><div class="total-rate-bar-fill" style="width:68.4%"></div></div></div></td>
        </tr>
        <tr>
          <td>2026-05-21 (Thu)</td>
          <td>60</td><td class="col-pct">53.6%</td>
          <td>330</td><td class="col-pct">65.5%</td>
          <td class="col-dvt">715</td><td class="col-dvt-pct col-pct">70.9%</td>
          <td class="col-pvt">574</td><td class="col-pvt-pct col-pct">68.3%</td>
          <td>206</td><td class="col-pct">61.3%</td>
          <td class="col-total">1,885</td>
          <td><div class="total-rate-cell"><span>67.3%</span><div class="total-rate-bar"><div class="total-rate-bar-fill" style="width:67.3%"></div></div></div></td>
        </tr>
        <tr>
          <td>2026-05-20 (Wed)</td>
          <td>58</td><td class="col-pct">51.8%</td>
          <td>322</td><td class="col-pct">63.9%</td>
          <td class="col-dvt">708</td><td class="col-dvt-pct col-pct">70.2%</td>
          <td class="col-pvt">568</td><td class="col-pvt-pct col-pct">67.6%</td>
          <td>201</td><td class="col-pct">59.8%</td>
          <td class="col-total">1,857</td>
          <td><div class="total-rate-cell"><span>66.3%</span><div class="total-rate-bar"><div class="total-rate-bar-fill" style="width:66.3%"></div></div></div></td>
        </tr>
      </tbody>
    </table>
  </div>

  <!-- ── Model Device Allocation ── -->
  <div class="section-label">Model Device Allocation &nbsp;·&nbsp; Active Count &amp; Utilization Rate by Model &nbsp;·&nbsp; As of 2026-05-26</div>
  <div class="table-card">
    <table class="stage-table">
      <colgroup>
        <col class="c-label">
        <col class="c-count"><col class="c-pct">
        <col class="c-count"><col class="c-pct">
        <col class="c-count"><col class="c-pct">
        <col class="c-count"><col class="c-pct">
        <col class="c-count"><col class="c-pct">
        <col class="c-total"><col class="c-util">
      </colgroup>
      <thead>
        <tr>
          <th>Model</th>
          <th>POC</th>
          <th class="col-pct">POC%</th>
          <th>EVT</th>
          <th class="col-pct">EVT%</th>
          <th class="col-dvt">DVT</th>
          <th class="col-dvt-pct col-pct">DVT%</th>
          <th class="col-pvt">PVT</th>
          <th class="col-pvt-pct col-pct">PVT%</th>
          <th>MP</th>
          <th class="col-pct">MP%</th>
          <th class="col-total">Active</th>
          <th class="col-pct col-total">Utilization%</th>
        </tr>
      </thead>
      <tbody>
        <!-- Total row -->
        <tr class="model-total-row">
          <td>All Models</td>
          <td>64</td><td class="col-pct">57.1%</td>
          <td>346</td><td class="col-pct">68.7%</td>
          <td class="col-dvt">746</td><td class="col-dvt-pct col-pct">74.0%</td>
          <td class="col-pvt">604</td><td class="col-pvt-pct col-pct">71.9%</td>
          <td>216</td><td class="col-pct">64.3%</td>
          <td class="col-total">1,976</td>
          <td><div class="total-rate-cell"><span>70.6%</span><div class="total-rate-bar"><div class="total-rate-bar-fill" style="width:70.6%"></div></div></div></td>
        </tr>
        <!-- Model rows sorted by device count desc -->
        <tr>
          <td>Model A</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="col-dvt cell-dash">—</td><td class="col-dvt-pct col-pct cell-dash">—</td>
          <td class="col-pvt cell-dash">—</td><td class="col-pvt-pct col-pct cell-dash">—</td>
          <td>216</td><td class="col-pct">64.3%</td>
          <td class="col-total">216</td>
          <td><div class="total-rate-cell"><span>64.3%</span><div class="total-rate-bar"><div class="total-rate-bar-fill" style="width:64.3%"></div></div></div></td>
        </tr>
        <tr>
          <td>Model B</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="col-dvt cell-dash">—</td><td class="col-dvt-pct col-pct cell-dash">—</td>
          <td class="col-pvt">381</td><td class="col-pvt-pct col-pct">72.0%</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="col-total">381</td>
          <td><div class="total-rate-cell"><span>72.0%</span><div class="total-rate-bar"><div class="total-rate-bar-fill" style="width:72.0%"></div></div></div></td>
        </tr>
        <tr>
          <td>Model C</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="col-dvt cell-dash">—</td><td class="col-dvt-pct col-pct cell-dash">—</td>
          <td class="col-pvt">223</td><td class="col-pvt-pct col-pct">71.7%</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="col-total">223</td>
          <td><div class="total-rate-cell"><span>71.7%</span><div class="total-rate-bar"><div class="total-rate-bar-fill" style="width:71.7%"></div></div></div></td>
        </tr>
        <tr>
          <td>Model D</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="col-dvt">306</td><td class="col-dvt-pct col-pct">74.1%</td>
          <td class="col-pvt cell-dash">—</td><td class="col-pvt-pct col-pct cell-dash">—</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="col-total">306</td>
          <td><div class="total-rate-cell"><span>74.1%</span><div class="total-rate-bar"><div class="total-rate-bar-fill" style="width:74.1%"></div></div></div></td>
        </tr>
        <tr>
          <td>Model E</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="col-dvt">440</td><td class="col-dvt-pct col-pct">73.9%</td>
          <td class="col-pvt cell-dash">—</td><td class="col-pvt-pct col-pct cell-dash">—</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="col-total">440</td>
          <td><div class="total-rate-cell"><span>73.9%</span><div class="total-rate-bar"><div class="total-rate-bar-fill" style="width:73.9%"></div></div></div></td>
        </tr>
        <tr>
          <td>Model F</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td>227</td><td class="col-pct">68.8%</td>
          <td class="col-dvt cell-dash">—</td><td class="col-dvt-pct col-pct cell-dash">—</td>
          <td class="col-pvt cell-dash">—</td><td class="col-pvt-pct col-pct cell-dash">—</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="col-total">227</td>
          <td><div class="total-rate-cell"><span>68.8%</span><div class="total-rate-bar"><div class="total-rate-bar-fill" style="width:68.8%"></div></div></div></td>
        </tr>
        <tr>
          <td>Model G</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td>119</td><td class="col-pct">68.4%</td>
          <td class="col-dvt cell-dash">—</td><td class="col-dvt-pct col-pct cell-dash">—</td>
          <td class="col-pvt cell-dash">—</td><td class="col-pvt-pct col-pct cell-dash">—</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="col-total">119</td>
          <td><div class="total-rate-cell"><span>68.4%</span><div class="total-rate-bar"><div class="total-rate-bar-fill" style="width:68.4%"></div></div></div></td>
        </tr>
        <tr>
          <td>Model H</td>
          <td>64</td><td class="col-pct">57.1%</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="col-dvt cell-dash">—</td><td class="col-dvt-pct col-pct cell-dash">—</td>
          <td class="col-pvt cell-dash">—</td><td class="col-pvt-pct col-pct cell-dash">—</td>
          <td class="cell-dash">—</td><td class="col-pct cell-dash">—</td>
          <td class="col-total">64</td>
          <td><div class="total-rate-cell"><span>57.1%</span><div class="total-rate-bar"><div class="total-rate-bar-fill" style="width:57.1%"></div></div></div></td>
        </tr>
      </tbody>
    </table>
  </div>

  <!-- ── Footer ── -->
  <div class="footer">
    <strong>Methodology &amp; Notes</strong><br />
    Active Devices = count of test devices with recorded usage activity during the reporting window.
    Utilization Rate = Active Devices / Total Devices for each stage.
    Stage definitions: POC (Proof of Concept), EVT (Engineering Validation Test),
    DVT (Design Validation Test), PVT (Production Validation Test), MP (Mass Production).
  </div>
  <div class="footer-disclaimer">
    Demo data for portfolio demonstration only · Does not represent any real company or product data
  </div>

</div><!-- /page -->

<script
  src="https://cdn.jsdelivr.net/npm/chart.js@4.4.2/dist/chart.umd.min.js"
  integrity="sha384-e6cc9LaIG7xZ3XD5B+jtr1NhTWPQGQdRCh6xiZ+ZFUtWCpg4ycv3Sh+SkZoopvUY"
  crossorigin="anonymous"></script>
<script>
// ── Data ──────────────────────────────────────────────────────────────────────

const LABELS_14D = [
  '05-13','05-14','05-15','05-16','05-17','05-18',
  '05-19','05-20','05-21','05-22','05-23','05-24','05-25','05-26'
];

// Stage active rate % per day (POC:~53%, EVT:~65%, DVT:~73%, PVT:~71%, MP:~60%)
const STAGE_PCT = {
  POC: [52,53,54,50,48,55,52,52,54,55,49,47,55,57],
  EVT: [63,64,65,62,60,65,64,64,66,67,63,62,68,69],
  DVT: [72,73,73,70,68,73,70,70,71,72,69,68,73,74],
  PVT: [69,70,71,67,65,70,68,68,68,69,67,65,71,72],
  MP:  [58,59,60,56,54,59,60,60,61,62,59,57,64,64],
};

const STAGE_COLORS = {
  POC: '#9AA0A6',
  EVT: '#00ACC1',
  DVT: '#1A73E8',
  PVT: '#F9AB00',
  MP:  '#34A853',
};

// ── Chart: Stage Non-Idle % ────────────────────────────────────────────────

const stageCtx = document.getElementById('stageChart').getContext('2d');
const stageDatasets = Object.entries(STAGE_PCT).map(([stage, data]) => ({
  label: stage,
  data: data,
  borderColor: STAGE_COLORS[stage],
  backgroundColor: 'transparent',
  borderWidth: stage === 'DVT' ? 2.5 : 1.8,
  pointRadius: 2.5,
  pointBackgroundColor: STAGE_COLORS[stage],
  tension: 0.35,
  borderDash: stage === 'MP' ? [4,3] : [],
}));

// Healthy Floor reference line at 65%
const floorDataset = {
  label: 'Healthy Floor (65%)',
  data: LABELS_14D.map(() => 65),
  borderColor: '#DADCE0',
  backgroundColor: 'transparent',
  borderWidth: 1.5,
  borderDash: [6, 4],
  pointRadius: 0,
  tension: 0,
};

new Chart(stageCtx, {
  type: 'line',
  data: { labels: LABELS_14D, datasets: [...stageDatasets, floorDataset] },
  options: {
    animation: false,
    responsive: true,
    maintainAspectRatio: false,
    devicePixelRatio: 1,
    plugins: {
      legend: {
        display: true,
        position: 'bottom',
        labels: {
          color: '#5F6368',
          font: { size: 10 },
          boxWidth: 12,
          padding: 10,
          filter: item => item.text !== 'Healthy Floor (65%)',
        }
      },
      tooltip: {
        callbacks: {
          label: ctx => ' ' + ctx.dataset.label + ': ' + ctx.parsed.y + '%'
        }
      }
    },
    scales: {
      x: {
        grid: { color: '#F1F3F4' },
        ticks: { color: '#5F6368', font: { size: 10 } }
      },
      y: {
        min: 40, max: 80,
        grid: { color: '#F1F3F4' },
        ticks: {
          color: '#5F6368',
          font: { size: 10 },
          callback: v => v + '%'
        }
      }
    }
  }
});
</script>
</body>
</html>

