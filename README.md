<!DOCTYPE html>
<html lang="hu">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FodrászNaptár PRO – Fodrász Szalonnaptár &amp; Recept Vendégkártya</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            ecru: {
              50: '#FAF8F5',
              100: '#F4F0EA',
              200: '#E7E0D6',
              300: '#D8CEC0',
            },
            rosegold: {
              50: '#FCF6F4',
              100: '#F7E7E2',
              200: '#EED0C7',
              500: '#B87365',
              600: '#9F5D50',
              700: '#82493E',
            },
            charcoal: {
              700: '#44403C',
              800: '#292524',
              900: '#1C1917',
            }
          }
        }
      }
    };
  </script>
</head>
<body class="bg-ecru-50 text-charcoal-800 font-sans antialiased min-h-screen flex flex-col selection:bg-rosegold-200 selection:text-charcoal-900">

  <!-- Fő konténer -->
  <div class="max-w-3xl w-full mx-auto flex-1 flex flex-col px-3 sm:px-5 pt-3 pb-24">

    <!-- Felső fodrász szalon fejléc -->
    <header class="bg-white border border-ecru-200 rounded-2xl p-4 shadow-sm mb-3">
      <div class="flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-2xl bg-rosegold-100 border border-rosegold-200 flex items-center justify-center text-rosegold-600 shadow-xs">
            <!-- Olló ikon -->
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <circle cx="6" cy="6" r="3" />
              <circle cx="6" cy="18" r="3" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M20 4L8.12 15.88M14.47 14.48L20 20M8.12 8.12L12 12" />
            </svg>
          </div>
          <div>
            <h1 class="text-lg sm:text-xl font-bold text-charcoal-900 leading-tight">FodrászNaptár PRO</h1>
            <p class="text-xs text-charcoal-700">Személyes szalonnaptár &amp; festékrecept vendégkártyák</p>
          </div>
        </div>

        <button id="btnResetDemo" type="button" class="text-xs font-medium text-charcoal-700 hover:text-rosegold-700 bg-ecru-100 hover:bg-rosegold-50 border border-ecru-200 px-3 py-2 rounded-xl transition cursor-pointer">
          Mintaadatok visszaállítása
        </button>
      </div>

      <!-- Előre kiválasztott vendég jelzőcsík -->
      <div id="preselectedBanner" class="hidden mt-3 bg-rosegold-100 border border-rosegold-200 text-rosegold-700 rounded-xl px-3.5 py-2.5 text-xs sm:text-sm flex items-center justify-between gap-2">
        <span>
          <strong>Következő időpont kiválasztása:</strong> <span id="preselectedClientName" class="font-semibold"></span> — koppints egy szabad idősávra!
        </span>
        <button id="btnClearPreselect" type="button" class="text-xs font-semibold underline hover:text-charcoal-900 px-2 py-1 rounded-lg cursor-pointer">
          Mégse
        </button>
      </div>
    </header>

    <!-- 3 fő nézet váltó fülek -->
    <nav class="grid grid-cols-3 gap-2 bg-ecru-100 p-1.5 rounded-2xl border border-ecru-200 mb-4" aria-label="Fő nézetek">
      <button id="tabWeek" type="button" class="nav-tab py-2.5 px-3 rounded-xl text-sm font-semibold transition flex items-center justify-center gap-1.5 cursor-pointer">
        <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h10" />
        </svg>
        <span>Heti nézet</span>
      </button>
      <button id="tabMonth" type="button" class="nav-tab py-2.5 px-3 rounded-xl text-sm font-semibold transition flex items-center justify-center gap-1.5 cursor-pointer">
        <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
        </svg>
        <span>Havi nézet</span>
      </button>
      <button id="tabClients" type="button" class="nav-tab py-2.5 px-3 rounded-xl text-sm font-semibold transition flex items-center justify-center gap-1.5 cursor-pointer">
        <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z" />
        </svg>
        <span>Vendégek</span>
      </button>
    </nav>

    <!-- ========================================================= -->
    <!-- 1. HETI NÉZET (Napi beosztás és gyors időpont-beírás)     -->
    <!-- ========================================================= -->
    <section id="viewWeek" class="space-y-3">
      <!-- Heti navigáció fejléc egyérintéses "Ma" gombbal -->
      <div class="bg-white border border-ecru-200 rounded-2xl p-3.5 shadow-sm">
        <div class="flex items-center justify-between gap-2 mb-3">
          <button id="btnPrevWeek" type="button" class="p-2.5 rounded-xl bg-ecru-100 hover:bg-ecru-200 text-charcoal-800 font-semibold text-sm transition cursor-pointer" aria-label="Előző hét">
            ← Előző
          </button>
          <div class="text-center flex flex-col items-center">
            <div id="weekRangeLabel" class="text-sm sm:text-base font-bold text-charcoal-900">2026. dec. 14 – 19.</div>
            <button id="btnTodayWeek" type="button" class="mt-1 inline-flex items-center gap-1 text-xs font-bold text-white bg-rosegold-500 hover:bg-rosegold-600 active:scale-[0.98] px-3 py-1 rounded-full shadow-xs transition cursor-pointer">
              <span>● Ma</span>
            </button>
          </div>
          <button id="btnNextWeek" type="button" class="p-2.5 rounded-xl bg-ecru-100 hover:bg-ecru-200 text-charcoal-800 font-semibold text-sm transition cursor-pointer" aria-label="Következő hét">
            Következő →
          </button>
        </div>

        <!-- Hétfő–Szombat napválasztó fülek -->
        <div id="weekDayTabs" class="grid grid-cols-6 gap-1.5"></div>
      </div>

      <!-- Kiválasztott nap fejléce és "+ Új időpont" gomb -->
      <div class="flex items-center justify-between gap-2 px-1">
        <div>
          <div class="flex items-center gap-2">
            <h2 id="selectedDayTitle" class="text-base font-bold text-charcoal-900">Szerda, dec. 16.</h2>
            <span id="selectedDayTodayBadge" class="hidden text-[10px] font-bold uppercase tracking-wider bg-rosegold-100 text-rosegold-700 border border-rosegold-200 px-2 py-0.5 rounded-full">Ma</span>
          </div>
          <p id="selectedDaySummary" class="text-xs text-charcoal-700">3 beírt vendég</p>
        </div>
        <button id="btnQuickNewAppt" type="button" class="bg-rosegold-500 hover:bg-rosegold-600 active:scale-[0.99] text-white font-semibold text-sm px-4 py-2.5 rounded-xl shadow-sm transition cursor-pointer">
          + Új időpont
        </button>
      </div>

      <!-- Idősávok listája (08:00 – 19:30, 30 perces bontásban) -->
      <div id="dayScheduleList" class="bg-white border border-ecru-200 rounded-2xl divide-y divide-ecru-200 shadow-sm overflow-hidden"></div>
    </section>

    <!-- ========================================================= -->
    <!-- 2. HAVI NÉZET (Hónap áttekintés és telítettség)           -->
    <!-- ========================================================= -->
    <section id="viewMonth" class="hidden space-y-3">
      <div class="bg-white border border-ecru-200 rounded-2xl p-4 shadow-sm">
        <div class="flex items-center justify-between gap-2 mb-4">
          <button id="btnPrevMonth" type="button" class="p-2.5 rounded-xl bg-ecru-100 hover:bg-ecru-200 text-charcoal-800 font-semibold text-sm transition cursor-pointer">
            ← Előző hónap
          </button>
          <div class="text-center flex flex-col items-center">
            <h2 id="monthTitle" class="text-base sm:text-lg font-bold text-charcoal-900">2026. december</h2>
            <button id="btnCurrentMonth" type="button" class="mt-1 inline-flex items-center gap-1 text-xs font-bold text-white bg-rosegold-500 hover:bg-rosegold-600 active:scale-[0.98] px-3 py-1 rounded-full shadow-xs transition cursor-pointer">
              <span>● Ma</span>
            </button>
          </div>
          <button id="btnNextMonth" type="button" class="p-2.5 rounded-xl bg-ecru-100 hover:bg-ecru-200 text-charcoal-800 font-semibold text-sm transition cursor-pointer">
            Következő hónap →
          </button>
        </div>

        <!-- Telítettség jelmagyarázat -->
        <div class="flex flex-wrap items-center justify-center gap-3 text-xs text-charcoal-700 bg-ecru-50 border border-ecru-200 rounded-xl py-2 px-3 mb-3">
          <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span> Szabad (0 vendég)</span>
          <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-amber-400"></span> Közepes (1–3 vendég)</span>
          <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-rosegold-500"></span> Tele (4+ vendég)</span>
        </div>

        <!-- Hét napjai fejléc (H–V) -->
        <div class="grid grid-cols-7 gap-1 text-center text-xs font-semibold text-charcoal-700 mb-1.5">
          <div class="py-1">H</div>
          <div class="py-1">K</div>
          <div class="py-1">Sze</div>
          <div class="py-1">Cs</div>
          <div class="py-1">P</div>
          <div class="py-1">Szo</div>
          <div class="py-1 text-rosegold-600">V</div>
        </div>

        <!-- Havi naptárrács -->
        <div id="monthGrid" class="grid grid-cols-7 gap-1.5"></div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- 3. VENDÉGEK / VENDÉGKÁRTYÁK + BIZTONSÁGI MENTÉS            -->
    <!-- ========================================================= -->
    <section id="viewClients" class="hidden space-y-3">
      <div class="bg-white border border-ecru-200 rounded-2xl p-3.5 shadow-sm flex flex-col sm:flex-row gap-2.5">
        <div class="relative flex-1">
          <input id="clientSearchInput" type="search" placeholder="Keresés név, festékrecept, fazon vagy megjegyzés alapján..." class="w-full bg-ecru-50 border border-ecru-200 focus:border-rosegold-500 focus:bg-white rounded-xl pl-9 pr-3 py-2.5 text-sm outline-none transition" />
          <svg class="w-4 h-4 text-charcoal-700 absolute left-3 top-3" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11A6 6 0 115 11a6 6 0 0112 0z" />
          </svg>
        </div>
        <button id="btnNewClient" type="button" class="bg-rosegold-500 hover:bg-rosegold-600 text-white font-semibold text-sm px-4 py-2.5 rounded-xl shadow-sm transition shrink-0 cursor-pointer">
          + Új vendég
        </button>
      </div>

      <!-- Vendégkártyák listája -->
      <div id="clientsList" class="space-y-3"></div>

      <!-- Biztonsági mentés és visszaállítás modul -->
      <div class="bg-white border border-ecru-200 rounded-2xl p-4 shadow-sm space-y-3 mt-4">
        <div class="flex items-start gap-3">
          <div class="w-9 h-9 rounded-xl bg-amber-50 border border-amber-200 flex items-center justify-center text-amber-700 shrink-0 mt-0.5">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
            </svg>
          </div>
          <div class="min-w-0 flex-1">
            <div class="flex flex-wrap items-center justify-between gap-1">
              <h3 class="text-sm font-bold text-charcoal-900">Biztonsági mentés &amp; Visszaállítás</h3>
              <span id="backupStatsBadge" class="text-[11px] font-semibold text-amber-800 bg-amber-50 border border-amber-200 px-2 py-0.5 rounded-lg">
                5 vendég • 13 időpont
              </span>
            </div>
            <p class="text-xs text-charcoal-700 mt-1 leading-relaxed">
              Mentsd le egyetlen fájlba a vendégkártyákat (festékreceptekkel), az időpontokat és a saját sablonokat! Telefoncsere vagy böngésző-tisztítás után innen visszatöltheted.
            </p>
            <p id="lastBackupLabel" class="text-[11px] font-medium text-charcoal-700/80 mt-1">
              Utolsó mentés: még nem készült ezen az eszközön
            </p>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-1">
          <button id="btnExportBackup" type="button" class="py-2.5 px-3.5 rounded-xl bg-rosegold-500 hover:bg-rosegold-600 text-white font-semibold text-xs sm:text-sm shadow-xs flex items-center justify-center gap-2 transition cursor-pointer">
            <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
            </svg>
            <span>Adatok mentése (JSON)</span>
          </button>

          <button id="btnImportBackup" type="button" class="py-2.5 px-3.5 rounded-xl bg-ecru-100 hover:bg-ecru-200 border border-ecru-300 text-charcoal-900 font-semibold text-xs sm:text-sm flex items-center justify-center gap-2 transition cursor-pointer">
            <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12" />
            </svg>
            <span>Mentés visszatöltése</span>
          </button>
          <input id="inputBackupFile" type="file" accept=".json,application/json" class="hidden" />
        </div>
      </div>
    </section>

  </div>

  <!-- ========================================================= -->
  <!-- MODÁL 1: ÚJ IDŐPONT / ÁTTÉTEL + SZERKESZTHETŐ SABLONOK    -->
  <!-- ========================================================= -->
  <div id="modalNewAppt" class="hidden fixed inset-0 z-50 bg-charcoal-900/50 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white w-full max-w-md rounded-t-3xl sm:rounded-3xl border border-ecru-200 p-5 shadow-xl space-y-4 max-h-[92vh] overflow-y-auto">
      <div class="flex items-center justify-between">
        <h3 id="modalApptTitle" class="text-lg font-bold text-charcoal-900">+ Új időpont</h3>
        <button type="button" data-close-modal="modalNewAppt" class="p-2 rounded-xl bg-ecru-100 hover:bg-ecru-200 text-charcoal-700 cursor-pointer" aria-label="Bezárás">✕</button>
      </div>

      <form id="formNewAppt" class="space-y-3.5">
        <input type="hidden" id="apptEditId" value="" />

        <!-- Nap és kezdési időpont -->
        <div class="grid grid-cols-2 gap-2.5">
          <div>
            <label for="apptDate" class="block text-xs font-semibold text-charcoal-700 mb-1">Nap</label>
            <input id="apptDate" type="date" required class="w-full bg-ecru-50 border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2.5 text-sm outline-none" />
          </div>
          <div>
            <label for="apptTime" class="block text-xs font-semibold text-charcoal-700 mb-1">Kezdés</label>
            <select id="apptTime" required class="w-full bg-ecru-50 border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2.5 text-sm outline-none"></select>
          </div>
        </div>

        <!-- 1. Vendég kiválasztása -->
        <div class="space-y-2">
          <div class="flex items-center justify-between">
            <label for="apptClientSelect" class="block text-xs font-semibold text-charcoal-700">1. Vendég kiválasztása</label>
            <span id="apptClientCountHint" class="text-[11px] text-charcoal-700/75"></span>
          </div>
          <input id="apptClientQuickFilter" type="text" placeholder="Gyors névszűrés a listában..." class="w-full bg-ecru-50 border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2 text-xs outline-none" />
          <select id="apptClientSelect" class="w-full bg-ecru-50 border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2.5 text-sm outline-none">
            <option value="__NEW__">+ Új vendég beírása...</option>
          </select>
        </div>

        <div id="newClientInlineFields" class="bg-rosegold-50 border border-rosegold-200 rounded-2xl p-3 space-y-2.5">
          <div>
            <label for="apptNewClientName" class="block text-xs font-semibold text-charcoal-800 mb-1">Új vendég neve *</label>
            <input id="apptNewClientName" type="text" placeholder="pl. Balogh Zsófia" class="w-full bg-white border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2 text-sm outline-none" />
          </div>
          <div>
            <label for="apptNewClientPhone" class="block text-xs font-semibold text-charcoal-800 mb-1">Telefonszám / elérhetőség (opcionális)</label>
            <input id="apptNewClientPhone" type="text" placeholder="pl. +36 30 742 1198" class="w-full bg-white border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2 text-sm outline-none" />
          </div>
          <p class="text-[11px] text-rosegold-700">Mentéskor automatikusan létrejön a vendégkártyája is.</p>
        </div>

        <!-- 2. Egyérintéses gyors fodrász-sablonok + Sablonok kezelése -->
        <div class="bg-ecru-50 border border-ecru-200 rounded-2xl p-3 space-y-2.5">
          <div class="flex items-center justify-between gap-2">
            <span class="text-xs font-bold text-charcoal-800">2. Gyors sablonok (egy érintés)</span>
            <button id="btnOpenTemplateManager" type="button" class="inline-flex items-center gap-1 text-xs font-semibold text-rosegold-700 hover:text-rosegold-600 bg-rosegold-100 hover:bg-rosegold-200/70 px-2.5 py-1.5 rounded-xl transition cursor-pointer">
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15.232 5.232l3.536 3.536m-2.036-5.036a2.5 2.5 0 113.536 3.536L6.5 21.036H3v-3.572L16.732 3.732z" />
              </svg>
              <span>Sablonok kezelése</span>
            </button>
          </div>

          <div id="quickTemplateChips" class="flex flex-wrap gap-1.5"></div>

          <div class="grid grid-cols-3 gap-2 pt-1">
            <div class="col-span-2">
              <label for="apptServiceName" class="block text-[11px] font-semibold text-charcoal-700 mb-1">Szolgáltatás neve *</label>
              <input id="apptServiceName" type="text" required placeholder="pl. Tőfestés & szárítás" class="w-full bg-white border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2 text-sm outline-none" />
            </div>
            <div>
              <label for="apptServiceDuration" class="block text-[11px] font-semibold text-charcoal-700 mb-1">Idő (perc) *</label>
              <input id="apptServiceDuration" type="number" min="15" max="420" step="15" required value="60" class="w-full bg-white border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2 text-sm outline-none" />
            </div>
          </div>
        </div>

        <!-- 3. Gyors megjegyzés -->
        <div>
          <label for="apptNote" class="block text-xs font-semibold text-charcoal-700 mb-1">3. Gyors megjegyzés / festékrecept (opcionális)</label>
          <input id="apptNote" type="text" placeholder="pl. 7.1 + 8.0 (1:1) 6% oxi, vállig érő bob" class="w-full bg-ecru-50 border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2.5 text-sm outline-none" />
        </div>

        <div class="grid grid-cols-2 gap-2.5 pt-2">
          <button type="button" data-close-modal="modalNewAppt" class="py-3 px-4 rounded-xl bg-ecru-100 hover:bg-ecru-200 text-charcoal-800 font-semibold text-sm transition cursor-pointer">
            Mégse
          </button>
          <button type="submit" class="py-3 px-4 rounded-xl bg-rosegold-500 hover:bg-rosegold-600 text-white font-semibold text-sm shadow-sm transition cursor-pointer">
            Mentés
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- MODÁL 1B: GYORS FODRÁSZ-SABLONOK KEZELŐJE                 -->
  <!-- ========================================================= -->
  <div id="modalTemplates" class="hidden fixed inset-0 z-50 bg-charcoal-900/60 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white w-full max-w-md rounded-t-3xl sm:rounded-3xl border border-ecru-200 p-5 shadow-2xl space-y-4 max-h-[92vh] overflow-y-auto">
      <div class="flex items-center justify-between gap-2">
        <div>
          <h3 class="text-lg font-bold text-charcoal-900">Sablonok kezelése</h3>
          <p class="text-xs text-charcoal-700">Módosítsd a meglévő sablonokat vagy adj hozzá újakat!</p>
        </div>
        <button type="button" data-close-modal="modalTemplates" class="p-2 rounded-xl bg-ecru-100 hover:bg-ecru-200 text-charcoal-700 cursor-pointer" aria-label="Bezárás">✕</button>
      </div>

      <!-- Új sablon hozzáadása -->
      <form id="formAddTemplate" class="bg-rosegold-50 border border-rosegold-200 rounded-2xl p-3 space-y-2.5">
        <div class="text-xs font-bold text-rosegold-700 uppercase tracking-wide">+ Új gyors sablon hozzáadása</div>
        <div class="grid grid-cols-3 gap-2">
          <div class="col-span-2">
            <label for="newTplName" class="block text-[11px] font-semibold text-charcoal-800 mb-1">Szolgáltatás neve *</label>
            <input id="newTplName" type="text" required placeholder="pl. Alkalmi konty / fonás" class="w-full bg-white border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2 text-sm outline-none" />
          </div>
          <div>
            <label for="newTplDuration" class="block text-[11px] font-semibold text-charcoal-800 mb-1">Perc *</label>
            <input id="newTplDuration" type="number" min="15" max="420" step="15" required value="60" class="w-full bg-white border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2 text-sm outline-none" />
          </div>
        </div>
        <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-rosegold-500 hover:bg-rosegold-600 text-white font-semibold text-xs sm:text-sm shadow-xs transition cursor-pointer">
          + Sablon hozzáadása
        </button>
      </form>

      <!-- Meglévő sablonok szerkeszthető listája -->
      <div class="space-y-2">
        <div class="flex items-center justify-between">
          <span class="text-xs font-bold uppercase tracking-wide text-charcoal-700">Meglévő gyors sablonok</span>
          <button id="btnResetTemplates" type="button" class="text-[11px] font-semibold text-rosegold-600 hover:text-rosegold-700 underline cursor-pointer">
            Alapértelmezett sablonok
          </button>
        </div>
        <div id="templateEditorList" class="space-y-2"></div>
      </div>

      <div class="pt-1">
        <button type="button" data-close-modal="modalTemplates" class="w-full py-3 px-4 rounded-xl bg-charcoal-900 hover:bg-charcoal-800 text-white font-semibold text-sm transition cursor-pointer">
          Kész, visszatérés az időponthoz
        </button>
      </div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- MODÁL 2: FOGLALT IDŐPONT MŰVELETI KÁRTYA                  -->
  <!-- ========================================================= -->
  <div id="modalApptActions" class="hidden fixed inset-0 z-50 bg-charcoal-900/50 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white w-full max-w-md rounded-t-3xl sm:rounded-3xl border border-ecru-200 p-5 shadow-xl space-y-4">
      <div class="flex items-start justify-between gap-2">
        <div>
          <span id="actionApptBadge" class="inline-block text-[11px] font-semibold uppercase tracking-wide px-2.5 py-0.5 rounded-full bg-rosegold-100 text-rosegold-700 mb-1">Foglalt időpont</span>
          <h3 id="actionApptClient" class="text-lg font-bold text-charcoal-900">Vendég neve</h3>
          <p id="actionApptMeta" class="text-xs sm:text-sm text-charcoal-700 mt-0.5">2026. dec. 16. • 09:00 – 11:00 • Tőfestés &amp; szárítás</p>
        </div>
        <button type="button" data-close-modal="modalApptActions" class="p-2 rounded-xl bg-ecru-100 hover:bg-ecru-200 text-charcoal-700 cursor-pointer" aria-label="Bezárás">✕</button>
      </div>

      <div id="actionApptNoteBox" class="bg-ecru-50 border border-ecru-200 rounded-2xl p-3 text-xs sm:text-sm text-charcoal-800"></div>

      <!-- Gyors betekintés a vendég hajfestési recept, hajtípus és fizetési adataiba -->
      <div id="actionClientQuickInfo" class="bg-amber-50/70 border border-amber-200/70 rounded-2xl p-3 text-xs space-y-1 text-charcoal-800"></div>

      <!-- 4 fő művelet -->
      <div class="space-y-2 pt-1">
        <button id="btnActionOpenCard" type="button" class="w-full py-3 px-4 rounded-xl bg-ecru-100 hover:bg-ecru-200 text-charcoal-900 font-semibold text-sm flex items-center justify-center gap-2 transition cursor-pointer">
          <span>Vendégkártya megnyitása</span>
        </button>

        <button id="btnActionComplete" type="button" class="w-full py-3 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-semibold text-sm flex items-center justify-center gap-2 shadow-xs transition cursor-pointer">
          <span>✓ Teljesítve / Lezárás (vendégkártya frissítése)</span>
        </button>

        <div class="grid grid-cols-2 gap-2">
          <button id="btnActionMove" type="button" class="py-3 px-3 rounded-xl bg-amber-50 hover:bg-amber-100 border border-amber-200 text-amber-900 font-semibold text-sm transition cursor-pointer">
            Áttétel
          </button>
          <button id="btnActionDelete" type="button" class="py-3 px-3 rounded-xl bg-rose-50 hover:bg-rose-100 border border-rose-200 text-rose-800 font-semibold text-sm transition cursor-pointer">
            Törlés / Lemondás
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- MODÁL 3: VENDÉGKÁRTYA SZERKESZTÉS / ÚJ VENDÉG (5 FIX MEZŐ) -->
  <!-- ========================================================= -->
  <div id="modalClientForm" class="hidden fixed inset-0 z-50 bg-charcoal-900/50 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white w-full max-w-md rounded-t-3xl sm:rounded-3xl border border-ecru-200 p-5 shadow-xl space-y-4 max-h-[92vh] overflow-y-auto">
      <div class="flex items-center justify-between">
        <h3 id="modalClientTitle" class="text-lg font-bold text-charcoal-900">Vendégkártya szerkesztése</h3>
        <button type="button" data-close-modal="modalClientForm" class="p-2 rounded-xl bg-ecru-100 hover:bg-ecru-200 text-charcoal-700 cursor-pointer" aria-label="Bezárás">✕</button>
      </div>

      <form id="formClient" class="space-y-3">
        <input type="hidden" id="clientEditId" value="" />

        <!-- 1. fix mező: Név + telefonszám -->
        <div class="bg-ecru-50 border border-ecru-200 rounded-2xl p-3 space-y-2">
          <div class="text-xs font-bold text-rosegold-700 uppercase tracking-wide">1. Név + telefonszám</div>
          <input id="clientName" type="text" required placeholder="Vendég teljes neve *" class="w-full bg-white border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2 text-sm outline-none" />
          <input id="clientContact" type="text" placeholder="Telefonszám (pl. +36 30 123 4567)" class="w-full bg-white border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2 text-sm outline-none" />
        </div>

        <!-- 2. fix mező: Utolsó alkalom & szolgáltatás -->
        <div class="bg-ecru-50 border border-ecru-200 rounded-2xl p-3 space-y-1.5">
          <label for="clientLastVisit" class="block text-xs font-bold text-rosegold-700 uppercase tracking-wide">2. Utolsó alkalom &amp; szolgáltatás</label>
          <input id="clientLastVisit" type="text" placeholder="pl. 2026. 12. 10. – Tőfestés & szárítás (120p)" class="w-full bg-white border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2 text-sm outline-none" />
        </div>

        <!-- 3. fix mező: Hajfestési recept / keverés / vágási fazon -->
        <div class="bg-ecru-50 border border-ecru-200 rounded-2xl p-3 space-y-1.5">
          <label for="clientFormulaCut" class="block text-xs font-bold text-rosegold-700 uppercase tracking-wide">3. Hajfestési recept / keverés / vágási fazon</label>
          <input id="clientFormulaCut" type="text" placeholder="pl. L'Oréal Majirel 7.1 + 8.0 (1:1) 6% oxi, rétegezett long bob" class="w-full bg-white border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2 text-sm outline-none" />
        </div>

        <!-- 4. fix mező: Hajtípus / érzékenység / fejbőr infó -->
        <div class="bg-ecru-50 border border-ecru-200 rounded-2xl p-3 space-y-1.5">
          <label for="clientHairTypeInfo" class="block text-xs font-bold text-rosegold-700 uppercase tracking-wide">4. Hajtípus / érzékenység / fejbőr infó</label>
          <input id="clientHairTypeInfo" type="text" placeholder="pl. Vékonyszálú, enyhén érzékeny fejbőr – ammóniamentes" class="w-full bg-white border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2 text-sm outline-none" />
        </div>

        <!-- 5. fix mező: Anyagköltség / fizetés / megjegyzés -->
        <div class="bg-ecru-50 border border-ecru-200 rounded-2xl p-3 space-y-1.5">
          <label for="clientPaymentNote" class="block text-xs font-bold text-rosegold-700 uppercase tracking-wide">5. Anyagköltség / fizetés / megjegyzés</label>
          <input id="clientPaymentNote" type="text" placeholder="pl. 60 g festék, 24 000 Ft rendezve / 5 000 Ft előleg" class="w-full bg-white border border-ecru-200 focus:border-rosegold-500 rounded-xl px-3 py-2 text-sm outline-none" />
        </div>

        <div class="grid grid-cols-2 gap-2.5 pt-2">
          <button type="button" data-close-modal="modalClientForm" class="py-3 px-4 rounded-xl bg-ecru-100 hover:bg-ecru-200 text-charcoal-800 font-semibold text-sm transition cursor-pointer">
            Mégse
          </button>
          <button type="submit" class="py-3 px-4 rounded-xl bg-rosegold-500 hover:bg-rosegold-600 text-white font-semibold text-sm shadow-sm transition cursor-pointer">
            Mentés
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- MODÁL 4: VENDÉGKÁRTYA RÉSZLETES MEGTEKINTÉSE (NAPTÁRBÓL)   -->
  <!-- ========================================================= -->
  <div id="modalClientView" class="hidden fixed inset-0 z-50 bg-charcoal-900/50 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white w-full max-w-md rounded-t-3xl sm:rounded-3xl border border-ecru-200 p-5 shadow-xl space-y-4">
      <div class="flex items-center justify-between">
        <span class="text-xs font-bold uppercase tracking-wider text-rosegold-600">Vendégkártya &amp; Recept</span>
        <button type="button" data-close-modal="modalClientView" class="p-2 rounded-xl bg-ecru-100 hover:bg-ecru-200 text-charcoal-700 cursor-pointer" aria-label="Bezárás">✕</button>
      </div>
      <div id="clientViewBody"></div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- EGYEDI VISSZAJELZŐ ÉS MEGERŐSÍTŐ SÁV (alert/confirm helyett) -->
  <!-- ========================================================= -->
  <div id="toastBanner" class="hidden fixed bottom-4 left-1/2 -translate-x-1/2 z-50 max-w-md w-[92%] bg-charcoal-900 text-white text-sm font-medium px-4 py-3 rounded-2xl shadow-lg flex items-center justify-between gap-3">
    <span id="toastMessage">Mentve!</span>
    <div id="toastActions" class="flex items-center gap-2 shrink-0"></div>
  </div>

  <script>
    (function () {
      'use strict';

      // =========================================================
      // KONSTANSOK ÉS LOCALSTORAGE KULCSOK (fodrasznaptar_pro_v1)
      // =========================================================
      const KEYS = {
        APPOINTMENTS: 'fodrasznaptar_pro_v1_appointments',
        CLIENTS: 'fodrasznaptar_pro_v1_clients',
        TEMPLATES: 'fodrasznaptar_pro_v1_templates',
        LAST_BACKUP: 'fodrasznaptar_pro_v1_last_backup'
      };

      const HUN_MONTHS = [
        'január', 'február', 'március', 'április', 'május', 'június',
        'július', 'augusztus', 'szeptember', 'október', 'november', 'december'
      ];
      const HUN_MONTHS_SHORT = [
        'jan.', 'febr.', 'márc.', 'ápr.', 'máj.', 'jún.',
        'júl.', 'aug.', 'szept.', 'okt.', 'nov.', 'dec.'
      ];
      const HUN_DAYS_SHORT = ['V', 'H', 'K', 'Sze', 'Cs', 'P', 'Szo'];
      const HUN_DAYS_FULL = ['Vasárnap', 'Hétfő', 'Kedd', 'Szerda', 'Csütörtök', 'Péntek', 'Szombat'];

      // Valós mai dátum lekérése helyi időzónában
      function getRealTodayStr() {
        const now = new Date();
        const y = now.getFullYear();
        const m = String(now.getMonth() + 1).padStart(2, '0');
        const d = String(now.getDate()).padStart(2, '0');
        return `${y}-${m}-${d}`;
      }

      const TODAY_STR = getRealTodayStr();

      // Alapértelmezett fodrász gyors sablonok
      function getDefaultServiceTemplates() {
        return [
          { id: 'ftpl_1', name: 'Női vágás & szárítás', duration: 60 },
          { id: 'ftpl_2', name: 'Férfi vágás', duration: 30 },
          { id: 'ftpl_3', name: 'Tőfestés & szárítás', duration: 120 },
          { id: 'ftpl_4', name: 'Balayage / Melír', duration: 180 },
          { id: 'ftpl_5', name: 'Kezelés & mosás', duration: 45 }
        ];
      }

      // 5 életszerű magyar fodrász minta-vendég az 5 fix mezővel
      function getDefaultClients() {
        return [
          {
            id: 'fc1',
            name: 'Varga Boglárka',
            contact: '+36 30 512 8841',
            lastVisit: '2026. 11. 28. – Balayage / Melír (180p)',
            formulaCut: 'Blondor + 6% oxi, árnyalás: Wella Color Touch 9/16 + 10/6 (1:2) 1.9% emulzió, lágy hullámos long bob',
            hairTypeInfo: 'Középvastag szálú, enyhén száraz hajvégek – Olaplex No.1-2 kötelező',
            paymentNote: '90 g anyaghasználat, 38 000 Ft rendezve'
          },
          {
            id: 'fc2',
            name: 'Takács-Nagy Katalin',
            contact: '+36 20 791 3340',
            lastVisit: '2026. 12. 03. – Tőfestés & szárítás (120p)',
            formulaCut: 'L’Oréal Majirel 6.0 + 6.35 (2:1) 6% oxi, 35 perc hatóidő, klasszikus vállig érő fazon',
            hairTypeInfo: '70% ősz hajtő, enyhén érzékeny fejbőr (fejbőrvédő olaj előtte)',
            paymentNote: '55 g festék, 21 500 Ft rendezve'
          },
          {
            id: 'fc3',
            name: 'Mészáros Dániel',
            contact: '+36 70 409 1185',
            lastVisit: '2026. 12. 05. – Férfi vágás (30p)',
            formulaCut: 'Oldalt átmenetes fade (3 mm → 9 mm), felül ollós texturálás 4 cm-re, matt paszta',
            hairTypeInfo: 'Sűrű, erős szálú haj, hátul két forgóval',
            paymentNote: '6 500 Ft rendezve'
          },
          {
            id: 'fc4',
            name: 'Papp-Kovács Zsófia',
            contact: '+36 30 944 6207',
            lastVisit: '2026. 11. 22. – Női vágás & szárítás (60p)',
            formulaCut: 'Fokozatos rétegezés + függönyfrufru, körkefés volumen szárítás hővédővel',
            hairTypeInfo: 'Vékonyszálú, könnyen lelapuló haj – könnyű hab fixálás',
            paymentNote: '11 000 Ft rendezve'
          },
          {
            id: 'fc5',
            name: 'Sipos-Fehér Orsolya',
            contact: '+36 20 638 9912',
            lastVisit: '2026. 12. 01. – Kezelés & mosás (45p)',
            formulaCut: 'K18 molekuláris hajépítő kezelés + tőemeléses szárítás',
            hairTypeInfo: 'Szőkített, porózus haj – kímélő hőfok (max. 160 °C)',
            paymentNote: '10 000 Ft előleg befizetve a karácsonyi festésre'
          }
        ];
      }

      // Valósághű minta-időpontok az aktuális hétre igazítva
      function getDefaultAppointments() {
        const mon = getMondayOfWeek(TODAY_STR);
        const tue = addDays(mon, 1);
        const wed = addDays(mon, 2);
        const thu = addDays(mon, 3);
        const fri = addDays(mon, 4);

        return [
          {
            id: 'fa1',
            date: mon,
            startTime: '09:00',
            duration: 120,
            clientId: 'fc2',
            service: 'Tőfestés & szárítás',
            note: 'Majirel 6.0 + 6.35 (2:1) 6% oxi',
            completed: true
          },
          {
            id: 'fa2',
            date: mon,
            startTime: '14:00',
            duration: 30,
            clientId: 'fc3',
            service: 'Férfi vágás',
            note: '3 mm fade + ollós tető',
            completed: true
          },
          {
            id: 'fa3',
            date: tue,
            startTime: '09:30',
            duration: 180,
            clientId: 'fc1',
            service: 'Balayage / Melír',
            note: 'Ünnepi frissítés + Olaplex',
            completed: true
          },
          {
            id: 'fa4',
            date: wed,
            startTime: '09:00',
            duration: 120,
            clientId: 'fc5',
            service: 'Tőfestés & szárítás',
            note: 'K18 védelemmel + 10 000 Ft előleg beszámítva',
            completed: false
          },
          {
            id: 'fa5',
            date: wed,
            startTime: '12:00',
            duration: 60,
            clientId: 'fc4',
            service: 'Női vágás & szárítás',
            note: 'Függönyfrufru igazítás + volumen szárítás',
            completed: false
          },
          {
            id: 'fa6',
            date: wed,
            startTime: '15:30',
            duration: 30,
            clientId: 'fc3',
            service: 'Férfi vágás',
            note: 'Ünnepek előtti gyors igazítás',
            completed: false
          },
          {
            id: 'fa7',
            date: thu,
            startTime: '10:00',
            duration: 45,
            clientId: 'fc5',
            service: 'Kezelés & mosás',
            note: 'K18 utókezelés + beszárítás',
            completed: false
          },
          {
            id: 'fa8',
            date: fri,
            startTime: '08:30',
            duration: 120,
            clientId: 'fc2',
            service: 'Tőfestés & szárítás',
            note: 'Telt péntek 1. vendég',
            completed: false
          },
          {
            id: 'fa9',
            date: fri,
            startTime: '11:00',
            duration: 60,
            clientId: 'fc4',
            service: 'Női vágás & szárítás',
            note: 'Telt péntek 2. vendég',
            completed: false
          },
          {
            id: 'fa10',
            date: fri,
            startTime: '13:00',
            duration: 180,
            clientId: 'fc1',
            service: 'Balayage / Melír',
            note: 'Telt péntek 3. vendég',
            completed: false
          },
          {
            id: 'fa11',
            date: fri,
            startTime: '16:30',
            duration: 30,
            clientId: 'fc3',
            service: 'Férfi vágás',
            note: '4. vendég a napon – telt nap példa',
            completed: false
          }
        ];
      }

      // =========================================================
      // ALKALMAZÁS ÁLLAPOT ÉS LOCALSTORAGE KEZELÉS
      // =========================================================
      const todayObj = parseDate(TODAY_STR);
      let state = {
        clients: [],
        appointments: [],
        serviceTemplates: [],
        activeTab: 'week', // 'week' | 'month' | 'clients'
        selectedDate: TODAY_STR,
        monthCursor: { year: todayObj.getFullYear(), month: todayObj.getMonth() },
        preselectedClientId: null,
        activeActionApptId: null
      };

      function loadState() {
        try {
          const rawClients = localStorage.getItem(KEYS.CLIENTS);
          const rawAppts = localStorage.getItem(KEYS.APPOINTMENTS);
          const rawTemplates = localStorage.getItem(KEYS.TEMPLATES);

          if (rawClients && rawAppts) {
            const parsedClients = JSON.parse(rawClients);
            const parsedAppts = JSON.parse(rawAppts);
            if (Array.isArray(parsedClients) && Array.isArray(parsedAppts)) {
              state.clients = parsedClients;
              state.appointments = parsedAppts;
              const parsedTpls = rawTemplates ? JSON.parse(rawTemplates) : null;
              state.serviceTemplates = Array.isArray(parsedTpls) && parsedTpls.length > 0
                ? parsedTpls
                : getDefaultServiceTemplates();
              return;
            }
          }
        } catch (err) {
          console.error('Hiba a mentett adatok betöltésekor:', err);
        }
        state.clients = getDefaultClients();
        state.appointments = getDefaultAppointments();
        state.serviceTemplates = getDefaultServiceTemplates();
        saveState();
      }

      function saveState() {
        try {
          localStorage.setItem(KEYS.CLIENTS, JSON.stringify(state.clients));
          localStorage.setItem(KEYS.APPOINTMENTS, JSON.stringify(state.appointments));
          localStorage.setItem(KEYS.TEMPLATES, JSON.stringify(state.serviceTemplates));
        } catch (err) {
          console.error('Hiba a mentéskor:', err);
        }
      }

      // =========================================================
      // SEGÉDFÜGGVÉNYEK (DÁTUM, IDŐ, TELEFONSZÁM KINYERÉS, ESCAPE)
      // =========================================================
      function escapeHtml(str) {
        if (!str) return '';
        return String(str)
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;')
          .replace(/'/g, '&#39;');
      }

      function extractDialablePhone(contactStr) {
        if (!contactStr) return null;
        const match = String(contactStr).match(/(\+?\d[\d\s\-/()]{5,}\d)/);
        if (!match) return null;
        const cleaned = match[1].replace(/[^\d+]/g, '');
        return cleaned.length >= 6 ? cleaned : null;
      }

      function parseDate(dateStr) {
        const [y, m, d] = dateStr.split('-').map(Number);
        return new Date(y, m - 1, d);
      }

      function formatDateStr(dateObj) {
        const y = dateObj.getFullYear();
        const m = String(dateObj.getMonth() + 1).padStart(2, '0');
        const d = String(dateObj.getDate()).padStart(2, '0');
        return `${y}-${m}-${d}`;
      }

      function addDays(dateStr, days) {
        const d = parseDate(dateStr);
        d.setDate(d.getDate() + days);
        return formatDateStr(d);
      }

      function getMondayOfWeek(dateStr) {
        const d = parseDate(dateStr);
        const day = d.getDay();
        const diff = day === 0 ? -6 : 1 - day;
        d.setDate(d.getDate() + diff);
        return formatDateStr(d);
      }

      function timeToMinutes(timeStr) {
        const [h, m] = timeStr.split(':').map(Number);
        return h * 60 + m;
      }

      function minutesToTime(totalMins) {
        const h = Math.floor(totalMins / 60);
        const m = totalMins % 60;
        return `${String(h).padStart(2, '0')}:${String(m).padStart(2, '0')}`;
      }

      function formatHungarianDateFull(dateStr) {
        const d = parseDate(dateStr);
        const dayName = HUN_DAYS_FULL[d.getDay()];
        const monthShort = HUN_MONTHS_SHORT[d.getMonth()];
        return `${dayName}, ${monthShort} ${d.getDate()}.`;
      }

      function formatHungarianDateDot(dateStr) {
        const d = parseDate(dateStr);
        const m = String(d.getMonth() + 1).padStart(2, '0');
        const day = String(d.getDate()).padStart(2, '0');
        return `${d.getFullYear()}. ${m}. ${day}.`;
      }

      function getClientById(id) {
        return state.clients.find(c => c.id === id) || null;
      }

      // =========================================================
      // EGYEDI TOAST ÉS MEGERŐSÍTŐ ÜZENET (alert/confirm helyett)
      // =========================================================
      let toastTimer = null;
      function showToast(message, confirmAction = null) {
        const banner = document.getElementById('toastBanner');
        const msgEl = document.getElementById('toastMessage');
        const actionsEl = document.getElementById('toastActions');

        if (toastTimer) {
          clearTimeout(toastTimer);
          toastTimer = null;
        }

        msgEl.textContent = message;
        actionsEl.innerHTML = '';

        if (confirmAction) {
          const btnYes = document.createElement('button');
          btnYes.type = 'button';
          btnYes.className = 'bg-rosegold-500 hover:bg-rosegold-600 text-white text-xs font-semibold px-3 py-1.5 rounded-xl cursor-pointer';
          btnYes.textContent = confirmAction.label || 'Igen';
          btnYes.addEventListener('click', () => {
            banner.classList.add('hidden');
            confirmAction.onConfirm();
          });

          const btnNo = document.createElement('button');
          btnNo.type = 'button';
          btnNo.className = 'bg-charcoal-700 hover:bg-charcoal-800 text-white text-xs font-semibold px-3 py-1.5 rounded-xl cursor-pointer';
          btnNo.textContent = 'Mégse';
          btnNo.addEventListener('click', () => {
            banner.classList.add('hidden');
          });

          actionsEl.appendChild(btnYes);
          actionsEl.appendChild(btnNo);
        } else {
          toastTimer = setTimeout(() => {
            banner.classList.add('hidden');
          }, 3400);
        }

        banner.classList.remove('hidden');
      }

      // =========================================================
      // MODÁL KEZELÉS
      // =========================================================
      function openModal(id) {
        document.getElementById(id).classList.remove('hidden');
      }

      function closeModal(id) {
        document.getElementById(id).classList.add('hidden');
      }

      document.querySelectorAll('[data-close-modal]').forEach(btn => {
        btn.addEventListener('click', () => {
          closeModal(btn.getAttribute('data-close-modal'));
        });
      });

      // =========================================================
      // NÉZETVÁLTÁS ÉS ELŐRE KIVÁLASZTOTT VENDÉG SÁV
      // =========================================================
      function setActiveTab(tab) {
        state.activeTab = tab;

        const tabs = {
          week: document.getElementById('tabWeek'),
          month: document.getElementById('tabMonth'),
          clients: document.getElementById('tabClients')
        };
        const views = {
          week: document.getElementById('viewWeek'),
          month: document.getElementById('viewMonth'),
          clients: document.getElementById('viewClients')
        };

        Object.keys(tabs).forEach(key => {
          const isCurrent = key === tab;
          tabs[key].className = isCurrent
            ? 'nav-tab py-2.5 px-3 rounded-xl text-sm font-semibold transition flex items-center justify-center gap-1.5 bg-white text-rosegold-700 shadow-xs border border-ecru-200 cursor-pointer'
            : 'nav-tab py-2.5 px-3 rounded-xl text-sm font-semibold transition flex items-center justify-center gap-1.5 text-charcoal-700 hover:text-charcoal-900 cursor-pointer';
          views[key].classList.toggle('hidden', !isCurrent);
        });

        renderAll();
      }

      function updatePreselectedBanner() {
        const banner = document.getElementById('preselectedBanner');
        const nameEl = document.getElementById('preselectedClientName');
        if (state.preselectedClientId) {
          const client = getClientById(state.preselectedClientId);
          if (client) {
            nameEl.textContent = client.name;
            banner.classList.remove('hidden');
            return;
          }
        }
        state.preselectedClientId = null;
        banner.classList.add('hidden');
      }

      // =========================================================
      // 1. HETI NÉZET RENDERELÉSE (08:00 – 19:30, 30 perces lépték)
      // =========================================================
      function renderWeekView() {
        const mondayStr = getMondayOfWeek(state.selectedDate);
        const saturdayStr = addDays(mondayStr, 5);
        const monObj = parseDate(mondayStr);
        const satObj = parseDate(saturdayStr);

        const label = monObj.getMonth() === satObj.getMonth()
          ? `${monObj.getFullYear()}. ${HUN_MONTHS_SHORT[monObj.getMonth()]} ${monObj.getDate()} – ${satObj.getDate()}.`
          : `${monObj.getFullYear()}. ${HUN_MONTHS_SHORT[monObj.getMonth()]} ${monObj.getDate()}. – ${HUN_MONTHS_SHORT[satObj.getMonth()]} ${satObj.getDate()}.`;
        document.getElementById('weekRangeLabel').textContent = label;

        const dayTabsEl = document.getElementById('weekDayTabs');
        dayTabsEl.innerHTML = '';

        for (let i = 0; i < 6; i++) {
          const dStr = addDays(mondayStr, i);
          const dObj = parseDate(dStr);
          const isSelected = dStr === state.selectedDate;
          const isToday = dStr === TODAY_STR;
          const count = state.appointments.filter(a => a.date === dStr).length;

          const btn = document.createElement('button');
          btn.type = 'button';
          btn.className = isSelected
            ? 'flex flex-col items-center justify-center py-2 px-1 rounded-xl bg-rosegold-500 text-white shadow-xs transition cursor-pointer'
            : `flex flex-col items-center justify-center py-2 px-1 rounded-xl ${isToday ? 'bg-rosegold-50 border-rosegold-300 ring-1 ring-rosegold-400' : 'bg-ecru-50 hover:bg-ecru-100 border-ecru-200'} text-charcoal-800 border transition cursor-pointer`;

          const dotColor = count === 0
            ? (isSelected ? 'bg-white/45' : 'bg-emerald-500')
            : count <= 3
              ? (isSelected ? 'bg-white' : 'bg-amber-400')
              : (isSelected ? 'bg-white' : 'bg-rosegold-500');

          btn.innerHTML = `
            <span class="text-[11px] font-semibold uppercase ${isSelected ? 'text-rosegold-100' : 'text-charcoal-700'}">${HUN_DAYS_SHORT[dObj.getDay()]}</span>
            <span class="text-sm font-bold leading-tight my-0.5">${dObj.getDate()}</span>
            <span class="flex items-center gap-1 text-[10px] font-medium ${isSelected ? 'text-white' : 'text-charcoal-700'}">
              <span class="w-1.5 h-1.5 rounded-full ${dotColor}"></span>${count}
            </span>
            ${isToday ? `<span class="text-[9px] font-bold uppercase tracking-tighter ${isSelected ? 'text-rosegold-100' : 'text-rosegold-600'}">Ma</span>` : '<span class="h-[11px]"></span>'}
          `;
          btn.addEventListener('click', () => {
            state.selectedDate = dStr;
            renderWeekView();
          });
          dayTabsEl.appendChild(btn);
        }

        const dayAppts = state.appointments
          .filter(a => a.date === state.selectedDate)
          .sort((a, b) => timeToMinutes(a.startTime) - timeToMinutes(b.startTime));

        document.getElementById('selectedDayTitle').textContent = formatHungarianDateFull(state.selectedDate);
        document.getElementById('selectedDayTodayBadge').classList.toggle('hidden', state.selectedDate !== TODAY_STR);
        document.getElementById('selectedDaySummary').textContent = dayAppts.length === 0
          ? 'Nincs beírt vendég – szabad szalonnap'
          : `${dayAppts.length} beírt vendég ezen a napon`;

        const scheduleEl = document.getElementById('dayScheduleList');
        scheduleEl.innerHTML = '';

        const START_MIN = 8 * 60;       // 08:00
        const END_MIN = 19 * 60 + 30;   // 19:30
        const STEP = 30;

        let currentMin = START_MIN;
        while (currentMin <= END_MIN) {
          const startingAppt = dayAppts.find(a => timeToMinutes(a.startTime) === currentMin);

          if (startingAppt) {
            const client = getClientById(startingAppt.clientId);
            const clientName = client ? client.name : 'Ismeretlen vendég';
            const endTimeStr = minutesToTime(currentMin + startingAppt.duration);

            const row = document.createElement('button');
            row.type = 'button';
            row.className = startingAppt.completed
              ? 'w-full text-left p-3.5 bg-emerald-50/75 hover:bg-emerald-100/75 transition flex items-start justify-between gap-3 cursor-pointer'
              : 'w-full text-left p-3.5 bg-rosegold-50/85 hover:bg-rosegold-100/85 transition flex items-start justify-between gap-3 cursor-pointer';

            row.innerHTML = `
              <div class="flex items-start gap-3 min-w-0">
                <div class="shrink-0 w-16 pt-0.5">
                  <div class="text-sm font-bold text-charcoal-900">${startingAppt.startTime}</div>
                  <div class="text-[11px] font-medium text-charcoal-700">${endTimeStr}-ig</div>
                </div>
                <div class="min-w-0">
                  <div class="flex flex-wrap items-center gap-1.5">
                    <span class="font-bold text-sm sm:text-base text-charcoal-900 truncate">${escapeHtml(clientName)}</span>
                    <span class="text-xs font-semibold px-2 py-0.5 rounded-lg ${startingAppt.completed ? 'bg-emerald-200/80 text-emerald-900' : 'bg-rosegold-200/80 text-rosegold-700'}">
                      ${escapeHtml(startingAppt.service)} (${startingAppt.duration}p)
                    </span>
                    ${startingAppt.completed ? '<span class="text-[11px] font-bold text-emerald-700">✓ Teljesítve</span>' : ''}
                  </div>
                  ${startingAppt.note ? `<p class="text-xs text-charcoal-700 mt-1 line-clamp-1">${escapeHtml(startingAppt.note)}</p>` : ''}
                </div>
              </div>
              <span class="shrink-0 text-xs font-semibold text-rosegold-700 bg-white border border-ecru-200 px-2.5 py-1.5 rounded-xl self-center">
                Kezelés
              </span>
            `;

            row.addEventListener('click', () => openApptActionsModal(startingAppt.id));
            scheduleEl.appendChild(row);

            const spanMins = Math.max(STEP, Math.ceil(startingAppt.duration / STEP) * STEP);
            currentMin += spanMins;
          } else {
            const slotTime = minutesToTime(currentMin);
            const isHour = currentMin % 60 === 0;

            const freeRow = document.createElement('button');
            freeRow.type = 'button';
            freeRow.className = 'w-full text-left px-3.5 py-2.5 hover:bg-ecru-50 active:bg-rosegold-50 transition flex items-center justify-between gap-2 group cursor-pointer';
            freeRow.innerHTML = `
              <div class="flex items-center gap-3">
                <span class="w-16 text-xs ${isHour ? 'font-bold text-charcoal-800' : 'font-medium text-charcoal-700/75'}">${slotTime}</span>
                <span class="text-xs text-charcoal-700/70 group-hover:text-rosegold-700 font-medium">Szabad idősáv</span>
              </div>
              <span class="text-xs font-semibold text-rosegold-600 opacity-85 group-hover:opacity-100 bg-rosegold-50 group-hover:bg-rosegold-100 px-2.5 py-1 rounded-lg transition">
                + Beírás
              </span>
            `;

            freeRow.addEventListener('click', () => {
              openNewApptModal({
                date: state.selectedDate,
                startTime: slotTime,
                preselectClientId: state.preselectedClientId
              });
            });
            scheduleEl.appendChild(freeRow);

            currentMin += STEP;
          }
        }
      }

      // =========================================================
      // 2. HAVI NÉZET RENDERELÉSE
      // =========================================================
      function renderMonthView() {
        const { year, month } = state.monthCursor;
        document.getElementById('monthTitle').textContent = `${year}. ${HUN_MONTHS[month]}`;

        const gridEl = document.getElementById('monthGrid');
        gridEl.innerHTML = '';

        const firstDay = new Date(year, month, 1);
        const daysInMonth = new Date(year, month + 1, 0).getDate();
        const startOffset = firstDay.getDay() === 0 ? 6 : firstDay.getDay() - 1;

        for (let i = 0; i < startOffset; i++) {
          const empty = document.createElement('div');
          empty.className = 'min-h-[68px] sm:min-h-[78px] rounded-xl bg-ecru-50/60';
          gridEl.appendChild(empty);
        }

        for (let day = 1; day <= daysInMonth; day++) {
          const dStr = `${year}-${String(month + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
          const count = state.appointments.filter(a => a.date === dStr).length;
          const isToday = dStr === TODAY_STR;
          const isSunday = new Date(year, month, day).getDay() === 0;

          let badgeClass = 'bg-emerald-100 text-emerald-800';
          let cellBg = 'bg-white hover:bg-ecru-50 border-ecru-200';
          if (count >= 4) {
            badgeClass = 'bg-rosegold-500 text-white';
            cellBg = 'bg-rosegold-50/70 hover:bg-rosegold-100/70 border-rosegold-200';
          } else if (count >= 1) {
            badgeClass = 'bg-amber-100 text-amber-900';
            cellBg = 'bg-amber-50/40 hover:bg-amber-50/80 border-ecru-200';
          }

          const cell = document.createElement('button');
          cell.type = 'button';
          cell.className = `min-h-[68px] sm:min-h-[78px] p-1.5 sm:p-2 rounded-xl border ${cellBg} ${isToday ? 'ring-2 ring-rosegold-500' : ''} flex flex-col justify-between items-start text-left transition cursor-pointer`;

          cell.innerHTML = `
            <div class="w-full flex items-center justify-between">
              <span class="text-xs sm:text-sm font-bold ${isSunday ? 'text-rosegold-600' : 'text-charcoal-900'}">${day}</span>
              ${isToday ? '<span class="text-[9px] font-bold uppercase text-rosegold-600">Ma</span>' : ''}
            </div>
            <div class="w-full">
              <span class="inline-block w-full text-center text-[10px] sm:text-[11px] font-semibold px-1 py-0.5 rounded-lg ${badgeClass} truncate">
                ${count === 0 ? 'Szabad' : `${count} vendég`}
              </span>
            </div>
          `;

          cell.addEventListener('click', () => {
            state.selectedDate = dStr;
            setActiveTab('week');
          });

          gridEl.appendChild(cell);
        }
      }

      // =========================================================
      // 3. VENDÉGEK / VENDÉGKÁRTYÁK + BIZTONSÁGI MENTÉS
      // =========================================================
      function updateBackupSummaryUI() {
        const badge = document.getElementById('backupStatsBadge');
        const lastLabel = document.getElementById('lastBackupLabel');
        if (badge) {
          badge.textContent = `${state.clients.length} vendég • ${state.appointments.length} időpont`;
        }
        if (lastLabel) {
          try {
            const savedAt = localStorage.getItem(KEYS.LAST_BACKUP);
            lastLabel.textContent = savedAt
              ? `Utolsó mentés: ${savedAt}`
              : 'Utolsó mentés: még nem készült ezen az eszközön';
          } catch (_) {
            lastLabel.textContent = 'Utolsó mentés: helyi fájlba menthető';
          }
        }
      }

      function renderClientsView() {
        updateBackupSummaryUI();

        const query = document.getElementById('clientSearchInput').value.trim().toLowerCase();
        const listEl = document.getElementById('clientsList');
        listEl.innerHTML = '';

        const filtered = state.clients.filter(c => {
          if (!query) return true;
          return (
            c.name.toLowerCase().includes(query) ||
            (c.contact && c.contact.toLowerCase().includes(query)) ||
            (c.formulaCut && c.formulaCut.toLowerCase().includes(query)) ||
            (c.hairTypeInfo && c.hairTypeInfo.toLowerCase().includes(query)) ||
            (c.paymentNote && c.paymentNote.toLowerCase().includes(query))
          );
        });

        if (filtered.length === 0) {
          listEl.innerHTML = `
            <div class="bg-white border border-ecru-200 rounded-2xl p-6 text-center text-sm text-charcoal-700">
              Nincs találat a keresésre. Adj hozzá új vendéget a <strong>+ Új vendég</strong> gombbal!
            </div>
          `;
          return;
        }

        filtered.forEach(client => {
          const card = document.createElement('article');
          card.className = 'bg-white border border-ecru-200 rounded-2xl p-4 shadow-sm space-y-3';
          card.innerHTML = renderClientFiveFieldsHtml(client) + `
            <div class="grid grid-cols-2 gap-2 pt-2 border-t border-ecru-200">
              <button type="button" data-edit-client="${client.id}" class="py-2.5 px-3 rounded-xl bg-ecru-100 hover:bg-ecru-200 text-charcoal-900 font-semibold text-xs sm:text-sm transition cursor-pointer">
                Szerkesztés
              </button>
              <button type="button" data-book-client="${client.id}" class="py-2.5 px-3 rounded-xl bg-rosegold-500 hover:bg-rosegold-600 text-white font-semibold text-xs sm:text-sm shadow-xs transition cursor-pointer">
                Következő időpont
              </button>
            </div>
          `;
          listEl.appendChild(card);
        });

        listEl.querySelectorAll('[data-edit-client]').forEach(btn => {
          btn.addEventListener('click', () => openClientFormModal(btn.getAttribute('data-edit-client')));
        });

        listEl.querySelectorAll('[data-book-client]').forEach(btn => {
          btn.addEventListener('click', () => {
            const clientId = btn.getAttribute('data-book-client');
            state.preselectedClientId = clientId;
            updatePreselectedBanner();
            setActiveTab('week');
            showToast('Válassz egy szabad idősávot a heti naptárban!');
          });
        });
      }

      function renderClientFiveFieldsHtml(client) {
        const dialablePhone = extractDialablePhone(client.contact);
        const callButtonHtml = dialablePhone
          ? `<a href="tel:${escapeHtml(dialablePhone)}" class="inline-flex items-center gap-1.5 text-xs font-semibold text-emerald-800 bg-emerald-50 hover:bg-emerald-100 border border-emerald-200 px-2.5 py-1.5 rounded-xl transition shrink-0" title="Telefonhívás indítása: ${escapeHtml(dialablePhone)}">
              <svg class="w-3.5 h-3.5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
              </svg>
              <span>Hívás</span>
            </a>`
          : '';

        return `
          <div class="space-y-2 text-xs sm:text-sm">
            <!-- 1. Név + telefonszám + egyérintéses Hívás gomb -->
            <div class="flex flex-wrap items-center justify-between gap-2 pb-1.5 border-b border-ecru-100">
              <div class="min-w-0">
                <span class="text-[10px] font-bold uppercase tracking-wider text-rosegold-600 block">1. Név + telefonszám</span>
                <h3 class="text-base font-bold text-charcoal-900">${escapeHtml(client.name)}</h3>
                <span class="text-xs font-medium text-charcoal-700">${escapeHtml(client.contact || 'Nincs megadva')}</span>
              </div>
              ${callButtonHtml}
            </div>

            <!-- 2. Utolsó alkalom & szolgáltatás -->
            <div class="bg-ecru-50 rounded-xl px-3 py-2">
              <span class="text-[10px] font-bold uppercase tracking-wider text-charcoal-700 block">2. Utolsó alkalom &amp; szolgáltatás</span>
              <span class="font-semibold text-charcoal-900">${escapeHtml(client.lastVisit || 'Még nincs rögzítve')}</span>
            </div>

            <!-- 3. Hajfestési recept / keverés / vágási fazon -->
            <div class="bg-rosegold-50/75 border border-rosegold-200/70 rounded-xl px-3 py-2">
              <span class="text-[10px] font-bold uppercase tracking-wider text-rosegold-700 block">3. Hajfestési recept / keverés / vágási fazon</span>
              <span class="font-medium text-charcoal-900">${escapeHtml(client.formulaCut || 'Nincs rögzített recept')}</span>
            </div>

            <!-- 4. Hajtípus / érzékenység / fejbőr infó -->
            <div class="bg-amber-50/60 border border-amber-200/60 rounded-xl px-3 py-2">
              <span class="text-[10px] font-bold uppercase tracking-wider text-amber-800 block">4. Hajtípus / érzékenység / fejbőr infó</span>
              <span class="text-charcoal-800">${escapeHtml(client.hairTypeInfo || 'Nincs külön jelzés')}</span>
            </div>

            <!-- 5. Anyagköltség / fizetés / megjegyzés -->
            <div class="bg-ecru-50 rounded-xl px-3 py-2">
              <span class="text-[10px] font-bold uppercase tracking-wider text-charcoal-700 block">5. Anyagköltség / fizetés / megjegyzés</span>
              <span class="font-medium text-charcoal-900">${escapeHtml(client.paymentNote || 'Rendben')}</span>
            </div>
          </div>
        `;
      }

      // =========================================================
      // BIZTONSÁGI MENTÉS LETÖLTÉSE ÉS VISSZATÖLTÉSE (JSON)
      // =========================================================
      function exportBackupJson() {
        try {
          const now = new Date();
          const datePart = formatDateStr(now);
          const timePart = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;

          const backupPayload = {
            app: 'FodrászNaptár PRO',
            version: 1,
            exportedAt: `${datePart} ${timePart}`,
            clients: state.clients,
            appointments: state.appointments,
            serviceTemplates: state.serviceTemplates
          };

          const jsonStr = JSON.stringify(backupPayload, null, 2);
          const blob = new Blob([jsonStr], { type: 'application/json;charset=utf-8' });
          const url = URL.createObjectURL(blob);

          const link = document.createElement('a');
          link.href = url;
          link.download = `fodrasznaptar-mentes-${datePart}.json`;
          document.body.appendChild(link);
          link.click();
          document.body.removeChild(link);
          setTimeout(() => URL.revokeObjectURL(url), 1000);

          try {
            localStorage.setItem(KEYS.LAST_BACKUP, `${formatHungarianDateDot(datePart)} ${timePart}`);
          } catch (_) {}

          updateBackupSummaryUI();
          showToast(`Biztonsági mentés letöltve (${state.clients.length} vendég)!`);
        } catch (err) {
          console.error('Mentési hiba:', err);
          showToast('Nem sikerült létrehozni a mentési fájlt.');
        }
      }

      function handleBackupFileSelected(event) {
        const file = event.target.files && event.target.files[0];
        event.target.value = '';
        if (!file) return;

        const reader = new FileReader();
        reader.onload = function (e) {
          try {
            const parsed = JSON.parse(String(e.target.result || ''));
            if (!parsed || !Array.isArray(parsed.clients) || !Array.isArray(parsed.appointments)) {
              showToast('Érvénytelen mentési fájl – nem FodrászNaptár PRO formátum.');
              return;
            }

            const restoredClients = parsed.clients;
            const restoredAppts = parsed.appointments;
            const restoredTemplates = Array.isArray(parsed.serviceTemplates) && parsed.serviceTemplates.length > 0
              ? parsed.serviceTemplates
              : state.serviceTemplates;

            showToast(
              `Visszatöltöd a mentést (${restoredClients.length} vendég, ${restoredAppts.length} időpont)? A jelenlegi adatok felülíródnak.`,
              {
                label: 'Igen, visszatöltés',
                onConfirm: () => {
                  state.clients = restoredClients;
                  state.appointments = restoredAppts;
                  state.serviceTemplates = restoredTemplates;
                  state.preselectedClientId = null;
                  saveState();
                  updatePreselectedBanner();
                  renderAll();
                  showToast(`Sikeresen visszaállítva: ${restoredClients.length} vendég és ${restoredAppts.length} időpont!`);
                }
              }
            );
          } catch (err) {
            console.error('Fájl olvasási hiba:', err);
            showToast('Hibás vagy sérült JSON fájl, nem sikerült beolvasni.');
          }
        };
        reader.onerror = function () {
          showToast('Nem sikerült megnyitni a kiválasztott fájlt.');
        };
        reader.readAsText(file, 'utf-8');
      }

      document.getElementById('btnExportBackup').addEventListener('click', exportBackupJson);
      document.getElementById('btnImportBackup').addEventListener('click', () => {
        document.getElementById('inputBackupFile').click();
      });
      document.getElementById('inputBackupFile').addEventListener('change', handleBackupFileSelected);

      // =========================================================
      // GYORS FODRÁSZ-SABLONOK (EGY ÉRINTÉS + KEZELŐ)
      // =========================================================
      function renderQuickTemplateChips() {
        const container = document.getElementById('quickTemplateChips');
        const currentName = document.getElementById('apptServiceName').value.trim();
        const currentDuration = Number(document.getElementById('apptServiceDuration').value) || 0;
        container.innerHTML = '';

        if (state.serviceTemplates.length === 0) {
          container.innerHTML = '<span class="text-xs text-charcoal-700/75">Nincs mentett gyors sablon. Kattints a „Sablonok kezelése” gombra!</span>';
          return;
        }

        state.serviceTemplates.forEach(tpl => {
          const isSelected = tpl.name === currentName && Number(tpl.duration) === currentDuration;
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.className = isSelected
            ? 'px-3 py-2 rounded-xl text-xs font-semibold bg-rosegold-500 text-white border border-rosegold-600 shadow-xs transition cursor-pointer'
            : 'px-3 py-2 rounded-xl text-xs font-semibold bg-white hover:bg-rosegold-50 text-charcoal-800 border border-ecru-200 hover:border-rosegold-200 transition cursor-pointer';
          btn.textContent = `${tpl.name} (${tpl.duration}p)`;
          btn.addEventListener('click', () => {
            document.getElementById('apptServiceName').value = tpl.name;
            document.getElementById('apptServiceDuration').value = tpl.duration;
            renderQuickTemplateChips();
          });
          container.appendChild(btn);
        });
      }

      function renderTemplateEditorList() {
        const listEl = document.getElementById('templateEditorList');
        listEl.innerHTML = '';

        if (state.serviceTemplates.length === 0) {
          listEl.innerHTML = `
            <div class="bg-ecru-50 border border-ecru-200 rounded-2xl p-4 text-center text-xs text-charcoal-700">
              Még nincs gyors sablonod. Adj hozzá egyet felül!
            </div>
          `;
          return;
        }

        state.serviceTemplates.forEach(tpl => {
          const row = document.createElement('div');
          row.className = 'bg-ecru-50 border border-ecru-200 rounded-2xl p-2.5 flex items-center gap-2';
          row.innerHTML = `
            <div class="flex-1 min-w-0">
              <label class="sr-only">Sablon neve</label>
              <input type="text" data-tpl-name="${tpl.id}" value="${escapeHtml(tpl.name)}" placeholder="Szolgáltatás neve" class="w-full bg-white border border-ecru-200 focus:border-rosegold-500 rounded-xl px-2.5 py-2 text-xs sm:text-sm font-medium outline-none" />
            </div>
            <div class="w-20 shrink-0">
              <label class="sr-only">Időtartam percben</label>
              <div class="relative">
                <input type="number" min="15" max="420" step="15" data-tpl-duration="${tpl.id}" value="${tpl.duration}" class="w-full bg-white border border-ecru-200 focus:border-rosegold-500 rounded-xl pl-2.5 pr-6 py-2 text-xs sm:text-sm font-semibold outline-none" />
                <span class="text-[11px] text-charcoal-700 absolute right-2 top-2.5 pointer-events-none">p</span>
              </div>
            </div>
            <button type="button" data-tpl-save="${tpl.id}" class="p-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold shrink-0 transition cursor-pointer" title="Módosítás mentése">
              Ment
            </button>
            <button type="button" data-tpl-delete="${tpl.id}" class="p-2 rounded-xl bg-rose-50 hover:bg-rose-100 border border-rose-200 text-rose-800 text-xs font-semibold shrink-0 transition cursor-pointer" title="Sablon törlése" aria-label="Sablon törlése">
              ✕
            </button>
          `;
          listEl.appendChild(row);
        });

        listEl.querySelectorAll('[data-tpl-save]').forEach(btn => {
          btn.addEventListener('click', () => {
            const id = btn.getAttribute('data-tpl-save');
            const nameInput = listEl.querySelector(`[data-tpl-name="${id}"]`);
            const durInput = listEl.querySelector(`[data-tpl-duration="${id}"]`);
            const newName = nameInput.value.trim();
            const newDur = Math.max(15, Math.min(420, Number(durInput.value) || 60));

            if (!newName) {
              showToast('Add meg a sablon nevét!');
              nameInput.focus();
              return;
            }

            const idx = state.serviceTemplates.findIndex(t => t.id === id);
            if (idx !== -1) {
              state.serviceTemplates[idx] = { id, name: newName, duration: newDur };
              saveState();
              renderQuickTemplateChips();
              renderTemplateEditorList();
              showToast(`Sablon frissítve: ${newName} (${newDur} perc)`);
            }
          });
        });

        listEl.querySelectorAll('[data-tpl-delete]').forEach(btn => {
          btn.addEventListener('click', () => {
            const id = btn.getAttribute('data-tpl-delete');
            state.serviceTemplates = state.serviceTemplates.filter(t => t.id !== id);
            saveState();
            renderQuickTemplateChips();
            renderTemplateEditorList();
            showToast('Sablon törölve.');
          });
        });
      }

      document.getElementById('btnOpenTemplateManager').addEventListener('click', () => {
        renderTemplateEditorList();
        openModal('modalTemplates');
      });

      document.getElementById('formAddTemplate').addEventListener('submit', (e) => {
        e.preventDefault();
        const nameEl = document.getElementById('newTplName');
        const durEl = document.getElementById('newTplDuration');
        const name = nameEl.value.trim();
        const duration = Math.max(15, Math.min(420, Number(durEl.value) || 60));
        if (!name) return;

        const newTpl = {
          id: 'ftpl_' + Date.now(),
          name,
          duration
        };
        state.serviceTemplates.push(newTpl);
        saveState();

        document.getElementById('apptServiceName').value = newTpl.name;
        document.getElementById('apptServiceDuration').value = newTpl.duration;

        nameEl.value = '';
        durEl.value = '60';
        renderTemplateEditorList();
        renderQuickTemplateChips();
        showToast(`Új sablon mentve: ${newTpl.name} (${newTpl.duration} perc)`);
      });

      document.getElementById('btnResetTemplates').addEventListener('click', () => {
        state.serviceTemplates = getDefaultServiceTemplates();
        saveState();
        renderTemplateEditorList();
        renderQuickTemplateChips();
        showToast('Alapértelmezett fodrász sablonok visszaállítva.');
      });

      document.getElementById('apptServiceName').addEventListener('input', renderQuickTemplateChips);
      document.getElementById('apptServiceDuration').addEventListener('input', renderQuickTemplateChips);

      // =========================================================
      // ÚJ IDŐPONT / ÁTTÉTEL MODÁL LOGIKA
      // =========================================================
      function populateTimeOptions() {
        const select = document.getElementById('apptTime');
        select.innerHTML = '';
        for (let mins = 8 * 60; mins <= 19 * 60 + 30; mins += 30) {
          const t = minutesToTime(mins);
          const opt = document.createElement('option');
          opt.value = t;
          opt.textContent = t;
          select.appendChild(opt);
        }
      }

      function populateClientSelect(selectedId = null, filterText = '') {
        const select = document.getElementById('apptClientSelect');
        const hintEl = document.getElementById('apptClientCountHint');
        const query = filterText.trim().toLowerCase();

        select.innerHTML = '<option value="__NEW__">+ Új vendég beírása...</option>';

        const matchingClients = state.clients.filter(c => {
          if (!query) return true;
          return (
            c.name.toLowerCase().includes(query) ||
            (c.contact && c.contact.toLowerCase().includes(query))
          );
        });

        matchingClients.forEach(c => {
          const opt = document.createElement('option');
          opt.value = c.id;
          opt.textContent = `${c.name}${c.contact ? ` (${c.contact})` : ''}`;
          select.appendChild(opt);
        });

        hintEl.textContent = query
          ? `${matchingClients.length} találat`
          : `${state.clients.length} mentett vendég`;

        if (selectedId && matchingClients.some(c => c.id === selectedId)) {
          select.value = selectedId;
        } else if (matchingClients.length > 0 && selectedId !== '__NEW__') {
          select.value = matchingClients[0].id;
        } else {
          select.value = '__NEW__';
        }

        toggleNewClientInlineFields();
      }

      function toggleNewClientInlineFields() {
        const val = document.getElementById('apptClientSelect').value;
        const inlineBox = document.getElementById('newClientInlineFields');
        const nameInput = document.getElementById('apptNewClientName');
        const isNew = val === '__NEW__';
        inlineBox.classList.toggle('hidden', !isNew);
        nameInput.required = isNew;
      }

      function openNewApptModal({ date, startTime = '09:00', preselectClientId = null, editAppt = null }) {
        document.getElementById('apptEditId').value = editAppt ? editAppt.id : '';
        document.getElementById('modalApptTitle').textContent = editAppt ? 'Időpont áttétele / módosítása' : '+ Új időpont';

        document.getElementById('apptDate').value = editAppt ? editAppt.date : date;
        document.getElementById('apptTime').value = editAppt ? editAppt.startTime : startTime;

        const quickFilterEl = document.getElementById('apptClientQuickFilter');
        quickFilterEl.value = '';

        const targetClientId = editAppt ? editAppt.clientId : preselectClientId;
        populateClientSelect(targetClientId, '');

        document.getElementById('apptNewClientName').value = '';
        document.getElementById('apptNewClientPhone').value = '';

        if (editAppt) {
          document.getElementById('apptServiceName').value = editAppt.service;
          document.getElementById('apptServiceDuration').value = editAppt.duration;
          document.getElementById('apptNote').value = editAppt.note || '';
        } else {
          const defaultTpl = state.serviceTemplates[0] || { name: 'Női vágás & szárítás', duration: 60 };
          document.getElementById('apptServiceName').value = defaultTpl.name;
          document.getElementById('apptServiceDuration').value = defaultTpl.duration;
          document.getElementById('apptNote').value = '';
        }

        renderQuickTemplateChips();
        openModal('modalNewAppt');
      }

      document.getElementById('apptClientQuickFilter').addEventListener('input', (e) => {
        populateClientSelect(null, e.target.value);
      });

      document.getElementById('apptClientSelect').addEventListener('change', toggleNewClientInlineFields);

      document.getElementById('formNewAppt').addEventListener('submit', (e) => {
        e.preventDefault();

        const editId = document.getElementById('apptEditId').value;
        const date = document.getElementById('apptDate').value;
        const startTime = document.getElementById('apptTime').value;
        const clientSelectVal = document.getElementById('apptClientSelect').value;
        const service = document.getElementById('apptServiceName').value.trim();
        const duration = Math.max(15, Math.min(420, Number(document.getElementById('apptServiceDuration').value) || 60));
        const note = document.getElementById('apptNote').value.trim();

        if (!service) return;

        let clientId = clientSelectVal;

        if (clientSelectVal === '__NEW__') {
          const newName = document.getElementById('apptNewClientName').value.trim();
          const newPhone = document.getElementById('apptNewClientPhone').value.trim();
          if (!newName) return;

          const newClient = {
            id: 'fc_' + Date.now(),
            name: newName,
            contact: newPhone,
            lastVisit: 'Még nincs lezárt alkalom',
            formulaCut: note || '',
            hairTypeInfo: '',
            paymentNote: 'Rendben'
          };
          state.clients.unshift(newClient);
          clientId = newClient.id;
        }

        if (editId) {
          const idx = state.appointments.findIndex(a => a.id === editId);
          if (idx !== -1) {
            state.appointments[idx] = {
              ...state.appointments[idx],
              date,
              startTime,
              clientId,
              service,
              duration,
              note
            };
          }
          showToast('Időpont áttéve / frissítve!');
        } else {
          state.appointments.push({
            id: 'fa_' + Date.now(),
            date,
            startTime,
            duration,
            clientId,
            service,
            note,
            completed: false
          });
          showToast('Új időpont elmentve!');
        }

        state.preselectedClientId = null;
        updatePreselectedBanner();

        state.selectedDate = date;
        saveState();
        closeModal('modalNewAppt');
        renderAll();
      });

      // =========================================================
      // FOGLALT IDŐPONT MŰVELETI KÁRTYA
      // =========================================================
      function openApptActionsModal(apptId) {
        const appt = state.appointments.find(a => a.id === apptId);
        if (!appt) return;

        state.activeActionApptId = apptId;
        const client = getClientById(appt.clientId);
        const endTime = minutesToTime(timeToMinutes(appt.startTime) + appt.duration);

        document.getElementById('actionApptBadge').textContent = appt.completed ? 'Teljesített időpont' : 'Foglalt időpont';
        document.getElementById('actionApptClient').textContent = client ? client.name : 'Ismeretlen vendég';
        document.getElementById('actionApptMeta').textContent = `${formatHungarianDateFull(appt.date)} • ${appt.startTime}–${endTime} • ${appt.service} (${appt.duration} perc)`;

        const noteBox = document.getElementById('actionApptNoteBox');
        noteBox.innerHTML = appt.note
          ? `<strong>Megjegyzés:</strong> ${escapeHtml(appt.note)}`
          : '<span class="text-charcoal-700/75">Nincs külön megjegyzés ehhez az időponthoz.</span>';

        const quickInfo = document.getElementById('actionClientQuickInfo');
        if (client) {
          quickInfo.innerHTML = `
            <div><strong>Festékrecept / fazon:</strong> ${escapeHtml(client.formulaCut || 'Nincs megadva')}</div>
            <div><strong>Hajtípus / fejbőr:</strong> ${escapeHtml(client.hairTypeInfo || 'Nincs jelzés')}</div>
            <div><strong>Anyagköltség / fizetés:</strong> ${escapeHtml(client.paymentNote || 'Rendben')}</div>
          `;
        } else {
          quickInfo.innerHTML = '';
        }

        const btnComplete = document.getElementById('btnActionComplete');
        btnComplete.classList.toggle('hidden', appt.completed);

        openModal('modalApptActions');
      }

      document.getElementById('btnActionOpenCard').addEventListener('click', () => {
        const appt = state.appointments.find(a => a.id === state.activeActionApptId);
        if (!appt) return;
        const client = getClientById(appt.clientId);
        if (!client) return;

        closeModal('modalApptActions');
        openClientViewModal(client.id);
      });

      document.getElementById('btnActionComplete').addEventListener('click', () => {
        const appt = state.appointments.find(a => a.id === state.activeActionApptId);
        if (!appt) return;

        appt.completed = true;
        const client = getClientById(appt.clientId);
        if (client) {
          client.lastVisit = `${formatHungarianDateDot(appt.date)} – ${appt.service} (${appt.duration}p)`;
        }

        saveState();
        closeModal('modalApptActions');
        renderAll();
        showToast('Időpont lezárva, vendégkártya frissítve!');
      });

      document.getElementById('btnActionMove').addEventListener('click', () => {
        const appt = state.appointments.find(a => a.id === state.activeActionApptId);
        if (!appt) return;
        closeModal('modalApptActions');
        openNewApptModal({ editAppt: appt });
      });

      document.getElementById('btnActionDelete').addEventListener('click', () => {
        const apptId = state.activeActionApptId;
        if (!apptId) return;
        closeModal('modalApptActions');

        showToast('Biztosan törlöd / lemondod ezt az időpontot?', {
          label: 'Igen, törlés',
          onConfirm: () => {
            state.appointments = state.appointments.filter(a => a.id !== apptId);
            saveState();
            renderAll();
            showToast('Időpont törölve, a sáv újra szabad.');
          }
        });
      });

      // =========================================================
      // VENDÉGKÁRTYA MEGTEKINTÉS ÉS SZERKESZTÉS MODÁLOK
      // =========================================================
      function openClientViewModal(clientId) {
        const client = getClientById(clientId);
        if (!client) return;

        const body = document.getElementById('clientViewBody');
        body.innerHTML = renderClientFiveFieldsHtml(client) + `
          <div class="grid grid-cols-2 gap-2 pt-3 mt-3 border-t border-ecru-200">
            <button type="button" id="btnViewModalEdit" class="py-2.5 px-3 rounded-xl bg-ecru-100 hover:bg-ecru-200 text-charcoal-900 font-semibold text-sm transition cursor-pointer">
              Szerkesztés
            </button>
            <button type="button" id="btnViewModalBook" class="py-2.5 px-3 rounded-xl bg-rosegold-500 hover:bg-rosegold-600 text-white font-semibold text-sm shadow-xs transition cursor-pointer">
              Következő időpont
            </button>
          </div>
        `;

        document.getElementById('btnViewModalEdit').addEventListener('click', () => {
          closeModal('modalClientView');
          openClientFormModal(client.id);
        });

        document.getElementById('btnViewModalBook').addEventListener('click', () => {
          closeModal('modalClientView');
          state.preselectedClientId = client.id;
          updatePreselectedBanner();
          setActiveTab('week');
          showToast('Válassz egy szabad idősávot a heti naptárban!');
        });

        openModal('modalClientView');
      }

      function openClientFormModal(clientId = null) {
        const client = clientId ? getClientById(clientId) : null;
        document.getElementById('clientEditId').value = client ? client.id : '';
        document.getElementById('modalClientTitle').textContent = client ? 'Vendégkártya szerkesztése' : '+ Új vendégkártya';

        document.getElementById('clientName').value = client ? client.name : '';
        document.getElementById('clientContact').value = client ? (client.contact || '') : '';
        document.getElementById('clientLastVisit').value = client ? (client.lastVisit || '') : '';
        document.getElementById('clientFormulaCut').value = client ? (client.formulaCut || '') : '';
        document.getElementById('clientHairTypeInfo').value = client ? (client.hairTypeInfo || '') : '';
        document.getElementById('clientPaymentNote').value = client ? (client.paymentNote || 'Rendben') : 'Rendben';

        openModal('modalClientForm');
      }

      document.getElementById('formClient').addEventListener('submit', (e) => {
        e.preventDefault();
        const editId = document.getElementById('clientEditId').value;
        const name = document.getElementById('clientName').value.trim();
        if (!name) return;

        const payload = {
          name,
          contact: document.getElementById('clientContact').value.trim(),
          lastVisit: document.getElementById('clientLastVisit').value.trim(),
          formulaCut: document.getElementById('clientFormulaCut').value.trim(),
          hairTypeInfo: document.getElementById('clientHairTypeInfo').value.trim(),
          paymentNote: document.getElementById('clientPaymentNote').value.trim()
        };

        if (editId) {
          const idx = state.clients.findIndex(c => c.id === editId);
          if (idx !== -1) {
            state.clients[idx] = { ...state.clients[idx], ...payload };
          }
          showToast('Vendégkártya frissítve!');
        } else {
          state.clients.unshift({
            id: 'fc_' + Date.now(),
            ...payload
          });
          showToast('Új vendégkártya létrehozva!');
        }

        saveState();
        closeModal('modalClientForm');
        renderAll();
      });

      // =========================================================
      // NAVIGÁCIÓS ÉS GOMB ESEMÉNYEK (MA UGRÁS + HÓNAP + KERESŐ)
      // =========================================================
      document.getElementById('tabWeek').addEventListener('click', () => setActiveTab('week'));
      document.getElementById('tabMonth').addEventListener('click', () => setActiveTab('month'));
      document.getElementById('tabClients').addEventListener('click', () => setActiveTab('clients'));

      document.getElementById('btnPrevWeek').addEventListener('click', () => {
        state.selectedDate = addDays(state.selectedDate, -7);
        renderWeekView();
      });
      document.getElementById('btnNextWeek').addEventListener('click', () => {
        state.selectedDate = addDays(state.selectedDate, 7);
        renderWeekView();
      });
      document.getElementById('btnTodayWeek').addEventListener('click', () => {
        state.selectedDate = TODAY_STR;
        renderWeekView();
        showToast('Ugrás a mai napra.');
      });

      document.getElementById('btnQuickNewAppt').addEventListener('click', () => {
        openNewApptModal({
          date: state.selectedDate,
          startTime: '09:00',
          preselectClientId: state.preselectedClientId
        });
      });

      document.getElementById('btnPrevMonth').addEventListener('click', () => {
        let { year, month } = state.monthCursor;
        month -= 1;
        if (month < 0) {
          month = 11;
          year -= 1;
        }
        state.monthCursor = { year, month };
        renderMonthView();
      });
      document.getElementById('btnNextMonth').addEventListener('click', () => {
        let { year, month } = state.monthCursor;
        month += 1;
        if (month > 11) {
          month = 0;
          year += 1;
        }
        state.monthCursor = { year, month };
        renderMonthView();
      });
      document.getElementById('btnCurrentMonth').addEventListener('click', () => {
        const now = parseDate(TODAY_STR);
        state.monthCursor = { year: now.getFullYear(), month: now.getMonth() };
        state.selectedDate = TODAY_STR;
        renderMonthView();
        showToast('Aktuális hónap megjelenítve.');
      });

      document.getElementById('clientSearchInput').addEventListener('input', renderClientsView);
      document.getElementById('btnNewClient').addEventListener('click', () => openClientFormModal(null));

      document.getElementById('btnClearPreselect').addEventListener('click', () => {
        state.preselectedClientId = null;
        updatePreselectedBanner();
      });

      document.getElementById('btnResetDemo').addEventListener('click', () => {
        showToast('Visszaállítod az eredeti fodrász mintaadatokat?', {
          label: 'Visszaállítás',
          onConfirm: () => {
            const now = parseDate(TODAY_STR);
            state.clients = getDefaultClients();
            state.appointments = getDefaultAppointments();
            state.serviceTemplates = getDefaultServiceTemplates();
            state.selectedDate = TODAY_STR;
            state.monthCursor = { year: now.getFullYear(), month: now.getMonth() };
            state.preselectedClientId = null;
            saveState();
            updatePreselectedBanner();
            renderAll();
            showToast('Mintaadatok és sablonok visszaállítva!');
          }
        });
      });

      function renderAll() {
        renderWeekView();
        renderMonthView();
        renderClientsView();
      }

      // =========================================================
      // INDÍTÁS
      // =========================================================
      loadState();
      populateTimeOptions();
      updatePreselectedBanner();
      setActiveTab('week');
    })();
  </script>
</body>
</html>
