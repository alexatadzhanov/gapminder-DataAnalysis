# ЛР7 — Gapminder: анализ развития стран

Исследование динамики продолжительности жизни в 1952–2007 гг. и её связи с ВВП на душу населения. В наборе 1704 наблюдения, 142 страны, пять континентов.

Источник: [Gapminder — CSV](https://github.com/plotly/datasets/blob/master/gapminderDataFiveYear.csv). Для проекта шесть основных полей экспортированы из локальной копии `plotly.express.data.gapminder()` (Plotly 6.5.2); значения не синтезированы. Данные не отражают современное состояние стран.

## Структура

- `data/raw_dataset.csv` — исходные данные, исключены из Git.
- `notebooks/analysis.ipynb` — полный аналитический pipeline.
- `requirements.txt` — зависимости Python.

## Результаты

Средняя по странам продолжительность жизни выросла на каждом континенте. Наибольший прирост в Азии — 24,41 года. В 2007 г. средние по Европе и Африке составили 77,65 и 54,81 года. Корреляция Пирсона между ВВП на душу населения и продолжительностью жизни за 2007 г. равна 0,679. Связь не доказывает причинность.

## Воспроизведение

Для проекта рекомендуется Python 3.13 (проверено на 3.13.5). В Windows PowerShell, после распаковки архива или клонирования опубликованного репозитория:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Если проект получен из GitHub после настройки DVC, выполните `dvc pull` с доступом к настроенному DVC-хранилищу. Если проект получен из архива, CSV уже присутствует, но необходимо выполнить первичную настройку DVC (см. ниже).

```powershell
.\.venv\Scripts\python.exe -m jupyter notebook notebooks/analysis.ipynb
```

В Jupyter выполнить Restart Kernel and Run All Cells. Для проверки из консоли:

```powershell
.\.venv\Scripts\python.exe -m jupyter nbconvert --to notebook --execute --inplace notebooks/analysis.ipynb
```

## DVC

Git хранит код и небольшие метаданные, а не версии больших исходных файлов. DVC связывает содержимое CSV с хешем в `.dvc`-файле и хранит сами данные в отдельном кеше или удалённом хранилище. Это позволяет воспроизводить анализ по конкретной версии кода и данных.

В среде сборки DVC не был установлен, поэтому первичная настройка выполняется на компьютере студента. CSV уже исключён из Git. После установки зависимостей выполнить из корня проекта:

```powershell
.\.venv\Scripts\dvc.exe init
.\.venv\Scripts\dvc.exe add data/raw_dataset.csv
git add .dvc .dvcignore data/.gitignore data/raw_dataset.csv.dvc
git commit -m "feat: track raw dataset with DVC"
```

Для демонстрации локального хранилища DVC (оно находится рядом с папкой проекта, а не внутри Git):

```powershell
.\.venv\Scripts\dvc.exe remote add --local -d labstore ../gapminder-dvc-storage
.\.venv\Scripts\dvc.exe push
```

Локальное хранилище не доступно другим компьютерам. Для полноценного `dvc pull` из нового клона нужен общий DVC remote (например, доступное преподавателю объектное или файловое хранилище); настройте его и сохраните безопасную конфигурацию без секретов, затем выполните `dvc push`.

## GitHub

Создать пустой репозиторий (без README), затем в локальном проекте выполнить:

```powershell
git remote add origin https://github.com/ВАШ_ЛОГИН/lr7-gapminder.git
git push -u origin main
```

При получении проекта из GitHub: `git clone https://github.com/ВАШ_ЛОГИН/lr7-gapminder.git`, перейти в папку, установить зависимости, выполнить `dvc pull` и запустить notebook. Локальные коммиты уже включены в архив. GitHub и DVC должны быть фактически настроены и проверены до сдачи.
