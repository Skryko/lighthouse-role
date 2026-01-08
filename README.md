# Ansible Role: Lighthouse

Ansible-роль для установки и настройки **Lighthouse** — web-интерфейса для просмотра и анализа данных в ClickHouse — с публикацией через **Nginx**.

Роль автоматически загружает Lighthouse из GitHub, размещает его в файловой системе и настраивает Nginx для отдачи статического контента.

---

## Требования

- Ansible >= 2.9
- ОС семейства Debian (Ubuntu)
- systemd
- Доступ в интернет для загрузки Lighthouse
- Nginx (устанавливается ролью)

---

## Переменные роли

Все переменные, которые можно переопределять, находятся в `defaults/main.yml`.

### Основные параметры

| Переменная | Значение по умолчанию | Описание |
|-----------|----------------------|----------|
| `lighthouse_dir` | `/var/www/lighthouse` | Каталог размещения Lighthouse |
| `lighthouse_download_url` | `https://github.com/VKCOM/lighthouse/archive/refs/heads/master.zip` | URL архива Lighthouse |
| `lighthouse_zip_path` | `/tmp/lighthouse.zip` | Временный путь для загруженного архива |

### Настройки Nginx

| Переменная | Значение по умолчанию | Описание |
|-----------|----------------------|----------|
| `lighthouse_nginx_site_name` | `lighthouse` | Имя сайта в конфигурации Nginx |
| `lighthouse_nginx_listen_port` | `80` | Порт, на котором Nginx будет слушать |

---

## Что делает роль

- Устанавливает необходимые пакеты (`nginx`, `unzip`, `curl`)
- Загружает архив Lighthouse с GitHub
- Распаковывает Lighthouse в указанный каталог
- Назначает корректные права доступа
- Разворачивает конфигурацию сайта Nginx из шаблона
- Активирует сайт Lighthouse
- Отключает сайт Nginx по умолчанию
- Запускает и добавляет Nginx в автозапуск
- Перезапускает Nginx при изменении конфигурации

---

## Пример использования

```yaml
- hosts: lighthouse
  become: true
  roles:
    - role: lighthouse-role

lighthouse_dir: /opt/lighthouse
lighthouse_nginx_listen_port: 8080

Обработчики (Handlers)
Имя	Описание
restart nginx	Перезапуск сервиса Nginx при изменении конфигурации

Примечания

Роль настраивает только Lighthouse и Nginx

Подключение к ClickHouse выполняется на стороне интерфейса Lighthouse

Роль не изменяет конфигурацию ClickHouse

Лицензия

MIT
