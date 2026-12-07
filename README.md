# Резервное копирование и восстановление Docker-томов (PostgreSQL, pgAdmin, Portainer)

В этом репозитории хранятся полные архивы Docker-томов для переноса и восстановления работы сервисов:
* `postgres_backup_tar.gz` — базы данных, таблицы, роли и записи PostgreSQL.
* `pgadmin_backup_tar.gz` — настройки интерфейса pgAdmin, подключения и история SQL-запросов.
* `portainer_backup_tar.gz` — конфигурация и состояние контейнеров в Portainer.

---

## 1. Как обновить бэкапы (ручной способ)

Выполните следующие команды по очереди в терминале Ubuntu:

1. **Перейдите в папку с бэкапами и обновите репозиторий** (важно, если вы работаете с нескольких компьютеров):
   ```bash
   cd ~/backups
   git pull
   ```

2. **Остановите контейнеры** (чтобы избежать повреждения данных при архивации):
   ```bash
   docker stop postgres-pgadmin postgres-server portainer
   ```

3. **Создайте свежие архивы томов поверх старых:**
   ```bash
   docker run --rm -v postgres-server-master_data:/volume -v ~/backups:/backup ubuntu tar czf /backup/postgres_backup_tar.gz --numeric-owner -C /volume .
   docker run --rm -v portainer_data:/volume -v ~/backups:/backup ubuntu tar czf /backup/portainer_backup_tar.gz --numeric-owner -C /volume .
   docker run --rm -v pgadmin_data:/volume -v ~/backups:/backup ubuntu tar czf /backup/pgadmin_backup_tar.gz --numeric-owner -C /volume .
   ```

4. **Запустите контейнеры обратно:**
   ```bash
   docker start portainer postgres-server postgres-pgadmin
   ```

5. **Отправьте обновленные архивы на GitHub:**
   ```bash
   git add *.tar.gz
   git commit -m "Update backups"
   git push
   ```
   *(При выполнении `git push` укажите логин GitHub и **Personal Access Token** вместо пароля).*
   ## Где получить Personal Access Token (вместо пароля при `git push`)
   GitHub не принимает обычный пароль от аккаунта в терминале — вместо него нужен токен:
   ```bash
   1. На сайте GitHub нажмите на свою **аватарку** (справа вверху) → **Settings**.
   2. В левом меню пролистайте вниз → **Developer settings**.
   3. Перейдите в **Personal access tokens** → **Tokens (classic)**.
   4. Нажмите **Generate new token** → **Generate new token (classic)**.
   5. Введите любое название в **Note**, поставьте галочку **`repo`** и нажмите **Generate token** внизу страницы.
   6. Скопируйте полученный код (`ghp_...`) и вставьте его в терминал, когда Git запросит **Password** (символы при вводе не отображаются).
   ```


---

## 2. Быстрое обновление одной командой (через скрипт)

Чтобы автоматизировать процесс, один раз создайте скрипт `backup.sh` в папке `~/backups`:

1. **Создайте скрипт и сделайте его исполняемым:**
   ```bash
   cat << 'EOF' > ~/backups/backup.sh
   #!/bin/bash
   cd ~/backups
   git pull
   docker stop postgres-pgadmin postgres-server portainer
   docker run --rm -v postgres-server-master_data:/volume -v ~/backups:/backup ubuntu tar czf /backup/postgres_backup_tar.gz --numeric-owner -C /volume .
   docker run --rm -v portainer_data:/volume -v ~/backups:/backup ubuntu tar czf /backup/portainer_backup_tar.gz --numeric-owner -C /volume .
   docker run --rm -v pgadmin_data:/volume -v ~/backups:/backup ubuntu tar czf /backup/pgadmin_backup_tar.gz --numeric-owner -C /volume .
   docker start portainer postgres-server postgres-pgadmin
   git add *.tar.gz
   git commit -m "Backup \$(date +%F_%H-%M)"
   git push
   EOF
   chmod +x ~/backups/backup.sh
   ```

2. **Запуск резервного копирования в будущем:**
   ```bash
   ~/backups/backup.sh
   ```

---

# Как развернуть бэкапы на другом компьютере (дома)

1. **Скачайте репозиторий с бэкапами и настройте Git:**
   ```bash
   cd ~
   git clone https://github.com/Kedrovaya-shishka/backups
   cd ~/backups
   git config user.name "Kedrovaya-shishka"
   git config user.email "ваша_почта@example.com"
   ```
   *(Если репозиторий уже скачан ранее, просто перейдите в `~/backups` и выполните `git pull`).*

2. **Остановите контейнеры** (если они уже запущены на этом компьютере):
   ```bash
   docker stop postgres-pgadmin postgres-server portainer
   ```

3. **Создайте Docker-тома** (если их ещё нет):
   ```bash
   docker volume create postgres-server-master_data
   docker volume create portainer_data
   docker volume create pgadmin_data
   ```

4. **Распакуйте архивы внутрь томов:**
   ```bash
   docker run --rm -v postgres-server-master_data:/volume -v ~/backups:/backup ubuntu tar xzf /backup/postgres_backup_tar.gz --numeric-owner -C /volume
   docker run --rm -v portainer_data:/volume -v ~/backups:/backup ubuntu tar xzf /backup/portainer_backup_tar.gz --numeric-owner -C /volume
   docker run --rm -v pgadmin_data:/volume -v ~/backups:/backup ubuntu tar xzf /backup/pgadmin_backup_tar.gz --numeric-owner -C /volume
   ```

5. **Запустите контейнеры** — они автоматически подхватят все восстановленные базы, таблицы и настройки:
   ```bash
   docker start portainer postgres-server postgres-pgadmin
   ```

---

## Безопасность
Архивы содержат конфиденциальные данные, пароли и ключи доступа. Рекомендуется держать репозиторий в статусе **Private** (приватный).

## Презентация с нуля для настройки
```bash
[postgres_pgadmin_windows_guide .pdf](https://github.com/user-attachments/files/35981115/postgres_pgadmin_windows_guide.1.pdf)
```
