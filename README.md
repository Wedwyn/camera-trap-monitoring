# Мониторинг животных по снимкам с фотоловушек

Сотрудник заповедника просматривает снимки с фотоловушки. Демо показывает, как детектор помогает отобрать кадры с животными и отметить день для ручной проверки. Все результаты в [ноутбуке](camera_trap_monitoring.ipynb).

## Как устроено демо

1. Берём девять снимков камеры №100 из Caltech Camera Traps, по три за 25–27 мая 2010 года.
2. Запускаем предобученный MegaDetector V6 (YOLOv10-c) на CPU. Показываем таблицу детекций и рамки на кадрах. Учитываем детекции животных с оценкой уверенности от 0,35.
3. Считаем долю кадров с детекциями по дням. Изменение от 25 процентных пунктов отмечаем на графике и выводим сообщение о ручной проверке.

На трёх кадрах в день можно показать механику оповещения. Для выводов о численности животных нужна отдельная выборка.

## Запуск

Python 3.12. Первый запуск скачивает веса модели и девять JPEG.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=900 camera_trap_monitoring.ipynb
```

Команды запускаются из корня репозитория. Jupyter-ноутбук можно также открыть в VS Code, выбрать интерпретатор из .venv и выполнить ячейки сверху вниз.

## Источники

- [Caltech Camera Traps (LILA BC)](https://lila.science/datasets/caltech-camera-traps). Sara Beery, Grant Van Horn, Pietro Perona. *Recognition in Terra Incognita*, ECCV 2018. Данные распространяются по Community Data License Agreement — Permissive.
- [MegaDetector](https://github.com/microsoft/MegaDetector), [Sparrow Engine](https://github.com/microsoft/SPARROW-Engine) и [архив весов на Zenodo](https://zenodo.org/records/20360316). Условия использования весов приведены в архиве модели.
