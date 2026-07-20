# SENTINEL 6.9.1 — Railway Build Recovery

## اصلاح Build

- حذف `COPY . .` از Dockerfile و جلوگیری از ورود فایل‌های قدیمی مخزن به Image
- ساخت Image فقط از Runtime فشرده، Checksum و Quality Proof تأییدشده
- اضافه‌شدن `.dockerignore` محدود برای کوچک و قطعی‌شدن Build Context
- محدودشدن Source Fingerprint به فایل‌های مؤثر در اجرای ربات
- بی‌اثرشدن مستندات، ZIPهای قدیمی و فایل‌های اضافی GitHub روی Release Gate

## اصلاح Main و Runtime

- بازیابی کامل ساختار ربات پیش از اجرای `main.py`
- اجرای Compile، Release Gate و `main.py --check` داخل Docker Build
- حفظ Docker Entrypoint برای آماده‌سازی Railway Volume و اجرای بدون دسترسی root
- استفاده از Runtime یکسان در Build، تست و اجرای نهایی

## روش صحیح آپلود

محتویات ZIP نهایی را در ریشه مخزن GitHub قرار دهید. فایل‌های ضروری Build در
ریشه شامل Dockerfile، Runtime ZIP، فایل Checksum، Quality Proof و Manifest هستند.
وجود فایل‌های قدیمی دیگر در مخزن باعث شکست Build نخواهد شد.
