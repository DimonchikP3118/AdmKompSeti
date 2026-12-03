# ЛР 3. HA Postgres Cluster

Выполнили: Лукошников Дмитрий, Остапишин Никита.

## Цель работы

Развернуть высокодоступный кластер PostgreSQL с помощью Patroni, ZooKeeper и HAProxy. Проверить репликацию, переключение лидера при отключении узла и восстановление данных после его возвращения.

## Подготовка и запуск

Работа выполнялась локально в Ubuntu 24.04.1 LTS (WSL 2 на Windows). Использовали Docker Desktop, Docker 28.0.4, Docker Compose 2.34.0-desktop.1. Рабочая папка в Ubuntu — `/home/dima/lab03`, в репозитории — `LR3`.

```bash
docker --version
docker compose version
docker ps
pwd
```

![Проверка Docker](docs/screenshots/01-docker-check.png)


Для запуска готового проекта из корня репозитория:

```bash
cd LR3
docker compose config --quiet
docker compose build pg-master
docker compose up -d zoo
docker compose up -d --no-build pg-master pg-slave
docker compose exec pg-master patronictl -c /postgres0.yml list
```

После того как один узел стал лидером, а второй репликой, запускаем HAProxy:

```bash
docker compose up -d --no-deps haproxy
docker compose ps
```

| Сервис | Адрес с хоста | Адрес внутри сети Docker |
| --- | --- | --- |
| pg-master | `127.0.0.1:5433` | `pg-master:5432` |
| pg-slave | `127.0.0.1:5434` | `pg-slave:5432` |
| HAProxy | `127.0.0.1:5435` | `haproxy:5432` |
| Статистика HAProxy | http://localhost:7000/ | `haproxy:7000` |
| ZooKeeper | `127.0.0.1:2181` | `zoo:2181` |

База данных, логин и пароль для учебного стенда — `postgres`. Порты опубликованы только на localhost. В ходе работы использовали PostgreSQL 15.20, Patroni 4.1.5, ZooKeeper 7.7.1 и HAProxy 3.0.32. Лидером может стать любой из двух узлов, поэтому перед записью нужно проверить роли через `patronictl list`.

---

## Часть 1. Поднимаем Postgres

### 1. Создание Dockerfile и конфигураций Patroni

В [Dockerfile](Dockerfile) взяли образ `postgres:15`, установили зависимости и Patroni с поддержкой ZooKeeper. Конфигурационные файлы копируются внутрь образа. Контейнер запускается от пользователя `postgres`.

![Dockerfile](docs/screenshots/02-dockerfile.png)


Для первого узла создали [postgres0.yml](postgres0.yml), а для второго — [postgres1.yml](postgres1.yml). У них одинаковое имя кластера `my_cluster`, но разные имена узлов, адреса и директории с данными.

![Конфигурация первого узла](docs/screenshots/03-patroni-config.png)


```bash
cp postgres0.yml postgres1.yml
sed -i 's/postgresql0/postgresql1/g; s/pg-master/pg-slave/g; s/pgpass0/pgpass1/g' postgres1.yml
diff -u postgres0.yml postgres1.yml
```

![Отличия конфигураций](docs/screenshots/04-second-node-config.png)

![Файлы проекта](docs/screenshots/05-project-files.png)


Включили синхронную репликацию (`synchronous_mode: true`), replication slots и возможность `pg_rewind`. Вместо устаревшего `wal_keep_segments: 8` указали `wal_keep_size: 128MB`, а вместо `master_start_timeout` — `primary_start_timeout`. Сокет PostgreSQL находится в `/var/run/postgresql`. Параметр `synchronous_mode_strict: false` позволяет лидеру принимать записи, когда реплика недоступна.

### 2. Docker Compose и сборка образа

В [docker-compose.yml](docker-compose.yml) сначала описали `pg-master`, `pg-slave` и `zoo`. Оба узла используют общий образ `lab03-postgres:patroni`, но хранят данные в отдельных томах. Добавили тома ZooKeeper и `depends_on` для порядка запуска. `PGDATA` соответствует директории каждого узла из конфигурации Patroni.

![Первоначальная конфигурация Docker Compose](docs/screenshots/06-compose-config.png)


```bash
docker compose config --quiet
docker compose config --services
docker pull postgres:15
docker compose --progress=plain build pg-master
docker images lab03-postgres
```

![Проверка конфигурации](docs/screenshots/07-compose-check.png)

![Запуск сборки](docs/screenshots/08-1-build.png)

![Завершение сборки](docs/screenshots/08-2-build.png)

