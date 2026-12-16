<div align="center">

# 🚀 MirzaBot Pro Shop — Гибридный Telegram-бот для продажи VPN и цифровых товаров

[![English](https://img.shields.io/badge/lang-English-blue.svg)](../README.md)
[![فارسی](https://img.shields.io/badge/lang-فارسی-green.svg)](README.fa.md)
[![العربية](https://img.shields.io/badge/lang-العربية-brightgreen.svg)](README.ar.md)
[![Русский](https://img.shields.io/badge/lang-Русский-red.svg)](README.ru.md)
[![中文](https://img.shields.io/badge/lang-中文-yellow.svg)](README.zh.md)

</div>

---

## ✨ Описание

**MirzaBot Pro Shop** — расширенная версия [MirzaBot](https://github.com/mahdiMGF2/mirzabot), объединяющая **автоматическую продажу VPN-подписок** и **магазин цифровых товаров** с единым внутренним кошельком и поддержкой **5 языков** (RU, EN, FA, AR, ZH).

## 🧩 Основные возможности
- **14 VPN-панелей:** включая **Guard (Erfjab)**, Marzban, Marzneshin, Pasarguard, 3x-ui, Hiddify, Rebecca, Nexora, WGDashboard, MikroTik, IBSng и др.
- **Магазин цифровых товаров (`shop/`):**
  - **Мгновенная автовыдача (`stock`):** загрузка аккаунтов, ключей и лицензий с атомарной блокировкой (`FOR UPDATE`).
  - **Ручная обработка (`manual`):** сбор данных от клиента и кнопки выдачи / возврата средств для администратора.
  - **История и восстановление заказов (`Order History` / `Recover Order`).**
  - **REST API для реселлеров (`shop_api/v1`):** авторизация по `X-API-Key` (`/me`, `/products`, `/order`, `/orders`, `/order/{code}`, `/stats`).
- **12 платёжных шлюзов:** включая **TetraPay v1** (серверная верификация, HMAC-SHA256 вебхуки, Sandbox), NOWPayments, Plisio, CubePay, **Telegram Stars** и др.
- **Маркетинг и управление:** реселлеры, промокоды, кэшбэк, реферальная система, веб-панель администратора и Telegram Mini App.

## 🚀 Установка
1. Клонируйте репозиторий на сервер Linux (Ubuntu/Debian, PHP 8.4/8.5+, MySQL, Apache/Nginx + SSL) и выполните `composer install --no-dev`.
2. Укажите параметры БД, токен бота, домен и ID администратора в `config.php`.
3. Откройте `https://<domain>/table.php` для инициализации таблиц и установите webhook на `https://<domain>/index.php`.
4. В админ-панели бота добавьте панель **Guard (Erfjab)**, настройте шлюз **TetraPay** (webhook: `/payment/tetrapay_webhook.php`) и управляйте товарами в разделе **`🏪 مدیریت فروشگاه`**.

## 📄 Лицензия
Распространяется под лицензией **GPL-3.0**.
