---
title: 4. Инициализация Git
label: intro4-git
thumbnail: null
subtitle: SQL Lab in JupyterLab
site:
  outline_maxdepth: 2  # Уровень отображения заголовков в правой панели Н3
# license: MIT
github: https://github.com/magus1968/learning-sql
subject: Technical Portfolio  # subject: SQL Learning & Tooling
venue: GitHub & GitVerse Pages
abstract: |
  Разбираем цикл старта работы с Git и GitHub – создание `.gitignore`, настройка профиля, инициализация локального репозитория, генерация SSH-ключа, создание репозитория на GitHub и первая отправка проекта.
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

::::{dropdown} Anaconda Prompt & Git Bash
:class: text-sm
:open: false

Используем надежную и проверенную временем связку на Windows:
- **Anaconda Prompt** (без админ-прав) – для **Conda**;
- **Git Bash** – для **Git**.

Помним, что в предыдущем разделе [настроили **Git Bash**](#start-git-bash) в качестве второго терминала для исполнения команд **Conda**.
::::

Подготовив базовую [структуру проекта](#project-structure), фиксируем файлы в системе контроля версий Git и настраиваем безопасную связь с удаленным репозиторием на GitHub по протоколу SSH. Предполагается, что аккаунт на [GitHub](https://github.com) уже создан.

(git-gitignore)=
## 4.1. Создание .gitignore

Чтобы не отправлять на GitHub временные папки сборки (например, `_build/`), кэш JupyterLab и Python, конфиденциальные данные (`.env`), настройки IDE и прочие служебные файлы, исключаем их с помощью файла `.gitignore`.

Создаем файл `.gitignore` в [корневой папке](#project-structure) проекта (`<папка-проекта>/.gitignore`). Ниже представлен оригинальный файл из репозитория проекта[^gitignore].

[^gitignore]: Автоматически подгружается на сайт с помощью директивы [`literalinclude`](xref:myst-guide#docs:literalinclude) прямо из репозитория.

::::{dropdown} Оригинальный `.gitignore`
:open: false
:::{literalinclude} ../../.gitignore
:label: gitignore-real
:filename: .gitignore
:::
::::

---

(git-init)=
## 4.2. Инициализация локального репозитория

Команды ниже выполняются в **`Git Bash`** из корневой папки проекта, например, у меня это `/d/GitHub/Books/Learning-SQL`. Работа Git не зависит от активного окружения Conda – запускать можно как из `(base)`, так и из рабочего `(ds-book)`.

(git-author)=
### 4.2.1. Настройка имени и email автора

Перед первым коммитом Git должен знать, кем подписывать изменения. Без этих настроек на чистой системе команда `git commit` завершится ошибкой `Author identity unknown`.

Чтобы GitHub сопоставлял коммиты с вашим профилем, в Git указываем email из настроек GitHub-аккаунта: аватар (справа сверху) → **Settings** → **Emails** *(именно в **Emails**, а не в **Public profile**)*. Считаем, что ползунок *Keep my email addresses private* оставлен в дефолтном положении `Off`, поэтому используем основной адрес **Primary**.

Задаем глобальное имя пользователя:

:::{code} bash
# Git Bash | <папка-проекта>
git config --global user.name "<username>"
:::

Задаем глобальный email:

:::{code} bash
# Git Bash | <папка-проекта>
git config --global user.email "<your_email@example.com>"
:::

Проверяем глобальные настройки Git:

:::{code} bash
# Git Bash | <папка-проекта>
git config --global --list
:::

:::{code} bash
# Git Bash (result):
user.name=<username>
user.email=<your_email@example.com>
...
:::

::::{note} Если на одном компьютере используется второй аккаунт GitHub
:class: dropdown
:open: false
:icon: false

Если в глобальном конфиге уже прописан основной профиль, для второго проекта флаг `--global` не используется – иначе перезапишутся настройки всех репозиториев на компьютере. Настройка выполняется **локально** (только внутри папки второго проекта):

:::{code} bash
# Git Bash | <папка-второго-проекта>
git config user.name "<second_username>"
:::

:::{code} bash
# Git Bash | <папка-второго-проекта>
git config user.email "<second_email@example.com>"
:::

Проверить, что параметры записались именно в локальный конфиг папки:

:::{code} bash
# Git Bash | <папка-второго-проекта>
git config --local --list
:::

:::{code} bash
# Git Bash (result):
core.repositoryformatversion=0
core.filemode=false
core.bare=false
core.logallrefupdates=true
core.symlinks=false
core.ignorecase=true
user.name=<second_username>
user.email=<second_email@example.com>
:::
::::

---

(git-first-commit)=
### 4.2.2. Создание локального репозитория и первый коммит

:::{note} `git init` не создает коммитов
:label: git-init-no-commit
Команда `git init` только создает скрытую папку `.git` и включает отслеживание каталога. Пока не выполнены `git add` и `git commit`, в истории не появится ни одного коммита – **можно спокойно редактировать файлы и менять структуру проекта**.
:::

Инициализируем репозиторий:

:::{code} bash
:label: git-init-code
# Git Bash | <папка-проекта>
git init
:::

Переименовываем стартовую ветку в `main` (в некоторых версиях Git по умолчанию создается `master`):

:::{code} bash
:label: git-branch-code
# Git Bash | <папка-проекта>
git branch -M main
:::

::::{note} Если проект создается на базе готового репозитория (`git clone`)
:label: git-clone-template
:class: dropdown
:open: false
:icon: false

Чтобы взять публичный репозиторий за основу и начать независимую историю с нуля:

1. Открываем исходный репозиторий на GitHub → **`<> Code`** → вкладка **`Local`**:\
   – **`HTTPS`** – универсальный вариант для скачивания публичного репозитория (работает без настроенного SSH и даже без аккаунта на GitHub).\
   – **`SSH`** – если SSH-ключ уже настроен в вашем аккаунте GitHub (подходит и для чужих публичных, и для своих репозиториев).
2. Клонируем репозиторий по скопированной **`HTTPS`**-ссылке командой `git clone <HTTPS-ссылка> <новая-папка>` *(имя папки в конце необязательно – без него создастся папка с названием исходного репозитория)*:

:::{code} bash
# Git Bash | <родительская-папка>
git clone https://github.com/magus1968/learning-sql.git <новая-папка>
:::

3. Переходим в новую папку и проверяем путь командой `pwd`:

:::{code} bash
# Git Bash | <родительская-папка>
cd <новая-папка>
:::

:::{code} bash
# Git Bash | <новая-папка>
pwd
:::

4. Команда `git clone` создает скрытую папку `.git` с историей исходного проекта. Удаляем ее перед `git init`, чтобы начать чистую историю:

:::{code} bash
# Git Bash | <новая-папка>
rm -rf .git
:::

После этого выполняем [`git init`](#git-init-code), [`git branch -M main`](#git-branch-code) и локальную настройку [`user.name` / `user.email`](#git-author).
::::

Добавляем все файлы проекта в индекс (исключения из `.gitignore` будут проигнорированы):

:::{code} bash
# Git Bash | <папка-проекта>
git add .
:::

Проверяем список файлов, попавших в индекс:

:::{code} bash
# Git Bash | <папка-проекта>
git status
:::

Фиксируем первый коммит:

:::{code} bash
# Git Bash | <папка-проекта>
git commit -m "chore: initial commit"
:::

---

(git-github-repo)=
## 4.3. Создание репозитория на GitHub

Создаем на GitHub **пустой** репозиторий, в который перенесем локальный проект.

1. Входим в аккаунт на GitHub и в верхней панели (справа от строки поиска) выбираем `＋▾` (**Create new...**) → **New repository** → откроется страница настроек **Create a new repository**.
2. В разделе **General** вводим имя репозитория (например, `learning-sql`).
3. В разделе **Configuration** оставляем параметры по умолчанию:
   - **Choose visibility**: `Public`
   - **Start with a template**: `No template`
   - **Add README**: `Off`
   - **Add .gitignore**: `No .gitignore`
   - **Add license**: `No license`
   - **Choose hash algorithm**: `SHA-1`
4. Нажимаем **Create repository**.

:::{card} Критически важно
Стартовые файлы в **Configuration** (`README`, `.gitignore`, `license` и `template`) оставляем отключенными, чтобы GitHub не создал на сервере собственный первый коммит – иначе при первой отправке (`git push`) сервер отклонит изменения из-за расхождения локальной и удаленной историй.
:::

::::{important} Если в проекте уже есть `.github/workflows/deploy.yml`
:class: dropdown
:icon: false

При наличии workflow автоматической сборки (если создавали проект [на базе готового репозитория](#git-clone-template), в котором уже есть файл `.github/workflows/deploy.yml`), GitHub запустит публикацию сайта сразу после первого `git push`. Чтобы деплой не завершился ошибкой, [включите GitHub Pages](#deploy-pages) в настройках репозитория **до первого пуша**.
::::

---

(git-ssh-setup)=
## 4.4. Настройка SSH-подключения к GitHub

Чтобы не вводить токены при каждом обмене кодом с сервером, настраиваем аутентификацию по паре SSH-ключей (`ed25519`): приватный ключ хранится на компьютере, публичный (`.pub`) добавляется в настройки GitHub.

(git-ssh-check)=
### 4.4.1. Проверка существующих ключей

Проверяем содержимое папки `~/.ssh`:

:::{code} bash
# Git Bash | ~
ls -al ~/.ssh
:::

Если папка еще не существует (`No such file or directory`), следующая команда создаст ее автоматически.

::::{note} Если в `~/.ssh` уже есть ключ `id_ed25519` (второй аккаунт GitHub)
:label: git-ssh-second-key
:class: dropdown
:open: false
:icon: false

По умолчанию ключ сохраняется под именем `id_ed25519`. При настройке на одном ПК **второго аккаунта GitHub**:\
1. Запуск `ssh-keygen` без флага `-f` перезапишет существующий `id_ed25519` и сломает доступ к первому аккаунту.\
2. GitHub **запрещает** привязывать один SSH-ключ к двум разным аккаунтам.

Поэтому для второго аккаунта генерируем отдельный ключ через `-f ~/.ssh/id_ed25519_<alias>` и настраиваем маршрутизацию в `~/.ssh/config`.
::::

(git-ssh-keygen)=
### 4.4.2. Генерация пары SSH-ключей

Запускаем генерацию ключа (в кавычках после `-C` указывается метка-комментарий – обычно email от аккаунта GitHub):

:::{code} bash
:label: git-ssh-keygen-code
# Git Bash | ~
ssh-keygen -t ed25519 -C "<your_email@example.com>"
:::

Утилита задаст три вопроса:\
1. `Enter file in which to save the key (.../.ssh/id_ed25519):` – нажимаем **Enter** для сохранения по стандартному пути.\
2. `Enter passphrase (empty for no passphrase):` – для работы без пароля при каждом `git push` нажимаем **Enter**. Если вводим парольную фразу, символы в терминале **не отображаются** (даже звездочками).\
3. `Enter same passphrase again:` – нажимаем **Enter** повторно (или повторяем введенную фразу).

::::{dropdown} Пример вывода `ssh-keygen`
:open: false

:::{code} bash
# Git Bash (result):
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

:::::{note} Генерация второго ключа и настройка `~/.ssh/config`
:label: git-ssh-config
:class: dropdown
:open: false
:icon: false

**Шаг А.** Создаем второй ключ с явным именем через `-f` (нажимаем **Enter** дважды на запросах passphrase, если ключ без пароля):

:::{code} bash
# Git Bash | ~
ssh-keygen -t ed25519 -C "<second_email@example.com>" -f ~/.ssh/id_ed25519_work
:::

**Шаг Б.** Поскольку у обоих аккаунтов один домен `github.com`, задаем отдельный алиас хоста (например, `github-work`) в `~/.ssh/config`.

::::{warning} Многострочный ввод `cat << 'EOF'`
Блок ниже копируется и вставляется в **Git Bash** **целиком от `cat << 'EOF'` до стоп-слова `EOF`**. Если выполнить только первую строку, терминал перейдет в режим ожидания `>` (сбросить ввод без сохранения можно через `Ctrl + C`).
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

Файл конфигурации (в Windows – `C:\Users\<user>\.ssh\config` без расширения) можно также открыть и отредактировать в VS Code командой `code ~/.ssh/config`. Пустые строки между секциями `Host` не вызывают конфликтов – они нужны только для читаемости.

**Шаг В.** Проверяем содержимое итогового файла:

:::{code} bash
# Git Bash | ~
cat ~/.ssh/config
:::
:::::

(git-ssh-add)=
### 4.4.3. Копирование публичного ключа и добавление в GitHub

Копируем содержимое **публичного** ключа (файл `.pub`) в буфер обмена Windows. Команда выполняется молча и ничего не выводит в терминал:

:::{code} bash
# Git Bash | ~
cat ~/.ssh/id_ed25519.pub | clip
:::

*(Для второго ключа заменяем имя файла на `id_ed25519_work.pub`. Приватный ключ без `.pub` никуда не копируется.)*

В браузере под нужным аккаунтом GitHub:\
1. Нажимаем на аватар профиля (справа сверху) → **Settings**.\
2. В левом меню (раздел *Access*) выбираем **SSH and GPG keys**.\
3. Нажимаем **New SSH key**.\
4. В поле **Title** указываем имя компьютера (например, `Home PC`), в **Key type** оставляем `Authentication Key`.\
5. В поле **Key** вставляем содержимое буфера (`Ctrl + V`) – строка начинается с `ssh-ed25519 ...`.\
6. Нажимаем **Add SSH key** (GitHub может запросить подтверждение паролем или кодом 2FA).

(git-ssh-test)=
### 4.4.4. Проверка SSH-соединения

Запускаем тестовое подключение (для второго аккаунта с алиасом из `config` подставляем `git@github-work`):

:::{code} bash
# Git Bash | ~
ssh -T git@github.com
:::

При первом обращении к `github.com` с этого компьютера SSH спросит:\
`Are you sure you want to continue connecting (yes/no/[fingerprint])?`\
Вводим полностью слово `yes` и нажимаем **Enter** – отпечаток сервера сохранится в `~/.ssh/known_hosts`.

Ожидаемый ответ:

:::{code} bash
# Git Bash (result):
Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
:::

*(При проверке второго аккаунта убеждаемся, что в приветствии выведен его логин, а не основной – это подтверждает работу `IdentitiesOnly yes` и `~/.ssh/config`.)*

::::{grid} 1 1 3 3

:::{card} Создание нового SSH-ключа
:link: https://docs.github.com/ru/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
**Документация GitHub:** генерация пары ключей (`ed25519`) и работа с фоновым агентом `ssh-agent`.
:::

:::{card} Добавление ключа в аккаунт GitHub
:link: https://docs.github.com/ru/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account
**Связывание:** копирование публичного ключа (`.pub`) и сохранение в **Settings → SSH and GPG keys**.
:::

:::{card} Тестирование SSH-подключения
:link: https://docs.github.com/ru/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection
**Проверка:** диагностика связи командой `ssh -T git@github.com` и разбор ошибок.
:::

::::









---

(git-ssh-remote)=
## 4.5. Связываем локальный репозиторий с GitHub

На странице созданного пустого репозитория (блок **Quick setup**) переключаемся на **SSH** и копируем адрес вида `git@github.com:<username>/<repo>.git`.

::::{note} Если используется алиас из `~/.ssh/config` для второго аккаунта
:label: git-ssh-remote-alias
:class: dropdown
:open: false
:icon: false

В скопированном адресе заменяем `github.com` на свой алиас из `~/.ssh/config` – например, `git@github-work:<second_username>/<repo>.git`. Иначе SSH подставит основной ключ, и GitHub отклонит отправку с ошибкой `Permission denied`.
::::

Привязываем удаленный репозиторий с именем `origin`:

:::{code} bash
# Git Bash | <папка-проекта>
git remote add origin git@github.com:<username>/<repo>.git
:::

Проверяем привязку:

:::{code} bash
# Git Bash | <папка-проекта>
git remote -v
:::

:::{code} bash
# Git Bash (result):
origin  git@github.com:<username>/<repo>.git (fetch)
origin  git@github.com:<username>/<repo>.git (push)
:::

Отправляем ветку `main` на GitHub:

:::{code} bash
# Git Bash | <папка-проекта>
git push -u origin main
:::

Флаг `-u` (`--set-upstream`) связывает локальную ветку `main` с `origin/main` и нужен только при первом пуше – дальше достаточно команды `git push`. Каждый репозиторий хранит собственный адрес `origin` внутри своей папки `.git`, поэтому отправка всегда уходит только в проект текущего каталога.

::::{tip} После первого пуша: GitHub Actions и карточка About
:label: git-after-push
:class: dropdown
:open: false
:icon: false

– **Публикация сайта:** при наличии `.github/workflows/deploy.yml` и включенном источнике `GitHub Actions` (в настройках **Pages**) на вкладке **Actions** запустится сборка. Через 1–2 минуты статус станет зеленым, а в правой колонке репозитория появится блок **Deployments** (`github-pages`).\
– **Карточка About:** на главной странице репозитория нажимаем шестеренку (⚙️) напротив **About**:\
  – в **Website** отмечаем `Use your GitHub Pages website`;\
  – в **Topics** добавляем теги латиницей в нижнем регистре через дефис (например, `learning-sql`, `jupyter-book`, `mysql`);\
  – в **Include in the home page** оставляем **Environments**, а неиспользуемые **Releases** и **Packages** отключаем.
::::









---


::::{dropdown} legacy leftovers

% (git-ssh-remote)=
**4.4. Связываем репозитории по SSH**

Поскольку у нас уже создан локальный репозиторий, выбираем на GitHub второй вариант подсказки `...or push an existing repository from the command line`:

:::{code} bash
# Git Bash:
# YOUR_USERNAME@COMPUTER MINGW64 /d/GitHub/Books/Learning-SQL (master)

# Привязываем репозиторий по SSH
git remote add origin git@github.com:magus1968/learning-sql.git
# это реальная ссылка моего проекта, у вас будет другая (похожая)

# Переименовываем master в main
git branch -M main

# Отправляем файлы в облако
git push -u origin main

# Git Bash:
# YOUR_USERNAME@COMPUTER MINGW64 /d/GitHub/Books/Learning-SQL (main)
:::

:::{div}
:class: text-xs

Инсайт: В этом варианте название созданной локальной папки не совпадает с названием созданного репозитория на GitHub. И не обязано.
:::

:::{hint} Git _vs_ Conda
:class: dropdown
:open: true

**Git** и **Conda** – _не_ взаимосвязаны.  
То есть запускать команды `git` можно как из базового окружения _`(base)`_, так и из рабочего _`(ds-book)`_.

То есть когда в [ежедневной работе](#daily-workflow-roadmap) будем в **Git Bash** выключать сервер, то выходить из _`(ds-book)`_ перед фиксацией изменений и отправкой их в **GitHub** – _не_ требуется .
:::

---

% (git-ssh-summary)=
**4.5 Кратко по SSH**

**GitHub** в своей документации рекомендует:

:::{card} [Generating a new SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key)
:header: Генерировать SSH-ключ **ed25519**

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```
:::

:::{card} [Checking for existing SSH keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys)
:header: Перед генерацией проверить наличие ключа в системе

```bash
$ ls -al ~/.ssh
```
:::

:::{card} [Adding a new SSH key to your account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
:header: Добавить новый SSH-ключ в аккаунт **GitHub**

```bash
cat id_ed25519.pub | clip
```
:::

::::


