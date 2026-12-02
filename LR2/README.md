# ЛР 2. Ansible + Caddy

Выполнили: Лукошников Дмитрий, Остапишин Никита.

## Цель работы

Установить Ansible и веб-сервер Caddy, освоить ad-hoc команды, плейбуки, роли и шаблоны Jinja2. Автоматизировать настройку HTTPS, логирования и развёртывание собственной веб-страницы (вариант 2а).

## Подготовка и запуск

Работа выполнялась локально в Ubuntu 24.04.1 LTS (WSL 2 на Windows), systemd включён. Использовались Python 3.12.3, Ansible Core 2.16.3 и Caddy 2.11.9. Вместо установки Ansible через pip использовали apt.

В терминале Ubuntu, из корня репозитория:

```bash
sudo apt update
sudo apt install ansible -y
cd lab2
ansible --version
```

![Версия Ansible](docs/screenshots/01-ansible-version.png)

Запуск готовых плейбуков:

```bash
ansible-playbook file_operations.yml --syntax-check
ansible-playbook file_operations.yml -v --diff
ansible-playbook caddy_deploy.yml --syntax-check
ansible-playbook caddy_deploy.yml --ask-become-pass
sudo caddy trust
```

| Что | Адрес / путь |
| --- | --- |
| Управляемый хост | `localhost` |
| Caddy HTTP (перенаправление) | http://localhost |
| Caddy HTTPS | https://localhost |
| Конфигурация Caddy | `/etc/caddy/Caddyfile` |
| Страница сайта | `/var/www/lab02/index.html` |
| Журнал запросов | `/var/log/caddy/access.log` |

Примечание: на скриншотах рабочая папка называется `lab02`, а в репозитории — `lab2`. В репозитории сохранена итоговая версия роли, которая сразу разворачивает собственную страницу с HTTPS и заголовками. Ниже показан ход работы по этапам, включая промежуточную конфигурацию.

---

## Часть 1. Установка и настройка Ansible

Файлы: [`ansible.cfg`](ansible.cfg), [`inventory/hosts`](inventory/hosts).

В конфигурации указали путь к inventory. В inventory создали группу `my_servers` с одним хостом `local_server`, который соответствует localhost. Позже добавили `nocows = True` для компактного вывода.

```bash
ls -R
cat ansible.cfg
cat inventory/hosts
```

![Конфигурация и inventory](docs/screenshots/02-ansible-config.png)

Проверили подключение модулем `ping`. Параметр `-c local` позволяет выполнять команды без SSH.

```bash
ansible my_servers -m ping -c local
```

![Проверка подключения](docs/screenshots/03-ping.png)

Создали и удалили файл с помощью ad-hoc команд:

```bash
ansible my_servers -c local -m shell -a 'echo test_file_content > $HOME/test.txt'
cat ~/test.txt
ansible my_servers -c local -m file -a 'path=$HOME/test.txt state=absent'
cat ~/test.txt
```

![Ad-hoc команды](docs/screenshots/04-adhoc-file.png)

Файл содержал `test_file_content`. После удаления команда `cat` вернула `No such file or directory`, что подтверждает удаление.

---

## Задание 1. Плейбук для работы с файлом

Файл: [`file_operations.yml`](file_operations.yml).

Перенесли ad-hoc команды в плейбук и добавили изменение содержимого перед удалением. Модуль `copy` создаёт файл и заменяет текст, `command` читает его, `file` со `state: absent` удаляет файл.

![Код плейбука](docs/screenshots/05-file-playbook.png)

```bash
ansible-playbook file_operations.yml --syntax-check
ansible-playbook file_operations.yml -v --diff
cat ~/test.txt
```

![Выполнение плейбука — создание и чтение](docs/screenshots/06-1-file-run.png)

![Выполнение плейбука — изменение и удаление](docs/screenshots/06-2-file-run.png)

В результате содержимое изменилось с `test_file_content` на `new_test_file_content`, после чего файл был удалён. Итог: `ok=5`, `changed=3`, `failed=0`.

---