![Собранный образ](docs/screenshots/08-3-build.png)


Во время сборки Docker Desktop несколько раз зависал, даже `docker ps` переставала отвечать. После перезапуска Docker Desktop и WSL образ сохранился. Размер образа — 1.31 ГБ, ID — `3a334ddb4628`. Точную причину зависаний не определили.

### 3. Запуск и проверка кластера

```bash
docker compose up -d zoo
docker compose up -d --no-build pg-master pg-slave
docker compose ps
docker compose logs --tail=20 pg-master
docker compose logs --tail=20 pg-slave
docker compose logs --tail=20 zoo
docker compose exec pg-master patronictl -c /postgres0.yml list
```

![Запущенные контейнеры](docs/screenshots/09-containers.png)

![Логи pg-master](docs/screenshots/10-master-logs.png)

![Логи pg-slave](docs/screenshots/11-slave-logs.png)

![Логи ZooKeeper](docs/screenshots/12-zookeeper-logs.png)

![Состояние кластера](docs/screenshots/13-cluster.png)


ZooKeeper запустился на порту 2181. Patroni определил роли: `postgresql0` стал лидером, `postgresql1` — синхронной репликой. Состояние реплики — `streaming`, отставание — 0 байт, Timeline — 1. ZooKeeper хранит информацию о состоянии кластера и блокировке лидера.

---

## Часть 2. Проверяем репликацию

### 1. Создание таблицы на лидере

В качестве клиента использовали `psql`, установленный в самих контейнерах. Подключение сначала к `pg-master`:

```bash
docker compose exec pg-master psql -U postgres -d postgres
```

```sql
SELECT pg_is_in_recovery();
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50),
    age INTEGER
);
INSERT INTO students (name, age) VALUES
    ('Dmitry', 21),
    ('Nikita', 21),
    ('Alexey', 20);
SELECT * FROM students ORDER BY id;
```

![Создание таблицы и добавление данных](docs/screenshots/14-create-table.png)


Запрос `pg_is_in_recovery()` вернул `f`, значит это основной узел. В таблицу добавили три записи. Вышли из psql командой `\q`.

### 2. Чтение данных на реплике

```bash
docker compose exec pg-slave psql -U postgres -d postgres
```

```sql
SELECT pg_is_in_recovery();
\dt
SELECT * FROM students ORDER BY id;
```

![Проверка репликации](docs/screenshots/15-replication.png)


На втором узле `pg_is_in_recovery()` вернул `t`. Таблица `students` и все три записи появились автоматически.

### 3. Попытка записи на реплике

```sql
INSERT INTO students (name, age) VALUES ('Test', 22);
SELECT * FROM students ORDER BY id;
```

![Запрет записи на реплике](docs/screenshots/16-readonly.png)


Получили ошибку `cannot execute INSERT in a read-only transaction`. Данные остались прежними, так как реплика работает только на чтение.

После выхода из psql проверили режим репликации на лидере:

```bash
docker compose exec pg-master psql -U postgres -d postgres -c "SELECT application_name, state, sync_state FROM pg_stat_replication;"
docker compose exec pg-master patronictl -c /postgres0.yml list
```

![Состояние репликации](docs/screenshots/17-sync-status.png)


Узел `postgresql1` находится в состоянии `streaming`, режим `sync`, отставание 0 байт.

---

## Часть 3. Настройка высокой доступности

### 1. Добавление HAProxy

Создали [haproxy.cfg](haproxy.cfg) и добавили сервис `haproxy` в [docker-compose.yml](docker-compose.yml). HAProxy работает в TCP-режиме на порту 5432 внутри контейнера. Проверка `GET /primary` на порту 8008 возвращает HTTP 200 для лидера. Веб-интерфейс статистики доступен на порту 7000.

![Конфигурация HAProxy](docs/screenshots/18-haproxy-config.png)


При первом запуске получили ошибку `Ports are not available`: Windows не позволила занять внешний порт 5432. Поэтому заменили его на 5435, не меняя внутренний порт PostgreSQL. После этого пересоздали только HAProxy, не останавливая остальные сервисы.

```bash
docker compose config --quiet
docker compose config --services
docker compose up -d --no-deps --force-recreate haproxy
docker compose ps
docker compose logs --tail=20 haproxy
curl --noproxy '*' -I http://127.0.0.1:7000/
```

![Итоговая конфигурация сервиса HAProxy](docs/screenshots/19-haproxy-compose.png)

![Запуск HAProxy](docs/screenshots/20-haproxy-start.png)


Открыли http://localhost:7000/ в браузере.

