# Установка и настройка GitHub в WSL (Ubuntu)

Связывание профиля GitHub с WSL сводится к трём шагам: установить Git (если ещё нет), настроить своё имя и почту, и авторизоваться через GitHub CLI или SSH-ключ. Ниже — оба пути, выбирайте удобный.

---

## Шаг 1. Проверьте, что Git установлен

Откройте терминал Ubuntu в WSL и выполните:

```bash
git --version
```

Если Git нет — установите:

```bash
sudo apt update
sudo apt install git -y
```

---

## Шаг 2. Настройте Git (это и есть «связывание профиля»)

Git должен знать, кто вы. Эти данные попадут в каждый ваш коммит и будут связаны с вашим GitHub-аккаунтом по email.

```bash
git config --global user.name "Ваше Имя"
git config --global user.email "ваш.email@example.com"
```

**Важно:** email должен совпадать с тем, что подтверждён в вашем GitHub-аккаунте (Settings → Emails). Если не хотите светить настоящий email — GitHub даёт `noreply`-адрес: `12345+username@users.noreply.github.com`.

Проверить:

```bash
git config --global --list
```

---

## Шаг 3. Выберите способ авторизации

Есть два рабочих пути. Первый проще, второй — «инженерный стандарт».

### Путь А. GitHub CLI (`gh`) — быстрее всего

Это официальный инструмент GitHub для терминала. Он делает и авторизацию, и работу с репозиториями.

**Установка** (добавляем официальный репозиторий GitHub):

```bash
(type -p wget >/dev/null || (sudo apt update && sudo apt install wget -y)) \
  && sudo mkdir -p -m 755 /etc/apt/keyrings \
  && out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
  && cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
  && sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
  && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
  && sudo apt update \
  && sudo apt install gh -y
```

Проверка: `gh --version`

**Авторизация:**

```bash
gh auth login
```

Ответьте на вопросы:
- **What account?** → `GitHub.com`
- **Preferred protocol?** → `HTTPS` (проще) или `SSH` (надёжнее для работы)
- **Authenticate Git?** → `Yes`
- **How to authenticate?** → `Login with a web browser`

На экране появится одноразовый код. Скопируйте его, нажмите Enter — откроется браузер, введите код, подтвердите доступ.

**Нюанс WSL:** иногда браузер не открывается автоматически. Установите `wslu` — и ссылки из WSL будут открываться в Windows-браузере:

```bash
sudo apt install wslu -y
```

После этого `gh auth login` снова заработает с открытием браузера.

Проверка авторизации:

```bash
gh auth status
```

Должно появиться «Logged in to github.com as <ваш_логин>».

---

### Путь Б. SSH-ключ — классический способ

Работает без GitHub CLI и без браузера.

**Создайте ключ:**

```bash
ssh-keygen -t ed25519 -C "ваш.email@example.com"
```

Три раза Enter (путь по умолчанию, пароль можно оставить пустым для простоты).

**Скопируйте публичный ключ:**

```bash
cat ~/.ssh/id_ed25519.pub
```

Скопируйте всю строку.

**Добавьте ключ на GitHub:** в браузере → **Settings → SSH and GPG keys → New SSH key**. Вставьте скопированную строку, сохраните.

**Проверьте связь:**

```bash
ssh -T git@github.com
```

Ожидаемый ответ: `Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.`

Если соединение не проходит из-за防火墙 (firewall), можно использовать SSH через порт 443:

```bash
ssh -T -p 443 git@ssh.github.com
```

Если это работает, добавьте в `~/.ssh/config`:

```
Host github.com
    Hostname ssh.github.com
    Port 443
```

Это заставит Git ходить через разрешённый порт.

---

## Шаг 4. Первая проверка — клонируем или создаём репозиторий

**С GitHub CLI:**

```bash
gh repo create my-first-repo --public --clone
cd my-first-repo
echo "# Hello" > README.md
git add .
git commit -m "Первый коммит"
git push
```

**С SSH:**

```bash
git clone git@github.com:ваш_логин/ваш_репозиторий.git
```

---

## Итог: что выбрать

| Задача | Инструмент |
|---|---|
| Быстро авторизоваться и забыть | GitHub CLI (`gh auth login`) |
| Работать без лишних инструментов | SSH-ключ |
| Комфортная разработка в терминале | GitHub CLI (создание PR, issues, репозиториев) |

Оба способа связывают ваш WSL с GitHub-профилем. Email в `git config` должен совпадать с GitHub — тогда ваши коммиты будут отображаться как ваша активность.

---

## Частые ошибки

| Симптом | Решение |
|---|---|
| `gh: command not found` | Установите `gh` по инструкции выше |
| `Permission denied (publickey)` | SSH-ключ не добавлен на GitHub или используется не тот ключ |
| Браузер не открывается при `gh auth login` | `sudo apt install wslu -y` |
| `git push` просит пароль | Используйте Personal Access Token вместо пароля, или переключитесь на SSH |
| Коммиты не привязаны к профилю | Проверьте `git config user.email` — он должен совпадать с verified email на GitHub |