## Часть 2. Установка Caddy

Для установки веб-сервера создали роль Ansible (эту команду выполняли при первоначальном создании проекта):

```bash
mkdir -p roles
cd roles
ansible-galaxy init caddy_deploy
cd ..
ls -R roles
```

![Структура роли](docs/screenshots/07-role-tree.png)

В [`roles/caddy_deploy/tasks/main.yml`](roles/caddy_deploy/tasks/main.yml) описали установку зависимостей, добавление ключа и репозиториев Caddy, установку пакета. В [`caddy_deploy.yml`](caddy_deploy.yml) указали группу `my_servers`, локальное подключение и `become: yes` для выполнения задач с правами администратора.

![Задачи установки](docs/screenshots/08-install-tasks.png)

![Основной плейбук](docs/screenshots/09-caddy-playbook.png)

```bash
ansible-playbook caddy_deploy.yml --syntax-check
ansible-playbook caddy_deploy.yml --ask-become-pass
```

![Установка Caddy](docs/screenshots/10-caddy-install.png)

Проверили состояние сервиса и доступность стандартной страницы (на этом этапе HTTPS ещё не настроен):

```bash
caddy version
systemctl status caddy --no-pager
curl --noproxy '*' -I http://localhost
```

![Проверка сервиса](docs/screenshots/11-caddy-status.png)

![Стандартная страница Caddy](docs/screenshots/12-default-page.png)

Сервис работает (`active (running)`), HTTP вернул `200 OK`. При включённом прокси первоначально получили 503, поэтому для локальных запросов использовали `--noproxy '*'` или исключения прокси:

```bash
export no_proxy="${no_proxy:+$no_proxy,}localhost,127.0.0.1,::1"
export NO_PROXY="$no_proxy"
```

---

## Часть 3. Настройка Caddyfile, HTTPS и логирования

Файлы: [`templates/Caddyfile.j2`](roles/caddy_deploy/templates/Caddyfile.j2), [`vars/main.yml`](roles/caddy_deploy/vars/main.yml) в роли `caddy_deploy`.

Использовали шаблон Jinja2 и переменные `domain_name`, `log.file`, `log.level`. Поскольку публичная ВМ не выдавалась, вместо DuckDNS выбрали `localhost` и директиву `tls internal`. Сертификат выдаётся локальным центром сертификации Caddy. Логи пишутся в JSON с уровнем `INFO`.

![Шаблон и переменные](docs/screenshots/13-template-vars.png)

В роль добавили создание директории журнала и файла `access.log`, генерацию `/etc/caddy/Caddyfile` из шаблона, проверку конфигурации и перезагрузку сервиса.

При первом применении конфигурации возникла ошибка `permission denied`: проверка от root создала файл журнала с владельцем root. Исправили это задачей, назначающей владельца `caddy:caddy` и права `0640`, и проверкой конфигурации от пользователя `caddy` через `runuser`.

![Настройка задач](docs/screenshots/14-config-tasks.png)

```bash
ansible-playbook caddy_deploy.yml --syntax-check
ansible-playbook caddy_deploy.yml --ask-become-pass
```

![Применение конфигурации](docs/screenshots/15-config-run.png)

Плейбук выполнился успешно (`ok=11`, `failed=0`). Добавили корневой сертификат Caddy в доверенное хранилище Ubuntu и проверили соединение:

```bash
sudo caddy trust
cat /etc/caddy/Caddyfile
curl --noproxy '*' -I http://localhost
curl --noproxy '*' -I https://localhost
```

![Проверка HTTPS](docs/screenshots/16-https.png)

HTTP автоматически перенаправляет на HTTPS (`308 Permanent Redirect`), HTTPS возвращает `HTTP/2 200` без отключения проверки сертификата.

```bash
sudo ls -la /var/log/caddy
curl --noproxy '*' -I https://localhost
sudo tail -n 3 /var/log/caddy/access.log
```

![Логирование запросов](docs/screenshots/17-access-log.png)

В журнале появились JSON-записи об обработанных запросах: метод, адрес, протокол, статус ответа и заголовки.

