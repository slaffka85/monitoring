# monitoring

Стек наблюдаемости для проектов, которые я делаю и держу на своём VPS.
Первый (и пока единственный) проект — **ababawa** (бывший `abavava`): Java API,
React-клиент, PostgreSQL и coturn для видеозвонков.

Задача репозитория — быть точкой расширения: добавить второй проект должно
значить «добавить файл целей и, при необходимости, контейнер экспортёра», а не
переписывать конфиги. Как это устроено — [docs/ADD-PROJECT.md](docs/ADD-PROJECT.md).

## Что уже собирается

| Источник | Что видно | Откуда данные |
|---|---|---|
| Java API ababawa | RPS, p95-задержка, доля 5xx, разбивка по статусам и эндпоинтам, JVM (heap, GC, потоки), пул HikariCP; бизнес-метрики `ababawa_*`: регистрации, OTP, входы, звонки и signaling, rate limit, отказы доступа, телеметрия и SMTP | `GET /actuator/prometheus` — Spring Boot Actuator + Micrometer, порт `127.0.0.1:18082` |
| PostgreSQL | соединения и `max_connections`, размер БД, commit/rollback в секунду, buffer cache hit, долгие транзакции, блокировки, deadlock-и | `postgres-exporter` на `127.0.0.1:9187`, БД — через опубликованный на loopback `127.0.0.1:5432` |
| coturn (TURN) | живые аллокации (сессии) по протоколам, обработанные/отброшенные пакеты, байты завершённых сессий, отказы аутентификации | `127.0.0.1:9641/metrics` — в abavava coturn уже запущен с `--prometheus` (образ 4.19.2) |
| Контейнеры | CPU и RAM по `abavava-api-1`, `-web-1`, `-postgres-1`, `-coturn-1` | `cAdvisor` на `127.0.0.1:8088` |
| Логи всех контейнеров | stdout/stderr любого контейнера хоста: логи API, миграции, coturn, ошибки SMTP и NDJSON-телеметрия звонков | `Alloy` (`127.0.0.1:12345`) читает docker json-file логи через сокет и пишет в `Loki` (`127.0.0.1:3100`) |
| Хост VPS | загрузка CPU, занятая RAM, место на `/`, PSI-давление на память | `node-exporter` на `127.0.0.1:9100` |
| Сам стек | `up` по всем целям, скорость вычисления правил, успешность reload | Prometheus `127.0.0.1:9090` |

Панели: дашборд **«ababawa / Overview»** (uid `ababawa-overview`) с переменной
`project` — им же будут открываться следующие проекты. Логи и телеметрия
звонков — дашборд **«ababawa / Calls & Telemetry»** (uid `ababawa-calls`).
Продукт и abuse — дашборд **«ababawa / Business & Abuse»** (uid
`ababawa-business`): регистрации, OTP, входы, звонки, rate limit, отказы
доступа, ошибки signaling. Алерты: `prometheus/rules/*.yml`, доставка через
Alertmanager (`alertmanager/alertmanager.yml`).

## Как это устроено

```
VPS (Linux)
├── /opt/abavava          прод ababawa (свой compose): api 127.0.0.1:18082,
│                         web 127.0.0.1:18080, postgres 127.0.0.1:5432,
│                         coturn 3478/udp + метрики на :9641
└── /opt/monitoring       этот репозиторий
    ├── prometheus        :9090  ← скрейпит всё перечисленное по loopback
    ├── alertmanager      :9093
    ├── grafana           :3001  ← панели (метрики + логи)
    ├── loki              :3100  ← хранит логи 7 дней (filesystem)
    ├── alloy             :12345 ← читает docker json-file логи → Loki
    ├── node-exporter     :9100
    ├── cadvisor          :8088
    └── postgres-exporter :9187
```

Сознательные решения:

* **`network_mode: host` и только loopback.** Все сервисы слушают `127.0.0.1`,
  поэтому снаружи панели недоступны без SSH-туннеля, порты не публикуются и не
  требуют правок файрвола. Docker-сеть между `abavava` и `monitoring` не нужна:
  приложение публикует свои порты на loopback хоста (`18082`, `5432`), а coturn
  слушает `:9641` сам. Побочный плюс: стек мониторинга поднимается независимо
  от того, жив ли прод — именно это от него и требуется.
