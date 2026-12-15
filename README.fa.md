🌐 [English](README.md) · **فارسی**

# ربات تلگرام ساخت سشن با OnlineSim.io

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Telethon](https://img.shields.io/badge/Telethon-Telegram%20MTProto-26A5E4?logo=telegram&logoColor=white)
![OnlineSim](https://img.shields.io/badge/API-OnlineSim.io-green)

یک ربات تلگرامی مبتنی بر کتابخانه Telethon که خرید شماره مجازی از سایت [OnlineSim.io](https://onlinesim.io) و ساخت خودکار فایل `.session` برای اکانت‌های تلگرام را انجام می‌دهد.

> **توجه:** این مخزن یک کد قدیمی است و همان‌طور که هست ارائه شده است.

## تصاویر

| پنل مدیریت | انتخاب کشور |
| :---: | :---: |
| ![Admin Panel](./readme/admin_panel.png) | ![Buy Panel](./readme/buy_phone_number.png) |

## امکانات

- **دسترسی محدود به ادمین**: دستور `/start` و تمام دکمه‌های شیشه‌ای فقط در چت خصوصی برای شناسه کاربران ثبت‌شده در `Config/Config.json` فعال است.
- **مشاهده موجودی**: دریافت و نمایش موجودی فعلی حساب OnlineSim.
- **پشتیبانی از ۱۵ کشور**: کیبورد شیشه‌ای شامل کشورهای ویتنام، هند، اندونزی، برزیل، قزاقستان، اسرائیل، ایرلند، افغانستان، مصر، آرژانتین، مکزیک، ونزوئلا، نپال، بلاروس و تایلند.
- **ساخت خودکار سشن**: خرید شماره، ارسال درخواست کد تایید تلگرام، بررسی دوره‌ای دریافت پیامک از OnlineSim، ثبت‌نام اکانت و ارسال مستقیم فایل `<number>.session` در تلگرام.
- **چرخش خودکار API**: انتخاب تصادفی یک جفت `Api_ID` / `Api_Hash` از فایل `Sessinos/APIS/APIs.json` برای هر بار ساخت سشن.
- **مدیریت خطا و لغو خودکار**: در صورت بروز خطاهایی مانند بن بودن شماره (`PhoneNumberBannedError`)، نامعتبر بودن شماره (`PhoneNumberInvalidError`)، محدودیت درخواست (`FloodWaitError`)، ارسال نشدن کد به صورت پیامک (`SentCodeType.APP`)، خطای `TRY_AGAIN_LATER` یا عدم دریافت کد پس از ۳۰۰ ثانیه، فایل `.session` محلی حذف و خرید شماره در OnlineSim لغو می‌شود.
- **ثبت لاگ**: ذخیره گزارش‌های اجرا در فایل `log.txt`.

## تکنولوژی‌های استفاده‌شده

- **زبان برنامه‌نویسی**: Python 3
- **کلاینت و ربات تلگرام**: `telethon`
- **درخواست‌های HTTP**: `requests`
- **سرویس خارجی**: OnlineSim API (`onlinesim.ru` / `onlinesim.io`)

## ساختار پروژه

```text
.
├── Api/
│   └── Api.py                  # ارتباط با API سایت OnlineSim (موجودی، خرید شماره، دریافت پیامک، تغییر وضعیت و لغو)
├── Config/
│   └── Config.json             # تنظیمات ربات و لیست ادمین‌ها
├── KeyBoard/
│   └── KeyBoard.py             # کیبوردهای شیشه‌ای (پنل مدیریت و لیست کشورها)
├── Sessinos/
│   ├── APIS/
│   │   ├── APIs.json           # لیست جفت‌های Api_ID و Api_Hash برای ساخت سشن
│   │   └── doct.txt            # نمونه فرمت فایل APIs.json
│   └── SessionCreator.py       # منطق ثبت‌نام خودکار در تلگرام و دریافت کد پیامکی
├── readme/
│   ├── admin_panel.png
│   └── buy_phone_number.png
├── log.txt                     # فایل ثبت گزارش‌ها
├── main.py                     # نقطه ورود ربات و هندلرهای دستور و دکمه‌ها
└── README.md
```

## راه‌اندازی و نصب

۱. **کلون کردن مخزن**

   ```bash
   git clone https://github.com/Arbabpouri/TelegramBot-MakeSessions-OnlineSim.io.git
   cd TelegramBot-MakeSessions-OnlineSim.io
   ```

۲. **نصب وابستگی‌ها**

   ```bash
   pip install telethon requests
   ```

۳. **تنظیم مشخصات ربات و کلیدهای API** (بخش [پیکربندی](#پیکربندی) را ببینید).

## پیکربندی

### ۱. تنظیمات ربات (`Config/Config.json`)

| کلید | نوع | توضیحات |
| :--- | :--- | :--- |
| `ApiID` | `integer` | مقدار `api_id` دریافت‌شده از [my.telegram.org](https://my.telegram.org) |
| `ApiHash` | `string` | مقدار `api_hash` دریافت‌شده از [my.telegram.org](https://my.telegram.org) |
| `Token` | `string` | توکن ربات تلگرام دریافت‌شده از [@BotFather](https://t.me/BotFather) |
| `Admins` | `list[int]` | لیست شناسه عددی (User ID) ادمین‌های مجاز |

### ۲. کلید API سایت OnlineSim (`Api/Api.py`)

کلید API خود را در متد `Request.__init__` در فایل `Api/Api.py` وارد کنید:

```python
self.APIKEY = "YOUR_ONLINESIM_API_KEY"
```

### ۳. لیست APIهای ساخت سشن (`Sessinos/APIS/APIs.json`)

یک یا چند مقدار `{"Api_ID": "Api_Hash"}` را در آرایه `"API"` داخل فایل `Sessinos/APIS/APIs.json` قرار دهید (برای ساخت هر سشن، یکی به صورت تصادفی انتخاب می‌شود).

## نحوه استفاده

اجرای ربات:

```bash
python main.py
```

در تلگرام (با اکانت ادمین تعریف‌شده در `Admins`):

- دستور `/start` را در چت خصوصی ربات ارسال کنید تا پنل مدیریت باز شود.
- با دکمه **موجودی پنل** موجودی حساب OnlineSim خود را مشاهده کنید.
- با دکمه **ساخت سشن** کشور مورد نظر را انتخاب کنید تا شماره خریداری شده و فایل `.session` برای شما ارسال شود.
