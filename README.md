# Ask-the-Panchang
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Digital Panchang 2027</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter + Devanagari/Regional fallback -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Noto Sans Devanagari', 'Noto Sans Tamil', 'Noto Sans Bengali', 'Noto Sans Malayalam', 'Noto Sans Gujarati', 'Noto Sans Gurmukhi', 'Noto Sans Kannada', sans-serif;
    }
    @keyframes pulse-dot {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.4; transform: scale(1.25); }
    }
    .live-dot {
      animation: pulse-dot 2s infinite;
    }
    .chat-scroll::-webkit-scrollbar {
      width: 6px;
    }
    .chat-scroll::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    .chat-scroll::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 999px;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 min-h-screen flex flex-col">

  <!-- Main Container -->
  <div class="w-full max-w-7xl mx-auto px-3 sm:px-6 py-4 sm:py-6 flex-1 space-y-6">

    <!-- Header + Live Daily Auto-Updating Banner -->
    <header class="bg-gradient-to-br from-emerald-950 via-emerald-900 to-teal-900 text-white rounded-3xl shadow-xl overflow-hidden border border-emerald-800/60">
      <!-- Top Row: Branding + Language Switcher + Live Clock -->
      <div class="px-5 py-6 sm:px-8 sm:py-7 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-5">
        <div>
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 border border-white/20 text-amber-300 text-xs font-semibold tracking-wide uppercase mb-2.5">
            <span class="w-2 h-2 rounded-full bg-emerald-400 live-dot"></span>
            <span id="uiLiveBadge">Daily Mode • Updates Automatically</span>
          </div>
          <h1 class="text-2xl sm:text-4xl font-extrabold tracking-tight">
            <span id="uiAppTitle">Digital Panchang</span> <span class="text-amber-400">2027</span>
          </h1>
          <p id="uiAppSubtitle" class="text-emerald-100 text-sm sm:text-base mt-1">
            Public Indian Calendar, Festivals, Ekadashi Dates &amp; Era Guide
          </p>
        </div>

        <!-- Language Switcher + Live Device Clock -->
        <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3 shrink-0">
          <!-- 9-Language Selector -->
          <div class="bg-white/10 backdrop-blur-sm border border-amber-400/40 rounded-2xl px-4 py-2.5 flex flex-col gap-1">
            <label for="langSelect" id="uiLangLabel" class="text-[10px] uppercase tracking-wider text-amber-300 font-bold">
              Language / भाषा
            </label>
            <select
              id="langSelect"
              aria-label="Select language"
              class="bg-emerald-950 text-white text-sm font-semibold rounded-xl px-3 py-1.5 border border-white/20 outline-none focus:ring-2 focus:ring-amber-400 cursor-pointer"
            >
              <option value="en">English</option>
              <option value="hi">हिन्दी (Hindi)</option>
              <option value="ta">தமிழ் (Tamil)</option>
              <option value="bn">বাংলা (Bengali)</option>
              <option value="ml">മലയാളം (Malayalam)</option>
              <option value="gu">ગુજરાતી (Gujarati)</option>
              <option value="pa">ਪੰਜਾਬੀ (Punjabi)</option>
              <option value="kn">ಕನ್ನಡ (Kannada)</option>
              <option value="mr">मराठी (Marathi)</option>
            </select>
          </div>

          <!-- Live Clock Widget -->
          <div class="bg-white/10 backdrop-blur-sm border border-white/15 rounded-2xl px-4 py-3 text-left sm:text-right shrink-0">
            <div id="uiLiveClockLabel" class="text-[11px] uppercase tracking-wider text-emerald-200 font-semibold">Live Device Time</div>
            <div id="liveClock" class="text-xl sm:text-2xl font-bold tabular-nums text-white mt-0.5">--:--:--</div>
            <div id="liveDateShort" class="text-xs text-amber-200 font-medium mt-0.5">Loading...</div>
          </div>
        </div>
      </div>

      <!-- Daily Highlight Strip -->
      <div class="bg-emerald-950/70 border-t border-white/10 px-5 py-4 sm:px-8 grid grid-cols-1 md:grid-cols-3 gap-4 items-center">
        <div class="flex items-start gap-3">
          <div class="w-10 h-10 rounded-xl bg-amber-500/20 border border-amber-400/40 flex items-center justify-center text-amber-300 shrink-0 text-lg">
            ☀
          </div>
          <div>
            <div id="uiTodayHighlightLabel" class="text-[11px] uppercase tracking-wider text-emerald-300 font-semibold">Today's Highlight</div>
            <div id="todayFullLabel" class="text-sm sm:text-base font-bold text-white">--</div>
            <div id="todayStatusNote" class="text-xs text-emerald-200/90 mt-0.5">--</div>
          </div>
        </div>

        <div class="flex items-start gap-3">
          <div class="w-10 h-10 rounded-xl bg-emerald-500/20 border border-emerald-400/40 flex items-center justify-center text-emerald-300 shrink-0 text-lg">
            ॐ
          </div>
          <div>
            <div id="uiActiveEraLabel" class="text-[11px] uppercase tracking-wider text-emerald-300 font-semibold">Active Era</div>
            <div id="todayEraLabel" class="text-sm sm:text-base font-bold text-white">Vikram Samvat 2083–84</div>
            <div id="todayShakaLabel" class="text-xs text-emerald-200/90 mt-0.5">Shalivahana Shaka 1948–49</div>
          </div>
        </div>

        <div class="flex items-start gap-3">
          <div class="w-10 h-10 rounded-xl bg-rose-500/20 border border-rose-400/40 flex items-center justify-center text-rose-200 shrink-0 text-lg">
            🪔
          </div>
          <div>
            <div id="uiNextFestivalLabel" class="text-[11px] uppercase tracking-wider text-emerald-300 font-semibold">Nearest Upcoming Festival</div>
            <div id="nextFestivalName" class="text-sm sm:text-base font-bold text-amber-300">--</div>
            <div id="nextFestivalCountdown" class="text-xs text-emerald-100 mt-0.5">--</div>
          </div>
        </div>
      </div>
    </header>

    <!-- Main 2-Column Responsive Workspace -->
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

      <!-- Left Column: Interactive 2027 Calendar (8 cols) -->
      <section class="lg:col-span-8 space-y-5">

        <!-- Calendar Navigation & Month Pills Card -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-2 sm:gap-3">
              <button
                id="prevMonthBtn"
                type="button"
                class="px-3.5 py-2 rounded-xl bg-emerald-900 hover:bg-emerald-800 disabled:bg-slate-200 disabled:text-slate-400 text-white text-sm font-semibold transition cursor-pointer disabled:cursor-not-allowed"
              >
                ← Prev
              </button>
              <h2 id="activeMonthHeading" class="text-xl sm:text-2xl font-extrabold text-emerald-950 min-w-[160px] text-center">
                January 2027
              </h2>
              <button
                id="nextMonthBtn"
                type="button"
                class="px-3.5 py-2 rounded-xl bg-emerald-900 hover:bg-emerald-800 disabled:bg-slate-200 disabled:text-slate-400 text-white text-sm font-semibold transition cursor-pointer disabled:cursor-not-allowed"
              >
                Next →
              </button>
            </div>

            <button
              id="jumpTodayBtn"
              type="button"
              class="px-3.5 py-2 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 border border-amber-300 text-xs sm:text-sm font-bold transition cursor-pointer"
            >
              Jump to Today
            </button>
          </div>

          <!-- 12 Month Pills -->
          <div id="monthPills" class="flex flex-wrap gap-1.5 pt-2 border-t border-slate-100"></div>
        </div>

        <!-- Calendar Era Equivalents Panel -->
        <div id="eraCardsGrid" class="grid grid-cols-1 md:grid-cols-3 gap-3"></div>

        <!-- Selected Date Detail Card (shown when a date is clicked) -->
        <div id="selectedDateDetail" class="hidden bg-amber-50/90 border border-amber-300 rounded-2xl p-4 sm:p-5 shadow-sm">
          <div class="flex items-start justify-between gap-3">
            <div>
              <div id="uiSelectedDateLabel" class="text-[11px] uppercase tracking-wider font-bold text-amber-800">Selected Date Details</div>
              <h3 id="detailDateHeading" class="text-lg sm:text-xl font-extrabold text-slate-900 mt-0.5">--</h3>
              <p id="detailMonthEra" class="text-xs sm:text-sm text-slate-700 mt-1">--</p>
            </div>
            <button
              id="closeDetailBtn"
              type="button"
              class="px-3 py-1.5 rounded-lg bg-white hover:bg-amber-100 border border-amber-300 text-amber-900 text-xs font-bold cursor-pointer transition shrink-0"
            >
              Close
            </button>
          </div>
          <div id="detailObservancesList" class="mt-3 space-y-2"></div>
        </div>

        <!-- Calendar Grid -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
          <!-- Weekday Headers -->
          <div id="weekdayHeaders" class="grid grid-cols-7 text-center text-xs sm:text-sm font-bold uppercase tracking-wide">
            <div class="py-3 bg-rose-700 text-white border-r border-rose-600/40">Sun</div>
            <div class="py-3 bg-emerald-900 text-white border-r border-emerald-800/60">Mon</div>
            <div class="py-3 bg-emerald-900 text-white border-r border-emerald-800/60">Tue</div>
            <div class="py-3 bg-emerald-900 text-white border-r border-emerald-800/60">Wed</div>
            <div class="py-3 bg-emerald-900 text-white border-r border-emerald-800/60">Thu</div>
            <div class="py-3 bg-emerald-900 text-white border-r border-emerald-800/60">Fri</div>
            <div class="py-3 bg-emerald-900 text-white">Sat</div>
          </div>

          <!-- Days Grid -->
          <div id="calendarGrid" class="grid grid-cols-7 divide-x divide-y divide-slate-200 bg-slate-200"></div>
        </div>

        <!-- Legend -->
        <div class="flex flex-wrap items-center gap-4 text-xs text-slate-600 px-1">
          <div class="flex items-center gap-1.5">
            <span class="w-3 h-3 rounded bg-rose-100 border border-rose-300 inline-block"></span>
            <span id="uiLegendSun">Sunday</span>
          </div>
          <div class="flex items-center gap-1.5">
            <span class="w-3 h-3 rounded bg-amber-500 inline-block"></span>
            <span id="uiLegendFest">Major Festival / Observance</span>
          </div>
          <div class="flex items-center gap-1.5">
            <span class="w-3 h-3 rounded bg-emerald-600 inline-block"></span>
            <span id="uiLegendEk">Ekadashi</span>
          </div>
          <div class="flex items-center gap-1.5">
            <span class="w-3 h-3 rounded ring-2 ring-emerald-700 bg-emerald-50 inline-block"></span>
            <span id="uiLegendToday">Today (if in 2027)</span>
          </div>
        </div>

      </section>

      <!-- Right Column: Ask the Panchang Q&A Assistant + Monthly List (4 cols) -->
      <aside class="lg:col-span-4 space-y-5 lg:sticky lg:top-6">

        <!-- Q&A Assistant Card -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden flex flex-col max-h-[600px]">
          <div class="bg-gradient-to-r from-amber-600 to-rose-700 text-white px-5 py-4">
            <h2 class="text-lg font-extrabold flex items-center gap-2">
              <span id="uiAskTitle">Ask the Panchang</span>
            </h2>
            <p id="uiAskSubtitle" class="text-xs text-amber-100 mt-0.5">
              Instant answers from the 2027 festival, Ekadashi &amp; era database
            </p>
          </div>

          <!-- Quick Suggestion Chips -->
          <div id="quickChipsContainer" class="px-4 pt-3 pb-2 bg-slate-50 border-b border-slate-200 flex flex-wrap gap-1.5">
            <button type="button" data-key="nextFestival" class="quick-chip text-xs font-semibold bg-white hover:bg-amber-50 text-slate-700 hover:text-amber-800 border border-slate-200 hover:border-amber-300 px-2.5 py-1 rounded-full transition cursor-pointer">
              Next festival?
            </button>
            <button type="button" data-key="diwali" class="quick-chip text-xs font-semibold bg-white hover:bg-amber-50 text-slate-700 hover:text-amber-800 border border-slate-200 hover:border-amber-300 px-2.5 py-1 rounded-full transition cursor-pointer">
              When is Diwali?
            </button>
            <button type="button" data-key="holi" class="quick-chip text-xs font-semibold bg-white hover:bg-amber-50 text-slate-700 hover:text-amber-800 border border-slate-200 hover:border-amber-300 px-2.5 py-1 rounded-full transition cursor-pointer">
              Holi 2027
            </button>
            <button type="button" data-key="shivratri" class="quick-chip text-xs font-semibold bg-white hover:bg-amber-50 text-slate-700 hover:text-amber-800 border border-slate-200 hover:border-amber-300 px-2.5 py-1 rounded-full transition cursor-pointer">
              Shivratri
            </button>
            <button type="button" data-key="ekadashi" class="quick-chip text-xs font-semibold bg-white hover:bg-amber-50 text-slate-700 hover:text-amber-800 border border-slate-200 hover:border-amber-300 px-2.5 py-1 rounded-full transition cursor-pointer">
              Ekadashi dates
            </button>
            <button type="button" data-key="sankranti" class="quick-chip text-xs font-semibold bg-white hover:bg-amber-50 text-slate-700 hover:text-amber-800 border border-slate-200 hover:border-amber-300 px-2.5 py-1 rounded-full transition cursor-pointer">
              Makar Sankranti
            </button>
          </div>

          <!-- Chat History -->
          <div id="chatMessages" class="p-4 space-y-3 overflow-y-auto chat-scroll flex-1 min-h-[240px] bg-white"></div>

          <!-- Chat Input Form -->
          <form id="chatForm" class="p-3 bg-slate-50 border-t border-slate-200 flex items-center gap-2">
            <input
              id="chatInput"
              type="text"
              placeholder="e.g. When is Raksha Bandhan?"
              autocomplete="off"
              class="flex-1 bg-white border border-slate-300 focus:border-emerald-600 focus:ring-2 focus:ring-emerald-600/20 rounded-xl px-3.5 py-2.5 text-sm outline-none transition"
            />
            <button
              id="uiAskBtn"
              type="submit"
              class="bg-emerald-900 hover:bg-emerald-800 text-white font-semibold px-4 py-2.5 rounded-xl text-sm transition cursor-pointer shrink-0"
            >
              Ask
            </button>
          </form>
        </div>

        <!-- Monthly Observances List Card -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-5">
          <div class="flex items-center justify-between gap-2 pb-3 border-b border-slate-100">
            <h3 id="monthlyListTitle" class="text-sm font-extrabold text-emerald-950">Jan 2027 Observances</h3>
            <span id="monthFestivalCount" class="text-xs font-semibold text-amber-800 bg-amber-100 px-2 py-0.5 rounded-full">0</span>
          </div>
          <ul id="monthlyFestivalList" class="mt-3 space-y-1.5 text-sm max-h-[260px] overflow-y-auto chat-scroll"></ul>
        </div>

      </aside>
    </div>

    <!-- Footer -->
    <footer class="text-center text-xs text-slate-500 pt-2 pb-4">
      Digital Panchang 2027 • General Public Web Calendar • Dates &amp; eras provided for quick reference.
    </footer>
  </div>

  <script>
    // =========================================================================
    // 1. MULTILINGUAL TRANSLATION PACK (9 LANGUAGES)
    // =========================================================================
    const I18N = {
      en: {
        locale: "en-IN",
        appTitle: "Digital Panchang",
        appSubtitle: "Public Indian Calendar, Festivals, Ekadashi Dates & Era Guide",
        liveBadge: "Daily Mode • Updates Automatically",
        liveClockLabel: "Live Device Time",
        todayHighlight: "Today's Highlight",
        activeEra: "Active Era",
        nextFestival: "Nearest Upcoming Festival",
        langLabel: "Language / भाषा",
        prev: "← Prev",
        next: "Next →",
        jumpToday: "Jump to Today",
        close: "Close",
        askTitle: "Ask the Panchang",
        askSubtitle: "Instant answers from the 2027 festival, Ekadashi & era database",
        askBtn: "Ask",
        chatPlaceholder: "e.g. When is Raksha Bandhan?",
        greeting: "Namaste! Ask me any question about <strong>2027 festivals</strong>, <strong>Ekadashi dates</strong>, <strong>countdowns</strong>, or <strong>calendar eras</strong>.",
        legendSun: "Sunday",
        legendFest: "Major Festival / Observance",
        legendEk: "Ekadashi",
        legendToday: "Today (if in 2027)",
        observanceLabel: "Observance",
        observancesLabel: "Observances",
        selectedDateLabel: "Selected Date Details",
        noEventsDay: "No major festival or Ekadashi listed on this date in the 2027 guide.",
        noEventsMonth: "No festivals listed.",
        todayBadge: "Today",
        inDays: (d) => `In ${d} days`,
        tomorrow: "Tomorrow",
        todayExcl: "Today!",
        daysAgo: (d) => `${d} days ago`,
        eraVikram: "Vikram Samvat",
        eraShaka: "Shalivahana Shaka",
        eraOther: "Hijri / Bengali / Nepali",
        hijri: "Hijri",
        bengali: "Bengali",
        nepali: "Nepali",
        months: ["January","February","March","April","May","June","July","August","September","October","November","December"],
        monthsShort: ["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"],
        weekdays: ["Sun","Mon","Tue","Wed","Thu","Fri","Sat"],
        chips: {
          nextFestival: { label: "Next festival?", q: "Next festival?" },
          diwali: { label: "When is Diwali?", q: "When is Diwali?" },
          holi: { label: "Holi 2027", q: "Holi 2027" },
          shivratri: { label: "Shivratri", q: "Shivratri" },
          ekadashi: { label: "Ekadashi dates", q: "Ekadashi dates" },
          sankranti: { label: "Makar Sankranti", q: "Makar Sankranti" }
        },
        ansNextFest: (title, date, cd) => `The next upcoming festival is <strong>${title}</strong> on <strong>${date}</strong>. (${cd})`,
        ansEkadashi: (count) => `Here are key <strong>${count} Ekadashi dates</strong> in 2027:`,
        ansToday: (today, upText) => `Today is <strong>${today}</strong>. The 2027 Panchang spans <strong>Vikram Samvat 2083–2084</strong> and <strong>Shalivahana Shaka 1948–1949</strong>.${upText}`,
        ansMatchOne: (title, date, cd) => `<strong>${title}</strong> is on <strong>${date}</strong>. (${cd})`,
        ansMatchMany: (count) => `I found <strong>${count} matching dates</strong> in 2027:`,
        ansNotFound: (q) => `I couldn't find an exact match for "<em>${q}</em>" in the 2027 guide. Try asking about <strong>Diwali</strong>, <strong>Holi</strong>, <strong>Ekadashi</strong>, or <strong>Next festival</strong>.`,
        festivals: {}
      },
      hi: {
        locale: "hi-IN",
        appTitle: "डिजिटल पंचांग",
        appSubtitle: "भारतीय कैलेंडर, त्योहार, एकादशी तिथियाँ एवं संवत् मार्गदर्शिका",
        liveBadge: "दैनिक मोड • स्वतः अपडेट होता है",
        liveClockLabel: "वर्तमान समय",
        todayHighlight: "आज की विशेषता",
        activeEra: "सक्रिय संवत्",
        nextFestival: "आगामी प्रमुख त्योहार",
        langLabel: "भाषा / Language",
        prev: "← पिछला",
        next: "अगला →",
        jumpToday: "आज पर जाएँ",
        close: "बंद करें",
        askTitle: "पंचांग से पूछें",
        askSubtitle: "2027 के त्योहारों, एकादशी और संवत् की त्वरित जानकारी",
        askBtn: "पूछें",
        chatPlaceholder: "जैसे: दिवाली कब है?",
        greeting: "नमस्ते! मुझसे <strong>2027 के त्योहारों</strong>, <strong>एकादशी तिथियों</strong>, <strong>काउंटडाउन</strong> या <strong>संवत्</strong> के बारे में पूछें।",
        legendSun: "रविवार",
        legendFest: "प्रमुख त्योहार / पर्व",
        legendEk: "एकादशी",
        legendToday: "आज (यदि 2027 में)",
        observanceLabel: "पर्व",
        observancesLabel: "पर्व / त्योहार",
        selectedDateLabel: "चयनित तिथि का विवरण",
        noEventsDay: "इस तिथि पर कोई प्रमुख त्योहार या एकादशी सूचीबद्ध नहीं है।",
        noEventsMonth: "कोई त्योहार सूचीबद्ध नहीं है।",
        todayBadge: "आज",
        inDays: (d) => `${d} दिनों में`,
        tomorrow: "कल",
        todayExcl: "आज!",
        daysAgo: (d) => `${d} दिन पहले`,
        eraVikram: "विक्रम संवत्",
        eraShaka: "शालिवाहन शक",
        eraOther: "हिजरी / बंगाली / नेपाली",
        hijri: "हिजरी",
        bengali: "बंगाली",
        nepali: "नेपाली",
        months: ["जनवरी","फ़रवरी","मार्च","अप्रैल","मई","जून","जुलाई","अगस्त","सितंबर","अक्टूबर","नवंबर","दिसंबर"],
        monthsShort: ["जन","फ़र","मार्च","अप्रै","मई","जून","जुला","अग","सित","अक्टू","नव","दिस"],
        weekdays: ["रवि","सोम","मंगल","बुध","गुरु","शुक्र","शनि"],
        chips: {
          nextFestival: { label: "अगला त्योहार?", q: "Next festival?" },
          diwali: { label: "दिवाली कब है?", q: "Diwali" },
          holi: { label: "होली 2027", q: "Holi" },
          shivratri: { label: "शिवरात्रि", q: "Shivratri" },
          ekadashi: { label: "एकादशी तिथियाँ", q: "Ekadashi" },
          sankranti: { label: "मकर संक्रांति", q: "Makar Sankranti" }
        },
        ansNextFest: (title, date, cd) => `अगला आगामी त्योहार <strong>${title}</strong> है, जो <strong>${date}</strong> को है। (${cd})`,
        ansEkadashi: (count) => `2027 की प्रमुख <strong>${count} एकादशी तिथियाँ</strong>:`,
        ansToday: (today, upText) => `आज <strong>${today}</strong> है। 2027 का पंचांग <strong>विक्रम संवत् 2083–2084</strong> और <strong>शालिवाहन शक 1948–1949</strong> में आता है।${upText}`,
        ansMatchOne: (title, date, cd) => `<strong>${title}</strong> की तिथि <strong>${date}</strong> है। (${cd})`,
        ansMatchMany: (count) => `2027 में <strong>${count} मिलती-जुलती तिथियाँ</strong> मिलीं:`,
        ansNotFound: (q) => `"<em>${q}</em>" के लिए कोई सटीक जानकारी नहीं मिली। <strong>दिवाली</strong>, <strong>होली</strong>, <strong>एकादशी</strong> या <strong>अगला त्योहार</strong> पूछकर देखें।`,
        festivals: {
          "English New Year": "अंग्रेजी नववर्ष",
          "Lohri": "लोहड़ी",
          "Makar Sankranti / Pongal / Guru Gobind Singh Jayanti": "मकर संक्रांति / पोंगल / गुरु गोबिंद सिंह जयंती",
          "Republic Day": "गणतंत्र दिवस",
          "Vasant Panchami (Saraswati Puja)": "वसंत पंचमी (सरस्वती पूजा)",
          "Maha Shivaratri": "महा शिवरात्रि",
          "Holika Dahan / Chhoti Holi": "होलिका दहन",
          "Holi": "होली",
          "Ram Navami": "राम नवमी",
          "Hanuman Jayanti": "हनुमान जयंती",
          "Akshaya Tritiya": "अक्षय तृतीया",
          "Buddha Purnima": "बुद्ध पूर्णिमा",
          "Guru Purnima": "गुरु पूर्णिमा",
          "Independence Day": "स्वतंत्रता दिवस",
          "Raksha Bandhan": "रक्षा बंधन",
          "Krishna Janmashtami": "कृष्ण जन्माष्टमी",
          "Ganesh Chaturthi": "गणेश चतुर्थी",
          "Onam": "ओणम",
          "Gandhi Jayanti": "गांधी जयंती",
          "Dussehra (Vijayadashami)": "दशहरा (विजयादशमी)",
          "Karwa Chauth": "करवा चौथ",
          "Dhanteras": "धनतेरस",
          "Diwali (Lakshmi Puja)": "दिवाली (लक्ष्मी पूजा)",
          "Govardhan Puja": "गोवर्धन पूजा",
          "Bhai Dooj": "भाई दूज",
          "Chhath Puja": "छठ पूजा",
          "Christmas Day": "क्रिसमस"
        }
      },
      ta: {
        locale: "ta-IN",
        appTitle: "டிஜிட்டல் பஞ்சாங்கம்",
        appSubtitle: "இந்திய நாட்காட்டி, பண்டிகைகள், ஏகாதசி தேதிகள் மற்றும் சகாப்த வழிகாட்டி",
        liveBadge: "தினசரி முறை • தானாக புதுப்பிக்கப்படும்",
        liveClockLabel: "தற்போதைய நேரம்",
        todayHighlight: "இன்றைய சிறப்பு",
        activeEra: "நடப்பு சகாப்தம்",
        nextFestival: "அடுத்த முக்கிய பண்டிகை",
        langLabel: "மொழி / Language",
        prev: "← முந்தைய",
        next: "அடுத்த →",
        jumpToday: "இன்று செல்ல",
        close: "மூடு",
        askTitle: "பஞ்சாங்கத்திடம் கேளுங்கள்",
        askSubtitle: "2027 பண்டிகைகள் மற்றும் ஏகாதசி குறித்த உடனடி பதில்கள்",
        askBtn: "கேள்",
        chatPlaceholder: "எ.கா: தீபாவளி எப்போது?",
        greeting: "வணக்கம்! <strong>2027 பண்டிகைகள்</strong>, <strong>ஏகாதசி தேதிகள்</strong> அல்லது <strong>சகாப்தம்</strong> பற்றி கேளுங்கள்.",
        legendSun: "ஞாயிறு",
        legendFest: "முக்கிய பண்டிகை",
        legendEk: "ஏகாதசி",
        legendToday: "இன்று (2027)",
        observanceLabel: "பண்டிகை",
        observancesLabel: "பண்டிகைகள்",
        selectedDateLabel: "தேர்ந்தெடுக்கப்பட்ட தேதி விவரம்",
        noEventsDay: "இந்த தேதியில் முக்கிய பண்டிகை எதுவும் இல்லை.",
        noEventsMonth: "பண்டிகைகள் இல்லை.",
        todayBadge: "இன்று",
        inDays: (d) => `${d} நாட்களில்`,
        tomorrow: "நாளை",
        todayExcl: "இன்று!",
        daysAgo: (d) => `${d} நாட்களுக்கு முன்பு`,
        eraVikram: "விக்ரம் சம்வத்",
        eraShaka: "சாலிவாகன சகம்",
        eraOther: "ஹிஜ்ரி / வங்காளி / நேபாளி",
        hijri: "ஹிஜ்ரி",
        bengali: "வங்காளி",
        nepali: "நேபாளி",
        months: ["ஜனவரி","பிப்ரவரி","மார்ச்","ஏப்ரல்","மே","ஜூன்","ஜூலை","ஆகஸ்ட்","செப்டம்பர்","அக்டோபர்","நவம்பர்","டிசம்பர்"],
        monthsShort: ["ஜன","பிப்","மார்","ஏப்","மே","ஜூன்","ஜூலை","ஆக","செப்","அக்","நவ","டிச"],
        weekdays: ["ஞாயி","திங்","செவ்","புத","வியா","வெள்","சனி"],
        chips: {
          nextFestival: { label: "அடுத்த பண்டிகை?", q: "Next festival?" },
          diwali: { label: "தீபாவளி எப்போது?", q: "Diwali" },
          holi: { label: "ஹோலி 2027", q: "Holi" },
          shivratri: { label: "சிவராத்திரி", q: "Shivratri" },
          ekadashi: { label: "ஏகாதசி தேதிகள்", q: "Ekadashi" },
          sankranti: { label: "பொங்கல் / சங்கராந்தி", q: "Makar Sankranti" }
        },
        ansNextFest: (title, date, cd) => `அடுத்த பண்டிகை <strong>${title}</strong> (${date}). ${cd}`,
        ansEkadashi: (count) => `2027 ஆம் ஆண்டின் <strong>${count} ஏகாதசி தேதிகள்</strong>:`,
        ansToday: (today, upText) => `இன்று <strong>${today}</strong>. 2027 பஞ்சாங்கம் <strong>விக்ரம் சம்வத் 2083–2084</strong> மற்றும் <strong>சாலிவாகன சகம் 1948–1949</strong>.${upText}`,
        ansMatchOne: (title, date, cd) => `<strong>${title}</strong> தேதி: <strong>${date}</strong>. ${cd}`,
        ansMatchMany: (count) => `<strong>${count} தேதிகள்</strong> கிடைத்தன:`,
        ansNotFound: (q) => `"<em>${q}</em>" க்கு சரியான பதில் கிடைக்கவில்லை. <strong>தீபாவளி</strong>, <strong>ஹோலி</strong>, <strong>ஏகாதசி</strong> பற்றி கேளுங்கள்.`,
        festivals: {
          "Makar Sankranti / Pongal / Guru Gobind Singh Jayanti": "பொங்கல் / மகர சங்கராந்தி",
          "Republic Day": "குடியரசு தினம்",
          "Maha Shivaratri": "மகா சிவராத்திரி",
          "Holi": "ஹோலி",
          "Ram Navami": "ராம நவமி",
          "Independence Day": "சுதந்திர தினம்",
          "Krishna Janmashtami": "கிருஷ்ண ஜெயந்தி",
          "Ganesh Chaturthi": "விநாயகர் சதுர்த்தி",
          "Onam": "ஓணம்",
          "Dussehra (Vijayadashami)": "விஜயதசமி",
          "Diwali (Lakshmi Puja)": "தீபாவளி",
          "Christmas Day": "கிறிஸ்துமஸ்"
        }
      },
      bn: {
        locale: "bn-IN",
        appTitle: "ডিজিটাল পঞ্জিকা",
        appSubtitle: "ভারতীয় ক্যালেন্ডার, উৎসব, একাদশী তারিখ ও সংবৎ নির্দেশিকা",
        liveBadge: "দৈনিক মোড • স্বয়ংক্রিয় আপডেট",
        liveClockLabel: "বর্তমান সময়",
        todayHighlight: "আজকের বিশেষত্ব",
        activeEra: "সক্রিয় সংবৎ",
        nextFestival: "আসন্ন প্রধান উৎসব",
        langLabel: "ভাষা / Language",
        prev: "← পূর্ববর্তী",
        next: "পরবর্তী →",
        jumpToday: "আজকে যান",
        close: "বন্ধ করুন",
        askTitle: "পঞ্জিকাকে জিজ্ঞাসা করুন",
        askSubtitle: "2027-এর উৎসব ও একাদশী সম্পর্কে তাৎক্ষণিক উত্তর",
        askBtn: "জিজ্ঞাসা",
        chatPlaceholder: "যেমন: দীপাবলি কবে?",
        greeting: "নমস্কার! <strong>2027 সালের উৎসব</strong>, <strong>একাদশী</strong> বা <strong>সংবৎ</strong> সম্পর্কে জিজ্ঞাসা করুন।",
        legendSun: "রবিবার",
        legendFest: "প্রধান উৎসব",
        legendEk: "একাদশী",
        legendToday: "আজ (2027)",
        observanceLabel: "উৎসব",
        observancesLabel: "উৎসবসমূহ",
        selectedDateLabel: "নির্বাচিত তারিখের বিবরণ",
        noEventsDay: "এই তারিখে কোনো প্রধান উৎসব তালিকাভুক্ত নেই।",
        noEventsMonth: "কোনো উৎসব নেই।",
        todayBadge: "আজ",
        inDays: (d) => `${d} দিন পর`,
        tomorrow: "আগামীকাল",
        todayExcl: "আজ!",
        daysAgo: (d) => `${d} দিন আগে`,
        eraVikram: "বিক্রম সংবৎ",
        eraShaka: "শালিবাহন শকাব্দ",
        eraOther: "হিজরি / বাংলা / নেপালি",
        hijri: "হিজরি",
        bengali: "বাংলা",
        nepali: "নেপালি",
        months: ["জানুয়ারি","ফেব্রুয়ারি","মার্চ","এপ্রিল","মে","জুন","জুলাই","আগস্ট","সেপ্টেম্বর","অক্টোবর","নভেম্বর","ডিসেম্বর"],
        monthsShort: ["জানু","ফেব","মার্চ","এপ্রি","মে","জুন","জুলাই","আগ","সেপ্টে","অক্টো","নভে","ডিসে"],
        weekdays: ["রবি","সোম","মঙ্গল","বুধ","বৃহঃ","শুক্র","শনি"],
        chips: {
          nextFestival: { label: "পরবর্তী উৎসব?", q: "Next festival?" },
          diwali: { label: "দীপাবলি কবে?", q: "Diwali" },
          holi: { label: "দোল / হোলি", q: "Holi" },
          shivratri: { label: "শিবরাত্রি", q: "Shivratri" },
          ekadashi: { label: "একাদশী তারিখ", q: "Ekadashi" },
          sankranti: { label: "মকর সংক্রান্তি", q: "Makar Sankranti" }
        },
        ansNextFest: (title, date, cd) => `পরবর্তী উৎসব হলো <strong>${title}</strong> (${date})। ${cd}`,
        ansEkadashi: (count) => `2027-এর সব <strong>${count}টি একাদশী তারিখ</strong>:`,
        ansToday: (today, upText) => `আজ <strong>${today}</strong>। 2027 পঞ্জিকা <strong>বিক্রম সংবৎ 2083–2084</strong> ও <strong>শকাব্দ 1948–1949</strong>।${upText}`,
        ansMatchOne: (title, date, cd) => `<strong>${title}</strong>-এর তারিখ <strong>${date}</strong>। ${cd}`,
        ansMatchMany: (count) => `<strong>${count}টি তারিখ</strong> পাওয়া গেছে:`,
        ansNotFound: (q) => `"<em>${q}</em>"-এর জন্য কোনো তথ্য পাওয়া যায়নি। <strong>দীপাবলি</strong>, <strong>হোলি</strong> বা <strong>একাদশী</strong> লিখে চেষ্টা করুন।`,
        festivals: {
          "Makar Sankranti / Pongal / Guru Gobind Singh Jayanti": "মকর সংক্রান্তি",
          "Republic Day": "প্রজাতন্ত্র দিবস",
          "Vasant Panchami (Saraswati Puja)": "সরস্বতী পূজা (বসন্ত পঞ্চমী)",
          "Maha Shivaratri": "মহা শিবরাত্রি",
          "Holi": "হোলি / দোলযাত্রা",
          "Independence Day": "স্বাধীনতা দিবস",
          "Raksha Bandhan": "রাখী বন্ধন",
          "Krishna Janmashtami": "জন্মাষ্টমী",
          "Ganesh Chaturthi": "গণেশ চতুর্থী",
          "Dussehra (Vijayadashami)": "বিজয়াদশমী / দশেরা",
          "Diwali (Lakshmi Puja)": "দীপাবলি / কালীপূজা",
          "Christmas Day": "বড়দিন"
        }
      },
      ml: {
        locale: "ml-IN",
        appTitle: "ഡിജിറ്റൽ പഞ്ചാംഗം",
        appSubtitle: "ഇന്ത്യൻ കലണ്ടർ, ഉത്സവങ്ങൾ, ഏകാദശി തീയതികൾ, വർഷ വിവരങ്ങൾ",
        liveBadge: "ദൈനംദിന മോഡ് • തത്സമയം അപ്ഡേറ്റ് ചെയ്യുന്നു",
        liveClockLabel: "നിലവിലെ സമയം",
        todayHighlight: "ഇന്നത്തെ പ്രത്യേകത",
        activeEra: "നിലവിലെ വർഷം",
        nextFestival: "അടുത്ത പ്രധാന ഉത്സവം",
        langLabel: "ഭാഷ / Language",
        prev: "← മുമ്പത്തെ",
        next: "അടുത്ത →",
        jumpToday: "ഇന്നത്തേക്ക്",
        close: "അടയ്ക്കുക",
        askTitle: "പഞ്ചാംഗത്തോട് ചോദിക്കൂ",
        askSubtitle: "2027 ഉത്സവങ്ങളെയും ഏകാദശിയെയും കുറിച്ചുള്ള ഉത്തരങ്ങൾ",
        askBtn: "ചോദിക്കൂ",
        chatPlaceholder: "ഉദാ: ദീപാവലി എന്നാണ്?",
        greeting: "നമസ്കാരം! <strong>2027-ലെ ഉത്സവങ്ങൾ</strong>, <strong>ഏകാദശി</strong> എന്നിവയെക്കുറിച്ച് ചോദിക്കാം.",
        legendSun: "ഞായർ",
        legendFest: "പ്രധാന ഉത്സവം",
        legendEk: "ഏകാദശി",
        legendToday: "ഇന്ന് (2027)",
        observanceLabel: "ആഘോഷം",
        observancesLabel: "ആഘോഷങ്ങൾ",
        selectedDateLabel: "തിരഞ്ഞെടുത്ത തീയതി",
        noEventsDay: "ഈ ദിവസം പ്രധാന ഉത്സവങ്ങളൊന്നുമില്ല.",
        noEventsMonth: "ഉത്സവങ്ങളില്ല.",
        todayBadge: "ഇന്ന്",
        inDays: (d) => `${d} ദിവസത്തിനുള്ളിൽ`,
        tomorrow: "നാളെ",
        todayExcl: "ഇന്ന്!",
        daysAgo: (d) => `${d} ദിവസം മുമ്പ്`,
        eraVikram: "വിക്രം സംവത്",
        eraShaka: "ശകവർഷം",
        eraOther: "ഹിജ്റി / ബംഗാളി / നേപ്പാളി",
        hijri: "ഹിജ്റി",
        bengali: "ബംഗാളി",
        nepali: "നേപ്പാളി",
        months: ["ജനുവരി","ഫെബ്രുവരി","മാർച്ച്","ഏപ്രിൽ","മെയ്","ജൂൺ","ജൂലൈ","ഓഗസ്റ്റ്","സെപ്റ്റംബർ","ഒക്ടോബർ","നവംബർ","ഡിസംബർ"],
        monthsShort: ["ജനു","ഫെബ്രു","മാർ","ഏപ്രി","മെയ്","ജൂൺ","ജൂലൈ","ഓഗ","സെപ്","ഒക്ടോ","നവം","ഡിസം"],
        weekdays: ["ഞായ","തിങ്ക","ചൊവ്വ","ബുധ","വ്യാഴ","വെള്ളി","ശനി"],
        chips: {
          nextFestival: { label: "അടുത്ത ഉത്സവം?", q: "Next festival?" },
          diwali: { label: "ദീപാവലി എന്നാണ്?", q: "Diwali" },
          holi: { label: "ഹോളി 2027", q: "Holi" },
          shivratri: { label: "ശിവരാത്രി", q: "Shivratri" },
          ekadashi: { label: "ഏകാദശി തീയതികൾ", q: "Ekadashi" },
          sankranti: { label: "മകര സംക്രാന്തി", q: "Makar Sankranti" }
        },
        ansNextFest: (title, date, cd) => `അടുത്ത ഉത്സവം: <strong>${title}</strong> (${date}). ${cd}`,
        ansEkadashi: (count) => `2027-ലെ <strong>${count} ഏകാദശി തീയതികൾ</strong>:`,
        ansToday: (today, upText) => `ഇന്ന് <strong>${today}</strong> ആണ്.${upText}`,
        ansMatchOne: (title, date, cd) => `<strong>${title}</strong> തീയതി: <strong>${date}</strong>. ${cd}`,
        ansMatchMany: (count) => `<strong>${count} തീയതികൾ</strong> കണ്ടെത്തി:`,
        ansNotFound: (q) => `"<em>${q}</em>" എന്നതിന് വിവരങ്ങൾ ലഭിച്ചില്ല.`,
        festivals: {
          "Makar Sankranti / Pongal / Guru Gobind Singh Jayanti": "മകര സംക്രാന്തി / പൊങ്കൽ",
          "Republic Day": "റിപ്പബ്ലിക് ദിനം",
          "Maha Shivaratri": "മഹാ ശിവരാത്രി",
          "Holi": "ഹോളി",
          "Independence Day": "സ്വാതന്ത്ര്യ ദിനം",
          "Onam": "ഓണം",
          "Diwali (Lakshmi Puja)": "ദീപാവലി",
          "Christmas Day": "ക്രിസ്മസ്"
        }
      },
      gu: {
        locale: "gu-IN",
        appTitle: "ડિજિટલ પંચાંગ",
        appSubtitle: "ભારતીય કેલેન્ડર, તહેવારો, એકાદશી તારીખો અને સંવત માર્ગદર્શિકા",
        liveBadge: "દૈનિક મોડ • આપમેળે અપડેટ થાય છે",
        liveClockLabel: "વર્તમાન સમય",
        todayHighlight: "આજનું વિશેષ",
        activeEra: "સક્રિય સંવત",
        nextFestival: "આગામી મુખ્ય તહેવાર",
        langLabel: "ભાષા / Language",
        prev: "← પાછલું",
        next: "આગલું →",
        jumpToday: "આજ પર જાઓ",
        close: "બંધ કરો",
        askTitle: "પંચાંગને પૂછો",
        askSubtitle: "2027ના તહેવારો અને એકાદશીના ત્વરિત જવાબો",
        askBtn: "પૂછો",
        chatPlaceholder: "દા.ત. દિવાળી ક્યારે છે?",
        greeting: "નમસ્તે! <strong>2027ના તહેવારો</strong>, <strong>એકાદશી</strong> અથવા <strong>સંવત</strong> વિશે પૂછો.",
        legendSun: "રવિવાર",
        legendFest: "મુખ્ય તહેવાર",
        legendEk: "એકાદશી",
        legendToday: "આજ (2027)",
        observanceLabel: "તહેવાર",
        observancesLabel: "તહેવારો",
        selectedDateLabel: "પસંદ કરેલ તારીખની વિગત",
        noEventsDay: "આ તારીખે કોઈ મુખ્ય તહેવાર નથી.",
        noEventsMonth: "કોઈ તહેવાર નથી.",
        todayBadge: "આજ",
        inDays: (d) => `${d} દિવસમાં`,
        tomorrow: "આવતીકાલે",
        todayExcl: "આજે!",
        daysAgo: (d) => `${d} દિવસ પહેલાં`,
        eraVikram: "વિક્રમ સંવત",
        eraShaka: "શાલિવાહન શક",
        eraOther: "હિજરી / બંગાળી / નેપાળી",
        hijri: "હિજરી",
        bengali: "બંગાળી",
        nepali: "નેપાળી",
        months: ["જાન્યુઆરી","ફેબ્રુઆરી","માર્ચ","એપ્રિલ","મે","જૂન","જુલાઈ","ઓગસ્ટ","સપ્ટેમ્બર","ઓક્ટોબર","નવેમ્બર","ડિસેમ્બર"],
        monthsShort: ["જાન્યુ","ફેબ્રુ","માર્ચ","એપ્રિ","મે","જૂન","જુલા","ઓગ","સપ્ટે","ઓક્ટો","નવે","ડિસે"],
        weekdays: ["રવિ","સોમ","મંગળ","બુધ","ગુરુ","શુક્ર","શનિ"],
        chips: {
          nextFestival: { label: "આગામી તહેવાર?", q: "Next festival?" },
          diwali: { label: "દિવાળી ક્યારે છે?", q: "Diwali" },
          holi: { label: "હોળી 2027", q: "Holi" },
          shivratri: { label: "શિવરાત્રી", q: "Shivratri" },
          ekadashi: { label: "એકાદશી તારીખો", q: "Ekadashi" },
          sankranti: { label: "મકરસંક્રાંતિ", q: "Makar Sankranti" }
        },
        ansNextFest: (title, date, cd) => `આગામી તહેવાર <strong>${title}</strong> (${date}) છે. ${cd}`,
        ansEkadashi: (count) => `2027ની બધી <strong>${count} એકાદશી તારીખો</strong>:`,
        ansToday: (today, upText) => `આજે <strong>${today}</strong> છે.${upText}`,
        ansMatchOne: (title, date, cd) => `<strong>${title}</strong> તારીખ: <strong>${date}</strong>. ${cd}`,
        ansMatchMany: (count) => `<strong>${count} તારીખો</strong> મળી:`,
        ansNotFound: (q) => `"<em>${q}</em>" માટે કોઈ માહિતી મળી નથી.`,
        festivals: {
          "Makar Sankranti / Pongal / Guru Gobind Singh Jayanti": "ઉત્તરાયણ / મકરસંક્રાંતિ",
          "Republic Day": "પ્રજાસત્તાક દિન",
          "Maha Shivaratri": "મહા શિવરાત્રી",
          "Holi": "હોળી / ધુળેટી",
          "Independence Day": "સ્વાતંત્ર્ય દિન",
          "Raksha Bandhan": "રક્ષાબંધન",
          "Krishna Janmashtami": "જન્માષ્ટમી",
          "Ganesh Chaturthi": "ગણેશ ચતુર્થી",
          "Dussehra (Vijayadashami)": "દશેરા (વિજયાદશમી)",
          "Diwali (Lakshmi Puja)": "દિવાળી",
          "Christmas Day": "નાતાલ"
        }
      },
      pa: {
        locale: "pa-IN",
        appTitle: "ਡਿਜੀਟਲ ਪੰਚਾਂਗ",
        appSubtitle: "ਭਾਰਤੀ ਕੈਲੰਡਰ, ਤਿਉਹਾਰ, ਇਕਾਦਸ਼ੀ ਤਾਰੀਖਾਂ ਅਤੇ ਸੰਮਤ ਗਾਈਡ",
        liveBadge: "ਰੋਜ਼ਾਨਾ ਮੋਡ • ਆਪਣੇ ਆਪ ਅੱਪਡੇਟ",
        liveClockLabel: "ਮੌਜੂਦਾ ਸਮਾਂ",
        todayHighlight: "ਅੱਜ ਦੀ ਖਾਸ ਗੱਲ",
        activeEra: "ਮੌਜੂਦਾ ਸੰਮਤ",
        nextFestival: "ਅਗਲਾ ਮੁੱਖ ਤਿਉਹਾਰ",
        langLabel: "ਭਾਸ਼ਾ / Language",
        prev: "← ਪਿਛਲਾ",
        next: "ਅਗਲਾ →",
        jumpToday: "ਅੱਜ ਤੇ ਜਾਓ",
        close: "ਬੰਦ ਕਰੋ",
        askTitle: "ਪੰਚਾਂਗ ਨੂੰ ਪੁੱਛੋ",
        askSubtitle: "2027 ਦੇ ਤਿਉਹਾਰਾਂ ਅਤੇ ਇਕਾਦਸ਼ੀ ਬਾਰੇ ਤੁਰੰਤ ਜਵਾਬ",
        askBtn: "ਪੁੱਛੋ",
        chatPlaceholder: "ਜਿਵੇਂ: ਦਿਵਾਲੀ ਕਦੋਂ ਹੈ?",
        greeting: "ਸਤਿ ਸ੍ਰੀ ਅਕਾਲ! <strong>2027 ਦੇ ਤਿਉਹਾਰਾਂ</strong> ਜਾਂ <strong>ਇਕਾਦਸ਼ੀ</strong> ਬਾਰੇ ਪੁੱਛੋ।",
        legendSun: "ਐਤਵਾਰ",
        legendFest: "ਮੁੱਖ ਤਿਉਹਾਰ",
        legendEk: "ਇਕਾਦਸ਼ੀ",
        legendToday: "ਅੱਜ (2027)",
        observanceLabel: "ਤਿਉਹਾਰ",
        observancesLabel: "ਤਿਉਹਾਰ",
        selectedDateLabel: "ਚੁਣੀ ਗਈ ਤਾਰੀਖ",
        noEventsDay: "ਇਸ ਤਾਰੀਖ ਨੂੰ ਕੋਈ ਮੁੱਖ ਤਿਉਹਾਰ ਨਹੀਂ ਹੈ।",
        noEventsMonth: "ਕੋਈ ਤਿਉਹਾਰ ਨਹੀਂ।",
        todayBadge: "ਅੱਜ",
        inDays: (d) => `${d} ਦਿਨਾਂ ਵਿੱਚ`,
        tomorrow: "ਭਲਕੇ",
        todayExcl: "ਅੱਜ!",
        daysAgo: (d) => `${d} ਦਿਨ ਪਹਿਲਾਂ`,
        eraVikram: "ਬਿਕਰਮੀ ਸੰਮਤ",
        eraShaka: "ਸ਼ਾਲੀਵਾਹਨ ਸ਼ਕ",
        eraOther: "ਹਿਜਰੀ / ਬੰਗਾਲੀ / ਨੇਪਾਲੀ",
        hijri: "ਹਿਜਰੀ",
        bengali: "ਬੰਗਾਲੀ",
        nepali: "ਨੇਪਾਲੀ",
        months: ["ਜਨਵਰੀ","ਫਰਵਰੀ","ਮਾਰਚ","ਅਪ੍ਰੈਲ","ਮਈ","ਜੂਨ","ਜੁਲਾਈ","ਅਗਸਤ","ਸਤੰਬਰ","ਅਕਤੂਬਰ","ਨਵੰਬਰ","ਦਸੰਬਰ"],
        monthsShort: ["ਜਨ","ਫਰ","ਮਾਰ","ਅਪ੍ਰੈ","ਮਈ","ਜੂਨ","ਜੁਲਾ","ਅਗ","ਸਤੰ","ਅਕਤੂ","ਨਵੰ","ਦਸੰ"],
        weekdays: ["ਐਤ","ਸੋਮ","ਮੰਗਲ","ਬੁੱਧ","ਵੀਰ","ਸ਼ੁੱਕਰ","ਸ਼ਨੀ"],
        chips: {
          nextFestival: { label: "ਅਗਲਾ ਤਿਉਹਾਰ?", q: "Next festival?" },
          diwali: { label: "ਦਿਵਾਲੀ ਕਦੋਂ ਹੈ?", q: "Diwali" },
          holi: { label: "ਹੋਲੀ 2027", q: "Holi" },
          shivratri: { label: "ਸ਼ਿਵਰਾਤਰੀ", q: "Shivratri" },
          ekadashi: { label: "ਇਕਾਦਸ਼ੀ ਤਾਰੀਖਾਂ", q: "Ekadashi" },
          sankranti: { label: "ਮਾਘੀ / ਸੰਕਰਾਂਤੀ", q: "Makar Sankranti" }
        },
        ansNextFest: (title, date, cd) => `ਅਗਲਾ ਤਿਉਹਾਰ <strong>${title}</strong> (${date}) ਹੈ। ${cd}`,
        ansEkadashi: (count) => `2027 ਦੀਆਂ ਸਾਰੀਆਂ <strong>${count} ਇਕਾਦਸ਼ੀ ਤਾਰੀਖਾਂ</strong>:`,
        ansToday: (today, upText) => `ਅੱਜ <strong>${today}</strong> ਹੈ।${upText}`,
        ansMatchOne: (title, date, cd) => `<strong>${title}</strong> ਤਾਰੀਖ: <strong>${date}</strong>। ${cd}`,
        ansMatchMany: (count) => `<strong>${count} ਤਾਰੀਖਾਂ</strong> ਮਿਲੀਆਂ:`,
        ansNotFound: (q) => `"<em>${q}</em>" ਲਈ ਕੋਈ ਜਾਣਕਾਰੀ ਨਹੀਂ ਮਿਲੀ।`,
        festivals: {
          "Lohri": "ਲੋਹੜੀ",
          "Makar Sankranti / Pongal / Guru Gobind Singh Jayanti": "ਮਾਘੀ / ਮਕਰ ਸੰਕਰਾਂਤੀ",
          "Republic Day": "ਗਣਤੰਤਰ ਦਿਵਸ",
          "Maha Shivaratri": "ਮਹਾ ਸ਼ਿਵਰਾਤਰੀ",
          "Holi": "ਹੋਲੀ / ਹੋਲਾ ਮਹੱਲਾ",
          "Independence Day": "ਆਜ਼ਾਦੀ ਦਿਵਸ",
          "Raksha Bandhan": "ਰੱਖੜੀ",
          "Diwali (Lakshmi Puja)": "ਦਿਵਾਲੀ / ਬੰਦੀ ਛੋੜ ਦਿਵਸ",
          "Christmas Day": "ਕ੍ਰਿਸਮਸ"
        }
      },
      kn: {
        locale: "kn-IN",
        appTitle: "ಡಿಜಿಟಲ್ ಪಂಚಾಂಗ",
        appSubtitle: "ಭಾರತೀಯ ಕ್ಯಾಲೆಂಡರ್, ಹಬ್ಬಗಳು, ಏಕಾದಶಿ ದಿನಾಂಕಗಳು ಮತ್ತು ಸಂವತ್ಸರ ಮಾರ್ಗದರ್ಶಿ",
        liveBadge: "ದೈನಂದಿನ ಮೋಡ್ • ಸ್ವಯಂ ನವೀಕರಣ",
        liveClockLabel: "ಪ್ರಸ್ತುತ ಸಮಯ",
        todayHighlight: "ಇಂದಿನ ವಿಶೇಷ",
        activeEra: "ಪ್ರಸ್ತುತ ಸಂವತ್ಸರ",
        nextFestival: "ಮುಂದಿನ ಪ್ರಮುಖ ಹಬ್ಬ",
        langLabel: "ಭಾಷೆ / Language",
        prev: "← ಹಿಂದಿನ",
        next: "ಮುಂದಿನ →",
        jumpToday: "ಇಂದಿಗೆ ಹೋಗಿ",
        close: "ಮುಚ್ಚಿ",
        askTitle: "ಪಂಚಾಂಗವನ್ನು ಕೇಳಿ",
        askSubtitle: "2027 ರ ಹಬ್ಬಗಳು ಮತ್ತು ಏಕಾದಶಿ ಬಗ್ಗೆ ತ್ವರಿತ ಉತ್ತರಗಳು",
        askBtn: "ಕೇಳಿ",
        chatPlaceholder: "ಉದಾ: ದೀಪಾವಳಿ ಯಾವಾಗ?",
        greeting: "ನಮಸ್ಕಾರ! <strong>2027 ರ ಹಬ್ಬಗಳು</strong> ಅಥವಾ <strong>ಏಕಾದಶಿ</strong> ಬಗ್ಗೆ ಕೇಳಿ.",
        legendSun: "ಭಾನುವಾರ",
        legendFest: "ಪ್ರಮುಖ ಹಬ್ಬ",
        legendEk: "ಏಕಾದಶಿ",
        legendToday: "ಇಂದು (2027)",
        observanceLabel: "ಹಬ್ಬ",
        observancesLabel: "ಹಬ್ಬಗಳು",
        selectedDateLabel: "ಆಯ್ಕೆಮಾಡಿದ ದಿನಾಂಕದ ವಿವರ",
        noEventsDay: "ಈ ದಿನಾಂಕದಂದು ಯಾವುದೇ ಪ್ರಮುಖ ಹಬ್ಬವಿಲ್ಲ.",
        noEventsMonth: "ಹಬ್ಬಗಳಿಲ್ಲ.",
        todayBadge: "ಇಂದು",
        inDays: (d) => `${d} ದಿನಗಳಲ್ಲಿ`,
        tomorrow: "ನಾಳೆ",
        todayExcl: "ಇಂದು!",
        daysAgo: (d) => `${d} ದಿನಗಳ ಹಿಂದೆ`,
        eraVikram: "ವಿಕ್ರಮ ಸಂವತ್ಸರ",
        eraShaka: "ಶಾಲಿವಾಹನ ಶಕ",
        eraOther: "ಹಿಜ್ರಿ / ಬಂಗಾಳಿ / ನೇಪಾಳಿ",
        hijri: "ಹಿಜ್ರಿ",
        bengali: "ಬಂಗಾಳಿ",
        nepali: "ನೇಪಾಳಿ",
        months: ["ಜನವರಿ","ಫೆಬ್ರವರಿ","ಮಾರ್ಚ್","ಏಪ್ರಿಲ್","ಮೇ","ಜೂನ್","ಜುಲೈ","ಆಗಸ್ಟ್","ಸೆಪ್ಟೆಂಬರ್","ಅಕ್ಟೋಬರ್","ನವೆಂಬರ್","ಡಿಸೆಂಬರ್"],
        monthsShort: ["ಜನ","ಫೆಬ್ರ","ಮಾರ್","ಏಪ್ರಿ","ಮೇ","ಜೂನ್","ಜುಲೈ","ಆಗ","ಸೆಪ್ಟೆ","ಅಕ್ಟೋ","ನವೆಂ","ಡಿಸೆಂ"],
        weekdays: ["ಭಾನು","ಸೋಮ","ಮಂಗಳ","ಬುಧ","ಗುರು","ಶುಕ್ರ","ಶನಿ"],
        chips: {
          nextFestival: { label: "ಮುಂದಿನ ಹಬ್ಬ?", q: "Next festival?" },
          diwali: { label: "ದೀಪಾವಳಿ ಯಾವಾಗ?", q: "Diwali" },
          holi: { label: "ಹೋಳಿ 2027", q: "Holi" },
          shivratri: { label: "ಶಿವರಾತ್ರಿ", q: "Shivratri" },
          ekadashi: { label: "ಏಕಾದಶಿ ದಿನಾಂಕಗಳು", q: "Ekadashi" },
          sankranti: { label: "ಮಕರ ಸಂಕ್ರಾಂತಿ", q: "Makar Sankranti" }
        },
        ansNextFest: (title, date, cd) => `ಮುಂದಿನ ಹಬ್ಬ: <strong>${title}</strong> (${date}). ${cd}`,
        ansEkadashi: (count) => `2027 ರ ಎಲ್ಲಾ <strong>${count} ಏಕಾದಶಿ ದಿನಾಂಕಗಳು</strong>:`,
        ansToday: (today, upText) => `ಇಂದು <strong>${today}</strong>.${upText}`,
        ansMatchOne: (title, date, cd) => `<strong>${title}</strong> ದಿನಾಂಕ: <strong>${date}</strong>. ${cd}`,
        ansMatchMany: (count) => `<strong>${count} ದಿನಾಂಕಗಳು</strong> ಸಿಕ್ಕಿವೆ:`,
        ansNotFound: (q) => `"<em>${q}</em>" ಗೆ ಮಾಹಿತಿ ಸಿಗಲಿಲ್ಲ.`,
        festivals: {
          "Makar Sankranti / Pongal / Guru Gobind Singh Jayanti": "ಮಕರ ಸಂಕ್ರಾಂತಿ",
          "Republic Day": "ಗಣರಾಜ್ಯೋತ್ಸವ",
          "Maha Shivaratri": "ಮಹಾ ಶಿವರಾತ್ರಿ",
          "Holi": "ಹೋಳಿ",
          "Independence Day": "ಸ್ವಾತಂತ್ರ್ಯ ದಿನಾಚರಣೆ",
          "Ganesh Chaturthi": "ಗಣೇಶ ಚತುರ್ಥಿ",
          "Dussehra (Vijayadashami)": "ದಸರಾ (ವಿಜಯದಶಮಿ)",
          "Diwali (Lakshmi Puja)": "ದೀಪಾವಳಿ",
          "Christmas Day": "ಕ್ರಿಸ್ಮಸ್"
        }
      },
      mr: {
        locale: "mr-IN",
        appTitle: "डिजिटल पंचांग",
        appSubtitle: "भारतीय दिनदर्शिका, सण, एकादशी तारखा आणि संवत् मार्गदर्शिका",
        liveBadge: "दैनिक मोड • आपोआप अपडेट होते",
        liveClockLabel: "सध्याची वेळ",
        todayHighlight: "आजचे विशेष",
        activeEra: "सक्रिय संवत्",
        nextFestival: "पुढील प्रमुख सण",
        langLabel: "भाषा / Language",
        prev: "← मागील",
        next: "पुढील →",
        jumpToday: "आजवर जा",
        close: "बंद करा",
        askTitle: "पंचांगाला विचारा",
        askSubtitle: "2027 मधील सण आणि एकादशीची त्वरित उत्तरे",
        askBtn: "विचारा",
        chatPlaceholder: "उदा. दिवाळी कधी आहे?",
        greeting: "नमस्कार! <strong>2027 मधील सण</strong>, <strong>एकादशी</strong> किंवा <strong>संवत्</strong> बद्दल विचारा.",
        legendSun: "रविवार",
        legendFest: "प्रमुख सण / उत्सव",
        legendEk: "एकादशी",
        legendToday: "आज (2027)",
        observanceLabel: "सण",
        observancesLabel: "सण",
        selectedDateLabel: "निवडलेल्या तारखेचा तपशील",
        noEventsDay: "या तारखेला कोणताही प्रमुख सण नोंदवलेला नाही.",
        noEventsMonth: "कोणतेही सण नाहीत.",
        todayBadge: "आज",
        inDays: (d) => `${d} दिवसांत`,
        tomorrow: "उद्या",
        todayExcl: "आज!",
        daysAgo: (d) => `${d} दिवसांपूर्वी`,
        eraVikram: "विक्रम संवत्",
        eraShaka: "शालिवाहन शक",
        eraOther: "हिजरी / बंगाली / नेपाळी",
        hijri: "हिजरी",
        bengali: "बंगाली",
        nepali: "नेपाळी",
        months: ["जानेवारी","फेब्रुवारी","मार्च","एप्रिल","मे","जून","जुलै","ऑगस्ट","सप्टेंबर","ऑक्टोबर","नोव्हेंबर","डिसेंबर"],
        monthsShort: ["जाने","फेब्रु","मार्च","एप्रि","मे","जून","जुलै","ऑग","सप्टें","ऑक्टो","नोव्हें","डिसें"],
        weekdays: ["रवि","सोम","मंगळ","बुध","गुरु","शुक्र","शनि"],
        chips: {
          nextFestival: { label: "पुढचा सण?", q: "Next festival?" },
          diwali: { label: "दिवाळी कधी आहे?", q: "Diwali" },
          holi: { label: "होळी 2027", q: "Holi" },
          shivratri: { label: "शिवरात्री", q: "Shivratri" },
          ekadashi: { label: "एकादशी तारखा", q: "Ekadashi" },
          sankranti: { label: "मकर संक्रांत", q: "Makar Sankranti" }
        },
        ansNextFest: (title, date, cd) => `पुढील सण <strong>${title}</strong> (${date}) आहे. ${cd}`,
        ansEkadashi: (count) => `2027 मधील सर्व <strong>${count} एकादशी तारखा</strong>:`,
        ansToday: (today, upText) => `आज <strong>${today}</strong> आहे.${upText}`,
        ansMatchOne: (title, date, cd) => `<strong>${title}</strong> तारीख: <strong>${date}</strong>. ${cd}`,
        ansMatchMany: (count) => `<strong>${count} तारखा</strong> सापडल्या:`,
        ansNotFound: (q) => `"<em>${q}</em>" साठी माहिती सापडली नाही.`,
        festivals: {
          "Makar Sankranti / Pongal / Guru Gobind Singh Jayanti": "मकर संक्रांत",
          "Republic Day": "प्रजासत्ताक दिन",
          "Maha Shivaratri": "महा शिवरात्री",
          "Holi": "होळी / धुळवड",
          "Independence Day": "स्वातंत्र्य दिन",
          "Raksha Bandhan": "रक्षाबंधन",
          "Ganesh Chaturthi": "गणेश चतुर्थी",
          "Dussehra (Vijayadashami)": "दसरा (विजयादशमी)",
          "Diwali (Lakshmi Puja)": "दिवाळी (लक्ष्मीपूजन)",
          "Christmas Day": "नाताळ"
        }
      }
    };

    let currentLang = "en";
    const t = () => I18N[currentLang] || I18N.en;
    const translateFest = (title) => (t().festivals && t().festivals[title]) ? t().festivals[title] : title;

    // =========================================================================
    // 2. COMPLETE 2027 CALENDAR & ERA METADATA
    // =========================================================================
    const MONTHS_2027 = [
      {
        index: 0, days: 31, startDay: 5, // Jan 1, 2027 = Friday
        vikram: "2083 (Poush Krishna 9 – Magh Krishna 10; Magh starts Jan 23)",
        shaka: "1948 (Magh starts Jan 21)",
        hijri: "1448", bengali: "1433", nepali: "1147"
      },
      {
        index: 1, days: 28, startDay: 1, // Feb 1, 2027 = Monday
        vikram: "2083 (Magh Krishna 10 – Phalguna Krishna 8; Phalguna starts Feb 21)",
        shaka: "1948 (Phalguna starts Feb 20)",
        hijri: "1448", bengali: "1433", nepali: "1147"
      },
      {
        index: 2, days: 31, startDay: 1, // Mar 1, 2027 = Monday
        vikram: "2083 (Phalguna Krishna 9 – Chaitra Krishna 9; Chaitra starts Mar 23)",
        shaka: "1948–49 (Chaitra starts Mar 22)",
        hijri: "1448", bengali: "1433", nepali: "1147"
      },
      {
        index: 3, days: 30, startDay: 4, // Apr 1, 2027 = Thursday
        vikram: "2083–84 (Chaitra Krishna 10 – Vaishakha Krishna 9; Vaishakha starts Apr 21)",
        shaka: "1949 (Vaishakha starts Apr 21)",
        hijri: "1448", bengali: "1433–34", nepali: "1147"
      },
      {
        index: 4, days: 31, startDay: 6, // May 1, 2027 = Saturday
        vikram: "2084 (Vaishakha Krishna 10 – Jyeshtha Krishna 10; Jyeshtha starts May 21)",
        shaka: "1949 (Jyeshtha starts May 22)",
        hijri: "1448", bengali: "1434", nepali: "1147"
      },
      {
        index: 5, days: 30, startDay: 2, // Jun 1, 2027 = Tuesday
        vikram: "2084 (Jyeshtha Krishna 11 – Ashadha Krishna 11; Ashadha starts Jun 20)",
        shaka: "1949 (Ashadha starts Jun 22)",
        hijri: "1448–49", bengali: "1434", nepali: "1147"
      },
      {
        index: 6, days: 31, startDay: 4, // Jul 1, 2027 = Thursday
        vikram: "2084 (Ashadha Krishna 12 – Shravana Krishna 11; Shravana starts Jul 19)",
        shaka: "1949 (Shravana starts Jul 23)",
        hijri: "1449", bengali: "1434", nepali: "1147"
      },
      {
        index: 7, days: 31, startDay: 0, // Aug 1, 2027 = Sunday
        vikram: "2084 (Shravana Krishna 12 – Bhadrapada Krishna 12; Bhadrapada starts Aug 18)",
        shaka: "1949 (Bhadrapada starts Aug 23)",
        hijri: "1449", bengali: "1434", nepali: "1147"
      },
      {
        index: 8, days: 30, startDay: 3, // Sep 1, 2027 = Wednesday
        vikram: "2084 (Bhadrapada Shukla 1 – Ashwin Krishna 30; Ashwin starts Sep 16)",
        shaka: "1949 (Ashwin starts Sep 23)",
        hijri: "1449", bengali: "1434", nepali: "1147"
      },
      {
        index: 9, days: 31, startDay: 5, // Oct 1, 2027 = Friday
        vikram: "2084 (Ashwin Shukla 2 – Kartika Shukla 2; Kartika starts Oct 16)",
        shaka: "1949 (Kartika starts Oct 23)",
        hijri: "1449", bengali: "1434", nepali: "1147–48"
      },
      {
        index: 10, days: 30, startDay: 1, // Nov 1, 2027 = Monday
        vikram: "2084 (Kartika Shukla 3 – Margashirsha Shukla 2; Margashirsha starts Nov 15)",
        shaka: "1949 (Margashirsha starts Nov 22)",
        hijri: "1449", bengali: "1434", nepali: "1147–48"
      },
      {
        index: 11, days: 31, startDay: 3, // Dec 1, 2027 = Wednesday
        vikram: "2084 (Margashirsha Shukla 3 – Pausha Shukla 3; Pausha starts Dec 14)",
        shaka: "1949 (Pausha starts Dec 22)",
        hijri: "1449", bengali: "1434", nepali: "1148"
      }
    ];

    // Key 2027 Festivals, National Days & Ekadashi Observances
    const FESTIVALS_2027 = [
      { date: "2027-01-01", title: "English New Year", type: "national" },
      { date: "2027-01-03", title: "Saphala Ekadashi", type: "ekadashi" },
      { date: "2027-01-13", title: "Lohri", type: "festival" },
      { date: "2027-01-15", title: "Makar Sankranti / Pongal / Guru Gobind Singh Jayanti", type: "festival" },
      { date: "2027-01-18", title: "Pausha Putrada Ekadashi", type: "ekadashi" },
      { date: "2027-01-26", title: "Republic Day", type: "national" },
      { date: "2027-02-02", title: "Shattila Ekadashi", type: "ekadashi" },
      { date: "2027-02-11", title: "Vasant Panchami (Saraswati Puja)", type: "festival" },
      { date: "2027-02-17", title: "Jaya Ekadashi", type: "ekadashi" },
      { date: "2027-03-04", title: "Vijaya Ekadashi", type: "ekadashi" },
      { date: "2027-03-06", title: "Maha Shivaratri", type: "festival" },
      { date: "2027-03-18", title: "Amalaki Ekadashi", type: "ekadashi" },
      { date: "2027-03-21", title: "Holika Dahan / Chhoti Holi", type: "festival" },
      { date: "2027-03-22", title: "Holi", type: "festival" },
      { date: "2027-04-02", title: "Papmochani Ekadashi", type: "ekadashi" },
      { date: "2027-04-15", title: "Ram Navami", type: "festival" },
      { date: "2027-04-17", title: "Kamada Ekadashi", type: "ekadashi" },
      { date: "2027-04-20", title: "Hanuman Jayanti", type: "festival" },
      { date: "2027-05-02", title: "Varuthini Ekadashi", type: "ekadashi" },
      { date: "2027-05-09", title: "Akshaya Tritiya", type: "festival" },
      { date: "2027-05-16", title: "Mohini Ekadashi", type: "ekadashi" },
      { date: "2027-05-20", title: "Buddha Purnima", type: "festival" },
      { date: "2027-06-01", title: "Apara Ekadashi", type: "ekadashi" },
      { date: "2027-06-14", title: "Nirjala Ekadashi", type: "ekadashi" },
      { date: "2027-06-30", title: "Yogini Ekadashi", type: "ekadashi" },
      { date: "2027-07-14", title: "Devshayani Ekadashi", type: "ekadashi" },
      { date: "2027-07-18", title: "Guru Purnima", type: "festival" },
      { date: "2027-07-29", title: "Kamika Ekadashi", type: "ekadashi" },
      { date: "2027-08-13", title: "Shravana Putrada Ekadashi", type: "ekadashi" },
      { date: "2027-08-15", title: "Independence Day", type: "national" },
      { date: "2027-08-17", title: "Raksha Bandhan", type: "festival" },
      { date: "2027-08-25", title: "Krishna Janmashtami", type: "festival" },
      { date: "2027-08-27", title: "Aja Ekadashi", type: "ekadashi" },
      { date: "2027-09-04", title: "Ganesh Chaturthi", type: "festival" },
      { date: "2027-09-11", title: "Parsva Ekadashi", type: "ekadashi" },
      { date: "2027-09-12", title: "Onam", type: "festival" },
      { date: "2027-09-26", title: "Indira Ekadashi", type: "ekadashi" },
      { date: "2027-10-02", title: "Gandhi Jayanti", type: "national" },
      { date: "2027-10-09", title: "Dussehra (Vijayadashami)", type: "festival" },
      { date: "2027-10-10", title: "Papankusha Ekadashi", type: "ekadashi" },
      { date: "2027-10-18", title: "Karwa Chauth", type: "festival" },
      { date: "2027-10-25", title: "Rama Ekadashi", type: "ekadashi" },
      { date: "2027-10-27", title: "Dhanteras", type: "festival" },
      { date: "2027-10-29", title: "Diwali (Lakshmi Puja)", type: "festival" },
      { date: "2027-10-30", title: "Govardhan Puja", type: "festival" },
      { date: "2027-10-31", title: "Bhai Dooj", type: "festival" },
      { date: "2027-11-04", title: "Chhath Puja", type: "festival" },
      { date: "2027-11-09", title: "Devutthana Ekadashi", type: "ekadashi" },
      { date: "2027-11-24", title: "Utpanna Ekadashi", type: "ekadashi" },
      { date: "2027-12-09", title: "Mokshada Ekadashi", type: "ekadashi" },
      { date: "2027-12-23", title: "Saphala Ekadashi", type: "ekadashi" },
      { date: "2027-12-25", title: "Christmas Day", type: "festival" }
    ];

    const festivalsByDate = {};
    FESTIVALS_2027.forEach((f) => {
      if (!festivalsByDate[f.date]) festivalsByDate[f.date] = [];
      festivalsByDate[f.date].push(f);
    });

    // =========================================================================
    // 3. STATE & DOM REFERENCES
    // =========================================================================
    const nowInit = new Date();
    let activeMonthIndex = nowInit.getFullYear() === 2027 ? nowInit.getMonth() : 0;

    const elLangSelect = document.getElementById("langSelect");
    const elLiveClock = document.getElementById("liveClock");
    const elLiveDateShort = document.getElementById("liveDateShort");
    const elTodayFullLabel = document.getElementById("todayFullLabel");
    const elTodayStatusNote = document.getElementById("todayStatusNote");
    const elTodayEraLabel = document.getElementById("todayEraLabel");
    const elTodayShakaLabel = document.getElementById("todayShakaLabel");
    const elNextFestivalName = document.getElementById("nextFestivalName");
    const elNextFestivalCountdown = document.getElementById("nextFestivalCountdown");

    const elPrevMonthBtn = document.getElementById("prevMonthBtn");
    const elNextMonthBtn = document.getElementById("nextMonthBtn");
    const elJumpTodayBtn = document.getElementById("jumpTodayBtn");
    const elActiveMonthHeading = document.getElementById("activeMonthHeading");
    const elMonthPills = document.getElementById("monthPills");
    const elEraCardsGrid = document.getElementById("eraCardsGrid");
    const elWeekdayHeaders = document.getElementById("weekdayHeaders");
    const elCalendarGrid = document.getElementById("calendarGrid");

    const elSelectedDateDetail = document.getElementById("selectedDateDetail");
    const elDetailDateHeading = document.getElementById("detailDateHeading");
    const elDetailMonthEra = document.getElementById("detailMonthEra");
    const elDetailObservancesList = document.getElementById("detailObservancesList");
    const elCloseDetailBtn = document.getElementById("closeDetailBtn");

    const elMonthlyListTitle = document.getElementById("monthlyListTitle");
    const elMonthFestivalCount = document.getElementById("monthFestivalCount");
    const elMonthlyFestivalList = document.getElementById("monthlyFestivalList");

    const elChatMessages = document.getElementById("chatMessages");
    const elChatForm = document.getElementById("chatForm");
    const elChatInput = document.getElementById("chatInput");

    // =========================================================================
    // 4. DATE UTILITIES
    // =========================================================================
    function toISO(year, monthIndex, day) {
      return `${year}-${String(monthIndex + 1).padStart(2, "0")}-${String(day).padStart(2, "0")}`;
    }

    function parseISO(isoStr) {
      const [y, m, d] = isoStr.split("-").map(Number);
      return new Date(y, m - 1, d);
    }

    function daysFromToday(targetDate) {
      const now = new Date();
      const todayMidnight = new Date(now.getFullYear(), now.getMonth(), now.getDate());
      const targetMidnight = new Date(targetDate.getFullYear(), targetDate.getMonth(), targetDate.getDate());
      return Math.round((targetMidnight - todayMidnight) / (1000 * 60 * 60 * 24));
    }

    function formatReadableDate(isoStr) {
      const dt = parseISO(isoStr);
      return dt.toLocaleDateString(t().locale, {
        weekday: "long",
        day: "numeric",
        month: "long",
        year: "numeric"
      });
    }

    function findNearestUpcomingFestival() {
      const candidates = FESTIVALS_2027
        .filter((f) => f.type === "festival" || f.type === "national")
        .map((f) => {
          const dt = parseISO(f.date);
          return { ...f, dateObj: dt, diff: daysFromToday(dt) };
        })
        .filter((f) => f.diff >= 0)
        .sort((a, b) => a.diff - b.diff);
      return candidates[0] || null;
    }

    // =========================================================================
    // 5. LIVE DAILY BANNER & LANGUAGE UI
    // =========================================================================
    function updateDailyBannerAndClock() {
      const now = new Date();
      const lang = t();
      elLiveClock.textContent = now.toLocaleTimeString(lang.locale, {
        hour: "2-digit", minute: "2-digit", second: "2-digit", hour12: true
      });
      elLiveDateShort.textContent = now.toLocaleDateString(lang.locale, {
        weekday: "short", day: "numeric", month: "short", year: "numeric"
      });
      elTodayFullLabel.textContent = now.toLocaleDateString(lang.locale, {
        weekday: "long", day: "numeric", month: "long", year: "numeric"
      });

      const isoToday = toISO(now.getFullYear(), now.getMonth(), now.getDate());
      if (now.getFullYear() === 2027) {
        const mInfo = MONTHS_2027[now.getMonth()];
        elTodayEraLabel.textContent = `${lang.eraVikram} ${mInfo.vikram.split(" ")[0]}`;
        elTodayShakaLabel.textContent = `${lang.eraShaka} ${mInfo.shaka.split(" ")[0]}`;
        const todaysFests = festivalsByDate[isoToday];
        elTodayStatusNote.textContent = (todaysFests && todaysFests.length)
          ? `${lang.todayBadge}: ${todaysFests.map((x) => translateFest(x.title)).join(" • ")}`
          : `${lang.months[now.getMonth()]} 2027`;
      } else {
        elTodayEraLabel.textContent = `${lang.eraVikram} 2083–2084`;
        elTodayShakaLabel.textContent = `${lang.eraShaka} 1948–1949`;
        elTodayStatusNote.textContent = "2027 Digital Panchang";
      }

      const upcoming = findNearestUpcomingFestival();
      if (upcoming) {
        elNextFestivalName.textContent = translateFest(upcoming.title);
        const whenStr = upcoming.dateObj.toLocaleDateString(lang.locale, { day: "numeric", month: "short", year: "numeric" });
        if (upcoming.diff === 0) elNextFestivalCountdown.textContent = `${lang.todayExcl} (${whenStr})`;
        else if (upcoming.diff === 1) elNextFestivalCountdown.textContent = `${lang.tomorrow} • ${whenStr}`;
        else elNextFestivalCountdown.textContent = `${lang.inDays(upcoming.diff)} • ${whenStr}`;
      } else {
        elNextFestivalName.textContent = "2027";
        elNextFestivalCountdown.textContent = "--";
      }
    }

    function applyStaticLanguageUI() {
      const lang = t();
      document.getElementById("uiLiveBadge").textContent = lang.liveBadge;
      document.getElementById("uiAppTitle").textContent = lang.appTitle;
      document.getElementById("uiAppSubtitle").textContent = lang.appSubtitle;
      document.getElementById("uiLangLabel").textContent = lang.langLabel;
      document.getElementById("uiLiveClockLabel").textContent = lang.liveClockLabel;
      document.getElementById("uiTodayHighlightLabel").textContent = lang.todayHighlight;
      document.getElementById("uiActiveEraLabel").textContent = lang.activeEra;
      document.getElementById("uiNextFestivalLabel").textContent = lang.nextFestival;
      document.getElementById("uiSelectedDateLabel").textContent = lang.selectedDateLabel;
      elPrevMonthBtn.textContent = lang.prev;
      elNextMonthBtn.textContent = lang.next;
      elJumpTodayBtn.textContent = lang.jumpToday;
      elCloseDetailBtn.textContent = lang.close;
      document.getElementById("uiLegendSun").textContent = lang.legendSun;
      document.getElementById("uiLegendFest").textContent = lang.legendFest;
      document.getElementById("uiLegendEk").textContent = lang.legendEk;
      document.getElementById("uiLegendToday").textContent = lang.legendToday;
      document.getElementById("uiAskTitle").textContent = lang.askTitle;
      document.getElementById("uiAskSubtitle").textContent = lang.askSubtitle;
      document.getElementById("uiAskBtn").textContent = lang.askBtn;
      elChatInput.placeholder = lang.chatPlaceholder;

      elWeekdayHeaders.innerHTML = lang.weekdays.map((wd, idx) =>
        idx === 0
          ? `<div class="py-3 bg-rose-700 text-white border-r border-rose-600/40">${wd}</div>`
          : `<div class="py-3 bg-emerald-900 text-white ${idx < 6 ? "border-r border-emerald-800/60" : ""}">${wd}</div>`
      ).join("");

      document.querySelectorAll(".quick-chip").forEach((chip) => {
        const key = chip.getAttribute("data-key");
        if (lang.chips[key]) {
          chip.textContent = lang.chips[key].label;
          chip.setAttribute("data-q", lang.chips[key].q);
        }
      });

      elChatMessages.innerHTML = `
        <div class="bg-slate-100 text-slate-800 rounded-2xl rounded-tl-sm px-3.5 py-2.5 text-sm leading-relaxed">
          ${lang.greeting}
        </div>
      `;
    }

    // =========================================================================
    // 6. CALENDAR RENDERING
    // =========================================================================
    function renderMonthPills() {
      const lang = t();
      elMonthPills.innerHTML = "";
      MONTHS_2027.forEach((m) => {
        const btn = document.createElement("button");
        btn.type = "button";
        const active = m.index === activeMonthIndex;
        btn.className = active
          ? "px-3 py-1.5 rounded-full text-xs font-bold bg-emerald-900 text-white shadow-sm cursor-pointer transition"
          : "px-3 py-1.5 rounded-full text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 cursor-pointer transition";
        btn.textContent = lang.monthsShort[m.index];
        btn.addEventListener("click", () => {
          activeMonthIndex = m.index;
          elSelectedDateDetail.classList.add("hidden");
          renderCalendar();
        });
        elMonthPills.appendChild(btn);
      });
    }

    function openDateDetail(day) {
      const lang = t();
      const m = MONTHS_2027[activeMonthIndex];
      const iso = toISO(2027, activeMonthIndex, day);
      const events = festivalsByDate[iso] || [];

      elDetailDateHeading.textContent = formatReadableDate(iso);
      elDetailMonthEra.textContent = `${lang.eraVikram} ${m.vikram} • ${lang.eraShaka} ${m.shaka} • ${lang.hijri} ${m.hijri} • ${lang.bengali} ${m.bengali} • ${lang.nepali} ${m.nepali}`;

      elDetailObservancesList.innerHTML = "";
      if (events.length === 0) {
        const p = document.createElement("p");
        p.className = "text-sm text-slate-600";
        p.textContent = lang.noEventsDay;
        elDetailObservancesList.appendChild(p);
      } else {
        events.forEach((ev) => {
          const badgeColor =
            ev.type === "ekadashi"
              ? "bg-emerald-100 text-emerald-900 border-emerald-300"
              : ev.type === "national"
              ? "bg-blue-100 text-blue-900 border-blue-300"
              : "bg-amber-100 text-amber-900 border-amber-300";
          const div = document.createElement("div");
          div.className = `flex items-center justify-between gap-2 px-3 py-2 rounded-xl border ${badgeColor}`;
          div.innerHTML = `
            <span class="font-bold text-sm">${translateFest(ev.title)}</span>
            <span class="text-[11px] uppercase font-semibold opacity-80 shrink-0">${ev.type}</span>
          `;
          elDetailObservancesList.appendChild(div);
        });
      }

      elSelectedDateDetail.classList.remove("hidden");
    }

    function renderCalendar() {
      const lang = t();
      const m = MONTHS_2027[activeMonthIndex];
      elActiveMonthHeading.textContent = `${lang.months[m.index]} 2027`;
      elPrevMonthBtn.disabled = activeMonthIndex === 0;
      elNextMonthBtn.disabled = activeMonthIndex === 11;

      renderMonthPills();

      // Render Era Equivalents Panel
      elEraCardsGrid.innerHTML = `
        <div class="bg-white rounded-xl border border-slate-200 border-l-4 border-l-amber-500 p-3.5 shadow-sm">
          <div class="text-[11px] uppercase font-bold tracking-wider text-slate-500">${lang.eraVikram}</div>
          <div class="text-sm font-semibold text-slate-900 mt-1">${m.vikram}</div>
        </div>
        <div class="bg-white rounded-xl border border-slate-200 border-l-4 border-l-emerald-600 p-3.5 shadow-sm">
          <div class="text-[11px] uppercase font-bold tracking-wider text-slate-500">${lang.eraShaka}</div>
          <div class="text-sm font-semibold text-slate-900 mt-1">${m.shaka}</div>
        </div>
        <div class="bg-white rounded-xl border border-slate-200 border-l-4 border-l-rose-600 p-3.5 shadow-sm">
          <div class="text-[11px] uppercase font-bold tracking-wider text-slate-500">${lang.eraOther}</div>
          <div class="text-sm font-semibold text-slate-900 mt-1 space-y-0.5">
            <div>${lang.hijri}: <span class="font-bold">${m.hijri}</span></div>
            <div>${lang.bengali}: <span class="font-bold">${m.bengali}</span> • ${lang.nepali}: <span class="font-bold">${m.nepali}</span></div>
          </div>
        </div>
      `;

      // Render Grid Cells
      elCalendarGrid.innerHTML = "";
      const today = new Date();
      const isCurrentMonth2027 = today.getFullYear() === 2027 && today.getMonth() === activeMonthIndex;

      const totalCells = Math.ceil((m.startDay + m.days) / 7) * 7;
      for (let i = 0; i < totalCells; i++) {
        const dayNum = i - m.startDay + 1;
        const isSunday = i % 7 === 0;
        const cell = document.createElement("button");
        cell.type = "button";

        if (dayNum < 1 || dayNum > m.days) {
          cell.className = "bg-slate-50 min-h-[72px] sm:min-h-[96px] p-2 cursor-default";
          cell.disabled = true;
          elCalendarGrid.appendChild(cell);
          continue;
        }

        const iso = toISO(2027, activeMonthIndex, dayNum);
        const dayEvents = festivalsByDate[iso] || [];
        const isToday = isCurrentMonth2027 && dayNum === today.getDate();

        let bgClass = isSunday ? "bg-rose-50/70 hover:bg-rose-100/70" : "bg-white hover:bg-amber-50/60";
        if (isToday) bgClass = "bg-emerald-50 ring-2 ring-inset ring-emerald-700";

        cell.className = `${bgClass} min-h-[72px] sm:min-h-[96px] p-1.5 sm:p-2 text-left flex flex-col justify-between transition cursor-pointer focus:outline-none focus:ring-2 focus:ring-amber-500`;

        const numberHtml = `
          <div class="flex items-center justify-between w-full">
            <span class="text-sm sm:text-base font-extrabold ${isSunday ? "text-rose-700" : "text-slate-800"}">${dayNum}</span>
            ${isToday ? `<span class="text-[9px] font-bold uppercase px-1.5 py-0.5 rounded bg-emerald-700 text-white">${lang.todayBadge}</span>` : ""}
          </div>
        `;

        let badgesHtml = "";
        if (dayEvents.length > 0) {
          badgesHtml = `<div class="mt-1 space-y-1 w-full">`;
          dayEvents.slice(0, 2).forEach((ev) => {
            const pillBg =
              ev.type === "ekadashi"
                ? "bg-emerald-700 text-white"
                : ev.type === "national"
                ? "bg-blue-700 text-white"
                : "bg-amber-500 text-white";
            const localTitle = translateFest(ev.title);
            const shortTitle = localTitle.split(" / ")[0].replace(" (Lakshmi Puja)", "");
            badgesHtml += `
              <div class="${pillBg} text-[9px] sm:text-[10px] font-semibold leading-tight px-1.5 py-0.5 rounded truncate" title="${localTitle}">
                ${shortTitle}
              </div>
            `;
          });
          badgesHtml += `</div>`;
        }

        cell.innerHTML = numberHtml + badgesHtml;
        cell.addEventListener("click", () => openDateDetail(dayNum));
        elCalendarGrid.appendChild(cell);
      }

      // Render Monthly Festival Summary List
      const monthPrefix = `2027-${String(activeMonthIndex + 1).padStart(2, "0")}-`;
      const monthEvents = FESTIVALS_2027.filter((f) => f.date.startsWith(monthPrefix));
      elMonthFestivalCount.textContent = `${monthEvents.length} ${monthEvents.length === 1 ? lang.observanceLabel : lang.observancesLabel}`;
      elMonthlyListTitle.textContent = `${lang.monthsShort[m.index]} 2027 ${lang.observancesLabel}`;

      elMonthlyFestivalList.innerHTML = "";
      if (monthEvents.length === 0) {
        elMonthlyFestivalList.innerHTML = `<li class="text-slate-500 text-xs">${lang.noEventsMonth}</li>`;
      } else {
        monthEvents.forEach((ev) => {
          const dNum = parseInt(ev.date.split("-")[2], 10);
          const dotColor =
            ev.type === "ekadashi"
              ? "bg-emerald-600"
              : ev.type === "national"
              ? "bg-blue-600"
              : "bg-amber-500";
          const li = document.createElement("li");
          li.className = "flex items-start gap-2.5 p-2 rounded-xl hover:bg-slate-50 cursor-pointer transition border border-transparent hover:border-slate-200";
          li.innerHTML = `
            <span class="w-2 h-2 rounded-full ${dotColor} mt-1.5 shrink-0"></span>
            <div class="flex-1 min-w-0">
              <div class="font-semibold text-slate-900 leading-snug">${translateFest(ev.title)}</div>
              <div class="text-xs text-slate-500">${lang.monthsShort[m.index]} ${dNum}, 2027</div>
            </div>
          `;
          li.addEventListener("click", () => openDateDetail(dNum));
          elMonthlyFestivalList.appendChild(li);
        });
      }
    }

    // =========================================================================
    // 7. MULTILINGUAL "ASK THE PANCHANG" Q&A ENGINE
    // =========================================================================
    function formatCountdownText(isoStr) {
      const lang = t();
      const diff = daysFromToday(parseISO(isoStr));
      if (diff === 0) return lang.todayExcl;
      if (diff === 1) return lang.tomorrow;
      if (diff > 1) return lang.inDays(diff);
      return lang.daysAgo(Math.abs(diff));
    }

    function answerQuestion(rawQuery) {
      const lang = t();
      const q = rawQuery.trim().toLowerCase();
      if (!q) return lang.greeting;

      if (q.includes("next festival") || q.includes("upcoming") || q.includes("nearest") || q.includes("अगला") || q.includes("அடுத்த") || q.includes("পরবর্তী") || q.includes("पुढचा")) {
        const up = findNearestUpcomingFestival();
        if (!up) return "2027";
        return lang.ansNextFest(translateFest(up.title), formatReadableDate(up.date), formatCountdownText(up.date));
      }

      if (q.includes("ekadashi") || q.includes("एकादशी") || q.includes("ஏகாதசி") || q.includes("একাদশী") || q.includes("ഏകാദശി") || q.includes("એકાદશી") || q.includes("ਇਕਾਦਸ਼ੀ") || q.includes("ಏಕಾದಶಿ")) {
        const ekList = FESTIVALS_2027.filter((f) => f.type === "ekadashi");
        const items = ekList.map((e) => {
          const dt = parseISO(e.date);
          return `<li><strong>${dt.toLocaleDateString(lang.locale, { day: "numeric", month: "short" })}</strong>: ${translateFest(e.title)}</li>`;
        }).join("");
        return `${lang.ansEkadashi(ekList.length)}<ul class="list-disc pl-4 mt-1.5 space-y-0.5 text-xs">${items}</ul>`;
      }

      if (q.includes("today") || q.includes("samvat") || q.includes("shaka") || q.includes("आज") || q.includes("இன்று")) {
        const now = new Date();
        const todayStr = now.toLocaleDateString(lang.locale, { weekday: "long", day: "numeric", month: "long", year: "numeric" });
        const up = findNearestUpcomingFestival();
        const upText = up ? ` ${lang.nextFestival}: <strong>${translateFest(up.title)}</strong> (${formatReadableDate(up.date)}).` : "";
        return lang.ansToday(todayStr, upText);
      }

      const aliases = {
        shivratri: "maha shivaratri", "शिवरात्रि": "maha shivaratri", "சிவராத்திரி": "maha shivaratri",
        diwali: "diwali", deepawali: "diwali", "दिवाली": "diwali", "दीपावली": "diwali", "தீபாவளி": "diwali", "দীপাবলি": "diwali", "दिवाळी": "diwali", "ਦਿਵਾਲੀ": "diwali", "ದೀಪಾವಳಿ": "diwali", "દિવાળી": "diwali", "ദീപാവലി": "diwali",
        holi: "holi", "होली": "holi", "ஹோலி": "holi", "হোলি": "holi", "होळी": "holi",
        sankranti: "makar sankranti", pongal: "pongal", "संक्रांति": "makar sankranti", "பொங்கல்": "makar sankranti",
        rakhi: "raksha bandhan", janmashtami: "krishna janmashtami", ganesh: "ganesh chaturthi",
        dussehra: "dussehra", navratri: "ram navami", onam: "onam", christmas: "christmas"
      };

      let searchTerm = null;
      for (const [key, val] of Object.entries(aliases)) {
        if (q.includes(key)) { searchTerm = val; break; }
      }

      const cleanTokens = q
        .replace(/[^\w\s]/g, "")
        .split(/\s+/)
        .filter((w) => w.length > 2 && !["when", "date", "2027", "how", "many", "days", "until", "what", "show", "tell", "the", "for", "next", "is"].includes(w));

      const matches = FESTIVALS_2027.filter((f) => {
        const titleLower = f.title.toLowerCase();
        const localLower = translateFest(f.title).toLowerCase();
        if (searchTerm && titleLower.includes(searchTerm)) return true;
        if (localLower.includes(q)) return true;
        return cleanTokens.length > 0 && cleanTokens.some((tok) => titleLower.includes(tok));
      });

      if (matches.length === 1) {
        const m = matches[0];
        return lang.ansMatchOne(translateFest(m.title), formatReadableDate(m.date), formatCountdownText(m.date));
      }
      if (matches.length > 1) {
        const items = matches.slice(0, 8).map((m) =>
          `<li><strong>${translateFest(m.title)}</strong> — ${formatReadableDate(m.date)} (${formatCountdownText(m.date)})</li>`
        ).join("");
        return `${lang.ansMatchMany(matches.length)}<ul class="list-disc pl-4 mt-1.5 space-y-1 text-xs">${items}</ul>`;
      }

      return lang.ansNotFound(rawQuery);
    }

    function appendChatMessage(html, isUser) {
      const bubble = document.createElement("div");
      bubble.className = isUser
        ? "bg-emerald-900 text-white rounded-2xl rounded-tr-sm px-3.5 py-2.5 text-sm ml-8 text-right shadow-sm"
        : "bg-slate-100 text-slate-800 rounded-2xl rounded-tl-sm px-3.5 py-2.5 text-sm mr-4 leading-relaxed";
      bubble.innerHTML = html;
      elChatMessages.appendChild(bubble);
      elChatMessages.scrollTop = elChatMessages.scrollHeight;
    }

    function handleAsk(query) {
      const trimmed = query.trim();
      if (!trimmed) return;
      appendChatMessage(trimmed.replace(/</g, "&lt;").replace(/>/g, "&gt;"), true);
      const reply = answerQuestion(trimmed);
      setTimeout(() => appendChatMessage(reply, false), 150);
    }

    // =========================================================================
    // 8. EVENT LISTENERS & BOOTSTRAP
    // =========================================================================
    elPrevMonthBtn.addEventListener("click", () => {
      if (activeMonthIndex > 0) {
        activeMonthIndex--;
        elSelectedDateDetail.classList.add("hidden");
        renderCalendar();
      }
    });

    elNextMonthBtn.addEventListener("click", () => {
      if (activeMonthIndex < 11) {
        activeMonthIndex++;
        elSelectedDateDetail.classList.add("hidden");
        renderCalendar();
      }
    });

    elJumpTodayBtn.addEventListener("click", () => {
      const now = new Date();
      activeMonthIndex = now.getFullYear() === 2027 ? now.getMonth() : 0;
      elSelectedDateDetail.classList.add("hidden");
      renderCalendar();
    });

    elCloseDetailBtn.addEventListener("click", () => {
      elSelectedDateDetail.classList.add("hidden");
    });

    elChatForm.addEventListener("submit", (e) => {
      e.preventDefault();
      handleAsk(elChatInput.value);
      elChatInput.value = "";
    });

    document.querySelectorAll(".quick-chip").forEach((chip) => {
      chip.addEventListener("click", () => {
        const q = chip.getAttribute("data-q") || chip.textContent.trim();
        handleAsk(q);
      });
    });

    elLangSelect.addEventListener("change", (e) => {
      currentLang = e.target.value;
      document.documentElement.lang = currentLang;
      applyStaticLanguageUI();
      updateDailyBannerAndClock();
      renderCalendar();
      elSelectedDateDetail.classList.add("hidden");
    });

    // Boot application
    applyStaticLanguageUI();
    updateDailyBannerAndClock();
    setInterval(updateDailyBannerAndClock, 1000);
    renderCalendar();
  </script>
</body>
</html>