* **Цели проектов — через `file_sd`.** `prometheus/targets/<компонент>/<проект>.yml`
  перечитывается раз в минуту: цели можно менять без перезапуска Prometheus.
* **Дашборды и алерты — как код.** JSON дашбордов и правила лежат в Git,
  Grafana не даёт править их из UI (`allowUiUpdates: false`), так что «накрутил
  в интерфейсе и забыл» не случится.
* **Версии образов запинены** (Prometheus 3.16.0, Grafana 13.2.6, Alertmanager
  0.35.0, Loki 3.7.10, Alloy 1.22.0, node-exporter 1.13.1, cAdvisor 0.61.1,
  postgres-exporter 0.21.1). Обновление — отдельный осознанный шаг, а не сюрприз
  при `pull`.
* **Логи — через Alloy, а не Promtail.** Promtail снят с поддержки, поэтому
  агент — Grafana Alloy: он читает docker json-file логи через API демона, знает
  имя контейнера и compose-проект и переживает пересоздание контейнеров.
  Loki хранит логи 7 дней на файловой системе — на маленьком VPS этого
  достаточно, а ретеншен ограничивает диск.

Одна оговорка про TURN: экспортёр coturn не подчиняется правилу «только
loopback». По умолчанию (`--prometheus` без `--prometheus-address`) он слушает
**все** интерфейсы на `:9641`. Скрейп по `127.0.0.1:9641` при этом работает, но
порт стоит закрыть:

```bash
ss -ltnp | grep 9641          # 0.0.0.0:9641 или 127.0.0.1:9641?
```

Если открыт наружу — либо `sudo ufw deny 9641/tcp`, либо добавить в команду
coturn (флаг поддержан в 4.19.2) и выкатить abavava:

```yaml
      - --prometheus
      - --prometheus-address=127.0.0.1
```

## Установка на VPS

Пошаговая инструкция с предусловиями, проверками и диагностикой —
**[docs/DEPLOY.md](docs/DEPLOY.md)**. Ниже — сжатая версия.

Нужен только Docker Engine + Compose plugin (на VPS он уже есть для ababawa).
Все шаги — от пользователя деплоя (`deploy`), без sudo (кроме создания каталога
в шаге 1).

При работе через CI шаги 1, 2 и 4 выполняются автоматически после пуша в `main`;
руками остаётся только роль БД (шаг 3).

### 1. Каталог и файлы

`/opt` принадлежит root, поэтому каталог создаётся один раз от root:

```bash
sudo install -d -o deploy -g deploy -m 0755 /opt/monitoring
```

Дальше файлы раскладывает CI (пуш в `main`). Если CI не нужен — скопировать
локально одной командой:

```bash
tar -czf - compose.yaml prometheus alertmanager grafana postgres loki alloy \
  | ssh deploy@<VPS_HOST> 'cd /opt/monitoring && tar -xzf -'
```

### 2. Секреты

```bash
cd /opt/monitoring
cp .env.example .env        # или создайте .env на VPS
chmod 600 .env
# заполните GRAFANA_ADMIN_PASSWORD и ABABAWA_DB_MONITOR_PASSWORD:
openssl rand -base64 24
```

### 3. Роль БД для экспортёра

Экспортёру не нужны права владельца схемы — только чтение статистики.
Пароль в `.env` (`ABABAWA_DB_MONITOR_PASSWORD`) и в SQL должны совпадать.

```bash
# на VPS, рядом с прод-стеком ababawa
cd /opt/abavava
docker compose --env-file .env.production --env-file .deploy.env \
  -f compose.prod.yaml exec -T postgres \
  psql -U abavava -d abavava -v monitor_password='<пароль из .env>' \
  -f - < /opt/monitoring/postgres/monitor-role.sql
```

Пароль передаётся без дополнительных кавычек (`-v имя='значение'`): psql сам
экранирует его через `%L`. Скрипт идемпотентен — повторный запуск просто
обновит пароль роли.

