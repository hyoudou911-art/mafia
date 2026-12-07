<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>مافيا أونلاين | العب مع أصحابك في الديسكورد</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Cairo & Tajawal -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&family=Tajawal:wght@400;500;700&display=swap" rel="stylesheet" />
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            cairo: ['Cairo', 'sans-serif'],
            tajawal: ['Tajawal', 'sans-serif'],
          },
          colors: {
            midnight: '#090d16',
            cardbg: '#111827',
            cardborder: '#1f2937',
          }
        }
      }
    };
  </script>

  <style>
    body {
      font-family: 'Cairo', sans-serif;
      background-color: #070a12;
      color: #f3f4f6;
      overflow-x: hidden;
    }

    /* Dark atmospheric mafia backgrounds */
    .noir-bg {
      background: radial-gradient(circle at 50% 0%, #172038 0%, #090d16 55%, #05070c 100%);
      min-height: 100vh;
    }

    .night-theme {
      background: radial-gradient(circle at 50% 10%, #0f172a 0%, #04060b 70%, #020306 100%);
    }

    .day-theme {
      background: radial-gradient(circle at 50% 0%, #2a1f16 0%, #111622 60%, #090d16 100%);
    }

    /* Card 3D Flip Animation */
    .perspective-1000 {
      perspective: 1000px;
    }
    .transform-style-3d {
      transform-style: preserve-3d;
      transition: transform 0.7s cubic-bezier(0.4, 0.2, 0.2, 1);
    }
    .backface-hidden {
      backface-visibility: hidden;
    }
    .rotate-y-180 {
      transform: rotateY(180deg);
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #0f172a;
    }
    ::-webkit-scrollbar-thumb {
      background: #334155;
      border-radius: 999px;
    }

    /* Pulse glow animations */
    @keyframes pulseGlowRed {
      0%, 100% { box-shadow: 0 0 15px rgba(220, 38, 38, 0.25); }
      50% { box-shadow: 0 0 28px rgba(220, 38, 38, 0.55); }
    }
    .glow-red {
      animation: pulseGlowRed 2.5s infinite;
    }

    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }
    .float-anim {
      animation: floatSlow 3.5s ease-in-out infinite;
    }
  </style>
</head>
<body class="noir-bg antialiased selection:bg-rose-600 selection:text-white">

  <!-- Toast Notification Container -->
  <div id="toast-container" class="fixed top-4 left-1/2 -translate-x-1/2 z-50 flex flex-col gap-2 w-[92%] max-w-md pointer-events-none"></div>

  <!-- Top Navigation / Header -->
  <header class="w-full border-b border-slate-800/80 bg-slate-950/75 backdrop-blur-md sticky top-0 z-40">
    <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-rose-600 to-red-900 flex items-center justify-center shadow-lg shadow-rose-950/50">
          <i class="fa-solid fa-user-secret text-white text-lg"></i>
        </div>
        <div>
          <h1 class="font-extrabold text-lg leading-tight tracking-wide text-white">مافيا <span class="text-rose-500">أونلاين</span></h1>
          <p class="text-[11px] text-slate-400 font-tajawal">نسخة الديسكورد الجماعية الحية</p>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <!-- Room Badge (Hidden on Landing) -->
        <button id="header-room-badge" onclick="copyRoomCode()" class="hidden items-center gap-1.5 bg-slate-800/90 hover:bg-slate-700 border border-slate-700 px-3 py-1.5 rounded-xl text-xs font-bold text-amber-400 transition cursor-pointer" title="اضغط لنسخ كود الغرفة">
          <i class="fa-regular fa-copy"></i>
          <span id="header-room-code">----</span>
        </button>

        <!-- Sound Toggle -->
        <button id="sound-toggle-btn" onclick="toggleSound()" class="w-9 h-9 rounded-xl bg-slate-800/80 hover:bg-slate-700 border border-slate-700/80 flex items-center justify-center text-slate-300 transition cursor-pointer" title="تفعيل/كتم المؤثرات الصوتية">
          <i id="sound-icon" class="fa-solid fa-volume-high text-sm text-emerald-400"></i>
        </button>

        <!-- Leave Room Button -->
        <button id="leave-room-btn" onclick="confirmLeaveModal()" class="hidden w-9 h-9 rounded-xl bg-rose-950/60 hover:bg-rose-900/80 border border-rose-800/60 flex items-center justify-center text-rose-300 transition cursor-pointer" title="مغادرة الغرفة">
          <i class="fa-solid fa-right-from-bracket text-sm"></i>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Content Wrapper -->
  <main id="app-container" class="max-w-3xl mx-auto px-4 py-6 pb-20">

    <!-- Loading Overlay -->
    <div id="loading-screen" class="flex flex-col items-center justify-center py-24 text-center">
      <div class="w-14 h-14 border-4 border-rose-600/30 border-t-rose-500 rounded-full animate-spin mb-4"></div>
      <p class="text-slate-300 font-bold text-lg">جاري الاتصال بالسيرفر الحي...</p>
      <p class="text-slate-500 text-sm mt-1">تجهيز غرف اللعب الأونلاين</p>
    </div>

    <!-- SCREEN 1: LANDING (CREATE OR JOIN ROOM) -->
    <section id="screen-landing" class="hidden space-y-6">
      <div class="text-center space-y-2 py-3">
        <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-indigo-950/80 border border-indigo-700/50 text-indigo-300 text-xs font-bold mb-1">
          <i class="fa-brands fa-discord text-indigo-400"></i>
          <span>العب أونلاين مع أصحابك في الروم الصوتي</span>
        </div>
        <h2 class="text-3xl sm:text-4xl font-black text-white">مين المافيا اللي وسطكم؟</h2>
        <p class="text-slate-400 text-sm sm:text-base max-w-lg mx-auto font-tajawal">
          اعمل غرفة وابعت الرابط أو الكود للشباب في الديسكورد، وكل واحد هيوصله دوره السري على شاشته في نفس اللحظة!
        </p>
      </div>

      <!-- Invite Auto-Fill Banner (Shown if URL contains ?room=XXXX) -->
      <div id="invite-detected-banner" class="hidden bg-indigo-950/80 border border-indigo-500/60 rounded-2xl p-4 flex items-center justify-between gap-3 shadow-lg">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-indigo-600/30 border border-indigo-400/40 flex items-center justify-center text-indigo-300 text-lg">
            <i class="fa-solid fa-envelope-open-text"></i>
          </div>
          <div>
            <div class="text-xs text-indigo-300 font-bold">تمت دعوتك للانضمام إلى غرفة!</div>
            <div class="text-sm font-black text-white">اكتب اسمك واضغط "انضمام للغرفة" بالأسفل</div>
          </div>
        </div>
      </div>

      <!-- Player Name Input Card -->
      <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-5 shadow-xl">
        <label for="player-name-input" class="block text-sm font-bold text-slate-300 mb-2">
          <i class="fa-solid fa-signature text-rose-500 ml-1"></i> اسمك في اللعبة (كما يظهر في الديسكورد)
        </label>
        <input
          type="text"
          id="player-name-input"
          maxlength="18"
          placeholder="اكتب اسمك أو لقبك هنا..."
          class="w-full bg-slate-950 border border-slate-700 focus:border-rose-500 focus:ring-2 focus:ring-rose-500/20 rounded-xl px-4 py-3.5 text-white placeholder-slate-500 font-bold outline-none transition"
        />
      </div>

      <!-- Action Grid: Create vs Join -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <!-- Create Room Card -->
        <div class="bg-gradient-to-b from-slate-900 to-slate-950 border border-slate-800 hover:border-rose-600/50 rounded-2xl p-6 flex flex-col justify-between shadow-xl transition">
          <div class="space-y-2 mb-6">
            <div class="w-12 h-12 rounded-2xl bg-rose-600/15 border border-rose-500/30 flex items-center justify-center text-rose-500 text-xl mb-3">
              <i class="fa-solid fa-crown"></i>
            </div>
            <h3 class="text-xl font-extrabold text-white">إنشاء غرفة جديدة</h3>
            <p class="text-slate-400 text-sm font-tajawal leading-relaxed">
              تكون إنت الهوست (المشرف)، تتحكم في عدد المافيا، حماية الدكتور، ووقت النقاش.
            </p>
          </div>
          <button
            onclick="handleCreateRoom()"
            id="btn-create-room"
            class="w-full py-3.5 px-5 rounded-xl bg-gradient-to-r from-rose-600 to-red-700 hover:from-rose-500 hover:to-red-600 active:scale-[0.99] text-white font-extrabold shadow-lg shadow-rose-950/60 transition flex items-center justify-center gap-2 cursor-pointer"
          >
            <i class="fa-solid fa-plus-circle"></i>
            <span>إنشاء غرفة جديدة</span>
          </button>
        </div>

        <!-- Join Room Card -->
        <div class="bg-gradient-to-b from-slate-900 to-slate-950 border border-slate-800 hover:border-indigo-600/50 rounded-2xl p-6 flex flex-col justify-between shadow-xl transition">
          <div class="space-y-3 mb-6">
            <div class="w-12 h-12 rounded-2xl bg-indigo-600/15 border border-indigo-500/30 flex items-center justify-center text-indigo-400 text-xl mb-3">
              <i class="fa-solid fa-door-open"></i>
            </div>
            <h3 class="text-xl font-extrabold text-white">انضمام للغرفة</h3>
            <p class="text-slate-400 text-sm font-tajawal">
              معاك كود الغرفة من صاحبك؟ اكتبه هنا وادخل اللوبي فوراً.
            </p>
            <input
              type="text"
              id="room-code-input"
              maxlength="6"
              placeholder="كود الغرفة (مثال: A7K9)"
              class="w-full bg-slate-950 border border-slate-700 focus:border-indigo-500 focus:ring-2 focus:ring-indigo-500/20 rounded-xl px-4 py-3 text-center tracking-widest uppercase text-amber-400 placeholder-slate-600 font-black text-lg outline-none transition"
            />
          </div>
          <button
            onclick="handleJoinRoom()"
            id="btn-join-room"
            class="w-full py-3.5 px-5 rounded-xl bg-indigo-600 hover:bg-indigo-500 active:scale-[0.99] text-white font-extrabold shadow-lg shadow-indigo-950/60 transition flex items-center justify-center gap-2 cursor-pointer"
          >
            <i class="fa-solid fa-right-to-bracket"></i>
            <span>انضمام للغرفة</span>
          </button>
        </div>
      </div>

      <!-- Quick Rules Summary -->
      <div class="bg-slate-900/60 border border-slate-800/80 rounded-2xl p-5">
        <h4 class="text-sm font-extrabold text-slate-300 mb-3 flex items-center gap-2">
          <i class="fa-solid fa-book-open text-amber-400"></i> شرح سريع للأدوار
        </h4>
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 text-xs">
          <div class="bg-slate-950/80 border border-rose-900/40 rounded-xl p-3">
            <div class="text-rose-500 font-extrabold text-sm mb-1"><i class="fa-solid fa-skull ml-1"></i> المافيا</div>
            <p class="text-slate-400 font-tajawal">يصحى بالليل ويختار ضحية يقتلها. لو اتنين مافيا بيشوفوا اختيار بعض.</p>
          </div>
          <div class="bg-slate-950/80 border border-emerald-900/40 rounded-xl p-3">
            <div class="text-emerald-400 font-extrabold text-sm mb-1"><i class="fa-solid fa-kit-medical ml-1"></i> الدكتور</div>
            <p class="text-slate-400 font-tajawal">يختار شخص يحميه كل ليلة. لو المافيا استهدفته، بينجو من الموت!</p>
          </div>
          <div class="bg-slate-950/80 border border-amber-900/40 rounded-xl p-3">
            <div class="text-amber-400 font-extrabold text-sm mb-1"><i class="fa-solid fa-magnifying-glass ml-1"></i> الشايب</div>
            <p class="text-slate-400 font-tajawal">يكشف ورقة لاعب واحد كل ليلة ويعرف فوراً إذا كان مافيا (شرير) ولا بريء.</p>
          </div>
          <div class="bg-slate-950/80 border border-sky-900/40 rounded-xl p-3">
            <div class="text-sky-400 font-extrabold text-sm mb-1"><i class="fa-solid fa-users ml-1"></i> مدني</div>
            <p class="text-slate-400 font-tajawal">يناقش ويستنتج في الصباح مع الشباب ويصوت لطرد المافيا.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- SCREEN 2: LOBBY (WAITING ROOM & HOST SETTINGS) -->
    <section id="screen-lobby" class="hidden space-y-5">
      <!-- Room Code & Discord Share Banner -->
      <div class="bg-gradient-to-r from-slate-900 via-slate-900 to-indigo-950/60 border border-indigo-500/30 rounded-2xl p-5 shadow-xl space-y-4">
        <div class="flex flex-col sm:flex-row items-center justify-between gap-4">
          <div class="text-center sm:text-right">
            <span class="text-xs font-bold text-indigo-300 block mb-1">
              <i class="fa-brands fa-discord ml-1"></i> انسخ الرابط أو الكود وابعته في شات الديسكورد:
            </span>
            <div class="flex items-center justify-center sm:justify-start gap-3">
              <span id="lobby-room-code" class="text-3xl sm:text-4xl font-black tracking-widest text-amber-400 select-all">----</span>
            </div>
          </div>

          <div class="text-center bg-slate-950/80 px-5 py-2.5 rounded-xl border border-slate-800">
            <div class="text-xs text-slate-400">اللاعبون المتصلون</div>
            <div class="text-xl font-black text-white"><span id="lobby-player-count" class="text-emerald-400">0</span> / 16</div>
          </div>
        </div>

        <!-- Copy Code & Copy Invite Link Buttons -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-1">
          <button onclick="copyRoomCode()" class="py-2.5 px-4 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-500/40 text-amber-300 text-xs sm:text-sm font-extrabold flex items-center justify-center gap-2 transition cursor-pointer">
            <i class="fa-regular fa-copy"></i>
            <span>نسخ كود الغرفة</span>
          </button>
          <button onclick="copyInviteLink()" class="py-2.5 px-4 rounded-xl bg-indigo-600/25 hover:bg-indigo-600/40 border border-indigo-500/50 text-indigo-200 text-xs sm:text-sm font-extrabold flex items-center justify-center gap-2 transition cursor-pointer">
            <i class="fa-solid fa-link"></i>
            <span>نسخ رابط الدعوة المباشر</span>
          </button>
        </div>

        <!-- Clear Discord Instruction Note -->
        <div class="bg-slate-950/70 border border-slate-800/90 rounded-xl px-3.5 py-2.5 text-xs text-slate-400 font-tajawal flex items-start gap-2">
          <i class="fa-solid fa-circle-info text-indigo-400 mt-0.5"></i>
          <span>معلومة للشباب: افتحوا الرابط على موبايلاتكم أو المتصفح وانتوا في الروم الصوتي، وخليكم صامتين وقت الليل عشان محدش يكشف التاني!</span>
        </div>
      </div>

      <!-- Connected Players List -->
      <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-5 shadow-xl">
        <div class="flex items-center justify-between mb-4">
          <h3 class="font-extrabold text-base text-white flex items-center gap-2">
            <i class="fa-solid fa-users text-indigo-400"></i> اللاعبون في الغرفة
          </h3>
          <span class="text-xs text-slate-400 font-tajawal">الحد الأدنى للبدء: 4 لاعبين</span>
        </div>
        <div id="lobby-players-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
          <!-- Players injected dynamically -->
        </div>
      </div>

      <!-- Host Game Settings -->
      <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-5 shadow-xl space-y-4">
        <div class="flex items-center justify-between">
          <h3 class="font-extrabold text-base text-white flex items-center gap-2">
            <i class="fa-solid fa-sliders text-rose-500"></i> إعدادات الجيم
          </h3>
          <span id="host-only-badge" class="text-xs bg-slate-800 text-slate-300 px-2.5 py-1 rounded-lg font-bold">يتحكم بها الهوست</span>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <!-- Mafia Count (Auto / 1 / 2) -->
          <div class="bg-slate-950 border border-slate-800 rounded-xl p-3.5 flex flex-col justify-between">
            <div class="flex items-center justify-between mb-2">
              <span class="text-sm font-bold text-rose-400"><i class="fa-solid fa-skull ml-1"></i> عدد المافيا</span>
            </div>
            <div class="grid grid-cols-3 gap-1.5">
              <button id="set-mafia-auto" onclick="updateHostSetting('mafiaMode', 'auto')" class="py-2 rounded-lg text-xs font-extrabold border transition">تلقائي</button>
              <button id="set-mafia-1" onclick="updateHostSetting('mafiaMode', '1')" class="py-2 rounded-lg text-xs font-extrabold border transition">1 مافيا</button>
              <button id="set-mafia-2" onclick="updateHostSetting('mafiaMode', '2')" class="py-2 rounded-lg text-xs font-extrabold border transition">2 مافيا</button>
            </div>
          </div>

          <!-- Discussion Timer Duration -->
          <div class="bg-slate-950 border border-slate-800 rounded-xl p-3.5 flex flex-col justify-between">
            <div class="flex items-center justify-between mb-2">
              <span class="text-sm font-bold text-sky-400"><i class="fa-solid fa-stopwatch ml-1"></i> مدة النقاش الصباحي</span>
            </div>
            <div class="grid grid-cols-3 gap-1.5">
              <button id="set-timer-60" onclick="updateHostSetting('discussionSeconds', 60)" class="py-2 rounded-lg text-xs font-extrabold border transition">60 ثانية</button>
              <button id="set-timer-120" onclick="updateHostSetting('discussionSeconds', 120)" class="py-2 rounded-lg text-xs font-extrabold border transition">120 ثانية</button>
              <button id="set-timer-180" onclick="updateHostSetting('discussionSeconds', 180)" class="py-2 rounded-lg text-xs font-extrabold border transition">180 ثانية</button>
            </div>
          </div>

          <!-- Doctor Self-Heal Toggle -->
          <div class="bg-slate-950 border border-slate-800 rounded-xl p-3.5 flex flex-col justify-between">
            <div class="flex items-center justify-between mb-2">
              <span class="text-sm font-bold text-emerald-400"><i class="fa-solid fa-kit-medical ml-1"></i> السماح للدكتور بحماية نفسه</span>
            </div>
            <button id="set-doctor-selfheal" onclick="toggleHostSetting('doctorSelfHeal')" class="w-full py-2 rounded-lg text-xs font-extrabold border transition">
              مسموح
            </button>
          </div>

          <!-- Active Special Roles Info -->
          <div class="bg-slate-950 border border-slate-800 rounded-xl p-3.5 flex flex-col justify-between">
            <div class="flex items-center justify-between mb-2">
              <span class="text-sm font-bold text-amber-400"><i class="fa-solid fa-masks-theater ml-1"></i> الأدوار الأساسية</span>
            </div>
            <div class="text-xs text-slate-300 font-bold bg-slate-900 border border-slate-800 rounded-lg py-2 px-3 text-center">
              1 دكتور + 1 شايب + مدنيين
            </div>
          </div>
        </div>

        <!-- Start Game Button (Host Only) -->
        <div id="host-start-container" class="pt-2 hidden">
          <button
            onclick="startGame()"
            id="btn-start-game"
            class="w-full py-4 rounded-xl bg-gradient-to-r from-emerald-600 to-teal-700 hover:from-emerald-500 hover:to-teal-600 text-white font-black text-lg shadow-lg shadow-emerald-950/60 transition flex items-center justify-center gap-2 cursor-pointer"
          >
            <i class="fa-solid fa-play"></i>
            <span>بدء اللعبة وتوزيع الأدوار</span>
          </button>
        </div>

        <div id="guest-waiting-msg" class="text-center py-3 text-sm text-slate-400 font-bold bg-slate-950/60 rounded-xl border border-slate-800/80">
          <i class="fa-solid fa-hourglass-half text-amber-400 ml-1 animate-pulse"></i> في انتظار الهوست لبدء اللعبة...
        </div>
      </div>
    </section>

    <!-- SCREEN 3: ROLE REVEAL PHASE -->
    <section id="screen-role-reveal" class="hidden space-y-6 text-center py-4">
      <div class="space-y-1">
        <span class="px-3 py-1 rounded-full bg-amber-500/15 border border-amber-500/30 text-amber-300 text-xs font-extrabold">
          المرحلة الأولى: كشف الهوية السرية
        </span>
        <h2 class="text-2xl sm:text-3xl font-black text-white">ورقتك السرية وصلت!</h2>
        <p class="text-slate-400 text-sm font-tajawal">اضغط على الكارت عشان تشوف دورك، ومتخليش حد يشوف شاشتك!</p>
      </div>

      <!-- Flip Card -->
      <div class="max-w-xs mx-auto perspective-1000 my-4">
        <div id="role-flip-card" onclick="flipRoleCard()" class="relative w-full h-80 cursor-pointer transform-style-3d">
          <!-- Front of Card -->
          <div class="absolute inset-0 backface-hidden rounded-3xl bg-gradient-to-br from-slate-800 via-slate-900 to-slate-950 border-2 border-slate-700 shadow-2xl flex flex-col items-center justify-center p-6">
            <div class="w-20 h-20 rounded-full bg-slate-800/90 border border-slate-600 flex items-center justify-center mb-4 float-anim">
              <i class="fa-solid fa-question text-4xl text-amber-400"></i>
            </div>
            <h3 class="text-xl font-black text-white mb-1">اضغط لكشف دورك</h3>
            <p class="text-xs text-slate-400 font-tajawal">تأكد إن مفيش حد باصص في موبايلك</p>
          </div>

          <!-- Back of Card -->
          <div id="role-card-back" class="absolute inset-0 backface-hidden rotate-y-180 rounded-3xl border-2 shadow-2xl flex flex-col items-center justify-center p-6 bg-slate-900">
            <div id="my-role-icon-wrap" class="w-20 h-20 rounded-2xl flex items-center justify-center mb-4 text-4xl">
              <i id="my-role-icon" class="fa-solid fa-user"></i>
            </div>
            <span class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-1">دورك في الجيم هو</span>
            <h3 id="my-role-title" class="text-3xl font-black mb-2">مدني</h3>
            <p id="my-role-desc" class="text-xs sm:text-sm text-slate-300 font-tajawal leading-relaxed"></p>
            <div id="fellow-mafia-box" class="hidden mt-3 px-3 py-1.5 rounded-xl bg-rose-950/90 border border-rose-700/60 text-xs text-rose-200 font-bold"></div>
          </div>
        </div>
      </div>

      <!-- Ready / Proceed Button -->
      <div class="max-w-xs mx-auto space-y-3">
        <button
          id="btn-role-ready"
          onclick="markRoleReady()"
          class="w-full py-3.5 px-6 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold shadow-lg transition flex items-center justify-center gap-2 cursor-pointer"
        >
          <i class="fa-solid fa-check-circle"></i>
          <span>فهمت دوري، جاهز!</span>
        </button>

        <div id="role-ready-status" class="text-xs text-slate-400 font-bold">
          في انتظار باقي اللاعبين...
        </div>

        <!-- Host Force Night Button -->
        <button
          id="btn-host-force-night"
          onclick="hostStartNightPhase()"
          class="hidden w-full py-2.5 px-4 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-amber-300 text-xs font-extrabold transition cursor-pointer"
        >
          بدء الليل الآن (تخطي الانتظار)
        </button>
      </div>
    </section>

    <!-- SCREEN 4: NIGHT PHASE -->
    <section id="screen-night" class="hidden space-y-5">
      <!-- Night Banner -->
      <div class="bg-slate-950/90 border border-indigo-900/50 rounded-2xl p-5 text-center shadow-2xl relative overflow-hidden">
        <div class="flex items-center justify-center gap-2 mb-2">
          <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-indigo-950 text-indigo-300 text-xs font-extrabold">
            <i class="fa-solid fa-moon text-amber-300"></i>
            <span>الليلة رقم <span id="night-round-num">1</span></span>
          </span>
          <span id="night-timer-badge" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-slate-900 border border-slate-700 text-amber-400 text-xs font-black">
            <i class="fa-regular fa-clock"></i>
            <span id="night-timer-text">45</span>ث
          </span>
        </div>
        <h2 class="text-2xl sm:text-3xl font-black text-white">المدينة نائمة... انتظر انتهاء الليل</h2>
        <p class="text-slate-400 text-xs sm:text-sm font-tajawal mt-1">
          الكل يلتزم الصمت في الديسكورد! أصحاب الأدوار ينفذون مهامهم الآن في السر.
        </p>

        <!-- Night Action Progress Indicator -->
        <div class="mt-4 flex flex-wrap items-center justify-center gap-2 text-xs">
          <span id="night-status-mafia" class="px-3 py-1 rounded-lg bg-slate-900 border border-slate-800 text-slate-400 font-bold">
            <i class="fa-solid fa-skull ml-1"></i> المافيا: يختار...
          </span>
          <span id="night-status-doctor" class="px-3 py-1 rounded-lg bg-slate-900 border border-slate-800 text-slate-400 font-bold">
            <i class="fa-solid fa-kit-medical ml-1"></i> الدكتور: يختار...
          </span>
          <span id="night-status-shayeb" class="px-3 py-1 rounded-lg bg-slate-900 border border-slate-800 text-slate-400 font-bold">
            <i class="fa-solid fa-magnifying-glass ml-1"></i> الشايب: يختار...
          </span>
        </div>
      </div>

      <!-- Spectator / Dead Banner -->
      <div id="night-dead-banner" class="hidden bg-rose-950/40 border border-rose-800/60 rounded-2xl p-5 text-center">
        <i class="fa-solid fa-ghost text-3xl text-rose-400 mb-2"></i>
        <h3 class="text-lg font-extrabold text-rose-200">إنت خارج اللعبة حالياً (مقتول/مطرود)</h3>
        <p class="text-xs text-rose-300/80 font-tajawal mt-1">خليك ساكت في الديسكورد واستمتع بالمشاهدة لحد ما الجيم يخلص!</p>
      </div>

      <!-- Role-Specific Night Action Container -->
      <div id="night-action-area" class="bg-slate-900/95 border border-slate-800 rounded-2xl p-5 shadow-xl">
        <!-- Injected dynamically -->
      </div>

      <!-- Host Force Resolve Night Button -->
      <div id="host-resolve-night-wrap" class="hidden">
        <button
          onclick="resolveNightPhase()"
          id="btn-resolve-night"
          class="w-full py-3.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-300 font-bold text-sm transition flex items-center justify-center gap-2 cursor-pointer"
        >
          <i class="fa-solid fa-forward"></i>
          <span>تخطي انتظار الأدوار وإعلان الصباح الآن</span>
        </button>
      </div>
    </section>

    <!-- SCREEN 5: DAY DISCUSSION PHASE -->
    <section id="screen-day" class="hidden space-y-5">
      <!-- Morning News Card -->
      <div id="morning-news-card" class="rounded-2xl p-6 text-center border shadow-2xl bg-slate-900/95 border-amber-500/40">
        <div class="flex items-center justify-center gap-2 mb-2">
          <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/15 text-amber-300 text-xs font-extrabold">
            <i class="fa-solid fa-sun text-amber-400"></i>
            <span>صباح اليوم رقم <span id="day-round-num">1</span></span>
          </span>
          <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-slate-950 border border-amber-500/40 text-amber-300 text-xs font-black">
            <i class="fa-solid fa-stopwatch"></i>
            <span id="day-timer-text">120</span>ث
          </span>
        </div>
        <h2 id="morning-headline" class="text-2xl sm:text-3xl font-black text-white mt-1">أشرقت الشمس على المدينة!</h2>
        <p id="morning-subtext" class="text-sm sm:text-base text-slate-300 font-tajawal mt-2 leading-relaxed"></p>
      </div>

      <!-- Alive Players Roster -->
      <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-5 shadow-xl">
        <div class="flex items-center justify-between mb-3">
          <h3 class="font-extrabold text-base text-white flex items-center gap-2">
            <i class="fa-solid fa-comments text-amber-400"></i> وقت النقاش في الديسكورد!
          </h3>
          <span class="text-xs font-bold text-emerald-400 bg-emerald-950/60 border border-emerald-800/50 px-2.5 py-1 rounded-lg">
            الأحياء المتبقون: <span id="day-alive-count">0</span>
          </span>
        </div>
        <p class="text-xs text-slate-400 font-tajawal mb-4">
          اتكلموا مع بعض، اسألوا بعض كنتوا فين بالليل، وحاولوا تكشفوا مين المافيا قبل انتهاء الوقت!
        </p>

        <div id="day-players-list" class="grid grid-cols-2 sm:grid-cols-3 gap-2.5">
          <!-- Alive & dead status cards -->
        </div>
      </div>

      <!-- Move to Voting Button (Host) -->
      <div id="host-start-voting-wrap" class="hidden">
        <button
          onclick="startVotingPhase()"
          class="w-full py-4 rounded-xl bg-gradient-to-r from-rose-600 to-red-700 hover:from-rose-500 hover:to-red-600 text-white font-black text-base shadow-lg shadow-rose-950/50 transition flex items-center justify-center gap-2 cursor-pointer"
        >
          <i class="fa-solid fa-gavel"></i>
          <span>بدء التصويت الآن</span>
        </button>
      </div>
      <div id="guest-discussion-wait" class="text-center text-xs text-slate-400 font-bold py-2">
        سيبدأ التصويت تلقائياً عند انتهاء المؤقت أو عندما يبدأه الهوست...
      </div>
    </section>

    <!-- SCREEN 6: VOTING PHASE -->
    <section id="screen-voting" class="hidden space-y-5">
      <div class="bg-slate-900/95 border border-rose-800/50 rounded-2xl p-5 text-center shadow-xl">
        <div class="flex items-center justify-center gap-2 mb-2">
          <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-rose-500/15 text-rose-400 text-xs font-extrabold">
            <i class="fa-solid fa-scale-balanced"></i> محكمة المدينة
          </span>
          <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-slate-950 border border-rose-500/40 text-rose-300 text-xs font-black">
            <i class="fa-regular fa-clock"></i>
            <span id="voting-timer-text">45</span>ث
          </span>
        </div>
        <h2 class="text-2xl font-black text-white">صوّت لطرد شخص واحد</h2>
        <p class="text-xs sm:text-sm text-slate-400 font-tajawal mt-1">
          بمجرد تصويت جميع الأحياء أو انتهاء الوقت، سيتم طرد صاحب أعلى أصوات وكشف دوره!
        </p>
        <div class="mt-3 text-xs font-bold text-amber-400">
          تم التصويت: <span id="votes-cast-count">0</span> / <span id="votes-total-alive">0</span>
        </div>
      </div>

      <!-- Voting Options Grid -->
      <div id="voting-candidates-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
        <!-- Candidate cards -->
      </div>

      <!-- Skip Vote Button -->
      <div id="skip-vote-wrap">
        <button
          id="btn-skip-vote"
          onclick="castVote('SKIP')"
          class="w-full py-3 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-200 font-bold text-sm transition flex items-center justify-center gap-2 cursor-pointer"
        >
          <i class="fa-solid fa-forward"></i>
          <span>تخطي التصويت (Skip) — <span id="skip-vote-count" class="text-amber-400">0</span> أصوات</span>
        </button>
      </div>

      <!-- Host Force Tally Votes Button -->
      <div id="host-tally-votes-wrap" class="hidden pt-2">
        <button
          onclick="resolveVotingPhase()"
          class="w-full py-3.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-300 font-bold text-sm transition flex items-center justify-center gap-2 cursor-pointer"
        >
          <i class="fa-solid fa-check-double"></i>
          <span>إنهاء التصويت وفرز الأصوات الآن</span>
        </button>
      </div>
    </section>

    <!-- SCREEN 7: VOTE RESULT INTERMISSION -->
    <section id="screen-vote-result" class="hidden space-y-5 text-center py-6">
      <div class="bg-slate-900/95 border border-slate-700 rounded-3xl p-7 max-w-md mx-auto shadow-2xl space-y-4">
        <div id="vote-result-icon" class="w-20 h-20 rounded-2xl mx-auto flex items-center justify-center text-4xl bg-slate-800 text-amber-400">
          <i class="fa-solid fa-gavel"></i>
        </div>
        <h2 id="vote-result-title" class="text-2xl font-black text-white">نتيجة التصويت</h2>
        <p id="vote-result-desc" class="text-sm text-slate-300 font-tajawal leading-relaxed"></p>
        <div id="vote-result-role-badge" class="hidden inline-block px-4 py-2 rounded-xl font-black text-sm border"></div>
      </div>

      <div id="host-next-night-wrap" class="hidden max-w-md mx-auto">
        <button
          onclick="hostStartNightPhase()"
          class="w-full py-4 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white font-black text-base shadow-lg transition flex items-center justify-center gap-2 cursor-pointer"
        >
          <i class="fa-solid fa-moon"></i>
          <span>بدء الليلة التالية</span>
        </button>
      </div>
      <div id="guest-next-night-wait" class="text-center text-xs text-slate-400 font-bold">
        في انتظار الهوست لبدء الليلة التالية...
      </div>
    </section>

    <!-- SCREEN 8: GAME OVER & SUMMARY -->
    <section id="screen-gameover" class="hidden space-y-6">
      <div id="gameover-banner" class="rounded-3xl p-7 text-center border-2 shadow-2xl">
        <div id="gameover-icon" class="text-5xl mb-3">🏆</div>
        <span class="text-xs font-extrabold uppercase tracking-widest opacity-80">نهاية المباراة</span>
        <h2 id="gameover-title" class="text-3xl sm:text-4xl font-black mt-1">فاز المواطنون!</h2>
        <p id="gameover-subtitle" class="text-sm sm:text-base mt-2 font-tajawal opacity-90"></p>
      </div>

      <!-- Full Roles Reveal Table -->
      <div class="bg-slate-900/95 border border-slate-800 rounded-2xl p-5 shadow-xl">
        <h3 class="font-extrabold text-base text-white mb-4 flex items-center gap-2">
          <i class="fa-solid fa-masks-theater text-amber-400"></i> كشف جميع الأدوار
        </h3>
        <div id="gameover-roles-list" class="space-y-2.5">
          <!-- All players and their true roles -->
        </div>
      </div>

      <!-- Play Again Button (Host) -->
      <div id="host-play-again-wrap" class="hidden">
        <button
          onclick="resetRoomToLobby()"
          class="w-full py-4 rounded-xl bg-gradient-to-r from-emerald-600 to-teal-700 hover:from-emerald-500 hover:to-teal-600 text-white font-black text-lg shadow-lg transition flex items-center justify-center gap-2 cursor-pointer"
        >
          <i class="fa-solid fa-rotate-right"></i>
          <span>لعب جيم جديد في نفس الغرفة</span>
        </button>
      </div>
      <div id="guest-gameover-wait" class="text-center text-xs text-slate-400 font-bold">
        في انتظار الهوست لبدء جيم جديد في نفس الغرفة...
      </div>
    </section>

  </main>

  <!-- Custom Leave Confirmation Modal -->
  <div id="leave-modal" class="hidden fixed inset-0 z-50 bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-slate-900 border border-slate-700 rounded-2xl max-w-sm w-full p-6 text-center space-y-4 shadow-2xl">
      <div class="w-12 h-12 rounded-full bg-rose-500/20 text-rose-400 flex items-center justify-center mx-auto text-xl">
        <i class="fa-solid fa-door-open"></i>
      </div>
      <h3 class="text-lg font-extrabold text-white">مغادرة الغرفة؟</h3>
      <p class="text-xs text-slate-400 font-tajawal">هل أنت متأكد إنك عاوز تخرج من الجيم الحالي؟</p>
      <div class="flex gap-3 pt-2">
        <button onclick="closeLeaveModal()" class="flex-1 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-bold text-sm cursor-pointer">إلغاء</button>
        <button onclick="executeLeaveRoom()" class="flex-1 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-bold text-sm cursor-pointer">خروج</button>
      </div>
    </div>
  </div>

  <!-- Firebase & Game Logic -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { getFirestore, doc, getDoc, setDoc, updateDoc, deleteDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    // ==========================================
    // 1. INITIALIZATION & GLOBAL STATE
    // ==========================================
    const appId = typeof __app_id !== 'undefined' ? __app_id : 'mafia-discord-ar';
    const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;

    let app, auth, db;
    let currentUser = null;
    let currentRoomCode = null;
    let roomUnsubscribe = null;
    let currentRoomData = null;
    let soundEnabled = true;
    let isCardFlipped = false;
    let lastKnownPhase = null;
    let localShayebResult = null;
    let phaseTimerInterval = null;
    let isAutoResolving = false;

    const NIGHT_DURATION_SEC = 45;
    const VOTING_DURATION_SEC = 45;

    // Role Metadata Definitions in Arabic
    const ROLES_META = {
      mafia: {
        title: 'مافيا',
        icon: 'fa-skull',
        colorClass: 'text-rose-500',
        bgClass: 'bg-rose-950/90 border-rose-500',
        iconWrap: 'bg-rose-600/20 text-rose-500 border border-rose-500/40',
        desc: 'مهمتك القضاء على المدنيين في السر كل ليلة وإقناعهم في الصباح إنك بريء!'
      },
      doctor: {
        title: 'دكتور',
        icon: 'fa-kit-medical',
        colorClass: 'text-emerald-400',
        bgClass: 'bg-emerald-950/90 border-emerald-500',
        iconWrap: 'bg-emerald-600/20 text-emerald-400 border border-emerald-500/40',
        desc: 'كل ليلة تختار شخص واحد تحميه من الموت. لو المافيا حاولت تقتله، هينجو!'
      },
      shayeb: {
        title: 'الشايب (المحقق)',
        icon: 'fa-magnifying-glass',
        colorClass: 'text-amber-400',
        bgClass: 'bg-amber-950/90 border-amber-500',
        iconWrap: 'bg-amber-600/20 text-amber-400 border border-amber-500/40',
        desc: 'كل ليلة تكشف ورقة شخص واحد وتعرف فوراً هل هو مافيا (شرير) ولا بريء (مدني).'
      },
      citizen: {
        title: 'مدني',
        icon: 'fa-user-shield',
        colorClass: 'text-sky-400',
        bgClass: 'bg-sky-950/90 border-sky-500',
        iconWrap: 'bg-sky-600/20 text-sky-400 border border-sky-500/40',
        desc: 'ركز في كلام الشباب في الديسكورد، حلل التصرفات، وصوّت لطرد المافيا!'
      }
    };

    // ==========================================
    // 2. WEB AUDIO API SYNTHESIZED SOUND EFFECTS
    // ==========================================
    const AudioCtx = window.AudioContext || window.webkitAudioContext;
    let audioCtx = null;

    function playCue(type) {
      if (!soundEnabled) return;
      try {
        if (!audioCtx) audioCtx = new AudioCtx();
        if (audioCtx.state === 'suspended') audioCtx.resume();

        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.connect(gain);
        gain.connect(audioCtx.destination);

        const now = audioCtx.currentTime;

        if (type === 'night') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(160, now);
          osc.frequency.exponentialRampToValueAtTime(95, now + 0.9);
          gain.gain.setValueAtTime(0.18, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.95);
          osc.start(now);
          osc.stop(now + 0.95);
        } else if (type === 'morning') {
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(440, now);
          osc.frequency.setValueAtTime(554.37, now + 0.15);
          osc.frequency.setValueAtTime(659.25, now + 0.3);
          gain.gain.setValueAtTime(0.16, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.75);
          osc.start(now);
          osc.stop(now + 0.75);
        } else if (type === 'action') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(520, now);
          osc.frequency.exponentialRampToValueAtTime(780, now + 0.12);
          gain.gain.setValueAtTime(0.12, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.14);
          osc.start(now);
          osc.stop(now + 0.14);
        } else if (type === 'elim') {
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(130, now);
          osc.frequency.exponentialRampToValueAtTime(55, now + 0.6);
          gain.gain.setValueAtTime(0.18, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.65);
          osc.start(now);
          osc.stop(now + 0.65);
        }
      } catch (e) {
        // Ignore restricted audio context errors
      }
    }

    window.toggleSound = () => {
      soundEnabled = !soundEnabled;
      const icon = document.getElementById('sound-icon');
      icon.className = soundEnabled ? 'fa-solid fa-volume-high text-sm text-emerald-400' : 'fa-solid fa-volume-xmark text-sm text-slate-500';
      showToast(soundEnabled ? 'تم تفعيل المؤثرات الصوتية' : 'تم كتم الصوت', 'info');
    };

    // ==========================================
    // 3. UI HELPERS & CLIPBOARD SHARING
    // ==========================================
    function showToast(message, type = 'info') {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');
      const styles = {
        info: 'bg-slate-800 border-slate-600 text-white',
        success: 'bg-emerald-950 border-emerald-500 text-emerald-200',
        error: 'bg-rose-950 border-rose-500 text-rose-200',
        warning: 'bg-amber-950 border-amber-500 text-amber-200'
      };
      toast.className = `${styles[type] || styles.info} border px-4 py-3 rounded-xl shadow-2xl text-xs sm:text-sm font-bold text-center transition-all duration-300 transform translate-y-0 opacity-100`;
      toast.textContent = message;
      container.appendChild(toast);

      setTimeout(() => {
        toast.classList.add('opacity-0', '-translate-y-2');
        setTimeout(() => toast.remove(), 300);
      }, 3200);
    }

    function copyTextFallback(text) {
      const tempInput = document.createElement('input');
      tempInput.value = text;
      document.body.appendChild(tempInput);
      tempInput.select();
      document.execCommand('copy');
      document.body.removeChild(tempInput);
    }

    window.copyRoomCode = () => {
      if (!currentRoomCode) return;
      copyTextFallback(currentRoomCode);
      showToast(`تم نسخ كود الغرفة (${currentRoomCode})! ابعته في الديسكورد`, 'success');
      playCue('action');
    };

    window.copyInviteLink = () => {
      if (!currentRoomCode) return;
      const url = new URL(window.location.href);
      url.searchParams.set('room', currentRoomCode);
      copyTextFallback(url.toString());
      showToast('تم نسخ رابط الدعوة المباشر! ابعته للشباب في الديسكورد', 'success');
      playCue('action');
    };

    function checkUrlInviteParam() {
      try {
        const params = new URLSearchParams(window.location.search);
        const roomParam = params.get('room');
        if (roomParam && roomParam.trim().length >= 4) {
          const cleanCode = roomParam.trim().toUpperCase().slice(0, 6);
          document.getElementById('room-code-input').value = cleanCode;
          document.getElementById('invite-detected-banner').classList.remove('hidden');
        }
      } catch (e) {
        // Ignore URL parsing issues in sandboxed frames
      }
    }

    function showScreen(screenId) {
      const screens = [
        'loading-screen',
        'screen-landing',
        'screen-lobby',
        'screen-role-reveal',
        'screen-night',
        'screen-day',
        'screen-voting',
        'screen-vote-result',
        'screen-gameover'
      ];
      screens.forEach(id => {
        const el = document.getElementById(id);
        if (el) el.classList.add('hidden');
      });
      const target = document.getElementById(screenId);
      if (target) target.classList.remove('hidden');

      document.body.classList.remove('night-theme', 'day-theme');
      if (screenId === 'screen-night') {
        document.body.classList.add('night-theme');
      } else if (screenId === 'screen-day' || screenId === 'screen-voting') {
        document.body.classList.add('day-theme');
      }
    }

    // ==========================================
    // 4. FIREBASE AUTH & RECONNECTION BOOTSTRAP
    // ==========================================
    async function initFirebase() {
      try {
        if (!firebaseConfig) {
          showToast('خطأ في إعدادات الاتصال بالسيرفر', 'error');
          return;
        }
        app = initializeApp(firebaseConfig);
        auth = getAuth(app);
        db = getFirestore(app);

        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }

        onAuthStateChanged(auth, async (user) => {
          if (user) {
            currentUser = user;
            checkUrlInviteParam();

            const savedRoom = sessionStorage.getItem('mafia_active_room');
            if (savedRoom && !currentRoomCode) {
              const snap = await getDoc(getRoomDocRef(savedRoom));
              if (snap.exists() && snap.data().players?.[user.uid]) {
                subscribeToRoom(savedRoom);
                return;
              } else {
                sessionStorage.removeItem('mafia_active_room');
              }
            }

            if (!currentRoomCode) {
              showScreen('screen-landing');
            }
          }
        });
      } catch (err) {
        console.error('Firebase Init Error:', err);
        showToast('تعذر الاتصال بالإنترنت، حاول تحديث الصفحة', 'error');
      }
    }

    function getRoomDocRef(code) {
      return doc(db, 'artifacts', appId, 'public', 'data', 'mafia_rooms', code.toUpperCase());
    }

    function generateRoomCode() {
      const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
      let code = '';
      for (let i = 0; i < 4; i++) {
        code += chars.charAt(Math.floor(Math.random() * chars.length));
      }
      return code;
    }

    // ==========================================
    // 5. ROOM CREATION, JOINING & REAL-TIME SYNC
    // ==========================================
    window.handleCreateRoom = async () => {
      if (!currentUser) return showToast('جاري تجهيز الاتصال، انتظر لحظة...', 'warning');
      const nameInput = document.getElementById('player-name-input').value.trim();
      if (!nameInput) {
        return showToast('من فضلك اكتب اسمك الأول!', 'warning');
      }

      const btn = document.getElementById('btn-create-room');
      btn.disabled = true;

      try {
        let code = generateRoomCode();
        let roomRef = getRoomDocRef(code);
        let snap = await getDoc(roomRef);
        while (snap.exists()) {
          code = generateRoomCode();
          roomRef = getRoomDocRef(code);
          snap = await getDoc(roomRef);
        }

        const initialRoomData = {
          roomCode: code,
          hostId: currentUser.uid,
          phase: 'lobby',
          phaseEndsAt: null,
          round: 0,
          settings: {
            mafiaMode: 'auto',
            doctorSelfHeal: true,
            discussionSeconds: 120
          },
          players: {
            [currentUser.uid]: {
              uid: currentUser.uid,
              name: nameInput,
              role: null,
              alive: true,
              ready: false,
              joinedAt: Date.now()
            }
          },
          nightActions: {
            mafiaVotes: {},
            doctorTarget: null,
            shayebTarget: null,
            shayebDone: false
          },
          morningReport: {
            headline: '',
            subtext: '',
            killedUid: null,
            saved: false
          },
          votes: {},
          voteResult: {
            title: '',
            desc: '',
            eliminatedUid: null,
            eliminatedRole: null
          },
          winner: null
        };

        await setDoc(roomRef, initialRoomData);
        playCue('action');
        subscribeToRoom(code);
      } catch (err) {
        console.error(err);
        showToast('حدث خطأ أثناء إنشاء الغرفة', 'error');
      } finally {
        btn.disabled = false;
      }
    };

    window.handleJoinRoom = async () => {
      if (!currentUser) return showToast('جاري تجهيز الاتصال، انتظر لحظة...', 'warning');
      const nameInput = document.getElementById('player-name-input').value.trim();
      const codeInput = document.getElementById('room-code-input').value.trim().toUpperCase();

      if (!nameInput) return showToast('اكتب اسمك الأول قبل ما تدخل الغرفة!', 'warning');
      if (codeInput.length < 4) return showToast('اكتب كود الغرفة المكون من 4 حروف', 'warning');

      const btn = document.getElementById('btn-join-room');
      btn.disabled = true;

      try {
        const roomRef = getRoomDocRef(codeInput);
        const snap = await getDoc(roomRef);

        if (!snap.exists()) {
          showToast('مفيش غرفة بالكود ده! اتأكد من الكود', 'error');
          btn.disabled = false;
          return;
        }

        const data = snap.data();
        const playerCount = Object.keys(data.players || {}).length;

        if (data.phase !== 'lobby' && !data.players[currentUser.uid]) {
          showToast('الجيم شغال حالياً في الغرفة دي، استنى الجيم الجاي!', 'warning');
          btn.disabled = false;
          return;
        }

        if (playerCount >= 16 && !data.players[currentUser.uid]) {
          showToast('الغرفة ممتلئة (الحد الأقصى 16 لاعب)', 'error');
          btn.disabled = false;
          return;
        }

        await updateDoc(roomRef, {
          [`players.${currentUser.uid}`]: {
            uid: currentUser.uid,
            name: nameInput,
            role: data.players[currentUser.uid]?.role || null,
            alive: data.players[currentUser.uid]?.alive ?? true,
            ready: data.players[currentUser.uid]?.ready ?? false,
            joinedAt: data.players[currentUser.uid]?.joinedAt || Date.now()
          }
        });

        playCue('action');
        subscribeToRoom(codeInput);
      } catch (err) {
        console.error(err);
        showToast('تعذر الانضمام للغرفة', 'error');
      } finally {
        btn.disabled = false;
      }
    };

    function subscribeToRoom(code) {
      if (roomUnsubscribe) roomUnsubscribe();
      currentRoomCode = code;
      sessionStorage.setItem('mafia_active_room', code);

      document.getElementById('header-room-badge').classList.remove('hidden');
      document.getElementById('header-room-badge').classList.add('flex');
      document.getElementById('header-room-code').textContent = code;
      document.getElementById('leave-room-btn').classList.remove('hidden');

      const roomRef = getRoomDocRef(code);
      roomUnsubscribe = onSnapshot(
        roomRef,
        (docSnap) => {
          if (!docSnap.exists()) {
            showToast('تم إغلاق الغرفة من قبل الهوست', 'warning');
            cleanupAndReturnHome();
            return;
          }
          currentRoomData = docSnap.data();
          renderGameState(currentRoomData);
        },
        (error) => {
          console.error('Snapshot listener error:', error);
          showToast('انقطع الاتصال بالغرفة', 'error');
        }
      );
    }

    window.confirmLeaveModal = () => {
      document.getElementById('leave-modal').classList.remove('hidden');
    };
    window.closeLeaveModal = () => {
      document.getElementById('leave-modal').classList.add('hidden');
    };
    window.executeLeaveRoom = async () => {
      closeLeaveModal();
      if (!currentRoomCode || !currentUser || !currentRoomData) {
        cleanupAndReturnHome();
        return;
      }
      try {
        const roomRef = getRoomDocRef(currentRoomCode);
        const players = { ...currentRoomData.players };
        delete players[currentUser.uid];
        const remainingIds = Object.keys(players);

        if (remainingIds.length === 0) {
          await deleteDoc(roomRef);
        } else {
          const updates = { players };
          if (currentRoomData.hostId === currentUser.uid) {
            updates.hostId = remainingIds[0];
          }
          await updateDoc(roomRef, updates);
        }
      } catch (e) {
        console.error(e);
      }
      cleanupAndReturnHome();
    };

    function cleanupAndReturnHome() {
      if (roomUnsubscribe) roomUnsubscribe();
      if (phaseTimerInterval) clearInterval(phaseTimerInterval);
      roomUnsubscribe = null;
      currentRoomCode = null;
      currentRoomData = null;
      lastKnownPhase = null;
      isCardFlipped = false;
      localShayebResult = null;
      sessionStorage.removeItem('mafia_active_room');
      document.getElementById('header-room-badge').classList.add('hidden');
      document.getElementById('header-room-badge').classList.remove('flex');
      document.getElementById('leave-room-btn').classList.add('hidden');
      showScreen('screen-landing');
    }

    // ==========================================
    // 6. SYNCHRONIZED COUNTDOWN TIMER LOOP
    // ==========================================
    function startSyncedTimerLoop() {
      if (phaseTimerInterval) clearInterval(phaseTimerInterval);
      phaseTimerInterval = setInterval(() => {
        if (!currentRoomData || !currentRoomData.phaseEndsAt || !currentUser) return;
        const remainingMs = currentRoomData.phaseEndsAt - Date.now();
        const remainingSec = Math.max(0, Math.ceil(remainingMs / 1000));

        if (currentRoomData.phase === 'night') {
          const el = document.getElementById('night-timer-text');
          if (el) el.textContent = remainingSec;
          if (remainingSec === 0 && currentRoomData.hostId === currentUser.uid && !isAutoResolving) {
            isAutoResolving = true;
            resolveNightPhase().finally(() => { isAutoResolving = false; });
          }
        } else if (currentRoomData.phase === 'day') {
          const el = document.getElementById('day-timer-text');
          if (el) el.textContent = remainingSec;
          if (remainingSec === 0 && currentRoomData.hostId === currentUser.uid && !isAutoResolving) {
            isAutoResolving = true;
            startVotingPhase().finally(() => { isAutoResolving = false; });
          }
        } else if (currentRoomData.phase === 'voting') {
          const el = document.getElementById('voting-timer-text');
          if (el) el.textContent = remainingSec;
          if (remainingSec === 0 && currentRoomData.hostId === currentUser.uid && !isAutoResolving) {
            isAutoResolving = true;
            resolveVotingPhase().finally(() => { isAutoResolving = false; });
          }
        }
      }, 500);
    }

    // ==========================================
    // 7. MAIN STATE RENDERER & PHASE ROUTER
    // ==========================================
    function renderGameState(room) {
      if (!currentUser || !room) return;
      const isHost = room.hostId === currentUser.uid;
      const me = room.players[currentUser.uid];

      if (!me) {
        cleanupAndReturnHome();
        return;
      }

      if (lastKnownPhase !== room.phase) {
        isAutoResolving = false;
        if (room.phase === 'night') {
          playCue('night');
          localShayebResult = null;
        } else if (room.phase === 'day') {
          playCue('morning');
        } else if (room.phase === 'role_reveal') {
          isCardFlipped = false;
          document.getElementById('role-flip-card').classList.remove('rotate-y-180');
        }
        lastKnownPhase = room.phase;
      }

      switch (room.phase) {
        case 'lobby':
          showScreen('screen-lobby');
          renderLobby(room, isHost);
          break;
        case 'role_reveal':
          showScreen('screen-role-reveal');
          renderRoleReveal(room, isHost, me);
          break;
        case 'night':
          showScreen('screen-night');
          renderNightPhase(room, isHost, me);
          break;
        case 'day':
          showScreen('screen-day');
          renderDayPhase(room, isHost, me);
          break;
        case 'voting':
          showScreen('screen-voting');
          renderVotingPhase(room, isHost, me);
          break;
        case 'vote_result':
          showScreen('screen-vote-result');
          renderVoteResultPhase(room, isHost);
          break;
        case 'gameover':
          showScreen('screen-gameover');
          renderGameOverPhase(room, isHost);
          break;
      }
    }

    // ==========================================
    // 8. LOBBY & HOST SETTINGS LOGIC
    // ==========================================
    function renderLobby(room, isHost) {
      document.getElementById('lobby-room-code').textContent = room.roomCode;
      const playersList = Object.values(room.players).sort((a, b) => a.joinedAt - b.joinedAt);
      document.getElementById('lobby-player-count').textContent = playersList.length;

      const grid = document.getElementById('lobby-players-grid');
      grid.innerHTML = playersList.map(p => {
        const isPlayerHost = p.uid === room.hostId;
        const isMe = p.uid === currentUser.uid;
        return `
          <div class="flex items-center justify-between bg-slate-950/90 border ${isMe ? 'border-indigo-500/60' : 'border-slate-800'} rounded-xl px-4 py-3">
            <div class="flex items-center gap-2.5">
              <div class="w-8 h-8 rounded-full bg-gradient-to-tr from-slate-700 to-slate-600 flex items-center justify-center text-xs font-black text-white">
                ${escapeHtml(p.name.charAt(0))}
              </div>
              <div>
                <span class="font-bold text-sm text-white">${escapeHtml(p.name)}</span>
                ${isMe ? '<span class="text-[10px] bg-indigo-500/20 text-indigo-300 px-1.5 py-0.5 rounded mr-1">أنت</span>' : ''}
              </div>
            </div>
            ${isPlayerHost ? '<span class="text-xs font-extrabold text-amber-400 bg-amber-500/10 border border-amber-500/30 px-2.5 py-1 rounded-lg"><i class="fa-solid fa-crown ml-1"></i> الهوست</span>' : '<span class="text-xs text-emerald-400 font-bold"><i class="fa-solid fa-circle text-[8px] ml-1"></i> متصل</span>'}
          </div>
        `;
      }).join('');

      const settings = room.settings || { mafiaMode: 'auto', doctorSelfHeal: true, discussionSeconds: 120 };
      const mafiaMode = settings.mafiaMode || 'auto';
      const discussionSeconds = settings.discussionSeconds || 120;
      const doctorSelfHeal = settings.doctorSelfHeal !== false;

      ['auto', '1', '2'].forEach(mode => {
        const btn = document.getElementById(`set-mafia-${mode}`);
        if (btn) {
          btn.className = `py-2 rounded-lg text-xs font-extrabold border transition ${mafiaMode === mode ? 'bg-rose-600/25 border-rose-500 text-rose-300' : 'bg-slate-900 border-slate-800 text-slate-500'} ${isHost ? 'cursor-pointer' : 'cursor-default'}`;
        }
      });

      [60, 120, 180].forEach(sec => {
        const btn = document.getElementById(`set-timer-${sec}`);
        if (btn) {
          btn.className = `py-2 rounded-lg text-xs font-extrabold border transition ${discussionSeconds === sec ? 'bg-sky-600/25 border-sky-500 text-sky-300' : 'bg-slate-900 border-slate-800 text-slate-500'} ${isHost ? 'cursor-pointer' : 'cursor-default'}`;
        }
      });

      const btnSelfHeal = document.getElementById('set-doctor-selfheal');
      btnSelfHeal.textContent = doctorSelfHeal ? 'مسموح (يقدر يحمي نفسه)' : 'غير مسموح (يحمي غيره فقط)';
      btnSelfHeal.className = `w-full py-2 rounded-lg text-xs font-extrabold border transition ${doctorSelfHeal ? 'bg-emerald-600/25 border-emerald-500 text-emerald-300' : 'bg-slate-900 border-slate-700 text-slate-400'} ${isHost ? 'cursor-pointer' : 'cursor-default'}`;

      document.getElementById('host-only-badge').textContent = isHost ? 'إنت الهوست (اضغط للتعديل)' : 'يتحكم بها الهوست';
      if (isHost) {
        document.getElementById('host-start-container').classList.remove('hidden');
        document.getElementById('guest-waiting-msg').classList.add('hidden');
      } else {
        document.getElementById('host-start-container').classList.add('hidden');
        document.getElementById('guest-waiting-msg').classList.remove('hidden');
      }
    }

    window.updateHostSetting = async (key, value) => {
      if (!currentRoomData || currentRoomData.hostId !== currentUser.uid) return;
      const playerCount = Object.keys(currentRoomData.players).length;
      if (key === 'mafiaMode' && value === '2' && playerCount < 5) {
        showToast('يفضل وجود 5 لاعبين على الأقل لاختيار 2 مافيا!', 'warning');
      }
      try {
        await updateDoc(getRoomDocRef(currentRoomCode), {
          [`settings.${key}`]: value
        });
        playCue('action');
      } catch (e) {
        console.error(e);
      }
    };

    window.toggleHostSetting = async (key) => {
      if (!currentRoomData || currentRoomData.hostId !== currentUser.uid) return;
      const currentVal = currentRoomData.settings?.[key] !== false;
      try {
        await updateDoc(getRoomDocRef(currentRoomCode), {
          [`settings.${key}`]: !currentVal
        });
        playCue('action');
      } catch (e) {
        console.error(e);
      }
    };

    // ==========================================
    // 9. ROLE ASSIGNMENT & START GAME
    // ==========================================
    window.startGame = async () => {
      if (!currentRoomData || currentRoomData.hostId !== currentUser.uid) return;
      const playerIds = Object.keys(currentRoomData.players);
      const totalPlayers = playerIds.length;

      if (totalPlayers < 4) {
        return showToast('لازم يكون في الغرفة 4 لاعبين على الأقل عشان تبدأوا!', 'error');
      }

      const mafiaMode = currentRoomData.settings?.mafiaMode || 'auto';
      let actualMafia = 1;
      if (mafiaMode === 'auto') {
        actualMafia = totalPlayers >= 6 ? 2 : 1;
      } else if (mafiaMode === '2') {
        actualMafia = totalPlayers >= 5 ? 2 : 1;
      }

      const rolePool = [];
      for (let i = 0; i < actualMafia; i++) rolePool.push('mafia');
      rolePool.push('doctor');
      rolePool.push('shayeb');
      while (rolePool.length < totalPlayers) {
        rolePool.push('citizen');
      }

      for (let i = rolePool.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [rolePool[i], rolePool[j]] = [rolePool[j], rolePool[i]];
      }

      const updatedPlayers = {};
      playerIds.forEach((uid, idx) => {
        updatedPlayers[uid] = {
          ...currentRoomData.players[uid],
          role: rolePool[idx],
          alive: true,
          ready: false
        };
      });

      try {
        await updateDoc(getRoomDocRef(currentRoomCode), {
          phase: 'role_reveal',
          phaseEndsAt: null,
          round: 1,
          players: updatedPlayers,
          nightActions: {
            mafiaVotes: {},
            doctorTarget: null,
            shayebTarget: null,
            shayebDone: false
          },
          votes: {},
          winner: null
        });
        playCue('action');
      } catch (e) {
        console.error(e);
        showToast('حدث خطأ أثناء توزيع الأدوار', 'error');
      }
    };

    // ==========================================
    // 10. ROLE REVEAL SCREEN LOGIC
    // ==========================================
    window.flipRoleCard = () => {
      isCardFlipped = !isCardFlipped;
      const card = document.getElementById('role-flip-card');
      if (isCardFlipped) {
        card.classList.add('rotate-y-180');
        playCue('action');
      } else {
        card.classList.remove('rotate-y-180');
      }
    };

    function renderRoleReveal(room, isHost, me) {
      const roleInfo = ROLES_META[me.role] || ROLES_META.citizen;
      const cardBack = document.getElementById('role-card-back');
      cardBack.className = `absolute inset-0 backface-hidden rotate-y-180 rounded-3xl border-2 shadow-2xl flex flex-col items-center justify-center p-6 ${roleInfo.bgClass}`;

      document.getElementById('my-role-icon-wrap').className = `w-20 h-20 rounded-2xl flex items-center justify-center mb-4 text-4xl ${roleInfo.iconWrap}`;
      document.getElementById('my-role-icon').className = `fa-solid ${roleInfo.icon}`;
      document.getElementById('my-role-title').className = `text-3xl font-black mb-2 ${roleInfo.colorClass}`;
      document.getElementById('my-role-title').textContent = roleInfo.title;
      document.getElementById('my-role-desc').textContent = roleInfo.desc;

      const fellowBox = document.getElementById('fellow-mafia-box');
      if (me.role === 'mafia') {
        const otherMafia = Object.values(room.players).filter(p => p.role === 'mafia' && p.uid !== me.uid);
        if (otherMafia.length > 0) {
          fellowBox.classList.remove('hidden');
          fellowBox.innerHTML = `<i class="fa-solid fa-user-secret ml-1"></i> شريكك في المافيا: <span class="underline">${escapeHtml(otherMafia.map(m => m.name).join(' و '))}</span>`;
        } else {
          fellowBox.classList.add('hidden');
        }
      } else {
        fellowBox.classList.add('hidden');
      }

      const readyBtn = document.getElementById('btn-role-ready');
      if (me.ready) {
        readyBtn.disabled = true;
        readyBtn.className = 'w-full py-3.5 px-6 rounded-xl bg-slate-800 text-emerald-400 border border-emerald-500/40 font-extrabold flex items-center justify-center gap-2';
        readyBtn.innerHTML = '<i class="fa-solid fa-check-double"></i> <span>تم التأكيد، في انتظار البقية...</span>';
      } else {
        readyBtn.disabled = false;
        readyBtn.className = 'w-full py-3.5 px-6 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold shadow-lg transition flex items-center justify-center gap-2 cursor-pointer';
        readyBtn.innerHTML = '<i class="fa-solid fa-check-circle"></i> <span>فهمت دوري، جاهز!</span>';
      }

      const allPlayers = Object.values(room.players);
      const readyCount = allPlayers.filter(p => p.ready).length;
      document.getElementById('role-ready-status').textContent = `الجاهزون: ${readyCount} من ${allPlayers.length} لاعبين`;

      if (isHost) {
        document.getElementById('btn-host-force-night').classList.remove('hidden');
        if (readyCount === allPlayers.length && allPlayers.length > 0 && !isAutoResolving) {
          isAutoResolving = true;
          hostStartNightPhase().finally(() => { isAutoResolving = false; });
        }
      } else {
        document.getElementById('btn-host-force-night').classList.add('hidden');
      }
    }

    window.markRoleReady = async () => {
      if (!currentRoomCode || !currentUser) return;
      try {
        await updateDoc(getRoomDocRef(currentRoomCode), {
          [`players.${currentUser.uid}.ready`]: true
        });
        playCue('action');
      } catch (e) {
        console.error(e);
      }
    };

    window.hostStartNightPhase = async () => {
      if (!currentRoomData || currentRoomData.hostId !== currentUser.uid) return;
      const nextRound = currentRoomData.phase === 'role_reveal' ? 1 : (currentRoomData.round || 1) + 1;
      try {
        await updateDoc(getRoomDocRef(currentRoomCode), {
          phase: 'night',
          phaseEndsAt: Date.now() + NIGHT_DURATION_SEC * 1000,
          round: nextRound,
          nightActions: {
            mafiaVotes: {},
            doctorTarget: null,
            shayebTarget: null,
            shayebDone: false
          }
        });
      } catch (e) {
        console.error(e);
      }
    };

    // ==========================================
    // 11. NIGHT PHASE LOGIC & AUTOMATIC RESOLUTION
    // ==========================================
    function renderNightPhase(room, isHost, me) {
      document.getElementById('night-round-num').textContent = room.round;

      const alivePlayers = Object.values(room.players).filter(p => p.alive);
      const aliveMafia = alivePlayers.filter(p => p.role === 'mafia');
      const aliveDoctor = alivePlayers.find(p => p.role === 'doctor');
      const aliveShayeb = alivePlayers.find(p => p.role === 'shayeb');

      const nightActions = room.nightActions || { mafiaVotes: {}, doctorTarget: null, shayebDone: false };
      const mafiaVotedCount = Object.keys(nightActions.mafiaVotes || {}).length;
      const mafiaDone = mafiaVotedCount >= aliveMafia.length;
      const doctorDone = !aliveDoctor || Boolean(nightActions.doctorTarget);
      const shayebDone = !aliveShayeb || Boolean(nightActions.shayebDone);

      updateNightPill('night-status-mafia', 'المافيا', 'fa-skull', true, mafiaDone);
      updateNightPill('night-status-doctor', 'الدكتور', 'fa-kit-medical', Boolean(aliveDoctor), doctorDone);
      updateNightPill('night-status-shayeb', 'الشايب', 'fa-magnifying-glass', Boolean(aliveShayeb), shayebDone);

      if (isHost && mafiaDone && doctorDone && shayebDone && !isAutoResolving) {
        isAutoResolving = true;
        setTimeout(() => {
          resolveNightPhase().finally(() => { isAutoResolving = false; });
        }, 1200);
      }

      const actionArea = document.getElementById('night-action-area');
      const deadBanner = document.getElementById('night-dead-banner');

      if (!me.alive) {
        deadBanner.classList.remove('hidden');
        actionArea.classList.add('hidden');
      } else {
        deadBanner.classList.add('hidden');
        actionArea.classList.remove('hidden');

        if (me.role === 'mafia') {
          renderMafiaNightMenu(actionArea, alivePlayers, aliveMafia, nightActions, me);
        } else if (me.role === 'doctor') {
          renderDoctorNightMenu(actionArea, alivePlayers, nightActions, room.settings?.doctorSelfHeal !== false);
        } else if (me.role === 'shayeb') {
          renderShayebNightMenu(actionArea, alivePlayers, nightActions, me);
        } else {
          actionArea.innerHTML = `
            <div class="text-center py-6 space-y-3">
              <div class="w-16 h-16 rounded-full bg-indigo-950/80 border border-indigo-700/50 flex items-center justify-center mx-auto text-indigo-300 text-2xl float-anim">
                <i class="fa-solid fa-bed"></i>
              </div>
              <h3 class="text-lg font-extrabold text-white">المدينة نائمة... انتظر انتهاء الليل</h3>
              <p class="text-xs sm:text-sm text-slate-400 font-tajawal max-w-md mx-auto">
                أنت مدني بريء! التزم الصمت في الديسكورد لحد ما المافيا والدكتور والشايب يخلصوا اختياراتهم ويطلع الصباح تلقائياً.
              </p>
            </div>
          `;
        }
      }

      const hostResolveWrap = document.getElementById('host-resolve-night-wrap');
      if (isHost) {
        hostResolveWrap.classList.remove('hidden');
      } else {
        hostResolveWrap.classList.add('hidden');
      }
    }

    function updateNightPill(elId, label, icon, isActiveInGame, isDone) {
      const el = document.getElementById(elId);
      if (!isActiveInGame) {
        el.classList.add('hidden');
        return;
      }
      el.classList.remove('hidden');
      if (isDone) {
        el.className = 'px-3 py-1 rounded-lg bg-emerald-950/70 border border-emerald-600/50 text-emerald-300 font-bold';
        el.innerHTML = `<i class="fa-solid fa-check ml-1"></i> ${label}: تم`;
      } else {
        el.className = 'px-3 py-1 rounded-lg bg-slate-900 border border-amber-500/40 text-amber-300 font-bold animate-pulse';
        el.innerHTML = `<i class="fa-solid ${icon} ml-1"></i> ${label}: يختار...`;
      }
    }

    function renderMafiaNightMenu(container, alivePlayers, aliveMafia, nightActions, me) {
      const targets = alivePlayers.filter(p => p.role !== 'mafia');
      const myChoice = nightActions.mafiaVotes?.[me.uid] || null;

      let partnerInfo = '';
      if (aliveMafia.length > 1) {
        const partner = aliveMafia.find(m => m.uid !== me.uid);
        const partnerVoteUid = partner ? nightActions.mafiaVotes?.[partner.uid] : null;
        const partnerTargetName = partnerVoteUid ? currentRoomData.players[partnerVoteUid]?.name : 'لسه بيختار...';
        partnerInfo = `
          <div class="mb-3 px-3.5 py-2.5 rounded-xl bg-rose-950/70 border border-rose-700/70 text-xs text-rose-200 flex items-center justify-between">
            <span><i class="fa-solid fa-user-secret ml-1"></i> اختيار شريكك (${escapeHtml(partner?.name || '')}):</span>
            <span class="font-extrabold text-amber-300">${escapeHtml(partnerTargetName)}</span>
          </div>
        `;
      }

      container.innerHTML = `
        <div class="space-y-3">
          <div class="flex items-center gap-2 text-rose-500 font-black text-lg">
            <i class="fa-solid fa-skull"></i>
            <span>اختر ضحية الليلة</span>
          </div>
          <p class="text-xs text-slate-400 font-tajawal">اختيارك سري. لو في 2 مافيا، اتفقوا على نفس الضحية من خلال المؤشر المباشر.</p>
          ${partnerInfo}
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-1">
            ${targets.map(t => {
              const selected = myChoice === t.uid;
              return `
                <button onclick="submitMafiaTarget('${t.uid}')" class="p-3.5 rounded-xl border text-right font-bold text-sm flex items-center justify-between transition cursor-pointer ${selected ? 'bg-rose-600/25 border-rose-500 text-white glow-red' : 'bg-slate-950 hover:bg-slate-800 border-slate-800 text-slate-200'}">
                  <span>${escapeHtml(t.name)}</span>
                  ${selected ? '<span class="text-xs bg-rose-600 text-white px-2 py-0.5 rounded-lg">تم الاستهداف</span>' : '<i class="fa-solid fa-crosshairs text-slate-600"></i>'}
                </button>
              `;
            }).join('')}
          </div>
        </div>
      `;
    }

    function renderDoctorNightMenu(container, alivePlayers, nightActions, allowSelfHeal) {
      const myChoice = nightActions.doctorTarget || null;
      const validTargets = allowSelfHeal
        ? alivePlayers
        : alivePlayers.filter(p => p.uid !== currentUser.uid);

      container.innerHTML = `
        <div class="space-y-3">
          <div class="flex items-center gap-2 text-emerald-400 font-black text-lg">
            <i class="fa-solid fa-kit-medical"></i>
            <span>اختر شخصاً لحمايته الليلة</span>
          </div>
          <p class="text-xs text-slate-400 font-tajawal">
            ${allowSelfHeal ? 'تقدر تحمي نفسك أو أي لاعب تاني. لو المافيا اختارته، هينجو!' : 'حماية النفس معطلة في هذه الغرفة — اختر لاعب تاني لحمايته!'}
          </p>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-1">
            ${validTargets.map(t => {
              const selected = myChoice === t.uid;
              const isSelf = t.uid === currentUser.uid;
              return `
                <button onclick="submitDoctorTarget('${t.uid}')" class="p-3.5 rounded-xl border text-right font-bold text-sm flex items-center justify-between transition cursor-pointer ${selected ? 'bg-emerald-600/25 border-emerald-500 text-white' : 'bg-slate-950 hover:bg-slate-800 border-slate-800 text-slate-200'}">
                  <span>${escapeHtml(t.name)} ${isSelf ? '<span class="text-xs text-emerald-400">(نفسك)</span>' : ''}</span>
                  ${selected ? '<span class="text-xs bg-emerald-600 text-white px-2 py-0.5 rounded-lg"><i class="fa-solid fa-shield-heart ml-1"></i> محمي</span>' : '<i class="fa-solid fa-shield text-slate-600"></i>'}
                </button>
              `;
            }).join('')}
          </div>
        </div>
      `;
    }

    function renderShayebNightMenu(container, alivePlayers, nightActions, me) {
      const targets = alivePlayers.filter(p => p.uid !== me.uid);
      const alreadyInvestigated = nightActions.shayebDone;

      let resultBanner = '';
      if (alreadyInvestigated && localShayebResult) {
        const isMafia = localShayebResult.role === 'mafia';
        resultBanner = `
          <div class="p-4 rounded-2xl border-2 text-center space-y-1 ${isMafia ? 'bg-rose-950/80 border-rose-500 text-rose-200' : 'bg-emerald-950/80 border-emerald-500 text-emerald-200'}">
            <div class="text-xs font-bold opacity-80">نتيجة كشف الورقة السرية:</div>
            <div class="text-lg font-black">
              ${escapeHtml(localShayebResult.name)} هو: 
              <span class="underline">${isMafia ? 'مافيا (شرير) 🔪!' : 'بريء (مدني) ✅'}</span>
            </div>
            <p class="text-[11px] opacity-80 font-tajawal">احتفظ بالمعلومة دي واستخدمها بذكاء في نقاش الصباح!</p>
          </div>
        `;
      } else if (alreadyInvestigated) {
        resultBanner = `
          <div class="p-4 rounded-xl bg-amber-950/50 border border-amber-600/40 text-amber-200 text-xs font-bold text-center">
            تم كشف الورقة لهذه الليلة. انتظر طلوع الصباح!
          </div>
        `;
      }

      container.innerHTML = `
        <div class="space-y-3">
          <div class="flex items-center gap-2 text-amber-400 font-black text-lg">
            <i class="fa-solid fa-magnifying-glass"></i>
            <span>اكشف هوية لاعب واحد</span>
          </div>
          <p class="text-xs text-slate-400 font-tajawal">اختار لاعب عشان تكشف ورقته وتعرف إذا كان مافيا (شرير) ولا بريء (مدني).</p>
          ${resultBanner}
          ${!alreadyInvestigated ? `
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-1">
              ${targets.map(t => `
                <button onclick="submitShayebTarget('${t.uid}')" class="p-3.5 rounded-xl bg-slate-950 hover:bg-amber-950/40 border border-slate-800 hover:border-amber-500/60 text-right font-bold text-sm text-slate-200 flex items-center justify-between transition cursor-pointer">
                  <span>${escapeHtml(t.name)}</span>
                  <span class="text-xs text-amber-400 font-extrabold">كشف الورقة <i class="fa-solid fa-eye mr-1"></i></span>
                </button>
              `).join('')}
            </div>
          ` : ''}
        </div>
      `;
    }

    window.submitMafiaTarget = async (targetUid) => {
      if (!currentRoomCode || !currentUser) return;
      try {
        await updateDoc(getRoomDocRef(currentRoomCode), {
          [`nightActions.mafiaVotes.${currentUser.uid}`]: targetUid
        });
        playCue('action');
      } catch (e) {
        console.error(e);
      }
    };

    window.submitDoctorTarget = async (targetUid) => {
      if (!currentRoomCode || !currentUser) return;
      try {
        await updateDoc(getRoomDocRef(currentRoomCode), {
          'nightActions.doctorTarget': targetUid
        });
        playCue('action');
      } catch (e) {
        console.error(e);
      }
    };

    window.submitShayebTarget = async (targetUid) => {
      if (!currentRoomCode || !currentUser || !currentRoomData) return;
      if (currentRoomData.nightActions?.shayebDone) return;

      const targetPlayer = currentRoomData.players[targetUid];
      if (!targetPlayer) return;

      localShayebResult = {
        name: targetPlayer.name,
        role: targetPlayer.role
      };

      try {
        await updateDoc(getRoomDocRef(currentRoomCode), {
          'nightActions.shayebTarget': targetUid,
          'nightActions.shayebDone': true
        });
        playCue('action');
      } catch (e) {
        console.error(e);
      }
    };

    window.resolveNightPhase = async () => {
      if (!currentRoomData || currentRoomData.hostId !== currentUser.uid) return;
      if (currentRoomData.phase !== 'night') return;

      const room = currentRoomData;
      const nightActions = room.nightActions || {};
      const mafiaVotes = Object.values(nightActions.mafiaVotes || {});
      const doctorTarget = nightActions.doctorTarget;

      let chosenVictimUid = null;
      if (mafiaVotes.length > 0) {
        const counts = {};
        mafiaVotes.forEach(uid => { counts[uid] = (counts[uid] || 0) + 1; });
        const maxVotes = Math.max(...Object.values(counts));
        const topTargets = Object.keys(counts).filter(uid => counts[uid] === maxVotes);
        chosenVictimUid = topTargets[Math.floor(Math.random() * topTargets.length)];
      }

      const updatedPlayers = JSON.parse(JSON.stringify(room.players));
      let morningReport = {
        headline: 'نجا الجميع الليلة!',
        subtext: 'مرت الليلة بسلام ولم يمت أحد. ابدأوا النقاش في الديسكورد!',
        killedUid: null,
        saved: false
      };

      if (chosenVictimUid && updatedPlayers[chosenVictimUid]) {
        const victimName = updatedPlayers[chosenVictimUid].name;
        if (chosenVictimUid === doctorTarget) {
          morningReport = {
            headline: 'نجا الجميع الليلة! الدكتور أنقذ الضحية',
            subtext: 'المافيا حاولت تغتال أحد اللاعبين الليلة، لكن الدكتور تدخل في اللحظة الأخيرة وأنقذ حياته!',
            killedUid: null,
            saved: true
          };
        } else {
          updatedPlayers[chosenVictimUid].alive = false;
          morningReport = {
            headline: `تم اغتيال ${victimName} هذه الليلة!`,
            subtext: `صحينا الصبح لقينا (${victimName}) مقتول! يا ترى مين فيكم عملها؟`,
            killedUid: chosenVictimUid,
            saved: false
          };
        }
      }

      const discussionSec = room.settings?.discussionSeconds || 120;
      const winCheck = checkWinCondition(updatedPlayers);

      if (winCheck) {
        await updateDoc(getRoomDocRef(currentRoomCode), {
          players: updatedPlayers,
          morningReport,
          winner: winCheck,
          phase: 'gameover',
          phaseEndsAt: null
        });
      } else {
        await updateDoc(getRoomDocRef(currentRoomCode), {
          players: updatedPlayers,
          morningReport,
          votes: {},
          phase: 'day',
          phaseEndsAt: Date.now() + discussionSec * 1000
        });
      }
    };

    // ==========================================
    // 12. DAY DISCUSSION & LIVE VOTING PHASES
    // ==========================================
    function renderDayPhase(room, isHost, me) {
      document.getElementById('day-round-num').textContent = room.round;
      const report = room.morningReport || {};

      const newsCard = document.getElementById('morning-news-card');
      if (report.killedUid) {
        newsCard.className = 'rounded-2xl p-6 text-center border-2 shadow-2xl bg-rose-950/30 border-rose-600/60';
        document.getElementById('morning-headline').className = 'text-2xl sm:text-3xl font-black text-rose-400 mt-1';
      } else if (report.saved) {
        newsCard.className = 'rounded-2xl p-6 text-center border-2 shadow-2xl bg-emerald-950/30 border-emerald-500/60';
        document.getElementById('morning-headline').className = 'text-2xl sm:text-3xl font-black text-emerald-400 mt-1';
      } else {
        newsCard.className = 'rounded-2xl p-6 text-center border shadow-2xl bg-slate-900/95 border-amber-500/40';
        document.getElementById('morning-headline').className = 'text-2xl sm:text-3xl font-black text-amber-300 mt-1';
      }

      document.getElementById('morning-headline').textContent = report.headline || 'أشرقت الشمس!';
      document.getElementById('morning-subtext').textContent = report.subtext || '';

      const allPlayers = Object.values(room.players);
      const aliveCount = allPlayers.filter(p => p.alive).length;
      document.getElementById('day-alive-count').textContent = aliveCount;

      const listEl = document.getElementById('day-players-list');
      listEl.innerHTML = allPlayers.map(p => `
        <div class="p-3 rounded-xl border flex items-center justify-between ${p.alive ? 'bg-slate-950 border-slate-800 text-white' : 'bg-slate-950/40 border-rose-900/30 text-slate-500 line-through'}">
          <span class="font-bold text-xs sm:text-sm truncate">${escapeHtml(p.name)}</span>
          ${p.alive
            ? '<span class="text-[10px] bg-emerald-500/15 text-emerald-400 px-2 py-0.5 rounded-md font-bold">حي</span>'
            : '<span class="text-[10px] bg-rose-500/15 text-rose-400 px-2 py-0.5 rounded-md font-bold no-underline"><i class="fa-solid fa-skull"></i></span>'
          }
        </div>
      `).join('');

      if (isHost) {
        document.getElementById('host-start-voting-wrap').classList.remove('hidden');
        document.getElementById('guest-discussion-wait').classList.add('hidden');
      } else {
        document.getElementById('host-start-voting-wrap').classList.add('hidden');
        document.getElementById('guest-discussion-wait').classList.remove('hidden');
      }
    }

    window.startVotingPhase = async () => {
      if (!currentRoomData || currentRoomData.hostId !== currentUser.uid) return;
      try {
        await updateDoc(getRoomDocRef(currentRoomCode), {
          phase: 'voting',
          phaseEndsAt: Date.now() + VOTING_DURATION_SEC * 1000,
          votes: {}
        });
        playCue('action');
      } catch (e) {
        console.error(e);
      }
    };

    function renderVotingPhase(room, isHost, me) {
      const alivePlayers = Object.values(room.players).filter(p => p.alive);
      const votes = room.votes || {};
      const myVote = votes[me.uid] || null;

      const votesCount = Object.keys(votes).length;
      document.getElementById('votes-cast-count').textContent = votesCount;
      document.getElementById('votes-total-alive').textContent = alivePlayers.length;

      if (isHost && votesCount >= alivePlayers.length && alivePlayers.length > 0 && !isAutoResolving) {
        isAutoResolving = true;
        setTimeout(() => {
          resolveVotingPhase().finally(() => { isAutoResolving = false; });
        }, 900);
      }

      const tally = {};
      let skipCount = 0;
      Object.values(votes).forEach(target => {
        if (target === 'SKIP') skipCount++;
        else tally[target] = (tally[target] || 0) + 1;
      });

      document.getElementById('skip-vote-count').textContent = skipCount;

      const grid = document.getElementById('voting-candidates-grid');
      grid.innerHTML = alivePlayers.map(p => {
        const count = tally[p.uid] || 0;
        const isSelected = myVote === p.uid;
        const canVote = me.alive;

        return `
          <button
            ${canVote ? `onclick="castVote('${p.uid}')"` : 'disabled'}
            class="p-4 rounded-2xl border text-right flex items-center justify-between transition ${isSelected ? 'bg-rose-600/25 border-rose-500 text-white shadow-lg' : 'bg-slate-900/90 hover:bg-slate-800 border-slate-800 text-slate-200'} ${canVote ? 'cursor-pointer' : 'opacity-70 cursor-not-allowed'}"
          >
            <div>
              <div class="font-extrabold text-sm sm:text-base">${escapeHtml(p.name)}</div>
              <div class="text-[11px] text-slate-400">${isSelected ? 'تصويتك الحالي' : (canVote ? 'اضغط للتصويت ضده' : 'أنت خارج التصويت')}</div>
            </div>
            <div class="flex items-center gap-2">
              <span class="px-3 py-1 rounded-xl bg-slate-950 border border-slate-700 font-black text-sm text-amber-400">
                ${count} <span class="text-[10px] font-normal text-slate-400">صوت</span>
              </span>
            </div>
          </button>
        `;
      }).join('');

      const skipBtn = document.getElementById('btn-skip-vote');
      if (!me.alive) {
        skipBtn.disabled = true;
        skipBtn.classList.add('opacity-50', 'cursor-not-allowed');
      } else {
        skipBtn.disabled = false;
        skipBtn.classList.remove('opacity-50', 'cursor-not-allowed');
        skipBtn.className = `w-full py-3 rounded-xl border font-bold text-sm transition flex items-center justify-center gap-2 cursor-pointer ${myVote === 'SKIP' ? 'bg-amber-500/20 border-amber-500 text-amber-300' : 'bg-slate-800 hover:bg-slate-700 border-slate-600 text-slate-200'}`;
      }

      if (isHost) {
        document.getElementById('host-tally-votes-wrap').classList.remove('hidden');
      } else {
        document.getElementById('host-tally-votes-wrap').classList.add('hidden');
      }
    }

    window.castVote = async (targetUid) => {
      if (!currentRoomData || !currentUser) return;
      const me = currentRoomData.players[currentUser.uid];
      if (!me || !me.alive) return;

      try {
        await updateDoc(getRoomDocRef(currentRoomCode), {
          [`votes.${currentUser.uid}`]: targetUid
        });
        playCue('action');
      } catch (e) {
        console.error(e);
      }
    };

    window.resolveVotingPhase = async () => {
      if (!currentRoomData || currentRoomData.hostId !== currentUser.uid) return;
      if (currentRoomData.phase !== 'voting') return;

      const room = currentRoomData;
      const votes = room.votes || {};
      const tally = {};

      Object.values(votes).forEach(target => {
        tally[target] = (tally[target] || 0) + 1;
      });

      const entries = Object.entries(tally);
      const updatedPlayers = JSON.parse(JSON.stringify(room.players));
      let voteResult = {
        title: 'لم يتم طرد أحد!',
        desc: 'تساوت الأصوات أو اختار الأغلبية تخطي التصويت (Skip).',
        eliminatedUid: null,
        eliminatedRole: null
      };

      if (entries.length > 0) {
        entries.sort((a, b) => b[1] - a[1]);
        const [topTarget, topCount] = entries[0];
        const isTie = entries.length > 1 && entries[1][1] === topCount;

        if (!isTie && topTarget !== 'SKIP' && updatedPlayers[topTarget]) {
          const kickedPlayer = updatedPlayers[topTarget];
          kickedPlayer.alive = false;
          const roleArabic = ROLES_META[kickedPlayer.role]?.title || 'مدني';

          voteResult = {
            title: `قررت المدينة طرد (${kickedPlayer.name})!`,
            desc: `تم التصويت بالأغلبية على طرد (${kickedPlayer.name}) من المدينة.`,
            eliminatedUid: topTarget,
            eliminatedRole: roleArabic
          };
        }
      }

      const winCheck = checkWinCondition(updatedPlayers);
      if (winCheck) {
        await updateDoc(getRoomDocRef(currentRoomCode), {
          players: updatedPlayers,
          voteResult,
          winner: winCheck,
          phase: 'gameover',
          phaseEndsAt: null
        });
      } else {
        await updateDoc(getRoomDocRef(currentRoomCode), {
          players: updatedPlayers,
          voteResult,
          phase: 'vote_result',
          phaseEndsAt: null
        });
      }
      playCue('elim');
    };

    function renderVoteResultPhase(room, isHost) {
      const res = room.voteResult || {};
      document.getElementById('vote-result-title').textContent = res.title || 'نتيجة التصويت';
      document.getElementById('vote-result-desc').textContent = res.desc || '';

      const roleBadge = document.getElementById('vote-result-role-badge');
      if (res.eliminatedUid && res.eliminatedRole) {
        roleBadge.classList.remove('hidden');
        const wasMafia = res.eliminatedRole === 'مافيا';
        roleBadge.className = `inline-block px-4 py-2 rounded-xl font-black text-sm border ${wasMafia ? 'bg-rose-950/80 border-rose-500 text-rose-300' : 'bg-sky-950/80 border-sky-500 text-sky-300'}`;
        roleBadge.textContent = `هويته الحقيقية كانت: ${res.eliminatedRole}`;
      } else {
        roleBadge.classList.add('hidden');
      }

      if (isHost) {
        document.getElementById('host-next-night-wrap').classList.remove('hidden');
        document.getElementById('guest-next-night-wait').classList.add('hidden');
      } else {
        document.getElementById('host-next-night-wrap').classList.add('hidden');
        document.getElementById('guest-next-night-wait').classList.remove('hidden');
      }
    }

    // ==========================================
    // 13. WIN CONDITIONS & GAME OVER SUMMARY
    // ==========================================
    function checkWinCondition(playersObj) {
      const alive = Object.values(playersObj).filter(p => p.alive);
      const aliveMafia = alive.filter(p => p.role === 'mafia').length;
      const aliveGood = alive.length - aliveMafia;

      if (aliveMafia === 0) {
        return 'citizens';
      }
      if (aliveMafia >= aliveGood) {
        return 'mafia';
      }
      return null;
    }

    function renderGameOverPhase(room, isHost) {
      const isCitizensWin = room.winner === 'citizens';
      const banner = document.getElementById('gameover-banner');

      if (isCitizensWin) {
        banner.className = 'rounded-3xl p-7 text-center border-2 shadow-2xl bg-gradient-to-b from-emerald-950/90 to-slate-900 border-emerald-500 text-emerald-100';
        document.getElementById('gameover-icon').textContent = '🎉🛡️';
        document.getElementById('gameover-title').textContent = 'فاز المواطنون!';
        document.getElementById('gameover-subtitle').textContent = 'تم القضاء على جميع أفراد المافيا وعاد الأمان للمدينة!';
      } else {
        banner.className = 'rounded-3xl p-7 text-center border-2 shadow-2xl bg-gradient-to-b from-rose-950/90 to-slate-900 border-rose-600 text-rose-100';
        document.getElementById('gameover-icon').textContent = '🔪🕶️';
        document.getElementById('gameover-title').textContent = 'فازت المافيا!';
        document.getElementById('gameover-subtitle').textContent = 'سيطرت المافيا على المدينة بالكامل ولم يعد هناك من يوقفها!';
      }

      const listEl = document.getElementById('gameover-roles-list');
      listEl.innerHTML = Object.values(room.players).map(p => {
        const meta = ROLES_META[p.role] || ROLES_META.citizen;
        return `
          <div class="flex items-center justify-between bg-slate-950/90 border border-slate-800 rounded-xl px-4 py-3">
            <div class="flex items-center gap-2.5">
              <span class="font-extrabold text-sm text-white">${escapeHtml(p.name)}</span>
              <span class="text-[10px] px-2 py-0.5 rounded ${p.alive ? 'bg-emerald-500/15 text-emerald-400' : 'bg-slate-800 text-slate-400'}">
                ${p.alive ? 'نجا' : 'خرج'}
              </span>
            </div>
            <div class="flex items-center gap-1.5 font-black text-xs sm:text-sm ${meta.colorClass}">
              <i class="fa-solid ${meta.icon}"></i>
              <span>${meta.title}</span>
            </div>
          </div>
        `;
      }).join('');

      if (isHost) {
        document.getElementById('host-play-again-wrap').classList.remove('hidden');
        document.getElementById('guest-gameover-wait').classList.add('hidden');
      } else {
        document.getElementById('host-play-again-wrap').classList.add('hidden');
        document.getElementById('guest-gameover-wait').classList.remove('hidden');
      }
    }

    window.resetRoomToLobby = async () => {
      if (!currentRoomData || currentRoomData.hostId !== currentUser.uid) return;
      const resetPlayers = {};
      Object.values(currentRoomData.players).forEach(p => {
        resetPlayers[p.uid] = {
          ...p,
          role: null,
          alive: true,
          ready: false
        };
      });

      try {
        await updateDoc(getRoomDocRef(currentRoomCode), {
          phase: 'lobby',
          phaseEndsAt: null,
          round: 0,
          players: resetPlayers,
          nightActions: {
            mafiaVotes: {},
            doctorTarget: null,
            shayebTarget: null,
            shayebDone: false
          },
          votes: {},
          winner: null
        });
        playCue('action');
      } catch (e) {
        console.error(e);
      }
    };

    function escapeHtml(str) {
      if (!str) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    window.addEventListener('load', () => {
      initFirebase();
      startSyncedTimerLoop();
    });
  </script>
</body>
</html>
