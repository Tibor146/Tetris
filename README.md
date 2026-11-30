<!DOCTYPE html>
<html lang="nl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tetris Browser Extensie</title>
    <!-- Tailwind CSS voor responsieve styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome voor game-iconen -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <!-- Google Fonts: Inter & Press Start 2P voor arcade stijl -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&family=Press+Start+2P&display=swap" rel="stylesheet">
    <!-- Eigen CSS-bestand -->
    <link rel="stylesheet" href="styles.css">
</head>
<body class="min-h-screen flex items-center justify-center p-2 sm:p-4 bg-gradient-to-br from-slate-950 via-slate-900 to-indigo-950">

    <!-- Hoofdcontainer geoptimaliseerd voor Browser Extensie Popup -->
    <div class="w-full max-w-[390px] bg-slate-900/95 border border-slate-800 rounded-2xl shadow-2xl shadow-cyan-950/40 p-3 sm:p-4 flex flex-col gap-3">

        <!-- Bovenste Balk: Titel & Actieknoppen -->
        <header class="flex items-center justify-between border-b border-slate-800 pb-2.5">
            <div class="flex items-center gap-2">
                <div class="w-7 h-7 rounded-lg bg-gradient-to-tr from-cyan-500 to-purple-600 flex items-center justify-center shadow-md shadow-cyan-500/20">
                    <i class="fa-solid fa-cubes text-xs text-white"></i>
                </div>
                <h1 class="font-arcade text-xs tracking-wider bg-gradient-to-r from-cyan-400 to-purple-400 bg-clip-text text-transparent">TETRIS</h1>
            </div>

            <div class="flex items-center gap-1.5">
                <!-- Geluid aan/uit knop -->
                <button id="soundBtn" title="Geluid aan/uit" class="w-8 h-8 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 flex items-center justify-center text-slate-300 transition-colors">
                    <i id="soundIcon" class="fa-solid fa-volume-high text-xs"></i>
                </button>
                <!-- Pauze knop -->
                <button id="pauseBtn" title="Pauzeren (P)" class="w-8 h-8 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 flex items-center justify-center text-slate-300 transition-colors">
                    <i id="pauseIcon" class="fa-solid fa-pause text-xs"></i>
                </button>
                <!-- Extensie Installatie Uitleg knop -->
                <button id="extInfoBtn" title="Browser Extensie Manifest" class="w-8 h-8 rounded-xl bg-indigo-600/20 hover:bg-indigo-600/40 border border-indigo-500/40 flex items-center justify-center text-indigo-300 transition-colors">
                    <i class="fa-solid fa-puzzle-piece text-xs"></i>
                </button>
            </div>
        </header>

        <!-- Midden Sectie: Speelveld Links + Zijpaneel Rechts -->
        <main class="flex gap-3 items-stretch justify-center">

            <!-- Speelveld Wrapper -->
            <div class="relative rounded-xl overflow-hidden border-2 border-slate-800 bg-[#090d16] shadow-inner flex-shrink-0">
                <!-- Canvas voor het speelveld (10 kolommen x 20 rijen) -->
                <canvas id="tetrisCanvas" width="210" height="420"></canvas>

                <!-- Start Menu Overlay -->
                <div id="startOverlay" class="absolute inset-0 bg-slate-950/95 backdrop-blur-md flex flex-col items-center justify-between p-3.5 text-center z-20">
                    <div class="w-full pt-1">
                        <div class="inline-flex items-center justify-center w-10 h-10 rounded-2xl bg-gradient-to-br from-cyan-500/20 to-purple-500/20 border border-cyan-400/30 mb-1.5 shadow-lg shadow-cyan-500/10">
                            <i class="fa-solid fa-cubes-stacked text-lg text-cyan-400"></i>
                        </div>
                        <h2 class="font-arcade text-sm tracking-wider bg-gradient-to-r from-cyan-400 via-blue-400 to-purple-500 bg-clip-text text-transparent">TETRIS</h2>
                        <p class="text-[11px] text-slate-400 mt-1">Highscore: <span id="menuHighScore" class="font-bold text-amber-400">0</span></p>
                    </div>

                    <!-- Snelheid / Startlevel Keuze -->
                    <div class="w-full space-y-1.5">
                        <div class="flex items-center justify-between">
                            <label class="block text-[10px] font-semibold uppercase tracking-wider text-slate-400">Startsnelheid</label>
                            <span id="speedPreviewText" class="text-[10px] font-bold text-cyan-400">Level 1 (1.0x)</span>
                        </div>
                        <div class="grid grid-cols-3 gap-1" id="difficultySelector">
                            <button type="button" data-level="1" data-speed="1000" data-label="Level 1 (1.0x)" class="diff-btn py-1.5 px-1 rounded-lg text-[10px] font-semibold border border-cyan-400 bg-cyan-500/20 text-cyan-300 transition-all cursor-pointer">
                                Normaal
                            </button>
                            <button type="button" data-level="5" data-speed="450" data-label="Level 5 (2.2x)" class="diff-btn py-1.5 px-1 rounded-lg text-[10px] font-semibold border border-slate-700 bg-slate-800/80 text-slate-400 hover:text-slate-200 transition-all cursor-pointer">
                                Snel
                            </button>
                            <button type="button" data-level="9" data-speed="180" data-label="Level 9 (5.5x)" class="diff-btn py-1.5 px-1 rounded-lg text-[10px] font-semibold border border-slate-700 bg-slate-800/80 text-slate-400 hover:text-slate-200 transition-all cursor-pointer">
                                Expert
                            </button>
                        </div>
                    </div>

                    <!-- Beknopte Besturingsgids -->
                    <div class="w-full bg-slate-900/90 border border-slate-800 rounded-xl p-2 text-[10px] text-slate-400 space-y-1 text-left">
                        <div class="flex justify-between"><span>Bewegen / Draaien</span><span class="text-slate-200 font-medium">Pijltjes</span></div>
                        <div class="flex justify-between"><span>Direct vallen</span><span class="text-slate-200 font-medium">Spatie</span></div>
                        <div class="flex justify-between"><span>Vorm bewaren</span><span class="text-slate-200 font-medium">C / Shift</span></div>
                    </div>

                    <!-- Start Knop -->
                    <button type="button" id="startMenuBtn" class="w-full py-2.5 bg-gradient-to-r from-cyan-500 to-blue-600 hover:from-cyan-400 hover:to-blue-500 text-slate-950 font-bold rounded-xl text-xs uppercase tracking-wider shadow-lg shadow-cyan-500/25 transition-all active:scale-95 flex items-center justify-center gap-2 cursor-pointer">
                        <i class="fa-solid fa-play"></i> Start Spel
                    </button>
                </div>

                <!-- Pauze Overlay -->
                <div id="pauseOverlay" class="hidden absolute inset-0 bg-slate-950/85 backdrop-blur-sm flex flex-col items-center justify-center p-4 text-center z-10">
                    <i class="fa-solid fa-pause text-2xl text-cyan-400 mb-2"></i>
                    <h2 class="font-arcade text-xs text-white mb-2">GEPAUZEERD</h2>
                    <p class="text-[11px] text-slate-400 mb-4">Druk op P om door te gaan</p>
                    <div class="flex flex-col gap-2 w-full px-2">
                        <button id="resumeBtn" class="w-full py-2 bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-bold rounded-xl text-xs uppercase tracking-wider shadow-lg shadow-cyan-500/20 transition-all">
                            Hervatten
                        </button>
                        <button id="backToMenuBtn" class="w-full py-2 bg-slate-800 hover:bg-slate-700 text-slate-300 font-semibold rounded-xl text-xs uppercase tracking-wider border border-slate-700 transition-all">
                            Startmenu
                        </button>
                    </div>
                </div>

                <!-- Game Over Overlay -->
                <div id="gameOverOverlay" class="hidden absolute inset-0 bg-slate-950/90 backdrop-blur-sm flex flex-col items-center justify-center p-4 text-center z-10">
                    <i class="fa-solid fa-skull text-2xl text-rose-500 mb-2 animate-bounce"></i>
                    <h2 class="font-arcade text-xs text-rose-400 mb-1">GAME OVER</h2>
                    <p class="text-[11px] text-slate-300">Eindscore:</p>
                    <p id="finalScore" class="text-xl font-bold text-white mb-4">0</p>
                    <div class="flex flex-col gap-2 w-full px-2">
                        <button id="restartBtn" class="w-full py-2 bg-gradient-to-r from-cyan-500 to-blue-600 hover:from-cyan-400 hover:to-blue-500 text-white font-bold rounded-xl text-xs uppercase tracking-wider shadow-lg shadow-cyan-500/25 transition-all active:scale-95">
                            <i class="fa-solid fa-rotate-left mr-1"></i> Opnieuw
                        </button>
                        <button id="gameOverMenuBtn" class="w-full py-2 bg-slate-800 hover:bg-slate-700 text-slate-300 font-semibold rounded-xl text-xs uppercase tracking-wider border border-slate-700 transition-all">
                            Startmenu
                        </button>
                    </div>
                </div>
            </div>

            <!-- Rechter Zijpaneel: Volgende, Bewaar & Statistieken -->
            <aside class="flex-1 flex flex-col justify-between gap-2 min-w-[112px]">
                <!-- Volgende Vorm -->
                <div class="bg-slate-950/70 border border-slate-800 rounded-xl p-2 flex flex-col items-center">
                    <span class="text-[10px] font-bold uppercase tracking-wider text-slate-400 mb-1">Volgende</span>
                    <canvas id="nextCanvas" width="76" height="56" class="rounded-lg bg-slate-900/60"></canvas>
                </div>

                <!-- Bewaar (Hold) Vorm -->
                <div id="holdContainer" class="bg-slate-950/70 border border-slate-800 rounded-xl p-2 flex flex-col items-center transition-opacity">
                    <span class="text-[10px] font-bold uppercase tracking-wider text-slate-400 mb-1">Bewaar (C)</span>
                    <canvas id="holdCanvas" width="76" height="56" class="rounded-lg bg-slate-900/60"></canvas>
                </div>

                <!-- Score & Highscore -->
                <div class="bg-slate-950/70 border border-slate-800 rounded-xl p-2.5 space-y-2 flex-1 flex flex-col justify-center">
                    <div>
                        <span class="block text-[10px] uppercase tracking-wider text-slate-400">Score</span>
                        <span id="scoreEl" class="text-base font-extrabold text-cyan-400">0</span>
                    </div>
                    <div>
                        <span class="block text-[10px] uppercase tracking-wider text-slate-400">Highscore</span>
                        <span id="highScoreEl" class="text-sm font-bold text-amber-400">0</span>
                    </div>
                    <div class="grid grid-cols-2 gap-1 pt-1 border-t border-slate-800/80">
                        <div>
                            <span class="block text-[9px] uppercase text-slate-500">Level</span>
                            <span id="levelEl" class="text-xs font-bold text-purple-400">1</span>
                        </div>
                        <div>
                            <span class="block text-[9px] uppercase text-slate-500">Lijnen</span>
                            <span id="linesEl" class="text-xs font-bold text-emerald-400">0</span>
                        </div>
                    </div>
                </div>
            </aside>
        </main>

        <!-- Onderste Bedieningspaneel (Snelle DAS/ARR Touch & Muis Knoppen) -->
        <footer class="pt-1">
            <div class="grid grid-cols-5 gap-1.5">
                <button id="btnLeft" aria-label="Links" class="game-btn py-2.5 rounded-xl bg-slate-800/90 border border-slate-700 text-slate-200 flex items-center justify-center shadow">
                    <i class="fa-solid fa-arrow-left text-sm"></i>
                </button>
                <button id="btnDown" aria-label="Omlaag" class="game-btn py-2.5 rounded-xl bg-slate-800/90 border border-slate-700 text-slate-200 flex items-center justify-center shadow">
                    <i class="fa-solid fa-arrow-down text-sm"></i>
                </button>
                <button id="btnRight" aria-label="Rechts" class="game-btn py-2.5 rounded-xl bg-slate-800/90 border border-slate-700 text-slate-200 flex items-center justify-center shadow">
                    <i class="fa-solid fa-arrow-right text-sm"></i>
                </button>
                <button id="btnRotate" aria-label="Draaien" class="game-btn py-2.5 rounded-xl bg-indigo-600/30 border border-indigo-500/40 text-indigo-300 flex items-center justify-center shadow">
                    <i class="fa-solid fa-rotate-right text-sm"></i>
                </button>
                <button id="btnHold" aria-label="Bewaar" class="game-btn py-2.5 rounded-xl bg-amber-500/20 border border-amber-500/40 text-amber-300 flex items-center justify-center shadow text-xs font-bold">
                    <i class="fa-solid fa-box-archive text-sm"></i>
                </button>
            </div>
            <button id="btnDrop" class="game-btn mt-1.5 w-full py-2 rounded-xl bg-cyan-500/15 hover:bg-cyan-500/25 border border-cyan-500/40 text-cyan-300 text-[11px] font-bold uppercase tracking-wider flex items-center justify-center gap-2">
                <i class="fa-solid fa-angles-down"></i> Direct Laten Vallen (Spatie)
            </button>
        </footer>
    </div>

    <!-- Modal voor Browser Extensie Manifest.json -->
    <div id="extModal" class="hidden fixed inset-0 bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-4 z-50">
        <div class="w-full max-w-sm bg-slate-900 border border-slate-700 rounded-2xl p-4 shadow-2xl space-y-3">
            <div class="flex items-center justify-between">
                <h3 class="text-sm font-bold text-white flex items-center gap-2">
                    <i class="fa-solid fa-puzzle-piece text-indigo-400"></i> Extensie Installeren
                </h3>
                <button id="closeModalBtn" class="text-slate-400 hover:text-white p-1">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <p class="text-xs text-slate-300 leading-relaxed">
                Sla <code class="text-cyan-400 font-mono">index.html</code>, <code class="text-cyan-400 font-mono">styles.css</code>, <code class="text-cyan-400 font-mono">app.js</code> en onderstaand <code class="text-cyan-400 font-mono">manifest.json</code> op in dezelfde map. Laad de map daarna via <code class="text-amber-300 font-mono">chrome://extensions</code>.
            </p>
            <div class="relative">
                <pre id="manifestCode" class="bg-slate-950 border border-slate-800 rounded-xl p-2.5 text-[11px] text-emerald-400 font-mono overflow-x-auto">{
  "manifest_version": 3,
  "name": "Neon Tetris Arcade",
  "version": "1.0",
  "description": "Speel direct Tetris vanuit je browser.",
  "action": {
    "default_popup": "index.html",
    "default_title": "Speel Tetris"
  }
}</pre>
                <button id="copyManifestBtn" class="mt-2 w-full py-2 bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-bold rounded-xl transition-colors flex items-center justify-center gap-1.5">
                    <i class="fa-regular fa-copy"></i> <span id="copyBtnText">Kopieer manifest.json</span>
                </button>
            </div>
        </div>
    </div>

    <!-- Eigen JavaScript-bestand -->
    <script src="app.js"></script>
</body>
</html>
