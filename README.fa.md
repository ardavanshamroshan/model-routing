<div align="center">
  <img src=".github/readme/banner.png" alt="Model Routing" width="100%">
</div>

<p align="center"><a href="README.md">English</a> · <a href="https://ardavanshamroshan.github.io/ai-skills/fa/skills/model-routing">راهنمای فارسی و نمونه‌درخواست</a> · <a href="README.md#installation">نصب</a></p>

<h1 dir="rtl" lang="fa">انتخاب مدل و سطح استدلال با Model Routing</h1>

<p dir="rtl" lang="fa">اگر <bdi dir="ltr">Node.js</bdi> و <bdi dir="ltr">Git</bdi> نصب هستند، دستور زیر را در پوشهٔ پروژه اجرا کنید. برای کرسر، <code dir="ltr">cursor</code> را جایگزین <code dir="ltr">codex</code> کنید.</p>

```sh
npx skills add ardavanshamroshan/model-routing --skill model-routing --agent codex
```

<p dir="rtl" lang="fa">در گفت‌وگویی تازه، <code dir="ltr">$model-routing</code> را انتخاب کنید و این درخواست را بفرستید.</p>

<blockquote dir="rtl" lang="fa">برای اصلاح غلط املایی و بررسی ثبت تکراری سفارش‌ها در درخواست‌های هم‌زمان چه سطحی از استدلال را پیشنهاد می‌کنی؟ فقط دلیل انتخاب را بگو.</blockquote>

<p dir="rtl" lang="fa"><a href="docs/task-cards.md">مثال عملی</a> · <a href="https://github.com/ardavanshamroshan/model-routing/releases/tag/v1.0.0">دریافت نسخهٔ <bdi dir="ltr">v1.0.0</bdi></a> · <a href="docs/evaluation.md">نتیجهٔ ارزیابی به انگلیسی</a></p>

<p dir="rtl" lang="fa">در این ده مثال، ابتدا سطح استدلال را خودتان انتخاب کنید و سپس دلیل پیشنهاد را بخوانید.</p>

<p dir="rtl" lang="fa">گاهی اصلاح یک غلط املایی و رفع مشکل سفارش تکراری هر دو به تغییر یک خط کد ختم می‌شوند. برای دومی باید بدانم چند درخواست هم‌زمان با چه ترتیبی در پایگاه داده ثبت شده‌اند. این مهارت را برای سنجیدن همین تفاوت پیش از شروع کار ساختم.</p>

<h2 dir="rtl" lang="fa">سه کار در یک صفحهٔ خرید</h2>

<p dir="rtl" lang="fa">برای اصلاح نوشتهٔ دکمه، سطح پایین معمولاً کافی است. افزودن فیلد اجباری به فرم، تغییر اعتبارسنجی و اصلاح آزمون‌ها نمونه‌ای از کار با سطح متوسط است. برای یافتن علت ثبت سفارش تکراری در درخواست‌های هم‌زمان، سطح بالاتر پیشنهاد می‌شود.</p>

<p dir="rtl" lang="fa">این پیشنهادها بر اساس <a href="model-routing/SKILL.md">قواعد قابل تنظیم</a> هستند. ابزار مدل فعال را تغییر نمی‌دهد و قیمت لحظه‌ای را بررسی نمی‌کند. انتخاب نهایی با شماست.</p>

<p dir="rtl" lang="fa">برای پیشنهاد موردی، مهارت را در کدکس یا کرسر فراخوانی کنید. برای دریافت پیشنهاد خودکار در کرسر می‌توانید <a href="rules/model-routing.mdc">قاعدهٔ پروژه</a> را فعال کنید.</p>
