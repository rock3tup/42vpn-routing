# AGENTS.md — roscomvpn-routing (fork rock3tup)

## Что это

Персональный форк `hydraponique/roscomvpn-routing`. Здесь лежат JSON-профили и `happ://` / `incy://` диплинки для роутинга. Клиенты (HAPP/INCY) получают профиль из подписки: панель подписок тянет `HAPP/DEFAULT.JSON`, конвертирует в `happ://routing/onadd/...` и отдаёт заголовком `Routing`. Клиентские `geoip.dat`/`geosite.dat` при этом качаются напрямую по URL из JSON.

Это **не публичный сервис**. Имена репозиториев и формат тегов менять только с согласованием с владельцем.

## Связанные репозитории

- `rock3tup/42vpn-geoip` — собирает `geoip.dat` (патч: Сбер `/32`).
- `rock3tup/42vpn-geosite` — собирает `geosite.dat` (патчи: `sberbank.ru` в whitelist, Microsoft login/office).
- Этот репозиторий — только правила и ссылки.

## Что изменено по сравнению с upstream

1. `.github/workflows/update-configs.yml`:
   - `GEOIP_REPO` / `GEOSITE_REPO` переключены на `rock3tup/...` (в двух местах каждый);
   - удалён job `deploy` (SSH, `chmod 777`, `StrictHostKeyChecking=no`, `docker compose down/up`) — для личного использования он не нужен и опасен;
   - добавлен `schedule: '0 */6 * * *'` (каждые 6 часов), чтобы подтягивать новые теги;
   - INCY-профили теперь тоже пиннуют geo-файлы по тегу, а не `@master`.
2. `HAPP/DEFAULT.JSON` (и при необходимости `INCY/*.JSON`):
   - `Geoipurl` / `Geositeurl` указывают на наши форки;
   - `LastUpdated` обновляется workflow, чтобы клиенты перечитали профиль.
3. В `DirectSites`/`BlockSites` правила upstream сохранены; Сбер и App Store чинятся на уровне geo-баз, а не добавлением `domain:` в JSON.

## Twitch: весь трафик → PROXY (2026-12-13)

**Сейчас:** `geosite:twitch` стоит в `ProxySites` — Twitch целиком (UI, чат, плейлист, видеосегменты, VOD) идёт через VPN. `geosite:twitch-ads` и `domain:playlist.live-video.net` остаются в `ProxySites` (дублирование безопасно, порядок внутри блока не важен).

**Почему:** с 23–24.06.2025 Twitch сам режет российским IP качество до 720p60. Раньше это обходилось сплитом «control plane через VPN, видео напрямую». В декабре 2026 прямой видеотракт дополнительно деградировал: замеры 13.12.2026 — напрямую **0,55 Мбит/с**, через туннель **~30 Мбит/с**, сервер→Twitch CDN **665 Мбит/с**. При 720p60 = 3,4 и 1080p60 = 7,8 Мбит/с прямой поток нерабочий, поэтому видео тоже уводится в туннель.

**Как было изначально (для возврата в будущем):**

- `DirectSites`: `"geosite:twitch"` (между `geosite:steam` и `geosite:pinterest`);
- `ProxySites`: только `"geosite:twitch-ads"`, `"domain:playlist.live-video.net"`;
- Mihomo: `RULE-SET,twitch,DIRECT`;
- смысл: `gql`/`usher`/`playlist` (и реклама) через VPN → Twitch считает зрителя не-РФ и отдаёт 1080p; сегменты качаются напрямую → трафик сервера почти нулевой.

**Как вернуть:** перенести `"geosite:twitch"` из `ProxySites` в `DirectSites` (на прежнее место), в Mihomo вернуть `twitch,DIRECT`, поднять `LastUpdated`, push. Пересборка geosite не нужна.

**Цена текущего режима:** 1080p60 — ~3,5 ГБ/ч, 720p60 — ~1,5 ГБ/ч эгресса сервера.

## Как работает workflow

- Триггеры: `workflow_dispatch`, push в `main`, `repository_dispatch`, cron каждые 6 часов.
- Находит последний 12-значный тег в `rock3tup/42vpn-geoip` и `...-geosite` (`git ls-remote --tags`).
- Если тег новее `LastUpdated` в JSON — меняет только 3 поля: `LastUpdated`, `Geoipurl`, `Geositeurl`; пересобирает base64-диплинки; коммитит и пушит.
- **Не перезаписывает** `DirectSites`/`ProxySites`/`BlockSites` — ручные правки правил сохраняются.
- Deploy-job удалён. Секреты `DEPLOY_SSH_KEY`/`DEPLOY_SERVERS` не нужны и не должны добавляться.
- Важно: push в форк может не триггерить workflow. Запускать вручную:
  ```bash
  gh workflow run update-configs.yml -R rock3tup/42vpn-routing --ref main
  gh run list -R rock3tup/42vpn-routing -L 3
  ```

## Как подключено к панели подписок

