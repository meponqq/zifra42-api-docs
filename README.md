<div align="center">

# Zifra 42 - Public API Contract

**Публичная OpenAPI 3.1 спецификация, правила безопасности и условия доступа для клиентов Zifra 42**

[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1.0-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white)](openapi.yaml)
[![Validate](https://img.shields.io/github/actions/workflow/status/meponqq/zifra42-api-docs/validate.yml?branch=main&label=OpenAPI%20Lint&style=for-the-badge)](https://github.com/meponqq/zifra42-api-docs/actions)
[![License](https://img.shields.io/badge/Contract%20License-GPL--3.0--only-blue?style=for-the-badge)](LICENSE)
[![Hosted API](https://img.shields.io/badge/Hosted%20API-Terms%20of%20Service-18181B?style=for-the-badge)](API_TERMS_OF_SERVICE.md)

[OpenAPI схема](openapi.yaml) · [Условия использования API](API_TERMS_OF_SERVICE.md) · [Конфиденциальность](PRIVACY.md) · [Правила клиента](docs/CLIENT_RULES.md) · [Android-приложение](https://github.com/meponqq/zifra42-android)

</div>

---

## Licensing & Architecture

Проект использует гибридную модель: **Open Source Client + Proprietary Backend**.

- **Публично (GPL-3.0-only):** этот репозиторий с OpenAPI-контрактом и официальный Android-клиент [`meponqq/zifra42-android`](https://github.com/meponqq/zifra42-android).
- **Закрыто (Proprietary, All Rights Reserved):** backend-сервер, Telegram-бот, серверная интеграция и инфраструктура являются отдельными независимыми закрытыми компонентами. Лицензия GPL-3.0-only на клиент и схему **не** распространяется на серверный код.
- **Доступ к hosted API:** открытая лицензия клиента **не** предоставляет автоматического права доступа к серверной инфраструктуре разработчика (`https://zifra42.dpdns.org`). Подключение и лимиты регулируются отдельным документом [`API_TERMS_OF_SERVICE.md`](API_TERMS_OF_SERVICE.md).
- **Неофициальный статус:** Zifra 42 является независимым неофициальным клиентом и не аффилирован с администрацией колледжа или оператором ЭИОС.

## Основные публичные разделы API

| Раздел | Endpoints | Авторизация |
|---|---|---|
| Система | `GET /api/health`, `GET /.well-known/assetlinks.json` | Публично |
| Аутентификация | `POST /api/app-auth/telegram/exchange`, `POST /api/app-auth/eios/login`, `POST /api/app-auth/refresh`, `POST /api/app-auth/revoke` | Exchange / Login / Refresh; Revoke по JWT |
| Расписание и задания | `GET /api/groups`, `GET /api/schedule`, `GET /api/week`, `GET /api/week.ics`, `GET /api/bells`, `GET /api/digest/summary`, `POST /api/eios/upload` | `X-Session-Token` или `Authorization: Bearer` |
| Уведомления | `GET /api/app-push/stream`, `GET /api/app-push/pending`, `POST /api/app-push/preferences`, `POST /api/app-push/test`, `POST/DELETE /api/app-push/fcm-token` | `X-Session-Token` / `Bearer` + per-user rate limit |

Полное машиночитаемое описание: [`openapi.yaml`](openapi.yaml).

## Безопасность и модель сессии

- **Короткоживущие токены:** мобильный access token (HS256 JWT) живет **2 часа** и хранится только в памяти устройства.
- **Ротация refresh:** одноразовый refresh token защищен в Android Keystore (AES-256-GCM) и ротируется при каждом обновлении. Повторное использование старого токена отзывает сессию устройства.
- **Изоляция прав:** не-администраторы имеют доступ исключительно к расписанию своей группы из привязанного аккаунта.
- **Без секретов в клиенте:** статические API-ключи, bot token и пароли не вшиваются в клиент.

## Быстрая проверка

```powershell
curl.exe -sS https://zifra42.dpdns.org/api/health
```

```json
{"status":"ok","engine":"rust_axum_v1","time":"2026-12-23T12:00:00+07:00"}
```

## Документация

- [`API_TERMS_OF_SERVICE.md`](API_TERMS_OF_SERVICE.md) - условия доступа к размещенному API и правила подключения сторонних клиентов.
- [`PRIVACY.md`](PRIVACY.md) - минимизация, хранение, шифрование и удаление персональных данных.
- [`docs/CLIENT_RULES.md`](docs/CLIENT_RULES.md) - обязательные правила безопасности для клиентов.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) - как предлагать изменения в публичный контракт.
- [`LICENSE`](LICENSE) - чистый текст GPL-3.0-only без дополнительных ограничений.
