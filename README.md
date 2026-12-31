# -<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>確定申告サポート | 領収書仕分け・経費管理</title>
    <!-- ホーム画面追加時のアイコン・アプリ名設定 -->
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-title" content="領収書管理">
    <meta name="theme-color" content="#0d9488">
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0%25' y1='0%25' x2='100%25' y2='100%25'%3E%3Cstop offset='0%25' stop-color='%2314b8a6'/%3E%3Cstop offset='100%25' stop-color='%232563eb'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='180' height='180' rx='36' fill='url(%23g)'/%3E%3Crect x='48' y='34' width='84' height='112' rx='8' fill='%23ffffff'/%3E%3Crect x='64' y='56' width='52' height='8' rx='4' fill='%230d9488'/%3E%3Crect x='64' y='76' width='52' height='6' rx='3' fill='%23cbd5e1'/%3E%3Crect x='64' y='92' width='36' height='6' rx='3' fill='%23cbd5e1'/%3E%3Crect x='64' y='112' width='52' height='12' rx='4' fill='%232563eb'/%3E%3C/svg%3E">
    <link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0%25' y1='0%25' x2='100%25' y2='100%25'%3E%3Cstop offset='0%25' stop-color='%2314b8a6'/%3E%3Cstop offset='100%25' stop-color='%232563eb'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='180' height='180' rx='36' fill='url(%23g)'/%3E%3Crect x='48' y='34' width='84' height='112' rx='8' fill='%23ffffff'/%3E%3Crect x='64' y='56' width='52' height='8' rx='4' fill='%230d9488'/%3E%3Crect x='64' y='76' width='52' height='6' rx='3' fill='%23cbd5e1'/%3E%3Crect x='64' y='92' width='36' height='6' rx='3' fill='%23cbd5e1'/%3E%3Crect x='64' y='112' width='52' height='12' rx='4' fill='%232563eb'/%3E%3C/svg%3E">
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts (Inter & Noto Sans JP) -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+JP:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- html2pdf.js (直接PDFファイルを生成・ダウンロード) -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
    <!-- PDF.js (PDF領収書の読み込み・画像化用) -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
    <script>
        if (typeof pdfjsLib !== 'undefined') {
            pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
        }
    </script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Inter"', '"Noto Sans JP"', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#f0fdfa',
                            100: '#ccfbf1',
                            500: '#14b8a6',
                            600: '#0d9488',
                            700: '#0f766e',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* カスタムスクロールバー */
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #f1f5f9; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 3px; }
        ::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
        
        /* アニメーション */
        .fade-in { animation: fadeIn 0.25s ease-in-out; }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }
        /* トースト通知 */
        #toast-container { z-index: 9999; }

        /* PDF印刷用スタイル */
        @media print {
            body { background: #ffffff !important; color: #000000 !important; }
            header, main, footer, #receipt-modal, #image-modal, #confirm-clear-modal, #backup-success-modal, #toast-container {
                display: none !important;
            }
            #print-report {
                display: block !important;
                width: 100% !important;
                padding: 0 !important;
                margin: 0 !important;
            }
            .print-avoid-break {
                break-inside: avoid;
                page-break-inside: avoid;
            }
            @page {
                size: A4 portrait;
                margin: 12mm;
            }
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased min-h-screen flex flex-col">

    <!-- ヘッダー -->
    <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-teal-500 to-blue-600 flex items-center justify-center text-white shadow-sm">
                    <i data-lucide="receipt" class="w-5 h-5"></i>
                </div>
                <div>
                    <h1 class="text-lg font-bold text-slate-900 leading-tight">領収書仕分け・経費管理</h1>
                    <p class="text-xs text-slate-500 hidden sm:block">個人事業主・フリーランス向け 確定申告サポート</p>
                </div>
            </div>
            
            <div class="flex items-center gap-2 sm:gap-3">
                <!-- 対象年選択 -->
                <div class="flex items-center bg-slate-100 rounded-lg px-2 py-1 border border-slate-200">
                    <i data-lucide="calendar" class="w-4 h-4 text-slate-500 mr-1.5"></i>
                    <select id="year-filter" class="bg-transparent text-sm font-semibold text-slate-700 focus:outline-none cursor-pointer pr-1">
                        <!-- JSで動的に年を追加 -->
                    </select>
                    <span class="text-xs text-slate-500 font-medium">年分</span>
                </div>

                <!-- CSVエクスポートボタン -->
                <button onclick="exportCSV()" class="inline-flex items-center gap-1.5 bg-teal-600 hover:bg-teal-700 text-white text-sm font-medium px-3 sm:px-4 py-2 rounded-lg transition shadow-sm cursor-pointer">
                    <i data-lucide="download" class="w-4 h-4"></i>
                    <span class="hidden sm:inline">CSV出力</span>
                </button>

                <!-- PDF出力（項目別レポート）ボタン -->
                <button onclick="exportPDF('summary')" id="btn-export-pdf-summary" class="inline-flex items-center gap-1.5 bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-medium px-3 py-2 rounded-lg transition shadow-sm cursor-pointer" title="勘定科目ごとの集計表・明細表のみをPDF保存">
                    <i data-lucide="file-text" class="w-4 h-4"></i>
                    <span class="hidden sm:inline">明細PDF</span>
                </button>

                <!-- PDF出力（写真・証憑台帳のみ）ボタン -->
                <button onclick="exportPDF('images')" id="btn-export-pdf-images" class="inline-flex items-center gap-1.5 bg-violet-600 hover:bg-violet-700 text-white text-sm font-medium px-3 py-2 rounded-lg transition shadow-sm cursor-pointer" title="領収書の写真（証憑台帳）のみを勘定科目別にPDF保存">
                    <i data-lucide="images" class="w-4 h-4"></i>
                    <span class="hidden sm:inline">写真PDF</span>
                </button>

                <!-- バックアップ・共有（JSON出力/復元） -->
                <div class="flex items-center gap-1 border-l border-slate-200 pl-2">
                    <button onclick="exportJSON()" class="inline-flex items-center gap-1 bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-medium px-2.5 py-2 rounded-lg transition cursor-pointer" title="別ブラウザ・端末への共有用バックアップを出力">
                        <i data-lucide="share-2" class="w-4 h-4"></i>
                        <span class="hidden md:inline">共有用保存</span>
                    </button>
                    <label class="inline-flex items-center gap-1 bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-medium px-2.5 py-2 rounded-lg transition cursor-pointer" title="バックアップJSONを読み込んで復元">
                        <i data-lucide="upload-cloud" class="w-4 h-4"></i>
                        <span class="hidden md:inline">復元</span>
                        <input type="file" id="import-json-input" accept=".json,application/json" class="hidden" onchange="importJSON(event)">
                    </label>
                </div>
            </div>
        </div>
    </header>

    <!-- メインコンテンツ -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 space-y-6">

        <!-- バックアップ状態バー -->
        <div id="backup-status-bar" class="rounded-2xl border px-4 py-3 flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-amber-50 border-amber-200 transition">
            <div class="flex items-start sm:items-center gap-2.5">
                <i data-lucide="shield-alert" id="backup-status-icon" class="w-5 h-5 text-amber-600 shrink-0 mt-0.5 sm:mt-0"></i>
                <div>
                    <div id="backup-status-text" class="text-sm font-bold text-amber-900">未バックアップの変更を確認中...</div>
                    <div id="backup-status-meta" class="text-xs text-amber-700">最終保存: なし / ストレージ保護: 確認中</div>
                </div>
            </div>
            <div class="flex items-center gap-2 shrink-0">
                <button type="button" onclick="exportJSON()" class="inline-flex items-center gap-1.5 bg-amber-600 hover:bg-amber-700 text-white text-xs font-semibold px-3 py-2 rounded-lg shadow-sm transition cursor-pointer">
                    <i data-lucide="save" class="w-3.5 h-3.5"></i> 今すぐJSON保存
                </button>
                <label class="inline-flex items-center gap-1.5 bg-white hover:bg-slate-50 text-slate-700 border border-slate-300 text-xs font-semibold px-3 py-2 rounded-lg transition cursor-pointer">
                    <i data-lucide="upload-cloud" class="w-3.5 h-3.5"></i> 復元
                    <input type="file" accept=".json,application/json" class="hidden" onchange="importJSON(event)">
                </label>
            </div>
        </div>

        <!-- タブナビゲーション (モバイルで特に使いやすい) -->
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-slate-200 pb-2 sm:pb-0">
            <nav class="flex gap-1 sm:gap-2 overflow-x-auto" aria-label="Tabs">
                <button onclick="switchTab('dashboard')" id="tab-dashboard" class="tab-btn active px-4 py-2.5 text-sm font-semibold rounded-t-lg border-b-2 border-teal-600 text-teal-700 bg-white flex items-center gap-2 whitespace-nowrap transition">
                    <i data-lucide="layout-dashboard" class="w-4 h-4"></i> 集計ダッシュボード
                </button>
                <button onclick="switchTab('list')" id="tab-list" class="tab-btn px-4 py-2.5 text-sm font-medium rounded-t-lg border-b-2 border-transparent text-slate-500 hover:text-slate-700 hover:bg-slate-100 flex items-center gap-2 whitespace-nowrap transition">
                    <i data-lucide="list" class="w-4 h-4"></i> 領収書一覧
                    <span id="badge-count" class="bg-slate-200 text-slate-700 text-xs px-2 py-0.5 rounded-full font-semibold">0</span>
                </button>
                <button onclick="switchTab('etax')" id="tab-etax" class="tab-btn px-4 py-2.5 text-sm font-medium rounded-t-lg border-b-2 border-transparent text-slate-500 hover:text-slate-700 hover:bg-slate-100 flex items-center gap-2 whitespace-nowrap transition">
                    <i data-lucide="clipboard-check" class="w-4 h-4"></i> e-Tax転記用
                </button>
            </nav>

            <!-- 新規登録ボタン (どこからでも押しやすい位置) -->
            <button onclick="openModal()" class="sm:mb-2 w-full sm:w-auto justify-center inline-flex items-center gap-1.5 bg-blue-600 hover:bg-blue-700 text-white text-sm font-semibold px-4 py-2 rounded-lg shadow-sm transition whitespace-nowrap shrink-0 cursor-pointer">
                <i data-lucide="plus" class="w-4 h-4"></i> 領収書を登録
            </button>
        </div>

        <!-- ==================== 1. 集計ダッシュボード ==================== -->
        <section id="view-dashboard" class="space-y-6 fade-in">
            <!-- サマリーカード -->
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm flex items-center justify-between">
                    <div>
                        <p class="text-xs font-semibold text-slate-500 uppercase tracking-wider mb-1">年間総経費（税込）</p>
                        <p id="stat-total-amount" class="text-2xl sm:text-3xl font-bold text-slate-900">¥0</p>
                        <p id="stat-year-label" class="text-xs text-slate-400 mt-1">選択年の合計</p>
                    </div>
                    <div class="w-12 h-12 rounded-xl bg-teal-50 text-teal-600 flex items-center justify-center">
                        <i data-lucide="wallet" class="w-6 h-6"></i>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm flex items-center justify-between">
                    <div>
                        <p class="text-xs font-semibold text-slate-500 uppercase tracking-wider mb-1">登録領収書件数</p>
                        <p id="stat-total-count" class="text-2xl sm:text-3xl font-bold text-slate-900">0<span class="text-base font-normal text-slate-500 ml-1">件</span></p>
                        <p id="stat-avg-amount" class="text-xs text-slate-400 mt-1">平均単価: ¥0</p>
                    </div>
                    <div class="w-12 h-12 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center">
                        <i data-lucide="file-text" class="w-6 h-6"></i>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm flex items-center justify-between">
                    <div>
                        <p class="text-xs font-semibold text-slate-500 uppercase tracking-wider mb-1">インボイス対応（適格請求書）</p>
                        <p id="stat-invoice-count" class="text-2xl sm:text-3xl font-bold text-slate-900">0<span class="text-base font-normal text-slate-500 ml-1">件</span></p>
                        <p id="stat-invoice-ratio" class="text-xs text-emerald-600 font-medium mt-1">対応率: 0%</p>
                    </div>
                    <div class="w-12 h-12 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center">
                        <i data-lucide="check-circle-2" class="w-6 h-6"></i>
                    </div>
                </div>
            </div>

            <!-- グラフ＆勘定科目別集計 -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <!-- 円グラフ -->
                <div class="lg:col-span-5 bg-white rounded-2xl p-5 border border-slate-200 shadow-sm flex flex-col">
                    <h2 class="text-base font-bold text-slate-800 mb-4 flex items-center gap-2">
                        <i data-lucide="pie-chart" class="w-4 h-4 text-teal-600"></i> 勘定科目ごとの構成比
                    </h2>
                    <div class="relative flex-1 min-h-[260px] flex items-center justify-center">
                        <canvas id="doughnutChart"></canvas>
                        <div id="chart-empty-msg" class="hidden absolute inset-0 flex flex-col items-center justify-center text-slate-400 text-sm">
                            <i data-lucide="inbox" class="w-8 h-8 mb-2 opacity-50"></i>
                            データがありません
                        </div>
                    </div>
                </div>

                <!-- 棒グラフ -->
                <div class="lg:col-span-7 bg-white rounded-2xl p-5 border border-slate-200 shadow-sm flex flex-col">
                    <h2 class="text-base font-bold text-slate-800 mb-4 flex items-center gap-2">
                        <i data-lucide="bar-chart-3" class="w-4 h-4 text-blue-600"></i> 月別経費推移
                    </h2>
                    <div class="relative flex-1 min-h-[260px]">
                        <canvas id="barChart"></canvas>
                    </div>
                </div>
            </div>

            <!-- 勘定科目別 一覧テーブル -->
            <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between">
                    <h2 class="text-base font-bold text-slate-800 flex items-center gap-2">
                        <i data-lucide="table" class="w-4 h-4 text-slate-500"></i> 勘定科目別 集計一覧
                    </h2>
                    <span class="text-xs text-slate-500">金額の多い順に表示</span>
                </div>
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="bg-slate-50 text-slate-500 text-xs font-semibold uppercase tracking-wider border-b border-slate-200">
                                <th class="px-5 py-3">勘定科目</th>
                                <th class="px-5 py-3 text-right">件数</th>
                                <th class="px-5 py-3 text-right">合計金額（税込）</th>
                                <th class="px-5 py-3 w-1/3 hidden sm:table-cell">構成比</th>
                                <th class="px-5 py-3 text-right">割合</th>
                            </tr>
                        </thead>
                        <tbody id="summary-table-body" class="divide-y divide-slate-100 text-sm">
                            <!-- JSで描画 -->
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- ==================== 2. 領収書一覧・管理 ==================== -->
        <section id="view-list" class="hidden space-y-4 fade-in">
            <!-- フィルタ＆検索バー -->
            <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm space-y-3">
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
                    <!-- キーワード検索 -->
                    <div class="relative">
                        <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2"></i>
                        <input type="text" id="search-input" placeholder="支払先・品目・メモ・T番号で検索..." class="w-full pl-9 pr-3 py-2 text-sm border border-slate-200 rounded-lg focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-none">
                    </div>

                    <!-- 勘定科目フィルタ -->
                    <select id="filter-category" class="w-full px-3 py-2 text-sm border border-slate-200 rounded-lg bg-white focus:ring-2 focus:ring-teal-500 outline-none cursor-pointer">
                        <option value="">すべての勘定科目</option>
                    </select>

                    <!-- 月別フィルタ -->
                    <select id="filter-month" class="w-full px-3 py-2 text-sm border border-slate-200 rounded-lg bg-white focus:ring-2 focus:ring-teal-500 outline-none cursor-pointer">
                        <option value="">すべての月</option>
                        <option value="01">1月</option><option value="02">2月</option><option value="03">3月</option>
                        <option value="04">4月</option><option value="05">5月</option><option value="06">6月</option>
                        <option value="07">7月</option><option value="08">8月</option><option value="09">9月</option>
                        <option value="10">10月</option><option value="11">11月</option><option value="12">12月</option>
                    </select>

                    <!-- 並び替え -->
                    <select id="sort-select" class="w-full px-3 py-2 text-sm border border-slate-200 rounded-lg bg-white focus:ring-2 focus:ring-teal-500 outline-none cursor-pointer">
                        <option value="date-desc">日付が新しい順</option>
                        <option value="date-asc">日付が古い順</option>
                        <option value="amount-desc">金額が高い順</option>
                        <option value="amount-asc">金額が安い順</option>
                    </select>
                </div>

                <!-- 補助ツールバー -->
                <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-slate-100 text-xs">
                    <div class="text-slate-500">
                        表示中: <span id="filtered-count" class="font-bold text-slate-800">0</span>件 / 合計: <span id="filtered-total" class="font-bold text-teal-700">¥0</span>
                    </div>
                    <div class="flex items-center gap-3">
                        <button onclick="resetFilters()" class="text-slate-500 hover:text-slate-800 underline cursor-pointer">フィルタ解除</button>
                        <button onclick="openConfirmClearModal()" class="text-rose-600 hover:text-rose-700 font-medium inline-flex items-center gap-1 cursor-pointer">
                            <i data-lucide="trash-2" class="w-3.5 h-3.5"></i> 全データを削除
                        </button>
                    </div>
                </div>
            </div>

            <!-- リスト表示コンテナ -->
            <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="bg-slate-50 text-slate-500 text-xs font-semibold uppercase tracking-wider border-b border-slate-200">
                                <th class="px-4 py-3 whitespace-nowrap">日付</th>
                                <th class="px-4 py-3">支払先 / 品目・摘要</th>
                                <th class="px-4 py-3 whitespace-nowrap">勘定科目</th>
                                <th class="px-4 py-3 whitespace-nowrap hidden md:table-cell">支払・税区分</th>
                                <th class="px-4 py-3 text-right whitespace-nowrap">金額（税込）</th>
                                <th class="px-4 py-3 text-center whitespace-nowrap">画像</th>
                                <th class="px-4 py-3 text-right whitespace-nowrap">操作</th>
                            </tr>
                        </thead>
                        <tbody id="receipt-list-body" class="divide-y divide-slate-100 text-sm">
                            <!-- JSで描画 -->
                        </tbody>
                    </table>
                </div>
                <!-- データ0件時のメッセージ -->
                <div id="list-empty-state" class="hidden py-12 text-center">
                    <i data-lucide="file-search" class="w-12 h-12 text-slate-300 mx-auto mb-3"></i>
                    <p class="text-slate-500 font-medium">該当する領収書データがありません</p>
                    <p class="text-xs text-slate-400 mt-1">検索条件を変更するか、「領収書を登録」ボタンから追加してください。</p>
                </div>
            </div>
        </section>

        <!-- ==================== 3. e-Tax転記用サマリー ==================== -->
        <section id="view-etax" class="hidden space-y-4 fade-in">
            <div class="bg-indigo-50 border border-indigo-200 rounded-2xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div class="flex items-start gap-3">
                    <div class="w-10 h-10 rounded-xl bg-indigo-600 text-white flex items-center justify-center shrink-0">
                        <i data-lucide="landmark" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h2 class="text-base font-bold text-indigo-950">e-Tax 転記用サマリー（決算書・収支内訳書の順）</h2>
                        <p class="text-xs text-indigo-700 mt-0.5">国税庁の確定申告書等作成コーナーの入力欄と同じ順番で並んでいます。「コピー」ボタンを押して e-Tax 画面にそのまま貼り付け（Ctrl+V）してください。</p>
                    </div>
                </div>
                <div class="text-right shrink-0 bg-white/80 px-4 py-2 rounded-xl border border-indigo-100">
                    <div class="text-[11px] font-semibold text-slate-500">経費合計（税込）</div>
                    <div id="etax-grand-total" class="text-xl font-bold text-indigo-700">¥0</div>
                </div>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="bg-slate-50 text-slate-500 text-xs font-semibold uppercase tracking-wider border-b border-slate-200">
                                <th class="px-4 py-3 w-12 text-center">順</th>
                                <th class="px-4 py-3">e-Taxの入力項目（勘定科目）</th>
                                <th class="px-4 py-3 text-right hidden sm:table-cell">件数</th>
                                <th class="px-4 py-3 text-right">入力する金額（円）</th>
                                <th class="px-4 py-3 text-center w-32">コピー</th>
                            </tr>
                        </thead>
                        <tbody id="etax-table-body" class="divide-y divide-slate-100 text-sm">
                            <!-- JSで描画 -->
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

    </main>

    <!-- フッター -->
    <footer class="bg-white border-t border-slate-200 py-4 mt-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-400 gap-2">
            <p>※ データはお使いのブラウザ（IndexedDB・大容量）に自動保存されます。別ブラウザへの移行や定期控えは「JSON保存 / 復元」をご利用ください。</p>
            <p>確定申告・青色申告・白色申告 サポートツール</p>
        </div>
    </footer>

    <!-- ==================== 領収書登録・編集モーダル ==================== -->
    <div id="receipt-modal" class="hidden fixed inset-0 z-50 overflow-y-auto bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-2xl w-full shadow-xl overflow-hidden fade-in my-8">
            <div class="px-6 py-4 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
                <h3 id="modal-title" class="text-lg font-bold text-slate-800 flex items-center gap-2">
                    <i data-lucide="plus-circle" class="w-5 h-5 text-blue-600"></i> 領収書を新規登録
                </h3>
                <button onclick="closeModal()" class="text-slate-400 hover:text-slate-600 p-1 rounded-lg hover:bg-slate-200 transition">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <form id="receipt-form" onsubmit="handleFormSubmit(event)" class="p-6 space-y-5 max-h-[80vh] overflow-y-auto">
                <input type="hidden" id="edit-id">

                <!-- AI領収書自動読み取りエリア (ドラッグ＆ドロップ / カメラ撮影対応) -->
                <div id="ai-drop-zone" class="relative border-2 border-dashed border-teal-300 bg-teal-50/60 hover:bg-teal-50 rounded-2xl p-4 transition-colors text-center">
                    <div class="flex flex-col sm:flex-row items-center justify-between gap-3">
                        <div class="flex items-center gap-3 text-left">
                            <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-teal-500 to-blue-600 text-white flex items-center justify-center shrink-0 shadow-sm">
                                <i data-lucide="sparkles" class="w-5 h-5"></i>
                            </div>
                            <div>
                                <p class="text-sm font-bold text-slate-800">写真・PDFからAIで自動読み取り</p>
                                <p class="text-xs text-slate-500">画像やPDFをドラッグ＆ドロップ、またはカメラ撮影で自動入力</p>
                            </div>
                        </div>
                        <div class="flex flex-wrap items-center justify-center gap-2">
                            <label class="cursor-pointer inline-flex items-center gap-1.5 px-3 py-2 bg-white border border-slate-300 hover:border-teal-400 rounded-lg text-xs font-semibold text-slate-700 shadow-sm transition">
                                <i data-lucide="upload" class="w-3.5 h-3.5 text-teal-600"></i> 画像・PDFを選択
                                <input type="file" id="input-image" accept="image/*,application/pdf,.pdf" multiple class="hidden" onchange="handleImageUpload(event)">
                            </label>
                            <label class="cursor-pointer inline-flex items-center gap-1.5 px-3 py-2 bg-teal-600 hover:bg-teal-700 rounded-lg text-xs font-semibold text-white shadow-sm transition">
                                <i data-lucide="camera" class="w-3.5 h-3.5"></i> カメラ撮影
                                <input type="file" id="input-camera" accept="image/*" capture="environment" class="hidden" onchange="handleCameraCapture(event)">
                            </label>
                        </div>
                    </div>

                    <!-- カメラ連続撮影キュー表示 -->
                    <div id="camera-queue-container" class="hidden mt-3 pt-3 border-t border-teal-200/70 space-y-2">
                        <div class="flex items-center justify-between">
                            <p class="text-xs font-bold text-teal-800">
                                撮影済み: <span id="camera-queue-count">0</span>枚
                            </p>
                            <div class="flex items-center gap-2">
                                <button type="button" onclick="clearCameraQueue()" class="text-[11px] text-slate-500 hover:text-rose-600 underline cursor-pointer">クリア</button>
                                <label class="cursor-pointer inline-flex items-center gap-1 px-2.5 py-1.5 bg-white border border-teal-300 hover:bg-teal-50 rounded-lg text-xs font-semibold text-teal-700 shadow-sm transition">
                                    <i data-lucide="plus" class="w-3.5 h-3.5"></i> 続けて撮影
                                    <input type="file" accept="image/*" capture="environment" class="hidden" onchange="handleCameraCapture(event)">
                                </label>
                                <button type="button" onclick="processCameraQueue()" class="inline-flex items-center gap-1 px-3 py-1.5 bg-blue-600 hover:bg-blue-700 text-white text-xs font-semibold rounded-lg shadow-sm transition cursor-pointer">
                                    <i data-lucide="sparkles" class="w-3.5 h-3.5"></i> まとめてAI登録
                                </button>
                            </div>
                        </div>
                        <div id="camera-queue-thumbs" class="flex gap-2 overflow-x-auto pb-1"></div>
                    </div>

                    <!-- プレビュー＆手動解析ボタン -->
                    <div id="image-preview-container" class="hidden mt-3 pt-3 border-t border-teal-200/70 flex flex-wrap items-center justify-between gap-3">
                        <div class="flex items-center gap-3">
                            <div class="relative">
                                <img id="image-preview" src="" alt="プレビュー" class="h-14 w-14 object-cover rounded-lg border border-slate-200 shadow-sm bg-white">
                                <button type="button" onclick="removeImage()" class="absolute -top-2 -right-2 bg-rose-500 text-white rounded-full p-0.5 hover:bg-rose-600 shadow">
                                    <i data-lucide="x" class="w-3 h-3"></i>
                                </button>
                            </div>
                            <div class="text-left">
                                <p class="text-xs font-semibold text-slate-700">画像がセットされました</p>
                                <label class="inline-flex items-center gap-1.5 text-[11px] text-slate-500 mt-0.5 cursor-pointer select-none">
                                    <input type="checkbox" id="auto-analyze-toggle" checked class="w-3.5 h-3.5 text-teal-600 rounded border-slate-300">
                                    画像選択時に自動でAI解析する
                                </label>
                            </div>
                        </div>
                        <button type="button" id="btn-analyze-ai" onclick="analyzeReceiptWithAI()" class="inline-flex items-center gap-1.5 px-4 py-2 bg-blue-600 hover:bg-blue-700 text-white text-xs font-semibold rounded-lg shadow-sm transition">
                            <i data-lucide="scan-line" class="w-3.5 h-3.5"></i> AIで自動読み取り
                        </button>
                    </div>

                    <!-- 解析中ローディングオーバーレイ -->
                    <div id="ai-loading-overlay" class="hidden absolute inset-0 bg-white/90 backdrop-blur-[2px] rounded-2xl flex flex-col items-center justify-center gap-2 z-10">
                        <div class="w-7 h-7 border-3 border-teal-200 border-t-teal-600 rounded-full animate-spin" style="border-width: 3px;"></div>
                        <p class="text-xs font-bold text-teal-700">領収書を解析中...</p>
                    </div>
                </div>

                <!-- 解析完了・ハイライト案内 -->
                <div id="ai-result-banner" class="hidden bg-emerald-50 border border-emerald-200 text-emerald-800 px-3.5 py-2 rounded-xl text-xs font-medium flex items-center gap-2">
                    <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i>
                    <span>AIが読み取った項目を自動入力しました（緑枠の項目を確認・修正してください）。</span>
                </div>

                <!-- 領収書の基本情報入力欄 -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label for="input-date" class="block text-xs font-semibold text-slate-700 mb-1">日付 <span class="text-rose-500">*</span></label>
                        <input type="date" id="input-date" required class="w-full px-3 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                    </div>
                    <div>
                        <label for="input-amount" class="block text-xs font-semibold text-slate-700 mb-1">金額（税込・円） <span class="text-rose-500">*</span></label>
                        <input type="number" id="input-amount" required min="1" placeholder="例: 1500" class="w-full px-3 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label for="input-vendor" class="block text-xs font-semibold text-slate-700 mb-1">支払先・店名 <span class="text-rose-500">*</span></label>
                        <input type="text" id="input-vendor" required oninput="suggestCategory()" placeholder="例: JR東日本、スターバックス" class="w-full px-3 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                    </div>
                    <div>
                        <label for="input-category" class="block text-xs font-semibold text-slate-700 mb-1 flex items-center justify-between">
                            <span>勘定科目 <span class="text-rose-500">*</span></span>
                            <button type="button" id="auto-suggest-badge" onclick="applySuggestedCategory()" class="hidden text-[11px] bg-amber-100 hover:bg-amber-200 text-amber-800 px-2 py-0.5 rounded-full font-semibold transition cursor-pointer">
                                💡 提案: <span id="suggested-cat-text"></span>
                            </button>
                        </label>
                        <select id="input-category" required class="w-full px-3 py-2 text-sm border border-slate-300 rounded-lg bg-white focus:ring-2 focus:ring-blue-500 outline-none cursor-pointer">
                            <!-- JSで動的に追加 -->
                        </select>
                    </div>
                </div>

                <div>
                    <label for="input-memo" class="block text-xs font-semibold text-slate-700 mb-1">品目・摘要メモ</label>
                    <input type="text" id="input-memo" oninput="suggestCategory()" placeholder="例: クライアント先への移動、打ち合わせ代" class="w-full px-3 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <!-- 支払方法 -->
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">支払方法</label>
                        <select id="input-payment" class="w-full px-3 py-2 text-sm border border-slate-300 rounded-lg bg-white focus:ring-2 focus:ring-blue-500 outline-none">
                            <option value="クレジットカード">クレジットカード</option>
                            <option value="現金">現金</option>
                            <option value="電子マネー">電子マネー (Suica/PayPay等)</option>
                            <option value="銀行振込">銀行振込</option>
                        </select>
                    </div>

                    <!-- 消費税区分 -->
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">消費税区分</label>
                        <select id="input-tax" class="w-full px-3 py-2 text-sm border border-slate-300 rounded-lg bg-white focus:ring-2 focus:ring-blue-500 outline-none">
                            <option value="10%">標準税率 10%</option>
                            <option value="8%">軽減税率 8% (飲食料品等)</option>
                            <option value="非課税">非課税・不課税</option>
                        </select>
                    </div>
                </div>

                <!-- インボイス対応 -->
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 p-3 rounded-lg border border-slate-200 bg-white">
                    <div class="flex items-center gap-3">
                        <input type="checkbox" id="input-invoice" class="w-4 h-4 text-teal-600 rounded border-slate-300 focus:ring-teal-500 cursor-pointer">
                        <label for="input-invoice" class="text-sm font-medium text-slate-700 cursor-pointer select-none">
                            インボイス（適格請求書）対応 <span class="text-xs text-slate-400 font-normal ml-1">※T+13桁</span>
                        </label>
                    </div>
                    <input type="text" id="input-invoice-number" placeholder="例: T1234567890123" maxlength="14" class="sm:w-48 px-2.5 py-1.5 text-xs font-mono border border-slate-300 rounded-lg focus:ring-2 focus:ring-teal-500 outline-none">
                </div>

                <!-- ボタン -->
                <div class="pt-4 border-t border-slate-200 flex items-center justify-end gap-3">
                    <button type="button" onclick="closeModal()" class="px-4 py-2 text-sm font-medium text-slate-600 bg-slate-100 hover:bg-slate-200 rounded-lg transition">キャンセル</button>
                    <button type="submit" class="px-6 py-2 text-sm font-semibold text-white bg-blue-600 hover:bg-blue-700 rounded-lg shadow-sm transition">保存する</button>
                </div>
            </form>
        </div>
    </div>

    <!-- ==================== 画像拡大プレビューモーダル ==================== -->
    <div id="image-modal" class="hidden fixed inset-0 z-50 bg-slate-900/80 backdrop-blur-sm flex items-center justify-center p-4" onclick="closeImageModal()">
        <div class="relative max-w-3xl max-h-[90vh] bg-white rounded-xl overflow-hidden shadow-2xl" onclick="event.stopPropagation()">
            <button onclick="closeImageModal()" class="absolute top-2 right-2 bg-slate-900/60 hover:bg-slate-900 text-white rounded-full p-1.5 transition">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
            <img id="image-modal-src" src="" alt="領収書画像" class="max-h-[85vh] w-auto object-contain">
        </div>
    </div>

    <!-- ==================== 全削除確認モーダル (confirm()の代替) ==================== -->
    <div id="confirm-clear-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-xl fade-in">
            <div class="w-12 h-12 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center mx-auto mb-4">
                <i data-lucide="alert-triangle" class="w-6 h-6"></i>
            </div>
            <h3 class="text-lg font-bold text-slate-900 text-center mb-2">すべてのデータを削除しますか？</h3>
            <p class="text-sm text-slate-500 text-center mb-6">登録されているすべての領収書データが削除されます。この操作は取り消せません。</p>
            <div class="flex items-center justify-center gap-3">
                <button onclick="closeConfirmClearModal()" class="flex-1 px-4 py-2 text-sm font-medium text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-lg transition">キャンセル</button>
                <button onclick="clearAllData()" class="flex-1 px-4 py-2 text-sm font-semibold text-white bg-rose-600 hover:bg-rose-700 rounded-lg transition">削除する</button>
            </div>
        </div>
    </div>

    <!-- ==================== 重複登録確認モーダル ==================== -->
    <div id="confirm-duplicate-modal" class="hidden fixed inset-0 z-[60] bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl fade-in">
            <div class="w-12 h-12 rounded-full bg-amber-100 text-amber-600 flex items-center justify-center mx-auto mb-4">
                <i data-lucide="copy-check" class="w-6 h-6"></i>
            </div>
            <h3 class="text-lg font-bold text-slate-900 text-center mb-2">重複している可能性があります</h3>
            <p class="text-xs text-slate-500 text-center mb-4">すでに登録済みの領収書と内容が一致しています。二重登録になっていないかご確認ください。</p>
            <div id="duplicate-details" class="bg-amber-50 border border-amber-200 rounded-xl p-3.5 text-xs text-slate-700 space-y-1.5 mb-5">
                <!-- JSで一致内容を描画 -->
            </div>
            <div class="flex items-center justify-center gap-3">
                <button type="button" onclick="closeDuplicateModal()" class="flex-1 px-4 py-2.5 text-sm font-medium text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-lg transition cursor-pointer">キャンセル</button>
                <button type="button" onclick="proceedDuplicateSave()" class="flex-1 px-4 py-2.5 text-sm font-semibold text-white bg-amber-600 hover:bg-amber-700 rounded-lg transition cursor-pointer">そのまま登録</button>
            </div>
        </div>
    </div>

    <!-- ==================== バックアップ完了案内モーダル ==================== -->
    <div id="backup-success-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl fade-in">
            <div class="w-12 h-12 rounded-full bg-teal-100 text-teal-600 flex items-center justify-center mx-auto mb-4">
                <i data-lucide="check-circle-2" class="w-6 h-6"></i>
            </div>
            <h3 class="text-lg font-bold text-slate-900 text-center mb-2">バックアップを保存しました</h3>
            <p class="text-sm text-slate-600 text-center mb-4">お使いの端末の「ダウンロード」フォルダに、データをまとめたファイルを保存しました。</p>
            
            <div class="bg-slate-50 rounded-xl p-4 border border-slate-200 space-y-2 text-sm mb-4">
                <div class="flex justify-between">
                    <span class="text-slate-500">ファイル名</span>
                    <span id="backup-filename" class="font-semibold text-slate-800 break-all text-right ml-2"></span>
                </div>
                <div class="flex justify-between">
                    <span class="text-slate-500">保存件数</span>
                    <span id="backup-count" class="font-bold text-teal-700"></span>
                </div>
                <div class="flex justify-between">
                    <span class="text-slate-500">合計金額</span>
                    <span id="backup-total" class="font-bold text-slate-800"></span>
                </div>
            </div>

            <div class="bg-amber-50 border border-amber-200 rounded-xl p-3 text-xs text-amber-800 space-y-1 mb-5">
                <p class="font-bold flex items-center gap-1">
                    <i data-lucide="info" class="w-3.5 h-3.5"></i> ご利用のヒント
                </p>
                <p>・保存されたファイルは機械用の形式（JSON）のため、直接開くと文字や記号が並んで見えますが正常です。</p>
                <p>・別のブラウザやスマホに移すときは、右上の「<strong>復元</strong>」ボタンからこのファイルを選んでください。</p>
            </div>

            <button onclick="closeBackupSuccessModal()" class="w-full py-2.5 text-sm font-semibold text-white bg-teal-600 hover:bg-teal-700 rounded-xl transition">閉じる</button>
        </div>
    </div>

    <!-- ==================== PDF出力用レポートコンテナ ==================== -->
    <div id="print-report" class="hidden"></div>

    <!-- トースト通知コンテナ -->
    <div id="toast-container" class="fixed bottom-4 right-4 flex flex-col gap-2 pointer-events-none"></div>

    <!-- ==================== JavaScript ==================== -->
    <script>
        const STORAGE_KEY = 'tax_receipts_v1';
        const DB_NAME = 'TaxReceiptDB';
        const DB_VERSION = 1;
        const STORE_NAME = 'receipts';
        const BACKUP_DIRTY_KEY = 'tax_receipt_dirty_count';
        const BACKUP_LAST_KEY = 'tax_receipt_last_backup_at';

        const CATEGORIES = [
            { name: '旅費交通費', color: '#0ea5e9', bg: 'bg-sky-100', text: 'text-sky-700' },
            { name: '会議費', color: '#14b8a6', bg: 'bg-teal-100', text: 'text-teal-700' },
            { name: '接待交際費', color: '#f43f5e', bg: 'bg-rose-100', text: 'text-rose-700' },
            { name: '通信費', color: '#6366f1', bg: 'bg-indigo-100', text: 'text-indigo-700' },
            { name: '消耗品費', color: '#f59e0b', bg: 'bg-amber-100', text: 'text-amber-700' },
            { name: '新聞図書費', color: '#8b5cf6', bg: 'bg-purple-100', text: 'text-purple-700' },
            { name: '地代家賃', color: '#10b981', bg: 'bg-emerald-100', text: 'text-emerald-700' },
            { name: '水道光熱費', color: '#06b6d4', bg: 'bg-cyan-100', text: 'text-cyan-700' },
            { name: '広告宣伝費', color: '#ec4899', bg: 'bg-pink-100', text: 'text-pink-700' },
            { name: '外注工賃', color: '#64748b', bg: 'bg-slate-200', text: 'text-slate-700' },
            { name: '雑費', color: '#9ca3af', bg: 'bg-gray-100', text: 'text-gray-700' }
        ];

        const KEYWORD_RULES = [
            { cat: '旅費交通費', words: ['jr', '電車', '新幹線', 'タクシー', 'suica', 'pasmo', '地下鉄', 'バス', '飛行機', 'ana', 'jal', 'etc', '高速', '駐車場', 'ガソリン'] },
            { cat: '会議費', words: ['スターバックス', 'スタバ', 'ドトール', 'カフェ', '喫茶', '打ち合わせ', 'コワーキング', '会議室'] },
            { cat: '接待交際費', words: ['居酒屋', 'レストラン', '会食', '接待', '手土産', 'お中元', 'お歳暮', '懇親会'] },
            { cat: '通信費', words: ['ntt', 'ソフトバンク', 'ドコモ', 'au', '楽天モバイル', 'aws', 'google', 'adobe', 'slack', 'zoom', 'サーバー', 'ドメイン', '郵便', '切手', 'レターパック'] },
            { cat: '消耗品費', words: ['amazon', 'アマゾン', 'ヨドバシ', 'ビックカメラ', '文房具', 'コピー', 'インク', 'ケーブル', 'マウス', 'キーボード', '100均', 'ダイソー'] },
            { cat: '新聞図書費', words: ['書籍', '本', 'kindle', '日経', '雑誌', '技術書', '書店', '紀伊國屋', '丸善'] },
            { cat: '地代家賃', words: ['家賃', '賃料', '更新料', '共益費', 'オフィス'] },
            { cat: '水道光熱費', words: ['電気', 'ガス', '水道', '東京電力', '東京ガス'] },
            { cat: '広告宣伝費', words: ['広告', 'meta', 'facebook', 'x広告', '名刺', 'チラシ', 'パンフレット'] }
        ];

        let receipts = [];
        let currentYear = new Date().getFullYear();
        let currentImageBase64 = null;
        let currentAiImageBase64 = null;
        let cameraCaptureQueue = [];
        let suggestedCategoryName = null;
        let pendingDuplicateItem = null;
        let pendingDuplicateEditId = null;
        let doughnutChartInstance = null;
        let barChartInstance = null;
        let isStoragePersisted = false;

        // ==================== バックアップ強化ヘルパー ====================
        async function requestPersistentStorage() {
            if (navigator.storage && navigator.storage.persist) {
                try {
                    isStoragePersisted = await navigator.storage.persist();
                } catch (e) {
                    console.warn('永続ストレージ要求スキップ:', e);
                }
            }
            updateBackupStatusUI();
        }

        function getDirtyCount() {
            return Math.max(0, Number(localStorage.getItem(BACKUP_DIRTY_KEY) || '0'));
        }

        function markDirty(delta = 1) {
            localStorage.setItem(BACKUP_DIRTY_KEY, String(getDirtyCount() + delta));
            updateBackupStatusUI();
        }

        function markBackedUp() {
            localStorage.setItem(BACKUP_DIRTY_KEY, '0');
            localStorage.setItem(BACKUP_LAST_KEY, new Date().toLocaleString('ja-JP'));
            updateBackupStatusUI();
        }

        function updateBackupStatusUI() {
            const bar = document.getElementById('backup-status-bar');
            const icon = document.getElementById('backup-status-icon');
            const text = document.getElementById('backup-status-text');
            const meta = document.getElementById('backup-status-meta');
            if (!bar || !icon || !text || !meta) return;

            const dirty = getDirtyCount();
            const last = localStorage.getItem(BACKUP_LAST_KEY) || 'なし';
            const persistLabel = isStoragePersisted ? '保護中（永続化OK）' : '標準（定期JSON保存推奨）';

            if (dirty > 0) {
                bar.className = 'rounded-2xl border px-4 py-3 flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-amber-50 border-amber-200 transition';
                icon.className = 'w-5 h-5 text-amber-600 shrink-0 mt-0.5 sm:mt-0';
                icon.setAttribute('data-lucide', 'shield-alert');
                text.className = 'text-sm font-bold text-amber-900';
                text.textContent = `未バックアップの変更があります（${dirty}件）`;
                meta.className = 'text-xs text-amber-700';
            } else {
                bar.className = 'rounded-2xl border px-4 py-3 flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-emerald-50 border-emerald-200 transition';
                icon.className = 'w-5 h-5 text-emerald-600 shrink-0 mt-0.5 sm:mt-0';
                icon.setAttribute('data-lucide', 'shield-check');
                text.className = 'text-sm font-bold text-emerald-900';
                text.textContent = 'バックアップ済み（最新状態）';
                meta.className = 'text-xs text-emerald-700';
            }
            meta.textContent = `最終保存: ${last} / ストレージ: ${persistLabel}`;
            lucide.createIcons();
        }

        window.addEventListener('beforeunload', (e) => {
            if (getDirtyCount() > 0) {
                e.preventDefault();
                e.returnValue = '';
            }
        });

        // ==================== IndexedDB ヘルパー ====================
        function openDB() {
            return new Promise((resolve, reject) => {
                const req = indexedDB.open(DB_NAME, DB_VERSION);
                req.onupgradeneeded = (e) => {
                    const db = e.target.result;
                    if (!db.objectStoreNames.contains(STORE_NAME)) {
                        db.createObjectStore(STORE_NAME, { keyPath: 'id' });
                    }
                };
                req.onsuccess = (e) => resolve(e.target.result);
                req.onerror = (e) => reject(e.target.error);
            });
        }

        async function idbGetAll() {
            const db = await openDB();
            return new Promise((resolve, reject) => {
                const tx = db.transaction(STORE_NAME, 'readonly');
                const store = tx.objectStore(STORE_NAME);
                const req = store.getAll();
                req.onsuccess = () => resolve(req.result || []);
                req.onerror = () => reject(req.error);
            });
        }

        async function idbSaveAll(items) {
            const db = await openDB();
            return new Promise((resolve, reject) => {
                const tx = db.transaction(STORE_NAME, 'readwrite');
                const store = tx.objectStore(STORE_NAME);
                store.clear();
                items.forEach(item => store.put(item));
                tx.oncomplete = () => resolve();
                tx.onerror = () => reject(tx.error);
            });
        }

        // ==================== 初期化 ====================
        document.addEventListener('DOMContentLoaded', async () => {
            await requestPersistentStorage();

            try {
                receipts = await idbGetAll();

                if (receipts.length === 0) {
                    const legacy = localStorage.getItem(STORAGE_KEY);
                    if (legacy) {
                        const parsed = JSON.parse(legacy);
                        if (Array.isArray(parsed) && parsed.length > 0) {
                            receipts = parsed;
                            await idbSaveAll(receipts);
                            markDirty(parsed.length);
                            showToast('以前のデータを大容量保存(IndexedDB)へ移行しました', 'success');
                        }
                    }
                }
            } catch (e) {
                console.error('データ読み込みエラー:', e);
                showToast('データの読み込みに失敗しました', 'error');
            }

            initCategorySelects();
            initYearFilter();
            initDragAndDrop();

            document.getElementById('year-filter').addEventListener('change', renderAll);
            document.getElementById('search-input').addEventListener('input', renderList);
            document.getElementById('filter-category').addEventListener('change', renderList);
            document.getElementById('filter-month').addEventListener('change', renderList);
            document.getElementById('sort-select').addEventListener('change', renderList);

            document.addEventListener('keydown', (e) => {
                if (e.key === 'Escape') {
                    closeImageModal();
                    closeDuplicateModal();
                    closeConfirmClearModal();
                    closeBackupSuccessModal();
                    closeModal();
                }
            });

            updateBackupStatusUI();
            renderAll();
            lucide.createIcons();
        });

        // ==================== PDF出力（明細のみ / 写真のみ を分けて直接ダウンロード） ====================
        async function exportPDF(mode = 'summary') {
            const selectedYear = document.getElementById('year-filter').value;
            const data = receipts.filter(r => r.date && r.date.startsWith(selectedYear));

            if (data.length === 0) {
                showToast(`${selectedYear}年分のPDF出力対象データがありません`, 'error');
                return;
            }

            const imageItems = data.filter(r => r.image);
            if (mode === 'images' && imageItems.length === 0) {
                showToast(`${selectedYear}年分の写真付き領収書がありません`, 'error');
                return;
            }

            const btnId = mode === 'images' ? 'btn-export-pdf-images' : 'btn-export-pdf-summary';
            const btn = document.getElementById(btnId);
            const originalHtml = btn.innerHTML;
            btn.disabled = true;
            btn.innerHTML = `<i data-lucide="loader-2" class="w-4 h-4 animate-spin"></i> <span class="hidden sm:inline">作成中...</span>`;
            lucide.createIcons();

            const groups = {};
            data.forEach(r => {
                if (!groups[r.category]) {
                    groups[r.category] = { name: r.category, total: 0, items: [] };
                }
                groups[r.category].total += Number(r.amount || 0);
                groups[r.category].items.push(r);
            });

            const sortedGroups = Object.values(groups).sort((a, b) => b.total - a.total);
            sortedGroups.forEach(g => g.items.sort((a, b) => a.date.localeCompare(b.date)));

            const grandTotal = data.reduce((sum, r) => sum + Number(r.amount || 0), 0);
            const invoiceCount = data.filter(r => r.invoice).length;
            const today = new Date().toISOString().split('T')[0];

            const reportEl = document.getElementById('print-report');

            if (mode === 'summary') {
                const summaryRowsHtml = sortedGroups.map(g => {
                    const ratio = grandTotal > 0 ? ((g.total / grandTotal) * 100).toFixed(1) : '0.0';
                    return `
                        <tr style="border-bottom: 1px solid #e2e8f0; font-size: 11px;">
                            <td style="padding: 6px 8px; font-weight: 600;">${escapeHtml(g.name)}</td>
                            <td style="padding: 6px 8px; text-align: right;">${g.items.length}件</td>
                            <td style="padding: 6px 8px; text-align: right; font-weight: 700;">${formatYen(g.total)}</td>
                            <td style="padding: 6px 8px; text-align: right; color: #475569;">${ratio}%</td>
                        </tr>
                    `;
                }).join('');

                const detailSectionsHtml = sortedGroups.map(g => {
                    const rowsHtml = g.items.map(item => `
                        <tr style="border-bottom: 1px solid #e2e8f0; font-size: 10px;">
                            <td style="padding: 5px 6px; white-space: nowrap;">${item.date}</td>
                            <td style="padding: 5px 6px; font-weight: 500;">${escapeHtml(item.vendor)}</td>
                            <td style="padding: 5px 6px; color: #475569;">${escapeHtml(item.memo || '-')}</td>
                            <td style="padding: 5px 6px; white-space: nowrap; text-align: center;">${escapeHtml(item.tax)}</td>
                            <td style="padding: 5px 6px; white-space: nowrap; text-align: center;">${item.invoice ? '適格' : '-'}</td>
                            <td style="padding: 5px 6px; white-space: nowrap; text-align: right; font-weight: 600;">${formatYen(item.amount)}</td>
                        </tr>
                    `).join('');

                    return `
                        <div style="margin-bottom: 20px; page-break-inside: avoid;">
                            <div style="display: flex; align-items: center; justify-content: space-between; background: #f1f5f9; border-left: 4px solid #0d9488; padding: 6px 10px; margin-bottom: 4px;">
                                <div style="font-size: 13px; font-weight: 700; color: #0f172a;">${escapeHtml(g.name)} <span style="font-size: 11px; font-weight: 400; color: #475569;">(${g.items.length}件)</span></div>
                                <div style="font-size: 13px; font-weight: 700; color: #0f172a;">小計: ${formatYen(g.total)}</div>
                            </div>
                            <table style="width: 100%; border-collapse: collapse;">
                                <thead>
                                    <tr style="border-bottom: 2px solid #cbd5e1; font-size: 10px; color: #475569;">
                                        <th style="padding: 4px 6px; text-align: left;">日付</th>
                                        <th style="padding: 4px 6px; text-align: left;">支払先</th>
                                        <th style="padding: 4px 6px; text-align: left;">品目・摘要</th>
                                        <th style="padding: 4px 6px; text-align: center;">税区分</th>
                                        <th style="padding: 4px 6px; text-align: center;">インボイス</th>
                                        <th style="padding: 4px 6px; text-align: right;">金額(税込)</th>
                                    </tr>
                                </thead>
                                <tbody>${rowsHtml}</tbody>
                            </table>
                        </div>
                    `;
                }).join('');

                reportEl.innerHTML = `
                    <div style="padding: 20px; background: #ffffff; color: #0f172a; font-family: 'Noto Sans JP', 'Inter', sans-serif;">
                        <div style="margin-bottom: 18px; border-bottom: 2px solid #0f172a; padding-bottom: 10px; display: flex; align-items: flex-end; justify-content: space-between;">
                            <div>
                                <h1 style="font-size: 18px; font-weight: 700; margin: 0;">${selectedYear}年分 経費・領収書まとめ表（勘定科目別）</h1>
                                <p style="font-size: 11px; color: #64748b; margin: 4px 0 0 0;">作成日: ${today}</p>
                            </div>
                            <div style="text-align: right;">
                                <div style="font-size: 11px; color: #64748b;">総経費合計（税込）</div>
                                <div style="font-size: 20px; font-weight: 700;">${formatYen(grandTotal)}</div>
                            </div>
                        </div>

                        <div style="display: flex; gap: 10px; margin-bottom: 20px; text-align: center;">
                            <div style="flex: 1; border: 1px solid #cbd5e1; border-radius: 6px; padding: 8px;">
                                <div style="font-size: 10px; color: #64748b;">登録件数</div>
                                <div style="font-size: 14px; font-weight: 700;">${data.length}件</div>
                            </div>
                            <div style="flex: 1; border: 1px solid #cbd5e1; border-radius: 6px; padding: 8px;">
                                <div style="font-size: 10px; color: #64748b;">インボイス対応</div>
                                <div style="font-size: 14px; font-weight: 700;">${invoiceCount}件</div>
                            </div>
                            <div style="flex: 1; border: 1px solid #cbd5e1; border-radius: 6px; padding: 8px;">
                                <div style="font-size: 10px; color: #64748b;">勘定科目数</div>
                                <div style="font-size: 14px; font-weight: 700;">${sortedGroups.length}項目</div>
                            </div>
                        </div>

                        <div style="margin-bottom: 24px; page-break-inside: avoid;">
                            <h2 style="font-size: 13px; font-weight: 700; margin: 0 0 8px 0;">■ 勘定科目別 合計一覧</h2>
                            <table style="width: 100%; border-collapse: collapse; border: 1px solid #e2e8f0;">
                                <thead>
                                    <tr style="background: #f1f5f9; border-bottom: 1px solid #cbd5e1; font-size: 11px;">
                                        <th style="padding: 6px 8px; text-align: left;">勘定科目</th>
                                        <th style="padding: 6px 8px; text-align: right;">件数</th>
                                        <th style="padding: 6px 8px; text-align: right;">合計金額（税込）</th>
                                        <th style="padding: 6px 8px; text-align: right;">構成比</th>
                                    </tr>
                                </thead>
                                <tbody>${summaryRowsHtml}</tbody>
                            </table>
                        </div>

                        <h2 style="font-size: 13px; font-weight: 700; margin: 0 0 10px 0;">■ 勘定科目別 領収書明細</h2>
                        ${detailSectionsHtml}
                    </div>
                `;
            } else {
                const imgGroupsHtml = sortedGroups
                    .map(g => {
                        const groupImages = g.items.filter(item => item.image);
                        if (groupImages.length === 0) return '';
                        const groupImgTotal = groupImages.reduce((sum, item) => sum + Number(item.amount || 0), 0);

                        const cardsHtml = groupImages.map(item => `
                            <div style="width: 100%; display: block; border: 1px solid #cbd5e1; border-radius: 6px; padding: 10px; margin-bottom: 14px; box-sizing: border-box; page-break-inside: avoid; background: #ffffff;">
                                <div style="display: flex; justify-content: space-between; font-size: 11px; font-weight: 700; color: #0f172a; border-bottom: 1px solid #e2e8f0; padding-bottom: 4px; margin-bottom: 6px;">
                                    <span>${item.date} / ${escapeHtml(item.category)}</span>
                                    <span>${formatYen(item.amount)} (${escapeHtml(item.tax)})</span>
                                </div>
                                <div style="font-size: 10px; color: #334155; margin-bottom: 8px; line-height: 1.4;">
                                    <span style="margin-right: 12px;"><strong>支払先:</strong> ${escapeHtml(item.vendor)}</span>
                                    <span><strong>適格:</strong> ${item.invoice ? (escapeHtml(item.invoiceNumber || 'あり')) : '-'}</span>
                                </div>
                                <div style="text-align: center; background: #f8fafc; border-radius: 4px; padding: 6px; border: 1px solid #e2e8f0;">
                                    <img src="${item.image}" style="max-width: 100%; max-height: 480px; object-fit: contain; display: inline-block;" />
                                </div>
                            </div>
                        `).join('');

                        return `
                            <div style="margin-bottom: 18px;">
                                <div style="display: flex; align-items: center; justify-content: space-between; background: #f1f5f9; border-left: 4px solid #7c3aed; padding: 6px 10px; margin-bottom: 10px; page-break-after: avoid;">
                                    <div style="font-size: 13px; font-weight: 700; color: #0f172a;">${escapeHtml(g.name)} <span style="font-size: 11px; font-weight: 400; color: #475569;">(画像 ${groupImages.length}件)</span></div>
                                    <div style="font-size: 12px; font-weight: 700; color: #0f172a;">画像分小計: ${formatYen(groupImgTotal)}</div>
                                </div>
                                <div style="font-size: 0;">${cardsHtml}</div>
                            </div>
                        `;
                    })
                    .join('');

                reportEl.innerHTML = `
                    <div style="padding: 20px; background: #ffffff; color: #0f172a; font-family: 'Noto Sans JP', 'Inter', sans-serif;">
                        <div style="border-bottom: 2px solid #0f172a; padding-bottom: 8px; margin-bottom: 16px;">
                            <h1 style="font-size: 18px; font-weight: 700; margin: 0; color: #0f172a;">${selectedYear}年分 領収書画像一覧（証憑台帳・勘定科目別）</h1>
                            <p style="font-size: 11px; color: #64748b; margin: 4px 0 0 0;">作成日: ${today} / 画像登録件数: ${imageItems.length}件（勘定科目別・日付順）</p>
                        </div>
                        ${imgGroupsHtml}
                    </div>
                `;
            }

            if (typeof html2pdf !== 'undefined') {
                try {
                    reportEl.classList.remove('hidden');
                    const filename = mode === 'images'
                        ? `領収書写真台帳_${selectedYear}年分.pdf`
                        : `領収書項目別明細_${selectedYear}年分.pdf`;
                    const opt = {
                        margin: 8,
                        filename: filename,
                        image: { type: 'jpeg', quality: 0.98 },
                        html2canvas: { scale: 2, useCORS: true, logging: false },
                        jsPDF: { unit: 'mm', format: 'a4', orientation: 'portrait' }
                    };
                    await html2pdf().set(opt).from(reportEl).save();
                    showToast(`「${filename}」を保存しました`, 'success');
                } catch (err) {
                    console.error('PDF生成エラー:', err);
                    showToast('PDF生成に失敗しました。印刷画面を試します。', 'error');
                    window.print();
                } finally {
                    reportEl.classList.add('hidden');
                    btn.disabled = false;
                    btn.innerHTML = originalHtml;
                    lucide.createIcons();
                }
            } else {
                showToast('印刷画面で「PDFに保存」を選択してください', 'info');
                setTimeout(() => {
                    window.print();
                    btn.disabled = false;
                    btn.innerHTML = originalHtml;
                    lucide.createIcons();
                }, 250);
            }
        }

        async function saveData() {
            try {
                await idbSaveAll(receipts);
            } catch (e) {
                console.error('保存エラー:', e);
                showToast('データの保存に失敗しました。空き容量を確認してください。', 'error');
            }
        }

        function initCategorySelects() {
            const filterSelect = document.getElementById('filter-category');
            const inputSelect = document.getElementById('input-category');
            if (!filterSelect || !inputSelect) return;

            filterSelect.innerHTML = '<option value="">すべての勘定科目</option>';
            inputSelect.innerHTML = '';

            CATEGORIES.forEach(cat => {
                const opt1 = document.createElement('option');
                opt1.value = cat.name;
                opt1.textContent = cat.name;
                filterSelect.appendChild(opt1);

                const opt2 = document.createElement('option');
                opt2.value = cat.name;
                opt2.textContent = cat.name;
                inputSelect.appendChild(opt2);
            });
        }

        function initYearFilter() {
            const yearSelect = document.getElementById('year-filter');
            const currentSelected = yearSelect.value || String(currentYear);
            const yearsSet = new Set([currentYear, currentYear - 1]);
            
            receipts.forEach(r => {
                if (r.date && r.date.length >= 4) {
                    yearsSet.add(Number(r.date.substring(0, 4)));
                }
            });

            const sortedYears = Array.from(yearsSet).sort((a, b) => b - a);
            yearSelect.innerHTML = '';
            sortedYears.forEach(y => {
                const opt = document.createElement('option');
                opt.value = y;
                opt.textContent = y;
                yearSelect.appendChild(opt);
            });

            if (yearsSet.has(Number(currentSelected))) {
                yearSelect.value = currentSelected;
            }
        }

        function formatYen(num) {
            return '¥' + Number(num || 0).toLocaleString('ja-JP');
        }

        function switchTab(tab) {
            const dashView = document.getElementById('view-dashboard');
            const listView = document.getElementById('view-list');
            const etaxView = document.getElementById('view-etax');
            const dashBtn = document.getElementById('tab-dashboard');
            const listBtn = document.getElementById('tab-list');
            const etaxBtn = document.getElementById('tab-etax');

            const inactiveClass = 'tab-btn px-4 py-2.5 text-sm font-medium rounded-t-lg border-b-2 border-transparent text-slate-500 hover:text-slate-700 hover:bg-slate-100 flex items-center gap-2 whitespace-nowrap transition';
            const activeClass = 'tab-btn active px-4 py-2.5 text-sm font-semibold rounded-t-lg border-b-2 border-teal-600 text-teal-700 bg-white flex items-center gap-2 whitespace-nowrap transition';

            dashView.classList.add('hidden');
            listView.classList.add('hidden');
            etaxView.classList.add('hidden');
            dashBtn.className = inactiveClass;
            listBtn.className = inactiveClass;
            etaxBtn.className = inactiveClass;

            if (tab === 'dashboard') {
                dashView.classList.remove('hidden');
                dashBtn.className = activeClass;
                renderDashboard();
            } else if (tab === 'list') {
                listView.classList.remove('hidden');
                listBtn.className = activeClass;
                renderList();
            } else if (tab === 'etax') {
                etaxView.classList.remove('hidden');
                etaxBtn.className = activeClass;
                renderEtax();
            }
        }

        function renderAll() {
            const selectedYear = document.getElementById('year-filter').value;
            const yearReceipts = receipts.filter(r => r.date && r.date.startsWith(selectedYear));
            document.getElementById('badge-count').textContent = yearReceipts.length;
            
            renderDashboard();
            renderList();
            renderEtax();
        }

        const ETAX_ORDER = [
            '地代家賃', '水道光熱費', '旅費交通費', '通信費', '広告宣伝費',
            '接待交際費', '消耗品費', '外注工賃', '会議費', '新聞図書費', '雑費'
        ];

        function renderEtax() {
            const selectedYear = document.getElementById('year-filter').value;
            const data = receipts.filter(r => r.date && r.date.startsWith(selectedYear));
            const totals = {};
            const counts = {};

            data.forEach(r => {
                totals[r.category] = (totals[r.category] || 0) + Number(r.amount || 0);
                counts[r.category] = (counts[r.category] || 0) + 1;
            });

            const grandTotal = data.reduce((sum, r) => sum + Number(r.amount || 0), 0);
            const grandTotalEl = document.getElementById('etax-grand-total');
            if (grandTotalEl) grandTotalEl.textContent = formatYen(grandTotal);

            const tbody = document.getElementById('etax-table-body');
            if (!tbody) return;

            tbody.innerHTML = ETAX_ORDER.map((catName, idx) => {
                const amount = totals[catName] || 0;
                const count = counts[catName] || 0;
                const catDef = CATEGORIES.find(c => c.name === catName) || CATEGORIES[CATEGORIES.length - 1];
                const isZero = amount === 0;
                return `
                    <tr class="hover:bg-slate-50 transition ${isZero ? 'opacity-60' : ''}">
                        <td class="px-4 py-3 text-center text-xs font-bold text-slate-400">${idx + 1}</td>
                        <td class="px-4 py-3">
                            <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold ${catDef.bg} ${catDef.text}">${catName}</span>
                        </td>
                        <td class="px-4 py-3 text-right text-slate-500 text-xs hidden sm:table-cell">${count}件</td>
                        <td class="px-4 py-3 text-right font-mono font-bold text-slate-900">${amount.toLocaleString('ja-JP')} <span class="text-xs font-normal text-slate-400">円</span></td>
                        <td class="px-4 py-3 text-center">
                            <button onclick="copyEtaxAmount(${amount}, '${catName}')" class="inline-flex items-center gap-1 px-3 py-1.5 rounded-lg text-xs font-semibold transition cursor-pointer ${isZero ? 'bg-slate-100 text-slate-400 hover:bg-slate-200' : 'bg-indigo-600 hover:bg-indigo-700 text-white shadow-sm'}">
                                <i data-lucide="copy" class="w-3.5 h-3.5"></i> コピー
                            </button>
                        </td>
                    </tr>
                `;
            }).join('');

            lucide.createIcons();
        }

        function copyEtaxAmount(amount, catName) {
            const text = String(amount);
            const textarea = document.createElement('textarea');
            textarea.value = text;
            textarea.style.position = 'fixed';
            textarea.style.opacity = '0';
            document.body.appendChild(textarea);
            textarea.select();
            try {
                document.execCommand('copy');
                showToast(`「${catName}」の金額（${amount.toLocaleString('ja-JP')}）をコピーしました`, 'success');
            } catch (err) {
                showToast('コピーに失敗しました', 'error');
            } finally {
                document.body.removeChild(textarea);
            }
        }

        function renderDashboard() {
            const selectedYear = document.getElementById('year-filter').value;
            const data = receipts.filter(r => r.date && r.date.startsWith(selectedYear));

            const totalAmount = data.reduce((sum, r) => sum + Number(r.amount), 0);
            const totalCount = data.length;
            const avgAmount = totalCount > 0 ? Math.round(totalAmount / totalCount) : 0;
            const invoiceCount = data.filter(r => r.invoice).length;
            const invoiceRatio = totalCount > 0 ? Math.round((invoiceCount / totalCount) * 100) : 0;

            document.getElementById('stat-total-amount').textContent = formatYen(totalAmount);
            document.getElementById('stat-year-label').textContent = `${selectedYear}年分の合計`;
            document.getElementById('stat-total-count').innerHTML = `${totalCount}<span class="text-base font-normal text-slate-500 ml-1">件</span>`;
            document.getElementById('stat-avg-amount').textContent = `平均単価: ${formatYen(avgAmount)}`;
            document.getElementById('stat-invoice-count').innerHTML = `${invoiceCount}<span class="text-base font-normal text-slate-500 ml-1">件</span>`;
            document.getElementById('stat-invoice-ratio').textContent = `対応率: ${invoiceRatio}%`;

            const catMap = {};
            data.forEach(r => {
                if (!catMap[r.category]) {
                    catMap[r.category] = { name: r.category, amount: 0, count: 0 };
                }
                catMap[r.category].amount += Number(r.amount);
                catMap[r.category].count += 1;
            });

            const sortedCats = Object.values(catMap).sort((a, b) => b.amount - a.amount);

            const tbody = document.getElementById('summary-table-body');
            if (sortedCats.length === 0) {
                tbody.innerHTML = `<tr><td colspan="5" class="px-5 py-8 text-center text-slate-400">この年の登録データはありません</td></tr>`;
            } else {
                tbody.innerHTML = sortedCats.map(item => {
                    const catDef = CATEGORIES.find(c => c.name === item.name) || CATEGORIES[CATEGORIES.length - 1];
                    const ratio = totalAmount > 0 ? ((item.amount / totalAmount) * 100).toFixed(1) : '0.0';
                    return `
                        <tr class="hover:bg-slate-50 transition">
                            <td class="px-5 py-3">
                                <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold ${catDef.bg} ${catDef.text}">${item.name}</span>
                            </td>
                            <td class="px-5 py-3 text-right text-slate-600">${item.count}件</td>
                            <td class="px-5 py-3 text-right font-bold text-slate-900">${formatYen(item.amount)}</td>
                            <td class="px-5 py-3 hidden sm:table-cell">
                                <div class="w-full bg-slate-100 rounded-full h-2.5 overflow-hidden">
                                    <div class="h-2.5 rounded-full" style="width: ${ratio}%; background-color: ${catDef.color};"></div>
                                </div>
                            </td>
                            <td class="px-5 py-3 text-right text-slate-500 font-medium">${ratio}%</td>
                        </tr>
                    `;
                }).join('');
            }

            renderCharts(sortedCats, data);
        }

        function renderCharts(sortedCats, data) {
            const emptyMsg = document.getElementById('chart-empty-msg');
            const ctxDoughnut = document.getElementById('doughnutChart').getContext('2d');
            const ctxBar = document.getElementById('barChart').getContext('2d');

            if (doughnutChartInstance) doughnutChartInstance.destroy();
            if (barChartInstance) barChartInstance.destroy();

            if (sortedCats.length === 0) {
                emptyMsg.classList.remove('hidden');
            } else {
                emptyMsg.classList.add('hidden');
                doughnutChartInstance = new Chart(ctxDoughnut, {
                    type: 'doughnut',
                    data: {
                        labels: sortedCats.map(c => c.name),
                        datasets: [{
                            data: sortedCats.map(c => c.amount),
                            backgroundColor: sortedCats.map(c => {
                                const def = CATEGORIES.find(d => d.name === c.name);
                                return def ? def.color : '#9ca3af';
                            }),
                            borderWidth: 2,
                            borderColor: '#ffffff'
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        cutout: '62%',
                        plugins: {
                            legend: { position: 'bottom', labels: { boxWidth: 12, font: { size: 11 } } },
                            tooltip: {
                                callbacks: {
                                    label: function(ctx) {
                                        return ` ${ctx.label}: ${formatYen(ctx.raw)}`;
                                    }
                                }
                            }
                        }
                    }
                });
            }

            const monthlyTotals = Array(12).fill(0);
            data.forEach(r => {
                const month = parseInt(r.date.substring(5, 7), 10);
                if (month >= 1 && month <= 12) {
                    monthlyTotals[month - 1] += Number(r.amount);
                }
            });

            barChartInstance = new Chart(ctxBar, {
                type: 'bar',
                data: {
                    labels: ['1月', '2月', '3月', '4月', '5月', '6月', '7月', '8月', '9月', '10月', '11月', '12月'],
                    datasets: [{
                        label: '月別経費 (円)',
                        data: monthlyTotals,
                        backgroundColor: '#0d9488',
                        borderRadius: 6,
                        hoverBackgroundColor: '#0f766e'
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { display: false },
                        tooltip: {
                            callbacks: {
                                label: function(ctx) {
                                    return ` 合計: ${formatYen(ctx.raw)}`;
                                }
                            }
                        }
                    },
                    scales: {
                        y: {
                            beginAtZero: true,
                            ticks: {
                                callback: function(val) {
                                    return '¥' + val.toLocaleString();
                                },
                                font: { size: 11 }
                            },
                            grid: { color: '#f1f5f9' }
                        },
                        x: {
                            grid: { display: false },
                            ticks: { font: { size: 11 } }
                        }
                    }
                }
            });
        }

        function renderList() {
            const selectedYear = document.getElementById('year-filter').value;
            const keyword = document.getElementById('search-input').value.trim().toLowerCase();
            const filterCat = document.getElementById('filter-category').value;
            const filterMonth = document.getElementById('filter-month').value;
            const sortType = document.getElementById('sort-select').value;

            let filtered = receipts.filter(r => {
                if (!r.date || !r.date.startsWith(selectedYear)) return false;
                if (filterCat && r.category !== filterCat) return false;
                if (filterMonth && r.date.substring(5, 7) !== filterMonth) return false;
                if (keyword) {
                    const target = `${r.vendor} ${r.memo} ${r.category} ${r.payment} ${r.invoiceNumber || ''}`.toLowerCase();
                    if (!target.includes(keyword)) return false;
                }
                return true;
            });

            filtered.sort((a, b) => {
                if (sortType === 'date-desc') return b.date.localeCompare(a.date);
                if (sortType === 'date-asc') return a.date.localeCompare(b.date);
                if (sortType === 'amount-desc') return Number(b.amount) - Number(a.amount);
                if (sortType === 'amount-asc') return Number(a.amount) - Number(b.amount);
                return 0;
            });

            const filteredTotal = filtered.reduce((sum, r) => sum + Number(r.amount), 0);
            document.getElementById('filtered-count').textContent = filtered.length;
            document.getElementById('filtered-total').textContent = formatYen(filteredTotal);

            const tbody = document.getElementById('receipt-list-body');
            const emptyState = document.getElementById('list-empty-state');

            if (filtered.length === 0) {
                tbody.innerHTML = '';
                emptyState.classList.remove('hidden');
                return;
            }

            emptyState.classList.add('hidden');
            tbody.innerHTML = filtered.map(r => {
                const catDef = CATEGORIES.find(c => c.name === r.category) || CATEGORIES[CATEGORIES.length - 1];
                const invoiceBadge = r.invoice 
                    ? `<span class="inline-flex items-center px-1.5 py-0.5 rounded text-[10px] font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200 ml-1" title="インボイス対応">適格</span>` 
                    : '';
                const imgThumb = r.image 
                    ? `<button onclick="openImageModal('${r.image}')" class="inline-block w-9 h-9 rounded-lg overflow-hidden border border-slate-200 hover:opacity-80 transition" title="クリックで拡大"><img src="${r.image}" class="w-full h-full object-cover"></button>`
                    : `<span class="text-slate-300 text-xs">-</span>`;

                return `
                    <tr class="hover:bg-slate-50 transition group">
                        <td class="px-4 py-3 whitespace-nowrap text-slate-600 font-medium">${r.date}</td>
                        <td class="px-4 py-3">
                            <div class="font-bold text-slate-800">${escapeHtml(r.vendor)}${invoiceBadge}</div>
                            <div class="text-xs text-slate-500 truncate max-w-xs">${escapeHtml(r.memo || '')}</div>
                        </td>
                        <td class="px-4 py-3 whitespace-nowrap">
                            <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold ${catDef.bg} ${catDef.text}">${r.category}</span>
                        </td>
                        <td class="px-4 py-3 whitespace-nowrap hidden md:table-cell">
                            <div class="text-xs text-slate-700">${r.payment}</div>
                            <div class="text-[11px] text-slate-400">税区分: ${r.tax}</div>
                        </td>
                        <td class="px-4 py-3 text-right whitespace-nowrap font-bold text-slate-900">${formatYen(r.amount)}</td>
                        <td class="px-4 py-3 text-center whitespace-nowrap">${imgThumb}</td>
                        <td class="px-4 py-3 text-right whitespace-nowrap">
                            <div class="inline-flex items-center gap-1">
                                <button onclick="editReceipt('${r.id}')" class="p-1.5 text-slate-400 hover:text-blue-600 hover:bg-blue-50 rounded-lg transition" title="編集">
                                    <i data-lucide="pencil" class="w-4 h-4"></i>
                                </button>
                                <button onclick="deleteReceipt('${r.id}')" class="p-1.5 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg transition" title="削除">
                                    <i data-lucide="trash-2" class="w-4 h-4"></i>
                                </button>
                            </div>
                        </td>
                    </tr>
                `;
            }).join('');

            lucide.createIcons();
        }

        function resetFilters() {
            document.getElementById('search-input').value = '';
            document.getElementById('filter-category').value = '';
            document.getElementById('filter-month').value = '';
            document.getElementById('sort-select').value = 'date-desc';
            renderList();
        }

        function openModal() {
            document.getElementById('receipt-form').reset();
            document.getElementById('edit-id').value = '';
            document.getElementById('modal-title').innerHTML = `<i data-lucide="plus-circle" class="w-5 h-5 text-blue-600"></i> 領収書を新規登録`;
            
            const today = new Date().toISOString().split('T')[0];
            document.getElementById('input-date').value = today;
            document.getElementById('input-invoice').checked = true;
            document.getElementById('input-invoice-number').value = '';
            
            clearAiHighlights();
            clearCameraQueue();
            removeImage();
            document.getElementById('auto-suggest-badge').classList.add('hidden');
            document.getElementById('receipt-modal').classList.remove('hidden');
            lucide.createIcons();
        }

        function initDragAndDrop() {
            const dropZone = document.getElementById('ai-drop-zone');
            if (!dropZone) return;

            ['dragenter', 'dragover'].forEach(eventName => {
                dropZone.addEventListener(eventName, (e) => {
                    e.preventDefault();
                    e.stopPropagation();
                    dropZone.classList.add('border-teal-600', 'bg-teal-100/70');
                });
            });

            ['dragleave', 'drop'].forEach(eventName => {
                dropZone.addEventListener(eventName, (e) => {
                    e.preventDefault();
                    e.stopPropagation();
                    dropZone.classList.remove('border-teal-600', 'bg-teal-100/70');
                });
            });

            dropZone.addEventListener('drop', (e) => {
                const files = Array.from(e.dataTransfer.files || []).filter(f =>
                    f.type.startsWith('image/') || f.type === 'application/pdf' || f.name.toLowerCase().endsWith('.pdf')
                );
                if (files.length === 1) {
                    processImageFile(files[0]);
                } else if (files.length > 1) {
                    processMultipleFiles(files);
                } else {
                    showToast('画像（JPG / PNG）またはPDFファイルをドロップしてください', 'error');
                }
            });
        }

        function handleImageUpload(event) {
            const files = Array.from(event.target.files || []);
            if (files.length === 0) return;
            if (files.length === 1) {
                processImageFile(files[0]);
            } else {
                processMultipleFiles(files);
            }
            event.target.value = '';
        }

        function handleCameraCapture(event) {
            const files = Array.from(event.target.files || []);
            if (files.length === 0) return;

            files.forEach(file => {
                const thumbUrl = URL.createObjectURL(file);
                cameraCaptureQueue.push({ file, thumbUrl });
            });
            event.target.value = '';
            renderCameraQueue();
            showToast(`撮影リストに${cameraCaptureQueue.length}枚目を追加しました`, 'info');
        }

        function renderCameraQueue() {
            const container = document.getElementById('camera-queue-container');
            const countEl = document.getElementById('camera-queue-count');
            const thumbsEl = document.getElementById('camera-queue-thumbs');
            if (!container || !countEl || !thumbsEl) return;

            if (cameraCaptureQueue.length === 0) {
                container.classList.add('hidden');
                thumbsEl.innerHTML = '';
                return;
            }

            container.classList.remove('hidden');
            countEl.textContent = cameraCaptureQueue.length;
            thumbsEl.innerHTML = cameraCaptureQueue.map((item, idx) => `
                <div class="relative shrink-0">
                    <img src="${item.thumbUrl}" alt="撮影${idx + 1}" class="h-14 w-14 object-cover rounded-lg border border-teal-200 bg-white shadow-sm">
                    <button type="button" onclick="removeCameraQueueItem(${idx})" class="absolute -top-1.5 -right-1.5 bg-rose-500 text-white rounded-full p-0.5 hover:bg-rose-600 shadow cursor-pointer">
                        <i data-lucide="x" class="w-3 h-3"></i>
                    </button>
                </div>
            `).join('');
            lucide.createIcons();
        }

        function removeCameraQueueItem(idx) {
            const removed = cameraCaptureQueue.splice(idx, 1)[0];
            if (removed && removed.thumbUrl) {
                URL.revokeObjectURL(removed.thumbUrl);
            }
            renderCameraQueue();
        }

        function clearCameraQueue() {
            cameraCaptureQueue.forEach(item => {
                if (item.thumbUrl) URL.revokeObjectURL(item.thumbUrl);
            });
            cameraCaptureQueue = [];
            renderCameraQueue();
        }

        async function processCameraQueue() {
            if (cameraCaptureQueue.length === 0) return;
            const files = cameraCaptureQueue.map(item => item.file);
            clearCameraQueue();
            if (files.length === 1) {
                processImageFile(files[0]);
            } else {
                await processMultipleFiles(files);
            }
        }

        async function fileToBase64Image(file) {
            if (file.type === 'application/pdf' || file.name.toLowerCase().endsWith('.pdf')) {
                if (typeof pdfjsLib === 'undefined') {
                    throw new Error('PDF読み込みライブラリが読み込まれていません');
                }
                const arrayBuffer = await file.arrayBuffer();
                const pdf = await pdfjsLib.getDocument({ data: arrayBuffer }).promise;
                const page = await pdf.getPage(1);
                const viewport = page.getViewport({ scale: 1.8 });
                const canvas = document.createElement('canvas');
                const ctx = canvas.getContext('2d');
                canvas.width = viewport.width;
                canvas.height = viewport.height;
                await page.render({ canvasContext: ctx, viewport }).promise;
                return canvas.toDataURL('image/jpeg', 0.85);
            }

            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                reader.onload = (e) => {
                    const img = new Image();
                    img.onload = () => {
                        const maxDim = 1600;
                        let { width, height } = img;
                        if (width > maxDim || height > maxDim) {
                            if (width > height) {
                                height = Math.round((height * maxDim) / width);
                                width = maxDim;
                            } else {
                                width = Math.round((width * maxDim) / height);
                                height = maxDim;
                            }
                        }
                        const canvas = document.createElement('canvas');
                        canvas.width = width;
                        canvas.height = height;
                        canvas.getContext('2d').drawImage(img, 0, 0, width, height);
                        resolve(canvas.toDataURL('image/jpeg', 0.82));
                    };
                    img.onerror = () => reject(new Error('画像の読み込みに失敗しました'));
                    img.src = e.target.result;
                };
                reader.onerror = () => reject(new Error('ファイルの読み込みに失敗しました'));
                reader.readAsDataURL(file);
            });
        }

        async function callGeminiReceiptAI(base64Url) {
            const matches = base64Url.match(/^data:([^;]+);base64,(.+)$/);
            if (!matches) throw new Error('画像データの形式が不正です');
            const mimeType = matches[1];
            const base64Data = matches[2];

            const categoryNames = CATEGORIES.map(c => c.name).join('、');
            const prompt = `この領収書・レシートの画像から以下の情報を読み取り、必ずJSON形式のみで返してください。読み取れない項目は空文字やnullにしてください。
- date: 日付（YYYY-MM-DD形式）
- vendor: 支払先・店名
- amount: 合計金額（税込の整数値）
- memo: 主な品目・摘要（簡潔に）
- category: 勘定科目（次の中から最も適切なもの1つを選択: ${categoryNames}）
- taxRate: 消費税区分（"10%", "8%", "非課税" のいずれか）
- hasInvoice: インボイス登録番号（T+13桁）の記載があるか（true または false）
- invoiceNumber: インボイス登録番号（Tから始まる14文字、なければ空文字）`;

            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;

            const response = await fetch(apiUrl, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({
                    contents: [{
                        parts: [
                            { text: prompt },
                            { inlineData: { mimeType, data: base64Data } }
                        ]
                    }],
                    generationConfig: { responseMimeType: 'application/json' }
                })
            });

            if (!response.ok) throw new Error(`APIエラー (${response.status})`);
            const result = await response.json();
            const text = result?.candidates?.[0]?.content?.parts?.[0]?.text;
            if (!text) throw new Error('解析結果が空でした');
            return JSON.parse(text);
        }

        async function processImageFile(file) {
            const overlay = document.getElementById('ai-loading-overlay');
            const loadingText = overlay.querySelector('p');
            const prevText = loadingText.textContent;
            loadingText.textContent = '画像・PDFを読み込み中...';
            overlay.classList.remove('hidden');

            try {
                const base64 = await fileToBase64Image(file);
                currentImageBase64 = base64;
                currentAiImageBase64 = base64;
                document.getElementById('image-preview').src = base64;
                document.getElementById('image-preview-container').classList.remove('hidden');
                overlay.classList.add('hidden');
                loadingText.textContent = prevText;

                const autoAnalyze = document.getElementById('auto-analyze-toggle')?.checked;
                if (autoAnalyze) {
                    await analyzeReceiptWithAI();
                }
            } catch (err) {
                console.error('ファイル処理エラー:', err);
                showToast(err.message || 'ファイルの読み込みに失敗しました', 'error');
                overlay.classList.add('hidden');
                loadingText.textContent = prevText;
            }
        }

        async function processMultipleFiles(files) {
            const overlay = document.getElementById('ai-loading-overlay');
            const loadingText = overlay.querySelector('p');
            const prevText = loadingText.textContent;
            overlay.classList.remove('hidden');

            let successCount = 0;
            let skipCount = 0;
            let failCount = 0;
            const today = new Date().toISOString().split('T')[0];

            for (let i = 0; i < files.length; i++) {
                loadingText.textContent = `一括登録中 (${i + 1} / ${files.length} 件目)...`;
                try {
                    const base64 = await fileToBase64Image(files[i]);
                    const parsed = await callGeminiReceiptAI(base64);

                    const newItem = {
                        id: 'rec-' + Date.now() + '-' + i,
                        date: (parsed.date && /^\d{4}-\d{2}-\d{2}$/.test(parsed.date)) ? parsed.date : today,
                        amount: Number(parsed.amount) || 0,
                        vendor: (parsed.vendor || '').trim() || '不明な支払先',
                        memo: (parsed.memo || '').trim(),
                        category: (parsed.category && CATEGORIES.some(c => c.name === parsed.category)) ? parsed.category : '雑費',
                        payment: 'クレジットカード',
                        tax: (parsed.taxRate && ['10%', '8%', '非課税'].includes(parsed.taxRate)) ? parsed.taxRate : '10%',
                        invoice: !!parsed.hasInvoice || !!parsed.invoiceNumber,
                        invoiceNumber: (parsed.invoiceNumber || '').trim(),
                        image: base64
                    };

                    const isDup = receipts.some(r => {
                        const sameDate = r.date === newItem.date;
                        const sameAmount = Number(r.amount) === Number(newItem.amount) && newItem.amount > 0;
                        const sameInvoice = newItem.invoiceNumber && r.invoiceNumber &&
                            r.invoiceNumber.replace(/\s+/g, '').toUpperCase() === newItem.invoiceNumber.replace(/\s+/g, '').toUpperCase();
                        const sameVendor = r.vendor.trim().toLowerCase() === newItem.vendor.trim().toLowerCase();
                        return (sameInvoice && sameDate && sameAmount) || (sameDate && sameAmount && sameVendor);
                    });

                    if (isDup) {
                        skipCount++;
                    } else {
                        receipts.push(newItem);
                        successCount++;
                    }
                } catch (err) {
                    console.error(`ファイル ${i + 1} 件目の処理エラー:`, err);
                    failCount++;
                }
            }

            overlay.classList.add('hidden');
            loadingText.textContent = prevText;

            if (successCount > 0) {
                await saveData();
                markDirty(successCount);
                initYearFilter();
                renderAll();
                closeModal();
            }

            let msg = `一括登録完了: ${successCount}件登録`;
            if (skipCount > 0) msg += ` / ${skipCount}件重複スキップ`;
            if (failCount > 0) msg += ` / ${failCount}件失敗`;
            showToast(msg, failCount > 0 && successCount === 0 ? 'error' : 'success');
        }

        function applyAiResultToForm(data) {
            let updatedAny = false;

            if (data.date && /^\d{4}-\d{2}-\d{2}$/.test(data.date)) {
                setFieldWithHighlight('input-date', data.date);
                updatedAny = true;
            }
            if (data.vendor) {
                setFieldWithHighlight('input-vendor', data.vendor);
                updatedAny = true;
            }
            if (data.amount && Number(data.amount) > 0) {
                setFieldWithHighlight('input-amount', Number(data.amount));
                updatedAny = true;
            }
            if (data.memo) {
                setFieldWithHighlight('input-memo', data.memo);
                updatedAny = true;
            }
            if (data.category && CATEGORIES.some(c => c.name === data.category)) {
                setFieldWithHighlight('input-category', data.category);
                updatedAny = true;
            }
            if (data.taxRate && ['10%', '8%', '非課税'].includes(data.taxRate)) {
                setFieldWithHighlight('input-tax', data.taxRate);
                updatedAny = true;
            }
            if (typeof data.hasInvoice === 'boolean') {
                document.getElementById('input-invoice').checked = data.hasInvoice;
                updatedAny = true;
            }
            if (data.invoiceNumber) {
                setFieldWithHighlight('input-invoice-number', data.invoiceNumber);
                document.getElementById('input-invoice').checked = true;
                updatedAny = true;
            }

            if (updatedAny) {
                document.getElementById('ai-result-banner').classList.remove('hidden');
                suggestCategory();
            }
        }

        function setFieldWithHighlight(id, value) {
            const el = document.getElementById(id);
            if (!el) return;
            el.value = value;
            el.classList.add('ring-2', 'ring-emerald-400', 'bg-emerald-50/40', 'ai-highlighted');
        }

        function clearAiHighlights() {
            document.querySelectorAll('.ai-highlighted').forEach(el => {
                el.classList.remove('ring-2', 'ring-emerald-400', 'bg-emerald-50/40', 'ai-highlighted');
            });
            const banner = document.getElementById('ai-result-banner');
            if (banner) banner.classList.add('hidden');
        }

        function handleFormSubmit(e) {
            e.preventDefault();
            const editId = document.getElementById('edit-id').value;
            
            const newItem = {
                id: editId || 'rec-' + Date.now(),
                date: document.getElementById('input-date').value,
                amount: Number(document.getElementById('input-amount').value),
                vendor: document.getElementById('input-vendor').value.trim(),
                memo: document.getElementById('input-memo').value.trim(),
                category: document.getElementById('input-category').value,
                payment: document.getElementById('input-payment').value,
                tax: document.getElementById('input-tax').value,
                invoice: document.getElementById('input-invoice').checked,
                invoiceNumber: document.getElementById('input-invoice-number').value.trim(),
                image: currentImageBase64
            };

            const duplicates = receipts.filter(r => {
                if (editId && r.id === editId) return false;
                const sameDate = r.date === newItem.date;
                const sameAmount = Number(r.amount) === Number(newItem.amount);
                const sameInvoice = newItem.invoiceNumber && r.invoiceNumber &&
                    r.invoiceNumber.replace(/\s+/g, '').toUpperCase() === newItem.invoiceNumber.replace(/\s+/g, '').toUpperCase();
                const sameVendor = r.vendor.trim().toLowerCase() === newItem.vendor.trim().toLowerCase();

                return (sameInvoice && sameDate && sameAmount) || (sameDate && sameAmount && sameVendor);
            });

            if (duplicates.length > 0) {
                pendingDuplicateItem = newItem;
                pendingDuplicateEditId = editId;
                const dup = duplicates[0];
                const reason = (newItem.invoiceNumber && dup.invoiceNumber && dup.invoiceNumber.toUpperCase() === newItem.invoiceNumber.toUpperCase())
                    ? 'インボイス番号・日付・金額が一致'
                    : '日付・金額・支払先が一致';

                document.getElementById('duplicate-details').innerHTML = `
                    <div class="font-bold text-amber-800 mb-1">一致理由: ${reason}</div>
                    <div><span class="text-slate-500">日付:</span> ${escapeHtml(dup.date)}</div>
                    <div><span class="text-slate-500">支払先:</span> ${escapeHtml(dup.vendor)}</div>
                    <div><span class="text-slate-500">金額:</span> ${formatYen(dup.amount)}</div>
                    ${dup.invoiceNumber ? `<div><span class="text-slate-500">インボイス番号:</span> ${escapeHtml(dup.invoiceNumber)}</div>` : ''}
                `;
                document.getElementById('confirm-duplicate-modal').classList.remove('hidden');
                lucide.createIcons();
                return;
            }

            finalizeSaveReceipt(newItem, editId);
        }

        function closeDuplicateModal() {
            document.getElementById('confirm-duplicate-modal').classList.add('hidden');
            pendingDuplicateItem = null;
            pendingDuplicateEditId = null;
        }

        function proceedDuplicateSave() {
            if (pendingDuplicateItem) {
                const item = pendingDuplicateItem;
                const editId = pendingDuplicateEditId;
                closeDuplicateModal();
                finalizeSaveReceipt(item, editId);
            }
        }

        async function finalizeSaveReceipt(newItem, editId) {
            if (editId) {
                const idx = receipts.findIndex(r => r.id === editId);
                if (idx !== -1) receipts[idx] = newItem;
                showToast('領収書データを更新しました', 'success');
            } else {
                receipts.push(newItem);
                showToast('領収書を登録しました', 'success');
            }

            await saveData();
            markDirty(1);
            initYearFilter();
            const itemYear = newItem.date.substring(0, 4);
            document.getElementById('year-filter').value = itemYear;

            closeModal();
            renderAll();
        }

        function editReceipt(id) {
            const item = receipts.find(r => r.id === id);
            if (!item) return;

            document.getElementById('edit-id').value = item.id;
            document.getElementById('modal-title').innerHTML = `<i data-lucide="pencil" class="w-5 h-5 text-blue-600"></i> 領収書を編集`;
            document.getElementById('input-date').value = item.date;
            document.getElementById('input-amount').value = item.amount;
            document.getElementById('input-vendor').value = item.vendor;
            document.getElementById('input-memo').value = item.memo || '';
            document.getElementById('input-category').value = item.category;
            document.getElementById('input-payment').value = item.payment;
            document.getElementById('input-tax').value = item.tax;
            document.getElementById('input-invoice').checked = !!item.invoice;
            document.getElementById('input-invoice-number').value = item.invoiceNumber || '';

            clearAiHighlights();
            if (item.image) {
                currentImageBase64 = item.image;
                currentAiImageBase64 = item.image;
                document.getElementById('image-preview').src = item.image;
                document.getElementById('image-preview-container').classList.remove('hidden');
            } else {
                removeImage();
            }

            document.getElementById('auto-suggest-badge').classList.add('hidden');
            document.getElementById('receipt-modal').classList.remove('hidden');
            lucide.createIcons();
        }

        function removeImage() {
            currentImageBase64 = null;
            currentAiImageBase64 = null;
            const imgInput = document.getElementById('input-image');
            const camInput = document.getElementById('input-camera');
            if (imgInput) imgInput.value = '';
            if (camInput) camInput.value = '';
            const preview = document.getElementById('image-preview');
            if (preview) preview.src = '';
            const container = document.getElementById('image-preview-container');
            if (container) container.classList.add('hidden');
        }

        async function analyzeReceiptWithAI() {
            if (!currentAiImageBase64) {
                showToast('先に領収書の画像またはPDFを選択してください', 'error');
                return;
            }
            const overlay = document.getElementById('ai-loading-overlay');
            const loadingText = overlay.querySelector('p');
            const prevText = loadingText.textContent;
            loadingText.textContent = 'AIで領収書を読み取り中...';
            overlay.classList.remove('hidden');

            try {
                const parsed = await callGeminiReceiptAI(currentAiImageBase64);
                applyAiResultToForm(parsed);
                showToast('AIが領収書を読み取り、自動入力しました！', 'success');
            } catch (err) {
                console.error('AI解析エラー:', err);
                showToast('AI読み取りに失敗しました。内容を手動で入力してください', 'error');
            } finally {
                overlay.classList.add('hidden');
                loadingText.textContent = prevText;
            }
        }

        function closeModal() {
            document.getElementById('receipt-modal').classList.add('hidden');
        }

        function suggestCategory() {
            const vendor = document.getElementById('input-vendor').value.trim().toLowerCase();
            const memo = document.getElementById('input-memo').value.trim().toLowerCase();
            const text = `${vendor} ${memo}`;
            const badge = document.getElementById('auto-suggest-badge');
            const badgeText = document.getElementById('suggested-cat-text');

            if (!text.trim()) {
                badge.classList.add('hidden');
                suggestedCategoryName = null;
                return;
            }

            let matchedCat = null;
            for (const rule of KEYWORD_RULES) {
                if (rule.words.some(w => text.includes(w.toLowerCase()))) {
                    matchedCat = rule.cat;
                    break;
                }
            }

            if (matchedCat) {
                suggestedCategoryName = matchedCat;
                badgeText.textContent = matchedCat;
                badge.classList.remove('hidden');
            } else {
                suggestedCategoryName = null;
                badge.classList.add('hidden');
            }
        }

        function applySuggestedCategory() {
            if (suggestedCategoryName) {
                document.getElementById('input-category').value = suggestedCategoryName;
                document.getElementById('auto-suggest-badge').classList.add('hidden');
            }
        }

        async function deleteReceipt(id) {
            const target = receipts.find(r => r.id === id);
            if (!target) return;
            receipts = receipts.filter(r => r.id !== id);
            await saveData();
            markDirty(1);
            initYearFilter();
            renderAll();
            showToast(`「${target.vendor} (${formatYen(target.amount)})」を削除しました`, 'info');
        }

        function openConfirmClearModal() {
            document.getElementById('confirm-clear-modal').classList.remove('hidden');
        }

        function closeConfirmClearModal() {
            document.getElementById('confirm-clear-modal').classList.add('hidden');
        }

        async function clearAllData() {
            receipts = [];
            localStorage.removeItem(STORAGE_KEY);
            await saveData();
            markDirty(1);
            closeConfirmClearModal();
            initYearFilter();
            renderAll();
            showToast('すべてのデータを削除しました', 'info');
        }

        function openImageModal(src) {
            document.getElementById('image-modal-src').src = src;
            document.getElementById('image-modal').classList.remove('hidden');
        }

        function closeImageModal() {
            document.getElementById('image-modal').classList.add('hidden');
        }

        // ==================== JSONバックアップ・共有機能 ====================
        function exportJSON() {
            if (receipts.length === 0) {
                showToast('出力する領収書データがありません', 'error');
                return;
            }
            const payload = {
                version: 1,
                exportedAt: new Date().toISOString(),
                receipts
            };
            const dataStr = JSON.stringify(payload, null, 2);
            const blob = new Blob([dataStr], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            const today = new Date().toISOString().split('T')[0];
            const filename = `領収書バックアップ_${today}.json`;
            a.href = url;
            a.download = filename;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);

            markBackedUp();

            const totalAmount = receipts.reduce((sum, r) => sum + Number(r.amount || 0), 0);
            document.getElementById('backup-filename').textContent = filename;
            document.getElementById('backup-count').textContent = `${receipts.length}件`;
            document.getElementById('backup-total').textContent = formatYen(totalAmount);
            document.getElementById('backup-success-modal').classList.remove('hidden');
            lucide.createIcons();
        }

        function closeBackupSuccessModal() {
            document.getElementById('backup-success-modal').classList.add('hidden');
        }

        async function importJSON(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = async (e) => {
                try {
                    const parsed = JSON.parse(e.target.result);
                    const imported = Array.isArray(parsed) ? parsed : parsed?.receipts;
                    if (!Array.isArray(imported)) {
                        throw new Error('不正なJSON形式です');
                    }
                    const existingIds = new Set(receipts.map(r => r.id));
                    let addedCount = 0;
                    imported.forEach(item => {
                        if (item && item.id && item.date && !existingIds.has(item.id)) {
                            receipts.push(item);
                            addedCount++;
                        }
                    });
                    await saveData();
                    if (addedCount > 0) markDirty(addedCount);
                    initYearFilter();
                    renderAll();
                    showToast(`${addedCount}件の領収書データを復元・統合しました`, 'success');
                } catch (err) {
                    console.error('JSON復元エラー:', err);
                    showToast('バックアップファイルの読み込みに失敗しました', 'error');
                } finally {
                    event.target.value = '';
                }
            };
            reader.readAsText(file);
        }

        // ==================== CSVエクスポート (UTF-8 BOM付き) ====================
        function exportCSV() {
            const selectedYear = document.getElementById('year-filter').value;
            const data = receipts.filter(r => r.date && r.date.startsWith(selectedYear));

            if (data.length === 0) {
                showToast(`${selectedYear}年分のエクスポート対象データがありません`, 'error');
                return;
            }

            const catTotals = {};
            const catCounts = {};
            let grandTotal = 0;
            data.forEach(r => {
                const amt = Number(r.amount || 0);
                catTotals[r.category] = (catTotals[r.category] || 0) + amt;
                catCounts[r.category] = (catCounts[r.category] || 0) + 1;
                grandTotal += amt;
            });

            const summaryLines = [
                `■ ${selectedYear}年分 勘定科目別 合計一覧（e-Tax入力用）`,
                ['勘定科目', '件数', '合計金額(税込)'].join(',')
            ];

            ETAX_ORDER.forEach(catName => {
                const total = catTotals[catName] || 0;
                const count = catCounts[catName] || 0;
                if (total > 0 || count > 0) {
                    summaryLines.push([catName, count, total].join(','));
                }
            });
            summaryLines.push(['総経費合計', data.length, grandTotal].join(','));
            summaryLines.push('');
            summaryLines.push(`■ ${selectedYear}年分 領収書明細`);

            const headers = ['日付', '勘定科目', '支払先', '品目・摘要', '金額(税込)', '支払方法', '消費税区分', 'インボイス対応'];
            const rows = data
                .sort((a, b) => a.date.localeCompare(b.date))
                .map(r => [
                    r.date,
                    r.category,
                    `"${(r.vendor || '').replace(/"/g, '""')}"`,
                    `"${(r.memo || '').replace(/"/g, '""')}"`,
                    r.amount,
                    r.payment,
                    r.tax,
                    r.invoice ? '適格請求書' : '非対応'
                ].join(','));

            const bom = new Uint8Array([0xEF, 0xBB, 0xBF]);
            const csvContent = [...summaryLines, headers.join(','), ...rows].join('\r\n');
            const blob = new Blob([bom, csvContent], { type: 'text/csv;charset=utf-8;' });
            
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `領収書一覧_${selectedYear}年分.csv`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);

            showToast(`「領収書一覧_${selectedYear}年分.csv」を出力しました`, 'success');
        }

        // ==================== ユーティリティ ====================
        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }

        function showToast(message, type = 'success') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const bgClass = type === 'error' ? 'bg-rose-600' : (type === 'info' ? 'bg-slate-800' : 'bg-teal-600');
            
            toast.className = `${bgClass} text-white px-4 py-2.5 rounded-xl shadow-lg text-sm font-medium flex items-center gap-2 fade-in pointer-events-auto`;
            toast.innerHTML = `<span>${escapeHtml(message)}</span>`;
            
            container.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transition = 'opacity 0.3s ease';
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }
    </script>
</body>
</html>