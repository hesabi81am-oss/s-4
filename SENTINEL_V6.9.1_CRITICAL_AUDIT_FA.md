# ممیزی منتقدانه SENTINEL v6.9.1

## نتیجه اجرایی

SENTINEL از نظر امکانات، کنترل ریسک، مدیریت کمپین و عملیات ادمین از یک ربات
تلگرامی معمولی بسیار جلوتر است. مشکل اصلی دیگر کمبود قابلیت نیست؛ معماری پروژه
به‌اندازه محصول رشد نکرده است. افزودن قابلیت‌های بیشتر قبل از شکستن فایل‌های بزرگ،
افزایش تست و ایجاد مدل داده تایپ‌شده، هزینه خطا و تغییر را بالا می‌برد.

**نمره نهایی منتقد: 7.4 از 10**

| معیار | نمره |
|---|---:|
| عمق قابلیت‌های محصول | 8.8 |
| منطق سیگنال و مدیریت ریسک | 8.4 |
| امنیت و کنترل عملیاتی | 8.2 |
| تجربه ادمین و کاربر | 8.1 |
| معماری و جداسازی مسئولیت‌ها | 6.2 |
| تست‌پذیری و پوشش تست | 5.4 |
| نگهداری‌پذیری بلندمدت | 6.0 |

## شواهد اصلی

- 118 فایل و 54,338 خط پایتون
- 63 ماژول دامنه
- `bot.py`: تعداد 21,891 خط، 29 Conversation و 164 الگوی Callback
- `core/db.py`: تعداد 3,411 خط
- 830 تابع در ماژول‌ها و سرویس‌ها؛ 429 تابع مستقیماً `db: dict` دریافت می‌کنند
- 36 تست در 6 فایل؛ نسبت خطوط تست به کد تولیدی حدود 1.6 درصد
- فقط 19 ماژول تست مستقیم دارند و 44 ماژول فاقد تست مستقیم هستند
- 577 نماد عمومی؛ 530 مورد بدون Docstring
- مرکز کنترل: 45 ماژول و 411 تنظیم؛ 272 متصل و 131 مورد در حال توسعه
- Compile، Ruff، Bandit، Build Check و تست‌های فعلی موفق‌اند

## مهم‌ترین ایرادها

### 1. فایل مرکزی بیش از حد بزرگ

`bot.py` هم‌زمان Router، Presenter، Conversation State، Job، سیاست دسترسی و
هماهنگ‌کننده دیتابیس است. هر تغییر کوچک می‌تواند Callback یا State بخش دیگری را
تحت تأثیر قرار دهد.

**اصلاح:** تقسیم به Handlerهای دامنه‌ای و Application Serviceهای مستقل؛
`signals`, `campaigns`, `payments`, `support`, `admin`, `growth`.

### 2. مدل داده دیکشنری‌محور

بیش از نصف توابع دامنه روی یک دیکشنری بزرگ کار می‌کنند. این طراحی سریع توسعه
می‌یابد، اما خطای نام فیلد، ناسازگاری Schema و اسکن‌های O(n) را پنهان می‌کند.

**اصلاح:** مدل‌های تایپ‌شده و Repositoryهای واقعی Row-Level برای Signal، Order،
User، Ticket، Campaign و Event.

### 3. پوشش تست نامتناسب با حجم پروژه

36 تست برای بیش از 53 هزار خط کد تولیدی کافی نیست. پرداخت، تقویم اقتصادی،
ماشین‌حساب، پشتیبانی، CRM و Providerهای قیمت تست مستقیم ندارند.

**اصلاح:** حداقل 250 تست دامنه، Contract Test برای Providerها و تست یکپارچه
PostgreSQL/Redis/Telegram Staging.

### 4. ماژول‌های چندمسئولیتی

`management_suite.py`، `advanced_features.py` و `market_intelligence.py` چند
دامنه متفاوت را در یک فایل نگه می‌دارند. این مسئله فهم مالکیت داده و تست مستقل را
سخت کرده است.

### 5. تنظیمات بیشتر از قابلیت عملیاتی

131 تنظیم هنوز Planned است. قفل‌بودن آن‌ها تصمیم درستی است، ولی وجودشان همچنان
پنل و مدل ذهنی ادمین را سنگین می‌کند.

**اصلاح:** انتقال Plannedها به Roadmap داخلی و نمایش فقط قابلیت‌هایی که Contract
و تست عملیاتی دارند.

### 6. Providerهای بیرونی

ماژول‌های بازار Failover دارند، اما استفاده از `except Exception` و نبود Contract
Test باعث می‌شود تغییر Schema سرویس بیرونی دیر تشخیص داده شود.

## ارزیابی ماژول‌به‌ماژول

### مدیریت، امنیت و عملیات

