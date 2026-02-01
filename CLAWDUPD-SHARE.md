# /clawdupd — Обновить OpenClaw (сохранить память и скиллы, подтянуть скиллы из репо друга)

Универсальная инструкция: без конкретных путей. Все пути нужно **найти или настроить у себя** (см. раздел «Что настроить один раз»).

---

## Для кого это

Ты хочешь обновлять **OpenClaw** (или Clawdbot), при этом:
- **сохранять** свою конфигурацию, память и скиллы;
- **брать обновления и скиллы** из репо друга (форк/репо с его скиллами).

Сначала настраиваешь один раз пути и репо, потом можно повторять обновление по этой инструкции.

---

## Что настроить один раз (пути и репо)

Перед первым запуском нужно **у себя** определить или задать:

| Что | Где взять / что сделать |
|-----|-------------------------|
| **Корень клона OpenClaw (source)** | Если ставишь из исходников: путь к git-репозиторию clawdbot/openclaw. Например `~/clawdbot` или `$HOME/repos/clawdbot`. Задать в `CLAWDBOT_SOURCE_ROOT` или запомнить. |
| **Репо друга со скиллами** | URL репозитория друга (например `https://github.com/<друг>/openclaw.git`). Нужен для подтягивания скиллов и, при желании, его фиксов. |
| **Ветка в репо друга** | Обычно `main` или уточни у друга. Для `migration.md` и мержа — эта же ветка. |
| **Локальная папка «фиксы/скиллы»** | Если не используешь git-репо друга, а копируешь файлы вручную: папка, где лежат скиллы (и при необходимости патчи). Задать в `CLAWDBOT_FIXES_DIR` или использовать `~/.clawdbot/fixes`. |
| **Домашняя папка (WSL)** | Все `~` в командах — это домашняя папка **в WSL** (Linux). У себя узнай: `wsl -e bash -c 'echo $HOME'`. |
| **Имя сервиса шлюза** | Обычно `clawdbot-gateway` или `clawdbot-gateway-<профиль>`. Узнай: `systemctl --user list-units | grep clawdbot`. |

Переменные окружения (задать в WSL или в своём скрипте):

- `CLAWDBOT_SOURCE_ROOT` — путь к своему git-клону (только для установки из исходников).
- `CLAWDBOT_FIXES_DIR` — локальная папка с патчами/скиллами, если не используешь репо друга.
- `CLAWDBOT_EVGYUR_REMOTE` — URL репо друга со скиллами (например `https://github.com/<друг>/openclaw.git`).
- `CLAWDBOT_EVGYUR_BRANCH` — ветка в репо друга (например `main`).

Если репо друга не используешь — обновление будет только из официального upstream + doctor + перезапуск шлюза; скиллы из репо друга подтягиваться не будут.

---

## Что делает команда /clawdupd (кратко)

1. Определяет тип установки: **глобальная** (npm/pnpm) или **из исходников** (git).
2. Изучает новую версию upstream (логи, теги, релизы) и заносит в план.
3. Обновляет код: глобально — `npm i -g openclaw@latest` (или clawdbot), из исходников — `git pull` в корне клона, затем сборка.
4. При настроенном репо друга: подтягивает его ветку, мержит или черри-пикает, **обязательно читает и выполняет migration.md** из репо друга (если есть).
5. При локальной папке фиксов: применяет патчи, копирует скиллы в `~/.openclaw/skills/` (или `~/.clawdbot/skills/`) / в `<workspace>/skills/`, мержит конфиг (не перезаписывая весь файл).
6. Сборка (только для source): `pnpm install && pnpm ui:build && pnpm build && npm i -g .` (нужен Node ≥22).
7. Запускает `openclaw doctor` (или `clawdbot doctor`); если doctor предлагает — затем `openclaw doctor --fix`.
8. Перезапускает шлюз: `systemctl --user restart clawdbot-gateway` (или твой вариант имени юнитa).
9. По желанию — проверка `openclaw health`.

**Сохраняем всегда (не трогаем и не удаляем):**

- Конфиг и учётные данные: `~/.clawdbot/clawdbot.json`, `~/.openclaw/openclaw.json`, `~/.clawdbot/credentials/`
- Память: `~/clawd/memory/**`, `~/clawd/MEMORY.md`, `~/.clawdbot/memory/*.sqlite` (или путь из `agents.defaults.workspace`)
- Скиллы: `~/.clawdbot/skills/`, `~/.openclaw/skills/`, `<workspace>/skills/` (например `~/clawd/skills/`)

---

## План перед выполнением (обязательно)

Не запускать обновление и git/npm-команды, пока нет **краткого плана** и ты его не одобрил.

В плане должно быть:

- Цель и ограничения (тип установки, WSL, Node ≥22, чистый worktree для source).
- **Изучение новой версии:** кратко — что изменилось в upstream (коммиты, релизы, память/скиллы/конфиг), и как это может пересечься с репо друга.
- Порядок: что сохраняем, что обновляем, в каком порядке.
- Нумерованные шаги: определить тип установки → изучить новую версию → обновить (global или source) → применить репо друга / локальные фиксы и **выполнить migration.md из репо друга** → при source: собрать и `npm i -g .` → `openclaw doctor` [→ `openclaw doctor --fix` при необходимости] → перезапуск шлюза → по желанию `openclaw health`.
- Откат: для source — откатиться на конкретный коммит; для global — `npm i -g openclaw@<версия>` или `clawdbot@<версия>`.
- Допущения (например: «репо друга доступен», «используется только локальная папка»).

Только после одобрения плана — выполнять команды.

---

## Реализация (после одобрения плана)

### 1. Определить тип установки

