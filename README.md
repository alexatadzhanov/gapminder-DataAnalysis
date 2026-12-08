# ЛР7 — Gapminder: анализ развития стран

Исследование динамики продолжительности жизни в 1952–2007 гг. и её связи с ВВП на душу населения. В наборе 1704 наблюдения, 142 страны, пять континентов.

Источник: [Gapminder — CSV](https://github.com/plotly/datasets/blob/master/gapminderDataFiveYear.csv). Для проекта шесть основных полей экспортированы из локальной копии `plotly.express.data.gapminder()` (Plotly 6.5.2); значения не синтезированы. Данные не отражают современное состояние стран.

## Структура

- `data/raw_dataset.csv` — исходные данные, исключены из Git.
- `notebooks/analysis.ipynb` — полный аналитический pipeline.
- `requirements.txt` — зависимости Python.

## Результаты

Средняя по странам продолжительность жизни выросла на каждом континенте. Наибольший прирост в Азии — 24,41 года. В 2007 г. средние по Европе и Африке составили 77,65 и 54,81 года. Корреляция Пирсона между ВВП на душу населения и продолжительностью жизни за 2007 г. равна 0,679. Связь не доказывает причинность.

## Запуск в Windows PowerShell

Для запуска нужен Python 3.12. Выполните из папки, где хотите разместить проект:

```powershell
git clone https://github.com/alexatadzhanov/gapminder-DataAnalysis.git
cd gapminder-DataAnalysis
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$archive = Join-Path $env:TEMP "gapminder-dvc.zip"
Invoke-WebRequest "https://github.com/alexatadzhanov/gapminder-DataAnalysis/releases/download/gapminder-data-v1/gapminder-dvc.zip" -OutFile $archive
Expand-Archive -LiteralPath $archive -DestinationPath .dvc-storage -Force
.\.venv\Scripts\dvc.exe pull
.\.venv\Scripts\python.exe -m jupyter notebook notebooks/analysis.ipynb
```

В меню Kernel выберите Restart Kernel and Run All Cells. В результате появятся таблицы Pandas и SQLite и четыре графика. Средние значения по континентам рассчитаны по странам без взвешивания по населению.

## Версии данных

Git хранит ноутбук, конфигурацию и указатель `data/raw_dataset.csv.dvc`. Указатель содержит имя файла, размер и MD5. DVC использует эту сумму для поиска версии CSV в хранилище. Копия хранилища доступна в разделе Releases. После распаковки команда `dvc pull` восстанавливает рабочий CSV.

Проверка из корня проекта:

```powershell
.\.venv\Scripts\dvc.exe status
(Get-FileHash data/raw_dataset.csv -Algorithm SHA256).Hash
```

Ожидаемая SHA-256 — `CA80E5AC06489BDC4BEFE2499B3BE027BF6FD558A271FD0DC3B8E434F32CCA6D`. Для защиты можно открыть историю коммитов и журнал проверки [сохранения, восстановления и запуска ноутбука на Windows](https://github.com/alexatadzhanov/gapminder-DataAnalysis/actions/runs/48146417444).
