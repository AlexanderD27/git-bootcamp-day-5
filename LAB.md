# LAB — день 5

# Содержание

- [Базовая задача — `01-history-detective`](#базовая-задача--01-history-detective)
  - [Часть 1 — pickaxe и blame](#часть-1--pickaxe-и-blame)
  - [Часть 2 — reset --hard и reflog](#часть-2--reset---hard-и-reflog)
  - [Часть 3 — revert](#часть-3--revert)
- [⭐1 — удалённая ветка](#1--удалённая-ветка)

## Базовая задача — `01-history-detective`

### Часть 1 — pickaxe и blame

**Коммит с паролем БД (`wp_s3cr3t`):**

- Хеш: `ddaed7a`
- Что изменилось (1–2 предложения): 
    - В коммите `ddaed7a feat(wordpress): add WordPress download and configuration`, зафиксированны изменения в файлах ./site.yml (Download WordPress, Deploy wp-config.php), в файл шаблона конфигурации WP, были добавлены переменные подключения WP к бд ./templates/wp-config.php.j2 и в файле переменных ./vars/main.yml, и была добавлена переменая с паролем к бд (+db_password: "wp_s3cr3t"), плюс переменная для скачивания поcледней версии WP (+wordpress_download_url: "https://wordpress.org/latest.tar.gz").
```bash
# git log -S 'wp_s3cr3t' --oneline
# git show ddaed7a
```

**Строка `client_max_body_size` (blame):**

- Автор из `git blame`: `Git Bootcamp Starter`
- Хеш коммита: `Git Bootcamp Starter`
- Кратко, что сделал этот коммит: В коммите `c93c531 fix(nginx): update nginx template defaults and keepalive_timeout` в файле шаблона конфигурации nginx ./templates/nginx.conf.j2, параметры `client_max_body_size` и `keepalive_timeout` были переключены с переменных на фиксированные значения. 

```bash
# git blame -L '/client_max_body_size*/,+3' templates/nginx.conf.j2
c93c5315 (Git Bootcamp Starter 2026-05-28 08:49:38 +0200 5)     client_max_body_size 64m;
c93c5315 (Git Bootcamp Starter 2026-05-28 08:49:38 +0200 6)     keepalive_timeout 65;
3324c769 (Git Bootcamp Starter 2026-05-28 08:49:38 +0200 7)

```

### Часть 2 — reset --hard и reflog

- Хеш HEAD **до** `reset --hard HEAD~2`: `8bf4ed7`
- Хеш из `reflog`, на который откатывались при восстановлении: `8bf4ed7`
- Полная команда восстановления: `git reset --hard 8bf4ed7`

```bash
# git reflog | head -10
8bf4ed7 HEAD@{0}: reset: moving to 8bf4ed7
ddaed7a HEAD@{1}: reset: moving to HEAD~2
8bf4ed7 HEAD@{2}: clone: from D:/Docs/Training/Git/slurm/slurm-git/Day5/hometasks/day5/starter/wordpress-deploy.bundle
```

### Часть 3 — revert

- Хеш отменённого коммита (`fix(nginx): update nginx template defaults and keepalive_timeout`): `c93c531`
- Заголовок revert-коммита (как в `git log --oneline -1` после revert): `Revert "fix(nginx): update nginx template defaults and keepalive_timeout"`
- Хеш security-коммита после ротации пароля: `983c9c0`
- Первая строка body этого security-коммита: `Database password has been rotated.`
- Как теперь выглядит строка в `vars/main.yml` вместо открытого пароля: `# db_password: ""`

**Revert vs reset --hard (2–3 предложения, своими словами):**

```text
Revert безопасен т.к. не изменяет цепочку историю, создает новый коммит и возврат изменения, все участники видят, что было, не повлияет на push, сделанный перед revert. Reset --hard необратимо удаляет незакоммиченные изменения. Потребует push --force, что сломает историю у всех кто уже получил коммит. 
 - Revert для публичных веток;
 - Reset --hard для приватной ветки и очистки истории.
```
---

## ⭐1 — удалённая ветка

Из `git reflog` использовали `a8fbf18 HEAD@{1}: commit: feat(vars): move db_password to vault variable`, Т.К. строка `checkout: moving from feat/security-hardening to main` содержит хеш кончика ветки в момент ухода с неё.

![Удаление ветки локально и проверка списком веток](screenshots/star-1-branch-D-branch-a.png)

```bash
git branch feat/security-hardening a8fbf18
```

![Ветка восстановлена и проверка списком веток](screenshots/star-1-reflog-branch-log.png)


```bash
# git reflog | grep security-hardening
93febcb HEAD@{0}: checkout: moving from feat/security-hardening to main
93febcb HEAD@{2}: checkout: moving from main to feat/security-hardening
```

