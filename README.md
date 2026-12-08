# Zabbix Docker Stack (Memory-Tuned for Self-Hosting)

Production-ready Docker Compose stack for **Zabbix Server**, **Zabbix Web (Nginx)**, **Zabbix Agent 2**, and **MySQL 8.0**, tuned to run reliably on resource-constrained hosts without OOM kills.

```mermaid
flowchart LR
    A["Windows / Linux Hosts"] -->|"Zabbix Agent 2 (10051)"| B["Zabbix Server (384MB limit)"]
    B <-->|"Tuned InnoDB (192MB Pool)"| C["MySQL 8.0 (512MB limit)"]
    D["IT Engineer"] <-->|"Web UI (:8080)"| E["Zabbix Web Nginx (256MB limit)"]
    B -->|"Alertscript (>80% CPU/RAM)"| F["Zalo Bot Webhook"]
```

## Key Tuning Highlights
- **MySQL 8.0 (`512MB` cap)**: `--performance-schema=OFF`, `--skip-log-bin`, `--innodb-buffer-pool-size=192M`, `--max-connections=60`, `--temptable-max-ram=64M`.
- **Zabbix Server (`384MB` cap)**: Tuned `ZBX_CACHESIZE=32M`, `ZBX_HISTORYCACHESIZE=8M`, `ZBX_VALUECACHESIZE=8M`, and controlled poller counts.
- **Zabbix Agent 2 (`128MB` cap)**: `GOMEMLIMIT=64MiB` for predictable memory footprint.

## Quick Start
1. Copy `.env.example` to `.env` and fill in your database credentials.
2. Create directories `alertscripts/`, `externalscripts/`, and `mysql/`.
3. Run `docker compose up -d`.