| ماژول | نمره | نقد و پیشنهاد |
|---|---:|---|
| `admin_access` | 8.4 | دسترسی جزئی و مستقل خوب است؛ تست Matrix نقش‌ها و Deny-by-default بیشتر شود. |
| `admin_control_center` | 7.2 | Registry قوی ولی 1,008 خط و 411 تنظیم سنگین است؛ Registry به فایل‌های دامنه‌ای شکسته شود. |
| `admin_today` | 7.5 | کاربردی و Owner-only؛ تابع Snapshot بزرگ است و باید به Queryهای کوچک تقسیم شود. |
| `rules` | 8.2 | Versioning و پذیرش مجدد خوب؛ Evidence پذیرش در جدول مستقل نگهداری شود. |
| `runtime_safety` | 8.3 | Staging/Disaster روشن و کم‌حجم؛ Runbook خودکار اضافه شود. |
| `incident_center` | 8.0 | Tracking و Escalation مناسب؛ Dedup زمانی و SLO واقعی اضافه شود. |
| `privacy` | 6.4 | دامنه بسیار حساس و تابع Anonymize پیچیده و بدون تست مستقیم است؛ Property Test ضروری است. |
| `api_credentials` | 7.8 | کوچک و متمرکز؛ Health/expiry بدون افشای Secret اضافه شود. |

### سیگنال، ریسک و اعتماد

| ماژول | نمره | نقد و پیشنهاد |
|---|---:|---|
| `signal` | 7.5 | جریان اصلی مناسب ولی ارسال، ساخت و Executor کنار هم‌اند؛ به Command/Delivery تقسیم شود. |
| `signal_engine` | 7.1 | منطق چرخه قابل فهم؛ State Transition Table و تست همه انتقال‌ها لازم است. |
| `signal_safety` | 8.4 | یکی از بهترین بخش‌ها؛ Correlation باید به داده تاریخی واقعی متصل شود. |
| `signal_image` | 8.0 | خروجی قالب دقیق و تست‌شده؛ 1,045 خط است و Rendererها باید Strategy شوند. |
| `signal_template_editor` | 7.3 | Sanitization خوب؛ Undo/Redo، Collision Detection و نسخه قالب کم است. |
| `signal_portal` | 7.0 | تفکیک بازار و شماره‌گذاری خوب؛ Queryها باید Row-Level و صفحه‌بندی واقعی شوند. |
| `signal_reference` | 7.7 | کوچک و منسجم؛ Constraint دیتابیس برای یکتایی Reference اضافه شود. |
| `signal_live_card` | 7.4 | Payload تمیز؛ Edit race و پیام حذف‌شده باید تست شود. |
| `signal_versioning` | 8.6 | Hash chain و Append-only عالی؛ ذخیره مستقل SQL و امضای سرور مرحله بعد است. |
| `outcome_engine` | 8.3 | تفکیک Partial/BE/Loss درست؛ Fee و Slippage باید از Provider واقعی تغذیه شوند. |
| `trust_center` | 7.1 | شاخص‌ها مفیدند؛ تست مستقیم، Sample size و Methodology عمومی لازم است. |
| `risk_exposure` | 8.0 | پنج تابلوی ریسک ارزشمند؛ Netting و FX currency exposure دقیق‌تر شود. |
| `personal_risk` | 8.0 | تجربه شخصی‌سازی خوب؛ همگام‌سازی با موجودی و معاملات بسته‌شده اضافه شود. |
| `analyst_dashboard` | 6.7 | گزارش خوب ولی تابع اصلی 125 خط و بدون تست است؛ Projection روزانه ساخته شود. |
| `market_sessions` | 7.2 | کوچک و مفید؛ DST و تعطیلات بازار تست شوند. |
| `smart_followup` | 7.2 | ساده و روشن؛ Dedup و Scheduling واقعی لازم دارد. |

### بازار، داده و محاسبات

| ماژول | نمره | نقد و پیشنهاد |
|---|---:|---|
| `prices` | 7.5 | Failover و Health دارد؛ تست Schema سرویس‌ها و Quote timestamp لازم است. |
| `crypto_prices` | 6.7 | Providerهای مناسب ولی Catch گسترده و تست صفر؛ Contract Test ضروری است. |
| `stock_prices` | 6.9 | کوچک و Cacheدار؛ Rate-limit و fallback دوم اضافه شود. |
| `iran_prices` | 6.5 | پوشش بازار خوب؛ Parser بیرونی شکننده و Catch گسترده است. |
| `market_data` | 7.0 | Range چندمنبعی خوب؛ Data-quality score و Candle evidence اضافه شود. |
| `market_intelligence` | 6.4 | قابلیت غنی ولی 1,317 خط و چند Provider/Render/Calibration در یک فایل است. |
| `market_catalog` | 7.9 | مدل Instrument متمرکز و مناسب؛ Broker profile versioning اضافه شود. |
| `market_scope` | 7.9 | طبقه‌بندی ساده و مفید؛ Aliasها از Catalog خوانده شوند. |
| `provider_health` | 7.3 | پایه خوبی دارد؛ Circuit breaker نیمه‌باز و SLO پنجره‌ای اضافه شود. |
| `economic_calendar` | 6.6 | امکانات کامل ولی 878 خط، Catch گسترده و بدون تست؛ Provider adapter جدا شود. |
| `calculator` | 7.4 | استفاده از Decimal نقطه قوت است؛ پروفایل بروکر و تست جدول‌محور کم است. |
| `portfolio` | 6.9 | امکانات مناسب؛ قیمت لحظه‌ای و PnL تحقق‌یافته/نشده باید منبع واحد داشته باشند. |

