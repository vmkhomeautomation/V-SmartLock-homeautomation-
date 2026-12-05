```html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>V-SmartLock Home Automation Services | Smart Security for Smarter Living</title>
  <meta name="description" content="Premier provider of advanced security solutions, hotel locking systems, residential smart locks, and full-home automation in the Philippines." />
  
  <!-- Google Fonts: Plus Jakarta Sans & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
  
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Plus Jakarta Sans', 'sans-serif'],
          },
          colors: {
            brand: {
              navy: '#0F172A',
              slate: '#1E293B',
              cyan: '#06B6D4',
              teal: '#0891B2',
              indigo: '#4F46E5',
              violet: '#6366F1',
            }
          },
          boxShadow: {
            'soft': '0 10px 40px -10px rgba(15, 23, 42, 0.08)',
            'glow': '0 0 30px rgba(6, 182, 212, 0.25)',
          }
        }
      }
    }
  </script>

  <style>
    /* Custom subtle architectural grid & gradient accents */
    .bg-hero-grid {
      background-image: radial-gradient(rgba(6, 182, 212, 0.14) 1px, transparent 1px);
      background-size: 28px 28px;
    }
    .brand-gradient-text {
      background: linear-gradient(135deg, #06B6D4 0%, #4F46E5 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .brand-banner-diagonal {
      clip-path: polygon(0 0, 100% 0, 100% 82%, 0 100%);
    }
    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }
    .animate-float {
      animation: floatSlow 5s ease-in-out infinite;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased selection:bg-cyan-500 selection:text-white overflow-x-hidden">

  <!-- Reusable SVG Definition for Official V-SmartLock Logo (1000043742.jpg) -->
  <svg class="hidden" aria-hidden="true">
    <defs>
      <linearGradient id="officialVGrad" x1="25" y1="50" x2="175" y2="175" gradientUnits="userSpaceOnUse">
        <stop offset="0%" stop-color="#00E5FF"/>
        <stop offset="45%" stop-color="#3B82F6"/>
        <stop offset="100%" stop-color="#8B1FE8"/>
      </linearGradient>
      <linearGradient id="officialDashGrad" x1="115" y1="30" x2="180" y2="105" gradientUnits="userSpaceOnUse">
        <stop offset="0%" stop-color="#3B82F6"/>
        <stop offset="100%" stop-color="#9333EA"/>
      </linearGradient>
      <symbol id="vsmartlock-official-logo" viewBox="0 0 210 195">
        <!-- Left Cyan-to-Blue Arm of V -->
        <polygon points="28,54 63,54 100,176 82,176" fill="url(#officialVGrad)"/>
        <!-- Right Blue-to-Purple Arm of V -->
        <polygon points="100,176 82,176 132,68 156,68" fill="url(#officialVGrad)"/>
        <!-- Upper-Right Disintegrating Pixel/Dash Accents -->
        <g fill="url(#officialDashGrad)">
          <rect x="122" y="50" width="24" height="5.5" rx="2.75" transform="rotate(-58 122 50)"/>
          <rect x="137" y="42" width="16" height="5.5" rx="2.75" transform="rotate(-58 137 42)"/>
          <rect x="148" y="34" width="10" height="5.5" rx="2.75" transform="rotate(-58 148 34)"/>
          <rect x="132" y="62" width="28" height="5.5" rx="2.75" transform="rotate(-58 132 62)"/>
          <rect x="150" y="48" width="15" height="5.5" rx="2.75" transform="rotate(-58 150 48)"/>
          <rect x="162" y="38" width="9" height="5.5" rx="2.75" transform="rotate(-58 162 38)"/>
          <rect x="143" y="72" width="26" height="5.5" rx="2.75" transform="rotate(-58 143 72)"/>
          <rect x="161" y="56" width="14" height="5.5" rx="2.75" transform="rotate(-58 161 56)"/>
          <rect x="171" y="46" width="8" height="5.5" rx="2.75" transform="rotate(-58 171 46)"/>
        </g>
        <!-- Horizontal White Banner Bar with Purple Border Lines -->
        <rect x="16" y="92" width="174" height="45" rx="4" fill="#FFFFFF" fill-opacity="0.97"/>
        <line x1="18" y1="93.5" x2="188" y2="93.5" stroke="#6366F1" stroke-width="2.2"/>
        <line x1="18" y1="135.5" x2="188" y2="135.5" stroke="#8B1FE8" stroke-width="2.2"/>
        <!-- 'SMART' Serif Wordmark in Royal Purple -->
        <text x="22" y="121" font-family="Georgia, 'Times New Roman', serif" font-weight="900" font-size="27" letter-spacing="0.5" fill="#7E1CE6">SMART</text>
        <!-- Blue House-in-Circle & Wi-Fi Signal Icon -->
        <g transform="translate(142, 97)">
          <!-- Partial Cyan/Blue Ring -->
          <path d="M13 5.5A11 11 0 1 0 23.5 19" fill="none" stroke="#38BDF8" stroke-width="3.2" stroke-linecap="round"/>
          <!-- House Silhouette inside Circle -->
          <path d="M8 16.5L13.5 11.5L19 16.5V22.5H8V16.5Z" fill="#38BDF8"/>
          <!-- Wi-Fi Signal Arcs on Upper Right -->
          <path d="M15.5 7.5A9 9 0 0 1 23 15" fill="none" stroke="#1E293B" stroke-width="2.5" stroke-linecap="round"/>
          <path d="M15.5 2.5A14 14 0 0 1 28 15" fill="none" stroke="#1E293B" stroke-width="2.5" stroke-linecap="round"/>
        </g>
        <!-- 'Home Automation Technology' Subtitle -->
        <text x="22" y="132" font-family="'Plus Jakarta Sans', Inter, sans-serif" font-weight="800" font-size="9.3" letter-spacing="0.25" fill="#0F172A">Home Automation Technology</text>
      </symbol>
    </defs>
  </svg>

  <!-- =========================================================
       TOP CONTACT & ACCREDITATION UTILITY BAR
  ========================================================== -->
  <div class="bg-slate-950 text-slate-300 border-b border-slate-800/80 text-xs">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-2 flex flex-wrap items-center justify-between gap-2">
      <div class="flex flex-wrap items-center gap-x-5 gap-y-1">
        <span class="inline-flex items-center gap-1.5 text-cyan-400 font-semibold">
          <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
          DTI Reg. No. 7358381 • BIR Form 2303
        </span>
        <a href="mailto:vmk.homeautomation@gmail.com" class="hidden md:inline-flex items-center gap-1.5 hover:text-cyan-300 transition-colors">
          <svg class="w-3.5 h-3.5 text-cyan-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
          </svg>
          <span>vmk.homeautomation@gmail.com</span>
        </a>
      </div>
      <div class="flex items-center gap-3 sm:gap-4">
        <a href="tel:09764827830" class="inline-flex items-center gap-1 font-medium text-white hover:text-cyan-300 transition-colors">
          <svg class="w-3.5 h-3.5 text-cyan-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
          </svg>
          <span>09764827830</span>
        </a>
        <span class="text-slate-600">/</span>
        <a href="tel:09685919616" class="inline-flex items-center gap-1 font-medium text-white hover:text-cyan-300 transition-colors">
          <span>09685919616</span>
        </a>
      </div>
    </div>
  </div>

  <!-- =========================================================
       1. STICKY GLASSMORPHIC NAVIGATION BAR
  ========================================================== -->
  <header class="sticky top-0 z-50 w-full bg-white/95 backdrop-blur-md border-b border-slate-200/80 transition-all shadow-xs">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-20">
        
        <!-- Official Company Logo (1000043742.jpg) -->
        <a href="#" class="flex items-center gap-3 group focus:outline-none">
          <div class="relative w-14 h-13 flex items-center justify-center rounded-xl bg-white border border-slate-200/90 p-1 shadow-sm group-hover:shadow-md group-hover:border-cyan-400/60 transition-all">
            <svg class="w-full h-full" aria-label="V-SmartLock Official Logo">
              <use href="#vsmartlock-official-logo"></use>
            </svg>
          </div>
          <div class="flex flex-col">
            <span class="font-display font-extrabold text-lg sm:text-xl tracking-tight text-slate-900 leading-none">
              V-Smart<span class="text-cyan-600">Lock</span>
            </span>
            <span class="text-[10px] sm:text-[11px] font-semibold uppercase tracking-widest text-slate-500 mt-1">
              Home Automation Services
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden lg:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-cyan-600 transition-colors">About</a>
          <a href="#services" class="hover:text-cyan-600 transition-colors">Services</a>
          <a href="#why-us" class="hover:text-cyan-600 transition-colors">Why Us</a>
          <a href="#accreditation" class="hover:text-cyan-600 transition-colors">Accreditation</a>
          <a href="#clients" class="hover:text-cyan-600 transition-colors">Clients</a>
          <a href="#contact" class="hover:text-cyan-600 transition-colors">Contact</a>
        </nav>

        <!-- Desktop CTA & Mobile Menu Button -->
        <div class="flex items-center gap-3">
          <a href="#contact" class="hidden sm:inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-gradient-to-r from-cyan-500 to-indigo-600 text-white font-semibold text-sm shadow-md hover:shadow-lg hover:brightness-105 active:scale-[0.99] transition-all">
            <span>Get a Quote</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6" />
            </svg>
          </a>

          <!-- Mobile Hamburger Toggle -->
          <button id="mobileMenuBtn" type="button" aria-label="Toggle Menu" class="lg:hidden p-2.5 rounded-xl border border-slate-200 text-slate-700 hover:bg-slate-100 focus:outline-none">
            <svg id="menuIconOpen" class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
            <svg id="menuIconClose" class="w-6 h-6 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Navigation Drawer -->
    <div id="mobileMenu" class="hidden lg:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-2 shadow-xl">
      <a href="#about" class="mobile-nav-link block px-4 py-3 rounded-xl text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-cyan-600">About Us</a>
      <a href="#services" class="mobile-nav-link block px-4 py-3 rounded-xl text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-cyan-600">Services & Products</a>
      <a href="#why-us" class="mobile-nav-link block px-4 py-3 rounded-xl text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-cyan-600">Why Choose Us</a>
      <a href="#accreditation" class="mobile-nav-link block px-4 py-3 rounded-xl text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-cyan-600">DTI & BIR Accreditation</a>
      <a href="#clients" class="mobile-nav-link block px-4 py-3 rounded-xl text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-cyan-600">Our Clients</a>
      <a href="#contact" class="mobile-nav-link block px-4 py-3 rounded-xl text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-cyan-600">Contact</a>
      <div class="pt-3 mt-2 border-t border-slate-100 px-2 space-y-2">
        <div class="flex flex-wrap gap-2 text-xs font-semibold text-slate-700">
          <a href="tel:09764827830" class="flex-1 text-center py-2.5 px-3 rounded-xl bg-slate-100 hover:bg-cyan-50 text-slate-800">Call 09764827830</a>
          <a href="tel:09685919616" class="flex-1 text-center py-2.5 px-3 rounded-xl bg-slate-100 hover:bg-cyan-50 text-slate-800">Call 09685919616</a>
        </div>
        <a href="mailto:vmk.homeautomation@gmail.com" class="block text-center py-2 px-3 rounded-xl bg-slate-100 text-xs font-medium text-slate-700 truncate">
          vmk.homeautomation@gmail.com
        </a>
        <a href="#contact" class="mobile-nav-link flex items-center justify-center w-full py-3.5 rounded-xl bg-gradient-to-r from-cyan-500 to-indigo-600 text-white font-semibold shadow-md">
          Get a Free Quote
        </a>
      </div>
    </div>
  </header>

  <!-- =========================================================
       2. HERO SECTION
  ========================================================== -->
  <section class="relative overflow-hidden bg-slate-900 text-white pt-14 pb-20 lg:pt-20 lg:pb-28">
    <!-- Subtle Geometric Diagonal Banner Accent Inspired by Company Profile Header -->
    <div class="absolute inset-0 bg-hero-grid opacity-40 pointer-events-none"></div>
    <div class="absolute -top-24 -right-24 w-96 h-96 bg-indigo-600/30 rounded-full blur-3xl pointer-events-none"></div>
    <div class="absolute top-1/2 -left-24 w-80 h-80 bg-cyan-500/20 rounded-full blur-3xl pointer-events-none"></div>

    <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
        
        <!-- Left Content Column -->
        <div class="lg:col-span-7 space-y-6">
          <!-- Official Logo & Tagline Badge -->
          <div class="inline-flex items-center gap-3.5 p-2 pr-5 rounded-2xl bg-white/10 border border-white/15 backdrop-blur-md shadow-lg">
            <div class="w-14 h-12 rounded-xl bg-white p-1 flex items-center justify-center shrink-0 shadow-xs">
              <svg class="w-full h-full" aria-label="V-SmartLock Emblem">
                <use href="#vsmartlock-official-logo"></use>
              </svg>
            </div>
            <div class="flex flex-col">
              <div class="flex items-center gap-2">
                <span class="w-2 h-2 rounded-full bg-cyan-400 animate-pulse"></span>
                <span class="text-xs sm:text-sm font-bold tracking-wide text-cyan-300">
                  Smart Security for Smarter Living
                </span>
              </div>
              <span class="text-[11px] text-slate-300 font-medium">
                V-SmartLock Home Automation Services
              </span>
            </div>
          </div>

          <!-- Main Headline -->
          <h1 class="font-display font-extrabold text-3xl sm:text-5xl lg:text-[3.4rem] leading-[1.12] tracking-tight">
            Securing your world, <br class="hidden sm:inline" />
            <span class="bg-gradient-to-r from-cyan-400 via-sky-300 to-indigo-400 bg-clip-text text-transparent">
              one smart connection at a time.
            </span>
          </h1>

          <!-- Subheadline -->
          <p class="text-slate-300 text-base sm:text-lg leading-relaxed max-w-2xl">
            <strong class="text-white font-semibold">V-SmartLock Home Automation Services</strong> is a premier provider of advanced security solutions and smart home integration. Backed by <strong class="text-cyan-300 font-semibold">12+ years</strong> of leadership and technical mastery, we bridge traditional security with the modern connected lifestyle.
          </p>

          <!-- Action Buttons -->
          <div class="flex flex-col sm:flex-row gap-4 pt-2">
            <a href="#services" class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl bg-gradient-to-r from-cyan-500 to-indigo-600 text-white font-semibold text-base shadow-lg shadow-cyan-500/20 hover:brightness-110 transition-all">
              <span>Explore Solutions</span>
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17 8l4 4m0 0l-4 4m4-4H3" />
              </svg>
            </a>
            <a href="#contact" class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl bg-white/10 hover:bg-white/15 border border-white/20 text-white font-semibold text-base backdrop-blur-sm transition-all">
              <svg class="w-5 h-5 text-cyan-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z" />
              </svg>
              <span>Request Consultation</span>
            </a>
          </div>

          <!-- Founding & Accreditation Micro-note -->
          <div class="pt-2 flex flex-wrap items-center gap-x-6 gap-y-2 text-xs text-slate-400">
            <span class="flex items-center gap-1.5">
              <svg class="w-4 h-4 text-emerald-400" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
              </svg>
              Established April 2020
            </span>
            <span class="flex items-center gap-1.5">
              <svg class="w-4 h-4 text-emerald-400" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
              </svg>
              DTI Registered (Aug 2025) & BIR Compliant
            </span>
          </div>
        </div>

        <!-- Right Interactive Smart Lock & Home Automation UI Preview Card -->
        <div class="lg:col-span-5">
          <div class="relative mx-auto max-w-md bg-slate-800/80 border border-slate-700/80 rounded-3xl p-6 sm:p-7 shadow-2xl backdrop-blur-xl animate-float">
            <!-- Top App Bar -->
            <div class="flex items-center justify-between pb-5 border-b border-slate-700/80">
              <div class="flex items-center gap-3">
                <div class="w-12 h-11 rounded-xl bg-white p-1 flex items-center justify-center shadow">
                  <svg class="w-full h-full" aria-hidden="true">
                    <use href="#vsmartlock-official-logo"></use>
                  </svg>
                </div>
                <div>
                  <p class="text-xs text-slate-400 font-medium">V-SmartLock Cloud OS</p>
                  <p class="text-sm font-bold text-white">Suite 1204 • Main Entrance</p>
                </div>
              </div>
              <span id="lockBadge" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-emerald-500/15 text-emerald-400 border border-emerald-500/30">
                <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
                Secured
              </span>
            </div>

            <!-- Interactive Lock Dial / Toggle -->
            <div class="py-7 flex flex-col items-center text-center">
              <button id="interactiveLockBtn" type="button" aria-label="Toggle Smart Lock Demo" class="group relative w-32 h-32 rounded-full bg-slate-900 border-4 border-cyan-500/40 hover:border-cyan-400 flex flex-col items-center justify-center shadow-glow transition-all focus:outline-none active:scale-95">
                <div id="lockIconWrapper" class="w-14 h-14 rounded-2xl bg-gradient-to-br from-cyan-500 to-indigo-600 flex items-center justify-center text-white shadow-lg transition-transform group-hover:scale-105">
                  <!-- Locked SVG -->
                  <svg id="svgLocked" class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
                  </svg>
                  <!-- Unlocked SVG -->
                  <svg id="svgUnlocked" class="w-7 h-7 hidden" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M8 11V7a4 4 0 118 0m-4 8v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2z" />
                  </svg>
                </div>
                <span id="lockActionHint" class="mt-2 text-[11px] font-semibold tracking-wider uppercase text-cyan-300">
                  Tap to Unlock
                </span>
              </button>
              <p id="lockStatusSub" class="mt-3 text-xs text-slate-400">
                Biometric • RFID Card • Dynamic PIN • Mobile App
              </p>
            </div>

            <!-- Interactive Ecosystem Mini Controls -->
            <div class="grid grid-cols-3 gap-2.5 pt-2">
              <button type="button" onclick="toggleScene(this, 'Lighting')" class="eco-toggle active p-3 rounded-2xl bg-cyan-500/15 border border-cyan-400/40 text-left transition-all">
                <div class="flex items-center justify-between mb-1.5">
                  <svg class="w-4 h-4 text-cyan-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z" />
                  </svg>
                  <span class="status-dot w-2 h-2 rounded-full bg-cyan-400"></span>
                </div>
                <p class="text-xs font-semibold text-white">Lighting</p>
                <p class="status-label text-[10px] text-cyan-300">Auto Scene</p>
              </button>

              <button type="button" onclick="toggleScene(this, 'Climate')" class="eco-toggle active p-3 rounded-2xl bg-indigo-500/15 border border-indigo-400/40 text-left transition-all">
                <div class="flex items-center justify-between mb-1.5">
                  <svg class="w-4 h-4 text-indigo-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v18m0-18l-3 3m3-3l3 3m-3 15l-3-3m3 3l3-3M3 12h18M3 12l3-3m-3 3l3 3m15-3l-3-3m3 3l-3 3" />
                  </svg>
                  <span class="status-dot w-2 h-2 rounded-full bg-indigo-400"></span>
                </div>
                <p class="text-xs font-semibold text-white">Climate</p>
                <p class="status-label text-[10px] text-indigo-300">22°C Eco</p>
              </button>

              <button type="button" onclick="toggleScene(this, 'Sensors')" class="eco-toggle active p-3 rounded-2xl bg-emerald-500/15 border border-emerald-400/40 text-left transition-all">
                <div class="flex items-center justify-between mb-1.5">
                  <svg class="w-4 h-4 text-emerald-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
                  </svg>
                  <span class="status-dot w-2 h-2 rounded-full bg-emerald-400"></span>
                </div>
                <p class="text-xs font-semibold text-white">Sensors</p>
                <p class="status-label text-[10px] text-emerald-300">Armed 24/7</p>
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Key Metrics Strip -->
      <div class="mt-14 pt-10 border-t border-slate-800 grid grid-cols-2 lg:grid-cols-4 gap-6">
        <div class="bg-slate-800/50 border border-slate-700/60 rounded-2xl p-5">
          <p class="font-display font-extrabold text-2xl sm:text-3xl text-cyan-400">12+ Years</p>
          <p class="text-sm font-medium text-slate-300 mt-1">Industry Experience</p>
        </div>
        <div class="bg-slate-800/50 border border-slate-700/60 rounded-2xl p-5">
          <p class="font-display font-extrabold text-2xl sm:text-3xl text-white">Est. 2020</p>
          <p class="text-sm font-medium text-slate-300 mt-1">DTI & BIR Registered</p>
        </div>
        <div class="bg-slate-800/50 border border-slate-700/60 rounded-2xl p-5">
          <p class="font-display font-extrabold text-2xl sm:text-3xl text-indigo-400">24/7</p>
          <p class="text-sm font-medium text-slate-300 mt-1">Technical Support</p>
        </div>
        <div class="bg-slate-800/50 border border-slate-700/60 rounded-2xl p-5">
          <p class="font-display font-extrabold text-2xl sm:text-3xl text-emerald-400">Nationwide</p>
          <p class="text-sm font-medium text-slate-300 mt-1">Client Reach Across PH</p>
        </div>
      </div>
    </div>
  </section>

  <!-- =========================================================
       3. ABOUT US & VISION SECTION ("Who We Are" & "Why We Do It")
  ========================================================== -->
  <section id="about" class="py-20 lg:py-28 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Section Header -->
      <div class="max-w-3xl mb-14">
        <span class="inline-block px-3.5 py-1.5 rounded-full bg-cyan-50 text-cyan-700 font-semibold text-xs uppercase tracking-wider mb-3">
          Who We Are • Company Overview
        </span>
        <h2 class="font-display font-extrabold text-3xl sm:text-4xl text-slate-900 tracking-tight">
          The Intersection of Security and Innovation
        </h2>
        <p class="mt-4 text-slate-600 text-base sm:text-lg leading-relaxed">
          While V-SmartLock Home Automation Services was formally established in <strong class="text-slate-900">April 2020</strong> and registered with the <strong class="text-slate-900">DTI in August 2025</strong>, our roots run deep. Our team consists of industry veterans who have spent over a decade perfecting the art of electronic security.
        </p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
        
        <!-- Left Story & Core Expertise -->
        <div class="lg:col-span-7 space-y-6">
          <div class="p-6 sm:p-8 rounded-3xl bg-slate-50 border border-slate-200/80 space-y-4">
            <h3 class="font-display font-bold text-xl text-slate-900">
              Architects of Convenience & Connected Living
            </h3>
            <p class="text-slate-600 leading-relaxed">
              Born at a pivotal moment in 2020 when the world realized the true value of contactless, secure, and remote-managed environments, V-SmartLock bridges the gap between traditional security and the modern connected lifestyle.
            </p>
            <p class="text-slate-600 leading-relaxed">
              We don’t just sell hardware—we provide peace of mind through seamless, high-tech integration. From boutique hotels and multi-tower condominium staycations requiring sophisticated access management to homeowners looking for keyless convenience, we ensure every gear, chip, and sensor works in perfect harmony.
            </p>

            <!-- Core Expertise Pill Grid -->
            <div class="pt-3 border-t border-slate-200/80">
              <p class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-3">Core Expertise & Industry Focus</p>
              <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                <div class="p-3.5 rounded-2xl bg-white border border-slate-200/80 shadow-xs">
                  <span class="text-cyan-600 font-bold text-sm block">01. Hospitality</span>
                  <span class="text-xs text-slate-600 font-medium">Hotel Locking Systems</span>
                </div>
                <div class="p-3.5 rounded-2xl bg-white border border-slate-200/80 shadow-xs">
                  <span class="text-indigo-600 font-bold text-sm block">02. Residential</span>
                  <span class="text-xs text-slate-600 font-medium">Smart Door Locks</span>
                </div>
                <div class="p-3.5 rounded-2xl bg-white border border-slate-200/80 shadow-xs">
                  <span class="text-slate-900 font-bold text-sm block">03. Ecosystems</span>
                  <span class="text-xs text-slate-600 font-medium">Full-Home Automation</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Why We Do It & Our Commitment -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
            <div class="p-6 rounded-3xl bg-white border border-slate-200 shadow-soft">
              <div class="w-10 h-10 rounded-xl bg-cyan-50 text-cyan-600 flex items-center justify-center mb-4">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
                </svg>
              </div>
              <h4 class="font-display font-bold text-lg text-slate-900 mb-2">Why We Do It</h4>
              <p class="text-sm text-slate-600 leading-relaxed">
                In an increasingly digital world, your physical security shouldn’t be left behind. We believe technology should simplify your life, not complicate it—whether streamlining hotel guest check-ins or monitoring your front door from across the globe.
              </p>
            </div>

            <div class="p-6 rounded-3xl bg-white border border-slate-200 shadow-soft">
              <div class="w-10 h-10 rounded-xl bg-indigo-50 text-indigo-600 flex items-center justify-center mb-4">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
              </div>
              <h4 class="font-display font-bold text-lg text-slate-900 mb-2">Our Commitment</h4>
              <p class="text-sm text-slate-600 leading-relaxed">
                Quality is our baseline, and innovation is our drive. By combining over a decade of technical “know-how” with the latest IoT advancements, V-SmartLock delivers reliable, future-proof security that grows with your needs.
              </p>
            </div>
          </div>
        </div>

        <!-- Right Vision Statement Callout Card -->
        <div class="lg:col-span-5">
          <div class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-slate-900 via-slate-900 to-indigo-950 text-white p-8 sm:p-10 shadow-xl">
            <div class="absolute top-0 right-0 w-48 h-48 bg-cyan-500/20 rounded-full blur-2xl -mr-12 -mt-12 pointer-events-none"></div>
            <div class="relative space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-cyan-500/15 border border-cyan-400/30 text-cyan-300 text-xs font-bold uppercase tracking-wider">
                Our Vision
              </div>

              <blockquote class="font-display font-bold text-2xl sm:text-[1.65rem] leading-snug text-white">
                “To be the leading innovator in home automation across the region, making high-level security and automated comfort accessible to every doorstep.”
              </blockquote>

              <div class="pt-4 border-t border-white/15">
                <p class="text-sm font-semibold text-cyan-300 italic">
                  “Securing your world, one smart connection at a time.”
                </p>
                <p class="text-xs text-slate-400 mt-1">
                  — V-SmartLock Leadership & Engineering Team
                </p>
              </div>

              <!-- Experience Highlight Box -->
              <div class="p-4 rounded-2xl bg-white/5 border border-white/10 flex items-center gap-4">
                <div class="w-12 h-12 rounded-xl bg-gradient-to-r from-cyan-500 to-indigo-600 flex items-center justify-center font-display font-extrabold text-lg shrink-0">
                  12+
                </div>
                <div>
                  <p class="text-sm font-bold text-white">Years of Technical Mastery</p>
                  <p class="text-xs text-slate-300">Combined leadership & field engineering expertise in smart security systems.</p>
                </div>
              </div>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- =========================================================
       4. CORE SERVICES & PRODUCTS (Interactive Filter Tabs + Cards)
  ========================================================== -->
  <section id="services" class="py-20 lg:py-28 bg-slate-50 border-y border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Header & Interactive Filter Tabs -->
      <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6 mb-12">
        <div class="max-w-2xl">
          <span class="inline-block px-3.5 py-1.5 rounded-full bg-indigo-50 text-indigo-700 font-semibold text-xs uppercase tracking-wider mb-3">
            Our Core Services & Products
          </span>
          <h2 class="font-display font-extrabold text-3xl sm:text-4xl text-slate-900 tracking-tight">
            Comprehensive Smart Security & Automation Solutions
          </h2>
          <p class="mt-3 text-slate-600 text-base sm:text-lg">
            Tailored hardware and end-to-end engineering for hospitality operators, residential homeowners, contractors, and property developers.
          </p>
        </div>

        <!-- Category Filter Pills -->
        <div class="flex flex-wrap gap-2" role="tablist" aria-label="Service Categories">
          <button type="button" onclick="filterServices('all', this)" class="service-tab active px-4 py-2.5 rounded-xl text-sm font-semibold bg-slate-900 text-white shadow-xs transition-all">
            All Solutions (5)
          </button>
          <button type="button" onclick="filterServices('hospitality', this)" class="service-tab px-4 py-2.5 rounded-xl text-sm font-semibold bg-white text-slate-600 border border-slate-200 hover:border-cyan-500 transition-all">
            Hospitality & Staycation
          </button>
          <button type="button" onclick="filterServices('residential', this)" class="service-tab px-4 py-2.5 rounded-xl text-sm font-semibold bg-white text-slate-600 border border-slate-200 hover:border-cyan-500 transition-all">
            Residential & IoT
          </button>
          <button type="button" onclick="filterServices('commercial', this)" class="service-tab px-4 py-2.5 rounded-xl text-sm font-semibold bg-white text-slate-600 border border-slate-200 hover:border-cyan-500 transition-all">
            Supply & Support
          </button>
        </div>
      </div>

      <!-- Services Grid -->
      <div id="servicesGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-7">
        
        <!-- Service 1: Hotel Locking Systems -->
        <article data-category="hospitality" class="service-card group bg-white rounded-3xl border border-slate-200/90 p-7 shadow-soft hover:shadow-xl hover:border-cyan-400/60 transition-all flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-6">
              <div class="w-13 h-13 p-3.5 rounded-2xl bg-cyan-50 text-cyan-600 group-hover:bg-cyan-500 group-hover:text-white transition-colors">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4" />
                </svg>
              </div>
              <span class="px-3 py-1 rounded-full bg-slate-100 text-slate-600 text-xs font-semibold">Hospitality</span>
            </div>
            <h3 class="font-display font-bold text-xl text-slate-900 mb-2.5">
              Hotel Locking Systems
            </h3>
            <p class="text-slate-600 text-sm leading-relaxed mb-5">
              Comprehensive RFID and cloud-based management systems designed for the hospitality sector, hotels, resorts, and multi-unit staycation operators.
            </p>
            <ul class="space-y-2 text-xs font-medium text-slate-600 mb-6">
              <li class="flex items-center gap-2">
                <span class="w-1.5 h-1.5 rounded-full bg-cyan-500"></span>
                Encrypted RFID Keycard & Mobile Check-in
              </li>
              <li class="flex items-center gap-2">
                <span class="w-1.5 h-1.5 rounded-full bg-cyan-500"></span>
                Centralized Front-Desk & Cloud Access Control
              </li>
              <li class="flex items-center gap-2">
                <span class="w-1.5 h-1.5 rounded-full bg-cyan-500"></span>
                Energy-Saving Keycard Switches & Audit Trails
              </li>
            </ul>
          </div>
          <button type="button" onclick="selectServiceForQuote('Hotel Locking Systems')" class="w-full py-3 px-4 rounded-xl bg-slate-900 hover:bg-cyan-600 text-white font-semibold text-sm flex items-center justify-center gap-2 transition-colors">
            <span>Request Quote for this Service</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
            </svg>
          </button>
        </article>

        <!-- Service 2: Residential Smart Locks -->
        <article data-category="residential hospitality" class="service-card group bg-white rounded-3xl border border-slate-200/90 p-7 shadow-soft hover:shadow-xl hover:border-indigo-400/60 transition-all flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-6">
              <div class="w-13 h-13 p-3.5 rounded-2xl bg-indigo-50 text-indigo-600 group-hover:bg-indigo-600 group-hover:text-white transition-colors">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 11c0 3.517-1.009 6.799-2.753 9.571m-3.44-2.04l.054-.09A13.916 13.916 0 008 11a4 4 0 118 0c0 1.017-.07 2.019-.203 3m-2.118 6.844A21.88 21.88 0 0015.171 17m3.839 1.132c.645-2.266.99-4.659.99-7.132A8 8 0 008 4.07M3 15.364c.64-1.319 1-2.8 1-4.364 0-1.457.39-2.823 1.07-4" />
                </svg>
              </div>
              <span class="px-3 py-1 rounded-full bg-slate-100 text-slate-600 text-xs font-semibold">Residential & Condo</span>
            </div>
            <h3 class="font-display font-bold text-xl text-slate-900 mb-2.5">
              Residential Smart Locks
            </h3>
            <p class="text-slate-600 text-sm leading-relaxed mb-5">
              Fingerprint, PIN, and App-controlled locks engineered for modern homes, condominiums, and Airbnb/staycation units seeking keyless convenience.
            </p>
            <ul class="space-y-2 text-xs font-medium text-slate-600 mb-6">
              <li class="flex items-center gap-2">
                <span class="w-1.5 h-1.5 rounded-full bg-indigo-500"></span>
                3D Biometric Fingerprint & Anti-Peep PIN
              </li>
              <li class="flex items-center gap-2">
                <span class="w-1.5 h-1.5 rounded-full bg-indigo-500"></span>
                Remote One-Time Passcodes via Mobile App
              </li>
              <li class="flex items-center gap-2">
                <span class="w-1.5 h-1.5 rounded-full bg-indigo-500"></span>
                Sleek Mortise & Slim-Frame Door Compatibility
              </li>
            </ul>
          </div>
          <button type="button" onclick="selectServiceForQuote('Residential Smart Locks')" class="w-full py-3 px-4 rounded-xl bg-slate-900 hover:bg-indigo-600 text-white font-semibold text-sm flex items-center justify-center gap-2 transition-colors">
            <span>Request Quote for this Service</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
            </svg>
          </button>
        </article>

        <!-- Service 3: Home Automation -->
        <article data-category="residential" class="service-card group bg-white rounded-3xl border border-slate-200/90 p-7 shadow-soft hover:shadow-xl hover:border-cyan-400/60 transition-all flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-6">
              <div class="w-13 h-13 p-3.5 rounded-2xl bg-sky-50 text-sky-600 group-hover:bg-sky-600 group-hover:text-white transition-colors">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6" />
                </svg>
              </div>
              <span class="px-3 py-1 rounded-full bg-slate-100 text-slate-600 text-xs font-semibold">IoT Ecosystem</span>
            </div>
            <h3 class="font-display font-bold text-xl text-slate-900 mb-2.5">
              Home Automation
            </h3>
            <p class="text-slate-600 text-sm leading-relaxed mb-5">
              Seamless integration of smart lighting, climate control, motorized curtains, and security sensors into a single unified ecosystem.
            </p>
            <ul class="space-y-2 text-xs font-medium text-slate-600 mb-6">
              <li class="flex items-center gap-2">
                <span class="w-1.5 h-1.5 rounded-full bg-sky-500"></span>
                Automated Lighting & HVAC Climate Scenes
              </li>
              <li class="flex items-center gap-2">
                <span class="w-1.5 h-1.5 rounded-full bg-sky-500"></span>
                Smart Motion, Door & Intrusion Sensors
              </li>
              <li class="flex items-center gap-2">
                <span class="w-1.5 h-1.5 rounded-full bg-sky-500"></span>
                Voice & Smartphone Control From Anywhere
              </li>
            </ul>
          </div>
          <button type="button" onclick="selectServiceForQuote('Home Automation')" class="w-full py-3 px-4 rounded-xl bg-slate-900 hover:bg-cyan-600 text-white font-semibold text-sm flex items-center justify-center gap-2 transition-colors">
            <span>Request Quote for this Service</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
            </svg>
          </button>
        </article>

        <!-- Service 4: Supplier & Distribution -->
        <article data-category="commercial" class="service-card group bg-white rounded-3xl border border-slate-200/90 p-7 shadow-soft hover:shadow-xl hover:border-indigo-400/60 transition-all flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-6">
              <div class="w-13 h-13 p-3.5 rounded-2xl bg-violet-50 text-violet-600 group-hover:bg-violet-600 group-hover:text-white transition-colors">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4" />
                </svg>
              </div>
              <span class="px-3 py-1 rounded-full bg-slate-100 text-slate-600 text-xs font-semibold">B2B & Developers</span>
            </div>
            <h3 class="font-display font-bold text-xl text-slate-900 mb-2.5">
              Supplier & Distribution
            </h3>
            <p class="text-slate-600 text-sm leading-relaxed mb-5">
              High-quality sourcing and bulk supply of the latest smart security and automation hardware for contractors, architects, and property developers.
            </p>
            <ul class="space-y-2 text-xs font-medium text-slate-600 mb-6">
              <li class="flex items-center gap-2">
                <span class="w-1.5 h-1.5 rounded-full bg-violet-500"></span>
                Project-Volume Pricing & Technical Submittals
              </li>
              <li class="flex items-center gap-2">
                <span class="w-1.5 h-1.5 rounded-full bg-violet-500"></span>
                Vetted IoT & Commercial-Grade Lock Hardware
              </li>
              <li class="flex items-center gap-2">
                <span class="w-1.5 h-1.5 rounded-full bg-violet-500"></span>
                Nationwide Delivery & Contractor Coordination
              </li>
            </ul>
          </div>
          <button type="button" onclick="selectServiceForQuote('Supplier & Distribution')" class="w-full py-3 px-4 rounded-xl bg-slate-900 hover:bg-indigo-600 text-white font-semibold text-sm flex items-center justify-center gap-2 transition-colors">
            <span>Request Quote for this Service</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
            </svg>
          </button>
        </article>

        <!-- Service 5: Technical Services -->
        <article data-category="commercial hospitality residential" class="service-card group bg-white rounded-3xl border border-slate-200/90 p-7 shadow-soft hover:shadow-xl hover:border-cyan-400/60 transition-all flex flex-col justify-between md:col-span-2 lg:col-span-2">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
            <div class="lg:col-span-8">
              <div class="flex items-center gap-3 mb-5">
                <div class="w-13 h-13 p-3.5 rounded-2xl bg-emerald-50 text-emerald-600 group-hover:bg-emerald-600 group-hover:text-white transition-colors">
                  <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
                    <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                  </svg>
                </div>
                <span class="px-3 py-1 rounded-full bg-emerald-50 text-emerald-700 text-xs font-semibold">24/7 Engineering & After-Sales</span>
              </div>
              <h3 class="font-display font-bold text-xl text-slate-900 mb-2.5">
                Technical Services & 24/7 Support
              </h3>
              <p class="text-slate-600 text-sm leading-relaxed mb-4">
                Expert precision door mortising and installation, system commissioning, preventive maintenance, and round-the-clock technical support so your property never experiences downtime.
              </p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs font-medium text-slate-600">
                <div class="flex items-center gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
                  Precision Installation & Retrofitting
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
                  24/7 Remote & On-Site Technical Support
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
                  Preventive Maintenance & Firmware Upgrades
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
                  Staff & Front-Desk System Training
                </div>
              </div>
            </div>
            <div class="lg:col-span-4 flex flex-col justify-center">
              <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200/80 text-center space-y-3">
                <p class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Need Installation or Support?</p>
                <p class="font-display font-bold text-base text-slate-900">Direct Engineer Dispatch</p>
                <button type="button" onclick="selectServiceForQuote('Technical Services')" class="w-full py-3 px-4 rounded-xl bg-gradient-to-r from-cyan-500 to-indigo-600 text-white font-semibold text-sm shadow hover:brightness-105 transition-all">
                  Request Quote for this Service
                </button>
              </div>
            </div>
          </div>
        </article>

      </div>
    </div>
  </section>

  <!-- =========================================================
       5. WHY CHOOSE V-SMARTLOCK? (4 Structured Pillars)
  ========================================================== -->
  <section id="why-us" class="py-20 lg:py-28 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-3xl mx-auto mb-16">
        <span class="inline-block px-3.5 py-1.5 rounded-full bg-cyan-50 text-cyan-700 font-semibold text-xs uppercase tracking-wider mb-3">
          The V-SmartLock Advantage
        </span>
        <h2 class="font-display font-extrabold text-3xl sm:text-4xl text-slate-900 tracking-tight">
          Why Choose V-SmartLock?
        </h2>
        <p class="mt-4 text-slate-600 text-base sm:text-lg">
          We combine veteran field engineering with modern connected hardware to deliver unmatched reliability from consultation to after-sales care.
        </p>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7">
        
        <!-- Pillar 1: Proven Track Record -->
        <div class="p-7 rounded-3xl bg-slate-50 border border-slate-200/80 hover:bg-white hover:shadow-xl hover:border-cyan-300 transition-all">
          <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-cyan-500 to-blue-600 text-white flex items-center justify-center shadow-md mb-6">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z" />
            </svg>
          </div>
          <h3 class="font-display font-bold text-lg text-slate-900 mb-2.5">
            Proven Track Record
          </h3>
          <p class="text-sm text-slate-600 leading-relaxed">
            Leveraging <strong class="text-slate-900">12+ years</strong> of hands-on experience in the electronic security field across hotels, resorts, and residential towers.
          </p>
        </div>

        <!-- Pillar 2: End-to-End Solutions -->
        <div class="p-7 rounded-3xl bg-slate-50 border border-slate-200/80 hover:bg-white hover:shadow-xl hover:border-indigo-300 transition-all">
          <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-indigo-500 to-violet-600 text-white flex items-center justify-center shadow-md mb-6">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 5a1 1 0 011-1h14a1 1 0 011 1v2a1 1 0 01-1 1H5a1 1 0 01-1-1V5zM4 13a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H5a1 1 0 01-1-1v-6zM16 13a1 1 0 011-1h2a1 1 0 011 1v6a1 1 0 01-1 1h-2a1 1 0 01-1-1v-6z" />
            </svg>
          </div>
          <h3 class="font-display font-bold text-lg text-slate-900 mb-2.5">
            End-to-End Solutions
          </h3>
          <p class="text-sm text-slate-600 leading-relaxed">
            We handle everything from initial site consultation and hardware supply to professional installation and dedicated after-sales care.
          </p>
        </div>

        <!-- Pillar 3: Modern Innovation -->
        <div class="p-7 rounded-3xl bg-slate-50 border border-slate-200/80 hover:bg-white hover:shadow-xl hover:border-cyan-300 transition-all">
          <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-sky-500 to-cyan-600 text-white flex items-center justify-center shadow-md mb-6">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M8.111 16.404a5.5 5.5 0 017.778 0M12 20h.01m-7.08-7.071c3.904-3.905 10.236-3.905 14.141 0M1.394 9.393c5.857-5.857 15.355-5.857 21.213 0" />
            </svg>
          </div>
          <h3 class="font-display font-bold text-lg text-slate-900 mb-2.5">
            Modern Innovation
          </h3>
          <p class="text-sm text-slate-600 leading-relaxed">
            We stay ahead of the curve by offering the latest <strong class="text-slate-900">IoT (Internet of Things)</strong> compatible smart locks and integrated home ecosystems.
          </p>
        </div>

        <!-- Pillar 4: Reliability -->
        <div class="p-7 rounded-3xl bg-slate-50 border border-slate-200/80 hover:bg-white hover:shadow-xl hover:border-indigo-300 transition-all">
          <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-slate-800 to-slate-950 text-cyan-400 flex items-center justify-center shadow-md mb-6">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
            </svg>
          </div>
          <h3 class="font-display font-bold text-lg text-slate-900 mb-2.5">
            Built for Reliability
          </h3>
          <p class="text-sm text-slate-600 leading-relaxed">
            Established during the global shift toward contactless technology in 2020, we understand the vital importance of secure, remote access.
          </p>
        </div>

      </div>
    </div>
  </section>

  <!-- =========================================================
       6. DTI & BIR ACCREDITATION / TRUST CREDENTIALS SECTION
  ========================================================== -->
  <section id="accreditation" class="py-20 bg-slate-900 text-white relative overflow-hidden">
    <div class="absolute inset-0 bg-hero-grid opacity-25 pointer-events-none"></div>
    <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-8 mb-12">
        <div class="max-w-2xl">
          <span class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-emerald-500/15 border border-emerald-400/30 text-emerald-300 font-semibold text-xs uppercase tracking-wider mb-3">
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
            </svg>
            Verified Corporate Legitimacy
          </span>
          <h2 class="font-display font-extrabold text-3xl sm:text-4xl tracking-tight">
            DTI & BIR Accredited Enterprise
          </h2>
          <p class="mt-3 text-slate-300 text-base">
            Fully registered and tax-compliant under Philippine law—providing commercial developers, hospitality groups, and corporate procurement teams with complete peace of mind and official documentation.
          </p>
        </div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
        
        <!-- DTI Credential Card -->
        <div class="bg-slate-800/80 border border-slate-700/90 rounded-3xl p-7 sm:p-8 backdrop-blur-sm flex flex-col justify-between">
          <div>
            <div class="flex items-start justify-between gap-4 mb-6">
              <div class="flex items-center gap-3.5">
                <div class="w-14 h-14 rounded-2xl bg-blue-600/20 border border-blue-400/30 flex flex-col items-center justify-center text-blue-300 font-display font-extrabold">
                  <span class="text-base leading-none">DTI</span>
                  <span class="text-[9px] tracking-widest uppercase mt-0.5 text-cyan-300">PH</span>
                </div>
                <div>
                  <span class="text-xs font-semibold uppercase tracking-wider text-cyan-400">Department of Trade and Industry</span>
                  <h3 class="font-display font-bold text-xl text-white">Certificate of Business Name Registration</h3>
                </div>
              </div>
              <span class="px-3 py-1 rounded-full bg-emerald-500/15 text-emerald-300 border border-emerald-500/30 text-xs font-semibold shrink-0">
                Active • National
              </span>
            </div>

            <div class="space-y-3 bg-slate-900/70 rounded-2xl p-5 border border-slate-700/70 text-sm">
              <div class="flex flex-col sm:flex-row sm:justify-between gap-1 pb-2.5 border-b border-slate-800">
                <span class="text-slate-400">Registered Business Name</span>
                <span class="font-semibold text-white">V-SMARTLOCK HOME AUTOMATION SERVICES</span>
              </div>
              <div class="flex flex-col sm:flex-row sm:justify-between gap-1 pb-2.5 border-b border-slate-800">
                <span class="text-slate-400">Business Name No.</span>
                <span class="font-mono font-bold text-cyan-300">7358381</span>
              </div>
              <div class="flex flex-col sm:flex-row sm:justify-between gap-1">
                <span class="text-slate-400">Registration Status</span>
                <span class="font-medium text-slate-200">Registered August 2025 (National Scope)</span>
              </div>
            </div>
          </div>

          <p class="mt-5 text-xs text-slate-400 flex items-center gap-2">
            <svg class="w-4 h-4 text-cyan-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
            </svg>
            Verified under Republic Act No. 3883 & Republic Act No. 863.
          </p>
        </div>

        <!-- BIR Credential Card -->
        <div class="bg-slate-800/80 border border-slate-700/90 rounded-3xl p-7 sm:p-8 backdrop-blur-sm flex flex-col justify-between">
          <div>
            <div class="flex items-start justify-between gap-4 mb-6">
              <div class="flex items-center gap-3.5">
                <div class="w-14 h-14 rounded-2xl bg-indigo-600/20 border border-indigo-400/30 flex flex-col items-center justify-center text-indigo-300 font-display font-extrabold">
                  <span class="text-base leading-none">BIR</span>
                  <span class="text-[9px] tracking-widest uppercase mt-0.5 text-cyan-300">2303</span>
                </div>
                <div>
                  <span class="text-xs font-semibold uppercase tracking-wider text-indigo-300">Bureau of Internal Revenue</span>
                  <h3 class="font-display font-bold text-xl text-white">Certificate of Registration (Form 2303)</h3>
                </div>
              </div>
              <span class="px-3 py-1 rounded-full bg-emerald-500/15 text-emerald-300 border border-emerald-500/30 text-xs font-semibold shrink-0">
                Compliant
              </span>
            </div>

            <div class="space-y-3 bg-slate-900/70 rounded-2xl p-5 border border-slate-700/70 text-sm">
              <div class="flex flex-col sm:flex-row sm:justify-between gap-1 pb-2.5 border-b border-slate-800">
                <span class="text-slate-400">Trade Name</span>
                <span class="font-semibold text-white">V-SMARTLOCK HOME AUTOMATION SERVICES</span>
              </div>
              <div class="flex flex-col sm:flex-row sm:justify-between gap-1 pb-2.5 border-b border-slate-800">
                <span class="text-slate-400">Accreditation Form</span>
                <span class="font-mono font-bold text-indigo-300">BIR Form No. 2303</span>
              </div>
              <div class="flex flex-col sm:flex-row sm:justify-between gap-1">
                <span class="text-slate-400">Contract Eligibility</span>
                <span class="font-medium text-slate-200">Commercial, Hospitality & Developer Billing Ready</span>
              </div>
            </div>
          </div>

          <p class="mt-5 text-xs text-slate-400 flex items-center gap-2">
            <svg class="w-4 h-4 text-indigo-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
            </svg>
            Official receipts/invoices & corporate vendor accreditation documents available upon request.
          </p>
        </div>

      </div>
    </div>
  </section>

  <!-- =========================================================
       7. OUR CLIENTS & PORTFOLIO SHOWCASE
  ========================================================== -->
  <section id="clients" class="py-20 lg:py-28 bg-slate-50 border-b border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Header & Filter Controls -->
      <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6 mb-12">
        <div class="max-w-2xl">
          <span class="inline-block px-3.5 py-1.5 rounded-full bg-cyan-50 text-cyan-700 font-semibold text-xs uppercase tracking-wider mb-3">
            Nationwide Trust & Deployments
          </span>
          <h2 class="font-display font-extrabold text-3xl sm:text-4xl text-slate-900 tracking-tight">
            Our Clients & Partner Properties
          </h2>
          <p class="mt-3 text-slate-600 text-base sm:text-lg">
            Trusted by leading staycation operators, high-rise condominium properties, hotels, and resorts from Ilocos Norte to Zamboanga City.
          </p>
        </div>

        <!-- Client Filter Buttons -->
        <div class="flex flex-wrap gap-2" role="tablist" aria-label="Client Categories">
          <button type="button" onclick="filterClients('all', this)" class="client-tab active px-4 py-2.5 rounded-xl text-sm font-semibold bg-slate-900 text-white shadow-xs transition-all">
            All Partners (12)
          </button>
          <button type="button" onclick="filterClients('staycation', this)" class="client-tab px-4 py-2.5 rounded-xl text-sm font-semibold bg-white text-slate-600 border border-slate-200 hover:border-cyan-500 transition-all">
            Staycations & Condos
          </button>
          <button type="button" onclick="filterClients('hotel', this)" class="client-tab px-4 py-2.5 rounded-xl text-sm font-semibold bg-white text-slate-600 border border-slate-200 hover:border-cyan-500 transition-all">
            Hotels & Resorts
          </button>
        </div>
      </div>

      <!-- Clients Grid (Privacy-safe: displays property/company names & locations without private phone numbers) -->
      <div id="clientsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
        
        <!-- 1. Your Nest Staycation -->
        <div data-client-type="staycation" class="client-card bg-white rounded-2xl border border-slate-200/90 p-6 shadow-xs hover:shadow-md hover:border-cyan-300 transition-all">
          <div class="flex items-center justify-between gap-2 mb-3">
            <span class="px-2.5 py-1 rounded-lg bg-cyan-50 text-cyan-700 text-xs font-semibold">Staycation & Condo</span>
            <span class="text-xs font-medium text-slate-400">Metro Manila</span>
          </div>
          <h3 class="font-display font-bold text-lg text-slate-900 mb-3">Your Nest Staycation</h3>
          <div class="flex flex-wrap gap-1.5">
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">SMDC Fame Res.</span>
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">SMDC Air Res.</span>
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">SMDC Shore 1, 2, 3 Res.</span>
          </div>
        </div>

        <!-- 2. ACVL Staycation -->
        <div data-client-type="staycation" class="client-card bg-white rounded-2xl border border-slate-200/90 p-6 shadow-xs hover:shadow-md hover:border-cyan-300 transition-all">
          <div class="flex items-center justify-between gap-2 mb-3">
            <span class="px-2.5 py-1 rounded-lg bg-cyan-50 text-cyan-700 text-xs font-semibold">Staycation & Condo</span>
            <span class="text-xs font-medium text-slate-400">Quezon City</span>
          </div>
          <h3 class="font-display font-bold text-lg text-slate-900 mb-3">ACVL Staycation</h3>
          <div class="flex flex-wrap gap-1.5">
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">SMDC Trees Res.</span>
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">SMDC Hill Res.</span>
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">Fairview Terraces</span>
          </div>
        </div>

        <!-- 3. Stay Awhile MNL -->
        <div data-client-type="staycation" class="client-card bg-white rounded-2xl border border-slate-200/90 p-6 shadow-xs hover:shadow-md hover:border-cyan-300 transition-all">
          <div class="flex items-center justify-between gap-2 mb-3">
            <span class="px-2.5 py-1 rounded-lg bg-cyan-50 text-cyan-700 text-xs font-semibold">Staycation & Condo</span>
            <span class="text-xs font-medium text-slate-400">Metro Manila</span>
          </div>
          <h3 class="font-display font-bold text-lg text-slate-900 mb-3">Stay Awile MNL</h3>
          <div class="flex flex-wrap gap-1.5">
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">SMDC Green Res.</span>
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">Azure Bicutan</span>
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">Harbour Park Res.</span>
          </div>
        </div>

        <!-- 4. Nicole Knutsson Staycation -->
        <div data-client-type="staycation" class="client-card bg-white rounded-2xl border border-slate-200/90 p-6 shadow-xs hover:shadow-md hover:border-cyan-300 transition-all">
          <div class="flex items-center justify-between gap-2 mb-3">
            <span class="px-2.5 py-1 rounded-lg bg-cyan-50 text-cyan-700 text-xs font-semibold">Staycation & Condo</span>
            <span class="text-xs font-medium text-slate-400">Makati City</span>
          </div>
          <h3 class="font-display font-bold text-lg text-slate-900 mb-3">Nicole Knutsson Staycation</h3>
          <div class="flex flex-wrap gap-1.5">
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">SMDC Air Res.</span>
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">SMDC Jazz Res.</span>
          </div>
        </div>

        <!-- 5. Curated Staycation -->
        <div data-client-type="staycation" class="client-card bg-white rounded-2xl border border-slate-200/90 p-6 shadow-xs hover:shadow-md hover:border-cyan-300 transition-all">
          <div class="flex items-center justify-between gap-2 mb-3">
            <span class="px-2.5 py-1 rounded-lg bg-cyan-50 text-cyan-700 text-xs font-semibold">Staycation & Condo</span>
            <span class="text-xs font-medium text-slate-400">Metro Manila</span>
          </div>
          <h3 class="font-display font-bold text-lg text-slate-900 mb-3">Curated Staycation</h3>
          <div class="flex flex-wrap gap-1.5">
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">SMDC Fame Res.</span>
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">Sunshine 100</span>
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">SMDC Grass Res.</span>
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">SMDC Jazz Res.</span>
          </div>
        </div>

        <!-- 6. Home Dito -->
        <div data-client-type="staycation" class="client-card bg-white rounded-2xl border border-slate-200/90 p-6 shadow-xs hover:shadow-md hover:border-cyan-300 transition-all">
          <div class="flex items-center justify-between gap-2 mb-3">
            <span class="px-2.5 py-1 rounded-lg bg-cyan-50 text-cyan-700 text-xs font-semibold">Staycation & Condo</span>
            <span class="text-xs font-medium text-slate-400">Metro Manila & South</span>
          </div>
          <h3 class="font-display font-bold text-lg text-slate-900 mb-3">Home Dito</h3>
          <div class="flex flex-wrap gap-1.5">
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">South Res.</span>
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">SMDC Fame Res.</span>
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">SMDC Fields Res.</span>
            <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-medium">SMDC Shore Res.</span>
          </div>
        </div>

        <!-- 7. Polandry Hotel -->
        <div data-client-type="hotel" class="client-card bg-white rounded-2xl border border-slate-200/90 p-6 shadow-xs hover:shadow-md hover:border-indigo-300 transition-all">
          <div class="flex items-center justify-between gap-2 mb-3">
            <span class="px-2.5 py-1 rounded-lg bg-indigo-50 text-indigo-700 text-xs font-semibold">Hotel & Hospitality</span>
            <span class="text-xs font-medium text-slate-400">Northern Luzon</span>
          </div>
          <h3 class="font-display font-bold text-lg text-slate-900 mb-3">Polandy Hotel</h3>
          <div class="flex items-center gap-2 text-sm text-slate-600">
            <svg class="w-4 h-4 text-indigo-500 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
            <span>Ilocos Norte</span>
          </div>
        </div>

        <!-- 8. Balai Boarding House -->
        <div data-client-type="hotel" class="client-card bg-white rounded-2xl border border-slate-200/90 p-6 shadow-xs hover:shadow-md hover:border-indigo-300 transition-all">
          <div class="flex items-center justify-between gap-2 mb-3">
            <span class="px-2.5 py-1 rounded-lg bg-indigo-50 text-indigo-700 text-xs font-semibold">Hospitality & Lodging</span>
            <span class="text-xs font-medium text-slate-400">Eastern Visayas</span>
          </div>
          <h3 class="font-display font-bold text-lg text-slate-900 mb-3">Balai Boarding House</h3>
          <div class="flex items-center gap-2 text-sm text-slate-600">
            <svg class="w-4 h-4 text-indigo-500 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
            <span>Tacloban City</span>
          </div>
        </div>

        <!-- 9. Villa Francisco Resort -->
        <div data-client-type="hotel" class="client-card bg-white rounded-2xl border border-slate-200/90 p-6 shadow-xs hover:shadow-md hover:border-indigo-300 transition-all">
          <div class="flex items-center justify-between gap-2 mb-3">
            <span class="px-2.5 py-1 rounded-lg bg-indigo-50 text-indigo-700 text-xs font-semibold">Resort & Hospitality</span>
            <span class="text-xs font-medium text-slate-400">Eastern Visayas</span>
          </div>
          <h3 class="font-display font-bold text-lg text-slate-900 mb-3">Villa Francisco Resort</h3>
          <div class="flex items-center gap-2 text-sm text-slate-600">
            <svg class="w-4 h-4 text-indigo-500 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
            <span>Tacloban City</span>
          </div>
        </div>

        <!-- 10. M Grand Royal Hotel -->
        <div data-client-type="hotel" class="client-card bg-white rounded-2xl border border-slate-200/90 p-6 shadow-xs hover:shadow-md hover:border-indigo-300 transition-all">
          <div class="flex items-center justify-between gap-2 mb-3">
            <span class="px-2.5 py-1 rounded-lg bg-indigo-50 text-indigo-700 text-xs font-semibold">Hotel & Hospitality</span>
            <span class="text-xs font-medium text-slate-400">Eastern Visayas</span>
          </div>
          <h3 class="font-display font-bold text-lg text-slate-900 mb-3">M Grand Royal Hotel</h3>
          <div class="flex items-center gap-2 text-sm text-slate-600">
            <svg class="w-4 h-4 text-indigo-500 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
            <span>Catbalogan, Samar</span>
          </div>
        </div>

        <!-- 11. Arron Grand Inn -->
        <div data-client-type="hotel" class="client-card bg-white rounded-2xl border border-slate-200/90 p-6 shadow-xs hover:shadow-md hover:border-indigo-300 transition-all">
          <div class="flex items-center justify-between gap-2 mb-3">
            <span class="px-2.5 py-1 rounded-lg bg-indigo-50 text-indigo-700 text-xs font-semibold">Hotel & Inn</span>
            <span class="text-xs font-medium text-slate-400">Mindanao</span>
          </div>
          <h3 class="font-display font-bold text-lg text-slate-900 mb-3">Arron Grand Inn</h3>
          <div class="flex items-center gap-2 text-sm text-slate-600">
            <svg class="w-4 h-4 text-indigo-500 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
            <span>Zamboanga City</span>
          </div>
        </div>

        <!-- 12. Summit Hotel Greenhills (Elid Subcon) -->
        <div data-client-type="hotel" class="client-card bg-white rounded-2xl border border-slate-200/90 p-6 shadow-xs hover:shadow-md hover:border-indigo-300 transition-all">
          <div class="flex items-center justify-between gap-2 mb-3">
            <span class="px-2.5 py-1 rounded-lg bg-indigo-50 text-indigo-700 text-xs font-semibold">Hotel & Subcontract</span>
            <span class="text-xs font-medium text-slate-400">Metro Manila</span>
          </div>
          <h3 class="font-display font-bold text-lg text-slate-900 mb-3">Summit Hotel Greenhills <span class="text-sm font-normal text-slate-500">(Elid Subcon)</span></h3>
          <div class="flex items-center gap-2 text-sm text-slate-600">
            <svg class="w-4 h-4 text-indigo-500 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
            <span>San Juan City</span>
          </div>
        </div>

      </div>
    </div>
          <!-- Corporate Credentials & Direct Contact Card -->
          <div class="p-6 rounded-2xl bg-slate-900 text-white space-y-4 shadow-lg">
            <div class="flex items-center gap-3.5 pb-3 border-b border-slate-800">
              <div class="w-14 h-12 rounded-xl bg-white p-1 flex items-center justify-center shrink-0">
                <svg class="w-full h-full" aria-hidden="true">
                  <use href="#vsmartlock-official-logo"></use>
                </svg>
              </div>
              <div>
                <p class="text-xs font-semibold uppercase tracking-wider text-cyan-400">Direct Contact & Credentials</p>
                <p class="font-display font-bold text-base">V-SmartLock Home Automation Services</p>
              </div>
            </div>

            <!-- Clickable Phone Numbers with One-Tap Copy -->
            <div class="space-y-2.5 text-sm">
              <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl bg-slate-800/80 border border-slate-700/70">
                <div class="flex items-center gap-2.5 min-w-0">
                  <svg class="w-4 h-4 text-cyan-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                  </svg>
                  <div class="flex flex-wrap items-center gap-1.5 text-xs sm:text-sm font-semibold">
                    <a href="tel:09764827830" class="hover:text-cyan-300 transition-colors">09764827830</a>
                    <span class="text-slate-500">/</span>
                    <a href="tel:09685919616" class="hover:text-cyan-300 transition-colors">09685919616</a>
                  </div>
                </div>
                <button type="button" onclick="copyText('09764827830 / 09685919616', this)" class="px-2.5 py-1 rounded-lg bg-slate-700 hover:bg-cyan-600 text-[11px] font-semibold text-white shrink-0 transition-colors">
                  Copy
                </button>
              </div>

              <!-- Clickable Email with One-Tap Copy -->
              <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl bg-slate-800/80 border border-slate-700/70">
                <div class="flex items-center gap-2.5 min-w-0">
                  <svg class="w-4 h-4 text-indigo-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                  </svg>
                  <a href="mailto:vmk.homeautomation@gmail.com" class="text-xs sm:text-sm font-semibold hover:text-cyan-300 transition-colors truncate">
                    vmk.homeautomation@gmail.com
                  </a>
                </div>
                <button type="button" onclick="copyText('vmk.homeautomation@gmail.com', this)" class="px-2.5 py-1 rounded-lg bg-slate-700 hover:bg-indigo-600 text-[11px] font-semibold text-white shrink-0 transition-colors">
                  Copy
                </button>
              </div>
            </div>

            <div class="pt-1 text-xs text-slate-400 flex flex-wrap items-center justify-between gap-2">
              <span>DTI Business Name No. 7358381</span>
              <span>BIR Form 2303 Registered</span>
            </div>
          </div>
        </div>

        <!-- Right Interactive Quote Form -->
        <div class="lg:col-span-7">
          <div class="bg-slate-50 border border-slate-200/90 rounded-3xl p-6 sm:p-10 shadow-soft">
            <form id="quoteForm" class="space-y-6">
              
              <!-- Step 1: Property Type Selector -->
              <div>
                <label class="block text-sm font-bold text-slate-900 mb-3">
                  1. Select Your Property Type
                </label>
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
                  <label class="cursor-pointer">
                    <input type="radio" name="propertyType" value="Residential Home" class="peer sr-only" checked />
                    <div class="p-3 rounded-xl bg-white border border-slate-200 text-center text-xs font-semibold text-slate-700 peer-checked:border-cyan-500 peer-checked:bg-cyan-50 peer-checked:text-cyan-800 transition-all">
                      Residential
                    </div>
                  </label>
                  <label class="cursor-pointer">
                    <input type="radio" name="propertyType" value="Hotel / Resort" class="peer sr-only" />
                    <div class="p-3 rounded-xl bg-white border border-slate-200 text-center text-xs font-semibold text-slate-700 peer-checked:border-cyan-500 peer-checked:bg-cyan-50 peer-checked:text-cyan-800 transition-all">
                      Hotel / Resort
                    </div>
                  </label>
                  <label class="cursor-pointer">
                    <input type="radio" name="propertyType" value="Staycation / Condo" class="peer sr-only" />
                    <div class="p-3 rounded-xl bg-white border border-slate-200 text-center text-xs font-semibold text-slate-700 peer-checked:border-cyan-500 peer-checked:bg-cyan-50 peer-checked:text-cyan-800 transition-all">
                      Staycation / Condo
                    </div>
                  </label>
                  <label class="cursor-pointer">
                    <input type="radio" name="propertyType" value="Contractor / Developer" class="peer sr-only" />
                    <div class="p-3 rounded-xl bg-white border border-slate-200 text-center text-xs font-semibold text-slate-700 peer-checked:border-cyan-500 peer-checked:bg-cyan-50 peer-checked:text-cyan-800 transition-all">
                      Contractor / Dev
                    </div>
                  </label>
                </div>
              </div>

              <!-- Step 2: Desired Services Checkboxes -->
              <div>
                <label class="block text-sm font-bold text-slate-900 mb-3">
                  2. Desired Services & Products
                </label>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                  <label class="flex items-center gap-3 p-3 rounded-xl bg-white border border-slate-200 cursor-pointer hover:border-cyan-400 transition-all">
                    <input type="checkbox" name="services" value="Hotel Locking Systems" class="service-checkbox w-4 h-4 rounded text-cyan-600 focus:ring-cyan-500" />
                    <span class="text-xs sm:text-sm font-medium text-slate-700">Hotel Locking Systems</span>
                  </label>
                  <label class="flex items-center gap-3 p-3 rounded-xl bg-white border border-slate-200 cursor-pointer hover:border-cyan-400 transition-all">
                    <input type="checkbox" name="services" value="Residential Smart Locks" class="service-checkbox w-4 h-4 rounded text-cyan-600 focus:ring-cyan-500" checked />
                    <span class="text-xs sm:text-sm font-medium text-slate-700">Residential Smart Locks</span>
                  </label>
                  <label class="flex items-center gap-3 p-3 rounded-xl bg-white border border-slate-200 cursor-pointer hover:border-cyan-400 transition-all">
                    <input type="checkbox" name="services" value="Home Automation" class="service-checkbox w-4 h-4 rounded text-cyan-600 focus:ring-cyan-500" />
                    <span class="text-xs sm:text-sm font-medium text-slate-700">Home Automation</span>
                  </label>
                  <label class="flex items-center gap-3 p-3 rounded-xl bg-white border border-slate-200 cursor-pointer hover:border-cyan-400 transition-all">
                    <input type="checkbox" name="services" value="Supplier & Distribution" class="service-checkbox w-4 h-4 rounded text-cyan-600 focus:ring-cyan-500" />
                    <span class="text-xs sm:text-sm font-medium text-slate-700">Supplier & Distribution</span>
                  </label>
                  <label class="flex items-center gap-3 p-3 rounded-xl bg-white border border-slate-200 cursor-pointer hover:border-cyan-400 transition-all sm:col-span-2">
                    <input type="checkbox" name="services" value="Technical Services" class="service-checkbox w-4 h-4 rounded text-cyan-600 focus:ring-cyan-500" />
                    <span class="text-xs sm:text-sm font-medium text-slate-700">Technical Services (Installation, Maintenance & 24/7 Support)</span>
                  </label>
                </div>
              </div>

              <!-- Step 3: Contact Details -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="fullName" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Full Name *</label>
                  <input id="fullName" type="text" required placeholder="Juan Dela Cruz" class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-sm text-slate-900 focus:outline-none focus:border-cyan-500 focus:ring-2 focus:ring-cyan-500/20" />
                </div>
                <div>
                  <label for="companyName" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Company / Property Name</label>
                  <input id="companyName" type="text" placeholder="e.g., Horizon Staycation / Residence" class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-sm text-slate-900 focus:outline-none focus:border-cyan-500 focus:ring-2 focus:ring-cyan-500/20" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="contactEmail" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Email Address *</label>
                  <input id="contactEmail" type="email" required placeholder="name@company.com" class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-sm text-slate-900 focus:outline-none focus:border-cyan-500 focus:ring-2 focus:ring-cyan-500/20" />
                </div>
                <div>
                  <label for="contactPhone" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Mobile / Viber Number *</label>
                  <input id="contactPhone" type="tel" required placeholder="+63 9XX XXX XXXX" class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-sm text-slate-900 focus:outline-none focus:border-cyan-500 focus:ring-2 focus:ring-cyan-500/20" />
                </div>
              </div>

              <div>
                <label for="projectNotes" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Location & Project Details</label>
                <textarea id="projectNotes" rows="3" placeholder="Tell us your city/location, estimated number of doors or rooms, and preferred timeline..." class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-sm text-slate-900 focus:outline-none focus:border-cyan-500 focus:ring-2 focus:ring-cyan-500/20"></textarea>
              </div>

              <button type="submit" class="w-full py-4 px-6 rounded-xl bg-gradient-to-r from-cyan-500 to-indigo-600 text-white font-bold text-base shadow-lg hover:shadow-xl hover:brightness-105 active:scale-[0.99] transition-all flex items-center justify-center gap-2">
                <span>Submit Consultation & Quote Request</span>
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3" />
                </svg>
              </button>
            </form>

            <!-- Instant Confirmation Message Box (Hidden until submitted) -->
            <div id="quoteConfirmation" class="hidden mt-6 p-6 rounded-2xl bg-emerald-50 border border-emerald-200 text-emerald-950 space-y-3">
              <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-full bg-emerald-500 text-white flex items-center justify-center shrink-0">
                  <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
                  </svg>
                </div>
                <div>
                  <h4 class="font-display font-bold text-lg text-emerald-900">Inquiry Received!</h4>
                  <p class="text-xs text-emerald-700">Reference ID: <span id="refCode" class="font-mono font-bold">VSL-2026-849</span></p>
                </div>
              </div>
              <p id="confirmationSummary" class="text-sm text-emerald-800 leading-relaxed"></p>
              <button type="button" onclick="resetQuoteForm()" class="text-xs font-bold text-emerald-700 underline hover:text-emerald-900">
                Submit another inquiry
              </button>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- =========================================================
       FOOTER
  ========================================================== -->
  <footer class="bg-slate-950 text-slate-300 border-t border-slate-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-12 gap-10 pb-10 border-b border-slate-800/90">
        
        <!-- Brand Summary -->
        <div class="lg:col-span-5 space-y-4">
          <div class="flex items-center gap-3.5">
            <div class="w-16 h-14 rounded-xl bg-white p-1.5 flex items-center justify-center shadow-md shrink-0">
              <svg class="w-full h-full" aria-label="V-SmartLock Official Logo">
                <use href="#vsmartlock-official-logo"></use>
              </svg>
            </div>
            <div>
              <span class="font-display font-extrabold text-lg text-white block leading-none">
                V-Smart<span class="text-cyan-400">Lock</span>
              </span>
              <span class="text-[10px] font-semibold uppercase tracking-widest text-slate-400 mt-1 block">
                Home Automation Services
              </span>
            </div>
          </div>
          <p class="text-sm text-slate-400 leading-relaxed max-w-md">
            “Smart Security for Smarter Living” — Delivering advanced hotel locking systems, residential smart locks, and integrated home automation backed by 12+ years of industry expertise.
          </p>
          <div class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-slate-900 border border-slate-800 text-xs text-slate-300">
            <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
            <span>DTI Reg. No. 7358381 • BIR Form 2303 Accredited</span>
          </div>
        </div>

        <!-- Quick Links -->
        <div class="lg:col-span-3 space-y-3">
          <h4 class="font-display font-bold text-sm uppercase tracking-wider text-white">Quick Links</h4>
          <ul class="space-y-2.5 text-sm text-slate-400">
            <li><a href="#about" class="hover:text-cyan-400 transition-colors">About & Vision</a></li>
            <li><a href="#services" class="hover:text-cyan-400 transition-colors">Services & Products</a></li>
            <li><a href="#why-us" class="hover:text-cyan-400 transition-colors">Why Choose Us</a></li>
            <li><a href="#accreditation" class="hover:text-cyan-400 transition-colors">DTI & BIR Accreditation</a></li>
            <li><a href="#clients" class="hover:text-cyan-400 transition-colors">Our Clients</a></li>
          </ul>
        </div>

        <!-- Direct Contact & Solutions -->
        <div class="lg:col-span-4 space-y-3">
          <h4 class="font-display font-bold text-sm uppercase tracking-wider text-white">Contact & Inquiries</h4>
          <ul class="space-y-2.5 text-sm text-slate-300">
            <li class="flex items-center gap-2.5">
              <svg class="w-4 h-4 text-cyan-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
              </svg>
              <div>
                <a href="tel:09764827830" class="hover:text-cyan-400 transition-colors font-medium">09764827830</a>
                <span class="text-slate-600 mx-1">/</span>
                <a href="tel:09685919616" class="hover:text-cyan-400 transition-colors font-medium">09685919616</a>
              </div>
            </li>
            <li class="flex items-center gap-2.5">
              <svg class="w-4 h-4 text-indigo-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
              </svg>
              <a href="mailto:vmk.homeautomation@gmail.com" class="hover:text-cyan-400 transition-colors font-medium break-all">
                vmk.homeautomation@gmail.com
              </a>
            </li>
            <li class="flex items-center gap-2.5 text-slate-400 text-xs pt-1">
              <svg class="w-4 h-4 text-emerald-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
              </svg>
              <span>Nationwide Deployment & 24/7 Support across the Philippines</span>
            </li>
          </ul>
        </div>

      </div>

      <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
        <p>© 2026 V-SmartLock Home Automation Services. All rights reserved.</p>
        <p class="text-slate-400">Securing your world, one smart connection at a time.</p>
      </div>
    </div>
  </footer>

  <!-- =========================================================
       INTERACTIVE JAVASCRIPT
  ========================================================== -->
  <script>
    // 0. One-Tap Copy Helper for Phone & Email
    function copyText(text, btn) {
      const tempInput = document.createElement('input');
      tempInput.value = text;
      document.body.appendChild(tempInput);
      tempInput.select();
      document.execCommand('copy');
      document.body.removeChild(tempInput);

      const originalText = btn.textContent;
      btn.textContent = 'Copied!';
      btn.classList.add('bg-emerald-600');
      setTimeout(() => {
        btn.textContent = originalText;
        btn.classList.remove('bg-emerald-600');
      }, 1800);
    }

    // 1. Mobile Menu Toggle
    const mobileMenuBtn = document.getElementById('mobileMenuBtn');
    const mobileMenu = document.getElementById('mobileMenu');
    const menuIconOpen = document.getElementById('menuIconOpen');
    const menuIconClose = document.getElementById('menuIconClose');

    mobileMenuBtn.addEventListener('click', () => {
      const isHidden = mobileMenu.classList.contains('hidden');
      mobileMenu.classList.toggle('hidden', !isHidden);
      menuIconOpen.classList.toggle('hidden', isHidden);
      menuIconClose.classList.toggle('hidden', !isHidden);
    });

    document.querySelectorAll('.mobile-nav-link').forEach(link => {
      link.addEventListener('click', () => {
        mobileMenu.classList.add('hidden');
        menuIconOpen.classList.remove('hidden');
        menuIconClose.classList.add('hidden');
      });
    });

    // 2. Interactive Smart Lock UI Demo in Hero Card
    let isLocked = true;
    const interactiveLockBtn = document.getElementById('interactiveLockBtn');
    const lockBadge = document.getElementById('lockBadge');
    const svgLocked = document.getElementById('svgLocked');
    const svgUnlocked = document.getElementById('svgUnlocked');
    const lockActionHint = document.getElementById('lockActionHint');
    const lockIconWrapper = document.getElementById('lockIconWrapper');

    interactiveLockBtn.addEventListener('click', () => {
      isLocked = !isLocked;
      if (isLocked) {
        svgLocked.classList.remove('hidden');
        svgUnlocked.classList.add('hidden');
        lockActionHint.textContent = 'Tap to Unlock';
        lockBadge.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span> Secured';
        lockBadge.className = 'inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-emerald-500/15 text-emerald-400 border border-emerald-500/30';
        lockIconWrapper.className = 'w-14 h-14 rounded-2xl bg-gradient-to-br from-cyan-500 to-indigo-600 flex items-center justify-center text-white shadow-lg transition-transform group-hover:scale-105';
      } else {
        svgLocked.classList.add('hidden');
        svgUnlocked.classList.remove('hidden');
        lockActionHint.textContent = 'Tap to Lock';
        lockBadge.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-cyan-400"></span> Unlocked';
        lockBadge.className = 'inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-cyan-500/15 text-cyan-300 border border-cyan-500/30';
        lockIconWrapper.className = 'w-14 h-14 rounded-2xl bg-gradient-to-br from-emerald-500 to-teal-600 flex items-center justify-center text-white shadow-lg transition-transform group-hover:scale-105';
      }
    });

    // Interactive Mini Ecosystem Buttons in Hero
    function toggleScene(btn, name) {
      const label = btn.querySelector('.status-label');
      const isActive = btn.classList.toggle('active');
      if (!isActive) {
        btn.style.opacity = '0.55';
        label.textContent = 'Standby';
      } else {
        btn.style.opacity = '1';
        if (name === 'Lighting') label.textContent = 'Auto Scene';
        if (name === 'Climate') label.textContent = '22°C Eco';
        if (name === 'Sensors') label.textContent = 'Armed 24/7';
      }
    }

    // 3. Filter Services Tabs
    function filterServices(category, clickedBtn) {
      document.querySelectorAll('.service-tab').forEach(tab => {
        tab.className = 'service-tab px-4 py-2.5 rounded-xl text-sm font-semibold bg-white text-slate-600 border border-slate-200 hover:border-cyan-500 transition-all';
      });
      clickedBtn.className = 'service-tab active px-4 py-2.5 rounded-xl text-sm font-semibold bg-slate-900 text-white shadow-xs transition-all';

      document.querySelectorAll('.service-card').forEach(card => {
        const categories = card.getAttribute('data-category');
        if (category === 'all' || categories.includes(category)) {
          card.classList.remove('hidden');
        } else {
          card.classList.add('hidden');
        }
      });
    }

    // 4. Filter Clients Tabs
    function filterClients(type, clickedBtn) {
      document.querySelectorAll('.client-tab').forEach(tab => {
        tab.className = 'client-tab px-4 py-2.5 rounded-xl text-sm font-semibold bg-white text-slate-600 border border-slate-200 hover:border-cyan-500 transition-all';
      });
      clickedBtn.className = 'client-tab active px-4 py-2.5 rounded-xl text-sm font-semibold bg-slate-900 text-white shadow-xs transition-all';

      document.querySelectorAll('.client-card').forEach(card => {
        const cardType = card.getAttribute('data-client-type');
        if (type === 'all' || cardType === type) {
          card.classList.remove('hidden');
        } else {
          card.classList.add('hidden');
        }
      });
    }

    // 5. Pre-select Service when clicking "Request Quote for this Service"
    function selectServiceForQuote(serviceName) {
      const checkboxes = document.querySelectorAll('.service-checkbox');
      checkboxes.forEach(cb => {
        cb.checked = (cb.value === serviceName);
      });
      const contactSection = document.getElementById('contact');
      contactSection.scrollIntoView({ behavior: 'smooth' });
      setTimeout(() => {
        document.getElementById('fullName').focus();
      }, 600);
    }

    // 6. Quote Form Submission with Instant Confirmation Feedback
    const quoteForm = document.getElementById('quoteForm');
    const quoteConfirmation = document.getElementById('quoteConfirmation');
    const confirmationSummary = document.getElementById('confirmationSummary');
    const refCode = document.getElementById('refCode');

    quoteForm.addEventListener('submit', function(e) {
      e.preventDefault();
      const name = document.getElementById('fullName').value.trim();
      const property = document.querySelector('input[name="propertyType"]:checked').value;
      const selectedServices = Array.from(document.querySelectorAll('.service-checkbox:checked')).map(cb => cb.value);
      const servicesText = selectedServices.length > 0 ? selectedServices.join(', ') : 'General Smart Security Consultation';

      const randomRef = 'VSL-2026-' + Math.floor(100 + Math.random() * 900);
      refCode.textContent = randomRef;

      confirmationSummary.innerHTML = `Thank you, <strong>${name}</strong>! Our engineering and sales team has logged your <strong>${property}</strong> inquiry for <strong>${servicesText}</strong>. A V-SmartLock specialist will reach out shortly with tailored recommendations and pricing.`;

      quoteForm.classList.add('hidden');
      quoteConfirmation.classList.remove('hidden');
    });

    function resetQuoteForm() {
      quoteForm.reset();
      quoteConfirmation.classList.add('hidden');
      quoteForm.classList.remove('hidden');
    }
  </script>
</body>
</html>
```google-site-verification: google9e8eae98deba4d63.html
