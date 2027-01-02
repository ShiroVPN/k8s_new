# k8s-new — ShiroVPN в Kubernetes

Манифесты ShiroVPN для kustomize и Argo CD. Репозиторий описывает ядро, бота,
observability и любое число VPN-нод. Окружение — это кластер.

## Что где живёт

- `shiro` — postgres, rabbitmq, redis, main_api (worker, scheduler, webhook),
  проверка нод (peerhub-heartbeat),
  bot (bot, notify-worker, webapp), dbgate, pgadmin.
- `observability` — otel-collector, jaeger, prometheus, elasticsearch, grafana.
- `shiro-vpn-<name>` — одна VPN-нода: caddy, 3x-ui, xui-db и воркер 3x-ui.

## Запуск

На первом сервере:

```bash
./deploy.sh init_cluster
./deploy.sh run --env prod --apps core,observability,bot
```

`init_cluster` печатает команду для следующего сервера. На нём:

```bash
K3S_URL=... K3S_TOKEN=... DEPLOY_KUBECONFIG_B64=... ./deploy.sh join_cluster
./deploy.sh run --env prod --apps vpn-node
```

`run` создаёт Applications. ApplicationSet'ов нет. Каждое приложение
привязано к узлу, где запустили `run`.

## VPN-нода

Одна запись `vpn-nodes/<name>.env` на ноду. `run --apps vpn-node` находит её
по имени узла, а если записи нет — спрашивает значения и создаёт файл.
Запись надо закоммитить.

Нода работает на 3x-ui. Клиент получает ссылку-подписку, приложение само
загружает серверы по ней.

## Окружения

`--env dev|prod` выбирает `components/<env>`: теги образов и правки бота.
Окружение — не ветка.

## Секреты

`secrets/*.enc.yaml` шифрует SOPS, расшифровывает KSOPS при синхронизации.
Ключ age лежит в `~/.config/sops/age/keys.txt`; `init_cluster` кладёт его в
Secret `sops-age`.

## Панели

```bash
./deploy.sh forward          # панели с паролем
./deploy.sh forward --all
./deploy.sh forward stop
```

Порты и логины — в `AGENTS.md`, раздел «Panels».

## Бэкапы

CronJob `postgres-backup` (04:00 МСК) и `xui-db-backup` (04:15 МСК) делают
`pg_dump -Fc` в `/var/backups/shiro/<namespace>/` на ноде и хранят 14 дней.
Папка не принадлежит PVC, поэтому переживает удаление Application.
От потери ноды не спасает: копию вне сервера снимать отдельно.

```bash
kubectl -n <namespace> create job --from=cronjob/postgres-backup backup-now
kubectl -n <namespace> exec -i deploy/postgres -- \
  pg_restore -U shiro -d shiro --clean --if-exists < shiro-YYYY-MM-DD.dump
```

## Подробности

`AGENTS.md` описывает требования: сеть, записи нод, `vpn-node-config`,
Argo CD, обходы удалённой ноды, CI, тесты и переустановку.