### کمپین، فروش، CRM و رشد

| ماژول | نمره | نقد و پیشنهاد |
|---|---:|---|
| `campaign_studio` | 8.2 | Preview، Claim و Idempotency قوی؛ Scheduler و Approval policy مستقل شود. |
| `growth_link_lab` | 7.8 | First/Last Touch و ROAS خوب؛ Holdout و Multi-touch attribution اضافه شود. |
| `channel_attribution` | 7.9 | Join/Rejoin idempotent؛ webhook evidence و خطای Invite attribution ثبت شود. |
| `discount_campaigns` | 6.9 | منطق تجاری غنی ولی 889 خط و بدون تست مستقیم برای بخش مالی است. |
| `sales_growth` | 7.4 | Plan و Funnel مناسب؛ منطق تخفیف با `discount_campaigns` ادغام شود. |
| `retention_engine` | 6.8 | Quiet Hours و Conversion خوب؛ Cohort و Frequency Cap دقیق‌تر لازم است. |
| `crm_automation` | 6.5 | جریان‌ها مفید ولی با CRM موجود هم‌پوشانی دارد؛ Workflow engine واحد ساخته شود. |
| `crm_engine` | 6.9 | کوچک‌تر و روشن‌تر؛ مالکیت Profile با `user_intelligence` تعیین شود. |
| `user_intelligence` | 6.5 | پروفایل غنی ولی اسکن داده زیاد و بدون تست؛ Projection incremental لازم است. |
| `user_experience` | 6.7 | پیشنهادها خوب؛ تصمیم‌ها باید Explainable و قابل Opt-out باشند. |
| `payment_reconciliation` | 8.2 | Duplicate TXID کنترل شده؛ Reorg و Reconciliation دوره‌ای تکمیل شود. |
| `payment_verification` | 6.7 | مسیر عملیاتی دارد ولی مالی و بدون تست مستقیم است؛ Fixture زنجیره لازم است. |
| `vip` | 6.8 | انقضا و حذف عضو ساده؛ Retry ledger و نتیجه حذف باید پایدار شود. |

### کانال، محتوا و تعامل

| ماژول | نمره | نقد و پیشنهاد |
|---|---:|---|
| `channel_management` | 6.9 | Scheduling و Lease خوب؛ 608 خط و بدون تست رقابت چند Replica است. |
| `channel_insights` | 6.8 | آمار پایه مفید؛ Snapshotهای گمشده و تغییر نام کانال پوشش داده شود. |
| `announcements` | 7.3 | ساده و منسجم؛ Revision، Album و Retry destination اضافه شود. |
| `broadcast_queue` | 7.2 | Lease/Checkpoint طراحی خوبی دارد؛ تست Crash recovery ضروری است. |
| `education` | 6.9 | ساختار دوره مناسب؛ Progress atomic و Media access policy تست شود. |
| `missions` | 6.8 | مأموریت‌ها متنوع‌اند؛ Rule engine و Anti-abuse لازم است. |
| `mission_control` | 7.0 | کوچک و کاربردی؛ بهتر است فقط Projection باشد نه منبع داده دوم. |
| `contest` | 6.7 | چند نوع مسابقه دارد؛ Settlement اتمیک و تست مساوی‌شدن نتایج لازم است. |
| `league` | 7.1 | کوچک و قابل فهم؛ فصل‌بندی باید به Ledger امتیاز متصل شود. |
| `support` | 6.9 | Ticket/FAQ کامل ولی 441 خط و بدون تست؛ SLA job و Attachment security اضافه شود. |
| `notification_router` | 8.1 | تصمیم‌گیری متمرکز خوب؛ Digest و priority channel مرحله بعد است. |

### تحلیل و ماژول‌های ترکیبی