---

## Задание 2а. Расширение функциональности Caddy

Создали собственную страницу [`index.html`](roles/caddy_deploy/files/index.html) с текстом Hello World и информацией о лабораторной работе.

![Код HTML-страницы](docs/screenshots/18-html.png)

В шаблоне изменили корневую директорию сайта на `/var/www/lab02` и добавили блок `header`:

| Заголовок | Назначение |
| --- | --- |
| `X-Lab-Name: Ansible-Caddy` | Собственный заголовок лабораторной |
| `X-Content-Type-Options: nosniff` | Запрет самостоятельного определения типа содержимого браузером |
| `X-Frame-Options: DENY` | Запрет встраивания страницы во фрейм |

![Расширенный шаблон](docs/screenshots/19-headers-template.png)

Добавили задачи `Create website directory` и `Deploy custom HTML page` перед генерацией конфигурации. Ansible создаёт директорию, копирует страницу и применяет новый Caddyfile.

![Задачи развёртывания сайта](docs/screenshots/20-deploy-tasks.png)

```bash
ansible-playbook caddy_deploy.yml --syntax-check
ansible-playbook caddy_deploy.yml --ask-become-pass
```

![Запуск итогового плейбука](docs/screenshots/21-deploy-run.png)

Проверили наличие страницы и HTTP-заголовки:

```bash
ls -l /var/www/lab02/
cat /etc/caddy/Caddyfile
curl --noproxy '*' -I https://localhost
```

![Проверка заголовков](docs/screenshots/22-headers.png)

Ответ сервера — `HTTP/2 200`, присутствуют все три добавленных заголовка.

### Проверка сайта в Windows

Для открытия HTTPS в Chrome добавили публичный корневой сертификат собственного Caddy в хранилище текущего пользователя Windows. В Ubuntu скопировали только `root.crt` (не закрытый ключ). Пример для нашей машины:

```bash
sudo cp /var/lib/caddy/.local/share/caddy/pki/authorities/local/root.crt /mnt/c/Users/Dmitriy/Downloads/caddy-root.crt
```

В PowerShell (путь Downloads можно изменить под свою систему):

```powershell
certutil -user -addstore Root "$env:USERPROFILE\Downloads\caddy-root.crt"
curl.exe --noproxy "*" --ssl-revoke-best-effort -I https://localhost
```

Параметр `--ssl-revoke-best-effort` понадобился в Windows из-за ошибки Schannel `CRYPT_E_NO_REVOCATION_CHECK` для локального сертификата. Он не отключает проверку имени и цепочки сертификатов, но позволяет продолжить при недоступности сведений об отзыве. Использовали его только для тестирования локального сервера.

![Собственная страница Caddy](docs/screenshots/23-hello-world.png)

![Сведения о TLS-сертификате](docs/screenshots/24-certificate.png)

![Проверка HTTPS и заголовков в Windows](docs/screenshots/25-windows-https.png)

После установки сертификата Chrome открыл страницу без предупреждения. Windows curl вернул `200 OK` и все дополнительные заголовки. После защиты локальный корневой сертификат можно удалить из доверенного хранилища Windows по его точному отпечатку. Сертификаты и закрытые ключи в репозиторий не добавлялись.

---

## Итоговая структура

![Структура проекта на этапе выполнения](docs/screenshots/26-project-tree.png)

В репозитории исходные файлы дополнены `README.md`, `.gitignore` и папкой `docs/screenshots` со скриншотами хода работы.

## Вывод

В ходе лабораторной работы установили Ansible и Caddy, настроили inventory, выполнили ad-hoc команды и создали плейбук для работы с файлом. С помощью роли, переменных и шаблона Jinja2 автоматизировали установку и настройку веб-сервера, включили локальный HTTPS и логирование. В рамках задания 2а развернули собственную HTML-страницу и добавили HTTP-заголовки. Проверка показала, что плейбуки выполняются без ошибок, сайт доступен по HTTPS, заголовки присутствуют, запросы записываются в журнал.
