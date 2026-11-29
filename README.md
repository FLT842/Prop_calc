# Prop_calc
Калькулятор винтов
```html
<!DOCTYPE html>
<html lang="ru" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AeroProp Calc — Инженерный калькулятор пропеллеров</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        cockpit: {
                            950: '#080b10',
                            900: '#0f141d',
                            800: '#161e2b',
                            700: '#212d40',
                            accent: '#0ea5e9',
                            warn: '#f59e0b',
                            danger: '#ef4444',
                            success: '#10b981'
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Кастомные ползунки в стиле авиационных приборов */
        input[type="range"] {
            -webkit-appearance: none;
            appearance: none;
            background: transparent;
            cursor: pointer;
        }
        input[type="range"]::-webkit-slider-runnable-track {
            height: 6px;
            border-radius: 3px;
            background: #212d40;
        }
        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            height: 18px;
            width: 18px;
            border-radius: 50%;
            background: #0ea5e9;
            border: 2px solid #e0f2fe;
            margin-top: -6px;
            box-shadow: 0 0 10px rgba(14, 165, 233, 0.5);
            transition: transform 0.1s ease;
        }
        input[type="range"]::-webkit-slider-thumb:hover {
            transform: scale(1.15);
        }
        input[type="number"]::-webkit-inner-spin-button,
        input[type="number"]::-webkit-outer-spin-button {
            opacity: 0.4;
        }
        .hud-grid {
            background-image: 
                linear-gradient(to right, rgba(33, 45, 64, 0.25) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(33, 45, 64, 0.25) 1px, transparent 1px);
            background-size: 24px 24px;
        }
    </style>
</head>
<body class="bg-cockpit-950 text-slate-200 font-sans antialiased min-h-screen hud-grid selection:bg-sky-500/30">

    <!-- Верхняя панель навигации / Заголовок -->
    <header class="border-b border-cockpit-700/80 bg-cockpit-900/90 backdrop-blur-md sticky top-0 z-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3.5 flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-3">
                <div class="w-9 h-9 rounded-lg bg-sky-500/15 border border-sky-500/40 flex items-center justify-center text-sky-400">
                    <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <path d="M12 12c2-2.96 0-7-1-8 0 3.038-1.773 4.741-3 6-1.226 1.26-2 3.24-2 5a6 6 0 1 0 12 0c0-1.532-1.056-3.94-2-5-1.786 3-2.791 3-4 2z" stroke-linecap="round" stroke-linejoin="round"/>
                        <circle cx="12" cy="12" r="2" fill="currentColor"/>
                    </svg>
                </div>
                <div>
                    <h1 class="text-base sm:text-lg font-bold tracking-tight text-white flex items-center gap-2">
                        AEROPROP <span class="text-sky-400 font-mono text-sm px-1.5 py-0.5 bg-sky-500/10 rounded border border-sky-500/30">CALC v2.4</span>
                    </h1>
                    <p class="text-xs text-slate-400 hidden sm:block">Аэродинамический расчет 2, 3 и 4-лопастных воздушных винтов</p>
                </div>
            </div>

            <!-- Быстрые пресеты -->
            <div class="flex flex-wrap items-center gap-1.5">
                <span class="text-xs text-slate-400 mr-1 hidden md:inline">Пресеты:</span>
                <button onclick="applyPreset('sim34')" class="px-2.5 py-1.5 text-xs font-medium rounded-lg bg-cockpit-800 hover:bg-cockpit-700 text-sky-300 border border-cockpit-700 transition">
                    ✈️ Самолет 34×19"
                </button>
                <button onclick="applyPreset('warbird')" class="px-2.5 py-1.5 text-xs font-medium rounded-lg bg-cockpit-800 hover:bg-cockpit-700 text-slate-300 border border-cockpit-700 transition">
                    🛩️ Истребитель 4-лоп.
                </button>
                <button onclick="applyPreset('fpv7')" class="px-2.5 py-1.5 text-xs font-medium rounded-lg bg-cockpit-800 hover:bg-cockpit-700 text-slate-300 border border-cockpit-700 transition">
                    🚁 Лонгрейндж 7"
                </button>
                <button onclick="applyPreset('fpv35')" class="px-2.5 py-1.5 text-xs font-medium rounded-lg bg-cockpit-800 hover:bg-cockpit-700 text-slate-300 border border-cockpit-700 transition">
                    ⚡ Синевуп 3.5"
                </button>
            </div>
        </div>
    </header>

    <!-- Основной контейнер -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 py-6">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">

            <!-- ЛЕВАЯ КОЛОНКА: Параметры ввода (7 колонок на десктопе) -->
            <div class="lg:col-span-7 space-y-5">

                <!-- Блок 1: Геометрия винта -->
                <section class="bg-cockpit-900/90 border border-cockpit-700/80 rounded-2xl p-5 shadow-xl">
                    <div class="flex flex-wrap items-center justify-between gap-2 pb-4 mb-4 border-b border-cockpit-700/60">
                        <div class="flex items-center gap-2">
                            <span class="w-2 h-2 rounded-full bg-sky-400"></span>
                            <h2 class="text-sm font-semibold uppercase tracking-wider text-slate-200">1. Геометрия воздушного винта</h2>
                        </div>

                        <!-- Переключатель Дюймы / Миллиметры -->
                        <div class="inline-flex rounded-xl bg-cockpit-950 p-1 border border-cockpit-700">
                            <button id="unit-in" onclick="setUnit('in')" class="px-3 py-1 text-xs font-semibold rounded-lg bg-sky-500 text-white shadow transition">
                                Дюймы (in)
                            </button>
                            <button id="unit-mm" onclick="setUnit('mm')" class="px-3 py-1 text-xs font-semibold rounded-lg text-slate-400 hover:text-white transition">
                                Миллиметры (mm)
                            </button>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                        <!-- Диаметр -->
                        <div class="bg-cockpit-950/60 p-3.5 rounded-xl border border-cockpit-700/50">
                            <div class="flex justify-between items-center mb-1.5">
                                <label for="dia-input" class="text-xs font-medium text-slate-300">Диаметр винта (D)</label>
                                <span id="dia-alt" class="text-xs font-mono text-slate-400">863.6 мм</span>
                            </div>
                            <div class="flex items-center gap-2">
                                <input type="number" id="dia-input" step="0.1" min="0.5" max="5000" value="34" oninput="onGeoInput()"
                                    class="w-full bg-cockpit-900 border border-cockpit-700 rounded-lg px-3 py-2 text-lg font-mono font-bold text-white focus:outline-none focus:border-sky-500">
                                <span class="unit-label text-sm font-mono font-semibold text-sky-400 w-8">in</span>
                            </div>
                        </div>

                        <!-- Шаг -->
                        <div class="bg-cockpit-950/60 p-3.5 rounded-xl border border-cockpit-700/50">
                            <div class="flex justify-between items-center mb-1.5">
                                <label for="pitch-input" class="text-xs font-medium text-slate-300">Геометрический шаг (P)</label>
                                <span id="pitch-alt" class="text-xs font-mono text-slate-400">482.6 мм</span>
                            </div>
                            <div class="flex items-center gap-2">
                                <input type="number" id="pitch-input" step="0.1" min="0.2" max="5000" value="19" oninput="onGeoInput()"
                                    class="w-full bg-cockpit-900 border border-cockpit-700 rounded-lg px-3 py-2 text-lg font-mono font-bold text-white focus:outline-none focus:border-sky-500">
                                <span class="unit-label text-sm font-mono font-semibold text-sky-400 w-8">in</span>
                            </div>
                        </div>
                    </div>

                    <!-- Количество лопастей и P/D -->
                    <div class="mt-5 grid grid-cols-1 sm:grid-cols-2 gap-5 items-center">
                        <div>
                            <label class="block text-xs font-medium text-slate-300 mb-2">Количество лопастей</label>
                            <div class="grid grid-cols-3 gap-2">
                                <button id="blade-2" onclick="setBlades(2)" class="py-2.5 px-3 rounded-xl font-mono text-sm font-bold border border-cockpit-700 bg-cockpit-800 text-slate-300 hover:border-sky-500/50 transition">
                                    2 лопасти
                                </button>
                                <button id="blade-3" onclick="setBlades(3)" class="py-2.5 px-3 rounded-xl font-mono text-sm font-bold border border-sky-500 bg-sky-500/20 text-sky-300 shadow-sm transition">
                                    3 лопасти
                                </button>
                                <button id="blade-4" onclick="setBlades(4)" class="py-2.5 px-3 rounded-xl font-mono text-sm font-bold border border-cockpit-700 bg-cockpit-800 text-slate-300 hover:border-sky-500/50 transition">
                                    4 лопасти
                                </button>
                            </div>
                        </div>

                        <!-- Отношение Шаг/Диаметр (P/D) -->
                        <div class="bg-cockpit-950/60 p-3.5 rounded-xl border border-cockpit-700/50">
                            <div class="flex justify-between items-center">
                                <span class="text-xs text-slate-400">Отношение Шаг / Диаметр (P/D):</span>
                                <span id="pd-ratio" class="font-mono text-sm font-bold text-sky-400">0.56</span>
                            </div>
                            <p id="pd-desc" class="text-[11px] text-slate-400 mt-1">Универсальный винт (баланс тяги и скорости)</p>
                        </div>
                    </div>
                </section>

                <!-- Блок 2: Силовая установка (Обороты / KV) -->
                <section class="bg-cockpit-900/90 border border-cockpit-700/80 rounded-2xl p-5 shadow-xl">
                    <div class="flex flex-wrap items-center justify-between gap-2 pb-4 mb-4 border-b border-cockpit-700/60">
                        <div class="flex items-center gap-2">
                            <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
                            <h2 class="text-sm font-semibold uppercase tracking-wider text-slate-200">2. Обороты и силовая установка</h2>
                        </div>

                        <!-- Режим ввода оборотов -->
                        <div class="inline-flex rounded-xl bg-cockpit-950 p-1 border border-cockpit-700">
                            <button id="mode-rpm" onclick="setRpmMode('direct')" class="px-3 py-1 text-xs font-semibold rounded-lg bg-emerald-600 text-white shadow transition">
                                Прямой RPM
                            </button>
                            <button id="mode-kv" onclick="setRpmMode('kv')" class="px-3 py-1 text-xs font-semibold rounded-lg text-slate-400 hover:text-white transition">
                                Расчет по KV и В
                            </button>
                        </div>
                    </div>

                    <!-- Панель прямого ввода RPM -->
                    <div id="panel-direct-rpm" class="space-y-4">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                            <div>
                                <label for="rpm-input" class="text-xs font-medium text-slate-300">Рабочие обороты винта (RPM)</label>
                                <p class="text-[11px] text-slate-400">Реальные обороты под нагрузкой в полете</p>
                            </div>
                            <div class="flex items-center gap-2">
                                <input type="number" id="rpm-input" step="50" min="100" max="100000" value="5100" oninput="syncRpmFromInput()"
                                    class="w-36 bg-cockpit-950 border border-cockpit-700 rounded-lg px-3 py-2 text-lg font-mono font-bold text-emerald-400 focus:outline-none focus:border-emerald-500">
                                <span class="text-xs font-mono text-slate-400">об/мин</span>
                            </div>
                        </div>
                        <input type="range" id="rpm-slider" min="500" max="45000" step="50" value="5100" oninput="syncRpmFromSlider()" class="w-full">
                    </div>

                    <!-- Панель расчета через KV -->
                    <div id="panel-kv-rpm" class="hidden space-y-4">
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                            <div class="bg-cockpit-950/60 p-3 rounded-xl border border-cockpit-700/50">
                                <label class="block text-xs text-slate-400 mb-1">KV мотора (об/В)</label>
                                <input type="number" id="kv-input" value="140" min="10" max="15000" step="5" oninput="calculate()"
                                    class="w-full bg-cockpit-900 border border-cockpit-700 rounded-lg px-2.5 py-1.5 font-mono font-bold text-white">
                            </div>
                            <div class="bg-cockpit-950/60 p-3 rounded-xl border border-cockpit-700/50">
                                <label class="block text-xs text-slate-400 mb-1">Напряжение (Вольт)</label>
                                <input type="number" id="volt-input" value="44.4" min="3" max="120" step="0.1" oninput="calculate()"
                                    class="w-full bg-cockpit-900 border border-cockpit-700 rounded-lg px-2.5 py-1.5 font-mono font-bold text-white">
                                <div class="flex gap-1 mt-1.5">
                                    <button onclick="setVolts(14.8)" class="text-[10px] px-1.5 py-0.5 rounded bg-cockpit-800 hover:bg-cockpit-700 text-slate-300 font-mono">4S</button>
                                    <button onclick="setVolts(22.2)" class="text-[10px] px-1.5 py-0.5 rounded bg-cockpit-800 hover:bg-cockpit-700 text-slate-300 font-mono">6S</button>
                                    <button onclick="setVolts(44.4)" class="text-[10px] px-1.5 py-0.5 rounded bg-cockpit-800 hover:bg-cockpit-700 text-slate-300 font-mono">12S</button>
                                </div>
                            </div>
                            <div class="bg-cockpit-950/60 p-3 rounded-xl border border-cockpit-700/50">
                                <label class="block text-xs text-slate-400 mb-1">Нагрузка (просадка)</label>
                                <div class="flex items-center justify-between">
                                    <span id="load-factor-val" class="font-mono font-bold text-emerald-400 text-base">82%</span>
                                    <span id="calc-rpm-preview" class="font-mono text-xs text-slate-300">5097 RPM</span>
                                </div>
                                <input type="range" id="load-factor" min="70" max="96" value="82" oninput="calculate()" class="w-full mt-2">
                            </div>
                        </div>
                    </div>

                    <!-- Настройка проскальзывания и напряжения для расчета тока -->
                    <div class="mt-5 pt-4 border-t border-cockpit-700/60 grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div class="bg-cockpit-950/60 p-3.5 rounded-xl border border-cockpit-700/50">
                            <div class="flex justify-between items-center mb-1">
                                <label class="text-xs font-medium text-slate-300" title="Разница между теоретической скоростью шага и реальной скоростью самолета из-за лобового сопротивления">
                                    Проскальзывание винта (Slip)
                                </label>
                                <span id="slip-val" class="font-mono text-xs font-bold text-amber-400">15%</span>
                            </div>
                            <input type="range" id="slip-slider" min="5" max="40" value="15" oninput="calculate()" class="w-full">
                            <p class="text-[11px] text-slate-400 mt-1">10–15% для обтекаемых самолетов, 20–30% для бипланов и коптеров</p>
                        </div>

                        <div class="bg-cockpit-950/60 p-3.5 rounded-xl border border-cockpit-700/50">
                            <div class="flex justify-between items-center mb-1">
                                <label for="sys-volt" class="text-xs font-medium text-slate-300">Напряжение бортсети (для тока)</label>
                                <span class="text-xs font-mono text-slate-400">Вольт</span>
                            </div>
                            <div class="flex items-center gap-2 mt-1.5">
                                <input type="number" id="sys-volt" value="44.4" step="0.1" min="1" max="400" oninput="calculate()"
                                    class="w-full bg-cockpit-900 border border-cockpit-700 rounded-lg px-3 py-1.5 text-sm font-mono font-bold text-white">
                                <span class="text-xs font-mono text-slate-400">V</span>
                            </div>
                        </div>
                    </div>
                </section>

                <!-- Блок 3: Атмосферные условия -->
                <section class="bg-cockpit-900/90 border border-cockpit-700/80 rounded-2xl p-5 shadow-xl">
                    <div class="flex items-center justify-between pb-3 mb-4 border-b border-cockpit-700/60">
                        <div class="flex items-center gap-2">
                            <span class="w-2 h-2 rounded-full bg-indigo-400"></span>
                            <h2 class="text-sm font-semibold uppercase tracking-wider text-slate-200">3. Атмосфера и плотность воздуха</h2>
                        </div>
                        <div class="text-xs font-mono px-2.5 py-1 rounded-lg bg-indigo-500/15 border border-indigo-500/30 text-indigo-300">
                            ρ = <span id="air-density-val" class="font-bold">1.225</span> кг/м³
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <div class="flex justify-between text-xs mb-1">
                                <span class="text-slate-300">Температура воздуха</span>
                                <span id="temp-val" class="font-mono font-bold text-white">+15 °C</span>
                            </div>
                            <input type="range" id="temp-slider" min="-30" max="45" value="15" oninput="calculate()" class="w-full">
                        </div>
                        <div>
                            <div class="flex justify-between text-xs mb-1">
                                <span class="text-slate-300">Высота над уровнем моря</span>
                                <span id="alt-val" class="font-mono font-bold text-white">0 м</span>
                            </div>
                            <input type="range" id="alt-slider" min="0" max="5000" step="100" value="0" oninput="calculate()" class="w-full">
                        </div>
                    </div>
                </section>

            </div>

            <!-- ПРАВАЯ КОЛОНКА: Приборная панель результатов и визуализация (5 колонок) -->
            <div class="lg:col-span-5 space-y-5">

                <!-- Визуализатор винта -->
                <div class="bg-cockpit-900/90 border border-cockpit-700/80 rounded-2xl p-5 shadow-xl relative overflow-hidden">
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Проекция и угол атаки</span>
                        <span id="blade-angle-badge" class="text-xs font-mono text-sky-400 bg-sky-500/10 px-2 py-0.5 rounded border border-sky-500/30">
                            Угол на 75% R: 13.4°
                        </span>
                    </div>

                    <div class="flex items-center justify-center py-2">
                        <canvas id="prop-canvas" class="w-full max-w-[260px] h-[200px]"></canvas>
                    </div>

                    <!-- Предупреждение о сверхзвуке на кончике лопасти -->
                    <div id="mach-warning" class="hidden mt-2 p-3 rounded-xl bg-red-500/15 border border-red-500/40 text-red-200 text-xs flex items-start gap-2.5">
                        <span class="text-base leading-none">⚠️</span>
                        <div>
                            <strong class="font-semibold text-red-300">Волновой кризис на законцовках!</strong>
                            <p class="mt-0.5 text-red-200/90">Скорость кончика лопасти превышает 0.85 Маха. Резко падает КПД, растет шум и нагрузка на вал.</p>
                        </div>
                    </div>
                </div>

                <!-- Главные показатели скорости (то, что нужно для симулятора) -->
                <div class="bg-gradient-to-br from-cockpit-900 to-cockpit-800 border border-sky-500/40 rounded-2xl p-5 shadow-xl">
                    <h3 class="text-xs font-semibold uppercase tracking-wider text-sky-400 mb-3 flex items-center gap-2">
                        <span>Скоростные характеристики</span>
                    </h3>

                    <div class="grid grid-cols-2 gap-3">
                        <!-- Реальная крейсерская / максимальная скорость в горизонте -->
                        <div class="col-span-2 bg-cockpit-950/80 p-4 rounded-xl border border-sky-500/30">
                            <div class="flex justify-between items-baseline">
                                <span class="text-xs text-slate-300 font-medium">Расчетная скорость полета (с учетом Slip)</span>
                                <span id="real-speed-ms" class="text-xs font-mono text-slate-400">41.8 м/с</span>
                            </div>
                            <div class="mt-1 flex items-baseline gap-3">
                                <span id="real-speed-kmh" class="text-3xl sm:text-4xl font-mono font-bold text-white tracking-tight">150.6</span>
                                <span class="text-sm font-mono font-semibold text-sky-400">км/ч</span>
                                <span id="real-speed-knots" class="text-xs font-mono text-slate-400 ml-auto">81.3 узл.</span>
                            </div>
                        </div>

                        <!-- Теоретическая скорость по шагу -->
                        <div class="bg-cockpit-950/60 p-3.5 rounded-xl border border-cockpit-700/60">
                            <span class="block text-[11px] text-slate-400">Скорость потока (Pitch Speed)</span>
                            <div class="mt-1 flex items-baseline gap-1.5">
                                <span id="pitch-speed-kmh" class="text-xl font-mono font-bold text-slate-200">177.2</span>
                                <span class="text-xs font-mono text-slate-400">км/ч</span>
                            </div>
                            <span id="pitch-speed-ms" class="text-[11px] font-mono text-slate-500">49.2 м/с</span>
                        </div>

                        <!-- Скорость кончика лопасти -->
                        <div class="bg-cockpit-950/60 p-3.5 rounded-xl border border-cockpit-700/60">
                            <span class="block text-[11px] text-slate-400">Скорость законцовки (Tip)</span>
                            <div class="mt-1 flex items-baseline gap-1.5">
                                <span id="tip-speed-ms" class="text-xl font-mono font-bold text-slate-200">230.5</span>
                                <span class="text-xs font-mono text-slate-400">м/с</span>
                            </div>
                            <span id="tip-mach" class="text-[11px] font-mono text-emerald-400">0.68 Mach (Норма)</span>
                        </div>
                    </div>
                </div>

                <!-- Статическая тяга и мощность -->
                <div class="bg-cockpit-900/90 border border-cockpit-700/80 rounded-2xl p-5 shadow-xl space-y-4">
                    <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-400">Тяга и энергетика (в статике)</h3>

                    <div class="grid grid-cols-2 gap-3">
                        <!-- Статическая тяга -->
                        <div class="bg-cockpit-950/70 p-3.5 rounded-xl border border-cockpit-700/60">
                            <span class="block text-xs text-slate-400">Статическая тяга</span>
                            <div class="mt-1 flex items-baseline gap-1.5">
                                <span id="thrust-kg" class="text-2xl font-mono font-bold text-emerald-400">48.5</span>
                                <span class="text-xs font-mono text-slate-300">кг</span>
                            </div>
                            <div class="mt-1 flex justify-between text-[11px] font-mono text-slate-400">
                                <span id="thrust-g">48 500 г</span>
                                <span id="thrust-n">476 Н</span>
                            </div>
                        </div>

                        <!-- Потребляемая мощность -->
                        <div class="bg-cockpit-950/70 p-3.5 rounded-xl border border-cockpit-700/60">
                            <span class="block text-xs text-slate-400">Мощность на валу</span>
                            <div class="mt-1 flex items-baseline gap-1.5">
                                <span id="power-w" class="text-2xl font-mono font-bold text-amber-400">14.2</span>
                                <span id="power-unit" class="text-xs font-mono text-slate-300">кВт</span>
                            </div>
                            <div class="mt-1 flex justify-between text-[11px] font-mono text-slate-400">
                                <span id="power-hp">19.3 л.с.</span>
                                <span id="current-a" class="text-sky-400">~320 А</span>
                            </div>
                        </div>
                    </div>

                    <!-- Удельная эффективность -->
                    <div class="bg-cockpit-950/40 px-3.5 py-2.5 rounded-xl border border-cockpit-700/40 flex items-center justify-between text-xs">
                        <span class="text-slate-400">Удельная тяга (КПД винта в статике):</span>
                        <span id="efficiency-gw" class="font-mono font-semibold text-slate-200">3.41 г/Вт</span>
                    </div>
                </div>

            </div>
        </div>
    </main>

    <script>
        // Состояние приложения
        const state = {
            unit: 'in',          // 'in' или 'mm'
            diaIn: 34,           // Всегда храним эталон в дюймах для точности при переключении
            pitchIn: 19,
            blades: 3,           // 2, 3 или 4
            rpmMode: 'direct',   // 'direct' или 'kv'
            rpm: 5100,
            animAngle: 0
        };

        // Инициализация при загрузке
        window.addEventListener('DOMContentLoaded', () => {
            updateGeoInputsDisplay();
            calculate();
            requestAnimationFrame(animatePropeller);
        });

        // Переключение единиц измерения (дюймы <-> миллиметры)
        function setUnit(newUnit) {
            if (state.unit === newUnit) return;
            state.unit = newUnit;

            const btnIn = document.getElementById('unit-in');
            const btnMm = document.getElementById('unit-mm');
            const labels = document.querySelectorAll('.unit-label');

            if (newUnit === 'in') {
                btnIn.className = 'px-3 py-1 text-xs font-semibold rounded-lg bg-sky-500 text-white shadow transition';
                btnMm.className = 'px-3 py-1 text-xs font-semibold rounded-lg text-slate-400 hover:text-white transition';
                labels.forEach(el => el.textContent = 'in');
            } else {
                btnMm.className = 'px-3 py-1 text-xs font-semibold rounded-lg bg-sky-500 text-white shadow transition';
                btnIn.className = 'px-3 py-1 text-xs font-semibold rounded-lg text-slate-400 hover:text-white transition';
                labels.forEach(el => el.textContent = 'mm');
            }

            updateGeoInputsDisplay();
        }

        // Обновление значений в полях ввода при смене единиц измерения
        function updateGeoInputsDisplay() {
            const diaInput = document.getElementById('dia-input');
            const pitchInput = document.getElementById('pitch-input');

            if (state.unit === 'in') {
                diaInput.value = Number(state.diaIn.toFixed(2));
                diaInput.step = "0.1";
                pitchInput.value = Number(state.pitchIn.toFixed(2));
                pitchInput.step = "0.1";
            } else {
                diaInput.value = Math.round(state.diaIn * 25.4 * 10) / 10;
                diaInput.step = "1";
                pitchInput.value = Math.round(state.pitchIn * 25.4 * 10) / 10;
                pitchInput.step = "1";
            }
            updateAltGeoLabels();
        }

        // Обновление подсказок альтернативных единиц измерения
        function updateAltGeoLabels() {
            const diaAlt = document.getElementById('dia-alt');
            const pitchAlt = document.getElementById('pitch-alt');

            if (state.unit === 'in') {
                diaAlt.textContent = `${(state.diaIn * 25.4).toFixed(1)} мм`;
                pitchAlt.textContent = `${(state.pitchIn * 25.4).toFixed(1)} мм`;
            } else {
                diaAlt.textContent = `${state.diaIn.toFixed(2)} дюйм`;
                pitchAlt.textContent = `${state.pitchIn.toFixed(2)} дюйм`;
            }
        }

        // Обработка ручного ввода диаметра или шага
        function onGeoInput() {
            const rawDia = parseFloat(document.getElementById('dia-input').value) || 0;
            const rawPitch = parseFloat(document.getElementById('pitch-input').value) || 0;

            if (state.unit === 'in') {
                state.diaIn = Math.max(0.1, rawDia);
                state.pitchIn = Math.max(0.1, rawPitch);
            } else {
                state.diaIn = Math.max(0.1, rawDia / 25.4);
                state.pitchIn = Math.max(0.1, rawPitch / 25.4);
            }

            updateAltGeoLabels();
            calculate();
        }

        // Выбор количества лопастей
        function setBlades(count) {
            state.blades = count;
            [2, 3, 4].forEach(n => {
                const btn = document.getElementById(`blade-${n}`);
                if (n === count) {
                    btn.className = 'py-2.5 px-3 rounded-xl font-mono text-sm font-bold border border-sky-500 bg-sky-500/20 text-sky-300 shadow-sm transition';
                } else {
                    btn.className = 'py-2.5 px-3 rounded-xl font-mono text-sm font-bold border border-cockpit-700 bg-cockpit-800 text-slate-300 hover:border-sky-500/50 transition';
                }
            });
            calculate();
        }

        // Переключение режима ввода RPM / KV
        function setRpmMode(mode) {
            state.rpmMode = mode;
            const btnRpm = document.getElementById('mode-rpm');
            const btnKv = document.getElementById('mode-kv');
            const panelRpm = document.getElementById('panel-direct-rpm');
            const panelKv = document.getElementById('panel-kv-rpm');

            if (mode === 'direct') {
                btnRpm.className = 'px-3 py-1 text-xs font-semibold rounded-lg bg-emerald-600 text-white shadow transition';
                btnKv.className = 'px-3 py-1 text-xs font-semibold rounded-lg text-slate-400 hover:text-white transition';
                panelRpm.classList.remove('hidden');
                panelKv.classList.add('hidden');
            } else {
                btnKv.className = 'px-3 py-1 text-xs font-semibold rounded-lg bg-emerald-600 text-white shadow transition';
                btnRpm.className = 'px-3 py-1 text-xs font-semibold rounded-lg text-slate-400 hover:text-white transition';
                panelKv.classList.remove('hidden');
                panelRpm.classList.add('hidden');
            }
            calculate();
        }

        function syncRpmFromInput() {
            const val = parseFloat(document.getElementById('rpm-input').value) || 0;
            state.rpm = Math.max(0, val);
            document.getElementById('rpm-slider').value = Math.min(45000, state.rpm);
            calculate();
        }

        function syncRpmFromSlider() {
            const val = parseFloat(document.getElementById('rpm-slider').value) || 0;
            state.rpm = val;
            document.getElementById('rpm-input').value = val;
            calculate();
        }

        function setVolts(v) {
            document.getElementById('volt-input').value = v;
            document.getElementById('sys-volt').value = v;
            calculate();
        }

        // Применение пресетов
        function applyPreset(key) {
            if (key === 'sim34') {
                state.diaIn = 34;
                state.pitchIn = 21; // Даст ~180 км/ч на 5300 RPM при 15% slip
                setBlades(3);
                setRpmMode('direct');
                state.rpm = 5300;
                document.getElementById('rpm-input').value = 5300;
                document.getElementById('rpm-slider').value = 5300;
                document.getElementById('slip-slider').value = 15;
                document.getElementById('sys-volt').value = 44.4;
            } else if (key === 'warbird') {
                state.diaIn = 42;
                state.pitchIn = 28;
                setBlades(4);
                setRpmMode('direct');
                state.rpm = 4200;
                document.getElementById('rpm-input').value = 4200;
                document.getElementById('rpm-slider').value = 4200;
                document.getElementById('slip-slider').value = 14;
                document.getElementById('sys-volt').value = 48.0;
            } else if (key === 'fpv7') {
                state.diaIn = 7.0;
                state.pitchIn = 4.0;
                setBlades(3);
                setRpmMode('kv');
                document.getElementById('kv-input').value = 1300;
                document.getElementById('volt-input').value = 22.2;
                document.getElementById('sys-volt').value = 22.2;
                document.getElementById('load-factor').value = 80;
                document.getElementById('slip-slider').value = 25;
            } else if (key === 'fpv35') {
                state.diaIn = 3.5;
                state.pitchIn = 2.0;
                setBlades(3);
                setRpmMode('kv');
                document.getElementById('kv-input').value = 3600;
                document.getElementById('volt-input').value = 14.8;
                document.getElementById('sys-volt').value = 14.8;
                document.getElementById('load-factor').value = 82;
                document.getElementById('slip-slider').value = 25;
            }
            updateGeoInputsDisplay();
            calculate();
        }

        // Основной аэродинамический расчет
        function calculate() {
            // 1. Определение RPM
            let rpm = state.rpm;
            if (state.rpmMode === 'kv') {
                const kv = parseFloat(document.getElementById('kv-input').value) || 0;
                const volts = parseFloat(document.getElementById('volt-input').value) || 0;
                const load = (parseFloat(document.getElementById('load-factor').value) || 85) / 100;
                rpm = Math.round(kv * volts * load);
                state.rpm = rpm;
                document.getElementById('load-factor-val').textContent = `${Math.round(load * 100)}%`;
                document.getElementById('calc-rpm-preview').textContent = `${rpm.toLocaleString('ru-RU')} RPM`;
                document.getElementById('sys-volt').value = volts;
            }

            // 2. Атмосфера (Барометрическая формула + уравнение состояния идеального газа)
            const tempC = parseFloat(document.getElementById('temp-slider').value) || 15;
            const altM = parseFloat(document.getElementById('alt-slider').value) || 0;
            document.getElementById('temp-val').textContent = `${tempC > 0 ? '+' : ''}${tempC} °C`;
            document.getElementById('alt-val').textContent = `${altM} м`;

            const tempK = tempC + 273.15;
            // Давление на высоте (Па)
            const pressurePa = 101325 * Math.pow(1 - (0.0065 * altM) / 288.15, 5.25588);
            // Плотность воздуха (кг/м^3), R = 287.058
            const rho = pressurePa / (287.058 * tempK);
            document.getElementById('air-density-val').textContent = rho.toFixed(3);

            // Скорость звука в воздухе (м/с)
            const speedOfSound = 20.05 * Math.sqrt(tempK);

            // 3. Геометрические параметры в метрах
            const diaM = state.diaIn * 0.0254;
            const pitchM = state.pitchIn * 0.0254;
            const pdRatio = state.diaIn > 0 ? (state.pitchIn / state.diaIn) : 0;

            document.getElementById('pd-ratio').textContent = pdRatio.toFixed(2);
            let pdText = "Универсальный винт (баланс тяги и скорости)";
            if (pdRatio < 0.45) pdText = "Тяговый винт (высокая статическая тяга, малая скорость)";
            else if (pdRatio > 0.72) pdText = "Скоростной винт (высокая скорость, риск срыва потока в статике)";
            document.getElementById('pd-desc').textContent = pdText;

            // Угол установки лопасти на 75% радиуса: theta = atan(P / (0.75 * pi * D))
            const bladeAngleDeg = Math.atan(pitchM / (0.75 * Math.PI * diaM)) * (180 / Math.PI);
            document.getElementById('blade-angle-badge').textContent = `Угол на 75% R: ${isNaN(bladeAngleDeg) ? 0 : bladeAngleDeg.toFixed(1)}°`;

            // 4. Скорости
            const rps = rpm / 60; // оборотов в секунду

            // Теоретическая скорость потока по шагу (Pitch Speed)
            const pitchSpeedMs = rps * pitchM;
            const pitchSpeedKmh = pitchSpeedMs * 3.6;

            // Реальная скорость полета с учетом проскальзывания (Slip)
            const slipPercent = parseFloat(document.getElementById('slip-slider').value) || 15;
            document.getElementById('slip-val').textContent = `${slipPercent}%`;
            const realSpeedMs = pitchSpeedMs * (1 - slipPercent / 100);
            const realSpeedKmh = realSpeedMs * 3.6;
            const realSpeedKnots = realSpeedKmh / 1.852;

            // Линейная скорость законцовки лопасти (Tip Speed)
            const tipSpeedMs = Math.PI * diaM * rps;
            const tipMach = tipSpeedMs / speedOfSound;

            // Вывод скоростей
            document.getElementById('real-speed-kmh').textContent = realSpeedKmh.toFixed(1);
            document.getElementById('real-speed-ms').textContent = `${realSpeedMs.toFixed(1)} м/с`;
            document.getElementById('real-speed-knots').textContent = `${realSpeedKnots.toFixed(1)} узл.`;

            document.getElementById('pitch-speed-kmh').textContent = pitchSpeedKmh.toFixed(1);
            document.getElementById('pitch-speed-ms').textContent = `${pitchSpeedMs.toFixed(1)} м/с`;

            document.getElementById('tip-speed-ms').textContent = tipSpeedMs.toFixed(1);
            const machEl = document.getElementById('tip-mach');
            const warnBox = document.getElementById('mach-warning');

            if (tipMach >= 0.85) {
                machEl.textContent = `${tipMach.toFixed(2)} Mach (КРИТИЧНО)`;
                machEl.className = 'text-[11px] font-mono text-red-400 font-bold';
                warnBox.classList.remove('hidden');
            } else if (tipMach >= 0.72) {
                machEl.textContent = `${tipMach.toFixed(2)} Mach (Высокая)`;
                machEl.className = 'text-[11px] font-mono text-amber-400';
                warnBox.classList.add('hidden');
            } else {
                machEl.textContent = `${tipMach.toFixed(2)} Mach (Норма)`;
                machEl.className = 'text-[11px] font-mono text-emerald-400';
                warnBox.classList.add('hidden');
            }

            // 5. Статическая тяга и мощность (Аэродинамическая модель с поправкой на число лопастей)
            // Площадь ометаемого диска A = pi * (D/2)^2
            const diskArea = Math.PI * Math.pow(diaM / 2, 2);

            // Коэффициент числа лопастей (с учетом индуктивных потерь / интерференции)
            // 2 лопасти = 1.00, 3 лопасти ~ 1.32 по тяге и ~ 1.38 по мощности, 4 лопасти ~ 1.58 по тяге и ~ 1.72 по мощности
            const bladeThrustMult = state.blades === 2 ? 1.0 : (state.blades === 3 ? 1.32 : 1.58);
            const bladePowerMult = state.blades === 2 ? 1.0 : (state.blades === 3 ? 1.39 : 1.74);

            // Эффективный коэффициент тяги Ct (зависит от P/D с ограничением срыва потока при слишком большом шаге)
            const effectivePd = Math.min(pdRatio, 0.85);
            // Формула статической тяги на основе импульсной теории и эмпирических поправок для модельных/легких винтов:
            // F = rho * n^2 * D^4 * Ct
            const ctBase = 0.095 * Math.pow(effectivePd, 0.78) * bladeThrustMult;
            // Поправка на число Маха (падение тяги при приближении к скорости звука)
            const machPenalty = tipMach > 0.8 ? Math.max(0.6, 1 - (tipMach - 0.8) * 1.5) : 1.0;

            const thrustN = rho * Math.pow(rps, 2) * Math.pow(diaM, 4) * ctBase * machPenalty;
            const thrustKg = thrustN / 9.80665;
            const thrustG = thrustKg * 1000;

            // Потребляемая мощность на валу (P = rho * n^3 * D^5 * Cp)
            // Коэффициент мощности Cp растет быстрее при увеличении шага и числа лопастей
            const cpBase = 0.042 * Math.pow(pdRatio, 1.15) * bladePowerMult;
            const machDragPenalty = tipMach > 0.78 ? (1 + Math.pow(tipMach - 0.78, 2) * 8) : 1.0;
            const powerWatts = rho * Math.pow(rps, 3) * Math.pow(diaM, 5) * cpBase * machDragPenalty;
            const powerHp = powerWatts / 735.5;

            // Расчет тока (с учетом ~85% КПД связки регулятор + бесколлекторный мотор)
            const sysVolt = parseFloat(document.getElementById('sys-volt').value) || 12;
            const estimatedCurrent = (powerWatts / 0.85) / sysVolt;

            // Вывод тяги и мощности
            if (thrustKg >= 1) {
                document.getElementById('thrust-kg').textContent = thrustKg.toFixed(2);
                document.getElementById('thrust-kg').nextElementSibling.textContent = 'кг';
            } else {
                document.getElementById('thrust-kg').textContent = Math.round(thrustG);
                document.getElementById('thrust-kg').nextElementSibling.textContent = 'г';
            }
            document.getElementById('thrust-g').textContent = `${Math.round(thrustG).toLocaleString('ru-RU')} г`;
            document.getElementById('thrust-n').textContent = `${thrustN.toFixed(1)} Н`;

            if (powerWatts >= 1000) {
                document.getElementById('power-w').textContent = (powerWatts / 1000).toFixed(2);
                document.getElementById('power-unit').textContent = 'кВт';
            } else {
                document.getElementById('power-w').textContent = Math.round(powerWatts);
                document.getElementById('power-unit').textContent = 'Вт';
            }
            document.getElementById('power-hp').textContent = `${powerHp.toFixed(2)} л.с.`;
            document.getElementById('current-a').textContent = `~${estimatedCurrent.toFixed(1)} А`;

            // Удельная тяга (г/Вт)
            const effGw = powerWatts > 0 ? (thrustG / powerWatts) : 0;
            document.getElementById('efficiency-gw').textContent = `${effGw.toFixed(2)} г/Вт`;
        }

        // Анимация и отрисовка винта на Canvas
        function animatePropeller() {
            const canvas = document.getElementById('prop-canvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');

            // Адаптация под Retina / плотность пикселей
            const dpr = window.devicePixelRatio || 1;
            const rect = canvas.getBoundingClientRect();
            if (canvas.width !== rect.width * dpr || canvas.height !== rect.height * dpr) {
                canvas.width = rect.width * dpr;
                canvas.height = rect.height * dpr;
            }

            ctx.save();
            ctx.scale(dpr, dpr);
            const w = rect.width;
            const h = rect.height;
            const cx = w / 2;
            const cy = h / 2;

            ctx.clearRect(0, 0, w, h);

            // Ометаемый диск (пунктирный круг)
            const radius = Math.min(w, h) * 0.42;
            ctx.beginPath();
            ctx.arc(cx, cy, radius, 0, Math.PI * 2);
            ctx.strokeStyle = 'rgba(14, 165, 233, 0.25)';
            ctx.setLineDash([4, 4]);
            ctx.lineWidth = 1.5;
            ctx.stroke();
            ctx.setLineDash([]);

            // Кольцо 75% радиуса (расчетное сечение)
            ctx.beginPath();
            ctx.arc(cx, cy, radius * 0.75, 0, Math.PI * 2);
            ctx.strokeStyle = 'rgba(148, 163, 184, 0.12)';
            ctx.lineWidth = 1;
            ctx.stroke();

            // Вращение (визуально замедленное для наглядности)
            const spinSpeed = Math.min(0.08, (state.rpm / 6000) * 0.035);
            state.animAngle += spinSpeed;

            // Ширина лопасти визуально зависит от шага (чем больше шаг, тем шире проекция лопасти)
            const pdRatio = Math.min(1.2, Math.max(0.25, state.pitchIn / state.diaIn));
            const bladeWidth = radius * (0.14 + pdRatio * 0.14);

            // Отрисовка лопастей
            for (let i = 0; i < state.blades; i++) {
                const angle = state.animAngle + (i * (Math.PI * 2) / state.blades);
                ctx.save();
                ctx.translate(cx, cy);
                ctx.rotate(angle);

                // Градиент лопасти
                const grad = ctx.createLinearGradient(0, 0, radius, 0);
                grad.addColorStop(0, '#334155');
                grad.addColorStop(0.75, '#0ea5e9');
                grad.addColorStop(0.95, '#38bdf8');
                grad.addColorStop(1, '#f59e0b'); // Законцовка

                ctx.beginPath();
                ctx.moveTo(8, -bladeWidth * 0.25);
                ctx.quadraticCurveTo(radius * 0.55, -bladeWidth * 0.65, radius, -bladeWidth * 0.15);
                ctx.arc(radius - bladeWidth * 0.1, 0, bladeWidth * 0.16, -Math.PI / 2, Math.PI / 2);
                ctx.quadraticCurveTo(radius * 0.55, bladeWidth * 0.45, 8, bladeWidth * 0.25);
                ctx.closePath();

                ctx.fillStyle = grad;
                ctx.fill();
                ctx.strokeStyle = 'rgba(224, 242, 254, 0.4)';
                ctx.lineWidth = 1;
                ctx.stroke();

                ctx.restore();
            }

            // Кок винта (ступица)
            ctx.beginPath();
            ctx.arc(cx, cy, 13, 0, Math.PI * 2);
            ctx.fillStyle = '#0f172a';
            ctx.fill();
            ctx.lineWidth = 2.5;
            ctx.strokeStyle = '#38bdf8';
            ctx.stroke();

            ctx.beginPath();
            ctx.arc(cx, cy, 4, 0, Math.PI * 2);
            ctx.fillStyle = '#38bdf8';
            ctx.fill();

            ctx.restore();
            requestAnimationFrame(animatePropeller);
        }
    </script>
</body>
</html>
```