Проверка, что экспортёр сможет подключиться (метрики отдаются на loopback хоста,
поэтому достаточно curl с VPS — exec внутрь контейнера не нужен):

```bash
curl -s http://127.0.0.1:9187/metrics | grep '^pg_up'
# pg_up 1
```

### 4. Запуск

```bash
cd /opt/monitoring
docker compose pull
docker compose up -d
docker compose ps
```

### 5. Проверка, что метрики пошли

```bash
curl -s http://127.0.0.1:9090/api/v1/targets \
  | grep -o '"health":"[a-z]*"' | sort | uniq -c
# ожидаем up для postgres, turn, node, cadvisor, prometheus, alertmanager;
# api станет up после выкатки ababawa с Actuator (см. следующий раздел)

curl -s 'http://127.0.0.1:9090/api/v1/label/project/values'
# {"status":"success","data":["ababawa"]}
```

`job="api"` будет `down`, пока на VPS не поедет образ ababawa с включённым
Actuator — это единственная цель, которая зависит от выкатки приложения.

### 6. Проверка, что логи пошли

```bash
# Loki готов принимать запросы
curl -fsS http://127.0.0.1:3100/ready && echo

# какие метки уже есть (появятся после первых записей)
curl -s http://127.0.0.1:3100/loki/api/v1/labels | head -c 500; echo

# последние строки API: Loki слушает loopback хоста, curl с VPS достаточно
curl -s 'http://127.0.0.1:3100/loki/api/v1/query_range?query=%7Bproject%3D%22abavava%22%7D&limit=5' \
  | head -c 800; echo
```

Если потока `project="abavava"` так и нет:

* `docker compose logs --tail=100 alloy` — доступ к `/var/run/docker.sock`
  (Alloy запускается от root именно из-за прав на сокет);
* `docker compose logs --tail=50 loki` — ошибки приёма и ретеншена;
* у контейнеров ababawa должен оставаться драйвер `json-file`: он задан через
  `x-logging` в `compose.prod.yaml`. Переключение на `journald` скроет логи от
  Alloy.

## Что нужно со стороны ababawa

Инфраструктурные метрики приложения — это две правки в репозитории `abavava`:

1. `pom.xml` — `spring-boot-starter-actuator` и `micrometer-registry-prometheus`
   (версии из BOM Spring Boot 4.1.2).
2. `src/main/resources/application.yml` — секция `management`: открыты только
   `health` и `prometheus`, добавлена общая метка `application: ababawa`,
   включены гистограммы `http.server.requests` и `ababawa.calls.duration`.

Бизнес-метрики (`ababawa_*`) живут в доменном коде: `observability.BusinessMetrics`
вызывается из `AuthService`, `EmailVerificationService`, `PasswordResetService`,
`VerificationMailer`, `SmtpMailSender`, `CallService`, `CallTelemetryService`,
`AuthRateLimitFilter`, `AccessTokenFilter`, `WsAuthFilter`. Каталог метрик,
правила меток, PromQL и модель доверия к `X-Forwarded-For` —
`abavava/docs/METRICS.md`. Панели и алерты стека от этого не меняются: новые
метрики подхватываются существующей джобой `api`.

Для логов правок в коде не нужно: приложение уже пишет в stdout, а телеметрия
звонков — NDJSON. Важно только не менять драйвер логирования контейнеров с
`json-file` (в `compose.prod.yaml` он закреплён через `x-logging` с ротацией),
иначе Alloy перестанет их видеть.

Эндпоинт `GET /actuator/prometheus` живёт на том же порту, что и API, и наружу
не публикуется: Nginx проксирует только `/api/` (в api) и `/` (в web), а сам
порт контейнера опубликован исключительно на `127.0.0.1:18082`.
Правки `compose.prod.yaml` не нужны.

Раскатка — обычным путём репозитория abavava:

```bash
cd /path/to/abavava
git add pom.xml src/main/resources/application.yml
git commit -m "feat(metrics): expose /actuator/prometheus for monitoring"
git push        # deploy-vps.yml соберёт образ и выкатит его на VPS
```

