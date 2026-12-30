---
title: Draft.md
label: draft-md
thumbnail: null
subtitle: SQL Lab in JupyterLab
site:
  outline_maxdepth: 2  # Уровень отображения заголовков в правой панели Н3
# license: CC-BY-4.0
github: https://github.com/magus1968/learning-sql
subject: Technical Portfolio  # SQL Learning & Tooling
venue: GitHub & GitVerse Pages
abstract: |
  Разбираем цикл старта работы с Git и GitHub: создание `.gitignore`, настройка профиля, инициализация локального репозитория, генерация SSH-ключа, создание репозитория на GitHub и первая отправка проекта.
authors:
  - name: Alex Smirnov
    email: a9455440@gmail.com
    corresponding: true
    affiliations: Data & BI Analyst
date: 2026-12-10
abbreviations:
    MyST: Markedly Structured Text
    Jupyter Book: Build static Web-books
    JupySQL: Run & highlight SQL in Jupyter
---

% (git-ssh-setup)=
## 4.4. Настройка SSH-подключения к GitHub

Чтобы не вводить логин и токены при каждом обмене кодом с сервером, настроим аутентификацию по паре SSH-ключей (`ed25519`): приватный ключ остаётся на вашем компьютере, а публичный (`.pub`) добавляется в настройки GitHub.

### 1. Проверьте, есть ли уже ключи на компьютере

```bash
# Git Bash | ~
ls -al ~/.ssh
```

Если папка ещё не существует (`No such file or directory`), это нормально – следующая команда создаст её автоматически.

::::{note} Если в `~/.ssh` уже есть ключ `id_ed25519` (подключение второго аккаунта GitHub)
:class: dropdown

В стандартном сценарии ключ сохраняется под именем `id_ed25519`. Но если вы настраиваете на одном ПК **второй аккаунт GitHub** (например, рабочий рядом с личным):
1. Запуск `ssh-keygen` без уточнения имени файла перезапишет существующий `id_ed25519` и сломает доступ к первому аккаунту.
2. GitHub **запрещает** привязывать один и тот же SSH-ключ к двум разным аккаунтам.

Поэтому для второго аккаунта нужно сгенерировать отдельный ключ с собственным суффиксом через флаг `-f` (например, `id_ed25519_work`) и прописать маршрутизацию в файле `~/.ssh/config` (показано ниже).
::::

### 2. Сгенерируйте новую пару SSH-ключей

Выполните генерацию (в кавычках после `-C` указывается метка-комментарий – обычно ваш email от аккаунта GitHub):

:::{code} bash
# Git Bash | ~
ssh-keygen -t ed25519 -C "<your_email@example.com>"
:::

Во время работы утилита задаст три интерактивных вопроса:
1. `Enter file in which to save the key (.../.ssh/id_ed25519):` – нажмите **`Enter`**, чтобы сохранить ключ по стандартному пути.
2. `Enter passphrase (empty for no passphrase):` – если хотите работать без ввода пароля при каждом `git push`, нажмите **`Enter`**. Если задаёте парольную фразу, учитывайте, что символы при вводе **никак не отображаются на экране** (даже звёздочками).
3. `Enter same passphrase again:` – нажмите **`Enter`** повторно (или повторите введённую парольную фразу).

::::{dropdown} Пример вывода `ssh-keygen`
:open: false

