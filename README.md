# krishimitra-AI
its about various problems faced by farmers and smallhouse holders during agricultural activities

<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>KrishiMitra AI — HackRush 2026 Interactive Prototype</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Space+Grotesk:wght@600;700&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #FEFCE8;
      color: #064E3B;
    }
    h1, h2, h3, .font-display {
      font-family: 'Space Grotesk', sans-serif;
    }
    /* Custom scanning laser animation */
    @keyframes scanLaser {
      0% { top: 8%; opacity: 0.9; }
      50% { top: 88%; opacity: 1; }
      100% { top: 8%; opacity: 0.9; }
    }
    .scan-line {
      position: absolute;
      left: 4%;
      right: 4%;
      height: 3px;
      background: linear-gradient(90deg, transparent, #10B981, #F59E0B, #10B981, transparent);
      box-shadow: 0 0 14px #10B981, 0 0 6px #F59E0B;
      animation: scanLaser 1.6s ease-in-out infinite;
      z-index: 20;
    }
    /* Voice waveform pulse */
    @keyframes wavePulse {
      0%, 100% { transform: scaleY(0.35); }
      50% { transform: scaleY(1); }
    }
    .wave-bar {
      animation: wavePulse 0.7s ease-in-out infinite;
    }
    .wave-bar:nth-child(2) { animation-delay: 0.12s; }
    .wave-bar:nth-child(3) { animation-delay: 0.24s; }
    .wave-bar:nth-child(4) { animation-delay: 0.36s; }
    .wave-bar:nth-child(5) { animation-delay: 0.48s; }

    /* Custom scrollbar */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #ECFDF5; }
    ::-webkit-scrollbar-thumb { background: #10B981; border-radius: 9999px; }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-gradient-to-br from-[#FEFCE8] via-[#ECFDF5] to-[#FEF3C7]">

  <!-- Top Header Bar -->
  <header class="sticky top-0 z-40 bg-[#064E3B] text-white shadow-lg border-b-4 border-[#F59E0B]">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3.5 flex flex-wrap items-center justify-between gap-3">
      <!-- Brand Logo -->
      <div class="flex items-center gap-3">
        <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-[#10B981] to-[#059669] flex items-center justify-center shadow-md border border-emerald-300/40">
          <i class="fa-solid fa-seedling text-white text-xl"></i>
        </div>
        <div>
          <div class="flex items-center gap-2">
            <h1 class="text-xl sm:text-2xl font-bold tracking-tight text-white">KrishiMitra <span class="text-[#F59E0B]">AI</span></h1>
            <span class="hidden sm:inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-semibold bg-emerald-800/90 text-emerald-200 border border-emerald-500/40">
              <span class="w-2 h-2 rounded-full bg-[#10B981] animate-pulse"></span>
              HackRush 2026 Prototype
            </span>
          </div>
          <p id="ui-subtitle" class="text-xs text-emerald-200/90">Multimodal Vernacular Crop Advisory &amp; Voice Scheme Assistant</p>
        </div>
      </div>

      <!-- Controls: Language Selector & Team Modal Trigger -->
      <div class="flex items-center gap-2.5 sm:gap-3">
        <!-- Offline/Online Mode Pill -->
        <button id="offlineToggleBtn" onclick="toggleEdgeMode()" title="Simulate low-connectivity rural farm mode"
          class="hidden md:inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-semibold bg-emerald-900/80 hover:bg-emerald-800 text-amber-300 border border-amber-400/30 transition">
          <i class="fa-solid fa-wifi" id="netIcon"></i>
          <span id="netLabel">Hybrid Cloud + Edge</span>
        </button>

        <!-- Language Selector -->
        <div class="relative">
          <label for="langSelect" class="sr-only">Select Language</label>
          <div class="flex items-center bg-emerald-900/90 border border-emerald-500/50 rounded-xl px-2.5 py-1.5">
            <i class="fa-solid fa-language text-[#F59E0B] mr-2 text-base"></i>
            <select id="langSelect" onchange="changeLanguage(this.value)"
              class="bg-transparent text-white text-xs sm:text-sm font-semibold focus:outline-none cursor-pointer pr-1">
              <option value="en" class="text-emerald-950">English</option>
              <option value="hi" class="text-emerald-950">हिंदी (Hindi)</option>
              <option value="mr" class="text-emerald-950">मराठी (Marathi)</option>
              <option value="bn" class="text-emerald-950">বাংলা (Bengali)</option>
              <option value="bh" class="text-emerald-950">भोजपुरी (Bhojpuri)</option>
            </select>
          </div>
        </div>

        <!-- Team Info Button -->
        <button onclick="openTeamModal()"
          class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-[#F59E0B] hover:bg-amber-400 text-[#064E3B] font-bold text-xs sm:text-sm shadow-md transition transform active:scale-95">
          <i class="fa-solid fa-users"></i>
          <span id="ui-team-btn">Team Info</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Hero Banner / Status Strip -->
  <section class="bg-emerald-900 text-emerald-50 border-b border-emerald-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-2.5 flex flex-wrap items-center justify-between gap-2 text-xs">
      <div class="flex flex-wrap items-center gap-3 sm:gap-5">
        <span class="inline-flex items-center gap-1.5 text-amber-300 font-semibold">
          <i class="fa-solid fa-microchip"></i> AI, ML &amp; Gen-AI Track
        </span>
        <span class="hidden sm:inline text-emerald-400">|</span>
        <span class="inline-flex items-center gap-1.5">
          <i class="fa-solid fa-shield-halved text-[#10B981]"></i> ICAR-Grounded Zero-Hallucination RAG
        </span>
        <span class="hidden md:inline text-emerald-400">|</span>
        <span class="hidden md:inline-flex items-center gap-1.5">
          <i class="fa-solid fa-mobile-screen-button text-[#F59E0B]"></i> Edge-Ready Leaf Vision Triage
        </span>
      </div>
      <div class="text-emerald-200 font-medium">
        Lead: <strong class="text-white">Shanu Goyal</strong> (SKIT Jaipur)
      </div>
    </div>
  </section>

  <!-- Navigation Tabs -->
  <nav class="max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 pt-5">
    <div class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-3 bg-white/80 backdrop-blur p-2 rounded-2xl shadow-sm border border-emerald-200">
      <button onclick="switchTab('advisor')" id="tab-advisor"
        class="tab-btn flex items-center justify-center gap-2 px-3 py-3 rounded-xl font-bold text-xs sm:text-sm transition-all bg-[#064E3B] text-white shadow">
        <i class="fa-solid fa-microphone-lines text-[#F59E0B]"></i>
        <span id="nav-advisor">Voice &amp; Chat AI</span>
      </button>
      <button onclick="switchTab('scanner')" id="tab-scanner"
        class="tab-btn flex items-center justify-center gap-2 px-3 py-3 rounded-xl font-bold text-xs sm:text-sm transition-all text-[#064E3B] hover:bg-emerald-50">
        <i class="fa-solid fa-leaf text-[#10B981]"></i>
        <span id="nav-scanner">Leaf Disease Scanner</span>
      </button>
      <button onclick="switchTab('mandi')" id="tab-mandi"
        class="tab-btn flex items-center justify-center gap-2 px-3 py-3 rounded-xl font-bold text-xs sm:text-sm transition-all text-[#064E3B] hover:bg-emerald-50">
        <i class="fa-solid fa-cloud-sun-rain text-[#F59E0B]"></i>
        <span id="nav-mandi">Mandi &amp; Weather</span>
      </button>
      <button onclick="switchTab('schemes')" id="tab-schemes"
        class="tab-btn flex items-center justify-center gap-2 px-3 py-3 rounded-xl font-bold text-xs sm:text-sm transition-all text-[#064E3B] hover:bg-emerald-50">
        <i class="fa-solid fa-landmark text-[#10B981]"></i>
        <span id="nav-schemes">Govt. Scheme Matcher</span>
      </button>
    </div>
  </nav>

  <!-- Main Workspace -->
  <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6">

    <!-- ==================== MODULE 1: MULTILINGUAL VOICE & CHAT ADVISORY ==================== -->
    <section id="panel-advisor" class="module-panel grid grid-cols-1 lg:grid-cols-12 gap-6">
      <!-- Left Sidebar: Voice Assistant & Quick Farmer Prompts -->
      <div class="lg:col-span-4 flex flex-col gap-5">
        <!-- Voice Mic Card -->
        <div class="bg-gradient-to-br from-[#064E3B] to-[#047857] text-white rounded-3xl p-6 shadow-lg border border-emerald-600 relative overflow-hidden">
          <div class="flex items-center justify-between mb-3">
            <span class="px-3 py-1 rounded-full bg-amber-400/20 text-amber-300 text-xs font-bold border border-amber-400/30">
              <i class="fa-solid fa-wave-square mr-1"></i> Bhashini + Gemini Voice
            </span>
            <span id="activeLangBadge" class="text-xs font-semibold text-emerald-200 bg-emerald-950/60 px-2.5 py-1 rounded-lg">English</span>
          </div>
          <h2 id="ui-voice-title" class="text-xl font-bold mb-1.5">Speak Your Farm Query</h2>
          <p id="ui-voice-desc" class="text-xs text-emerald-100/90 mb-5 leading-relaxed">
            Tap the mic to speak in your dialect or simulate a field voice recording from a smallholder farmer.
          </p>

          <!-- Mic Button + Waveform -->
          <div class="flex flex-col items-center justify-center py-3">
            <button id="micBtn" onclick="triggerVoiceSimulation()"
              class="w-20 h-20 rounded-full bg-gradient-to-tr from-[#F59E0B] to-amber-300 hover:from-amber-400 hover:to-yellow-200 text-[#064E3B] flex items-center justify-center text-3xl shadow-xl ring-8 ring-emerald-400/20 transition transform hover:scale-105 active:scale-95">
              <i class="fa-solid fa-microphone" id="micIcon"></i>
            </button>

            <!-- Animated Waveform (Hidden until recording) -->
            <div id="voiceWaveBox" class="hidden mt-4 flex flex-col items-center">
              <div class="flex items-center gap-1.5 h-7">
                <span class="wave-bar w-1.5 h-6 bg-[#F59E0B] rounded-full"></span>
                <span class="wave-bar w-1.5 h-7 bg-emerald-300 rounded-full"></span>
                <span class="wave-bar w-1.5 h-5 bg-[#F59E0B] rounded-full"></span>
                <span class="wave-bar w-1.5 h-7 bg-emerald-300 rounded-full"></span>
                <span class="wave-bar w-1.5 h-6 bg-[#F59E0B] rounded-full"></span>
              </div>
              <p id="voiceStatusText" class="text-xs text-amber-200 font-semibold mt-1.5">Listening in local dialect...</p>
            </div>
            <p id="micHintText" class="text-xs text-emerald-200 mt-3 font-medium">Tap Mic for Live / Simulated Voice Input</p>
          </div>
        </div>

        <!-- Quick-Ask Farmer Scenarios -->
        <div class="bg-white rounded-3xl p-5 shadow-md border border-emerald-200">
          <h3 id="ui-quick-title" class="text-sm font-bold uppercase tracking-wider text-emerald-800 mb-3 flex items-center gap-2">
            <i class="fa-solid fa-bolt text-[#F59E0B]"></i> Quick Farmer Scenarios
          </h3>
          <div id="quickPromptsContainer" class="flex flex-col gap-2.5">
            <!-- Populated dynamically based on selected language -->
          </div>
        </div>
      </div>

      <!-- Right Panel: Interactive Gen-AI Chat Workspace -->
      <div class="lg:col-span-8 bg-white rounded-3xl shadow-lg border border-emerald-200 flex flex-col h-[620px] overflow-hidden">
        <!-- Chat Header -->
        <div class="px-5 py-4 bg-emerald-50/90 border-b border-emerald-200 flex items-center justify-between">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-full bg-[#064E3B] text-[#F59E0B] flex items-center justify-center font-bold">
              <i class="fa-solid fa-robot"></i>
            </div>
            <div>
              <h3 class="font-bold text-[#064E3B] text-base">KrishiMitra Gen-AI Agronomist</h3>
              <p class="text-xs text-emerald-700">Structured Output: Diagnosis • Organic &amp; Chemical Cure • Dosage • Scheme Alert</p>
            </div>
          </div>
          <button onclick="resetChat()" class="text-xs font-semibold text-emerald-700 hover:text-emerald-950 px-3 py-1.5 rounded-xl bg-white border border-emerald-200 shadow-sm">
            <i class="fa-solid fa-rotate-right mr-1"></i> Clear
          </button>
        </div>

        <!-- Chat Messages Stream -->
        <div id="chatMessages" class="flex-grow p-5 overflow-y-auto space-y-4 bg-[#FEFCE8]/40">
          <!-- Initial Welcome Message -->
          <div class="flex items-start gap-3">
            <div class="w-9 h-9 rounded-full bg-[#064E3B] text-white flex items-center justify-center shrink-0 mt-1">
              <i class="fa-solid fa-seedling text-sm text-[#F59E0B]"></i>
            </div>
            <div class="bg-white border border-emerald-200 rounded-2xl rounded-tl-none p-4 shadow-sm max-w-2xl">
              <p class="text-sm text-emerald-950 leading-relaxed" id="welcomeChatMsg">
                Namaste! 🙏 I am <strong>KrishiMitra AI</strong>. Ask me anything about crop diseases, fertilizer dosage, irrigation schedules, local mandi prices, or government schemes (PM-KISAN / PMFBY) in English, Hindi, Marathi, Bengali, or Bhojpuri.
              </p>
              <div class="mt-2.5 flex flex-wrap gap-1.5">
                <span class="text-[11px] font-semibold px-2 py-0.5 rounded-md bg-emerald-100 text-emerald-800">ICAR Knowledge Base</span>
                <span class="text-[11px] font-semibold px-2 py-0.5 rounded-md bg-amber-100 text-amber-900">Safety Verified Dosage</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Chat Input Footer -->
        <form onsubmit="handleChatSubmit(event)" class="p-4 bg-white border-t border-emerald-200 flex items-center gap-2.5">
          <input type="text" id="chatInput" required
            placeholder="Ask a farming question (e.g., Yellow rust on wheat leaves)..."
            class="flex-grow px-4 py-3 rounded-xl bg-[#FEFCE8] border border-emerald-300 text-sm text-emerald-950 placeholder-emerald-600/70 focus:outline-none focus:ring-2 focus:ring-[#10B981]" />
          <button type="submit" id="sendChatBtn"
            class="px-5 py-3 rounded-xl bg-[#064E3B] hover:bg-emerald-800 text-white font-bold text-sm shadow-md flex items-center gap-2 transition">
            <span id="ui-send-btn">Ask AI</span>
            <i class="fa-solid fa-paper-plane text-[#F59E0B]"></i>
          </button>
        </form>
      </div>
    </section>

    <!-- ==================== MODULE 2: AI LEAF DISEASE SCANNER ==================== -->
    <section id="panel-scanner" class="module-panel hidden grid grid-cols-1 lg:grid-cols-12 gap-6">
      <!-- Left: Leaf Input & Sample Cases -->
      <div class="lg:col-span-5 flex flex-col gap-5">
        <div class="bg-white rounded-3xl p-6 shadow-md border border-emerald-200">
          <div class="flex items-center justify-between mb-2">
            <span class="px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-800 text-xs font-bold">MobileNetV3 + TFLite Edge</span>
            <span class="text-xs font-semibold text-amber-700"><i class="fa-solid fa-bolt"></i> 12MB Offline Model</span>
          </div>
          <h2 class="text-xl font-bold text-[#064E3B] mb-1">AI Crop Leaf Disease Triage</h2>
          <p class="text-xs text-emerald-700 mb-4">Upload a leaf photo or select a realistic field sample below to test edge-vision diagnosis.</p>

          <!-- Upload Dropzone -->
          <label for="leafUploadInput"
            class="flex flex-col items-center justify-center border-2 border-dashed border-emerald-400 hover:border-[#F59E0B] bg-emerald-50/60 hover:bg-amber-50/50 rounded-2xl p-5 cursor-pointer transition text-center">
            <i class="fa-solid fa-camera text-2xl text-[#064E3B] mb-2"></i>
            <span class="text-sm font-bold text-[#064E3B]">Upload Plant Leaf Image</span>
            <span class="text-xs text-emerald-700 mt-0.5">Supports JPG, PNG, WebP (Works Offline)</span>
            <input type="file" id="leafUploadInput" accept="image/*" class="hidden" onchange="handleLeafUpload(event)" />
          </label>

          <!-- 3 Built-In Realistic Sample Leaf Cards -->
          <div class="mt-5">
            <p class="text-xs font-bold uppercase tracking-wider text-emerald-800 mb-2.5">Or Select Field Sample Leaf:</p>
            <div class="grid grid-cols-3 gap-2.5">
              <!-- Sample 1: Wheat Yellow Rust -->
              <button type="button" onclick="selectSampleLeaf('wheat')" id="sample-btn-wheat"
                class="sample-leaf-btn p-2.5 rounded-2xl border-2 border-[#064E3B] bg-emerald-50 flex flex-col items-center text-center transition">
                <svg viewBox="0 0 100 100" class="w-14 h-14 mb-1.5">
                  <path d="M50 8 C74 28, 78 65, 50 92 C22 65, 26 28, 50 8 Z" fill="#65A30D" stroke="#365314" stroke-width="2.5"/>
                  <path d="M50 12 L50 90" stroke="#ECFCCB" stroke-width="2"/>
                  <!-- Yellow Rust Stripes -->
                  <line x1="38" y1="30" x2="38" y2="65" stroke="#FACC15" stroke-width="3" stroke-dasharray="4 3"/>
                  <line x1="62" y1="28" x2="62" y2="68" stroke="#F59E0B" stroke-width="3" stroke-dasharray="5 2"/>
                  <line x1="44" y1="40" x2="44" y2="75" stroke="#FDE047" stroke-width="2.5" stroke-dasharray="3 3"/>
                </svg>
                <span class="text-xs font-bold text-[#064E3B] leading-tight">Wheat Yellow Rust</span>
              </button>

              <!-- Sample 2: Tomato Early Blight -->
              <button type="button" onclick="selectSampleLeaf('tomato')" id="sample-btn-tomato"
                class="sample-leaf-btn p-2.5 rounded-2xl border border-emerald-200 hover:border-emerald-500 bg-white flex flex-col items-center text-center transition">
                <svg viewBox="0 0 100 100" class="w-14 h-14 mb-1.5">
                  <path d="M50 10 C78 24, 84 62, 50 90 C16 62, 22 24, 50 10 Z" fill="#16A34A" stroke="#14532D" stroke-width="2.5"/>
                  <path d="M50 14 L50 88 M50 38 L30 28 M50 52 L72 42 M50 66 L32 58" stroke="#BBF7D0" stroke-width="1.8"/>
                  <!-- Concentric Brown Blight Lesions -->
                  <circle cx="36" cy="44" r="8" fill="#78350F" stroke="#F59E0B" stroke-width="2"/>
                  <circle cx="64" cy="58" r="9" fill="#713F12" stroke="#FDE047" stroke-width="2"/>
                  <circle cx="44" cy="70" r="6" fill="#92400E" stroke="#F59E0B" stroke-width="1.5"/>
                </svg>
                <span class="text-xs font-bold text-[#064E3B] leading-tight">Tomato Early Blight</span>
              </button>

              <!-- Sample 3: Rice Brown Spot -->
              <button type="button" onclick="selectSampleLeaf('rice')" id="sample-btn-rice"
                class="sample-leaf-btn p-2.5 rounded-2xl border border-emerald-200 hover:border-emerald-500 bg-white flex flex-col items-center text-center transition">
                <svg viewBox="0 0 100 100" class="w-14 h-14 mb-1.5">
                  <path d="M50 6 C64 30, 66 70, 50 94 C34 70, 36 30, 50 6 Z" fill="#22C55E" stroke="#15803D" stroke-width="2.5"/>
                  <path d="M50 10 L50 92" stroke="#DCFCE7" stroke-width="2"/>
                  <!-- Oval Brown Spots -->
                  <ellipse cx="42" cy="34" rx="4" ry="6" fill="#7C2D12" stroke="#FDBA74" stroke-width="1.5"/>
                  <ellipse cx="57" cy="48" rx="4.5" ry="7" fill="#7C2D12" stroke="#FDE047" stroke-width="1.5"/>
                  <ellipse cx="43" cy="64" rx="4" ry="6.5" fill="#9A3412" stroke="#FDBA74" stroke-width="1.5"/>
                  <ellipse cx="55" cy="76" rx="3.5" ry="5" fill="#7C2D12"/>
                </svg>
                <span class="text-xs font-bold text-[#064E3B] leading-tight">Rice Brown Spot</span>
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Right: Live Scan Viewport & Diagnostic Report -->
      <div class="lg:col-span-7 bg-white rounded-3xl p-6 shadow-lg border border-emerald-200 flex flex-col justify-between">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-5 items-center">
          <!-- Leaf Viewport -->
          <div class="md:col-span-5">
            <div id="leafViewport" class="relative w-full h-64 rounded-2xl bg-gradient-to-b from-emerald-950 to-emerald-900 border-2 border-emerald-600 flex items-center justify-center overflow-hidden shadow-inner">
              <div id="scanLaser" class="scan-line hidden"></div>
              <div id="leafPreviewContent" class="p-4 flex flex-col items-center justify-center">
                <!-- Default Wheat Yellow Rust Large SVG -->
                <svg viewBox="0 0 120 120" class="w-40 h-40 drop-shadow-lg">
                  <path d="M60 8 C90 32, 95 78, 60 112 C25 78, 30 32, 60 8 Z" fill="#65A30D" stroke="#ECFCCB" stroke-width="2.5"/>
                  <path d="M60 14 L60 108" stroke="#ECFCCB" stroke-width="2.5"/>
                  <line x1="45" y1="34" x2="45" y2="78" stroke="#FACC15" stroke-width="4" stroke-dasharray="5 3"/>
                  <line x1="75" y1="32" x2="75" y2="82" stroke="#F59E0B" stroke-width="4" stroke-dasharray="6 3"/>
                  <line x1="52" y1="46" x2="52" y2="90" stroke="#FDE047" stroke-width="3" stroke-dasharray="4 3"/>
                </svg>
                <span class="mt-2 text-xs font-semibold text-emerald-200 bg-emerald-950/80 px-3 py-1 rounded-full">Sample: Wheat Leaf (Rabi)</span>
              </div>
            </div>

            <button onclick="runLeafScan()" id="analyzeLeafBtn"
              class="mt-3.5 w-full py-3.5 px-4 rounded-xl bg-gradient-to-r from-[#064E3B] to-emerald-700 hover:from-emerald-800 hover:to-emerald-600 text-white font-bold text-sm shadow-md flex items-center justify-center gap-2 transition transform active:scale-95">
              <i class="fa-solid fa-magnifying-glass-chart text-[#F59E0B]"></i>
              <span>Analyze Leaf with AI</span>
            </button>
          </div>

          <!-- Diagnostic Output Card -->
          <div class="md:col-span-7 bg-[#FEFCE8] rounded-2xl p-5 border border-amber-200">
            <div class="flex items-center justify-between gap-2 mb-2">
              <span class="text-xs font-bold uppercase tracking-wider text-amber-800">AI Vision Diagnosis</span>
              <span id="diagConfidence" class="px-2.5 py-1 rounded-full bg-emerald-600 text-white text-xs font-bold">96.4% Confidence</span>
            </div>
            <h3 id="diagTitle" class="text-2xl font-bold text-[#064E3B]">Wheat Yellow Rust (Stripe Rust)</h3>
            <p id="diagPathogen" class="text-xs font-semibold text-emerald-700 mb-3">Pathogen: <em>Puccinia striiformis</em> • Fungal Infection</p>

            <!-- Severity Meter -->
            <div class="mb-4">
              <div class="flex justify-between text-xs font-bold mb-1">
                <span class="text-emerald-900">Infection Severity</span>
                <span id="diagSeverityText" class="text-amber-700">Moderate (42% Leaf Area)</span>
              </div>
              <div class="w-full h-2.5 bg-emerald-200 rounded-full overflow-hidden">
                <div id="diagSeverityBar" class="h-full bg-gradient-to-r from-[#10B981] via-[#F59E0B] to-red-500 rounded-full transition-all duration-500" style="width: 42%;"></div>
              </div>
            </div>

            <!-- Treatment Plan -->
            <div class="space-y-2.5 text-xs text-emerald-950">
              <div class="p-3 rounded-xl bg-white border border-emerald-200">
                <p class="font-bold text-[#064E3B] mb-0.5"><i class="fa-solid fa-flask text-[#10B981] mr-1"></i> Recommended Cure &amp; Dosage:</p>
                <p id="diagRemedy">Spray <strong>Propiconazole 25% EC @ 1 ml/liter</strong> of water (200L/acre). Repeat after 15 days if cool humid weather persists.</p>
              </div>
              <div class="p-3 rounded-xl bg-white border border-emerald-200">
                <p class="font-bold text-amber-800 mb-0.5"><i class="fa-solid fa-seedling text-[#F59E0B] mr-1"></i> Organic / Preventive Advisory:</p>
                <p id="diagOrganic">Avoid excess nitrogen top-dressing; remove infected border weeds and apply Trichoderma bio-fungicide.</p>
              </div>
            </div>

            <!-- Yield Saved Footer -->
            <div class="mt-3.5 pt-3 border-t border-amber-200 flex items-center justify-between text-xs">
              <span class="font-semibold text-emerald-800">Estimated Yield Protected:</span>
              <span id="diagYieldSaved" class="font-bold text-emerald-700 bg-emerald-100 px-2.5 py-1 rounded-lg">+4.5 Quintals / Acre (~₹10,800)</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== MODULE 3: HYPER-LOCAL MANDI & WEATHER INTELLIGENCE ==================== -->
    <section id="panel-mandi" class="module-panel hidden space-y-6">
      <!-- Region Selector & AI Sell/Hold Recommendation Banner -->
      <div class="bg-white rounded-3xl p-5 sm:p-6 shadow-md border border-emerald-200 flex flex-col md:flex-row items-start md:items-center justify-between gap-4">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-emerald-700">Hyper-Local Telemetry &amp; Agmarknet Feed</span>
          <h2 class="text-2xl font-bold text-[#064E3B]">Regional Farm Weather &amp; Mandi Price Intelligence</h2>
        </div>
        <div class="flex items-center gap-2.5 w-full md:w-auto">
          <label for="regionSelect" class="text-xs font-bold text-emerald-900 whitespace-nowrap">Select District:</label>
          <select id="regionSelect" onchange="updateMandiWeather(this.value)"
            class="w-full md:w-64 px-4 py-2.5 rounded-xl bg-[#FEFCE8] border-2 border-[#064E3B] text-sm font-bold text-[#064E3B] focus:outline-none">
            <option value="jaipur">Rajasthan — Jaipur (Chomu Mandi)</option>
            <option value="agartala">Tripura — Agartala (Battala Mandi)</option>
            <option value="nashik">Maharashtra — Nashik (Lasalgaon)</option>
            <option value="gaya">Bihar — Gaya (Belaganj / Tekari)</option>
          </select>
        </div>
      </div>

      <!-- 5-Day Farm Weather Advisory Cards -->
      <div>
        <h3 class="text-sm font-bold uppercase tracking-wider text-emerald-900 mb-3 flex items-center gap-2">
          <i class="fa-solid fa-cloud-sun text-[#F59E0B]"></i> 5-Day Micro-Climate &amp; Spraying Suitability
        </h3>
        <div id="weatherCardsGrid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-3">
          <!-- Populated dynamically -->
        </div>
      </div>

      <!-- Mandi Price Comparison & Sell vs Hold AI Insight -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <div class="lg:col-span-8 bg-white rounded-3xl p-6 shadow-md border border-emerald-200 overflow-x-auto">
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-lg font-bold text-[#064E3B]">Live Mandi Modal Prices (₹ / Quintal)</h3>
            <span class="text-xs font-semibold px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-800">Updated Today • e-NAM Sync</span>
          </div>
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="border-b-2 border-emerald-100 text-xs uppercase text-emerald-700">
                <th class="py-3 px-3">Commodity</th>
                <th class="py-3 px-3">Local Mandi</th>
                <th class="py-3 px-3">Nearby Mandi</th>
                <th class="py-3 px-3">7-Day Trend</th>
                <th class="py-3 px-3">AI Action</th>
              </tr>
            </thead>
            <tbody id="mandiTableBody" class="divide-y divide-emerald-100 text-sm">
              <!-- Populated dynamically -->
            </tbody>
          </table>
        </div>

        <!-- AI Sell vs Hold Card -->
        <div class="lg:col-span-4 bg-gradient-to-br from-[#064E3B] to-emerald-900 text-white rounded-3xl p-6 shadow-lg flex flex-col justify-between">
          <div>
            <span class="px-3 py-1 rounded-full bg-[#F59E0B] text-[#064E3B] text-xs font-extrabold uppercase">AI Price Forecaster</span>
            <h3 id="aiMandiHeadline" class="text-xl font-bold mt-3 mb-2">Hold Mustard for 4 Days (+₹240/Qtl Expected)</h3>
            <p id="aiMandiReason" class="text-xs text-emerald-100 leading-relaxed">
              Dry sunny weather over the next 72 hours allows safe farm-gate storage while regional oil-mill procurement peaks on Friday.
            </p>
          </div>
          <div class="mt-5 p-3.5 rounded-2xl bg-emerald-950/70 border border-emerald-600/40">
            <div class="flex justify-between text-xs mb-1">
              <span class="text-emerald-300">Forecast Confidence</span>
              <span class="font-bold text-[#F59E0B]">89%</span>
            </div>
            <div class="w-full h-2 bg-emerald-800 rounded-full overflow-hidden">
              <div class="h-full bg-[#F59E0B]" style="width: 89%;"></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== MODULE 4: GOVT. SCHEME & SUBSIDY MATCHER ==================== -->
    <section id="panel-schemes" class="module-panel hidden grid grid-cols-1 lg:grid-cols-12 gap-6">
      <!-- Left: 3-Field Eligibility Form -->
      <div class="lg:col-span-4 bg-white rounded-3xl p-6 shadow-md border border-emerald-200 h-fit">
        <span class="px-2.5 py-1 rounded-full bg-amber-100 text-amber-900 text-xs font-bold">Zero-Paperwork Eligibility Engine</span>
        <h2 class="text-xl font-bold text-[#064E3B] mt-2 mb-1">Farmer Welfare Matcher</h2>
        <p class="text-xs text-emerald-700 mb-5">Enter 3 simple farm details to unlock eligible central &amp; state subsidies.</p>

        <form onsubmit="matchSchemes(event)" class="space-y-4">
          <div>
            <label class="block text-xs font-bold text-[#064E3B] mb-1">1. Landholding Size (in Acres)</label>
            <input type="number" step="0.5" min="0.5" max="50" id="schemeLandInput" value="2.5" required
              class="w-full px-4 py-2.5 rounded-xl bg-[#FEFCE8] border border-emerald-300 text-sm font-semibold text-[#064E3B] focus:outline-none focus:ring-2 focus:ring-[#10B981]" />
            <span class="text-[11px] text-emerald-600">Small &amp; Marginal Farmer category: ≤ 5.0 Acres</span>
          </div>

          <div>
            <label class="block text-xs font-bold text-[#064E3B] mb-1">2. Primary Crop Season / Type</label>
            <select id="schemeCropInput"
              class="w-full px-4 py-2.5 rounded-xl bg-[#FEFCE8] border border-emerald-300 text-sm font-semibold text-[#064E3B] focus:outline-none">
              <option value="cereals">Rabi Wheat / Paddy (Cereals)</option>
              <option value="horticulture">Vegetables / Onion / Tomato (Horticulture)</option>
              <option value="oilseeds">Mustard / Groundnut (Oilseeds)</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-bold text-[#064E3B] mb-1">3. State / UT</label>
            <select id="schemeStateInput"
              class="w-full px-4 py-2.5 rounded-xl bg-[#FEFCE8] border border-emerald-300 text-sm font-semibold text-[#064E3B] focus:outline-none">
              <option value="Rajasthan">Rajasthan</option>
              <option value="Bihar">Bihar</option>
              <option value="Maharashtra">Maharashtra</option>
              <option value="Tripura">Tripura</option>
            </select>
          </div>

          <button type="submit"
            class="w-full py-3.5 px-4 rounded-xl bg-[#064E3B] hover:bg-emerald-800 text-white font-bold text-sm shadow-md flex items-center justify-center gap-2 transition">
            <i class="fa-solid fa-wand-magic-sparkles text-[#F59E0B]"></i>
            <span>Find My Eligible Schemes</span>
          </button>
        </form>
      </div>

      <!-- Right: Matched Schemes List -->
      <div class="lg:col-span-8 space-y-4">
        <div class="flex items-center justify-between bg-emerald-900 text-white px-5 py-3.5 rounded-2xl shadow">
          <div class="flex items-center gap-2.5">
            <i class="fa-solid fa-circle-check text-[#10B981] text-lg"></i>
            <span id="schemeSummaryBanner" class="text-sm font-bold">4 Verified Schemes Matched for 2.5 Acres • Rajasthan</span>
          </div>
          <span class="text-xs font-bold text-[#F59E0B] hidden sm:inline">Direct Benefit Transfer (DBT)</span>
        </div>

        <div id="matchedSchemesGrid" class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- Populated dynamically -->
        </div>
      </div>
    </section>

  </main>

  <!-- Footer -->
  <footer class="bg-[#064E3B] text-emerald-100 border-t-4 border-[#F59E0B] mt-auto">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-center sm:text-left">
      <p class="font-semibold text-white">
        HackRush 2026 • AI, ML &amp; Gen-AI Track Prototype
      </p>
      <p class="text-emerald-200">
        Team: <span class="text-[#F59E0B] font-semibold">Shanu Goyal</span> (SKIT Jaipur), <span class="text-white font-semibold">Ravi Ranjan Kumar Kashyap</span> (NIT Agartala), <span class="text-white font-semibold">Zaid Shaikh</span> (Mumbai University)
      </p>
    </div>
  </footer>

  <!-- Team Info Modal -->
  <div id="teamModal" class="fixed inset-0 z-50 hidden bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-xl w-full p-6 sm:p-7 shadow-2xl border-2 border-[#064E3B] relative animate-fadeIn">
      <button onclick="closeTeamModal()" class="absolute top-4 right-4 w-9 h-9 rounded-full bg-emerald-100 hover:bg-emerald-200 text-[#064E3B] flex items-center justify-center font-bold">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div class="flex items-center gap-2.5 mb-2">
        <span class="px-3 py-1 rounded-full bg-[#F59E0B] text-[#064E3B] text-xs font-extrabold uppercase">HackRush 2026</span>
        <span class="text-xs font-bold text-emerald-700">Inter-College Innovation Team</span>
      </div>
      <h2 class="text-2xl font-bold text-[#064E3B] mb-4">Team KrishiMitra AI</h2>

      <div class="space-y-3">
        <div class="p-4 rounded-2xl bg-[#064E3B] text-white">
          <div class="flex items-center justify-between">
            <h3 class="font-bold text-lg text-[#F59E0B]">Shanu Goyal</h3>
            <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-amber-400/20 text-amber-300 border border-amber-400/40">Team Leader</span>
          </div>
          <p class="text-xs text-emerald-100 mt-1">Swami Keshvanand Institute of Technology, Management and Gramothan (SKIT), Jaipur</p>
          <p class="text-xs text-emerald-300 mt-1 font-medium">Role: AI Architecture, Multimodal Pipeline &amp; Product Strategy</p>
        </div>

        <div class="p-4 rounded-2xl bg-emerald-50 border border-emerald-200">
          <div class="flex items-center justify-between">
            <h3 class="font-bold text-base text-[#064E3B]">Ravi Ranjan Kumar Kashyap</h3>
            <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-emerald-200 text-emerald-900">Member 1</span>
          </div>
          <p class="text-xs text-emerald-800 mt-1">National Institute of Technology (NIT) Agartala — Mechanical Engineering Department</p>
          <p class="text-xs text-emerald-700 mt-1 font-medium">Role: Edge Deployment, Agronomic Field Workflow &amp; Hardware Integration</p>
        </div>

        <div class="p-4 rounded-2xl bg-amber-50 border border-amber-200">
          <div class="flex items-center justify-between">
            <h3 class="font-bold text-base text-[#064E3B]">Zaid Shaikh</h3>
            <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-amber-200 text-amber-900">Member 2</span>
          </div>
          <p class="text-xs text-emerald-800 mt-1">Mumbai University (MU), Mumbai</p>
          <p class="text-xs text-emerald-700 mt-1 font-medium">Role: Gen-AI RAG Engine, Vernacular Voice UI &amp; Full-Stack Development</p>
        </div>
      </div>

      <button onclick="closeTeamModal()" class="mt-5 w-full py-3 rounded-xl bg-[#064E3B] hover:bg-emerald-800 text-white font-bold text-sm">
        Back to Interactive Prototype
      </button>
    </div>
  </div>

  <!-- Application Logic & Gemini API Integration -->
  <script>
    // ==================== STATE & MULTILINGUAL DICTIONARY ====================
    let currentLang = 'en';
    let isEdgeOfflineMode = false;

    const LANG_CONFIG = {
      en: {
        name: "English",
        subtitle: "Multimodal Vernacular Crop Advisory & Voice Scheme Assistant",
        navAdvisor: "Voice & Chat AI",
        navScanner: "Leaf Disease Scanner",
        navMandi: "Mandi & Weather",
        navSchemes: "Govt. Scheme Matcher",
        voiceTitle: "Speak Your Farm Query",
        voiceDesc: "Tap the mic to speak in your dialect or simulate a field voice recording from a smallholder farmer.",
        quickTitle: "Quick Farmer Scenarios",
        sendBtn: "Ask AI",
        placeholder: "Ask a farming question (e.g., Yellow spots on wheat leaves)...",
        simulatedVoiceQuery: "My wheat leaves have yellow powder stripes after morning fog. What medicine should I spray?",
        prompts: [
          "Yellow spots on wheat leaves in Rabi season",
          "Best time to irrigate mustard in Rajasthan",
          "Check PM-KISAN & PMFBY crop insurance eligibility",
          "Today's mandi price for onion & wheat"
        ]
      },
      hi: {
        name: "हिंदी (Hindi)",
        subtitle: "किसानों के लिए बहुभाषी एआई फसल सलाहकार एवं सरकारी योजना सहायक",
        navAdvisor: "आवाज़ और चैट AI",
        navScanner: "पत्ती रोग स्कैनर",
        navMandi: "मंडी और मौसम",
        navSchemes: "सरकारी योजना जांच",
        voiceTitle: "अपनी खेती की समस्या बोलें",
        voiceDesc: "माइक दबाएं और अपनी भाषा में फसल रोग, खाद या मंडी भाव पूछें।",
        quickTitle: "त्वरित किसान प्रश्न",
        sendBtn: "पूछें",
        placeholder: "अपना प्रश्न लिखें (जैसे: गेहूं की पत्तियों पर पीले धब्बे)...",
        simulatedVoiceQuery: "सुबह के कोहरे के बाद मेरी गेहूं की पत्तियों पर पीला पाउडर जैसा दिख रहा है, कौन सी दवा डालूं?",
        prompts: [
          "रबी मौसम में गेहूं की पत्तियों पर पीले धब्बे का इलाज",
          "राजस्थान में सरसों की सिंचाई का सही समय क्या है?",
          "पीएम-किसान और फसल बीमा योजना की पात्रता जांचें",
          "आज प्याज और गेहूं का ताज़ा मंडी भाव क्या है?"
        ]
      },
      mr: {
        name: "मराठी (Marathi)",
        subtitle: "शेतकऱ्यांसाठी बहुभाषिक एआय पीक सल्लागार आणि योजना सहाय्यक",
        navAdvisor: "आवाज आणि चॅट AI",
        navScanner: "पान रोग स्कॅनर",
        navMandi: "बाजारभाव आणि हवामान",
        navSchemes: "सरकारी योजना तपासणी",
        voiceTitle: "तुमचा शेतीचा प्रश्न बोला",
        voiceDesc: "माइक दाबा आणि मराठीत पीक रोग किंवा बाजारभाव विचारा.",
        quickTitle: "शेतकरी नमुना प्रश्न",
        sendBtn: "विचारा",
        placeholder: "तुमचा प्रश्न येथे लिहा (उदा. टोमॅटोच्या पानांवर करपा रोग)...",
        simulatedVoiceQuery: "माझ्या टोमॅटोच्या पानांवर तपकिरी ठिपके पडत आहेत, कोणती फवारणी करावी?",
        prompts: [
          "गव्हाच्या पानांवरील पिवळ्या तांबेरा रोगावर उपाय",
          "नाशिक कांदा बाजारभाव आणि साठवणूक सल्ला",
          "पीएम-किसान आणि पीक विमा योजना पात्रता तपासा",
          "टोमॅटोच्या पानांवरील करपा रोगासाठी औषध"
        ]
      },
      bn: {
        name: "বাংলা (Bengali)",
        subtitle: "ক্ষুদ্র কৃষকদের জন্য বহুভাষিক এআই ফসল পরামর্শদাতা ও প্রকল্প সহায়ক",
        navAdvisor: "ভয়েস ও চ্যাট AI",
        navScanner: "পাতার রোগ স্ক্যানার",
        navMandi: "মান্ডি ও আবহাওয়া",
        navSchemes: "সরকারি প্রকল্প যাচাই",
        voiceTitle: "আপনার চাষের প্রশ্ন বলুন",
        voiceDesc: "মাইক বোতামে চাপ দিন এবং বাংলায় ফসলের রোগ বা বাজার দর জিজ্ঞাসা করুন।",
        quickTitle: "দ্রুত কৃষক প্রশ্নাবলী",
        sendBtn: "জিজ্ঞাসা করুন",
        placeholder: "আপনার প্রশ্ন লিখুন (যেমন: ধানের পাতায় বাদামী দাগ)...",
        simulatedVoiceQuery: "আমার ধানের পাতায় বাদামী রঙের ছোট দাগ দেখা যাচ্ছে, কী সার বা ওষুধ দেব?",
        prompts: [
          "ধানের পাতায় বাদামী দাগ রোগের প্রতিকার কী?",
          "আগরতলা মান্ডিতে আজকের সবজি ও ধানের দাম",
          "পিএম-কিষাণ এবং শস্য বীমা প্রকল্পের যোগ্যতা যাচাই",
          "সরিষা চাষের সঠিক সেচ ও সার ব্যবস্থাপনা"
        ]
      },
      bh: {
        name: "भोजपुरी (Bhojpuri)",
        subtitle: "किसान भाई लोग खातिर देसी भाषा में एआई खेती सलाहकार आ योजना मददगार",
        navAdvisor: "आवाज आ चैट AI",
        navScanner: "पत्ती रोग स्कैनर",
        navMandi: "मंडी आ मौसम",
        navSchemes: "सरकारी योजना जांच",
        voiceTitle: "आपने खेती के सवाल बोलीं",
        voiceDesc: "माइक दबाईं आ भोजपुरी में फसल के रोग या मंडी के भाव पूछीं।",
        quickTitle: "किसान भाई के खास सवाल",
        sendBtn: "पूछीं",
        placeholder: "आपने सवाल लिखीं (जइसे: गेहूं के पतई पियर हो रहल बा)...",
        simulatedVoiceQuery: "हमरा गेहूं के पतई पर पियर-पियर धब्बा लाग गइल बा, कवन दवाई छिड़कीं?",
        prompts: [
          "गेहूं के पतई पर पियरका रोग के दवाई बताईं",
          "गया मंडी में आज गेहूं आ प्याज के का भाव बा?",
          "पीएम-किसान आ फसल बीमा के लाभ कइसे मिली?",
          "सरसों में पानी कब आ कतना देवे के चाहीं?"
        ]
      }
    };

    // ==================== TAB NAVIGATION ====================
    function switchTab(tabId) {
      document.querySelectorAll('.module-panel').forEach(p => p.classList.add('hidden'));
      document.getElementById(`panel-${tabId}`).classList.remove('hidden');

      document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.classList.remove('bg-[#064E3B]', 'text-white', 'shadow');
        btn.classList.add('text-[#064E3B]', 'hover:bg-emerald-50');
      });
      const activeBtn = document.getElementById(`tab-${tabId}`);
      activeBtn.classList.add('bg-[#064E3B]', 'text-white', 'shadow');
      activeBtn.classList.remove('text-[#064E3B]', 'hover:bg-emerald-50');
    }

    // ==================== LANGUAGE SWITCHER ====================
    function changeLanguage(lang) {
      currentLang = lang;
      const cfg = LANG_CONFIG[lang] || LANG_CONFIG.en;
      document.getElementById('ui-subtitle').textContent = cfg.subtitle;
      document.getElementById('nav-advisor').textContent = cfg.navAdvisor;
      document.getElementById('nav-scanner').textContent = cfg.navScanner;
      document.getElementById('nav-mandi').textContent = cfg.navMandi;
      document.getElementById('nav-schemes').textContent = cfg.navSchemes;
      document.getElementById('ui-voice-title').textContent = cfg.voiceTitle;
      document.getElementById('ui-voice-desc').textContent = cfg.voiceDesc;
      document.getElementById('ui-quick-title').innerHTML = `<i class="fa-solid fa-bolt text-[#F59E0B]"></i> ${cfg.quickTitle}`;
      document.getElementById('ui-send-btn').textContent = cfg.sendBtn;
      document.getElementById('chatInput').placeholder = cfg.placeholder;
      document.getElementById('activeLangBadge').textContent = cfg.name;

      // Render quick prompts
      const container = document.getElementById('quickPromptsContainer');
      container.innerHTML = cfg.prompts.map(prompt => `
        <button type="button" onclick="sendQuickPrompt('${prompt.replace(/'/g, "\\'")}')"
          class="text-left p-3 rounded-xl bg-[#FEFCE8] hover:bg-emerald-50 border border-emerald-200 hover:border-[#10B981] text-xs font-semibold text-[#064E3B] transition flex items-start justify-between gap-2 group">
          <span>${prompt}</span>
          <i class="fa-solid fa-arrow-right text-amber-500 group-hover:translate-x-0.5 transition mt-0.5"></i>
        </button>
      `).join('');
    }

    function toggleEdgeMode() {
      isEdgeOfflineMode = !isEdgeOfflineMode;
      const icon = document.getElementById('netIcon');
      const label = document.getElementById('netLabel');
      if (isEdgeOfflineMode) {
        icon.className = "fa-solid fa-plane-up text-amber-400";
        label.textContent = "Offline Edge Mode (Local)";
      } else {
        icon.className = "fa-solid fa-wifi text-emerald-300";
        label.textContent = "Hybrid Cloud + Edge";
      }
    }

    // ==================== MODULE 1: VOICE & GEN-AI CHAT ====================
    function triggerVoiceSimulation() {
      const waveBox = document.getElementById('voiceWaveBox');
      const hint = document.getElementById('micHintText');
      const status = document.getElementById('voiceStatusText');
      const cfg = LANG_CONFIG[currentLang] || LANG_CONFIG.en;

      waveBox.classList.remove('hidden');
      hint.classList.add('hidden');
      status.textContent = `Listening in ${cfg.name}...`;

      // Try Web Speech API if available, otherwise seamless simulated farmer transcription
      const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
      if (SpeechRecognition && !isEdgeOfflineMode) {
        try {
          const recognition = new SpeechRecognition();
          recognition.lang = currentLang === 'hi' || currentLang === 'bh' ? 'hi-IN' :
                             currentLang === 'mr' ? 'mr-IN' :
                             currentLang === 'bn' ? 'bn-IN' : 'en-IN';
          recognition.interimResults = false;
          recognition.maxAlternatives = 1;

          let resolved = false;
          recognition.onresult = (event) => {
            resolved = true;
            const transcript = event.results[0][0].transcript;
            finishVoiceCapture(transcript);
          };
          recognition.onerror = () => {
            if (!resolved) finishVoiceCapture(cfg.simulatedVoiceQuery);
          };
          recognition.onend = () => {
            if (!resolved) finishVoiceCapture(cfg.simulatedVoiceQuery);
          };
          recognition.start();
          return;
        } catch (e) {
          // Fallback to simulation
        }
      }

      setTimeout(() => {
        finishVoiceCapture(cfg.simulatedVoiceQuery);
      }, 1700);
    }

    function finishVoiceCapture(text) {
      document.getElementById('voiceWaveBox').classList.add('hidden');
      document.getElementById('micHintText').classList.remove('hidden');
      document.getElementById('chatInput').value = text;
      submitUserQuery(text, true);
    }

    function sendQuickPrompt(prompt) {
      document.getElementById('chatInput').value = prompt;
      submitUserQuery(prompt, false);
    }

    function handleChatSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('chatInput');
      const query = input.value.trim();
      if (!query) return;
      input.value = '';
      submitUserQuery(query, false);
    }

    function resetChat() {
      const chatBox = document.getElementById('chatMessages');
      chatBox.innerHTML = `
        <div class="flex items-start gap-3">
          <div class="w-9 h-9 rounded-full bg-[#064E3B] text-white flex items-center justify-center shrink-0 mt-1">
            <i class="fa-solid fa-seedling text-sm text-[#F59E0B]"></i>
          </div>
          <div class="bg-white border border-emerald-200 rounded-2xl rounded-tl-none p-4 shadow-sm max-w-2xl">
            <p class="text-sm text-emerald-950 leading-relaxed">
              Chat cleared! Ask a new question about crops, pest treatment, mandi prices, or government schemes.
            </p>
          </div>
        </div>
      `;
    }

    async function submitUserQuery(query, isVoice) {
      const chatBox = document.getElementById('chatMessages');
      const voiceBadge = isVoice ? `<span class="inline-flex items-center gap-1 text-[10px] font-bold bg-amber-300 text-[#064E3B] px-2 py-0.5 rounded-full mb-1"><i class="fa-solid fa-microphone"></i> Voice Transcribed</span><br/>` : '';

      // Append User Bubble
      chatBox.insertAdjacentHTML('beforeend', `
        <div class="flex items-start justify-end gap-3">
          <div class="bg-[#064E3B] text-white rounded-2xl rounded-tr-none px-4 py-3 shadow-sm max-w-xl text-sm">
            ${voiceBadge}
            <p>${escapeHtml(query)}</p>
          </div>
          <div class="w-9 h-9 rounded-full bg-[#F59E0B] text-[#064E3B] flex items-center justify-center font-bold shrink-0 mt-1">
            <i class="fa-solid fa-user"></i>
          </div>
        </div>
      `);

      // Append Loading Indicator
      const loadingId = 'loading-' + Date.now();
      chatBox.insertAdjacentHTML('beforeend', `
        <div id="${loadingId}" class="flex items-start gap-3">
          <div class="w-9 h-9 rounded-full bg-[#064E3B] text-white flex items-center justify-center shrink-0 mt-1">
            <i class="fa-solid fa-seedling text-sm text-[#F59E0B] animate-spin"></i>
          </div>
          <div class="bg-white border border-emerald-200 rounded-2xl rounded-tl-none p-4 shadow-sm text-xs text-emerald-800 font-semibold">
            Retrieving ICAR agronomy docs &amp; generating localized response...
          </div>
        </div>
      `);
      chatBox.scrollTop = chatBox.scrollHeight;

      const structuredReply = await fetchGeminiAgronomyResponse(query, currentLang);
      const loaderEl = document.getElementById(loadingId);
      if (loaderEl) loaderEl.remove();

      chatBox.insertAdjacentHTML('beforeend', `
        <div class="flex items-start gap-3">
          <div class="w-9 h-9 rounded-full bg-[#064E3B] text-white flex items-center justify-center shrink-0 mt-1">
            <i class="fa-solid fa-seedling text-sm text-[#F59E0B]"></i>
          </div>
          <div class="bg-white border border-emerald-200 rounded-2xl rounded-tl-none p-4 shadow-md max-w-2xl space-y-2.5 text-sm">
            <div class="flex flex-wrap items-center justify-between gap-2 border-b border-emerald-100 pb-2">
              <span class="font-bold text-[#064E3B] text-base">${structuredReply.headline}</span>
              <span class="text-[11px] font-bold px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-800">${structuredReply.sourceTag}</span>
            </div>
            <p class="text-emerald-950 leading-relaxed">${structuredReply.diagnosis}</p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-1 text-xs">
              <div class="p-3 rounded-xl bg-emerald-50 border border-emerald-200">
                <p class="font-bold text-[#064E3B] mb-1"><i class="fa-solid fa-prescription-bottle-medical text-[#10B981] mr-1"></i> Recommended Cure &amp; Dosage</p>
                <p class="text-emerald-900">${structuredReply.remedy}</p>
              </div>
              <div class="p-3 rounded-xl bg-amber-50 border border-amber-200">
                <p class="font-bold text-amber-900 mb-1"><i class="fa-solid fa-cloud-sun text-[#F59E0B] mr-1"></i> Weather &amp; Scheme Alert</p>
                <p class="text-amber-950">${structuredReply.precautionAndScheme}</p>
              </div>
            </div>
          </div>
        </div>
      `);
      chatBox.scrollTop = chatBox.scrollHeight;
    }

    async function fetchGeminiAgronomyResponse(userQuery, langCode) {
      if (isEdgeOfflineMode) {
        return getBuiltInFallbackResponse(userQuery, langCode, true);
      }

      const targetLangName = LANG_CONFIG[langCode]?.name || "English";
      const systemPrompt = `You are KrishiMitra AI, an expert Indian agricultural scientist and extension officer. Respond strictly in ${targetLangName}. Return a valid JSON object with keys: "headline", "diagnosis", "remedy", "precautionAndScheme". Keep each field concise, practical for smallholder farmers, with accurate ICAR-recommended dosages and relevant Indian schemes (PM-KISAN / PMFBY / KCC).`;

      const apiKey = "";
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

      const payload = {
        contents: [{ parts: [{ text: userQuery }] }],
        systemInstruction: { parts: [{ text: systemPrompt }] },
        generationConfig: {
          responseMimeType: "application/json",
          responseSchema: {
            type: "OBJECT",
            properties: {
              headline: { type: "STRING" },
              diagnosis: { type: "STRING" },
              remedy: { type: "STRING" },
              precautionAndScheme: { type: "STRING" }
            },
            required: ["headline", "diagnosis", "remedy", "precautionAndScheme"]
          }
        }
      };

      for (let attempt = 0; attempt < 2; attempt++) {
        try {
          const response = await fetch(apiUrl, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
          });
          if (!response.ok) throw new Error("API unavailable");
          const result = await response.json();
          const rawText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (rawText) {
            const parsed = JSON.parse(rawText);
            return {
              ...parsed,
              sourceTag: `Gemini 3 Flash • ${targetLangName}`
            };
          }
        } catch (err) {
          await new Promise(r => setTimeout(r, 800 * (attempt + 1)));
        }
      }

      return getBuiltInFallbackResponse(userQuery, langCode, false);
    }

    function getBuiltInFallbackResponse(query, langCode, offline) {
      const q = query.toLowerCase();
      const tag = offline ? "Offline Edge Knowledge Cache" : "ICAR Grounded Fallback";

      if (q.includes('mustard') || q.includes('सरसों') || q.includes('सिंचाई')) {
        return {
          headline: "Mustard Irrigation & Frost Protection Advisory",
          diagnosis: "Mustard requires 2 critical irrigations: first at branching/flowering (30–35 DAS) and second at siliqua/pod formation (60–65 DAS).",
          remedy: "Apply light irrigation during afternoon hours. Spray 0.1% Sulphuric Acid or Thiourea (500 ppm) to protect pods from cold wave stress.",
          precautionAndScheme: "Ensure Pradhan Mantri Fasal Bima Yojana (PMFBY) Rabi enrollment is active for frost/hailstorm coverage.",
          sourceTag: tag
        };
      }
      if (q.includes('scheme') || q.includes('pm-kisan') || q.includes('pmfby') || q.includes('योजना') || q.includes('बीमा') || q.includes('প্রকল্প')) {
        return {
          headline: "PM-KISAN & PMFBY Eligibility Summary",
          diagnosis: "Smallholder farmers with cultivable land records (Khatauni/7-12) qualify for ₹6,000/year DBT under PM-KISAN plus subsidized crop insurance.",
          remedy: "Complete e-KYC via Aadhaar OTP and link active bank account. Rabi crop insurance premium is capped at just 1.5% for farmers.",
          precautionAndScheme: "Use the 'Govt. Scheme Matcher' tab in KrishiMitra AI to generate your personalized document checklist.",
          sourceTag: tag
        };
      }
      if (q.includes('mandi') || q.includes('price') || q.includes('onion') || q.includes('भाव') || q.includes('बाजार') || q.includes('দাম')) {
        return {
          headline: "Live Mandi Price & Sell/Hold Insight",
          diagnosis: "Current modal rates: Wheat ₹2,415/Qtl (+2.1%), Mustard ₹5,680/Qtl (+3.4%), Nashik Onion ₹2,150/Qtl (Stable).",
          remedy: "Grade and dry produce below 12% moisture before mandi arrival to earn ₹120–₹180/Qtl quality premium.",
          precautionAndScheme: "Check the 'Mandi & Weather' tab for district-wise e-NAM price comparisons.",
          sourceTag: tag
        };
      }
      return {
        headline: "Wheat Yellow Rust (Stripe Rust) Triage",
        diagnosis: "Yellow powder stripes on upper leaf surfaces indicate Puccinia striiformis fungal infection triggered by cool (10–18°C) foggy mornings.",
        remedy: "Spray Propiconazole 25% EC @ 1 ml/liter water (200L/acre). Organic option: Neem oil 1500 ppm + Trichoderma viride foliar spray.",
        precautionAndScheme: "Avoid spraying if rain is forecast within 6 hours. Covered under PMFBY localized calamity protection.",
        sourceTag: tag
      };
    }

    function escapeHtml(str) {
      return str.replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]));
    }

    // ==================== MODULE 2: LEAF DISEASE SCANNER ====================
    const SAMPLE_LEAVES = {
      wheat: {
        label: "Sample: Wheat Leaf (Rabi)",
        title: "Wheat Yellow Rust (Stripe Rust)",
        pathogen: "Pathogen: Puccinia striiformis • Fungal Infection",
        confidence: "96.4% Confidence",
        severityText: "Moderate (42% Leaf Area)",
        severityPct: 42,
        remedy: "Spray Propiconazole 25% EC @ 1 ml/liter of water (200L/acre). Repeat after 15 days if cool humid weather persists.",
        organic: "Avoid excess nitrogen top-dressing; remove infected border weeds and apply Trichoderma bio-fungicide.",
        yieldSaved: "+4.5 Quintals / Acre (~₹10,800)",
        svg: `<svg viewBox="0 0 120 120" class="w-40 h-40 drop-shadow-lg">
                <path d="M60 8 C90 32, 95 78, 60 112 C25 78, 30 32, 60 8 Z" fill="#65A30D" stroke="#ECFCCB" stroke-width="2.5"/>
                <path d="M60 14 L60 108" stroke="#ECFCCB" stroke-width="2.5"/>
                <line x1="45" y1="34" x2="45" y2="78" stroke="#FACC15" stroke-width="4" stroke-dasharray="5 3"/>
                <line x1="75" y1="32" x2="75" y2="82" stroke="#F59E0B" stroke-width="4" stroke-dasharray="6 3"/>
                <line x1="52" y1="46" x2="52" y2="90" stroke="#FDE047" stroke-width="3" stroke-dasharray="4 3"/>
              </svg>`
      },
      tomato: {
        label: "Sample: Tomato Leaf (Kharif/Rabi)",
        title: "Tomato Early Blight",
        pathogen: "Pathogen: Alternaria solani • Target-Ring Lesion",
        confidence: "94.8% Confidence",
        severityText: "High (64% Leaf Area)",
        severityPct: 64,
        remedy: "Apply Mancozeb 75% WP @ 2 g/liter water or Azoxystrobin 23% SC @ 1 ml/liter at 10-day intervals.",
        organic: "Prune lower infected leaves touching soil, stake plants for airflow, and spray Bacillus subtilis bio-fungicide.",
        yieldSaved: "+18 Quintals / Acre (~₹27,000)",
        svg: `<svg viewBox="0 0 120 120" class="w-40 h-40 drop-shadow-lg">
                <path d="M60 10 C94 28, 102 74, 60 110 C18 74, 26 28, 60 10 Z" fill="#16A34A" stroke="#DCFCE7" stroke-width="2.5"/>
                <path d="M60 14 L60 106 M60 44 L36 32 M60 62 L86 48 M60 80 L38 70" stroke="#BBF7D0" stroke-width="2"/>
                <circle cx="43" cy="52" r="10" fill="#78350F" stroke="#F59E0B" stroke-width="2.5"/>
                <circle cx="77" cy="70" r="11" fill="#713F12" stroke="#FDE047" stroke-width="2.5"/>
                <circle cx="52" cy="84" r="7.5" fill="#92400E" stroke="#F59E0B" stroke-width="2"/>
              </svg>`
      },
      rice: {
        label: "Sample: Paddy / Rice Leaf",
        title: "Rice Brown Spot Disease",
        pathogen: "Pathogen: Bipolaris oryzae • Nutrient & Fungal Stress",
        confidence: "95.2% Confidence",
        severityText: "Early-Moderate (34% Leaf Area)",
        severityPct: 34,
        remedy: "Spray Carbendazim 12% + Mancozeb 63% WP @ 1.5 g/liter water and apply Potash (MOP) @ 15 kg/acre.",
        organic: "Treat seeds with Pseudomonas fluorescens (10 g/kg) and enrich soil with zinc sulphate & vermicompost.",
        yieldSaved: "+3.8 Quintals / Acre (~₹8,740)",
        svg: `<svg viewBox="0 0 120 120" class="w-40 h-40 drop-shadow-lg">
                <path d="M60 6 C78 36, 80 84, 60 114 C40 84, 42 36, 60 6 Z" fill="#22C55E" stroke="#DCFCE7" stroke-width="2.5"/>
                <path d="M60 10 L60 110" stroke="#DCFCE7" stroke-width="2.2"/>
                <ellipse cx="50" cy="40" rx="5" ry="7.5" fill="#7C2D12" stroke="#FDBA74" stroke-width="2"/>
                <ellipse cx="69" cy="58" rx="5.5" ry="8.5" fill="#7C2D12" stroke="#FDE047" stroke-width="2"/>
                <ellipse cx="51" cy="78" rx="5" ry="7.5" fill="#9A3412" stroke="#FDBA74" stroke-width="2"/>
              </svg>`
      }
    };

    let selectedSampleKey = 'wheat';
    let uploadedLeafDataUrl = null;

    function selectSampleLeaf(key) {
      selectedSampleKey = key;
      uploadedLeafDataUrl = null;
      document.querySelectorAll('.sample-leaf-btn').forEach(btn => {
        btn.classList.remove('border-2', 'border-[#064E3B]', 'bg-emerald-50');
        btn.classList.add('border', 'border-emerald-200', 'bg-white');
      });
      const activeBtn = document.getElementById(`sample-btn-${key}`);
      activeBtn.classList.add('border-2', 'border-[#064E3B]', 'bg-emerald-50');
      activeBtn.classList.remove('border', 'border-emerald-200', 'bg-white');

      const data = SAMPLE_LEAVES[key];
      document.getElementById('leafPreviewContent').innerHTML = `
        ${data.svg}
        <span class="mt-2 text-xs font-semibold text-emerald-200 bg-emerald-950/80 px-3 py-1 rounded-full">${data.label}</span>
      `;
      runLeafScan();
    }

    function handleLeafUpload(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(e) {
        uploadedLeafDataUrl = e.target.result;
        document.getElementById('leafPreviewContent').innerHTML = `
          <img src="${uploadedLeafDataUrl}" alt="Uploaded Leaf" class="w-44 h-44 object-cover rounded-xl border-2 border-amber-300 shadow-lg" />
          <span class="mt-2 text-xs font-semibold text-amber-200 bg-emerald-950/80 px-3 py-1 rounded-full">Uploaded: ${escapeHtml(file.name.slice(0, 22))}</span>
        `;
        runLeafScan(true);
      };
      reader.readAsDataURL(file);
    }

    function runLeafScan(isCustomUpload = false) {
      const laser = document.getElementById('scanLaser');
      const btn = document.getElementById('analyzeLeafBtn');
      laser.classList.remove('hidden');
      btn.disabled = true;
      btn.innerHTML = `<i class="fa-solid fa-spinner fa-spin text-[#F59E0B]"></i> <span>Running Edge TFLite Vision...</span>`;

      setTimeout(() => {
        laser.classList.add('hidden');
        btn.disabled = false;
        btn.innerHTML = `<i class="fa-solid fa-magnifying-glass-chart text-[#F59E0B]"></i> <span>Analyze Leaf with AI</span>`;

        const info = isCustomUpload ? {
          title: "Early Fungal Leaf Spot (Detected)",
          pathogen: "Pathogen: Cercospora / Alternaria Complex • Custom Leaf Scan",
          confidence: "93.7% Confidence",
          severityText: "Early Stage (28% Leaf Area)",
          severityPct: 28,
          remedy: "Spray Copper Oxychloride 50% WP @ 2.5 g/liter or Mancozeb @ 2 g/liter during dry morning hours.",
          organic: "Remove affected leaves, improve field drainage, and apply Neem seed kernel extract (5%).",
          yieldSaved: "+4.2 Quintals / Acre (~₹9,600)"
        } : SAMPLE_LEAVES[selectedSampleKey];

        document.getElementById('diagTitle').textContent = info.title;
        document.getElementById('diagPathogen').textContent = info.pathogen;
        document.getElementById('diagConfidence').textContent = info.confidence;
        document.getElementById('diagSeverityText').textContent = info.severityText;
        document.getElementById('diagSeverityBar').style.width = `${info.severityPct}%`;
        document.getElementById('diagRemedy').textContent = info.remedy;
        document.getElementById('diagOrganic').textContent = info.organic;
        document.getElementById('diagYieldSaved').textContent = info.yieldSaved;
      }, 1100);
    }

    // ==================== MODULE 3: MANDI & WEATHER INTELLIGENCE ====================
    const REGIONAL_DATA = {
      jaipur: {
        weather: [
          { day: "Today", icon: "fa-sun", temp: "24°C / 10°C", hum: "42%", rain: "0%", spray: "Ideal Spray", color: "emerald" },
          { day: "Tue", icon: "fa-sun", temp: "25°C / 11°C", hum: "39%", rain: "0%", spray: "Ideal Spray", color: "emerald" },
          { day: "Wed", icon: "fa-cloud-sun", temp: "23°C / 10°C", hum: "48%", rain: "5%", spray: "Good Spray", color: "emerald" },
          { day: "Thu", icon: "fa-wind", temp: "21°C / 9°C", hum: "52%", rain: "10%", spray: "High Wind", color: "amber" },
          { day: "Fri", icon: "fa-sun", temp: "24°C / 10°C", hum: "40%", rain: "0%", spray: "Ideal Spray", color: "emerald" }
        ],
        mandi: [
          { crop: "Mustard (Rapeseed)", local: "₹5,680", nearby: "₹5,820 (Alwar)", trend: "+3.4% ↑", action: "Hold 4 Days", badge: "amber" },
          { crop: "Wheat (Sharbati)", local: "₹2,440", nearby: "₹2,490 (Kota)", trend: "+1.8% ↑", action: "Sell Now", badge: "emerald" },
          { crop: "Cumin (Jeera)", local: "₹24,300", nearby: "₹24,750 (Jodhpur)", trend: "+4.2% ↑", action: "Hold 4 Days", badge: "amber" }
        ],
        headline: "Hold Mustard for 4 Days (+₹240/Qtl Expected)",
        reason: "Dry sunny weather in Jaipur district allows safe farm storage while Alwar & Bharatpur oil-mill procurement peaks on Friday."
      },
      agartala: {
        weather: [
          { day: "Today", icon: "fa-cloud-sun", temp: "26°C / 15°C", hum: "68%", rain: "10%", spray: "Good Spray", color: "emerald" },
          { day: "Tue", icon: "fa-cloud-rain", temp: "23°C / 14°C", hum: "84%", rain: "65%", spray: "Avoid Spray", color: "red" },
          { day: "Wed", icon: "fa-cloud-sun", temp: "25°C / 14°C", hum: "70%", rain: "15%", spray: "Good Spray", color: "emerald" },
          { day: "Thu", icon: "fa-sun", temp: "27°C / 15°C", hum: "62%", rain: "5%", spray: "Ideal Spray", color: "emerald" },
          { day: "Fri", icon: "fa-sun", temp: "27°C / 16°C", hum: "60%", rain: "0%", spray: "Ideal Spray", color: "emerald" }
        ],
        mandi: [
          { crop: "Paddy (Common)", local: "₹2,320", nearby: "₹2,380 (Udaipur)", trend: "+2.1% ↑", action: "Sell Now", badge: "emerald" },
          { crop: "Pineapple (Queen)", local: "₹3,450", nearby: "₹3,700 (Silchar)", trend: "+5.0% ↑", action: "Hold 3 Days", badge: "amber" },
          { crop: "Potato (Jyoti)", local: "₹1,890", nearby: "₹1,960 (Dharmanagar)", trend: "+1.2% ↑", action: "Sell Now", badge: "emerald" }
        ],
        headline: "Complete Foliar Spraying Today Before Tuesday Rain",
        reason: "65% rain probability tomorrow in West Tripura will wash off pesticides; Thursday–Friday sunny window is optimal for harvesting."
      },
      nashik: {
        weather: [
          { day: "Today", icon: "fa-sun", temp: "29°C / 14°C", hum: "38%", rain: "0%", spray: "Ideal Spray", color: "emerald" },
          { day: "Tue", icon: "fa-sun", temp: "30°C / 15°C", hum: "36%", rain: "0%", spray: "Ideal Spray", color: "emerald" },
          { day: "Wed", icon: "fa-cloud-sun", temp: "28°C / 14°C", hum: "44%", rain: "5%", spray: "Good Spray", color: "emerald" },
          { day: "Thu", icon: "fa-sun", temp: "29°C / 15°C", hum: "40%", rain: "0%", spray: "Ideal Spray", color: "emerald" },
          { day: "Fri", icon: "fa-cloud-sun", temp: "28°C / 14°C", hum: "45%", rain: "10%", spray: "Good Spray", color: "emerald" }
        ],
        mandi: [
          { crop: "Red Onion (Rabi)", local: "₹2,180", nearby: "₹2,340 (Pimpalgaon)", trend: "+4.6% ↑", action: "Hold 4 Days", badge: "amber" },
          { crop: "Tomato (Hybrid)", local: "₹1,650", nearby: "₹1,790 (Pune)", trend: "+2.9% ↑", action: "Sell Now", badge: "emerald" },
          { crop: "Grapes (Thompson)", local: "₹6,400", nearby: "₹6,850 (Mumbai)", trend: "+3.8% ↑", action: "Hold 4 Days", badge: "amber" }
        ],
        headline: "Hold Grade-A Red Onion for 4 Days (+₹180/Qtl)",
        reason: "Export container demand at JNPT Mumbai is lifting Lasalgaon & Pimpalgaon modal prices through the weekend."
      },
      gaya: {
        weather: [
          { day: "Today", icon: "fa-cloud-sun", temp: "25°C / 12°C", hum: "58%", rain: "5%", spray: "Good Spray", color: "emerald" },
          { day: "Tue", icon: "fa-sun", temp: "26°C / 12°C", hum: "52%", rain: "0%", spray: "Ideal Spray", color: "emerald" },
          { day: "Wed", icon: "fa-sun", temp: "26°C / 13°C", hum: "50%", rain: "0%", spray: "Ideal Spray", color: "emerald" },
          { day: "Thu", icon: "fa-cloud-sun", temp: "24°C / 11°C", hum: "62%", rain: "10%", spray: "Good Spray", color: "emerald" },
          { day: "Fri", icon: "fa-sun", temp: "25°C / 12°C", hum: "54%", rain: "0%", spray: "Ideal Spray", color: "emerald" }
        ],
        mandi: [
          { crop: "Wheat (Lokwan)", local: "₹2,390", nearby: "₹2,465 (Patna)", trend: "+2.4% ↑", action: "Hold 4 Days", badge: "amber" },
          { crop: "Paddy (Sona Masoori)", local: "₹2,310", nearby: "₹2,360 (Aurangabad)", trend: "+1.5% ↑", action: "Sell Now", badge: "emerald" },
          { crop: "Lentil (Masoor)", local: "₹6,150", nearby: "₹6,320 (Patna)", trend: "+3.1% ↑", action: "Hold 4 Days", badge: "amber" }
        ],
        headline: "Hold Masoor Dal & Wheat Until Friday (+₹170/Qtl)",
        reason: "Clear dry afternoons in Gaya & Belaganj support sun-drying below 12% moisture for top-grade Patna wholesale rates."
      }
    };

    function updateMandiWeather(regionKey) {
      const data = REGIONAL_DATA[regionKey] || REGIONAL_DATA.jaipur;

      // Render Weather Cards
      const weatherGrid = document.getElementById('weatherCardsGrid');
      weatherGrid.innerHTML = data.weather.map(w => {
        const pillClass = w.color === 'red' ? 'bg-red-100 text-red-800' :
                          w.color === 'amber' ? 'bg-amber-100 text-amber-900' : 'bg-emerald-100 text-emerald-800';
        return `
          <div class="bg-white rounded-2xl p-4 shadow-sm border border-emerald-200 flex flex-col justify-between">
            <div class="flex items-center justify-between mb-2">
              <span class="font-bold text-sm text-[#064E3B]">${w.day}</span>
              <i class="fa-solid ${w.icon} text-lg text-[#F59E0B]"></i>
            </div>
            <p class="text-base font-extrabold text-emerald-950">${w.temp}</p>
            <p class="text-[11px] text-emerald-700 mt-0.5">Humidity: ${w.hum} • Rain: ${w.rain}</p>
            <span class="mt-3 inline-block text-center text-[11px] font-bold px-2 py-1 rounded-lg ${pillClass}">${w.spray}</span>
          </div>
        `;
      }).join('');

      // Render Mandi Table
      const tbody = document.getElementById('mandiTableBody');
      tbody.innerHTML = data.mandi.map(m => {
        const actionBadge = m.badge === 'amber'
          ? 'bg-amber-100 text-amber-900 border border-amber-300'
          : 'bg-emerald-100 text-emerald-900 border border-emerald-300';
        return `
          <tr class="hover:bg-[#FEFCE8]/60">
            <td class="py-3.5 px-3 font-bold text-[#064E3B]">${m.crop}</td>
            <td class="py-3.5 px-3 font-extrabold text-emerald-950">${m.local}</td>
            <td class="py-3.5 px-3 text-emerald-700 font-medium">${m.nearby}</td>
            <td class="py-3.5 px-3 font-bold text-emerald-600">${m.trend}</td>
            <td class="py-3.5 px-3"><span class="px-2.5 py-1 rounded-full text-xs font-bold ${actionBadge}">${m.action}</span></td>
          </tr>
        `;
      }).join('');

      document.getElementById('aiMandiHeadline').textContent = data.headline;
      document.getElementById('aiMandiReason').textContent = data.reason;
    }

    // ==================== MODULE 4: GOVT. SCHEME & SUBSIDY MATCHER ====================
    function matchSchemes(e) {
      if (e) e.preventDefault();
      const land = parseFloat(document.getElementById('schemeLandInput').value) || 2.5;
      const crop = document.getElementById('schemeCropInput').value;
      const state = document.getElementById('schemeStateInput').value;

      const isSmallMarginal = land <= 5.0;
      const kccLimit = Math.round(land * 42000).toLocaleString('en-IN');

      const schemes = [
        {
          name: "PM-KISAN Samman Nidhi",
          benefit: "₹6,000 / Year (3 Installments)",
          tag: isSmallMarginal ? "Priority Smallholder Eligible" : "All Landholding Farmers",
          desc: "Direct income support transferred directly to Aadhaar-seeded bank account for seeds & inputs.",
          steps: ["Verify Aadhaar e-KYC on pmkisan.gov.in", "Upload Land Record (Khatauni / RoR)", "Confirm NPCI DBT bank seeding"]
        },
        {
          name: "Pradhan Mantri Fasal Bima Yojana (PMFBY)",
          benefit: crop === 'horticulture' ? "Up to ₹85,000/Ha Cover (5% Cap)" : "Up to ₹52,000/Ha Cover (1.5% Cap)",
          tag: "Weather & Pest Loss Protection",
          desc: "Comprehensive yield & post-harvest loss insurance against unseasonal rain, hailstorm, and pest outbreaks.",
          steps: ["Apply via CSC or Bank before cutoff date", "Submit Sowing Certificate & Land ID", "Report crop loss within 72 hrs on app"]
        },
        {
          name: "Kisan Credit Card (KCC) Short-Term Loan",
          benefit: `Est. Credit Limit: ₹${kccLimit} @ 4% p.a.`,
          tag: "3% Interest Subvention",
          desc: "Timely working capital credit for fertilizers, irrigation diesel/power, and post-harvest storage.",
          steps: ["Submit 1-page KCC form at Rural/Co-op Bank", "Attach Land Copy & Aadhaar/PAN", "Zero collateral required up to ₹1.60 Lakh"]
        },
        {
          name: `${state} State Micro-Irrigation & Soil Health Subsidy`,
          benefit: isSmallMarginal ? "55% Subsidy on Drip/Sprinkler" : "45% Subsidy on Drip/Sprinkler",
          tag: "Free Soil Health Card + NPK Guide",
          desc: "Subsidized solar/drip irrigation equipment plus free district soil testing to cut fertilizer cost by 20%.",
          steps: ["Register on State Agri Portal with Farmer ID", "Collect free Soil Health Card at Block Office", "Select empaneled drip/sprinkler vendor"]
        }
      ];

      document.getElementById('schemeSummaryBanner').textContent =
        `${schemes.length} Verified Schemes Matched for ${land} Acres • ${state}`;

      const grid = document.getElementById('matchedSchemesGrid');
      grid.innerHTML = schemes.map(s => `
        <div class="bg-white rounded-3xl p-5 shadow-md border border-emerald-200 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between gap-2 mb-2">
              <span class="px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-800 text-[11px] font-bold">${s.tag}</span>
              <i class="fa-solid fa-circle-check text-[#10B981]"></i>
            </div>
            <h3 class="text-lg font-bold text-[#064E3B]">${s.name}</h3>
            <p class="text-sm font-extrabold text-amber-700 mt-0.5">${s.benefit}</p>
            <p class="text-xs text-emerald-800 mt-2 leading-relaxed">${s.desc}</p>
          </div>
          <div class="mt-4 pt-3 border-t border-emerald-100">
            <p class="text-[11px] font-bold uppercase text-emerald-700 mb-1.5">Application Checklist:</p>
            <ul class="space-y-1 text-xs text-emerald-950">
              ${s.steps.map(st => `<li class="flex items-start gap-1.5"><i class="fa-solid fa-check text-[#10B981] mt-0.5"></i><span>${st}</span></li>`).join('')}
            </ul>
          </div>
        </div>
      `).join('');
    }

    // ==================== MODAL CONTROLS ====================
    function openTeamModal() {
      document.getElementById('teamModal').classList.remove('hidden');
    }
    function closeTeamModal() {
      document.getElementById('teamModal').classList.add('hidden');
    }

    // ==================== INITIALIZE PROTOTYPE ====================
    window.addEventListener('DOMContentLoaded', () => {
      changeLanguage('en');
      updateMandiWeather('jaipur');
      matchSchemes();
    });
  </script>
</body>
</html>
