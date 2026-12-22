# Biotech_Hub-Question-Bank
Biotech Hub Toxcology Question Bank
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Toxicology Interactive Quiz — BioTech Hub</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Cairo -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@500;600;700;800&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', 'Cairo', sans-serif;
      background-color: #faf8f3;
      background-image:
        radial-gradient(at 0% 0%, rgba(217, 119, 6, 0.05) 0px, transparent 50%),
        radial-gradient(at 100% 0%, rgba(15, 118, 110, 0.05) 0px, transparent 50%),
        radial-gradient(at 100% 100%, rgba(180, 83, 9, 0.04) 0px, transparent 50%),
        radial-gradient(at 0% 100%, rgba(30, 58, 95, 0.04) 0px, transparent 50%);
      color: #1e293b;
    }
    .ar-text {
      font-family: 'Cairo', sans-serif;
      direction: rtl;
      text-align: right;
    }
    /* Custom Scrollbar */
    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: #f1ede4; }
    ::-webkit-scrollbar-thumb { background: #c2b8a3; border-radius: 999px; }
    ::-webkit-scrollbar-thumb:hover { background: #9c8f78; }
    .option-btn {
      transition: all 0.2s ease;
    }
    .option-btn:hover:not(:disabled) {
      transform: translateX(4px);
      border-color: #0f766e;
      background-color: #f0fdfa;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Sticky Top Branding & Contact Bar -->
  <header class="sticky top-0 z-50 bg-[#fdfcf8]/95 backdrop-blur-md border-b border-[#e5dfd3] shadow-sm">
    <div class="max-w-5xl mx-auto px-4 py-3 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
      <!-- Left: Brand -->
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-teal-700 to-amber-700 flex items-center justify-center shadow-sm font-extrabold text-amber-50 text-lg">
          BH
        </div>
        <div>
          <h1 class="text-base sm:text-lg font-extrabold tracking-tight text-stone-900 leading-tight">
            Created by <span class="text-teal-700">Biotech Hub</span>
          </h1>
          <p class="text-xs text-stone-500 font-medium">Toxicology Part 2 — Interactive Question Bank</p>
        </div>
      </div>

      <!-- Right: Permanent Contact Info -->
      <div class="flex items-center gap-2 bg-emerald-50/80 border border-emerald-200 rounded-full px-4 py-1.5 self-start sm:self-auto">
        <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
        <span class="text-xs sm:text-sm font-semibold text-stone-700 flex items-center gap-1.5">
          For revision contact with:
          <a href="https://wa.me/201060251995" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 text-emerald-700 font-extrabold hover:text-emerald-800 hover:underline transition">
            01060251995
            <!-- WhatsApp SVG Icon -->
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="w-4 h-4 text-emerald-600">
              <path d="M12.031 2c-5.518 0-9.998 4.48-9.998 9.998 0 1.763.461 3.485 1.336 5.004L2 22l5.127-1.344a9.957 9.957 0 0 0 4.904 1.294h.004c5.517 0 9.997-4.48 9.997-9.998 0-2.671-1.04-5.182-2.929-7.071A9.932 9.932 0 0 0 12.031 2zm0 18.282h-.003a8.308 8.308 0 0 1-4.234-1.158l-.304-.18-3.043.798.812-2.967-.198-.315a8.273 8.273 0 0 1-1.273-4.462c0-4.581 3.727-8.308 8.311-8.308 2.219 0 4.305.865 5.873 2.435a8.257 8.257 0 0 1 2.432 5.876c0 4.582-3.728 8.281-8.371 8.281zm4.557-6.215c-.25-.125-1.477-.729-1.706-.812-.229-.083-.395-.125-.562.125-.166.25-.645.812-.791.979-.146.166-.291.187-.541.062-.25-.125-1.055-.389-2.009-1.24-.742-.662-1.243-1.479-1.389-1.729-.146-.25-.016-.385.109-.509.112-.112.25-.291.375-.437.125-.146.166-.25.25-.416.083-.166.042-.312-.021-.437-.062-.125-.562-1.353-.77-1.853-.203-.487-.409-.421-.562-.429-.146-.007-.312-.009-.479-.009s-.437.062-.666.312c-.229.25-.874.854-.874 2.082s.895 2.415 1.02 2.582c.125.166 1.762 2.691 4.269 3.773.596.257 1.062.411 1.425.526.599.19 1.144.163 1.575.099.48-.072 1.477-.604 1.685-1.187.208-.583.208-1.083.146-1.187-.062-.104-.229-.166-.479-.291z"/>
            </svg>
          </a>
        </span>
      </div>
    </div>

    <!-- Live Progress & Score Bar -->
    <div class="bg-[#f5f1e8] border-t border-[#e5dfd3]">
      <div class="max-w-5xl mx-auto px-4 py-2 flex flex-wrap items-center justify-between gap-3 text-xs sm:text-sm">
        <div class="flex items-center gap-4">
          <span class="text-stone-600">Answered: <strong id="stat-answered" class="text-stone-900">0</strong> / <strong id="stat-total" class="text-teal-700">0</strong></span>
          <span class="text-emerald-700 font-semibold">Correct: <strong id="stat-correct">0</strong></span>
          <span class="text-rose-700 font-semibold">Wrong: <strong id="stat-wrong">0</strong></span>
        </div>
        <button id="reset-btn" class="px-3 py-1 rounded-lg bg-[#fdfcf8] hover:bg-stone-100 text-stone-700 border border-[#d6cec0] text-xs font-semibold transition shadow-xs">
          Reset Quiz ↺
        </button>
      </div>
      <div class="w-full h-1.5 bg-[#e5dfd3]">
        <div id="progress-bar" class="h-full bg-gradient-to-r from-teal-600 via-amber-600 to-emerald-600 transition-all duration-300" style="width: 0%;"></div>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 max-w-5xl w-full mx-auto px-4 py-6">

    <!-- Filter Pills -->
    <div class="mb-6">
      <div class="flex flex-wrap gap-2" id="category-filters">
        <!-- Buttons injected by JS -->
      </div>
    </div>

    <!-- Questions Container -->
    <div id="quiz-container" class="space-y-5">
      <!-- Question cards injected by JS -->
    </div>

  </main>

  <!-- Footer -->
  <footer class="bg-[#fdfcf8] border-t border-[#e5dfd3] py-5 mt-8">
    <div class="max-w-5xl mx-auto px-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-stone-500">
      <span>© 2026 <strong class="text-teal-700">Created by Biotech Hub</strong> — All rights reserved.</span>
      <span class="flex items-center gap-1.5">
        For revision contact with:
        <a href="https://wa.me/201060251995" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 text-emerald-700 font-bold hover:text-emerald-800 hover:underline transition">
          01060251995
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="w-4 h-4 text-emerald-600">
            <path d="M12.031 2c-5.518 0-9.998 4.48-9.998 9.998 0 1.763.461 3.485 1.336 5.004L2 22l5.127-1.344a9.957 9.957 0 0 0 4.904 1.294h.004c5.517 0 9.997-4.48 9.997-9.998 0-2.671-1.04-5.182-2.929-7.071A9.932 9.932 0 0 0 12.031 2zm0 18.282h-.003a8.308 8.308 0 0 1-4.234-1.158l-.304-.18-3.043.798.812-2.967-.198-.315a8.273 8.273 0 0 1-1.273-4.462c0-4.581 3.727-8.308 8.311-8.308 2.219 0 4.305.865 5.873 2.435a8.257 8.257 0 0 1 2.432 5.876c0 4.582-3.728 8.281-8.371 8.281zm4.557-6.215c-.25-.125-1.477-.729-1.706-.812-.229-.083-.395-.125-.562.125-.166.25-.645.812-.791.979-.146.166-.291.187-.541.062-.25-.125-1.055-.389-2.009-1.24-.742-.662-1.243-1.479-1.389-1.729-.146-.25-.016-.385.109-.509.112-.112.25-.291.375-.437.125-.146.166-.25.25-.416.083-.166.042-.312-.021-.437-.062-.125-.562-1.353-.77-1.853-.203-.487-.409-.421-.562-.429-.146-.007-.312-.009-.479-.009s-.437.062-.666.312c-.229.25-.874.854-.874 2.082s.895 2.415 1.02 2.582c.125.166 1.762 2.691 4.269 3.773.596.257 1.062.411 1.425.526.599.19 1.144.163 1.575.099.48-.072 1.477-.604 1.685-1.187.208-.583.208-1.083.146-1.187-.062-.104-.229-.166-.479-.291z"/>
          </svg>
        </a>
      </span>
    </div>
  </footer>

  <!-- Quiz Data & Logic -->
  <script>
    const CATEGORIES = [
      "All Lectures",
      "Lead Toxicity",
      "Mercury Toxicity",
      "Arsenic Toxicity",
      "Cyanide Toxicity",
      "CO Toxicity",
      "Pesticides",
      "General / Trial Quiz"
    ];

    const QUESTIONS = [
      // ==================== LEAD TOXICITY ====================
      {
        id: 1,
        cat: "Lead Toxicity",
        src: "Questions.pdf #1 & Trial Quiz Q13",
        q: "Severe motor nerve dysfunction (peripheral nerve dysfunction) which manifests by foot and hand drop & Muscle weakness is a common toxic effect of:",
        opts: ["Mercury", "Lead", "Arsenic", "Iron"],
        ans: 1,
        exp: "الـ Lead (الرصاص) بيعمل إصابة مشهورة جداً في الأعصاب الحركية الطرفية اسمها Lead palsy، وأشهر علاماتها إن الإيد والرجل تقع لتحت (Wrist drop / Foot drop) مع ضعف في العضلات."
      },
      {
        id: 2,
        cat: "Lead Toxicity",
        src: "Questions.pdf #2",
        q: "Interference/ inhibition of heme biosynthetic pathway is associated with:",
        opts: ["Lead toxicity", "Mercury toxicity", "CO toxicity", "CN toxicity"],
        ans: 0,
        exp: "الرصاص (Lead) بيمسك في مجموعات الـ SH في الإنزيمات المسؤولة عن تصنيع الـ Heme (زي إنزيم ALAD و Ferrochelatase)، فبيوقف تصنيع الهيموجلوبين ويعمل أنيميا."
      },
      {
        id: 3,
        cat: "Lead Toxicity",
        src: "Questions.pdf #3 & Trial Quiz Q12",
        q: "Which of the following heavy metal substitutes Ca+2 in bones, leading to osteoporosis?",
        opts: ["Mercury", "Lead", "Arsenic", "Iron"],
        ans: 1,
        exp: "الرصاص (Lead) بيشبه الكالسيوم (Ca²⁺)، فبياخد مكانه في العظام وبيترسب فيها، وده مع الوقت بيسبب هشاشة عظام (Osteoporosis) وقصر قامة في الأطفال."
      },
      {
        id: 4,
        cat: "Lead Toxicity",
        src: "Questions.pdf #4",
        q: "Urinary δ-aminolevulinic acid (ALA) is an indicator for toxicity of:",
        opts: ["Arsenic", "Mercury", "Lead", "CO"],
        ans: 2,
        exp: "لما الرصاص (Lead) يثبط إنزيم ALAD في مسار تصنيع الـ Heme، مادة الـ ALA بتتراكم وتنزل في البول، فبتكون مؤشر تشخيصي واضح لتسمم الرصاص."
      },
      {
        id: 5,
        cat: "Lead Toxicity",
        src: "Questions.pdf #5",
        q: "Elevated erythrocyte protoporphyrin is an indicator for toxicity of:",
        opts: ["Arsenic", "Mercury", "Lead", "CN"],
        ans: 2,
        exp: "بما إن الرصاص (Lead) بيوقف إنزيم Ferrochelatase اللي بيحط الحديد جوه الـ Protoporphyrin، فبيزيد تركيز الـ Protoporphyrin جوه كرات الدم الحمراء."
      },
      {
        id: 6,
        cat: "Lead Toxicity",
        src: "Questions.pdf #6 & Trial Quiz Q11",
        q: "For the treatment of lead encephalopathy, it is suitable to use:",
        opts: ["I.V Mannitol and dexamethasone", "Sod. Bicarbonate", "Activated charcoal", "Thiol resin"],
        ans: 0,
        exp: "الـ Lead encephalopathy يعني فيه تورم في المخ (Cerebral edema)، وعلاجها الأساسي هو خفض ضغط المخ باستخدام Mannitol و Dexamethasone وريدي."
      },
      {
        id: 7,
        cat: "Lead Toxicity",
        src: "Questions.pdf #7",
        q: "Source of human lead exposure includes all the following EXCEPT:",
        opts: ["Water pipes", "Paints", "Storage batteries", "Ground water"],
        ans: 3,
        exp: "مواسير المية، الدهانات (Paints)، وبطاريات التخزين كلها مصادر للرصاص. إنما الـ Ground water (المياه الجوفية) دي المصدر الرئيسي لتسمم الزرنيخ (Arsenic) مش الرصاص!"
      },
      {
        id: 8,
        cat: "Lead Toxicity",
        src: "Questions.pdf #8",
        q: "Regarding chronic lead toxicity, which of the following is INCORRECT?",
        opts: ["Osteoporosis", "Lead encephalopathy", "Anemia", "Corrosive bronchitis"],
        ans: 3,
        exp: "الـ Osteoporosis والـ Encephalopathy والأنيميا كلهم من أعراض الرصاص. لكن الـ Corrosive bronchitis (التهاب الشعب الهوائية التآكلي) ده مميز لاستنشاق بخار الزئبق (Elemental Mercury) مش الرصاص."
      },
      {
        id: 9,
        cat: "Lead Toxicity",
        src: "Questions.pdf #9",
        q: "Lead palsy is a motor nerve dysfunction and peripheral paralysis associated with:",
        opts: ["Inorganic lead compounds", "Organic lead compounds", "Organic mercury compounds", "a & c"],
        ans: 0,
        exp: "الـ Lead palsy (شلل الأعصاب الطرفية اللي بيعمل Wrist/Foot drop) بيحصل مع مركبات الرصاص غير العضوية (Inorganic lead compounds)."
      },

      // ==================== MERCURY TOXICITY ====================
      {
        id: 10,
        cat: "Mercury Toxicity",
        src: "Questions.pdf #10 & Trial Quiz Q10",
        q: "Mercury amalgam is a source of mercury exposure from:",
        opts: ["Diet", "Occupation", "Medicine", "Environmental"],
        ans: 2,
        exp: "حشوات الأسنان (Mercury amalgam) بتُصنف في المحاضرة كمصدر طبي (Medicine) للتعرض للزئبق."
      },
      {
        id: 11,
        cat: "Mercury Toxicity",
        src: "Questions.pdf #11",
        q: "Which of the following mercuric compounds are used as fungicide to wheat grain where they can produce human toxicity?",
        opts: ["Mercuric chloride", "Mercurous chloride", "Mercuric vapor", "Methyl mercury"],
        ans: 3,
        exp: "الـ Methyl mercury (الزئبق العضوي) كان بيُستخدم كمبيد فطريات (Fungicide) لحبوب القمح وسبب تسممات جماعية شهيرة."
      },
      {
        id: 12,
        cat: "Mercury Toxicity",
        src: "Questions.pdf #12",
        q: "Mercury affects cellular enzymes and proteins by binding to:",
        opts: ["Hydroxyl groups", "Amino groups", "Sulfhydryl groups", "Phosphate groups"],
        ans: 2,
        exp: "الزئبق (Mercury) بيمسك بقوة في مجموعات الـ Sulfhydryl (-SH) في الإنزيمات والبروتينات الهيكلية ويعمل Mercaptides فيوقف شغلها."
      },
      {
        id: 13,
        cat: "Mercury Toxicity",
        src: "Questions.pdf #13 & Trial Quiz Q9",
        q: "Erethism (tremors, increased excitability, insomnia, and memory loss) is a CNS manifestation associated with?",
        opts: ["Elemental mercury", "Methyl mercury", "Lead", "Arsine gas"],
        ans: 0,
        exp: "الـ Erethism (رعشة، عصبية وتوتر، أرق، فقدان ذاكرة) دي علامة كلاسيكية جداً للتعرض لبخار الزئبق العنصري (Elemental mercury)."
      },
      {
        id: 14,
        cat: "Mercury Toxicity",
        src: "Questions.pdf #14",
        q: "Which of the following heavy metals can induce corrosive bronchitis and pneumonitis by inhalation?",
        opts: ["Lead", "Elemental Mercury", "Mercuric chloride", "Arsenic compounds"],
        ans: 1,
        exp: "استنشاق بخار الزئبق العنصري (Elemental Mercury) بيعمل تهيج وتآكل شديد في الرئة والشعب الهوائية (Corrosive bronchitis & pneumonitis)."
      },
      {
        id: 15,
        cat: "Mercury Toxicity",
        src: "Questions.pdf #15 & #17 & Trial Quiz Q8",
        q: "Minamata disease is a neurotoxic disease that resulted from:",
        opts: ["Methyl mercury toxicity", "Mercuric chloride poisoning", "Elemental mercury toxicity", "Arsenic toxicity"],
        ans: 0,
        exp: "مرض ميناماتا (Minamata disease) هو مرض عصبي شهير حصل في اليابان بسبب أكل أسماك ملوثة بالزئبق العضوي (Methyl mercury)."
      },
      {
        id: 16,
        cat: "Mercury Toxicity",
        src: "Questions.pdf #18 & Trial Quiz Q7",
        q: "Acrodynia is a chronic condition that occurred in children due to the use of diaper disinfectants containing:",
        opts: ["Arsine gas", "Lead compounds", "Mercuric chloride", "Methyl mercury"],
        ans: 2,
        exp: "الـ Acrodynia (Pink disease) كانت بتظهر عند الأطفال زمان بسبب مطهرات الحفاضات اللي كان فيها Mercuric chloride (زئبق غير عضوي)."
      },
      {
        id: 17,
        cat: "Mercury Toxicity",
        src: "Questions.pdf #19",
        q: "Which of the following treatment measures is suitable for systemic methyl mercury poisoning?",
        opts: ["Hemodialysis", "Chelating agents", "Activated charcoal", "Thiol Resin"],
        ans: 3,
        exp: "في تسمم الـ Methyl mercury (الزئبق العضوي) بندي Polythiol resin بالفم عشان يمنع الـ enterohepatic recirculation ويزود خروجه في البراز."
      },
      {
        id: 18,
        cat: "Mercury Toxicity",
        src: "Questions.pdf #20",
        q: "For diagnosis of mercury toxicity, it is recommended to measure mercury concentration in:",
        opts: ["Skin", "Hair", "Blood", "CNS"],
        ans: 2,
        exp: "للتشخيص المعملي السريع والدقيق لتسمم الزئبق في المحاضرة، بيتقاس تركيز الزئبق في الدم (Blood) — (والشعر كمان بيوضح التعرض المزمن للعضوي)."
      },

      // ==================== ARSENIC TOXICITY ====================
      {
        id: 19,
        cat: "Arsenic Toxicity",
        src: "Questions.pdf #21 & Trial Quiz Q15",
        q: "Trivalent arsenic compounds (As³⁺) inhibit mitochondrial ATP formation by binding to:",
        opts: ["Ferro-chelatase enzyme", "Na⁺/K⁺-ATPase", "ALAD enzyme", "Pyruvate dehydrogenase"],
        ans: 3,
        exp: "الزرنيخ الثلاثي (As³⁺) بيمسك في مجموعات الـ SH بتاعة إنزيم Pyruvate dehydrogenase جوه الميتوكوندريا، فبيوقف دورة الطاقة وتصنيع الـ ATP."
      },
      {
        id: 20,
        cat: "Arsenic Toxicity",
        src: "Questions.pdf #22 & Trial Quiz Q14",
        q: "Mees' line (Horizontal white bands in the nails) is characteristic for chronic toxicity of:",
        opts: ["Lead", "Iron", "Arsenic", "Mercury"],
        ans: 2,
        exp: "خطوط مييس (Mees' lines) — الخطوط البيضاء بالعرض على الضوافر — دي العلامة البصمة المميزة جداً للتسمم المزمن بالزرنيخ (Arsenic)."
      },
      {
        id: 21,
        cat: "Arsenic Toxicity",
        src: "Questions.pdf #23",
        q: "Ground water is a major source of exposure to:",
        opts: ["Lead", "Arsenic", "Mercury", "CO"],
        ans: 1,
        exp: "المياه الجوفية (Ground water) هي أشهر مصدر طبيعي للتسمم المزمن بالزرنيخ (Arsenic)."
      },
      {
        id: 22,
        cat: "Arsenic Toxicity",
        src: "Questions.pdf #24",
        q: "Which of the following heavy metals induces GIT toxicity symptoms similar to cholera?",
        opts: ["Lead", "Iron", "Arsenic", "Mercury"],
        ans: 2,
        exp: "التسمم الحاد بالزرنيخ (Arsenic) بيعمل إسهال مائي شديد جداً وقيء بيسموه (rice-water stools) شبه الكوليرا بالظبط!"
      },
      {
        id: 23,
        cat: "Arsenic Toxicity",
        src: "Questions.pdf #25",
        q: "Fingernails and hair can be diagnostic for the time of exposure of:",
        opts: ["Current mercury toxicity", "Current and past lead toxicity", "Current and past arsenic toxicity", "Current arsenic toxicity only"],
        ans: 2,
        exp: "الزرنيخ (Arsenic) بيترسب في الكيراتين بتاع الشعر والضوافر، فبنقدر نعرف منه وقت التعرض الحالي والقديم (Current and past arsenic toxicity)."
      },
      {
        id: 24,
        cat: "Arsenic Toxicity",
        src: "Questions.pdf #26",
        q: "Which of the following mechanisms describes As⁵⁺ toxicity?",
        opts: ["Hemolysis to RBCs", "Inhibition of oxidative phosphorylation and ATP production", "Inhibition of K⁺ channels", "Inhibition of heme synthesis"],
        ans: 1,
        exp: "الزرنيخ الخماسي (As⁵⁺) بيحل محل الفوسفات غير العضوي في التفاعلات، فبيوقف الـ Oxidative phosphorylation ويقلل إنتاج الـ ATP."
      },

      // ==================== CYANIDE TOXICITY ====================
      {
        id: 25,
        cat: "Cyanide Toxicity",
        src: "Questions.pdf #27",
        q: "Cyanide causes histotoxic anoxia by binding to:",
        opts: ["Iron in cytochrome oxidase", "Hemoglobin", "Oxygen", "ATP"],
        ans: 0,
        exp: "السيانيد (CN⁻) بيمسك في الحديد (Fe³⁺) جوه إنزيم Cytochrome oxidase في الميتوكوندريا، فالخلية مش بتعرف تستخدم الأكسجين (Histotoxic hypoxia)."
      },
      {
        id: 26,
        cat: "Cyanide Toxicity",
        src: "Questions.pdf #28",
        q: "Deep respiration, gasping, and apnea are common clinical symptoms of:",
        opts: ["CO toxicity", "Salicylate toxicity", "Cyanide toxicity", "Digoxin toxicity"],
        ans: 2,
        exp: "التنفس العميق واللهاث (Gasping) وبعده توقف التنفس (Apnea) من الأعراض التنفسية المميزة جداً لتسمم السيانيد (Cyanide)."
      },
      {
        id: 27,
        cat: "Cyanide Toxicity",
        src: "Questions.pdf #29",
        q: "Regarding acute toxicity of cyanide, which of the following is INCORRECT?",
        opts: ["Deep respiration and Gasping", "Odor of bitter almond", "Red discoloration of the skin", "Foaming at the mouth"],
        ans: 2,
        exp: "السيانيد بيعمل تنفس عميق، ريحة اللوز المر (Bitter almond)، ورغاوي من الفم. إنما اللون الأحمر الكرزي للجلد (Cherry-red skin) ده مشهور مع الـ CO أكتر."
      },
      {
        id: 28,
        cat: "Cyanide Toxicity",
        src: "Questions.pdf #30",
        q: "Odor of bitter almond is characteristic for:",
        opts: ["CO toxicity", "Salicylate toxicity", "Cyanide toxicity", "Digoxin toxicity"],
        ans: 2,
        exp: "ريحة اللوز المر (Odor of bitter almond) دي العلامة المميزة المشهورة جداً لغاز السيانيد (Cyanide)."
      },
      {
        id: 29,
        cat: "Cyanide Toxicity",
        src: "Questions.pdf #31",
        q: "Amyl nitrite is a lifesaving antidote for:",
        opts: ["CO toxicity", "Arsenic toxicity", "Lead toxicity", "CN toxicity"],
        ans: 3,
        exp: "الـ Amyl nitrite جزء أساسي من الـ Cyanide Antidote Kit؛ بيحول الهيموجلوبين لـ Methemoglobin عشان يشد السيانيد بعيد عن الـ Cytochrome oxidase."
      },
      {
        id: 30,
        cat: "Cyanide Toxicity",
        src: "Questions.pdf #32",
        q: "Nitrite / thiosulphate kit is used as antidote for:",
        opts: ["CO toxicity", "Salicylate toxicity", "Digoxin toxicity", "Cyanide toxicity"],
        ans: 3,
        exp: "كيت الـ Nitrite / thiosulphate مخصص حصرياً لإنقاذ مريض تسمم السيانيد (Cyanide)."
      },
      {
        id: 31,
        cat: "Cyanide Toxicity",
        src: "Questions.pdf #33",
        q: "Sodium thiosulphate is used as a specific antidote against:",
        opts: ["CO toxicity", "Arsenic toxicity", "Lead toxicity", "CN toxicity"],
        ans: 3,
        exp: "الـ Sodium thiosulphate بيدي مجموعة sulfur للسيانيد عشان يتحول لمادة أقل سمية (Thiocyanate) وتنزل في البول."
      },
      {
        id: 32,
        cat: "Cyanide Toxicity",
        src: "Questions.pdf #34",
        q: "All the following antidotes are used for the treatment of cyanide toxicity EXCEPT:",
        opts: ["Amyl nitrite", "Dimercaprol", "Sodium thiosulphate", "Hydroxocobalamin"],
        ans: 1,
        exp: "الـ Amyl nitrite والـ Sodium thiosulphate والـ Hydroxocobalamin كلهم علاج للسيانيد. إنما الـ Dimercaprol (BAL) ده Chelator للمعادن التقيلة زي الزرنيخ والرصاص والزئبق."
      },
      {
        id: 33,
        cat: "Cyanide Toxicity",
        src: "Questions.pdf #35",
        q: "The largest source of airborne cyanide is:",
        opts: ["Vehicle exhaust", "Cigarette smoke", "Fumigation processes", "Combustion of petrochemicals"],
        ans: 1,
        exp: "دخان السجاير (Cigarette smoke) هو أكبر مصدر للتعرض للسيانيد الموجود في الهواء حسب السلايدات."
      },
      {
        id: 34,
        cat: "Cyanide Toxicity",
        src: "Questions.pdf #52",
        q: "Simple asphyxiants are airborne poisons that affect Oxygen by:",
        opts: ["Inhibition of O₂ carrying capacity of blood", "Reduction of tissue utilization of O₂", "Prevention of O₂ entry to the lung", "Destruction of red blood cells"],
        ans: 2,
        exp: "الـ Simple asphyxiants (الخانقات البسيطة) بتزيح الأكسجين من الجو، فبتمنع دخوله للرئة أصلاً (Prevention of O₂ entry to the lung)."
      },
      {
        id: 35,
        cat: "Cyanide Toxicity",
        src: "Questions.pdf #53",
        q: "Sodium thiosulphate is used as a specific antidote for CN toxicity by formation of:",
        opts: ["Nontoxic cyanocobalamin", "Nontoxic thiocyanate", "Nontoxic methemoglobin", "Methylene blue"],
        ans: 1,
        exp: "الـ Sodium thiosulphate بيحول السيانيد السام إلى Nontoxic thiocyanate عشان يخرج بسهولة في البول."
      },

      // ==================== CO TOXICITY ====================
      {
        id: 36,
        cat: "CO Toxicity",
        src: "Questions.pdf #36 & Trial Quiz Q17",
        q: "Methylene chloride, a paint remover, can be inhaled or absorbed through the skin and metabolized in the liver causing toxicity from:",
        opts: ["Cyanide", "CO", "Arsenic", "Mercury"],
        ans: 1,
        exp: "مادة Methylene chloride (مزيل الدهانات) بتتكسر في الكبد وبتتحول جوه الجسم لأول أكسيد الكربون (CO)، فتعمل نفس تسمم الـ CO!"
      },
      {
        id: 37,
        cat: "CO Toxicity",
        src: "Questions.pdf #37",
        q: "Regarding symptoms of CO toxicity, syncope, coma and intermittent convulsions occur at blood concentration:",
        opts: ["20-30%", "30-40%", "50-60%", "60-70%"],
        ans: 2,
        exp: "لما نسبة الـ COHb في الدم توصل لـ 50–60%، بتظهر الأعراض الخطيرة: إغماء (Syncope)، غيبوبة (Coma)، وتشنجات متقطعة."
      },
      {
        id: 38,
        cat: "CO Toxicity",
        src: "Questions.pdf #38 & Trial Quiz Q16",
        q: "Cherry-red skin coloration is a clinical manifestation of:",
        opts: ["Cyanide toxicity", "Digoxin toxicity", "Iron toxicity", "CO toxicity"],
        ans: 3,
        exp: "اللون الأحمر الكرزي للجلد والشفاه (Cherry-red skin) هو أشهر علامة شكلية لتسمم أول أكسيد الكربون (CO)."
      },
      {
        id: 39,
        cat: "CO Toxicity",
        src: "Questions.pdf #39 & Trial Quiz Q18",
        q: "Carbogen mixture is used for the treatment of CO toxicity to:",
        opts: ["Increase degradation of COHb", "Chelate the CO", "Increase dissociation of COHb", "Prevent cerebral edema"],
        ans: 2,
        exp: "خليط الـ Carbogen (95% O₂ + 5% CO₂) بيحفز مركز التنفس، فبيزود تفكك الـ COHb (Increase dissociation) وطرد الـ CO."
      },
      {
        id: 40,
        cat: "CO Toxicity",
        src: "Questions.pdf #40",
        q: "Hyperbaric oxygen (Pure O₂) is used for the treatment of CO toxicity by:",
        opts: ["Reducing half-life of CO", "Chelating the CO", "Increasing dissociation of COHb", "Preventing cerebral edema"],
        ans: 0,
        exp: "الأكسجين عالي الضغط (Hyperbaric O₂) بيقلل جداً فترة عمر النصف (Half-life) للـ CO في الدم، فبيطلع بسرعة كبيرة."
      },
      {
        id: 41,
        cat: "CO Toxicity",
        src: "Questions.pdf #51",
        q: "Which of the following individuals are at high risk for CO toxicity?",
        opts: ["Patients with Sepsis", "Anemic patients", "Pregnancy", "All given choices"],
        ans: 3,
        exp: "مرضى الـ Sepsis، ومرضى الأنيميا، والحوامل كلهم أكثر عرضة للخطر من تسمم الـ CO لأن نقل الأكسجين عندهم أصلاً حساس أو ضعيف."
      },

      // ==================== PESTICIDES ====================
      {
        id: 42,
        cat: "Pesticides",
        src: "Trial Quiz Q4",
        q: "Regarding cholinesterase inhibitors:",
        opts: ["DUMBELS symptoms are manifested", "Acetylcholine is depleted", "Penicillin is one of them", "All of the above"],
        ans: 0,
        exp: "مثبطات الكولين إستيريز (زي الـ Organophosphorus) بتراكم الأسيتيل كولين مش بتقلله، وبتظهر أعراض الـ Cholinergic syndrome المعروفة باختصار DUMBELS."
      },
      {
        id: 43,
        cat: "Pesticides",
        src: "Questions.pdf #41",
        q: "DDT insecticide induces neuronal hyperexcitability by:",
        opts: ["Increase Na⁺ channels (delaying closure)", "Increase Ca²⁺ channels", "Inhibition of cholinesterase enzyme", "Increase ACh directly"],
        ans: 0,
        exp: "الـ DDT بيأخر قفل قنوات الصوديوم (Na⁺ channels) في الأعصاب، فبيدخل صوديوم زيادة ويعمل استثارة مستمرة (Hyperexcitability)."
      },
      {
        id: 44,
        cat: "Pesticides",
        src: "Questions.pdf #42",
        q: "Pralidoxime (2-PAM) is an antidote used for the management of:",
        opts: ["DDT toxicity", "Nicotine toxicity", "Organophosphorus toxicity", "Red squill toxicity"],
        ans: 2,
        exp: "الـ Pralidoxime (2-PAM) هو الـ Antidote اللي بينشط إنزيم الكولين إستيريز تاني في تسمم الـ Organophosphorus (مع الـ Atropine)."
      },
      {
        id: 45,
        cat: "Pesticides",
        src: "Questions.pdf #43",
        q: "Cholinergic syndrome: miosis, salivation, lacrimation, bronchoconstriction, bradycardia, and ↓ BP are clinical manifestations of:",
        opts: ["DDT", "Parathion", "Pyrethrin", "Red squill"],
        ans: 1,
        exp: "الـ Parathion هو مبيد Organophosphorus، فبيثبط AChE ويعمل أعراض الـ Cholinergic syndrome الكاملة (Miosis, salivation, bradycardia... إلخ)."
      },
      {
        id: 46,
        cat: "Pesticides",
        src: "Questions.pdf #44",
        q: "Which of the following mechanisms describes Sodium fluoroacetate rodenticides?",
        opts: ["Inhibition of cholinesterase enzyme", "Inhibition of tricarboxylic acid and cellular O₂ consumption", "Inhibition of Krebs cycle", "B & C"],
        ans: 3,
        exp: "الـ Sodium fluoroacetate بيتحول لـ Fluorocitrate اللي بيثبط إنزيم Aconitase في دورة كريبس (TCA/Krebs cycle)، وبيقلل استهلاك الأكسجين في الخلايا، فالإجابتين B و C صح!"
      },
      {
        id: 47,
        cat: "Pesticides",
        src: "Questions.pdf #45",
        q: "Which of the following rodenticides has tasteless, odorless characters and can be used as a homicidal agent?",
        opts: ["Warfarin", "Sodium fluoroacetate", "Red squill", "Strychnine"],
        ans: 1,
        exp: "الـ Sodium fluoroacetate (Compound 1080) ملوش طعم ولا ريحة، وعشان كده ممكن يُستخدم في القتل (Homicidal agent)."
      },
      {
        id: 48,
        cat: "Pesticides",
        src: "Questions.pdf #46",
        q: "Which of the following routes of exposure has the lower absorption rate for DDT?",
        opts: ["Dermal exposure", "GIT exposure", "Exposure by inhalation", "None of the above"],
        ans: 0,
        exp: "امتصاص الـ DDT عن طريق الجلد (Dermal exposure) هو الأقل مقارنة بالبلع أو الاستنشاق."
      },
      {
        id: 49,
        cat: "Pesticides",
        src: "Questions.pdf #47",
        q: "Treatment of DDT toxicity includes all the following EXCEPT:",
        opts: ["O₂ therapy", "Gastric decontamination", "Using phenobarbitone or diazepam", "Atropine"],
        ans: 3,
        exp: "علاج الـ DDT بيشمل أكسجين، غسيل معدة، ومهدئات للتشنجات زي Phenobarbitone أو Diazepam. إنما الـ Atropine ده علاج للـ Organophosphorus مش الـ DDT!"
      },
      {
        id: 50,
        cat: "Pesticides",
        src: "Questions.pdf #48",
        q: "DDT is a fat-soluble insecticide that is stored for a long time in:",
        opts: ["Liver", "Adipose tissue", "Kidney", "Hair"],
        ans: 1,
        exp: "لإن الـ DDT بيدوب في الدهون (Fat-soluble)، فبيتخزن لفترات طويلة جوه الأنسجة الدهنية (Adipose tissue)."
      },
      {
        id: 51,
        cat: "Pesticides",
        src: "Questions.pdf #49",
        q: "Which of the following rodenticides has minimal or lower toxicity on humans due to its vomiting effect?",
        opts: ["Sodium fluoroacetate", "Red squill", "Warfarin", "Strychnine"],
        ans: 1,
        exp: "الـ Red squill بينشط الـ CTZ في الإنسان فيعمل قيء شديد يطلع السم برا الجسم، لكن الفيران معندهاش مركز قيء فبتموت."
      },
      {
        id: 52,
        cat: "Pesticides",
        src: "Questions.pdf #50",
        q: "Red squill is a pesticide that is used as a:",
        opts: ["Insecticide", "Herbicide", "Rodenticide", "Fungicide"],
        ans: 2,
        exp: "الـ Red squill مُصنف كمبيد قوارض (Rodenticide)."
      },

      // ==================== GENERAL / TRIAL QUIZ ====================
      {
        id: 53,
        cat: "General / Trial Quiz",
        src: "Trial Quiz Q1",
        q: "Penicillin can:",
        opts: ["Never cause a hypersensitivity reaction", "Be always safe", "Be toxic if co-administered with probenecid", "A and C"],
        ans: 2,
        exp: "الـ Probenecid بيمنع خروج البنسلين من الكلى، فبيرفع تركيزه في الدم وممكن يوصله لدرجة السمية (إنما طبعاً البنسلين ممكن يعمل حساسية عادي)."
      },
      {
        id: 54,
        cat: "General / Trial Quiz",
        src: "Trial Quiz Q2",
        q: "Right ascending arrangement of routes according to bioavailability:",
        opts: ["Inhalation < dermal < injection", "None of them are correct", "Dermal < injection < oral", "Oral < inhalation < injection"],
        ans: 3,
        exp: "الترتيب التصاعدي الصح للتوافر الحيوي (Bioavailability) هو: الفم (Oral) أقل، وبعده الاستنشاق (Inhalation)، وأعلى حاجة الحقن (Injection)."
      },
      {
        id: 55,
        cat: "General / Trial Quiz",
        src: "Trial Quiz Q3",
        q: "Presence of hand needle marks:",
        opts: ["Indicates drug abuse", "Can give information about the toxic agent", "All of the above", "Is one of the skin clinical assessment methods"],
        ans: 2,
        exp: "علامات الإبر في اليد بتدل على تعاطي مخدرات، وبتدينا معلومة عن نوع المادة السامة، وتعتبر من طرق فحص الجلد الإكلينيكي — يعني كل الإجابات صح!"
      },
      {
        id: 56,
        cat: "General / Trial Quiz",
        src: "Trial Quiz Q5",
        q: "Intestinal flora plays a role in toxicokinetics:",
        opts: ["It produces an enzyme that helps make toxic agents more absorbed", "None of the above", "It causes infection", "It increases secretion of toxicants through kidney"],
        ans: 0,
        exp: "البكتيريا النافعة في الأمعاء (Intestinal flora) بتفرز إنزيمات ممكن تغير شكل بعض السموم أو تفككها وتزود امتصاصها."
      },
      {
        id: 57,
        cat: "General / Trial Quiz",
        src: "Trial Quiz Q6",
        q: "Regarding interaction between toxicants:",
        opts: ["All of the above", "Additive: combined effect of two chemicals is equal to the sum of the effects", "Synergism: A:20%, B:30%, Total effect = 50%", "Antagonism: combined effect of two chemicals is greater than the sum"],
        ans: 1,
        exp: "التأثير التجميعي (Additive) معناه إن تأثير مادتين مع بعض بيساوي مجموع تأثير كل واحدة لوحدها (2+3=5). أما Synergism فأكبر من المجموع، و Antagonism فأقل من المجموع."
      }
    ];

    let currentCategory = "All Lectures";
    let answersState = {}; // { qId: selectedOptionIndex }

    const filtersEl = document.getElementById("category-filters");
    const containerEl = document.getElementById("quiz-container");
    const statAnswered = document.getElementById("stat-answered");
    const statTotal = document.getElementById("stat-total");
    const statCorrect = document.getElementById("stat-correct");
    const statWrong = document.getElementById("stat-wrong");
    const progressBar = document.getElementById("progress-bar");
    const resetBtn = document.getElementById("reset-btn");

    function renderFilters() {
      filtersEl.innerHTML = "";
      CATEGORIES.forEach(cat => {
        const count = cat === "All Lectures"
          ? QUESTIONS.length
          : QUESTIONS.filter(q => q.cat === cat).length;
        const btn = document.createElement("button");
        const active = cat === currentCategory;
        btn.className = `px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-semibold border transition cursor-pointer ${
          active
            ? "bg-teal-700 text-amber-50 border-teal-700 shadow-sm"
            : "bg-[#fdfcf8] text-stone-600 border-[#ddd6c7] hover:border-teal-600 hover:text-teal-800"
        }`;
        btn.textContent = `${cat} (${count})`;
        btn.onclick = () => {
          currentCategory = cat;
          renderFilters();
          renderQuestions();
        };
        filtersEl.appendChild(btn);
      });
    }

    function updateStats() {
      const answeredIds = Object.keys(answersState);
      const answeredCount = answeredIds.length;
      let correctCount = 0;
      let wrongCount = 0;
      answeredIds.forEach(id => {
        const q = QUESTIONS.find(item => item.id === Number(id));
        if (q) {
          if (answersState[id] === q.ans) correctCount++;
          else wrongCount++;
        }
      });

      statTotal.textContent = QUESTIONS.length;
      statAnswered.textContent = answeredCount;
      statCorrect.textContent = correctCount;
      statWrong.textContent = wrongCount;
      const pct = QUESTIONS.length ? Math.round((answeredCount / QUESTIONS.length) * 100) : 0;
      progressBar.style.width = `${pct}%`;
    }

    function renderQuestions() {
      const list = currentCategory === "All Lectures"
        ? QUESTIONS
        : QUESTIONS.filter(q => q.cat === currentCategory);

      containerEl.innerHTML = "";
      const letters = ["A", "B", "C", "D"];

      list.forEach((item, idx) => {
        const chosen = answersState[item.id];
        const isAnswered = chosen !== undefined;
        const isCorrect = chosen === item.ans;

        const card = document.createElement("div");
        card.className = "bg-[#fdfcf8] border border-[#e5dfd3] rounded-2xl p-5 shadow-sm";

        // Header row
        const meta = document.createElement("div");
        meta.className = "flex flex-wrap items-center justify-between gap-2 mb-3";
        meta.innerHTML = `
          <span class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-amber-50 text-amber-800 border border-amber-200/80">${item.cat}</span>
          <span class="text-xs text-stone-400 font-medium">${item.src}</span>
        `;
        card.appendChild(meta);

        // Question text
        const qText = document.createElement("h2");
        qText.className = "text-sm sm:text-base font-bold text-slate-900 leading-relaxed mb-4";
        qText.textContent = `${idx + 1}. ${item.q}`;
        card.appendChild(qText);

        // Options
        const optsWrap = document.createElement("div");
        optsWrap.className = "grid grid-cols-1 gap-2.5";

        item.opts.forEach((opt, optIdx) => {
          const btn = document.createElement("button");
          btn.disabled = isAnswered;
          let classes = "option-btn w-full text-left px-4 py-3 rounded-xl border text-sm font-medium flex items-center gap-3 ";

          if (!isAnswered) {
            classes += "bg-[#f8f5ee] border-[#e2dacb] text-stone-800 cursor-pointer";
          } else if (optIdx === item.ans) {
            classes += "bg-emerald-50 border-emerald-500 text-emerald-900 font-bold cursor-default";
          } else if (optIdx === chosen && optIdx !== item.ans) {
            classes += "bg-rose-50 border-rose-500 text-rose-900 font-bold cursor-default";
          } else {
            classes += "bg-[#f8f5ee]/50 border-[#ece6da] text-stone-400 cursor-default";
          }

          btn.className = classes;
          btn.innerHTML = `
            <span class="w-7 h-7 rounded-lg flex-shrink-0 flex items-center justify-center text-xs font-extrabold ${
              isAnswered && optIdx === item.ans
                ? "bg-emerald-600 text-white"
                : isAnswered && optIdx === chosen
                ? "bg-rose-600 text-white"
                : "bg-[#fdfcf8] border border-[#d6cec0] text-teal-800"
            }">${letters[optIdx]}</span>
            <span class="flex-1">${opt}</span>
            ${isAnswered && optIdx === item.ans ? '<span class="text-emerald-600 font-bold text-base">✓</span>' : ''}
            ${isAnswered && optIdx === chosen && optIdx !== item.ans ? '<span class="text-rose-600 font-bold text-base">✕</span>' : ''}
          `;

          if (!isAnswered) {
            btn.onclick = () => {
              answersState[item.id] = optIdx;
              updateStats();
              renderQuestions();
            };
          }

          optsWrap.appendChild(btn);
        });
        card.appendChild(optsWrap);

        // Explanation box (shown after answering)
        if (isAnswered) {
          const expBox = document.createElement("div");
          expBox.className = `mt-4 p-4 rounded-xl border ${
            isCorrect
              ? "bg-emerald-50/80 border-emerald-200"
              : "bg-rose-50/80 border-rose-200"
          }`;
          expBox.innerHTML = `
            <div class="flex items-center justify-between mb-1.5">
              <span class="text-xs sm:text-sm font-extrabold ${isCorrect ? 'text-emerald-700' : 'text-rose-700'}">
                ${isCorrect ? 'إجابة صح! عاش جداً' : `إجابة غلط — الصح هو (${letters[item.ans]}): ${item.opts[item.ans]}`}
              </span>
            </div>
            <p class="ar-text text-sm text-slate-700 leading-relaxed font-medium">${item.exp}</p>
          `;
          card.appendChild(expBox);
        }

        containerEl.appendChild(card);
      });
    }

    resetBtn.onclick = () => {
      answersState = {};
      updateStats();
      renderQuestions();
    };

    // Init
    updateStats();
    renderFilters();
    renderQuestions();
  </script>
</body>
</html>
