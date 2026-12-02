<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>KISS BURGERS — Keep It Simple and Saucy | Bengaluru</title>

  <!-- Google Fonts: Bungee & Shrikhand for Retro Diner Headers, Fredoka for Playful Subheadings, Plus Jakarta Sans for Body -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Bungee&family=Fredoka:wght@500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Shrikhand&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Tailwind Custom Theme Configuration -->
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            dinerRed: '#D63022',
            dinerRedDark: '#B32418',
            cream: '#FAF3E3',
            creamDark: '#F2E5C9',
            vintageNavy: '#1B365D',
            mustard: '#F4B41A',
            mustardDark: '#D99B0E',
          },
          fontFamily: {
            bungee: ['Bungee', 'cursive'],
            shrikhand: ['Shrikhand', 'cursive'],
            fredoka: ['Fredoka', 'sans-serif'],
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
          },
          boxShadow: {
            retro: '5px 5px 0px 0px #1B365D',
            retroRed: '5px 5px 0px 0px #D63022',
            retroSm: '3px 3px 0px 0px #1B365D',
          },
        },
      },
    };
  </script>

  <!-- Custom Retro Diner CSS -->
  <style>
    body {
      background-color: #FAF3E3;
      color: #1B365D;
      font-family: 'Plus Jakarta Sans', sans-serif;
      overflow-x: hidden;
    }

    /* Authentic Red & Cream Checkered Diner Border Pattern */
    .checkered-border {
      background-color: #FAF3E3;
      background-image:
        linear-gradient(45deg, #D63022 25%, transparent 25%),
        linear-gradient(-45deg, #D63022 25%, transparent 25%),
        linear-gradient(45deg, transparent 75%, #D63022 75%),
        linear-gradient(-45deg, transparent 75%, #D63022 75%);
      background-size: 28px 28px;
      background-position: 0 0, 0 14px, 14px -14px, -14px 0px;
    }

    .checkered-border-sm {
      background-color: #FAF3E3;
      background-image:
        linear-gradient(45deg, #D63022 25%, transparent 25%),
        linear-gradient(-45deg, #D63022 25%, transparent 25%),
        linear-gradient(45deg, transparent 75%, #D63022 75%),
        linear-gradient(-45deg, transparent 75%, #D63022 75%);
      background-size: 18px 18px;
      background-position: 0 0, 0 9px, 9px -9px, -9px 0px;
    }

    /* Subtle Vintage Paper Grain Overlay */
    .vintage-card {
      background-color: #FAF3E3;
      background-image: radial-gradient(rgba(27, 54, 93, 0.04) 1px, transparent 0);
      background-size: 16px 16px;
    }

    /* Retro Text Shadow */
    .text-shadow-retro {
      text-shadow: 3px 3px 0px #1B365D;
    }
    .text-shadow-mustard {
      text-shadow: 3px 3px 0px #F4B41A;
    }

    /* Indian Veg / Non-Veg Symbol Badges */
    .diet-badge {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 16px;
      height: 16px;
      border-radius: 3px;
      border-width: 2px;
      flex-shrink: 0;
    }
    .diet-veg {
      border-color: #15803d;
      background-color: #ffffff;
    }
    .diet-veg::after {
      content: '';
      width: 8px;
      height: 8px;
      border-radius: 9999px;
      background-color: #15803d;
    }
    .diet-nonveg {
      border-color: #b91c1c;
      background-color: #ffffff;
    }
    .diet-nonveg::after {
      content: '';
      width: 8px;
      height: 8px;
      border-radius: 9999px;
      background-color: #b91c1c;
    }

    /* Stamp Pop Animation for Student Pass */
    @keyframes stampPop {
      0% { transform: scale(1.6) rotate(-18deg); opacity: 0; }
      60% { transform: scale(0.92) rotate(-8deg); opacity: 1; }
      100% { transform: scale(1) rotate(-10deg); opacity: 1; }
    }
    .stamp-active {
      animation: stampPop 0.35s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #FAF3E3;
    }
    ::-webkit-scrollbar-thumb {
      background: #D63022;
      border-radius: 4px;
    }
  </style>
</head>
<body class="antialiased selection:bg-mustard selection:text-vintageNavy">

  <!-- =====================================================================
       1. STICKY NAVBAR
       ===================================================================== -->
  <header class="sticky top-0 z-40 bg-cream/95 backdrop-blur-md border-b-4 border-dinerRed shadow-sm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-20">
        <!-- Brand Vintage Badge -->
        <a href="#home" class="flex items-center gap-2.5 group">
          <div class="w-11 h-11 rounded-full bg-dinerRed border-2 border-vintageNavy flex items-center justify-center shadow-retroSm group-hover:rotate-6 transition-transform">
            <!-- Retro Burger Icon SVG -->
            <svg class="w-6 h-6 text-cream" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
              <path d="M4 10C4 6.686 7.582 4 12 4s8 2.686 8 6H4zm0 2h16a1 1 0 0 1 0 2H4a1 1 0 0 1 0-2zm1 4h14a1 1 0 0 1 1 1v1a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2v-1a1 1 0 0 1 1-1z"/>
            </svg>
          </div>
          <div class="leading-none">
            <span class="block font-shrikhand text-2xl sm:text-3xl text-vintageNavy tracking-wide group-hover:text-dinerRed transition-colors">KISS BURGERS</span>
            <span class="block text-[11px] font-fredoka font-semibold uppercase tracking-widest text-dinerRed">Keep It Simple &amp; Saucy</span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden lg:flex items-center gap-6 font-fredoka font-semibold text-base text-vintageNavy">
          <a href="#home" class="hover:text-dinerRed transition-colors">Home</a>
          <a href="#about" class="hover:text-dinerRed transition-colors">About</a>
          <a href="#menu" class="hover:text-dinerRed transition-colors">Menu</a>
          <a href="#student-pass" class="hover:text-dinerRed transition-colors">Student Pass</a>
          <a href="#locations" class="hover:text-dinerRed transition-colors">Locations</a>
          <a href="#contact" class="hover:text-dinerRed transition-colors">Contact</a>
        </nav>

        <!-- Action Buttons: Call + Cart + Mobile Hamburger -->
        <div class="flex items-center gap-2 sm:gap-3">
          <a href="tel:+918123099819" class="hidden sm:inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-mustard text-vintageNavy font-fredoka font-bold text-sm border-2 border-vintageNavy shadow-retroSm hover:-translate-y-0.5 transition-transform">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
            </svg>
            <span>+91 81230 99819</span>
          </a>

          <!-- Interactive Cart Drawer Trigger -->
          <button id="open-cart-btn" type="button" class="relative inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-dinerRed text-cream font-fredoka font-bold text-sm border-2 border-vintageNavy shadow-retroSm hover:bg-dinerRedDark hover:-translate-y-0.5 transition-all" aria-label="Open Cart">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
            </svg>
            <span class="hidden md:inline">Cart</span>
            <span id="cart-count-badge" class="inline-flex items-center justify-center min-w-[22px] h-[22px] px-1 text-xs font-extrabold rounded-full bg-mustard text-vintageNavy border border-vintageNavy">0</span>
          </button>

          <!-- Mobile Menu Button -->
          <button id="mobile-menu-btn" type="button" class="lg:hidden p-2 rounded-xl border-2 border-vintageNavy bg-creamDark text-vintageNavy" aria-label="Toggle Menu">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Dropdown Navigation -->
    <div id="mobile-menu" class="hidden lg:hidden bg-cream border-t-2 border-dashed border-vintageNavy px-4 pt-3 pb-5 space-y-2 font-fredoka font-semibold text-vintageNavy">
      <a href="#home" class="mobile-nav-link block py-2 px-3 rounded-lg hover:bg-creamDark">Home</a>
      <a href="#about" class="mobile-nav-link block py-2 px-3 rounded-lg hover:bg-creamDark">About Us</a>
      <a href="#menu" class="mobile-nav-link block py-2 px-3 rounded-lg hover:bg-creamDark">Interactive Menu</a>
      <a href="#student-pass" class="mobile-nav-link block py-2 px-3 rounded-lg hover:bg-creamDark">Kiss Club Student Pass</a>
      <a href="#locations" class="mobile-nav-link block py-2 px-3 rounded-lg hover:bg-creamDark">Locations &amp; Delivery</a>
      <a href="#contact" class="mobile-nav-link block py-2 px-3 rounded-lg hover:bg-creamDark">Contact &amp; Catering</a>
      <a href="tel:+918123099819" class="block mt-2 text-center py-2.5 px-4 rounded-xl bg-mustard text-vintageNavy border-2 border-vintageNavy font-bold">Call +91 81230 99819</a>
    </div>
  </header>

  <!-- =====================================================================
       2. HERO SECTION
       ===================================================================== -->
  <section id="home" class="relative overflow-hidden">
    <!-- Top Checkered Diner Border -->
    <div class="h-7 w-full checkered-border border-b-4 border-vintageNavy"></div>

    <div class="bg-dinerRed text-cream relative">
      <!-- Subtle decorative background circles -->
      <div class="absolute -top-24 -right-24 w-96 h-96 rounded-full bg-mustard/15 blur-2xl pointer-events-none"></div>
      <div class="absolute -bottom-24 -left-24 w-80 h-80 rounded-full bg-vintageNavy/25 blur-2xl pointer-events-none"></div>

      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 sm:py-20 relative z-10">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">

          <!-- Left Hero Copy -->
          <div class="lg:col-span-7 text-center lg:text-left">
            <!-- Fresh & Halal Tags -->
            <div class="inline-flex flex-wrap items-center justify-center lg:justify-start gap-2 mb-5">
              <span class="px-3.5 py-1 rounded-full bg-cream text-vintageNavy font-fredoka font-bold text-xs sm:text-sm border-2 border-vintageNavy shadow-retroSm">
                ✨ Fresh &amp; Homemade
              </span>
              <span class="px-3.5 py-1 rounded-full bg-mustard text-vintageNavy font-fredoka font-bold text-xs sm:text-sm border-2 border-vintageNavy shadow-retroSm">
                ✓ 100% Halal Food
              </span>
              <span class="px-3.5 py-1 rounded-full bg-vintageNavy text-cream font-fredoka font-bold text-xs sm:text-sm border-2 border-cream">
                📍 Bengaluru
              </span>
            </div>

            <!-- Main Headline -->
            <h1 class="font-bungee text-4xl sm:text-5xl lg:text-6xl leading-tight tracking-wide text-cream text-shadow-retro mb-4">
              KEEP IT SIMPLE <br class="hidden sm:inline" />
              <span class="text-mustard">AND SAUCY</span>
            </h1>

            <p class="text-cream/95 text-base sm:text-lg max-w-2xl mx-auto lg:mx-0 font-medium leading-relaxed mb-8">
              Bengaluru’s cheekiest burger joint! Crispy Nashville hot chicken, juicy smash burgers, loaded fries, and 10 house-made pour-on sauces—crafted for Gen Z, students, and late-evening food explorers.
            </p>

            <!-- Hero CTAs -->
            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <a href="#menu" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-4 rounded-2xl bg-mustard text-vintageNavy font-bungee text-base tracking-wide border-2 border-vintageNavy shadow-retro hover:-translate-y-1 transition-transform">
                <span>Explore Menu</span>
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                </svg>
              </a>
              <a href="https://wa.me/918123099819?text=Hi%20Kiss%20Burgers!%20I%27d%20like%20to%20place%20an%20order." target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-4 rounded-2xl bg-cream text-vintageNavy font-fredoka font-bold text-base border-2 border-vintageNavy shadow-retro hover:bg-creamDark hover:-translate-y-1 transition-all">
                <span>Order on WhatsApp (+91 81230 99819)</span>
              </a>
            </div>
          </div>

          <!-- Right Hero Promo Card: Kisseal Alert! -->
          <div class="lg:col-span-5 flex justify-center">
            <div class="w-full max-w-md bg-cream text-vintageNavy rounded-3xl p-6 sm:p-7 border-4 border-vintageNavy shadow-retro relative transform lg:rotate-2 hover:rotate-0 transition-transform duration-300">
              <!-- Floating Badge -->
              <div class="absolute -top-5 -right-3 sm:-right-5 bg-mustard text-vintageNavy font-bungee text-sm sm:text-base px-4 py-2 rounded-2xl border-2 border-vintageNavy shadow-retroSm -rotate-6">
                KISSEAL ALERT! 🔥
              </div>

              <div class="border-2 border-dashed border-dinerRed rounded-2xl p-5 text-center vintage-card">
                <p class="font-fredoka font-bold uppercase tracking-widest text-xs text-dinerRed mb-1">Student &amp; Evening Combo</p>
                <h2 class="font-shrikhand text-3xl text-vintageNavy mb-3">The ₹189/- Deal</h2>

                <!-- Visual Burger + Coffee Illustration -->
                <div class="flex items-center justify-center gap-4 my-4">
                  <div class="w-20 h-20 rounded-2xl bg-mustard/25 border-2 border-vintageNavy flex items-center justify-center text-4xl shadow-retroSm">🍔</div>
                  <span class="font-bungee text-2xl text-dinerRed">+</span>
                  <div class="w-20 h-20 rounded-2xl bg-dinerRed/15 border-2 border-vintageNavy flex items-center justify-center text-4xl shadow-retroSm">🧋</div>
                </div>

                <p class="font-fredoka font-bold text-lg text-vintageNavy">Fried Chicken / Paneer Slider</p>
                <p class="font-fredoka font-semibold text-base text-dinerRed mb-4">+ Chilled Cold Coffee</p>

                <div class="inline-flex items-baseline gap-1 bg-vintageNavy text-mustard px-5 py-2 rounded-xl font-bungee text-2xl mb-4">
                  <span>₹189/-</span>
                  <span class="text-xs font-sans font-semibold text-cream/80">ONLY</span>
                </div>

                <button type="button" onclick="addPromoToCart()" class="w-full py-3 px-4 rounded-xl bg-dinerRed text-cream font-fredoka font-bold text-base border-2 border-vintageNavy shadow-retroSm hover:bg-dinerRedDark active:translate-y-0.5 transition-all">
                  + Add Kisseal Combo to Cart
                </button>
              </div>
            </div>
          </div>

        </div>
      </div>
    </div>

    <!-- Quick Trust Stats Bar (Survey Insights) -->
    <div class="bg-vintageNavy text-cream border-t-4 border-b-4 border-mustard">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-6 text-center">
          <div class="p-2">
            <p class="font-bungee text-2xl sm:text-3xl text-mustard">81%</p>
            <p class="font-fredoka text-xs sm:text-sm text-cream/90 uppercase tracking-wide mt-1">Rated Good / Excellent</p>
          </div>
          <div class="p-2">
            <p class="font-bungee text-2xl sm:text-3xl text-mustard">88%</p>
            <p class="font-fredoka text-xs sm:text-sm text-cream/90 uppercase tracking-wide mt-1">Location Comfort</p>
          </div>
          <div class="p-2">
            <p class="font-bungee text-2xl sm:text-3xl text-mustard">51.7%</p>
            <p class="font-fredoka text-xs sm:text-sm text-cream/90 uppercase tracking-wide mt-1">Word-of-Mouth Recommended</p>
          </div>
          <div class="p-2">
            <p class="font-bungee text-2xl sm:text-3xl text-mustard">65.5%</p>
            <p class="font-fredoka text-xs sm:text-sm text-cream/90 uppercase tracking-wide mt-1">Called Price Fair Value</p>
          </div>
        </div>
      </div>
    </div>

    <!-- Bottom Checkered Diner Border -->
    <div class="h-7 w-full checkered-border border-b-4 border-vintageNavy"></div>
  </section>

  <!-- =====================================================================
       3. ABOUT US SECTION
       ===================================================================== -->
  <section id="about" class="py-16 sm:py-20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
        <!-- Left Story Block -->
        <div class="lg:col-span-7 space-y-5">
          <span class="inline-block px-4 py-1.5 rounded-full bg-dinerRed/10 text-dinerRed font-fredoka font-bold text-sm border-2 border-dinerRed">
            OUR BENGALURU STORY
          </span>
          <h2 class="font-bungee text-3xl sm:text-4xl text-vintageNavy leading-tight">
            BORN ON HOSUR MAIN ROAD. <span class="text-dinerRed">BUILT FOR BOLD CRAVINGS.</span>
          </h2>
          <p class="text-vintageNavy/85 text-base sm:text-lg leading-relaxed">
            <strong>Kiss Burgers</strong> started with one simple philosophy: <em>Keep It Simple and Saucy.</em> What began as a local Bengaluru favorite on <strong>Hosur Main Road</strong>—and expanded into our buzzing evening <strong>Food Truck near Royal Meenakshi Mall</strong>—is now the go-to hangout for urban Gen Z, college students, and young working professionals.
          </p>
          <p class="text-vintageNavy/85 text-base sm:text-lg leading-relaxed">
            From cheeky menu names like <em>Slaw &amp; Order</em>, <em>Hot Chick</em>, and <em>Sticky Kiss</em> to 100% fresh, homemade Halal ingredients, we deliver big diner flavor at fair, student-friendly prices (₹30 to ₹269) without ever cutting corners on taste or quality.
          </p>

          <!-- 4 Audience Pillars from STP -->
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-3">
            <div class="bg-creamDark border-2 border-vintageNavy rounded-2xl p-3 text-center shadow-retroSm">
              <div class="text-2xl mb-1">🍔</div>
              <p class="font-fredoka font-bold text-xs text-vintageNavy">Food Explorers</p>
            </div>
            <div class="bg-creamDark border-2 border-vintageNavy rounded-2xl p-3 text-center shadow-retroSm">
              <div class="text-2xl mb-1">⚡</div>
              <p class="font-fredoka font-bold text-xs text-vintageNavy">Convenience Seekers</p>
            </div>
            <div class="bg-creamDark border-2 border-vintageNavy rounded-2xl p-3 text-center shadow-retroSm">
              <div class="text-2xl mb-1">👯</div>
              <p class="font-fredoka font-bold text-xs text-vintageNavy">Social Diners</p>
            </div>
            <div class="bg-creamDark border-2 border-vintageNavy rounded-2xl p-3 text-center shadow-retroSm">
              <div class="text-2xl mb-1">💸</div>
              <p class="font-fredoka font-bold text-xs text-vintageNavy">Value-Conscious</p>
            </div>
          </div>
        </div>

        <!-- Right Visual Diner Card -->
        <div class="lg:col-span-5">
          <div class="bg-vintageNavy text-cream rounded-3xl p-6 sm:p-8 border-4 border-dinerRed shadow-retro">
            <div class="border-2 border-dashed border-mustard rounded-2xl p-6 space-y-5">
              <h3 class="font-shrikhand text-2xl sm:text-3xl text-mustard">Why Bengaluru Loves Us</h3>
              <ul class="space-y-4 font-medium text-sm sm:text-base">
                <li class="flex items-start gap-3">
                  <span class="w-7 h-7 rounded-full bg-dinerRed text-cream flex items-center justify-center font-bold flex-shrink-0">1</span>
                  <span><strong>Taste Leads the Way:</strong> Freshly battered crispy chicken &amp; paneer, house-smashed patties, and 10 signature sauces.</span>
                </li>
                <li class="flex items-start gap-3">
                  <span class="w-7 h-7 rounded-full bg-mustard text-vintageNavy flex items-center justify-center font-bold flex-shrink-0">2</span>
                  <span><strong>Fair, Honest Pricing:</strong> Mini &amp; Regular burger sizes starting at just ₹99 so everyone can feast.</span>
                </li>
                <li class="flex items-start gap-3">
                  <span class="w-7 h-7 rounded-full bg-cream text-vintageNavy flex items-center justify-center font-bold flex-shrink-0">3</span>
                  <span><strong>Dine-In, Truck, or Delivery:</strong> Grab a bite at Hosur Road, chill at our Royal Meenakshi Mall food truck, or order online.</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       4. INTERACTIVE MENU BOARD
       ===================================================================== -->
  <section id="menu" class="py-12 sm:py-16">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

      <!-- Vintage Menu Board Frame -->
      <div class="rounded-3xl overflow-hidden border-4 border-vintageNavy shadow-retro bg-cream">
        <!-- Top Checkered Strip -->
        <div class="h-6 w-full checkered-border-sm border-b-4 border-vintageNavy"></div>

        <div class="p-5 sm:p-8 lg:p-10 vintage-card">
          <!-- Menu Board Header -->
          <div class="text-center max-w-2xl mx-auto mb-8">
            <div class="inline-block border-2 border-dashed border-dinerRed rounded-full px-6 py-2 bg-cream mb-3">
              <span class="font-shrikhand text-3xl sm:text-4xl text-vintageNavy">KISS BURGERS</span>
            </div>
            <p class="font-fredoka font-bold text-dinerRed uppercase tracking-widest text-sm">✦ Keep It Simple and Saucy ✦</p>
            <p class="text-vintageNavy/75 text-sm mt-2">Pick your favorites, choose Mini or Regular for Burgers, and send your order straight to WhatsApp!</p>
          </div>

          <!-- Filter Controls: Categories + Veg/Non-Veg Toggle -->
          <div class="flex flex-col md:flex-row items-center justify-between gap-4 pb-6 mb-8 border-b-2 border-dashed border-vintageNavy/30">
            <!-- Category Tabs -->
            <div id="category-tabs" class="flex flex-wrap items-center justify-center md:justify-start gap-2">
              <button data-category="all" class="cat-btn active px-4 py-2 rounded-xl font-fredoka font-bold text-sm border-2 border-vintageNavy bg-vintageNavy text-cream transition-all">All</button>
              <button data-category="burgers" class="cat-btn px-4 py-2 rounded-xl font-fredoka font-bold text-sm border-2 border-vintageNavy bg-cream text-vintageNavy hover:bg-mustard transition-all">Burgers</button>
              <button data-category="smash" class="cat-btn px-4 py-2 rounded-xl font-fredoka font-bold text-sm border-2 border-vintageNavy bg-cream text-vintageNavy hover:bg-mustard transition-all">Smash Burgers</button>
              <button data-category="side-kiss" class="cat-btn px-4 py-2 rounded-xl font-fredoka font-bold text-sm border-2 border-vintageNavy bg-cream text-vintageNavy hover:bg-mustard transition-all">Side Kiss</button>
              <button data-category="munchies" class="cat-btn px-4 py-2 rounded-xl font-fredoka font-bold text-sm border-2 border-vintageNavy bg-cream text-vintageNavy hover:bg-mustard transition-all">Munchies</button>
              <button data-category="cold-kisses" class="cat-btn px-4 py-2 rounded-xl font-fredoka font-bold text-sm border-2 border-vintageNavy bg-cream text-vintageNavy hover:bg-mustard transition-all">Cold Kisses</button>
              <button data-category="pour-ons" class="cat-btn px-4 py-2 rounded-xl font-fredoka font-bold text-sm border-2 border-vintageNavy bg-cream text-vintageNavy hover:bg-mustard transition-all">Pour-Ons (₹30)</button>
            </div>

            <!-- Veg / Non-Veg Filter -->
            <div class="flex items-center gap-1.5 bg-creamDark p-1.5 rounded-xl border-2 border-vintageNavy">
              <button data-diet="all" class="diet-btn px-3 py-1.5 rounded-lg font-fredoka font-bold text-xs bg-vintageNavy text-cream transition-all">All</button>
              <button data-diet="veg" class="diet-btn px-3 py-1.5 rounded-lg font-fredoka font-bold text-xs text-vintageNavy hover:bg-cream transition-all flex items-center gap-1.5">
                <span class="diet-badge diet-veg"></span> Veg
              </button>
              <button data-diet="nonveg" class="diet-btn px-3 py-1.5 rounded-lg font-fredoka font-bold text-xs text-vintageNavy hover:bg-cream transition-all flex items-center gap-1.5">
                <span class="diet-badge diet-nonveg"></span> Non-Veg
              </button>
            </div>
          </div>

          <!-- Dynamic Menu Grid (Populated via JS) -->
          <div id="menu-container" class="space-y-10">
            <!-- Rendered by JavaScript -->
          </div>
        </div>

        <!-- Bottom Checkered Strip -->
        <div class="h-6 w-full checkered-border-sm border-t-4 border-vintageNavy"></div>
      </div>

    </div>
  </section>

  <!-- =====================================================================
       5. KISS CLUB STUDENT PASS (INTERACTIVE DIGITAL PUNCH CARD)
       ===================================================================== -->
  <section id="student-pass" class="py-16 sm:py-20 bg-mustard/20 border-y-4 border-vintageNavy">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="bg-cream rounded-3xl border-4 border-vintageNavy shadow-retro p-6 sm:p-10 relative overflow-hidden">
        <!-- Corner Ribbon -->
        <div class="inline-block px-4 py-1 rounded-full bg-dinerRed text-cream font-fredoka font-bold text-xs uppercase tracking-wider mb-4">
          🎓 Exclusive for Bengaluru Students &amp; Regulars
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
          <div class="lg:col-span-6 space-y-4">
            <h2 class="font-bungee text-3xl sm:text-4xl text-vintageNavy leading-tight">
              KISS CLUB <span class="text-dinerRed">STUDENT PASS</span>
            </h2>
            <p class="text-vintageNavy/85 text-base leading-relaxed">
              Love our burgers? Collect <strong>5 visit stamps</strong> at our Hosur Road outlet or Royal Meenakshi Mall food truck and unlock a <strong>FREE Side Kiss</strong> (Fries, French Kiss, or Sticky Kiss) on your 5th visit!
            </p>
            <div class="flex flex-wrap gap-3 pt-2">
              <button id="claim-stamp-btn" type="button" class="px-6 py-3.5 rounded-xl bg-dinerRed text-cream font-bungee text-sm tracking-wide border-2 border-vintageNavy shadow-retroSm hover:bg-dinerRedDark active:translate-y-0.5 transition-all">
                + Claim Visit Stamp
              </button>
              <button id="reset-stamp-btn" type="button" class="px-4 py-3.5 rounded-xl bg-creamDark text-vintageNavy font-fredoka font-bold text-sm border-2 border-vintageNavy hover:bg-mustard transition-all">
                Reset Card
              </button>
            </div>
            <p id="stamp-status-msg" class="font-fredoka font-semibold text-sm text-vintageNavy min-h-[24px]">
              Tap "Claim Visit Stamp" to try out the digital punch card! (0/5 stamps)
            </p>
          </div>

          <!-- Digital Punch Card Visual -->
          <div class="lg:col-span-6">
            <div class="bg-vintageNavy text-cream rounded-2xl p-5 sm:p-6 border-4 border-dinerRed shadow-retroSm">
              <div class="flex items-center justify-between border-b-2 border-dashed border-cream/30 pb-3 mb-5">
                <div>
                  <span class="font-shrikhand text-xl text-mustard">Kiss Club</span>
                  <span class="block text-[11px] uppercase tracking-widest text-cream/80">Digital Loyalty Punch Card</span>
                </div>
                <span class="px-3 py-1 rounded-lg bg-mustard text-vintageNavy font-bungee text-xs">5TH = FREE!</span>
              </div>

              <!-- 5 Stamp Circles -->
              <div id="stamp-grid" class="grid grid-cols-5 gap-2 sm:gap-3 mb-5">
                <!-- Rendered by JS -->
              </div>

              <!-- Reward Banner (Revealed at 5 Stamps) -->
              <div id="reward-banner" class="hidden bg-mustard text-vintageNavy rounded-xl p-3.5 text-center border-2 border-cream">
                <p class="font-bungee text-sm sm:text-base">🎉 FREE SIDE KISS UNLOCKED!</p>
                <p class="font-fredoka text-xs sm:text-sm font-semibold mt-0.5">Show this screen at the counter or mention #KISSCLUB on WhatsApp!</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       6. LOCATIONS & DELIVERY SECTION
       ===================================================================== -->
  <section id="locations" class="py-16 sm:py-20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-2xl mx-auto mb-12">
        <span class="inline-block px-4 py-1.5 rounded-full bg-dinerRed/10 text-dinerRed font-fredoka font-bold text-sm border-2 border-dinerRed mb-3">
          FIND US IN BENGALURU
        </span>
        <h2 class="font-bungee text-3xl sm:text-4xl text-vintageNavy">TWO SPOTS. ONE SAUCY VIBE.</h2>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-8 mb-10">
        <!-- Card 1: Hosur Main Road Outlet -->
        <div class="bg-cream rounded-3xl p-6 sm:p-8 border-4 border-vintageNavy shadow-retro flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="px-3.5 py-1 rounded-full bg-dinerRed text-cream font-fredoka font-bold text-xs uppercase">Dine-In &amp; Walk-Up</span>
              <span class="text-2xl">🏪</span>
            </div>
            <h3 class="font-bungee text-2xl text-vintageNavy mb-2">Hosur Main Road Outlet</h3>
            <p class="text-vintageNavy/80 font-medium mb-4">
              Our flagship retro diner spot on Hosur Main Road, Bengaluru. Pop in with friends for freshly fried burgers, loaded fries, and cold coffee.
            </p>
            <div class="space-y-2 text-sm font-semibold text-vintageNavy border-t-2 border-dashed border-vintageNavy/20 pt-4">
              <p>📍 Hosur Main Road, Bengaluru, Karnataka</p>
              <p>🕒 Open Daily: 12:00 PM – 11:00 PM</p>
              <p>📞 <a href="tel:+918123099819" class="text-dinerRed hover:underline">+91 81230 99819</a></p>
            </div>
          </div>
          <a href="https://maps.google.com/?q=Kiss+Burgers+Hosur+Main+Road+Bengaluru" target="_blank" rel="noopener noreferrer" class="mt-6 inline-flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-vintageNavy text-cream font-fredoka font-bold text-sm hover:bg-dinerRed transition-colors">
            Open in Google Maps →
          </a>
        </div>

        <!-- Card 2: Royal Meenakshi Mall Food Truck -->
        <div class="bg-cream rounded-3xl p-6 sm:p-8 border-4 border-vintageNavy shadow-retro flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="px-3.5 py-1 rounded-full bg-mustard text-vintageNavy font-fredoka font-bold text-xs uppercase border border-vintageNavy">Evening Hangout Truck</span>
              <span class="text-2xl">🚚</span>
            </div>
            <h3 class="font-bungee text-2xl text-vintageNavy mb-2">Royal Meenakshi Mall Food Truck</h3>
            <p class="text-vintageNavy/80 font-medium mb-4">
              Spot our glowing red-and-white checkered food truck near Royal Meenakshi Mall! The ultimate post-college and late-evening street-food vibe.
            </p>
            <div class="space-y-2 text-sm font-semibold text-vintageNavy border-t-2 border-dashed border-vintageNavy/20 pt-4">
              <p>📍 Near Royal Meenakshi Mall, Bannerghatta Rd, Bengaluru</p>
              <p>🕒 Evening Hours: 5:00 PM – 11:30 PM</p>
              <p>📞 <a href="tel:+918123099819" class="text-dinerRed hover:underline">+91 81230 99819</a></p>
            </div>
          </div>
          <a href="https://maps.google.com/?q=Royal+Meenakshi+Mall+Bengaluru" target="_blank" rel="noopener noreferrer" class="mt-6 inline-flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-vintageNavy text-cream font-fredoka font-bold text-sm hover:bg-dinerRed transition-colors">
            Open in Google Maps →
          </a>
        </div>
      </div>

      <!-- Online Delivery Banner: Swiggy & Zomato -->
      <div class="bg-vintageNavy text-cream rounded-3xl p-6 sm:p-8 border-4 border-mustard shadow-retro flex flex-col lg:flex-row items-center justify-between gap-6">
        <div class="text-center lg:text-left">
          <span class="inline-block px-3 py-1 rounded-full bg-mustard text-vintageNavy font-fredoka font-bold text-xs uppercase mb-2">Evening &amp; Weekend Combos Live</span>
          <h3 class="font-bungee text-2xl sm:text-3xl text-cream">CRAVING AT HOME? ORDER ONLINE!</h3>
          <p class="text-cream/85 text-sm sm:text-base mt-1">Get hot, crispy Kiss Burgers delivered straight to your doorstep across Bengaluru.</p>
        </div>
        <div class="flex flex-wrap items-center justify-center gap-4">
          <a href="https://www.swiggy.com" target="_blank" rel="noopener noreferrer" class="px-6 py-3.5 rounded-xl bg-[#FC8019] text-white font-bungee text-sm tracking-wide border-2 border-cream hover:-translate-y-0.5 transition-transform">
            Order on Swiggy
          </a>
          <a href="https://www.zomato.com" target="_blank" rel="noopener noreferrer" class="px-6 py-3.5 rounded-xl bg-[#E23744] text-white font-bungee text-sm tracking-wide border-2 border-cream hover:-translate-y-0.5 transition-transform">
            Order on Zomato
          </a>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       7. CONTACT & INQUIRY SECTION
       ===================================================================== -->
  <section id="contact" class="py-16 sm:py-20 bg-creamDark/60 border-t-4 border-vintageNavy">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">

        <!-- Left Contact Info Card -->
        <div class="lg:col-span-5 bg-dinerRed text-cream rounded-3xl p-6 sm:p-8 border-4 border-vintageNavy shadow-retro">
          <h2 class="font-bungee text-3xl text-mustard mb-3">SAY HI TO KISS!</h2>
          <p class="text-cream/90 text-base mb-6">
            Planning a college fest, birthday party, office lunch, or just want to pre-order for pickup? Reach out directly—we respond super fast!
          </p>

          <div class="space-y-4">
            <a href="tel:+918123099819" class="flex items-center gap-4 p-4 rounded-2xl bg-cream text-vintageNavy border-2 border-vintageNavy shadow-retroSm hover:-translate-y-0.5 transition-transform">
              <div class="w-12 h-12 rounded-xl bg-mustard flex items-center justify-center text-2xl border-2 border-vintageNavy">📞</div>
              <div>
                <span class="block text-xs font-fredoka font-bold uppercase text-dinerRed">Call Us Directly</span>
                <span class="font-bungee text-lg sm:text-xl">+91 81230 99819</span>
              </div>
            </a>

            <a href="https://wa.me/918123099819?text=Hi%20Kiss%20Burgers!%20I%20have%20an%20inquiry." target="_blank" rel="noopener noreferrer" class="flex items-center gap-4 p-4 rounded-2xl bg-[#25D366] text-vintageNavy border-2 border-vintageNavy shadow-retroSm hover:-translate-y-0.5 transition-transform">
              <div class="w-12 h-12 rounded-xl bg-cream flex items-center justify-center text-2xl border-2 border-vintageNavy">💬</div>
              <div>
                <span class="block text-xs font-fredoka font-bold uppercase text-vintageNavy">WhatsApp Order &amp; Chat</span>
                <span class="font-bungee text-lg sm:text-xl">+91 81230 99819</span>
              </div>
            </a>
          </div>
        </div>

        <!-- Right Catering / Party / Feedback Inquiry Form -->
        <div class="lg:col-span-7 bg-cream rounded-3xl p-6 sm:p-8 border-4 border-vintageNavy shadow-retro">
          <h3 class="font-bungee text-2xl text-vintageNavy mb-1">Catering, Party Orders &amp; Feedback</h3>
          <p class="text-vintageNavy/75 text-sm mb-6">Drop your details below and our team will get back to you shortly.</p>

          <form id="inquiry-form" class="space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label for="inq-name" class="block font-fredoka font-bold text-sm text-vintageNavy mb-1">Your Name *</label>
                <input id="inq-name" type="text" required placeholder="e.g. Aarav Sharma" class="w-full px-4 py-3 rounded-xl bg-white border-2 border-vintageNavy focus:outline-none focus:ring-2 focus:ring-dinerRed font-medium" />
              </div>
              <div>
                <label for="inq-phone" class="block font-fredoka font-bold text-sm text-vintageNavy mb-1">Phone Number *</label>
                <input id="inq-phone" type="tel" required placeholder="+91 98765 43210" class="w-full px-4 py-3 rounded-xl bg-white border-2 border-vintageNavy focus:outline-none focus:ring-2 focus:ring-dinerRed font-medium" />
              </div>
            </div>

            <div>
              <label for="inq-type" class="block font-fredoka font-bold text-sm text-vintageNavy mb-1">Inquiry Type</label>
              <select id="inq-type" class="w-full px-4 py-3 rounded-xl bg-white border-2 border-vintageNavy focus:outline-none focus:ring-2 focus:ring-dinerRed font-medium">
                <option value="Party / Bulk Order">Party / College Fest Bulk Order</option>
                <option value="Food Truck Catering">Food Truck Pop-up / Catering</option>
                <option value="Customer Feedback">Customer Feedback</option>
                <option value="General Question">General Question</option>
              </select>
            </div>

            <div>
              <label for="inq-message" class="block font-fredoka font-bold text-sm text-vintageNavy mb-1">Message *</label>
              <textarea id="inq-message" rows="3" required placeholder="Tell us about your event, preferred burgers, or feedback..." class="w-full px-4 py-3 rounded-xl bg-white border-2 border-vintageNavy focus:outline-none focus:ring-2 focus:ring-dinerRed font-medium"></textarea>
            </div>

            <button type="submit" class="w-full py-3.5 px-6 rounded-xl bg-vintageNavy text-mustard font-bungee text-base tracking-wide border-2 border-vintageNavy shadow-retroSm hover:bg-dinerRed hover:text-cream transition-all">
              Send Inquiry →
            </button>
          </form>

          <!-- Instant Confirmation Message -->
          <div id="inquiry-confirmation" class="hidden mt-5 p-4 rounded-2xl bg-green-100 border-2 border-green-700 text-green-900 font-fredoka font-semibold text-sm">
            ✅ Thank you! Your inquiry has been received. Our Kiss Burgers team will reach out to you shortly (or call us anytime at +91 81230 99819).
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- =====================================================================
       9. FOOTER WITH CHECKERED BORDER
       ===================================================================== -->
  <footer class="bg-vintageNavy text-cream">
    <div class="h-6 w-full checkered-border-sm border-y-4 border-vintageNavy"></div>
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
      <div class="flex flex-col md:flex-row items-center justify-between gap-6">
        <div class="text-center md:text-left">
          <span class="font-shrikhand text-3xl text-mustard">KISS BURGERS</span>
          <p class="font-fredoka text-sm text-cream/80 mt-1">Keep It Simple and Saucy • Hosur Main Road &amp; Royal Meenakshi Mall, Bengaluru</p>
        </div>

        <div class="flex flex-wrap items-center justify-center gap-5 font-fredoka font-semibold text-sm">
          <a href="#home" class="hover:text-mustard transition-colors">Home</a>
          <a href="#about" class="hover:text-mustard transition-colors">About</a>
          <a href="#menu" class="hover:text-mustard transition-colors">Menu</a>
          <a href="#student-pass" class="hover:text-mustard transition-colors">Student Pass</a>
          <a href="#locations" class="hover:text-mustard transition-colors">Locations</a>
          <a href="#contact" class="hover:text-mustard transition-colors">Contact</a>
        </div>
      </div>

      <div class="border-t border-cream/20 mt-8 pt-6 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-cream/70">
        <p>© 2026 Kiss Burgers Bengaluru. All rights reserved.</p>
        <p>Direct Orders &amp; Inquiries: <a href="tel:+918123099819" class="text-mustard font-bold hover:underline">+91 81230 99819</a></p>
      </div>
    </div>
  </footer>

  <!-- =====================================================================
       8. INTERACTIVE SLIDE-OUT CART DRAWER
       ===================================================================== -->
  <div id="cart-overlay" class="fixed inset-0 bg-vintageNavy/60 backdrop-blur-xs z-50 hidden transition-opacity"></div>

  <aside id="cart-drawer" class="fixed top-0 right-0 h-full w-full max-w-md bg-cream z-50 transform translate-x-full transition-transform duration-300 ease-out border-l-4 border-vintageNavy flex flex-col shadow-2xl">
    <!-- Drawer Header -->
    <div class="p-5 bg-dinerRed text-cream border-b-4 border-vintageNavy flex items-center justify-between">
      <div>
        <h3 class="font-bungee text-xl tracking-wide">YOUR SAUCY CART</h3>
        <p class="font-fredoka text-xs text-cream/90">Order directly via WhatsApp (+91 81230 99819)</p>
      </div>
      <button id="close-cart-btn" type="button" class="w-9 h-9 rounded-xl bg-cream text-vintageNavy font-bold text-xl border-2 border-vintageNavy flex items-center justify-center hover:bg-mustard transition-colors" aria-label="Close Cart">
        ✕
      </button>
    </div>

    <!-- Cart Items List -->
    <div id="cart-items-container" class="flex-1 overflow-y-auto p-5 space-y-3">
      <!-- Rendered by JavaScript -->
    </div>

    <!-- Drawer Footer -->
    <div class="p-5 bg-creamDark border-t-4 border-vintageNavy space-y-4">
      <div class="flex items-center justify-between font-bungee text-xl text-vintageNavy">
        <span>TOTAL</span>
        <span id="cart-total-price" class="text-dinerRed">₹0</span>
      </div>
      <button id="whatsapp-order-btn" type="button" class="w-full py-4 px-5 rounded-2xl bg-[#25D366] text-vintageNavy font-bungee text-base tracking-wide border-2 border-vintageNavy shadow-retroSm hover:brightness-95 active:translate-y-0.5 transition-all flex items-center justify-center gap-2">
        <span>Send Order via WhatsApp</span>
      </button>
    </div>
  </aside>

  <!-- Toast Notification Container (No alert() used!) -->
  <div id="toast-container" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 pointer-events-none"></div>

  <!-- =====================================================================
       JAVASCRIPT: MENU DATA, FILTERS, STUDENT PASS, CART & WHATSAPP ORDER
       ===================================================================== -->
  <script>
    // 1. EXACT KISS BURGERS MENU DATA
    const MENU_CATEGORIES = [
      {
        id: 'burgers',
        title: 'BURGERS',
        subtitle: 'Choose Mini or Regular • Available in Crispy Chicken or Paneer',
        hasSizeSelector: true,
        items: [
          {
            id: 'slaw-order',
            name: 'Slaw & Order',
            desc: 'Fried Chicken / Paneer, slaw and pickles.',
            diet: ['veg', 'nonveg'],
            prices: { Mini: 99, Regular: 149 }
          },
          {
            id: 'hot-chick',
            name: 'Hot Chick',
            desc: 'Nashville Hot Chicken / Paneer, ranch, lettuce, gochujang sauce and jalapeños.',
            diet: ['veg', 'nonveg'],
            prices: { Mini: 129, Regular: 189 }
          },
          {
            id: 'yes-honey',
            name: 'Yes Honey!!',
            desc: 'Fried Chicken / Paneer, honey mustard, lettuce, tomato and onion.',
            diet: ['veg', 'nonveg'],
            prices: { Mini: 139, Regular: 199 }
          },
          {
            id: 'kiss-tell',
            name: 'Kiss & Tell',
            desc: 'Buffalo sauce, ranch, lettuce, caramelized onion and cheese.',
            diet: ['veg', 'nonveg'],
            prices: { Mini: 149, Regular: 229 }
          }
        ]
      },
      {
        id: 'smash',
        title: 'SMASH CHICKEN BURGERS',
        subtitle: 'Juicy Double-Seared Smash Patties',
        hasSizeSelector: false,
        items: [
          {
            id: 'haus-burger',
            name: 'Haus Burger',
            desc: 'Haus sauce, pickles, lettuce, onion and cheese.',
            diet: ['nonveg'],
            price: 249
          },
          {
            id: 'rodeo',
            name: 'Rodeo',
            desc: 'Batter fried onion rings, cheddar cheese, BBQ sauce and pickles.',
            diet: ['nonveg'],
            price: 269
          }
        ]
      },
      {
        id: 'side-kiss',
        title: 'SIDE KISS',
        subtitle: 'Crispy Golden Fries & Loaded Classics',
        hasSizeSelector: false,
        items: [
          {
            id: 'fries',
            name: 'Fries',
            desc: 'Golden fries with sea salt.',
            diet: ['veg'],
            price: 99
          },
          {
            id: 'french-kiss',
            name: 'French Kiss',
            desc: 'Golden fries with Kiss seasoning.',
            diet: ['veg'],
            price: 109
          },
          {
            id: 'sticky-kiss',
            name: 'Sticky Kiss',
            desc: 'Peri Peri Fries with Cheese Sauce.',
            diet: ['veg'],
            price: 139
          },
          {
            id: 'make-out',
            name: 'Make Out',
            desc: 'BBQ sauce, crispy onion, smoked mayo.',
            diet: ['veg'],
            price: 149
          }
        ]
      },
      {
        id: 'munchies',
        title: 'MUNCHIES',
        subtitle: 'Crunchy Strips, Rolls & Saucy Wings',
        hasSizeSelector: false,
        items: [
          {
            id: 'xoxo',
            name: 'XOXO (3pcs)',
            desc: 'Deep fried chicken strips with BOOM BOOM Sauce.',
            diet: ['nonveg'],
            price: 129
          },
          {
            id: 'second-bite',
            name: 'Second Bite',
            desc: 'Fried chicken / paneer roll, lettuce, mayo, chipotle mayo.',
            diet: ['veg', 'nonveg'],
            price: 139
          },
          {
            id: 'wings',
            name: 'Wings',
            desc: 'Tossed in your choice of Buffalo, BBQ, BING BONG, or YES HONEY.',
            diet: ['nonveg'],
            price: 199
          }
        ]
      },
      {
        id: 'cold-kisses',
        title: 'COLD KISSES',
        subtitle: 'Chilled Drinks & Sweet Treats',
        hasSizeSelector: false,
        items: [
          { id: 'coca-cola', name: 'Coca Cola', desc: 'Chilled classic cola.', diet: ['veg'], price: 40 },
          { id: 'sprite', name: 'Sprite', desc: 'Crisp lemon-lime refresher.', diet: ['veg'], price: 40 },
          { id: 'red-velvet', name: 'Red Velvet Cup Cake', desc: 'Soft & creamy bite-sized treat.', diet: ['veg'], price: 30 },
          { id: 'brownie', name: 'Brownie', desc: 'Rich, fudgy chocolate brownie.', diet: ['veg'], price: 69 }
        ]
      },
      {
        id: 'pour-ons',
        title: 'POUR-ONS (₹30 EACH)',
        subtitle: 'Dip It, Pour It, Keep It Saucy!',
        isPourOn: true,
        items: [
          { id: 'po-buffalo', name: 'Buffalo Sauce', diet: ['veg'], price: 30 },
          { id: 'po-bbq', name: 'BBQ Sauce', diet: ['veg'], price: 30 },
          { id: 'po-garlic', name: 'Garlic Aioli', diet: ['veg'], price: 30 },
          { id: 'po-boomboom', name: 'BoomBoom Sauce', diet: ['veg'], price: 30 },
          { id: 'po-bingbong', name: 'Bing Bong Sauce', diet: ['veg'], price: 30 },
          { id: 'po-honey', name: 'Honey Mustard', diet: ['veg'], price: 30 },
          { id: 'po-gochujang', name: 'Gochujang Sauce', diet: ['veg'], price: 30 },
          { id: 'po-chipotle', name: 'Chipotle Sauce', diet: ['veg'], price: 30 },
          { id: 'po-haus', name: 'Haus Sauce', diet: ['veg'], price: 30 },
          { id: 'po-thaichilli', name: 'Thai Chilli', diet: ['veg'], price: 30 }
        ]
      }
    ];

    // App State
    let activeCategory = 'all';
    let activeDiet = 'all';
    let selectedSizes = {}; // Tracks Mini/Regular per burger item
    let cart = [];
    let stampCount = 0;

    // 2. TOAST NOTIFICATION HELPER
    function showToast(message) {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');
      toast.className = 'mb-2 px-5 py-3 rounded-2xl bg-vintageNavy text-mustard font-fredoka font-bold text-sm border-2 border-mustard shadow-retroSm transition-all';
      toast.textContent = message;
      container.innerHTML = '';
      container.appendChild(toast);
      setTimeout(() => {
        toast.style.opacity = '0';
        setTimeout(() => toast.remove(), 300);
      }, 2200);
    }

    // 3. RENDER MENU BOARD
    function renderDietBadges(dietArray) {
      return dietArray
        .map(d => `<span class="diet-badge ${d === 'veg' ? 'diet-veg' : 'diet-nonveg'}" title="${d === 'veg' ? 'Veg' : 'Non-Veg'}"></span>`)
        .join('');
    }

    function renderMenu() {
      const container = document.getElementById('menu-container');
      container.innerHTML = '';

      const filteredCategories = MENU_CATEGORIES.filter(cat => activeCategory === 'all' || cat.id === activeCategory);

      let totalItemsRendered = 0;

      filteredCategories.forEach(cat => {
        const matchingItems = cat.items.filter(item => activeDiet === 'all' || item.diet.includes(activeDiet));
        if (matchingItems.length === 0) return;

        totalItemsRendered += matchingItems.length;

        const sectionEl = document.createElement('div');
        sectionEl.className = 'space-y-4';

        // Category Header
        sectionEl.innerHTML = `
          <div class="flex flex-col sm:flex-row sm:items-end justify-between border-b-2 border-dashed border-dinerRed pb-2">
            <h3 class="font-bungee text-2xl text-vintageNavy tracking-wide">${cat.title}</h3>
            <span class="font-fredoka text-xs sm:text-sm font-semibold text-dinerRed">${cat.subtitle}</span>
          </div>
        `;

        // Pour-Ons Compact Pill Grid
        if (cat.isPourOn) {
          const grid = document.createElement('div');
          grid.className = 'grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-3';
          matchingItems.forEach(item => {
            const card = document.createElement('div');
            card.className = 'bg-white rounded-2xl p-3 border-2 border-vintageNavy flex flex-col justify-between gap-2 hover:border-dinerRed transition-colors';
            card.innerHTML = `
              <div class="flex items-center justify-between gap-1">
                <span class="font-fredoka font-bold text-sm text-vintageNavy">${item.name}</span>
                ${renderDietBadges(item.diet)}
              </div>
              <div class="flex items-center justify-between mt-1">
                <span class="font-bungee text-sm text-dinerRed">₹${item.price}</span>
                <button type="button" onclick="addToCart('${item.id}', '${item.name}', ${item.price})" class="px-2.5 py-1 rounded-lg bg-mustard text-vintageNavy font-fredoka font-bold text-xs border border-vintageNavy hover:bg-dinerRed hover:text-cream transition-colors">
                  + Add
                </button>
              </div>
            `;
            grid.appendChild(card);
          });
          sectionEl.appendChild(grid);
        } else {
          // Standard Menu Cards Grid
          const grid = document.createElement('div');
          grid.className = 'grid grid-cols-1 md:grid-cols-2 gap-4';

          matchingItems.forEach(item => {
            if (cat.hasSizeSelector && !selectedSizes[item.id]) {
              selectedSizes[item.id] = 'Regular';
            }
            const currentSize = selectedSizes[item.id];
            const displayPrice = cat.hasSizeSelector ? item.prices[currentSize] : item.price;

            const card = document.createElement('div');
            card.className = 'bg-white rounded-2xl p-4 sm:p-5 border-2 border-vintageNavy shadow-retroSm flex flex-col justify-between gap-3';

            let sizeSelectorHTML = '';
            if (cat.hasSizeSelector) {
              sizeSelectorHTML = `
                <div class="inline-flex rounded-xl bg-creamDark p-1 border border-vintageNavy/30">
                  <button type="button" onclick="setSize('${item.id}', 'Mini')" class="px-2.5 py-1 rounded-lg font-fredoka font-bold text-xs transition-all ${currentSize === 'Mini' ? 'bg-vintageNavy text-cream' : 'text-vintageNavy hover:bg-cream'}">
                    Mini ₹${item.prices.Mini}
                  </button>
                  <button type="button" onclick="setSize('${item.id}', 'Regular')" class="px-2.5 py-1 rounded-lg font-fredoka font-bold text-xs transition-all ${currentSize === 'Regular' ? 'bg-vintageNavy text-cream' : 'text-vintageNavy hover:bg-cream'}">
                    Regular ₹${item.prices.Regular}
                  </button>
                </div>
              `;
            }

            const cartItemId = cat.hasSizeSelector ? `${item.id}-${currentSize}` : item.id;
            const cartItemName = cat.hasSizeSelector ? `${item.name} (${currentSize})` : item.name;

            card.innerHTML = `
              <div>
                <div class="flex items-start justify-between gap-2">
                  <div class="flex items-center gap-2 flex-wrap">
                    <h4 class="font-fredoka font-bold text-lg text-vintageNavy">${item.name}</h4>
                    <div class="flex items-center gap-1">${renderDietBadges(item.diet)}</div>
                  </div>
                  <span class="font-bungee text-lg text-dinerRed flex-shrink-0">₹${displayPrice}</span>
                </div>
                <p class="text-sm text-vintageNavy/75 mt-1 leading-snug">${item.desc}</p>
              </div>

              <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-dashed border-vintageNavy/20">
                ${sizeSelectorHTML || '<span class="text-xs font-fredoka font-semibold text-vintageNavy/60">Freshly Made</span>'}
                <button type="button" onclick="addToCart('${cartItemId}', '${cartItemName.replace(/'/g, "\\'")}', ${displayPrice})" class="px-4 py-2 rounded-xl bg-dinerRed text-cream font-fredoka font-bold text-sm border-2 border-vintageNavy hover:bg-dinerRedDark active:translate-y-0.5 transition-all">
                  + Add to Cart
                </button>
              </div>
            `;
            grid.appendChild(card);
          });

          sectionEl.appendChild(grid);
        }

        container.appendChild(sectionEl);
      });

      if (totalItemsRendered === 0) {
        container.innerHTML = `
          <div class="text-center py-10 font-fredoka text-vintageNavy/70">
            No items match this filter. Try selecting "All" to see the full saucy menu!
          </div>
        `;
      }
    }

    function setSize(itemId, size) {
      selectedSizes[itemId] = size;
      renderMenu();
    }

    // 4. CART LOGIC & WHATSAPP ORDER INTEGRATION
    function addToCart(id, name, price) {
      const existing = cart.find(i => i.id === id);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ id, name, price, qty: 1 });
      }
      updateCartUI();
      showToast(`Added ${name} to cart! 🍔`);
    }

    function addPromoToCart() {
      addToCart('kisseal-189', 'Kisseal Alert Combo (Slider + Cold Coffee)', 189);
      openCart();
    }

    function updateQty(id, delta) {
      const idx = cart.findIndex(i => i.id === id);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const countBadge = document.getElementById('cart-count-badge');
      const itemsContainer = document.getElementById('cart-items-container');
      const totalEl = document.getElementById('cart-total-price');

      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

      countBadge.textContent = totalQty;
      totalEl.textContent = `₹${totalPrice}`;

      if (cart.length === 0) {
        itemsContainer.innerHTML = `
          <div class="text-center py-14 space-y-3">
            <div class="text-5xl">🍔</div>
            <p class="font-fredoka font-bold text-lg text-vintageNavy">Your cart is empty!</p>
            <p class="text-sm text-vintageNavy/70">Add some crispy burgers, loaded fries, or pour-on sauces to get started.</p>
          </div>
        `;
        return;
      }

      itemsContainer.innerHTML = cart
        .map(
          item => `
          <div class="bg-white rounded-2xl p-3.5 border-2 border-vintageNavy flex items-center justify-between gap-3">
            <div class="min-w-0">
              <p class="font-fredoka font-bold text-sm text-vintageNavy truncate">${item.name}</p>
              <p class="font-bungee text-xs text-dinerRed">₹${item.price} × ${item.qty} = ₹${item.price * item.qty}</p>
            </div>
            <div class="flex items-center gap-2 flex-shrink-0">
              <button type="button" onclick="updateQty('${item.id}', -1)" class="w-8 h-8 rounded-lg bg-creamDark border-2 border-vintageNavy font-bold text-vintageNavy hover:bg-dinerRed hover:text-cream transition-colors">−</button>
              <span class="font-fredoka font-bold text-sm w-5 text-center">${item.qty}</span>
              <button type="button" onclick="updateQty('${item.id}', 1)" class="w-8 h-8 rounded-lg bg-mustard border-2 border-vintageNavy font-bold text-vintageNavy hover:bg-dinerRed hover:text-cream transition-colors">+</button>
            </div>
          </div>
        `
        )
        .join('');
    }

    // Drawer Open / Close
    const cartDrawer = document.getElementById('cart-drawer');
    const cartOverlay = document.getElementById('cart-overlay');

    function openCart() {
      cartOverlay.classList.remove('hidden');
      cartDrawer.classList.remove('translate-x-full');
    }

    function closeCart() {
      cartOverlay.classList.add('hidden');
      cartDrawer.classList.add('translate-x-full');
    }

    document.getElementById('open-cart-btn').addEventListener('click', openCart);
    document.getElementById('close-cart-btn').addEventListener('click', closeCart);
    cartOverlay.addEventListener('click', closeCart);

    // Send Order via WhatsApp
    document.getElementById('whatsapp-order-btn').addEventListener('click', () => {
      if (cart.length === 0) {
        showToast('Add at least one item to your cart first!');
        return;
      }
      const total = cart.reduce((sum, item) => sum + item.price * item.qty, 0);
      let lines = ['*New Order — KISS BURGERS* 🍔', ''];
      cart.forEach(item => {
        lines.push(`• ${item.name} × ${item.qty} — ₹${item.price * item.qty}`);
      });
      lines.push('');
      lines.push(`*Total: ₹${total}*`);
      lines.push('Location: Bengaluru (Pickup / Delivery)');

      const encoded = encodeURIComponent(lines.join('\n'));
      window.open(`https://wa.me/918123099819?text=${encoded}`, '_blank', 'noopener,noreferrer');
    });

    // 5. KISS CLUB STUDENT PASS (DIGITAL PUNCH CARD)
    function renderStamps() {
      const grid = document.getElementById('stamp-grid');
      const msg = document.getElementById('stamp-status-msg');
      const rewardBanner = document.getElementById('reward-banner');
      grid.innerHTML = '';

      for (let i = 1; i <= 5; i++) {
        const isStamped = i <= stampCount;
        const circle = document.createElement('div');
        circle.className = `aspect-square rounded-full border-2 border-dashed flex flex-col items-center justify-center text-center transition-all ${
          isStamped
            ? 'bg-mustard border-cream text-vintageNavy stamp-active'
            : 'bg-vintageNavy border-cream/40 text-cream/50'
        }`;
        circle.innerHTML = isStamped
          ? `<span class="text-xl sm:text-2xl">💋</span><span class="font-bungee text-[9px] leading-none mt-0.5">KISS</span>`
          : `<span class="font-bungee text-sm">${i}</span>`;
        grid.appendChild(circle);
      }

      if (stampCount === 0) {
        msg.textContent = 'Tap "Claim Visit Stamp" to try out the digital punch card! (0/5 stamps)';
        rewardBanner.classList.add('hidden');
      } else if (stampCount < 5) {
        msg.textContent = `Awesome! You have ${stampCount}/5 stamps. Only ${5 - stampCount} more visit(s) for a Free Side Kiss!`;
        rewardBanner.classList.add('hidden');
      } else {
        msg.textContent = '🎉 5/5 Stamps Complete! Your Free Side Kiss is ready to redeem!';
        rewardBanner.classList.remove('hidden');
      }
    }

    document.getElementById('claim-stamp-btn').addEventListener('click', () => {
      if (stampCount < 5) {
        stampCount += 1;
        renderStamps();
        if (stampCount === 5) {
          showToast('🎉 Free Side Kiss Unlocked!');
        }
      } else {
        showToast('Card is already full! Enjoy your Free Side Kiss!');
      }
    });

    document.getElementById('reset-stamp-btn').addEventListener('click', () => {
      stampCount = 0;
      renderStamps();
    });

    // 6. CATEGORY & DIET FILTER LISTENERS
    document.querySelectorAll('.cat-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.cat-btn').forEach(b => {
          b.classList.remove('bg-vintageNavy', 'text-cream');
          b.classList.add('bg-cream', 'text-vintageNavy');
        });
        btn.classList.remove('bg-cream', 'text-vintageNavy');
        btn.classList.add('bg-vintageNavy', 'text-cream');
        activeCategory = btn.dataset.category;
        renderMenu();
      });
    });

    document.querySelectorAll('.diet-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.diet-btn').forEach(b => {
          b.classList.remove('bg-vintageNavy', 'text-cream');
          b.classList.add('text-vintageNavy');
        });
        btn.classList.add('bg-vintageNavy', 'text-cream');
        activeDiet = btn.dataset.diet;
        renderMenu();
      });
    });

    // 7. MOBILE MENU TOGGLE
    const mobileMenuBtn = document.getElementById('mobile-menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    mobileMenuBtn.addEventListener('click', () => {
      mobileMenu.classList.toggle('hidden');
    });
    document.querySelectorAll('.mobile-nav-link').forEach(link => {
      link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
    });

    // 8. INQUIRY FORM HANDLER
    document.getElementById('inquiry-form').addEventListener('submit', e => {
      e.preventDefault();
      document.getElementById('inquiry-confirmation').classList.remove('hidden');
      e.target.reset();
      showToast('Inquiry sent to Kiss Burgers! 🍔');
    });

    // INITIAL RENDER
    renderMenu();
    renderStamps();
    updateCartUI();
  </script>
</body>
</html>
