<div align="center" dir="rtl">

# 🚀 MirzaBot Pro Shop — بوت تيليجرام متكامل لبيع VPN والمنتجات الرقمية

[![English](https://img.shields.io/badge/lang-English-blue.svg)](../README.md)
[![فارسی](https://img.shields.io/badge/lang-فارسی-green.svg)](README.fa.md)
[![العربية](https://img.shields.io/badge/lang-العربية-brightgreen.svg)](README.ar.md)
[![Русский](https://img.shields.io/badge/lang-Русский-red.svg)](README.ru.md)
[![中文](https://img.shields.io/badge/lang-中文-yellow.svg)](README.zh.md)

</div>

<div dir="rtl">

---

## ✨ نظرة عامة

**MirzaBot Pro Shop** هو بوت تيليجرام هجين مبني على [MirzaBot](https://github.com/mahdiMGF2/mirzabot) يجمع بين **بيع اشتراكات VPN التلقائي** و**متجر متعدد المنتجات الرقمية** بمحفظة موحدة، ويدعم **5 لغات** (العربية، الفارسية، الإنجليزية، الروسية، الصينية).

## 🧩 أبرز المميزات
* **دعم 14 لوحة VPN:** بما في ذلك **Guard (Erfjab)**، Marzban، Marzneshin، Pasarguard، 3x-ui، Hiddify، Rebecca، Nexora، WGDashboard، MikroTik وغيرها.
* **متجر منتجات رقمية متكامل (`shop/`):**
  * **تسليم فوري تلقائي (المخزون):** إدارة الأكواد والحسابات والبطاقات الرقمية مع قفل المعاملات لمنع البيع المزدوج.
  * **طلبات يدوية:** استلام بيانات العميل مع أزرار تسليم أو إلغاء واسترداد تلقائي للإدارة.
  * **سجل الطلبات واسترداد الطلبات (`Order History` / `Recover Order`).**
  * **واجهة برمجية للوكلاء (`shop_api/v1`):** مفتاح `X-API-Key` للوصول إلى `/me`، `/products`، `/order`، `/orders`، `/order/{code}`، `/stats`.
* **12 بوابة دفع:** تشمل **TetraPay v1** (مع تحقق Webhook بتوقيع HMAC-SHA256 ووضع Sandbox)، بوابات الدفع بالبطاقة، العملات الرقمية (NOWPayments، Plisio، CubePay) و**نجوم تيليجرام (Telegram Stars)**.
* **أدوات النمو والإدارة:** نظام الوكلاء، أكواد الخصم والهدايا، الكاش باك، الإحالة، لوحة تحكم ويب وتطبيق تيليجرام مصغر (Mini App).

## 🚀 التثبيت السريع
1. استنسخ المستودع على خادم Linux (PHP 8.4/8.5+ و MySQL و Apache/Nginx مع SSL) وثبّت الحزم عبر `composer install --no-dev`.
2. أضف بيانات قاعدة البيانات وتوكن البوت والنطاق في ملف `config.php`.
3. افتح `https://<domain>/table.php` مرة واحدة لإنشاء الجداول ثم اضبط Webhook على `https://<domain>/index.php`.
4. من لوحة الإدارة داخل البوت: أضف لوحة **Guard (Erfjab)**، فعّل بوابة **TetraPay** (رابط الويب هوك: `/payment/tetrapay_webhook.php`)، وأدر المنتجات من **`🏪 مدیریت فروشگاه`**.

## 📄 الرخصة
مرخّص بموجب **GPL-3.0**.

</div>
