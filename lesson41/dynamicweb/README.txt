# Домашнее задание: Развертывание веб-приложения (Vagrant + Ansible + Docker)

Стенд автоматически разворачивает виртуальную машину на базе Ubuntu 22.04 (провайдер `libvirt`/KVM) с помощью **Vagrant**, настраивает окружение через **Ansible** и запускает связку из нескольких веб-приложений в контейнерах через **Docker Compose**.

## Архитектура стенда
* **Nginx** (`nginx:1.15.12-alpine`) — обратный прокси-сервер, принимающий запросы с проброшенных на хост портов и распределяющий их по контейнерам:
  * Порт `8081` -> **Django** (`Python 3.8` + `Gunicorn`)
  * Порт `8082` -> **Node.js** (`node:16.13.2-alpine`)
  * Порт `8083` -> **WordPress** (`wordpress:5.1.1-fpm-alpine` + `MySQL 8.0`)

## Структура проекта
```text
.
├── project
│   ├── .env                 # Переменные окружения для БД и Django
│   ├── docker-compose.yml   # Описание сервисов, сетей и томов Docker
│   ├── nginx-conf
│   │   └── nginx.conf       # Конфигурация виртуальных хостов Nginx
│   ├── node
│   │   └── test.js          # HTTP-сервер на Node.js
│   └── python               # Исходный код и Dockerfile для Django
│       ├── Dockerfile
│       ├── manage.py
│       ├── requirements.txt
│       └── mysite
│           ├── __init__.py
│           ├── settings.py
│           ├── urls.py
│           └── wsgi.py
├── prov.yml                 # Ansible-плейбук для установки Docker и деплоя
├── Vagrantfile              # Конфигурация ВМ и проброс портов
└── README.md                # Документация проекта
```

## Инструкция по запуску

### 1. Предварительные требования
На хост-машине должны быть установлены:
* Vagrant с плагином `vagrant-libvirt` (для KVM/QEMU)
* Ansible

### 2. Развертывание стенда
1. Клонируйте репозиторий и перейдите в каталог проекта:
   ```bash
   git clone <URL_РЕПОЗИТОРИЯ>
   cd dynamicweb
   ```
2. Запустите создание и автоматическую настройку виртуальной машины:
   ```bash
   vagrant up
   ```
   *В процессе выполнения Vagrant создаст ВМ, пробросит порты `8081`, `8082`, `8083` на локальный хост и запустит плейбук `prov.yml`, который установит Docker, скопирует директорию `project` и выполнит `docker-compose up -d`.*

## Проверка работоспособности

1. **Проверка статуса контейнеров внутри ВМ:**
   Подключитесь к машине по SSH и убедитесь, что все 5 контейнеров имеют статус `Up`:
   ```bash
   vagrant ssh -c "sudo docker ps"

   sergey@uchuwi:~/otus/lesson41/dynamicweb$ vagrant ssh
[fog][WARNING] Unrecognized arguments: libvirt_ip_command
Last login: Wed Dec 23 19:28:29 2026 from 192.168.121.1
vagrant@DynamicWeb:~$ sudo docker ps
CONTAINER ID   IMAGE                        COMMAND                  CREATED         STATUS         PORTS                                      NAMES
92879a3383eb   nginx:1.15.12-alpine         "nginx -g 'daemon of…"   3 minutes ago   Up 3 minutes   80/tcp, 0.0.0.0:8081-8083->8081-8083/tcp   nginx
cfad5d4f6c3d   wordpress:5.1.1-fpm-alpine   "docker-entrypoint.s…"   3 minutes ago   Up 3 minutes   9000/tcp                                   wordpress
043cf42c7bc2   mysql:8.0                    "docker-entrypoint.s…"   3 minutes ago   Up 3 minutes   3306/tcp, 33060/tcp                        database
85f517a612f0   node:16.13.2-alpine3.15      "docker-entrypoint.s…"   3 minutes ago   Up 3 minutes                                              node
b0ab0d26d9af   project_app                  "gunicorn --workers=…"   3 minutes ago   Up 3 minutes                                              app
vagrant@DynamicWeb:~$ exit

   ```

2. **Проверка доступности приложений в браузере на хосте:**
   * Перейдите по адресу `http://localhost:8081` — должна открыться стартовая страница **Django** (*The install worked successfully!*).
   * Перейдите по адресу `http://localhost:8082` — должен отобразиться текстовый ответ **Node.js** (*Hello from node js server*).
   * Перейдите по адресу `http://localhost:8083` — должна открыться страница первоначальной установки **WordPress** (выбор языка).

## Остановка и удаление стенда
* Остановить виртуальную машину: `vagrant halt`
* Полностью удалить виртуальную машину: `vagrant destroy -f`