![Статистика HAProxy до переключения](docs/screenshots/21-haproxy-stats.png)


В статистике `pg-master` имеет статус UP (HTTP 200), `pg-slave` — DOWN (HTTP 503). Это нормально: реплика работает, но не проходит проверку `/primary`, поэтому HAProxy не направляет на неё подключения для записи.

### 2. Подключение через HAProxy

Подключились к единой точке входа из контейнера `pg-master` через внутреннюю сеть Docker:

```bash
docker compose exec -e PGPASSWORD=postgres pg-master psql -h haproxy -p 5432 -U postgres -d postgres
```

```sql
\pset pager off
SELECT pg_is_in_recovery();
SELECT * FROM students ORDER BY id;
INSERT INTO students (name, age) VALUES ('Ivan', 22);
SELECT * FROM students ORDER BY id;
```

![Подключение и запись через HAProxy](docs/screenshots/22-haproxy-psql.png)


HAProxy направил подключение на лидера. Добавили четвёртую запись и проверили её наличие на реплике после выхода из psql:

```bash
docker compose exec pg-slave psql -U postgres -d postgres -c "SELECT * FROM students ORDER BY id;"
docker compose exec pg-master patronictl -c /postgres0.yml list
```

![Репликация после записи через HAProxy](docs/screenshots/23-haproxy-replication.png)


На обоих узлах теперь четыре записи. Репликация продолжает работать.

---

## Задание 1. Отключение лидера

Остановили текущего лидера `pg-master` и проверили состояние контейнеров:

```bash
docker compose stop -t 60 pg-master
docker compose ps -a
docker compose exec pg-slave patronictl -c /postgres1.yml list
```

![Отключение лидера](docs/screenshots/24-stop-leader.png)

![Автоматическая смена лидера](docs/screenshots/25-new-leader.png)


`pg-master` остановился со статусом `Exited (0)`. Patroni автоматически назначил `postgresql1` новым лидером, Timeline изменился с 1 на 2.

```bash
docker compose logs --tail=80 pg-slave | grep -Ei 'promot|leader|lock|timeline' | tail -n 20
docker compose logs --tail=20 haproxy
```

![Логи Patroni после смены лидера](docs/screenshots/26-patroni-failover.png)

![Логи переключения HAProxy](docs/screenshots/27-haproxy-failover.png)

![Статистика после переключения](docs/screenshots/28-stats-failover.png)


ZooKeeper больше не удерживал блокировку за остановленным лидером, второй узел получил её и стал основным. HAProxy обнаружил смену роли по результатам проверок и исключил недоступный `pg-master`. На странице статистики `pg-slave` стал зелёным (UP), `pg-master` — красным (DOWN).

Проверили подключение через тот же HAProxy, не включая старого лидера. Клиент теперь запустили из `pg-slave`, потому что `pg-master` остановлен:

```bash
docker compose exec -e PGPASSWORD=postgres -e PGCONNECT_TIMEOUT=5 pg-slave psql -h haproxy -p 5432 -U postgres -d postgres
```

```sql
\pset pager off
SELECT pg_is_in_recovery();
SELECT * FROM students ORDER BY id;
INSERT INTO students (name, age) VALUES
    ('Maxim', 23),
    ('Sergey', 20);
SELECT * FROM students ORDER BY id;
```

![Чтение и запись после отключения лидера](docs/screenshots/29-write-failover.png)


Все четыре старые записи сохранились, добавились ещё две. У новых записей ID 37 и 38, а не 5 и 6. Последовательность `SERIAL` не гарантирует отсутствие пропусков, в том числе после смены лидера и восстановления WAL. Всего в таблице шесть строк.

Переключение прошло автоматически. Во время самой смены лидера возможен короткий перерыв в подключении, но после переключения чтение и запись через HAProxy снова работают без изменения адреса подключения.

---

## Задание 2. Автоматическое восстановление данных

Дополнительно выполнили второй вариант задания из методички (выделенный жёлтым цветом). Пока `pg-master` был выключен, через HAProxy добавили Maxim и Sergey. Теперь запустили бывшего лидера обратно:

```bash
docker compose start pg-master
docker compose ps
docker compose exec pg-slave patronictl -c /postgres1.yml list
```

![Возвращение бывшего лидера](docs/screenshots/30-restart-node.png)

![Состояние восстановленного кластера](docs/screenshots/31-cluster-rejoin.png)


`postgresql0` автоматически стал `Sync Standby`, а `postgresql1` остался лидером. Оба узла находятся на Timeline 2, отставание равно 0.

