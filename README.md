<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Аналитика повторных обращений Билайн — Февраль 2026</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap');

        :root {
            --bee-yellow: #FFD600;
            --bee-black: #1A1A1A;
            --bee-dark: #2D2D2D;
            --bee-gray: #6B6B6B;
            --bee-light: #F7F7F7;
            --bee-red: #E53935;
            --bee-green: #43A047;
            --bee-blue: #1E88E5;
            --bee-orange: #FB8C00;
            --bee-purple: #8E24AA;
            --bee-teal: #00897B;
            --bee-pink: #E91E63;
            --shadow: 0 4px 24px rgba(0,0,0,0.08);
            --shadow-hover: 0 8px 32px rgba(0,0,0,0.12);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background: var(--bee-light);
            color: var(--bee-black);
            line-height: 1.6;
        }

        .header {
            background: linear-gradient(135deg, #1A1A1A 0%, #333 100%);
            color: white;
            padding: 40px 0 30px;
            position: relative;
            overflow: hidden;
        }
        .header::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -10%;
            width: 500px;
            height: 500px;
            background: radial-gradient(circle, rgba(255,214,0,0.15) 0%, transparent 70%);
            border-radius: 50%;
        }
        .header::after {
            content: '';
            position: absolute;
            bottom: -30%;
            left: 10%;
            width: 300px;
            height: 300px;
            background: radial-gradient(circle, rgba(255,214,0,0.08) 0%, transparent 70%);
            border-radius: 50%;
        }
        .header-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 24px;
            position: relative;
            z-index: 1;
        }
        .header h1 {
            font-size: 32px;
            font-weight: 800;
            letter-spacing: -0.5px;
            margin-bottom: 8px;
        }
        .header h1 span { color: var(--bee-yellow); }
        .header .subtitle {
            font-size: 16px;
            color: rgba(255,255,255,0.7);
            font-weight: 400;
        }
        .header .meta {
            display: flex;
            gap: 24px;
            margin-top: 16px;
            flex-wrap: wrap;
        }
        .header .meta span {
            display: flex;
            align-items: center;
            gap: 6px;
            font-size: 14px;
            color: rgba(255,255,255,0.6);
        }
        .header .meta span svg {
            width: 16px; height: 16px;
            fill: var(--bee-yellow);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 32px 24px;
        }

        .section-title {
            font-size: 22px;
            font-weight: 700;
            margin-bottom: 20px;
            padding-left: 16px;
            border-left: 4px solid var(--bee-yellow);
            color: var(--bee-black);
        }

        /* KPI Cards */
        .kpi-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 16px;
            margin-bottom: 40px;
        }
        .kpi-card {
            background: white;
            border-radius: 16px;
            padding: 24px;
            box-shadow: var(--shadow);
            transition: transform 0.2s, box-shadow 0.2s;
            position: relative;
            overflow: hidden;
        }
        .kpi-card:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-hover);
        }
        .kpi-card::before {
            content: '';
            position: absolute;
            top: 0; left: 0;
            width: 100%; height: 4px;
        }
        .kpi-card:nth-child(1)::before { background: var(--bee-yellow); }
        .kpi-card:nth-child(2)::before { background: var(--bee-red); }
        .kpi-card:nth-child(3)::before { background: var(--bee-blue); }
        .kpi-card:nth-child(4)::before { background: var(--bee-green); }
        .kpi-card:nth-child(5)::before { background: var(--bee-orange); }
        .kpi-card:nth-child(6)::before { background: var(--bee-purple); }

        .kpi-card .kpi-icon {
            width: 44px; height: 44px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 22px;
            margin-bottom: 12px;
        }
        .kpi-card:nth-child(1) .kpi-icon { background: rgba(255,214,0,0.15); }
        .kpi-card:nth-child(2) .kpi-icon { background: rgba(229,57,53,0.12); }
        .kpi-card:nth-child(3) .kpi-icon { background: rgba(30,136,229,0.12); }
        .kpi-card:nth-child(4) .kpi-icon { background: rgba(67,160,71,0.12); }
        .kpi-card:nth-child(5) .kpi-icon { background: rgba(251,140,0,0.12); }
        .kpi-card:nth-child(6) .kpi-icon { background: rgba(142,36,170,0.12); }

        .kpi-value {
            font-size: 36px;
            font-weight: 800;
            line-height: 1;
            margin-bottom: 4px;
        }
        .kpi-card:nth-child(1) .kpi-value { color: var(--bee-black); }
        .kpi-card:nth-child(2) .kpi-value { color: var(--bee-red); }
        .kpi-card:nth-child(3) .kpi-value { color: var(--bee-blue); }
        .kpi-card:nth-child(4) .kpi-value { color: var(--bee-green); }
        .kpi-card:nth-child(5) .kpi-value { color: var(--bee-orange); }
        .kpi-card:nth-child(6) .kpi-value { color: var(--bee-purple); }

        .kpi-label {
            font-size: 13px;
            color: var(--bee-gray);
            font-weight: 500;
        }

        /* Charts Grid */
        .charts-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 24px;
            margin-bottom: 40px;
        }
        @media (max-width: 768px) {
            .charts-grid { grid-template-columns: 1fr; }
        }

        .chart-card {
            background: white;
            border-radius: 16px;
            padding: 24px;
            box-shadow: var(--shadow);
        }
        .chart-card h3 {
            font-size: 16px;
            font-weight: 700;
            margin-bottom: 20px;
            color: var(--bee-dark);
        }

        /* Bar Chart */
        .bar-chart { display: flex; flex-direction: column; gap: 12px; }
        .bar-row { display: flex; align-items: center; gap: 12px; }
        .bar-label {
            min-width: 160px;
            font-size: 12px;
            font-weight: 500;
            color: var(--bee-gray);
            text-align: right;
            line-height: 1.3;
        }
        .bar-track {
            flex: 1;
            background: #f0f0f0;
            border-radius: 8px;
            height: 28px;
            position: relative;
            overflow: hidden;
        }
        .bar-fill {
            height: 100%;
            border-radius: 8px;
            display: flex;
            align-items: center;
            padding-left: 10px;
            font-size: 12px;
            font-weight: 700;
            color: white;
            transition: width 1s ease-out;
        }

        /* Horizontal donut */
        .donut-container {
            display: flex;
            align-items: center;
            gap: 32px;
        }
        .donut-svg { width: 180px; height: 180px; }
        .donut-legend { flex: 1; }
        .legend-item {
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 10px;
            font-size: 13px;
        }
        .legend-dot {
            width: 12px; height: 12px;
            border-radius: 4px;
            flex-shrink: 0;
        }
        .legend-value {
            margin-left: auto;
            font-weight: 700;
            color: var(--bee-black);
        }

        /* Top Errors */
        .errors-table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 40px;
            background: white;
            border-radius: 16px;
            overflow: hidden;
            box-shadow: var(--shadow);
        }
        .errors-table thead th {
            background: var(--bee-black);
            color: white;
            padding: 14px 16px;
            font-size: 13px;
            font-weight: 600;
            text-align: left;
        }
        .errors-table thead th:first-child { width: 50px; text-align: center; }
        .errors-table tbody td {
            padding: 14px 16px;
            font-size: 13px;
            border-bottom: 1px solid #f0f0f0;
            vertical-align: top;
        }
        .errors-table tbody tr:hover { background: #FFFDE7; }
        .errors-table tbody td:first-child {
            text-align: center;
            font-weight: 800;
            font-size: 18px;
        }

        .rank-1 { color: var(--bee-red); }
        .rank-2 { color: var(--bee-orange); }
        .rank-3 { color: var(--bee-yellow); }

        .severity-badge {
            display: inline-block;
            padding: 3px 10px;
            border-radius: 20px;
            font-size: 11px;
            font-weight: 600;
        }
        .severity-critical { background: rgba(229,57,53,0.12); color: var(--bee-red); }
        .severity-high { background: rgba(251,140,0,0.12); color: var(--bee-orange); }
        .severity-medium { background: rgba(255,214,0,0.2); color: #F9A825; }

        .status-badge {
            display: inline-block;
            padding: 3px 10px;
            border-radius: 20px;
            font-size: 11px;
            font-weight: 600;
        }
        .status-done { background: rgba(67,160,71,0.12); color: var(--bee-green); }
        .status-partial { background: rgba(251,140,0,0.12); color: var(--bee-orange); }
        .status-new { background: rgba(229,57,53,0.12); color: var(--bee-red); }

        /* Insight Cards */
        .insights-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
            gap: 20px;
            margin-bottom: 40px;
        }
        .insight-card {
            background: white;
            border-radius: 16px;
            padding: 24px;
            box-shadow: var(--shadow);
            border-top: 4px solid;
        }
        .insight-card.trend { border-color: var(--bee-blue); }
        .insight-card.warning { border-color: var(--bee-red); }
        .insight-card.success { border-color: var(--bee-green); }
        .insight-card.info { border-color: var(--bee-yellow); }

        .insight-card .insight-header {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 12px;
        }
        .insight-card .insight-icon {
            font-size: 24px;
        }
        .insight-card h4 {
            font-size: 15px;
            font-weight: 700;
        }
        .insight-card p {
            font-size: 13px;
            color: var(--bee-gray);
            line-height: 1.7;
        }

        /* Measures */
        .measures-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
            gap: 20px;
            margin-bottom: 40px;
        }
        .measure-card {
            background: white;
            border-radius: 16px;
            padding: 24px;
            box-shadow: var(--shadow);
            position: relative;
        }
        .measure-priority {
            position: absolute;
            top: 16px; right: 16px;
            font-size: 11px;
            font-weight: 700;
            padding: 4px 12px;
            border-radius: 20px;
        }
        .p1 { background: rgba(229,57,53,0.12); color: var(--bee-red); }
        .p2 { background: rgba(251,140,0,0.12); color: var(--bee-orange); }
        .p3 { background: rgba(30,136,229,0.12); color: var(--bee-blue); }

        .measure-card h4 {
            font-size: 14px;
            font-weight: 700;
            margin-bottom: 8px;
            padding-right: 60px;
        }
        .measure-card p {
            font-size: 12px;
            color: var(--bee-gray);
            line-height: 1.6;
        }
        .measure-tag {
            display: inline-block;
            margin-top: 10px;
            padding: 4px 10px;
            border-radius: 6px;
            font-size: 11px;
            font-weight: 600;
            background: #f0f0f0;
            color: var(--bee-gray);
        }
        .measure-tag.auto { background: rgba(67,160,71,0.12); color: var(--bee-green); }
        .measure-tag.process { background: rgba(30,136,229,0.12); color: var(--bee-blue); }
        .measure-tag.tech { background: rgba(142,36,170,0.12); color: var(--bee-purple); }

        /* Funnel */
        .funnel-chart {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 4px;
            margin-top: 16px;
        }
        .funnel-step {
            height: 44px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 13px;
            font-weight: 600;
            transition: all 0.3s;
        }
        .funnel-step:hover {
            filter: brightness(1.1);
            transform: scaleX(1.02);
        }

        /* Timeline */
        .timeline-chart {
            display: flex;
            align-items: flex-end;
            gap: 6px;
            height: 180px;
            padding-top: 20px;
        }
        .timeline-bar-wrap {
            flex: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
            height: 100%;
            justify-content: flex-end;
        }
        .timeline-bar {
            width: 100%;
            border-radius: 6px 6px 0 0;
            transition: height 1s ease-out;
            position: relative;
            min-height: 4px;
        }
        .timeline-bar:hover {
            filter: brightness(1.1);
        }
        .timeline-bar-label {
            font-size: 10px;
            color: var(--bee-gray);
            margin-top: 6px;
            text-align: center;
            font-weight: 500;
        }
        .timeline-bar-val {
            font-size: 10px;
            font-weight: 700;
            color: var(--bee-black);
            margin-bottom: 4px;
        }

        /* Impact Matrix */
        .impact-matrix {
            width: 100%;
            border-collapse: collapse;
            background: white;
            border-radius: 16px;
            overflow: hidden;
            box-shadow: var(--shadow);
            margin-bottom: 40px;
        }
        .impact-matrix thead th {
            background: var(--bee-dark);
            color: white;
            padding: 12px 14px;
            font-size: 12px;
            font-weight: 600;
            text-align: left;
        }
        .impact-matrix tbody td {
            padding: 12px 14px;
            font-size: 12px;
            border-bottom: 1px solid #f0f0f0;
        }
        .impact-matrix tbody tr:hover { background: #FFFDE7; }

        .dot-indicator {
            width: 10px; height: 10px;
            border-radius: 50%;
            display: inline-block;
            margin-right: 6px;
        }

        /* Footer */
        .footer {
            background: var(--bee-black);
            color: rgba(255,255,255,0.5);
            text-align: center;
            padding: 24px;
            font-size: 12px;
        }
        .footer span { color: var(--bee-yellow); font-weight: 600; }

        /* Scrollbar */
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: #ddd; border-radius: 3px; }

        /* Animated counter */
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate { animation: fadeInUp 0.6s ease-out forwards; }

        /* Full-width chart card */
        .full-width { grid-column: 1 / -1; }

        /* Correlation cards */
        .corr-row {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 12px 0;
            border-bottom: 1px solid #f0f0f0;
        }
        .corr-row:last-child { border-bottom: none; }
        .corr-factor {
            min-width: 180px;
            font-size: 13px;
            font-weight: 600;
        }
        .corr-bar-track {
            flex: 1;
            background: #f0f0f0;
            border-radius: 6px;
            height: 20px;
            overflow: hidden;
        }
        .corr-bar-fill {
            height: 100%;
            border-radius: 6px;
            display: flex;
            align-items: center;
            padding-left: 8px;
            font-size: 11px;
            font-weight: 700;
            color: white;
        }
        .corr-pct {
            min-width: 50px;
            text-align: right;
            font-weight: 700;
            font-size: 14px;
        }

        .alert-box {
            background: linear-gradient(135deg, #FFF3E0 0%, #FFF8E1 100%);
            border: 2px solid var(--bee-yellow);
            border-radius: 16px;
            padding: 20px 24px;
            margin-bottom: 32px;
            display: flex;
            align-items: flex-start;
            gap: 14px;
        }
        .alert-box .alert-icon { font-size: 28px; flex-shrink: 0; }
        .alert-box h4 {
            font-size: 15px;
            font-weight: 700;
            margin-bottom: 4px;
            color: #E65100;
        }
        .alert-box p {
            font-size: 13px;
            color: #BF360C;
            line-height: 1.6;
        }

        .checklist-summary {
            background: white;
            border-radius: 16px;
            padding: 24px;
            box-shadow: var(--shadow);
            margin-bottom: 40px;
        }
        .checklist-summary h3 {
            font-size: 16px;
            font-weight: 700;
            margin-bottom: 16px;
        }
        .mini-table {
            width: 100%;
            border-collapse: collapse;
        }
        .mini-table th {
            background: #f5f5f5;
            padding: 8px 12px;
            font-size: 11px;
            font-weight: 600;
            text-align: left;
            color: var(--bee-gray);
        }
        .mini-table td {
            padding: 8px 12px;
            font-size: 12px;
            border-bottom: 1px solid #f0f0f0;
        }
    </style>
</head>
<body>

<div class="header">
    <div class="header-content">
        <h1>Аналитика <span>повторных обращений</span></h1>
        <div class="subtitle">Билайн · Навык Mobile · Февраль 2026</div>
        <div class="meta">
            <span>
                <svg viewBox="0 0 24 24"><path d="M19 3h-1V1h-2v2H8V1H6v2H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zm0 16H5V8h14v11z"/></svg>
                Период: 17.02 — 22.02.2026
            </span>
            <span>
                <svg viewBox="0 0 24 24"><path d="M20 2H4c-1.1 0-2 .9-2 2v18l4-4h14c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2zm0 14H6l-2 2V4h16v12z"/></svg>
                Прослушано звонков: 32
            </span>
            <span>
                <svg viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/></svg>
                Все контакты являются ПО ТМ
            </span>
        </div>
    </div>
</div>

<div class="container">

    <!-- ALERT -->
    <div class="alert-box animate">
        <div class="alert-icon">⚠️</div>
        <div>
            <h4>Ключевая проблема: 50% ПО содержат ошибки в диалоге продаж</h4>
            <p>Каждый второй повторный вызов спровоцирован ошибкой сотрудника во время первичного контакта. Основная масса ошибок связана с неполным информированием о стоимости тарифа (выгода ЕЖАП, смарт-логика, тип списания) и некорректными ручными действиями при смене ТП.</p>
        </div>
    </div>

    <!-- KPI Cards -->
    <div class="kpi-grid">
        <div class="kpi-card animate">
            <div class="kpi-icon">📞</div>
            <div class="kpi-value">32</div>
            <div class="kpi-label">Всего повторных обращений</div>
        </div>
        <div class="kpi-card animate">
            <div class="kpi-icon">❌</div>
            <div class="kpi-value">16</div>
            <div class="kpi-label">ПО с ошибкой в диалоге (50%)</div>
        </div>
        <div class="kpi-card animate">
            <div class="kpi-icon">👷</div>
            <div class="kpi-value">81%</div>
            <div class="kpi-label">Влияние сотрудника на ПО</div>
        </div>
        <div class="kpi-card animate">
            <div class="kpi-icon">✅</div>
            <div class="kpi-value">81%</div>
            <div class="kpi-label">Причина ПО определена верно</div>
        </div>
        <div class="kpi-card animate">
            <div class="kpi-icon">🔄</div>
            <div class="kpi-value">41%</div>
            <div class="kpi-label">Доля «Списание АП»</div>
        </div>
        <div class="kpi-card animate">
            <div class="kpi-icon">📋</div>
            <div class="kpi-value">19%</div>
            <div class="kpi-label">Причина ПО определена неверно</div>
        </div>
    </div>

    <!-- Charts Row 1 -->
    <h2 class="section-title">Распределение по тематикам и факторам</h2>
    <div class="charts-grid">
        <div class="chart-card">
            <h3>📊 Тематика повторных обращений</h3>
            <div class="bar-chart">
                <div class="bar-row">
                    <div class="bar-label">Жалоба (обманули, вернуть ТП)</div>
                    <div class="bar-track">
                        <div class="bar-fill" style="width:100%; background: linear-gradient(90deg, #E53935, #EF5350);">16 — 50%</div>
                    </div>
                </div>
                <div class="bar-row">
                    <div class="bar-label">Списание АП</div>
                    <div class="bar-track">
                        <div class="bar-fill" style="width:81%; background: linear-gradient(90deg, #FFD600, #FFEB3B); color:#333;">13 — 41%</div>
                    </div>
                </div>
                <div class="bar-row">
                    <div class="bar-label">Интересует инфо по тарифу</div>
                    <div class="bar-track">
                        <div class="bar-fill" style="width:25%; background: linear-gradient(90deg, #1E88E5, #42A5F5);">4 — 13%</div>
                    </div>
                </div>
                <div class="bar-row">
                    <div class="bar-label">Невыполненное обещание</div>
                    <div class="bar-track">
                        <div class="bar-fill" style="width:13%; background: linear-gradient(90deg, #8E24AA, #AB47BC);">2 — 6%</div>
                    </div>
                </div>
                <div class="bar-row">
                    <div class="bar-label">Не пришел монтажник</div>
                    <div class="bar-track">
                        <div class="bar-fill" style="width:6%; background: linear-gradient(90deg, #6B6B6B, #9E9E9E);">1 — 3%</div>
                    </div>
                </div>
            </div>
            <p style="font-size:11px; color:var(--bee-gray); margin-top:12px;">*Некоторые обращения содержат несколько тематик одновременно</p>
        </div>

        <div class="chart-card">
            <h3>🎯 Кто оказал влияние на ПО</h3>
            <div class="donut-container">
                <svg class="donut-svg" viewBox="0 0 200 200">
                    <!-- Сотрудник 81% = 26 из 32 -->
                    <circle cx="100" cy="100" r="80" fill="none" stroke="#E53935" stroke-width="28"
                        stroke-dasharray="408.4 502.65" stroke-dashoffset="0" transform="rotate(-90 100 100)"/>
                    <!-- Клиент 16% = 5 -->
                    <circle cx="100" cy="100" r="80" fill="none" stroke="#1E88E5" stroke-width="28"
                        stroke-dasharray="78.5 832.5" stroke-dashoffset="-408.4" transform="rotate(-90 100 100)"/>
                    <!-- Компания 3% = 1 -->
                    <circle cx="100" cy="100" r="80" fill="none" stroke="#FFD600" stroke-width="28"
                        stroke-dasharray="15.7 895.3" stroke-dashoffset="-486.9" transform="rotate(-90 100 100)"/>
                    <text x="100" y="96" text-anchor="middle" font-size="28" font-weight="800" fill="#1A1A1A">26</text>
                    <text x="100" y="115" text-anchor="middle" font-size="11" fill="#6B6B6B">из 32</text>
                </svg>
                <div class="donut-legend">
                    <div class="legend-item">
                        <div class="legend-dot" style="background:#E53935;"></div>
                        <span>Сотрудник</span>
                        <span class="legend-value">26 (81%)</span>
                    </div>
                    <div class="legend-item">
                        <div class="legend-dot" style="background:#1E88E5;"></div>
                        <span>Клиент</span>
                        <span class="legend-value">5 (16%)</span>
                    </div>
                    <div class="legend-item">
                        <div class="legend-dot" style="background:#FFD600;"></div>
                        <span>Компания</span>
                        <span class="legend-value">1 (3%)</span>
                    </div>
                    <div style="margin-top:16px; padding:12px; background:#FFF3E0; border-radius:10px; font-size:12px; color:#E65100; font-weight:500;">
                        ⚡ 81% всех ПО — следствие действий сотрудников. Фокус на качестве диалогов — ключ к снижению ПО.
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Charts Row 2 -->
    <div class="charts-grid">
        <div class="chart-card">
            <h3>⚡ Корреляция: ошибка в диалоге → тематика ПО</h3>
            <div style="margin-top:8px;">
                <div class="corr-row">
                    <div class="corr-factor">Жалоба (обманули)</div>
                    <div class="corr-bar-track">
                        <div class="corr-bar-fill" style="width:69%; background:linear-gradient(90deg,#E53935,#EF5350);">11 из 16</div>
                    </div>
                    <div class="corr-pct" style="color:#E53935;">69%</div>
                </div>
                <div class="corr-row">
                    <div class="corr-factor">Списание АП</div>
                    <div class="corr-bar-track">
                        <div class="corr-bar-fill" style="width:23%; background:linear-gradient(90deg,#FFD600,#FFEB3B); color:#333;">3 из 13</div>
                    </div>
                    <div class="corr-pct" style="color:#F9A825;">23%</div>
                </div>
                <div class="corr-row">
                    <div class="corr-factor">Инфо по тарифу</div>
                    <div class="corr-bar-track">
                        <div class="corr-bar-fill" style="width:50%; background:linear-gradient(90deg,#1E88E5,#42A5F5);">2 из 4</div>
                    </div>
                    <div class="corr-pct" style="color:#1E88E5;">50%</div>
                </div>
            </div>
            <p style="font-size:11px; color:var(--bee-gray); margin-top:12px;">
                Жалобы «обманули / некорректно проконсультировали» чаще всего содержат ошибки сотрудника (69%). При «Списании АП» ошибки реже — часто клиент обращается за уточнением информации.
            </p>
        </div>

        <div class="chart-card">
            <h3>🔄 Воронка причин ПО</h3>
            <div class="funnel-chart">
                <div class="funnel-step" style="width:100%; background:linear-gradient(90deg,#E53935,#EF5350);">
                    Всего ПО — 32 обращения
                </div>
                <div class="funnel-step" style="width:81%; background:linear-gradient(90deg,#FF7043,#FF8A65);">
                    Влияние сотрудника — 26
                </div>
                <div class="funnel-step" style="width:50%; background:linear-gradient(90deg,#FFD600,#FFEB3B); color:#333;">
                    Ошибка в диалоге — 16
                </div>
                <div class="funnel-step" style="width:31%; background:linear-gradient(90deg,#1E88E5,#42A5F5);">
                    Не озвучена выгода ЕЖАП — 6
                </div>
                <div class="funnel-step" style="width:19%; background:linear-gradient(90deg,#8E24AA,#AB47BC);">
                    Ручная смена ТП — 3
                </div>
            </div>
        </div>
    </div>

    <!-- Daily Distribution -->
    <div class="charts-grid">
        <div class="chart-card full-width">
            <h3>📅 Распределение ПО по дням недели</h3>
            <div class="timeline-chart">
                <div class="timeline-bar-wrap">
                    <div class="timeline-bar-val">1</div>
                    <div class="timeline-bar" style="height:8%; background:linear-gradient(180deg,#1E88E5,#42A5F5);"></div>
                    <div class="timeline-bar-label">Пн<br>17.02</div>
                </div>
                <div class="timeline-bar-wrap">
                    <div class="timeline-bar-val">8</div>
                    <div class="timeline-bar" style="height:67%; background:linear-gradient(180deg,#E53935,#EF5350);"></div>
                    <div class="timeline-bar-label">Вт<br>18.02</div>
                </div>
                <div class="timeline-bar-wrap">
                    <div class="timeline-bar-val">10</div>
                    <div class="timeline-bar" style="height:83%; background:linear-gradient(180deg,#E53935,#EF5350);"></div>
                    <div class="timeline-bar-label">Ср<br>19.02</div>
                </div>
                <div class="timeline-bar-wrap">
                    <div class="timeline-bar-val">6</div>
                    <div class="timeline-bar" style="height:50%; background:linear-gradient(180deg,#FF7043,#FF8A65);"></div>
                    <div class="timeline-bar-label">Чт<br>20.02</div>
                </div>
                <div class="timeline-bar-wrap">
                    <div class="timeline-bar-val">6</div>
                    <div class="timeline-bar" style="height:50%; background:linear-gradient(180deg,#FF7043,#FF8A65);"></div>
                    <div class="timeline-bar-label">Пт<br>21.02</div>
                </div>
                <div class="timeline-bar-wrap">
                    <div class="timeline-bar-val">3</div>
                    <div class="timeline-bar" style="height:25%; background:linear-gradient(180deg,#FFD600,#FFEB3B);"></div>
                    <div class="timeline-bar-label">Сб<br>22.02</div>
                </div>
            </div>
        </div>
    </div>

    <!-- Top Errors -->
    <h2 class="section-title">Топ ошибки, провоцирующие повторные обращения</h2>
    <table class="errors-table">
        <thead>
            <tr>
                <th>#</th>
                <th>Ошибка</th>
                <th>Кол-во</th>
                <th>% от ПО с ошибками</th>
                <th>Критичность</th>
                <th>Статус автоматизации</th>
                <th>Описание влияния на ПО</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td class="rank-1">1</td>
                <td><strong>Не озвучена выгода ЕЖАП</strong></td>
                <td><strong>6</strong></td>
                <td>38%</td>
                <td><span class="severity-badge severity-critical">Критичная</span></td>
                <td><span class="status-badge status-done">✅ Автоматизирована</span></td>
                <td>Клиент не понимает, что при разовом списании АП за месяц тариф дешевле. Ожидает посуточную плату, видит большие списания → обращается повторно</td>
            </tr>
            <tr>
                <td class="rank-2">2</td>
                <td><strong>Не озвучена смарт-логика (3 АП)</strong></td>
                <td><strong>3</strong></td>
                <td>19%</td>
                <td><span class="severity-badge severity-critical">Критичная</span></td>
                <td><span class="status-badge status-done">✅ Автоматизирована</span></td>
                <td>Клиенту названа только 1 АП (со скидкой), не озвучены суточная и базовая → клиент чувствует обман при реальном списании</td>
            </tr>
            <tr>
                <td class="rank-2">3</td>
                <td><strong>Некорректная ручная смена ТП</strong></td>
                <td><strong>3</strong></td>
                <td>19%</td>
                <td><span class="severity-badge severity-critical">Критичная</span></td>
                <td><span class="status-badge status-new">❌ Не автоматизирована</span></td>
                <td>Не подключены пакеты минут/интернета, подключены другие скидки, перепутаны номера. Клиент получает не те услуги → жалоба</td>
            </tr>
            <tr>
                <td class="rank-2">4</td>
                <td><strong>Не озвучен тип списания (сутки/месяц)</strong></td>
                <td><strong>3</strong></td>
                <td>19%</td>
                <td><span class="severity-badge severity-high">Высокая</span></td>
                <td><span class="status-badge status-partial">⚠️ Частично</span></td>
                <td>Клиент не знает как спишется АП после смены ТП, видит неожиданные списания → обращается за разъяснениями</td>
            </tr>
            <tr>
                <td class="rank-3">5</td>
                <td><strong>Невыполненное обещание сотрудника</strong></td>
                <td><strong>3</strong></td>
                <td>19%</td>
                <td><span class="severity-badge severity-high">Высокая</span></td>
                <td><span class="status-badge status-new">❌ Не автоматизирована</span></td>
                <td>Сотрудник обещал подключить услугу/ФК — не выполнил. Клиент ожидает результат, не получает → повторный звонок</td>
            </tr>
            <tr>
                <td>6</td>
                <td><strong>Не озвучен срок скидки</strong></td>
                <td><strong>1</strong></td>
                <td>6%</td>
                <td><span class="severity-badge severity-medium">Средняя</span></td>
                <td><span class="status-badge status-done">✅ Автоматизирована</span></td>
                <td>Срок скидки озвучен в конце диалога, АП без скидки не связана с базовой стоимостью → клиент думает, что условия бессрочные</td>
            </tr>
            <tr>
                <td>7</td>
                <td><strong>Некорректная информация по ТП/услугам</strong></td>
                <td><strong>1</strong></td>
                <td>6%</td>
                <td><span class="severity-badge severity-medium">Средняя</span></td>
                <td><span class="status-badge status-new">❌ Не автоматизирована</span></td>
                <td>Озвучена неверная стоимость посуточного списания, не уточнено что сумма — средний расход за 3 месяца</td>
            </tr>
        </tbody>
    </table>

    <!-- What influences PO -->
    <h2 class="section-title">Что влияет на повторные обращения: факторный анализ</h2>
    <table class="impact-matrix">
        <thead>
            <tr>
                <th>Фактор</th>
                <th>Влияние</th>
                <th>Кол-во ПО</th>
                <th>Доля</th>
                <th>Подробности</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td><span class="dot-indicator" style="background:#E53935;"></span><strong>Неполное информирование о стоимости</strong></td>
                <td style="color:#E53935; font-weight:700;">Критичное</td>
                <td>10</td>
                <td>31%</td>
                <td>Не озвучена выгода ЕЖАП, смарт-логика (3 АП), тип списания, срок скидки. Клиент получает «сюрприз» при списании → ПО</td>
            </tr>
            <tr>
                <td><span class="dot-indicator" style="background:#FF7043;"></span><strong>Некорректные ручные действия</strong></td>
                <td style="color:#FF7043; font-weight:700;">Высокое</td>
                <td>4</td>
                <td>13%</td>
                <td>Ручная смена ТП с ошибками: не подключены пакеты, перепутаны номера, подключение без согласия</td>
            </tr>
            <tr>
                <td><span class="dot-indicator" style="background:#FB8C00;"></span><strong>Невыполненные обещания</strong></td>
                <td style="color:#FB8C00; font-weight:700;">Высокое</td>
                <td>3</td>
                <td>9%</td>
                <td>Обещали подключить доп. номер, ФК на 10 дней — не выполнено. Разрушает доверие клиента</td>
            </tr>
            <tr>
                <td><span class="dot-indicator" style="background:#1E88E5;"></span><strong>Недостаток самообслуживания</strong></td>
                <td style="color:#1E88E5; font-weight:700;">Среднее</td>
                <td>5</td>
                <td>16%</td>
                <td>Клиент не знает как проверить расходы в МП, какие услуги подключены, когда следующее списание. Не продвигали МП в диалоге</td>
            </tr>
            <tr>
                <td><span class="dot-indicator" style="background:#8E24AA;"></span><strong>Поздние/некорректные SMS</strong></td>
                <td style="color:#8E24AA; font-weight:700;">Среднее</td>
                <td>3</td>
                <td>9%</td>
                <td>SMS о балансе приходит после пополнения, SMS об обновлении ПД без пояснений, SMS о списании ЕЖАП без контекста</td>
            </tr>
            <tr>
                <td><span class="dot-indicator" style="background:#00897B;"></span><strong>Отсутствие автоперерасчёта</strong></td>
                <td style="color:#00897B; font-weight:700;">Среднее</td>
                <td>3</td>
                <td>9%</td>
                <td>При смене ТП нет автоматического перерасчёта за старый ТП. Клиент видит двойные списания → ПО</td>
            </tr>
            <tr>
                <td><span class="dot-indicator" style="background:#9E9E9E;"></span><strong>Клиентские факторы</strong></td>
                <td style="color:#9E9E9E; font-weight:700;">Низкое</td>
                <td>5</td>
                <td>16%</td>
                <td>Клиент сам инициирует ПО без влияния ЦТМ: хочет уменьшить тариф, не может разобраться в МП, спрашивает про другой номер</td>
            </tr>
        </tbody>
    </table>

    <!-- Trends & Insights -->
    <h2 class="section-title">Тренды и ключевые инсайты</h2>
    <div class="insights-grid">
        <div class="insight-card warning">
            <div class="insight-header">
                <div class="insight-icon">🔥</div>
                <h4>Тренд #1: Каскадное влияние ошибок стоимости</h4>
            </div>
            <p>Ошибки по информированию о стоимости (выгода ЕЖАП, смарт-логика, тип списания, срок скидки) составляют <strong>31% всех ПО</strong>. При этом каждая такая ошибка порождает не один, а <strong>цепочку повторных обращений</strong>: клиент сначала звонит уточнить почему списано больше, затем жалуется на обман, затем просит вернуть старый тариф. Одна ошибка = 2-3 повторных контакта.</p>
        </div>
        <div class="insight-card warning">
            <div class="insight-header">
                <div class="insight-icon">🛠️</div>
                <h4>Тренд #2: Ручная смена ТП — зона высокого риска</h4>
            </div>
            <p>В 3 из 32 случаев (9%) ручная смена ТП привела к критическим ошибкам: <strong>не подключены пакеты, перепутаны номера, подключение без согласия</strong>. Сотрудники путают номера в CSM, не проверяют начисление пакетов после ручной смены. Это одна из самых «дорогих» ошибок — клиент теряет услуги и несёт незапланированные расходы.</p>
        </div>
        <div class="insight-card info">
            <div class="insight-header">
                <div class="insight-icon">💬</div>
                <h4>Тренд #3: SMS-коммуникация усиливает ПО</h4>
            </div>
            <p>В 3 случаях SMS спровоцировало повторное обращение: SMS о балансе < 30₽ пришло <strong>после</strong> пополнения (клиент в панике), SMS «обновление услуг» воспринято как смена ТП, SMS об обновлении ПД без пояснений. Проблема не в содержании SMS, а в <strong>тайминге и формулировках</strong>.</p>
        </div>
        <div class="insight-card info">
            <div class="insight-header">
                <div class="insight-icon">📱</div>
                <h4>Тренд #4: Недопродвижение МП</h4>
            </div>
            <p>В 5 случаях (16%) клиент обратился повторно с вопросом, который мог решить самостоятельно через МП: узнать расходы, проверить услуги, увидеть дату обновления пакетов. Однако <strong>сотрудники не продвигали МП</strong> в первичном диалоге, упуская возможность перевести клиента на самообслуживание.</p>
        </div>
        <div class="insight-card success">
            <div class="insight-header">
                <div class="insight-icon">✅</div>
                <h4>Тренд #5: Автоматизация уже работает</h4>
            </div>
            <p>Ключевые ошибки <strong>выгода ЕЖАП и смарт-логика (3 АП) уже автоматизированы</strong>. Это значит, что оставшиеся случаи — это либо звонки до внедрения автоматизации, либо пограничные кейсы. Необходимо <strong>мониторить снижение</strong> данных ошибок в следующих периодах.</p>
        </div>
        <div class="insight-card trend">
            <div class="insight-header">
                <div class="insight-icon">🎯</div>
                <h4>Тренд #6: Обещания = доверие = ПО</h4>
            </div>
            <p>3 случая невыполненных обещаний (подключить доп. номер, ФК на 10 дней). Сотрудники дают обещания в маршрутизационных звонках, но <strong>не фиксируют их в системе</strong>. В автоматике нет ошибки «невыполненное обещание» — она не отслеживается и не штрафуется.</p>
        </div>
    </div>

    <!-- Reason determination accuracy -->
    <div class="charts-grid">
        <div class="chart-card">
            <h3>🎯 Точность определения причины ПО</h3>
            <div class="donut-container">
                <svg class="donut-svg" viewBox="0 0 200 200">
                    <circle cx="100" cy="100" r="80" fill="none" stroke="#43A047" stroke-width="28"
                        stroke-dasharray="408.4 502.65" stroke-dashoffset="0" transform="rotate(-90 100 100)"/>
                    <circle cx="100" cy="100" r="80" fill="none" stroke="#E53935" stroke-width="28"
                        stroke-dasharray="94.2 816.8" stroke-dashoffset="-408.4" transform="rotate(-90 100 100)"/>
                    <text x="100" y="90" text-anchor="middle" font-size="28" font-weight="800" fill="#43A047">81%</text>
                    <text x="100" y="115" text-anchor="middle" font-size="11" fill="#6B6B6B">верно</text>
                </svg>
                <div class="donut-legend">
                    <div class="legend-item">
                        <div class="legend-dot" style="background:#43A047;"></div>
                        <span>Определена верно</span>
                        <span class="legend-value">26 (81%)</span>
                    </div>
                    <div class="legend-item">
                        <div class="legend-dot" style="background:#E53935;"></div>
                        <span>Определена неверно</span>
                        <span class="legend-value">6 (19%)</span>
                    </div>
                    <div style="margin-top:16px; padding:12px; background:#FFEBEE; border-radius:10px; font-size:12px; color:#C62828; font-weight:500;">
                        ⚠️ В 6 случаях РА определила причину неверно. Чаще всего вместо «Списание АП» указывалась «Жалоба» — клиент жаловался на списание, а не на консультацию.
                    </div>
                </div>
            </div>
        </div>

        <div class="chart-card">
            <h3>📋 Неверно определённые причины ПО</h3>
            <div style="font-size:13px;">
                <div style="padding:12px 0; border-bottom:1px solid #f0f0f0;">
                    <div style="display:flex; justify-content:space-between; margin-bottom:4px;">
                        <strong style="color:#E53935;">Указано: «Жалоба»</strong>
                        <span style="color:var(--bee-gray);">3 кейса</span>
                    </div>
                    <div style="color:var(--bee-gray); font-size:12px;">Верная причина: «Списание АП» — клиент жаловался на непонятные списания, а не на качество консультации</div>
                </div>
                <div style="padding:12px 0; border-bottom:1px solid #f0f0f0;">
                    <div style="display:flex; justify-content:space-between; margin-bottom:4px;">
                        <strong style="color:#E53935;">Указано: «Не пришёл монтажник»</strong>
                        <span style="color:var(--bee-gray);">1 кейс</span>
                    </div>
                    <div style="color:var(--bee-gray); font-size:12px;">Верная причина: не связано со звонком ТМ Mobile, вопрос по ДИ на другом номере</div>
                </div>
                <div style="padding:12px 0; border-bottom:1px solid #f0f0f0;">
                    <div style="display:flex; justify-content:space-between; margin-bottom:4px;">
                        <strong style="color:#E53935;">Указано: «Жалоба»</strong>
                        <span style="color:var(--bee-gray);">1 кейс</span>
                    </div>
                    <div style="color:var(--bee-gray); font-size:12px;">Верная причина: SMS об обновлении ПД — клиент обратился из-за SMS, а не из-за консультации</div>
                </div>
                <div style="padding:12px 0;">
                    <div style="display:flex; justify-content:space-between; margin-bottom:4px;">
                        <strong style="color:#E53935;">Указано: «Жалоба»</strong>
                        <span style="color:var(--bee-gray);">1 кейс</span>
                    </div>
                    <div style="color:var(--bee-gray); font-size:12px;">Верная причина: клиент сам нашёл предложение в МП, не связано с ЦМ звонком</div>
                </div>
            </div>
        </div>
    </div>

    <!-- Measures -->
    <h2 class="section-title">Мероприятия для сокращения повторных обращений</h2>
    <div class="measures-grid">
        <div class="measure-card">
            <span class="measure-priority p1">P1 — Критично</span>
            <h4>Информирование о типе списания АП в резюме диалога</h4>
            <p>В резюме каждого диалога продаж указывать: какой тип списания будет применён (посуточный/ежемесячный), какая сумма спишется, и рекомендовать пополнить баланс для ЕЖАП. Отправлять SMS после смены ТП с полной информацией о порядке списания.</p>
            <span class="measure-tag process">Процесс</span>
            <span class="measure-tag auto">Автоматизация</span>
        </div>
        <div class="measure-card">
            <span class="measure-priority p1">P1 — Критично</span>
            <h4>Контроль ручной смены ТП</h4>
            <p>При ручной смене ТП через CSM: обязательная проверка начисления АП и обещанных пакетов минут/интернета. Не производить ручную смену на другом номере в рамках одного диалога. После завершения работы с контактом — закрывать CSM. Если возможно — ограничить ручную смену через SM.</p>
            <span class="measure-tag process">Процесс</span>
            <span class="measure-tag tech">Автоматизация/IVR</span>
        </div>
        <div class="measure-card">
            <span class="measure-priority p1">Критично</span>
            <h4>Озвучивать все АП до согласия клиента</h4>
            <p>Все суммы АП (со скидкой, без скидки, суточная) озвучивать в одной фразе, а не на разных этапах диалога. Срок скидки озвучивать до получения согласия, а не после. Базовую стоимость привязывать к фразе о стоимости ТП.</p>
            <span class="measure-tag process">Процесс</span>
            <span class="measure-tag auto">✅ Частично автоматизировано</span>
        </div>
        <div class="measure-card">
            <span class="measure-priority p1">P1 — Критично</span>
            <h4>Автоматический перерасчёт при смене ТП</h4>
            <p>Настроить автоматический перерасчёт средств при смене ТП: если ЕЖАП за старый тариф был оплачен и автовозврат не предусмотрен — делать перерасчёт вручную и информировать клиента. Оповещать клиента о необходимости дополнить баланс для ЕЖАП нового ТП.</p>
            <span class="measure-tag tech">Техническое решение</span>
            <span class="measure-tag auto">Автоматизация</span>
        </div>
        <div class="measure-card">
            <span class="measure-priority p2">P2 — Важно</span>
            <h4>Фиксация и контроль обещаний</h4>
            <p>Обязать сотрудников фиксировать все обещания клиентам в системе. Ввести ошибку в скоринг: «невыполненное обещание». После подключения услуг проверять корректность: списались ли деньги, активировалась ли услуга. Особенно при маршрутизационных звонках.</p>
            <span class="measure-tag process">Процесс</span>
        </div>
        <div class="measure-card">
            <span class="measure-priority p2">P2 — Важно</span>
            <h4>Оптимизация SMS-коммуникаций</h4>
            <p>1) SMS о балансе менее XX рублей — отправлять ДО автосписания, а не после пополнения. 2) SMS о «обновлении услуг» — переформулировать (клиент думает, что ТП изменится). 3) SMS об обновлении ПД — указывать причину и способы актуализации. 4) SMS после списания ЕЖАП — информировать, что ТП оплачен на 30 дней.</p>
            <span class="measure-tag auto">Автоматизация</span>
            <span class="measure-tag tech">IVR/SMS</span>
        </div>
        <div class="measure-card">
            <span class="measure-priority p2">P2 — Важно</span>
            <h4>Продвижение МП для самообслуживания</h4>
            <p>При любом вопросе клиента о расходах, услугах, дате обновления — продвигать МП: где и как проверить самостоятельно. Если клиент интересуется отключением платных услуг — рассказать о МП. Цель: перевести информационные запросы на самообслуживание.</p>
            <span class="measure-tag process">Процесс</span>
        </div>
        <div class="measure-card">
            <span class="measure-priority p2">P2 — Важно</span>
            <h4>SMS о доверительном платеже</h4>
            <p>Направлять SMS клиентам после взятия ДП: когда и какая сумма спишется, размер комиссии. Это снизит ПО по тематике «Списание АП», когда клиент не ожидает списания комиссии за ДП.</p>
            <span class="measure-tag auto">Автоматизация</span>
        </div>
        <div class="measure-card">
            <span class="measure-priority p3">P3 — Желательно</span>
            <h4>Не акцентировать на архивности тарифа</h4>
            <p>Не говорить клиенту «ваш тариф архивный» или «оставить нельзя» — это вызывает ощущение принуждения. Клиент должен понимать, что у него есть выбор. Ввести ошибку в скоринг по данному вопросу.</p>
            <span class="measure-tag process">Процесс</span>
        </div>
        <div class="measure-card">
            <span class="measure-priority p3">P3 — Желательно</span>
            <h4>Скоринг: корректная информация по ТП</h4>
            <p>Ввести ошибку в скоринг «некорректная информация по текущему ТП». Если на номере есть переплаты — озвучивать за что именно были списания. Использовать ССВО в работе для предоставления точных данных.</p>
            <span class="measure-tag process">Процесс</span>
            <span class="measure-tag tech">Диагностика</span>
        </div>
        <div class="measure-card">
            <span class="measure-priority p3">P3 — Желательно</span>
            <h4>Скоринг: срок ФК</h4>
            <p>Ввести ошибку в скоринг «некорректный срок ФК». Сотрудники обещают ФК на 10 дней, а начисляется на 3. Клиент уходит в минус и обращается повторно с жалобой на обман.</p>
            <span class="measure-tag process">Процесс</span>
        </div>
        <div class="measure-card">
            <span class="measure-priority p3">P3 — Желательно</span>
            <h4>Проверка корректности подключения ДП</h4>
            <p>Если клиент просит сотрудника подключить ДП — после подключения сотрудник обязан проверить: корректность подключения, списались ли деньги, активна ли услуга. Особенно при технических сбоях, когда подключение может пройти некорректно.</p>
            <span class="measure-tag process">Процесс</span>
        </div>
    </div>

    <!-- Conclusions -->
    <h2 class="section-title">Выводы</h2>
    <div style="background:white; border-radius:16px; padding:28px; box-shadow:var(--shadow); margin-bottom:40px;">
        <div style="display:grid; grid-template-columns:repeat(auto-fit, minmax(300px, 1fr)); gap:24px;">

            <div>
                <h3 style="font-size:15px; font-weight:700; margin-bottom:12px; color:#E53935;">🔴 Главный вывод</h3>
                <p style="font-size:13px; color:var(--bee-gray); line-height:1.8;">
                    <strong>Основной драйвер повторных обращений — неполное информирование клиента о стоимости тарифа.</strong> Комбинация ошибок «выгода ЕЖАП + смарт-логика + тип списания» покрывает более 50% всех ошибок в диалогах. Даже при автоматизации данных ошибок, проблема частично сохраняется — требуется контроль внедрения и мониторинг.
                </p>
            </div>

            <div>
                <h3 style="font-size:15px; font-weight:700; margin-bottom:12px; color:#FF7043;">🟠 Процессные проблемы</h3>
                <p style="font-size:13px; color:var(--bee-gray); line-height:1.8;">
                    <strong>Ручная смена ТП — критический процессный риск.</strong> Сотрудники путают номера, не подключают пакеты, меняют ТП без согласия. Требуется ужесточение контроля и приоритет автоматического подключения. Невыполненные обещания не отслеживаются системой — нужен скоринг и фиксация.
                </p>
            </div>

            <div>
                <h3 style="font-size:15px; font-weight:700; margin-bottom:12px; color:#1E88E5;">🔵 Системные проблемы</h3>
                <p style="font-size:13px; color:var(--bee-gray); line-height:1.8;">
                    <strong>SMS-коммуникация и отсутствие автоперерасчёта</strong> создают «сюрпризы» для клиентов. SMS приходят с задержкой или без контекста, перерасчёт за старый ТП не производится автоматически. Это технические решения, которые можно внедрить без участия сотрудников.
                </p>
            </div>

            <div>
                <h3 style="font-size:15px; font-weight:700; margin-bottom:12px; color:#43A047;">🟢 Быстрые победы</h3>
                <p style="font-size:13px; color:var(--bee-gray); line-height:1.8;">
                    <strong>Продвижение МП и корректировка SMS</strong> — мероприятия с быстрым эффектом. Если в каждом диалоге продвигать МП для самостоятельной проверки расходов, можно перевести до 16% информационных ПО на самообслуживание. Корректировка тайминга SMS снизит панику при неожиданных уведомлениях.
                </p>
            </div>

        </div>

        <div style="margin-top:24px; padding:20px; background:linear-gradient(135deg, #FFFDE7 0%, #FFF8E1 100%); border-radius:12px; border-left:4px solid var(--bee-yellow);">
            <h4 style="font-size:14px; font-weight:700; margin-bottom:8px;">📈 Ожидаемый эффект от внедрения мероприятий:</h4>
            <div style="display:grid; grid-template-columns:repeat(auto-fit, minmax(200px, 1fr)); gap:16px; font-size:13px;">
                <div>
                    <div style="font-size:24px; font-weight:800; color:var(--bee-green);">~30-40%</div>
                    <div style="color:var(--bee-gray);">Снижение ПО по тематике «Списание АП» за счёт информирования о типе списания и перерасчёта</div>
                </div>
                <div>
                    <div style="font-size:24px; font-weight:800; color:var(--bee-green);">~50%</div>
                    <div style="color:var(--bee-gray);">Снижение ПО по «Жалоба / обманули» за счёт автоматизации выгода ЕЖАП и смарт-логики</div>
                </div>
                <div>
                    <div style="font-size:24px; font-weight:800; color:var(--bee-green);">~16%</div>
                    <div style="color:var(--bee-gray);">Перевод информационных ПО на самообслуживание через МП</div>
                </div>
            </div>
        </div>
    </div>

    <!-- Auto-status summary -->
    <h2 class="section-title">Статус автоматизации выявленных ошибок</h2>
    <div class="charts-grid">
        <div class="chart-card">
            <h3>🤖 Что уже автоматизировано vs что требует действий</h3>
            <div style="display:flex; gap:20px; margin-bottom:20px;">
                <div style="flex:1; background:rgba(67,160,71,0.08); border-radius:12px; padding:16px; text-align:center;">
                    <div style="font-size:28px; font-weight:800; color:#43A047;">4</div>
                    <div style="font-size:12px; color:var(--bee-gray);">Автоматизировано</div>
                </div>
                <div style="flex:1; background:rgba(229,57,53,0.08); border-radius:12px; padding:16px; text-align:center;">
                    <div style="font-size:28px; font-weight:800; color:#E53935;">5</div>
                    <div style="font-size:12px; color:var(--bee-gray);">Требует действий</div>
                </div>
            </div>
            <div style="font-size:12px;">
                <div style="display:flex; align-items:center; gap:8px; padding:8px 0; border-bottom:1px solid #f0f0f0;">
                    <span class="status-badge status-done">✅</span>
                    <span><strong>Выгода ЕЖАП</strong> — автоматизирована</span>
                </div>
                <div style="display:flex; align-items:center; gap:8px; padding:8px 0; border-bottom:1px solid #f0f0f0;">
                    <span class="status-badge status-done">✅</span>
                    <span><strong>Смарт-логика (3 АП)</strong> — автоматизирована</span>
                </div>
                <div style="display:flex; align-items:center; gap:8px; padding:8px 0; border-bottom:1px solid #f0f0f0;">
                    <span class="status-badge status-done">✅</span>
                    <span><strong>Срок скидки</strong> — автоматизирован</span>
                </div>
                <div style="display:flex; align-items:center; gap:8px; padding:8px 0; border-bottom:1px solid #f0f0f0;">
                    <span class="status-badge status-done">✅</span>
                    <span><strong>Подключение без согласия</strong> — автоматизировано</span>
                </div>
                <div style="display:flex; align-items:center; gap:8px; padding:8px 0; border-bottom:1px solid #f0f0f0;">
                    <span class="status-badge status-new">❌</span>
                    <span><strong>Ручная смена ТП</strong> — требует контроля</span>
                </div>
                <div style="display:flex; align-items:center; gap:8px; padding:8px 0; border-bottom:1px solid #f0f0f0;">
                    <span class="status-badge status-new">❌</span>
                    <span><strong>Невыполненные обещания</strong> — нет скоринга</span>
                </div>
                <div style="display:flex; align-items:center; gap:8px; padding:8px 0; border-bottom:1px solid #f0f0f0;">
                    <span class="status-badge status-new">❌</span>
                    <span><strong>Информирование о типе списания</strong> — не автоматизировано</span>
                </div>
                <div style="display:flex; align-items:center; gap:8px; padding:8px 0; border-bottom:1px solid #f0f0f0;">
                    <span class="status-badge status-new">❌</span>
                    <span><strong>SMS-коммуникации</strong> — требует переработки</span>
                </div>
                <div style="display:flex; align-items:center; gap:8px; padding:8px 0;">
                    <span class="status-badge status-new">❌</span>
                    <span><strong>Автоперерасчёт при смене ТП</strong> — техническое решение</span>
                </div>
            </div>
        </div>

        <div class="chart-card">
            <h3>🎯 Матрица приоритетов мероприятий</h3>
            <div style="position:relative; min-height:350px;">
                <!-- Axes -->
                <div style="position:absolute; bottom:30px; left:50px; right:20px; height:1px; background:#ddd;"></div>
                <div style="position:absolute; top:20px; left:50px; bottom:30px; width:1px; background:#ddd;"></div>
                <div style="position:absolute; bottom:10px; left:50%; transform:translateX(-50%); font-size:11px; color:var(--bee-gray); font-weight:600;">Влияние на снижение ПО →</div>
                <div style="position:absolute; top:50%; left:10px; transform:rotate(-90deg) translateX(-50%); font-size:11px; color:var(--bee-gray); font-weight:600;">Сложность внедрения →</div>

                <!-- Quadrant labels -->
                <div style="position:absolute; top:25px; right:25px; font-size:10px; color:#43A047; font-weight:600;">ВЫСОКОЕ ВЛИЯНИЕ / НИЗКАЯ СЛОЖНОСТЬ</div>
                <div style="position:absolute; top:25px; left:55px; font-size:10px; color:#FB8C00; font-weight:600;">ВЫСОКОЕ ВЛИЯНИЕ / ВЫСОКАЯ СЛОЖНОСТЬ</div>
                <div style="position:absolute; bottom:35px; right:25px; font-size:10px; color:#1E88E5; font-weight:600;">НИЗКОЕ ВЛИЯНИЕ / НИЗКАЯ СЛОЖНОСТЬ</div>

                <!-- Points -->
                <div style="position:absolute; top:60px; right:40px; width:14px; height:14px; border-radius:50%; background:#E53935; cursor:pointer;" title="Информирование о типе списания"></div>
                <div style="position:absolute; top:100px; left:80px; width:14px; height:14px; border-radius:50%; background:#E53935; cursor:pointer;" title="Автоперерасчёт при смене ТП"></div>
                <div style="position:absolute; top:120px; left:120px; width:14px; height:14px; border-radius:50%; background:#FF7043; cursor:pointer;" title="Контроль ручной смены ТП"></div>
                <div style="position:absolute; top:50px; right:100px; width:14px; height:14px; border-radius:50%; background:#43A047; cursor:pointer;" title="Продвижение МП"></div>
                <div style="position:absolute; top:40px; right:160px; width:14px; height:14px; border-radius:50%; background:#43A047; cursor:pointer;" title="Фиксация обещаний"></div>
                <div style="position:absolute; top:80px; right:70px; width:14px; height:14px; border-radius:50%; background:#43A047; cursor:pointer;" title="Оптимизация SMS"></div>
                <div style="position:absolute; bottom:60px; right:50px; width:14px; height:14px; border-radius:50%; background:#1E88E5; cursor:pointer;" title="Не акцентировать на архивности"></div>
                <div style="position:absolute; top:140px; right:130px; width:14px; height:14px; border-radius:50%; background:#FB8C00; cursor:pointer;" title="Проверка подключения ДП"></div>

                <!-- Legend -->
                <div style="position:absolute; bottom:35px; left:55px; font-size:10px; display:flex; gap:12px;">
                    <span style="display:flex; align-items:center; gap:4px;"><span style="width:8px; height:8px; border-radius:50%; background:#E53935; display:inline-block;"></span> P1</span>
                    <span style="display:flex; align-items:center; gap:4px;"><span style="width:8px; height:8px; border-radius:50%; background:#FB8C00; display:inline-block;"></span> P2</span>
                    <span style="display:flex; align-items:center; gap:4px;"><span style="width:8px; height:8px; border-radius:50%; background:#43A047; display:inline-block;"></span> Quick win</span>
                    <span style="display:flex; align-items:center; gap:4px;"><span style="width:8px; height:8px; border-radius:50%; background:#1E88E5; display:inline-block;"></span> P3</span>
                </div>
            </div>
        </div>
    </div>

</div>

<div class="footer">
    <span>Билайн</span> · Аналитика повторных обращений · Навык Mobile · Февраль 2026<br>
    Данные основаны на чек-листе прослушивания 32 звонков с ПО за период 17.02 — 22.02.2026
</div>

</body>
</html>
