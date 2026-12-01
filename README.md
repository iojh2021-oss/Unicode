# Unicode Lab — آزمایشگاه کُد

یک ابزار آموزشی سمت مرورگر برای بررسی Unicode، ASCII، UTF-8، UTF-16 و نمایش بایت/بیت.

## امکانات
- تحلیل متن، اعداد، حروف و ایموجی بر اساس Code pointهای Unicode.
- شمارش خوشه‌های نوشتاری با `Intl.Segmenter` در مرورگرهای پشتیبان.
- تبدیل استاندارد UTF-8 با `TextEncoder` و نمایش HEX، Decimal و Binary.
- نمایش آموزشی UTF-16 به صورت Big Endian؛ این فقط یک شیوه نمایش بایت است و جایگزین تشخیص BOM/ترتیب بایت در فایل واقعی نیست.
- جدول کامل ASCII اصلی از 0 تا 127، شامل کنترل‌کدها.
- رمزگشایی UTF-8 سخت‌گیرانه با `TextDecoder`.
- بدون کتابخانه خارجی، tracker، تحلیل‌گر یا ارسال متن به سرور.

## دقت استانداردی
- Unicode فضای کد U+0000 تا U+10FFFF را تعریف می‌کند. مقادیر U+D800 تا U+DFFF surrogate هستند و Unicode scalar value نیستند.
- UTF-8 برای هر Unicode scalar value از 1 تا 4 بایت استفاده می‌کند.
- UTF-16 از یک یا دو واحد 16 بیتی استفاده می‌کند.
- ASCII اصلی 7 بیتی و شامل 128 کد است. اصطلاح «Extended ASCII» نام یک استاندارد واحد نیست.
- یک نویسه قابل مشاهده ممکن است از چند code point ساخته شده باشد؛ برای همین تعداد grapheme و code point جداگانه گزارش می‌شوند.

## منابع رسمی
- Unicode Standard: https://www.unicode.org/standard/standard.html
- Unicode Code Charts: https://www.unicode.org/charts/
- Unicode Character Database: https://www.unicode.org/ucd/
- Unicode UTF FAQ: https://www.unicode.org/faq/utf_bom.html
- RFC 3629 — UTF-8: https://www.rfc-editor.org/rfc/rfc3629
- WHATWG Encoding Standard: https://encoding.spec.whatwg.org/
- ECMA-262 — TextEncoder/TextDecoder-related platform language context: https://tc39.es/ecma262/

## اجرا
فایل `index.html` را در مرورگر باز کنید. برنامه پردازش را به صورت محلی در مرورگر انجام می‌دهد.
GitHub Actions workflow در `.github/workflows/pages.yml` برای انتشار GitHub Pages در نظر گرفته شده است. در تنظیمات مخزن، بخش **Settings → Pages → Build and deployment → Source** باید روی **GitHub Actions** باشد.
