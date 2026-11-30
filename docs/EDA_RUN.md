# Запуск ноутбуков Авито

Все рабочие ноутбуки находятся в `notebooks/`. Сырые CSV хранятся в `data/`, подготовленные таблицы — в `prepared/`.

## Окружение

Проверено с Python 3.12. Для запуска всех ноутбуков установите зависимости в окружение проекта.

```bash
uv pip install --python .venv/bin/python -r requirements-eda.txt
uv pip install --python .venv/bin/python scikit-learn==1.9.1 catboost==1.2.10
```

Откройте ноутбук, выберите Python из `.venv` и выполните **Run All**. Пути к CSV работают при запуске из корня проекта и из `notebooks/`. Если Jupyter запускается из этого окружения, исследование можно выполнить командой из корня проекта.

```bash
.venv/bin/python -m nbconvert --execute --to notebook --inplace notebooks/pipeline.ipynb
```

Выводы и рисунки сохраняются в ноутбуке. `pipeline.ipynb` также сохраняет PNG в новый каталог `screenshots/<локальная дата>/eda-<время>/` в корне проекта. `data_preparation.ipynb` создаёт подготовленные таблицы из `data/`. При наличии `prepared/` модельные эксперименты можно запускать напрямую.

## Порядок и назначение

| Ноутбук | Назначение |
| --- | --- |
| [data_preparation.ipynb](../notebooks/data_preparation.ipynb) | Очистка и агрегация сырых CSV. Пересоздаёт `prepared/`. |
| [pipeline.ipynb](../notebooks/pipeline.ipynb) | Основное исследование данных. |
| [eda.ipynb](../notebooks/eda.ipynb) | Дополнительный анализ глубины чатов. |
| [pseudo_labeling_experiment.ipynb](../notebooks/pseudo_labeling_experiment.ipynb) | Поиск кандидатов, ручной просмотр и сравнение объёмов псевдоразметки. |
| [rules_then_model.ipynb](../notebooks/rules_then_model.ipynb) | Базовый каскад с порогом 0,5. |
| [cascade_preprocessing_experiment.ipynb](../notebooks/cascade_preprocessing_experiment.ipynb) | Сравнение моделей, стандартизации и ограничения крайних значений. |
| [cascade_pseudo_labels_experiment.ipynb](../notebooks/cascade_pseudo_labels_experiment.ipynb) | Добавление псевдометок по соседям в каскад. |
| [avito_messages_logistic.ipynb](../notebooks/avito_messages_logistic.ipynb) | Кластеры диалогов и логистическая регрессия. Выгружает `submission.csv` и `artifacts_messages/` в корень проекта. |
| [final_deal_model.ipynb](../notebooks/final_deal_model.ipynb) | Модель из `origin/opra` (`fba3c0ce`). Выгружает `final_model_results/submission.csv`. |
| [combined_model_comparison.ipynb](../notebooks/combined_model_comparison.ipynb) | Логистическая регрессия, CatBoost и SVM с RBF- и полиномиальным ядрами на общих разбиениях по продавцам. Сравнивает признаки, источники и объёмы псевдометок, а также отсечение 5% кандидатов через Isolation Forest. Создаёт `combined_model_results/comparison.csv`, `pseudo_label_quality.csv` и `submission.csv`. |

Первые девять ноутбуков прошли сквозной запуск из `notebooks/` в проверочной копии проекта. У обеих тестовых выгрузок проверены схема и совпадение всех 15 274 уникальных `listing_id` с исходными объявлениями. Ранние прогоны с Isolation Forest выполнены в памяти. Для повторения сравнения на единых разбиениях используйте `combined_model_comparison.ipynb`. [Итоги экспериментов](../AVITO_DEAL_EXPERIMENTS.md)

## Если Jupyter не запускается в песочнице Codex

Проверенный случай 24 ноября 2026 года:

- Симптом: `PermissionError: [Errno 1] Operation not permitted` при
  `jupyter_client.connect.find_available_port`, до выполнения ячеек.
- Выбор правильного Python и установка `ipykernel` сами по себе не устраняют
  запрет на открытие локального порта. Это ограничение запуска ядра,
  а не ошибка анализа или данных.
- Рабочее восстановление: выполнить тот же локальный запуск Jupyter с
  разрешением среды на локальные порты. При нескольких окружениях явно
  задать `kernel.json` с `argv`, указывающим на `.venv/bin/python`; временный
  kernelspec можно разместить вне глобальной конфигурации и указать через
  `JUPYTER_PATH`. Для недоступных каталогов кэша использовать временные
  `IPYTHONDIR` и `MPLCONFIGDIR`.
- Проверка восстановления: ноутбук полностью прошёл через `nbclient`,
  38 ячеек, из них 21 исполняемая, без ошибок; сохранены 18 PNG и 18
  встроенных рисунков. Формат проверен через `nbformat`, графики просмотрены.
- Пределы: разрешение портов зависит от активной среды; успешный запуск
  ядра не заменяет проверку расчётов и изображений. Эта запись не даёт
  разрешения менять глобальную конфигурацию Jupyter.

При проверке переноса все ячейки выполнили через `ipykernel.inprocess.manager.InProcessKernelManager`. Этот способ запускает ядро в процессе с проверочной программой и подходит, когда внешнее ядро не может открыть TCP- или IPC-сокет. Последовательное выполнение, таблицы и выгрузки проверены. Работа графического интерфейса Jupyter этим способом не проверяется.

При ошибке `PermissionError` на `~/.jupyter/migrated` конвертация останавливается до чтения ноутбука, даже при указании доступного `--output-dir`. HTML-превью `combined_model_comparison.ipynb` удалось получить с `JUPYTER_CONFIG_DIR`, указывающим на новый временный каталог. Эта настройка устраняет отказ на записи конфигурации. Для сквозного выполнения ячеек в среде с запретом на локальные сокеты по-прежнему подходит ядро в текущем процессе.

## Ограничения интерпретации

`is_deal` известен только для 300 проверенных объявлений. Интервалы долей
не устраняют смещение отбора; ответы опроса не равны истинной разметке.
Графики используют сведения к закрытию объявления и не являются прогнозом
на момент публикации. Необычные цены и некорректные сроки исключаются
только из соответствующих аналитических признаков; политика описана в ноутбуке.
