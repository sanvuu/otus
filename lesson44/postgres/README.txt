# Домашнее задание: Репликация и резервное копирование PostgreSQL

## Цель работы
Научиться настраивать потоковую репликацию (`hot_standby`) с использованием физических слотов репликации и организовывать регулярное резервное копирование в СУБД PostgreSQL.

## Архитектура стенда
Стенд разворачивается автоматически с помощью **Vagrant** (провайдер `libvirt`) и **Ansible** на базе ОС **AlmaLinux 9** и **PostgreSQL 16**:
- **master** (`192.168.56.10`) — основной сервер БД (чтение/запись), генерирующий WAL-логи и удерживающий физический слот репликации `replica_slot_1`.
- **slave** (`192.168.56.11`) — реплика в режиме `hot_standby` (только чтение), с которой выполняется регулярное резервное копирование без нагрузки на мастер.

## Структура проекта
```text
.
├── Vagrantfile
└── ansible/
    ├── inventory.ini
    └── playbook.yml
```

## Что реализовано в Ansible Playbook
1. **Установка ПО**: подключение модуля `postgresql:16` из AppStream и установка `postgresql-server`, `postgresql-contrib`, `python3-psycopg2`.
2. **Настройка Master**:
   - Инициализация кластера БД и настройка параметров `listen_addresses = '*'`, `wal_level = replica`, `max_wal_senders = 10`, `max_replication_slots = 10`, `wal_keep_size = 256MB`, `hot_standby = on`.
   - Настройка доступа в `pg_hba.conf` для пользователя репликации `replicator` с подсети `192.168.56.0/24` по методу `scram-sha-256`.
   - Создание роли `replicator` с правом `REPLICATION` и физического слота `replica_slot_1`.
   - Создание тестовой БД `otus_db` и таблицы `test_repl`.
3. **Настройка Hot Standby Slave**:
   - Клонирование кластера с мастера с помощью `pg_basebackup -Fp -Xs -P -R -S replica_slot_1` (с автоматическим созданием `standby.signal` и `primary_conninfo` / `primary_slot_name`).
   - Включение `hot_standby = on` и запуск службы PostgreSQL.
4. **Резервное копирование (на Slave)**:
   - Скрипт `/usr/local/bin/pg_backup.sh`, выполняющий:
     - **Физический бэкап** кластера (`pg_basebackup -Ft -z -Xs`) в `/var/backups/postgres/base_<DATE>/`.
     - **Логический бэкап** всех баз данных и глобальных объектов/ролей (`pg_dumpall | gzip`) в `/var/backups/postgres/dumpall_<DATE>.sql.gz`.
     - **Ротацию** резервных копий старше 7 дней.
   - Задание `cron` от пользователя `postgres` на ежедневный запуск в `02:00`.

## Запуск и проверка
```bash
# Развертывание стенда
vagrant up

# Проверка статуса репликации и слота на Master
vagrant ssh master -c "sudo -u postgres psql -x -c 'SELECT * FROM pg_stat_replication;'"
vagrant ssh master -c "sudo -u postgres psql -x -c 'SELECT * FROM pg_replication_slots;'"

# Проверка режима восстановления и чтения на Slave
vagrant ssh slave -c "sudo -u postgres psql -c 'SELECT pg_is_in_recovery();'"
vagrant ssh slave -c "sudo -u postgres psql -d otus_db -c 'SELECT * FROM test_repl;'"

# Проверка резервных копий и расписания cron на Slave
vagrant ssh slave -c "sudo ls -lhR /var/backups/postgres/ && sudo -u postgres crontab -l"
```

sergey@uchuwi:~/otus/lesson44/postgres$ vagrant ssh master -c "sudo -u postgres psql -x -c 'SELECT * FROM pg_stat_replication;'"
vagrant ssh master -c "sudo -u postgres psql -x -c 'SELECT * FROM pg_replication_slots;'"
[fog][WARNING] Unrecognized arguments: libvirt_ip_command
-[ RECORD 1 ]----+------------------------------
pid              | 9500
usesysid         | 16384
usename          | replicator
application_name | walreceiver
client_addr      | 192.168.56.11
client_hostname  | 
client_port      | 42752
backend_start    | 2026-12-23 21:33:17.233206+00
backend_xmin     | 
state            | streaming
sent_lsn         | 0/3005810
write_lsn        | 0/3005810
flush_lsn        | 0/3005810
replay_lsn       | 0/3005810
write_lag        | 
flush_lag        | 
replay_lag       | 
sync_priority    | 0
sync_state       | async
reply_time       | 2026-12-23 21:34:46.914348+00