Деплой запускается только для ветвей из `on.push.branches` в
`.github/workflows/deploy-vps.yml` репозитория abavava. Если правки лежат в
отдельной ветке — либо добавьте её в список, либо влейте в `main`.

> Если локальная сборка идёт офлайн (`build.ps1 check` с `mvn -o`), один раз
> выполните онлайн-команду `mvn -q -DskipTests compile` — в локальный кэш Maven
> должны попасть actuator 4.1.2 и micrometer 1.17.2, которых там пока нет.
> CI abavava собирает образ онлайн, поэтому сам деплой это не блокирует.

Проверка на VPS после деплоя:

```bash
curl -s http://127.0.0.1:18082/actuator/prometheus | head -20
```

## Доступ к панелям

Все порты слушают loopback, поэтому — SSH-туннели с рабочей машины:

```powershell
# Grafana:    http://127.0.0.1:3001
ssh -N -L 3001:127.0.0.1:3001 deploy@<VPS_HOST>
# Prometheus: http://127.0.0.1:9090  (в другом окне)
ssh -N -L 9090:127.0.0.1:9090 deploy@<VPS_HOST>
# Alertmanager: http://127.0.0.1:9093
ssh -N -L 9093:127.0.0.1:9093 deploy@<VPS_HOST>
# Alloy UI (отладка сбора логов): http://127.0.0.1:12345
ssh -N -L 12345:127.0.0.1:12345 deploy@<VPS_HOST>
```

Логин в Grafana — `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD` из `.env`.
Если очень нужно открыть панели в интернет — делать это через тот же Nginx с
TLS и basic-auth, а не публикацией порта: Prometheus и Alertmanager вообще не
умеют аутентификацию.

Логи и телеметрия звонков живут в Grafana: дашборд **ababawa / Calls & Telemetry**
(ссылка есть в сайдбаре, uid `ababawa-calls`) и Explore с источником **Loki**.
Отдельного web-UI у Loki нет — это сделано сознательно, чтобы не добавлять ещё
один порт; запросы выполняет Grafana по loopback. Полезные запросы:

```logql
# все события телеметрии звонков
{project="abavava", service="api"} | json | event != ""

# один звонок по callId
{project="abavava", service="api"} |= "<callId>"

# исчерпанные ICE restart за сутки
sum(count_over_time({project="abavava", service="api"} | json | event="ice_restart_exhausted" [24h]))

# ошибки API
{project="abavava", service="api"} |= "ERROR"

# video RTP bitrate из stats_sample
{project="abavava", service="api"} | json | event="stats_sample"
  | unwrap details_video_bitrate_in_bps

# samples, где соединение connected, но входящее видео не декодируется
{project="abavava", service="api"} | json | event="stats_sample"
  | details_connection_state="connected"
  | (details_video_bitrate_in_bps="0" or details_video_frames_decoded="0")
```

### Диагностика остановки видео

`stats_sample` теперь содержит отдельные поля для video RTP и состояния треков:
`details_video_bitrate_in_bps`, `details_video_bitrate_out_bps`,
`details_video_frames_received`, `details_video_frames_decoded`,
`details_video_frames_dropped`, `details_video_frames_encoded`, keyframes и
`details_remote_video_track_state`/`details_remote_video_track_muted`.

Интерпретация:

* `connection_state=connected`, `video_bitrate_in_bps=0` и неподвижный
  `frames_received` — удалённые RTP-пакеты не приходят;
* `frames_received` растёт, а `frames_decoded` нет — поток приходит, но браузер
  не декодирует видео;
* `remote_video_track_state=ended` или `muted=true` — остановился/заглушен
  MediaStreamTrack, что указывает на проблему renegotiation или браузера;
* bitrate и кадры продолжают расти, но экран чёрный — искать проблему привязки
  MediaStream к `<video>` и воспроизведения.

События пишутся в stdout API, забираются Alloy и сохраняются в Loki. Ретеншен
Loki — 7 дней. На дашборде **Calls & Telemetry** для этого добавлены панели
«Видео: RTP bitrate», «Видео: кадры RTP и декодирования», «Видео: состояние
remote track» и «Видео: возможные зависания».

