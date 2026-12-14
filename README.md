# Web — учебный сайт

Простой статический HTML/CSS-сайт в папке `site/`.

## Автоматическое развёртывание

Workflow `.github/workflows/deploy.yml` запускается после каждого push в `main`, а также вручную. Он копирует `site/` на сервер `78.17.186.176` в `/var/www/web-site/` через SSH + rsync. Порт 443 и Xray workflow не затрагивает.

### 1. Подготовка сервера (один раз)

Выполните на сервере под пользователем с правами sudo (после проверки существующих конфигураций):

```bash
sudo adduser --disabled-password --gecos "" webdeploy
sudo mkdir -p /var/www/web-site
sudo chown -R webdeploy:webdeploy /var/www/web-site
sudo chmod 755 /var/www/web-site
```

Создайте отдельную пару SSH-ключей для GitHub Actions:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/github_web_deploy -C github-actions-web
```

Публичный ключ из `~/.ssh/github_web_deploy.pub` добавьте в `/home/webdeploy/.ssh/authorized_keys` на сервере, настройте права на каталог и файл (700 и 600 соответственно). **Приватный ключ никому не отправлять и не коммитить.** Желательно ограничить доступ пользователя только развёртыванием.

### 2. Secrets в GitHub

Repository Settings → Secrets and variables → Actions → New repository secret:

- `SSH_PRIVATE_KEY`: полное содержимое приватного ключа `github_web_deploy`.
- `SSH_USER`: `webdeploy` (или другой отдельный пользователь с правом записи в `/var/www/web-site`).
- `SSH_PORT`: порт SSH (обычно `22`).
- `SSH_KNOWN_HOSTS`: проверенная строка known_hosts для сервера **на его реальном SSH-порту**. Получить кандидата можно командой `ssh-keyscan -p 22 -H 78.17.186.176`, но **до добавления секрета проверить отпечаток ключа независимым способом на сервере**, например `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`. При нестандартном порте замените 22.

### 3. Nginx: только HTTP/80

Перед изменениями проверьте `sudo nginx -T`, какие серверные блоки уже слушают `80`, и не перезаписывайте их без оценки последствий. Для отдельного HTTP-сайта можно использовать **конфигурацию, адаптированную к текущим настройкам**:

```nginx
server {
    listen 80;
    server_name 78.17.186.176;

    root /var/www/web-site;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Добавьте блок в подходящее место согласно структуре действующей конфигурации, проверьте `sudo nginx -t`, затем выполните `sudo systemctl reload nginx`. **Не меняйте порт 443 и настройки Xray.** Убедитесь, что firewall разрешает входящий TCP/80.

### 4. Первый запуск

После добавления секретов: GitHub → Actions → Deploy website to VPS → Run workflow (или новый push в main). Откройте http://78.17.186.176/.

Если первый push произошёл до создания секретов, первоначальный запуск может завершиться ошибкой — это ожидаемо. Проверьте Workflow logs и повторно запустите после настройки.

Примечание: `rsync --delete` удаляет на целевом пути файлы, отсутствующие в `site/`. Папка `/var/www/web-site/` должна использоваться **только** для этого сайта.