[fog][WARNING] Unrecognized arguments: libvirt_ip_command
-[ RECORD 1 ]-------+---------------
slot_name           | replica_slot_1
plugin              | 
slot_type           | physical
datoid              | 
database            | 
temporary           | f
active              | t
active_pid          | 9500
xmin                | 
catalog_xmin        | 
restart_lsn         | 0/3005810
confirmed_flush_lsn | 
wal_status          | reserved
safe_wal_size       | 
two_phase           | f
conflicting         | 

sergey@uchuwi:~/otus/lesson44/postgres$ vagrant ssh slave -c "sudo -u postgres psql -c 'SELECT pg_is_in_recovery();'"
vagrant ssh slave -c "sudo -u postgres psql -d otus_db -c 'SELECT * FROM test_repl;'"
[fog][WARNING] Unrecognized arguments: libvirt_ip_command
 pg_is_in_recovery 
-------------------
 t
(1 row)

[fog][WARNING] Unrecognized arguments: libvirt_ip_command
 id |          data           |         created_at         
----+-------------------------+----------------------------
  1 | Initial row from master | 2026-12-23 21:31:36.616792
(1 row)

sergey@uchuwi:~/otus/lesson44/postgres$ vagrant ssh master -c "sudo -u postgres psql -d otus_db -c \"INSERT INTO test_repl (data) VALUES ('Check replication');\""
vagrant ssh slave -c "sudo -u postgres psql -d otus_db -c 'SELECT * FROM test_repl;'"
vagrant ssh slave -c "sudo -u postgres psql -d otus_db -c \"INSERT INTO test_repl (data) VALUES ('Should fail');\""
[fog][WARNING] Unrecognized arguments: libvirt_ip_command
INSERT 0 1
[fog][WARNING] Unrecognized arguments: libvirt_ip_command
 id |          data           |         created_at         
----+-------------------------+----------------------------
  1 | Initial row from master | 2026-12-23 21:31:36.616792
  2 | Check replication       | 2026-12-23 21:35:36.704405
(2 rows)

[fog][WARNING] Unrecognized arguments: libvirt_ip_command
ERROR:  cannot execute INSERT in a read-only transaction
sergey@uchuwi:~/otus/lesson44/postgres$ vagrant ssh slave -c "ls -lh /var/backups/postgres/ && sudo -u postgres crontab -l"
[fog][WARNING] Unrecognized arguments: libvirt_ip_command
ls: cannot access '/var/backups/postgres/': Permission denied
sergey@uchuwi:~/otus/lesson44/postgres$ vagrant ssh slave -c "sudo ls -lhR /var/backups/postgres/ && sudo -u postgres crontab -l"
[fog][WARNING] Unrecognized arguments: libvirt_ip_command
/var/backups/postgres/:
total 4.0K
drwx------. 2 postgres postgres   69 Dec 23 21:33 base_2026-12-23_21-33-21
-rw-r--r--. 1 postgres postgres 1.5K Dec 23 21:33 dumpall_2026-12-23_21-33-21.sql.gz

/var/backups/postgres/base_2026-12-23_21-33-21:
total 4.3M
-rw-------. 1 postgres postgres 178K Dec 23 21:33 backup_manifest
-rw-------. 1 postgres postgres 4.0M Dec 23 21:33 base.tar.gz
-rw-------. 1 postgres postgres  87K Dec 23 21:33 pg_wal.tar.gz
#Ansible: Daily PostgreSQL physical and logical backup
0 2 * * * /usr/local/bin/pg_backup.sh >> /var/log/pg_backup.log 2>&1
sergey@uchuwi:~/otus/lesson44/postgres$ 


Выполнено развертывание стенда из двух виртуальных машин (master — 192.168.56.10, slave — 192.168.56.11) на базе AlmaLinux 9 и PostgreSQL 16 с помощью Vagrant (libvirt) и Ansible:
1. Настроена потоковая репликация (hot_standby) с использованием физического слота replica_slot_1 (active = t, state = streaming, отставание по LSN отсутствует). Проверена мгновенная передача транзакций с мастера на слейв и блокировка операций записи на реплике (cannot execute INSERT in a read-only transaction).
2. На реплике (slave) настроено автоматическое резервное копирование по расписанию cron (ежедневно в 02:00 от пользователя postgres), включающее физическую копию кластера (pg_basebackup в архивах base.tar.gz и pg_wal.tar.gz с backup_manifest), полный логический дамп (pg_dumpall) и ротацию копий старше 7 дней.
