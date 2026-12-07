# Резервное копирование Docker-томов (PostgreSQL, pgAdmin, Portainer)

В этом репозитории хранятся полные архивы Docker-томов для восстановления работы сервисов:
* `postgres_backup_tar.gz` — базы данных, таблицы, роли и записи PostgreSQL.
* `pgadmin_backup_tar.gz` — настройки интерфейса pgAdmin, подключения и история SQL-запросов.
* `portainer_backup_tar.gz` — конфигурация и состояние контейнеров в Portainer.

---

## Как обновить бэкапы (ручной способ)

Выполните следующие команды по очереди в терминале Ubuntu:

1. **Перейдите в папку с бэкапами и остановите контейнеры** (чтобы избежать повреждения данных при архивации):
   ```bash
   cd ~/backups
   docker stop postgres-pgadmin postgres-server portainer
   ```

2. **Создайте свежие архивы томов поверх старых:**
   ```bash
   docker run --rm -v postgres-server-master_data:/volume -v ~/backups:/backup ubuntu tar czf /backup/postgres_backup_tar.gz --numeric-owner -C /volume .
   docker run --rm -v portainer_data:/volume -v ~/backups:/backup ubuntu tar czf /backup/portainer_backup_tar.gz --numeric-owner -C /volume .
   docker run --rm -v pgadmin_data:/volume -v ~/backups:/backup ubuntu tar czf /backup/pgadmin_backup_tar.gz --numeric-owner -C /volume .
   ```

3. **Запустите контейнеры обратно:**
   ```bash
   docker start portainer postgres-server postgres-pgadmin
   ```

4. **Отправьте обновленные архивы на GitHub:**
   ```bash
   git add *.tar.gz
   git commit -m "Update backups"
   git push
   ```
   *(При выполнении `git push` укажите логин GitHub и **Personal Access Token** вместо пароля).*

---

## Быстрое обновление одной командой (через скрипт)

Чтобы автоматизировать процесс, можно один раз создать скрипт `backup.sh` в папке `~/backups`:

1. **Создайте скрипт и сделайте его исполняемым:**
   ```bash
   cat << 'EOF' > ~/backups/backup.sh
   #!/bin/bash
   cd ~/backups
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

## Безопасность
Архивы содержат конфиденциальные данные, пароли и ключи доступа. Рекомендуется держать репозиторий в статусе **Private** (приватный).
