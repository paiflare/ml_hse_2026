# Неделя 13. Spark

[`13_Spark.ipynb`](13_Spark.ipynb) — ноутбук семинара

## О чём

PySpark на данных маркетплейса: год работы, 900 тысяч заказов и 1,7 миллиона позиций

0. Запуск Spark: драйвер, исполнители, `local[*]`
1. Данные: CSV и Parquet, схемы
2. Ленивые вычисления и план запроса (`explain`, pushdown)
3. DataFrame API
4. Spark SQL
5. Join'ы: broadcast и sort-merge
6. Оконные функции
7. UDF и pandas UDF
8. Партиции, шаффл, кэш, запись с `partitionBy`
9. MLlib: модель оттока

## Что понадобится

```
pip install pyspark pandas pyarrow matplotlib gdown
```

Spark работает в JVM, поэтому нужна Java: 17 или 21 для `pyspark` 4.x, 8, 11 или 17 для 3.5

Ноутбук проверен на Python 3.12 и Java 17 с `pyspark` 4.3.0 и 3.5.10

В Colab всё нужное обычно уже стоит

Данные (~25 МБ) скачиваются с Google Drive первой ячейкой раздела 1 и распаковываются в `data/` рядом с ноутбуком, в репозиторий они не коммитятся

Ноутбук сверяет размеры таблиц с эталоном: если что-то не совпало, удалите `data/` и скачайте архив заново

Если `gdown` не справился, скачайте [архив](https://drive.google.com/file/d/1dvVGeigDvOAWj8KHz4sGOoh6fSfSPz12/view) вручную и распакуйте в `week13/data/`