- **Глобально:** `which openclaw` или `which clawdbot`, `openclaw --version` / `clawdbot --version`, при необходимости `npm list -g openclaw` / `npm list -g clawdbot`.
- **Из исходников:** проверь, что задан или найден путь к git-корню (например `CLAWDBOT_SOURCE_ROOT` или `$HOME/clawdbot`). Для сборки нужны Node ≥22.12.0 и `pnpm` в PATH (в WSL лучше логин-шелл или `source ~/.nvm/nvm.sh; nvm use 22`).

### 2. Обновить код

**Перед pull/npm — изучить новую версию:**

- Source: после `git fetch origin` — `git log origin/main -n 30`, теги, изменения в путях memory/skills/config.
- Global: `npm view openclaw` / `npm view clawdbot`, GitHub Releases; зафиксировать возможные breaking changes.

**Глобальная установка:**

```bash
# в WSL, при необходимости: source ~/.nvm/nvm.sh; nvm use 22
npm i -g openclaw@latest
# или: pnpm add -g openclaw@latest
```

**Установка из исходников:**

Нужен **путь к своему клону** (найти через `CLAWDBOT_SOURCE_ROOT` или `$HOME/clawdbot`).

```bash
# в WSL, логин-шелл или: source ~/.nvm/nvm.sh; nvm use 22
cd "<путь к твоему клону>"   # например ${CLAWDBOT_SOURCE_ROOT:-$HOME/clawdbot}
git fetch origin
# изучить: git log origin/main -n 30, теги
git pull origin main          # или merge upstream/main, если origin = репо друга
pnpm install && pnpm ui:build && pnpm build && npm i -g .
```

### 3. Подтянуть репо друга (скиллы и фиксы)

Если используешь **репо друга** (у тебя задан его URL как remote, например в `CLAWDBOT_EVGYUR_REMOTE`):

- В клоне OpenClaw: `git remote add <имя> <URL репо друга>` (если ещё не добавлен), `git fetch <имя>`, затем merge или `git cherry-pick` нужных коммитов с ветки (например `CLAWDBOT_EVGYUR_BRANCH`).
- **Обязательно:** взять и выполнить **migration.md** из репо друга (по raw-ссылке или из клона) — порядок миграций данных/конфига и пост-действия.
- После изменений кода — пересобрать: `pnpm install && pnpm ui:build && pnpm build && npm i -g .`

Если используешь **только локальную папку** (например `CLAWDBOT_FIXES_DIR` или `~/.clawdbot/fixes`):

- **Патчи (только для source):** `git apply <папка>/*.patch` в корне клона.
- **Скиллы:** скопировать в `~/.openclaw/skills/` или `~/.clawdbot/skills/` или `<workspace>/skills/` так, чтобы не затирать уже существующие.
- **Конфиг:** влить фрагменты в `~/.openclaw/openclaw.json` или `~/.clawdbot/clawdbot.json`, не заменяя файл целиком.

При **только глобальной** установке править можно только скиллы и конфиг в `~/.clawdbot` / `~/.openclaw`; патчить код пакета так нельзя.

### 4. После обновления

1. **Doctor:**  
   `openclaw doctor` (или `clawdbot doctor`). Если выведет миграции или «run --fix» — выполнить `openclaw doctor --fix` (или `clawdbot doctor --fix`).
2. **Перезапуск шлюза:**  
   Выполнить у себя команду перезапуска, например:  
   `systemctl --user restart clawdbot-gateway` (имя юнита — найти у себя, см. раздел «Что настроить один раз»).
3. По желанию: `openclaw health` (или `clawdbot health`).

### 5. Отчёт

- Было / стало: `openclaw --version` или `clawdbot --version` (или git-ревизия для source).
- Что сохранено: конфиг, память, скиллы (и если doctor перенёс `.clawdbot` → `.openclaw`).
- Применялись ли репо друга или локальные фиксы, были ли ошибки.

---

## Важные детали

- **Платформа:** команды для OpenClaw/git лучше выполнять в **WSL**; `~` = домашняя папка в WSL. С Windows можно вызывать так: `wsl -e bash -c "..."` или `wsl -e bash -lc "..."` (логин-шелл для nvm).
- **Node ≥22.12.0:** для сборки из исходников нужен Node ≥22.12.0 и pnpm. В неинтерактивном WSL: `source ~/.nvm/nvm.sh; nvm use 22` или запуск в логин-шелле (`bash -l`).
- **Чистый worktree:** для source перед `git pull`/merge репозиторий должен быть без незакоммиченных изменений; иначе stash → обновление → применение фиксов → stash pop и разрешение конфликтов.
- **Скрипты:** если используешь свой скрипт обновления (например `update-clawdbot.sh`), он должен быть с окончаниями строк LF, не CRLF; иначе в WSL возможны ошибки вроде `$'\r': command not found`. Исправление: `sed -i 's/\r$//' путь/к/скрипту.sh`.
- **Тёплый старт шлюза:** сразу после перезапуска `openclaw health` может кратко падать — подождать несколько секунд и повторить.

---

## Ссылки

- Официальный репозиторий: [clawdbot/clawdbot](https://github.com/clawdbot/clawdbot)
- Документация: [docs.clawd.bot](https://docs.clawd.bot)
- Обновление: [Updating](https://docs.clawd.bot/install/updating)
- Память: [Memory](https://docs.clawd.bot/concepts/memory)
- Скиллы: [Skills](https://docs.clawd.bot/tools/skills)
- Шлюз: [Gateway](https://docs.clawd.bot/gateway)

**Репо друга:** URL и ветку нужно узнать у друга; в этой инструкции они задаются через `CLAWDBOT_EVGYUR_REMOTE` и `CLAWDBOT_EVGYUR_BRANCH` (или аналог в твоём окружении). Файл **migration.md** из репо друга нужно выполнять при каждом обновлении с его репо.