## Бизнес-метрики и abuse

Приложение отдаёт вместе с HTTP/JVM-метриками бизнес-счётчики с префиксом
`ababawa_` (Micrometer, код — `com.abavava.chat.observability.BusinessMetrics`).
Источник и правила кардинальности описаны в репозитории abavava:
`docs/METRICS.md`. Метки — только из закрытых наборов (`result`, `reason`,
`purpose`, `kind`, `status`, `event`, `role`, `scope`, `channel`); IP, email,
`userId`, `callId` и тексты ошибок в метки не попадают, поэтому число серий
предсказуемо.

| Метрика | Что показывает |
|---|---|
| `ababawa_auth_registration_total` | попытки регистрации (`result`, `reason`) |
| `ababawa_auth_otp_requests_total` | запросы кода: `purpose`, отказы по лимитам/адресу |
| `ababawa_auth_otp_emails_total` | письмо с кодом поставлено в очередь или нет |
| `ababawa_auth_otp_verifications_total` | проверки кода и причины отказа |
| `ababawa_auth_logins_total` / `ababawa_auth_refresh_total` | входы; `token_reuse` — кража сессии |
| `ababawa_calls_start_total` / `_initiated_total` / `_accepted_total` / `_ended_total` | попытки, созданные, принятые и завершённые звонки |
| `ababawa_calls_signaling_total` | пересылка offer/answer/candidate и отказы |
| `ababawa_calls_media_connected_total` | клиент сообщил `connected` (недоверенная, см. ниже) |
| `ababawa_calls_duration_seconds` | гистограмма длительности звонка |
| `ababawa_security_rate_limited_total` / `_access_denied_total` | срабатывания rate limit и отказы доступа |
| `ababawa_ws_connections` / `_online_users` | активные WebSocket-соединения и онлайн |
| `ababawa_mail_deliveries_total` | ответ SMTP при фоновой отправке |

Счётчик появляется в экспозиции с первым событием: пустая панель означает «ещё
не было событий», а не поломку. Гаужи `ababawa_ws_*` есть всегда.

Основные запросы панелей (полный список — в `grafana/dashboards/ababawa-business.json`):

```promql
# регистрации за час/период
sum(increase(ababawa_auth_registration_total{job="api",project=~"$project",result="success"}[$__range]))

# OTP в минуту по назначению
sum by (purpose) (increase(ababawa_auth_otp_requests_total{job="api",project=~"$project"}[$__interval]))

# доля неуспешных авторизаций
100 * sum(rate(ababawa_auth_logins_total{job="api",project=~"$project",result="failure"}[5m]))
    / clamp_min(sum(rate(ababawa_auth_logins_total{job="api",project=~"$project"}[5m])), 1e-9)

# процент успешного установления звонков (signaling)
100 * sum(increase(ababawa_calls_accepted_total{job="api",project=~"$project"}[$__range]))
    / clamp_min(sum(increase(ababawa_calls_initiated_total{job="api",project=~"$project"}[$__range])), 1e-9)

# частота подозрительных запросов: rate limit и отказы доступа
sum by (scope) (rate(ababawa_security_rate_limited_total{job="api",project=~"$project"}[$__rate_interval]))
sum by (channel, reason) (rate(ababawa_security_access_denied_total{job="api",project=~"$project"}[$__rate_interval]))

# частота ошибок signaling
sum by (event) (rate(ababawa_calls_signaling_total{job="api",project=~"$project",result="failure"}[$__rate_interval]))

# p95 длительности звонка (нужна гистограмма из application.yml)
histogram_quantile(0.95, sum by (le) (rate(ababawa_calls_duration_seconds_bucket{job="api",project=~"$project"}[$__rate_interval])))
```

Важные оговорки:

* **Медиасоединение не выводится из signaling.** `calls_accepted_total` — это
  «callee нажал принять», а не установленное соединение. Единственный признак
  медиа — клиентское событие `ice_state_changed` с
  `connection_state="connected"` (`ababawa_calls_media_connected_total`);
  метрика недоверенная, считает переходы (после ICE restart их несколько) и
  может превышать число звонков.
