# SENTINEL 6.9.0 — Growth & Verified Operations

## کمپین و انتشار

- پیش‌نمایش اجباری پیش از انتشار کمپین
- تأیید نهایی جداگانه برای ارسال مستقیم یا کانال
- کلید ثابت انتشار برای جلوگیری از Broadcast تکراری
- ثبت Claim، نتیجه، خطا و Receipt هر نسخه کمپین
- انتقال منطق انتشار از `bot.py` به سرویس مستقل

## Growth Link Lab

- مقایسه لینک، کمپین، تبلیغ‌کننده و منبع جذب
- پشتیبانی از First-Touch و Last-Touch بدون دوباره‌شماری درآمد
- ثبت Source، Medium، Creative، Advertiser و Cost
- محاسبه Revenue، CAC، Cost per Join، ROI و ROAS
- نمایش نتایج در پنل تلگرام و Mini App

## تجربه ادمین و Mini App

- نمایش کمپین‌ها، Attribution و Growth Link Lab در Mini App
- حالت ساده مرکز کنترل با مخفی‌کردن تنظیمات در حال توسعه
- حالت حرفه‌ای اختیاری برای مشاهده همه قابلیت‌ها

## معماری، داده و کیفیت

- خواندن مستقیم یک Section از SQLite/PostgreSQL بدون Snapshot کامل
- Query ردیفی محدودشده بر اساس User و Status
- Repositoryهای Recent، By User و By Status
- ایندکس O(1) برای Touch کمپین و تاریخچه لینک‌های هر کاربر
- CI واقعی GitHub Actions
- Quality Proof متصل به Hash سورس
- جلوگیری از Build پس از تغییر سورس بدون اجرای دوباره تست‌ها
- Staging Smoke Test آفلاین و زنده برای ربات و کانال‌ها

## اجرای تست زنده Staging

پس از تنظیم متغیرهای محیطی:

```bash
python scripts/staging_smoke.py --live
```

این تست دسترسی ادمین ربات، ارسال/حذف پیام آزمایشی و ساخت/لغو لینک دعوت را بررسی می‌کند.
