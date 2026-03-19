# My Cloud — облачное хранилище

Проект развернут на сервере и доступен по ссылке: [http://194.67.102.221:3000](http://194.67.102.221:3000)

---

## Часть 1. Запуск проекта на локальном компьютере

### 1. Подготовка рабочей директории

Откройте терминал в папке, куда будет помещен проект. Выполните клонирование репозитория:

```bash
git clone https://github.com/VoropaevPavel/MyCloud.git
```

Перейдите в папку проекта и откройте её в редакторе кода. Далее все команды выполняются из терминала внутри редактора.

### 2. Настройка серверной части (backend)

Переместитесь в директорию `backend`:

```bash
cd backend
```

Создайте виртуальное окружение:

```bash
python -m venv venv
```

Активируйте его:

- Для Windows:
  ```bash
  venv/Scripts/activate
  ```
- Для Linux/macOS:
  ```bash
  source venv/bin/activate
  ```

Установите необходимые пакеты:

```bash
pip install -r requirements.txt
```

Создайте файл `.env` по образцу `env.template` и заполните его своими данными.

Создайте базу данных PostgreSQL, соответствующую параметрам из `.env`. Пример команды:

```bash
createdb -U <имя_пользователя> <имя_базы_данных>
```

Система запросит пароль — введите тот, который указан в `.env`.

Примените миграции:

```bash
python manage.py migrate
```

Создайте суперпользователя для доступа в админку:

```bash
python manage.py create_superuser
```

Запустите сервер разработки:

- Если `DEBUG = True`:
  ```bash
  python manage.py runserver
  ```
- Если `DEBUG = False`:
  ```bash
  python manage.py runserver --insecure
  ```

### 3. Настройка клиентской части (frontend)

Откройте новый терминал и перейдите в папку `frontend`:

```bash
cd frontend
```

Создайте файл `.env` и укажите базовый URL для API:

```
VITE_BASE_URL=http://localhost:8000/api
```

Установите зависимости:

```bash
npm i
```

Запустите фронтенд-приложение:

```bash
npm run dev
```

### 4. Проверка работоспособности

- Откройте браузер и перейдите по адресу: `http://localhost:3000` — здесь будет доступен интерфейс хранилища.
- Административная панель Django доступна по адресу: `http://localhost:8000/admin/`

---

## Часть 2. Развертывание проекта на удаленном сервере

### 1. Генерация SSH-ключа и создание сервера

Установите программу [PuTTY](https://www.putty.org/) для генерации ключей.

Запустите `PuTTYgen`, сгенерируйте пару ключей и скопируйте открытый ключ.

Зайдите в личный кабинет на [reg.ru](https://cloud.reg.ru) и создайте сервер:

- Образ: `Ubuntu 22.04 LTS`
- vCPU и тип диска: `Стандартный`
- Тариф: `Std C1-M1-D10`
- Регион: `Москва`

При создании добавьте публичный SSH-ключ, укажите имя сервера и нажмите «Заказать».

### 2. Первичный вход на сервер

В терминале выполните подключение:

```bash
ssh root@<IP-адрес сервера>
```

Пароль для входа будет отправлен на электронную почту.

### 3. Создание пользователя

Создайте нового пользователя (например, `myclouduser`):

```bash
adduser <имя_пользователя>
```

Добавьте его в группу `sudo`:

```bash
usermod <имя_пользователя> -aG sudo
```

Выйдите из сессии:

```bash
logout
```

Подключитесь заново, но уже под созданным пользователем:

```bash
ssh <имя_пользователя>@<IP-адрес сервера>
```

### 4. Установка необходимого ПО

Обновите списки пакетов:

```bash
sudo apt update
```

Установите пакеты:

```bash
sudo apt install python3-venv python3-pip postgresql nginx
```

### 5. Настройка базы данных

Войдите в консоль PostgreSQL от имени пользователя `postgres`:

```bash
sudo -u postgres psql
```

Установите пароль для пользователя `postgres`:

```sql
ALTER USER postgres WITH PASSWORD 'postgres';
```

Создайте базу данных:

```sql
CREATE DATABASE mycloud;
```

Выйдите из консоли:

```sql
\q
```

### 6. Развертывание бэкенда

Убедитесь, что `git` установлен:

```bash
git --version
```

Клонируйте репозиторий:

```bash
git clone https://github.com/VoropaevPavel/MyCloud.git
```

Перейдите в папку `backend`:

```bash
cd /home/<имя_пользователя>/MyCloud/backend
```

Создайте виртуальное окружение:

```bash
python3 -m venv venv
```

Активируйте его:

```bash
source venv/bin/activate
```

Установите зависимости:

```bash
pip install -r requirements.txt
```

Создайте файл `.env` с помощью редактора `nano`:

```bash
nano .env
```

Заполните его по шаблону `env.template`.

Примените миграции:

```bash
python manage.py migrate
```

Создайте суперпользователя:

```bash
python manage.py create_superuser
```

Соберите статические файлы:

```bash
python manage.py collectstatic
```

Запустите сервер для проверки:

```bash
python manage.py runserver 0.0.0.0:8000
```

### 7. Настройка Gunicorn

Проверьте работу Gunicorn:

```bash
gunicorn mycloud.wsgi -b 0.0.0.0:8000
```

Создайте файл сокета:

```bash
sudo nano /etc/systemd/system/gunicorn.socket
```

Содержимое файла:

```
[Unit]
Description=gunicorn socket

[Socket]
ListenStream=/run/gunicorn.sock

[Install]
WantedBy=sockets.target
```

Создайте сервисный файл:

```bash
sudo nano /etc/systemd/system/gunicorn.service
```

Содержимое:

```
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target

[Service]
User=<имя_пользователя>
Group=www-data
WorkingDirectory=/home/<имя_пользователя>/MyCloud/backend
ExecStart=/home/<имя_пользователя>/MyCloud/backend/venv/bin/gunicorn \
         --access-logfile - \
         --workers 3 \
         --bind unix:/run/gunicorn.sock \
         mycloud.wsgi:application

[Install]
WantedBy=multi-user.target
```

Запустите сокет:

```bash
sudo systemctl start gunicorn.socket
sudo systemctl enable gunicorn.socket
```

Проверьте его статус:

```bash
sudo systemctl status gunicorn.socket
```

Убедитесь, что файл сокета создан:

```bash
file /run/gunicorn.sock
```

Проверьте статус Gunicorn:

```bash
sudo systemctl status gunicorn
```

### 8. Настройка Nginx

Создайте конфигурационный файл:

```bash
sudo nano /etc/nginx/sites-available/mycloud
```

Пример содержимого:

```
server {
    listen 80;
    server_name <IP-адрес или домен>;

    location = /favicon.ico {
        access_log off;
        log_not_found off;
    }

    location /static/ {
        root /home/<имя_пользователя>/MyCloud/backend;
    }

    location / {
        include proxy_params;
        proxy_pass http://unix:/run/gunicorn.sock;
    }
}
```

Создайте символическую ссылку:

```bash
sudo ln -s /etc/nginx/sites-available/mycloud /etc/nginx/sites-enabled
```

Добавьте пользователя `www-data` в группу текущего пользователя:

```bash
sudo usermod -a -G ${USER} www-data
```

Проверьте синтаксис конфигурации:

```bash
sudo nginx -t
```

Перезапустите Nginx:

```bash
sudo systemctl restart nginx
```

Проверьте статус:

```bash
sudo systemctl status nginx
```

Разрешите трафик через firewall:

```bash
sudo ufw allow 'Nginx Full'
```

### 9. Установка Node.js и настройка фронтенда

Установите `nvm` (менеджер версий Node):

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
```

Добавьте переменные окружения в `~/.bashrc` или выполните вручную:

```
      export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
      [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

Проверьте версию `nvm`:

```bash
nvm -v
```

Установите нужную версию Node.js:

```bash
nvm install <номер_версии>
```

Проверьте:

```bash
node -v
npm -v
```

Перейдите в папку `frontend`:

```bash
cd /home/<имя_пользователя>/MyCloud/frontend
```

Создайте файл `.env`:

```bash
nano .env
```

Укажите базовый URL:

```
VITE_BASE_URL=http://<IP-адрес сервера>/api
```

Установите зависимости:

```bash
npm i
```

Создайте скрипт запуска `start.sh`:

```bash
nano start.sh
```

Содержимое:

```bash
#!/bin/bash
. /home/<имя_пользователя>/.nvm/nvm.sh
npm run dev
```

Сделайте файл исполняемым:

```bash
chmod +x /home/<имя_пользователя>/MyCloud/frontend/start.sh
```

Создайте сервис для фронтенда:

```bash
sudo nano /etc/systemd/system/frontend.service
```

Содержимое:

```
[Unit]
Description=frontend service
After=network.target

[Service]
User=<имя_пользователя>
Group=www-data
WorkingDirectory=/home/<имя_пользователя>/MyCloud/frontend
ExecStart=/home/<имя_пользователя>/MyCloud/frontend/start.sh

[Install]
WantedBy=multi-user.target
```

Запустите сервис:

```bash
sudo systemctl start frontend
sudo systemctl enable frontend
```

Проверьте статус:

```bash
sudo systemctl status frontend
```

### 10. Финальная проверка

- Откройте браузер и перейдите по адресу: `http://<IP-адрес сервера>:3000` — должен загрузиться интерфейс облачного хранилища.
- Административная панель доступна по адресу: `http://<IP-адрес сервера>/admin/`

---
