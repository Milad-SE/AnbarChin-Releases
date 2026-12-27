<div align="center">

# انبارچین | AnbarChin (`v3.2.0`)

**سامانه دسکتاپ هوشمند مدیریت ظروف، موجودی کالا، قیمت‌گذاری و پیش‌فاکتور**  
**Modern Windows Desktop Inventory, Kitchenware, Pricing & Invoicing App**

[![Download Latest](https://img.shields.io/badge/Download-AnbarChin%20v3.2.0-06b6d4?style=for-the-badge)](https://github.com/Milad-SE/AnbarChin-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0284c7?style=for-the-badge)](https://github.com/Milad-SE/AnbarChin-Releases/releases/latest)
[![Author](https://img.shields.io/badge/Author-Milad--SE-0f172a?style=for-the-badge)](https://github.com/Milad-SE)

[**🇮🇷 راهنمای کامل فارسی**](#راهنمای-فارسی) &nbsp;|&nbsp; [**🇬🇧 English User Guide**](#english-user-guide) &nbsp;|&nbsp; [**📥 صفحه دانلود مستقیم / Releases**](https://github.com/Milad-SE/AnbarChin-Releases/releases/latest)

</div>

> **توجه / Notice:** این مخزن صرفاً مرکز **دانلود رسمی فایل‌های نصبی** نرم‌افزار انبارچین است؛ کد منبع نرم‌افزار خصوصی بوده و تمامی حقوق آن متعلق به **`Milad-SE`** است.  
> *This repository hosts official public installers and releases for AnbarChin. Source code is proprietary and closed-source (`All Rights Reserved — Milad-SE`).*

---

<a id="راهنمای-فارسی"></a>

<div dir="rtl" align="right">

# 🇮🇷 دانلود و راهنمای کامل استفاده از انبارچین (`v3.2.0`)

### 📥 دانلود آخرین نسخه (ویندوز ۱۰ و ۱۱ — ۶۴ بیتی)

از صفحه **[آخرین انتشار (Releases)](https://github.com/Milad-SE/AnbarChin-Releases/releases/latest)** یکی از دو فایل زیر را دانلود کنید:

1. **`AnbarChin-Setup-v3.2.0.exe` (پیشنهادی):** نصاب گرافیکی تک‌فایلی ویندوز با ساخت خودکار میانبر دسکتاپ، منوی استارت و ثبت حذف‌کننده استاندارد در تنظیمات ویندوز (در آپدیت‌های بعدی دیتابیس شما کاملاً حفظ می‌شود).
2. **`AnbarChin-v3.2.0-Portable-win-x64.zip`:** نسخه پرتابل فشرده بدون نیاز به نصب (کافی است از حالت فشرده خارج کرده و `AnbarChin.exe` را اجرا کنید).

---

### ✨ امکانات نسخه ۳.۲.۰
* **ثبت‌نام امن، ورود با رمز و بازیابی دوگانه:** ثبت‌نام مدیر در اولین اجرا با رمزنگاری قوی `PBKDF2-SHA256`، قفل سریع (`Ctrl+L`)، قفل خودکار بی‌حرکتی و **بازیابی رمز عبور هم با سوال امنیتی و هم با کد اضطراری ۱۲ کاراکتری** (همراه با دانلود فایل کارت بازیابی).
* **رابط کاربری مدرن، روان و ریسپانسیو:** پنجره بدون کادر ویندوز ۱۱ با دکمه‌های استاندارد بالا-راست، تم تیره و روشن، فونت فارسی `Vazirmatn`، ستون ظروف جمع‌شونده و پنجره **راهنمای درون‌برنامه‌ای (`F1`)**.
* **جستجوی سراسری هوشمند (`Ctrl+K`):** جستجوی هم‌زمان در نام و توضیحات همه ظروف و نام و کد تمامی کالاها با پرش مستقیم به ردیف کالا.
* **مدیریت ظروف و چیدمان آزاد:** ۷ برچسب رنگی برای ظروف، فیلد توضیحات/قفسه، کپی کامل ظرف با یک کلیک و تغییر ترتیب با کشیدن و رها کردن (`Drag & Drop`).
* **جدول سریع کالاها و تغییر قیمت گروهی:** ثبت پیاپی با `Enter`، ویرایش مستقیم هر سلول، واحدهای شمارش قابل تعریف (`عدد`، `دسته`، `سرویس`، `جین`، `کارتن`، `بسته`، `جفت` و...)، تغییر گروهی قیمت‌ها (درصدی یا مبلغی + رند خودکار)، فیلتر ناموجودها، مرتب‌سازی ستون‌ها، انتقال کالا بین ظروف، **بازگردانی (`Ctrl+Z`)** و **معادل حروفی جمع کل به فارسی**.
* **چاپ دوحالته همیشه سفید + `Excel`:** چاپ **پیش‌فاکتور مالی** (با نام فروشگاه، خریدار، تخفیف و مبلغ حروفی) یا **لیست انبارگردانی بدون قیمت** با برگه کاملاً سفید در هر دو تم تیره و روشن + خروجی و ورودی فایل اکسل (`.xlsx` / `.csv`).
* **پشتیبان‌گیری خودکار و دستی:** نگهداری خودکار ۷ نسخه بکاپ چرخشی + تهیه و بازیابی یک‌کلیکی فایل پشتیبان.

---

### 📖 راهنمای سریع کار با بخش‌های برنامه
1. **اولین ورود و ثبت‌نام:** پس از نصب و اجرا، نام فروشگاه/مدیر، نام کاربری، رمز عبور و سوال امنیتی خود را وارد کنید و در مرحله بعد فایل **کارت کد بازیابی اضطراری** را دانلود و نگهداری کنید.
2. **افزودن ظرف:** روی دکمه **«افزودن ظرف جدید»** (`Ctrl+N`) کلیک کرده و نام، توضیح و رنگ دلخواه را انتخاب کنید.
3. **ثبت سریع کالاها:** در ردیف سبز انتهای جدول، نام کالا را بنویسید و با زدن `Enter` به‌ترتیب به کد/توضیح، قیمت واحد و تعداد بروید تا با `Enter` نهایی ثبت شود.
4. **تغییر گروهی قیمت‌ها:** دکمه **«تغییر قیمت گروهی»** در بالای جدول را بزنید تا قیمت کل ظرف یا موارد تیک‌خورده را به درصد یا مبلغ ثابت تغییر داده و رند کنید (همراه با دکمه `بازگردانی`).
5. **چاپ و ذخیره `PDF`:** در صورت نیاز تیک کالاهای دلخواه را بزنید و دکمه **«چاپ / پیش‌فاکتور»** (`Ctrl+P`) را بزنید؛ حالت پیش‌فاکتور یا انبارگردانی را انتخاب کنید و در پنجره پیش‌نمایش چاپ بگیرید یا روی `Microsoft Print to PDF` ذخیره کنید.
6. **راهنمای کامل درون برنامه:** در هر لحظه با کلیک روی دکمه **«راهنما»** در نوار بالایی یا فشردن کلید `F1` می‌توانید راهنمای کامل تمام بخش‌ها و میانبرها را ببینید.

### ⌨️ کلیدهای میانبر

| عملکرد | میانبر |
| :--- | :---: |
| جستجوی سراسری در کل برنامه | `Ctrl + K` |
| افزودن ظرف جدید | `Ctrl + N` |
| چاپ / خروجی `PDF` | `Ctrl + P` |
| بازگردانی آخرین حذف یا تغییر (`Undo`) | `Ctrl + Z` |
| قفل سریع برنامه | `Ctrl + L` |
| راهنمای درون‌برنامه‌ای | `F1` |

### 💻 پیش‌نیاز و محل ذخیره اطلاعات
* **سیستم‌عامل:** ویندوز ۱۰ یا ۱۱ (۶۴ بیتی)
* **پیش‌نیاز:** `.NET Desktop Runtime 8.0` (یا نسخه‌های ۹ و ۱۰) و `Microsoft Edge WebView2` (به‌طور پیش‌فرض روی ویندوز ۱۱ نصب است)
* **مسیر دیتابیس شما:** `%LocalAppData%\AnbarChin\anbarchin.db` (هنگام نصب نسخه‌های جدیدتر یا حذف برنامه، اطلاعات شما کاملاً امن و دست‌نخورده می‌ماند.)

</div>

---

<a id="english-user-guide"></a>

# 🇬🇧 Download & Complete English User Guide — AnbarChin (`v3.2.0`)

### 📥 Download Latest Release (Windows 10 / 11 — 64-bit)

Grab the latest release from **[GitHub Releases](https://github.com/Milad-SE/AnbarChin-Releases/releases/latest)**:

1. **`AnbarChin-Setup-v3.2.0.exe` (Recommended):** Single-file Windows graphical installer with Desktop & Start Menu shortcuts and standard Windows Uninstaller registration (safely preserves your database on upgrades).
2. **`AnbarChin-v3.2.0-Portable-win-x64.zip`:** Portable zero-install edition (extract and run `AnbarChin.exe`).

---

### ✨ Highlights in v3.2.0
* **Secure Registration & Dual-Method Password Recovery:** First-run admin account setup (`PBKDF2-SHA256`, 210k iterations), instant lock (`Ctrl+L`), inactivity auto-lock, and password recovery via **Security Question** OR **12-char Emergency Recovery Code** (downloadable `.txt` card).
* **Modern Frameless Responsive Desktop UI:** Windows 11 frameless titlebar with standard top-right window controls, Dark/Light themes, collapsible sidebar, offline `Vazirmatn` font, and built-in **User Guide (`F1`)**.
* **Global Search (`Ctrl+K`) & Bulk Pricing:** Instant search across every dish and item code, percentage/fixed bulk price updates with auto-rounding, custom units, drag-and-drop sorting, dish duplication, item transfer, **Undo (`Ctrl+Z`)**, and Persian written totals.
* **Pure-White Dual-Mode Printing & Excel I/O:** Print as **Financial Invoice** (shop header, customer, discount) or **Warehouse Checklist (no prices)** — always crisp white paper even in Dark Mode — plus `.xlsx` / `.csv` Excel Export & Import.
* **Rolling Auto-Backups:** Automatically keeps 7 rolling database snapshots plus 1-click manual Backup & Restore.

### 📖 Quick Start
1. **Install & Register:** Launch **`AnbarChin-Setup-v3.2.0.exe`**, install, and complete the first-run setup wizard. Save your Recovery Card `.txt` file in a safe place.
2. **Create Dishes:** Click **"افزودن ظرف جدید"** (`Ctrl+N`) to add categories with custom color tags and shelf descriptions.
3. **Add & Edit Items:** Enter items in the emerald bottom row using `Enter` to move across fields rapidly, or click any existing cell to edit inline.
4. **Print / PDF & Excel:** Press `Ctrl+P` to choose Invoice or Warehouse mode (save as PDF via `Microsoft Print to PDF`), or use the Excel buttons to import/export spreadsheets.
5. **Built-in Help:** Press `F1` anytime to open the categorized in-app User Guide.

### ⌨️ Keyboard Shortcuts

| Action | Shortcut |
| :--- | :---: |
| Global Search across all dishes & items | `Ctrl + K` |
| Add New Dish | `Ctrl + N` |
| Print / PDF Setup | `Ctrl + P` |
| Undo last delete or edit | `Ctrl + Z` |
| Instant Lock App | `Ctrl + L` |
| Open Built-in User Guide | `F1` |

### 💻 System Requirements & Data Safety
* **OS:** Windows 10 / 11 (x64)
* **Runtime:** `.NET Desktop Runtime 8.0+` (works with `.NET 8`, `9`, or `10`) and `Microsoft Edge WebView2`
* **Database Location:** `%LocalAppData%\AnbarChin\anbarchin.db` (automatically preserved across upgrades and uninstalls; seamlessly migrates legacy `ZoroufApp` data).

---

### © Copyright
**Copyright © 2025–2026 `Milad-SE`. All Rights Reserved.** See [`LICENSE`](LICENSE).