* **IP в метках нет** — «запросы от одного IP» разбираются по логам (Loki), а
  факт срабатывания лимита виден в `ababawa_security_rate_limited_total`.
* **Ничего не блокируется автоматически.** Rate limit и лимиты OTP остаются в
  приложении; новые метрики только для наблюдения.

## Алерты

| Алерт | Смысл | Что делать |
|---|---|---|
| `TargetDown` | любая цель не скрейпится 2 мин | `docker compose ps` в /opt/monitoring и /opt/abavava, `ss -ltnp` |
| `AbabawaApiErrorRateHigh` | >5% ответов 5xx | `docker logs --tail=200 abavava-api-1`, панель «по статусам» |
| `AbabawaApiLatencyHigh` | p95 > 1 c | панель «БД»: медленные запросы, соединения, CPU |
| `AbabawaJvmHeapHigh` | heap > 90% | проверить лимит памяти контейнера api и GC в панели JVM |
| `AbabawaJvmGcPauseHigh` | средняя пауза GC > 0,5 c | обычно следствие heap-давления или нехватки CPU |
| `AbabawaDbDown` | `pg_up = 0` | контейнер postgres, лимит соединений, свободное место |
| `AbabawaDbConnectionsHigh` | >80% `max_connections` | пул приложения (`hikaricp_connections_*`), утечки соединений |
| `AbabawaDbLongTransaction` | транзакция > 10 мин | `pg_stat_activity`, блокировки, bloat |
| `AbabawaDbDeadlocks` | есть deadlock-и | искать в логах api пары операций, конфликтующих по строкам |
| `AbabawaTurnAuthFailures` | TURN отклоняет креденшелы | `GET /api/v1/config/ice`, `ABV_TURN_*` в `/opt/abavava/.deploy.env`; симптом — звонок «идёт», медиа нет |
| `AbabawaOtpRateLimitSpike` | частые отказы отправки OTP по лимитам | панели «OTP rate limit по назначению» и «Rate limit HTTP-фильтра по scope» |
| `AbabawaOtpVerificationFailuresHigh` | массовые неверные коды (перебор) | «Неуспешные проверки OTP по причине», логи по IP |
| `AbabawaLoginFailuresHigh` | >30% входов неуспешны | «Неуспешные входы по причине» (`invalid_credentials`) |
| `AbabawaAccessDeniedSpike` | всплеск отказов по невалидным токенам | «Отказы доступа к защищённым endpoint» (`channel=http/websocket`) |
| `AbabawaTokenReuseDetected` | отозванный refresh-токен предъявили снова | лог api «refresh token reuse detected», сессии уже отозваны |
| `AbabawaCallSetupSuccessLow` | <50% звонков принимаются | доставка `CALL_INCOMING` (WebSocket/push), «Итоги завершённых звонков» |
| `AbabawaSignalingErrorsHigh` | много ошибок WebRTC-сигналинга | «Ошибки signaling по причине» (`peer_offline`, `call_finished`) |
| `AbabawaMailDeliveryFailing` | письма с кодом не доставляются | лог api «mail delivery failed», SMTP/SPF/DKIM/DMARC |
| `HostDiskSpaceLow` | <15% на `/` | чистка образов (`docker image prune`), ретеншен Prometheus |
| `HostMemoryPressureHigh` | PSI memory > 20% | `docker stats`; кандидат на OOM-kill |

Доставка по умолчанию выключена намеренно: алерты видны в UI Alertmanager, но
никуда не уходят. Включить канал (Telegram / e-mail через Postfix хоста /
webhook) — раскомментировать блок в `alertmanager/alertmanager.yml` и
`docker compose restart alertmanager`.

## CI и деплой

`.github/workflows/deploy-vps.yml`:

* **validate** (PR и push) — `docker compose config`, `promtool check config`,
  `promtool check rules`, `amtool check-config`, `loki -verify-config`,
  `alloy validate`, проверка JSON дашбордов. Правила и конфиги проверяются теми
  же образами, что и в проде;
