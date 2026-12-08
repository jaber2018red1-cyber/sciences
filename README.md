<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>أبطال العلوم: القوة والمغناطيس والكهرباء والفقاريات ودورات الحياة والقطار المغناطيسي (١٠ ملفات)</title>
    <!-- تحميل خط Tajawal و Cairo المناسب للأطفال واللغة العربية -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@500;600;700;800;900&family=Tajawal:wght@400;500;700;800;900&display=swap" rel="stylesheet">
    <!-- تحميل مكتبة Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- تحميل Tone.js لتوليد أصوات التصفيق والتشجيع دون روابط خارجية -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Tajawal', 'Cairo', 'sans-serif'],
                    },
                    colors: {
                        kidBlue: '#3B82F6',
                        kidOrange: '#F97316',
                        kidGreen: '#10B981',
                        kidYellow: '#FBBF24',
                        kidPurple: '#8B5CF6',
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #F0F9FF;
            background-image: radial-gradient(#BAE6FD 1.5px, transparent 1.5px);
            background-size: 24px 24px;
            scroll-behavior: smooth;
        }
        .card-shadow {
            box-shadow: 0 10px 25px -5px rgba(59, 130, 246, 0.12), 0 8px 10px -6px rgba(59, 130, 246, 0.1);
        }
        .btn-bounce:active {
            transform: scale(0.96);
        }
        .bounce-hover:hover {
            transform: translateY(-4px);
            transition: all 0.3s ease;
        }
        /* تأثيرات التحديد للأزرار */
        .option-btn {
            transition: all 0.2s ease;
        }
        .option-btn.selected,
        .option-btn.option-selected {
            background-color: #DBEAFE;
            border-color: #2563EB;
            color: #1E3A8A;
            font-weight: 800;
            box-shadow: 0 4px 6px -1px rgba(37, 99, 235, 0.2);
        }
        .option-btn.correct-ans,
        .option-btn.correct {
            background-color: #D1FAE5 !important;
            border-color: #059669 !important;
            color: #065F46 !important;
        }
        .option-btn.wrong-ans,
        .option-btn.wrong {
            background-color: #FEE2E2 !important;
            border-color: #DC2626 !important;
            color: #991B1B !important;
        }
        .btn-pill {
            transition: transform 0.14s ease, box-shadow 0.14s ease, background-color 0.2s ease;
        }
        .btn-pill:active {
            transform: scale(0.96);
        }
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-6px); }
        }
        .float-anim {
            animation: floatSlow 3.5s ease-in-out infinite;
        }
        @keyframes trainGlide {
            0%, 100% { transform: translateY(0px) translateX(0px); }
            50% { transform: translateY(-5px) translateX(-4px); }
        }
        .train-glide {
            animation: trainGlide 2.6s ease-in-out infinite;
        }
        @keyframes popBounce {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.06); }
        }
        .celebrate-pop {
            animation: popBounce 0.65s ease-in-out 2;
        }
        .l4-toy-btn {
            transition: transform 0.14s ease, box-shadow 0.14s ease, background-color 0.2s ease;
        }
        .l4-toy-btn:active:not(:disabled) {
            transform: translateY(3px);
        }
        .l4-option-chip.selected {
            background-color: #FEF3C7;
            border-color: #F59E0B;
            color: #78350F;
            box-shadow: 0 0 0 3px rgba(245, 158, 11, 0.25);
        }
        .l4-state-correct {
            background-color: #DCFCE7 !important;
            border-color: #16A34A !important;
            color: #14532D !important;
        }
        .l4-state-wrong {
            background-color: #FEE2E2 !important;
            border-color: #DC2626 !important;
            color: #7F1D1D !important;
        }
        @keyframes l4PopIn {
            0% { transform: scale(0.92); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }
        .l4-pop-in {
            animation: l4PopIn 0.28s ease-out forwards;
        }
        .l5-card {
            background: rgba(255, 255, 255, 0.96);
            border-radius: 24px;
            border: 3px solid #e2e8f0;
            box-shadow: 0 12px 28px -8px rgba(15, 23, 42, 0.12);
            transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
        }
        .l7-select,
        .l8-select,
        .l9-select,
        .l10-select {
            appearance: none;
            background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='%230284c7' stroke-width='3' stroke-linecap='round' stroke-linejoin='round'%3e%3cpolyline points='6 9 12 15 18 9'%3e%3c/polyline%3e%3c/svg%3e");
            background-repeat: no-repeat;
            background-position: left 0.75rem center;
            background-size: 1.2em;
            padding-left: 2.5rem;
        }
        .confetti-piece {
            position: fixed;
            top: -16px;
            width: 12px;
            height: 12px;
            border-radius: 3px;
            z-index: 9999;
            pointer-events: none;
            animation: fallConfetti 2.2s linear forwards;
        }
        @keyframes fallConfetti {
            0% {
                transform: translateY(0) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translateY(100vh) rotate(720deg);
                opacity: 0;
            }
        }
    </style>
</head>
<body class="text-slate-800 antialiased pb-16">

    <!-- رسالة تنبيه لطيفة عائمة للتشجيع والتنقل -->
    <div id="globalToastBox" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden bg-slate-900 text-white px-6 py-3 rounded-full shadow-2xl font-bold text-sm sm:text-base flex items-center gap-2 transition-all">
        <span id="globalToastIcon">🎉</span>
        <span id="globalToastText">تم الانتقال بنجاح!</span>
    </div>

    <!-- شريط التنقل الرئيسي بين الدروس والملفات العشرة -->
    <div class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b-2 border-indigo-100 shadow-sm">
        <div class="max-w-7xl mx-auto px-3 sm:px-4 py-2.5 flex flex-col gap-2.5">
            <div class="flex flex-wrap items-center justify-between gap-2">
                <div class="flex items-center gap-2 font-black text-indigo-900 text-sm sm:text-base">
                    <span>⚡</span>
                    <span>علوم الصف الثالث (١٠ ملفات شاملة)</span>
                </div>

                <!-- أزرار التنقل بين الملفات (السابق، قائمة سريعة، التالي) -->
                <div class="flex items-center gap-2 shrink-0">
                    <button type="button" onclick="goToPrevLesson()" class="btn-bounce bg-slate-100 hover:bg-slate-200 text-slate-800 border border-slate-300 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow-xs flex items-center gap-1.5 cursor-pointer" title="الانتقال للملف السابق">
                        <span>➡️</span>
                        <span>الملف السابق</span>
                    </button>

                    <select id="quickLessonSelect" onchange="switchLesson(this.value)" aria-label="اختر الملف" class="bg-indigo-50 border-2 border-indigo-200 text-indigo-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl focus:outline-none focus:border-indigo-500 cursor-pointer">
                        <option value="lesson1">١. أبطال القوة</option>
                        <option value="lesson2">٢. محققو القوة</option>
                        <option value="lesson3">٣. التنبؤ بالحركة</option>
                        <option value="lesson4">٤. عجائب القوى</option>
                        <option value="lesson5">٥. المغناطيس والكهرباء</option>
                        <option value="lesson6">٦. أبطال القوة الخفية</option>
                        <option value="lesson7">٧. المغانط في حياتنا</option>
                        <option value="lesson8">٨. مباحث الفقاريات</option>
                        <option value="lesson9">٩. دورات الحياة</option>
                        <option value="lesson10">١٠. القطار المغناطيسي 🚄</option>
                    </select>

                    <button type="button" onclick="goToNextLesson()" class="btn-bounce bg-gradient-to-l from-indigo-600 to-purple-600 hover:from-indigo-700 hover:to-purple-700 text-white font-black text-xs sm:text-sm px-3.5 py-2 rounded-xl shadow flex items-center gap-1.5 cursor-pointer" title="الانتقال للملف التالي">
                        <span>الملف التالي</span>
                        <span>⬅️</span>
                    </button>
                </div>
            </div>

            <!-- الأزرار العشرة للتنقل المباشر بين الملفات -->
            <div class="flex flex-wrap items-center gap-1.5 justify-center">
                <button type="button" id="tab-lesson1" onclick="switchLesson('lesson1')" class="btn-bounce bg-blue-600 text-white font-extrabold text-xs px-2.5 py-2 rounded-xl shadow cursor-pointer">
                    🦸‍♂️ ١. أبطال القوة
                </button>
                <button type="button" id="tab-lesson2" onclick="switchLesson('lesson2')" class="btn-bounce bg-slate-100 text-slate-700 hover:bg-indigo-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer">
                    🔍 ٢. محققو القوة
                </button>
                <button type="button" id="tab-lesson3" onclick="switchLesson('lesson3')" class="btn-bounce bg-slate-100 text-slate-700 hover:bg-teal-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer">
                    🚀 ٣. التنبؤ بالحركة
                </button>
                <button type="button" id="tab-lesson4" onclick="switchLesson('lesson4')" class="btn-bounce bg-slate-100 text-slate-700 hover:bg-amber-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer">
                    🧲 ٤. عجائب القوى
                </button>
                <button type="button" id="tab-lesson5" onclick="switchLesson('lesson5')" class="btn-bounce bg-slate-100 text-slate-700 hover:bg-purple-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer">
                    ⚡ ٥. المغناطيس والكهرباء
                </button>
                <button type="button" id="tab-lesson6" onclick="switchLesson('lesson6')" class="btn-bounce bg-slate-100 text-slate-700 hover:bg-rose-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer">
                    🧭 ٦. أبطال القوة الخفية
                </button>
                <button type="button" id="tab-lesson7" onclick="switchLesson('lesson7')" class="btn-bounce bg-slate-100 text-slate-700 hover:bg-sky-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer">
                    🏠 ٧. المغانط في حياتنا
                </button>
                <button type="button" id="tab-lesson8" onclick="switchLesson('lesson8')" class="btn-bounce bg-slate-100 text-slate-700 hover:bg-emerald-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer">
                    🦴 ٨. مباحث الفقاريات
                </button>
                <button type="button" id="tab-lesson9" onclick="switchLesson('lesson9')" class="btn-bounce bg-slate-100 text-slate-700 hover:bg-lime-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer">
                    🦋 ٩. دورات الحياة
                </button>
                <button type="button" id="tab-lesson10" onclick="switchLesson('lesson10')" class="btn-bounce bg-slate-100 text-slate-700 hover:bg-cyan-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer">
                    🚄 ١٠. القطار المغناطيسي
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== محتوى الدرس الأول: أبطال القوة ==================== -->
    <div id="lesson1-view">
        <header class="bg-gradient-to-l from-blue-600 via-indigo-600 to-purple-600 text-white rounded-b-[2.5rem] shadow-xl py-8 px-4 mb-8 relative overflow-hidden">
            <div class="max-w-4xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6 relative z-10">
                <div class="text-center md:text-right">
                    <span class="inline-block bg-yellow-400 text-slate-900 font-extrabold text-sm px-4 py-1 rounded-full mb-3 shadow">
                        مادة العلوم • الصف الثالث الابتدائي • الملف (١ من ١٠)
                    </span>
                    <h1 class="text-3xl md:text-5xl font-black mb-2 leading-tight">
                        🦸‍♂️ أبطال القوة: كيف نحرك الأشياء من حولنا؟
                    </h1>
                    <p class="text-blue-100 text-lg font-medium">
                        مراجعة شاملة واختبار تفاعلي ممتع لبطل العلوم الصغير!
                    </p>
                </div>
                <div class="w-32 h-32 md:w-36 md:h-36 bg-white/20 backdrop-blur-sm rounded-full p-3 flex items-center justify-center border-4 border-yellow-300 shadow-lg shrink-0">
                    <svg viewBox="0 0 120 120" class="w-full h-full">
                        <polygon points="60,5 75,40 112,45 85,70 92,108 60,90 28,108 35,70 8,45 45,40" fill="#FBBF24" opacity="0.9"/>
                        <circle cx="60" cy="62" r="28" fill="#FDE68A" stroke="#D97706" stroke-width="2"/>
                        <circle cx="50" cy="58" r="3.5" fill="#1E293B"/>
                        <circle cx="70" cy="58" r="3.5" fill="#1E293B"/>
                        <circle cx="51" cy="57" r="1" fill="#FFF"/>
                        <circle cx="71" cy="57" r="1" fill="#FFF"/>
                        <path d="M 48 70 Q 60 82 72 70" fill="none" stroke="#B45309" stroke-width="3" stroke-linecap="round"/>
                        <circle cx="43" cy="66" r="3" fill="#F87171" opacity="0.6"/>
                        <circle cx="77" cy="66" r="3" fill="#F87171" opacity="0.6"/>
                        <path d="M 38 40 L 45 25 L 60 35 L 75 25 L 82 40 Z" fill="#EF4444" stroke="#991B1B" stroke-width="1.5"/>
                    </svg>
                </div>
            </div>
            <!-- أزرار تنقل سريعة من الترويسة -->
            <div class="max-w-4xl mx-auto mt-5 pt-4 border-t border-white/20 flex flex-wrap items-center justify-between gap-3 relative z-10">
                <span class="text-sm font-bold text-blue-100">أنهيت مراجعة أبطال القوة؟ انتقل إلى الملفات التالية:</span>
                <div class="flex flex-wrap gap-2">
                    <button type="button" onclick="switchLesson('lesson2')" class="btn-bounce bg-amber-400 hover:bg-amber-300 text-slate-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🔍 ٢. محققو القوة ⬅️
                    </button>
                    <button type="button" onclick="switchLesson('lesson3')" class="btn-bounce bg-emerald-400 hover:bg-emerald-300 text-slate-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚀 ٣. التنبؤ بالحركة
                    </button>
                    <button type="button" onclick="switchLesson('lesson4')" class="btn-bounce bg-yellow-300 hover:bg-yellow-200 text-slate-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧲 ٤. عجائب القوى
                    </button>
                    <button type="button" onclick="switchLesson('lesson5')" class="btn-bounce bg-purple-200 hover:bg-white text-purple-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        ⚡ ٥. المغناطيس والكهرباء
                    </button>
                    <button type="button" onclick="switchLesson('lesson6')" class="btn-bounce bg-rose-200 hover:bg-white text-rose-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧭 ٦. أبطال القوة الخفية
                    </button>
                    <button type="button" onclick="switchLesson('lesson7')" class="btn-bounce bg-sky-200 hover:bg-white text-sky-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🏠 ٧. المغانط في حياتنا
                    </button>
                    <button type="button" onclick="switchLesson('lesson8')" class="btn-bounce bg-emerald-200 hover:bg-white text-emerald-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦴 ٨. مباحث الفقاريات
                    </button>
                    <button type="button" onclick="switchLesson('lesson9')" class="btn-bounce bg-lime-200 hover:bg-white text-lime-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦋 ٩. دورات الحياة
                    </button>
                    <button type="button" onclick="switchLesson('lesson10')" class="btn-bounce bg-cyan-200 hover:bg-white text-cyan-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚄 ١٠. القطار المغناطيسي
                    </button>
                </div>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 space-y-10">
            <section class="bg-white rounded-3xl p-6 md:p-8 card-shadow border-2 border-blue-100">
                <div class="flex items-center gap-3 mb-6 border-b-2 border-blue-50 pb-4">
                    <span class="text-3xl">📖</span>
                    <h2 class="text-2xl md:text-3xl font-black text-blue-700">ملخص الدرس (كل ما ورد في درسنا)</h2>
                </div>

                <div class="bg-gradient-to-r from-amber-50 to-yellow-50 rounded-2xl p-5 mb-6 border-2 border-amber-200 flex flex-col md:flex-row items-center gap-5">
                    <div class="w-28 h-28 bg-white rounded-2xl p-2 shadow-sm border border-amber-200 shrink-0 flex items-center justify-center">
                        <svg viewBox="0 0 100 100" class="w-full h-full">
                            <line x1="10" y1="82" x2="90" y2="82" stroke="#94A3B8" stroke-width="4" stroke-linecap="round"/>
                            <circle cx="50" cy="58" r="22" fill="#EF4444" stroke="#991B1B" stroke-width="2"/>
                            <path d="M 35 45 Q 50 60 65 45" fill="none" stroke="#FFF" stroke-width="2.5"/>
                            <path d="M 35 71 Q 50 56 65 71" fill="none" stroke="#FFF" stroke-width="2.5"/>
                            <text x="50" y="25" font-size="12" font-weight="bold" fill="#B45309" text-anchor="middle">ساكنة 💤</text>
                        </svg>
                    </div>
                    <div>
                        <h3 class="text-xl font-extrabold text-amber-800 mb-2">1️⃣ لا حركة بلا قوة! (ما هي القوة؟)</h3>
                        <ul class="space-y-2 text-slate-700 font-medium text-base md:text-lg list-disc list-inside">
                            <li>الأشياء الساكنة (مثل الكرسي، الكتاب، الكرة) <strong>لا تتحرك وحدها أبداً</strong> إلا إذا أثرت عليها قوة.</li>
                            <li><strong>القوة هي مفتاح الحركة:</strong> وهي المؤثر الذي يُغيّر حالة الجسم من <strong>السكون إلى الحركة</strong>.</li>
                            <li>جعل الله للكون قوانين دقيقة؛ فلو تحركت الأشياء وحدها لكانت حياتنا فوضى.</li>
                        </ul>
                    </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
                    <div class="bg-orange-50 rounded-2xl p-5 border-2 border-orange-200 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between mb-3">
                                <h3 class="text-xl font-black text-orange-700">2️⃣ قوة الدفع (Push)</h3>
                                <span class="bg-orange-500 text-white text-xs font-bold px-3 py-1 rounded-full">تبعد الشيء عنا ⬅️</span>
                            </div>
                            <div class="bg-white rounded-xl p-3 mb-4 border border-orange-100 flex items-center justify-center">
                                <svg viewBox="0 0 180 80" class="w-full h-20">
                                    <line x1="10" y1="68" x2="170" y2="68" stroke="#CBD5E1" stroke-width="3"/>
                                    <path d="M 45 45 L 95 45" stroke="#F97316" stroke-width="5" stroke-linecap="round"/>
                                    <polygon points="95,37 112,45 95,53" fill="#F97316"/>
                                    <text x="70" y="30" font-size="12" font-weight="bold" fill="#C2410C" text-anchor="middle">دفع بعيداً عنا</text>
                                    <circle cx="135" cy="48" r="18" fill="#3B82F6" stroke="#1D4ED8" stroke-width="2"/>
                                    <polygon points="135,38 142,44 139,53 131,53 128,44" fill="#FFF"/>
                                </svg>
                            </div>
                            <p class="text-slate-700 font-bold mb-2">الدفع هو قوة <span class="text-orange-600 underline">تُبعد</span> الأشياء عن أجسامنا (كلما زادت قوة الدفع، ابتعد الشيء أكثر).</p>
                            <div class="bg-white/80 rounded-xl p-3 text-sm space-y-1.5 font-medium">
                                <p class="font-bold text-orange-800">أمثلة من الدرس:</p>
                                <p>• ⚽ <strong>ركل الكرة بالقدم</strong> (تبعدها عن قدمك).</p>
                                <p>• 🔔 <strong>الضغط على زر الجرس أو أزرار لوحة المفاتيح</strong> (تدفعه للأسفل/الداخل بعيداً عن إصبعك).</p>
                                <p>• 🚪 <strong>إغلاق باب الثلاجة أو درج المكتب</strong> (تدفعه بعيداً عنك).</p>
                                <p>• 🛒 <strong>دفع عربة التسوق</strong> (تبعدها عنك للأمام).</p>
                            </div>
                        </div>
                    </div>

                    <div class="bg-emerald-50 rounded-2xl p-5 border-2 border-emerald-200 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between mb-3">
                                <h3 class="text-xl font-black text-emerald-700">3️⃣ قوة السحب (Pull)</h3>
                                <span class="bg-emerald-600 text-white text-xs font-bold px-3 py-1 rounded-full">تقرب الشيء إلينا ➡️</span>
                            </div>
                            <div class="bg-white rounded-xl p-3 mb-4 border border-emerald-100 flex items-center justify-center">
                                <svg viewBox="0 0 180 80" class="w-full h-20">
                                    <line x1="10" y1="68" x2="170" y2="68" stroke="#CBD5E1" stroke-width="3"/>
                                    <rect x="30" y="30" width="32" height="32" rx="6" fill="#0EA5E9" stroke="#0369A1" stroke-width="2"/>
                                    <circle cx="37" cy="64" r="4" fill="#1E293B"/>
                                    <circle cx="55" cy="64" r="4" fill="#1E293B"/>
                                    <path d="M 125 45 L 78 45" stroke="#10B981" stroke-width="5" stroke-linecap="round"/>
                                    <polygon points="78,37 62,45 78,53" fill="#10B981"/>
                                    <text x="115" y="30" font-size="12" font-weight="bold" fill="#047857" text-anchor="middle">سحب نحونا</text>
                                </svg>
                            </div>
                            <p class="text-slate-700 font-bold mb-2">السحب هو قوة <span class="text-emerald-600 underline">تُقرّب</span> الأشياء إلى أجسامنا.</p>
                            <div class="bg-white/80 rounded-xl p-3 text-sm space-y-1.5 font-medium">
                                <p class="font-bold text-emerald-800">أمثلة من الدرس:</p>
                                <p>• 🗄️ <strong>فتح درج المكتب أو باب مغلق نحوك</strong> (تسحبه نحوك).</p>
                                <p>• 🧳 <strong>جر الحقيبة ذات العجلات</strong> (تسحبها خلفك).</p>
                                <p>• 🧦 <strong>ارتداء الجوارب وخلعها</strong> (تقرب الجورب نحوك).</p>
                                <p>• 🪢 <strong>لعبة شد الحبل</strong> (تشد الحبل إليك).</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="bg-purple-50 rounded-2xl p-5 border-2 border-purple-200 flex flex-col sm:flex-row items-center gap-4">
                    <div class="text-4xl bg-white p-3 rounded-2xl shadow-sm">🤲✨</div>
                    <div>
                        <h3 class="text-lg font-black text-purple-800 mb-1">4️⃣ القوة نعمة من الله نستخدمها في الخير</h3>
                        <p class="text-slate-700 font-medium text-sm md:text-base">
                            وهبنا الله العضلات والطاقة لنقوم بأعمالنا؛ فنستخدم قوتنا في <strong>مساعدة كبار السن، وترتيب غرفتنا، ومساعدة زميلنا في فتح الباب الثقيل</strong>، ونبتعد تماماً عن إيذاء الآخرين.
                            <br><span class="text-purple-700 font-bold text-xs">ملاحظة: عند تنظيف الأسنان بالفرشاة نستخدم الدفع لإبعاد الفرشاة والسحب لتقريبها!</span>
                        </p>
                    </div>
                </div>
            </section>

            <div class="text-center py-2">
                <span class="bg-indigo-600 text-white px-6 py-2 rounded-full font-extrabold text-lg shadow-md">
                    🎯 هيا نختبر معلوماتك يا بطل القوة!
                </span>
            </div>

            <!-- الفقرة الأولى -->
            <section class="bg-white rounded-3xl p-6 md:p-8 card-shadow border-2 border-indigo-100">
                <div class="flex items-center gap-3 mb-6">
                    <span class="bg-indigo-100 text-indigo-700 w-10 h-10 rounded-xl flex items-center justify-center font-black text-xl">1</span>
                    <h2 class="text-xl md:text-2xl font-black text-slate-800">أكمل الفراغ باختيار الإجابة الصحيحة:</h2>
                </div>

                <div class="space-y-6" id="fill-blanks-container">
                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200" data-q="fb1" data-correct="القوة">
                        <p class="font-bold text-lg mb-3">
                            ١. المؤثر الذي يُغيّر حالة الجسم من السكون إلى الحركة يسمى <span class="inline-block min-w-[90px] border-b-2 border-dashed border-indigo-500 text-center text-indigo-700 font-black px-2" id="blank-fb1">.......</span> .
                        </p>
                        <div class="flex flex-wrap gap-3">
                            <button type="button" onclick="selectBlank('fb1', 'القوة', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2.5 rounded-xl font-bold text-base">القوة</button>
                            <button type="button" onclick="selectBlank('fb1', 'الفوضى', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2.5 rounded-xl font-bold text-base">الفوضى</button>
                            <button type="button" onclick="selectBlank('fb1', 'السكون', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2.5 rounded-xl font-bold text-base">السكون</button>
                        </div>
                        <p class="feedback-text hidden mt-2 text-sm font-bold"></p>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200" data-q="fb2" data-correct="سحب">
                        <p class="font-bold text-lg mb-3">
                            ٢. القوة التي تستخدمها لارتداء الجوارب هي قوة <span class="inline-block min-w-[90px] border-b-2 border-dashed border-indigo-500 text-center text-indigo-700 font-black px-2" id="blank-fb2">.......</span> (لأنك تقرب الجورب نحوك).
                        </p>
                        <div class="flex flex-wrap gap-3">
                            <button type="button" onclick="selectBlank('fb2', 'دفع', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2.5 rounded-xl font-bold text-base">دفع</button>
                            <button type="button" onclick="selectBlank('fb2', 'سحب', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2.5 rounded-xl font-bold text-base">سحب</button>
                            <button type="button" onclick="selectBlank('fb2', 'طيران', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2.5 rounded-xl font-bold text-base">طيران</button>
                        </div>
                        <p class="feedback-text hidden mt-2 text-sm font-bold"></p>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200" data-q="fb3" data-correct="سحب">
                        <p class="font-bold text-lg mb-3">
                            ٣. لفتح باب مغلق نحوك تستخدم قوة <span class="inline-block min-w-[90px] border-b-2 border-dashed border-indigo-500 text-center text-indigo-700 font-black px-2" id="blank-fb3">.......</span> .
                        </p>
                        <div class="flex flex-wrap gap-3">
                            <button type="button" onclick="selectBlank('fb3', 'سحب', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2.5 rounded-xl font-bold text-base">سحب</button>
                            <button type="button" onclick="selectBlank('fb3', 'دفع', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2.5 rounded-xl font-bold text-base">دفع</button>
                        </div>
                        <p class="feedback-text hidden mt-2 text-sm font-bold"></p>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200" data-q="fb4" data-correct="ابتعد">
                        <p class="font-bold text-lg mb-3">
                            ٤. كلما زادت قوة الدفع، <span class="inline-block min-w-[90px] border-b-2 border-dashed border-indigo-500 text-center text-indigo-700 font-black px-2" id="blank-fb4">.......</span> الشيء أكثر عن أجسامنا.
                        </p>
                        <div class="flex flex-wrap gap-3">
                            <button type="button" onclick="selectBlank('fb4', 'اقترب', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2.5 rounded-xl font-bold text-base">اقترب</button>
                            <button type="button" onclick="selectBlank('fb4', 'ابتعد', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2.5 rounded-xl font-bold text-base">ابتعد</button>
                            <button type="button" onclick="selectBlank('fb4', 'توقف', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2.5 rounded-xl font-bold text-base">توقف</button>
                        </div>
                        <p class="feedback-text hidden mt-2 text-sm font-bold"></p>
                    </div>
                </div>
            </section>

            <!-- الفقرة الثانية -->
            <section class="bg-white rounded-3xl p-6 md:p-8 card-shadow border-2 border-blue-100">
                <div class="flex items-center gap-3 mb-6">
                    <span class="bg-blue-100 text-blue-700 w-10 h-10 rounded-xl flex items-center justify-center font-black text-xl">2</span>
                    <h2 class="text-xl md:text-2xl font-black text-slate-800">اختر الإجابة الصحيحة:</h2>
                </div>

                <div class="space-y-6" id="mcq-container">
                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200" data-q="mcq1" data-correct="دفع">
                        <div class="flex items-center gap-3 mb-3">
                            <span class="text-2xl">⌨️</span>
                            <p class="font-bold text-lg">١. عندما تضغط على أزرار لوحة المفاتيح أو زر الجرس، أنت تستخدم قوة:</p>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                            <button type="button" onclick="selectMCQ('mcq1', 'سحب', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-right">أ) سحب</button>
                            <button type="button" onclick="selectMCQ('mcq1', 'دفع', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-right">ب) دفع</button>
                            <button type="button" onclick="selectMCQ('mcq1', 'طيران', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-right">ج) طيران</button>
                        </div>
                        <p class="feedback-text hidden mt-2 text-sm font-bold"></p>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200" data-q="mcq2" data-correct="السحب">
                        <div class="flex items-center gap-3 mb-3">
                            <span class="text-2xl">🪢</span>
                            <p class="font-bold text-lg">٢. عندما تلعب لعبة "شد الحبل" مع أصدقائك، ما القوة التي تستخدمها؟</p>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                            <button type="button" onclick="selectMCQ('mcq2', 'الدفع', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-right">أ) قوة الدفع</button>
                            <button type="button" onclick="selectMCQ('mcq2', 'السحب', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-right">ب) قوة السحب</button>
                            <button type="button" onclick="selectMCQ('mcq2', 'السكون', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-right">ج) قوة السكون</button>
                        </div>
                        <p class="feedback-text hidden mt-2 text-sm font-bold"></p>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200" data-q="mcq3" data-correct="أفتح الباب">
                        <div class="flex items-center gap-3 mb-3">
                            <span class="text-2xl">📚</span>
                            <p class="font-bold text-lg">٣. رأيت زميلك يحاول فتح باب ثقيل ليدخل الفصل ويداه ممتلئتان بالكتب، ما التصرف الأفضل؟</p>
                        </div>
                        <div class="grid grid-cols-1 gap-3">
                            <button type="button" onclick="selectMCQ('mcq3', 'أتركه', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-right">أ) أتركه يحاول وحده ليتعلم الاعتماد على النفس.</button>
                            <button type="button" onclick="selectMCQ('mcq3', 'أفتح الباب', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-right">ب) أستخدم قوة "الدفع" لفتح الباب له ومساعدته.</button>
                        </div>
                        <p class="feedback-text hidden mt-2 text-sm font-bold"></p>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200" data-q="mcq4" data-correct="كلاهما">
                        <div class="flex items-center gap-3 mb-3">
                            <span class="text-2xl">🪥</span>
                            <p class="font-bold text-lg">٤. عند تنظيف أسنانك بالفرشاة، ما القوة التي تستخدمها؟</p>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                            <button type="button" onclick="selectMCQ('mcq4', 'الدفع فقط', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-right">أ) الدفع فقط</button>
                            <button type="button" onclick="selectMCQ('mcq4', 'السحب فقط', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-right">ب) السحب فقط</button>
                            <button type="button" onclick="selectMCQ('mcq4', 'كلاهما', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-right">ج) الدفع والسحب معاً</button>
                        </div>
                        <p class="feedback-text hidden mt-2 text-sm font-bold"></p>
                    </div>
                </div>
            </section>

            <!-- الفقرة الثالثة -->
            <section class="bg-white rounded-3xl p-6 md:p-8 card-shadow border-2 border-emerald-100">
                <div class="flex items-center gap-3 mb-6">
                    <span class="bg-emerald-100 text-emerald-700 w-10 h-10 rounded-xl flex items-center justify-center font-black text-xl">3</span>
                    <h2 class="text-xl md:text-2xl font-black text-slate-800">ضع علامة (✔️ صح) أو (❌ خطأ) أمام العبارات التالية:</h2>
                </div>

                <div class="space-y-4" id="tf-container">
                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-4" data-q="tf1" data-correct="false">
                        <p class="font-bold text-lg">١. إغلاق درج المكتب يحتاج إلى قوة سحب.</p>
                        <div class="flex gap-3 shrink-0">
                            <button type="button" onclick="selectTF('tf1', 'true', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-bold">✔️ صح</button>
                            <button type="button" onclick="selectTF('tf1', 'false', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-bold">❌ خطأ</button>
                        </div>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-4" data-q="tf2" data-correct="false">
                        <p class="font-bold text-lg">٢. الأشياء الساكنة (مثل الكرة على الأرض المستوية) يمكن أن تتحرك وحدها دون أي قوة.</p>
                        <div class="flex gap-3 shrink-0">
                            <button type="button" onclick="selectTF('tf2', 'true', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-bold">✔️ صح</button>
                            <button type="button" onclick="selectTF('tf2', 'false', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-bold">❌ خطأ</button>
                        </div>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-4" data-q="tf3" data-correct="true">
                        <p class="font-bold text-lg">٣. القوة نعمة من الله نستخدمها في الخير ومساعدة كبار السن وترتيب غرفتنا.</p>
                        <div class="flex gap-3 shrink-0">
                            <button type="button" onclick="selectTF('tf3', 'true', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-bold">✔️ صح</button>
                            <button type="button" onclick="selectTF('tf3', 'false', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-bold">❌ خطأ</button>
                        </div>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-4" data-q="tf4" data-correct="true">
                        <p class="font-bold text-lg">٤. السحب هو قوة تقرّب الأشياء إلى أجسامنا، بينما الدفع يبعدها عنا.</p>
                        <div class="flex gap-3 shrink-0">
                            <button type="button" onclick="selectTF('tf4', 'true', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-bold">✔️ صح</button>
                            <button type="button" onclick="selectTF('tf4', 'false', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-bold">❌ خطأ</button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- الفقرة الرابعة -->
            <section class="bg-white rounded-3xl p-6 md:p-8 card-shadow border-2 border-orange-100">
                <div class="flex items-center gap-3 mb-2">
                    <span class="bg-orange-100 text-orange-700 w-10 h-10 rounded-xl flex items-center justify-center font-black text-xl">4</span>
                    <h2 class="text-xl md:text-2xl font-black text-slate-800">صنّف كل فعل حسب نوع القوة (قوة دفع أم قوة سحب):</h2>
                </div>
                <p class="text-slate-500 font-medium mb-6 mr-13">اضغط على زر "قوة دفع" أو "قوة سحب" بجانب كل صورة:</p>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-4" id="classify-container">
                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 flex items-center justify-between gap-3" data-q="cl1" data-correct="دفع">
                        <div class="flex items-center gap-3">
                            <span class="text-3xl bg-white p-2 rounded-xl shadow-sm">⚽</span>
                            <span class="font-bold text-base">ركل الكرة بالقدم</span>
                        </div>
                        <div class="flex gap-2">
                            <button type="button" onclick="selectClassify('cl1', 'دفع', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-bold text-sm">قوة دفع</button>
                            <button type="button" onclick="selectClassify('cl1', 'سحب', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-bold text-sm">قوة سحب</button>
                        </div>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 flex items-center justify-between gap-3" data-q="cl2" data-correct="سحب">
                        <div class="flex items-center gap-3">
                            <span class="text-3xl bg-white p-2 rounded-xl shadow-sm">🧳</span>
                            <span class="font-bold text-base">جر الحقيبة ذات العجلات</span>
                        </div>
                        <div class="flex gap-2">
                            <button type="button" onclick="selectClassify('cl2', 'دفع', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-bold text-sm">قوة دفع</button>
                            <button type="button" onclick="selectClassify('cl2', 'سحب', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-bold text-sm">قوة سحب</button>
                        </div>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 flex items-center justify-between gap-3" data-q="cl3" data-correct="دفع">
                        <div class="flex items-center gap-3">
                            <span class="text-3xl bg-white p-2 rounded-xl shadow-sm">🧊</span>
                            <span class="font-bold text-base">إغلاق باب الثلاجة</span>
                        </div>
                        <div class="flex gap-2">
                            <button type="button" onclick="selectClassify('cl3', 'دفع', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-bold text-sm">قوة دفع</button>
                            <button type="button" onclick="selectClassify('cl3', 'سحب', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-bold text-sm">قوة سحب</button>
                        </div>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 flex items-center justify-between gap-3" data-q="cl4" data-correct="سحب">
                        <div class="flex items-center gap-3">
                            <span class="text-3xl bg-white p-2 rounded-xl shadow-sm">🗄️</span>
                            <span class="font-bold text-base">فتح درج المكتب</span>
                        </div>
                        <div class="flex gap-2">
                            <button type="button" onclick="selectClassify('cl4', 'دفع', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-bold text-sm">قوة دفع</button>
                            <button type="button" onclick="selectClassify('cl4', 'سحب', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-bold text-sm">قوة سحب</button>
                        </div>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 flex items-center justify-between gap-3" data-q="cl5" data-correct="دفع">
                        <div class="flex items-center gap-3">
                            <span class="text-3xl bg-white p-2 rounded-xl shadow-sm">🛒</span>
                            <span class="font-bold text-base">دفع عربة التسوق للأمام</span>
                        </div>
                        <div class="flex gap-2">
                            <button type="button" onclick="selectClassify('cl5', 'دفع', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-bold text-sm">قوة دفع</button>
                            <button type="button" onclick="selectClassify('cl5', 'سحب', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-bold text-sm">قوة سحب</button>
                        </div>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 flex items-center justify-between gap-3" data-q="cl6" data-correct="سحب">
                        <div class="flex items-center gap-3">
                            <span class="text-3xl bg-white p-2 rounded-xl shadow-sm">🧦</span>
                            <span class="font-bold text-base">خلع الجوارب</span>
                        </div>
                        <div class="flex gap-2">
                            <button type="button" onclick="selectClassify('cl6', 'دفع', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-bold text-sm">قوة دفع</button>
                            <button type="button" onclick="selectClassify('cl6', 'سحب', this)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-bold text-sm">قوة سحب</button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- الفقرة الخامسة -->
            <section class="bg-white rounded-3xl p-6 md:p-8 card-shadow border-2 border-purple-100">
                <div class="flex items-center gap-3 mb-2">
                    <span class="bg-purple-100 text-purple-700 w-10 h-10 rounded-xl flex items-center justify-center font-black text-xl">5</span>
                    <h2 class="text-xl md:text-2xl font-black text-slate-800">صِل كل عبارة في العمود (أ) بما يناسبها في العمود (ب):</h2>
                </div>
                <p class="text-slate-500 font-medium mb-6">اختر الإجابة المناسبة من القائمة المنسدلة أمام كل عبارة:</p>

                <div class="space-y-4" id="match-container">
                    <div class="bg-purple-50/60 p-4 rounded-2xl border border-purple-200 flex flex-col md:flex-row md:items-center justify-between gap-3" data-q="m1" data-correct="تبعد الأشياء عن أجسامنا">
                        <div class="flex items-center gap-2 font-extrabold text-purple-900 text-lg">
                            <span class="bg-purple-600 text-white w-7 h-7 rounded-full inline-flex items-center justify-center text-sm">١</span>
                            <span>قوة الدفع</span>
                        </div>
                        <select onchange="selectMatch('m1', this.value)" class="match-select bg-white border-2 border-purple-300 rounded-xl px-4 py-2.5 font-bold text-slate-700 focus:outline-none focus:border-purple-600 w-full md:w-1/2">
                            <option value="">-- اختر ما يناسبها --</option>
                            <option value="تقرب الأشياء إلى أجسامنا">تقرب الأشياء إلى أجسامنا</option>
                            <option value="تبعد الأشياء عن أجسامنا">تبعد الأشياء عن أجسامنا</option>
                            <option value="لا تتحرك إلا إذا أثرت عليها قوة">لا تتحرك إلا إذا أثرت عليها قوة</option>
                            <option value="في الخير ومساعدة الآخرين">في الخير ومساعدة الآخرين</option>
                        </select>
                    </div>

                    <div class="bg-purple-50/60 p-4 rounded-2xl border border-purple-200 flex flex-col md:flex-row md:items-center justify-between gap-3" data-q="m2" data-correct="تقرب الأشياء إلى أجسامنا">
                        <div class="flex items-center gap-2 font-extrabold text-purple-900 text-lg">
                            <span class="bg-purple-600 text-white w-7 h-7 rounded-full inline-flex items-center justify-center text-sm">٢</span>
                            <span>قوة السحب</span>
                        </div>
                        <select onchange="selectMatch('m2', this.value)" class="match-select bg-white border-2 border-purple-300 rounded-xl px-4 py-2.5 font-bold text-slate-700 focus:outline-none focus:border-purple-600 w-full md:w-1/2">
                            <option value="">-- اختر ما يناسبها --</option>
                            <option value="تقرب الأشياء إلى أجسامنا">تقرب الأشياء إلى أجسامنا</option>
                            <option value="تبعد الأشياء عن أجسامنا">تبعد الأشياء عن أجسامنا</option>
                            <option value="لا تتحرك إلا إذا أثرت عليها قوة">لا تتحرك إلا إذا أثرت عليها قوة</option>
                            <option value="في الخير ومساعدة الآخرين">في الخير ومساعدة الآخرين</option>
                        </select>
                    </div>

                    <div class="bg-purple-50/60 p-4 rounded-2xl border border-purple-200 flex flex-col md:flex-row md:items-center justify-between gap-3" data-q="m3" data-correct="لا تتحرك إلا إذا أثرت عليها قوة">
                        <div class="flex items-center gap-2 font-extrabold text-purple-900 text-lg">
                            <span class="bg-purple-600 text-white w-7 h-7 rounded-full inline-flex items-center justify-center text-sm">٣</span>
                            <span>الأشياء الساكنة</span>
                        </div>
                        <select onchange="selectMatch('m3', this.value)" class="match-select bg-white border-2 border-purple-300 rounded-xl px-4 py-2.5 font-bold text-slate-700 focus:outline-none focus:border-purple-600 w-full md:w-1/2">
                            <option value="">-- اختر ما يناسبها --</option>
                            <option value="تقرب الأشياء إلى أجسامنا">تقرب الأشياء إلى أجسامنا</option>
                            <option value="تبعد الأشياء عن أجسامنا">تبعد الأشياء عن أجسامنا</option>
                            <option value="لا تتحرك إلا إذا أثرت عليها قوة">لا تتحرك إلا إذا أثرت عليها قوة</option>
                            <option value="في الخير ومساعدة الآخرين">في الخير ومساعدة الآخرين</option>
                        </select>
                    </div>

                    <div class="bg-purple-50/60 p-4 rounded-2xl border border-purple-200 flex flex-col md:flex-row md:items-center justify-between gap-3" data-q="m4" data-correct="في الخير ومساعدة الآخرين">
                        <div class="flex items-center gap-2 font-extrabold text-purple-900 text-lg">
                            <span class="bg-purple-600 text-white w-7 h-7 rounded-full inline-flex items-center justify-center text-sm">٤</span>
                            <span>نستخدم قوتنا دائماً</span>
                        </div>
                        <select onchange="selectMatch('m4', this.value)" class="match-select bg-white border-2 border-purple-300 rounded-xl px-4 py-2.5 font-bold text-slate-700 focus:outline-none focus:border-purple-600 w-full md:w-1/2">
                            <option value="">-- اختر ما يناسبها --</option>
                            <option value="تقرب الأشياء إلى أجسامنا">تقرب الأشياء إلى أجسامنا</option>
                            <option value="تبعد الأشياء عن أجسامنا">تبعد الأشياء عن أجسامنا</option>
                            <option value="لا تتحرك إلا إذا أثرت عليها قوة">لا تتحرك إلا إذا أثرت عليها قوة</option>
                            <option value="في الخير ومساعدة الآخرين">في الخير ومساعدة الآخرين</option>
                        </select>
                    </div>
                </div>
            </section>

            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-4">
                <button type="button" onclick="gradeQuiz()" class="btn-bounce w-full sm:w-auto bg-gradient-to-r from-emerald-500 to-green-600 hover:from-emerald-600 hover:to-green-700 text-white font-black text-xl px-10 py-4 rounded-2xl shadow-lg flex items-center justify-center gap-3 border-b-4 border-green-800 cursor-pointer">
                    <span>✅ تصحيح الإجابات وعرض النتيجة</span>
                </button>
                <button type="button" onclick="resetQuiz()" class="btn-bounce w-full sm:w-auto bg-white hover:bg-slate-100 text-slate-700 font-bold text-lg px-6 py-4 rounded-2xl border-2 border-slate-300 shadow-sm cursor-pointer">
                    🔄 إعادة المحاولة
                </button>
            </div>

            <div id="result-box" class="hidden bg-white rounded-3xl p-8 card-shadow border-4 border-yellow-400 text-center space-y-4 transition-all">
                <div id="result-emoji" class="text-6xl">🏆</div>
                <h3 id="result-title" class="text-3xl font-black text-slate-800">أنت عالم قوى محترف!</h3>
                <div class="inline-block bg-blue-50 border-2 border-blue-200 px-8 py-3 rounded-2xl">
                    <span class="text-lg font-bold text-slate-600">درجتك النهائية: </span>
                    <span id="score-display" class="text-3xl font-black text-blue-600">22 / 22</span>
                </div>
                <p id="result-message" class="text-lg font-medium text-slate-600 max-w-xl mx-auto">
                    ما شاء الله! لقد أجبت على جميع الأسئلة بشكل رائع. تذكر دائماً أن تستخدم قوتك في الخير ومساعدة الآخرين.
                </p>
                <div class="pt-2 flex flex-wrap justify-center gap-2">
                    <button type="button" onclick="switchLesson('lesson2')" class="btn-bounce bg-indigo-600 hover:bg-indigo-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                        🔍 ٢. محققو القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson3')" class="btn-bounce bg-teal-600 hover:bg-teal-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                        🚀 ٣. التنبؤ بالحركة
                    </button>
                    <button type="button" onclick="switchLesson('lesson4')" class="btn-bounce bg-amber-500 hover:bg-amber-600 text-slate-950 font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                        🧲 ٤. عجائب القوى
                    </button>
                    <button type="button" onclick="switchLesson('lesson5')" class="btn-bounce bg-purple-600 hover:bg-purple-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                        ⚡ ٥. المغناطيس والكهرباء
                    </button>
                    <button type="button" onclick="switchLesson('lesson6')" class="btn-bounce bg-rose-600 hover:bg-rose-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                        🧭 ٦. أبطال القوة الخفية
                    </button>
                    <button type="button" onclick="switchLesson('lesson7')" class="btn-bounce bg-sky-600 hover:bg-sky-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                        🏠 ٧. المغانط في حياتنا
                    </button>
                    <button type="button" onclick="switchLesson('lesson8')" class="btn-bounce bg-emerald-600 hover:bg-emerald-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                        🦴 ٨. مباحث الفقاريات
                    </button>
                    <button type="button" onclick="switchLesson('lesson9')" class="btn-bounce bg-lime-600 hover:bg-lime-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                        🦋 ٩. دورات الحياة
                    </button>
                    <button type="button" onclick="switchLesson('lesson10')" class="btn-bounce bg-cyan-600 hover:bg-cyan-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                        🚄 ١٠. القطار المغناطيسي
                    </button>
                </div>
            </div>
        </main>
    </div>

    <!-- ==================== محتوى الدرس الثاني: محققو القوة ==================== -->
    <div id="lesson2-view" class="hidden">
        <header class="bg-gradient-to-l from-indigo-600 via-blue-600 to-cyan-500 text-white rounded-b-[2.5rem] shadow-xl py-8 px-4 mb-8 relative overflow-hidden">
            <div class="max-w-4xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6 relative z-10">
                <div class="flex items-center gap-4 text-center md:text-right">
                    <div class="bg-white/20 p-3 rounded-2xl border-2 border-amber-200 float-anim shrink-0">
                        <svg class="w-16 h-16" viewBox="0 0 80 80" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <circle cx="40" cy="44" r="20" fill="#FDE68A" stroke="#78350F" stroke-width="2.5"/>
                            <circle cx="33" cy="42" r="2.8" fill="#1E293B"/>
                            <circle cx="47" cy="42" r="2.8" fill="#1E293B"/>
                            <path d="M34 51C36.5 54.5 43.5 54.5 46 51" stroke="#991B1B" stroke-width="2.5" stroke-linecap="round"/>
                            <path d="M18 32C18 19 28 12 40 12C52 12 62 19 62 32H18Z" fill="#92400E" stroke="#451A03" stroke-width="2.5"/>
                            <path d="M13 33H67" stroke="#451A03" stroke-width="3.5" stroke-linecap="round"/>
                            <circle cx="58" cy="57" r="9" fill="#E0F2FE" stroke="#0284C7" stroke-width="2.5"/>
                            <path d="M65 64L73 72" stroke="#0284C7" stroke-width="3.5" stroke-linecap="round"/>
                        </svg>
                    </div>
                    <div>
                        <span class="inline-block bg-amber-300 text-slate-900 text-xs sm:text-sm font-extrabold px-3 py-1 rounded-full mb-2 shadow">
                            مادة العلوم • الصف الثالث الابتدائي • الملف (٢ من ١٠)
                        </span>
                        <h2 class="text-2xl sm:text-3xl md:text-4xl font-black tracking-tight leading-tight">
                            🔍 محققو القوة: كيف نقيس قوة الأشياء؟
                        </h2>
                        <p class="text-blue-100 text-sm sm:text-base font-semibold mt-1">
                            ملخص الدرس وتدريبات تفاعلية للاستعداد للاختبار القادم بكل متعة!
                        </p>
                    </div>
                </div>
            </div>
            <!-- أزرار تنقل سريعة -->
            <div class="max-w-4xl mx-auto mt-5 pt-4 border-t border-white/20 flex flex-wrap items-center justify-between gap-3 relative z-10">
                <span class="text-sm font-bold text-blue-100">تنقل بين الملفات بسهولة:</span>
                <div class="flex flex-wrap gap-2">
                    <button type="button" onclick="switchLesson('lesson1')" class="btn-bounce bg-white hover:bg-blue-50 text-indigo-800 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦸‍♂️ ١. أبطال القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson3')" class="btn-bounce bg-amber-400 hover:bg-amber-300 text-slate-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚀 ٣. التنبؤ بالحركة ⬅️
                    </button>
                    <button type="button" onclick="switchLesson('lesson4')" class="btn-bounce bg-yellow-300 hover:bg-yellow-200 text-slate-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧲 ٤. عجائب القوى
                    </button>
                    <button type="button" onclick="switchLesson('lesson5')" class="btn-bounce bg-purple-200 hover:bg-white text-purple-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        ⚡ ٥. المغناطيس والكهرباء
                    </button>
                    <button type="button" onclick="switchLesson('lesson6')" class="btn-bounce bg-rose-200 hover:bg-white text-rose-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧭 ٦. أبطال القوة الخفية
                    </button>
                    <button type="button" onclick="switchLesson('lesson7')" class="btn-bounce bg-sky-200 hover:bg-white text-sky-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🏠 ٧. المغانط في حياتنا
                    </button>
                    <button type="button" onclick="switchLesson('lesson8')" class="btn-bounce bg-emerald-200 hover:bg-white text-emerald-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦴 ٨. مباحث الفقاريات
                    </button>
                    <button type="button" onclick="switchLesson('lesson9')" class="btn-bounce bg-lime-200 hover:bg-white text-lime-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦋 ٩. دورات الحياة
                    </button>
                    <button type="button" onclick="switchLesson('lesson10')" class="btn-bounce bg-cyan-200 hover:bg-white text-cyan-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚄 ١٠. القطار المغناطيسي
                    </button>
                </div>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 space-y-10">
            <div class="bg-amber-50 border-2 border-amber-300 rounded-2xl p-4 flex items-start sm:items-center gap-3 text-amber-950 card-shadow">
                <span class="text-2xl shrink-0">🔍</span>
                <p class="text-sm sm:text-base font-bold leading-relaxed">
                    أهلاً بك يا بطل! جميع المعلومات والأسئلة هنا مستخلصة من درس محققو القوة لمساعدتك على مراجعة ما تعلمه محققو القوة.
                </p>
            </div>

            <section id="l2-summary-section" class="bg-white rounded-3xl p-6 md:p-8 card-shadow border-2 border-indigo-100 space-y-6">
                <div class="flex items-center gap-3 border-b-2 border-indigo-50 pb-4">
                    <span class="bg-indigo-600 text-white w-10 h-10 rounded-xl flex items-center justify-center font-black text-xl shadow">١</span>
                    <h3 class="text-2xl sm:text-3xl font-black text-indigo-950">ملخص الدرس المختصر والوافي</h3>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div class="bg-sky-50/70 rounded-3xl p-5 border-2 border-sky-200 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between mb-3">
                                <h4 class="text-xl font-black text-sky-800">١. مقدار القوة والقوة المناسبة</h4>
                                <span class="text-2xl">⚖️</span>
                            </div>
                            <ul class="space-y-2 text-slate-700 font-semibold text-sm sm:text-base leading-relaxed">
                                <li>• القوة قد تكون <strong>دفعًا</strong> أو <strong>سحبًا</strong>، ولها مقدار (<strong>كبيرة</strong> أو <strong>صغيرة</strong>).</li>
                                <li>• ليست كل القوى متساوية؛ فالجسم الأثقل يحتاج عادةً إلى <strong>قوة أكبر</strong>، والجسم الخفيف يحتاج عادةً إلى <strong>قوة صغيرة</strong>.</li>
                                <li>• الأهم دائمًا هو استخدام <strong>القوة المناسبة للمهمة</strong> (فمثلاً: فتح كتاب يحتاج قوة صغيرة جدًا، وإغلاق باب خفيف يحتاج قوة صغيرة وهادئة حتى لا يُحدث ضوضاء ويوقظ النائم، والضغط بقوة كبيرة جدًا على علبة العصير يسكب العصير).</li>
                            </ul>
                        </div>
                        <div class="mt-4 bg-white rounded-2xl p-3 border border-sky-100">
                            <svg class="w-full h-32" viewBox="0 0 420 140" xmlns="http://www.w3.org/2000/svg">
                                <g transform="translate(20, 12)">
                                    <rect x="0" y="0" width="175" height="115" rx="16" fill="#f8fafc" stroke="#bae6fd" stroke-width="2"/>
                                    <path d="M55 85 C65 55, 85 32, 112 22 C104 48, 86 68, 55 85 Z" fill="#e0f2fe" stroke="#0284c7" stroke-width="2"/>
                                    <path d="M55 85 L108 26" stroke="#0284c7" stroke-width="2" stroke-linecap="round"/>
                                    <text x="87" y="104" text-anchor="middle" font-size="13" font-weight="800" fill="#0369a1">ريشة: قوة صغيرة</text>
                                </g>
                                <g transform="translate(225, 12)">
                                    <rect x="0" y="0" width="175" height="115" rx="16" fill="#f8fafc" stroke="#fde68a" stroke-width="2"/>
                                    <rect x="52" y="26" width="54" height="54" rx="6" fill="#fbbf24" stroke="#b45309" stroke-width="2.5"/>
                                    <path d="M114 53 H142 M135 46 L143 53 L135 60" stroke="#dc2626" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
                                    <text x="87" y="104" text-anchor="middle" font-size="13" font-weight="800" fill="#b45309">صندوق ثقيل: قوة أكبر</text>
                                </g>
                            </svg>
                        </div>
                    </div>

                    <div class="bg-emerald-50/70 rounded-3xl p-5 border-2 border-emerald-200 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between mb-3">
                                <h4 class="text-xl font-black text-emerald-800">٢. اتجاه القوة</h4>
                                <span class="text-2xl">🧭</span>
                            </div>
                            <ul class="space-y-2 text-slate-700 font-semibold text-sm sm:text-base leading-relaxed">
                                <li>• للقوة <strong>اتجاه</strong> يحدد أين يتحرك الجسم (مثل: <strong>أمام، خلف، يمين، يسار، أعلى، أسفل</strong>).</li>
                                <li>• تساعدنا <strong>الأسهم</strong> على رؤية اتجاه القوة بوضوح.</li>
                                <li>• اتجاه القوة مهم جدًا لتحقيق الهدف؛ فإذا أردت تمرير كرة نحو شخص يقف على يمينك ودفعتها في اتجاه آخر فلن تصل إليه.</li>
                                <li>• في كل موقف يسأل المحقق سؤالين مهمين: <strong>كم مقدار القوة؟</strong> و<strong>إلى أين تتجه؟</strong></li>
                            </ul>
                        </div>
                        <div class="mt-4 bg-white rounded-2xl p-3 border border-emerald-100">
                            <svg class="w-full h-32" viewBox="0 0 420 140" xmlns="http://www.w3.org/2000/svg">
                                <rect x="10" y="10" width="400" height="120" rx="18" fill="#f8fafc" stroke="#a7f3d0" stroke-width="2"/>
                                <circle cx="210" cy="70" r="22" fill="#10b981" stroke="#065f46" stroke-width="2.5"/>
                                <text x="210" y="75" text-anchor="middle" font-size="13" font-weight="900" fill="#ffffff">جسم</text>
                                <path d="M242 70 H315 M305 61 L317 70 L305 79" stroke="#f59e0b" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
                                <text x="352" y="74" text-anchor="middle" font-size="13" font-weight="800" fill="#b45309">يمين</text>
                                <path d="M178 70 H105 M115 61 L103 70 L115 79" stroke="#3b2cf6" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
                                <text x="68" y="74" text-anchor="middle" font-size="13" font-weight="800" fill="#1d4ed8">يسار</text>
                                <path d="M210 40 V18 M203 25 L210 17 L217 25" stroke="#ef4444" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"/>
                                <path d="M210 100 V122 M203 115 L210 123 L217 115" stroke="#8b5cf6" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"/>
                            </svg>
                        </div>
                    </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div class="bg-purple-50/70 rounded-3xl p-5 border-2 border-purple-200 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between mb-3">
                                <h4 class="text-xl font-black text-purple-800">٣. القوى المتزنة</h4>
                                <span class="text-2xl">⚖️</span>
                            </div>
                            <ul class="space-y-2 text-slate-700 font-semibold text-sm sm:text-base leading-relaxed">
                                <li>• هي قوى <strong>متساوية في المقدار</strong> و<strong>متعاكسة في الاتجاه</strong>.</li>
                                <li>• <strong>النتيجة:</strong> <strong>لا تتغير حركة الجسم</strong> (يبقى ساكنًا أو لا يتغير).</li>
                                <li>• <strong>أمثلة من الدرس:</strong> كتاب مستقر على مكتب (الجاذبية تسحبه للأسفل والمكتب يدفعه للأعلى)، شخص واقف (الأرض تدفعه للأعلى بنفس ثقله فلا يغرق في الأرض)، وصديقان يدفعان صندوقًا بالقوة نفسها من جهتين متعاكستين فلا يتحرك الصندوق.</li>
                            </ul>
                        </div>
                        <div class="mt-4 bg-white rounded-2xl p-3 border border-purple-100">
                            <svg class="w-full h-32" viewBox="0 0 420 140" xmlns="http://www.w3.org/2000/svg">
                                <rect x="10" y="10" width="400" height="120" rx="18" fill="#f8fafc" stroke="#e9d5ff" stroke-width="2"/>
                                <path d="M40 70 H155 M144 60 L157 70 L144 80" stroke="#9333ea" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round"/>
                                <rect x="172" y="38" width="76" height="64" rx="10" fill="#f3e8ff" stroke="#7e22ce" stroke-width="3"/>
                                <text x="210" y="75" text-anchor="middle" font-size="14" font-weight="900" fill="#581c87">ثابت</text>
                                <path d="M380 70 H265 M276 60 L263 70 L276 80" stroke="#9333ea" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round"/>
                                <text x="210" y="120" text-anchor="middle" font-size="12" font-weight="800" fill="#6b21a8">قوتان متساويتان ومتعاكستان = لا تتغير الحركة</text>
                            </svg>
                        </div>
                    </div>

                    <div class="bg-rose-50/70 rounded-3xl p-5 border-2 border-rose-200 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between mb-3">
                                <h4 class="text-xl font-black text-rose-800">٤. القوى غير المتزنة</h4>
                                <span class="text-2xl">🚀</span>
                            </div>
                            <ul class="space-y-2 text-slate-700 font-semibold text-sm sm:text-base leading-relaxed">
                                <li>• هي قوى <strong>غير متساوية في المقدار</strong> (أو ليست متساوية ومتعاكسة تمامًا)، ويتحرك الجسم نحو السهم الأكبر.</li>
                                <li>• <strong>النتيجة:</strong> <strong>يمكنها أن تغيّر حركة الجسم</strong> بثلاث طرق:
                                    <span class="block pr-4">١- <strong>تُسرّع الجسم</strong> (تجعله يتحرك أسرع أو تبدأ حركته).</span>
                                    <span class="block pr-4">٢- <strong>تُبطئ الجسم</strong> (تجعله يتحرك أبطأ أو يتوقف).</span>
                                    <span class="block pr-4">٣- <strong>تغيّر الاتجاه</strong> (تجعله ينعطف ناحية أخرى).</span>
                                </li>
                                <li>• <strong>أمثلة من الدرس:</strong> ركل كرة ساكنة فتبدأ حركتها، الضغط على دواسة البنزين فتزيد سرعة السيارة، وتغيير اتجاه اللوح فيتغير اتجاه الحركة.</li>
                            </ul>
                        </div>
                        <div class="mt-4 bg-white rounded-2xl p-3 border border-rose-100">
                            <svg class="w-full h-32" viewBox="0 0 420 140" xmlns="http://www.w3.org/2000/svg">
                                <rect x="10" y="10" width="400" height="120" rx="18" fill="#f8fafc" stroke="#fecdd3" stroke-width="2"/>
                                <path d="M45 70 H110 M102 63 L112 70 L102 77" stroke="#fb7185" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
                                <rect x="128" y="40" width="72" height="60" rx="10" fill="#ffe4e6" stroke="#e11d48" stroke-width="3"/>
                                <text x="164" y="75" text-anchor="middle" font-size="13.5" font-weight="900" fill="#be123c">يتحرك</text>
                                <path d="M385 70 H220 M235 56 L216 70 L235 84" stroke="#e11d48" stroke-width="6" stroke-linecap="round" stroke-linejoin="round"/>
                                <text x="210" y="120" text-anchor="middle" font-size="12" font-weight="800" fill="#9f1239">تُسرّع أو تُبطئ أو تغيّر الاتجاه</text>
                            </svg>
                        </div>
                    </div>
                </div>

                <div class="bg-gradient-to-r from-teal-600 to-emerald-600 text-white rounded-2xl p-5 shadow">
                    <h4 class="text-lg font-black flex items-center gap-2 mb-1">
                        <span>🌟</span>
                        <span>٥. تأمل في خلق الله والقوة الحقيقية</span>
                    </h4>
                    <p class="text-teal-50 font-semibold text-sm sm:text-base leading-relaxed">
                        عندما نرى دقة التوازن في الكون والطبيعة نتأمل عظمة خلق الله وحكمته، كما قال تعالى: ﴿مَا تَرَى فِي خَلْقِ الرَّحْمَنِ مِن تَفَاوُتٍ﴾.
                        والقوة الحقيقية ليست في العضلات فقط؛ ففي العلوم نتحكم في مقدار قوة أيدينا كي لا نكسر الأشياء الرقيقة، وفي الحياة نتحكم في قوة غضبنا كي لا نؤذي مشاعر الآخرين، قال رسول الله ﷺ: «لَيْسَ الشَّدِيدُ بالصُّرَعَةِ، إِنَّمَا الشَّدِيدُ الَّذِي يَمْلِكُ نَفْسَهُ عِنْدَ الْغَضَبِ».
                    </p>
                </div>
            </section>

            <section id="l2-quiz-section" class="space-y-8">
                <div class="bg-white rounded-3xl p-6 border-2 border-indigo-200 card-shadow flex flex-col sm:flex-row items-center justify-between gap-4">
                    <div class="flex items-center gap-3">
                        <span class="bg-amber-400 text-slate-900 w-11 h-11 rounded-2xl flex items-center justify-center font-black text-2xl shadow">٢</span>
                        <div>
                            <h3 class="text-2xl sm:text-3xl font-black text-indigo-950">أسئلة وتدريبات محققو القوة</h3>
                            <p class="text-slate-600 font-semibold text-sm sm:text-base">
                                اختر الإجابة المناسبة مباشرة، ثم اضغط على زر <strong>«تصحيح الإجابات»</strong> لمعرفة درجتك!
                            </p>
                        </div>
                    </div>
                    <span class="bg-indigo-50 text-indigo-800 px-4 py-2 rounded-2xl font-extrabold text-sm shrink-0">
                        ٥ فقرات متنوعة
                    </span>
                </div>

                <!-- أولاً: الفراغات -->
                <div class="bg-white rounded-3xl p-6 md:p-8 card-shadow border-2 border-blue-100 space-y-6">
                    <div class="border-b-2 border-blue-50 pb-3 flex items-center justify-between">
                        <h4 class="text-xl sm:text-2xl font-black text-blue-900">أولاً: أكمل الفراغات باختيار الإجابة الصحيحة</h4>
                        <span class="text-2xl">📝</span>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200" data-question="l2-fill-1" data-answer="قوة أكبر">
                        <p class="font-extrabold text-slate-900 text-base sm:text-lg mb-3">
                            ١. الجسم الأثقل يحتاج عادةً إلى <span class="inline-block min-w-[110px] text-center bg-blue-100 text-blue-900 px-3 py-0.5 rounded-lg border border-dashed border-blue-400" id="slot-l2-fill-1">........</span> لتحريكه.
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                            <button type="button" onclick="selectL2Choice(this, 'l2-fill-1', 'قوة أكبر')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">قوة أكبر</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-fill-1', 'قوة خفيفة جدًا')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">قوة خفيفة جدًا</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-fill-1', 'عدم وجود قوة')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">عدم وجود قوة</button>
                        </div>
                        <p class="l2-feedback hidden mt-3 text-sm font-extrabold"></p>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200" data-question="l2-fill-2" data-answer="قوى متزنة">
                        <p class="font-extrabold text-slate-900 text-base sm:text-lg mb-3">
                            ٢. القوى المتساوية في المقدار والمتعاكسة في الاتجاه تسمى <span class="inline-block min-w-[110px] text-center bg-blue-100 text-blue-900 px-3 py-0.5 rounded-lg border border-dashed border-blue-400" id="slot-l2-fill-2">........</span>.
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                            <button type="button" onclick="selectL2Choice(this, 'l2-fill-2', 'قوى متزنة')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">قوى متزنة</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-fill-2', 'قوى غير متزنة')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">قوى غير متزنة</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-fill-2', 'قوة صغيرة جدًا')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">قوة صغيرة جدًا</button>
                        </div>
                        <p class="l2-feedback hidden mt-3 text-sm font-extrabold"></p>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200" data-question="l2-fill-3" data-answer="يغير اتجاهه">
                        <p class="font-extrabold text-slate-900 text-base sm:text-lg mb-3">
                            ٣. القوى غير المتزنة يمكن أن تجعل الجسم <span class="inline-block min-w-[110px] text-center bg-blue-100 text-blue-900 px-3 py-0.5 rounded-lg border border-dashed border-blue-400" id="slot-l2-fill-3">........</span>.
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                            <button type="button" onclick="selectL2Choice(this, 'l2-fill-3', 'يغير اتجاهه')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">يغير اتجاهه</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-fill-3', 'لا تتغير حركته أبدًا')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">لا تتغير حركته أبدًا</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-fill-3', 'يصبح بلا اتجاه')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">يصبح بلا اتجاه</button>
                        </div>
                        <p class="l2-feedback hidden mt-3 text-sm font-extrabold"></p>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200" data-question="l2-fill-4" data-answer="الأسهم">
                        <p class="font-extrabold text-slate-900 text-base sm:text-lg mb-3">
                            ٤. تساعدنا <span class="inline-block min-w-[110px] text-center bg-blue-100 text-blue-900 px-3 py-0.5 rounded-lg border border-dashed border-blue-400" id="slot-l2-fill-4">........</span> على رؤية اتجاه القوة بوضوح.
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                            <button type="button" onclick="selectL2Choice(this, 'l2-fill-4', 'الأسهم')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">الأسهم</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-fill-4', 'الكتب')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">الكتب</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-fill-4', 'المقاعد')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">المقاعد</button>
                        </div>
                        <p class="l2-feedback hidden mt-3 text-sm font-extrabold"></p>
                    </div>
                </div>

                <!-- ثانياً: خيارات متعددة -->
                <div class="bg-white rounded-3xl p-6 md:p-8 card-shadow border-2 border-emerald-100 space-y-6">
                    <div class="border-b-2 border-emerald-50 pb-3 flex items-center justify-between">
                        <h4 class="text-xl sm:text-2xl font-black text-emerald-900">ثانياً: اختر الإجابة الصحيحة من بين الخيارات</h4>
                        <span class="text-2xl">🎯</span>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200" data-question="l2-mcq-1" data-answer="أستخدم قوة صغيرة ومناسبة">
                        <p class="font-extrabold text-slate-900 text-base sm:text-lg mb-3">
                            ١. أخوك الصغير نائم، وطلب منك إغلاق باب خفيف جدًا. ماذا تفعل؟
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                            <button type="button" onclick="selectL2Choice(this, 'l2-mcq-1', 'أدفعه بقوة كبيرة جدًا')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">أدفعه بقوة كبيرة جدًا</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-mcq-1', 'أسحبه بقوة')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">أسحبه بقوة</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-mcq-1', 'أستخدم قوة صغيرة ومناسبة')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">أستخدم قوة صغيرة ومناسبة</button>
                        </div>
                        <p class="l2-feedback hidden mt-3 text-sm font-extrabold"></p>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200" data-question="l2-mcq-2" data-answer="ينسكب العصير في كل مكان">
                        <p class="font-extrabold text-slate-900 text-base sm:text-lg mb-3">
                            ٢. ماذا حدث عندما ضغط فرقان على علبة العصير بقوة كبيرة جدًا؟
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                            <button type="button" onclick="selectL2Choice(this, 'l2-mcq-2', 'ينسكب العصير في كل مكان')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">ينسكب العصير في كل مكان</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-mcq-2', 'لا تتغير العلبة أبدًا')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">لا تتغير العلبة أبدًا</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-mcq-2', 'تطير العلبة إلى السقف')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">تطير العلبة إلى السقف</button>
                        </div>
                        <p class="l2-feedback hidden mt-3 text-sm font-extrabold"></p>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200" data-question="l2-mcq-3" data-answer="يدفع الكرة نحوها فتصل إليها">
                        <p class="font-extrabold text-slate-900 text-base sm:text-lg mb-3">
                            ٣. يريد فرقان تمرير الكرة إلى فاطمة التي تقف على يمينه. ما الاتجاه الصحيح؟
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                            <button type="button" onclick="selectL2Choice(this, 'l2-mcq-3', 'يدفع الكرة في اتجاه آخر')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">يدفع الكرة في اتجاه آخر</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-mcq-3', 'يدفع الكرة نحوها فتصل إليها')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">يدفع الكرة نحوها فتصل إليها</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-mcq-3', 'لا يدفع الكرة مطلقًا')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">لا يدفع الكرة مطلقًا</button>
                        </div>
                        <p class="l2-feedback hidden mt-3 text-sm font-extrabold"></p>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200" data-question="l2-mcq-4" data-answer="من يستطيع التحكم في نفسه عند الغضب">
                        <p class="font-extrabold text-slate-900 text-base sm:text-lg mb-3">
                            ٤. بحسب ما ورد في الدرس عن «القوة الحقيقية»، القوي حقًا هو:
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                            <button type="button" onclick="selectL2Choice(this, 'l2-mcq-4', 'من يستطيع التحكم في نفسه عند الغضب')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">من يستطيع التحكم في نفسه عند الغضب</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-mcq-4', 'من يدفع الأشياء بأكبر قوة دائمًا')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">من يدفع الأشياء بأكبر قوة دائمًا</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-mcq-4', 'من يغضب بسرعة بصوت عالٍ')" class="l2-choice-btn option-btn btn-bounce py-2.5 px-4 rounded-xl bg-white border-2 border-slate-300 font-bold text-slate-700">من يغضب بسرعة بصوت عالٍ</button>
                        </div>
                        <p class="l2-feedback hidden mt-3 text-sm font-extrabold"></p>
                    </div>
                </div>

                <!-- ثالثاً: صح وخطأ -->
                <div class="bg-white rounded-3xl p-6 md:p-8 card-shadow border-2 border-amber-100 space-y-4">
                    <div class="border-b-2 border-amber-50 pb-3 flex items-center justify-between mb-2">
                        <h4 class="text-xl sm:text-2xl font-black text-amber-900">ثالثاً: ضع علامة (صح) أو علامة (خطأ)</h4>
                        <span class="text-2xl">✅❌</span>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-4" data-question="l2-tf-1" data-answer="خطأ">
                        <div class="flex-1">
                            <p class="font-extrabold text-slate-900 text-base sm:text-lg">١. القوة الأكبر هي الأفضل دائمًا في كل موقف.</p>
                            <p class="l2-feedback hidden mt-2 text-sm font-extrabold"></p>
                        </div>
                        <div class="flex gap-3 shrink-0">
                            <button type="button" onclick="selectL2Choice(this, 'l2-tf-1', 'صح')" class="l2-choice-btn option-btn btn-bounce px-5 py-2.5 rounded-xl bg-white border-2 border-slate-300 font-black text-emerald-700">صح</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-tf-1', 'خطأ')" class="l2-choice-btn option-btn btn-bounce px-5 py-2.5 rounded-xl bg-white border-2 border-slate-300 font-black text-rose-700">خطأ</button>
                        </div>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-4" data-question="l2-tf-2" data-answer="صح">
                        <div class="flex-1">
                            <p class="font-extrabold text-slate-900 text-base sm:text-lg">٢. عندما يقف شخص على الأرض، تدفعه الأرض للأعلى بنفس ثقله فلا يغرق في الأرض.</p>
                            <p class="l2-feedback hidden mt-2 text-sm font-extrabold"></p>
                        </div>
                        <div class="flex gap-3 shrink-0">
                            <button type="button" onclick="selectL2Choice(this, 'l2-tf-2', 'صح')" class="l2-choice-btn option-btn btn-bounce px-5 py-2.5 rounded-xl bg-white border-2 border-slate-300 font-black text-emerald-700">صح</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-tf-2', 'خطأ')" class="l2-choice-btn option-btn btn-bounce px-5 py-2.5 rounded-xl bg-white border-2 border-slate-300 font-black text-rose-700">خطأ</button>
                        </div>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-4" data-question="l2-tf-3" data-answer="خطأ">
                        <div class="flex-1">
                            <p class="font-extrabold text-slate-900 text-base sm:text-lg">٣. القوى المتزنة تجعل الجسم يتحرك أسرع وتغيّر اتجاهه.</p>
                            <p class="l2-feedback hidden mt-2 text-sm font-extrabold"></p>
                        </div>
                        <div class="flex gap-3 shrink-0">
                            <button type="button" onclick="selectL2Choice(this, 'l2-tf-3', 'صح')" class="l2-choice-btn option-btn btn-bounce px-5 py-2.5 rounded-xl bg-white border-2 border-slate-300 font-black text-emerald-700">صح</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-tf-3', 'خطأ')" class="l2-choice-btn option-btn btn-bounce px-5 py-2.5 rounded-xl bg-white border-2 border-slate-300 font-black text-rose-700">خطأ</button>
                        </div>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-4" data-question="l2-tf-4" data-answer="صح">
                        <div class="flex-1">
                            <p class="font-extrabold text-slate-900 text-base sm:text-lg">٤. الضغط على دواسة البنزين مثال على قوة غير متزنة تزيد سرعة السيارة.</p>
                            <p class="l2-feedback hidden mt-2 text-sm font-extrabold"></p>
                        </div>
                        <div class="flex gap-3 shrink-0">
                            <button type="button" onclick="selectL2Choice(this, 'l2-tf-4', 'صح')" class="l2-choice-btn option-btn btn-bounce px-5 py-2.5 rounded-xl bg-white border-2 border-slate-300 font-black text-emerald-700">صح</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-tf-4', 'خطأ')" class="l2-choice-btn option-btn btn-bounce px-5 py-2.5 rounded-xl bg-white border-2 border-slate-300 font-black text-rose-700">خطأ</button>
                        </div>
                    </div>
                </div>

                <!-- رابعاً: صنف كل نوع -->
                <div class="bg-white rounded-3xl p-6 md:p-8 card-shadow border-2 border-purple-100 space-y-4">
                    <div class="border-b-2 border-purple-50 pb-3 flex items-center justify-between mb-2">
                        <h4 class="text-xl sm:text-2xl font-black text-purple-900">رابعاً: صنّف كل موقف إلى (قوى متزنة) أو (قوى غير متزنة)</h4>
                        <span class="text-2xl">🗂️</span>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-4" data-question="l2-cls-1" data-answer="قوى متزنة">
                        <div class="flex-1">
                            <p class="font-extrabold text-slate-900 text-base sm:text-lg">١. كتاب مستقر على مكتب (الجاذبية تسحبه للأسفل والمكتب يدفعه للأعلى).</p>
                            <p class="l2-feedback hidden mt-2 text-sm font-extrabold"></p>
                        </div>
                        <div class="flex flex-wrap gap-2.5 shrink-0">
                            <button type="button" onclick="selectL2Choice(this, 'l2-cls-1', 'قوى متزنة')" class="l2-choice-btn option-btn btn-bounce px-4 py-2.5 rounded-xl bg-white border-2 border-slate-300 font-extrabold text-purple-800">قوى متزنة</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-cls-1', 'قوى غير متزنة')" class="l2-choice-btn option-btn btn-bounce px-4 py-2.5 rounded-xl bg-white border-2 border-slate-300 font-extrabold text-rose-800">قوى غير متزنة</button>
                        </div>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-4" data-question="l2-cls-2" data-answer="قوى غير متزنة">
                        <div class="flex-1">
                            <p class="font-extrabold text-slate-900 text-base sm:text-lg">٢. كرة ساكنة ركلها طفل فبدأت حركتها.</p>
                            <p class="l2-feedback hidden mt-2 text-sm font-extrabold"></p>
                        </div>
                        <div class="flex flex-wrap gap-2.5 shrink-0">
                            <button type="button" onclick="selectL2Choice(this, 'l2-cls-2', 'قوى متزنة')" class="l2-choice-btn option-btn btn-bounce px-4 py-2.5 rounded-xl bg-white border-2 border-slate-300 font-extrabold text-purple-800">قوى متزنة</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-cls-2', 'قوى غير متزنة')" class="l2-choice-btn option-btn btn-bounce px-4 py-2.5 rounded-xl bg-white border-2 border-slate-300 font-extrabold text-rose-800">قوى غير متزنة</button>
                        </div>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-4" data-question="l2-cls-3" data-answer="قوى متزنة">
                        <div class="flex-1">
                            <p class="font-extrabold text-slate-900 text-base sm:text-lg">٣. صديقان يدفعان صندوقًا بالقوة نفسها من جهتين متعاكستين فلا يتحرك الصندوق.</p>
                            <p class="l2-feedback hidden mt-2 text-sm font-extrabold"></p>
                        </div>
                        <div class="flex flex-wrap gap-2.5 shrink-0">
                            <button type="button" onclick="selectL2Choice(this, 'l2-cls-3', 'قوى متزنة')" class="l2-choice-btn option-btn btn-bounce px-4 py-2.5 rounded-xl bg-white border-2 border-slate-300 font-extrabold text-purple-800">قوى متزنة</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-cls-3', 'قوى غير متزنة')" class="l2-choice-btn option-btn btn-bounce px-4 py-2.5 rounded-xl bg-white border-2 border-slate-300 font-extrabold text-rose-800">قوى غير متزنة</button>
                        </div>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-4" data-question="l2-cls-4" data-answer="قوى غير متزنة">
                        <div class="flex-1">
                            <p class="font-extrabold text-slate-900 text-base sm:text-lg">٤. تغيير اتجاه اللوح فيتغير اتجاه الحركة.</p>
                            <p class="l2-feedback hidden mt-2 text-sm font-extrabold"></p>
                        </div>
                        <div class="flex flex-wrap gap-2.5 shrink-0">
                            <button type="button" onclick="selectL2Choice(this, 'l2-cls-4', 'قوى متزنة')" class="l2-choice-btn option-btn btn-bounce px-4 py-2.5 rounded-xl bg-white border-2 border-slate-300 font-extrabold text-purple-800">قوى متزنة</button>
                            <button type="button" onclick="selectL2Choice(this, 'l2-cls-4', 'قوى غير متزنة')" class="l2-choice-btn option-btn btn-bounce px-4 py-2.5 rounded-xl bg-white border-2 border-slate-300 font-extrabold text-rose-800">قوى غير متزنة</button>
                        </div>
                    </div>
                </div>

                <!-- خامساً: صل كل عبارة بما يناسبها -->
                <div class="bg-white rounded-3xl p-6 md:p-8 card-shadow border-2 border-cyan-100 space-y-4">
                    <div class="border-b-2 border-cyan-50 pb-3 flex items-center justify-between mb-2">
                        <h4 class="text-xl sm:text-2xl font-black text-cyan-900">خامساً: صل كل عبارة بما يناسبها</h4>
                        <span class="text-2xl">🔗</span>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200 flex flex-col md:flex-row md:items-center justify-between gap-3" data-question="l2-match-1" data-answer="تحريك ريشة أو رفع ممحاة">
                        <span class="font-extrabold text-slate-900 text-base">١. تحتاج إلى قوة خفيفة جدًا:</span>
                        <select onchange="handleL2MatchChange(this, 'l2-match-1')" class="l2-match-select w-full md:w-80 bg-white border-2 border-cyan-300 rounded-xl px-4 py-2.5 font-bold text-slate-800 focus:outline-none focus:border-cyan-600">
                            <option value="">-- اختر ما يناسبها --</option>
                            <option value="تحريك ريشة أو رفع ممحاة">تحريك ريشة أو رفع ممحاة</option>
                            <option value="تجعله يتحرك أبطأ أو يتوقف">تجعله يتحرك أبطأ أو يتوقف</option>
                            <option value="لا تتغير حركة الجسم">لا تتغير حركة الجسم</option>
                            <option value="تُسرّع الجسم أو تُبطئه أو تغيّر اتجاهه">تُسرّع الجسم أو تُبطئه أو تغيّر اتجاهه</option>
                        </select>
                        <p class="l2-feedback hidden text-sm font-extrabold w-full md:w-auto"></p>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200 flex flex-col md:flex-row md:items-center justify-between gap-3" data-question="l2-match-2" data-answer="لا تتغير حركة الجسم">
                        <span class="font-extrabold text-slate-900 text-base">٢. نتيجة القوى المتزنة:</span>
                        <select onchange="handleL2MatchChange(this, 'l2-match-2')" class="l2-match-select w-full md:w-80 bg-white border-2 border-cyan-300 rounded-xl px-4 py-2.5 font-bold text-slate-800 focus:outline-none focus:border-cyan-600">
                            <option value="">-- اختر ما يناسبها --</option>
                            <option value="تحريك ريشة أو رفع ممحاة">تحريك ريشة أو رفع ممحاة</option>
                            <option value="تجعله يتحرك أبطأ أو يتوقف">تجعله يتحرك أبطأ أو يتوقف</option>
                            <option value="لا تتغير حركة الجسم">لا تتغير حركة الجسم</option>
                            <option value="تُسرّع الجسم أو تُبطئه أو تغيّر اتجاهه">تُسرّع الجسم أو تُبطئه أو تغيّر اتجاهه</option>
                        </select>
                        <p class="l2-feedback hidden text-sm font-extrabold w-full md:w-auto"></p>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200 flex flex-col md:flex-row md:items-center justify-between gap-3" data-question="l2-match-3" data-answer="تُسرّع الجسم أو تُبطئه أو تغيّر اتجاهه">
                        <span class="font-extrabold text-slate-900 text-base">٣. ما تفعله القوى غير المتزنة بحركة الجسم:</span>
                        <select onchange="handleL2MatchChange(this, 'l2-match-3')" class="l2-match-select w-full md:w-80 bg-white border-2 border-cyan-300 rounded-xl px-4 py-2.5 font-bold text-slate-800 focus:outline-none focus:border-cyan-600">
                            <option value="">-- اختر ما يناسبها --</option>
                            <option value="تحريك ريشة أو رفع ممحاة">تحريك ريشة أو رفع ممحاة</option>
                            <option value="تجعله يتحرك أبطأ أو يتوقف">تجعله يتحرك أبطأ أو يتوقف</option>
                            <option value="لا تتغير حركة الجسم">لا تتغير حركة الجسم</option>
                            <option value="تُسرّع الجسم أو تُبطئه أو تغيّر اتجاهه">تُسرّع الجسم أو تُبطئه أو تغيّر اتجاهه</option>
                        </select>
                        <p class="l2-feedback hidden text-sm font-extrabold w-full md:w-auto"></p>
                    </div>

                    <div class="l2-quiz-item bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200 flex flex-col md:flex-row md:items-center justify-between gap-3" data-question="l2-match-4" data-answer="تجعله يتحرك أبطأ أو يتوقف">
                        <span class="font-extrabold text-slate-900 text-base">٤. عندما تُبطئ القوة الجسم:</span>
                        <select onchange="handleL2MatchChange(this, 'l2-match-4')" class="l2-match-select w-full md:w-80 bg-white border-2 border-cyan-300 rounded-xl px-4 py-2.5 font-bold text-slate-800 focus:outline-none focus:border-cyan-600">
                            <option value="">-- اختر ما يناسبها --</option>
                            <option value="تحريك ريشة أو رفع ممحاة">تحريك ريشة أو رفع ممحاة</option>
                            <option value="تجعله يتحرك أبطأ أو يتوقف">تجعله يتحرك أبطأ أو يتوقف</option>
                            <option value="لا تتغير حركة الجسم">لا تتغير حركة الجسم</option>
                            <option value="تُسرّع الجسم أو تُبطئه أو تغيّر اتجاهه">تُسرّع الجسم أو تُبطئه أو تغيّر اتجاهه</option>
                        </select>
                        <p class="l2-feedback hidden text-sm font-extrabold w-full md:w-auto"></p>
                    </div>
                </div>

                <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
                    <button type="button" onclick="gradeL2Quiz()" class="btn-bounce w-full sm:w-auto bg-gradient-to-r from-emerald-500 to-green-600 hover:from-emerald-600 hover:to-green-700 text-white font-black text-xl px-10 py-4 rounded-2xl shadow-lg flex items-center justify-center gap-3 border-b-4 border-green-800 cursor-pointer">
                        <span>✅ تصحيح الإجابات وعرض النتيجة</span>
                    </button>
                    <button type="button" onclick="resetL2Quiz()" class="btn-bounce w-full sm:w-auto bg-white hover:bg-slate-100 text-slate-700 font-bold text-lg px-6 py-4 rounded-2xl border-2 border-slate-300 shadow-sm cursor-pointer">
                        🔄 إعادة المحاولة
                    </button>
                </div>

                <div id="l2-result-box" class="hidden bg-white rounded-3xl p-8 card-shadow border-4 border-yellow-400 text-center space-y-4 transition-all">
                    <div id="l2-result-emoji" class="text-6xl">🏅</div>
                    <h4 id="l2-result-title" class="text-3xl font-black text-slate-800">ممتاز جدًا يا محقق القوة!</h4>
                    <div class="inline-block bg-indigo-50 border-2 border-indigo-200 px-8 py-3 rounded-2xl">
                        <span class="text-lg font-bold text-slate-600">درجتك النهائية: </span>
                        <span id="l2-score-display" class="text-3xl font-black text-indigo-700">20 / 20</span>
                    </div>
                    <p id="l2-result-message" class="text-lg font-medium text-slate-600 max-w-xl mx-auto"></p>
                    <div class="pt-2 flex flex-wrap justify-center gap-2">
                        <button type="button" onclick="switchLesson('lesson1')" class="btn-bounce bg-blue-600 hover:bg-blue-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                            🦸‍♂️ ١. أبطال القوة
                        </button>
                        <button type="button" onclick="switchLesson('lesson3')" class="btn-bounce bg-teal-600 hover:bg-teal-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                            🚀 ٣. التنبؤ بالحركة
                        </button>
                        <button type="button" onclick="switchLesson('lesson4')" class="btn-bounce bg-amber-500 hover:bg-amber-600 text-slate-950 font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                            🧲 ٤. عجائب القوى
                        </button>
                        <button type="button" onclick="switchLesson('lesson5')" class="btn-bounce bg-purple-600 hover:bg-purple-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                            ⚡ ٥. المغناطيس والكهرباء
                        </button>
                        <button type="button" onclick="switchLesson('lesson6')" class="btn-bounce bg-rose-600 hover:bg-rose-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                            🧭 ٦. أبطال القوة الخفية
                        </button>
                        <button type="button" onclick="switchLesson('lesson7')" class="btn-bounce bg-sky-600 hover:bg-sky-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                            🏠 ٧. المغانط في حياتنا
                        </button>
                        <button type="button" onclick="switchLesson('lesson8')" class="btn-bounce bg-emerald-600 hover:bg-emerald-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                            🦴 ٨. مباحث الفقاريات
                        </button>
                        <button type="button" onclick="switchLesson('lesson9')" class="btn-bounce bg-lime-600 hover:bg-lime-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                            🦋 ٩. دورات الحياة
                        </button>
                        <button type="button" onclick="switchLesson('lesson10')" class="btn-bounce bg-cyan-600 hover:bg-cyan-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-2xl shadow cursor-pointer">
                            🚄 ١٠. القطار المغناطيسي
                        </button>
                    </div>
                </div>
            </section>
        </main>
    </div>

    <!-- ==================== محتوى الدرس الثالث: التنبؤ بالحركة ==================== -->
    <div id="lesson3-view" class="hidden">
        <header class="bg-gradient-to-l from-teal-600 via-cyan-600 to-sky-600 text-white rounded-b-[2.5rem] shadow-xl py-8 px-4 mb-8 relative overflow-hidden">
            <div class="max-w-4xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6 relative z-10">
                <div class="flex items-center gap-4 text-center md:text-right">
                    <div class="w-16 h-16 rounded-2xl bg-white/20 border-2 border-amber-200 flex items-center justify-center text-4xl shadow shrink-0 float-anim">
                        🚀
                    </div>
                    <div>
                        <span class="inline-block bg-amber-300 text-slate-900 text-xs sm:text-sm font-extrabold px-3 py-1 rounded-full mb-2 shadow">
                            مادة العلوم • الصف الثالث الابتدائي • الملف (٣ من ١٠)
                        </span>
                        <h2 class="text-2xl sm:text-3xl md:text-4xl font-black tracking-tight leading-tight">
                            التنبؤ بالحركة: كيف نعرف أين ستذهب الأشياء؟
                        </h2>
                        <p class="text-cyan-50 text-sm sm:text-base font-semibold mt-1">
                            ملخص واختبار تفاعلي لتوقع الحركة والاحتكاك ومقاومة الهواء والطيور والمظلات!
                        </p>
                    </div>
                </div>

                <button
                    id="l3SoundToggleBtn"
                    type="button"
                    onclick="toggleL3Sound()"
                    class="btn-pill px-4 py-2.5 rounded-xl bg-amber-300 hover:bg-amber-200 text-slate-950 font-extrabold text-xs sm:text-sm shadow flex items-center gap-1.5 shrink-0 cursor-pointer"
                >
                    <span id="l3SoundIcon">👏</span>
                    <span id="l3SoundLabel">الصوت والتصفيق: مفعل</span>
                </button>
            </div>

            <div class="max-w-4xl mx-auto mt-5 pt-4 border-t border-white/20 flex flex-wrap items-center justify-between gap-3 relative z-10">
                <span class="text-sm font-bold text-cyan-50">انتقل إلى أي ملف آخر بضغطة زر:</span>
                <div class="flex flex-wrap gap-2">
                    <button type="button" onclick="switchLesson('lesson1')" class="btn-bounce bg-white hover:bg-blue-50 text-blue-800 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦸‍♂️ ١. أبطال القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson2')" class="btn-bounce bg-amber-300 hover:bg-amber-200 text-slate-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🔍 ٢. محققو القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson4')" class="btn-bounce bg-yellow-300 hover:bg-yellow-200 text-slate-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧲 ٤. عجائب القوى ⬅️
                    </button>
                    <button type="button" onclick="switchLesson('lesson5')" class="btn-bounce bg-purple-200 hover:bg-white text-purple-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        ⚡ ٥. المغناطيس والكهرباء
                    </button>
                    <button type="button" onclick="switchLesson('lesson6')" class="btn-bounce bg-rose-200 hover:bg-white text-rose-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧭 ٦. أبطال القوة الخفية
                    </button>
                    <button type="button" onclick="switchLesson('lesson7')" class="btn-bounce bg-sky-200 hover:bg-white text-sky-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🏠 ٧. المغانط في حياتنا
                    </button>
                    <button type="button" onclick="switchLesson('lesson8')" class="btn-bounce bg-emerald-200 hover:bg-white text-emerald-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦴 ٨. مباحث الفقاريات
                    </button>
                    <button type="button" onclick="switchLesson('lesson9')" class="btn-bounce bg-lime-200 hover:bg-white text-lime-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦋 ٩. دورات الحياة
                    </button>
                    <button type="button" onclick="switchLesson('lesson10')" class="btn-bounce bg-cyan-200 hover:bg-white text-cyan-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚄 ١٠. القطار المغناطيسي
                    </button>
                </div>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 space-y-10">
            <section class="bg-white rounded-3xl p-5 sm:p-7 card-shadow border-2 border-cyan-100">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-8 space-y-3">
                        <span class="inline-block bg-sky-600 text-white text-xs sm:text-sm font-extrabold px-3.5 py-1 rounded-full">
                            مرحباً يا محقق الحركة! 🔍
                        </span>
                        <h3 class="text-2xl sm:text-3xl font-black text-slate-900">
                            كيف نعرف أين ستذهب الأشياء؟
                        </h3>
                        <p class="text-sm sm:text-base text-slate-700 font-semibold leading-relaxed">
                            في هذا الدرس نتعلم كيف نتوقع حركة الأجسام عندما تؤثر فيها قوة، وكيف يؤثر <strong>الاحتكاك</strong> و<strong>مقاومة الهواء</strong> في حركتها، وفق النظام الدقيق الذي أبدعه الله سبحانه وتعالى.
                        </p>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <a href="#l3-summary-section" class="btn-pill bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-sm px-4 py-2.5 rounded-xl shadow">
                                📘 اقرأ الملخص أولاً
                            </a>
                            <a href="#l3-quiz-section" class="btn-pill bg-indigo-600 hover:bg-indigo-700 text-white font-extrabold text-sm px-4 py-2.5 rounded-xl shadow">
                                ✏️ ابدأ الأسئلة مباشرة
                            </a>
                        </div>
                    </div>

                    <div class="lg:col-span-4 flex justify-center">
                        <div class="w-full max-w-[250px] bg-white rounded-2xl p-3 border-2 border-sky-200 shadow-inner">
                            <svg viewBox="0 0 240 160" class="w-full h-auto" role="img" aria-label="رسم توضيحي لكرة تتحرك مع أسهم الاتجاه">
                                <rect x="0" y="0" width="240" height="160" rx="16" fill="#f0f9ff" />
                                <line x1="15" y1="132" x2="225" y2="132" stroke="#94a3b8" stroke-width="4" stroke-linecap="round" />
                                <path d="M 110 42 Q 155 25 195 55" fill="none" stroke="#0284c7" stroke-width="4" stroke-dasharray="6 4" stroke-linecap="round" />
                                <polygon points="198,58 185,57 193,46" fill="#0284c7" />
                                <circle cx="78" cy="102" r="28" fill="#ffffff" stroke="#1e293b" stroke-width="3.5" />
                                <polygon points="78,86 90,95 85,110 71,110 66,95" fill="#1e293b" />
                                <path d="M78 74 L78 86 M106 102 L90 95 M95 125 L85 110 M61 125 L71 110 M50 102 L66 95" stroke="#1e293b" stroke-width="2.5" />
                                <text x="120" y="150" text-anchor="middle" font-size="13" font-weight="bold" fill="#0f172a">القوة والاتجاه يحددان المسار</text>
                            </svg>
                        </div>
                    </div>
                </div>
            </section>

            <section id="l3-summary-section" class="space-y-6">
                <div class="flex items-center gap-2.5">
                    <span class="w-9 h-9 rounded-xl bg-emerald-600 text-white font-black flex items-center justify-center text-lg">1</span>
                    <h3 class="text-xl sm:text-2xl font-black text-slate-900">
                        ملخص الدرس (من معلومات الملف فقط)
                    </h3>
                </div>

                <div class="bg-white rounded-3xl p-5 sm:p-6 card-shadow border-2 border-sky-100 space-y-5">
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <div class="rounded-2xl bg-sky-50 border border-sky-200 p-4 space-y-1.5">
                            <h4 class="font-black text-sky-900 text-base sm:text-lg flex items-center gap-2">
                                <span>🔮</span> ما معنى التنبؤ؟
                            </h4>
                            <p class="text-sm text-slate-700 font-semibold leading-relaxed">
                                توقع ما سيحدث لاحقاً اعتماداً على ما نعرفه ونلاحظه الآن (مثل توقع مكان الكرة بعد ركلها عندما نرى القوة والاتجاه ونعرف نمط الحركة).
                            </p>
                        </div>

                        <div class="rounded-2xl bg-amber-50 border border-amber-200 p-4 space-y-1.5">
                            <h4 class="font-black text-amber-900 text-base sm:text-lg flex items-center gap-2">
                                <span>🧭</span> القوة والاتجاه والسطح والهواء
                            </h4>
                            <ul class="text-sm text-slate-700 font-semibold space-y-1 list-disc pr-4">
                                <li><strong>القوة:</strong> قوة الدفع أو الركل تحدد مدى سرعة الجسم.</li>
                                <li><strong>الاتجاه:</strong> جهة القوة تحدد إلى أين سيذهب الجسم.</li>
                                <li><strong>السطح:</strong> نوع السطح يؤثر في سرعة توقف الجسم.</li>
                                <li><strong>الهواء:</strong> يمكن أن يبطئ أو يساعد الأجسام المتحركة.</li>
                            </ul>
                        </div>
                    </div>

                    <div class="space-y-3">
                        <h4 class="font-black text-slate-900 text-base sm:text-lg">
                            ⚡ ماذا تفعل القوة بالجسم المتحرك؟
                        </h4>
                        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5">
                            <div class="rounded-2xl border-2 border-emerald-200 bg-emerald-50/70 p-3.5 text-center space-y-1.5">
                                <div class="text-2xl">⏩</div>
                                <div class="font-black text-emerald-900">تزيد السرعة (التسارع)</div>
                                <p class="text-xs sm:text-sm text-slate-700 font-semibold">
                                    قوة في نفس اتجاه الحركة تجعل الجسم أسرع.
                                </p>
                            </div>

                            <div class="rounded-2xl border-2 border-amber-200 bg-amber-50/70 p-3.5 text-center space-y-1.5">
                                <div class="text-2xl">⏪</div>
                                <div class="font-black text-amber-900">تقلل السرعة (التباطؤ)</div>
                                <p class="text-xs sm:text-sm text-slate-700 font-semibold">
                                    قوة معاكسة للاتجاه تجعل الجسم يتباطأ تدريجياً.
                                </p>
                            </div>

                            <div class="rounded-2xl border-2 border-rose-200 bg-rose-50/70 p-3.5 text-center space-y-1.5">
                                <div class="text-2xl">🛑</div>
                                <div class="font-black text-rose-900">توقف الجسم (الإيقاف)</div>
                                <p class="text-xs sm:text-sm text-slate-700 font-semibold">
                                    قوة كافية في الاتجاه المعاكس تجعل الجسم يتوقف تماماً.
                                </p>
                            </div>

                            <div class="rounded-2xl border-2 border-indigo-200 bg-indigo-50/70 p-3.5 text-center space-y-1.5">
                                <div class="text-2xl">↪️</div>
                                <div class="font-black text-indigo-900">تغير الاتجاه</div>
                                <p class="text-xs sm:text-sm text-slate-700 font-semibold">
                                    قوة من الجانب تجعل الجسم ينحرف عن مساره الأصلي.
                                </p>
                            </div>
                        </div>
                    </div>

                    <div class="rounded-2xl bg-slate-50 border border-slate-200 p-4">
                        <h4 class="font-black text-slate-900 text-base mb-2.5">🛤️ أنماط الحركة في الملف:</h4>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 text-sm font-semibold text-slate-700">
                            <div class="bg-white p-3 rounded-xl border border-slate-200">
                                <span class="font-black text-sky-700">• خط مستقيم:</span> مثل سيارة اللعبة تسير في ممر مستقيم.
                            </div>
                            <div class="bg-white p-3 rounded-xl border border-slate-200">
                                <span class="font-black text-indigo-700">• منحني:</span> مثل الكرة تتبع مساراً منحنياً في الهواء.
                            </div>
                            <div class="bg-white p-3 rounded-xl border border-slate-200">
                                <span class="font-black text-teal-700">• يميناً ويساراً:</span> مثل الطائرة الورقية.
                            </div>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-3xl p-5 sm:p-6 card-shadow border-2 border-rose-100 space-y-5">
                    <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-slate-100 pb-4">
                        <div class="space-y-1">
                            <h4 class="text-lg sm:text-xl font-black text-slate-900 flex items-center gap-2">
                                <span>🛞</span> القوة الخفية: الاحتكاك
                            </h4>
                            <p class="text-sm text-slate-700 font-semibold">
                                يعارض الحركة بين السطحين ويتأثر بنوع السطح. والاحتكاك <strong>نعمة</strong> وفائدة عظيمة في حياتنا.
                            </p>
                        </div>

                        <div class="w-full md:w-72 shrink-0">
                            <svg viewBox="0 0 280 95" class="w-full h-auto rounded-xl border border-slate-200" role="img" aria-label="مقارنة بين السطح الخشن والسطح الأملس">
                                <rect x="0" y="0" width="140" height="95" fill="#fff1f2" />
                                <rect x="140" y="0" width="140" height="95" fill="#f0fdf4" />
                                <line x1="140" y1="0" x2="140" y2="95" stroke="#94a3b8" stroke-dasharray="4 3" />
                                <path d="M 8 72 L 22 65 L 36 74 L 50 64 L 64 73 L 78 65 L 92 74 L 106 64 L 120 73 L 132 66" fill="none" stroke="#e11d48" stroke-width="3" />
                                <text x="70" y="20" text-anchor="middle" font-size="11" font-weight="bold" fill="#9f1239">سجادة خشنة: احتكاك كبير</text>
                                <text x="70" y="88" text-anchor="middle" font-size="10" font-weight="bold" fill="#be123c">تتوقف أسرع</text>
                                <line x1="150" y1="68" x2="270" y2="68" stroke="#16a34a" stroke-width="3.5" />
                                <text x="210" y="20" text-anchor="middle" font-size="11" font-weight="bold" fill="#166534">أرضية ملساء: احتكاك قليل</text>
                                <text x="210" y="88" text-anchor="middle" font-size="10" font-weight="bold" fill="#15803d">تسير أبعد بكثير</text>
                            </svg>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-3 gap-4 text-sm">
                        <div class="rounded-2xl bg-rose-50/70 border border-rose-200 p-4 space-y-2">
                            <h5 class="font-black text-rose-900">💖 لماذا الاحتكاك نعمة؟</h5>
                            <ul class="list-disc pr-4 space-y-1 text-slate-700 font-semibold">
                                <li>لولا الاحتكاك لَصَعُب علينا المشي وانزلقت أقدامنا باستمرار.</li>
                                <li>الفرامل تعتمد على الاحتكاك بين الإطار والأرض لإيقاف السيارة.</li>
                                <li>إمساك الكتاب، الكوب، والقلم يعتمد على الاحتكاك.</li>
                            </ul>
                        </div>

                        <div class="rounded-2xl bg-sky-50/70 border border-sky-200 p-4 space-y-2">
                            <h5 class="font-black text-sky-900">⬆️ متى نزيد الاحتكاك؟</h5>
                            <ul class="list-disc pr-4 space-y-1 text-slate-700 font-semibold">
                                <li>ثباتاً أثناء المشي والركض.</li>
                                <li>مساعدة السيارة على التوقف بأمان.</li>
                                <li>منع الانزلاق عند تسلق الجبال.</li>
                            </ul>
                        </div>

                        <div class="rounded-2xl bg-emerald-50/70 border border-emerald-200 p-4 space-y-2">
                            <h5 class="font-black text-emerald-900">⬇️ متى نقلل الاحتكاك؟</h5>
                            <ul class="list-disc pr-4 space-y-1 text-slate-700 font-semibold">
                                <li>حركة أسهل وأسرع للعجلات.</li>
                                <li>حماية أجزاء الآلات من التلف.</li>
                                <li>الانزلاق بسرعة على الثلج.</li>
                            </ul>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-3xl p-5 sm:p-6 card-shadow border-2 border-teal-100 space-y-4">
                    <div class="grid grid-cols-1 md:grid-cols-12 gap-4 items-center">
                        <div class="md:col-span-8 space-y-2">
                            <h4 class="text-lg sm:text-xl font-black text-slate-900 flex items-center gap-2">
                                <span>🌬️</span> مقاومة الهواء: المظلات والطيور
                            </h4>
                            <p class="text-sm text-slate-700 font-semibold leading-relaxed">
                                عندما يتحرك جسم خلال الهواء يصطدم بجزيئات الهواء فتؤثر فيه بقوة تسمى <strong>مقاومة الهواء</strong> (وهي نوع من الاحتكاك يحدث بين الجسم والهواء وليس بين سطحين صلبين).
                            </p>
                            <ul class="text-sm text-slate-700 font-semibold space-y-1 list-disc pr-4">
                                <li><strong>الريشة والحجرة:</strong> كلما كانت مساحة الجسم أكبر وكان أخف، أثرت فيه مقاومة الهواء أكثر (الريشة خفيفة ومساحتها كبيرة فتسقط ببطء، والحجرة ثقيلة ومساحتها صغيرة مقارنة بوزنها فتسقط بسرعة).</li>
                                <li><strong>الأجسام الانسيابية والسطح:</strong> الأجسام الانسيابية تقلل مقاومة الهواء وتتحرك أسرع، وكلما كانت المساحة الأمامية أكبر زادت مقاومة الهواء، والسطح الناعم يقلل احتكاك الهواء مقارنة بالسطح الخشن.</li>
                                <li><strong>المظلات:</strong> عندما يفتح القافز المظلة تزداد المساحة فتزداد مقاومة الهواء ويتباطأ السقوط لهبوط ببطء وأمان.</li>
                                <li><strong>الطيور والأوراق:</strong> الورقة الخفيفة العريضة تتأرجح ببطء، والطيور تبسط جناحيها للاستفادة من الهواء والحفاظ على الارتفاع وتضمها وترفرف لدفع الهواء للأسفل والارتفاع والتحرك للأمام (﴿أَلَمْ يَرَوْا إِلَى الطَّيْرِ فَوْقَهُمْ صَافَّاتٍ وَيَقْبِضْنَ﴾).</li>
                            </ul>
                        </div>

                        <div class="md:col-span-4 flex justify-center">
                            <div class="w-full max-w-[230px] bg-sky-50 rounded-2xl p-3 border border-sky-200">
                                <svg viewBox="0 0 220 175" class="w-full h-auto" role="img" aria-label="رسم توضيحي لمظلة مفتوحة وأسهم مقاومة الهواء">
                                    <rect x="0" y="0" width="220" height="175" rx="14" fill="#e0f2fe" />
                                    <path d="M 30 75 Q 110 15 190 75 Z" fill="#2563eb" stroke="#1e3a8a" stroke-width="3" />
                                    <line x1="35" y1="75" x2="110" y2="122" stroke="#1e293b" stroke-width="2" />
                                    <line x1="110" y1="75" x2="110" y2="122" stroke="#1e293b" stroke-width="2" />
                                    <line x1="185" y1="75" x2="110" y2="122" stroke="#1e293b" stroke-width="2" />
                                    <circle cx="110" cy="128" r="7" fill="#f59e0b" />
                                    <line x1="110" y1="135" x2="110" y2="152" stroke="#1e293b" stroke-width="3.5" stroke-linecap="round" />
                                    <path d="M 55 105 L 55 82" stroke="#0d9488" stroke-width="3" stroke-linecap="round" />
                                    <polygon points="55,77 50,85 60,85" fill="#0d9488" />
                                    <path d="M 165 105 L 165 82" stroke="#0d9488" stroke-width="3" stroke-linecap="round" />
                                    <polygon points="165,77 160,85 170,85" fill="#0d9488" />
                                    <text x="110" y="167" text-anchor="middle" font-size="11" font-weight="bold" fill="#0f172a">مساحة أكبر = مقاومة هواء أكبر</text>
                                </svg>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <section id="l3-quiz-section" class="space-y-6">
                <div class="flex flex-wrap items-center justify-between gap-3">
                    <div class="flex items-center gap-2.5">
                        <span class="w-9 h-9 rounded-xl bg-indigo-600 text-white font-black flex items-center justify-center text-lg">2</span>
                        <h3 class="text-xl sm:text-2xl font-black text-slate-900">
                            اختبر نفسك في درس التنبؤ بالحركة!
                        </h3>
                    </div>
                    <span class="text-xs sm:text-sm font-extrabold bg-indigo-100 text-indigo-900 px-3.5 py-1.5 rounded-full">
                        اختر إجاباتك مباشرة ثم اضغط «تصحيح الإجابات» في الأسفل
                    </span>
                </div>

                <div class="bg-white rounded-3xl p-5 sm:p-6 card-shadow border-2 border-sky-100 space-y-5">
                    <div class="flex items-center gap-2 border-b border-slate-100 pb-3">
                        <span class="text-2xl">🧩</span>
                        <h4 class="text-lg sm:text-xl font-black text-sky-900">
                            أولاً: أكمل الفراغ باختيار الكلمة الصحيحة
                        </h4>
                    </div>
                    <div id="l3-blanks-container" class="space-y-5"></div>
                </div>

                <div class="bg-white rounded-3xl p-5 sm:p-6 card-shadow border-2 border-indigo-100 space-y-5">
                    <div class="flex items-center gap-2 border-b border-slate-100 pb-3">
                        <span class="text-2xl">🎯</span>
                        <h4 class="text-lg sm:text-xl font-black text-indigo-900">
                            ثانياً: اختر الإجابة الصحيحة
                        </h4>
                    </div>
                    <div id="l3-mcq-container" class="space-y-5"></div>
                </div>

                <div class="bg-white rounded-3xl p-5 sm:p-6 card-shadow border-2 border-emerald-100 space-y-5">
                    <div class="flex items-center gap-2 border-b border-slate-100 pb-3">
                        <span class="text-2xl">✅</span>
                        <h4 class="text-lg sm:text-xl font-black text-emerald-900">
                            ثالثاً: ضع علامة (صح ✓) أو (خطأ ✗)
                        </h4>
                    </div>
                    <div id="l3-tf-container" class="space-y-4"></div>
                </div>

                <div class="bg-white rounded-3xl p-5 sm:p-6 card-shadow border-2 border-amber-100 space-y-5">
                    <div class="flex items-center gap-2 border-b border-slate-100 pb-3">
                        <span class="text-2xl">🗂️</span>
                        <h4 class="text-lg sm:text-xl font-black text-amber-900">
                            رابعاً: صنّف كل عبارة أو حالة في نوعها الصحيح
                        </h4>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-600 font-bold">
                        اختر الفئة المناسبة لكل بطاقة من الأزرار الموجودة أسفلها.
                    </p>
                    <div id="l3-classify-container" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
                </div>

                <div class="bg-white rounded-3xl p-5 sm:p-6 card-shadow border-2 border-rose-100 space-y-5">
                    <div class="flex items-center gap-2 border-b border-slate-100 pb-3">
                        <span class="text-2xl">🔗</span>
                        <h4 class="text-lg sm:text-xl font-black text-rose-900">
                            خامساً: صل كل عبارة بما يناسبها
                        </h4>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-600 font-bold">
                        اختر عبارة من العمود الأول ثم اضغط على ما يناسبها في العمود الثاني لتصلهما.
                    </p>
                    <div id="l3-match-container" class="space-y-4"></div>
                </div>

                <div class="bg-white rounded-3xl p-6 card-shadow border-2 border-teal-200 text-center space-y-4 bg-gradient-to-b from-white to-sky-50">
                    <div class="flex flex-wrap items-center justify-center gap-3">
                        <button
                            type="button"
                            onclick="gradeL3Quiz()"
                            class="btn-pill px-8 py-4 rounded-2xl bg-gradient-to-r from-emerald-600 to-teal-600 hover:from-emerald-700 hover:to-teal-700 text-white font-black text-lg shadow-lg flex items-center gap-2 cursor-pointer"
                        >
                            <span>🏆</span>
                            <span>تصحيح الإجابات</span>
                        </button>

                        <button
                            type="button"
                            onclick="resetL3Quiz()"
                            class="btn-pill px-5 py-4 rounded-2xl bg-slate-200 hover:bg-slate-300 text-slate-800 font-extrabold text-base flex items-center gap-2 cursor-pointer"
                        >
                            <span>🔄</span>
                            <span>إعادة المحاولة</span>
                        </button>
                    </div>

                    <div id="l3ResultBox" class="hidden max-w-2xl mx-auto rounded-2xl p-5 border-2 transition-all space-y-3">
                        <div id="l3ResultEmoji" class="text-4xl"></div>
                        <div id="l3ResultScore" class="text-xl sm:text-2xl font-black"></div>
                        <p id="l3ResultMessage" class="text-sm sm:text-base font-bold"></p>
                        <div class="pt-2 flex flex-wrap justify-center gap-2">
                            <button type="button" onclick="switchLesson('lesson1')" class="btn-pill bg-blue-600 hover:bg-blue-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-xl shadow cursor-pointer">
                                🦸‍♂️ ١. أبطال القوة
                            </button>
                            <button type="button" onclick="switchLesson('lesson2')" class="btn-pill bg-indigo-600 hover:bg-indigo-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-xl shadow cursor-pointer">
                                🔍 ٢. محققو القوة
                            </button>
                            <button type="button" onclick="switchLesson('lesson4')" class="btn-pill bg-amber-500 hover:bg-amber-600 text-slate-950 font-black text-xs sm:text-sm px-4 py-2.5 rounded-xl shadow cursor-pointer">
                                🧲 ٤. عجائب القوى
                            </button>
                            <button type="button" onclick="switchLesson('lesson5')" class="btn-pill bg-purple-600 hover:bg-purple-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-xl shadow cursor-pointer">
                                ⚡ ٥. المغناطيس والكهرباء
                            </button>
                            <button type="button" onclick="switchLesson('lesson6')" class="btn-pill bg-rose-600 hover:bg-rose-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-xl shadow cursor-pointer">
                                🧭 ٦. أبطال القوة الخفية
                            </button>
                            <button type="button" onclick="switchLesson('lesson7')" class="btn-pill bg-sky-600 hover:bg-sky-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-xl shadow cursor-pointer">
                                🏠 ٧. المغانط في حياتنا
                            </button>
                            <button type="button" onclick="switchLesson('lesson8')" class="btn-pill bg-emerald-600 hover:bg-emerald-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-xl shadow cursor-pointer">
                                🦴 ٨. مباحث الفقاريات
                            </button>
                            <button type="button" onclick="switchLesson('lesson9')" class="btn-pill bg-lime-600 hover:bg-lime-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-xl shadow cursor-pointer">
                                🦋 ٩. دورات الحياة
                            </button>
                            <button type="button" onclick="switchLesson('lesson10')" class="btn-pill bg-cyan-600 hover:bg-cyan-700 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-xl shadow cursor-pointer">
                                🚄 ١٠. القطار المغناطيسي
                            </button>
                        </div>
                    </div>
                </div>
            </section>
        </main>
    </div>

    <!-- ==================== محتوى الدرس الرابع: عجائب القوى ==================== -->
    <div id="lesson4-view" class="hidden">
        <header class="bg-gradient-to-l from-amber-500 via-orange-500 to-rose-500 text-white rounded-b-[2.5rem] shadow-xl py-8 px-4 mb-8 relative overflow-hidden">
            <div class="max-w-4xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6 relative z-10">
                <div class="flex items-center gap-4 text-center md:text-right">
                    <div class="w-16 h-16 rounded-2xl bg-amber-200 border-2 border-white flex items-center justify-center shadow-md shrink-0 float-anim">
                        <svg viewBox="0 0 48 48" class="w-10 h-10" fill="none" aria-hidden="true">
                            <circle cx="21" cy="21" r="11" fill="#E0F2FE" stroke="#0F172A" stroke-width="3.5"/>
                            <path d="M16 17.5C17.5 15.5 20 14.5 22.5 14.8" stroke="#FFFFFF" stroke-width="2.5" stroke-linecap="round"/>
                            <path d="M29.5 29.5L40 40" stroke="#92400E" stroke-width="5.5" stroke-linecap="round"/>
                            <path d="M29.5 29.5L40 40" stroke="#FBBF24" stroke-width="2" stroke-linecap="round"/>
                        </svg>
                    </div>
                    <div>
                        <span class="inline-block bg-yellow-300 text-slate-900 text-xs sm:text-sm font-extrabold px-3.5 py-1 rounded-full mb-2 shadow">
                            مادة العلوم • الصف الثالث الابتدائي • الملف (٤ من ١٠)
                        </span>
                        <h2 class="text-2xl sm:text-3xl md:text-4xl font-black leading-tight">
                            🧲 عجائب القوى: قوى لا نراها... لكننا نرى آثارها!
                        </h2>
                        <p class="text-amber-50 text-sm sm:text-base font-semibold mt-1">
                            رحلة محقق الصف الثالث — تلخيص واختبار تفاعلي للجاذبية والقوة المغناطيسية
                        </p>
                    </div>
                </div>

                <div class="flex flex-wrap items-center justify-center gap-2 shrink-0">
                    <button
                        id="l4ToggleSoundBtn"
                        type="button"
                        onclick="toggleL4Sound()"
                        class="l4-toy-btn px-3.5 py-2.5 rounded-xl bg-emerald-100 hover:bg-emerald-200 text-emerald-950 font-extrabold text-xs sm:text-sm border-2 border-emerald-300 flex items-center gap-1.5 cursor-pointer"
                        title="تشغيل أو كتم الأصوات التشجيعية"
                    >
                        <span id="l4SoundIcon">🔊</span>
                        <span id="l4SoundLabel">الأصوات مفعّلة</span>
                    </button>
                    <a
                        href="#l4-quiz-section"
                        class="l4-toy-btn px-4 py-2.5 rounded-xl bg-yellow-300 hover:bg-yellow-200 text-slate-950 font-black text-xs sm:text-sm border-2 border-yellow-400 shadow"
                    >
                        ابدأ الأسئلة ✍️
                    </a>
                </div>
            </div>

            <div class="max-w-4xl mx-auto mt-5 pt-4 border-t border-white/25 flex flex-wrap items-center justify-between gap-3 relative z-10">
                <span class="text-sm font-bold text-amber-50">التنقل بين الملفات:</span>
                <div class="flex flex-wrap gap-2">
                    <button type="button" onclick="switchLesson('lesson1')" class="btn-bounce bg-white hover:bg-blue-50 text-blue-900 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦸‍♂️ ١. أبطال القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson2')" class="btn-bounce bg-indigo-100 hover:bg-white text-indigo-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🔍 ٢. محققو القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson3')" class="btn-bounce bg-teal-100 hover:bg-white text-teal-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚀 ٣. التنبؤ بالحركة
                    </button>
                    <button type="button" onclick="switchLesson('lesson5')" class="btn-bounce bg-purple-200 hover:bg-white text-purple-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        ⚡ ٥. المغناطيس والكهرباء ⬅️
                    </button>
                    <button type="button" onclick="switchLesson('lesson6')" class="btn-bounce bg-rose-200 hover:bg-white text-rose-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧭 ٦. أبطال القوة الخفية
                    </button>
                    <button type="button" onclick="switchLesson('lesson7')" class="btn-bounce bg-sky-200 hover:bg-white text-sky-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🏠 ٧. المغانط في حياتنا
                    </button>
                    <button type="button" onclick="switchLesson('lesson8')" class="btn-bounce bg-emerald-200 hover:bg-white text-emerald-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦴 ٨. مباحث الفقاريات
                    </button>
                    <button type="button" onclick="switchLesson('lesson9')" class="btn-bounce bg-lime-200 hover:bg-white text-lime-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦋 ٩. دورات الحياة
                    </button>
                    <button type="button" onclick="switchLesson('lesson10')" class="btn-bounce bg-cyan-200 hover:bg-white text-cyan-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚄 ١٠. القطار المغناطيسي
                    </button>
                </div>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 space-y-10">
            <section class="bg-white rounded-3xl p-5 sm:p-7 border-2 border-sky-200 card-shadow">
                <div class="grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
                    <div class="md:col-span-7 space-y-3">
                        <div class="inline-flex items-center gap-2 bg-purple-100 text-purple-900 px-3 py-1 rounded-full text-xs sm:text-sm font-extrabold">
                            <span>🕵️‍♂️</span>
                            <span>مهمة محقق القوى — استعداداً لاختبار الأسبوع القادم</span>
                        </div>
                        <h3 class="text-2xl sm:text-3xl font-black text-slate-900">
                            أهلاً بك يا بطل الصف الثالث!
                        </h3>
                        <p class="text-slate-700 text-base sm:text-lg leading-relaxed font-semibold">
                            في هذا القسم ستجد <span class="text-sky-700 font-extrabold">تلخيصاً مختصراً ووافياً</span> لدرسنا من ملف الدرس مباشرة، ثم <span class="text-amber-700 font-extrabold">أسئلة تفاعلية متنوعة</span> تختار فيها إجابتك بنفسك، ومع كل إجابة صحيحة أو عند التصحيح ستحصل على تشجيع وتصفيق! 👏
                        </p>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <a href="#l4-summary-section" class="l4-toy-btn px-4 py-2 rounded-xl bg-sky-100 hover:bg-sky-200 text-sky-900 font-bold text-sm border border-sky-300">
                                📘 ١. تلخيص الدرس
                            </a>
                            <a href="#l4-fill-blanks-sec" class="l4-toy-btn px-4 py-2 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 font-bold text-sm border border-amber-300">
                                🧩 ٢. الفراغات والاختيارات
                            </a>
                            <a href="#l4-classify-match-sec" class="l4-toy-btn px-4 py-2 rounded-xl bg-emerald-100 hover:bg-emerald-200 text-emerald-900 font-bold text-sm border border-emerald-300">
                                🗂️ ٣. صح وخطأ، التصنيف، والتوصيل
                            </a>
                        </div>
                    </div>

                    <div class="md:col-span-5">
                        <div class="bg-gradient-to-b from-sky-100 to-emerald-50 rounded-2xl p-3 border-2 border-sky-200 float-anim">
                            <svg viewBox="0 0 360 230" class="w-full h-auto rounded-xl" role="img" aria-label="رسم توضيحي للجاذبية والمغناطيسية">
                                <rect x="0" y="0" width="360" height="175" rx="14" fill="#E0F2FE"/>
                                <path d="M0 165 Q90 150 180 165 T360 162 L360 230 L0 230 Z" fill="#86EFAC"/>
                                <rect x="0" y="185" width="360" height="45" fill="#4ADE80"/>

                                <rect x="52" y="95" width="16" height="75" rx="6" fill="#92400E"/>
                                <circle cx="60" cy="72" r="34" fill="#22C55E"/>
                                <circle cx="40" cy="84" r="24" fill="#16A34A"/>
                                <circle cx="80" cy="84" r="24" fill="#16A34A"/>

                                <circle cx="115" cy="118" r="10" fill="#EF4444"/>
                                <path d="M115 108 L115 103" stroke="#78350F" stroke-width="2.5" stroke-linecap="round"/>
                                <path d="M135 102 L135 138" stroke="#F59E0B" stroke-width="3.5" stroke-dasharray="5,4" stroke-linecap="round"/>
                                <path d="M129 132 L135 140 L141 132" stroke="#F59E0B" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/>
                                <text x="145" y="122" font-size="12" font-weight="800" fill="#92400E">جاذبية (للأسفل)</text>

                                <path d="M225 75 L225 105 A25 25 0 0 0 275 105 L275 75" stroke="#EF4444" stroke-width="12" fill="none" stroke-linecap="round"/>
                                <rect x="219" y="68" width="12" height="10" rx="2" fill="#94A3B8"/>
                                <rect x="269" y="68" width="12" height="10" rx="2" fill="#94A3B8"/>

                                <rect x="246" y="135" width="8" height="22" rx="2" fill="#64748B"/>
                                <rect x="242" y="132" width="16" height="5" rx="2" fill="#475569"/>
                                <path d="M250 130 L250 116" stroke="#3B82F6" stroke-width="3" stroke-dasharray="4,3" stroke-linecap="round"/>
                                <path d="M245 121 L250 115 L255 121" stroke="#3B82F6" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" fill="none"/>
                                <text x="206" y="176" font-size="12" font-weight="800" fill="#1E3A8A">مغناطيسية (عن بعد)</text>

                                <rect x="55" y="196" width="250" height="24" rx="12" fill="#FFFFFF" stroke="#16A34A" stroke-width="2"/>
                                <text x="180" y="212" text-anchor="middle" font-size="11.5" font-weight="800" fill="#14532D">
                                    قوتان لا نراهما... لكننا نرى أثرهما!
                                </text>
                            </svg>
                        </div>
                    </div>
                </div>
            </section>

            <section id="l4-summary-section" class="space-y-5">
                <div class="flex items-center gap-3">
                    <span class="w-10 h-10 rounded-2xl bg-sky-500 text-white font-black flex items-center justify-center text-lg shadow-sm">١</span>
                    <div>
                        <h3 class="text-2xl font-black text-slate-900">تلخيص الدرس (من ملف الدرس فقط)</h3>
                        <p class="text-sm text-slate-600 font-semibold">خلاصة مرتبة وواضحة لكل ما ورد في شرائح الدرس</p>
                    </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                    <article class="bg-white rounded-3xl p-5 border-2 border-amber-200 card-shadow space-y-3">
                        <div class="flex items-center justify-between">
                            <h4 class="text-xl font-black text-amber-900 flex items-center gap-2">
                                <span>🍎</span>
                                <span>الجاذبية وما تفعله</span>
                            </h4>
                            <span class="text-xs font-extrabold bg-amber-100 text-amber-800 px-2.5 py-1 rounded-full">قوة لا نراها</span>
                        </div>
                        <p class="text-slate-700 font-semibold leading-relaxed">
                            <strong>الجاذبية:</strong> قوة جذب بين الأجسام. الأرض تجذبنا وتجذب كل الأجسام نحو مركزها (إلى الأسفل). نرى أثرها ولا نراها بأعيننا.
                        </p>
                        <div class="bg-amber-50 rounded-2xl p-3.5 border border-amber-200">
                            <p class="font-extrabold text-amber-950 text-sm mb-2">أمثلة على الجاذبية في يومنا:</p>
                            <ul class="space-y-1.5 text-sm font-bold text-slate-700 list-disc list-inside">
                                <li>سقوط القلم أو الكرة أو ثمار الشجرة إلى الأسفل.</li>
                                <li>انسياب الماء وسكبه دائماً إلى الأسفل.</li>
                                <li>بقاؤنا ثابتين على الأرض أثناء الوقوف والمشي والصلاة والجلوس على الكرسي.</li>
                                <li>العودة إلى الأرض بعد القفز إلى أعلى لأن الجاذبية تسحبنا للأسفل.</li>
                                <li>النزول بسرعة على الزلاجة لأن الجاذبية تسحبنا للأسفل.</li>
                            </ul>
                        </div>
                    </article>

                    <article class="bg-white rounded-3xl p-5 border-2 border-sky-200 card-shadow space-y-3">
                        <div class="flex items-center justify-between">
                            <h4 class="text-xl font-black text-sky-900 flex items-center gap-2">
                                <span>⚖️</span>
                                <span>عوامل الجاذبية والكتلة والوزن</span>
                            </h4>
                            <span class="text-xs font-extrabold bg-sky-100 text-sky-800 px-2.5 py-1 rounded-full">عاملان مهمان</span>
                        </div>
                        <div class="space-y-2 text-sm sm:text-base font-semibold text-slate-700">
                            <p>
                                <strong>١. الكتلة:</strong> كلما زادت كتلة الجسم زادت قوة جذبه (جسم ثقيل ← جذب أقوى، جسم خفيف ← جذب أضعف).
                            </p>
                            <p>
                                <strong>٢. المسافة:</strong> كلما اقترب جسمان من بعضهما زادت قوة الجذب بينهما (مسافة أقل ← جذب أقوى، مسافة أكبر ← جذب أضعف).
                            </p>
                            <p class="bg-sky-50 text-sky-950 font-extrabold px-3 py-2 rounded-xl border border-sky-200 text-center text-sm">
                                تذكر: كتلة أكبر + مسافة أقرب = جذب أقوى!
                            </p>
                        </div>
                        <div class="bg-slate-50 rounded-2xl p-3.5 border border-slate-200 text-sm space-y-1.5 font-bold text-slate-700">
                            <p class="text-slate-900 font-black">الفرق بين الكتلة والوزن (كما ورد في الدرس):</p>
                            <p>• <strong>الكتلة:</strong> مقدار المادة في جسمك، ولا تتغير بتغير المكان (كتلتك على الأرض = كتلتك على القمر).</p>
                            <p>• <strong>الوزن:</strong> قوة جذب الجاذبية لجسمك، ويمكن أن يتغير من مكان إلى آخر؛ فوزنك على القمر أقل من وزنك على الأرض لأن جاذبية القمر أضعف.</p>
                        </div>
                    </article>

                    <article class="bg-white rounded-3xl p-5 border-2 border-purple-200 card-shadow space-y-3">
                        <div class="flex items-center justify-between">
                            <h4 class="text-xl font-black text-purple-900 flex items-center gap-2">
                                <span>🧲</span>
                                <span>القوة المغناطيسية وما تجذبه</span>
                            </h4>
                            <span class="text-xs font-extrabold bg-purple-100 text-purple-800 px-2.5 py-1 rounded-full">تؤثر دون تلامس</span>
                        </div>
                        <p class="text-slate-700 font-semibold leading-relaxed text-sm sm:text-base">
                            <strong>القوة المغناطيسية:</strong> قوة خفية لا نراها، تجذب الحديد وبعض المواد المغناطيسية الأخرى دون أن تلمسها مباشرة. والمغناطيس لا يجذب كل المعادن ولا يجذب كل الأشياء.
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-sm font-bold">
                            <div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-3">
                                <p class="text-emerald-900 font-black mb-1">✅ يجذبه المغناطيس:</p>
                                <ul class="text-emerald-800 space-y-1 list-disc list-inside">
                                    <li>المسمار الحديدي</li>
                                    <li>المشبك الحديدي</li>
                                    <li>بعض المفاتيح المعدنية</li>
                                    <li>بعض الأدوات المعدنية</li>
                                </ul>
                            </div>
                            <div class="bg-rose-50 border border-rose-200 rounded-2xl p-3">
                                <p class="text-rose-900 font-black mb-1">❌ لا يجذبه المغناطيس:</p>
                                <ul class="text-rose-800 space-y-1 list-disc list-inside">
                                    <li>القلم الرصاص (خشب)</li>
                                    <li>الممحاة (مطاط)</li>
                                    <li>الورق</li>
                                    <li>البلاستيك والزجاج</li>
                                </ul>
                            </div>
                        </div>
                    </article>

                    <article class="bg-white rounded-3xl p-5 border-2 border-emerald-200 card-shadow space-y-3">
                        <div class="flex items-center justify-between">
                            <h4 class="text-xl font-black text-emerald-900 flex items-center gap-2">
                                <span>🌟</span>
                                <span>مقارنة القوتين وتطبيقات المغناطيس</span>
                            </h4>
                            <span class="text-xs font-extrabold bg-emerald-100 text-emerald-800 px-2.5 py-1 rounded-full">قوى عن بعد</span>
                        </div>
                        <div class="text-sm font-semibold text-slate-700 space-y-2">
                            <p class="bg-emerald-50 p-3 rounded-2xl border border-emerald-200">
                                <strong class="text-emerald-950">ما يجمع الجاذبية والمغناطيسية:</strong> كلتاهما قوة لا نراها لكن نرى أثرها، وكلتاهما تؤثر عن بعد دون تلامس مباشر.
                            </p>
                            <p>
                                • <strong>الجاذبية:</strong> تؤثر في كل الأجسام عن بعد وتسحبها دائماً نحو الأرض إلى الأسفل.
                            </p>
                            <p>
                                • <strong>المغناطيسية:</strong> تؤثر في بعض المواد (مثل الحديد) عن بعد وتسحبها نحو المغناطيس في أي اتجاه.
                            </p>
                            <p class="pt-1">
                                <strong class="text-slate-900">استخدامات المغناطيس في حياتنا:</strong> مغناطيسات الثلاجة لتعليق الرسومات والملاحظات، وبعض أبواب الخزائن، وكثير من الحقائب ذات الزر المغناطيسي، وكثير من الأجهزة الكهربائية.
                            </p>
                        </div>
                    </article>
                </div>
            </section>

            <section id="l4-quiz-section" class="space-y-8">
                <div class="flex flex-wrap items-center justify-between gap-3">
                    <div class="flex items-center gap-3">
                        <span class="w-10 h-10 rounded-2xl bg-amber-400 text-slate-900 font-black flex items-center justify-center text-lg shadow-sm">٢</span>
                        <div>
                            <h3 class="text-2xl font-black text-slate-900">بنك الأسئلة التفاعلي — عجائب القوى</h3>
                            <p class="text-sm text-slate-600 font-semibold">اختر إجابتك مباشرة على كل سؤال، ثم اضغط "تصحيح الإجابات" في الأسفل</p>
                        </div>
                    </div>
                    <div id="l4LiveProgressBadge" class="bg-white border-2 border-sky-200 px-4 py-2 rounded-2xl text-sm font-extrabold text-sky-900 shadow-sm">
                        تمت الإجابة عن: <span id="l4AnsweredCount">0</span> / <span id="l4TotalQuestionsCount">15</span>
                    </div>
                </div>

                <div id="l4-fill-blanks-sec" class="bg-white rounded-3xl p-5 sm:p-6 border-2 border-amber-200 card-shadow space-y-5">
                    <div class="flex items-center gap-2 border-b border-amber-100 pb-3">
                        <span class="text-2xl">🧩</span>
                        <h4 class="text-xl font-black text-amber-950">أولاً: أكمل الفراغ باختيار الإجابة الصحيحة</h4>
                    </div>
                    <div id="l4FillBlanksContainer" class="space-y-4"></div>
                </div>

                <div id="l4-mcq-sec" class="bg-white rounded-3xl p-5 sm:p-6 border-2 border-sky-200 card-shadow space-y-5">
                    <div class="flex items-center gap-2 border-b border-sky-100 pb-3">
                        <span class="text-2xl">🎯</span>
                        <h4 class="text-xl font-black text-sky-950">ثانياً: اختر الإجابة الصحيحة</h4>
                    </div>
                    <div id="l4McqContainer" class="space-y-4"></div>
                </div>

                <div id="l4-tf-sec" class="bg-white rounded-3xl p-5 sm:p-6 border-2 border-purple-200 card-shadow space-y-5">
                    <div class="flex items-center gap-2 border-b border-purple-100 pb-3">
                        <span class="text-2xl">✔️✖️</span>
                        <h4 class="text-xl font-black text-purple-950">ثالثاً: ضع علامة (صح) أو (خطأ)</h4>
                    </div>
                    <div id="l4TfContainer" class="space-y-3"></div>
                </div>

                <div id="l4-classify-match-sec" class="bg-white rounded-3xl p-5 sm:p-6 border-2 border-emerald-200 card-shadow space-y-5">
                    <div class="flex items-center gap-2 border-b border-emerald-100 pb-3">
                        <span class="text-2xl">🗂️</span>
                        <h4 class="text-xl font-black text-emerald-950">رابعاً: صنّف كل عنصر في مجموعته الصحيحة</h4>
                    </div>
                    <p class="text-sm font-bold text-slate-600">
                        اضغط على كل بطاقة لتختار تصنيفها الصحيح من الأزرار الموجودة أسفلها:
                    </p>
                    <div id="l4ClassifyContainer" class="grid grid-cols-1 sm:grid-cols-2 gap-4"></div>
                </div>

                <div class="bg-white rounded-3xl p-5 sm:p-6 border-2 border-rose-200 card-shadow space-y-5">
                    <div class="flex items-center gap-2 border-b border-rose-100 pb-3">
                        <span class="text-2xl">🔗</span>
                        <h4 class="text-xl font-black text-rose-950">خامساً: صل كل عبارة من العمود (أ) بما يناسبها من العمود (ب)</h4>
                    </div>
                    <p class="text-sm font-bold text-slate-600">
                        اختر عبارة من العمود (أ) أولاً، ثم اضغط على العبارة المناسبة لها في العمود (ب) لتوصيلهما:
                    </p>
                    <div id="l4MatchContainer" class="grid grid-cols-1 md:grid-cols-2 gap-5">
                        <div class="space-y-3">
                            <div class="text-center font-black text-rose-900 bg-rose-50 py-2 rounded-xl border border-rose-200">
                                العمود (أ)
                            </div>
                            <div id="l4MatchColA" class="space-y-2.5"></div>
                        </div>
                        <div class="space-y-3">
                            <div class="text-center font-black text-sky-900 bg-sky-50 py-2 rounded-xl border border-sky-200">
                                العمود (ب)
                            </div>
                            <div id="l4MatchColB" class="space-y-2.5"></div>
                        </div>
                    </div>
                    <div id="l4MatchPairsSummary" class="flex flex-wrap gap-2 pt-1"></div>
                </div>

                <div class="bg-gradient-to-l from-amber-100 via-sky-100 to-emerald-100 rounded-3xl p-6 border-2 border-sky-300 card-shadow text-center space-y-4">
                    <div class="flex flex-wrap items-center justify-center gap-4">
                        <button
                            id="l4GradeBtn"
                            type="button"
                            onclick="gradeL4Quiz()"
                            class="l4-toy-btn px-8 py-4 rounded-2xl bg-emerald-500 hover:bg-emerald-600 text-white font-black text-lg sm:text-xl border-b-4 border-emerald-700 shadow-md flex items-center gap-2 cursor-pointer"
                        >
                            <span>🏆</span>
                            <span>تصحيح الإجابات</span>
                        </button>

                        <button
                            id="l4ResetBtn"
                            type="button"
                            onclick="resetL4Quiz()"
                            class="l4-toy-btn px-6 py-4 rounded-2xl bg-white hover:bg-slate-50 text-slate-800 font-extrabold text-base sm:text-lg border-2 border-slate-300 flex items-center gap-2 cursor-pointer"
                        >
                            <span>🔄</span>
                            <span>إعادة المحاولة</span>
                        </button>
                    </div>

                    <div id="l4ResultBanner" class="hidden l4-pop-in max-w-2xl mx-auto bg-white rounded-2xl p-5 border-2 border-amber-300 shadow-sm space-y-2">
                        <div id="l4ResultEmoji" class="text-4xl">🎉👏🌟</div>
                        <h4 id="l4ResultTitle" class="text-2xl font-black text-slate-900"></h4>
                        <p id="l4ResultMessage" class="text-base font-bold text-slate-700"></p>
                        <div class="pt-2 flex flex-wrap justify-center gap-2">
                            <button
                                type="button"
                                onclick="playL4Applause()"
                                class="l4-toy-btn inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 font-extrabold text-sm border border-amber-300 cursor-pointer"
                            >
                                <span>👏</span>
                                <span>اسمع التصفيق التشجيعي مرة أخرى</span>
                            </button>
                            <button type="button" onclick="switchLesson('lesson1')" class="btn-bounce bg-blue-600 hover:bg-blue-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🦸‍♂️ ١. أبطال القوة
                            </button>
                            <button type="button" onclick="switchLesson('lesson2')" class="btn-bounce bg-indigo-600 hover:bg-indigo-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🔍 ٢. محققو القوة
                            </button>
                            <button type="button" onclick="switchLesson('lesson3')" class="btn-bounce bg-teal-600 hover:bg-teal-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🚀 ٣. التنبؤ بالحركة
                            </button>
                            <button type="button" onclick="switchLesson('lesson5')" class="btn-bounce bg-purple-600 hover:bg-purple-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                ⚡ ٥. المغناطيس والكهرباء
                            </button>
                            <button type="button" onclick="switchLesson('lesson6')" class="btn-bounce bg-rose-600 hover:bg-rose-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🧭 ٦. أبطال القوة الخفية
                            </button>
                            <button type="button" onclick="switchLesson('lesson7')" class="btn-bounce bg-sky-600 hover:bg-sky-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🏠 ٧. المغانط في حياتنا
                            </button>
                            <button type="button" onclick="switchLesson('lesson8')" class="btn-bounce bg-emerald-600 hover:bg-emerald-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🦴 ٨. مباحث الفقاريات
                            </button>
                            <button type="button" onclick="switchLesson('lesson9')" class="btn-bounce bg-lime-600 hover:bg-lime-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🦋 ٩. دورات الحياة
                            </button>
                            <button type="button" onclick="switchLesson('lesson10')" class="btn-bounce bg-cyan-600 hover:bg-cyan-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🚄 ١٠. القطار المغناطيسي
                            </button>
                        </div>
                    </div>
                </div>
            </section>
        </main>
    </div>

    <!-- ==================== محتوى الملف الخامس: مغامرة المغناطيس والكهرباء ==================== -->
    <div id="lesson5-view" class="hidden">
        <header class="bg-gradient-to-l from-purple-700 via-indigo-700 to-blue-700 text-white rounded-b-[2.5rem] shadow-xl py-8 px-4 mb-8 relative overflow-hidden">
            <div class="max-w-5xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6 relative z-10">
                <div class="flex items-center gap-4 text-center md:text-right">
                    <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-red-500 via-amber-400 to-blue-500 border-2 border-white flex items-center justify-center text-white shadow-md float-anim shrink-0">
                        <svg class="w-9 h-9" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                            <path d="M6 3v7a6 6 0 0 0 12 0V3" stroke-linecap="round" />
                            <path d="M6 7h4M14 7h4" stroke-linecap="round" />
                            <path d="M13 15l-2 4h3l-1 3" stroke="#fef08a" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" />
                        </svg>
                    </div>
                    <div>
                        <span class="inline-block bg-amber-300 text-slate-950 text-xs sm:text-sm font-extrabold px-3.5 py-1 rounded-full mb-2 shadow">
                            مادة العلوم • الصف الثالث الابتدائي • الملف (٥ من ١٠)
                        </span>
                        <h2 class="text-2xl sm:text-3xl md:text-4xl font-black leading-tight">
                            ⚡ مغامرة المغناطيس والكهرباء
                        </h2>
                        <p class="text-indigo-100 text-sm sm:text-base font-semibold mt-1">
                            التفاعلات المغناطيسية • الكهرباء والمغناطيسية — تلخيص الدرسين وبنك الأسئلة التفاعلي
                        </p>
                    </div>
                </div>

                <div class="flex flex-wrap items-center justify-center gap-2 shrink-0">
                    <button id="l5SoundToggleBtn" type="button" onclick="toggleL5Sound()" class="btn-bounce px-3.5 py-2.5 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-950 font-extrabold text-xs sm:text-sm border-2 border-amber-300 flex items-center gap-1.5 cursor-pointer">
                        <span id="l5SoundIcon">🔊</span>
                        <span id="l5SoundLabel">الأصوات مفعلة</span>
                    </button>
                    <a href="#l5-quiz-section" class="btn-bounce px-4 py-2.5 rounded-xl bg-emerald-400 hover:bg-emerald-300 text-slate-950 font-black text-xs sm:text-sm shadow cursor-pointer">
                        اذهب للأسئلة ⭐
                    </a>
                </div>
            </div>

            <div class="max-w-5xl mx-auto mt-5 pt-4 border-t border-white/25 flex flex-wrap items-center justify-between gap-3 relative z-10">
                <span class="text-sm font-bold text-indigo-100">التنقل بين الملفات:</span>
                <div class="flex flex-wrap gap-2">
                    <button type="button" onclick="switchLesson('lesson1')" class="btn-bounce bg-white hover:bg-blue-50 text-blue-900 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦸‍♂️ ١. أبطال القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson2')" class="btn-bounce bg-indigo-100 hover:bg-white text-indigo-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🔍 ٢. محققو القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson3')" class="btn-bounce bg-teal-100 hover:bg-white text-teal-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚀 ٣. التنبؤ بالحركة
                    </button>
                    <button type="button" onclick="switchLesson('lesson4')" class="btn-bounce bg-amber-200 hover:bg-white text-amber-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧲 ٤. عجائب القوى
                    </button>
                    <button type="button" onclick="switchLesson('lesson6')" class="btn-bounce bg-rose-200 hover:bg-white text-rose-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧭 ٦. أبطال القوة الخفية ⬅️
                    </button>
                    <button type="button" onclick="switchLesson('lesson7')" class="btn-bounce bg-sky-200 hover:bg-white text-sky-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🏠 ٧. المغانط في حياتنا
                    </button>
                    <button type="button" onclick="switchLesson('lesson8')" class="btn-bounce bg-emerald-200 hover:bg-white text-emerald-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦴 ٨. مباحث الفقاريات
                    </button>
                    <button type="button" onclick="switchLesson('lesson9')" class="btn-bounce bg-lime-200 hover:bg-white text-lime-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦋 ٩. دورات الحياة
                    </button>
                    <button type="button" onclick="switchLesson('lesson10')" class="btn-bounce bg-cyan-200 hover:bg-white text-cyan-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚄 ١٠. القطار المغناطيسي
                    </button>
                </div>
            </div>
        </header>

        <main class="max-w-5xl mx-auto px-4 space-y-8">
            <section class="l5-card p-5 sm:p-7 bg-gradient-to-bl from-sky-50 via-white to-indigo-50 border-sky-200">
                <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-5">
                    <div class="space-y-2">
                        <span class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-indigo-100 text-indigo-900 text-xs sm:text-sm font-extrabold">
                            <span>🌟</span>
                            <span>أهلاً بك يا بطل العلوم (فرقان وفاطمة يرحبان بك!)</span>
                        </span>
                        <h3 class="text-2xl sm:text-3xl font-black text-slate-900">
                            تلخيص الدرسين + بنك الأسئلة التفاعلي
                        </h3>
                        <p class="text-sm sm:text-base text-slate-700 font-semibold leading-relaxed">
                            اقرأ ملخص كل درس في صفحته الخاصة، ثم أجب عن الأسئلة مباشرة واضغط على زر <strong>«تصحيح الإجابات»</strong> في النهاية لتعرف نتيجتك وتسمع التصفيق التشجيعي!
                        </p>
                    </div>

                    <div class="flex flex-col sm:flex-row lg:flex-col gap-2.5 shrink-0">
                        <button type="button" id="l5TabLesson1" onclick="switchL5LessonPage(1)" class="btn-bounce px-5 py-3 rounded-2xl font-black text-sm sm:text-base flex items-center justify-center gap-2 cursor-pointer bg-gradient-to-l from-blue-600 to-indigo-600 text-white shadow-md">
                            <span>📘</span>
                            <span>صفحة الدرس الأول: التفاعلات المغناطيسية</span>
                        </button>
                        <button type="button" id="l5TabLesson2" onclick="switchL5LessonPage(2)" class="btn-bounce px-5 py-3 rounded-2xl font-black text-sm sm:text-base flex items-center justify-center gap-2 cursor-pointer bg-white text-indigo-900 border-2 border-indigo-200 hover:bg-indigo-50">
                            <span>⚡</span>
                            <span>صفحة الدرس الثاني: الكهرباء والمغناطيسية</span>
                        </button>
                    </div>
                </div>
            </section>

            <!-- صفحة تلخيص الدرس الأول في المغامرة: التفاعلات المغناطيسية -->
            <section id="l5LessonPage1" class="l5-card p-5 sm:p-7 border-blue-300 space-y-6 l4-pop-in">
                <div class="flex flex-wrap items-center justify-between gap-3 pb-4 border-b-2 border-blue-100">
                    <div class="flex items-center gap-3">
                        <div class="w-12 h-12 rounded-2xl bg-blue-600 text-white font-black text-xl flex items-center justify-center shadow">
                            ١
                        </div>
                        <div>
                            <span class="text-xs font-extrabold px-2.5 py-0.5 rounded-full bg-blue-100 text-blue-800">
                                صفحة الملخص الأولى (١ من ٢)
                            </span>
                            <h3 class="text-xl sm:text-2xl font-black text-blue-950 mt-1">
                                الدرس الأول: التفاعلات المغناطيسية - أسرار الجذب والتنافر
                            </h3>
                        </div>
                    </div>

                    <button type="button" onclick="switchL5LessonPage(2)" class="btn-bounce px-4 py-2.5 rounded-xl bg-amber-400 hover:bg-amber-500 text-slate-950 font-black text-xs sm:text-sm shadow cursor-pointer flex items-center gap-1.5">
                        <span>انتقل إلى صفحة الدرس الثاني</span>
                        <span>⬅️</span>
                    </button>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <div class="p-4 rounded-2xl bg-blue-50/70 border-2 border-blue-200 flex gap-3.5 items-start">
                        <div class="w-16 h-16 rounded-2xl bg-white border-2 border-blue-200 flex items-center justify-center shrink-0">
                            <svg class="w-12 h-12" viewBox="0 0 64 64" fill="none">
                                <path d="M16 14v22a16 16 0 0 0 32 0V14" stroke="#2563eb" stroke-width="9" stroke-linecap="round"/>
                                <path d="M16 14v10M48 14v10" stroke="#ef4444" stroke-width="9" stroke-linecap="round"/>
                                <circle cx="32" cy="54" r="3" fill="#f59e0b"/>
                                <path d="M24 54h16" stroke="#f59e0b" stroke-width="2" stroke-dasharray="3 3"/>
                            </svg>
                        </div>
                        <div class="space-y-1">
                            <h4 class="font-black text-blue-950 text-base sm:text-lg">المغناطيس وأشكاله وقوته 🧲</h4>
                            <p class="text-sm text-slate-700 font-semibold leading-relaxed">
                                <strong>المغناطيس</strong> جسم يجذب المواد المغناطيسية بقوة خفية تعمل عن بُعد، وله أشكال متعددة منها: <strong>حذوة الفرس، القضيب المغناطيسي، والحلقي</strong>. وتكون قوة المغناطيس أقوى ما يمكن عند <strong>القطبين</strong> وأضعف في المنتصف.
                            </p>
                        </div>
                    </div>

                    <div class="p-4 rounded-2xl bg-purple-50/70 border-2 border-purple-200 flex gap-3.5 items-start">
                        <div class="w-16 h-16 rounded-2xl bg-white border-2 border-purple-200 flex items-center justify-center shrink-0">
                            <svg class="w-12 h-12" viewBox="0 0 64 64" fill="none">
                                <rect x="8" y="16" width="22" height="10" rx="3" fill="#ef4444"/>
                                <rect x="30" y="16" width="22" height="10" rx="3" fill="#2563eb"/>
                                <circle cx="32" cy="44" r="11" stroke="#ec4899" stroke-width="6"/>
                                <circle cx="32" cy="44" r="5" fill="#fef9c3"/>
                            </svg>
                        </div>
                        <div class="space-y-1">
                            <h4 class="font-black text-indigo-950 text-base sm:text-lg">الأقطاب وقانون التجاذب والتنافر</h4>
                            <p class="text-sm text-slate-700 font-semibold leading-relaxed">
                                لكل مغناطيس قطبان: <strong>شمالي (N)</strong> أحمر عادة، و<strong>جنوبي (S)</strong> أزرق عادة.<br/>
                                القاعدة: <strong>القطبان المختلفان (N و S) يتجاذبان</strong>، و<strong>القطبان المتطابقان (N مع N أو S مع S) يتنافران</strong>.
                            </p>
                        </div>
                    </div>

                    <div class="p-4 rounded-2xl bg-emerald-50/70 border-2 border-emerald-200 flex gap-3.5 items-start">
                        <div class="w-16 h-16 rounded-2xl bg-white border-2 border-emerald-200 flex items-center justify-center shrink-0">
                            <svg class="w-12 h-12" viewBox="0 0 64 64" fill="none">
                                <path d="M18 46L44 20" stroke="#475569" stroke-width="5" stroke-linecap="round"/>
                                <path d="M40 16l8 8" stroke="#334155" stroke-width="5" stroke-linecap="round"/>
                                <circle cx="48" cy="46" r="10" fill="#dcfce7" stroke="#16a34a" stroke-width="2.5"/>
                                <path d="M44 46l3 3 5-6" stroke="#16a34a" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
                            </svg>
                        </div>
                        <div class="space-y-1">
                            <h4 class="font-black text-emerald-900 text-base sm:text-lg">المواد المغناطيسية وغير المغناطيسية</h4>
                            <p class="text-sm text-slate-700 font-semibold leading-relaxed">
                                <strong>المواد المغناطيسية</strong> يجذبها المغناطيس بقوة لاحتوائها على معادن خاصة هي الأصدقاء الثلاثة: <strong>الحديد، النيكل، الكوبالت</strong> (مثل مشابك الورق، المسامير، المفاتيح المعدنية).<br/>
                                <strong>المواد غير المغناطيسية</strong> لا يجذبها المغناطيس أبداً مثل: <strong>الخشب، البلاستيك، النحاس، الألمنيوم</strong>.
                            </p>
                        </div>
                    </div>

                    <div class="p-4 rounded-2xl bg-amber-50/80 border-2 border-amber-200 flex gap-3.5 items-start">
                        <div class="w-16 h-16 rounded-2xl bg-white border-2 border-amber-200 flex items-center justify-center shrink-0">
                            <svg class="w-12 h-12" viewBox="0 0 64 64" fill="none">
                                <circle cx="32" cy="32" r="22" fill="#fef3c7" stroke="#d97706" stroke-width="4"/>
                                <polygon points="32,14 37,32 32,29 27,32" fill="#ef4444"/>
                                <polygon points="32,50 37,32 32,35 27,32" fill="#64748b"/>
                                <circle cx="32" cy="32" r="3" fill="#1e293b"/>
                            </svg>
                        </div>
                        <div class="space-y-1">
                            <h4 class="font-black text-amber-950 text-base sm:text-lg">المسافة، الأرض العملاقة، والبوصلة 🧭</h4>
                            <p class="text-sm text-slate-700 font-semibold leading-relaxed">
                                كلما زادت المسافة عن المغناطيس <strong>ضعفت القوة المغناطيسية</strong>. <strong>الأرض</strong> مغناطيس ضخم يحمينا من الإشعاعات الضارة، وتتكوّن <strong>البوصلة</strong> من إبرة مغناطيسية تتجه دائماً نحو <strong>القطب الشمالي للأرض</strong> لتساعدنا في تحديد <strong>اتجاه القبلة</strong> للصلاة، وقد طور الملاح المسلم <strong>أحمد بن ماجد</strong> البوصلة البحرية قديماً.
                            </p>
                        </div>
                    </div>

                    <div class="p-4 rounded-2xl bg-sky-50/80 border-2 border-sky-200 flex gap-3.5 items-start md:col-span-2">
                        <div class="w-16 h-16 rounded-2xl bg-white border-2 border-sky-200 flex items-center justify-center shrink-0">
                            <svg class="w-12 h-12" viewBox="0 0 64 64" fill="none">
                                <path d="M32 10l18 7v14c0 12-7.5 19.5-18 23-10.5-3.5-18-11-18-23V17l18-7z" fill="#e0f2fe" stroke="#0284c7" stroke-width="3.5" stroke-linejoin="round"/>
                                <path d="M25 32l5 5 9-10" stroke="#0284c7" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"/>
                            </svg>
                        </div>
                        <div class="space-y-1">
                            <h4 class="font-black text-sky-950 text-base sm:text-lg">قواعد الحفاظ على المغانط والأجهزة</h4>
                            <p class="text-sm text-slate-700 font-semibold leading-relaxed">
                                نتجنب <strong>السقوط والطرق بقوة</strong> لأنها تضعف المغناطيس وتفقده خاصيته، ونتجنب <strong>النار والحرارة الشديدة</strong> لأنها تفقده قوته تماماً، ونبعد المغناطيس عن <strong>الهواتف أو التلفاز أو البطاقات الذكية</strong> كي لا تتلفها.
                            </p>
                        </div>
                    </div>
                </div>

                <div class="pt-2 flex flex-wrap items-center justify-between gap-3">
                    <span class="text-xs sm:text-sm font-bold text-slate-600">
                        💡 هل أنهيت قراءة الدرس الأول؟ انتقل للصفحة الثانية أو ابدأ حل الأسئلة!
                    </span>
                    <div class="flex gap-2.5">
                        <button type="button" onclick="switchL5LessonPage(2)" class="btn-bounce px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-black text-xs sm:text-sm cursor-pointer">
                            صفحة الدرس الثاني ⬅️
                        </button>
                        <a href="#l5-quiz-section" class="btn-bounce px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-black text-xs sm:text-sm cursor-pointer">
                            ابدأ الأسئلة ⭐
                        </a>
                    </div>
                </div>
            </section>

            <!-- صفحة تلخيص الدرس الثاني في المغامرة: الكهرباء والمغناطيسية -->
            <section id="l5LessonPage2" class="l5-card p-5 sm:p-7 border-indigo-300 space-y-6 hidden l4-pop-in">
                <div class="flex flex-wrap items-center justify-between gap-3 pb-4 border-b-2 border-indigo-100">
                    <div class="flex items-center gap-3">
                        <div class="w-12 h-12 rounded-2xl bg-indigo-600 text-white font-black text-xl flex items-center justify-center shadow">
                            ٢
                        </div>
                        <div>
                            <span class="text-xs font-extrabold px-2.5 py-0.5 rounded-full bg-indigo-100 text-indigo-800">
                                صفحة الملخص الثانية (٢ من ٢)
                            </span>
                            <h3 class="text-xl sm:text-2xl font-black text-indigo-950 mt-1">
                                الدرس الثاني: الكهرباء والمغناطيسية - رفقاء القوة والابتكار
                            </h3>
                        </div>
                    </div>

                    <button type="button" onclick="switchL5LessonPage(1)" class="btn-bounce px-4 py-2.5 rounded-xl bg-blue-100 hover:bg-blue-200 text-blue-950 font-black text-xs sm:text-sm border-2 border-blue-300 cursor-pointer flex items-center gap-1.5">
                        <span>➡️</span>
                        <span>العودة إلى صفحة الدرس الأول</span>
                    </button>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <div class="p-4 rounded-2xl bg-indigo-50/75 border-2 border-indigo-200 flex gap-3.5 items-start">
                        <div class="w-16 h-16 rounded-2xl bg-white border-2 border-indigo-200 flex items-center justify-center shrink-0">
                            <svg class="w-12 h-12" viewBox="0 0 64 64" fill="none">
                                <rect x="8" y="24" width="16" height="16" rx="3" fill="#ef4444"/>
                                <rect x="24" y="28" width="4" height="8" rx="1" fill="#64748b"/>
                                <path d="M28 32h8" stroke="#f59e0b" stroke-width="3.5" stroke-linecap="round"/>
                                <circle cx="46" cy="32" r="12" fill="#e0f2fe" stroke="#0284c7" stroke-width="3"/>
                                <path d="M41 37l10-10" stroke="#ef4444" stroke-width="3" stroke-linecap="round"/>
                            </svg>
                        </div>
                        <div class="space-y-1">
                            <h4 class="font-black text-indigo-950 text-base sm:text-lg">مرور الكهرباء وحركة إبرة البوصلة 🧭⚡</h4>
                            <p class="text-sm text-slate-700 font-semibold leading-relaxed">
                                عند سريان التيار الكهربائي في سلك يتولد حوله <strong>مجال مغناطيسي خفي</strong> يحرك إبرة البوصلة المجاورة وتنحرف فوراً (وعكس اتجاه البطارية يجعل الإبرة تنحرف في الاتجاه المعاكس). وعند <strong>إيقاف الكهرباء</strong> تزول القوة المغناطيسية وتعود الإبرة نحو الشمال.
                            </p>
                        </div>
                    </div>

                    <div class="p-4 rounded-2xl bg-amber-50/80 border-2 border-amber-200 flex gap-3.5 items-start">
                        <div class="w-16 h-16 rounded-2xl bg-white border-2 border-amber-200 flex items-center justify-center shrink-0">
                            <svg class="w-12 h-12" viewBox="0 0 64 64" fill="none">
                                <path d="M10 32h40" stroke="#64748b" stroke-width="6" stroke-linecap="round"/>
                                <path d="M50 25v14" stroke="#334155" stroke-width="5" stroke-linecap="round"/>
                                <path d="M20 24c4 0 4 16 0 16M27 24c4 0 4 16 0 16M34 24c4 0 4 16 0 16M41 24c4 0 4 16 0 16" stroke="#ea580c" stroke-width="3" stroke-linecap="round"/>
                            </svg>
                        </div>
                        <div class="space-y-1">
                            <h4 class="font-black text-amber-950 text-base sm:text-lg">المغناطيس الكهربائي (المغناطيس المؤقت)</h4>
                            <p class="text-sm text-slate-700 font-semibold leading-relaxed">
                                <strong>المغناطيس المؤقت</strong> هو المغناطيس الكهربائي الذي يصنعه الإنسان بلف <strong>سلك نحاسي معزول</strong> حول قطعة حديد (مثل مسمار) وتوصيلها ببطارية آمنة. عند تشغيل الكهرباء يصبح مغناطيساً قوياً يجذب المعادن، وعند فصل الكهرباء <strong>يفقد مغناطيسيته فوراً</strong>. ويمكن زيادة قوته بـ<strong>زيادة عدد اللفات وبطارية أقوى</strong>.
                            </p>
                        </div>
                    </div>

                    <div class="p-4 rounded-2xl bg-teal-50/75 border-2 border-teal-200 flex gap-3.5 items-start md:col-span-2">
                        <div class="w-16 h-16 rounded-2xl bg-white border-2 border-teal-200 flex items-center justify-center shrink-0">
                            <svg class="w-12 h-12" viewBox="0 0 64 64" fill="none">
                                <path d="M32 48V16" stroke="#0d9488" stroke-width="5" stroke-linecap="round"/>
                                <path d="M20 28l12-12 12 12" stroke="#0d9488" stroke-width="5" stroke-linecap="round" stroke-linejoin="round"/>
                                <circle cx="14" cy="48" r="4" fill="#f59e0b"/>
                                <circle cx="50" cy="48" r="4" fill="#f59e0b"/>
                            </svg>
                        </div>
                        <div class="space-y-1">
                            <h4 class="font-black text-emerald-950 text-base sm:text-lg">أين يختبئ المغناطيس الكهربائي في مدينتنا وفرز النفايات؟</h4>
                            <p class="text-sm text-slate-700 font-semibold leading-relaxed">
                                يختبئ المغناطيس الكهربائي في مدينتنا في: <strong>جرس الباب المدرسي</strong>، <strong>الرافعات العملاقة</strong> (لرفع وإنزال السيارات القديمة بضغطة زر)، و<strong>الأجهزة الطبية</strong> (أجهزة التصوير الطبي لمساعدة الأطباء). كما يُستخدم في <strong>فرز النفايات</strong> حيث يلتقط <strong>الحديد فقط</strong> ويفصله تلقائياً عن البلاستيك والألمنيوم لحماية البيئة.
                            </p>
                        </div>
                    </div>

                    <div class="p-4 rounded-2xl bg-rose-50/75 border-2 border-rose-200 flex gap-3.5 items-start md:col-span-2">
                        <div class="w-16 h-16 rounded-2xl bg-white border-2 border-rose-200 flex items-center justify-center shrink-0">
                            <svg class="w-12 h-12" viewBox="0 0 64 64" fill="none">
                                <polygon points="32,10 56,50 8,50" fill="#fee2e2" stroke="#dc2626" stroke-width="3.5" stroke-linejoin="round"/>
                                <path d="M32 24v12" stroke="#dc2626" stroke-width="4" stroke-linecap="round"/>
                                <circle cx="32" cy="43" r="2.5" fill="#dc2626"/>
                            </svg>
                        </div>
                        <div class="space-y-1">
                            <h4 class="font-black text-rose-950 text-base sm:text-lg">قواعد السلامة وشكر نعمة الكهرباء وحفظ الطاقة</h4>
                            <p class="text-sm text-slate-700 font-semibold leading-relaxed">
                                نستخدم فقط <strong>بطاريات التجارب الصغيرة (1.5 فولت الآمنة للأطفال)</strong>، وممنوع منعاً باتاً استخدام <strong>مقابس الكهرباء الجدارية في المنازل</strong> لأنها خطرة جداً، ويجب <strong>فصل السلك عن البطارية بعد ثوانٍ معدودة</strong> لأن السلك قد يصبح دافئاً عند الاستمرار. ونشكر الله على نعمة الكهرباء بـ<strong>حفظ الطاقة وعدم الإسراف</strong> في استخدامها.
                            </p>
                        </div>
                    </div>
                </div>

                <div class="pt-2 flex flex-wrap items-center justify-between gap-3">
                    <span class="text-xs sm:text-sm font-bold text-slate-600">
                        🎯 أصبحت مستعداً الآن! هيا بنا نختبر معلوماتك في الأسئلة التفاعلية.
                    </span>
                    <div class="flex gap-2.5">
                        <button type="button" onclick="switchL5LessonPage(1)" class="btn-bounce px-4 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-black text-xs sm:text-sm cursor-pointer">
                            ➡️ صفحة الدرس الأول
                        </button>
                        <a href="#l5-quiz-section" class="btn-bounce px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-black text-xs sm:text-sm cursor-pointer">
                            ابدأ الأسئلة ⭐
                        </a>
                    </div>
                </div>
            </section>

            <!-- قسم الأسئلة التفاعلية لمغامرة المغناطيس والكهرباء -->
            <section id="l5-quiz-section" class="space-y-6">
                <div class="l5-card p-5 sm:p-6 border-emerald-300 bg-gradient-to-l from-emerald-50/70 via-white to-sky-50/70">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                        <div>
                            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-100 text-emerald-900 text-xs sm:text-sm font-black">
                                <span>🏆</span>
                                <span>اختبار الأبطال • مغامرة المغناطيس والكهرباء</span>
                            </span>
                            <h3 class="text-2xl sm:text-3xl font-black text-slate-900 mt-1.5">
                                الأسئلة التفاعلية للدرسين
                            </h3>
                            <p class="text-sm font-semibold text-slate-600 mt-0.5">
                                اختر إجابتك مباشرة على كل سؤال، وعند اختيار إجابة صحيحة ستسمع صوت تشجيع وتصفيق! ثم اضغط <strong>«تصحيح الإجابات»</strong> في الأسفل.
                            </p>
                        </div>

                        <div class="bg-white border-2 border-emerald-200 rounded-2xl px-4 py-3 text-center shrink-0 shadow-sm">
                            <div class="text-xs font-extrabold text-slate-500">الأسئلة المجابة</div>
                            <div id="l5AnsweredCounter" class="text-xl font-black text-emerald-600">0 / 19</div>
                        </div>
                    </div>
                </div>

                <!-- 1. الفراغات -->
                <div class="l5-card p-5 sm:p-6 border-amber-300 space-y-4">
                    <div class="flex items-center gap-2.5 border-b-2 border-amber-100 pb-3">
                        <span class="w-9 h-9 rounded-xl bg-amber-400 text-slate-950 font-black flex items-center justify-center">١</span>
                        <h4 class="text-lg sm:text-xl font-black text-amber-950">
                            أولاً: أكمل الفراغ باختيار الإجابة الصحيحة
                        </h4>
                    </div>
                    <div id="l5FillBlanksContainer" class="space-y-4"></div>
                </div>

                <!-- 2. خيارات متعددة -->
                <div class="l5-card p-5 sm:p-6 border-sky-300 space-y-4">
                    <div class="flex items-center gap-2.5 border-b-2 border-sky-100 pb-3">
                        <span class="w-9 h-9 rounded-xl bg-sky-500 text-white font-black flex items-center justify-center">٢</span>
                        <h4 class="text-lg sm:text-xl font-black text-sky-950">
                            ثانياً: اختر الإجابة الصحيحة
                        </h4>
                    </div>
                    <div id="l5McqContainer" class="space-y-4"></div>
                </div>

                <!-- 3. صح وخطأ -->
                <div class="l5-card p-5 sm:p-6 border-indigo-300 space-y-4">
                    <div class="flex items-center gap-2.5 border-b-2 border-indigo-100 pb-3">
                        <span class="w-9 h-9 rounded-xl bg-indigo-500 text-white font-black flex items-center justify-center">٣</span>
                        <h4 class="text-lg sm:text-xl font-black text-indigo-950">
                            ثالثاً: ضع علامة (صح ✔) أو (خطأ ✘) أمام العبارات التالية
                        </h4>
                    </div>
                    <div id="l5TfContainer" class="space-y-3"></div>
                </div>

                <!-- 4. التصنيف -->
                <div class="l5-card p-5 sm:p-6 border-emerald-300 space-y-4">
                    <div class="flex items-center gap-2.5 border-b-2 border-emerald-100 pb-3">
                        <span class="w-9 h-9 rounded-xl bg-emerald-600 text-white font-black flex items-center justify-center">٤</span>
                        <h4 class="text-lg sm:text-xl font-black text-emerald-950">
                            رابعاً: صنّف كل عنصر إلى نوعه الصحيح حسب الدرس
                        </h4>
                    </div>
                    <p class="text-xs sm:text-sm font-bold text-slate-600">
                        اضغط على التصنيف المناسب لكل عنصر مما ورد في الدرسين:
                    </p>
                    <div id="l5ClassifyContainer" class="grid grid-cols-1 md:grid-cols-2 gap-3.5"></div>
                </div>

                <!-- 5. التوصيل -->
                <div class="l5-card p-5 sm:p-6 border-purple-300 space-y-4">
                    <div class="flex items-center gap-2.5 border-b-2 border-purple-100 pb-3">
                        <span class="w-9 h-9 rounded-xl bg-purple-600 text-white font-black flex items-center justify-center">٥</span>
                        <h4 class="text-lg sm:text-xl font-black text-purple-950">
                            خامساً: صل كل عبارة بما يناسبها
                        </h4>
                    </div>
                    <p class="text-xs sm:text-sm font-bold text-slate-600">
                        اضغط على العبارة المناسبة لكل حالة من الأزرار الموجودة أسفلها:
                    </p>
                    <div id="l5MatchContainer" class="space-y-3.5"></div>
                </div>

                <!-- زر التصحيح والنتيجة النهائية للملف الخامس -->
                <div class="l5-card p-6 border-4 border-emerald-400 bg-gradient-to-br from-white via-emerald-50/50 to-amber-50/60 text-center space-y-5">
                    <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
                        <button id="l5GradeBtn" type="button" onclick="gradeAllL5Questions()" class="btn-bounce w-full sm:w-auto px-8 py-4 rounded-2xl bg-gradient-to-l from-emerald-500 via-green-600 to-teal-600 hover:brightness-105 text-white font-black text-lg sm:text-xl shadow-lg cursor-pointer flex items-center justify-center gap-2.5">
                            <span>✅</span>
                            <span>تصحيح الإجابات</span>
                        </button>

                        <button id="l5ResetBtn" type="button" onclick="resetAllL5Questions()" class="btn-bounce w-full sm:w-auto px-6 py-4 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-800 font-extrabold text-base border-2 border-slate-300 cursor-pointer flex items-center justify-center gap-2">
                            <span>🔄</span>
                            <span>إعادة المحاولة</span>
                        </button>
                    </div>

                    <div id="l5ResultBox" class="hidden max-w-2xl mx-auto p-5 sm:p-6 rounded-3xl bg-white border-2 border-emerald-300 shadow-md space-y-3 l4-pop-in">
                        <div id="l5ResultEmoji" class="text-5xl">🎉</div>
                        <h4 id="l5ResultTitle" class="text-2xl font-black text-slate-900"></h4>
                        <p id="l5ResultScoreText" class="text-lg font-extrabold text-emerald-700"></p>
                        <p id="l5ResultMessage" class="text-sm sm:text-base font-bold text-slate-700"></p>
                        <div class="pt-2 flex flex-wrap justify-center gap-2">
                            <button type="button" onclick="switchLesson('lesson1')" class="btn-bounce bg-blue-600 hover:bg-blue-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🦸‍♂️ ١. أبطال القوة
                            </button>
                            <button type="button" onclick="switchLesson('lesson2')" class="btn-bounce bg-indigo-600 hover:bg-indigo-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🔍 ٢. محققو القوة
                            </button>
                            <button type="button" onclick="switchLesson('lesson3')" class="btn-bounce bg-teal-600 hover:bg-teal-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🚀 ٣. التنبؤ بالحركة
                            </button>
                            <button type="button" onclick="switchLesson('lesson4')" class="btn-bounce bg-amber-500 hover:bg-amber-600 text-slate-950 font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🧲 ٤. عجائب القوى
                            </button>
                            <button type="button" onclick="switchLesson('lesson6')" class="btn-bounce bg-rose-600 hover:bg-rose-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🧭 ٦. أبطال القوة الخفية
                            </button>
                            <button type="button" onclick="switchLesson('lesson7')" class="btn-bounce bg-sky-600 hover:bg-sky-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🏠 ٧. المغانط في حياتنا
                            </button>
                            <button type="button" onclick="switchLesson('lesson8')" class="btn-bounce bg-emerald-600 hover:bg-emerald-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🦴 ٨. مباحث الفقاريات
                            </button>
                            <button type="button" onclick="switchLesson('lesson9')" class="btn-bounce bg-lime-600 hover:bg-lime-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🦋 ٩. دورات الحياة
                            </button>
                            <button type="button" onclick="switchLesson('lesson10')" class="btn-bounce bg-cyan-600 hover:bg-cyan-700 text-white font-black text-xs sm:text-sm px-4 py-2 rounded-xl shadow cursor-pointer">
                                🚄 ١٠. القطار المغناطيسي
                            </button>
                        </div>
                    </div>
                </div>
            </section>
        </main>
    </div>

    <!-- ==================== محتوى الملف السادس: مغامرة أبطال القوة الخفية (المجال المغناطيسي) ==================== -->
    <div id="lesson6-view" class="hidden">
        <header class="bg-gradient-to-l from-rose-600 via-red-600 to-sky-700 text-white rounded-b-[2.5rem] shadow-xl py-8 px-4 mb-8 relative overflow-hidden">
            <div class="max-w-4xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6 relative z-10">
                <div class="flex items-center gap-4 text-center md:text-right">
                    <div class="w-16 h-16 rounded-2xl bg-gradient-to-tr from-red-500 to-blue-600 border-2 border-white flex items-center justify-center text-white text-3xl shadow-md float-anim shrink-0">
                        🧭
                    </div>
                    <div>
                        <span class="inline-block bg-amber-300 text-slate-950 text-xs sm:text-sm font-extrabold px-3.5 py-1 rounded-full mb-2 shadow">
                            مادة العلوم • الصف الثالث الابتدائي • الملف (٦ من ١٠)
                        </span>
                        <h2 class="text-2xl sm:text-3xl md:text-4xl font-black leading-tight">
                            🧭 أبطال القوة الخفية: المجال المغناطيسي
                        </h2>
                        <p class="text-rose-100 text-sm sm:text-base font-semibold mt-1">
                            مغامرة رؤية ما لا يُرى مع فرقان وفاطمة — برادة الحديد، خطوط المجال، ودرع الأرض الواقي!
                        </p>
                    </div>
                </div>

                <div class="flex items-center gap-2.5 shrink-0">
                    <div class="bg-amber-100 border-2 border-amber-400 px-3.5 py-2 rounded-2xl flex items-center gap-1.5 shadow">
                        <span class="text-xl">⭐</span>
                        <span id="l6ScoreDisplay" class="font-black text-amber-900 text-base sm:text-lg">0 / 20</span>
                    </div>
                </div>
            </div>

            <div class="max-w-4xl mx-auto mt-5 pt-4 border-t border-white/25 flex flex-wrap items-center justify-between gap-3 relative z-10">
                <span class="text-sm font-bold text-rose-100">التنقل بين الملفات:</span>
                <div class="flex flex-wrap gap-2">
                    <button type="button" onclick="switchLesson('lesson1')" class="btn-bounce bg-white hover:bg-blue-50 text-blue-900 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦸‍♂️ ١. أبطال القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson2')" class="btn-bounce bg-indigo-100 hover:bg-white text-indigo-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🔍 ٢. محققو القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson3')" class="btn-bounce bg-teal-100 hover:bg-white text-teal-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚀 ٣. التنبؤ بالحركة
                    </button>
                    <button type="button" onclick="switchLesson('lesson4')" class="btn-bounce bg-amber-200 hover:bg-white text-amber-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧲 ٤. عجائب القوى
                    </button>
                    <button type="button" onclick="switchLesson('lesson5')" class="btn-bounce bg-purple-200 hover:bg-white text-purple-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        ⚡ ٥. المغناطيس والكهرباء
                    </button>
                    <button type="button" onclick="switchLesson('lesson7')" class="btn-bounce bg-sky-200 hover:bg-white text-sky-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🏠 ٧. المغانط في حياتنا ⬅️
                    </button>
                    <button type="button" onclick="switchLesson('lesson8')" class="btn-bounce bg-emerald-200 hover:bg-white text-emerald-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦴 ٨. مباحث الفقاريات
                    </button>
                    <button type="button" onclick="switchLesson('lesson9')" class="btn-bounce bg-lime-200 hover:bg-white text-lime-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦋 ٩. دورات الحياة
                    </button>
                    <button type="button" onclick="switchLesson('lesson10')" class="btn-bounce bg-cyan-200 hover:bg-white text-cyan-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚄 ١٠. القطار المغناطيسي
                    </button>
                </div>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 space-y-8">
            <section class="bg-white rounded-3xl p-5 sm:p-7 card-shadow border-4 border-indigo-200 relative overflow-hidden">
                <div class="flex flex-col md:flex-row items-center gap-6">
                    <div class="w-44 h-44 shrink-0 bg-sky-50 rounded-3xl border-2 border-sky-200 flex items-center justify-center p-2 float-anim">
                        <svg viewBox="0 0 200 200" class="w-full h-full">
                            <ellipse cx="100" cy="100" rx="85" ry="75" fill="none" stroke="#38bdf8" stroke-width="2.5" stroke-dasharray="6,6"/>
                            <ellipse cx="100" cy="100" rx="68" ry="58" fill="none" stroke="#fbbf24" stroke-width="2.5" stroke-dasharray="5,5"/>
                            <path d="M65,45 L65,110 A35,35 0 0,0 135,110 L135,45" fill="none" stroke="#cbd5e1" stroke-width="26" stroke-linecap="round"/>
                            <path d="M65,45 L65,105" fill="none" stroke="#ef4444" stroke-width="24"/>
                            <path d="M135,45 L135,105" fill="none" stroke="#2563eb" stroke-width="24"/>
                            <rect x="53" y="38" width="24" height="14" rx="3" fill="#e2e8f0"/>
                            <rect x="123" y="38" width="24" height="14" rx="3" fill="#e2e8f0"/>
                            <text x="65" y="80" fill="white" font-size="16" font-weight="bold" text-anchor="middle">N</text>
                            <text x="135" y="80" fill="white" font-size="16" font-weight="bold" text-anchor="middle">S</text>
                            <circle cx="90" cy="132" r="4" fill="#1e293b"/>
                            <circle cx="110" cy="132" r="4" fill="#1e293b"/>
                            <path d="M93,140 Q100,147 107,140" fill="none" stroke="#1e293b" stroke-width="2.5" stroke-linecap="round"/>
                        </svg>
                    </div>

                    <div class="text-center md:text-right space-y-2">
                        <span class="inline-block bg-amber-100 text-amber-800 font-extrabold text-xs px-3 py-1 rounded-full">مغامرة رؤية ما لا يُرى 🔍</span>
                        <h3 class="text-2xl sm:text-3xl font-black text-indigo-950">أهلاً بك يا بطل العلوم!</h3>
                        <p class="text-slate-600 font-medium text-sm sm:text-base leading-relaxed">
                            هيا نساعد <strong>فرقان وفاطمة</strong> في حل تحديات <strong>المجال المغناطيسي</strong>. اضغط على الإجابات الصحيحة في كل فقرة لتجمع النجوم الـ 20 كاملة وتسمع التصفيق التشجيعي!
                        </p>
                    </div>
                </div>
            </section>

            <!-- الفقرة الأولى -->
            <section class="bg-white rounded-3xl p-5 sm:p-7 card-shadow border-4 border-sky-300 space-y-6">
                <div class="flex items-center gap-3 border-b-2 border-sky-100 pb-4">
                    <span class="w-10 h-10 rounded-2xl bg-sky-500 text-white font-black text-xl flex items-center justify-center shadow">1</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-sky-900">أولاً: أكمل الفراغ باختيار الإجابة الصحيحة</h3>
                        <p class="text-xs sm:text-sm text-slate-500 font-bold">اختر الكلمة المناسبة لإكمال الجملة بشكل صحيح</p>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 bg-sky-50/70 p-4 rounded-2xl border-2 border-sky-100">
                    <div class="flex items-center gap-3 bg-white p-3 rounded-2xl shadow-sm">
                        <svg viewBox="0 0 100 80" class="w-20 h-16 shrink-0">
                            <circle cx="35" cy="40" r="30" fill="#bae6fd" opacity="0.5" stroke="#0284c7" stroke-dasharray="3,3"/>
                            <rect x="22" y="25" width="12" height="30" rx="3" fill="#ef4444"/>
                            <rect x="34" y="25" width="12" height="30" rx="3" fill="#2563eb"/>
                            <path d="M55,35 L72,35 A5,5 0 0,1 72,45 L58,45 A3,3 0 0,1 58,39 L68,39" fill="none" stroke="#475569" stroke-width="2.5" stroke-linecap="round"/>
                        </svg>
                        <p class="text-xs font-bold text-slate-700 leading-relaxed">عندما دخل المشبك حدود <span class="text-sky-600">المجال المغناطيسي</span> قفز والتصق بالمغناطيس!</p>
                    </div>
                    <div class="flex items-center gap-3 bg-white p-3 rounded-2xl shadow-sm">
                        <svg viewBox="0 0 100 80" class="w-20 h-16 shrink-0">
                            <rect x="10" y="15" width="80" height="50" rx="6" fill="#f8fafc" stroke="#94a3b8" stroke-width="2"/>
                            <rect x="32" y="34" width="18" height="12" fill="#ef4444"/>
                            <rect x="50" y="34" width="18" height="12" fill="#2563eb"/>
                            <path d="M32,34 Q18,20 32,40 Q18,60 32,46" fill="none" stroke="#334155" stroke-width="2" stroke-dasharray="2,2"/>
                            <path d="M68,34 Q82,20 68,40 Q82,60 68,46" fill="none" stroke="#334155" stroke-width="2" stroke-dasharray="2,2"/>
                        </svg>
                        <p class="text-xs font-bold text-slate-700 leading-relaxed"><span class="text-amber-600">برادة الحديد</span> حبيبات صغيرة ترسم لنا شكل خطوط القوة الخفية.</p>
                    </div>
                </div>

                <div id="l6FillBlanksContainer" class="space-y-5"></div>
            </section>

            <!-- الفقرة الثانية -->
            <section class="bg-white rounded-3xl p-5 sm:p-7 card-shadow border-4 border-amber-300 space-y-6">
                <div class="flex items-center gap-3 border-b-2 border-amber-100 pb-4">
                    <span class="w-10 h-10 rounded-2xl bg-amber-500 text-white font-black text-xl flex items-center justify-center shadow">2</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-amber-900">ثانياً: مسابقة المحقق المغناطيسي (اختيارات)</h3>
                        <p class="text-xs sm:text-sm text-slate-500 font-bold">اضغط على البطاقة التي تحمل الإجابة الصحيحة</p>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 bg-amber-50/70 p-4 rounded-2xl border-2 border-amber-100">
                    <div class="flex items-center gap-3 bg-white p-3 rounded-2xl shadow-sm">
                        <svg viewBox="0 0 100 80" class="w-20 h-16 shrink-0">
                            <rect width="100" height="80" rx="10" fill="#0f172a"/>
                            <circle cx="50" cy="40" r="28" fill="none" stroke="#38bdf8" stroke-width="3" opacity="0.7"/>
                            <circle cx="50" cy="40" r="18" fill="#2563eb"/>
                            <path d="M42,32 Q50,28 55,36 Q48,45 40,40 Z" fill="#22c55e"/>
                            <path d="M12,20 L26,32" stroke="#facc15" stroke-width="2.5" stroke-linecap="round"/>
                            <path d="M26,32 L18,42" stroke="#facc15" stroke-width="2" stroke-dasharray="2,2"/>
                        </svg>
                        <p class="text-xs font-bold text-slate-700 leading-relaxed"><span class="text-blue-600">درع الأرض الواقي:</span> يصد الجسيمات الشمسية والإشعاعات الكونية الضارة.</p>
                    </div>
                    <div class="flex items-center gap-3 bg-white p-3 rounded-2xl shadow-sm">
                        <svg viewBox="0 0 100 80" class="w-20 h-16 shrink-0">
                            <rect width="100" height="80" rx="10" fill="#1e1b4b"/>
                            <path d="M15,45 Q35,15 55,40 T90,25" fill="none" stroke="#4ade80" stroke-width="6" opacity="0.8" stroke-linecap="round"/>
                            <path d="M20,52 Q45,25 65,48 T88,35" fill="none" stroke="#c084fc" stroke-width="4" opacity="0.8" stroke-linecap="round"/>
                            <path d="M0,65 Q50,55 100,65 L100,80 L0,80 Z" fill="#e2e8f0"/>
                        </svg>
                        <p class="text-xs font-bold text-slate-700 leading-relaxed"><span class="text-emerald-600">الشفق القطبي:</span> أضواء ملونة ساحرة تظهر قرب القطبين عند تفاعل المجال مع الشمس.</p>
                    </div>
                </div>

                <div id="l6McqContainer" class="space-y-5"></div>
            </section>

            <!-- الفقرة الثالثة -->
            <section class="bg-white rounded-3xl p-5 sm:p-7 card-shadow border-4 border-emerald-300 space-y-6">
                <div class="flex items-center gap-3 border-b-2 border-emerald-100 pb-4">
                    <span class="w-10 h-10 rounded-2xl bg-emerald-500 text-white font-black text-xl flex items-center justify-center shadow">3</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-emerald-900">ثالثاً: تحدي الصح والخطأ السريع</h3>
                        <p class="text-xs sm:text-sm text-slate-500 font-bold">هل العبارة صحيحة (✔️) أم خاطئة (❌)؟</p>
                    </div>
                </div>

                <div id="l6TfContainer" class="space-y-4"></div>
            </section>

            <!-- الفقرة الرابعة -->
            <section class="bg-white rounded-3xl p-5 sm:p-7 card-shadow border-4 border-purple-300 space-y-6">
                <div class="flex items-center gap-3 border-b-2 border-purple-100 pb-4">
                    <span class="w-10 h-10 rounded-2xl bg-purple-600 text-white font-black text-xl flex items-center justify-center shadow">4</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-purple-900">رابعاً: مختبر التصنيف الذكي</h3>
                        <p class="text-xs sm:text-sm text-slate-500 font-bold">صنّف كل بطاقة إلى مجموعتها الصحيحة: (تجاذب أم تنافر؟ / داخل المجال أم خارجه؟)</p>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 bg-purple-50/70 p-4 rounded-2xl border-2 border-purple-100">
                    <div class="flex items-center justify-around bg-white p-3 rounded-2xl shadow-sm">
                        <div class="flex items-center font-black text-white text-xs">
                            <span class="bg-red-500 px-3 py-1.5 rounded-r-lg">N</span>
                            <span class="bg-blue-600 px-3 py-1.5 rounded-l-lg">S</span>
                        </div>
                        <span class="text-emerald-600 font-black text-sm">➡️ تجاذب ⬅️</span>
                        <div class="flex items-center font-black text-white text-xs">
                            <span class="bg-red-500 px-3 py-1.5 rounded-r-lg">N</span>
                            <span class="bg-blue-600 px-3 py-1.5 rounded-l-lg">S</span>
                        </div>
                    </div>
                    <div class="flex items-center justify-around bg-white p-3 rounded-2xl shadow-sm">
                        <div class="flex items-center font-black text-white text-xs">
                            <span class="bg-blue-600 px-3 py-1.5 rounded-r-lg">S</span>
                            <span class="bg-red-500 px-3 py-1.5 rounded-l-lg">N</span>
                        </div>
                        <span class="text-rose-600 font-black text-sm">⬅️ تنافر ➡️</span>
                        <div class="flex items-center font-black text-white text-xs">
                            <span class="bg-red-500 px-3 py-1.5 rounded-r-lg">N</span>
                            <span class="bg-blue-600 px-3 py-1.5 rounded-l-lg">S</span>
                        </div>
                    </div>
                </div>

                <div id="l6ClassifyContainer" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
            </section>

            <!-- الفقرة الخامسة -->
            <section class="bg-white rounded-3xl p-5 sm:p-7 card-shadow border-4 border-rose-300 space-y-6">
                <div class="flex items-center gap-3 border-b-2 border-rose-100 pb-4">
                    <span class="w-10 h-10 rounded-2xl bg-rose-500 text-white font-black text-xl flex items-center justify-center shadow">5</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-rose-900">خامساً: لعبة التوصيل بين العمودين</h3>
                        <p class="text-xs sm:text-sm text-slate-500 font-bold">اختر بطاقة من اليمين ثم اضغط على ما يناسبها في اليسار</p>
                    </div>
                </div>

                <div id="l6MatchingGame" class="grid grid-cols-1 md:grid-cols-2 gap-4 sm:gap-6">
                    <div class="space-y-3">
                        <h4 class="text-center font-black text-rose-800 bg-rose-50 py-2 rounded-xl border border-rose-200">العمود الأول (المفهوم)</h4>
                        <div id="l6MatchLeftCol" class="space-y-3"></div>
                    </div>
                    <div class="space-y-3">
                        <h4 class="text-center font-black text-indigo-800 bg-indigo-50 py-2 rounded-xl border border-indigo-200">العمود الثاني (الوصف الصحيح)</h4>
                        <div id="l6MatchRightCol" class="space-y-3"></div>
                    </div>
                </div>
            </section>

            <!-- شهادة البطل وإعادة المحاولة -->
            <section class="bg-gradient-to-br from-amber-100 via-yellow-50 to-sky-100 rounded-3xl p-6 sm:p-8 card-shadow border-4 border-amber-400 text-center space-y-4">
                <div id="l6TrophyIcon" class="text-6xl">🏆</div>
                <h3 class="text-2xl sm:text-3xl font-black text-indigo-950">نتيجتك في مغامرة أبطال القوة الخفية</h3>
                <p id="l6FinalSummaryText" class="text-base sm:text-lg font-bold text-slate-700">
                    أجب عن جميع الأسئلة الـ 20 لتحصل على وسام بطل المجال المغناطيسي!
                </p>
                <div class="inline-block bg-white px-6 py-3 rounded-2xl border-2 border-amber-400 shadow-sm">
                    <span class="text-slate-600 font-bold">الدرجة النهائية: </span>
                    <span id="l6FinalScoreText" class="text-2xl font-black text-emerald-600">0 من 20</span>
                </div>
                <div class="pt-2 flex flex-wrap justify-center gap-3">
                    <button type="button" onclick="resetL6Quiz()" class="btn-bounce bg-indigo-600 hover:bg-indigo-700 text-white font-black px-6 py-3 rounded-2xl shadow-lg cursor-pointer inline-flex items-center gap-2">
                        <span>🔄</span>
                        <span>إعادة المغامرة من جديد</span>
                    </button>
                    <button type="button" onclick="switchLesson('lesson7')" class="btn-bounce bg-sky-600 hover:bg-sky-700 text-white font-black px-6 py-3 rounded-2xl shadow-lg cursor-pointer inline-flex items-center gap-2">
                        <span>🏠 ٧. المغانط في حياتنا</span>
                        <span>⬅️</span>
                    </button>
                </div>
            </section>
        </main>
    </div>

    <!-- ==================== محتوى الملف السابع: مغامرة المغانط في حياتنا ==================== -->
    <div id="lesson7-view" class="hidden">
        <header class="bg-gradient-to-l from-sky-600 via-cyan-600 to-indigo-700 text-white rounded-b-[2.5rem] shadow-xl py-8 px-4 mb-8 relative overflow-hidden">
            <div class="max-w-4xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6 relative z-10">
                <div class="flex items-center gap-4 text-center md:text-right">
                    <div class="w-16 h-16 rounded-2xl bg-white/20 border-2 border-amber-300 flex items-center justify-center text-white text-3xl shadow-md float-anim shrink-0">
                        🏠
                    </div>
                    <div>
                        <span class="inline-block bg-amber-300 text-slate-950 text-xs sm:text-sm font-extrabold px-3.5 py-1 rounded-full mb-2 shadow">
                            مادة العلوم • الصف الثالث الابتدائي • الملف (٧ من ١٠)
                        </span>
                        <h2 class="text-2xl sm:text-3xl md:text-4xl font-black leading-tight">
                            🏠 مغامرة المغانط في حياتنا
                        </h2>
                        <p class="text-sky-100 text-sm sm:text-base font-semibold mt-1">
                            نستكشف مع فرقان وفاطمة أين تختبئ المغانط في البيت والمدرسة والطبيعة!
                        </p>
                    </div>
                </div>

                <div class="flex items-center gap-2.5 shrink-0">
                    <div class="bg-white text-sky-950 border-2 border-amber-400 px-4 py-2 rounded-2xl flex items-center gap-2 shadow">
                        <span class="text-2xl">⭐</span>
                        <div>
                            <div class="text-[11px] font-bold text-slate-500">النتيجة</div>
                            <div id="l7ScoreBadge" class="text-lg font-black text-amber-600">0 / 21</div>
                        </div>
                    </div>
                </div>
            </div>

            <div class="max-w-4xl mx-auto mt-5 pt-4 border-t border-white/25 flex flex-wrap items-center justify-between gap-3 relative z-10">
                <span class="text-sm font-bold text-sky-100">التنقل بين الملفات:</span>
                <div class="flex flex-wrap gap-2">
                    <button type="button" onclick="switchLesson('lesson1')" class="btn-bounce bg-white hover:bg-blue-50 text-blue-900 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦸‍♂️ ١. أبطال القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson2')" class="btn-bounce bg-indigo-100 hover:bg-white text-indigo-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🔍 ٢. محققو القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson3')" class="btn-bounce bg-teal-100 hover:bg-white text-teal-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚀 ٣. التنبؤ بالحركة
                    </button>
                    <button type="button" onclick="switchLesson('lesson4')" class="btn-bounce bg-amber-200 hover:bg-white text-amber-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧲 ٤. عجائب القوى
                    </button>
                    <button type="button" onclick="switchLesson('lesson5')" class="btn-bounce bg-purple-200 hover:bg-white text-purple-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        ⚡ ٥. المغناطيس والكهرباء
                    </button>
                    <button type="button" onclick="switchLesson('lesson6')" class="btn-bounce bg-rose-200 hover:bg-white text-rose-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧭 ٦. أبطال القوة الخفية
                    </button>
                    <button type="button" onclick="switchLesson('lesson8')" class="btn-bounce bg-emerald-200 hover:bg-white text-emerald-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦴 ٨. مباحث الفقاريات ⬅️
                    </button>
                    <button type="button" onclick="switchLesson('lesson9')" class="btn-bounce bg-lime-200 hover:bg-white text-lime-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦋 ٩. دورات الحياة
                    </button>
                    <button type="button" onclick="switchLesson('lesson10')" class="btn-bounce bg-cyan-200 hover:bg-white text-cyan-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚄 ١٠. القطار المغناطيسي
                    </button>
                </div>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 space-y-8">
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-sky-200 relative overflow-hidden">
                <div class="grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
                    <div class="md:col-span-7 space-y-3">
                        <div class="inline-flex items-center gap-2 bg-sky-100 text-sky-900 font-extrabold text-sm px-3.5 py-1 rounded-full">
                            <span>🔍</span>
                            <span>مهمة المستكشف الصغير مع فرقان وفاطمة</span>
                        </div>
                        <h3 class="text-2xl sm:text-3xl font-black text-slate-900 leading-tight">
                            أين تختبئ المغانط حولنا وكيف تخدمنا؟
                        </h3>
                        <p class="text-slate-600 font-semibold text-base leading-relaxed">
                            المغانط ليست للعب فقط! إنها تعمل بصمت في <strong>الثلاجة، والأبواب، والحقائب، والألعاب، والسماعات، والمراوح</strong>، وحتى داخل <strong>الطيور والأسماك المهاجرة</strong>! هيا نختبر ذكاءك في ٥ تحديات ممتعة.
                        </p>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <span class="bg-rose-50 text-rose-800 border border-rose-200 text-xs font-bold px-3 py-1 rounded-xl">🧲 التجاذب والتنافر</span>
                            <span class="bg-emerald-50 text-emerald-800 border border-emerald-200 text-xs font-bold px-3 py-1 rounded-xl">🔊 الصوت والحركة</span>
                            <span class="bg-amber-50 text-amber-800 border border-amber-200 text-xs font-bold px-3 py-1 rounded-xl">🐦 هجرة الطيور</span>
                        </div>
                    </div>

                    <div class="md:col-span-5 flex justify-center">
                        <div class="w-full max-w-[260px] bg-gradient-to-b from-sky-50 to-indigo-50 rounded-3xl p-4 border-2 border-sky-200 float-anim">
                            <svg viewBox="0 0 240 190" class="w-full h-auto" aria-label="رسم توضيحي لمغناطيس يجذب مشابك حديدية">
                                <path d="M55 95 C45 65, 95 45, 115 65" fill="none" stroke="#38bdf8" stroke-width="2.5" stroke-dasharray="5,5"/>
                                <path d="M185 95 C195 65, 145 45, 125 65" fill="none" stroke="#38bdf8" stroke-width="2.5" stroke-dasharray="5,5"/>
                                <path d="M75 30 L75 85 A45 45 0 0 0 165 85 L165 30" fill="none" stroke="#ef4444" stroke-width="26" stroke-linecap="round"/>
                                <path d="M120 130 A45 45 0 0 0 165 85 L165 30" fill="none" stroke="#2563eb" stroke-width="26" stroke-linecap="round"/>
                                <rect x="62" y="20" width="26" height="16" rx="4" fill="#e2e8f0"/>
                                <rect x="152" y="20" width="26" height="16" rx="4" fill="#e2e8f0"/>
                                <text x="75" y="65" fill="white" font-size="16" font-weight="900" text-anchor="middle">N</text>
                                <text x="165" y="65" fill="white" font-size="16" font-weight="900" text-anchor="middle">S</text>
                                <circle cx="110" cy="118" r="3.5" fill="#1e293b"/>
                                <circle cx="130" cy="118" r="3.5" fill="#1e293b"/>
                                <path d="M113 126 Q120 133 127 126" fill="none" stroke="#1e293b" stroke-width="2.5" stroke-linecap="round"/>
                                <rect x="52" y="152" width="28" height="10" rx="5" fill="none" stroke="#64748b" stroke-width="3" transform="rotate(-15 66 157)"/>
                                <rect x="106" y="160" width="28" height="10" rx="5" fill="none" stroke="#64748b" stroke-width="3"/>
                                <rect x="160" y="152" width="28" height="10" rx="5" fill="none" stroke="#64748b" stroke-width="3" transform="rotate(15 174 157)"/>
                                <text x="120" y="185" fill="#0369a1" font-size="12" font-weight="800" text-anchor="middle">قوة خفية تخدمنا كل يوم!</text>
                            </svg>
                        </div>
                    </div>
                </div>
            </section>

            <!-- الفقرة الأولى -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-amber-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-amber-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-amber-400 text-amber-950 font-black text-xl flex items-center justify-center shadow-sm">1</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-amber-950">الفقرة الأولى: أكمل الفراغ بالكلمة المناسبة</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">اضغط على الكلمة الصحيحة لإكمال كل جملة</p>
                    </div>
                </div>
                <div id="l7BlanksContainer" class="space-y-5"></div>
            </section>

            <!-- الفقرة الثانية -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-sky-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-sky-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-sky-500 text-white font-black text-xl flex items-center justify-center shadow-sm">2</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-sky-950">الفقرة الثانية: اختر الإجابة الصحيحة</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">ساعد فرقان وفاطمة في اختيار الحل الصحيح</p>
                    </div>
                </div>
                <div id="l7McqContainer" class="space-y-5"></div>
            </section>

            <!-- الفقرة الثالثة -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-emerald-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-emerald-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-emerald-500 text-white font-black text-xl flex items-center justify-center shadow-sm">3</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-emerald-950">الفقرة الثالثة: ضع علامة (صح ✔) أو (خطأ ✘)</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">اقرأ العبارة بتركيز ثم اختر صح أو خطأ</p>
                    </div>
                </div>
                <div id="l7TfContainer" class="space-y-4"></div>
            </section>

            <!-- الفقرة الرابعة -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-purple-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-purple-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-purple-500 text-white font-black text-xl flex items-center justify-center shadow-sm">4</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-purple-950">الفقرة الرابعة: صنّف كل شيء حسب نوعه</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">هل يجذبه المغناطيس أم لا؟ وهل هو تجاذب أم تنافر؟</p>
                    </div>
                </div>
                <div id="l7ClassifyContainer" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
            </section>

            <!-- الفقرة الخامسة -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-rose-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-rose-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-rose-500 text-white font-black text-xl flex items-center justify-center shadow-sm">5</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-rose-950">الفقرة الخامسة: صِل كل أداة بفائدتها المغناطيسية</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">اختر الوظيفة الصحيحة من القائمة المنسدلة أمام كل أداة</p>
                    </div>
                </div>
                <div id="l7MatchContainer" class="space-y-3.5"></div>
            </section>

            <section class="bg-gradient-to-br from-amber-100 via-yellow-50 to-sky-100 rounded-3xl p-6 sm:p-8 card-shadow border-4 border-amber-400 text-center space-y-4">
                <div id="l7CelebrationBadge" class="hidden inline-flex items-center gap-2 bg-emerald-600 text-white font-black px-5 py-2 rounded-full text-base shadow-md">
                    <span>🏆</span>
                    <span>وسام المستكشف المغناطيسي الذهبي!</span>
                </div>
                <h3 class="text-2xl sm:text-3xl font-black text-slate-900">
                    مستوى التقدم: <span id="l7FinalScoreText" class="text-sky-700">0 من 21</span>
                </h3>
                <p id="l7FinalEncouragement" class="text-slate-700 font-bold text-base max-w-xl mx-auto">
                    أكمل جميع الأسئلة لتحصل على تهنئة فرقان وفاطمة وتسمع تصفيق النجاح!
                </p>
                <div class="pt-2 flex flex-wrap justify-center gap-3">
                    <button type="button" onclick="resetL7Quiz()" class="btn-bounce bg-sky-600 hover:bg-sky-700 text-white font-black text-base px-6 py-3 rounded-2xl shadow-lg inline-flex items-center gap-2 cursor-pointer">
                        <span>🔄</span>
                        <span>إعادة المغامرة من جديد</span>
                    </button>
                    <button type="button" onclick="switchLesson('lesson8')" class="btn-bounce bg-emerald-600 hover:bg-emerald-700 text-white font-black text-base px-6 py-3 rounded-2xl shadow-lg inline-flex items-center gap-2 cursor-pointer">
                        <span>🦴 ٨. مباحث الفقاريات</span>
                        <span>⬅️</span>
                    </button>
                </div>
            </section>
        </main>
    </div>

    <!-- ==================== محتوى الملف الثامن: مغامرة مباحث الفقاريات ==================== -->
    <div id="lesson8-view" class="hidden">
        <header class="bg-gradient-to-l from-emerald-600 via-teal-600 to-sky-700 text-white rounded-b-[2.5rem] shadow-xl py-8 px-4 mb-8 relative overflow-hidden">
            <div class="max-w-4xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6 relative z-10">
                <div class="flex items-center gap-4 text-center md:text-right">
                    <div class="w-16 h-16 rounded-2xl bg-white/20 border-2 border-amber-300 flex items-center justify-center text-white text-3xl shadow-md float-anim shrink-0">
                        🦴
                    </div>
                    <div>
                        <span class="inline-block bg-amber-300 text-slate-950 text-xs sm:text-sm font-extrabold px-3.5 py-1 rounded-full mb-2 shadow">
                            مادة العلوم • الصف الثالث الابتدائي • الملف (٨ من ١٠)
                        </span>
                        <h2 class="text-2xl sm:text-3xl md:text-4xl font-black leading-tight">
                            🦴 مغامرة مباحث الفقاريات
                        </h2>
                        <p class="text-emerald-100 text-sm sm:text-base font-semibold mt-1">
                            نستكشف مع فرقان وفاطمة عالم الفقاريات واللافقاريات، ومجموعات الفقاريات الخمس!
                        </p>
                    </div>
                </div>

                <div class="flex items-center gap-2.5 shrink-0">
                    <div class="bg-white text-emerald-950 border-2 border-amber-400 px-4 py-2 rounded-2xl flex items-center gap-2 shadow">
                        <span class="text-2xl">⭐</span>
                        <div>
                            <div class="text-[11px] font-bold text-slate-500">النتيجة</div>
                            <div id="l8ScoreBadge" class="text-lg font-black text-amber-600">0 / 22</div>
                        </div>
                    </div>
                </div>
            </div>

            <div class="max-w-4xl mx-auto mt-5 pt-4 border-t border-white/25 flex flex-wrap items-center justify-between gap-3 relative z-10">
                <span class="text-sm font-bold text-emerald-100">التنقل بين الملفات:</span>
                <div class="flex flex-wrap gap-2">
                    <button type="button" onclick="switchLesson('lesson1')" class="btn-bounce bg-white hover:bg-blue-50 text-blue-900 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦸‍♂️ ١. أبطال القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson2')" class="btn-bounce bg-indigo-100 hover:bg-white text-indigo-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🔍 ٢. محققو القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson3')" class="btn-bounce bg-teal-100 hover:bg-white text-teal-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚀 ٣. التنبؤ بالحركة
                    </button>
                    <button type="button" onclick="switchLesson('lesson4')" class="btn-bounce bg-amber-200 hover:bg-white text-amber-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧲 ٤. عجائب القوى
                    </button>
                    <button type="button" onclick="switchLesson('lesson5')" class="btn-bounce bg-purple-200 hover:bg-white text-purple-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        ⚡ ٥. المغناطيس والكهرباء
                    </button>
                    <button type="button" onclick="switchLesson('lesson6')" class="btn-bounce bg-rose-200 hover:bg-white text-rose-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧭 ٦. أبطال القوة الخفية
                    </button>
                    <button type="button" onclick="switchLesson('lesson7')" class="btn-bounce bg-sky-200 hover:bg-white text-sky-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🏠 ٧. المغانط في حياتنا
                    </button>
                    <button type="button" onclick="switchLesson('lesson9')" class="btn-bounce bg-lime-200 hover:bg-white text-lime-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦋 ٩. دورات الحياة ⬅️
                    </button>
                    <button type="button" onclick="switchLesson('lesson10')" class="btn-bounce bg-cyan-200 hover:bg-white text-cyan-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚄 ١٠. القطار المغناطيسي
                    </button>
                </div>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 space-y-8">
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-emerald-200 relative overflow-hidden">
                <div class="grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
                    <div class="md:col-span-7 space-y-3">
                        <div class="inline-flex items-center gap-2 bg-emerald-100 text-emerald-900 font-extrabold text-sm px-3.5 py-1 rounded-full">
                            <span>🔍</span>
                            <span>مهمة مباحث الحيوانات مع فرقان وفاطمة</span>
                        </div>
                        <h3 class="text-2xl sm:text-3xl font-black text-slate-900 leading-tight">
                            سر العمود الفقري ومجموعات الفقاريات الخمس!
                        </h3>
                        <p class="text-slate-600 font-semibold text-base leading-relaxed">
                            تنقسم الحيوانات إلى <strong>فقاريات</strong> (لها عمود فقري يدعم جسمها) و<strong>لافقاريات</strong> (ليس لها عمود فقري). وتنقسم الفقاريات إلى ٥ مجموعات: <strong>الأسماك، البرمائيات، الزواحف، الطيور، والثدييات</strong>!
                        </p>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <span class="bg-sky-50 text-sky-800 border border-sky-200 text-xs font-bold px-3 py-1 rounded-xl">🐟 الأسماك</span>
                            <span class="bg-emerald-50 text-emerald-800 border border-emerald-200 text-xs font-bold px-3 py-1 rounded-xl">🐸 البرمائيات</span>
                            <span class="bg-amber-50 text-amber-800 border border-amber-200 text-xs font-bold px-3 py-1 rounded-xl">🐢 الزواحف</span>
                            <span class="bg-purple-50 text-purple-800 border border-purple-200 text-xs font-bold px-3 py-1 rounded-xl">🦅 الطيور</span>
                            <span class="bg-rose-50 text-rose-800 border border-rose-200 text-xs font-bold px-3 py-1 rounded-xl">🐪 الثدييات</span>
                        </div>
                    </div>

                    <div class="md:col-span-5 flex justify-center">
                        <div class="w-full max-w-[260px] bg-gradient-to-b from-emerald-50 to-sky-50 rounded-3xl p-4 border-2 border-emerald-200 float-anim">
                            <svg viewBox="0 0 240 190" class="w-full h-auto" aria-label="رسم توضيحي للعمود الفقري ومجموعات الفقاريات">
                                <rect x="14" y="14" width="212" height="162" rx="18" fill="#ffffff" stroke="#a7f3d0" stroke-width="2"/>
                                <path d="M40 90 Q120 62 200 90" fill="none" stroke="#059669" stroke-width="6" stroke-linecap="round"/>
                                <rect x="52" y="76" width="12" height="22" rx="4" fill="#34d399" stroke="#047857" stroke-width="2"/>
                                <rect x="74" y="71" width="12" height="22" rx="4" fill="#34d399" stroke="#047857" stroke-width="2"/>
                                <rect x="96" y="68" width="12" height="22" rx="4" fill="#34d399" stroke="#047857" stroke-width="2"/>
                                <rect x="118" y="67" width="12" height="22" rx="4" fill="#34d399" stroke="#047857" stroke-width="2"/>
                                <rect x="140" y="69" width="12" height="22" rx="4" fill="#34d399" stroke="#047857" stroke-width="2"/>
                                <rect x="162" y="73" width="12" height="22" rx="4" fill="#34d399" stroke="#047857" stroke-width="2"/>
                                <rect x="184" y="78" width="12" height="22" rx="4" fill="#34d399" stroke="#047857" stroke-width="2"/>
                                <circle cx="120" cy="40" r="14" fill="#fde68a" stroke="#d97706" stroke-width="2.5"/>
                                <circle cx="115" cy="38" r="2" fill="#1e293b"/>
                                <circle cx="125" cy="38" r="2" fill="#1e293b"/>
                                <path d="M115 44 Q120 49 125 44" fill="none" stroke="#1e293b" stroke-width="2" stroke-linecap="round"/>
                                <text x="120" y="130" fill="#065f46" font-size="14" font-weight="900" text-anchor="middle">العمود الفقري</text>
                                <text x="120" y="152" fill="#0369a1" font-size="11.5" font-weight="800" text-anchor="middle">يدعم الجسم ويحمي الحبل الشوكي!</text>
                            </svg>
                        </div>
                    </div>
                </div>
            </section>

            <!-- الفقرة الأولى -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-amber-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-amber-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-amber-400 text-amber-950 font-black text-xl flex items-center justify-center shadow-sm">1</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-amber-950">الفقرة الأولى: أكمل الفراغ بالكلمة المناسبة</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">اضغط على الكلمة الصحيحة لإكمال كل جملة</p>
                    </div>
                </div>
                <div id="l8BlanksContainer" class="space-y-5"></div>
            </section>

            <!-- الفقرة الثانية -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-sky-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-sky-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-sky-500 text-white font-black text-xl flex items-center justify-center shadow-sm">2</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-sky-950">الفقرة الثانية: اختر الإجابة الصحيحة</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">ساعد فرقان وفاطمة في حل ألغاز مباحث الفقاريات</p>
                    </div>
                </div>
                <div id="l8McqContainer" class="space-y-5"></div>
            </section>

            <!-- الفقرة الثالثة -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-emerald-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-emerald-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-emerald-500 text-white font-black text-xl flex items-center justify-center shadow-sm">3</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-emerald-950">الفقرة الثالثة: ضع علامة (صح ✔) أو (خطأ ✘)</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">اقرأ العبارة بتركيز ثم اختر صح أو خطأ</p>
                    </div>
                </div>
                <div id="l8TfContainer" class="space-y-4"></div>
            </section>

            <!-- الفقرة الرابعة -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-purple-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-purple-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-purple-500 text-white font-black text-xl flex items-center justify-center shadow-sm">4</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-purple-950">الفقرة الرابعة: صنّف كل حيوان في مجموعته الصحيحة</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">اختر التصنيف الصحيح لكل كائن حي من الأزرار الموجودة أسفله</p>
                    </div>
                </div>
                <div id="l8ClassifyContainer" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
            </section>

            <!-- الفقرة الخامسة -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-rose-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-rose-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-rose-500 text-white font-black text-xl flex items-center justify-center shadow-sm">5</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-rose-950">الفقرة الخامسة: صِل كل مجموعة فقارية بخصائصها المميزة</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">اختر الوصف الصحيح من القائمة المنسدلة أمام كل مجموعة</p>
                    </div>
                </div>
                <div id="l8MatchContainer" class="space-y-3.5"></div>
            </section>

            <section class="bg-gradient-to-br from-emerald-100 via-teal-50 to-amber-100 rounded-3xl p-6 sm:p-8 card-shadow border-4 border-emerald-400 text-center space-y-4">
                <div id="l8CelebrationBadge" class="hidden inline-flex items-center gap-2 bg-emerald-600 text-white font-black px-5 py-2 rounded-full text-base shadow-md">
                    <span>🏆</span>
                    <span>وسام محقق الفقاريات الماهر!</span>
                </div>
                <h3 class="text-2xl sm:text-3xl font-black text-slate-900">
                    مستوى التقدم: <span id="l8FinalScoreText" class="text-emerald-700">0 من 22</span>
                </h3>
                <p id="l8FinalEncouragement" class="text-slate-700 font-bold text-base max-w-xl mx-auto">
                    أكمل جميع الأسئلة لتحصل على تهنئة فرقان وفاطمة وتسمع تصفيق النجاح!
                </p>
                <div class="pt-2 flex flex-wrap justify-center gap-3">
                    <button type="button" onclick="resetL8Quiz()" class="btn-bounce bg-emerald-600 hover:bg-emerald-700 text-white font-black text-base px-6 py-3 rounded-2xl shadow-lg inline-flex items-center gap-2 cursor-pointer">
                        <span>🔄</span>
                        <span>إعادة المغامرة من جديد</span>
                    </button>
                    <button type="button" onclick="switchLesson('lesson9')" class="btn-bounce bg-lime-600 hover:bg-lime-700 text-white font-black text-base px-6 py-3 rounded-2xl shadow-lg inline-flex items-center gap-2 cursor-pointer">
                        <span>🦋 ٩. دورات الحياة</span>
                        <span>⬅️</span>
                    </button>
                </div>
            </section>
        </main>
    </div>

    <!-- ==================== محتوى الملف التاسع: مغامرة دورات الحياة (الفراشة والضفدع والأسماك والطيور والثدييات) ==================== -->
    <div id="lesson9-view" class="hidden">
        <header class="bg-gradient-to-l from-lime-600 via-emerald-600 to-teal-700 text-white rounded-b-[2.5rem] shadow-xl py-8 px-4 mb-8 relative overflow-hidden">
            <div class="max-w-4xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6 relative z-10">
                <div class="flex items-center gap-4 text-center md:text-right">
                    <div class="w-16 h-16 rounded-2xl bg-white/20 border-2 border-amber-300 flex items-center justify-center text-white text-3xl shadow-md float-anim shrink-0">
                        🦋
                    </div>
                    <div>
                        <span class="inline-block bg-amber-300 text-slate-950 text-xs sm:text-sm font-extrabold px-3.5 py-1 rounded-full mb-2 shadow">
                            مادة العلوم • الصف الثالث الابتدائي • الملف (٩ من ١٠)
                        </span>
                        <h2 class="text-2xl sm:text-3xl md:text-4xl font-black leading-tight">
                            🦋 مغامرة دورات الحياة
                        </h2>
                        <p class="text-lime-100 text-sm sm:text-base font-semibold mt-1">
                            نستكشف مع فرقان وفاطمة التحول الكامل في الفراشة والضفدع، ودورات حياة الأسماك والطيور والثدييات!
                        </p>
                    </div>
                </div>

                <div class="flex items-center gap-2.5 shrink-0">
                    <div class="bg-white text-emerald-950 border-2 border-amber-400 px-4 py-2 rounded-2xl flex items-center gap-2 shadow">
                        <span class="text-2xl">⭐</span>
                        <div>
                            <div class="text-[11px] font-bold text-slate-500">النتيجة</div>
                            <div id="l9ScoreBadge" class="text-lg font-black text-amber-600">0 / 22</div>
                        </div>
                    </div>
                </div>
            </div>

            <div class="max-w-4xl mx-auto mt-5 pt-4 border-t border-white/25 flex flex-wrap items-center justify-between gap-3 relative z-10">
                <span class="text-sm font-bold text-lime-100">التنقل بين الملفات:</span>
                <div class="flex flex-wrap gap-2">
                    <button type="button" onclick="switchLesson('lesson1')" class="btn-bounce bg-white hover:bg-blue-50 text-blue-900 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦸‍♂️ ١. أبطال القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson2')" class="btn-bounce bg-indigo-100 hover:bg-white text-indigo-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🔍 ٢. محققو القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson3')" class="btn-bounce bg-teal-100 hover:bg-white text-teal-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚀 ٣. التنبؤ بالحركة
                    </button>
                    <button type="button" onclick="switchLesson('lesson4')" class="btn-bounce bg-amber-200 hover:bg-white text-amber-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧲 ٤. عجائب القوى
                    </button>
                    <button type="button" onclick="switchLesson('lesson5')" class="btn-bounce bg-purple-200 hover:bg-white text-purple-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        ⚡ ٥. المغناطيس والكهرباء
                    </button>
                    <button type="button" onclick="switchLesson('lesson6')" class="btn-bounce bg-rose-200 hover:bg-white text-rose-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧭 ٦. أبطال القوة الخفية
                    </button>
                    <button type="button" onclick="switchLesson('lesson7')" class="btn-bounce bg-sky-200 hover:bg-white text-sky-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🏠 ٧. المغانط في حياتنا
                    </button>
                    <button type="button" onclick="switchLesson('lesson8')" class="btn-bounce bg-emerald-200 hover:bg-white text-emerald-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦴 ٨. مباحث الفقاريات
                    </button>
                    <button type="button" onclick="switchLesson('lesson10')" class="btn-bounce bg-cyan-200 hover:bg-white text-cyan-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚄 ١٠. القطار المغناطيسي ⬅️
                    </button>
                </div>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 space-y-8">
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-lime-200 relative overflow-hidden">
                <div class="grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
                    <div class="md:col-span-7 space-y-3">
                        <div class="inline-flex items-center gap-2 bg-lime-100 text-lime-900 font-extrabold text-sm px-3.5 py-1 rounded-full">
                            <span>🌱</span>
                            <span>رحلة النمو والتغير مع فرقان وفاطمة</span>
                        </div>
                        <h3 class="text-2xl sm:text-3xl font-black text-slate-900 leading-tight">
                            كيف تنمو الكائنات الحية وتمر بمراحل عجيبة؟
                        </h3>
                        <p class="text-slate-600 font-semibold text-base leading-relaxed">
                            تمر الكائنات الحية بمراحل متتابعة تسمى <strong>دورة الحياة</strong>. بعضها يمر بـ<strong>تحول كامل</strong> فيتغير شكله تماماً مثل <strong>الفراشة</strong> (بيضة ← يرقة ← عذراء داخل الشرنقة ← فراشة) و<strong>الضفدع</strong> (بيضة ← أبو ذنيبة يتنفس بالخياشيم ← ضفدع صغير ← ضفدع بالغ يتنفس بالرئتين)، وبعضها يشبه والديه منذ الصغر مثل <strong>الثدييات والطيور والأسماك</strong>!
                        </p>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <span class="bg-amber-50 text-amber-800 border border-amber-200 text-xs font-bold px-3 py-1 rounded-xl">🥚 بيضة</span>
                            <span class="bg-lime-50 text-lime-800 border border-lime-200 text-xs font-bold px-3 py-1 rounded-xl">🐛 يرقة / أبو ذنيبة</span>
                            <span class="bg-purple-50 text-purple-800 border border-purple-200 text-xs font-bold px-3 py-1 rounded-xl">🧶 عذراء (شرنقة)</span>
                            <span class="bg-sky-50 text-sky-800 border border-sky-200 text-xs font-bold px-3 py-1 rounded-xl">🦋 فراشة بالغة</span>
                        </div>
                    </div>

                    <div class="md:col-span-5 flex justify-center">
                        <div class="w-full max-w-[260px] bg-gradient-to-b from-lime-50 to-emerald-50 rounded-3xl p-4 border-2 border-lime-200 float-anim">
                            <svg viewBox="0 0 240 190" class="w-full h-auto" aria-label="رسم توضيحي لدورة حياة الفراشة">
                                <rect x="12" y="12" width="216" height="166" rx="18" fill="#ffffff" stroke="#bef264" stroke-width="2"/>
                                <circle cx="120" cy="95" r="56" fill="none" stroke="#84cc16" stroke-width="3" stroke-dasharray="6,5"/>
                                <circle cx="120" cy="39" r="14" fill="#fef3c7" stroke="#f59e0b" stroke-width="2.5"/>
                                <ellipse cx="120" cy="39" rx="5" ry="7" fill="#fbbf24"/>
                                <circle cx="176" cy="95" r="14" fill="#dcfce7" stroke="#16a34a" stroke-width="2.5"/>
                                <path d="M168 95 Q176 89 184 95" fill="none" stroke="#15803d" stroke-width="4" stroke-linecap="round"/>
                                <circle cx="120" cy="151" r="14" fill="#f3e8ff" stroke="#9333ea" stroke-width="2.5"/>
                                <ellipse cx="120" cy="151" rx="5" ry="8" fill="#c084fc"/>
                                <circle cx="64" cy="95" r="14" fill="#e0f2fe" stroke="#0284c7" stroke-width="2.5"/>
                                <circle cx="59" cy="92" r="4" fill="#38bdf8"/>
                                <circle cx="69" cy="92" r="4" fill="#38bdf8"/>
                                <circle cx="59" cy="99" r="3" fill="#0284c7"/>
                                <circle cx="69" cy="99" r="3" fill="#0284c7"/>
                                <text x="120" y="99" fill="#365314" font-size="13" font-weight="900" text-anchor="middle">دورة الحياة</text>
                            </svg>
                        </div>
                    </div>
                </div>
            </section>

            <!-- الفقرة الأولى -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-amber-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-amber-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-amber-400 text-amber-950 font-black text-xl flex items-center justify-center shadow-sm">1</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-amber-950">الفقرة الأولى: أكمل الفراغ بالكلمة المناسبة</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">اضغط على الكلمة الصحيحة لإكمال كل جملة</p>
                    </div>
                </div>
                <div id="l9BlanksContainer" class="space-y-5"></div>
            </section>

            <!-- الفقرة الثانية -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-sky-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-sky-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-sky-500 text-white font-black text-xl flex items-center justify-center shadow-sm">2</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-sky-950">الفقرة الثانية: اختر الإجابة الصحيحة</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">ساعد فرقان وفاطمة في تتبع مراحل دورات الحياة</p>
                    </div>
                </div>
                <div id="l9McqContainer" class="space-y-5"></div>
            </section>

            <!-- الفقرة الثالثة -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-emerald-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-emerald-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-emerald-500 text-white font-black text-xl flex items-center justify-center shadow-sm">3</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-emerald-950">الفقرة الثالثة: ضع علامة (صح ✔) أو (خطأ ✘)</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">اقرأ العبارة بتركيز ثم اختر صح أو خطأ</p>
                    </div>
                </div>
                <div id="l9TfContainer" class="space-y-4"></div>
            </section>

            <!-- الفقرة الرابعة -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-purple-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-purple-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-purple-500 text-white font-black text-xl flex items-center justify-center shadow-sm">4</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-purple-950">الفقرة الرابعة: صنّف كل كائن حسب طريقة نموه وتكاثره</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">اختر التصنيف الصحيح لكل كائن حي من الأزرار الموجودة أسفله</p>
                    </div>
                </div>
                <div id="l9ClassifyContainer" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
            </section>

            <!-- الفقرة الخامسة -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-rose-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-rose-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-rose-500 text-white font-black text-xl flex items-center justify-center shadow-sm">5</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-rose-950">الفقرة الخامسة: صِل كل مرحلة أو كائن بالوصف المناسب</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">اختر الوصف الصحيح من القائمة المنسدلة أمام كل عبارة</p>
                    </div>
                </div>
                <div id="l9MatchContainer" class="space-y-3.5"></div>
            </section>

            <section class="bg-gradient-to-br from-lime-100 via-emerald-50 to-amber-100 rounded-3xl p-6 sm:p-8 card-shadow border-4 border-lime-400 text-center space-y-4">
                <div id="l9CelebrationBadge" class="hidden inline-flex items-center gap-2 bg-emerald-600 text-white font-black px-5 py-2 rounded-full text-base shadow-md">
                    <span>🏆</span>
                    <span>وسام خبير دورات الحياة الذهبي!</span>
                </div>
                <h3 class="text-2xl sm:text-3xl font-black text-slate-900">
                    مستوى التقدم: <span id="l9FinalScoreText" class="text-lime-700">0 من 22</span>
                </h3>
                <p id="l9FinalEncouragement" class="text-slate-700 font-bold text-base max-w-xl mx-auto">
                    أكمل جميع الأسئلة لتحصل على تهنئة فرقان وفاطمة وتسمع تصفيق النجاح!
                </p>
                <div class="pt-2 flex flex-wrap justify-center gap-3">
                    <button type="button" onclick="resetL9Quiz()" class="btn-bounce bg-lime-600 hover:bg-lime-700 text-white font-black text-base px-6 py-3 rounded-2xl shadow-lg inline-flex items-center gap-2 cursor-pointer">
                        <span>🔄</span>
                        <span>إعادة المغامرة من جديد</span>
                    </button>
                    <button type="button" onclick="switchLesson('lesson10')" class="btn-bounce bg-cyan-600 hover:bg-cyan-700 text-white font-black text-base px-6 py-3 rounded-2xl shadow-lg inline-flex items-center gap-2 cursor-pointer">
                        <span>🚄 ١٠. القطار المغناطيسي</span>
                        <span>⬅️</span>
                    </button>
                </div>
            </section>
        </main>
    </div>

    <!-- ==================== محتوى الملف العاشر: القطار المغناطيسي (ماجليف) ==================== -->
    <div id="lesson10-view" class="hidden">
        <header class="bg-gradient-to-l from-cyan-600 via-blue-700 to-indigo-800 text-white rounded-b-[2.5rem] shadow-xl py-8 px-4 mb-8 relative overflow-hidden">
            <div class="max-w-4xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6 relative z-10">
                <div class="flex items-center gap-4 text-center md:text-right">
                    <div class="w-16 h-16 rounded-2xl bg-white/20 border-2 border-amber-300 flex items-center justify-center text-white text-3xl shadow-md float-anim shrink-0">
                        🚄
                    </div>
                    <div>
                        <span class="inline-block bg-amber-300 text-slate-950 text-xs sm:text-sm font-extrabold px-3.5 py-1 rounded-full mb-2 shadow">
                            مادة العلوم • الصف الثالث الابتدائي • الملف (١٠ من ١٠)
                        </span>
                        <h2 class="text-2xl sm:text-3xl md:text-4xl font-black leading-tight">
                            🚄 القطار المغناطيسي: قطار يطير فوق السكة!
                        </h2>
                        <p class="text-cyan-100 text-sm sm:text-base font-semibold mt-1">
                            نستكشف مع فرقان وفاطمة سر الرفع المغناطيسي (التنافر) وانعدام الاحتكاك والسرعة الفائقة!
                        </p>
                    </div>
                </div>

                <div class="flex items-center gap-2.5 shrink-0">
                    <div class="bg-white text-cyan-950 border-2 border-amber-400 px-4 py-2 rounded-2xl flex items-center gap-2 shadow">
                        <span class="text-2xl">⭐</span>
                        <div>
                            <div class="text-[11px] font-bold text-slate-500">النتيجة</div>
                            <div id="l10ScoreBadge" class="text-lg font-black text-amber-600">0 / 22</div>
                        </div>
                    </div>
                </div>
            </div>

            <div class="max-w-4xl mx-auto mt-5 pt-4 border-t border-white/25 flex flex-wrap items-center justify-between gap-3 relative z-10">
                <span class="text-sm font-bold text-cyan-100">التنقل بين الملفات:</span>
                <div class="flex flex-wrap gap-2">
                    <button type="button" onclick="switchLesson('lesson1')" class="btn-bounce bg-white hover:bg-blue-50 text-blue-900 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦸‍♂️ ١. أبطال القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson2')" class="btn-bounce bg-indigo-100 hover:bg-white text-indigo-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🔍 ٢. محققو القوة
                    </button>
                    <button type="button" onclick="switchLesson('lesson3')" class="btn-bounce bg-teal-100 hover:bg-white text-teal-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🚀 ٣. التنبؤ بالحركة
                    </button>
                    <button type="button" onclick="switchLesson('lesson4')" class="btn-bounce bg-amber-200 hover:bg-white text-amber-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧲 ٤. عجائب القوى
                    </button>
                    <button type="button" onclick="switchLesson('lesson5')" class="btn-bounce bg-purple-200 hover:bg-white text-purple-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        ⚡ ٥. المغناطيس والكهرباء
                    </button>
                    <button type="button" onclick="switchLesson('lesson6')" class="btn-bounce bg-rose-200 hover:bg-white text-rose-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🧭 ٦. أبطال القوة الخفية
                    </button>
                    <button type="button" onclick="switchLesson('lesson7')" class="btn-bounce bg-sky-200 hover:bg-white text-sky-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🏠 ٧. المغانط في حياتنا
                    </button>
                    <button type="button" onclick="switchLesson('lesson8')" class="btn-bounce bg-emerald-200 hover:bg-white text-emerald-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦴 ٨. مباحث الفقاريات
                    </button>
                    <button type="button" onclick="switchLesson('lesson9')" class="btn-bounce bg-lime-200 hover:bg-white text-lime-950 font-black text-xs sm:text-sm px-3 py-2 rounded-xl shadow cursor-pointer">
                        🦋 ٩. دورات الحياة
                    </button>
                </div>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 space-y-8">
            <!-- بطاقة الترحيب والملخص المصور للقطار المغناطيسي -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-cyan-200 relative overflow-hidden">
                <div class="grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
                    <div class="md:col-span-7 space-y-3">
                        <div class="inline-flex items-center gap-2 bg-cyan-100 text-cyan-900 font-extrabold text-sm px-3.5 py-1 rounded-full">
                            <span>🚄</span>
                            <span>مغامرة الهندسة والمغناطيس مع فرقان وفاطمة</span>
                        </div>
                        <h3 class="text-2xl sm:text-3xl font-black text-slate-900 leading-tight">
                            كيف يطفو القطار المغناطيسي فوق السكة دون عجلات؟
                        </h3>
                        <p class="text-slate-600 font-semibold text-base leading-relaxed">
                            يعتمد <strong>القطار المغناطيسي (ماجليف)</strong> على قوة <strong>التنافر المغناطيسي</strong> بين الأقطاب المتشابهة في القطار والسكة؛ فيرتفع القطار في الهواء قليلاً دون أن يلمس القضبان! وبسبب <strong>انعدام الاحتكاك</strong> مع السكة وشكله <strong>الانسيابي</strong> يتحرك بسرعة فائقة وهدوء تام دون ضجيج أو دخان ملوث.
                        </p>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <span class="bg-rose-50 text-rose-800 border border-rose-200 text-xs font-bold px-3 py-1 rounded-xl">🧲 التنافر يرفعه للأعلى</span>
                            <span class="bg-emerald-50 text-emerald-800 border border-emerald-200 text-xs font-bold px-3 py-1 rounded-xl">💨 لا عجلات ولا احتكاك</span>
                            <span class="bg-sky-50 text-sky-800 border border-sky-200 text-xs font-bold px-3 py-1 rounded-xl">⚡ أسرع من القطارات العادية</span>
                        </div>
                    </div>

                    <div class="md:col-span-5 flex justify-center">
                        <div class="w-full max-w-[275px] bg-gradient-to-b from-sky-50 to-cyan-50 rounded-3xl p-4 border-2 border-cyan-200">
                            <svg viewBox="0 0 260 190" class="w-full h-auto" aria-label="رسم توضيحي للقطار المغناطيسي يرتفع بالتنافر">
                                <rect x="10" y="10" width="240" height="170" rx="18" fill="#ffffff" stroke="#a5f3fc" stroke-width="2"/>
                                <!-- القطار الطافي -->
                                <g class="train-glide">
                                    <path d="M40 78 Q45 52 85 52 L205 52 Q220 52 220 68 L220 86 L40 86 Z" fill="#0284c7" stroke="#0369a1" stroke-width="2.5"/>
                                    <path d="M46 72 Q52 58 75 58 L82 58 L82 72 Z" fill="#bae6fd"/>
                                    <rect x="94" y="59" width="22" height="13" rx="3" fill="#e0f2fe"/>
                                    <rect x="124" y="59" width="22" height="13" rx="3" fill="#e0f2fe"/>
                                    <rect x="154" y="59" width="22" height="13" rx="3" fill="#e0f2fe"/>
                                    <rect x="184" y="59" width="22" height="13" rx="3" fill="#e0f2fe"/>
                                    <!-- أقطاب أسفل القطار -->
                                    <rect x="65" y="86" width="28" height="10" rx="2" fill="#ef4444"/>
                                    <text x="79" y="94" fill="white" font-size="8" font-weight="900" text-anchor="middle">N</text>
                                    <rect x="165" y="86" width="28" height="10" rx="2" fill="#ef4444"/>
                                    <text x="179" y="94" fill="white" font-size="8" font-weight="900" text-anchor="middle">N</text>
                                </g>
                                <!-- أسهم التنافر -->
                                <path d="M79 116 L79 102" stroke="#f59e0b" stroke-width="3" stroke-linecap="round"/>
                                <polygon points="79,98 74,105 84,105" fill="#f59e0b"/>
                                <path d="M179 116 L179 102" stroke="#f59e0b" stroke-width="3" stroke-linecap="round"/>
                                <polygon points="179,98 174,105 184,105" fill="#f59e0b"/>
                                <!-- السكة المغناطيسية -->
                                <rect x="25" y="128" width="210" height="14" rx="5" fill="#334155"/>
                                <rect x="65" y="120" width="28" height="10" rx="2" fill="#ef4444"/>
                                <text x="79" y="128" fill="white" font-size="8" font-weight="900" text-anchor="middle">N</text>
                                <rect x="165" y="120" width="28" height="10" rx="2" fill="#ef4444"/>
                                <text x="179" y="128" fill="white" font-size="8" font-weight="900" text-anchor="middle">N</text>
                                <text x="130" y="162" fill="#0e7490" font-size="11.5" font-weight="900" text-anchor="middle">الأقطاب المتشابهة تتنافر فيرتفع القطار!</text>
                            </svg>
                        </div>
                    </div>
                </div>
            </section>

            <!-- ملخص سريع للنقاط الأساسية في درس القطار المغناطيسي -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-indigo-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-indigo-100 pb-3">
                    <span class="text-3xl">📘</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-indigo-950">ملخص أسرار القطار المغناطيسي</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">اقرأ هذه القواعد الذهبية قبل بدء التحديات الخمسة</p>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="bg-cyan-50 border-2 border-cyan-200 rounded-2xl p-4 space-y-1.5">
                        <h4 class="font-black text-cyan-950 text-base">١️⃣ كيف يرتفع القطار في الهواء؟</h4>
                        <p class="text-sm font-semibold text-slate-700 leading-relaxed">
                            توضع مغانط قوية في أسفل القطار ومغانط في السكة بأقطاب <strong>متشابهة</strong> (شمالي مع شمالي أو جنوبي مع جنوبي)، فتحدث قوة <strong>تنافر</strong> ترفع القطار سنتيمترات قليلة فوق السكة.
                        </p>
                    </div>

                    <div class="bg-amber-50 border-2 border-amber-200 rounded-2xl p-4 space-y-1.5">
                        <h4 class="font-black text-amber-950 text-base">٢️⃣ كيف يندفع القطار للأمام بسرعة؟</h4>
                        <p class="text-sm font-semibold text-slate-700 leading-relaxed">
                            تستخدم السكة <strong>مغانط كهربائية</strong> تغيّر أقطابها باستمرار؛ فتجذب مقدمة القطار للأمام وتدفع مؤخرته بالتنافر، فينطلق كالسهم!
                        </p>
                    </div>

                    <div class="bg-emerald-50 border-2 border-emerald-200 rounded-2xl p-4 space-y-1.5">
                        <h4 class="font-black text-emerald-950 text-base">٣️⃣ لماذا هو أسرع من القطار العادي؟</h4>
                        <p class="text-sm font-semibold text-slate-700 leading-relaxed">
                            لأنه <strong>لا يملك عجلات تلامس القضبان</strong> فينعدم <strong>الاحتكاك</strong> مع السكة، كما أن مقدمته <strong>انسيابية</strong> لتقليل <strong>مقاومة الهواء</strong>.
                        </p>
                    </div>

                    <div class="bg-purple-50 border-2 border-purple-200 rounded-2xl p-4 space-y-1.5">
                        <h4 class="font-black text-purple-950 text-base">٤️⃣ مميزات القطار المغناطيسي للبيئة والناس</h4>
                        <p class="text-sm font-semibold text-slate-700 leading-relaxed">
                            صديق للبيئة لا يُخرج دخاناً، مريح جداً وهادئ لقلة الاهتزاز والضوضاء، وينقل المسافرين بين المدن في وقت قصير.
                        </p>
                    </div>
                </div>
            </section>

            <!-- الفقرة الأولى: أكمل الفراغ -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-amber-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-amber-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-amber-400 text-amber-950 font-black text-xl flex items-center justify-center shadow-sm">1</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-amber-950">الفقرة الأولى: أكمل الفراغ بالكلمة المناسبة</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">اضغط على الكلمة الصحيحة لإكمال كل جملة</p>
                    </div>
                </div>
                <div id="l10BlanksContainer" class="space-y-5"></div>
            </section>

            <!-- الفقرة الثانية: اختيار من متعدد -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-sky-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-sky-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-sky-500 text-white font-black text-xl flex items-center justify-center shadow-sm">2</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-sky-950">الفقرة الثانية: اختر الإجابة الصحيحة</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">ساعد فرقان وفاطمة في قيادة القطار المغناطيسي</p>
                    </div>
                </div>
                <div id="l10McqContainer" class="space-y-5"></div>
            </section>

            <!-- الفقرة الثالثة: صح وخطأ -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-emerald-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-emerald-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-emerald-500 text-white font-black text-xl flex items-center justify-center shadow-sm">3</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-emerald-950">الفقرة الثالثة: ضع علامة (صح ✔) أو (خطأ ✘)</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">اقرأ العبارة بتركيز ثم اختر صح أو خطأ</p>
                    </div>
                </div>
                <div id="l10TfContainer" class="space-y-4"></div>
            </section>

            <!-- الفقرة الرابعة: التصنيف -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-purple-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-purple-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-purple-500 text-white font-black text-xl flex items-center justify-center shadow-sm">4</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-purple-950">الفقرة الرابعة: قارن وصنّف (القطار المغناطيسي أم القطار العادي؟)</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">اختر النوع الصحيح لكل صفة من الأزرار الموجودة أسفلها</p>
                    </div>
                </div>
                <div id="l10ClassifyContainer" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
            </section>

            <!-- الفقرة الخامسة: التوصيل -->
            <section class="bg-white rounded-3xl p-6 sm:p-7 card-shadow border-4 border-rose-200 space-y-5">
                <div class="flex items-center gap-3 border-b-2 border-rose-100 pb-3">
                    <span class="w-10 h-10 rounded-2xl bg-rose-500 text-white font-black text-xl flex items-center justify-center shadow-sm">5</span>
                    <div>
                        <h3 class="text-xl sm:text-2xl font-black text-rose-950">الفقرة الخامسة: صِل كل سبب بنتيجته في القطار المغناطيسي</h3>
                        <p class="text-xs sm:text-sm font-bold text-slate-500">اختر النتيجة الصحيحة من القائمة المنسدلة أمام كل سبب</p>
                    </div>
                </div>
                <div id="l10MatchContainer" class="space-y-3.5"></div>
            </section>

            <!-- بطاقة النتيجة النهائية -->
            <section class="bg-gradient-to-br from-cyan-100 via-sky-50 to-amber-100 rounded-3xl p-6 sm:p-8 card-shadow border-4 border-cyan-400 text-center space-y-4">
                <div id="l10CelebrationBadge" class="hidden inline-flex items-center gap-2 bg-cyan-700 text-white font-black px-5 py-2 rounded-full text-base shadow-md">
                    <span>🏆</span>
                    <span>وسام مهندس القطار المغناطيسي الذهبي!</span>
                </div>
                <h3 class="text-2xl sm:text-3xl font-black text-slate-900">
                    مستوى التقدم: <span id="l10FinalScoreText" class="text-cyan-700">0 من 22</span>
                </h3>
                <p id="l10FinalEncouragement" class="text-slate-700 font-bold text-base max-w-xl mx-auto">
                    أكمل جميع الأسئلة لتحصل على تهنئة فرقان وفاطمة وتسمع تصفيق النجاح!
                </p>
                <div class="pt-2 flex flex-wrap justify-center gap-3">
                    <button type="button" onclick="resetL10Quiz()" class="btn-bounce bg-cyan-600 hover:bg-cyan-700 text-white font-black text-base px-6 py-3 rounded-2xl shadow-lg inline-flex items-center gap-2 cursor-pointer">
                        <span>🔄</span>
                        <span>إعادة المغامرة من جديد</span>
                    </button>
                    <button type="button" onclick="switchLesson('lesson1')" class="btn-bounce bg-blue-600 hover:bg-blue-700 text-white font-black text-base px-6 py-3 rounded-2xl shadow-lg inline-flex items-center gap-2 cursor-pointer">
                        <span>🦸‍♂️ العودة إلى الملف الأول</span>
                        <span>➡️</span>
                    </button>
                </div>
            </section>
        </main>
    </div>

    <!-- تذييل الصفحة -->
    <footer class="text-center text-slate-500 font-bold text-sm mt-12 px-4">
        مادة العلوم • الصف الثالث الابتدائي • ١٠ ملفات تفاعلية متكاملة (القوة والمغناطيس والكهرباء والفقاريات ودورات الحياة والقطار المغناطيسي) 🌟
    </footer>

    <script>
        // ==================== نظام التنقل بين الملفات العشرة ====================
        const LESSON_IDS = [
            'lesson1', 'lesson2', 'lesson3', 'lesson4', 'lesson5',
            'lesson6', 'lesson7', 'lesson8', 'lesson9', 'lesson10'
        ];
        const LESSON_NAMES = {
            lesson1: '١. أبطال القوة',
            lesson2: '٢. محققو القوة',
            lesson3: '٣. التنبؤ بالحركة',
            lesson4: '٤. عجائب القوى',
            lesson5: '٥. المغناطيس والكهرباء',
            lesson6: '٦. أبطال القوة الخفية',
            lesson7: '٧. المغانط في حياتنا',
            lesson8: '٨. مباحث الفقاريات',
            lesson9: '٩. دورات الحياة',
            lesson10: '١٠. القطار المغناطيسي'
        };
        let currentLessonId = 'lesson1';

        function showGlobalToast(icon, text) {
            const box = document.getElementById('globalToastBox');
            const iconEl = document.getElementById('globalToastIcon');
            const textEl = document.getElementById('globalToastText');
            if (!box || !iconEl || !textEl) return;
            iconEl.textContent = icon;
            textEl.textContent = text;
            box.classList.remove('hidden');
            clearTimeout(window.__toastTimer);
            window.__toastTimer = setTimeout(() => {
                box.classList.add('hidden');
            }, 3000);
        }

        function switchLesson(lessonId) {
            if (!LESSON_IDS.includes(lessonId)) return;
            currentLessonId = lessonId;

            const views = {
                lesson1: document.getElementById('lesson1-view'),
                lesson2: document.getElementById('lesson2-view'),
                lesson3: document.getElementById('lesson3-view'),
                lesson4: document.getElementById('lesson4-view'),
                lesson5: document.getElementById('lesson5-view'),
                lesson6: document.getElementById('lesson6-view'),
                lesson7: document.getElementById('lesson7-view'),
                lesson8: document.getElementById('lesson8-view'),
                lesson9: document.getElementById('lesson9-view'),
                lesson10: document.getElementById('lesson10-view')
            };

            const tabs = {
                lesson1: document.getElementById('tab-lesson1'),
                lesson2: document.getElementById('tab-lesson2'),
                lesson3: document.getElementById('tab-lesson3'),
                lesson4: document.getElementById('tab-lesson4'),
                lesson5: document.getElementById('tab-lesson5'),
                lesson6: document.getElementById('tab-lesson6'),
                lesson7: document.getElementById('tab-lesson7'),
                lesson8: document.getElementById('tab-lesson8'),
                lesson9: document.getElementById('tab-lesson9'),
                lesson10: document.getElementById('tab-lesson10')
            };

            const activeClasses = {
                lesson1: 'btn-bounce bg-blue-600 text-white font-extrabold text-xs px-2.5 py-2 rounded-xl shadow cursor-pointer',
                lesson2: 'btn-bounce bg-indigo-600 text-white font-extrabold text-xs px-2.5 py-2 rounded-xl shadow cursor-pointer',
                lesson3: 'btn-bounce bg-teal-600 text-white font-extrabold text-xs px-2.5 py-2 rounded-xl shadow cursor-pointer',
                lesson4: 'btn-bounce bg-amber-500 text-slate-950 font-extrabold text-xs px-2.5 py-2 rounded-xl shadow cursor-pointer',
                lesson5: 'btn-bounce bg-purple-600 text-white font-extrabold text-xs px-2.5 py-2 rounded-xl shadow cursor-pointer',
                lesson6: 'btn-bounce bg-rose-600 text-white font-extrabold text-xs px-2.5 py-2 rounded-xl shadow cursor-pointer',
                lesson7: 'btn-bounce bg-sky-600 text-white font-extrabold text-xs px-2.5 py-2 rounded-xl shadow cursor-pointer',
                lesson8: 'btn-bounce bg-emerald-600 text-white font-extrabold text-xs px-2.5 py-2 rounded-xl shadow cursor-pointer',
                lesson9: 'btn-bounce bg-lime-600 text-white font-extrabold text-xs px-2.5 py-2 rounded-xl shadow cursor-pointer',
                lesson10: 'btn-bounce bg-cyan-600 text-white font-extrabold text-xs px-2.5 py-2 rounded-xl shadow cursor-pointer'
            };

            const inactiveClasses = {
                lesson1: 'btn-bounce bg-slate-100 text-slate-700 hover:bg-blue-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer',
                lesson2: 'btn-bounce bg-slate-100 text-slate-700 hover:bg-indigo-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer',
                lesson3: 'btn-bounce bg-slate-100 text-slate-700 hover:bg-teal-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer',
                lesson4: 'btn-bounce bg-slate-100 text-slate-700 hover:bg-amber-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer',
                lesson5: 'btn-bounce bg-slate-100 text-slate-700 hover:bg-purple-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer',
                lesson6: 'btn-bounce bg-slate-100 text-slate-700 hover:bg-rose-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer',
                lesson7: 'btn-bounce bg-slate-100 text-slate-700 hover:bg-sky-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer',
                lesson8: 'btn-bounce bg-slate-100 text-slate-700 hover:bg-emerald-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer',
                lesson9: 'btn-bounce bg-slate-100 text-slate-700 hover:bg-lime-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer',
                lesson10: 'btn-bounce bg-slate-100 text-slate-700 hover:bg-cyan-50 border-2 border-slate-200 font-extrabold text-xs px-2.5 py-2 rounded-xl cursor-pointer'
            };

            LESSON_IDS.forEach(id => {
                if (id === lessonId) {
                    if (views[id]) views[id].classList.remove('hidden');
                    if (tabs[id]) tabs[id].className = activeClasses[id];
                } else {
                    if (views[id]) views[id].classList.add('hidden');
                    if (tabs[id]) tabs[id].className = inactiveClasses[id];
                }
            });

            const quickSelect = document.getElementById('quickLessonSelect');
            if (quickSelect) {
                quickSelect.value = lessonId;
            }

            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function goToNextLesson() {
            const idx = LESSON_IDS.indexOf(currentLessonId);
            const nextIdx = (idx + 1) % LESSON_IDS.length;
            const nextId = LESSON_IDS[nextIdx];
            switchLesson(nextId);
            showGlobalToast('⬅️', `انتقلت إلى: ${LESSON_NAMES[nextId]}`);
        }

        function goToPrevLesson() {
            const idx = LESSON_IDS.indexOf(currentLessonId);
            const prevIdx = (idx - 1 + LESSON_IDS.length) % LESSON_IDS.length;
            const prevId = LESSON_IDS[prevIdx];
            switchLesson(prevId);
            showGlobalToast('➡️', `انتقلت إلى: ${LESSON_NAMES[prevId]}`);
        }

        // ==================== نظام الصوت والتشجيع ====================
        let isAudioEnabled = true;

        function playCheerAndApplause() {
            if (!isAudioEnabled) return;
            try {
                if (typeof Tone !== 'undefined') {
                    if (Tone.context.state !== 'running') {
                        Tone.start();
                    }
                    const synth = new Tone.PolySynth(Tone.Synth).toDestination();
                    synth.volume.value = -8;
                    const now = Tone.now();
                    synth.triggerAttackRelease("C5", "16n", now);
                    synth.triggerAttackRelease("E5", "16n", now + 0.08);
                    synth.triggerAttackRelease("G5", "16n", now + 0.16);
                    synth.triggerAttackRelease("C6", "8n", now + 0.24);

                    const noise = new Tone.NoiseSynth({
                        noise: { type: "pink" },
                        envelope: { attack: 0.005, decay: 0.07, sustain: 0 }
                    }).toDestination();
                    noise.volume.value = -14;

                    for (let i = 0; i < 8; i++) {
                        noise.triggerAttackRelease("32n", now + 0.1 + i * 0.09);
                    }
                    setTimeout(() => {
                        synth.dispose();
                        noise.dispose();
                    }, 1500);
                }
            } catch (e) {}
        }

        function playGentleTryAgain() {
            if (!isAudioEnabled) return;
            try {
                if (typeof Tone !== 'undefined') {
                    if (Tone.context.state !== 'running') {
                        Tone.start();
                    }
                    const synth = new Tone.Synth().toDestination();
                    synth.volume.value = -12;
                    const now = Tone.now();
                    synth.triggerAttackRelease("E4", "16n", now);
                    synth.triggerAttackRelease("C4", "8n", now + 0.12);
                    setTimeout(() => synth.dispose(), 800);
                }
            } catch (e) {}
        }

        function triggerConfetti() {
            const colors = ['#f59e0b', '#10b981', '#3b82f6', '#ec4899', '#8b5cf6', '#ef4444', '#06b6d4'];
            for (let i = 0; i < 40; i++) {
                const piece = document.createElement('div');
                piece.className = 'confetti-piece';
                piece.style.left = Math.random() * 100 + 'vw';
                piece.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                piece.style.animationDuration = (1.5 + Math.random() * 1.3) + 's';
                document.body.appendChild(piece);
                setTimeout(() => piece.remove(), 2900);
            }
        }

        // ==================== منطق الدرس الأول: أبطال القوة ====================
        const l1Answers = {};

        function selectBlank(qId, value, btn) {
            l1Answers[qId] = value;
            document.getElementById('blank-' + qId).textContent = value;
            const parent = btn.closest('[data-q]');
            parent.querySelectorAll('.option-btn').forEach(b => b.classList.remove('selected', 'correct-ans', 'wrong-ans'));
            btn.classList.add('selected');
        }

        function selectMCQ(qId, value, btn) {
            l1Answers[qId] = value;
            const parent = btn.closest('[data-q]');
            parent.querySelectorAll('.option-btn').forEach(b => b.classList.remove('selected', 'correct-ans', 'wrong-ans'));
            btn.classList.add('selected');
        }

        function selectTF(qId, value, btn) {
            l1Answers[qId] = value;
            const parent = btn.closest('[data-q]');
            parent.querySelectorAll('.option-btn').forEach(b => b.classList.remove('selected', 'correct-ans', 'wrong-ans'));
            btn.classList.add('selected');
        }

        function selectClassify(qId, value, btn) {
            l1Answers[qId] = value;
            const parent = btn.closest('[data-q]');
            parent.querySelectorAll('.option-btn').forEach(b => b.classList.remove('selected', 'correct-ans', 'wrong-ans'));
            btn.classList.add('selected');
        }

        function selectMatch(qId, value) {
            l1Answers[qId] = value;
        }

        function gradeQuiz() {
            const allQ = document.querySelectorAll('#lesson1-view [data-q]');
            let score = 0;
            const total = allQ.length;

            allQ.forEach(item => {
                const qId = item.getAttribute('data-q');
                const correctVal = item.getAttribute('data-correct');
                const userVal = l1Answers[qId];

                item.classList.remove('border-emerald-400', 'border-rose-400', 'bg-emerald-50/40', 'bg-rose-50/40');
                const fb = item.querySelector('.feedback-text');

                if (userVal === correctVal) {
                    score++;
                    item.classList.add('border-emerald-400', 'bg-emerald-50/40');
                    const selectedBtn = item.querySelector('.option-btn.selected');
                    if (selectedBtn) selectedBtn.classList.add('correct-ans');
                    const sel = item.querySelector('select');
                    if (sel) {
                        sel.classList.remove('border-rose-500');
                        sel.classList.add('border-emerald-500', 'bg-emerald-50');
                    }
                    if (fb) {
                        fb.textContent = '✔️ أحسنت يا بطل! إجابة صحيحة.';
                        fb.className = 'feedback-text mt-2 text-sm font-bold text-emerald-700';
                    }
                } else {
                    item.classList.add('border-rose-400', 'bg-rose-50/40');
                    const selectedBtn = item.querySelector('.option-btn.selected');
                    if (selectedBtn) selectedBtn.classList.add('wrong-ans');
                    const sel = item.querySelector('select');
                    if (sel) {
                        sel.classList.remove('border-emerald-500');
                        sel.classList.add('border-rose-500', 'bg-rose-50');
                    }
                    if (fb) {
                        fb.textContent = `❌ الإجابة الصحيحة هي: ${correctVal}`;
                        fb.className = 'feedback-text mt-2 text-sm font-bold text-rose-700';
                    }
                }
            });

            const resBox = document.getElementById('result-box');
            const emojiEl = document.getElementById('result-emoji');
            const titleEl = document.getElementById('result-title');
            const scoreEl = document.getElementById('score-display');
            const msgEl = document.getElementById('result-message');

            scoreEl.textContent = `${score} / ${total}`;
            resBox.classList.remove('hidden');

            if (score >= 18) {
                emojiEl.textContent = '🏆🎉👏';
                titleEl.textContent = 'رائع جداً! أنت بطل القوى الخارق!';
                msgEl.textContent = 'ممتاز يا بطل! لقد أتقنت فهم القوة والدفع والسحب بجدارة.';
                playCheerAndApplause();
                triggerConfetti();
            } else if (score >= 12) {
                emojiEl.textContent = '🌟👏';
                titleEl.textContent = 'عمل رائع ومميز!';
                msgEl.textContent = 'نتيجة جميلة جداً! راجع الإجابات المحددة بالأحمر لتصبح درجتك كاملة.';
                playCheerAndApplause();
            } else {
                emojiEl.textContent = '💪📖';
                titleEl.textContent = 'محاولة جيدة يا بطل!';
                msgEl.textContent = 'اقرأ ملخص الدرس في الأعلى مرة أخرى ثم أعد المحاولة وستحقق أعلى الدرجات.';
                playGentleTryAgain();
            }

            resBox.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }

        function resetQuiz() {
            for (const key in l1Answers) delete l1Answers[key];
            document.querySelectorAll('#lesson1-view [data-q]').forEach(item => {
                item.classList.remove('border-emerald-400', 'border-rose-400', 'bg-emerald-50/40', 'bg-rose-50/40');
                item.querySelectorAll('.option-btn').forEach(b => b.classList.remove('selected', 'correct-ans', 'wrong-ans'));
                const fb = item.querySelector('.feedback-text');
                if (fb) fb.classList.add('hidden');
                const sel = item.querySelector('select');
                if (sel) {
                    sel.value = '';
                    sel.classList.remove('border-emerald-500', 'border-rose-500', 'bg-emerald-50', 'bg-rose-50');
                }
            });
            ['fb1', 'fb2', 'fb3', 'fb4'].forEach(id => {
                const el = document.getElementById('blank-' + id);
                if (el) el.textContent = '.......';
            });
            document.getElementById('result-box').classList.add('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // ==================== منطق الدرس الثاني: محققو القوة ====================
        const l2Answers = {};

        function selectL2Choice(btn, qId, value) {
            l2Answers[qId] = value;
            const slot = document.getElementById('slot-' + qId);
            if (slot) slot.textContent = value;
            const parent = btn.closest('.l2-quiz-item');
            parent.querySelectorAll('.l2-choice-btn').forEach(b => b.classList.remove('selected', 'correct-ans', 'wrong-ans'));
            btn.classList.add('selected');
        }

        function handleL2MatchChange(selectEl, qId) {
            l2Answers[qId] = selectEl.value;
        }

        function gradeL2Quiz() {
            const items = document.querySelectorAll('#lesson2-view .l2-quiz-item');
            let score = 0;
            const total = items.length;

            items.forEach(item => {
                const qId = item.getAttribute('data-question');
                const correct = item.getAttribute('data-answer');
                const userVal = l2Answers[qId];
                const fb = item.querySelector('.l2-feedback');

                item.classList.remove('border-emerald-400', 'border-rose-400', 'bg-emerald-50/40', 'bg-rose-50/40');

                if (userVal === correct) {
                    score++;
                    item.classList.add('border-emerald-400', 'bg-emerald-50/40');
                    const selBtn = item.querySelector('.l2-choice-btn.selected');
                    if (selBtn) selBtn.classList.add('correct-ans');
                    const selBox = item.querySelector('select');
                    if (selBox) selBox.classList.add('border-emerald-500', 'bg-emerald-50');
                    if (fb) {
                        fb.textContent = '✔️ ممتاز يا محقق القوة! إجابة صحيحة.';
                        fb.className = 'l2-feedback mt-2 text-sm font-extrabold text-emerald-700';
                    }
                } else {
                    item.classList.add('border-rose-400', 'bg-rose-50/40');
                    const selBtn = item.querySelector('.l2-choice-btn.selected');
                    if (selBtn) selBtn.classList.add('wrong-ans');
                    const selBox = item.querySelector('select');
                    if (selBox) selBox.classList.add('border-rose-500', 'bg-rose-50');
                    if (fb) {
                        fb.textContent = `❌ الإجابة الصحيحة هي: ${correct}`;
                        fb.className = 'l2-feedback mt-2 text-sm font-extrabold text-rose-700';
                    }
                }
            });

            const resBox = document.getElementById('l2-result-box');
            document.getElementById('l2-score-display').textContent = `${score} / ${total}`;
            resBox.classList.remove('hidden');

            if (score >= 16) {
                document.getElementById('l2-result-emoji').textContent = '🏅🎉👏';
                document.getElementById('l2-result-title').textContent = 'عبقري القوى المتزنة وغير المتزنة!';
                document.getElementById('l2-result-message').textContent = 'ما شاء الله! أجبت بإتقان مذهل على أسئلة محققو القوة.';
                playCheerAndApplause();
                triggerConfetti();
            } else if (score >= 10) {
                document.getElementById('l2-result-emoji').textContent = '🌟👏';
                document.getElementById('l2-result-title').textContent = 'أحسنت يا محقق القوة!';
                document.getElementById('l2-result-message').textContent = 'نتيجة رائعة! راجع الأسئلة المحددة بالأحمر لتكمل تفوقك.';
                playCheerAndApplause();
            } else {
                document.getElementById('l2-result-emoji').textContent = '🔍📖';
                document.getElementById('l2-result-title').textContent = 'واصل التحقيق يا بطل!';
                document.getElementById('l2-result-message').textContent = 'اقرأ ملخص الدرس في الأعلى ثم حاول مرة أخرى وستبدع!';
                playGentleTryAgain();
            }

            resBox.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }

        function resetL2Quiz() {
            for (const key in l2Answers) delete l2Answers[key];
            document.querySelectorAll('#lesson2-view .l2-quiz-item').forEach(item => {
                item.classList.remove('border-emerald-400', 'border-rose-400', 'bg-emerald-50/40', 'bg-rose-50/40');
                item.querySelectorAll('.l2-choice-btn').forEach(b => b.classList.remove('selected', 'correct-ans', 'wrong-ans'));
                const fb = item.querySelector('.l2-feedback');
                if (fb) fb.classList.add('hidden');
                const sel = item.querySelector('select');
                if (sel) {
                    sel.value = '';
                    sel.classList.remove('border-emerald-500', 'border-rose-500', 'bg-emerald-50', 'bg-rose-50');
                }
            });
            ['l2-fill-1', 'l2-fill-2', 'l2-fill-3', 'l2-fill-4'].forEach(id => {
                const slot = document.getElementById('slot-' + id);
                if (slot) slot.textContent = '........';
            });
            document.getElementById('l2-result-box').classList.add('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // ==================== منطق الدرس الثالث: التنبؤ بالحركة ====================
        const l3BlanksData = [
            { id: 'l3b1', before: 'توقع ما سيحدث لاحقاً اعتماداً على ما نعرفه ونلاحظه الآن يسمى', after: '.', options: ['التنبؤ', 'الاحتكاك', 'السكون'], correct: 'التنبؤ' },
            { id: 'l3b2', before: 'القوة الخفية التي تعارض الحركة بين سطحين متلامسين تسمى', after: '.', options: ['مقاومة الهواء', 'الاحتكاك', 'التسارع'], correct: 'الاحتكاك' },
            { id: 'l3b3', before: 'عندما يفتح القافز المظلة تزداد المساحة فتزداد', after: 'ويهبط بأمان.', options: ['مقاومة الهواء', 'سرعة السقوط', 'خشونة الأرض'], correct: 'مقاومة الهواء' },
            { id: 'l3b4', before: 'الأجسام ذات الشكل', after: 'تقلل مقاومة الهواء وتتحرك أسرع.', options: ['الانسيابي', 'المربع العريض', 'الخشن جداً'], correct: 'الانسيابي' }
        ];

        const l3McqData = [
            { id: 'l3m1', q: '١. أي سطح يجعل الكرة المتدحرجة تتوقف أسرع؟', options: ['الأرضية الملساء اللامعة', 'السجادة الخشنة ذات الاحتكاك الكبير', 'الجليد الناعم'], correct: 'السجادة الخشنة ذات الاحتكاك الكبير' },
            { id: 'l3m2', q: '٢. ماذا يحدث عندما تؤثر قوة في نفس اتجاه حركة الجسم؟', options: ['تزيد سرعته (يتسارع)', 'يتوقف فوراً', 'يرجع للخلف'], correct: 'تزيد سرعته (يتسارع)' },
            { id: 'l3m3', q: '٣. لماذا تسقط الريشة أبطأ من الحجرة؟', options: ['لأن الريشة خفيفة ومساحتها كبيرة فتؤثر فيها مقاومة الهواء أكثر', 'لأن الحجرة تطير في الهواء', 'لأن الريشة أثقل من الحجرة'], correct: 'لأن الريشة خفيفة ومساحتها كبيرة فتؤثر فيها مقاومة الهواء أكثر' },
            { id: 'l3m4', q: '٤. كيف تتحكم الطيور في طيرانها كما ورد في الدرس؟', options: ['تبسط جناحيها للاستفادة من الهواء وتضمهما وترفرف للارتفاع', 'لا تستخدم جناحيها أبداً', 'تسقط بدون تحريك الجناحين'], correct: 'تبسط جناحيها للاستفادة من الهواء وتضمهما وترفرف للارتفاع' }
        ];

        const l3TfData = [
            { id: 'l3tf1', text: '١. الاحتكاك نعمة عظيمة؛ فلولاه لانزلقت أقدامنا وصَعُب علينا المشي وإمساك القلم.', correct: 'صح' },
            { id: 'l3tf2', text: '٢. الفرامل في السيارة تعمل بتقليل الاحتكاك إلى الصفر.', correct: 'خطأ' },
            { id: 'l3tf3', text: '٣. كلما كانت المساحة الأمامية للجسم أكبر، زادت مقاومة الهواء له.', correct: 'صح' },
            { id: 'l3tf4', text: '٤. القوة المؤثرة من الجانب تغير اتجاه حركة الجسم وتجعله ينحرف عن مساره.', correct: 'صح' }
        ];

        const l3ClassifyData = [
            { id: 'l3c1', title: 'وضع الزيت على عجلات الدراجة لتدور بسهولة', options: ['زيادة الاحتكاك', 'تقليل الاحتكاك'], correct: 'تقليل الاحتكاك' },
            { id: 'l3c2', title: 'وجود نقوش بارزة في نعل حذاء تسلق الجبال', options: ['زيادة الاحتكاك', 'تقليل الاحتكاك'], correct: 'زيادة الاحتكاك' },
            { id: 'l3c3', title: 'مسار سيارة لعبة تسير في ممر مستقيم', options: ['خط مستقيم', 'مسار منحني'], correct: 'خط مستقيم' },
            { id: 'l3c4', title: 'مسار كرة مرمية في الهواء نحو السلة', options: ['خط مستقيم', 'مسار منحني'], correct: 'مسار منحني' }
        ];

        const l3MatchPairs = [
            { id: 'l3p1', left: 'قوة في نفس اتجاه الحركة', right: 'تزيد سرعة الجسم (التسارع)' },
            { id: 'l3p2', left: 'قوة معاكسة لاتجاه الحركة', right: 'تبطئ الجسم أو توقفه' },
            { id: 'l3p3', left: 'مقاومة الهواء', right: 'احتكاك يحدث بين الجسم المتحرك والهواء' },
            { id: 'l3p4', left: 'السطح الأملس الناعم', right: 'احتكاكه قليل فيسير الجسم لمسافة أبعد' }
        ];

        const l3State = { blanks: {}, mcq: {}, tf: {}, classify: {}, match: {}, selectedLeft: null };

        function toggleL3Sound() {
            isAudioEnabled = !isAudioEnabled;
            const icon = document.getElementById('l3SoundIcon');
            const label = document.getElementById('l3SoundLabel');
            if (icon && label) {
                icon.textContent = isAudioEnabled ? '👏' : '🔇';
                label.textContent = isAudioEnabled ? 'الصوت والتصفيق: مفعل' : 'الصوت والتصفيق: مكتوم';
            }
        }

        function renderL3Quiz() {
            const blanksEl = document.getElementById('l3-blanks-container');
            blanksEl.innerHTML = l3BlanksData.map((item, idx) => `
                <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200 space-y-3" id="card-${item.id}">
                    <p class="font-extrabold text-slate-900 text-base">
                        ${idx + 1}. ${item.before}
                        <span id="slot-${item.id}" class="inline-block min-w-[115px] text-center bg-sky-100 text-sky-900 px-3 py-0.5 rounded-lg border border-dashed border-sky-400">........</span>
                        ${item.after}
                    </p>
                    <div class="flex flex-wrap gap-2.5">
                        ${item.options.map(opt => `
                            <button type="button" onclick="pickL3Option('blanks', '${item.id}', '${opt}', this)" class="option-btn btn-pill bg-white border-2 border-slate-300 px-4 py-2 rounded-xl font-bold text-sm text-slate-700 cursor-pointer">${opt}</button>
                        `).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs sm:text-sm font-extrabold"></p>
                </div>
            `).join('');

            const mcqEl = document.getElementById('l3-mcq-container');
            mcqEl.innerHTML = l3McqData.map(item => `
                <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200 space-y-3" id="card-${item.id}">
                    <p class="font-extrabold text-slate-900 text-base">${item.q}</p>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                        ${item.options.map(opt => `
                            <button type="button" onclick="pickL3Option('mcq', '${item.id}', '${opt}', this)" class="option-btn btn-pill bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-sm text-slate-700 text-right cursor-pointer">${opt}</button>
                        `).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs sm:text-sm font-extrabold"></p>
                </div>
            `).join('');

            const tfEl = document.getElementById('l3-tf-container');
            tfEl.innerHTML = l3TfData.map(item => `
                <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-3" id="card-${item.id}">
                    <div class="flex-1">
                        <p class="font-extrabold text-slate-900 text-base">${item.text}</p>
                        <p id="fb-${item.id}" class="hidden mt-1.5 text-xs sm:text-sm font-extrabold"></p>
                    </div>
                    <div class="flex gap-2.5 shrink-0">
                        <button type="button" onclick="pickL3Option('tf', '${item.id}', 'صح', this)" class="option-btn btn-pill bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-black text-emerald-700 cursor-pointer">صح ✓</button>
                        <button type="button" onclick="pickL3Option('tf', '${item.id}', 'خطأ', this)" class="option-btn btn-pill bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-black text-rose-700 cursor-pointer">خطأ ✗</button>
                    </div>
                </div>
            `).join('');

            const clsEl = document.getElementById('l3-classify-container');
            clsEl.innerHTML = l3ClassifyData.map(item => `
                <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200 flex flex-col justify-between gap-3" id="card-${item.id}">
                    <p class="font-extrabold text-slate-900 text-sm sm:text-base">${item.title}</p>
                    <div class="flex flex-wrap gap-2">
                        ${item.options.map(opt => `
                            <button type="button" onclick="pickL3Option('classify', '${item.id}', '${opt}', this)" class="option-btn btn-pill flex-1 bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-extrabold text-xs sm:text-sm text-slate-800 cursor-pointer">${opt}</button>
                        `).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs font-extrabold"></p>
                </div>
            `).join('');

            renderL3Match();
        }

        function pickL3Option(group, id, val, btn) {
            l3State[group][id] = val;
            if (group === 'blanks') {
                const slot = document.getElementById('slot-' + id);
                if (slot) slot.textContent = val;
            }
            const card = document.getElementById('card-' + id);
            card.querySelectorAll('.option-btn').forEach(b => b.classList.remove('selected', 'correct-ans', 'wrong-ans'));
            btn.classList.add('selected');
        }

        function renderL3Match() {
            const container = document.getElementById('l3-match-container');
            const shuffledRights = [...l3MatchPairs].sort((a, b) => a.right.localeCompare(b.right));

            container.innerHTML = `
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <div class="space-y-2.5">
                        <div class="text-center font-black text-rose-900 bg-rose-50 py-2 rounded-xl border border-rose-200 text-sm">العمود الأول</div>
                        ${l3MatchPairs.map(p => {
                            const matchedRight = l3State.match[p.id];
                            const isSelected = l3State.selectedLeft === p.id;
                            return `
                                <button type="button" id="l3-left-${p.id}" onclick="selectL3Left('${p.id}')" class="w-full text-right p-3.5 rounded-2xl border-2 font-extrabold text-sm transition-all cursor-pointer ${isSelected ? 'border-amber-500 bg-amber-50 text-amber-950 shadow' : matchedRight ? 'border-indigo-400 bg-indigo-50 text-indigo-950' : 'border-slate-300 bg-white hover:bg-slate-50'}">
                                    <div>${p.left}</div>
                                    ${matchedRight ? `<div class="text-xs text-indigo-700 mt-1">🔗 موصول بـ: ${matchedRight}</div>` : ''}
                                </button>
                            `;
                        }).join('')}
                    </div>
                    <div class="space-y-2.5">
                        <div class="text-center font-black text-teal-900 bg-teal-50 py-2 rounded-xl border border-teal-200 text-sm">العمود الثاني</div>
                        ${shuffledRights.map(p => {
                            const isUsed = Object.values(l3State.match).includes(p.right);
                            return `
                                <button type="button" onclick="selectL3Right('${p.right}')" class="w-full text-right p-3.5 rounded-2xl border-2 font-bold text-sm transition-all cursor-pointer ${isUsed ? 'border-indigo-300 bg-indigo-50/60 text-indigo-900' : 'border-slate-300 bg-white hover:bg-teal-50'}">
                                    ${p.right}
                                </button>
                            `;
                        }).join('')}
                    </div>
                </div>
                <div id="l3-match-feedback" class="space-y-1.5"></div>
            `;
        }

        function selectL3Left(leftId) {
            l3State.selectedLeft = (l3State.selectedLeft === leftId) ? null : leftId;
            renderL3Match();
        }

        function selectL3Right(rightText) {
            if (!l3State.selectedLeft) {
                showGlobalToast('👆', 'اختر أولاً بطاقة من العمود الأول!');
                return;
            }
            for (const k in l3State.match) {
                if (l3State.match[k] === rightText) delete l3State.match[k];
            }
            l3State.match[l3State.selectedLeft] = rightText;
            l3State.selectedLeft = null;
            renderL3Match();
        }

        function gradeL3Quiz() {
            let score = 0;
            const total = l3BlanksData.length + l3McqData.length + l3TfData.length + l3ClassifyData.length + l3MatchPairs.length;

            const checkList = (list, group) => {
                list.forEach(item => {
                    const card = document.getElementById('card-' + item.id);
                    const fb = document.getElementById('fb-' + item.id);
                    const userVal = l3State[group][item.id];
                    card.classList.remove('border-emerald-400', 'border-rose-400', 'bg-emerald-50/40', 'bg-rose-50/40');
                    if (userVal === item.correct) {
                        score++;
                        card.classList.add('border-emerald-400', 'bg-emerald-50/40');
                        const sel = card.querySelector('.option-btn.selected');
                        if (sel) sel.classList.add('correct-ans');
                        fb.textContent = '✔️ إجابة صحيحة وممتازة!';
                        fb.className = 'mt-1.5 text-xs sm:text-sm font-extrabold text-emerald-700';
                    } else {
                        card.classList.add('border-rose-400', 'bg-rose-50/40');
                        const sel = card.querySelector('.option-btn.selected');
                        if (sel) sel.classList.add('wrong-ans');
                        fb.textContent = `❌ الإجابة الصحيحة: ${item.correct}`;
                        fb.className = 'mt-1.5 text-xs sm:text-sm font-extrabold text-rose-700';
                    }
                });
            };

            checkList(l3BlanksData, 'blanks');
            checkList(l3McqData, 'mcq');
            checkList(l3TfData, 'tf');
            checkList(l3ClassifyData, 'classify');

            const matchFbEl = document.getElementById('l3-match-feedback');
            let matchHtml = '';
            l3MatchPairs.forEach(p => {
                const userRight = l3State.match[p.id];
                const leftBtn = document.getElementById('l3-left-' + p.id);
                if (userRight === p.right) {
                    score++;
                    if (leftBtn) leftBtn.className = 'w-full text-right p-3.5 rounded-2xl border-2 border-emerald-500 bg-emerald-50 text-emerald-950 font-extrabold text-sm';
                    matchHtml += `<div class="text-xs font-extrabold text-emerald-700">✔️ ${p.left} ⬅️ ${p.right}</div>`;
                } else {
                    if (leftBtn) leftBtn.className = 'w-full text-right p-3.5 rounded-2xl border-2 border-rose-500 bg-rose-50 text-rose-950 font-extrabold text-sm';
                    matchHtml += `<div class="text-xs font-extrabold text-rose-700">❌ ${p.left} ⬅️ الصحيح: ${p.right}</div>`;
                }
            });
            matchFbEl.innerHTML = matchHtml;

            const box = document.getElementById('l3ResultBox');
            box.classList.remove('hidden', 'bg-emerald-50', 'border-emerald-300', 'bg-amber-50', 'border-amber-300');
            document.getElementById('l3ResultScore').textContent = `درجتك: ${score} من ${total}`;

            if (score >= 16) {
                box.classList.add('bg-emerald-50', 'border-emerald-300');
                document.getElementById('l3ResultEmoji').textContent = '🚀🏆👏';
                document.getElementById('l3ResultMessage').textContent = 'مدهش يا بطل! أصبحت خبيراً في التنبؤ بالحركة والاحتكاك ومقاومة الهواء!';
                playCheerAndApplause();
                triggerConfetti();
            } else {
                box.classList.add('bg-amber-50', 'border-amber-300');
                document.getElementById('l3ResultEmoji').textContent = '🌟📖';
                document.getElementById('l3ResultMessage').textContent = 'محاولة رائعة! راجع الملاحظات الحمراء ثم أعد المحاولة لتصل للدرجة الكاملة.';
                playGentleTryAgain();
            }
            box.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }

        function resetL3Quiz() {
            l3State.blanks = {};
            l3State.mcq = {};
            l3State.tf = {};
            l3State.classify = {};
            l3State.match = {};
            l3State.selectedLeft = null;
            document.getElementById('l3ResultBox').classList.add('hidden');
            renderL3Quiz();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // ==================== منطق الدرس الرابع: عجائب القوى ====================
        const l4Blanks = [
            { id: 'l4b1', before: 'قوة جذب الأرض للأجسام نحو مركزها إلى الأسفل تسمى', after: '.', options: ['الجاذبية', 'المغناطيسية', 'الاحتكاك'], correct: 'الجاذبية' },
            { id: 'l4b2', before: 'كلما زادت', after: 'الجسم زادت قوة جذبه.', options: ['كتلة', 'لون', 'رائحة'], correct: 'كتلة' },
            { id: 'l4b3', before: 'مقدار المادة في جسمك ولا يتغير بتغير المكان يسمى', after: '.', options: ['الكتلة', 'الوزن', 'المسافة'], correct: 'الكتلة' }
        ];

        const l4Mcq = [
            { id: 'l4m1', q: '١. لماذا يكون وزنك على القمر أقل من وزنك على الأرض؟', options: ['لأن جاذبية القمر أضعف من جاذبية الأرض', 'لأن كتلتك تختفي على القمر', 'لأن القمر أقرب للشمس'], correct: 'لأن جاذبية القمر أضعف من جاذبية الأرض' },
            { id: 'l4m2', q: '٢. أي من الأشياء التالية يجذبه المغناطيس عن بُعد؟', options: ['المسمار الحديدي', 'الممحاة المطاطية', 'القلم الرصاص الخشبي'], correct: 'المسمار الحديدي' },
            { id: 'l4m3', q: '٣. ما الصفة المشتركة بين الجاذبية والقوة المغناطيسية؟', options: ['كلتاهما قوة لا نراها وتؤثر عن بعد دون تلامس', 'كلتاهما تجذب الخشب والورق', 'كلتاهما تدفع الأشياء للأعلى'], correct: 'كلتاهما قوة لا نراها وتؤثر عن بعد دون تلامس' }
        ];

        const l4Tf = [
            { id: 'l4tf1', text: '١. المغناطيس يجذب جميع الأشياء والمعادن مثل الزجاج والبلاستيك.', correct: 'خطأ' },
            { id: 'l4tf2', text: '٢. كلما اقترب جسمان من بعضهما زادت قوة الجذب بينهما.', correct: 'صح' },
            { id: 'l4tf3', text: '٣. عند القفز إلى أعلى نعود إلى الأرض لأن الجاذبية تسحبنا للأسفل.', correct: 'صح' }
        ];

        const l4Classify = [
            { id: 'l4c1', title: 'مشبك ورق حديدي', options: ['يجذبه المغناطيس', 'لا يجذبه المغناطيس'], correct: 'يجذبه المغناطيس' },
            { id: 'l4c2', title: 'ورقة دفتر وممحاة', options: ['يجذبه المغناطيس', 'لا يجذبه المغناطيس'], correct: 'لا يجذبه المغناطيس' },
            { id: 'l4c3', title: 'مفتاح معدني من الحديد', options: ['يجذبه المغناطيس', 'لا يجذبه المغناطيس'], correct: 'يجذبه المغناطيس' }
        ];

        const l4MatchPairs = [
            { id: 'l4p1', left: 'الجاذبية', right: 'تسحب كل الأجسام نحو الأرض للأسفل' },
            { id: 'l4p2', left: 'الكتلة', right: 'ثابتة لا تتغير على الأرض أو القمر' },
            { id: 'l4p3', left: 'القوة المغناطيسية', right: 'تجذب الحديد وبعض المعادن عن بعد' }
        ];

        const l4State = { blanks: {}, mcq: {}, tf: {}, classify: {}, match: {}, selectedA: null };

        function toggleL4Sound() {
            isAudioEnabled = !isAudioEnabled;
            document.getElementById('l4SoundIcon').textContent = isAudioEnabled ? '🔊' : '🔇';
            document.getElementById('l4SoundLabel').textContent = isAudioEnabled ? 'الأصوات مفعّلة' : 'الأصوات مكتومة';
        }

        function playL4Applause() {
            playCheerAndApplause();
        }

        function updateL4Counter() {
            const count = Object.keys(l4State.blanks).length +
                Object.keys(l4State.mcq).length +
                Object.keys(l4State.tf).length +
                Object.keys(l4State.classify).length +
                Object.keys(l4State.match).length;
            const el = document.getElementById('l4AnsweredCount');
            if (el) el.textContent = count;
        }

        function renderL4Quiz() {
            document.getElementById('l4FillBlanksContainer').innerHTML = l4Blanks.map((item, i) => `
                <div id="card-${item.id}" class="bg-amber-50/50 rounded-2xl p-4 border-2 border-amber-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${i + 1}. ${item.before} <span id="slot-${item.id}" class="inline-block min-w-[100px] text-center bg-white px-3 py-0.5 rounded-lg border-2 border-dashed border-amber-400 text-amber-900">.......</span> ${item.after}</p>
                    <div class="flex flex-wrap gap-2.5">
                        ${item.options.map(opt => `<button type="button" onclick="pickL4('blanks','${item.id}','${opt}',this)" class="l4-option-chip l4-toy-btn bg-white border-2 border-slate-300 px-4 py-2 rounded-xl font-bold text-sm cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs sm:text-sm font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l4McqContainer').innerHTML = l4Mcq.map(item => `
                <div id="card-${item.id}" class="bg-sky-50/50 rounded-2xl p-4 border-2 border-sky-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${item.q}</p>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                        ${item.options.map(opt => `<button type="button" onclick="pickL4('mcq','${item.id}','${opt}',this)" class="l4-option-chip l4-toy-btn bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-sm text-right cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs sm:text-sm font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l4TfContainer').innerHTML = l4Tf.map(item => `
                <div id="card-${item.id}" class="bg-purple-50/50 rounded-2xl p-4 border-2 border-purple-100 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="flex-1">
                        <p class="font-extrabold text-slate-900 text-base">${item.text}</p>
                        <p id="fb-${item.id}" class="hidden mt-1 text-xs sm:text-sm font-extrabold"></p>
                    </div>
                    <div class="flex gap-2.5 shrink-0">
                        <button type="button" onclick="pickL4('tf','${item.id}','صح',this)" class="l4-option-chip l4-toy-btn bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-black text-emerald-700 cursor-pointer">صح ✔️</button>
                        <button type="button" onclick="pickL4('tf','${item.id}','خطأ',this)" class="l4-option-chip l4-toy-btn bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-black text-rose-700 cursor-pointer">خطأ ✖️</button>
                    </div>
                </div>
            `).join('');

            document.getElementById('l4ClassifyContainer').innerHTML = l4Classify.map(item => `
                <div id="card-${item.id}" class="bg-emerald-50/50 rounded-2xl p-4 border-2 border-emerald-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${item.title}</p>
                    <div class="flex flex-wrap gap-2">
                        ${item.options.map(opt => `<button type="button" onclick="pickL4('classify','${item.id}','${opt}',this)" class="l4-option-chip l4-toy-btn flex-1 bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-extrabold text-xs sm:text-sm cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs font-extrabold"></p>
                </div>
            `).join('');

            renderL4Match();
            updateL4Counter();
        }

        function pickL4(group, id, val, btn) {
            l4State[group][id] = val;
            if (group === 'blanks') {
                const slot = document.getElementById('slot-' + id);
                if (slot) slot.textContent = val;
            }
            const card = document.getElementById('card-' + id);
            card.querySelectorAll('.l4-option-chip').forEach(b => b.classList.remove('selected', 'l4-state-correct', 'l4-state-wrong'));
            btn.classList.add('selected');
            updateL4Counter();
        }

        function renderL4Match() {
            const colA = document.getElementById('l4MatchColA');
            const colB = document.getElementById('l4MatchColB');
            const sumEl = document.getElementById('l4MatchPairsSummary');

            colA.innerHTML = l4MatchPairs.map(p => {
                const isSel = l4State.selectedA === p.id;
                const paired = l4State.match[p.id];
                return `<button type="button" id="l4-a-${p.id}" onclick="selectL4A('${p.id}')" class="w-full text-right p-3.5 rounded-2xl border-2 font-extrabold text-sm cursor-pointer ${isSel ? 'border-amber-500 bg-amber-100 text-amber-950' : paired ? 'border-sky-500 bg-sky-50 text-sky-950' : 'border-slate-300 bg-white'}">${p.left} ${paired ? `🔗 (${paired})` : ''}</button>`;
            }).join('');

            const rights = [...l4MatchPairs].reverse();
            colB.innerHTML = rights.map(p => {
                const used = Object.values(l4State.match).includes(p.right);
                return `<button type="button" onclick="selectL4B('${p.right}')" class="w-full text-right p-3.5 rounded-2xl border-2 font-bold text-sm cursor-pointer ${used ? 'border-sky-300 bg-sky-50/70 text-sky-900' : 'border-slate-300 bg-white hover:bg-sky-50'}">${p.right}</button>`;
            }).join('');

            sumEl.innerHTML = Object.entries(l4State.match).map(([k, v]) => {
                const leftItem = l4MatchPairs.find(x => x.id === k);
                return `<span id="l4-pair-badge-${k}" class="bg-sky-100 text-sky-900 px-3 py-1 rounded-xl text-xs font-extrabold">${leftItem.left} ⬅️ ${v}</span>`;
            }).join('');
        }

        function selectL4A(id) {
            l4State.selectedA = (l4State.selectedA === id) ? null : id;
            renderL4Match();
        }

        function selectL4B(rightText) {
            if (!l4State.selectedA) {
                showGlobalToast('👆', 'اختر عبارة من العمود (أ) أولاً!');
                return;
            }
            for (const k in l4State.match) {
                if (l4State.match[k] === rightText) delete l4State.match[k];
            }
            l4State.match[l4State.selectedA] = rightText;
            l4State.selectedA = null;
            renderL4Match();
            updateL4Counter();
        }

        function gradeL4Quiz() {
            let score = 0;
            const total = 15;

            const evalGroup = (arr, group) => {
                arr.forEach(item => {
                    const card = document.getElementById('card-' + item.id);
                    const fb = document.getElementById('fb-' + item.id);
                    const ok = l4State[group][item.id] === item.correct;
                    if (ok) {
                        score++;
                        const sel = card.querySelector('.l4-option-chip.selected');
                        if (sel) sel.classList.add('l4-state-correct');
                        fb.textContent = '✔️ ممتاز! إجابة صحيحة.';
                        fb.className = 'mt-1.5 text-xs sm:text-sm font-extrabold text-emerald-700';
                    } else {
                        const sel = card.querySelector('.l4-option-chip.selected');
                        if (sel) sel.classList.add('l4-state-wrong');
                        fb.textContent = `❌ الإجابة الصحيحة: ${item.correct}`;
                        fb.className = 'mt-1.5 text-xs sm:text-sm font-extrabold text-rose-700';
                    }
                });
            };

            evalGroup(l4Blanks, 'blanks');
            evalGroup(l4Mcq, 'mcq');
            evalGroup(l4Tf, 'tf');
            evalGroup(l4Classify, 'classify');

            l4MatchPairs.forEach(p => {
                const badge = document.getElementById('l4-pair-badge-' + p.id);
                if (l4State.match[p.id] === p.right) {
                    score++;
                    if (badge) badge.className = 'bg-emerald-100 text-emerald-900 border border-emerald-400 px-3 py-1 rounded-xl text-xs font-extrabold';
                } else {
                    if (badge) badge.className = 'bg-rose-100 text-rose-900 border border-rose-400 px-3 py-1 rounded-xl text-xs font-extrabold';
                }
            });

            const banner = document.getElementById('l4ResultBanner');
            banner.classList.remove('hidden');
            document.getElementById('l4ResultTitle').textContent = `درجتك في عجائب القوى: ${score} من ${total}`;
            if (score >= 12) {
                document.getElementById('l4ResultEmoji').textContent = '🎉👏🌟';
                document.getElementById('l4ResultMessage').textContent = 'رائع يا محقق القوى الخفية! أتقنت الجاذبية والمغناطيسية بامتياز!';
                playCheerAndApplause();
                triggerConfetti();
            } else {
                document.getElementById('l4ResultEmoji').textContent = '🧲📖';
                document.getElementById('l4ResultMessage').textContent = 'أحسنت المحاولة! راجع الإجابات الحمراء وأعد المحاولة.';
                playGentleTryAgain();
            }
            banner.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }

        function resetL4Quiz() {
            l4State.blanks = {};
            l4State.mcq = {};
            l4State.tf = {};
            l4State.classify = {};
            l4State.match = {};
            l4State.selectedA = null;
            document.getElementById('l4ResultBanner').classList.add('hidden');
            renderL4Quiz();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // ==================== منطق الملف الخامس: مغامرة المغناطيس والكهرباء ====================
        function switchL5LessonPage(pageNum) {
            const p1 = document.getElementById('l5LessonPage1');
            const p2 = document.getElementById('l5LessonPage2');
            const t1 = document.getElementById('l5TabLesson1');
            const t2 = document.getElementById('l5TabLesson2');

            if (pageNum === 1) {
                p1.classList.remove('hidden');
                p2.classList.add('hidden');
                t1.className = 'btn-bounce px-5 py-3 rounded-2xl font-black text-sm sm:text-base flex items-center justify-center gap-2 cursor-pointer bg-gradient-to-l from-blue-600 to-indigo-600 text-white shadow-md';
                t2.className = 'btn-bounce px-5 py-3 rounded-2xl font-black text-sm sm:text-base flex items-center justify-center gap-2 cursor-pointer bg-white text-indigo-900 border-2 border-indigo-200 hover:bg-indigo-50';
            } else {
                p1.classList.add('hidden');
                p2.classList.remove('hidden');
                t2.className = 'btn-bounce px-5 py-3 rounded-2xl font-black text-sm sm:text-base flex items-center justify-center gap-2 cursor-pointer bg-gradient-to-l from-indigo-600 to-purple-600 text-white shadow-md';
                t1.className = 'btn-bounce px-5 py-3 rounded-2xl font-black text-sm sm:text-base flex items-center justify-center gap-2 cursor-pointer bg-white text-blue-900 border-2 border-blue-200 hover:bg-blue-50';
            }
        }

        function toggleL5Sound() {
            isAudioEnabled = !isAudioEnabled;
            document.getElementById('l5SoundIcon').textContent = isAudioEnabled ? '🔊' : '🔇';
            document.getElementById('l5SoundLabel').textContent = isAudioEnabled ? 'الأصوات مفعلة' : 'الأصوات مكتومة';
        }

        const l5Blanks = [
            { id: 'l5b1', before: 'تكون قوة المغناطيس أقوى ما يمكن عند', after: '.', options: ['القطبين', 'المنتصف', 'الخشب'], correct: 'القطبين' },
            { id: 'l5b2', before: 'القطبان المختلفان (N و S)', after: 'بينما المتطابقان يتنافران.', options: ['يتجاذبان', 'يتنافران', 'يذوبان'], correct: 'يتجاذبان' },
            { id: 'l5b3', before: 'يُصنع المغناطيس الكهربائي بلف سلك نحاسي معزول حول قطعة', after: 'وتوصيله ببطارية.', options: ['حديد', 'بلاستيك', 'زجاج'], correct: 'حديد' },
            { id: 'l5b4', before: 'عند فصل الكهرباء عن المغناطيس الكهربائي', after: 'مغناطيسيته فوراً.', options: ['يفقد', 'يضاعف', 'يحتفظ بـ'], correct: 'يفقد' }
        ];

        const l5Mcq = [
            { id: 'l5m1', q: '١. ما المعادن الثلاثة التي يجذبها المغناطيس بقوة؟', options: ['الحديد والنيكل والكوبالت', 'الخشب والبلاستيك والورق', 'النحاس والألمنيوم والذهب'], correct: 'الحديد والنيكل والكوبالت' },
            { id: 'l5m2', q: '٢. من الملاح المسلم الذي طوّر البوصلة البحرية قديماً؟', options: ['أحمد بن ماجد', 'ابن بطوطة', 'الحسن بن الهيثم'], correct: 'أحمد بن ماجد' },
            { id: 'l5m3', q: '٣. كيف نزيد من قوة المغناطيس الكهربائي؟', options: ['بزيادة عدد لفات السلك واستخدام بطارية أقوى', 'بتقريب النار منه', 'بطرقه بالمطرقة'], correct: 'بزيادة عدد لفات السلك واستخدام بطارية أقوى' },
            { id: 'l5m4', q: '٤. ما قاعدة السلامة المهمة عند تجربة المغناطيس الكهربائي؟', options: ['نستخدم بطاريات التجارب الصغيرة الآمنة فقط ونبتعد عن مقابس الجدار', 'نوصله بمقبس الكهرباء في الجدار', 'نترك السلك متصلاً لساعات طويلة'], correct: 'نستخدم بطاريات التجارب الصغيرة الآمنة فقط ونبتعد عن مقابس الجدار' }
        ];

        const l5Tf = [
            { id: 'l5tf1', text: '١. السقوط والطرق بقوة أو الحرارة الشديدة تضعف المغناطيس وتفقده خاصيته.', correct: 'صح' },
            { id: 'l5tf2', text: '٢. عند مرور تيار كهربائي في سلك يتولد حوله مجال مغناطيسي يحرك إبرة البوصلة.', correct: 'صح' },
            { id: 'l5tf3', text: '٣. المغناطيس الكهربائي يجذب البلاستيك والألمنيوم عند فرز النفايات.', correct: 'خطأ' },
            { id: 'l5tf4', text: '٤. إبرة البوصلة تشير دائماً نحو القطب الشمالي للأرض وتساعدنا في تحديد القبلة.', correct: 'صح' }
        ];

        const l5Classify = [
            { id: 'l5c1', title: 'مسمار حديدي ومشبك ورق', options: ['مادة مغناطيسية', 'مادة غير مغناطيسية'], correct: 'مادة مغناطيسية' },
            { id: 'l5c2', title: 'ملعقة خشبية وكوب بلاستيك', options: ['مادة مغناطيسية', 'مادة غير مغناطيسية'], correct: 'مادة غير مغناطيسية' },
            { id: 'l5c3', title: 'رافعة السيارات العملاقة في الميناء', options: ['مغناطيس كهربائي مؤقت', 'مغناطيس دائم طبيعي'], correct: 'مغناطيس كهربائي مؤقت' },
            { id: 'l5c4', title: 'إبرة البوصلة المغناطيسية', options: ['مغناطيس كهربائي مؤقت', 'مغناطيس دائم'], correct: 'مغناطيس دائم' }
        ];

        const l5Match = [
            { id: 'l5mt1', left: '١. تقريب قطب شمالي (N) من قطب شمالي (N)', options: ['يتنافران ويبتعدان عن بعضهما', 'يتجاذبان ويلتصقان', 'يفقد المغناطيس قوته'], correct: 'يتنافران ويبتعدان عن بعضهما' },
            { id: 'l5mt2', left: '٢. زيادة المسافة بين المغناطيس والمسمار', options: ['تضعف القوة المغناطيسية', 'تزداد القوة المغناطيسية', 'يتحول المسمار لخشب'], correct: 'تضعف القوة المغناطيسية' },
            { id: 'l5mt3', left: '٣. استخدام المغناطيس الكهربائي في فرز النفايات', options: ['يلتقط الحديد فقط ويفصله عن البلاستيك', 'يلتقط الورق والزجاج فقط', 'يذيب النفايات'], correct: 'يلتقط الحديد فقط ويفصله عن البلاستيك' }
        ];

        const l5Answers = {};

        function updateL5Counter() {
            const count = Object.keys(l5Answers).length;
            const el = document.getElementById('l5AnsweredCounter');
            if (el) el.textContent = `${count} / 19`;
        }

        function renderL5Quiz() {
            document.getElementById('l5FillBlanksContainer').innerHTML = l5Blanks.map((item, i) => `
                <div id="card-${item.id}" class="bg-amber-50/50 rounded-2xl p-4 border-2 border-amber-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${i + 1}. ${item.before} <span id="slot-${item.id}" class="inline-block min-w-[90px] text-center bg-white px-3 py-0.5 rounded-lg border-2 border-dashed border-amber-400 text-amber-900">.......</span> ${item.after}</p>
                    <div class="flex flex-wrap gap-2.5">
                        ${item.options.map(opt => `<button type="button" onclick="pickL5('${item.id}','${opt}','${item.correct}',this,true)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-4 py-2 rounded-xl font-bold text-sm cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs sm:text-sm font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l5McqContainer').innerHTML = l5Mcq.map(item => `
                <div id="card-${item.id}" class="bg-sky-50/50 rounded-2xl p-4 border-2 border-sky-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${item.q}</p>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                        ${item.options.map(opt => `<button type="button" onclick="pickL5('${item.id}','${opt}','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-sm text-right cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs sm:text-sm font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l5TfContainer').innerHTML = l5Tf.map(item => `
                <div id="card-${item.id}" class="bg-indigo-50/50 rounded-2xl p-4 border-2 border-indigo-100 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="flex-1">
                        <p class="font-extrabold text-slate-900 text-base">${item.text}</p>
                        <p id="fb-${item.id}" class="hidden mt-1 text-xs sm:text-sm font-extrabold"></p>
                    </div>
                    <div class="flex gap-2.5 shrink-0">
                        <button type="button" onclick="pickL5('${item.id}','صح','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-black text-emerald-700 cursor-pointer">صح ✔</button>
                        <button type="button" onclick="pickL5('${item.id}','خطأ','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-black text-rose-700 cursor-pointer">خطأ ✘</button>
                    </div>
                </div>
            `).join('');

            document.getElementById('l5ClassifyContainer').innerHTML = l5Classify.map(item => `
                <div id="card-${item.id}" class="bg-emerald-50/50 rounded-2xl p-4 border-2 border-emerald-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${item.title}</p>
                    <div class="flex flex-wrap gap-2">
                        ${item.options.map(opt => `<button type="button" onclick="pickL5('${item.id}','${opt}','${item.correct}',this,false)" class="option-btn btn-bounce flex-1 bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-extrabold text-xs sm:text-sm cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l5MatchContainer').innerHTML = l5Match.map(item => `
                <div id="card-${item.id}" class="bg-purple-50/50 rounded-2xl p-4 border-2 border-purple-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${item.left}</p>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
                        ${item.options.map(opt => `<button type="button" onclick="pickL5('${item.id}','${opt}','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-2.5 rounded-xl font-bold text-xs sm:text-sm text-right cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs font-extrabold"></p>
                </div>
            `).join('');

            updateL5Counter();
        }

        function pickL5(id, val, correct, btn, isBlank) {
            l5Answers[id] = val;
            if (isBlank) {
                const slot = document.getElementById('slot-' + id);
                if (slot) slot.textContent = val;
            }
            const card = document.getElementById('card-' + id);
            card.querySelectorAll('.option-btn').forEach(b => b.classList.remove('selected', 'correct-ans', 'wrong-ans'));
            btn.classList.add('selected');
            if (val === correct) {
                playCheerAndApplause();
            }
            updateL5Counter();
        }

        function gradeAllL5Questions() {
            const allItems = [...l5Blanks, ...l5Mcq, ...l5Tf, ...l5Classify, ...l5Match];
            let score = 0;
            const total = allItems.length;

            allItems.forEach(item => {
                const card = document.getElementById('card-' + item.id);
                const fb = document.getElementById('fb-' + item.id);
                const ok = l5Answers[item.id] === item.correct;
                const sel = card.querySelector('.option-btn.selected');

                if (ok) {
                    score++;
                    if (sel) sel.classList.add('correct-ans');
                    fb.textContent = '✔️ أحسنت يا بطل! إجابة صحيحة.';
                    fb.className = 'mt-1.5 text-xs sm:text-sm font-extrabold text-emerald-700';
                } else {
                    if (sel) sel.classList.add('wrong-ans');
                    fb.textContent = `❌ الإجابة الصحيحة: ${item.correct}`;
                    fb.className = 'mt-1.5 text-xs sm:text-sm font-extrabold text-rose-700';
                }
            });

            const resBox = document.getElementById('l5ResultBox');
            resBox.classList.remove('hidden');
            document.getElementById('l5ResultScoreText').textContent = `درجتك: ${score} من ${total}`;

            if (score >= 15) {
                document.getElementById('l5ResultEmoji').textContent = '⚡🏆👏';
                document.getElementById('l5ResultTitle').textContent = 'بطل المغناطيس والكهرباء!';
                document.getElementById('l5ResultMessage').textContent = 'ما شاء الله! نتيجة مبهرة في التفاعلات المغناطيسية والمغناطيس الكهربائي!';
                playCheerAndApplause();
                triggerConfetti();
            } else {
                document.getElementById('l5ResultEmoji').textContent = '🔋📖';
                document.getElementById('l5ResultTitle').textContent = 'محاولة طيبة يا بطل!';
                document.getElementById('l5ResultMessage').textContent = 'راجع الملخص في الأعلى والإجابات المحددة بالأحمر ثم حاول مجدداً.';
                playGentleTryAgain();
            }
            resBox.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }

        function resetAllL5Questions() {
            for (const k in l5Answers) delete l5Answers[k];
            document.getElementById('l5ResultBox').classList.add('hidden');
            renderL5Quiz();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // ==================== منطق الملف السادس: أبطال القوة الخفية ====================
        const l6Blanks = [
            { id: 'l6b1', before: 'المنطقة المحيطة بالمغناطيس وتظهر فيها آثار قوته المغناطيسية تسمى', after: '.', options: ['المجال المغناطيسي', 'الجاذبية الأرضية', 'مقاومة الهواء'], correct: 'المجال المغناطيسي' },
            { id: 'l6b2', before: 'نستخدم', after: 'لرؤية شكل خطوط المجال المغناطيسي الخفية بوضوح.', options: ['برادة الحديد', 'رمل الشاطئ', 'سكر ناعم'], correct: 'برادة الحديد' },
            { id: 'l6b3', before: 'تتقارب خطوط المجال المغناطيسي وتكون أقوى ما يمكن عند', after: '.', options: ['القطبين (N و S)', 'منتصف المغناطيس', 'بعيداً عن المغناطيس'], correct: 'القطبين (N و S)' },
            { id: 'l6b4', before: 'الأضواء الملونة الساحرة التي تظهر في السماء قرب القطبين تسمى', after: '.', options: ['الشفق القطبي', 'قوس المطر', 'البرق'], correct: 'الشفق القطبي' }
        ];

        const l6Mcq = [
            { id: 'l6m1', q: '١. من أين تخرج خطوط المجال المغناطيسي وإلى أين تتجه خارج المغناطيس؟', options: ['من القطب الشمالي (N) إلى القطب الجنوبي (S)', 'من المنتصف إلى الخارج فقط', 'لا تتحرك أبداً'], correct: 'من القطب الشمالي (N) إلى القطب الجنوبي (S)' },
            { id: 'l6m2', q: '٢. ما فائدة المجال المغناطيسي للأرض؟', options: ['يعمل كدرع واقٍ يحمينا من الجسيمات الشمسية والإشعاعات الكونية الضارة', 'يجعل الماء يتبخر بسرعة', 'يوقف دوران الأرض'], correct: 'يعمل كدرع واقٍ يحمينا من الجسيمات الشمسية والإشعاعات الكونية الضارة' },
            { id: 'l6m3', q: '٣. متى يقفز مشبك الورق الحديدي نحو المغناطيس؟', options: ['عندما يدخل حدود المجال المغناطيسي', 'عندما يكون في غرفة أخرى بعيدة', 'إذا كان مصنوعاً من البلاستيك'], correct: 'عندما يدخل حدود المجال المغناطيسي' },
            { id: 'l6m4', q: '٤. كيف تتوزع برادة الحديد حول قضيب مغناطيسي؟', options: ['تنتظم في خطوط منحنية تصل بين القطبين', 'تتجمع في زاوية واحدة فقط', 'تطير في السقف'], correct: 'تنتظم في خطوط منحنية تصل بين القطبين' }
        ];

        const l6Tf = [
            { id: 'l6tf1', text: '١. يمكننا رؤية المجال المغناطيسي بالعين المجردة مباشرة دون برادة حديد أو بوصلة.', correct: 'خطأ' },
            { id: 'l6tf2', text: '٢. تضعف قوة المجال المغناطيسي كلما ابتعدنا عن المغناطيس.', correct: 'صح' },
            { id: 'l6tf3', text: '٣. للكرة الأرضية مجال مغناطيسي ضخم يحمي الكائنات الحية.', correct: 'صح' },
            { id: 'l6tf4', text: '٤. القطب الشمالي (N) يتنافر مع القطب الجنوبي (S).', correct: 'خطأ' }
        ];

        const l6Classify = [
            { id: 'l6c1', title: 'تقريب قطب (N) من قطب (S)', options: ['تجاذب', 'تنافر'], correct: 'تجاذب' },
            { id: 'l6c2', title: 'تقريب قطب (N) من قطب (N)', options: ['تجاذب', 'تنافر'], correct: 'تنافر' },
            { id: 'l6c3', title: 'مسمار حديدي على بعد ١ سم من مغناطيس قوي', options: ['داخل المجال المغناطيسي', 'خارج المجال المغناطيسي'], correct: 'داخل المجال المغناطيسي' },
            { id: 'l6c4', title: 'مسمار حديدي على بعد ١٠ أمتار من مغناطيس صغير', options: ['داخل المجال المغناطيسي', 'خارج المجال المغناطيسي'], correct: 'خارج المجال المغناطيسي' }
        ];

        const l6MatchPairs = [
            { id: 'l6p1', left: 'المجال المغناطيسي', right: 'منطقة تحيط بالمغناطيس تظهر فيها قوته' },
            { id: 'l6p2', left: 'برادة الحديد', right: 'حبيبات دقيقة تكشف شكل خطوط المجال' },
            { id: 'l6p3', left: 'درع الأرض المغناطيسي', right: 'يصد الإشعاعات والجسيمات الشمسية الضارة' },
            { id: 'l6p4', left: 'الشفق القطبي', right: 'أضواء ملونة جميلة تظهر قرب القطبين' }
        ];

        const l6Solved = new Set();
        let l6SelectedLeft = null;

        function updateL6Score() {
            const s = l6Solved.size;
            document.getElementById('l6ScoreDisplay').textContent = `${s} / 20`;
            document.getElementById('l6FinalScoreText').textContent = `${s} من 20`;
            if (s === 20) {
                document.getElementById('l6TrophyIcon').textContent = '🏆🎉👏';
                document.getElementById('l6FinalSummaryText').textContent = 'مبارك يا بطل العلوم! حصلت على العلامة الكاملة (٢٠/٢٠) في مغامرة المجال المغناطيسي!';
                triggerConfetti();
            }
        }

        function handleL6Choice(id, chosen, correct, btn, isBlank) {
            const card = document.getElementById('card-' + id);
            const fb = document.getElementById('fb-' + id);
            card.querySelectorAll('.option-btn').forEach(b => b.classList.remove('correct-ans', 'wrong-ans'));

            if (chosen === correct) {
                btn.classList.add('correct-ans');
                if (isBlank) {
                    const slot = document.getElementById('slot-' + id);
                    if (slot) slot.textContent = chosen;
                }
                fb.textContent = '✔️ أحسنت يا بطل القوة الخفية!';
                fb.className = 'mt-1.5 text-xs sm:text-sm font-extrabold text-emerald-700';
                l6Solved.add(id);
                playCheerAndApplause();
                updateL6Score();
            } else {
                btn.classList.add('wrong-ans');
                fb.textContent = '❌ حاول مرة أخرى يا بطل!';
                fb.className = 'mt-1.5 text-xs sm:text-sm font-extrabold text-rose-700';
                playGentleTryAgain();
            }
        }

        function renderL6Quiz() {
            document.getElementById('l6FillBlanksContainer').innerHTML = l6Blanks.map((item, i) => `
                <div id="card-${item.id}" class="bg-sky-50/50 rounded-2xl p-4 border-2 border-sky-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${i + 1}. ${item.before} <span id="slot-${item.id}" class="inline-block min-w-[115px] text-center bg-white px-3 py-0.5 rounded-lg border-2 border-dashed border-sky-400 text-sky-900">.......</span> ${item.after}</p>
                    <div class="flex flex-wrap gap-2.5">
                        ${item.options.map(opt => `<button type="button" onclick="handleL6Choice('${item.id}','${opt}','${item.correct}',this,true)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-4 py-2 rounded-xl font-bold text-sm cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs sm:text-sm font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l6McqContainer').innerHTML = l6Mcq.map(item => `
                <div id="card-${item.id}" class="bg-amber-50/50 rounded-2xl p-4 border-2 border-amber-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${item.q}</p>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                        ${item.options.map(opt => `<button type="button" onclick="handleL6Choice('${item.id}','${opt}','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-sm text-right cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs sm:text-sm font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l6TfContainer').innerHTML = l6Tf.map(item => `
                <div id="card-${item.id}" class="bg-emerald-50/50 rounded-2xl p-4 border-2 border-emerald-100 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="flex-1">
                        <p class="font-extrabold text-slate-900 text-base">${item.text}</p>
                        <p id="fb-${item.id}" class="hidden mt-1 text-xs sm:text-sm font-extrabold"></p>
                    </div>
                    <div class="flex gap-2.5 shrink-0">
                        <button type="button" onclick="handleL6Choice('${item.id}','صح','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-black text-emerald-700 cursor-pointer">✔️ صح</button>
                        <button type="button" onclick="handleL6Choice('${item.id}','خطأ','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-black text-rose-700 cursor-pointer">❌ خطأ</button>
                    </div>
                </div>
            `).join('');

            document.getElementById('l6ClassifyContainer').innerHTML = l6Classify.map(item => `
                <div id="card-${item.id}" class="bg-purple-50/50 rounded-2xl p-4 border-2 border-purple-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${item.title}</p>
                    <div class="flex flex-wrap gap-2">
                        ${item.options.map(opt => `<button type="button" onclick="handleL6Choice('${item.id}','${opt}','${item.correct}',this,false)" class="option-btn btn-bounce flex-1 bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-extrabold text-xs sm:text-sm cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs font-extrabold"></p>
                </div>
            `).join('');

            renderL6MatchCols();
        }

        function renderL6MatchCols() {
            const leftCol = document.getElementById('l6MatchLeftCol');
            const rightCol = document.getElementById('l6MatchRightCol');

            leftCol.innerHTML = l6MatchPairs.map(p => {
                const done = l6Solved.has(p.id);
                const active = l6SelectedLeft === p.id;
                return `<button type="button" onclick="pickL6Left('${p.id}')" ${done ? 'disabled' : ''} class="w-full text-right p-3.5 rounded-2xl border-2 font-extrabold text-sm transition-all cursor-pointer ${done ? 'border-emerald-500 bg-emerald-100 text-emerald-950' : active ? 'border-amber-500 bg-amber-100 text-amber-950 scale-[1.02]' : 'border-slate-300 bg-white hover:bg-rose-50'}">${done ? '✔️ ' : ''}${p.left}</button>`;
            }).join('');

            const shuffled = [...l6MatchPairs].sort((a, b) => a.right.localeCompare(b.right));
            rightCol.innerHTML = shuffled.map(p => {
                const done = l6Solved.has(p.id);
                return `<button type="button" onclick="pickL6Right('${p.id}')" ${done ? 'disabled' : ''} class="w-full text-right p-3.5 rounded-2xl border-2 font-bold text-sm transition-all cursor-pointer ${done ? 'border-emerald-500 bg-emerald-100 text-emerald-950' : 'border-slate-300 bg-white hover:bg-indigo-50'}">${done ? '✔️ ' : ''}${p.right}</button>`;
            }).join('');
        }

        function pickL6Left(id) {
            if (l6Solved.has(id)) return;
            l6SelectedLeft = (l6SelectedLeft === id) ? null : id;
            renderL6MatchCols();
        }

        function pickL6Right(rightId) {
            if (!l6SelectedLeft) {
                showGlobalToast('👆', 'اختر مفهوماً من العمود الأول أولاً!');
                return;
            }
            if (l6SelectedLeft === rightId) {
                l6Solved.add(rightId);
                l6SelectedLeft = null;
                playCheerAndApplause();
                updateL6Score();
                renderL6MatchCols();
            } else {
                playGentleTryAgain();
                showGlobalToast('🤔', 'ليست هذه البطاقة المناسبة، حاول مرة أخرى!');
            }
        }

        function resetL6Quiz() {
            l6Solved.clear();
            l6SelectedLeft = null;
            document.getElementById('l6TrophyIcon').textContent = '🏆';
            document.getElementById('l6FinalSummaryText').textContent = 'أجب عن جميع الأسئلة الـ 20 لتحصل على وسام بطل المجال المغناطيسي!';
            updateL6Score();
            renderL6Quiz();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // ==================== منطق الملف السابع: مغامرة المغانط في حياتنا ====================
        const l7Blanks = [
            { id: 'l7b1', before: 'يوجد مغناطيس داخل باب', after: 'ليحافظ على إغلاقها بإحكام وحفظ الطعام بارداً.', options: ['الثلاجة', 'النافذة الزجاجية', 'الوسادة'], correct: 'الثلاجة' },
            { id: 'l7b2', before: 'تستخدم السماعات ومكبرات الصوت المغناطيس لتحويل الكهرباء إلى', after: '.', options: ['صوت', 'ماء', 'رمل'], correct: 'صوت' },
            { id: 'l7b3', before: 'تستعين', after: 'المهاجرة بالمجال المغناطيسي للأرض لتعرف طريقها دون أن تضيع.', options: ['الطيور والأسماك', 'الأشجار', 'الصخور'], correct: 'الطيور والأسماك' },
            { id: 'l7b4', before: 'يُستخدم مغناطيس صغير في', after: 'لإغلاقها بسهولة دون أزرار معقدة.', options: ['بعض الحقائب والمحافظ', 'كوب الماء', 'الورقة'], correct: 'بعض الحقائب والمحافظ' }
        ];

        const l7Mcq = [
            { id: 'l7m1', q: '١. أي جهاز منزلي يحتوي على محرك كهربائي بداخله مغناطيس ليدور؟', options: ['المروحة الكهربائية والخلاط', 'الوسادة القطنية', 'الكرسي الخشبي'], correct: 'المروحة الكهربائية والخلاط' },
            { id: 'l7m2', q: '٢. كيف نثبت الأوراق والرسومات الجميلة على باب الثلاجة المعدني؟', options: ['باستخدام مغناطيسات الزينة', 'بوضعها في الهواء', 'باستخدام الماء'], correct: 'باستخدام مغناطيسات الزينة' },
            { id: 'l7m3', q: '٣. ما الأداة التي يستخدمها البحار والمسافر لتحديد الاتجاهات الأربعة؟', options: ['البوصلة المغناطيسية', 'المسطرة البلاستيكية', 'الممحاة'], correct: 'البوصلة المغناطيسية' },
            { id: 'l7m4', q: '٤. لماذا لا تلتصق قطعة المغناطيس بباب خزانة خشبي؟', options: ['لأن الخشب مادة غير مغناطيسية', 'لأن الخشب ثقيل جداً', 'لأن المغناطيس بارد'], correct: 'لأن الخشب مادة غير مغناطيسية' }
        ];

        const l7Tf = [
            { id: 'l7tf1', text: '١. توجد مغانط داخل السماعات وسماعات الأذن لإنتاج الصوت.', correct: 'صح' },
            { id: 'l7tf2', text: '٢. الطيور المهاجرة تستخدم خرائط ورقية في السماء لتعرف اتجاهها.', correct: 'خطأ' },
            { id: 'l7tf3', text: '٣. القطارات المغناطيسية السريعة تعتمد على المغانط في حركتها.', correct: 'صح' },
            { id: 'l7tf4', text: '٤. المغناطيس يجذب العملات البلاستيكية والأوراق النقدية.', correct: 'خطأ' }
        ];

        const l7Classify = [
            { id: 'l7c1', title: 'باب الثلاجة المعدني ومفك البراغي الحديدي', options: ['يجذبه المغناطيس', 'لا يجذبه المغناطيس'], correct: 'يجذبه المغناطيس' },
            { id: 'l7c2', title: 'قلم رصاص خشبي وكرة مطاطية', options: ['يجذبه المغناطيس', 'لا يجذبه المغناطيس'], correct: 'لا يجذبه المغناطيس' },
            { id: 'l7c3', title: 'قطب شمالي (N) يقترب من قطب جنوبي (S)', options: ['تجاذب', 'تنافر'], correct: 'تجاذب' },
            { id: 'l7c4', title: 'قطب جنوبي (S) يقترب من قطب جنوبي (S)', options: ['تجاذب', 'تنافر'], correct: 'تنافر' }
        ];

        const l7Match = [
            { id: 'l7mt1', left: '١. مغناطيس باب الثلاجة', correct: 'يُبقي الباب مغلقاً بإحكام لحفظ البرودة', options: ['يُبقي الباب مغلقاً بإحكام لحفظ البرودة', 'يُنتج الصوت والموسيقى', 'يحدد اتجاه الشمال والقبلة', 'يرفع السيارات الحديدية الثقيلة', 'يغلق الحقيبة بسهولة'] },
            { id: 'l7mt2', left: '٢. السماعة الكهربائية', correct: 'يُنتج الصوت والموسيقى', options: ['يُبقي الباب مغلقاً بإحكام لحفظ البرودة', 'يُنتج الصوت والموسيقى', 'يحدد اتجاه الشمال والقبلة', 'يرفع السيارات الحديدية الثقيلة', 'يغلق الحقيبة بسهولة'] },
            { id: 'l7mt3', left: '٣. البوصلة', correct: 'يحدد اتجاه الشمال والقبلة', options: ['يُبقي الباب مغلقاً بإحكام لحفظ البرودة', 'يُنتج الصوت والموسيقى', 'يحدد اتجاه الشمال والقبلة', 'يرفع السيارات الحديدية الثقيلة', 'يغلق الحقيبة بسهولة'] },
            { id: 'l7mt4', left: '٤. رافعة الخردة المغناطيسية', correct: 'يرفع السيارات الحديدية الثقيلة', options: ['يُبقي الباب مغلقاً بإحكام لحفظ البرودة', 'يُنتج الصوت والموسيقى', 'يحدد اتجاه الشمال والقبلة', 'يرفع السيارات الحديدية الثقيلة', 'يغلق الحقيبة بسهولة'] },
            { id: 'l7mt5', left: '٥. الزر المغناطيسي في الحقيبة', correct: 'يغلق الحقيبة بسهولة', options: ['يُبقي الباب مغلقاً بإحكام لحفظ البرودة', 'يُنتج الصوت والموسيقى', 'يحدد اتجاه الشمال والقبلة', 'يرفع السيارات الحديدية الثقيلة', 'يغلق الحقيبة بسهولة'] }
        ];

        const l7Solved = new Set();

        function updateL7Score() {
            const s = l7Solved.size;
            document.getElementById('l7ScoreBadge').textContent = `${s} / 21`;
            document.getElementById('l7FinalScoreText').textContent = `${s} من 21`;
            if (s === 21) {
                document.getElementById('l7CelebrationBadge').classList.remove('hidden');
                document.getElementById('l7FinalEncouragement').textContent = 'رائع يا بطل! اكتشفت جميع أسرار المغانط في حياتنا وحصلت على الدرجة الكاملة!';
                triggerConfetti();
            }
        }

        function handleL7Choice(id, val, correct, btn, isBlank) {
            const card = document.getElementById('card-' + id);
            const fb = document.getElementById('fb-' + id);
            card.querySelectorAll('.option-btn').forEach(b => b.classList.remove('correct-ans', 'wrong-ans'));

            if (val === correct) {
                btn.classList.add('correct-ans');
                if (isBlank) {
                    const slot = document.getElementById('slot-' + id);
                    if (slot) slot.textContent = val;
                }
                fb.textContent = '✔️ ممتاز يا بطل! إجابة صحيحة.';
                fb.className = 'mt-1.5 text-xs sm:text-sm font-extrabold text-emerald-700';
                l7Solved.add(id);
                playCheerAndApplause();
                updateL7Score();
            } else {
                btn.classList.add('wrong-ans');
                fb.textContent = '❌ جرب خياراً آخر يا بطل!';
                fb.className = 'mt-1.5 text-xs sm:text-sm font-extrabold text-rose-700';
                playGentleTryAgain();
            }
        }

        function handleL7Select(id, val, correct, sel) {
            const fb = document.getElementById('fb-' + id);
            if (!val) return;
            if (val === correct) {
                sel.className = 'l7-select bg-emerald-50 border-2 border-emerald-500 rounded-xl px-4 py-2.5 font-bold text-emerald-900 w-full md:w-1/2';
                fb.textContent = '✔️ أحسنت!';
                fb.className = 'text-xs font-extrabold text-emerald-700';
                l7Solved.add(id);
                playCheerAndApplause();
                updateL7Score();
            } else {
                sel.className = 'l7-select bg-rose-50 border-2 border-rose-500 rounded-xl px-4 py-2.5 font-bold text-rose-900 w-full md:w-1/2';
                fb.textContent = '❌ اختر وظيفة أخرى';
                fb.className = 'text-xs font-extrabold text-rose-700';
                playGentleTryAgain();
            }
        }

        function renderL7Quiz() {
            document.getElementById('l7BlanksContainer').innerHTML = l7Blanks.map((item, i) => `
                <div id="card-${item.id}" class="bg-amber-50/50 rounded-2xl p-4 border-2 border-amber-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${i + 1}. ${item.before} <span id="slot-${item.id}" class="inline-block min-w-[110px] text-center bg-white px-3 py-0.5 rounded-lg border-2 border-dashed border-amber-400 text-amber-900">.......</span> ${item.after}</p>
                    <div class="flex flex-wrap gap-2.5">
                        ${item.options.map(opt => `<button type="button" onclick="handleL7Choice('${item.id}','${opt}','${item.correct}',this,true)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-4 py-2 rounded-xl font-bold text-sm cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs sm:text-sm font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l7McqContainer').innerHTML = l7Mcq.map(item => `
                <div id="card-${item.id}" class="bg-sky-50/50 rounded-2xl p-4 border-2 border-sky-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${item.q}</p>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                        ${item.options.map(opt => `<button type="button" onclick="handleL7Choice('${item.id}','${opt}','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-sm text-right cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs sm:text-sm font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l7TfContainer').innerHTML = l7Tf.map(item => `
                <div id="card-${item.id}" class="bg-emerald-50/50 rounded-2xl p-4 border-2 border-emerald-100 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="flex-1">
                        <p class="font-extrabold text-slate-900 text-base">${item.text}</p>
                        <p id="fb-${item.id}" class="hidden mt-1 text-xs sm:text-sm font-extrabold"></p>
                    </div>
                    <div class="flex gap-2.5 shrink-0">
                        <button type="button" onclick="handleL7Choice('${item.id}','صح','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-black text-emerald-700 cursor-pointer">صح ✔</button>
                        <button type="button" onclick="handleL7Choice('${item.id}','خطأ','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-black text-rose-700 cursor-pointer">خطأ ✘</button>
                    </div>
                </div>
            `).join('');

            document.getElementById('l7ClassifyContainer').innerHTML = l7Classify.map(item => `
                <div id="card-${item.id}" class="bg-purple-50/50 rounded-2xl p-4 border-2 border-purple-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${item.title}</p>
                    <div class="flex flex-wrap gap-2">
                        ${item.options.map(opt => `<button type="button" onclick="handleL7Choice('${item.id}','${opt}','${item.correct}',this,false)" class="option-btn btn-bounce flex-1 bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-extrabold text-xs sm:text-sm cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l7MatchContainer').innerHTML = l7Match.map(item => `
                <div class="bg-rose-50/50 rounded-2xl p-4 border-2 border-rose-100 flex flex-col md:flex-row md:items-center justify-between gap-3">
                    <span class="font-extrabold text-rose-950 text-base">${item.left}</span>
                    <select onchange="handleL7Select('${item.id}', this.value, '${item.correct}', this)" class="l7-select bg-white border-2 border-rose-300 rounded-xl px-4 py-2.5 font-bold text-slate-700 w-full md:w-1/2">
                        <option value="">-- اختر الفائدة المناسبة --</option>
                        ${item.options.map(o => `<option value="${o}">${o}</option>`).join('')}
                    </select>
                    <span id="fb-${item.id}" class="hidden text-xs font-extrabold"></span>
                </div>
            `).join('');
        }

        function resetL7Quiz() {
            l7Solved.clear();
            document.getElementById('l7CelebrationBadge').classList.add('hidden');
            document.getElementById('l7FinalEncouragement').textContent = 'أكمل جميع الأسئلة لتحصل على تهنئة فرقان وفاطمة وتسمع تصفيق النجاح!';
            updateL7Score();
            renderL7Quiz();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // ==================== منطق الملف الثامن: مغامرة مباحث الفقاريات ====================
        const l8Blanks = [
            { id: 'l8b1', before: 'الحيوانات التي تمتلك عموداً فقرياً يدعم جسمها تسمى', after: '.', options: ['الفقاريات', 'اللافقاريات', 'النباتات'], correct: 'الفقاريات' },
            { id: 'l8b2', before: 'تتنفس الأسماك تحت الماء باستخدام', after: 'وتتحرك بواسطة الزعانف.', options: ['الخياشيم', 'الرئتين', 'الريش'], correct: 'الخياشيم' },
            { id: 'l8b3', before: 'تبدأ', after: 'حياتها في الماء وتتنفس بالخياشيم، ثم تعيش على اليابسة وتتنفس بالرئتين.', options: ['البرمائيات', 'الطيور', 'الأسماك'], correct: 'البرمائيات' },
            { id: 'l8b4', before: 'تُرضع', after: 'صغارها الحليب ويغطي جسمها الشعر أو الفرو أو الصوف.', options: ['الثدييات', 'الزواحف', 'الأسماك'], correct: 'الثدييات' }
        ];

        const l8Mcq = [
            { id: 'l8m1', q: '١. أي مجموعة من الفقاريات يغطي جسمها الريش ولها منقار وجناحان؟', options: ['الطيور', 'الزواحف', 'البرمائيات'], correct: 'الطيور' },
            { id: 'l8m2', q: '٢. ما الذي يغطي أجسام معظم الزواحف مثل السلحفاة والتمساح؟', options: ['حراشف جافة أو صفائح صلبة', 'ريش ملون', 'فرو كثيف'], correct: 'حراشف جافة أو صفائح صلبة' },
            { id: 'l8m3', q: '٣. أي الحيوانات التالية يُعد من الثدييات رغم أنه يعيش في البحر؟', options: ['الحوت والدلفين', 'سمكة القرش', 'الأخطبوط'], correct: 'الحوت والدلفين' },
            { id: 'l8m4', q: '٤. أي الكائنات التالية يُعد من اللافقاريات (ليس له عمود فقري)؟', options: ['الفراشة والنحلة', 'القطة والجمل', 'الصقر والحمامة'], correct: 'الفراشة والنحلة' }
        ];

        const l8Tf = [
            { id: 'l8tf1', text: '١. الخفاش من الثدييات لأنه يلد ويرضع صغاره الحليب ويغطي جسمه الشعر.', correct: 'صح' },
            { id: 'l8tf2', text: '٢. الضفدع والسمندل من أمثلة البرمائيات ذات الجلد الرطب.', correct: 'صح' },
            { id: 'l8tf3', text: '٣. جميع الطيور تستطيع الطيران في السماء مثل النعامة والبطريق.', correct: 'خطأ' },
            { id: 'l8tf4', text: '٤. الأسماك يغطي جسمها القشور وتضع البيض في الماء.', correct: 'صح' },
            { id: 'l8tf5', text: '٥. الثعبان والتمساح من مجموعة البرمائيات.', correct: 'خطأ' }
        ];

        const l8Classify = [
            { id: 'l8c1', title: 'سمكة السلمون وسمكة القرش 🦈', options: ['الأسماك', 'الثدييات', 'الطيور'], correct: 'الأسماك' },
            { id: 'l8c2', title: 'الضفدع الأخضر 🐸', options: ['البرمائيات', 'الزواحف', 'الأسماك'], correct: 'البرمائيات' },
            { id: 'l8c3', title: 'السلحفاة والتمساح 🐊', options: ['الزواحف', 'الطيور', 'الثدييات'], correct: 'الزواحف' },
            { id: 'l8c4', title: 'الجمل والخروف والدلفين 🐪', options: ['الثدييات', 'الأسماك', 'الزواحف'], correct: 'الثدييات' }
        ];

        const l8Match = [
            { id: 'l8mt1', left: '١. الأسماك 🐟', correct: 'تتنفس بالخياشيم ويغطيها القشور', options: ['تتنفس بالخياشيم ويغطيها القشور', 'تعيش في الماء واليابسة وجلدها رطب', 'يغطيها حراشف جافة وتتنفس بالرئتين', 'يغطيها الريش ولها منقار', 'تلد وترضع صغارها الحليب'] },
            { id: 'l8mt2', left: '٢. البرمائيات 🐸', correct: 'تعيش في الماء واليابسة وجلدها رطب', options: ['تتنفس بالخياشيم ويغطيها القشور', 'تعيش في الماء واليابسة وجلدها رطب', 'يغطيها حراشف جافة وتتنفس بالرئتين', 'يغطيها الريش ولها منقار', 'تلد وترضع صغارها الحليب'] },
            { id: 'l8mt3', left: '٣. الزواحف 🐢', correct: 'يغطيها حراشف جافة وتتنفس بالرئتين', options: ['تتنفس بالخياشيم ويغطيها القشور', 'تعيش في الماء واليابسة وجلدها رطب', 'يغطيها حراشف جافة وتتنفس بالرئتين', 'يغطيها الريش ولها منقار', 'تلد وترضع صغارها الحليب'] },
            { id: 'l8mt4', left: '٤. الطيور 🦅', correct: 'يغطيها الريش ولها منقار', options: ['تتنفس بالخياشيم ويغطيها القشور', 'تعيش في الماء واليابسة وجلدها رطب', 'يغطيها حراشف جافة وتتنفس بالرئتين', 'يغطيها الريش ولها منقار', 'تلد وترضع صغارها الحليب'] },
            { id: 'l8mt5', left: '٥. الثدييات 🐑', correct: 'تلد وترضع صغارها الحليب', options: ['تتنفس بالخياشيم ويغطيها القشور', 'تعيش في الماء واليابسة وجلدها رطب', 'يغطيها حراشف جافة وتتنفس بالرئتين', 'يغطيها الريش ولها منقار', 'تلد وترضع صغارها الحليب'] }
        ];

        const l8Solved = new Set();

        function updateL8Score() {
            const s = l8Solved.size;
            document.getElementById('l8ScoreBadge').textContent = `${s} / 22`;
            document.getElementById('l8FinalScoreText').textContent = `${s} من 22`;
            if (s === 22) {
                document.getElementById('l8CelebrationBadge').classList.remove('hidden');
                document.getElementById('l8FinalEncouragement').textContent = 'مذهل يا محقق الفقاريات! أتقنت مجموعات الحيوانات الخمس وحصلت على العلامة الكاملة!';
                triggerConfetti();
            }
        }

        function handleL8Choice(id, val, correct, btn, isBlank) {
            const card = document.getElementById('card-' + id);
            const fb = document.getElementById('fb-' + id);
            card.querySelectorAll('.option-btn').forEach(b => b.classList.remove('correct-ans', 'wrong-ans'));

            if (val === correct) {
                btn.classList.add('correct-ans');
                if (isBlank) {
                    const slot = document.getElementById('slot-' + id);
                    if (slot) slot.textContent = val;
                }
                fb.textContent = '✔️ ممتاز يا محقق الفقاريات! إجابة صحيحة.';
                fb.className = 'mt-1.5 text-xs sm:text-sm font-extrabold text-emerald-700';
                l8Solved.add(id);
                playCheerAndApplause();
                updateL8Score();
            } else {
                btn.classList.add('wrong-ans');
                fb.textContent = '❌ حاول مرة أخرى يا بطل!';
                fb.className = 'mt-1.5 text-xs sm:text-sm font-extrabold text-rose-700';
                playGentleTryAgain();
            }
        }

        function handleL8Select(id, val, correct, sel) {
            const fb = document.getElementById('fb-' + id);
            if (!val) return;
            if (val === correct) {
                sel.className = 'l8-select bg-emerald-50 border-2 border-emerald-500 rounded-xl px-4 py-2.5 font-bold text-emerald-900 w-full md:w-1/2';
                fb.textContent = '✔️ أحسنت!';
                fb.className = 'text-xs font-extrabold text-emerald-700';
                l8Solved.add(id);
                playCheerAndApplause();
                updateL8Score();
            } else {
                sel.className = 'l8-select bg-rose-50 border-2 border-rose-500 rounded-xl px-4 py-2.5 font-bold text-rose-900 w-full md:w-1/2';
                fb.textContent = '❌ اختر وصفاً آخر';
                fb.className = 'text-xs font-extrabold text-rose-700';
                playGentleTryAgain();
            }
        }

        function renderL8Quiz() {
            document.getElementById('l8BlanksContainer').innerHTML = l8Blanks.map((item, i) => `
                <div id="card-${item.id}" class="bg-amber-50/50 rounded-2xl p-4 border-2 border-amber-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${i + 1}. ${item.before} <span id="slot-${item.id}" class="inline-block min-w-[110px] text-center bg-white px-3 py-0.5 rounded-lg border-2 border-dashed border-amber-400 text-amber-900">.......</span> ${item.after}</p>
                    <div class="flex flex-wrap gap-2.5">
                        ${item.options.map(opt => `<button type="button" onclick="handleL8Choice('${item.id}','${opt}','${item.correct}',this,true)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-4 py-2 rounded-xl font-bold text-sm cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs sm:text-sm font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l8McqContainer').innerHTML = l8Mcq.map(item => `
                <div id="card-${item.id}" class="bg-sky-50/50 rounded-2xl p-4 border-2 border-sky-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${item.q}</p>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                        ${item.options.map(opt => `<button type="button" onclick="handleL8Choice('${item.id}','${opt}','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-sm text-right cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs sm:text-sm font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l8TfContainer').innerHTML = l8Tf.map(item => `
                <div id="card-${item.id}" class="bg-emerald-50/50 rounded-2xl p-4 border-2 border-emerald-100 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="flex-1">
                        <p class="font-extrabold text-slate-900 text-base">${item.text}</p>
                        <p id="fb-${item.id}" class="hidden mt-1 text-xs sm:text-sm font-extrabold"></p>
                    </div>
                    <div class="flex gap-2.5 shrink-0">
                        <button type="button" onclick="handleL8Choice('${item.id}','صح','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-black text-emerald-700 cursor-pointer">صح ✔</button>
                        <button type="button" onclick="handleL8Choice('${item.id}','خطأ','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-black text-rose-700 cursor-pointer">خطأ ✘</button>
                    </div>
                </div>
            `).join('');

            document.getElementById('l8ClassifyContainer').innerHTML = l8Classify.map(item => `
                <div id="card-${item.id}" class="bg-purple-50/50 rounded-2xl p-4 border-2 border-purple-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${item.title}</p>
                    <div class="flex flex-wrap gap-2">
                        ${item.options.map(opt => `<button type="button" onclick="handleL8Choice('${item.id}','${opt}','${item.correct}',this,false)" class="option-btn btn-bounce flex-1 bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-extrabold text-xs sm:text-sm cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l8MatchContainer').innerHTML = l8Match.map(item => `
                <div class="bg-rose-50/50 rounded-2xl p-4 border-2 border-rose-100 flex flex-col md:flex-row md:items-center justify-between gap-3">
                    <span class="font-extrabold text-rose-950 text-base">${item.left}</span>
                    <select onchange="handleL8Select('${item.id}', this.value, '${item.correct}', this)" class="l8-select bg-white border-2 border-rose-300 rounded-xl px-4 py-2.5 font-bold text-slate-700 w-full md:w-1/2">
                        <option value="">-- اختر الخصائص المناسبة --</option>
                        ${item.options.map(o => `<option value="${o}">${o}</option>`).join('')}
                    </select>
                    <span id="fb-${item.id}" class="hidden text-xs font-extrabold"></span>
                </div>
            `).join('');
        }

        function resetL8Quiz() {
            l8Solved.clear();
            document.getElementById('l8CelebrationBadge').classList.add('hidden');
            document.getElementById('l8FinalEncouragement').textContent = 'أكمل جميع الأسئلة لتحصل على تهنئة فرقان وفاطمة وتسمع تصفيق النجاح!';
            updateL8Score();
            renderL8Quiz();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // ==================== منطق الملف التاسع: مغامرة دورات الحياة ====================
        const l9Blanks = [
            { id: 'l9b1', before: 'المراحل المتتابعة التي يمر بها الكائن الحي في حياته تسمى', after: '.', options: ['دورة الحياة', 'المجال المغناطيسي', 'الاحتكاك'], correct: 'دورة الحياة' },
            { id: 'l9b2', before: 'تخرج من بيضة الفراشة دودة صغيرة شرهة لأكل الأوراق تسمى', after: '.', options: ['اليرقة', 'السمكة', 'العصفور'], correct: 'اليرقة' },
            { id: 'l9b3', before: 'يسمى صغير الضفدع الذي يفقس من البيضة في الماء ويتنفس بالخياشيم', after: '.', options: ['أبو ذنيبة', 'اليرقة', 'الشبل'], correct: 'أبو ذنيبة' },
            { id: 'l9b4', before: 'تحيط اليرقة نفسها بغلاف صلب لتتحول داخله إلى فراشة وتسمى هذه المرحلة', after: '.', options: ['العذراء (الشرنقة)', 'البيضة', 'البذرة'], correct: 'العذراء (الشرنقة)' }
        ];

        const l9Mcq = [
            { id: 'l9m1', q: '١. ما الترتيب الصحيح لمراحل دورة حياة الفراشة؟', options: ['بيضة ← يرقة ← عذراء ← فراشة بالغة', 'يرقة ← بيضة ← فراشة ← عذراء', 'فراشة ← عذراء ← بيضة ← يرقة'], correct: 'بيضة ← يرقة ← عذراء ← فراشة بالغة' },
            { id: 'l9m2', q: '٢. كيف يتغير تنفس الضفدع عندما يكبر وينتقل إلى اليابسة؟', options: ['من الخياشيم إلى الرئتين', 'من الرئتين إلى الزعانف', 'لا يتنفس أبداً'], correct: 'من الخياشيم إلى الرئتين' },
            { id: 'l9m3', q: '٣. أي الحيوانات التالية يلد صغاراً تشبه والديها منذ الولادة دون تحول كامل؟', options: ['الثدييات مثل الخروف والقطة', 'الفراشة', 'الضفدع'], correct: 'الثدييات مثل الخروف والقطة' },
            { id: 'l9m4', q: '٤. أين تضع الأسماك والبرمائيات بيضها غالباً؟', options: ['في الماء', 'فوق قمم الأشجار العالية', 'في الرمال الجافة'], correct: 'في الماء' }
        ];

        const l9Tf = [
            { id: 'l9tf1', text: '١. تمر الفراشة والضفدع بعملية تحول كامل يتغير فيها شكل الحيوان خلال نموه.', correct: 'صح' },
            { id: 'l9tf2', text: '٢. أبو ذنيبة يمتلك أربع أرجل منذ لحظة خروجه من البيضة.', correct: 'خطأ' },
            { id: 'l9tf3', text: '٣. صغار الطيور تفقس من البيض وتحتاج إلى رعاية والديها وإطعامها حتى تستطيع الطيران.', correct: 'صح' },
            { id: 'l9tf4', text: '٤. الثدييات تضع البيض في عش فوق الأشجار.', correct: 'خطأ' },
            { id: 'l9tf5', text: '٥. عندما تنمو النباتات الزهرية من البذرة وتكوّن أزهاراً وثماراً وبذوراً جديدة فإنها تكمل دورة حياتها.', correct: 'صح' }
        ];

        const l9Classify = [
            { id: 'l9c1', title: 'الفراشة والضفدع 🦋🐸', options: ['يمر بتحول كامل', 'يشبه والديه منذ الصغر'], correct: 'يمر بتحول كامل' },
            { id: 'l9c2', title: 'الحصان والقطة 🐎🐈', options: ['يمر بتحول كامل', 'يشبه والديه منذ الصغر'], correct: 'يشبه والديه منذ الصغر' },
            { id: 'l9c3', title: 'الدجاجة والحمامة والسلاحف 🐔🐢', options: ['يتكاثر بالبيض', 'يلد ويرضع صغاره'], correct: 'يتكاثر بالبيض' },
            { id: 'l9c4', title: 'الجمل والأرنب والخروف 🐪🐇', options: ['يتكاثر بالبيض', 'يلد ويرضع صغاره'], correct: 'يلد ويرضع صغاره' }
        ];

        const l9Match = [
            { id: 'l9mt1', left: '١. اليرقة 🐛', correct: 'تأكل أوراق النباتات بشراهة لتنمو بسرعة', options: ['تأكل أوراق النباتات بشراهة لتنمو بسرعة', 'مرحلة السكون داخل الشرنقة لتكون الأجنحة', 'صغير الضفدع يسبح بالذيل ويتنفس بالخياشيم', 'تتكاثر بالولادة وترضع صغارها الحليب', 'تبني عشاً وتحتضن البيض حتى يفقس'] },
            { id: 'l9mt2', left: '٢. العذراء (الشرنقة) 🧶', correct: 'مرحلة السكون داخل الشرنقة لتكون الأجنحة', options: ['تأكل أوراق النباتات بشراهة لتنمو بسرعة', 'مرحلة السكون داخل الشرنقة لتكون الأجنحة', 'صغير الضفدع يسبح بالذيل ويتنفس بالخياشيم', 'تتكاثر بالولادة وترضع صغارها الحليب', 'تبني عشاً وتحتضن البيض حتى يفقس'] },
            { id: 'l9mt3', left: '٣. أبو ذنيبة 🐸', correct: 'صغير الضفدع يسبح بالذيل ويتنفس بالخياشيم', options: ['تأكل أوراق النباتات بشراهة لتنمو بسرعة', 'مرحلة السكون داخل الشرنقة لتكون الأجنحة', 'صغير الضفدع يسبح بالذيل ويتنفس بالخياشيم', 'تتكاثر بالولادة وترضع صغارها الحليب', 'تبني عشاً وتحتضن البيض حتى يفقس'] },
            { id: 'l9mt4', left: '٤. الطيور 🕊️', correct: 'تبني عشاً وتحتضن البيض حتى يفقس', options: ['تأكل أوراق النباتات بشراهة لتنمو بسرعة', 'مرحلة السكون داخل الشرنقة لتكون الأجنحة', 'صغير الضفدع يسبح بالذيل ويتنفس بالخياشيم', 'تتكاثر بالولادة وترضع صغارها الحليب', 'تبني عشاً وتحتضن البيض حتى يفقس'] },
            { id: 'l9mt5', left: '٥. الثدييات 🐄', correct: 'تتكاثر بالولادة وترضع صغارها الحليب', options: ['تأكل أوراق النباتات بشراهة لتنمو بسرعة', 'مرحلة السكون داخل الشرنقة لتكون الأجنحة', 'صغير الضفدع يسبح بالذيل ويتنفس بالخياشيم', 'تتكاثر بالولادة وترضع صغارها الحليب', 'تبني عشاً وتحتضن البيض حتى يفقس'] }
        ];

        const l9Solved = new Set();

        function updateL9Score() {
            const s = l9Solved.size;
            document.getElementById('l9ScoreBadge').textContent = `${s} / 22`;
            document.getElementById('l9FinalScoreText').textContent = `${s} من 22`;
            if (s === 22) {
                document.getElementById('l9CelebrationBadge').classList.remove('hidden');
                document.getElementById('l9FinalEncouragement').textContent = 'رائع يا خبير دورات الحياة! أتقنت مراحل النمو والتحول الكامل وحصلت على العلامة الكاملة!';
                triggerConfetti();
            }
        }

        function handleL9Choice(id, val, correct, btn, isBlank) {
            const card = document.getElementById('card-' + id);
            const fb = document.getElementById('fb-' + id);
            card.querySelectorAll('.option-btn').forEach(b => b.classList.remove('correct-ans', 'wrong-ans'));

            if (val === correct) {
                btn.classList.add('correct-ans');
                if (isBlank) {
                    const slot = document.getElementById('slot-' + id);
                    if (slot) slot.textContent = val;
                }
                fb.textContent = '✔️ أحسنت يا خبير دورات الحياة! إجابة صحيحة.';
                fb.className = 'mt-1.5 text-xs sm:text-sm font-extrabold text-emerald-700';
                l9Solved.add(id);
                playCheerAndApplause();
                updateL9Score();
            } else {
                btn.classList.add('wrong-ans');
                fb.textContent = '❌ حاول مرة أخرى يا بطل!';
                fb.className = 'mt-1.5 text-xs sm:text-sm font-extrabold text-rose-700';
                playGentleTryAgain();
            }
        }

        function handleL9Select(id, val, correct, sel) {
            const fb = document.getElementById('fb-' + id);
            if (!val) return;
            if (val === correct) {
                sel.className = 'l9-select bg-emerald-50 border-2 border-emerald-500 rounded-xl px-4 py-2.5 font-bold text-emerald-900 w-full md:w-1/2';
                fb.textContent = '✔️ أحسنت!';
                fb.className = 'text-xs font-extrabold text-emerald-700';
                l9Solved.add(id);
                playCheerAndApplause();
                updateL9Score();
            } else {
                sel.className = 'l9-select bg-rose-50 border-2 border-rose-500 rounded-xl px-4 py-2.5 font-bold text-rose-900 w-full md:w-1/2';
                fb.textContent = '❌ اختر وصفاً آخر';
                fb.className = 'text-xs font-extrabold text-rose-700';
                playGentleTryAgain();
            }
        }

        function renderL9Quiz() {
            document.getElementById('l9BlanksContainer').innerHTML = l9Blanks.map((item, i) => `
                <div id="card-${item.id}" class="bg-amber-50/50 rounded-2xl p-4 border-2 border-amber-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${i + 1}. ${item.before} <span id="slot-${item.id}" class="inline-block min-w-[110px] text-center bg-white px-3 py-0.5 rounded-lg border-2 border-dashed border-amber-400 text-amber-900">.......</span> ${item.after}</p>
                    <div class="flex flex-wrap gap-2.5">
                        ${item.options.map(opt => `<button type="button" onclick="handleL9Choice('${item.id}','${opt}','${item.correct}',this,true)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-4 py-2 rounded-xl font-bold text-sm cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs sm:text-sm font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l9McqContainer').innerHTML = l9Mcq.map(item => `
                <div id="card-${item.id}" class="bg-sky-50/50 rounded-2xl p-4 border-2 border-sky-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${item.q}</p>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                        ${item.options.map(opt => `<button type="button" onclick="handleL9Choice('${item.id}','${opt}','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-sm text-right cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs sm:text-sm font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l9TfContainer').innerHTML = l9Tf.map(item => `
                <div id="card-${item.id}" class="bg-emerald-50/50 rounded-2xl p-4 border-2 border-emerald-100 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="flex-1">
                        <p class="font-extrabold text-slate-900 text-base">${item.text}</p>
                        <p id="fb-${item.id}" class="hidden mt-1 text-xs sm:text-sm font-extrabold"></p>
                    </div>
                    <div class="flex gap-2.5 shrink-0">
                        <button type="button" onclick="handleL9Choice('${item.id}','صح','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-black text-emerald-700 cursor-pointer">صح ✔</button>
                        <button type="button" onclick="handleL9Choice('${item.id}','خطأ','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-black text-rose-700 cursor-pointer">خطأ ✘</button>
                    </div>
                </div>
            `).join('');

            document.getElementById('l9ClassifyContainer').innerHTML = l9Classify.map(item => `
                <div id="card-${item.id}" class="bg-purple-50/50 rounded-2xl p-4 border-2 border-purple-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${item.title}</p>
                    <div class="flex flex-wrap gap-2">
                        ${item.options.map(opt => `<button type="button" onclick="handleL9Choice('${item.id}','${opt}','${item.correct}',this,false)" class="option-btn btn-bounce flex-1 bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-extrabold text-xs sm:text-sm cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l9MatchContainer').innerHTML = l9Match.map(item => `
                <div class="bg-rose-50/50 rounded-2xl p-4 border-2 border-rose-100 flex flex-col md:flex-row md:items-center justify-between gap-3">
                    <span class="font-extrabold text-rose-950 text-base">${item.left}</span>
                    <select onchange="handleL9Select('${item.id}', this.value, '${item.correct}', this)" class="l9-select bg-white border-2 border-rose-300 rounded-xl px-4 py-2.5 font-bold text-slate-700 w-full md:w-1/2">
                        <option value="">-- اختر الوصف المناسب --</option>
                        ${item.options.map(o => `<option value="${o}">${o}</option>`).join('')}
                    </select>
                    <span id="fb-${item.id}" class="hidden text-xs font-extrabold"></span>
                </div>
            `).join('');
        }

        function resetL9Quiz() {
            l9Solved.clear();
            document.getElementById('l9CelebrationBadge').classList.add('hidden');
            document.getElementById('l9FinalEncouragement').textContent = 'أكمل جميع الأسئلة لتحصل على تهنئة فرقان وفاطمة وتسمع تصفيق النجاح!';
            updateL9Score();
            renderL9Quiz();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // ==================== منطق الملف العاشر: القطار المغناطيسي ====================
        const l10Blanks = [
            { id: 'l10b1', before: 'يرتفع القطار المغناطيسي فوق السكة بفضل قوة', after: 'بين الأقطاب المتشابهة.', options: ['التنافر المغناطيسي', 'الجاذبية الأرضية', 'الاحتكاك بالرمل'], correct: 'التنافر المغناطيسي' },
            { id: 'l10b2', before: 'يتحرك القطار المغناطيسي بسرعة فائقة لعدم وجود عجلات فينعدم', after: 'مع السكة.', options: ['الاحتكاك', 'الهواء', 'المغناطيس'], correct: 'الاحتكاك' },
            { id: 'l10b3', before: 'تستخدم سكة القطار المغناطيسي', after: 'لتغيير الأقطاب ودفع القطار وجذبه للأمام.', options: ['مغانط كهربائية', 'مصابيح زيتية', 'حبالاً مطاطية'], correct: 'مغانط كهربائية' },
            { id: 'l10b4', before: 'يتميز القطار المغناطيسي بمقدمة', after: 'تقلل من مقاومة الهواء أثناء انطلاقه.', options: ['انسيابية', 'مربعة عريضة', 'خشنة جداً'], correct: 'انسيابية' }
        ];

        const l10Mcq = [
            { id: 'l10m1', q: '١. ما الذي يجعل القطار المغناطيسي يطفو سنتيمترات قليلة فوق السكة دون أن يلمسها؟', options: ['تقابل أقطاب مغناطيسية متشابهة تتنافر (N مع N أو S مع S)', 'وجود بالونات هواء تحته', 'وجود عجلات حديدية كبيرة'], correct: 'تقابل أقطاب مغناطيسية متشابهة تتنافر (N مع N أو S مع S)' },
            { id: 'l10m2', q: '٢. لماذا يُعد القطار المغناطيسي أسرع بكثير من القطار العادي؟', options: ['لأنه لا يلامس السكة فينعدم احتكاك العجلات بالقضبان', 'لأنه يسير على الرمال', 'لأنه يحمل فحماً كثيراً'], correct: 'لأنه لا يلامس السكة فينعدم احتكاك العجلات بالقضبان' },
            { id: 'l10m3', q: '٣. كيف يندفع القطار المغناطيسي إلى الأمام على طول المسار؟', options: ['تجذبه المغانط الكهربائية التي أمامه وتدفعه المغانط التي خلفه', 'يدفعه الناس بأيديهم', 'يتدحرج من أعلى الجبل فقط'], correct: 'تجذبه المغانط الكهربائية التي أمامه وتدفعه المغانط التي خلفه' },
            { id: 'l10m4', q: '٤. أي عبارة تصف القطار المغناطيسي بشكل صحيح؟', options: ['صديق للبيئة وهادئ ولا يصدر دخاناً ملوثاً', 'يصدر دخاناً كثيفاً وضجيجاً عالياً', 'يحتاج إلى وقود الفحم الحجري'], correct: 'صديق للبيئة وهادئ ولا يصدر دخاناً ملوثاً' }
        ];

        const l10Tf = [
            { id: 'l10tf1', text: '١. القطار المغناطيسي (ماجليف) لا يحتاج إلى عجلات تلامس القضبان أثناء حركته السريعة.', correct: 'صح' },
            { id: 'l10tf2', text: '٢. الأقطاب المغناطيسية المتشابهة تتجاذب فترفع القطار المغناطيسي للأعلى.', correct: 'خطأ' },
            { id: 'l10tf3', text: '٣. انعدام الاحتكاك مع السكة يجعل حركة القطار المغناطيسي ناعمة وهادئة وسريعة جداً.', correct: 'صح' },
            { id: 'l10tf4', text: '٤. يمكن إيقاف القطار المغناطيسي بعكس اتجاه القوى المغناطيسية في السكة.', correct: 'صح' },
            { id: 'l10tf5', text: '٥. القطار المغناطيسي أبطأ من الدراجة الهوائية بسبب احتكاكه الكبير بالسكة.', correct: 'خطأ' }
        ];

        const l10Classify = [
            { id: 'l10c1', title: 'يطفو في الهواء فوق السكة بالتنافر المغناطيسي 🚄', options: ['القطار المغناطيسي', 'القطار العادي'], correct: 'القطار المغناطيسي' },
            { id: 'l10c2', title: 'يسير على عجلات معدنية تلامس القضبان وتحتك بها 🚂', options: ['القطار المغناطيسي', 'القطار العادي'], correct: 'القطار العادي' },
            { id: 'l10c3', title: 'سريع جداً وهادئ وصديق للبيئة بلا دخان ⚡', options: ['القطار المغناطيسي', 'القطار العادي'], correct: 'القطار المغناطيسي' },
            { id: 'l10c4', title: 'احتكاك العجلات بالسكة يقلل من سرعته ويزيد الضجيج 🔊', options: ['القطار المغناطيسي', 'القطار العادي'], correct: 'القطار العادي' }
        ];

        const l10Match = [
            { id: 'l10mt1', left: '١. تقابل قطبين متشابهين (N مع N)', correct: 'يحدث تنافر فيرتفع القطار فوق السكة', options: ['يحدث تنافر فيرتفع القطار فوق السكة', 'ينعدم الاحتكاك مع السكة وتزيد السرعة', 'تقل مقاومة الهواء أثناء الانطلاق', 'يندفع القطار للأمام بسرعة عالية', 'يحافظ على البيئة نظيفة بلا دخان'] },
            { id: 'l10mt2', left: '٢. عدم ملامسة القطار للسكة', correct: 'ينعدم الاحتكاك مع السكة وتزيد السرعة', options: ['يحدث تنافر فيرتفع القطار فوق السكة', 'ينعدم الاحتكاك مع السكة وتزيد السرعة', 'تقل مقاومة الهواء أثناء الانطلاق', 'يندفع القطار للأمام بسرعة عالية', 'يحافظ على البيئة نظيفة بلا دخان'] },
            { id: 'l10mt3', left: '٣. الشكل الانسيابي لمقدمة القطار', correct: 'تقل مقاومة الهواء أثناء الانطلاق', options: ['يحدث تنافر فيرتفع القطار فوق السكة', 'ينعدم الاحتكاك مع السكة وتزيد السرعة', 'تقل مقاومة الهواء أثناء الانطلاق', 'يندفع القطار للأمام بسرعة عالية', 'يحافظ على البيئة نظيفة بلا دخان'] },
            { id: 'l10mt4', left: '٤. تبديل أقطاب المغانط الكهربائية في السكة', correct: 'يندفع القطار للأمام بسرعة عالية', options: ['يحدث تنافر فيرتفع القطار فوق السكة', 'ينعدم الاحتكاك مع السكة وتزيد السرعة', 'تقل مقاومة الهواء أثناء الانطلاق', 'يندفع القطار للأمام بسرعة عالية', 'يحافظ على البيئة نظيفة بلا دخان'] },
            { id: 'l10mt5', left: '٥. العمل بالكهرباء والمغانط دون احتراق وقود', correct: 'يحافظ على البيئة نظيفة بلا دخان', options: ['يحدث تنافر فيرتفع القطار فوق السكة', 'ينعدم الاحتكاك مع السكة وتزيد السرعة', 'تقل مقاومة الهواء أثناء الانطلاق', 'يندفع القطار للأمام بسرعة عالية', 'يحافظ على البيئة نظيفة بلا دخان'] }
        ];

        const l10Solved = new Set();

        function updateL10Score() {
            const s = l10Solved.size;
            document.getElementById('l10ScoreBadge').textContent = `${s} / 22`;
            document.getElementById('l10FinalScoreText').textContent = `${s} من 22`;
            if (s === 22) {
                document.getElementById('l10CelebrationBadge').classList.remove('hidden');
                document.getElementById('l10FinalEncouragement').textContent = 'مبارك يا مهندس القطار المغناطيسي! أتقنت جميع أسرار الرفع المغناطيسي وحصلت على العلامة الكاملة!';
                triggerConfetti();
            }
        }

        function handleL10Choice(id, val, correct, btn, isBlank) {
            const card = document.getElementById('card-' + id);
            const fb = document.getElementById('fb-' + id);
            card.querySelectorAll('.option-btn').forEach(b => b.classList.remove('correct-ans', 'wrong-ans'));

            if (val === correct) {
                btn.classList.add('correct-ans');
                if (isBlank) {
                    const slot = document.getElementById('slot-' + id);
                    if (slot) slot.textContent = val;
                }
                fb.textContent = '✔️ رائع يا مهندس القطار المغناطيسي! إجابة صحيحة.';
                fb.className = 'mt-1.5 text-xs sm:text-sm font-extrabold text-emerald-700';
                l10Solved.add(id);
                playCheerAndApplause();
                updateL10Score();
            } else {
                btn.classList.add('wrong-ans');
                fb.textContent = '❌ حاول مرة أخرى يا بطل!';
                fb.className = 'mt-1.5 text-xs sm:text-sm font-extrabold text-rose-700';
                playGentleTryAgain();
            }
        }

        function handleL10Select(id, val, correct, sel) {
            const fb = document.getElementById('fb-' + id);
            if (!val) return;
            if (val === correct) {
                sel.className = 'l10-select bg-emerald-50 border-2 border-emerald-500 rounded-xl px-4 py-2.5 font-bold text-emerald-900 w-full md:w-1/2';
                fb.textContent = '✔️ أحسنت!';
                fb.className = 'text-xs font-extrabold text-emerald-700';
                l10Solved.add(id);
                playCheerAndApplause();
                updateL10Score();
            } else {
                sel.className = 'l10-select bg-rose-50 border-2 border-rose-500 rounded-xl px-4 py-2.5 font-bold text-rose-900 w-full md:w-1/2';
                fb.textContent = '❌ اختر نتيجة أخرى';
                fb.className = 'text-xs font-extrabold text-rose-700';
                playGentleTryAgain();
            }
        }

        function renderL10Quiz() {
            document.getElementById('l10BlanksContainer').innerHTML = l10Blanks.map((item, i) => `
                <div id="card-${item.id}" class="bg-amber-50/50 rounded-2xl p-4 border-2 border-amber-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${i + 1}. ${item.before} <span id="slot-${item.id}" class="inline-block min-w-[110px] text-center bg-white px-3 py-0.5 rounded-lg border-2 border-dashed border-amber-400 text-amber-900">.......</span> ${item.after}</p>
                    <div class="flex flex-wrap gap-2.5">
                        ${item.options.map(opt => `<button type="button" onclick="handleL10Choice('${item.id}','${opt}','${item.correct}',this,true)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-4 py-2 rounded-xl font-bold text-sm cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs sm:text-sm font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l10McqContainer').innerHTML = l10Mcq.map(item => `
                <div id="card-${item.id}" class="bg-sky-50/50 rounded-2xl p-4 border-2 border-sky-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${item.q}</p>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                        ${item.options.map(opt => `<button type="button" onclick="handleL10Choice('${item.id}','${opt}','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 p-3 rounded-xl font-bold text-sm text-right cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs sm:text-sm font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l10TfContainer').innerHTML = l10Tf.map(item => `
                <div id="card-${item.id}" class="bg-emerald-50/50 rounded-2xl p-4 border-2 border-emerald-100 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="flex-1">
                        <p class="font-extrabold text-slate-900 text-base">${item.text}</p>
                        <p id="fb-${item.id}" class="hidden mt-1 text-xs sm:text-sm font-extrabold"></p>
                    </div>
                    <div class="flex gap-2.5 shrink-0">
                        <button type="button" onclick="handleL10Choice('${item.id}','صح','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-black text-emerald-700 cursor-pointer">صح ✔</button>
                        <button type="button" onclick="handleL10Choice('${item.id}','خطأ','${item.correct}',this,false)" class="option-btn btn-bounce bg-white border-2 border-slate-300 px-5 py-2 rounded-xl font-black text-rose-700 cursor-pointer">خطأ ✘</button>
                    </div>
                </div>
            `).join('');

            document.getElementById('l10ClassifyContainer').innerHTML = l10Classify.map(item => `
                <div id="card-${item.id}" class="bg-purple-50/50 rounded-2xl p-4 border-2 border-purple-100 space-y-3">
                    <p class="font-extrabold text-slate-900 text-base">${item.title}</p>
                    <div class="flex flex-wrap gap-2">
                        ${item.options.map(opt => `<button type="button" onclick="handleL10Choice('${item.id}','${opt}','${item.correct}',this,false)" class="option-btn btn-bounce flex-1 bg-white border-2 border-slate-300 px-3 py-2 rounded-xl font-extrabold text-xs sm:text-sm cursor-pointer">${opt}</button>`).join('')}
                    </div>
                    <p id="fb-${item.id}" class="hidden text-xs font-extrabold"></p>
                </div>
            `).join('');

            document.getElementById('l10MatchContainer').innerHTML = l10Match.map(item => `
                <div class="bg-rose-50/50 rounded-2xl p-4 border-2 border-rose-100 flex flex-col md:flex-row md:items-center justify-between gap-3">
                    <span class="font-extrabold text-rose-950 text-base">${item.left}</span>
                    <select onchange="handleL10Select('${item.id}', this.value, '${item.correct}', this)" class="l10-select bg-white border-2 border-rose-300 rounded-xl px-4 py-2.5 font-bold text-slate-700 w-full md:w-1/2">
                        <option value="">-- اختر النتيجة المناسبة --</option>
                        ${item.options.map(o => `<option value="${o}">${o}</option>`).join('')}
                    </select>
                    <span id="fb-${item.id}" class="hidden text-xs font-extrabold"></span>
                </div>
            `).join('');
        }

        function resetL10Quiz() {
            l10Solved.clear();
            document.getElementById('l10CelebrationBadge').classList.add('hidden');
            document.getElementById('l10FinalEncouragement').textContent = 'أكمل جميع الأسئلة لتحصل على تهنئة فرقان وفاطمة وتسمع تصفيق النجاح!';
            updateL10Score();
            renderL10Quiz();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // تهيئة جميع الاختبارات التفاعلية عند تحميل الصفحة
        document.addEventListener('DOMContentLoaded', () => {
            renderL3Quiz();
            renderL4Quiz();
            renderL5Quiz();
            renderL6Quiz();
            renderL7Quiz();
            renderL8Quiz();
            renderL9Quiz();
            renderL10Quiz();
        });
    </script>
</body>
</html>
