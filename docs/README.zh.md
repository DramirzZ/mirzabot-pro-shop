<div align="center">

# 🚀 MirzaBot Pro Shop — 混合型 VPN 与数字商品 Telegram 商城机器人

[![English](https://img.shields.io/badge/lang-English-blue.svg)](../README.md)
[![فارسی](https://img.shields.io/badge/lang-فارسی-green.svg)](README.fa.md)
[![العربية](https://img.shields.io/badge/lang-العربية-brightgreen.svg)](README.ar.md)
[![Русский](https://img.shields.io/badge/lang-Русский-red.svg)](README.ru.md)
[![中文](https://img.shields.io/badge/lang-中文-yellow.svg)](README.zh.md)

</div>

---

## ✨ 项目简介

**MirzaBot Pro Shop** 基于 [MirzaBot](https://github.com/mahdiMGF2/mirzabot) 深度扩展，将 **自动化 VPN 订阅销售** 与 **多品类数字商品商城** 融合在同一个 Telegram 机器人中，共享统一钱包余额，完整支持 **5 种语言**（中文、英语、波斯语、阿拉伯语、俄语）。

## 🧩 核心功能
- **支持 14 种 VPN 面板：** 包含全新接入的 **Guard (Erfjab)**，以及 Marzban、Marzneshin、Pasarguard、3x-ui、Hiddify、Rebecca、Nexora、WGDashboard、MikroTik 等。
- **数字商品商城模块 (`shop/`)：**
  - **库存自动秒发 (`stock`)：** 支持批量导入账号/卡密/激活码，数据库行锁防超卖。
  - **人工发货 (`manual`)：** 支持收集买家下单信息，管理员一键发货或自动退款。
  - **订单记录与找回 (`Order History` / `Recover Order`)。**
  - **分销商 REST API (`shop_api/v1`)：** 通过 `X-API-Key` 调用 `/me`、`/products`、`/order`、`/orders`、`/order/{code}`、`/stats`。
- **12 种支付渠道：** 包含 **TetraPay v1**（服务端验签、HMAC-SHA256 Webhook 与 Sandbox 沙盒模式）、NOWPayments、Plisio、CubePay、**Telegram Stars** 等。
- **增长与管理：** 代理分销、优惠码、返现、推荐返利、Web 管理面板及 Telegram Mini App。

## 🚀 快速部署
1. 在 Linux 服务器（Ubuntu/Debian，PHP 8.4/8.5+、MySQL、Apache/Nginx + SSL）克隆仓库并运行 `composer install --no-dev`。
2. 在 `config.php` 中配置数据库、机器人 Token、域名与管理员 ID。
3. 访问 `https://<domain>/table.php` 初始化数据库表，并将 Telegram Webhook 指向 `https://<domain>/index.php`。
4. 在机器人管理后台添加 **Guard (Erfjab)** 面板，配置 **TetraPay** 支付（Webhook 地址：`/payment/tetrapay_webhook.php`），并在 **`🏪 مدیریت فروشگاه`** 管理商城商品。

## 📄 开源协议
本项目基于 **GPL-3.0** 协议开源。
