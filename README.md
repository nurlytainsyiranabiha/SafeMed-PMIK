<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SafeMed: PMIK Ergonomic &amp; K3 Assistant</title>
  <!-- Google Fonts: Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
          },
          colors: {
            medblue: {
              50: '#f0f9ff',
              100: '#e0f2fe',
              200: '#bae6fd',
              500: '#0ea5e9',
              600: '#0284c7',
              700: '#0369a1',
              800: '#075985',
              900: '#0c4a6e',
            },
            medteal: {
              50: '#f0fdfa',
              100: '#ccfbf1',
              200: '#99f6e4',
              500: '#14b8a6',
              600: '#0d9488',
              700: '#0f766e',
              800: '#115e59',
            }
          }
        }
      }
    };
  </script>
  <style>
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-color: #f4f6f9;
      color: #0f172a;
    }

    /* Clean institutional medical portal header background */
    .hero-pattern {
      background-color: #ffffff;
      background-image: linear-gradient(to bottom, #f8fafc 0%, #ffffff 100%);
    }

    /* Custom radio card styling */
    .radio-pill input:checked + label.yes-pill {
      background-color: #0d9488;
      color: #ffffff;
      border-color: #0d9488;
      box-shadow: 0 2px 6px rgba(13, 148, 136, 0.2);
    }

    .radio-pill input:checked + label.no-pill {
      background-color: #e11d48;
      color: #ffffff;
      border-color: #e11d48;
      box-shadow: 0 2px 6px rgba(225, 29, 72, 0.2);
    }

    /* Range slider styling */
    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      height: 8px;
      background: #e2e8f0;
      border-radius: 999px;
      outline: none;
    }
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 22px;
      height: 22px;
      border-radius: 50%;
      background: #0284c7;
      cursor: pointer;
      border: 3px solid #ffffff;
      box-shadow: 0 2px 6px rgba(2, 132, 199, 0.35);
      transition: transform 0.15s ease;
    }
    input[type="range"]::-webkit-slider-thumb:hover {
      transform: scale(1.1);
    }

    /* Smooth fade-in animation */
    @keyframes fadeSlideUp {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    .animate-fade-up {
      animation: fadeSlideUp 0.35s ease-out forwards;
    }
  </style>
</head>
<body class="antialiased selection:bg-medteal-100 selection:text-medteal-800">

  <!-- Toast Notification -->
  <div id="toast-notification" class="fixed bottom-5 right-5 z-50 hidden transform transition-all duration-300 translate-y-4 opacity-0">
    <div class="flex items-center gap-3 bg-slate-900 text-white px-4 py-3 rounded-xl shadow-xl border border-slate-700/80 text-sm font-medium">
      <span class="flex h-6 w-6 items-center justify-center rounded-full bg-medteal-500/20 text-medteal-400">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
        </svg>
      </span>
      <span id="toast-message">Berhasil disalin ke clipboard!</span>
    </div>
  </div>

  <!-- Sticky Top Navigation Bar -->
  <header class="sticky top-0 z-40 bg-white border-b border-slate-200 shadow-xs">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16 md:h-20 gap-3">
        
        <!-- Brand & UGM Emblem Area -->
        <div class="flex items-center gap-3 sm:gap-4">
          <!-- SafeMed Brand Logo -->
          <a href="#" class="flex items-center gap-2.5 group">
            <div class="w-10 h-10 rounded-xl bg-medblue-700 flex items-center justify-center text-white shadow-xs group-hover:bg-medblue-800 transition-colors">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
              </svg>
            </div>
            <div>
              <span class="text-lg sm:text-xl font-extrabold tracking-tight text-slate-900">SafeMed</span>
              <span class="hidden sm:block text-[11px] font-semibold text-slate-500 -mt-1 tracking-wide">PMIK ERGONOMIC &amp; K3</span>
            </div>
          </a>

          <!-- Divider -->
          <div class="h-7 w-px bg-slate-200 hidden xs:block"></div>

          <!-- UGM Logo Slot / Emblem Badge (Interactive upload option for presentation) -->
          <div class="flex items-center gap-2 bg-slate-50 hover:bg-slate-100 border border-slate-200/90 rounded-xl px-2.5 py-1.5 transition cursor-pointer relative group" title="Klik untuk mengganti file logo UGM (opsional)" onclick="document.getElementById('ugm-logo-input').click()">
            <input type="file" id="ugm-logo-input" accept="image/*" class="hidden" onchange="previewUgmLogo(event)" />
            <div id="ugm-logo-container" class="w-8 h-8 sm:w-9 sm:h-9 rounded-lg bg-white border border-slate-200/80 flex items-center justify-center overflow-hidden shrink-0 p-0.5">
              <svg viewBox="0 0 120 120" class="w-full h-full" xmlns="http://www.w3.org/2000/svg" aria-label="Lambang Universitas Gadjah Mada">
                <defs>
                  <radialGradient id="ugmGold" cx="50%" cy="50%" r="50%">
                    <stop offset="0%" stop-color="#fde047"/>
                    <stop offset="55%" stop-color="#d97706"/>
                    <stop offset="100%" stop-color="#92400e"/>
                  </radialGradient>
                  <radialGradient id="ugmPetal" cx="50%" cy="40%" r="60%">
                    <stop offset="0%" stop-color="#fffbeb"/>
                    <stop offset="70%" stop-color="#f3ead3"/>
                    <stop offset="100%" stop-color="#d6c59f"/>
                  </radialGradient>
                </defs>
                <!-- 5 Kelopak Teratai Luar -->
                <g fill="url(#ugmPetal)" stroke="#b45309" stroke-width="1.2">
                  <path d="M60 12 C46 18, 36 34, 42 52 L60 60 L78 52 C84 34, 74 18, 60 12 Z"/>
                  <path d="M60 12 C46 18, 36 34, 42 52 L60 60 L78 52 C84 34, 74 18, 60 12 Z" transform="rotate(72 60 60)"/>
                  <path d="M60 12 C46 18, 36 34, 42 52 L60 60 L78 52 C84 34, 74 18, 60 12 Z" transform="rotate(144 60 60)"/>
                  <path d="M60 12 C46 18, 36 34, 42 52 L60 60 L78 52 C84 34, 74 18, 60 12 Z" transform="rotate(216 60 60)"/>
                  <path d="M60 12 C46 18, 36 34, 42 52 L60 60 L78 52 C84 34, 74 18, 60 12 Z" transform="rotate(288 60 60)"/>
                </g>
                <!-- 5 Ujung Daun Emas -->
                <g fill="url(#ugmGold)" stroke="#78350f" stroke-width="0.8">
                  <polygon points="60,6 54,24 66,24" transform="rotate(36 60 60)"/>
                  <polygon points="60,6 54,24 66,24" transform="rotate(108 60 60)"/>
                  <polygon points="60,6 54,24 66,24" transform="rotate(180 60 60)"/>
                  <polygon points="60,6 54,24 66,24" transform="rotate(252 60 60)"/>
                  <polygon points="60,6 54,24 66,24" transform="rotate(324 60 60)"/>
                </g>
                <!-- Bintang Kartika 5 Sudut -->
                <polygon points="60,8 68,42 106,45 74,64 88,98 60,76 32,98 46,64 14,45 52,42" fill="url(#ugmGold)" stroke="#78350f" stroke-width="1"/>
                <!-- Lingkaran Tengah -->
                <circle cx="60" cy="60" r="24" fill="#fffbeb" stroke="#92400e" stroke-width="2"/>
                <circle cx="60" cy="60" r="18" fill="#f59e0b" stroke="#78350f" stroke-width="1.5"/>
                <circle cx="60" cy="60" r="12" fill="#fde68a" stroke="#92400e" stroke-width="1.2"/>
                <circle cx="60" cy="60" r="7" fill="#ffffff" stroke="#78350f" stroke-width="1"/>
                <circle cx="60" cy="60" r="3" fill="#7f1d1d"/>
              </svg>
            </div>
            <div class="leading-tight pr-1">
              <div class="text-[11px] font-bold text-slate-800 tracking-tight">UGM</div>
              <div class="text-[9.5px] font-medium text-slate-500 hidden md:block">PMIK Project Day</div>
            </div>
          </div>
        </div>

        <!-- Desktop Navigation Links -->
        <nav class="hidden lg:flex items-center gap-1 xl:gap-1.5 text-sm font-semibold text-slate-600">
          <a href="#fitur-asesmen" data-i18n="nav_assessment" class="px-2.5 py-2 rounded-lg hover:text-medblue-700 hover:bg-slate-100 transition">Asesmen PMIK</a>
          <a href="#fitur-kalkulator" data-i18n="nav_calculator" class="px-2.5 py-2 rounded-lg hover:text-medblue-700 hover:bg-slate-100 transition">Dimensi &amp; Timer</a>
          <a href="#fitur-manekin3d" data-i18n="nav_3d" class="px-2.5 py-2 rounded-lg hover:text-medblue-700 hover:bg-slate-100 transition">Manekin 3D</a>
          <a href="#fitur-jsa" data-i18n="nav_jsa" class="px-2.5 py-2 rounded-lg hover:text-medblue-700 hover:bg-slate-100 transition">JSA Unit PMIK</a>
          <a href="#fitur-sbar" data-i18n="nav_sbar" class="px-2.5 py-2 rounded-lg hover:text-medblue-700 hover:bg-slate-100 transition">Laporan SBAR</a>
          <button type="button" onclick="openAboutModal()" data-i18n="nav_about" class="px-2.5 py-2 rounded-lg text-medblue-700 hover:bg-medblue-50 transition cursor-pointer">Tentang &amp; Referensi</button>
        </nav>

        <!-- Right Controls: About Icon (Mobile), Language Toggle & Mobile Menu Button -->
        <div class="flex items-center gap-1.5 sm:gap-2">
          <!-- About & References Quick Button on Mobile/Tablet -->
          <button type="button" onclick="openAboutModal()" class="lg:hidden inline-flex items-center gap-1 px-2.5 py-1.5 rounded-xl bg-slate-100 text-slate-800 border border-slate-200 text-xs font-bold hover:bg-slate-200 transition cursor-pointer" title="Tentang & Referensi">
            <svg class="w-4 h-4 text-medblue-700" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
            </svg>
            <span class="hidden sm:inline" data-i18n="nav_about">Tentang &amp; Referensi</span>
          </button>

          <!-- Bilingual Toggle Switch (ID / EN) -->
          <div class="inline-flex items-center bg-slate-100 p-1 rounded-xl border border-slate-200" role="group" aria-label="Language Switcher">
            <button type="button" id="btn-lang-id" onclick="setLanguage('id')" class="px-2.5 py-1.5 rounded-lg text-xs font-bold transition-all bg-medblue-700 text-white cursor-pointer">
              ID
            </button>
            <button type="button" id="btn-lang-en" onclick="setLanguage('en')" class="px-2.5 py-1.5 rounded-lg text-xs font-bold transition-all text-slate-600 hover:text-slate-900 cursor-pointer">
              EN
            </button>
          </div>

          <!-- Mobile Hamburger Button -->
          <button type="button" id="mobile-menu-btn" onclick="toggleMobileMenu()" class="lg:hidden p-2 rounded-xl text-slate-600 hover:text-slate-900 hover:bg-slate-100 border border-slate-200 cursor-pointer" aria-label="Toggle Menu">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div id="mobile-menu" class="hidden lg:hidden pb-4 pt-2 border-t border-slate-100">
        <div class="grid grid-cols-2 gap-2 text-sm font-semibold text-slate-700">
          <a href="#fitur-asesmen" onclick="toggleMobileMenu()" data-i18n="nav_assessment" class="px-3 py-2.5 rounded-xl bg-slate-50 hover:bg-slate-100 hover:text-medblue-700">Asesmen PMIK</a>
          <a href="#fitur-kalkulator" onclick="toggleMobileMenu()" data-i18n="nav_calculator" class="px-3 py-2.5 rounded-xl bg-slate-50 hover:bg-slate-100 hover:text-medblue-700">Dimensi &amp; Timer</a>
          <a href="#fitur-manekin3d" onclick="toggleMobileMenu()" data-i18n="nav_3d" class="px-3 py-2.5 rounded-xl bg-slate-50 hover:bg-slate-100 hover:text-medblue-700">Manekin 3D</a>
          <a href="#fitur-jsa" onclick="toggleMobileMenu()" data-i18n="nav_jsa" class="px-3 py-2.5 rounded-xl bg-slate-50 hover:bg-slate-100 hover:text-medblue-700">JSA Unit PMIK</a>
          <a href="#fitur-sbar" onclick="toggleMobileMenu()" data-i18n="nav_sbar" class="px-3 py-2.5 rounded-xl bg-slate-50 hover:bg-slate-100 hover:text-medblue-700">Laporan SBAR</a>
          <button type="button" onclick="toggleMobileMenu(); openAboutModal();" data-i18n="nav_about" class="px-3 py-2.5 rounded-xl bg-medblue-50 text-medblue-800 hover:bg-medblue-100 font-bold text-left cursor-pointer">Tentang &amp; Referensi</button>
        </div>
      </div>
    </div>
  </header>

  <!-- Hero Section (Clean Institutional Style) -->
  <section class="hero-pattern border-b border-slate-200">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 md:py-16">
      <div class="max-w-3xl mx-auto text-center">
        <!-- Institutional Subtitle Tag -->
        <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-lg bg-slate-100 border border-slate-200 text-xs sm:text-sm font-semibold text-slate-700 mb-5">
          <span class="w-2 h-2 rounded-full bg-medblue-700"></span>
          <span data-i18n="hero_badge">Inovasi Project Day • Perekam Medis &amp; Informasi Kesehatan (PMIK)</span>
        </div>

        <!-- Main Title -->
        <h1 data-i18n="hero_title" class="text-3xl sm:text-4xl md:text-[42px] font-extrabold text-slate-900 tracking-tight leading-tight mb-4">
          SafeMed: PMIK Ergonomic &amp; K3 Assistant
        </h1>

        <!-- Subtitle -->
        <p data-i18n="hero_subtitle" class="text-base sm:text-lg text-slate-600 leading-relaxed mb-8 max-w-2xl mx-auto">
          Platform digital khusus Perekam Medis dan Informasi Kesehatan (PMIK) untuk evaluasi ergonomi stasiun kerja RME, panduan peregangan, dan manajemen K3.
        </p>

        <!-- Primary & Secondary CTA Buttons -->
        <div class="flex flex-col sm:flex-row items-center justify-center gap-3">
          <a href="#fitur-asesmen" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl bg-medblue-700 hover:bg-medblue-800 text-white font-bold text-sm sm:text-base shadow-xs transition">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4" />
            </svg>
            <span data-i18n="hero_cta_primary">Mulai Asesmen Mandiri</span>
          </a>
          <a href="#fitur-manekin3d" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-900 font-bold text-sm sm:text-base border border-slate-200 transition">
            <svg class="w-5 h-5 text-medblue-700" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 7.5l-9-5.25L3 7.5m18 0l-9 5.25m9-5.25v9l-9 5.25M3 7.5l9 5.25M3 7.5v9l9 5.25m0-9v9" />
            </svg>
            <span data-i18n="hero_cta_3d">Simulasi Manekin 3D</span>
          </a>
          <button type="button" onclick="openAboutModal()" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-white hover:bg-slate-50 text-slate-700 font-bold text-sm sm:text-base border border-slate-300 transition cursor-pointer">
            <svg class="w-5 h-5 text-slate-600" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
            </svg>
            <span data-i18n="hero_cta_secondary">Referensi</span>
          </button>
        </div>

        <!-- Quick Feature Summary Strip -->
        <div class="mt-9 pt-7 border-t border-slate-200 grid grid-cols-2 sm:grid-cols-4 gap-3 text-xs sm:text-sm">
          <div class="bg-slate-50 rounded-xl p-3 border border-slate-200/80 flex items-center justify-center gap-2 font-semibold text-slate-700">
            <span class="w-2 h-2 rounded-full bg-medblue-700"></span>
            <span data-i18n="pill_1">Skrining 9 Indikator</span>
          </div>
          <div class="bg-slate-50 rounded-xl p-3 border border-slate-200/80 flex items-center justify-center gap-2 font-semibold text-slate-700">
            <span class="w-2 h-2 rounded-full bg-medteal-700"></span>
            <span data-i18n="pill_2">Antropometri Kerja</span>
          </div>
          <div class="bg-slate-50 rounded-xl p-3 border border-slate-200/80 flex items-center justify-center gap-2 font-semibold text-slate-700">
            <span class="w-2 h-2 rounded-full bg-medblue-700"></span>
            <span data-i18n="pill_3">Timer 20-20-20</span>
          </div>
          <div class="bg-slate-50 rounded-xl p-3 border border-slate-200/80 flex items-center justify-center gap-2 font-semibold text-slate-700">
            <span class="w-2 h-2 rounded-full bg-medteal-700"></span>
            <span data-i18n="pill_4">JSA &amp; SBAR PMIK</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Main Content Container -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 space-y-16 md:space-y-20">

    <!-- ===================================================================== -->
    <!-- FITUR 1: ASESMEN MANDIRI ERGONOMI & K3 (9 INDIKATOR BERBASIS RUJUKAN) -->
    <!-- ===================================================================== -->
    <section id="fitur-asesmen" class="scroll-mt-24">
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-6 gap-3">
        <div>
          <span class="inline-block text-xs font-bold uppercase tracking-wider text-medblue-700 bg-medblue-50 px-3 py-1 rounded-md border border-medblue-200 mb-2" data-i18n="f1_tag">Fitur 01 • Skrining Stasiun Kerja PMIK</span>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900" data-i18n="f1_title">Asesmen Ergonomi &amp; K3 Profesional PMIK</h2>
          <p class="text-slate-600 text-sm sm:text-base mt-1" data-i18n="f1_desc">Evaluasi 9 indikator ergonomi kursi, meja, monitor, keyboard/mouse, pencahayaan, dan durasi duduk pada stasiun kerja PMIK.</p>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <!-- Questionnaire Card -->
        <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 shadow-xs p-5 sm:p-7">
          <form id="ergo-form" class="space-y-3.5">
            <div id="ergo-questions-container" class="space-y-3.5">
              <!-- Populated dynamically via JS -->
            </div>

            <!-- Action Buttons -->
            <div class="pt-3 flex flex-wrap items-center gap-3">
              <button type="button" onclick="analyzeErgonomics()" class="flex-1 sm:flex-none inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl bg-medblue-700 hover:bg-medblue-800 text-white font-bold text-sm shadow-xs transition cursor-pointer">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z" />
                </svg>
                <span data-i18n="btn_analyze">Analisis Risiko Ergonomi</span>
              </button>
              <button type="button" onclick="resetErgonomics()" class="px-4 py-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm transition cursor-pointer" data-i18n="btn_reset">
                Reset
              </button>
            </div>
            <p id="ergo-validation-msg" class="hidden text-xs font-semibold text-rose-600 mt-1" data-i18n="ergo_val_err">
              * Mohon jawab seluruh 9 pertanyaan terlebih dahulu sebelum melakukan analisis.
            </p>
          </form>
        </div>

        <!-- Assessment Output Panel -->
        <div class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 shadow-xs p-5 sm:p-7 space-y-5">
          <!-- Placeholder State Before Analysis -->
          <div id="ergo-placeholder" class="text-center py-8 px-3">
            <div class="w-14 h-14 rounded-xl bg-slate-100 text-medblue-700 flex items-center justify-center mx-auto mb-4 border border-slate-200">
              <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
              </svg>
            </div>
            <h3 class="text-base font-bold text-slate-800 mb-1" data-i18n="ergo_empty_title">Hasil Analisis Siap Ditampilkan</h3>
            <p class="text-xs sm:text-sm text-slate-500 leading-relaxed" data-i18n="ergo_empty_desc">
              Pilih jawaban Ya atau Tidak pada 9 indikator di samping, lalu klik tombol "Analisis Risiko Ergonomi" untuk melihat skor risiko, dasar perhitungan, dan rekomendasi K3.
            </p>
          </div>

          <!-- Dynamic Result State -->
          <div id="ergo-result" class="hidden animate-fade-up space-y-5">
            <div class="flex items-center justify-between gap-2 border-b border-slate-100 pb-4">
              <div>
                <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider" data-i18n="ergo_score_label">Skor Risiko Ergonomi</span>
                <div class="flex items-baseline gap-2 mt-0.5">
                  <span id="ergo-score-value" class="text-4xl font-extrabold text-slate-900">0</span>
                  <span class="text-sm font-bold text-slate-400">/ 9 <span data-i18n="ergo_points_unit">poin</span></span>
                </div>
              </div>
              <div id="ergo-risk-badge" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-extrabold border text-right">
                RISIKO RENDAH
              </div>
            </div>

            <!-- Progress Bar -->
            <div class="w-full bg-slate-100 h-3 rounded-full overflow-hidden">
              <div id="ergo-score-bar" class="h-full rounded-full transition-all duration-500 bg-medteal-500" style="width: 10%"></div>
            </div>

            <!-- Summary Note -->
            <div id="ergo-summary-box" class="p-3.5 rounded-xl text-xs sm:text-sm font-medium border"></div>

            <!-- Recommendations List -->
            <div>
              <h4 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-2.5" data-i18n="ergo_rec_heading">Rekomendasi Pengendalian Bahaya K3:</h4>
              <ul id="ergo-recommendations" class="space-y-2.5 text-xs sm:text-sm text-slate-700"></ul>
            </div>

            <!-- Quick Send to SBAR Button -->
            <div class="pt-1">
              <button type="button" onclick="transferErgoToSbar()" class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-medteal-50 hover:bg-medteal-100 text-medteal-800 border border-medteal-200 font-bold text-xs sm:text-sm transition cursor-pointer">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6" />
                </svg>
                <span data-i18n="btn_transfer_sbar">Gunakan Hasil Ini untuk Laporan SBAR</span>
              </button>
            </div>
          </div>

          <!-- Transparent Scoring Method Box -->
          <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 space-y-2 text-xs text-slate-600">
            <h4 class="font-extrabold text-slate-800 uppercase tracking-wide flex items-center gap-1.5" data-i18n="ergo_method_title">
              <svg class="w-4 h-4 text-medblue-700 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
              Metode Perhitungan &amp; Batas Kategori Skor
            </h4>
            <p data-i18n="ergo_method_desc" class="leading-relaxed">
              Setiap jawaban <strong>"Tidak"</strong> (kondisi tidak ergonomis) bernilai <strong>1 poin risiko</strong>, sedangkan jawaban <strong>"Ya"</strong> bernilai <strong>0 poin</strong>. Total skor dijumlahkan dari seluruh 9 indikator (rentang 0–9 poin):
            </p>
            <ul class="space-y-1 pl-4 list-disc text-[11.5px]" id="ergo-cutoff-list">
              <!-- Populated dynamically -->
            </ul>
            <p class="text-[11px] italic text-amber-800 bg-amber-50/80 border border-amber-200/80 rounded-lg px-2.5 py-1.5" data-i18n="ergo_cutoff_note">
              Catatan cut-off: Batas kategori skor (0–2, 3–5, 6–9) ditetapkan tim pengembang, perlu validasi.
            </p>
            <p class="text-[11px] font-semibold text-slate-700 pt-1 border-t border-slate-200" data-i18n="ergo_disclaimer">
              Skrining awal berbasis daftar periksa, bukan pengganti penilaian ergonomi formal oleh tenaga K3.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- FITUR 2: KALKULATOR ANTROPOMETRI KERJA & MICRO-BREAK STRETCHING TIMER -->
    <!-- ===================================================================== -->
    <section id="fitur-kalkulator" class="scroll-mt-24">
      <div class="mb-6">
        <span class="inline-block text-xs font-bold uppercase tracking-wider text-medteal-800 bg-medteal-50 px-3 py-1 rounded-md border border-medteal-200 mb-2" data-i18n="f2_tag">Fitur 02 • Antropometri &amp; Pencegahan Kelelahan PMIK</span>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900" data-i18n="f2_title">Kalkulator Ukuran Kerja &amp; Timer PMIK</h2>
        <p class="text-slate-600 text-sm sm:text-base mt-1" data-i18n="f2_desc">Sesuaikan dimensi meja koding RME dan kursi kerja dengan antropometri tubuh Anda, serta aktifkan timer istirahat mata.</p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <!-- PART A: Ergonomic Anthropometry Calculator -->
        <div class="lg:col-span-6 bg-white rounded-2xl border border-slate-200 shadow-xs p-5 sm:p-7 flex flex-col justify-between space-y-5">
          <div>
            <div class="flex items-center gap-2.5 mb-4">
              <div class="w-9 h-9 rounded-xl bg-slate-100 text-medblue-700 flex items-center justify-center border border-slate-200">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M9 7h6m0 10v-3m-3 3h.01M9 17h.01M9 14h.01M12 14h.01M15 11h.01M12 11h.01M9 11h.01M7 21h10a2 2 0 002-2V5a2 2 0 00-2-2H7a2 2 0 00-2 2v14a2 2 0 002 2z" />
                </svg>
              </div>
              <h3 class="text-lg font-bold text-slate-900" data-i18n="calc_title">Kalkulator Antropometri Kerja PMIK</h3>
            </div>

            <!-- Height Input Control -->
            <div class="bg-slate-50 rounded-xl p-4 border border-slate-200 mb-5">
              <div class="flex items-center justify-between mb-2">
                <label for="height-input" class="text-xs sm:text-sm font-bold text-slate-700" data-i18n="calc_height_label">Tinggi Badan Petugas PMIK (cm)</label>
                <div class="flex items-center gap-1.5">
                  <input type="number" id="height-input" min="130" max="220" value="165" oninput="syncHeightFromNumber(this.value)" class="w-20 px-2.5 py-1.5 text-center font-extrabold text-medblue-700 bg-white border border-slate-300 rounded-lg text-sm focus:outline-none focus:border-medblue-500" />
                  <span class="text-xs font-bold text-slate-500">cm</span>
                </div>
              </div>
              <input type="range" id="height-slider" min="130" max="220" value="165" oninput="syncHeightFromSlider(this.value)" class="w-full" />
              <div class="flex justify-between text-[11px] text-slate-400 font-medium mt-1">
                <span>130 cm</span>
                <span>165 cm</span>
                <span>220 cm</span>
              </div>
            </div>

            <!-- Visual Ergonomic Posture Diagram (SVG) -->
            <div class="bg-slate-50 rounded-xl p-4 border border-slate-200 mb-5 flex items-center justify-center">
              <svg class="w-full max-w-xs h-40" viewBox="0 0 320 170" fill="none">
                <!-- Floor line -->
                <line x1="20" y1="152" x2="300" y2="152" stroke="#94a3b8" stroke-width="2" stroke-linecap="round"/>
                <!-- Chair -->
                <path d="M75 68 L75 112 L118 112" stroke="#0369a1" stroke-width="5" stroke-linecap="round" stroke-linejoin="round"/>
                <line x1="95" y1="112" x2="95" y2="150" stroke="#0369a1" stroke-width="4"/>
                <line x1="78" y1="150" x2="112" y2="150" stroke="#0369a1" stroke-width="4" stroke-linecap="round"/>
                <!-- Person Sitting -->
                <circle cx="96" cy="44" r="11" fill="#0d9488"/>
                <path d="M94 58 L94 102 L134 102 L134 148" stroke="#14b8a6" stroke-width="7" stroke-linecap="round" stroke-linejoin="round"/>
                <!-- Arm typing -->
                <path d="M96 68 L116 86 L152 86" stroke="#0f766e" stroke-width="5" stroke-linecap="round" stroke-linejoin="round"/>
                <!-- Desk -->
                <line x1="145" y1="92" x2="255" y2="92" stroke="#0284c7" stroke-width="5" stroke-linecap="round"/>
                <line x1="238" y1="92" x2="238" y2="150" stroke="#0284c7" stroke-width="4"/>
                <!-- Monitor -->
                <line x1="208" y1="92" x2="208" y2="74" stroke="#334155" stroke-width="4"/>
                <line x1="196" y1="91" x2="220" y2="91" stroke="#334155" stroke-width="3" stroke-linecap="round"/>
                <rect x="198" y="38" width="22" height="36" rx="3" fill="#e0f2fe" stroke="#0284c7" stroke-width="2.5"/>
                <!-- Eye-to-Monitor Sightline -->
                <line x1="108" y1="44" x2="196" y2="44" stroke="#f59e0b" stroke-width="1.8" stroke-dasharray="4 3"/>
                <text x="152" y="36" text-anchor="middle" fill="#b45309" font-size="10" font-weight="700" id="svg-eye-dist">50–70 cm</text>
                <!-- Chair Height Callout -->
                <line x1="54" y1="112" x2="54" y2="152" stroke="#0369a1" stroke-width="1.5" stroke-dasharray="2 2"/>
                <text x="48" y="135" text-anchor="end" fill="#0369a1" font-size="10" font-weight="700" id="svg-chair-h">43 cm</text>
                <!-- Desk Height Callout -->
                <line x1="268" y1="92" x2="268" y2="152" stroke="#0d9488" stroke-width="1.5" stroke-dasharray="2 2"/>
                <text x="274" y="125" text-anchor="start" fill="#0f766e" font-size="10" font-weight="700" id="svg-desk-h">71 cm</text>
              </svg>
            </div>

            <!-- Calculated Metric Cards -->
            <div class="grid grid-cols-3 gap-2.5 sm:gap-3">
              <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 text-center">
                <div class="text-[11px] font-semibold text-slate-600 mb-1" data-i18n="calc_chair_label">Tinggi Kursi</div>
                <div id="res-chair-height" class="text-lg sm:text-xl font-extrabold text-medblue-700">43 cm</div>
                <div class="text-[10px] text-slate-500 mt-0.5" data-i18n="calc_chair_note">Telapak rata lantai</div>
              </div>
              <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 text-center">
                <div class="text-[11px] font-semibold text-slate-600 mb-1" data-i18n="calc_desk_label">Tinggi Meja</div>
                <div id="res-desk-height" class="text-lg sm:text-xl font-extrabold text-medteal-700">71 cm</div>
                <div class="text-[10px] text-slate-500 mt-0.5" id="res-elbow-angle">Siku sudut 90°–110°</div>
              </div>
              <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 text-center">
                <div class="text-[11px] font-semibold text-slate-600 mb-1" data-i18n="calc_monitor_label">Jarak Monitor</div>
                <div id="res-monitor-dist" class="text-lg sm:text-xl font-extrabold text-amber-700">50–70 cm</div>
                <div class="text-[10px] text-slate-500 mt-0.5" id="res-eye-level">Tinggi mata: 118 cm</div>
              </div>
            </div>
          </div>

          <!-- Transparent Formula & Anthropometry Note -->
          <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 text-[11.5px] text-slate-600 space-y-1.5">
            <div class="font-bold text-slate-800" data-i18n="calc_formula_title">Rumus Estimasi yang Digunakan:</div>
            <ul id="calc-formula-list" class="space-y-0.5 pl-4 list-disc">
              <!-- Populated dynamically -->
            </ul>
            <p class="pt-1.5 border-t border-slate-200 font-medium text-slate-700" data-i18n="calc_comfort_note">
              Perkiraan umum berdasarkan data antropometri (R5), sesuaikan dengan kenyamanan individu.
            </p>
          </div>
        </div>

        <!-- PART B: Micro-Break Stretching Timer & Guides -->
        <div class="lg:col-span-6 bg-white rounded-2xl border border-slate-200 shadow-xs p-5 sm:p-7 flex flex-col justify-between space-y-5">
          <div>
            <div class="flex items-center justify-between gap-2 mb-4">
              <div class="flex items-center gap-2.5">
                <div class="w-9 h-9 rounded-xl bg-slate-100 text-medteal-700 flex items-center justify-center border border-slate-200">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                  </svg>
                </div>
                <h3 class="text-lg font-bold text-slate-900" data-i18n="timer_title">Micro-break Stretching Timer</h3>
              </div>
              <span id="timer-status-badge" class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-100 text-slate-600" data-i18n="timer_ready">Siap</span>
            </div>

            <!-- Timer Display Box -->
            <div class="bg-slate-900 text-white rounded-2xl p-5 text-center mb-4">
              <div id="timer-alert-banner" class="hidden mb-2 py-1.5 px-3 rounded-lg bg-medteal-600 text-white text-xs font-bold" data-i18n="timer_done_msg">
                Waktu Peregangan Selesai! Kembali bekerja dengan postur tegak.
              </div>
              <div id="timer-display" class="text-4xl sm:text-5xl font-extrabold tracking-widest font-mono my-1">00:30</div>
              <p id="timer-mode-desc" class="text-xs text-slate-300 mt-1" data-i18n="timer_preset_30s_desc">Mode Simulasi Cepat: Peregangan Leher &amp; Bahu (30 Detik)</p>

              <!-- Preset Buttons -->
              <div class="flex flex-wrap items-center justify-center gap-2 mt-4">
                <button type="button" onclick="setTimerPreset(30, '30s')" id="preset-30s" class="preset-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-medteal-600 text-white transition cursor-pointer" data-i18n="preset_30s">Simulasi 30 Detik</button>
                <button type="button" onclick="setTimerPreset(20, '20s')" id="preset-20s" class="preset-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-800 hover:bg-slate-700 text-slate-200 transition cursor-pointer" data-i18n="preset_20s">Aturan 20-20-20 (20 dtk)</button>
                <button type="button" onclick="setTimerPreset(1200, '20m')" id="preset-20m" class="preset-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-800 hover:bg-slate-700 text-slate-200 transition cursor-pointer" data-i18n="preset_20m">Siklus Kerja (20 Menit)</button>
              </div>

              <!-- Control Buttons -->
              <div class="flex items-center justify-center gap-2.5 mt-4 pt-3 border-t border-slate-800">
                <button type="button" onclick="startTimer()" id="btn-timer-start" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-medblue-600 hover:bg-medblue-500 text-white font-bold text-xs sm:text-sm transition cursor-pointer">
                  <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20"><path d="M6.3 2.841A1.5 1.5 0 004 4.11V15.89a1.5 1.5 0 002.3 1.269l9.344-5.89a1.5 1.5 0 000-2.538L6.3 2.84z"/></svg>
                  <span data-i18n="btn_start">Mulai</span>
                </button>
                <button type="button" onclick="pauseTimer()" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-bold text-xs sm:text-sm transition cursor-pointer">
                  <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20"><path d="M5.75 3a.75.75 0 00-.75.75v12.5c0 .414.336.75.75.75h1.5a.75.75 0 00.75-.75V3.75A.75.75 0 007.25 3h-1.5zM12.75 3a.75.75 0 00-.75.75v12.5c0 .414.336.75.75.75h1.5a.75.75 0 00.75-.75V3.75a.75.75 0 00-.75-.75h-1.5z"/></svg>
                  <span data-i18n="btn_pause">Jeda</span>
                </button>
                <button type="button" onclick="resetTimer()" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-bold text-xs sm:text-sm transition cursor-pointer">
                  <span data-i18n="btn_reset">Reset</span>
                </button>
              </div>
            </div>
          </div>

          <!-- Stretching Guide Tabs -->
          <div>
            <div class="flex border-b border-slate-200 mb-3 gap-1">
              <button type="button" onclick="switchStretchTab('eye')" id="tab-stretch-eye" class="stretch-tab px-3 py-2 text-xs font-bold border-b-2 border-medteal-600 text-medteal-700 transition cursor-pointer" data-i18n="tab_eye">Mata (20-20-20)</button>
              <button type="button" onclick="switchStretchTab('neck')" id="tab-stretch-neck" class="stretch-tab px-3 py-2 text-xs font-bold border-b-2 border-transparent text-slate-500 hover:text-slate-800 transition cursor-pointer" data-i18n="tab_neck">Leher &amp; Bahu</button>
              <button type="button" onclick="switchStretchTab('back')" id="tab-stretch-back" class="stretch-tab px-3 py-2 text-xs font-bold border-b-2 border-transparent text-slate-500 hover:text-slate-800 transition cursor-pointer" data-i18n="tab_back">Punggung &amp; Tangan</button>
            </div>
            <div id="stretch-guide-content" class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 text-xs sm:text-sm text-slate-700 leading-relaxed">
              <!-- Populated dynamically by JS -->
            </div>
          </div>
        </div>
      </div>

      <!-- Integrated 3D Ergonomic Mannequin Simulation Panel -->
      <div id="fitur-manekin3d" class="scroll-mt-24 mt-8 bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
        <div class="p-5 sm:p-6 bg-slate-900 text-white flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div class="flex items-start sm:items-center gap-3.5">
            <div class="w-11 h-11 rounded-xl bg-slate-800 border border-slate-700 flex items-center justify-center shrink-0 text-medteal-400">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 7.5l-9-5.25L3 7.5m18 0l-9 5.25m9-5.25v9l-9 5.25M3 7.5l9 5.25M3 7.5v9l9 5.25m0-9v9" />
              </svg>
            </div>
            <div>
              <div class="inline-flex items-center gap-1.5 text-[11px] font-bold uppercase tracking-wider text-medteal-400 mb-0.5">
                <span data-i18n="m3d_badge">Modul Visualisasi Postur 3D Terintegrasi</span>
              </div>
              <h3 class="text-lg sm:text-xl font-extrabold tracking-tight" data-i18n="m3d_title">Simulasi Manekin Ergonomi Interaktif 3D</h3>
              <p class="text-xs sm:text-sm text-slate-300 mt-0.5" data-i18n="m3d_desc">Uji sudut sendi tubuh (leher, punggung, bahu, siku, pinggul, lutut) pada simulasi duduk di meja kerja maupun mengangkat berkas.</p>
            </div>
          </div>

          <div class="flex flex-wrap items-center gap-2.5 shrink-0">
            <button type="button" onclick="toggleManekin3dEmbed()" id="btn-toggle-3d" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-medteal-600 hover:bg-medteal-500 text-white font-bold text-xs sm:text-sm transition cursor-pointer">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
              </svg>
              <span id="btn-toggle-3d-text" data-i18n="m3d_btn_open">Tampilkan Simulasi 3D di Halaman Ini</span>
            </button>
            <a href="https://simulasiergonomimik3d.vercel.app/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-white border border-slate-700 font-bold text-xs sm:text-sm transition">
              <span data-i18n="m3d_btn_newtab">Buka Layar Penuh</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
              </svg>
            </a>
          </div>
        </div>

        <!-- Collapsible Interactive Iframe Container -->
        <div id="manekin3d-embed-wrapper" class="hidden border-t border-slate-200 bg-slate-900">
          <div class="px-4 py-2.5 bg-slate-800 text-slate-300 text-xs flex flex-wrap items-center justify-between gap-2">
            <span data-i18n="m3d_iframe_hint">Gunakan mouse/sentuhan untuk memutar kamera 3D, pilih bagian tubuh manekin, dan geser sudut sendi pada panel kanan.</span>
            <a href="https://simulasiergonomimik3d.vercel.app/" target="_blank" rel="noopener noreferrer" class="text-medteal-300 hover:underline font-bold">simulasiergonomimik3d.vercel.app ↗</a>
          </div>
          <div class="w-full h-[560px] sm:h-[640px] relative">
            <iframe id="manekin3d-iframe" data-src="https://simulasiergonomimik3d.vercel.app/" title="Simulasi Manekin Ergonomi Interaktif 3D" class="w-full h-full border-0" loading="lazy" allow="fullscreen"></iframe>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- FITUR 3: SIMULASI JSA (JOB SAFETY ANALYSIS) PER SUB-UNIT PMIK         -->
    <!-- ===================================================================== -->
    <section id="fitur-jsa" class="scroll-mt-24">
      <div class="mb-6">
        <span class="inline-block text-xs font-bold uppercase tracking-wider text-medblue-700 bg-medblue-50 px-3 py-1 rounded-md border border-medblue-200 mb-2" data-i18n="f3_tag">Fitur 03 • Identifikasi Bahaya Spesifik PMIK</span>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900" data-i18n="f3_title">Simulasi JSA (Job Safety Analysis) Ruang PMIK</h2>
        <p class="text-slate-600 text-sm sm:text-base mt-1" data-i18n="f3_desc">Pilih sub-bidang pekerjaan PMIK untuk memetakan tahapan tugas, potensi bahaya K3, serta simulasi kepatuhan APD &amp; SOP.</p>
      </div>

      <!-- Sub-Unit Selector Cards -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5 mb-6">
        <button type="button" onclick="selectJsaUnit('tpprj')" id="jsa-tab-tpprj" class="jsa-unit-btn text-left p-4 rounded-2xl border-2 border-medblue-700 bg-medblue-50/50 transition cursor-pointer">
          <div class="flex items-center justify-between mb-1.5">
            <span class="w-8 h-8 rounded-xl bg-medblue-700 text-white font-extrabold text-xs flex items-center justify-center">01</span>
            <span class="text-[11px] font-bold px-2 py-0.5 rounded-md bg-amber-100 text-amber-800">TPPRJ</span>
          </div>
          <div class="font-bold text-slate-900 text-sm" data-i18n="unit_tpprj_name">Pendaftaran &amp; TPPRJ</div>
          <div class="text-xs text-slate-500 mt-0.5" data-i18n="unit_tpprj_sub">Loket Rawat Jalan, IGD &amp; Admisi</div>
        </button>

        <button type="button" onclick="selectJsaUnit('filling')" id="jsa-tab-filling" class="jsa-unit-btn text-left p-4 rounded-2xl border border-slate-200 bg-white hover:border-medblue-300 transition cursor-pointer">
          <div class="flex items-center justify-between mb-1.5">
            <span class="w-8 h-8 rounded-xl bg-slate-100 text-slate-700 font-extrabold text-xs flex items-center justify-center">02</span>
            <span class="text-[11px] font-bold px-2 py-0.5 rounded-md bg-rose-100 text-rose-800">Filling</span>
          </div>
          <div class="font-bold text-slate-900 text-sm" data-i18n="unit_filling_name">Filling &amp; Penyimpanan</div>
          <div class="text-xs text-slate-500 mt-0.5" data-i18n="unit_filling_sub">Rak Roll O'Pack &amp; Distribusi Berkas</div>
        </button>

        <button type="button" onclick="selectJsaUnit('coding')" id="jsa-tab-coding" class="jsa-unit-btn text-left p-4 rounded-2xl border border-slate-200 bg-white hover:border-medblue-300 transition cursor-pointer">
          <div class="flex items-center justify-between mb-1.5">
            <span class="w-8 h-8 rounded-xl bg-slate-100 text-slate-700 font-extrabold text-xs flex items-center justify-center">03</span>
            <span class="text-[11px] font-bold px-2 py-0.5 rounded-md bg-medteal-100 text-medteal-800">RME</span>
          </div>
          <div class="font-bold text-slate-900 text-sm" data-i18n="unit_coding_name">Coding &amp; Assembling</div>
          <div class="text-xs text-slate-500 mt-0.5" data-i18n="unit_coding_sub">Kodifikasi Klinis &amp; Klaim JKN</div>
        </button>

        <button type="button" onclick="selectJsaUnit('retensi')" id="jsa-tab-retensi" class="jsa-unit-btn text-left p-4 rounded-2xl border border-slate-200 bg-white hover:border-medblue-300 transition cursor-pointer">
          <div class="flex items-center justify-between mb-1.5">
            <span class="w-8 h-8 rounded-xl bg-slate-100 text-slate-700 font-extrabold text-xs flex items-center justify-center">04</span>
            <span class="text-[11px] font-bold px-2 py-0.5 rounded-md bg-purple-100 text-purple-800">Arsip</span>
          </div>
          <div class="font-bold text-slate-900 text-sm" data-i18n="unit_retensi_name">Retensi &amp; Pemusnahan</div>
          <div class="text-xs text-slate-500 mt-0.5" data-i18n="unit_retensi_sub">Alih Media &amp; Pemilahan Arsip Inaktif</div>
        </button>
      </div>

      <!-- JSA Content Workspace -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <!-- Left: PPE & SOP Readiness Simulator -->
        <div class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 shadow-xs p-5 sm:p-7 space-y-5">
          <div>
            <h3 class="text-base sm:text-lg font-extrabold text-slate-900" data-i18n="jsa_sim_title">Simulasi Kesiapan APD &amp; SOP</h3>
            <p class="text-xs text-slate-500 mt-1" data-i18n="jsa_sim_desc">Centang kontrol keselamatan yang sudah tersedia/diterapkan di unit kerja Anda hari ini:</p>
          </div>

          <div id="jsa-checklist-container" class="space-y-2.5">
            <!-- Populated dynamically by JS -->
          </div>

          <!-- Readiness Meter -->
          <div class="pt-2 border-t border-slate-100 space-y-2">
            <div class="flex items-center justify-between text-xs font-bold">
              <span class="text-slate-600">Kesiapan Kontrol K3 Unit</span>
              <span id="jsa-readiness-pct" class="text-medblue-700 font-extrabold">25%</span>
            </div>
            <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden">
              <div id="jsa-readiness-bar" class="h-full bg-rose-500 rounded-full transition-all duration-300" style="width: 25%"></div>
            </div>
            <div id="jsa-status-box" class="p-3.5 rounded-xl bg-rose-50/80 border border-rose-200 text-xs text-rose-900 font-medium leading-relaxed"></div>
          </div>

          <button type="button" onclick="sendJsaToSbar()" class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-bold text-xs sm:text-sm transition cursor-pointer">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8" />
            </svg>
            <span data-i18n="btn_jsa_to_sbar">Laporkan Temuan JSA ke SBAR</span>
          </button>
        </div>

        <!-- Right: JSA Worksheet Steps -->
        <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 shadow-xs p-5 sm:p-7 space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-slate-100 pb-4">
            <div>
              <span class="text-[11px] font-bold uppercase tracking-wider text-slate-400" data-i18n="jsa_doc_label">Lembar Analisis Keselamatan Kerja (JSA)</span>
              <h3 id="jsa-active-title" class="text-lg font-extrabold text-slate-900 mt-0.5">Unit Pendaftaran &amp; TPPRJ (Front Office)</h3>
            </div>
            <span id="jsa-dominant-risk" class="self-start sm:self-center px-3 py-1 rounded-xl text-xs font-extrabold border bg-amber-50 text-amber-700 border-amber-200">
              Tingkat Risiko: Sedang
            </span>
          </div>

          <div id="jsa-steps-container" class="space-y-3">
            <!-- Populated dynamically by JS -->
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- FITUR 4: SIMULASI PELAPORAN KELUHAN DENGAN FORMAT SBAR                -->
    <!-- ===================================================================== -->
    <section id="fitur-sbar" class="scroll-mt-24">
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-6 gap-3">
        <div>
          <span class="inline-block text-xs font-bold uppercase tracking-wider text-medteal-800 bg-medteal-50 px-3 py-1 rounded-md border border-medteal-200 mb-2" data-i18n="f4_tag">Fitur 04 • Komunikasi Efektif K3 PMIK</span>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900" data-i18n="f4_title">Simulasi Pelaporan SBAR Profesional PMIK</h2>
          <p class="text-slate-600 text-sm sm:text-base mt-1" data-i18n="f4_desc">Susun laporan keluhan kesehatan atau ketidaksesuaian sarana kerja PMIK menggunakan format baku SBAR untuk disampaikan kepada Tim K3 RS.</p>
        </div>
        <button type="button" onclick="fillSampleSbar()" class="self-start md:self-auto inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 border border-slate-200 text-xs font-bold transition cursor-pointer">
          <svg class="w-4 h-4 text-medblue-700" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
          </svg>
          <span data-i18n="btn_fill_sample">Isi Contoh Kasus Demo</span>
        </button>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <!-- SBAR Input Form -->
        <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 shadow-xs p-5 sm:p-7">
          <form id="sbar-form" class="space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label for="sbar-reporter" class="block text-xs font-bold text-slate-700 mb-1.5" data-i18n="sbar_lbl_name">Nama / Inisial Pelapor (opsional)</label>
                <input type="text" id="sbar-reporter" data-i18n-placeholder="sbar_ph_name" placeholder="Opsional, contoh: S.A. atau Siti Aminah" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm text-slate-800 focus:outline-none focus:bg-white focus:border-medblue-500 transition" />
              </div>
              <div>
                <label for="sbar-unit" class="block text-xs font-bold text-slate-700 mb-1.5" data-i18n="sbar_lbl_unit">Sub-Bidang PMIK</label>
                <select id="sbar-unit" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm text-slate-800 focus:outline-none focus:bg-white focus:border-medblue-500 transition">
                  <option value="Koding & Klaim JKN (Casemix)">Koding &amp; Klaim JKN (Casemix)</option>
                  <option value="Pendaftaran Rawat Jalan / IGD">Pendaftaran Rawat Jalan / IGD</option>
                  <option value="Penyimpanan & Retensi (Filing)">Penyimpanan &amp; Retensi (Filing)</option>
                  <option value="Assembling & Analisis RME">Assembling &amp; Analisis RME</option>
                  <option value="Pelaporan & Statistik RS">Pelaporan &amp; Statistik RS</option>
                </select>
              </div>
            </div>

            <!-- S: Situation -->
            <div>
              <label for="sbar-s" class="flex items-center gap-2 text-xs font-bold text-slate-800 mb-1.5">
                <span class="w-5 h-5 rounded-md bg-medblue-700 text-white text-[11px] font-extrabold flex items-center justify-center">S</span>
                <span data-i18n="sbar_lbl_s">Situation (Situasi / Keluhan Utama Saat Ini)</span>
              </label>
              <textarea id="sbar-s" rows="2" data-i18n-placeholder="sbar_ph_s" placeholder="Jelaskan keluhan fisik atau kondisi bahaya ergonomi yang dialami saat bekerja..." class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm text-slate-800 focus:outline-none focus:bg-white focus:border-medblue-500 transition"></textarea>
            </div>

            <!-- B: Background -->
            <div>
              <label for="sbar-b" class="flex items-center gap-2 text-xs font-bold text-slate-800 mb-1.5">
                <span class="w-5 h-5 rounded-md bg-medteal-700 text-white text-[11px] font-extrabold flex items-center justify-center">B</span>
                <span data-i18n="sbar_lbl_b">Background (Latar Belakang Kerja &amp; Riwayat)</span>
              </label>
              <textarea id="sbar-b" rows="2" data-i18n-placeholder="sbar_ph_b" placeholder="Durasi duduk/mengetik per shift, kondisi kursi/meja, atau riwayat keluhan sebelumnya..." class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm text-slate-800 focus:outline-none focus:bg-white focus:border-medblue-500 transition"></textarea>
            </div>

            <!-- A: Assessment -->
            <div>
              <label for="sbar-a" class="flex items-center gap-2 text-xs font-bold text-slate-800 mb-1.5">
                <span class="w-5 h-5 rounded-md bg-amber-600 text-white text-[11px] font-extrabold flex items-center justify-center">A</span>
                <span data-i18n="sbar_lbl_a">Assessment (Dugaan Awal Keluhan — opsional)</span>
              </label>
              <textarea id="sbar-a" rows="2" data-i18n-placeholder="sbar_ph_a" placeholder="Skala ketidaknyamanan (1–10), skor skrining SafeMed, atau gambaran keluhan awal..." class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm text-slate-800 focus:outline-none focus:bg-white focus:border-medblue-500 transition"></textarea>
              <p class="text-[11px] text-amber-800 bg-amber-50/80 border border-amber-200/80 rounded-lg px-2.5 py-1.5 mt-1.5" data-i18n="sbar_diagnosis_disclaimer">
                Ini bukan diagnosis. Penetapan diagnosis dan kode ICD-10 dilakukan oleh tenaga medis yang berwenang.
              </p>
            </div>

            <!-- R: Recommendation -->
            <div>
              <label for="sbar-r" class="flex items-center gap-2 text-xs font-bold text-slate-800 mb-1.5">
                <span class="w-5 h-5 rounded-md bg-rose-600 text-white text-[11px] font-extrabold flex items-center justify-center">R</span>
                <span data-i18n="sbar_lbl_r">Recommendation (Rekomendasi Tindak Lanjut K3)</span>
              </label>
              <textarea id="sbar-r" rows="2" data-i18n-placeholder="sbar_ph_r" placeholder="Usulan perbaikan sarana ergonomi, penjadwalan micro-break, atau rujukan pemeriksaan K3..." class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm text-slate-800 focus:outline-none focus:bg-white focus:border-medblue-500 transition"></textarea>
            </div>

            <!-- Privacy Notice on SBAR Form -->
            <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 flex items-start gap-2.5 text-xs text-slate-700">
              <svg class="w-4 h-4 text-medblue-700 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
              </svg>
              <span data-i18n="privacy_notice">Data hanya diproses di perangkat Anda dan tidak disimpan atau dikirim ke server.</span>
            </div>

            <div class="pt-1 flex flex-wrap items-center gap-3">
              <button type="button" onclick="generateSbarSummary()" class="flex-1 sm:flex-none inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl bg-medblue-700 hover:bg-medblue-800 text-white font-bold text-sm shadow-xs transition cursor-pointer">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
                </svg>
                <span data-i18n="btn_generate_sbar">Buat Ringkasan Laporan</span>
              </button>
              <button type="button" onclick="clearSbarForm()" class="px-4 py-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm transition cursor-pointer" data-i18n="btn_clear">
                Bersihkan
              </button>
            </div>
          </form>
        </div>

        <!-- SBAR Output Document Preview -->
        <div class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 shadow-xs p-5 sm:p-7">
          <div class="flex items-center justify-between border-b border-slate-100 pb-3.5 mb-4">
            <div class="flex items-center gap-2">
              <span class="w-2.5 h-2.5 rounded-full bg-medteal-600"></span>
              <h3 class="text-sm font-extrabold text-slate-800 uppercase tracking-wide" data-i18n="sbar_preview_title">Ringkasan Laporan SBAR</h3>
            </div>
            <button type="button" onclick="copySbarReport()" id="btn-copy-sbar" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold transition cursor-pointer">
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
              </svg>
              <span data-i18n="btn_copy_report">Salin Laporan</span>
            </button>
          </div>

          <div class="bg-slate-50 rounded-xl border border-slate-200 p-4">
            <pre id="sbar-output-text" class="whitespace-pre-wrap font-sans text-xs sm:text-sm text-slate-700 leading-relaxed">Silakan isi formulir SBAR di samping atau klik "Isi Contoh Kasus Demo", lalu tekan tombol "Buat Ringkasan Laporan".</pre>
          </div>

          <p class="text-[11px] text-slate-500 mt-3 leading-relaxed" data-i18n="sbar_footer_note">
            * Format pelaporan SBAR merujuk pada R9 (perlu diverifikasi) untuk memudahkan komunikasi terstruktur keluhan ergonomis tenaga PMIK kepada Tim K3 RS.
          </p>
        </div>
      </div>
    </section>

  </main>

  <!-- ======================================================================= -->
  <!-- MODAL: TENTANG & REFERENSI (R1–R9)                                      -->
  <!-- ======================================================================= -->
  <div id="about-modal" class="fixed inset-0 z-50 hidden overflow-y-auto bg-slate-900/60 p-3 sm:p-6" role="dialog" aria-modal="true" aria-labelledby="about-modal-title">
    <div class="min-h-full flex items-center justify-center">
      <div class="bg-white w-full max-w-3xl rounded-2xl border border-slate-200 shadow-2xl overflow-hidden animate-fade-up">
        <!-- Modal Header -->
        <div class="flex items-center justify-between px-5 sm:px-7 py-4 bg-slate-900 text-white">
          <div class="flex items-center gap-2.5">
            <svg class="w-5 h-5 text-medteal-400" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
            </svg>
            <h3 id="about-modal-title" class="text-base sm:text-lg font-extrabold" data-i18n="about_modal_title">Tentang Aplikasi, Metode &amp; Daftar Referensi</h3>
          </div>
          <button type="button" onclick="closeAboutModal()" class="p-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-white transition cursor-pointer" aria-label="Close Modal">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>

        <!-- Modal Body -->
        <div class="p-5 sm:p-7 max-h-[78vh] overflow-y-auto space-y-6 text-xs sm:text-sm text-slate-700 leading-relaxed">
          <!-- 1. Purpose -->
          <div>
            <h4 class="text-sm font-extrabold text-slate-900 mb-1.5" data-i18n="about_purpose_title">1. Tujuan Aplikasi</h4>
            <p data-i18n="about_purpose_desc">
              SafeMed adalah alat bantu edukasi dan skrining mandiri ergonomi serta Keselamatan dan Kesehatan Kerja (K3) yang dirancang bagi tenaga Perekam Medis dan Informasi Kesehatan (PMIK) di fasilitas pelayanan kesehatan. Aplikasi ini membantu mengenali potensi bahaya pada stasiun kerja komputer/RME maupun ruang penyimpanan berkas (filling), memperkirakan ukuran kerja ergonomis, mengingatkan peregangan berkala, serta menyusun ringkasan komunikasi SBAR.
            </p>
          </div>

          <!-- 2. Scoring Method -->
          <div>
            <h4 class="text-sm font-extrabold text-slate-900 mb-1.5" data-i18n="about_method_title">2. Metode Skor Asesmen Ergonomi</h4>
            <p data-i18n="about_method_desc">
              Daftar periksa terdiri atas 9 indikator ergonomi yang merujuk pada R1, R2, R3, dan R4. Setiap jawaban "Tidak" diberi bobot 1 poin risiko (jawaban "Ya" = 0 poin), sehingga total skor berada pada rentang 0–9 poin. Kategori risiko dibagi menjadi Risiko Rendah (0–2 poin), Risiko Sedang (3–5 poin), dan Risiko Tinggi (6–9 poin) — batas kategori ini ditetapkan tim pengembang, perlu validasi.
            </p>
          </div>

          <!-- 3. Limitations -->
          <div>
            <h4 class="text-sm font-extrabold text-slate-900 mb-1.5" data-i18n="about_limit_title">3. Keterbatasan &amp; Batasan Penggunaan</h4>
            <ul class="list-disc pl-5 space-y-1">
              <li data-i18n="about_limit_1">Skrining awal berbasis daftar periksa, bukan pengganti penilaian ergonomi formal oleh tenaga K3 maupun pengukuran lingkungan kerja dengan alat ukur terkalibrasi (lux meter/sound level meter).</li>
              <li data-i18n="about_limit_2">Hasil kalkulator antropometri merupakan perkiraan proporsional umum berdasarkan data antropometri (R5) dan perlu disesuaikan dengan kenyamanan masing-masing individu.</li>
              <li data-i18n="about_limit_3">Formulir SBAR bukan alat penegakan diagnosis medis; penetapan diagnosis dan kode ICD-10 hanya dilakukan oleh tenaga medis yang berwenang.</li>
              <li data-i18n="about_limit_4">Seluruh pemrosesan dilakukan secara lokal di peramban (browser) pengguna tanpa penyimpanan atau pengiriman data ke server.</li>
            </ul>
          </div>

          <!-- 4. Reference List (R1-R9) -->
          <div>
            <h4 class="text-sm font-extrabold text-slate-900 mb-2" data-i18n="about_ref_title">4. Daftar Rujukan (R1–R9)</h4>
            <div class="space-y-2" id="about-references-list">
              <!-- Populated dynamically from REFERENCES_DB -->
            </div>
          </div>
        </div>

        <!-- Modal Footer -->
        <div class="px-5 sm:px-7 py-3.5 bg-slate-50 border-t border-slate-200 flex items-center justify-end">
          <button type="button" onclick="closeAboutModal()" class="px-5 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs sm:text-sm font-bold transition cursor-pointer" data-i18n="btn_close">
            Tutup
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- Footer -->
  <footer class="bg-white border-t border-slate-200 mt-16">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-4">
      <div class="flex flex-col md:flex-row items-center justify-between gap-4 text-center md:text-left">
        <div class="flex items-center gap-3">
          <div class="w-8 h-8 rounded-lg bg-medblue-700 flex items-center justify-center text-white font-extrabold text-sm">S</div>
          <div>
            <p class="text-sm font-bold text-slate-900">SafeMed: PMIK Ergonomic &amp; K3 Assistant</p>
            <p class="text-xs text-slate-500" data-i18n="footer_sub">Produk Inovasi Project Day • Program Studi Perekam Medis dan Informasi Kesehatan (PMIK) — Universitas Gadjah Mada</p>
          </div>
        </div>
        <div class="flex flex-wrap items-center justify-center gap-3 text-xs font-semibold text-slate-500">
          <button type="button" onclick="openAboutModal()" class="text-medblue-700 hover:underline font-bold cursor-pointer" data-i18n="nav_about">Tentang &amp; Referensi (R1–R9)</button>
          <span>•</span>
          <span>&copy; 2026 SafeMed Team • UGM Yogyakarta</span>
        </div>
      </div>
      <!-- Privacy Notice in Footer -->
      <div class="pt-3 border-t border-slate-100 text-center">
        <p class="text-xs font-medium text-slate-500" data-i18n="privacy_notice">
          Data hanya diproses di perangkat Anda dan tidak disimpan atau dikirim ke server.
        </p>
      </div>
    </div>
  </footer>

  <!-- ======================================================================= -->
  <!-- JAVASCRIPT APPLICATION LOGIC (Centralized Standards, Bilingual, Tools)  -->
  <!-- ======================================================================= -->
  <script>
    // -------------------------------------------------------------------------
    // 0. CENTRALIZED ERGONOMIC STANDARDS & REFERENCES CONFIGURATION
    // -------------------------------------------------------------------------
    const ERGONOMIC_STANDARDS = {
      monitorDistance: {
        minCm: 50,
        maxCm: 70,
        label: '50–70 cm',
        sumber: 'R1, R4'
      },
      elbowAngle: {
        minDeg: 90,
        maxDeg: 110,
        label: '90°–110°',
        sumber: 'R1, R4'
      },
      seatHeight: {
        ratioOfStature: 0.26,
        formulaTextId: 'Tinggi Kursi = 0,26 × Tinggi Badan (cm) [proporsi tinggi popliteal + toleransi alas kaki]',
        formulaTextEn: 'Seat Height = 0.26 × Body Height (cm) [popliteal height proportion + footwear allowance]',
        sumber: 'R5, [ISI SUMBER]'
      },
      deskHeight: {
        ratioOfStature: 0.43,
        formulaTextId: 'Tinggi Meja = 0,43 × Tinggi Badan (cm) [proporsi tinggi siku duduk dari lantai]',
        formulaTextEn: 'Desk Height = 0.43 × Body Height (cm) [seated elbow height proportion from floor]',
        sumber: 'R5, [ISI SUMBER]'
      },
      seatedEyeHeight: {
        ratioOfStature: 0.715,
        formulaTextId: 'Tinggi Mata Duduk = 0,715 × Tinggi Badan (cm) [acuan tepi atas monitor]',
        formulaTextEn: 'Seated Eye Height = 0.715 × Body Height (cm) [top monitor bezel reference]',
        sumber: 'R5, [ISI SUMBER]'
      },
      sittingBreakInterval: {
        minutes: 60,
        sumber: 'R1, [ISI SUMBER]'
      },
      eyeBreakRule: {
        workMinutes: 20,
        distanceFeet: 20,
        distanceMeters: 6,
        restSeconds: 20,
        sumber: 'R8 (perlu diverifikasi)'
      },
      sbarStandard: {
        sumber: 'R9 (perlu diverifikasi)'
      },
      riskScoreCutoffs: {
        totalItems: 9,
        pointsPerNo: 1,
        low: {
          min: 0,
          max: 2,
          sumber: 'ditetapkan tim pengembang, perlu validasi'
        },
        moderate: {
          min: 3,
          max: 5,
          sumber: 'ditetapkan tim pengembang, perlu validasi'
        },
        high: {
          min: 6,
          max: 9,
          sumber: 'ditetapkan tim pengembang, perlu validasi'
        }
      }
    };

    const REFERENCES_DB = [
      {
        code: 'R1',
        verified: true,
        citation: 'Kementerian Kesehatan RI. (2016). Peraturan Menteri Kesehatan RI Nomor 48 Tahun 2016 tentang Standar Keselamatan dan Kesehatan Kerja Perkantoran.'
      },
      {
        code: 'R2',
        verified: true,
        citation: 'Kementerian Kesehatan RI. (2016). Peraturan Menteri Kesehatan RI Nomor 70 Tahun 2016 tentang Standar dan Persyaratan Kesehatan Lingkungan Kerja Industri (kebisingan, pencahayaan, suhu, kelembaban).'
      },
      {
        code: 'R3',
        verified: true,
        citation: 'Badan Standardisasi Nasional (BSN). (2021). SNI 9011:2021 tentang Pengukuran dan Evaluasi Potensi Bahaya Ergonomi di Tempat Kerja.'
      },
      {
        code: 'R4',
        verified: true,
        citation: 'Sonne, M., Villalta, D. L., & Andrews, D. M. (2012). ROSA (Rapid Office Strain Assessment), metode penilaian ergonomi perkantoran.'
      },
      {
        code: 'R5',
        verified: true,
        citation: 'Purnomo, H. (2013). Antropometri dan Aplikasinya. Yogyakarta: Graha Ilmu.'
      },
      {
        code: 'R6',
        verified: false,
        citation: 'Kementerian Kesehatan RI. (2018). PMK Nomor 52 Tahun 2018 tentang K3 di Fasilitas Pelayanan Kesehatan.'
      },
      {
        code: 'R7',
        verified: false,
        citation: 'Pemerintah Republik Indonesia. (2019). PP Nomor 88 Tahun 2019 tentang Kesehatan Kerja.'
      },
      {
        code: 'R8',
        verified: false,
        citation: 'American Optometric Association (AOA). (n.d.). Aturan 20-20-20 untuk pencegahan kelelahan mata digital.'
      },
      {
        code: 'R9',
        verified: false,
        citation: 'Institute for Healthcare Improvement (IHI) / Standar Akreditasi Rumah Sakit. (n.d.). Standar komunikasi efektif dalam akreditasi rumah sakit (format SBAR).'
      }
    ];

    const ERGO_QUESTIONS_DB = [
      {
        id: 'q1',
        domainId: 'Kursi Kerja',
        domainEn: 'Office Chair',
        sumber: 'R1, R4',
        textId: 'Apakah tinggi kursi kerja memungkinkan kedua telapak kaki menapak rata di lantai (atau pada footrest) dengan paha sejajar lantai?',
        textEn: 'Does your chair height allow both feet to rest flat on the floor (or on a footrest) with thighs parallel to the floor?',
        recId: 'Atur ketinggian dudukan kursi atau gunakan penopang kaki (footrest) agar telapak kaki menapak rata dan paha tidak tertekan tepi kursi (Sumber: R1, R4).',
        recEn: 'Adjust seat height or use a footrest so feet rest flat without pressure behind the knees (Source: R1, R4).'
      },
      {
        id: 'q2',
        domainId: 'Sandaran Kursi',
        domainEn: 'Backrest Support',
        sumber: 'R1, R4',
        textId: 'Apakah kursi kerja Anda memiliki sandaran punggung yang menopang lekuk tulang belakang bagian bawah (lumbar) secara nyaman?',
        textEn: 'Does your chair have a backrest that comfortably supports the lower back (lumbar curve)?',
        recId: 'Gunakan sandaran lumbal kursi atau tambahan bantalan punggung bawah agar tulang belakang tetap dalam postur netral (Sumber: R1, R4).',
        recEn: 'Adjust the chair lumbar support or add a lower-back cushion to maintain a neutral spine posture (Source: R1, R4).'
      },
      {
        id: 'q3',
        domainId: 'Tinggi Meja & Siku',
        domainEn: 'Desk & Elbow Angle',
        sumber: ERGONOMIC_STANDARDS.elbowAngle.sumber,
        textId: `Apakah tinggi meja kerja sejajar dengan siku sehingga lengan membentuk sudut ${ERGONOMIC_STANDARDS.elbowAngle.label} saat mengetik atau menginput RME?`,
        textEn: `Is your desk height aligned with your elbows so your arms form a ${ERGONOMIC_STANDARDS.elbowAngle.label} angle when typing or entering EMR data?`,
        recId: `Sesuaikan tinggi kursi atau permukaan meja agar siku berada pada sudut ${ERGONOMIC_STANDARDS.elbowAngle.label} tanpa mengangkat bahu (Sumber: ${ERGONOMIC_STANDARDS.elbowAngle.sumber}).`,
        recEn: `Adjust chair or desk height so elbows maintain a ${ERGONOMIC_STANDARDS.elbowAngle.label} angle without shrugging shoulders (Source: ${ERGONOMIC_STANDARDS.elbowAngle.sumber}).`
      },
      {
        id: 'q4',
        domainId: 'Ruang Kaki Bawah Meja',
        domainEn: 'Under-Desk Clearance',
        sumber: 'R1, R3',
        textId: 'Apakah bagian bawah meja kerja bebas dari tumpukan berkas, CPU, atau barang sehingga kaki dapat bergerak leluasa?',
        textEn: 'Is the space underneath your desk clear of file boxes, CPU towers, or clutter so your legs can move freely?',
        recId: 'Pindahkan boks berkas atau barang dari kolong meja agar ruang gerak lutut dan kaki tidak terhambat (Sumber: R1, R3).',
        recEn: 'Remove file boxes or clutter under the desk to allow unobstructed knee and leg clearance (Source: R1, R3).'
      },
      {
        id: 'q5',
        domainId: 'Jarak Monitor',
        domainEn: 'Monitor Distance',
        sumber: ERGONOMIC_STANDARDS.monitorDistance.sumber,
        textId: `Apakah jarak antara mata Anda dengan layar monitor berada pada rentang ideal ${ERGONOMIC_STANDARDS.monitorDistance.label}?`,
        textEn: `Is the viewing distance between your eyes and the monitor within the ideal range of ${ERGONOMIC_STANDARDS.monitorDistance.label}?`,
        recId: `Atur posisi monitor agar berjarak ${ERGONOMIC_STANDARDS.monitorDistance.label} dari mata untuk mengurangi beban akomodasi penglihatan (Sumber: ${ERGONOMIC_STANDARDS.monitorDistance.sumber}).`,
        recEn: `Position your monitor ${ERGONOMIC_STANDARDS.monitorDistance.label} away from your eyes to reduce visual accommodation strain (Source: ${ERGONOMIC_STANDARDS.monitorDistance.sumber}).`
      },
      {
        id: 'q6',
        domainId: 'Tinggi Layar Monitor',
        domainEn: 'Monitor Vertical Height',
        sumber: 'R1, R4',
        textId: 'Apakah bagian tepi atas layar monitor sejajar atau sedikit di bawah tinggi pandangan mata sehingga leher tidak menunduk/mendongak?',
        textEn: 'Is the top bezel of your monitor aligned with or slightly below eye level so your neck stays neutral?',
        recId: 'Gunakan penyangga monitor (monitor riser) agar tepi atas layar sejajar tinggi mata dan leher tetap tegak (Sumber: R1, R4).',
        recEn: 'Use a monitor riser so the top edge of the screen aligns with eye level and keeps the neck neutral (Source: R1, R4).'
      },
      {
        id: 'q7',
        domainId: 'Posisi Keyboard & Mouse',
        domainEn: 'Keyboard & Mouse',
        sumber: 'R3, R4',
        textId: 'Apakah posisi keyboard dan mouse diletakkan sejajar di depan tubuh dengan pergelangan tangan lurus (tidak menekuk ke atas/samping)?',
        textEn: 'Are the keyboard and mouse placed directly in front of you with straight, neutral wrists (not bent upward or sideways)?',
        recId: 'Dekatkan mouse sejajar dengan keyboard dan jaga pergelangan tangan tetap lurus sejajar lengan bawah (Sumber: R3, R4).',
        recEn: 'Keep the mouse close and aligned with the keyboard while maintaining straight wrists in line with forearms (Source: R3, R4).'
      },
      {
        id: 'q8',
        domainId: 'Pencahayaan & Silau',
        domainEn: 'Lighting & Glare',
        sumber: 'R1, R2',
        textId: 'Apakah pencahayaan di ruang kerja PMIK cukup terang untuk membaca dokumen tanpa menimbulkan pantulan silau (glare) di layar monitor?',
        textEn: 'Is the lighting in your PMIK workspace bright enough for reading documents without causing screen glare on the monitor?',
        recId: 'Atur arah posisi monitor terhadap jendela/lampu ruangan dan pastikan pencahayaan ruang kerja memadai tanpa silau (Sumber: R1, R2).',
        recEn: 'Adjust monitor orientation relative to windows/overhead lights to ensure adequate illumination without glare (Source: R1, R2).'
      },
      {
        id: 'q9',
        domainId: 'Durasi Duduk & Jeda Kerja',
        domainEn: 'Sitting Duration & Breaks',
        sumber: ERGONOMIC_STANDARDS.sittingBreakInterval.sumber,
        textId: `Apakah Anda menyelingi posisi duduk statis dengan berdiri, berjalan singkat, atau peregangan minimal setiap ${ERGONOMIC_STANDARDS.sittingBreakInterval.minutes} menit bekerja?`,
        textEn: `Do you interrupt prolonged static sitting with brief standing, walking, or stretching at least every ${ERGONOMIC_STANDARDS.sittingBreakInterval.minutes} minutes of work?`,
        recId: `Terapkan jeda peregangan ringan atau berdiri sejenak setiap ${ERGONOMIC_STANDARDS.sittingBreakInterval.minutes} menit duduk untuk melancarkan sirkulasi darah (Sumber: ${ERGONOMIC_STANDARDS.sittingBreakInterval.sumber}).`,
        recEn: `Take a brief standing or stretching break every ${ERGONOMIC_STANDARDS.sittingBreakInterval.minutes} minutes of sitting to improve circulation (Source: ${ERGONOMIC_STANDARDS.sittingBreakInterval.sumber}).`
      }
    ];

    // -------------------------------------------------------------------------
    // 1. BILINGUAL DICTIONARY (ID / EN)
    // -------------------------------------------------------------------------
    let currentLang = 'id';

    const i18nData = {
      id: {
        nav_assessment: 'Asesmen PMIK',
        nav_calculator: 'Dimensi & Timer',
        nav_3d: 'Manekin 3D',
        nav_jsa: 'JSA Unit PMIK',
        nav_sbar: 'Laporan SBAR',
        nav_about: 'Tentang & Referensi',
        hero_badge: 'Inovasi Project Day • Perekam Medis & Informasi Kesehatan (PMIK)',
        hero_title: 'SafeMed: PMIK Ergonomic & K3 Assistant',
        hero_subtitle: 'Platform digital khusus Perekam Medis dan Informasi Kesehatan (PMIK) untuk evaluasi ergonomi stasiun kerja RME, panduan peregangan, dan manajemen K3.',
        hero_cta_primary: 'Mulai Asesmen Mandiri',
        hero_cta_3d: 'Simulasi Manekin 3D',
        hero_cta_secondary: 'Referensi',
        pill_1: 'Skrining 9 Indikator',
        pill_2: 'Antropometri Kerja',
        pill_3: 'Timer 20-20-20',
        pill_4: 'JSA & SBAR PMIK',
        m3d_badge: 'Modul Visualisasi Postur 3D Terintegrasi',
        m3d_title: 'Simulasi Manekin Ergonomi Interaktif 3D',
        m3d_desc: 'Uji sudut sendi tubuh (leher, punggung, bahu, siku, pinggul, lutut) pada simulasi duduk di meja kerja maupun mengangkat berkas.',
        m3d_btn_open: 'Tampilkan Simulasi 3D di Halaman Ini',
        m3d_btn_close: 'Sembunyikan Simulasi 3D',
        m3d_btn_newtab: 'Buka Layar Penuh',
        m3d_iframe_hint: 'Gunakan mouse/sentuhan untuk memutar kamera 3D, pilih bagian tubuh manekin, dan geser sudut sendi pada panel kanan.',
        f1_tag: 'Fitur 01 • Skrining Stasiun Kerja PMIK',
        f1_title: 'Asesmen Ergonomi & K3 Profesional PMIK',
        f1_desc: 'Evaluasi 9 indikator ergonomi kursi, meja, monitor, keyboard/mouse, pencahayaan, dan durasi duduk pada stasiun kerja PMIK.',
        opt_yes: 'Ya',
        opt_no: 'Tidak',
        btn_analyze: 'Analisis Risiko Ergonomi',
        btn_reset: 'Reset',
        ergo_val_err: '* Mohon jawab seluruh 9 pertanyaan terlebih dahulu sebelum melakukan analisis.',
        ergo_empty_title: 'Hasil Analisis Siap Ditampilkan',
        ergo_empty_desc: 'Pilih jawaban Ya atau Tidak pada 9 indikator di samping, lalu klik tombol "Analisis Risiko Ergonomi" untuk melihat skor risiko, dasar perhitungan, dan rekomendasi K3.',
        ergo_score_label: 'Skor Risiko Ergonomi',
        ergo_points_unit: 'poin',
        ergo_rec_heading: 'Rekomendasi Pengendalian Bahaya K3:',
        btn_transfer_sbar: 'Gunakan Hasil Ini untuk Laporan SBAR',
        ergo_method_title: 'Metode Perhitungan & Batas Kategori Skor',
        ergo_method_desc: 'Setiap jawaban "Tidak" (kondisi tidak ergonomis) bernilai 1 poin risiko, sedangkan jawaban "Ya" bernilai 0 poin. Total skor dijumlahkan dari seluruh 9 indikator (rentang 0–9 poin):',
        ergo_cutoff_note: 'Catatan cut-off: Batas kategori skor (0–2, 3–5, 6–9) ditetapkan tim pengembang, perlu validasi.',
        ergo_disclaimer: 'Skrining awal berbasis daftar periksa, bukan pengganti penilaian ergonomi formal oleh tenaga K3.',
        f2_tag: 'Fitur 02 • Antropometri & Pencegahan Kelelahan PMIK',
        f2_title: 'Kalkulator Ukuran Kerja & Timer PMIK',
        f2_desc: 'Sesuaikan dimensi meja koding RME dan kursi kerja dengan antropometri tubuh Anda, serta aktifkan timer istirahat mata.',
        calc_title: 'Kalkulator Antropometri Kerja PMIK',
        calc_height_label: 'Tinggi Badan Petugas PMIK (cm)',
        calc_chair_label: 'Tinggi Kursi',
        calc_chair_note: 'Telapak rata lantai',
        calc_desk_label: 'Tinggi Meja',
        calc_monitor_label: 'Jarak Monitor',
        calc_formula_title: 'Rumus Estimasi yang Digunakan:',
        calc_comfort_note: 'Perkiraan umum berdasarkan data antropometri (R5), sesuaikan dengan kenyamanan individu.',
        timer_title: 'Micro-break Stretching Timer',
        timer_ready: 'Siap',
        timer_running: 'Berjalan',
        timer_paused: 'Dijeda',
        timer_done_msg: 'Waktu Peregangan Selesai! Kembali bekerja dengan postur tegak.',
        timer_preset_30s_desc: 'Mode Simulasi Cepat: Peregangan Leher & Bahu (30 Detik)',
        timer_preset_20s_desc: `Aturan 20-20-20 [Sumber: ${ERGONOMIC_STANDARDS.eyeBreakRule.sumber}]: Lihat objek jarak ERGONOMICSTANDARDS.eyeBreakRule.distanceFeetkaki(±{ERGONOMIC_STANDARDS.eyeBreakRule.distanceMeters} m) selama ${ERGONOMIC_STANDARDS.eyeBreakRule.restSeconds} detik`,
        timer_preset_20m_desc: `Siklus Fokus PMIK [Sumber: ${ERGONOMIC_STANDARDS.eyeBreakRule.sumber}]: Pengingat istirahat mata setiap ${ERGONOMIC_STANDARDS.eyeBreakRule.workMinutes} menit`,
        preset_30s: 'Simulasi 30 Detik',
        preset_20s: 'Aturan 20-20-20 (20 dtk)',
        preset_20m: 'Siklus Kerja (20 Menit)',
        btn_start: 'Mulai',
        btn_pause: 'Jeda',
        tab_eye: 'Mata (20-20-20)',
        tab_neck: 'Leher & Bahu',
        tab_back: 'Punggung & Tangan',
        f3_tag: 'Fitur 03 • Identifikasi Bahaya Spesifik PMIK',
        f3_title: 'Simulasi JSA (Job Safety Analysis) Ruang PMIK',
        f3_desc: 'Pilih sub-bidang pekerjaan PMIK untuk memetakan tahapan tugas, potensi bahaya K3, serta simulasi kepatuhan APD & SOP.',
        unit_tpprj_name: 'Pendaftaran & TPPRJ',
        unit_tpprj_sub: 'Loket Rawat Jalan, IGD & Admisi',
        unit_filling_name: 'Filling & Penyimpanan',
        unit_filling_sub: 'Rak Roll O\'Pack & Distribusi Berkas',
        unit_coding_name: 'Coding & Assembling',
        unit_coding_sub: 'Kodifikasi Klinis & Klaim JKN',
        unit_retensi_name: 'Retensi & Pemusnahan',
        unit_retensi_sub: 'Alih Media & Pemilahan Arsip Inaktif',
        jsa_doc_label: 'Lembar Analisis Keselamatan Kerja (JSA)',
        jsa_sim_title: 'Simulasi Kesiapan APD & SOP',
        jsa_sim_desc: 'Centang kontrol keselamatan yang sudah tersedia/diterapkan di unit kerja Anda hari ini:',
        btn_jsa_to_sbar: 'Laporkan Temuan JSA ke SBAR',
        f4_tag: 'Fitur 04 • Komunikasi Efektif K3 PMIK',
        f4_title: 'Simulasi Pelaporan SBAR Profesional PMIK',
        f4_desc: 'Susun laporan keluhan kesehatan atau ketidaksesuaian sarana kerja PMIK menggunakan format baku SBAR untuk disampaikan kepada Tim K3 RS.',
        btn_fill_sample: 'Isi Contoh Kasus Demo',
        sbar_lbl_name: 'Nama / Inisial Pelapor (opsional)',
        sbar_ph_name: 'Opsional, contoh: S.A. atau Siti Aminah',
        sbar_lbl_unit: 'Sub-Bidang PMIK',
        sbar_lbl_s: 'Situation (Situasi / Keluhan Utama Saat Ini)',
        sbar_ph_s: 'Jelaskan keluhan fisik atau kondisi bahaya ergonomi yang dialami saat bekerja...',
        sbar_lbl_b: 'Background (Latar Belakang Kerja & Riwayat)',
        sbar_ph_b: 'Durasi duduk/mengetik per shift, kondisi kursi/meja, atau riwayat keluhan sebelumnya...',
        sbar_lbl_a: 'Assessment (Dugaan Awal Keluhan — opsional)',
        sbar_ph_a: 'Skala ketidaknyamanan (1–10), skor skrining SafeMed, atau gambaran keluhan awal...',
        sbar_diagnosis_disclaimer: 'Ini bukan diagnosis. Penetapan diagnosis dan kode ICD-10 dilakukan oleh tenaga medis yang berwenang.',
        sbar_lbl_r: 'Recommendation (Rekomendasi Tindak Lanjut K3)',
        sbar_ph_r: 'Usulan perbaikan sarana ergonomi, penjadwalan micro-break, atau rujukan pemeriksaan K3...',
        privacy_notice: 'Data hanya diproses di perangkat Anda dan tidak disimpan atau dikirim ke server.',
        btn_generate_sbar: 'Buat Ringkasan Laporan',
        btn_clear: 'Bersihkan',
        sbar_preview_title: 'Ringkasan Laporan SBAR',
        btn_copy_report: 'Salin Laporan',
        sbar_footer_note: `* Format pelaporan SBAR merujuk pada ${ERGONOMIC_STANDARDS.sbarStandard.sumber} untuk memudahkan komunikasi terstruktur keluhan ergonomis tenaga PMIK kepada Tim K3 RS.`,
        about_modal_title: 'Tentang Aplikasi, Metode & Daftar Referensi',
        about_purpose_title: '1. Tujuan Aplikasi',
        about_purpose_desc: 'SafeMed adalah alat bantu edukasi dan skrining mandiri ergonomi serta Keselamatan dan Kesehatan Kerja (K3) yang dirancang bagi tenaga Perekam Medis dan Informasi Kesehatan (PMIK) di fasilitas pelayanan kesehatan. Aplikasi ini membantu mengenali potensi bahaya pada stasiun kerja komputer/RME maupun ruang penyimpanan berkas (filling), memperkirakan ukuran kerja ergonomis, mengingatkan peregangan berkala, serta menyusun ringkasan komunikasi SBAR.',
        about_method_title: '2. Metode Skor Asesmen Ergonomi',
        about_method_desc: 'Daftar periksa terdiri atas 9 indikator ergonomi yang merujuk pada R1, R2, R3, dan R4. Setiap jawaban "Tidak" diberi bobot 1 poin risiko (jawaban "Ya" = 0 poin), sehingga total skor berada pada rentang 0–9 poin. Kategori risiko dibagi menjadi Risiko Rendah (0–2 poin), Risiko Sedang (3–5 poin), dan Risiko Tinggi (6–9 poin) — batas kategori ini ditetapkan tim pengembang, perlu validasi.',
        about_limit_title: '3. Keterbatasan & Batasan Penggunaan',
        about_limit_1: 'Skrining awal berbasis daftar periksa, bukan pengganti penilaian ergonomi formal oleh tenaga K3 maupun pengukuran lingkungan kerja dengan alat ukur terkalibrasi.',
        about_limit_2: 'Hasil kalkulator antropometri merupakan perkiraan proporsional umum berdasarkan data antropometri (R5) dan perlu disesuaikan dengan kenyamanan masing-masing individu.',
        about_limit_3: 'Formulir SBAR bukan alat penegakan diagnosis medis; penetapan diagnosis dan kode ICD-10 hanya dilakukan oleh tenaga medis yang berwenang.',
        about_limit_4: 'Data hanya diproses di perangkat Anda dan tidak disimpan atau dikirim ke server.',
        about_ref_title: '4. Daftar Rujukan (R1–R9)',
        btn_close: 'Tutup',
        footer_sub: 'Produk Inovasi Project Day • Program Studi Perekam Medis dan Informasi Kesehatan (PMIK) — Universitas Gadjah Mada'
      },
      en: {
        nav_assessment: 'PMIK Assessment',
        nav_calculator: 'Dimensions & Timer',
        nav_3d: '3D Mannequin',
        nav_jsa: 'PMIK Unit JSA',
        nav_sbar: 'SBAR Report',
        nav_about: 'About & References',
        hero_badge: 'Project Day Innovation • Health Information Management (PMIK)',
        hero_title: 'SafeMed: PMIK Ergonomic & K3 Assistant',
        hero_subtitle: 'A dedicated digital platform for Health Information Management & Medical Record professionals (PMIK) for EMR workstation ergonomics, stretching guides, and OHS management.',
        hero_cta_primary: 'Start Self-Assessment',
        hero_cta_3d: '3D Mannequin Simulation',
        hero_cta_secondary: 'References',
        pill_1: '9-Item Screening',
        pill_2: 'Work Anthropometry',
        pill_3: '20-20-20 Eye Timer',
        pill_4: 'PMIK JSA & SBAR',
        m3d_badge: 'Integrated 3D Posture Visualization Module',
        m3d_title: 'Interactive 3D Ergonomic Mannequin Simulation',
        m3d_desc: 'Test body joint angles (neck, back, shoulders, elbows, hips, knees) in seated desk work and manual file lifting simulations.',
        m3d_btn_open: 'Show 3D Simulation Here',
        m3d_btn_close: 'Hide 3D Simulation',
        m3d_btn_newtab: 'Open Full Screen',
        m3d_iframe_hint: 'Drag/touch to orbit the 3D camera, select mannequin body parts, and adjust joint angles on the right panel.',
        f1_tag: 'Feature 01 • PMIK Workstation Screening',
        f1_title: 'PMIK Professional Ergonomic & OHS Assessment',
        f1_desc: 'Evaluate 9 ergonomic indicators covering chair, desk, monitor, keyboard/mouse, lighting, and sitting duration at your PMIK workstation.',
        opt_yes: 'Yes',
        opt_no: 'No',
        btn_analyze: 'Analyze Ergonomic Risk',
        btn_reset: 'Reset',
        ergo_val_err: '* Please answer all 9 questions before running the ergonomic risk analysis.',
        ergo_empty_title: 'Analysis Results Ready',
        ergo_empty_desc: 'Select Yes or No for all 9 indicators on the left, then click "Analyze Ergonomic Risk" to view your risk score, scoring logic, and OHS recommendations.',
        ergo_score_label: 'Ergonomic Risk Score',
        ergo_points_unit: 'pts',
        ergo_rec_heading: 'OHS Hazard Control Recommendations:',
        btn_transfer_sbar: 'Send Assessment to SBAR Report',
        ergo_method_title: 'Scoring Method & Category Cut-offs',
        ergo_method_desc: 'Each "No" answer (non-ergonomic condition) adds 1 risk point, while each "Yes" answer adds 0 points. Total points are summed across all 9 indicators (0–9 points):',
        ergo_cutoff_note: 'Cut-off note: Score thresholds (0–2, 3–5, 6–9) were set by the development team and require validation.',
        ergo_disclaimer: 'Initial checklist-based screening; not a substitute for a formal ergonomic evaluation by certified OHS personnel.',
        f2_tag: 'Feature 02 • Anthropometry & Fatigue Prevention',
        f2_title: 'PMIK Dimension Calculator & Stretch Timer',
        f2_desc: 'Calibrate your EMR coding desk and chair dimensions to your stature, and activate periodic eye-strain timers.',
        calc_title: 'PMIK Workstation Anthropometry Calculator',
        calc_height_label: 'PMIK Staff Body Height (cm)',
        calc_chair_label: 'Seat Height',
        calc_chair_note: 'Feet flat on floor',
        calc_desk_label: 'Desk Height',
        calc_monitor_label: 'Monitor Distance',
        calc_formula_title: 'Estimation Formulas Used:',
        calc_comfort_note: 'General estimate based on anthropometric data (R5); adjust according to individual comfort.',
        timer_title: 'Micro-break Stretching Timer',
        timer_ready: 'Ready',
        timer_running: 'Running',
        timer_paused: 'Paused',
        timer_done_msg: 'Stretching Break Complete! Resume work with upright posture.',
        timer_preset_30s_desc: 'Quick Demo Mode: Neck & Shoulder Stretch (30 Seconds)',
        timer_preset_20s_desc: `20-20-20 Rule [Source: ${ERGONOMIC_STANDARDS.eyeBreakRule.sumber}]: Look ERGONOMICSTANDARDS.eyeBreakRule.distanceFeetft(~{ERGONOMIC_STANDARDS.eyeBreakRule.distanceMeters} m) away for ${ERGONOMIC_STANDARDS.eyeBreakRule.restSeconds} seconds`,
        timer_preset_20m_desc: `PMIK Focus Cycle [Source: ${ERGONOMIC_STANDARDS.eyeBreakRule.sumber}]: Visual rest reminder every ${ERGONOMIC_STANDARDS.eyeBreakRule.workMinutes} minutes`,
        preset_30s: '30-Sec Demo',
        preset_20s: '20-20-20 Rule (20s)',
        preset_20m: 'Work Cycle (20 Min)',
        btn_start: 'Start',
        btn_pause: 'Pause',
        tab_eye: 'Eyes (20-20-20)',
        tab_neck: 'Neck & Shoulders',
        tab_back: 'Back & Wrists',
        f3_tag: 'Feature 03 • PMIK Unit Hazard Identification',
        f3_title: 'PMIK Department Job Safety Analysis (JSA)',
        f3_desc: 'Select a PMIK workflow sub-section to inspect task steps, OHS hazards, and simulate PPE & SOP compliance.',
        unit_tpprj_name: 'Registration & Admission',
        unit_tpprj_sub: 'Outpatient, ER & Inpatient Counters',
        unit_filling_name: 'Filing & Record Storage',
        unit_filling_sub: 'Roll O\'Pack Racks & Chart Retrieval',
        unit_coding_name: 'Coding & Assembling',
        unit_coding_sub: 'Clinical Coding & JKN Claims',
        unit_retensi_name: 'Retention & Destruction',
        unit_retensi_sub: 'Digitization & Inactive Archive Sorting',
        jsa_doc_label: 'Job Safety Analysis (JSA) Worksheet',
        jsa_sim_title: 'PPE & SOP Readiness Simulator',
        jsa_sim_desc: 'Check off the safety controls currently available/implemented in your unit today:',
        btn_jsa_to_sbar: 'Report JSA Finding to SBAR',
        f4_tag: 'Feature 04 • PMIK Effective OHS Communication',
        f4_title: 'Professional PMIK SBAR Reporting Simulation',
        f4_desc: 'Generate a structured health or ergonomic incident report using the standardized SBAR format for the Hospital OHS Team.',
        btn_fill_sample: 'Load Demo Case',
        sbar_lbl_name: 'Reporter Name / Initials (optional)',
        sbar_ph_name: 'Optional, e.g., S.A. or Siti Aminah',
        sbar_lbl_unit: 'PMIK Sub-Unit',
        sbar_lbl_s: 'Situation (Current Primary Complaint / Hazard)',
        sbar_ph_s: 'Describe physical discomfort or ergonomic hazards experienced during work...',
        sbar_lbl_b: 'Background (Work Duration & History)',
        sbar_ph_b: 'Sitting/typing duration per shift, chair/desk condition, or prior complaints...',
        sbar_lbl_a: 'Assessment (Initial Suspected Complaint — optional)',
        sbar_ph_a: 'Discomfort scale (1–10), SafeMed screening score, or initial symptom overview...',
        sbar_diagnosis_disclaimer: 'This is not a medical diagnosis. Formal diagnosis and ICD-10 coding are performed only by authorized medical personnel.',
        sbar_lbl_r: 'Recommendation (Proposed OHS Action)',
        sbar_ph_r: 'Proposed workstation adjustments, micro-break scheduling, or OHS clinic referral...',
        privacy_notice: 'Data is processed locally on your device only and is never stored or sent to any server.',
        btn_generate_sbar: 'Generate Report Summary',
        btn_clear: 'Clear',
        sbar_preview_title: 'SBAR Report Summary',
        btn_copy_report: 'Copy Report',
        sbar_footer_note: `* SBAR reporting format references ${ERGONOMIC_STANDARDS.sbarStandard.sumber} to support structured ergonomic communication from PMIK staff to the Hospital OHS Team.`,
        about_modal_title: 'About Application, Methods & Reference List',
        about_purpose_title: '1. Application Purpose',
        about_purpose_desc: 'SafeMed is an educational and self-screening tool for ergonomics and Occupational Health & Safety (OHS) designed for Health Information Management & Medical Record professionals (PMIK) in healthcare facilities. It helps identify hazards at EMR computer workstations and physical filing rooms, estimates ergonomic workstation dimensions, provides periodic stretching reminders, and formats SBAR communication summaries.',
        about_method_title: '2. Ergonomic Assessment Scoring Method',
        about_method_desc: 'The screening checklist comprises 9 ergonomic indicators referencing R1, R2, R3, and R4. Each "No" answer is assigned 1 risk point ("Yes" = 0 points), producing a total score between 0 and 9 points. Risk categories are divided into Low Risk (0–2 pts), Moderate Risk (3–5 pts), and High Risk (6–9 pts) — these thresholds were set by the development team and require validation.',
        about_limit_title: '3. Limitations & Scope of Use',
        about_limit_1: 'Initial checklist-based screening; not a substitute for a formal ergonomic evaluation by certified OHS personnel or calibrated environmental measurements.',
        about_limit_2: 'Anthropometric calculator outputs are general proportional estimates based on anthropometric data (R5) and must be adapted to individual comfort.',
        about_limit_3: 'The SBAR form is not a diagnostic tool; clinical diagnosis and ICD-10 code assignment are performed solely by authorized medical professionals.',
        about_limit_4: 'Data is processed locally on your device only and is never stored or sent to any server.',
        about_ref_title: '4. Reference List (R1–R9)',
        btn_close: 'Close',
        footer_sub: 'Project Day Innovation • Health Information Management Study Program (PMIK) — Universitas Gadjah Mada'
      }
    };

    function setLanguage(lang) {
      currentLang = lang;
      document.documentElement.lang = lang;

      const btnId = document.getElementById('btn-lang-id');
      const btnEn = document.getElementById('btn-lang-en');
      if (lang === 'id') {
        btnId.className = 'px-2.5 py-1.5 rounded-lg text-xs font-bold transition-all bg-medblue-700 text-white cursor-pointer';
        btnEn.className = 'px-2.5 py-1.5 rounded-lg text-xs font-bold transition-all text-slate-600 hover:text-slate-900 cursor-pointer';
      } else {
        btnEn.className = 'px-2.5 py-1.5 rounded-lg text-xs font-bold transition-all bg-medblue-700 text-white cursor-pointer';
        btnId.className = 'px-2.5 py-1.5 rounded-lg text-xs font-bold transition-all text-slate-600 hover:text-slate-900 cursor-pointer';
      }

      document.querySelectorAll('[data-i18n]').forEach(el => {
        const key = el.getAttribute('data-i18n');
        if (i18nData[lang][key]) {
          el.textContent = i18nData[lang][key];
        }
      });

      document.querySelectorAll('[data-i18n-placeholder]').forEach(el => {
        const key = el.getAttribute('data-i18n-placeholder');
        if (i18nData[lang][key]) {
          el.setAttribute('placeholder', i18nData[lang][key]);
        }
      });

      const savedAnswers = {};
      ERGO_QUESTIONS_DB.forEach(q => {
        const checked = document.querySelector(`input[name="${q.id}"]:checked`);
        if (checked) savedAnswers[q.id] = checked.value;
      });
      renderErgoQuestions(savedAnswers);
      renderScoringCutoffLegend();

      updateErgonomicsCalc();
      setTimerPreset(timerSeconds, timerPresetType, true);
      switchStretchTab(activeStretchTab);
      renderJsaUnit(activeJsaUnit);
      renderReferencesModalList();
      updateManekin3dButtonLabel();
      if (!document.getElementById('ergo-result').classList.contains('hidden')) {
        analyzeErgonomics();
      }
    }

    function toggleMobileMenu() {
      const menu = document.getElementById('mobile-menu');
      menu.classList.toggle('hidden');
    }

    function toggleManekin3dEmbed() {
      const wrapper = document.getElementById('manekin3d-embed-wrapper');
      const iframe = document.getElementById('manekin3d-iframe');
      const isHidden = wrapper.classList.contains('hidden');

      if (isHidden) {
        if (!iframe.getAttribute('src')) {
          iframe.setAttribute('src', iframe.getAttribute('data-src'));
        }
        wrapper.classList.remove('hidden');
      } else {
        wrapper.classList.add('hidden');
      }
      updateManekin3dButtonLabel();
    }

    function updateManekin3dButtonLabel() {
      const wrapper = document.getElementById('manekin3d-embed-wrapper');
      const btnText = document.getElementById('btn-toggle-3d-text');
      if (!wrapper || !btnText) return;
      const isHidden = wrapper.classList.contains('hidden');
      btnText.textContent = isHidden
        ? i18nData[currentLang].m3d_btn_open
        : i18nData[currentLang].m3d_btn_close;
    }

    function openAboutModal() {
      renderReferencesModalList();
      document.getElementById('about-modal').classList.remove('hidden');
      document.body.classList.add('overflow-hidden');
    }

    function closeAboutModal() {
      document.getElementById('about-modal').classList.add('hidden');
      document.body.classList.remove('overflow-hidden');
    }

    function renderReferencesModalList() {
      const container = document.getElementById('about-references-list');
      if (!container) return;
      container.innerHTML = '';

      REFERENCES_DB.forEach(ref => {
        const card = document.createElement('div');
        card.className = `p-3 rounded-xl border text-xs ref.verified?'bg-slate-50border-slate-200text-slate-700':'bg-amber-50/60border-amber-200text-slate-800'`;conststatusBadge=ref.verified?`<spanclass="inline-blockpx-2py-0.5rounded-mdtext-[10.5px]font-boldbg-medteal-50text-medteal-700borderborder-medteal-200">{
              currentLang === 'id' ? 'Terverifikasi' : 'Verified'
            }</span>`
          : `<span class="inline-block px-2 py-0.5 rounded-md text-[10.5px] font-bold bg-amber-100 text-amber-800 border border-amber-300">currentLang==='id'?'perludiverifikasi':'needsverification'</span>`;card.innerHTML=`<divclass="flexitems-centerjustify-betweengap-2mb-1"><spanclass="font-extraboldtext-medblue-700">{ref.code}</span>
            statusBadge</div><pclass="leading-relaxed">{ref.citation}</p>
        `;
        container.appendChild(card);
      });
    }

    function previewUgmLogo(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(e) {
        const container = document.getElementById('ugm-logo-container');
        container.innerHTML = `<img src="${e.target.result}" alt="Logo UGM" class="w-full h-full object-contain" />`;
        showToast(currentLang === 'id' ? 'Logo UGM berhasil diperbarui!' : 'UGM logo updated!');
      };
      reader.readAsDataURL(file);
    }

    let toastTimeout;
    function showToast(message) {
      const toast = document.getElementById('toast-notification');
      const msgEl = document.getElementById('toast-message');
      msgEl.textContent = message;
      toast.classList.remove('hidden');
      setTimeout(() => {
        toast.classList.remove('translate-y-4', 'opacity-0');
      }, 10);
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toast.classList.add('translate-y-4', 'opacity-0');
        setTimeout(() => toast.classList.add('hidden'), 300);
      }, 2800);
    }

    // -------------------------------------------------------------------------
    // 2. FITUR 1: 9-ITEM ERGONOMIC & OHS SELF-ASSESSMENT
    // -------------------------------------------------------------------------
    function renderErgoQuestions(savedAnswers = {}) {
      const container = document.getElementById('ergo-questions-container');
      container.innerHTML = '';

      ERGO_QUESTIONS_DB.forEach((q, idx) => {
        const yesChecked = savedAnswers[q.id] === 'yes' ? 'checked' : '';
        const noChecked = savedAnswers[q.id] === 'no' ? 'checked' : '';
        const domainLabel = currentLang === 'id' ? q.domainId : q.domainEn;
        const questionText = currentLang === 'id' ? q.textId : q.textEn;
        const sourceLabel = currentLang === 'id' ? `Sumber: ${q.sumber}` : `Source: q.sumber`;constrow=document.createElement('div');row.className='p-4rounded-xlbg-slate-50borderborder-slate-200flexflex-colsm:flex-rowsm:items-centerjustify-betweengap-4';row.innerHTML=`<divclass="flexitems-startgap-3"><spanclass="w-7h-7rounded-lgbg-medblue-100text-medblue-800font-boldtext-xsflexitems-centerjustify-centershrink-0mt-0.5">{idx + 1}</span>
            <div class="space-y-1">
              <div class="flex flex-wrap items-center gap-1.5">
                <span class="text-[11px] font-bold px-2 py-0.5 rounded-md bg-white border border-slate-200 text-slate-600">domainLabel</span><spanclass="text-[11px]font-semiboldpx-2py-0.5rounded-mdbg-medblue-50borderborder-medblue-200text-medblue-800">{sourceLabel}</span>
              </div>
              <p class="text-sm font-semibold text-slate-800 leading-snug">questionText</p></div></div><divclass="flexitems-centergap-2shrink-0self-endsm:self-center"><divclass="radio-pill"><inputtype="radio"name="{q.id}" id="${q.id}-yes" value="yes" class="sr-only" yesChecked/><labelfor="{q.id}-yes" class="yes-pill cursor-pointer inline-block px-4 py-2 rounded-lg text-xs font-bold border border-slate-300 bg-white text-slate-700 hover:bg-slate-50 transition">i18nData[currentLang].optyes</label></div><divclass="radio-pill"><inputtype="radio"name="{q.id}" id="${q.id}-no" value="no" class="sr-only" noChecked/><labelfor="{q.id}-no" class="no-pill cursor-pointer inline-block px-4 py-2 rounded-lg text-xs font-bold border border-slate-300 bg-white text-slate-700 hover:bg-slate-50 transition">${i18nData[currentLang].opt_no}</label>
            </div>
          </div>
        `;
        container.appendChild(row);
      });
    }

    function renderScoringCutoffLegend() {
      const list = document.getElementById('ergo-cutoff-list');
      if (!list) return;
      const c = ERGONOMIC_STANDARDS.riskScoreCutoffs;
      if (currentLang === 'id') {
        list.innerHTML = `
          <li><strong class="text-medteal-700">${c.low.min}–c.low.maxpoin:</strong>RisikoRendah(kondisistasiunkerjaumumnyamemadai)</li><li><strongclass="text-amber-700">{c.moderate.min}–c.moderate.maxpoin:</strong>RisikoSedang(perlupenyesuaiansarana&amp;kebiasaankerja)</li><li><strongclass="text-rose-700">{c.high.min}–${c.high.max} poin:</strong> Risiko Tinggi (perlu tindakan korektif K3 segera)</li>
        `;
      } else {
        list.innerHTML = `
          <li><strong class="text-medteal-700">${c.low.min}–c.low.maxpts:</strong>LowRisk(workstationgenerallymeetsergonomiccriteria)</li><li><strongclass="text-amber-700">{c.moderate.min}–c.moderate.maxpts:</strong>ModerateRisk(requiresworkstation&amp;postureadjustments)</li><li><strongclass="text-rose-700">{c.high.min}–${c.high.max} pts:</strong> High Risk (requires prompt OHS corrective actions)</li>
        `;
      }
    }

    let lastAssessmentSummary = '';

    function analyzeErgonomics() {
      let riskPoints = 0;
      const failedQuestions = [];

      for (const q of ERGO_QUESTIONS_DB) {
        const selected = document.querySelector(`input[name="${q.id}"]:checked`);
        if (!selected) {
          document.getElementById('ergo-validation-msg').classList.remove('hidden');
          return;
        }
        if (selected.value === 'no') {
          riskPoints += ERGONOMIC_STANDARDS.riskScoreCutoffs.pointsPerNo;
          failedQuestions.push(q);
        }
      }

      document.getElementById('ergo-validation-msg').classList.add('hidden');
      document.getElementById('ergo-placeholder').classList.add('hidden');
      const resultBox = document.getElementById('ergo-result');
      resultBox.classList.remove('hidden');

      const maxPoints = ERGONOMIC_STANDARDS.riskScoreCutoffs.totalItems;
      document.getElementById('ergo-score-value').textContent = riskPoints;

      const badge = document.getElementById('ergo-risk-badge');
      const bar = document.getElementById('ergo-score-bar');
      const summaryBox = document.getElementById('ergo-summary-box');
      const recList = document.getElementById('ergo-recommendations');

      const barPct = Math.max(8, Math.round((riskPoints / maxPoints) * 100));
      bar.style.width = `${barPct}%`;
      recList.innerHTML = '';

      const cutoffs = ERGONOMIC_STANDARDS.riskScoreCutoffs;
      let categoryText = '';

      if (riskPoints <= cutoffs.low.max) {
        categoryText = currentLang === 'id'
          ? `RISIKO RENDAH (${riskPoints}/maxPointspoin)`:`LOWRISK({riskPoints}/${maxPoints} pts)`;
        badge.className = 'px-3.5 py-2 rounded-xl text-xs sm:text-sm font-extrabold border bg-medteal-50 text-medteal-700 border-medteal-200';
        bar.className = 'h-full rounded-full transition-all duration-500 bg-medteal-500';
        summaryBox.className = 'p-3.5 rounded-xl text-xs sm:text-sm font-medium border bg-medteal-50/70 text-medteal-900 border-medteal-200';
        summaryBox.textContent = currentLang === 'id'
          ? 'Sebagian besar indikator ergonomi telah terpenuhi. Pertahankan postur duduk netral dan lakukan jeda peregangan secara berkala.'
          : 'Most ergonomic indicators are met. Maintain a neutral sitting posture and continue periodic stretching breaks.';
      } else if (riskPoints <= cutoffs.moderate.max) {
        categoryText = currentLang === 'id'
          ? `RISIKO SEDANG (${riskPoints}/maxPointspoin)`:`MODERATERISK({riskPoints}/${maxPoints} pts)`;
        badge.className = 'px-3.5 py-2 rounded-xl text-xs sm:text-sm font-extrabold border bg-amber-50 text-amber-700 border-amber-200';
        bar.className = 'h-full rounded-full transition-all duration-500 bg-amber-500';
        summaryBox.className = 'p-3.5 rounded-xl text-xs sm:text-sm font-medium border bg-amber-50/70 text-amber-900 border-amber-200';
        summaryBox.textContent = currentLang === 'id'
          ? 'Ditemukan beberapa ketidaksesuaian ergonomi (3–5 indikator) yang berpotensi memicu kelelahan otot dan mata jika berlangsung lama.'
          : 'Several ergonomic mismatches (3–5 indicators) were identified that may cause musculoskeletal or visual fatigue over time.';
      } else {
        categoryText = currentLang === 'id'
          ? `RISIKO TINGGI (${riskPoints}/maxPointspoin)`:`HIGHRISK({riskPoints}/${maxPoints} pts)`;
        badge.className = 'px-3.5 py-2 rounded-xl text-xs sm:text-sm font-extrabold border bg-rose-50 text-rose-700 border-rose-200';
        bar.className = 'h-full rounded-full transition-all duration-500 bg-rose-600';
        summaryBox.className = 'p-3.5 rounded-xl text-xs sm:text-sm font-medium border bg-rose-50/70 text-rose-900 border-rose-200';
        summaryBox.textContent = currentLang === 'id'
          ? 'Peringatan K3: Banyak faktor risiko ergonomi ditemukan (6–9 indikator). Segera lakukan penyesuaian stasiun kerja dan sampaikan ke Tim K3.'
          : 'OHS Alert: Multiple ergonomic risk factors detected (6–9 indicators). Perform immediate workstation adjustments and notify the OHS Team.';
      }
      badge.textContent = categoryText;

      if (failedQuestions.length === 0) {
        const li = document.createElement('li');
        li.className = 'flex items-start gap-2.5 p-2.5 rounded-lg bg-slate-50 border border-slate-200';
        li.innerHTML = `<span class="text-medteal-600 font-bold">✓</span><span>${
          currentLang === 'id'
            ? `Seluruh 9 indikator ergonomi terpenuhi (0 poin risiko). Terapkan jeda berdiri/peregangan setiap ${ERGONOMIC_STANDARDS.sittingBreakInterval.minutes} menit (Sumber: ${ERGONOMIC_STANDARDS.sittingBreakInterval.sumber}).`
            : `All 9 ergonomic indicators are met (0 risk points). Maintain standing/stretching breaks every ${ERGONOMIC_STANDARDS.sittingBreakInterval.minutes} minutes (Source: ${ERGONOMIC_STANDARDS.sittingBreakInterval.sumber}).`
        }</span>`;
        recList.appendChild(li);
      } else {
        failedQuestions.forEach(qObj => {
          const li = document.createElement('li');
          li.className = 'flex items-start gap-2.5 p-2.5 rounded-lg bg-slate-50 border border-slate-200';
          li.innerHTML = `<span class="text-rose-600 font-bold">!</span><span>${currentLang === 'id' ? qObj.recId : qObj.recEn}</span>`;
          recList.appendChild(li);
        });
      }

      if (currentLang === 'id') {
        lastAssessmentSummary = `Hasil Skrining Awal SafeMed: riskPoints/{maxPoints} poin risiko (${categoryText}). Area perlu perbaikan: ${
          failedQuestions.length > 0 ? failedQuestions.map(q => q.domainId).join(', ') : 'Tidak ada.'
        }`;
      } else {
        lastAssessmentSummary = `SafeMed Initial Screening Result: riskPoints/{maxPoints} risk points (${categoryText}). Areas needing improvement: ${
          failedQuestions.length > 0 ? failedQuestions.map(q => q.domainEn).join(', ') : 'None.'
        }`;
      }
    }

    function resetErgonomics() {
      document.getElementById('ergo-form').reset();
      document.getElementById('ergo-validation-msg').classList.add('hidden');
      document.getElementById('ergo-result').classList.add('hidden');
      document.getElementById('ergo-placeholder').classList.remove('hidden');
      lastAssessmentSummary = '';
    }

    function transferErgoToSbar() {
      if (!lastAssessmentSummary) return;
      document.getElementById('sbar-a').value = lastAssessmentSummary;
      document.getElementById('fitur-sbar').scrollIntoView({ behavior: 'smooth' });
      showToast(currentLang === 'id' ? 'Hasil skrining disalin ke kolom Assessment SBAR!' : 'Screening result copied to SBAR Assessment field!');
    }

    // -------------------------------------------------------------------------
    // 3. FITUR 2A: ANTHROPOMETRY WORKSTATION CALCULATOR
    // -------------------------------------------------------------------------
    function syncHeightFromSlider(val) {
      document.getElementById('height-input').value = val;
      updateErgonomicsCalc();
    }

    function syncHeightFromNumber(val) {
      let num = parseInt(val, 10);
      if (isNaN(num)) return;
      if (num < 130) num = 130;
      if (num > 220) num = 220;
      document.getElementById('height-slider').value = num;
      updateErgonomicsCalc();
    }

    function updateErgonomicsCalc() {
      let h = parseFloat(document.getElementById('height-input').value);
      if (isNaN(h) || h < 130) h = 165;
      if (h > 220) h = 220;

      const chairHeight = Math.round(h * ERGONOMIC_STANDARDS.seatHeight.ratioOfStature);
      const deskHeight = Math.round(h * ERGONOMIC_STANDARDS.deskHeight.ratioOfStature);
      const eyeHeightSeated = Math.round(h * ERGONOMIC_STANDARDS.seatedEyeHeight.ratioOfStature);
      const monitorRangeLabel = ERGONOMIC_STANDARDS.monitorDistance.label;
      const elbowAngleLabel = ERGONOMIC_STANDARDS.elbowAngle.label;

      document.getElementById('res-chair-height').textContent = `${chairHeight} cm`;
      document.getElementById('res-desk-height').textContent = `${deskHeight} cm`;
      document.getElementById('res-elbow-angle').textContent = currentLang === 'id'
        ? `Siku sudut ${elbowAngleLabel}`
        : `Elbows at ${elbowAngleLabel}`;
      document.getElementById('res-monitor-dist').textContent = monitorRangeLabel;
      document.getElementById('res-eye-level').textContent = currentLang === 'id'
        ? `Tinggi mata: ${eyeHeightSeated} cm`
        : `Eye level: eyeHeightSeatedcm`;document.getElementById('svg-chair-h').textContent=`{chairHeight} cm`;
      document.getElementById('svg-desk-h').textContent = `${deskHeight} cm`;
      document.getElementById('svg-eye-dist').textContent = monitorRangeLabel;

      const formulaList = document.getElementById('calc-formula-list');
      if (formulaList) {
        const s = ERGONOMIC_STANDARDS;
        if (currentLang === 'id') {
          formulaList.innerHTML = `
            <li>${s.seatHeight.formulaTextId} <span class="font-semibold text-medblue-700">[Sumber: s.seatHeight.sumber]</span></li><li>{s.deskHeight.formulaTextId} <span class="font-semibold text-medblue-700">[Sumber: s.deskHeight.sumber]</span></li><li>{s.seatedEyeHeight.formulaTextId} <span class="font-semibold text-medblue-700">[Sumber: ${s.seatedEyeHeight.sumber}]</span></li>
            <li>Jarak Mata ke Monitor = ${s.monitorDistance.label} <span class="font-semibold text-medblue-700">[Sumber: ${s.monitorDistance.sumber}]</span></li>
          `;
        } else {
          formulaList.innerHTML = `
            <li>${s.seatHeight.formulaTextEn} <span class="font-semibold text-medblue-700">[Source: s.seatHeight.sumber]</span></li><li>{s.deskHeight.formulaTextEn} <span class="font-semibold text-medblue-700">[Source: s.deskHeight.sumber]</span></li><li>{s.seatedEyeHeight.formulaTextEn} <span class="font-semibold text-medblue-700">[Source: ${s.seatedEyeHeight.sumber}]</span></li>
            <li>Eye-to-Monitor Distance = ${s.monitorDistance.label} <span class="font-semibold text-medblue-700">[Source: ${s.monitorDistance.sumber}]</span></li>
          `;
        }
      }
    }

    // -------------------------------------------------------------------------
    // 4. FITUR 2B: MICRO-BREAK STRETCHING TIMER & GUIDES
    // -------------------------------------------------------------------------
    let timerSeconds = 30;
    let timerPresetType = '30s';
    let timerInterval = null;
    let activeStretchTab = 'eye';

    const stretchGuides = {
      eye: {
        id: `<strong>Aturan 20-20-20 [Sumber: ERGONOMICSTANDARDS.eyeBreakRule.sumber]:</strong>Setiap<strong>{ERGONOMIC_STANDARDS.eyeBreakRule.workMinutes} menit</strong> menatap layar Rekam Medis Elektronik, alihkan pandangan Anda ke objek sejauh <strong>ERGONOMICSTANDARDS.eyeBreakRule.distanceFeetkaki(±{ERGONOMIC_STANDARDS.eyeBreakRule.distanceMeters} meter)</strong> selama minimal <strong>${ERGONOMIC_STANDARDS.eyeBreakRule.restSeconds} detik</strong>. Kedipkan mata perlahan untuk mengurangi ketegangan mata.`,
        en: `<strong>20-20-20 Rule [Source: ERGONOMICSTANDARDS.eyeBreakRule.sumber]:</strong>Every<strong>{ERGONOMIC_STANDARDS.eyeBreakRule.workMinutes} minutes</strong> spent looking at the Electronic Medical Record screen, look at an object <strong>ERGONOMICSTANDARDS.eyeBreakRule.distanceFeetfeet(~{ERGONOMIC_STANDARDS.eyeBreakRule.distanceMeters} meters)</strong> away for at least <strong>${ERGONOMIC_STANDARDS.eyeBreakRule.restSeconds} seconds</strong>. Blink slowly to reduce visual strain.`
      },
      neck: {
        id: '<strong>Peregangan Leher & Bahu:</strong> Miringkan kepala perlahan ke kanan hingga terasa regangan ringan di sisi kiri leher (tahan 10 detik), lalu ulangi ke sisi kiri. Putar kedua bahu ke belakang 5 kali untuk melepaskan ketegangan otot leher dan bahu.',
        en: '<strong>Neck & Shoulder Stretch:</strong> Slowly tilt your head toward your right shoulder until a gentle stretch is felt on the left side (hold 10s), then repeat on the left. Roll both shoulders backward 5 times to release neck and shoulder tension.'
      },
      back: {
        id: '<strong>Peregangan Punggung & Pergelangan Tangan:</strong> Luruskan kedua lengan ke depan dengan telapak tangan menghadap luar selama 10 detik. Tarik jari-jari tangan ke belakang secara lembut untuk merelaksasi otot lengan dan pergelangan tangan akibat mengetik.',
        en: '<strong>Back & Wrist Stretch:</strong> Interlace fingers and press palms forward for 10 seconds to stretch the upper back. Gently pull fingers back with the opposite hand to relieve wrist tendon tension from typing.'
      }
    };

    function switchStretchTab(tab) {
      activeStretchTab = tab;
      document.querySelectorAll('.stretch-tab').forEach(btn => {
        btn.className = 'stretch-tab px-3 py-2 text-xs font-bold border-b-2 border-transparent text-slate-500 hover:text-slate-800 transition cursor-pointer';
      });
      const activeBtn = document.getElementById(`tab-stretch-${tab}`);
      activeBtn.className = 'stretch-tab px-3 py-2 text-xs font-bold border-b-2 border-medteal-600 text-medteal-700 transition cursor-pointer';

      document.getElementById('stretch-guide-content').innerHTML = stretchGuides[tab][currentLang];
    }

    function formatTime(sec) {
      const m = Math.floor(sec / 60).toString().padStart(2, '0');
      const s = (sec % 60).toString().padStart(2, '0');
      return `m:{s}`;
    }

    function setTimerPreset(seconds, type, keepCurrentSeconds = false) {
      if (!keepCurrentSeconds) {
        pauseTimer();
        timerSeconds = seconds;
      }
      timerPresetType = type;
      document.getElementById('timer-display').textContent = formatTime(timerSeconds);
      document.getElementById('timer-alert-banner').classList.add('hidden');

      document.querySelectorAll('.preset-btn').forEach(btn => {
        btn.className = 'preset-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-800 hover:bg-slate-700 text-slate-200 transition cursor-pointer';
      });
      document.getElementById(`preset-${type}`).className = 'preset-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-medteal-600 text-white transition cursor-pointer';

      const descKey = `timer_preset_${type}_desc`;
      document.getElementById('timer-mode-desc').textContent = i18nData[currentLang][descKey];
      if (!keepCurrentSeconds) {
        updateTimerBadge('timer_ready', 'bg-slate-100 text-slate-600');
      }
    }

    function updateTimerBadge(key, classes) {
      const badge = document.getElementById('timer-status-badge');
      badge.textContent = i18nData[currentLang][key];
      badge.className = `px-2.5 py-1 rounded-full text-[11px] font-bold ${classes}`;
    }

    function playGentleBeep() {
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtx) return;
        if (!window._safemedAudioCtx) {
          window._safemedAudioCtx = new AudioCtx();
        }
        const ctx = window._safemedAudioCtx;
        if (ctx.state === 'suspended') {
          ctx.resume();
        }

        const notes = [587.33, 783.99, 1046.5];
        notes.forEach((freq, idx) => {
          const startTime = ctx.currentTime + idx * 0.22;
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(freq, startTime);
          gain.gain.setValueAtTime(0.001, startTime);
          gain.gain.exponentialRampToValueAtTime(0.35, startTime + 0.03);
          gain.gain.exponentialRampToValueAtTime(0.001, startTime + 0.2);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(startTime);
          osc.stop(startTime + 0.21);
        });
      } catch (e) {}
    }

    function startTimer() {
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (AudioCtx) {
          if (!window._safemedAudioCtx) window._safemedAudioCtx = new AudioCtx();
          if (window._safemedAudioCtx.state === 'suspended') window._safemedAudioCtx.resume();
        }
      } catch (e) {}
      if (timerInterval) return;
      document.getElementById('timer-alert-banner').classList.add('hidden');
      updateTimerBadge('timer_running', 'bg-medteal-100 text-medteal-700');

      timerInterval = setInterval(() => {
        if (timerSeconds > 0) {
          timerSeconds--;
          document.getElementById('timer-display').textContent = formatTime(timerSeconds);
        } else {
          pauseTimer();
          playGentleBeep();
          document.getElementById('timer-alert-banner').classList.remove('hidden');
          updateTimerBadge('timer_ready', 'bg-amber-100 text-amber-700');
          showToast(currentLang === 'id' ? 'Waktu pengingat selesai!' : 'Timer finished!');
        }
      }, 1000);
    }

    function pauseTimer() {
      if (timerInterval) {
        clearInterval(timerInterval);
        timerInterval = null;
        if (timerSeconds > 0) {
          updateTimerBadge('timer_paused', 'bg-amber-100 text-amber-700');
        }
      }
    }

    function resetTimer() {
      const defaults = { '30s': 30, '20s': 20, '20m': 1200 };
      setTimerPreset(defaults[timerPresetType], timerPresetType);
    }

    // -------------------------------------------------------------------------
    // 5. FITUR 3: JOB SAFETY ANALYSIS (JSA) SIMULATION BY UKRM UNIT
    // -------------------------------------------------------------------------
    let activeJsaUnit = 'tpprj';
    const jsaCheckedState = {
      tpprj: [true, false, false, false],
      filling: [true, false, false, false],
      coding: [true, false, false, false],
      retensi: [false, false, false, false]
    };

    const jsaDatabase = {
      tpprj: {
        titleId: 'Unit Pendaftaran & TPPRJ (Front Office)',
        titleEn: 'Registration & Admission Unit (Front Office)',
        sbarUnitValue: 'Pendaftaran Rawat Jalan / IGD',
        riskBadgeId: 'Tingkat Risiko: Sedang',
        riskBadgeEn: 'Risk Level: Moderate',
        riskBadgeClass: 'bg-amber-50 text-amber-700 border-amber-200',
        steps: [
          {
            stepId: '1. Verifikasi identitas & registrasi pasien di loket',
            stepEn: '1. Patient identity verification & registration at counter',
            hazardId: 'Postur leher menunduk berulang menatap layar & dokumen, serta kelelahan vokal/stres kerja saat antrean padat.',
            hazardEn: 'Repetitive neck flexion looking between screen & documents, plus vocal fatigue/work stress during peak queues.',
            risk: 'medium',
            controlId: `Sejajarkan monitor dengan tinggi mata (jarak ERGONOMICSTANDARDS.monitorDistance.label),gunakanmikrofonloket/penyekatakrilik,danrotasipetugasberkala.`,controlEn:`Alignmonitortoeyelevel({ERGONOMIC_STANDARDS.monitorDistance.label} distance), use counter intercom/acrylic barrier, and rotate counter staff periodically.`
          },
          {
            stepId: '2. Pencetakan gelang identitas, SEP & berkas tracer',
            stepEn: '2. Printing patient wristbands, insurance forms & tracer slips',
            hazardId: 'Gerakan meraih printer berulang (overreaching) dan risiko tergores tepi kertas cetak.',
            hazardEn: 'Repetitive overreaching toward printers and minor paper cuts from thermal/form edges.',
            risk: 'low',
            controlId: 'Letakkan printer dalam zona jangkauan lengan primer dan rapikan kabel daya di bawah meja.',
            controlEn: 'Place printers within primary arm reach and secure power cords beneath the desk.'
          },
          {
            stepId: '3. Pelayanan pendaftaran pasien IGD / infeksius',
            stepEn: '3. Emergency / infectious patient admission handling',
            hazardId: 'Paparan droplet/aerosol penyakit menular dari pasien atau pengantar di area pendaftaran IGD.',
            hazardEn: 'Exposure to infectious droplets/aerosols from patients or families at ER registration desks.',
            risk: 'high',
            controlId: 'Gunakan masker medis/N95, penyekat akrilik loket, hand sanitizer berbasis alkohol, dan kebersihan tangan.',
            controlEn: 'Use surgical/N95 mask, acrylic counter barrier, alcohol hand rub, and routine hand hygiene.'
          }
        ],
        checklist: [
          { id: 'Masker medis / N95 tersedia di loket pendaftaran', en: 'Surgical / N95 masks available at registration desk' },
          { id: `Tinggi monitor sejajar pandangan mata & jarak ${ERGONOMIC_STANDARDS.monitorDistance.label}`, en: `Monitor top aligned with eye level at ${ERGONOMIC_STANDARDS.monitorDistance.label} distance` },
          { id: 'Printer & barcode scanner dalam jangkauan tangan', en: 'Printer & barcode scanner within easy arm reach' },
          { id: 'Hand sanitizer & pembatas akrilik loket berfungsi baik', en: 'Hand sanitizer & counter acrylic barrier in place' }
        ]
      },
      filling: {
        titleId: 'Unit Filling & Penyimpanan Berkas Rekam Medis',
        titleEn: 'Medical Record Filing & Storage Unit',
        sbarUnitValue: 'Penyimpanan & Retensi (Filing)',
        riskBadgeId: 'Tingkat Risiko: Tinggi',
        riskBadgeEn: 'Risk Level: High',
        riskBadgeClass: 'bg-rose-50 text-rose-700 border-rose-200',
        steps: [
          {
            stepId: '1. Menggeser rak penyimpanan mekanik (Roll O\'Pack)',
            stepEn: '1. Moving mechanical mobile shelving (Roll O\'Pack)',
            hazardId: 'Risiko jari atau tubuh terjepit di antara lorong rak bergerak apabila rekan kerja memutar tuas bersamaan.',
            hazardEn: 'Risk of pinched fingers or body entrapment between mobile racks if another staff turns the crank simultaneously.',
            risk: 'high',
            controlId: 'Kunci pengaman mekanik (safety lock) wajib diaktifkan sebelum masuk lorong rak dan pastikan lorong kosong.',
            controlEn: 'Engage mechanical safety lock before entering rack aisles and visually confirm aisle is clear.'
          },
          {
            stepId: '2. Pengambilan & pengembalian berkas di rak atas/bawah',
            stepEn: '2. Retrieving & re-filing charts on high/low shelves',
            hazardId: 'Keluhan punggung bawah akibat membungkuk atau cedera bahu/terjatuh saat menjangkau rak tinggi.',
            hazardEn: 'Lower back discomfort from bending or shoulder strain/falls when reaching top shelves.',
            risk: 'high',
            controlId: 'Gunakan tangga pijakan anti-slip (step stool) untuk rak atas dan tekuk lutut (posisi jongkok aman) untuk rak bawah.',
            controlEn: 'Use an anti-slip step stool for top shelves and bend knees (safe squat) for bottom shelves.'
          },
          {
            stepId: '3. Penanganan tumpukan map rekam medis lama',
            stepEn: '3. Handling stacks of older physical medical record folders',
            hazardId: 'Terhirup debu kertas/tungau arsip (gangguan pernapasan/alergi) dan jari tergores tepi map/klip logam.',
            hazardEn: 'Inhalation of paper dust/mites (respiratory irritation) and finger cuts from sharp folder edges or metal fasteners.',
            risk: 'medium',
            controlId: 'Gunakan masker medis, sarung tangan pelindung, dan pastikan ventilasi/exhaust fan ruang filling menyala.',
            controlEn: 'Wear medical masks, protective gloves, and keep filing room exhaust ventilation active.'
          }
        ],
        checklist: [
          { id: 'Pengunci pengaman (safety lock) Roll O\'Pack berfungsi', en: 'Roll O\'Pack mechanical safety locks functional' },
          { id: 'Tangga pijakan anti-slip (step stool) tersedia di lorong rak', en: 'Anti-slip step stool available in shelving aisles' },
          { id: 'Petugas menggunakan masker & sarung tangan saat ambil berkas', en: 'Staff wearing masks & gloves during chart handling' },
          { id: 'Ventilasi / exhaust fan & pencahayaan lorong rak optimal', en: 'Aisle exhaust ventilation & lighting optimal' }
        ]
      },
      coding: {
        titleId: 'Unit Coding, Indexing & Assembling RME',
        titleEn: 'Clinical Coding, Indexing & EMR Assembling Unit',
        sbarUnitValue: 'Koding & Klaim JKN (Casemix)',
        riskBadgeId: 'Tingkat Risiko: Sedang',
        riskBadgeEn: 'Risk Level: Moderate',
        riskBadgeClass: 'bg-amber-50 text-amber-700 border-amber-200',
        steps: [
          {
            stepId: '1. Telaah resume medis & penetapan kode ICD-10 / ICD-9-CM',
            stepEn: '1. Reviewing discharge summaries & assigning ICD-10 / ICD-9-CM',
            hazardId: 'Kelelahan mata dan sakit kepala akibat menatap layar RME berjam-jam tanpa jeda visual.',
            hazardEn: 'Eye strain and tension headaches from prolonged EMR screen focus without visual breaks.',
            risk: 'medium',
            controlId: `Atur jarak monitor ${ERGONOMIC_STANDARDS.monitorDistance.label}, terapkan aturan 20-20-20 setiap ${ERGONOMIC_STANDARDS.eyeBreakRule.workMinutes} menit, dan hindari silau di layar.`,
            controlEn: `Set monitor distance to ${ERGONOMIC_STANDARDS.monitorDistance.label}, apply the 20-20-20 rule every ${ERGONOMIC_STANDARDS.eyeBreakRule.workMinutes} minutes, and prevent screen glare.`
          },
          {
            stepId: '2. Input data klaim & mengetik intensif',
            stepEn: '2. Entering claim data & intensive keyboard/mouse use',
            hazardId: 'Ketegangan pergelangan tangan dan kekakuan otot bahu/punggung akibat posisi duduk statis.',
            hazardEn: 'Wrist strain and shoulder/back stiffness from prolonged static sitting posture.',
            risk: 'medium',
            controlId: `Jaga pergelangan tangan lurus, sudut siku ${ERGONOMIC_STANDARDS.elbowAngle.label}, gunakan sandaran lumbal, dan lakukan peregangan tiap ${ERGONOMIC_STANDARDS.sittingBreakInterval.minutes} menit.`,
            controlEn: `Maintain straight wrists, ${ERGONOMIC_STANDARDS.elbowAngle.label} elbow angle, use lumbar support, and stretch every ${ERGONOMIC_STANDARDS.sittingBreakInterval.minutes} minutes.`
          },
          {
            stepId: '3. Assembling / perakitan dokumen fisik penunjang',
            stepEn: '3. Assembling physical supporting medical documents',
            hazardId: 'Tertusuk isi staples / klip kertas dan postur bahu membungkuk saat menyusun berkas di meja.',
            hazardEn: 'Puncture wounds from staples/paper clips and hunched shoulder posture while sorting papers.',
            risk: 'low',
            controlId: 'Gunakan pembuka staples (staple remover), rapikan meja kerja, dan pastikan pencahayaan meja memadai.',
            controlEn: 'Use a staple remover, keep desk clutter-free, and maintain adequate task lighting.'
          }
        ],
        checklist: [
          { id: 'Kursi memiliki sandaran punggung bawah (lumbar support)', en: 'Chair equipped with proper lower-back lumbar support' },
          { id: `Tinggi meja & keyboard sejajar siku (sudut lengan ERGONOMICSTANDARDS.elbowAngle.label)`,en:`Desk&keyboardheightalignedwithelbows({ERGONOMIC_STANDARDS.elbowAngle.label})` },
          { id: `Jarak monitor ${ERGONOMIC_STANDARDS.monitorDistance.label} & jeda aturan 20-20-20 diterapkan`, en: `Monitor distance ${ERGONOMIC_STANDARDS.monitorDistance.label} & 20-20-20 rule applied` },
          { id: 'Kabel CPU & monitor terikat rapi di bawah meja kerja', en: 'CPU & monitor cables neatly bundled under desk' }
        ]
      },
      retensi: {
        titleId: 'Unit Retensi, Alih Media & Pemusnahan Arsip',
        titleEn: 'Archive Retention, Digitization & Destruction Unit',
        sbarUnitValue: 'Penyimpanan & Retensi (Filing)',
        riskBadgeId: 'Tingkat Risiko: Tinggi',
        riskBadgeEn: 'Risk Level: High',
        riskBadgeClass: 'bg-rose-50 text-rose-700 border-rose-200',
        steps: [
          {
            stepId: '1. Pemilahan berkas rekam medis inaktif',
            stepEn: '1. Sorting inactive medical record charts',
            hazardId: 'Paparan debu tebal, spora jamur arsip lembab, dan beban angkat boks arsip yang memicu cedera punggung.',
            hazardEn: 'Heavy dust exposure, damp archive mold spores, and lifting heavy archive boxes causing back strain.',
            risk: 'high',
            controlId: 'Gunakan masker N95/KN95, sarung tangan nitril, serta troli dorong saat memindahkan boks arsip berat.',
            controlEn: 'Wear N95/KN95 mask, nitrile gloves, and use wheeled carts when transporting heavy archive boxes.'
          },
          {
            stepId: '2. Pemindaian dokumen (scanning) untuk alih media digital',
            stepEn: '2. Document scanning for digital preservation',
            hazardId: 'Gerakan berulang memasukkan lembar kertas ke feeder scanner dan kelelahan berdiri/duduk lama.',
            hazardEn: 'Repetitive motion feeding sheets into high-speed scanners and prolonged standing/sitting fatigue.',
            risk: 'medium',
            controlId: 'Atur tinggi meja scanner sejajar siku dan lakukan peregangan pergelangan tangan secara berkala.',
            controlEn: 'Position scanner table at elbow height and stretch wrists/fingers periodically.'
          },
          {
            stepId: '3. Pencacahan kertas (paper shredder) pemusnahan arsip',
            stepEn: '3. Paper shredding for authorized record destruction',
            hazardId: 'Risiko jari/pakaian/tanda pengenal (lanyard) tertarik masuk ke mata pisau mesin pencacah kertas.',
            hazardEn: 'Risk of fingers, loose clothing, or ID lanyards getting pulled into paper shredder blades.',
            risk: 'high',
            controlId: 'Lepas lanyard/aksesoris menjuntai, dilarang memasukkan tangan ke mulut mesin, dan cabut listrik saat macet.',
            controlEn: 'Remove hanging lanyards/accessories, keep hands away from feed slot, and unplug power before clearing jams.'
          }
        ],
        checklist: [
          { id: 'Masker N95/KN95 & sarung tangan nitril dipakai petugas', en: 'N95/KN95 masks & nitrile gloves worn by staff' },
          { id: 'Troli pengangkut boks arsip tersedia (tidak angkat manual berat)', en: 'Archive box trolley available (no heavy manual lifting)' },
          { id: 'Lanyard/ID card dilepas atau dimasukkan baju saat pakai shredder', en: 'Lanyards/ID badges tucked in before operating shredder' },
          { id: 'APAR & jalur evakuasi ruang arsip bebas hambatan', en: 'Fire extinguisher (APAR) & evacuation path unobstructed' }
        ]
      }
    };

    function selectJsaUnit(unitKey) {
      activeJsaUnit = unitKey;
      document.querySelectorAll('.jsa-unit-btn').forEach(btn => {
        btn.className = 'jsa-unit-btn text-left p-4 rounded-2xl border border-slate-200 bg-white hover:border-medblue-300 transition cursor-pointer';
        const numBadge = btn.querySelector('span:first-child');
        if (numBadge) {
          numBadge.className = 'w-8 h-8 rounded-xl bg-slate-100 text-slate-700 font-extrabold text-xs flex items-center justify-center';
        }
      });

      const activeBtn = document.getElementById(`jsa-tab-${unitKey}`);
      if (activeBtn) {
        activeBtn.className = 'jsa-unit-btn text-left p-4 rounded-2xl border-2 border-medblue-700 bg-medblue-50/50 transition cursor-pointer';
        const numBadge = activeBtn.querySelector('span:first-child');
        if (numBadge) {
          numBadge.className = 'w-8 h-8 rounded-xl bg-medblue-700 text-white font-extrabold text-xs flex items-center justify-center';
        }
      }

      renderJsaUnit(unitKey);
    }

    function renderJsaUnit(unitKey) {
      const data = jsaDatabase[unitKey];
      document.getElementById('jsa-active-title').textContent = currentLang === 'id' ? data.titleId : data.titleEn;

      const domBadge = document.getElementById('jsa-dominant-risk');
      domBadge.textContent = currentLang === 'id' ? data.riskBadgeId : data.riskBadgeEn;
      domBadge.className = `self-start sm:self-center px-3 py-1 rounded-xl text-xs font-extrabold border ${data.riskBadgeClass}`;

      const stepsContainer = document.getElementById('jsa-steps-container');
      stepsContainer.innerHTML = '';

      const riskTagMap = {
        high: {
          label: currentLang === 'id' ? 'Risiko Tinggi' : 'High Risk',
          cls: 'bg-rose-50 text-rose-700 border-rose-200'
        },
        medium: {
          label: currentLang === 'id' ? 'Risiko Sedang' : 'Moderate Risk',
          cls: 'bg-amber-50 text-amber-700 border-amber-200'
        },
        low: {
          label: currentLang === 'id' ? 'Risiko Rendah' : 'Low Risk',
          cls: 'bg-medteal-50 text-medteal-700 border-medteal-200'
        }
      };

      data.steps.forEach(item => {
        const rInfo = riskTagMap[item.risk];
        const card = document.createElement('div');
        card.className = 'p-4 rounded-xl bg-slate-50 border border-slate-200 space-y-2.5';
        card.innerHTML = `
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
            <h4 class="text-sm font-extrabold text-slate-900">${currentLang === 'id' ? item.stepId : item.stepEn}</h4>
            <span class="self-start sm:self-center shrink-0 px-2.5 py-0.5 rounded-lg text-[11px] font-extrabold border rInfo.cls">{rInfo.label}</span>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-2.5 text-xs">
            <div class="p-2.5 rounded-lg bg-white border border-rose-100 text-slate-700">
              <span class="block font-bold text-rose-700 mb-0.5">${currentLang === 'id' ? 'Potensi Bahaya K3 & Ergonomi:' : 'OHS & Ergonomic Hazard:'}</span>
              currentLang==='id'?item.hazardId:item.hazardEn</div><divclass="p-2.5rounded-lgbg-whiteborderborder-medteal-100text-slate-700"><spanclass="blockfont-boldtext-medteal-700mb-0.5">{currentLang === 'id' ? 'Tindakan Pengendalian & APD:' : 'Control Measures & PPE:'}</span>
              ${currentLang === 'id' ? item.controlId : item.controlEn}
            </div>
          </div>
        `;
        stepsContainer.appendChild(card);
      });

      renderJsaChecklist(unitKey);
    }

    function renderJsaChecklist(unitKey) {
      const data = jsaDatabase[unitKey];
      const container = document.getElementById('jsa-checklist-container');
      container.innerHTML = '';

      data.checklist.forEach((chk, idx) => {
        const isChecked = jsaCheckedState[unitKey][idx];
        const label = document.createElement('label');
        label.className = `flex items-start gap-2.5 p-2.5 rounded-xl border text-xs font-medium cursor-pointer transition ${
          isChecked
            ? 'bg-medteal-50/70 border-medteal-200 text-slate-900'
            : 'bg-slate-50 border-slate-200 text-slate-700 hover:bg-slate-100/70'
        }`;
        label.innerHTML = `
          <input type="checkbox" isChecked?'checked':''onchange="toggleJsaCheck('{unitKey}', idx)"class="mt-0.5w-4h-4roundedaccent-medteal-600cursor-pointershrink-0"/><span>{currentLang === 'id' ? chk.id : chk.en}</span>
        `;
        container.appendChild(label);
      });

      updateJsaReadinessUI(unitKey);
    }

    function toggleJsaCheck(unitKey, idx) {
      jsaCheckedState[unitKey][idx] = !jsaCheckedState[unitKey][idx];
      renderJsaChecklist(unitKey);
    }

    function updateJsaReadinessUI(unitKey) {
      const checks = jsaCheckedState[unitKey];
      const total = checks.length;
      const done = checks.filter(Boolean).length;
      const pct = Math.round((done / total) * 100);

      document.getElementById('jsa-readiness-pct').textContent = `pct%`;constbar=document.getElementById('jsa-readiness-bar');bar.style.width=`{pct}%`;

      const statusBox = document.getElementById('jsa-status-box');
      if (pct === 100) {
        bar.className = 'h-full bg-medteal-500 rounded-full transition-all duration-300';
        statusBox.className = 'p-3.5 rounded-xl bg-medteal-50/80 border border-medteal-200 text-xs text-medteal-900 font-medium leading-relaxed';
        statusBox.textContent = currentLang === 'id'
          ? 'Kesiapan SOP & APD Lengkap (100%): Kontrol keselamatan yang dipilih pada sub-unit ini telah terpenuhi.'
          : 'Complete SOP & PPE Readiness (100%): Selected safety controls in this sub-unit are fulfilled.';
      } else if (pct >= 50) {
        bar.className = 'h-full bg-amber-500 rounded-full transition-all duration-300';
        statusBox.className = 'p-3.5 rounded-xl bg-amber-50/80 border border-amber-200 text-xs text-amber-900 font-medium leading-relaxed';
        statusBox.textContent = currentLang === 'id'
          ? `Kesiapan Sebagian (${pct}%): Masih ada total-donekontrolAPD/SOPyangbelumterpenuhi.LengkapiataulaporkankeTimK3.`:`PartialReadiness({pct}%): ${total - done} PPE/SOP control(s) still missing. Complete or escalate to the OHS Team.`;
      } else {
        bar.className = 'h-full bg-rose-500 rounded-full transition-all duration-300';
        statusBox.className = 'p-3.5 rounded-xl bg-rose-50/80 border border-rose-200 text-xs text-rose-900 font-medium leading-relaxed';
        statusBox.textContent = currentLang === 'id'
          ? `Kesiapan Rendah (${pct}%): Potensi bahaya belum terkendali optimal. Segera laporkan kekurangan sarana K3 melalui form SBAR di bawah.`
          : `Low Readiness (${pct}%): Workplace hazards are not yet optimally controlled. Escalate missing controls via the SBAR form below.`;
      }
    }

    function sendJsaToSbar() {
      const data = jsaDatabase[activeJsaUnit];
      const checks = jsaCheckedState[activeJsaUnit];
      const missingItems = data.checklist
        .filter((_, idx) => !checks[idx])
        .map(item => (currentLang === 'id' ? item.id : item.en));

      document.getElementById('sbar-unit').value = data.sbarUnitValue;

      if (currentLang === 'id') {
        document.getElementById('sbar-s').value = `Ditemukan potensi bahaya K3 & ergonomi pada ${data.titleId} berdasarkan lembar evaluasi JSA SafeMed.`;
        document.getElementById('sbar-b').value = `Tahapan kerja utama: data.steps.map(s=>s.stepId).join(';').`;document.getElementById('sbar-a').value=`{data.riskBadgeId}. Kontrol SOP/APD yang belum terpenuhi: ${
          missingItems.length > 0 ? missingItems.join('; ') : 'Seluruh kontrol dasar tercentang, perlu pemantauan berkala.'
        }`;
        document.getElementById('sbar-r').value = missingItems.length > 0
          ? `Mohon pemenuhan sarana K3/APD berikut pada ${data.titleId}: ${missingItems.join(', ')}.`
          : `Pertahankan kepatuhan SOP & jadwal rotasi kerja di ${data.titleId}.`;
      } else {
        document.getElementById('sbar-s').value = `Identified OHS & ergonomic hazards in ${data.titleEn} based on the SafeMed JSA worksheet.`;
        document.getElementById('sbar-b').value = `Key workflow steps: data.steps.map(s=>s.stepEn).join(';').`;document.getElementById('sbar-a').value=`{data.riskBadgeEn}. Unmet SOP/PPE controls: ${
          missingItems.length > 0 ? missingItems.join('; ') : 'All basic controls checked; routine monitoring recommended.'
        }`;
        document.getElementById('sbar-r').value = missingItems.length > 0
          ? `Requesting provision of missing OHS/PPE controls in ${data.titleEn}: ${missingItems.join(', ')}.`
          : `Maintain SOP compliance and staff rotation schedule in ${data.titleEn}.`;
      }

      generateSbarSummary();
      document.getElementById('fitur-sbar').scrollIntoView({ behavior: 'smooth' });
      showToast(currentLang === 'id' ? 'Temuan JSA berhasil dikirim ke formulir SBAR!' : 'JSA findings transferred to SBAR form!');
    }

    // -------------------------------------------------------------------------
    // 6. FITUR 4: SBAR OCCUPATIONAL HEALTH REPORTING SIMULATION
    // -------------------------------------------------------------------------
    function fillSampleSbar() {
      if (currentLang === 'id') {
        document.getElementById('sbar-reporter').value = 'A.R. (Inisial Petugas PMIK)';
        document.getElementById('sbar-unit').value = 'Koding & Klaim JKN (Casemix)';
        document.getElementById('sbar-s').value = 'Mengalami rasa pegal pada punggung bawah (skala 5/10) dan mata cepat lelah sejak 3 hari terakhir saat bertugas di meja koding RME.';
        document.getElementById('sbar-b').value = 'Bekerja di depan komputer ±7 jam/shift. Kursi kerja saat ini belum memiliki penyangga lumbal dan posisi monitor berada di bawah tinggi mata.';
        document.getElementById('sbar-a').value = 'Skor Skrining Awal SafeMed: 4/9 poin risiko (Risiko Sedang). Dugaan awal keluhan: ketidaknyamanan punggung bawah dan kelelahan mata akibat posisi duduk statis.';
        document.getElementById('sbar-r').value = `Mohon penyediaan bantal penyangga lumbal, penyesuaian tinggi monitor (jarak ${ERGONOMIC_STANDARDS.monitorDistance.label}), serta jadwal jeda peregangan setiap ${ERGONOMIC_STANDARDS.sittingBreakInterval.minutes} menit.`;
      } else {
        document.getElementById('sbar-reporter').value = 'A.R. (PMIK Staff Initials)';
        document.getElementById('sbar-unit').value = 'Koding & Klaim JKN (Casemix)';
        document.getElementById('sbar-s').value = 'Experiencing lower back discomfort (scale 5/10) and visual fatigue over the past 3 shifts at the EMR coding workstation.';
        document.getElementById('sbar-b').value = 'Working in front of a computer for ~7 hours/shift. Current chair lacks lumbar support and the monitor top sits below eye level.';
        document.getElementById('sbar-a').value = 'SafeMed Initial Screening Score: 4/9 risk points (Moderate Risk). Initial suspected complaint: lower back strain and eye fatigue from prolonged static sitting.';
        document.getElementById('sbar-r').value = `Requesting ergonomic lumbar cushion, monitor height adjustment (${ERGONOMIC_STANDARDS.monitorDistance.label} distance), and scheduled stretching breaks every ${ERGONOMIC_STANDARDS.sittingBreakInterval.minutes} minutes.`;
      }
      generateSbarSummary();
      showToast(currentLang === 'id' ? 'Contoh kasus demo SBAR berhasil diisi!' : 'Sample SBAR demo case loaded!');
    }

    function generateSbarSummary() {
      const reporter = document.getElementById('sbar-reporter').value.trim() || (currentLang === 'id' ? '(Anonim / Tidak diisi)' : '(Anonymous / Not provided)');
      const unit = document.getElementById('sbar-unit').value;
      const s = document.getElementById('sbar-s').value.trim() || '-';
      const b = document.getElementById('sbar-b').value.trim() || '-';
      const a = document.getElementById('sbar-a').value.trim() || '-';
      const r = document.getElementById('sbar-r').value.trim() || '-';

      const now = new Date();
      const timestamp = now.toLocaleString(currentLang === 'id' ? 'id-ID' : 'en-US', {
        dateStyle: 'medium',
        timeStyle: 'short'
      });

      const reportText = currentLang === 'id'
        ? `========================================
LAPORAN KELUHAN K3 & ERGONOMI PMIK (SBAR)
Sumber Format: ${ERGONOMIC_STANDARDS.sbarStandard.sumber}
========================================
Waktu Laporan  : ${timestamp}
Pelapor        : ${reporter}
Sub-Bidang PMIK: ${unit}

[S] SITUATION (Situasi / Keluhan Utama):
${s}

[B] BACKGROUND (Latar Belakang Kerja):
${b}

[A] ASSESSMENT (Dugaan Awal Keluhan - Opsional):
${a}
(Catatan: Ini bukan diagnosis. Penetapan diagnosis dan kode ICD-10 dilakukan oleh tenaga medis yang berwenang.)

[R] RECOMMENDATION (Rekomendasi Tindakan):
${r}
========================================`
        : `========================================
PMIK OHS & ERGONOMIC COMPLAINT REPORT (SBAR)
Format Source: ${ERGONOMIC_STANDARDS.sbarStandard.sumber}
========================================
Timestamp      : ${timestamp}
Reporter       : ${reporter}
PMIK Sub-Unit  : ${unit}

[S] SITUATION (Current Primary Complaint):
${s}

[B] BACKGROUND (Work Context & History):
${b}

[A] ASSESSMENT (Initial Suspected Complaint - Optional):
${a}
(Note: This is not a diagnosis. Formal diagnosis and ICD-10 coding are performed only by authorized medical personnel.)

[R] RECOMMENDATION (Proposed Action):
${r}
========================================`;

      document.getElementById('sbar-output-text').textContent = reportText;
    }

    function clearSbarForm() {
      document.getElementById('sbar-form').reset();
      document.getElementById('sbar-output-text').textContent = currentLang === 'id'
        ? 'Silakan isi formulir SBAR di samping atau klik "Isi Contoh Kasus Demo", lalu tekan tombol "Buat Ringkasan Laporan".'
        : 'Please fill out the SBAR form on the left or click "Load Demo Case", then press "Generate Report Summary".';
    }

    function copySbarReport() {
      const text = document.getElementById('sbar-output-text').textContent;
      const tempTextarea = document.createElement('textarea');
      tempTextarea.value = text;
      tempTextarea.style.position = 'fixed';
      tempTextarea.style.opacity = '0';
      document.body.appendChild(tempTextarea);
      tempTextarea.select();
      try {
        document.execCommand('copy');
        showToast(currentLang === 'id' ? 'Ringkasan laporan SBAR berhasil disalin!' : 'SBAR report summary copied to clipboard!');
      } catch (err) {
        showToast(currentLang === 'id' ? 'Gagal menyalin laporan.' : 'Failed to copy report.');
      }
      document.body.removeChild(tempTextarea);
    }

    // -------------------------------------------------------------------------
    // 7. INITIALIZE ON PAGE LOAD
    // -------------------------------------------------------------------------
    window.addEventListener('DOMContentLoaded', () => {
      renderErgoQuestions();
      renderScoringCutoffLegend();
      updateErgonomicsCalc();
      setTimerPreset(30, '30s');
      switchStretchTab('eye');
      selectJsaUnit('tpprj');
      renderReferencesModalList();
    });
  </script>
</body>
</html>