* **deploy** (push в `main` и `workflow_dispatch`) — раскладывает файлы в
  `/opt/monitoring`, пишет `.env` из секретов, делает `pull` и пересоздаёт
  контейнеры (`up -d --force-recreate`), затем проверяет, что Prometheus, Loki,
  Grafana и Alloy отвечают.

Секреты репозитория: `VPS_HOST`, `VPS_USER`, `VPS_SSH_PRIVATE_KEY`,
`VPS_KNOWN_HOSTS` (те же значения, что в репозитории abavava),
`GRAFANA_ADMIN_PASSWORD`, `ABABAWA_DB_MONITOR_PASSWORD`.
Переменные (не секреты, опционально): `GRAFANA_ADMIN_USER`, `GRAFANA_ROOT_URL`,
`ABABAWA_DB_MONITOR_USER`.

Роль БД одноразовая и в деплой не входит — шаг 3 выполняется руками, потому что
требует доступа к чужому стеку и пароля, которого в CI быть не должно.

## Эксплуатация

```bash
cd /opt/monitoring

# правила и config/targets перечитываются без перезапуска
docker compose exec prometheus kill -HUP 1     # или POST /-/reload
# targets подхватываются автоматически (file_sd, 1 минута)

docker compose logs -f --tail=100 prometheus   # отладка скрейпа
docker compose logs -f --tail=100 alloy loki   # отладка сбора логов
docker compose ps                              # что упало
```

* Ретеншен метрик — 15 дней или 2 ГБ, что наступит раньше. Для истории за месяцы
  нужен внешний remote-write, это отдельная задача.
* Ретеншен логов — 7 дней (`limits_config.retention_period` в
  `loki/loki-config.yaml`), удаляет compactor. Диск занимает только `loki_data`:
  посмотреть объём — `docker system df -v | grep loki_data`, при нехватке места
  уменьшить ретеншен или удалить старые чанки через compactor.
* Alloy не хранит копию логов: только позиции чтения в `/var/lib/alloy/data`.
  Пересоздание контейнера не приводит к повторной отправке всего объёма.
  При самом первом запуске агент дочитывает текущие json-file логи (до 3 × 10 МБ
  на контейнер) — это разовый всплеск, дальше он идёт по хвосту.
* Дашборды правятся только через Git: `grafana/dashboards/*.json` →
  `docker compose restart grafana` (или подождать `updateIntervalSeconds: 30`).
* Проверка перед пушем — локально тот же набор, что в CI:
  `docker compose config --quiet` и `docker run --rm --entrypoint promtool -v "$PWD/prometheus:/etc/prometheus:ro" prom/prometheus:v3.16.0 check config /etc/prometheus/prometheus.yml`

## Что дальше

Осознанно не входит в первую версию:

* **Внешние проверки (blackbox_exporter):** доступность `https://ababawa.tssv85.com`,
  срок TLS-сертификата, редиректы. Заготовка джобы уже лежит в
  `prometheus/prometheus.yml` — нужен сервис и файлы целей.
* **Алерты по логам (Loki ruler):** сейчас логи только для разбора руками.
  Можно добавить правило «ICE restart исчерпан» / «потери телеметрии» с отправкой
  в тот же Alertmanager — нужен `ruler` в Loki и файл правил в Git.
* **Событие `media_established` от клиента:** сейчас медиасоединение считается по
  переходам `ice_state_changed` (может быть несколько на звонок после ICE
  restart). Одно событие на звонок дало бы точный процент установленных звонков.
* **Лимит частоты signaling:** `CallService.signal` проверяет участие и статус
  звонка, но не частоту кадров. Кандидат — token bucket на соединение/звонок с
  меткой `reason="rate_limited"`; наблюдать уже есть чем
  (`ababawa_calls_signaling_total`).
* **Разбор по IP:** в Prometheus IP нет (запрещено кардинальностью). Частые
  запросы с одного адреса ищутся в Loki по логам Nginx/API; если понадобится
  регулярная аналитика — отдельный источник, а не метка в этих метриках.
* **Синтетика:** прогон `media:check` из CI как метрика «звонки работают».
* **Трейсы:** OTel-экспорт из API в Tempo, если понадобится разбирать задержки
  сквозь HTTP → БД → WebSocket.
