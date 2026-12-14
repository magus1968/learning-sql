---
title: 2. Создание проекта
label: intro2-project
thumbnail: null
subtitle: SQL Lab in JupyterLab
# license: CC-BY-4.0
github: https://github.com/magus1968/learning-sql
subject: Technical Portfolio
# subject: SQL Learning & Tooling
venue: GitHub & GitVerse Pages
# abstract: |
#   Забегая вперед отмечу, что чистый файл зависимостей `environment.yml` создать пришлось. Но, во-первых, на старте его не было, а во-вторых, это гайд как создать с нуля. Поехали.
authors:
  - name: Alex Smirnov
    email: a9455440@gmail.com
    corresponding: true
    affiliations: Data & BI Analyst
date: 2026-07-23
abbreviations:
    MyST: Markedly Structured Text
    Jupyter Book: Build static Web-books
    JupySQL: Run & highlight SQL in Jupyter
    Pandas: Библиотека Python для анализа и обработки данных
    Polars: Мощный аналог Pandas на Rust/Python
# numbering:       # можно убрать локально (сделал глобально в myst.yml`)
#   code: false    # убираем вывод `Program №:` при использовании `:caption:` в `:::{code}`
---

(project-init)=
## 2.1. Инициализация Jupyter Book

_[Инициализируем](https://jupyterbook.org/stable/get-started/init/) Jupyter Book **БЕЗ** запуска локального веб-сервера_

:::{code} bash
# Anaconda Prompt | (ds-book): D:\GitHub\Books\Learning-SQL>

jupyter book init
:::

:::{code} bash
# Anaconda Prompt (result)

? Would you like to run jupyter book start now?    # отвечаем `n`
:::

::::{dropdown} jupyter book init
:class: text-sm
:open: true

Команда `init` спросит, хотим ли запустить локальный веб-сервер для отображения проекта. Выходим из программы, нажав {kbd}`n` и {kbd}`Enter` поскольку контента для просмотра у нас пока нет!

:::{code} bash
(ds-book) D:\GitHub\Books\Learning-SQL>jupyter book init
building myst-cli session with API URL: https://api.mystmd.org

Welcome to the Jupyter Book (via myst) CLI! 🎉 🚀

jupyter book init walks you through creating a myst.yml file.

You can use Jupyter Book (via myst) to:
- create interactive websites from markdown and Jupyter Notebooks 📈
- build & export professional PDFs and Word documents 📄

Learn more about this CLI and MyST Markdown at: https://jupyterbook.org/stable

💾 Writing new project and site config file: myst.yml
? Would you like to run jupyter book start now? No    # отвечаем `n`

You can start Jupyter Book (via myst) web server later with: jupyter book start
You can build all content with: jupyter book build --all

:::
::::

---

(project-structure)=
## 2.2. Создание структуры проекта

Внутри [созданной папки](#env-mkdir) разворачиваем каталоги и базовые файлы любым удобным способом – через Проводник Windows, терминал или VS Code:

:::{code} bash
:label: project-structure-example
:caption: Пример структуры

Learning-SQL/
   │
   ├── assets/                # графика (логотип, иконка сайта)
   ├── docs/                  # контент сайта
   │   ├── adv/                   # раздел 'Advanced Setup'
   │   ├── appx/                  # песочница 'MyST Sandbox'
   │   ├── chapters/              # конспект книги
   │   │   ├── media/                 # иллюстрации к главам
   │   │   ├── ch02.ipynb             # глава 2
   │   │   ├── ch03.ipynb             # глава 3
   │   │   └── ...
   │   ├── intro/                 # раздел 'Быстрый старт'
   │   ├── media/                 # иллюстрации для главной страницы
   │   └── intro.md               # главная страница (landing page)
   ├── plugins/               # сторонние плагины
   ├── .gitignore             # исключения для Git
   ├── LICENSE                # лицензия MIT
   ├── myst.yml               # конфигурация проекта (настройка сайта)
   ├── README.md              # описание репозитория
   └── toc.yml                # оглавление (содержание) сайта
:::

---

(project-jupyterlab)=
## 2.3. Jupyter Lab
Для создания контента и настройки проекта будем использовать [Jupyter Lab](https://jupyterlab.readthedocs.io/en/latest/#). Удобнее запустить сервер Jupyter Lab в корне диска `D:\` – таким образом будет возможность перемещаться между проектами.

Однако, чтобы не засорять корневую директорию диска временными файлами Jupyter, рекомендуется запускать **Jupyter Lab** в папке проекта

:::{code} bash
# Anaconda Prompt | (ds-book): D:\GitHub\Books\Learning-SQL>

jupyter lab
:::

:::{important} В открытом блокноте `.ipynb`
:class: dropdown
:open: true

В верхнем правом углу интерфейса **Jupyter Lab** убедиться, что выбран Kernel нужного окружения. В нашем примере `Python [conda env:ds-book] *`
:::

По завершении сеанса Jupyter Lab обязательно закрываем через **Shut Down**.
Если сервер в терминале сам не закрылся: {kbd}`Ctrl` + {kbd}`C`.  \
Если не сработало: {kbd}`Ctrl` + {kbd}`Break`.

---

(project-content)=
## 2.4. Создание контента

Создаем [intro.md](https://jupyterbook.org/stable/get-started/create-content/) – корневой файл проекта, который станет **главной страницей** (**лендингом**) сайта. А может даже и первый блокнот `.ipynb` чтобы сразу визуально протестировать структуру  будущего сайта.

:::{code} text
:filename: intro.md
# Introduction

I am a book about ... something!
:::

---

(project-config)=
## 2.5. Настройка проекта

- Конфигурационный файл [myst.yml](https://jupyterbook.org/stable/build-and-publish/website/)
- Файл содержания [toc.yml](https://jupyterbook.org/stable/authoring/table-of-contents/).

:::{note} Примечание
:class: dropdown
:open: true

Переписывать документацию смысла нет.

Если структура `toc.yml` в принципе понятна после раздела [Table of contents structure](https://jupyterbook.org/stable/authoring/table-of-contents/).

То настройка конфигурации `myst.yml` рассматривается во многих разделах: [Initialise a project](https://jupyterbook.org/stable/get-started/init/), [Build a website](https://jupyterbook.org/stable/get-started/build-websites/), [Get started with websites](https://jupyterbook.org/stable/build-and-publish/website/#configure-site-and-page-options), [Web Navigation, Structure, and Menus](https://mystmd.org/guide/website-navigation#website-layout), [Website Themes & Templates](https://mystmd.org/guide/website-templates#change-site-templates), [Content frontmatter options](https://mystmd.org/guide/frontmatter) и точно где-то ещё.

Мои файлы на текущий момент выглядят так[^gitignore]:

[^gitignore]: Автоматически подгружаются на сайт с помощью директивы [`literalinclude`](xref:myst-guide#docs:literalinclude) прямо из репозитория.

:::


:::{literalinclude} ../../myst.yml
:label: project-myst-yml
:filename: myst.yml
:end-at: url: /about-summary
:::



:::{literalinclude} ../../toc.yml
:label: project-toc-yml
:filename: toc.yml
:::

---