| ماژول | نمره | نقد و پیشنهاد |
|---|---:|---|
| `analytics` | 6.6 | خروجی غنی ولی Snapshot اصلی 177 خط و اسکن‌محور است؛ Materialized metrics لازم است. |
| `advanced_features` | 6.2 | Reward، Alert، Ban، Signal stats و CSV در یک فایل؛ حتماً به چند دامنه شکسته شود. |
| `management_suite` | 5.6 | ضعیف‌ترین طراحی: Signal، CRM، Approval، Shift، Backup و Education در 1,274 خط. |

## زیرساخت و سرویس‌ها

| بخش | نمره | نقد |
|---|---:|---|
| `bot.py` | 5.5 | بزرگ‌ترین بدهی فنی؛ 21,891 خط و صدها دسترسی دیتابیس. |
| `core/db.py` | 6.2 | مهاجرت و چند Backend قوی است، ولی 3,411 خط و Snapshot compatibility سنگین است. |
| `core/domain.py` | 6.7 | منطق مشترک زیاد دارد؛ باید بر اساس Aggregate تقسیم شود. |
| `repositories/sections.py` | 7.5 | شروع درست Row-Level؛ هنوز همه مسیرهای پرتکرار مهاجرت نکرده‌اند. |
| `campaign_delivery_service` | 8.0 | جداسازی موفق از Bot؛ الگوی خوبی برای بقیه جریان‌هاست. |
| `dashboard_service` | 7.3 | Payload یکپارچه خوب؛ Query budget و Cache نسخه‌دار لازم است. |
| `miniapp_action_service` | 7.4 | مرز مناسبی برای Writeهای Mini App؛ تست idempotency بیشتر شود. |
| `access_policy` | 8.1 | سیاست متمرکز نقطه قوت است؛ تمام Handlerها باید فقط از همین مرز عبور کنند. |

## ایده‌های جدید با ارزش واقعی

1. **Typed Domain Core**  
   جایگزینی دیکشنری‌ها با مدل‌های Signal، Order، User، Campaign و Ticket و اعتبارسنجی Schema در مرز ورود.

2. **Event Ledger + Projections**  
   ثبت رخدادهای Append-only و ساخت Projection برای Dashboard، Trust، CRM و Growth؛ کاهش اسکن کل دیتابیس.

3. **User Journey Replay**  
   بازپخش امن و بدون اطلاعات حساس مسیر `/start` تا خرید، دریافت سیگنال و تیکت برای یافتن نقاط ریزش.

4. **Provider Contract Lab**  
   اجرای روزانه نمونه پاسخ APIهای قیمت و تقویم در CI و هشدار هنگام تغییر Schema.

5. **Campaign Experiment Guard**  
   A/B Test با Holdout واقعی، حداقل Sample Size، جلوگیری از نتیجه‌گیری زودهنگام و محاسبه Incremental Revenue.

6. **Verified Signal Evidence Pack**  
   برای هر نتیجه: نسخه سیگنال، Candle خام، Provider، Timestamp، اختلاف منابع و Hash مدرک ذخیره شود.

7. **Adaptive Personal Risk**  
   بودجه ریسک کاربر با توجه به Drawdown، معاملات باز و هم‌بستگی به‌صورت پویا کاهش یابد.

8. **Admin Command Palette**  
   جست‌وجوی واحد برای کاربر، سیگنال، سفارش، کمپین، تنظیم و رخداد با عملیات مبتنی بر Permission.

9. **Automated Recovery Runbooks**  
   Incident Center برای خطاهای شناخته‌شده اقدام امن پیشنهاد دهد: Retry، Pause publication، Switch provider یا Read-only.

10. **Capability Contract Registry**  
    هر قابلیت «متصل» باید شناسه تست، Handler، Service، Storage و Runbook داشته باشد؛ بدون این پنج مورد متصل نمایش داده نشود.

## ترتیب اصلاح پیشنهادی

1. شکستن `bot.py` و `management_suite.py`
2. تست مستقیم پرداخت، Privacy، Calculator، Provider و Broadcast Queue
3. مهاجرت Signal/Order/User به Repository و مدل تایپ‌شده
4. ساخت Event Ledger و Projectionهای Incremental
5. جداکردن Providerها از Market Intelligence و Economic Calendar
6. ادغام موتورهای هم‌پوشان CRM، Discount و Analytics
7. افزودن Contract Test زنده در محیط Staging

## جمع‌بندی نهایی

ربات از نظر «چه امکاناتی دارد» نمره بالایی می‌گیرد، اما از نظر «تغییر امن و رشد
بلندمدت» هنوز فاصله دارد. اولویت نسخه بعدی نباید افزودن منوی جدید باشد؛ باید
کوچک‌کردن مرزها، افزایش تست و تبدیل دیتابیس دیکشنری‌محور به مدل تایپ‌شده و
Repository واقعی باشد. با انجام سه اولویت اول، نمره پروژه می‌تواند از 7.4 به
حدود 8.5 برسد.