:::{code} cmd
Generating public/private ed25519 key pair.
Enter file in which to save the key (/c/Users/<user>/.ssh/id_ed25519):
Enter passphrase for "/c/Users/<user>/.ssh/id_ed25519" (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /c/Users/<user>/.ssh/id_ed25519
Your public key has been saved in /c/Users/<user>/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx your_email@example.com
The key's randomart image is:
+--[ED25519 256]--+
|        o....++o |
|       o.o..o++.+|
|      o o.. .oo++|
|     . +   . . oo|
|    = B S     . .|
|.    @ +   .   . |
|oo. . + o . E .  |
|..o. o . =   o   |
|   .o   oo+..    |
+----[SHA256]-----+
:::
::::

::::{note} Генерация второго ключа и настройка `~/.ssh/config`
:class: dropdown

**Шаг А.** Создайте второй ключ с явным именем через флаг `-f` (не забудьте дважды нажать `Enter` на запросе passphrase):

:::{code} bash
# Git Bash | ~
ssh-keygen -t ed25519 -C "<second_email@example.com>" -f ~/.ssh/id_ed25519_work
:::

**Шаг Б.** Поскольку у обоих аккаунтов один домен `github.com`, объясните SSH-клиенту, какой ключ брать, через алиас хоста (например, `github-work`) в файле `~/.ssh/config`.

::::{warning} Важно о многострочной команде `cat << 'EOF'`
Конструкция ниже – это единый блок многострочного ввода. Копируйте и вставляйте её в `Git Bash` **целиком от `cat << 'EOF'` до стоп-слова `EOF`**. Если выполнить только первую строку, терминал перейдёт в режим ожидания `>` (выйти из него без сохранения можно через `Ctrl + C`).
::::

:::{code} bash
# Git Bash | ~
cat << 'EOF' >> ~/.ssh/config

# Второй аккаунт GitHub
Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes
EOF
:::

*Альтернатива:* при желании файл конфигурации (в Windows это `C:\Users\<user>\.ssh\config` без расширения) можно открыть и поправить вручную в VS Code командой `code ~/.ssh/config`. Пустые строки между секциями `Host` не вызывают конфликтов – они нужны только для удобства чтения.

**Шаг В.** Проверьте содержимое итогового файла:

:::{code} bash
# Git Bash | ~
cat ~/.ssh/config
:::
::::

### 3. Скопируйте публичный ключ и добавьте его в GitHub

Скопируйте содержимое **публичного** ключа (файл с расширением `.pub`) в буфер обмена Windows. Команда выполняется молча и ничего не выводит на экран:

:::{code} bash
# Git Bash | ~
cat ~/.ssh/id_ed25519.pub | clip
:::
*(Для второго ключа в команде выше замените имя файла на `id_ed25519_work.pub`. Приватный ключ без `.pub` никому не передаётся и никуда не копируется.)*

Далее в браузере под нужным аккаунтом GitHub:
1. Нажмите на аватар профиля (справа сверху) → **Settings**.
2. В левом меню (раздел *Access*) выберите **SSH and GPG keys**.
3. Нажмите **New SSH key**.
4. В поле **Title** задайте понятное название компьютера (например, `Home PC`), в **Key type** оставьте `Authentication Key`.
5. В поле **Key** вставьте ключ из буфера (`Ctrl + V`) – строка начинается с `ssh-ed25519 ...`.
6. Нажмите **Add SSH key** (GitHub может запросить подтверждение паролем или кодом 2FA).

### 4. Проверьте SSH-соединение

Запустите тестовое подключение (для второго аккаунта с алиасом из `config` подставьте `git@github-work`):

:::{code} bash
# Git Bash | ~
ssh -T git@github.com
:::

При самом первом обращении к `github.com` с этого компьютера SSH спросит:
`Are you sure you want to continue connecting (yes/no/[fingerprint])?`
Введите полностью слово **`yes`** и нажмите `Enter` – отпечаток сервера сохранится в `~/.ssh/known_hosts`.

Ожидаемый успешный ответ:

:::{code} text
Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
:::
*(При проверке второго аккаунта убедитесь, что в приветствии указан именно его логин, а не основной – это гарантирует, что `~/.ssh/config` выбрал верный ключ.)*

::::{grid} 1 1 3 3
:gutter: 3

:::{card} Создание нового SSH-ключа
:link: https://docs.github.com/ru/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
**Документация GitHub:** генерация пары ключей (`ed25519`) и работа с фоновым агентом `ssh-agent`.
:::

:::{card} Добавление ключа в аккаунт GitHub
:link: https://docs.github.com/ru/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account
**Связывание:** копирование публичного ключа (`.pub`) и добавление его в `Settings → SSH and GPG keys`.
:::

:::{card} Тестирование SSH-подключения
:link: https://docs.github.com/ru/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection
**Проверка:** диагностика соединения командой `ssh -T git@github.com` и возможные ошибки.
:::

::::

% (git-ssh-remote)=
## 4.5. Связываем локальный репозиторий с GitHub

Откройте страницу созданного пустого репозитория на GitHub и скопируйте его **SSH-адрес** (формата `git@github.com:<username>/<repo>.git`).

::::{warning} Если настраиваете второй аккаунт через алиас в `~/.ssh/config`
В скопированном адресе замените `github.com` на ваш алиас из `~/.ssh/config` – например, `git@github-work:<second_username>/<repo>.git`. Иначе SSH подставит основной ключ и GitHub отклонит отправку с ошибкой `Permission denied`.
::::

Привяжите удалённый репозиторий с именем `origin`:
:::{code} bash
# Git Bash | <папка-проекта>
git remote add origin git@github.com:<username>/<repo>.git
:::

Проверьте, что адрес прописался корректно:

:::{code} bash
# Git Bash | <папка-проекта>
git remote -v
:::

Отправьте локальную ветку `main` на GitHub:

:::{code} bash
# Git Bash | <папка-проекта>
git push -u origin main
:::

Флаг `-u` (`--set-upstream`) связывает локальную ветку `main` с удалённой веткой `origin/main`. Он нужен только при первой отправке: в дальнейшем в этой папке будет достаточно короткой команды `git push` *(каждый локальный репозиторий хранит собственный адрес `origin` внутри своей папки `.git`, поэтому пуш всегда уходит именно в тот проект, из каталога которого вы запускаете команду)*.

::::{tip} После первого пуша (GitHub Actions и плашка About)
:class: dropdown

– **Публикация сайта:** если в репозитории настроен workflow `deploy.yml` и в `Settings → Pages` выбран источник `GitHub Actions`, откройте вкладку **Actions** – через 1–2 минуты сборка завершится зелёной галочкой, а в правой боковой панели главной страницы появится блок **Deployments** со статусом `github-pages`.
– **Оформление карточки About:** в правом верхнем углу страницы репозитория нажмите значок шестерёнки (⚙️) напротив **About**:
  – в поле **Website** отметьте *Use your GitHub Pages website*;
  – в **Topics** можно добавить теги латиницей в нижнем регистре через дефис (например, `jupyter-book`, `myst-markdown`);
  – в **Include in the home page** оставьте галочку у **Environments** (показывает активный деплой сайта), а **Releases** и **Packages** для книжного проекта можно отключить.
::::