- Панель подписок настроена на raw-URL этого файла:
  ```
  https://raw.githubusercontent.com/rock3tup/42vpn-routing/main/HAPP/DEFAULT.JSON
  ```
- Панель сама скачивает JSON и отдаёт клиентам готовый `happ://`-заголовок. Клиенты ничего не качают с GitHub напрямую, кроме `geoip.dat`/`geosite.dat`.
- После изменения JSON/URL: обновить кэш панели (до 10 минут) и подписку в клиенте.

## URL для geo-файлов

- В JSON используются:
  `https://cdn.jsdelivr.net/gh/rock3tup/42vpn-geoip@<tag>/release/geoip.dat`
  `https://cdn.jsdelivr.net/gh/rock3tup/42vpn-geosite@<tag>/release/geosite.dat`
- Такие URL корректны **только если тег создан после сборки** (в наших geo-форках это исправлено).
- Проверка: sha256 с jsDelivr должен совпадать с release asset:
  ```bash
  TAG=<tag>
  curl -fsSL "https://cdn.jsdelivr.net/gh/rock3tup/42vpn-geoip@${TAG}/release/geoip.dat" | shasum -a 256
  curl -fsSL "https://github.com/rock3tup/42vpn-geoip/releases/download/${TAG}/geoip.dat.sha256"
  ```
- Если jsDelivr отдаёт старое (кэш/старый тег) — использовать release-asset URL:
  `https://github.com/rock3tup/<repo>/releases/download/<tag>/<file>`.
- `@release` branch через jsDelivr не работает (404). `@master/release/...` — mutable.

## Проверка перед публикацией

1. Убедиться, что в geo-артефактах есть маркеры:
   - `geoip`: `84.252.149.206` в `DIRECT` и `WHITELIST`;
   - `geosite`: `APPLE` 98 (включая `mzstatic.com`), `MICROSOFT` ≥ 75 (`login.microsoftonline.com`, `office.com`), `WHITELIST` ≥ 467 (`sberbank.ru`).
2. Запустить workflow, проверить, что JSON обновился:
   ```bash
   gh api repos/rock3tup/42vpn-routing/contents/HAPP/DEFAULT.JSON \
     --jq '.content' | base64 -d | jq '{LastUpdated,Geoipurl,Geositeurl}'
   ```
3. Живой тест на устройстве (VPN включён):
   - `https://sberbank.ru` открывается напрямую;
   - App Store грузит;
   - `https://ad.mail.ru` не открывается (block);
   - `https://checkip.amazonaws.com` показывает домашний IP;
   - `https://cloudflare.com/cdn-cgi/trace` показывает IP VPN-сервера.

## Обновление

- Routing JSON: workflow сам обновляет `LastUpdated`/URL раз в 6 часов при новом теге. Ручные правки правил — через PR/коммит.
- Новый geo-тег: дождаться зелёной сборки geo-репозитория, затем запустить routing workflow (или дождаться cron).
- **Workflow-код заморожен**: не синкать `.github/` из upstream без чтения диффа. Особенно не возвращать deploy-job и PAT.
- Раз в месяц: проверить upstream `HAPP/*.JSON` на изменения правил, перенести выборочно (не затирая наши geo-URL).
- Раз в квартал: пиннинг actions по SHA, обновление версий.

## Откат

- Старые теги/релизы не удалять.
- Откат routing: `git revert <commit>` или вручную вернуть предыдущий `@tag` в `HAPP/*.JSON`, затем push.
- Клиенты: обновить подписку/переоткрыть deeplink.
- Не делать force-push в `main`.

## Запрещено

- Возвращать `deploy` job, `DEPLOY_SSH_KEY`, `DEPLOY_SERVERS`, `PAT_FOR_ROUTING`.
- Добавлять `StrictHostKeyChecking=no`, `chmod 777`, `docker compose down`.
- Синкать workflow из upstream «на всякий случай».
- Печатать токены, пароли и любые секреты панели/подписок.
- Трогать инфраструктуру владельца (серверы, панель, VPN) из этого репозитория без отдельного разрешения.

## Известные грабли

- Тег, созданный **до** сборки, отдаёт старый артефакт — в geo-форках исправлено, не возвращать.
- jsDelivr кэширует ветки до 7 суток; теги — «навсегда», но только если тег указывает на post-build commit.
- `latest_tag` ищет ровно 12 цифр; не менять формат тега без правки workflow.
- Fork push может не запускать Actions — запускать вручную.
- HAPP обновляет geo-файлы не чаще раза в неделю; `LastUpdated` должен расти, иначе клиент не перечитает.
- Профиль называется `42VPN`: при том же имени HAPP заменяет старый профиль, а не создаёт дубль. После переименования старый `RoscomVPN` может остаться в клиенте — его нужно удалить вручную один раз.

## Полезное

- Upstream: https://github.com/hydraponique/roscomvpn-routing
- Сестринские форки: `rock3tup/42vpn-geoip`, `rock3tup/42vpn-geosite`.
- Владелец: `rock3tup`; `gh` уже авторизован, scopes: `repo`, `workflow`, `gist`, `read:org`.
