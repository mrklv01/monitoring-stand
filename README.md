# Monitoring Stand: Prometheus + Grafana + Alertmanager

Стенд мониторинга в двух вариантах: локально на **Windows** и на **Linux VPS**,
с алёртингом в Telegram. Вся конфигурация — файлами (infrastructure as code):
стенд поднимается одной командой без единого клика в UI.

![Дашборд Node Exporter Full](photos/Screenshot_1.png)

<details>
<summary>Ещё скриншоты: внутренние метрики экспортера, сетевые сокеты</summary>

![Метрики node_exporter](photos/Screenshot_2.png)
![Network Sockstat](photos/Screenshot_3.png)

</details>

## Архитектура

```
┌──────── Windows-стенд (локальный) ────────┐   ┌──────────── Linux-стенд (VPS) ────────────┐
│                                           │   │                                            │
│  windows_exporter (служба на хосте :9182) │   │  node_exporter ──┐                         │
│        ▲ scrape                           │   │        ▲ scrape  │                         │
│  ┌─ Docker ────────────────────────────┐  │   │  ┌─ Docker ──────┴──────────────────────┐  │
│  │  Prometheus :9090 ◄── Grafana :3000 │  │   │  │  Prometheus ◄─────── Grafana :3000   │  │
│  └─────────────────────────────────────┘  │   │  │      │ firing            (127.0.0.1  │  │
│                                           │   │  │      ▼                    для 9090 и  │  │
└───────────────────────────────────────────┘   │  │  Alertmanager ──► Telegram    9093)   │  │
                                                │  └───────────────────────────────────────┘  │
                                                └──────────────────────────────────────────────┘
```

## Что внутри

| Путь | Что это |
|---|---|
| `docker-compose.yml`, `prometheus.yml`, `grafana/` | локальный стенд под Windows (windows_exporter на хосте) |
| `server/` | стенд для Linux-сервера: + node_exporter, + Alertmanager |
| `server/alerts.yml` | правила алёртов |
| `server/alertmanager.yml.example` | доставка в Telegram с HTML-шаблоном сообщений |
| `grafana/provisioning/` | datasource и дашборды как код — Grafana поднимается уже настроенной |

Дашборды: [Windows Exporter Dashboard (14694)](https://grafana.com/grafana/dashboards/14694)
— адаптирован под актуальные имена метрик windows_exporter и вычищен от
захардкоженных значений автора; [Node Exporter Full (1860)](https://grafana.com/grafana/dashboards/1860)
— для сервера.

## Правила алёртов

| Алёрт | Условие | Зачем |
|---|---|---|
| `InstanceDown` | `up == 0` дольше 1 мин | таргет перестал отвечать |
| `DiskAlmostFull` | свободно < 10% на `/` | место кончается |
| `HighMemoryUsage` | занято > 90% RAM 5 мин | утечка или нехватка памяти |
| `HighCpuPressure` | PSI: процессы ждут CPU > 50% времени | перегрузка процессора |
| `SwapHeavyUse` | своп занят > 75% | серверу мало RAM |

`HighCpuPressure` построен на PSI (Pressure Stall Information) — метрике
«сколько времени процессы *ждали* ресурса»: она замечает деградацию раньше,
чем обычный график загрузки CPU. В ядрах RHEL/Oracle Linux подсистема
выключена по умолчанию — включается параметром ядра `psi=1`.

## Быстрый старт (Linux-сервер)

```bash
git clone <этот репозиторий> && cd monitor-stand/server

# секреты: скопировать шаблоны и заполнить своими значениями
cp .env.example .env                            # пароль Grafana
cp alertmanager.yml.example alertmanager.yml    # токен бота и chat_id

# проверить конфиги ДО запуска
docker run --rm -v $PWD/prometheus.yml:/etc/prometheus/prometheus.yml \
  -v $PWD/alerts.yml:/etc/prometheus/alerts.yml \
  --entrypoint promtool prom/prometheus check config /etc/prometheus/prometheus.yml
docker run --rm -v $PWD/alertmanager.yml:/a.yml \
  --entrypoint amtool prom/alertmanager check-config /a.yml

docker compose up -d
```

Grafana: `http://<ip-сервера>:3000` (admin / пароль из `.env`).
Prometheus и Alertmanager наружу не публикуются — только через SSH-туннель:

```bash
ssh -L 9090:localhost:9090 -L 9093:localhost:9093 user@server
```

Проверка алёртинга без остановки сервисов — синтетический алёрт:

```bash
docker exec alertmanager amtool alert add TestAlert severity=warning \
  instance="test" --annotation=summary="Проверка доставки" \
  --alertmanager.url=http://localhost:9093
```

## Быстрый старт (Windows, локально)

1. Установить [windows_exporter](https://github.com/prometheus-community/windows_exporter)
   как службу (порт 9182). Для панели NTP включить коллектор `time` в
   `config.yaml`: `enabled: "[defaults],time"` — и запустить службу w32time.
2. Из корня репозитория: `docker compose up -d`.
3. Grafana: `http://localhost:3000`.

## Решения, принятые осознанно

- **Pull-модель**: Prometheus сам опрашивает экспортеры; экспортер — пассивная
  страница `/metrics`. Изнутри контейнера хост доступен как `host.docker.internal`,
  соседний контейнер — по имени сервиса из compose.
- **Provisioning вместо UI**: datasource и дашборды описаны файлами — стенд
  воспроизводим и живёт в git. Скачанные с grafana.com дашборды требуют
  «приземления»: замены `${DS_PROMETHEUS}` на uid своего datasource.
- **Prometheus/Alertmanager не смотрят в интернет**: привязка к `127.0.0.1`,
  доступ через SSH-туннель. Наружу — только Grafana с паролем и без
  самостоятельной регистрации.
- **Алёртинг**: правила в Prometheus (`for:` против ложных срабатываний),
  Alertmanager группирует (`group_by`/`group_wait`) и доставляет в Telegram;
  конфиги валидируются `promtool`/`amtool` **до** перезапуска.
- **Секреты не в git**: `.env` и `alertmanager.yml` в `.gitignore`, в репозитории
  только `.example`-шаблоны.
