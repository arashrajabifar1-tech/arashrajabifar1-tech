<!-- Profile README: arashrajabifar1-tech -->

<h1 align="center">Hi, I'm Arash Rajabifar 👋</h1>
<p align="center">
  <strong>Computer Engineering Student · Software Developer · Independent Builder</strong><br/>
  I build practical web apps, Android utilities, browser tools, and small games.
</p>

<p align="center">
  <a href="https://github.com/arashrajabifar1-tech?tab=repositories">Browse all repositories</a> ·
  <a href="https://github.com/arashrajabifar1-tech?tab=projects">GitHub Projects</a> ·
  <a href="https://github.com/arashrajabifar1-tech">GitHub profile</a>
</p>

<p align="center">
  <a href="https://github.com/arashrajabifar1-tech/Paint-xp/actions/workflows/android-apk.yml"><img src="https://github.com/arashrajabifar1-tech/Paint-xp/actions/workflows/android-apk.yml/badge.svg?branch=main" alt="XP Paint Android build status"></a>
  <a href="https://github.com/arashrajabifar1-tech/image_cutter/actions/workflows/browser-regression.yml"><img src="https://github.com/arashrajabifar1-tech/image_cutter/actions/workflows/browser-regression.yml/badge.svg?branch=main" alt="Image Studio browser tests"></a>
  <a href="https://github.com/arashrajabifar1-tech/image_cutter/actions/workflows/v3.4-regression.yml"><img src="https://github.com/arashrajabifar1-tech/image_cutter/actions/workflows/v3.4-regression.yml/badge.svg?branch=main" alt="Image Studio API regression tests"></a>
</p>

---

## About me

I'm a computer engineering student interested in turning ideas into useful software. My projects range from local-first browser applications and Android tools to games and development utilities.

I enjoy working across the product lifecycle: understanding a problem, building a focused solution, testing it, documenting its limits, and improving it iteratively. I prefer lightweight solutions that remain usable on modest devices.

- 🔭 **Building:** Web applications, Android tools, creative utilities, and browser-based games.
- 🌱 **Learning:** JavaScript, modern frontend development, software architecture, automated testing, and secure deployment.
- 🧪 **Engineering interests:** GitHub Actions, CI workflows, debugging, offline-first design, and AI-assisted development.
- 🤝 **Open to:** Feedback, collaboration, and suitable junior-level software opportunities.

## Featured work

These six public projects provide a representative view of my work across Android, web applications, media tools, and games.

### 1. XP Paint — browser drawing app with an Android build path

A compact drawing application inspired by the classic Windows Paint workflow. It includes a canvas, drawing and shape tools, selection, text, image import/export, local autosave, and a PWA shell. A Capacitor-based Android packaging workflow is also included.

