<div align="center">

# 🕌 Adhan DZ — الأذان الجزائر

**Prayer times for every Algerian city, a Dynamic-Island-style adhan notch, adhkar reminders, and an optional floating countdown — all offline, on your Windows desktop.**

[English](#english) · [العربية](#arabic)

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-blue)
![Electron](https://img.shields.io/badge/Electron-TypeScript-47848F)
![Offline](https://img.shields.io/badge/works-100%25%20offline-brightgreen)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

<!-- Add screenshots here, e.g.:
<img src="docs/screenshots/notch.png" width="600" alt="Adhan notch" />
-->

</div>

---

<a id="english"></a>

## English

### ✨ Features

- **All of Algeria** — the 58 wilayas plus communes and towns, with fast fuzzy search in Arabic and Latin letters (accent-insensitive). Manual latitude/longitude entry is also supported.
- **Accurate prayer times** — calculated offline with the `adhan` library, using Fajr 18° / Isha 17° (the angles used in Algeria), time zone `Africa/Algiers`. Per-prayer minute offsets let you match your local mosque or the official timetable.
- **Adhan notch** — a frameless, always-on-top pill at the top of your screen that expands at prayer time, shows the prayer name, time, and city, plays the adhan without stealing focus, then shows the dua after the adhan.
- **Adhkar & dua reminders** — morning/evening adhkar, post-prayer adhkar, Friday reminders, Quranic and prophetic duas, and Ramadan extras (imsak/iftar countdown), shown as a slim, non-intrusive notch with configurable interval and quiet hours.
- **Floating countdown notch (optional)** — a small always-on-top pill showing the next prayer and the remaining time, with a progress ring. Turn it on from *Settings → Floating bar*. Attach it to the top center or drag it anywhere.
- **Hijri date** with a manual ±2 day adjustment (months in Algeria are set by moon sighting).
- **Arabic-first UI** with full RTL support, plus French and English; dark and light themes.
- **Private by design** — no accounts, no telemetry, no internet needed at runtime.

### 🧰 Tech stack

Electron · TypeScript · Vite · React · Tailwind CSS · [`adhan`](https://github.com/batoulapps/adhan-js) · `electron-store` · `electron-builder`

### 🚀 Getting started

**Requirements:** [Node.js](https://nodejs.org) (LTS) and Git.

```bash
git clone https://github.com/<your-username>/adhan-dz.git
cd adhan-dz
npm install
npm run dev
```

### 📦 Build a Windows installer

```bash
npm run dist
```

The installer (`Setup.exe`) and a portable `.exe` are written to the output folder (usually `release/` or `dist/`).

> Windows SmartScreen may warn on first launch because the app is not code-signed. Click **More info → Run anyway**.

### 🧪 Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Run the app in development mode |
| `npm run build` | Build the app |
| `npm run dist` | Build the Windows installer and portable app |
| `npm test` | Run the unit tests |

### 🔊 Adhan audio

No adhan recordings are bundled, to avoid copyright issues. You can:

- Drag and drop your own `.mp3` / `.ogg` files into the app, or
- Place them in `assets/adhan/` and register them in `assets/adhan/manifest.json`.

Only freely licensed recordings (public domain / CC0) should be committed to this repository, with credits in `CREDITS.md`.

### 📿 Adhkar content

The adhkar are stored in `data/adhkar.json`, each with its source (Quran surah:ayah or hadith reference). The content is meant to come only from the Quran and authentic sources such as *Hisn al-Muslim*. Please verify the text and sources before relying on them, and open an issue if you spot a mistake.

### 🏙️ Cities data

`cities.json` is generated offline from GeoNames (country `DZ`) by `scripts/build-cities.ts`. The generated file is already included, so you only need to re-run the script to refresh the data.

### 🛠️ Troubleshooting

**`npm : File ... cannot be loaded because running scripts is disabled`** (PowerShell on Windows)

Run this once, then try again:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

**`Could not read package.json`**

You are not inside the project folder. Move into it first with `cd`:

```bash
cd path\to\adhan-dz
```

**Times differ from my mosque by a minute or two**

Use the per-prayer offsets in *Settings → Calculation*.

### ⚠️ Disclaimer

Calculated times can differ by a minute or two from the official timetable of the Ministry of Religious Affairs. Always rely on your local mosque or the official timetable for religious obligations.

### 🤝 Contributing

Issues and pull requests are welcome. For larger changes, please open an issue first to discuss what you would like to change.

### 📄 License

[MIT](LICENSE) — replace with your preferred license.

---

<a id="arabic"></a>

<div dir="rtl">

## العربية

### ✨ المميزات

- **كل مدن الجزائر** — الولايات الـ58 مع البلديات والمدن، وبحث سريع بالحروف العربية واللاتينية. ويمكن أيضًا إدخال خط العرض والطول يدويًا.
- **مواقيت دقيقة** — تُحسب دون إنترنت بمكتبة `adhan` بزاوية الفجر 18° والعشاء 17° (المعتمدة في الجزائر)، وبتوقيت `Africa/Algiers`. ويمكنك ضبط فارق دقائق لكل صلاة لتطابق مسجدك أو الجدول الرسمي.
- **Notch الأذان** — شريط عائم بلا إطار يظهر أعلى الشاشة فوق كل النوافذ، ويتمدد عند دخول الوقت ليعرض اسم الصلاة والوقت والمدينة، ويشغّل الأذان دون سحب التركيز من عملك، ثم يعرض دعاء ما بعد الأذان.
- **أذكار وأدعية تذكيرية** — أذكار الصباح والمساء، وأذكار بعد الصلاة، وتذكيرات الجمعة، وأدعية قرآنية ونبوية، وإضافات رمضان (العدّ التنازلي للإمساك والإفطار)، وتظهر في شريط خفيف غير مزعج مع فترات زمنية وساعات هدوء قابلة للضبط.
- **شريط عائم للوقت المتبقي (اختياري)** — شريط صغير فوق كل النوافذ يعرض الصلاة القادمة والوقت المتبقي مع حلقة تقدّم. يُفعَّل من *الإعدادات ← الشريط العائم*، ويمكن تثبيته أعلى الشاشة أو سحبه إلى أي مكان.
- **التاريخ الهجري** مع تعديل يدوي بمقدار ±2 يوم (لأن الأشهر في الجزائر تُحدَّد بالرؤية).
- **واجهة عربية أولًا** بدعم كامل لاتجاه RTL، مع الفرنسية والإنجليزية، ومظهر داكن وفاتح.
- **خصوصية كاملة** — بلا حسابات ولا تتبّع، ولا يحتاج إنترنت أثناء التشغيل.

### 🚀 طريقة التشغيل

**المتطلبات:** [Node.js](https://nodejs.org) (نسخة LTS) و Git.

```bash
git clone https://github.com/<your-username>/adhan-dz.git
cd adhan-dz
npm install
npm run dev
```

### 📦 بناء ملف التثبيت لويندوز

```bash
npm run dist
```

سيظهر ملف التثبيت (`Setup.exe`) ونسخة محمولة في مجلد المخرجات (غالبًا `release/` أو `dist/`).

> قد يعرض ويندوز تحذير **SmartScreen** عند أول تشغيل لأن التطبيق غير موقّع رقميًا. اختر **More info ثم Run anyway**.

### 🔊 ملفات الأذان الصوتية

لم تُضمَّن تسجيلات أذان في المشروع تفاديًا لمشاكل حقوق النشر. يمكنك:

- سحب ملفاتك الخاصة (`.mp3` / `.ogg`) وإفلاتها داخل التطبيق، أو
- وضعها في المجلد `assets/adhan/` وتسجيلها في `assets/adhan/manifest.json`.

ولا يُضاف إلى المستودع إلا ما رخصته حرّة (ملكية عامة / CC0) مع ذكر المصدر في `CREDITS.md`.

### 📿 محتوى الأذكار

تُحفظ الأذكار في `data/adhkar.json` مع مصدر كل ذكر (سورة:آية أو مرجع الحديث). المقصود أن يكون المحتوى من القرآن الكريم والمصادر الصحيحة مثل «حصن المسلم» فقط. يُرجى التحقق من النصوص والمصادر قبل الاعتماد عليها، وفتح Issue عند ملاحظة أي خطأ.

### 🛠️ حلول لمشاكل شائعة

**ظهور `running scripts is disabled` في PowerShell**

نفّذ هذا الأمر مرة واحدة ثم أعد المحاولة:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

**ظهور `Could not read package.json`**

أنت لست داخل مجلد المشروع. انتقل إليه أولًا بأمر `cd`:

```bash
cd path\to\adhan-dz
```

**الأوقات تختلف عن مسجدي بدقيقة أو دقيقتين**

استعمل فارق الدقائق لكل صلاة من *الإعدادات ← الحساب*.

### ⚠️ تنبيه

قد تختلف الأوقات المحسوبة بدقيقة أو دقيقتين عن الجدول الرسمي لوزارة الشؤون الدينية. اعتمد دائمًا على مسجدك أو الجدول الرسمي في أمور العبادة.

### 🤝 المساهمة

نرحّب بالـ Issues وطلبات الدمج (Pull Requests). وللتغييرات الكبيرة، يُفضّل فتح Issue أولًا لمناقشتها.

### 📄 الرخصة

[MIT](LICENSE) — غيّرها إلى الرخصة التي تفضّلها.

</div>
