---
title: 1. Настройка рабочего пространства
label: intro1-environment
thumbnail: null
subtitle: SQL Lab in JupyterLab
site:
  outline_maxdepth: 1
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
    Jupyter Book: Генератор статических сайтов
    JupySQL: Расширение для запуска и подсветки SQL в Jupyter
    GitHub: Платформа хостинга репозиториев и совместной разработки
    GitHub Pages: Сервис бесплатного хостинга статических сайтов
    GitHub Actions: Платформа автоматизации рабочих процессов и CI/CD
    Pandas: Библиотека Python для анализа и обработки данных
    Polars: Мощный аналог Pandas на Rust/Python
---

Забегая вперед, отмечу, что для быстрого воспроизведения окружения файл зависимостей [`environment.yml`](#env-yml-file) в итоге создан. Но, во-первых, на старте его не было, а во-вторых, это гайд как создать с нуля. Поехали.

:::{attention} Внимание
:class: simple
- **Anaconda Navigator** должен быть закрыт:  
  *иначе Windows может выдать ошибку и прервать выполнение*.
- **Anaconda Prompt** запускаем _**БЕЗ**_ прав администратора:  
  *так как [Anaconda Distribution](https://www.anaconda.com/download) установлен по умолчанию для пользователя*.
:::

Проще всего показалось создать новое окружение на базе [Anaconda Metapackage](https://www.anaconda.com/docs/getting-started/advanced-install/install-metapackage) – готового набора популярных библиотек для Data Science, Data Analysis и Machine Learning с идеальной совместимостью версий.

:::{code} bash
# Anaconda Prompt | (base) C:\Users\YOUR_USERNAME>

# Создаем окружение с базовым набором Anaconda Metapackage
conda create --name ds-book anaconda

# Активируем его
conda activate ds-book
:::

Этот путь был выбран на старте, чтобы _не заморачиваться_ потом с доустановкой необходимых пакетов и исправлением возможных конфликтов зависимостей.

::::{dropdown} Служебный комментарий в примерах кода
:class: text-sm
:open: false

:::{code} bash
# Anaconda Prompt | (base) C:\Users\YOUR_USERNAME>
:::

- `Anaconda Prompt` – терминал, в котором запускается команда;
- `(base)` – активное окружение[^active-env] Conda;
- `C:\Users\YOUR_USERNAME>` – текущее расположение (путь к папке на компьютере)
::::

[^active-env]: Базовое окружение `(base)` в терминале не отображается – указываю, чтобы однозначно понимать в каком окружении запускаем команду.

Однако, оказавшись за _стареньким_ дачным компом с нестабильным мобильным интернетом оказалось, что этот путь невозможен. Пришлось *почерепить* что действительно может понадобиться и разбил задачу на три этапа.

(env-create)=
## 1.1. Создание изолированного окружения

Создадим conda-окружение `(ds-book)`[^name-env] и сразу установим базовые пакеты:

[^name-env]: Использую имя окружения своего проекта – вы можете использовать такое же или задать любое другое свое.

:::{code} bash
# Anaconda Prompt | (base) C:\Users\YOUR_USERNAME>

conda create --name ds-book -c conda-forge python=3.12 jupyterlab=4.4.7 ^
  pandas sqlalchemy pip -y
:::

:::{table} Таблица 1.1. **Базовые пакеты**

| Пакет              | Версия в проекте | Назначение                                                                                                                    |
| ------------------ | ---------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `python=3.12`      | 3.12.13          | Интерпретатор языка программирования.<br>Базовая среда выполнения всего кода в проекте                                        |
| `jupyterlab=4.4.7` | 4.4.7            | Интерактивная среда разработки.<br>Работа с ноутбуками `.ipynb`, кодом и текстом                                              |
| `pandas`           | 3.0.5            | Форматирование табличного вывода.<br>Компактное отображение результатов SQL-запросов с усечением длинных таблиц (`DataFrame`) |
| `sqlalchemy`       | 2.0.51           | Универсальный мост (`Core/Engine`) для подключения Python к реляционным СУБД и выполнения SQL-запросов                        |
| `pip`              | 26.2.1           | Менеджер пакетов PyPI. Установка библиотек и свежих релизов, отсутствующих в каналах Conda                                    |
:::

:::{dropdown} Фиксированные версии
:class: text-sm
:open: true

- `python=3.12` – стабильный релиз из сбалансированного [Anaconda Distribution](https://www.anaconda.com/download).
- `jupyterlab=4.4.7` – для совместимости с расширением `jupyterlab-myst=2.7.0`.

*Символ* `^` *используется в Anaconda Prompt для переноса строки.*
:::

:::{warning} Менеджер пакетов PyPI

Пакет `pip` включаем сразу при создании окружения, так как он потребуется на следующих этапах.

Без локального `pip` внутри `(ds-book)` команда `python -m pip install` завершится ошибкой `No module named pip`, а прямой вызов `pip install` установит пакеты в `(base)`.
:::

::::{dropdown} Опционально
:class: text-sm
:open: false

Для **личных экспериментов** с данными и последующей настройки безопасного подключения к MySQL я сразу установил дополнительные пакеты. Для прохождения глав и выполнения SQL-запросов они **не нужны**, поэтому в [`environment.yml`](#env-yml-file) **закомментированы**.

:::{table} **Опциональные пакеты**

| Пакет              | Версия в проекте | Назначение                                                                            |
| ------------------ | ---------------- | ------------------------------------------------------------------------------------- |
| `matplotlib`       | 3.11.1           | Базовая визуализация.<br>Построение графиков и диаграмм на основе данных              |
| `seaborn`          | 0.13.2           | Статистическая визуализация.<br>Надстройка над `matplotlib` для анализа распределений |
| `scikit-learn`     | 1.9.0            | Машинное обучение. Классические алгоритмы классификации, регрессии и кластеризации    |
| `python-dotenv`    | 1.2.2            | Управление секретами.<br>Безопасное хранение паролей БД в локальных файлах `.env`     |
| `cryptography`     | 50.0.0           | Криптография в Python.<br>Шифрование данных и продвинутая защита секретов             |
| `notebook=7.4.5`   | 7.4.5            | Классический интерфейс блокнотов.<br>Упрощённая альтернатива среде JupyterLab         |
:::

Если у вас тоже тяга к экспериментам, можете сразу установить базовые и опциональные пакеты за один раз:

:::{code} bash
# Anaconda Prompt | (base) C:\Users\YOUR_USERNAME>

conda create --name ds-book -c conda-forge python=3.12 jupyterlab=4.4.7 ^
  pandas sqlalchemy matplotlib seaborn scikit-learn notebook=7.4.5 ^
  python-dotenv cryptography pip -y
:::
::::

После установки активируем созданное окружение:

:::{code} bash
# Anaconda Prompt | (base) C:\Users\YOUR_USERNAME>
conda activate ds-book

# Anaconda Prompt | (ds-book) C:\Users\YOUR_USERNAME>
:::

---

(env-tools-connectors)=
## 1.2. Установка инструментов верстки и коннекторов БД

Установим в созданное окружение `(ds-book)` инструменты верстки и пакеты для работы с БД.

:::{code} bash
# Anaconda Prompt | (ds-book) C:\Users\YOUR_USERNAME>

conda install -c conda-forge jupyter-book=2.1.6 pymysql jupysql jupyterlab-myst=2.7.0
:::

:::{table} Таблица 1.2. **Инструменты верстки и коннекторы БД**

| Пакет                                                                                              | Версия в проекте | Назначение                                                                                                                                                                               |
| -------------------------------------------------------------------------------------------------- | ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `jupyter-book=2.1.6`                                                                               | 2.1.6            | [Генератор статических сайтов](https://jupyterbook.org/) – инструмент для сборки (верстки) сайта из файлов Markdown и блокнотов Jupyter                                                  |
| `pymysql`                                                                                          | 1.2.0            | [Драйвер-коннектор MySQL](https://pypi.org/project/PyMySQL/) для SQLAlchemy                                                                                                              |
| `jupysql`                                                                                          | 0.11.1           | [Расширение](https://jupysql.readthedocs.io/en/latest/quick-start.html) для работы с [SQL в ячейках Jupyter](#run-sql-queries) c поддержкой [подсветки синтаксиса](#highlight-magic-sql) |
| `jupyterlab-myst=2.7.0`                                                                            | 2.7.0            | [Визуальный плагин разметки MyST](https://jupyter-book.github.io/jupyterlab-myst/) для Lab. Рендерит внутри интерфейса во время работы                                                   |
| [`jupyterlab-execute-time`](https://jupysql.readthedocs.io/en/latest/howto/benchmarking-time.html) | 3.3.0            | Плагин для вывода [времени исполнения запроса](#jupyterlab-execute-time) в строке статуса ячейки Jupyter Lab                                                                             |
| [`mysql-connector-python`](https://pypi.org/project/mysql-connector-python/)                       | 9.7.0            | {ref}`Драйвер базы данных MySQL для Python <mysql-connector-python>`                                                                                                                     |
:::

::::{important} `jupyterlab_execute_time`
:label: jupyterlab-execute-time

Для автоматического вывода времени выполнения SQL-запросов в проекте используется интерфейсный плагин `jupyterlab_execute_time`. Из-за отставания версий в репозитории `conda-forge` плагин [устанавливается через `pip`](#exec-time-pip).

:::{code} bash
# Anaconda Prompt | (ds-book) C:\Users\YOUR_USERNAME>

python -m pip install jupyterlab_execute_time
:::

Подробный разбор причин такого решения, сравнение с магической командой `%%time` и особенности отображения таймингов в Jupyter Book вынес в отдельный раздел [Бенчмаркинг SQL-запросов](#exec-time-auto).
::::

::::{note} `mysql-connector-python`
:label: mysql-connector-python
:class: dropdown
:open: false

Официальный драйвер от Oracle использовался на старте проекта при разборе {ref}`книги Элис Жао <landing-driver-choice>`. В основном стеке проекта вся работа с MySQL идет через `pymysql` + `sqlalchemy`, поэтому для работы по главам этот пакет **не требуется**.

Он оставлен в проекте опционально – для отдельного разбора, где сравнивается *сырой* доступ к БД из Python (SQL в тройных кавычках, ручное управление курсором, закрытие сессии) с комфортной работой через через магию [`%%sql`](#run-sql-queries).
    
Если захотите воспроизвести этот пример позже, драйвер ставится отдельной командой:

:::{code} bash
# Anaconda Prompt | (base) C:\Users\YOUR_USERNAME>

conda install -n ds-book -c conda-forge mysql-connector-python
:::
::::

---

(env-polars)=
## 1.3.  Установка Polars

Чтобы _неожиданно_ не получить в Jupyter Lab `Kernel Died` (как произошло у меня на _старом_ компе), хорошо бы знать какой на ПК процессор (CPU): 
- современный – с поддержкой AVX2;
- или _старый_ – без поддержки AVX2.

:::{card}
Установка Polars вынесена отдельно, чтобы разобрать _грабли_ с архитектурой процессоров и показать, почему по умолчанию в [`environment.yml`](#env-yml-file) зафиксирован вариант через `pip`, но оставлена возможность _переключиться_ на чистую `conda` для современного железа.
:::

Из [официальной документации](https://docs.pola.rs/user-guide/installation/) установка производится через менеджер `pip`. 

:::{code} bash
# Anaconda Prompt | (ds-book) C:\Users\YOUR_USERNAME>

# На современных CPU с поддержкой AVX2
pip install polars

# На старых CPU без поддержки AVX2
pip install polars[rtcompat]
:::

- Обычный `pip install polars` ставит **одну версию**, оптимизированную под современные CPU. Если запустить её на старом процессоре (без AVX2), она упадет с ошибкой `Illegal instruction`, что вызовет в Jupyter Lab падение ядра `Kernel Died`.  
- `polars[rtcompat]` (runtime compatibility) – _толстая_ установка. Она скачивает сразу **несколько версий** движка (скомпилированных под разные наборы инструкций) и во время импорта библиотеки выбирает нужный.

:::{table} Таблица 1.3. **Пакеты Polars под разные CPU**
| Пакет                                                                        | Версия в проекте | Назначение                                                                                         |
| ---------------------------------------------------------------------------- | ---------------- | -------------------------------------------------------------------------------------------------- |
| [Polars](https://docs.pola.rs/user-guide/installation/)                      | 1.43.2           | Аналог Pandas. Мощный современный движок на Rust для _щупанья_ альтернатив (на современных CPU)    |
| [polars[rtcompat]](https://docs.pola.rs/user-guide/installation/#legacy-cpu) | 1.43.2           | На старых ПК: c автоматической поддержкой старых процессоров без AVX2 (через движок совместимости) |
:::

:::{important} Универсальность `polars[rtcompat]`
:class: dropdown
:open: true
:icon: true

На самом деле, пакет `polars[rtcompat]` – **универсален**. В него включены сразу несколько движков. При запуске на современном ПК он определит наличие AVX2 и активирует быстрый движок, а на старом процессоре переключится на режим совместимости.

**Разница только в размере:** `polars[rtcompat]` занимает больше места на диске (порядка 100 МБ) так как скачивает несколько версий библиотек.
:::

Поскольку `polars[rtcompat]` оказался **универсальным**, то в [`environment.yml`](#env-yml-file) именно он зафиксирован для установки Polars по умолчанию.

---

Окружение проекта строим на Conda. Чтобы выяснить возможность установки пакетов через `conda`, проверим их доступность в репозиториях.

:::{code} bash
# Anaconda Prompt | (base) C:\Users\YOUR_USERNAME>

conda search -c conda-forge -c defaults polars
Loading channels: done
# Name                  Version  Build             Channel
...                     ...      ...               ...
polars                  1.43.1   pyh8da0edf_0      conda-forge
polars                  1.43.2   pyh8da0edf_0      conda-forge
polars                  1.44.0   pyh8da0edf_0      conda-forge
polars                  1.44.1   pyh8da0edf_0      conda-forge
polars                  1.44.2   pyh3138b34_0      conda-forge
:::

Видим, что на современном ПК установить `polars` через `conda` можем:
- Префикс `pyh...` в колонке Build обозначает пакет типа `noarch: python` (метапакет-обертку), который не привязан к конкретной версии Python и одинаково успешно установится и на Python 3.10, и на наш 3.12.

А вот на _старом_ ПК (без AVX2) устанавливать `polars[rtcompat]` придется через `pip`.

:::{code} bash
# Anaconda Prompt | (base) C:\Users\YOUR_USERNAME>

conda search -c conda-forge -c defaults polars-runtime-compat
Loading channels: done
# Name                  Version  Build             Channel
...                     ...      ...               ...
polars-runtime-compat   1.41.2   py310haa95532_0   pkgs/main
polars-runtime-compat   1.41.2   py311haa95532_0   pkgs/main
polars-runtime-compat   1.41.2   py312haa95532_0   pkgs/main   # py312
polars-runtime-compat   1.41.2   py313haa95532_0   pkgs/main
polars-runtime-compat   1.41.2   py314haa95532_0   pkgs/main
...                     ...      ...               ...
polars-runtime-compat   1.44.1   py310h7f95213_0   conda-forge
polars-runtime-compat   1.44.1   py314h47234b9_0   conda-forge
polars-runtime-compat   1.44.2   py311hd8b5709_0   conda-forge
polars-runtime-compat   1.44.2   py314h47234b9_0   conda-forge
:::

:::{warning} Для используемой в проекте версии Python 3.12:
:class: simple text-sm
:icon: false

- Пакет совместимости (колонка Build версия `py312...`) есть только в канале `pkgs/main`[^pkgs-main]. В канале `conda-forge` версии для Python `3.12` на данный момент вообще нет.
- Доступная версия `1.41.2` в `pkgs/main` сильно устарела – в PyPI уже доступна `1.44.2`.

То есть: если устанавливать через `conda`, то необходимо добавить в установку основной канал `-c defaults`. Но использовать старую версию пакета в проекте – это шаг назад, а лишиться свежих исправлений и оптимизаций мы не хотим.

- В экосистеме `pip` (на PyPI) такой проблемы нет – там всегда лежит актуальный универсальный `wheel`-пакет, который без проблем развернется в нашем окружении под Python `3.12`.

[^pkgs-main]: Официальный репозиторий Anaconda: `defaults`.

:::

Поскольку каналы Conda отстают от релизов и не имеют нужной сборки под Python 3.12, установку `polars[rtcompat]` фиксируем через `pip`.

---

Наличие точечно различающихся окружений в принципе нормальная практика в Data Science: на слабом железе используется совместимый рантайм `polars[rtcompat]`, а на современном – максимально оптимизированный `polars`.

Поэтому при сборке окружения вручную имеем два варианта *на выбор*:

:::{code} bash
# Anaconda Prompt | C:\Users\YOUR_USERNAME>

# Вариант 1: на любых CPU -- Универсальный установщик через `pip`
# (ds-book)
pip install polars[rtcompat]

# Вариант 2: только на современных CPU с AVX2 -- через `conda`
# (base)
conda install -n ds-book --override-channels -c conda-forge polars
:::

:::{warning} Для установки в `conda` используем строгий и изолированный синтаксис:
:class: simple text-sm
:icon: false

- `-n ds-book` – запускаем команду из `(base)`, благодаря чему окружение `(ds-book)` остается холодным и Windows не блокирует его файлы.
- `--override-channels` – указываем Conda игнорировать глобальные настройки каналов в файле `.condarc`, чтобы исключить конфликты конфигураций.
:::

Работая над проектом на двух разных машинах, я использую оба сценария:
- на ПК с современным CPU работает чистый `polars` из `conda-forge`;
- на старом ПК – универсальный `polars[rtcompat]` из `pip`.

Чтобы убедиться, что библиотека установлена корректно и не уронит ядро, сразу проверим ее импорт:

:::{code} python
# Anaconda Prompt | (ds-book) C:\Users\YOUR_USERNAME>
python
>>> import polars as pl
>>> print(pl.__version__)
1.43.2
>>> exit()
:::

:::{important} Вердикт

1. Базовую инфраструктуру (Python, JupyterLab, SQLAlchemy) разворачиваем через чистый `conda-forge`.
2. Самый свежий рантайм Polars ставим через `pip`, так как официальные каналы Conda не успевают за релизами PyPI под Python 3.12.
:::

Зачем понадобятся Pandas и Polars продемонстрировал в [главе 3](#removing-duplicates).

---

(env-export)=
## 1.4. Фиксация окружения

Окружение создано, все требуемые пакеты установлены – на этом можно было бы настройку рабочего пространства завершить. Но может сложиться ситуация, когда нам понадобится созданное окружение воссоздать.

Для обеспечения воспроизводимости проекта и возможности развернуть его на любом другом компьютере (включая Linux и macOS) конфигурация окружения фиксируется в декларативном файле [`environment.yml`](#env-yml-file).

Потратим ещё какое-то количество времени и сохраним (зафиксируем) нашу работу в этот специальный файл.

- С одной стороны, поскольку `conda` создает окружения в своей системной папке `C:\Users\YOUR_USERNAME\anaconda3\envs`, нам не обязательно находиться в корне проекта. То есть можем создать файл зависимостей в любом месте, а уже потом перенести в папку проекта.
- Однако по уму создавать [`environment.yml`](#env-yml-file) лучше все-таки сразу в корне проекта. Поэтому папку проекта создадим сразу.

::::{note} Олдскульная привычка – отделять мух от котлет:
:class: dropdown
:open: true
- Системный диск `C:\` – для программ;
- Для данных (проектов) – диск `D:\`
:::{div}
:class: text-xs
Понятно, что второго диска может не быть: значит работаем с чем есть – меняем в гайде `D:\` на `C:\`
:::
::::

Поскольку мы в Windows, папку проекта можем создать через штатный Проводник. Или продолжить в терминале:

:::{code} bash
:label: env-mkdir
# Anaconda Prompt | (ds-book) C:\Users\YOUR_USERNAME>

C:\Users\YOUR_USERNAME>D:   # перейти на датадиск
D:\>cd GitHub\Books         # перейти в <родительскую папку> проекта

D:\GitHub\Books>mkdir Learning-SQL   # создать <папку проекта>
D:\GitHub\Books>cd Learning-SQL      # перейти в нее

# Anaconda Prompt | (ds-book) D:\GitHub\Books\Learning-SQL>
:::

Наконец, готовы создать _волшебный_ файл, в котором будут зафиксированы все зависимости созданного нами окружения.

В Conda существуют две команды для автоматической генерации файла зависимостей:

:::::{tab-set}
::::{tab-item} Полный слепок окружения

`--no-builds`

```bash
# Anaconda Prompt | (ds-book) D:\GitHub\Books\Learning-SQL>

conda env export --no-builds > environment.yml
```

Команда создает полный слепок (дамп) всех установленных пакетов, но **не является кроссплатформенной**, так как включает системные зависимости, специфичные исключительно для текущей ОС Windows.

Если пользователь на Linux или macOS попытается развернуть такой файл, Conda выдаст ошибку `ResolvePackageNotFound: pywin32...` и прервет установку.

:::{dropdown} Пример `--no-builds`

```yaml
name: env-test
channels:
  - conda-forge
  - defaults
  - https://repo.anaconda.com/pkgs/main
  - https://repo.anaconda.com/pkgs/r
  - https://repo.anaconda.com/pkgs/msys2
dependencies:
  - _python_abi3_support=1.0
  - anyio=4.16.0
  - argon2-cffi=25.1.0
  - argon2-cffi-bindings=26.2.0
  - arrow=1.4.0
  - asttokens=3.0.2
  - async-lru=2.5.0
  - attrs=26.1.0
  - babel=2.19.0
  - backoff=2.2.1
  - beautifulsoup4=4.15.0
  - bzip2=1.0.8
  - ca-certificates=2026.12.3
  - certifi=2026.11.20
  - cffi=2.1.1
  - charset-normalizer=3.5.3
  - colorama=0.4.6
  - comm=0.2.3
  - cpython=3.12.16
  - debugpy=1.8.22
  - defusedxml=0.7.1
  - distro=1.9.0
  - executing=2.3.0
  - fqdn=1.6.0
  - h11=0.16.0
  - h2=4.4.1
  - hpack=4.2.0
  - httpcore=1.0.9
  - httpx=0.29.0
  - hyperframe=6.1.0
  - icu=79.1
  - idna=3.22
  - importlib-metadata=10.2.0
  - ipykernel=7.4.0
  - ipython=9.19.1
  - ipython_genutils=0.2.0
  - ipython_pygments_lexers=1.2.0
  - isoduration=20.11.0
  - jedi=0.20.2
  - jinja2=3.1.6
  - json5=0.17.3
  - jsonpointer=3.12
  - jsonschema=4.26.0
  - jsonschema-specifications=2025.9.1
  - jsonschema-with-format-nongpl=4.26.0
  - jupysql=0.11.1
  - jupysql-plugin=0.4.5
  - jupyter-book=2.1.6
  - jupyter-lsp=2.3.1
  - jupyter_client=8.10.0
  - jupyter_core=5.9.1
  - jupyter_events=0.12.1
  - jupyter_server=2.21.2
  - jupyter_server_terminals=0.5.4
  - jupyterlab=4.4.7
  - jupyterlab-myst=2.7.0
  - jupyterlab_pygments=0.3.0
  - jupyterlab_server=2.29.0
  - krb5=1.22.3
  - lark=1.3.1
  - lazy-importer=0.1.0
  - libblas=3.11.0
  - libcblas=3.11.0
  - libexpat=2.11.0
  - libffi=3.7.0
  - libhwloc=2.15.0
  - libiconv=1.18
  - liblapack=3.11.0
  - liblzma=5.8.5
  - libpython=3.12.16
  - libsodium=1.0.22
  - libsqlite=3.55.0
  - libwinpthread=12.0.0.r688.g6b2176247.1
  - libxml2=2.15.4
  - libxml2-16=2.15.4
  - libzlib=1.3.2
  - llvm-openmp=23.1.7
  - markupsafe=3.0.4
  - matplotlib-inline=0.2.2
  - mistune=3.4.0
  - mkl=2026.2.1
  - monotonic=1.6
  - nbclient=0.11.0
  - nbconvert-core=7.18.0
  - nbformat=5.11.1
  - nest-asyncio2=1.7.4
  - nodejs=26.15.0
  - notebook-shim=0.2.4
  - numpy=2.5.5
  - openssl=3.6.5
  - overrides=7.7.0
  - packaging=26.4
  - pandas=3.1.2
  - pandocfilters=1.5.1
  - parso=0.8.8
  - pip=26.3.1
  - platformdirs=4.15.1
  - ploomber-core=0.2.27
  - posthog=8.17.7
  - prettytable=3.19.0
  - prometheus_client=0.27.0
  - prompt-toolkit=3.0.53
  - psutil=7.2.2
  - pure_eval=0.2.4
  - pycparser=3.12
  - pygments=2.21.0
  - pymysql=1.2.4
  - python=3.12.16
  - python-abi3=3.12
  - python-dateutil=4.0.0
  - python-fastjsonschema=2.22.3
  - python-gil=3.12.16
  - python-json-logger=4.2.0
  - python-tzdata=2026.6
  - python_abi=3.12
  - pywin32=312
  - pywinpty=3.1.2
  - pyyaml=6.0.5
  - pyzmq=27.3.0
  - referencing=0.37.0
  - requests=2.34.2
  - rfc3339-validator=0.1.4
  - rfc3986-validator=0.1.1
  - rfc3987-syntax=1.1.0
  - rpds-py=2026.9.1
  - send2trash=2.2.0
  - setuptools=84.2.1
  - six=1.17.0
  - sniffio=1.3.1
  - soupsieve=4.1.5
  - sqlalchemy=2.1.10
  - sqlglot=30.40.0
  - sqlparse=0.6.1
  - stack_data=0.6.3
  - tbb=2023.2.0
  - tcm=1.6.0
  - terminado=0.19.0
  - tk=8.6.15
  - tomli=2.5.0
  - tornado=6.6.2
  - traitlets=5.16.1
  - turbohtml=1.17.3
  - typing-extensions=4.16.0
  - typing_extensions=4.16.0
  - typing_utils=0.1.0
  - tzdata=2026e
  - ucrt=10.0.28000.0
  - uri-template=1.3.0
  - urllib3=2.8.1
  - vc=14.5
  - vc14_runtime=14.52.37029
  - vcomp14=14.52.37029
  - wcwidth=0.9.6
  - webcolors=25.10.0
  - websocket-client=1.9.2
  - wheel=0.48.0
  - winpty=0.4.3
  - yaml=0.2.7
  - zeromq=4.3.5
  - zipp=4.1.2
  - zlib=1.3.2
  - pip:
      - jupyterlab-execute-time==3.4.0
      - polars==2.2.0
      - polars-runtime-32==2.2.0
      - polars-runtime-compat==2.2.0
prefix: C:\Users\YOUR_USERNAME\anaconda3\envs\env-test

```
:::
::::
::::{tab-item} Экспорт истории явных установок

`--from-history`

```bash
# Anaconda Prompt | (ds-book) D:\GitHub\Books\Learning-SQL>

conda env export --from-history > environment.yml
```

Экспортирует только явно установленные пакеты, очищая файл от платформозависимого мусора.

Но команда **не экспортирует** зависимости из `pip` (секция `pip` просто исчезнет), **не сохраняет** версии, если они не вводились в терминале вручную и может **не включить** сторонние репозитории (такие как `conda-forge`), если они не были зафиксированы глобально.

:::{dropdown} Пример `--from-history`

```yaml
name: env-test
channels:
  - https://repo.anaconda.com/pkgs/main
  - https://repo.anaconda.com/pkgs/r
  - https://repo.anaconda.com/pkgs/msys2
dependencies:
  - pip
  - jupyter-book=2.1.6
  - jupyterlab=4.4.7
  - python=3.12
  - jupyterlab-myst=2.7.0
  - pandas
  - pymysql
  - sqlalchemy
  - jupysql
prefix: C:\Users\YOUR_USERNAME\anaconda3\envs\env-test
```
:::

::::
:::::

Независимо от выбранной команды, открываем созданный `environment.yml` (например, в [VS Code](#vscode-service-ops)) и **вручную** убираем лишнее, добавляем недостающее, корректируем, комментируем – чтобы получить чистый, понятный, завершенный конфиг[^env-from-repo], готовый к развертыванию на любой ОС: Windows, Linux или macOS.

[^env-from-repo]: Ниже не пример, а реальный файл проекта, который подгружается на сайт автоматически прямо из репозитория с помощью директивы [`literalinclude`](xref:myst-guide#docs:literalinclude). 

:::{literalinclude} ../../environment.yml
:label: env-yml-file
:filename: environment.yml
:::

Вести и версионировать `environment.yml` **вручную**, явно разделяя зависимости Conda и блок `pip` – самый надежный и профессиональный способ для реальных проектов, в принципе. Называется – декларативный подход.

---

(env-reproduce)=
## 1.5. Воспроизведение окружения 

При наличии файла `environment.yml` создание окружения на другом компьютере сводится к одной простой команде. Находясь в корне планируемого проекта в базовом окружении:

:::{code} bash
# Anaconda Prompt | (base) D:\GitHub\Books\Learning-SQL>

conda env create -f environment.yml
:::

---

(env-checklist)=
## 1.6. Краткий чек-лист

:::{code} bash
# Этап 1: создание conda-окружения (ds-book) и установка базовых пакетов
conda create --name ds-book -c conda-forge python=3.12 jupyterlab=4.4.7 ^
  pandas sqlalchemy pip -y

# Активация окружения
conda activate ds-book

# Этап 2: установка в conda инструментов верстки и коннекторов БД
conda install -c conda-forge jupyter-book=2.1.6 pymysql jupysql jupyterlab-myst=2.7.0

# Этап 3: Установка Polars через менеджер `pip`
python -m pip install polars[rtcompat]

# Фиксация окружения
conda env export --no-builds > environment.yml

# Воспроизведение окружения
conda env create -f environment.yml
:::

::::{seealso} Quick CheatSheet
:class: dropdown text-sm simple
:icon: false

Команды которые могут пригодиться при настройке окружения

:::{code} bash
# Практически НЕ используется:
# так как деактивация происходит при закрытии терминала
conda deactivate


# Полностью перезаписать `environment.yml` 
conda env export --no-builds > environment.yml
# знак `>` полностью перезаписывает файл


# -- Обновить текущее окружение-- 
# (подтянуть до состояния актуального)
conda env update -f environment.yml --prune
# `update` – добавит недостающее
# `--prune` – удалит то, чего больше нет в файле


# -- Создать окружение с другим именем --
# отличным от указанного в environment.yml
conda env create -f environment.yml -n ds-test
# флаг `-n` перекрывает имя окружения, написанное внутри файла
# `ds-test` – задать имя тестируемого окружения


# -- Просмотреть состав текущего окружения --
conda list
# Eсли в `Channel` написано `pypi`: значит пакет установлен через `pip`
# Если пусто: пакет установлен менеджером Conda из основного канала `defaults`
# Если `conda-forge`: значит пакет взят из этого сообщества


# -- Посмотреть список всех окружений --
conda env list


# -- Удалить созданное окружение --
#    находясь в базовом `(base)`
conda env remove -n ds-test
# флаг `-n` – это сокращение от слова `--name`


# -- Проверка наличия обновлений в `pip` --
# Нас интересует `Polars` – ищем его в списке
python -m pip list --outdated

# Обновление `Polars`
python -m pip install --upgrade polars[rtcompat]

# Проверить импорт внутри Python
python
>>> import polars as pl
>>> print(pl.__version__)
1.43.2
>>> exit()


# -- Установить пакет в conda-окружение (ds-book) --
# Anaconda Prompt | (ds-book) C:\Users\YOUR_USERNAME>
conda install -c conda-forge pandas

# Anaconda Prompt | (base) C:\Users\YOUR_USERNAME>
conda install -n ds-book -c conda-forge pandas

# Anaconda Prompt | (base) C:\Users\YOUR_USERNAME>
conda install -n ds-book --override-channels -c conda-forge pandas

:::
::::

---