- **Source code:** [Paint-xp](https://github.com/arashrajabifar1-tech/Paint-xp)
- **Android build workflow:** [GitHub Actions](https://github.com/arashrajabifar1-tech/Paint-xp/actions/workflows/android-apk.yml)
- **Build guide:** [Android build instructions](https://github.com/arashrajabifar1-tech/Paint-xp/blob/main/ANDROID-BUILD-FA.md)
- **Persian documentation:** [README-FA](https://github.com/arashrajabifar1-tech/Paint-xp/blob/main/README-FA.md)
- **Current scope note:** The Layers panel is a UI prototype; true independent multi-layer compositing is not implemented yet.

### 2. Smart Print Pro — multilingual Android printing utility

An Android printing project with a Persian, English, Arabic, and Turkish interface. Its documented workflows include Android system printing, bounded IPP/IPPS network printing, multi-image page layouts, PDF preparation, and experimental device-specific connection paths.

- **Source code:** [Smart-print-pro](https://github.com/arashrajabifar1-tech/Smart-print-pro)
- **Release history and available builds:** [GitHub Releases](https://github.com/arashrajabifar1-tech/Smart-print-pro/releases)
- **Build and validation history:** [GitHub Actions](https://github.com/arashrajabifar1-tech/Smart-print-pro/actions)
- **Installation and troubleshooting:** [Installation guide](https://github.com/arashrajabifar1-tech/Smart-print-pro/blob/main/docs/INSTALLATION.md)
- **Important:** Published APKs are debug-signed test builds. Printer compatibility depends on the exact model and protocol; successful CI does not prove physical printing.

### 3. Subtitle Studio — privacy-first subtitle editor

A lightweight subtitle editor focused on SubRip (SRT) files and local video preview. It supports UTF-8 subtitle import/export, Persian and Arabic text, timestamp editing, caption sorting, find/replace, timing shifts, and validation of common subtitle errors.

- **Source code:** [Subtitle-Studio](https://github.com/arashrajabifar1-tech/Subtitle-Studio)
- **Automated checks:** [Repository Actions](https://github.com/arashrajabifar1-tech/Subtitle-Studio/actions)
- **Issue tracker:** [Report a bug or suggest a feature](https://github.com/arashrajabifar1-tech/Subtitle-Studio/issues)
- **Privacy:** Current subtitle editing and preview happen locally in the browser.
- **Current scope note:** Embedded subtitle extraction, burned-in subtitle OCR, automatic translation, video text removal, and MP4 rendering are not part of the current release.

### 4. Tizandish Image Studio — browser-based image tools

A Persian-first image editor for cropping, conversion, image adjustments, and background-processing workflows. It includes responsive light/dark interfaces and browser-side processing, with an optional server-side viewpoint endpoint for AI-assisted editing when correctly configured.

- **Open the web app:** [Tizandish Image Studio](https://tizandish-image-studio.vercel.app)
- **Source code:** [image_cutter](https://github.com/arashrajabifar1-tech/image_cutter)
- **Browser regression workflow:** [Browser tests](https://github.com/arashrajabifar1-tech/image_cutter/actions/workflows/browser-regression.yml)
- **Experimental API checks:** [v3.4 regression workflow](https://github.com/arashrajabifar1-tech/image_cutter/actions/workflows/v3.4-regression.yml)
- **Deployment note:** The live deployment's active commit and AI provider configuration must be checked independently. AI editing is not represented as available until the deployed API health check and a real provider request succeed.

### 5. Green Escape — mobile-first HTML5 arcade game

A touch-oriented space-action game built with HTML5 Canvas. It includes aircraft gameplay, an Air Brick Breaker mode, stage progression, local progress storage, multilingual interface text, and an installable PWA shell.

- **Play the web game:** [Green Escape](https://sefinehsabz.vercel.app)
- **Source code:** [sefineh_sabz](https://github.com/arashrajabifar1-tech/sefineh_sabz)
- **Browser tests and Android builds:** [GitHub Actions](https://github.com/arashrajabifar1-tech/sefineh_sabz/actions)
- **Releases:** [Downloadable releases](https://github.com/arashrajabifar1-tech/sefineh_sabz/releases)
- **Quality note:** Automated browser checks and Android build workflows are documented in the repository; physical-device gameplay still needs separate verification.

### 6. Hamood Escape — lightweight Persian-first browser game

A compact HTML5 arcade game with a Persian right-to-left interface. The project is designed to run directly in a modern browser and is published through GitHub Pages.

- **Play online:** [Hamood Escape](https://arashrajabifar1-tech.github.io/Hamood-scape/)
- **Source code:** [Hamood-scape](https://github.com/arashrajabifar1-tech/Hamood-scape)
- **Deployment workflow:** [GitHub Actions](https://github.com/arashrajabifar1-tech/Hamood-scape/actions/workflows/deploy-pages.yml)
- **Feedback:** [Issues](https://github.com/arashrajabifar1-tech/Hamood-scape/issues)

## More projects

- [Smart Tunnel Pro](https://github.com/arashrajabifar1-tech/SmartTunnelpro) — Android VPN client project exploring Android `VpnService` and sing-box integration. Review the repository's release notes carefully: source and published APK versions may differ.
- [Space Cadet Reborn](https://github.com/arashrajabifar1-tech/Space-Cadet-Pinball-Xp) — Android porting project based on existing open-source Space Cadet Pinball engine work. Build, device validation, and third-party asset-rights checks remain important outstanding tasks.
- [Image Cutter](https://github.com/arashrajabifar1-tech/image_cutter) — the source repository behind Tizandish Image Studio.
- [All public repositories](https://github.com/arashrajabifar1-tech?tab=repositories) — browse the complete public project list.

## Technologies & tools

**Used in projects:** HTML5, CSS, JavaScript, PHP, Python, C++, SQL, Android, Capacitor, Git, GitHub, GitHub Actions, and Vercel.

**Currently strengthening:** JavaScript fundamentals, frontend engineering, application architecture, automated testing, debugging, and secure deployment.

I describe these as technologies I have worked with or am actively learning—not as claims of expert-level proficiency.

## How I approach development

- Keep applications lightweight and practical for modest hardware.
- Prefer local processing and privacy-conscious defaults where feasible.
- Separate stable functionality from experimental features.
- Use automated tests where practical, while distinguishing CI results from real-device validation.
- Document limitations and compatibility requirements clearly.
- Respect upstream licenses, third-party assets, credentials, and user data.

## فارسی

سلام! من آرش رجبی‌فر، دانشجوی مهندسی کامپیوتر و توسعه‌دهندهٔ مستقل پروژه‌های نرم‌افزاری هستم. روی برنامه‌های وب، ابزارهای اندرویدی، ویرایشگرهای سبک، ابزارهای رسانه‌ای و بازی‌های مرورگری کار می‌کنم.

### نمونه‌کارهای منتخب

- **[XP Paint](https://github.com/arashrajabifar1-tech/Paint-xp):** برنامه نقاشی با ابزارهای کلاسیک، ذخیره محلی، خروجی تصویر و مسیر ساخت اندروید.
- **[Smart Print Pro](https://github.com/arashrajabifar1-tech/Smart-print-pro):** ابزار چاپ اندرویدی چندزبانه با آماده‌سازی PDF و مسیرهای مختلف چاپ؛ سازگاری چاپگر باید برای مدل واقعی بررسی شود.
- **[Subtitle Studio](https://github.com/arashrajabifar1-tech/Subtitle-Studio):** ویرایش زیرنویس SRT، تنظیم زمان‌بندی و پیش‌نمایش ویدئو به‌صورت محلی.
- **[Tizandish Image Studio](https://tizandish-image-studio.vercel.app):** ویرایش، برش و تبدیل تصویر در مرورگر؛ قابلیت AI به پیکربندی سرویس وابسته است.
- **[Green Escape](https://sefinehsabz.vercel.app):** بازی اکشن فضایی با کنترل لمسی، حالت آجرشکن و مراحل متنوع.
- **[Hamood Escape](https://arashrajabifar1-tech.github.io/Hamood-scape/):** بازی سبک HTML5 با رابط فارسی و انتشار از طریق GitHub Pages.

### مهارت‌ها و مسیر یادگیری

با HTML، CSS، JavaScript، PHP، Python، C++، SQL و ابزارهایی مانند Git، GitHub Actions، Capacitor و Vercel کار کرده‌ام و همچنان در حال تقویت مهارت‌هایم، به‌ویژه در جاوااسکریپت، تست نرم‌افزار و معماری برنامه‌ها هستم.

هدفم ساخت نرم‌افزارهای کاربردی، سبک، قابل نگهداری و قابل اعتماد است. در معرفی پروژه‌ها، قابلیت‌های پیاده‌سازی‌شده را از امکانات آزمایشی یا برنامه‌های آینده جدا می‌کنم.


## Tizandish Studio

<p align="center">
  <img src="assets/tizandish-studio-avatar.webp" width="104" alt="Tizandish Studio logo" />
</p>

**Tizandish (تیزاندیش)** is my independent technology and creative studio initiative. I use it as a home for practical software products, experiments, and collaborative digital projects—not as a claim that every idea listed here is already a finished commercial service.

The studio's direction brings together:

- **Software development:** lightweight web applications, Android utilities, browser-based tools, and interactive experiences.
- **AI and automation:** useful AI-assisted workflows, developer tools, project automation, and responsible integrations.
- **Creative technology:** image and media utilities, subtitle workflows, productivity tools, and digital experiences.
- **Engineering foundations:** testing, debugging, secure integrations, documentation, deployment, and maintainable architecture.

### Collaboration

I'm interested in constructive collaborations with developers, designers, researchers, educators, and people with practical product ideas. Possible ways to work together include:

- Building and improving open-source projects.
- Prototyping useful web or Android applications.
- Exploring AI-assisted tools and workflow automation.
- UX, accessibility, localization, and Persian-language software.
- Testing, documentation, code review, and technical research.

I welcome clear proposals, honest feedback, and small experiments that can grow into reliable products. I aim to communicate project status transparently and distinguish working features from prototypes and future plans.

**Studio presence:** [Telegram](https://t.me/Tizandish_studio) · [Rubika](https://rubika.ir/Tizandish_studio)

### تیزاندیش | استودیو فناوری و خلاقیت

«تیزاندیش» نام فعالیت مستقل من در حوزه فناوری و خلاقیت دیجیتال است؛ بستری برای توسعه نرم‌افزارهای کاربردی، ابزارهای هوشمند، اتوماسیون و همکاری‌های فنی. تمرکز این استودیو بر ساخت راهکارهای سبک و قابل استفاده، توسعه وب و اندروید، ابزارهای مبتنی بر هوش مصنوعی، محصولات رسانه‌ای و بهبود تجربه کاربری است.

از همکاری سازنده با برنامه‌نویسان، طراحان، پژوهشگران، دانشجویان و صاحبان ایده استقبال می‌کنم؛ به‌ویژه در زمینه توسعه متن‌باز، ساخت نمونه اولیه، تست و بهبود نرم‌افزار، ابزارهای هوشمند، بومی‌سازی فارسی و پژوهش‌های کاربردی.

هدف تیزاندیش تبدیل ایده‌های مفید به محصولات قابل اتکا و مستند است؛ با شفافیت درباره وضعیت واقعی هر قابلیت و احترام به امنیت، حریم خصوصی و مجوزهای نرم‌افزاری.

---

<p align="center">
  <em>Thanks for visiting. Feedback, ideas, and thoughtful collaboration are welcome.</em><br/>
  <strong>از بازدیدت ممنونم؛ از پیشنهادها و همکاری‌های سازنده استقبال می‌کنم.</strong>
</p>
