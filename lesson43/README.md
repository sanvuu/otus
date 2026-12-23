# Домашнее задание: Репликация MySQL (GTID)

## Цель работы
Развернуть стенд из двух виртуальных машин (`master` и `slave`) с Percona Server 5.7, настроить GTID-репликацию базы данных `bet` с фильтрацией таблиц (реплицируются только `bookmaker`, `competition`, `market`, `odds`, `outcome`, а `events_on_demand` и `v_same_event` игнорируются).

---

## Структура проекта
* `Vagrantfile` — описание стенда на базе `almalinux/8` (провайдер `libvirt`) с автоматической установкой Percona Server 5.7:
  * `master.otus.lan` — `192.168.50.10` (`server-id = 1`)
  * `slave.otus.lan` — `192.168.50.11` (`server-id = 2`)
* `conf.d/01-basics.cnf` — базовые параметры сервера (`server-id`, `bind-address`).
* `conf.d/05-binlog.cnf` — настройки бинарного лога, режима `GTID` и правил `replicate-ignore-table`.
* `bet.dmp` — исходный SQL-дамп базы данных `bet`.

---

## Конфигурационные файлы

### Master (`/etc/my.cnf.d/`)
**`01-basics.cnf`**
```ini
[mysqld]
server-id = 1
bind-address = 0.0.0.0
```

**`05-binlog.cnf`**
```ini
[mysqld]
log-bin = mysql-bin
binlog_format = ROW
gtid_mode = ON
enforce-gtid-consistency = ON
log-slave-updates = ON
```

### Slave (`/etc/my.cnf.d/`)
**`01-basics.cnf`**
```ini
[mysqld]
server-id = 2
bind-address = 0.0.0.0
```

**`05-binlog.cnf`**
```ini
[mysqld]
log-bin = mysql-bin
binlog_format = ROW
gtid_mode = ON
enforce-gtid-consistency = ON
log-slave-updates = ON

replicate-ignore-table=bet.events_on_demand
replicate-ignore-table=bet.v_same_event
```

---

## Проверка работы репликации

### 1. Список таблиц на Slave (`SHOW TABLES`)
После развертывания дампа и запуска репликации на реплике присутствуют только 5 требуемых таблиц (таблицы `events_on_demand` и `v_same_event` исключены):

```sql
mysql> USE bet;
mysql> SHOW TABLES;
+---------------+

| Tables_in_bet |
+---------------+

| bookmaker     |
| competition   |
| market        |
| odds          |
| outcome       |
+---------------+
```

### 2. Статус GTID-репликации (`SHOW SLAVE STATUS\G`)
```text
               Slave_IO_State: Waiting for master to send event
                  Master_Host: 192.168.50.10
                  Master_User: repl
                  Master_Port: 3306
              Master_Log_File: mysql-bin.000002
          Read_Master_Log_Pos: 5692
             Slave_IO_Running: Yes
            Slave_SQL_Running: Yes
       Replicate_Ignore_Table: bet.events_on_demand,bet.v_same_event
        Seconds_Behind_Master: 0
                Last_IO_Errno: 0
               Last_SQL_Errno: 0
             Master_Server_Id: 1
                  Master_UUID: 85c9fda5-ff12-11f1-8c49-525400b17c7d
           Retrieved_Gtid_Set: 85c9fda5-ff12-11f1-8c49-525400b17c7d:20
            Executed_Gtid_Set: 85c9fda5-ff12-11f1-8c49-525400b17c7d:1-20
                Auto_Position: 1
```

### 3. Проверка репликации новой строки
**Добавление записи на Master:**
```sql
mysql> USE bet;
mysql> INSERT INTO bookmaker (id, bookmaker_name) VALUES (1, '1xbet');
mysql> SELECT * FROM bookmaker;
+----+----------------+

| id | bookmaker_name |
+----+----------------+

|  1 | 1xbet          |
|  3 | unibet         |
|  4 | betway         |
|  5 | bwin           |
|  6 | ladbrokes      |
+----+----------------+
```

**Проверка появления записи на Slave:**
```sql
mysql> USE bet;
mysql> SELECT * FROM bookmaker;
+----+----------------+

| id | bookmaker_name |
+----+----------------+

|  1 | 1xbet          |
|  3 | unibet         |
|  4 | betway         |
|  5 | bwin           |
|  6 | ladbrokes      |
+----+----------------+
```

### 4. Запись транзакции в бинарном логе на Slave (`mysqlbinlog`)
```text
# at 282
#261223 21:02:46 server id 1  end_log_pos 336 CRC32 0x428cc4cc 	Table_map: `bet`.`bookmaker` mapped to number 173
# at 336
#261223 21:02:46 server id 1  end_log_pos 383 CRC32 0xe3588a0d 	Write_rows: table id 173 flags: STMT_END_F

BINLOG '
9jYsaxMBAAAANgAAAFABAAAAAK0AAAAAAAEAA2JldAAJYm9va21ha2VyAAIDDwKQAQDMxIxC
9jYsax4BAAAALwAAAH8BAAAAAK0AAAAAAAEAAgAC//wBAAAABQAxeGJldA2KWOM=
'/*!*/;
# at 383
#261223 21:02:46 server id 1  end_log_pos 414 CRC32 0xb89941fc 	Xid = 742
COMMIT/*!*/;
SET @@SESSION.GTID_NEXT= 'AUTOMATIC' /* added by mysqlbinlog */ /*!*/;
```