```bash
docker compose logs --tail=200 pg-master | grep -Ei 'rewind|timeline|following|streaming|recovery' | tail -n 25
```

![Логи восстановления узла](docs/screenshots/32-rejoin-logs.png)


В логах видно, что бывший лидер запустился как secondary, получил историю новой временной шкалы и возобновил передачу WAL на Timeline 2 (`restarted WAL streaming`). В конфигурации включены `use_pg_rewind`, `use_slots`, `wal_log_hints`, `wal_keep_size`. В данном запуске по логам видно именно восстановление через WAL; отдельный запуск `pg_rewind` не подтверждён.

Подключились к вернувшемуся узлу напрямую:

```bash
docker compose exec pg-master psql -U postgres -d postgres
```

```sql
\pset pager off
SELECT pg_is_in_recovery();
SELECT * FROM students ORDER BY id;
SELECT COUNT(*) FROM students;
```

![Автоматическое восстановление данных](docs/screenshots/33-recovered-data.png)


Запрос вернул `t`, то есть бывший лидер теперь реплика. Все шесть записей присутствуют, включая две, добавленные во время его отсутствия. Вручную копировать данные или переинициализировать узел не пришлось.

### Итоговая проверка

После выхода из psql проверили данные на обоих узлах и состояние синхронной репликации:

```bash
docker compose exec pg-master psql -U postgres -d postgres -c "SELECT * FROM students ORDER BY id;"
docker compose exec pg-slave psql -U postgres -d postgres -c "SELECT * FROM students ORDER BY id;"
docker compose exec pg-slave psql -U postgres -d postgres -c "SELECT application_name, state, sync_state FROM pg_stat_replication;"
docker compose ps
docker compose exec pg-slave patronictl -c /postgres1.yml list
```

![Итоговая проверка репликации](docs/screenshots/34-final-replication.png)

![Итоговое состояние кластера](docs/screenshots/35-final-cluster.png)

![Итоговая статистика HAProxy](docs/screenshots/36-final-stats.png)


Данные на обеих нодах совпадают:

| id | name | age |
| ---: | --- | ---: |
| 1 | Dmitry | 21 |
| 2 | Nikita | 21 |
| 3 | Alexey | 20 |
| 4 | Ivan | 22 |
| 37 | Maxim | 23 |
| 38 | Sergey | 20 |

Синхронная репликация работает (`streaming`, `sync`), все четыре контейнера запущены. HAProxy направляет подключения к новому лидеру `pg-slave`, а `pg-master` исключён из маршрутизации для записи (HTTP 503).

---

## Ответы на вопросы

**Чем `expose` отличается от `ports`?**

`expose` указывает внутренний порт контейнера, не публикуя его на хосте. Контейнеры в общей сети могут обращаться к слушающим портам друг друга и без `expose`. `ports` пробрасывает порт контейнера на хост. Например, `5435:5432` позволяет обращаться к PostgreSQL через HAProxy с хоста на порту 5435. У нас дополнительно указан адрес `127.0.0.1`.

**Будет ли образ пересобран при обычном перезапуске проекта? Что будет при изменении postgresX.yml или Dockerfile?**

Нет, `docker compose restart` только перезапускает существующие контейнеры. При изменении `postgres0.yml`, `postgres1.yml` или Dockerfile нужно пересобрать образ, потому что конфигурации копируются в него через `COPY`. Затем необходимо пересоздать контейнеры с новым образом. Например, для нашего проекта:

```bash
docker compose build pg-master
docker compose up -d --no-build --force-recreate pg-master pg-slave
```

На работающем учебном кластере эти команды нужно выполнять с учётом текущих ролей: одновременное пересоздание двух узлов может прервать доступ к БД. Настройки из `bootstrap.dcs` применяются при первоначальной инициализации; для уже созданного кластера динамические параметры меняют через `patronictl edit-config`. `haproxy.cfg` подключён как файл с хоста, поэтому для применения его изменений достаточно перезапустить HAProxy, если путь и привязка файла не менялись.

## Вывод

В ходе работы развернули кластер PostgreSQL из двух узлов, настроили Patroni, ZooKeeper и HAProxy. Проверили синхронную репликацию, запрет записи на реплике, автоматическую смену лидера и запись через HAProxy после отключения основного узла. После возвращения отключённого узла все данные автоматически восстановились, а синхронная репликация продолжила работать. Таким образом, оба выбранных итоговых задания выполнены. Стенд учебный: ZooKeeper и HAProxy запущены в одном экземпляре, поэтому отказоустойчивость проверялась именно для узлов PostgreSQL.
