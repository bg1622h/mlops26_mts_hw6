# Процесс

Google поиск: поиск и ранжирование веб-страниц по поисковому запросу пользователя.

## Описание

Процесс начинается с получения поискового запроса пользователя в виде текста.
Система в заранее подготовленном индексе находит набор M страниц кандидатов (допущение), M=100 000, выполняет их ранжирование по релевантности запросу
и возвращает результат в виде (допущение) K = 10 000 наиболее релевантных страниц, отсортированных по убыванию релевантности.
Список релевантных страниц передается другим процессам отвечающим за выдачу пользователю ответа на запрос и дальнейшего взаимодействия с пользователем.

## Границы и получатель результата

Рассматриваются маршрутизация обработанного запроса пользователя, основной и резервный поиск, ранжирование, передача обучающих примеров и обновление моделей. 

За рамками оставлены весь фронтенд и остальные части бэкэнда Google поиска (кроме показанных на схеме модулей), построение БД для модулей поиска и ранжирования,процесс обработки входного пользовательского запроса, фильтрация допустимых к возможной выдаче страниц.

Непосредственный получатель результата моделей — оркестратор основного модуля. Итоговый список через модуль обработки запроса получает система подготовки ответа пользователю. Конечный получатель — пользователь Google Поиска.

## Допущения

- Пайплайн работы основного модуля поиска состоит только из одной retrieval модели и одной модели ранжирования (на деле может быть несколько retrieval источников, они могут браться с разными весами и вообще могут быть разные пайплайны их объединения. Также может быть более одной стадии ранжирования для экономии ресурсов: например модель полегче ранжирует и по ее ранжированию отбирают top-P кандидатов, которых потом ранжирует тяжелая модель)
- Основной модуль для поиска использует ТОЛЬКО эмбеддинги и отдельную модель ранжирования: сначала отбираются top-M кандидатов, затем top-K результатов, где K = 10 000 и M > K. (точные цифры я точно знать не могу)
- Резервный поиск использует BM25 для поиска и ранжирования страниц.
- Предусмотрены основной и один резервный модуль поиска. При недоступности обоих модулей система передаёт сообщение о недоступности поиска.
- Модели хранятся в S3, а основной и резервный модули используют отдельные БД.
- Модели улучшаются в автоматическом пайплайне: новая версия проходит проверку на отложенной выборке перед заменой текущей продовой модели.
- Пайплайн улучшения моделей запускается регулярно по расписанию; конкретная частота запусков не зафиксирована.
- Для реализации выбраны Python и ClickHouse. Использование именно этих технологий в данном процессе Google является допущением.

## Источники и авторские решения

- [Лекции Кирилла Хрыльченко по Нейросетевым рекомендательным системам]() — общее понимание работы пайплайна рекомендательных систем и реальные примеры моделей отвечающие за определенную часть пайплайна.

## Придумано самостоятельно

Порядок организации данных,связи между модулями, наличие всего одного резервного модуля,основа работы резервного модуля, пайплайн регулярного обновления модели

Все схемы построены в [PlantUML Web Server](https://www.plantuml.com/plantuml/uml/nLZXQXHN5Fu_Jt4R-YE1JTKcXO9jiKriXIP6D2A5mZ9cft79PcQPdHL3ASIiCPLOGqJG7wKjBVs_ksPqNEFw2lU-Gf-avxjpnvozkIPZa1OXpjoPUyztldFETyxEkLRYnqbxjU5zK0-N6krQ83wRcJurCrsTYLQRKHY4oHUUD_VbTmjN5wkB2vUgimlNBevFU5vhfHus_TXV5M5K2rf1KtnwcYt6VhY2nJEd-MhJhzNguR8uyudd9VMa4OYPQJ4Nt0mQOahyi_v8l37Q-ZwKlwdRyfKSohx--qB8VVflJtNaItLVoDTqaz4R0zaLCXDgNNRflMUqjeuzkAFh7K6NgUnDgjjgGx-3rRkUDnE5YLyFWtZykh-q4eIrYXYJlp83TDdJ6tfog3R8J2RaSxfzZVF9RdUCTbnQIsv4uQclwuqaY5kdBWVBvsyryK3-BbDwCPLxigjsrOPz772yKjlmYXrwLhj5vZjgYrPJsgSFUPvZmZvQiboNBm5jg7wcovuSgCxO17DlzlfuCwwl-l5QjHxMWbl0jYiVOGDdzwaSSdvtuCDCexwqSY5gjmBjqPy4PA1ftAu8zGkztOD_z2-Z8vuIY56EAzerSv_AbA3IGf_WfcfBxHe2KW7dyOWMkZdD6Q2ay1Rq5I-Ek3KU1ylrLXAl0TaVE3utRfoGASp85m2kmVzTu09_VSI6tCzaPhrVqJw0PTMXgsqnJYyFY90720XbKpEEQksbf1w54nM3KgClSB-cVHkus0EXVS02nmKLANWoDB54XODgqy8YQDkLAJkOhIdkZWw-kYTJPij10HtZ8W5PV19a5M6nmXvd8s6MgQb2AyWQPkR88ZmPSRdwLTGEQvI-HHh3aVUY36CJuaVF4mUQCnx5IpS2IYe_YM9jXZOCYin2Kb3HhFFpcGRaHMyi8Brsa1iw3_J-3crxPQu9OuaI937uIzFM1Pl5UL2BftHyXwu6SDwE3SStbFiYYPgJyu9ku3POteCdi5fnX8h-xhk3vUPHRpXBLGDgaFaQcbkurBOkaJuLSmyl6eK3m6z5BdeGCRM9112qlXmaDu8uZnAFKnmaSJsuwJSqvypRlix6-Rd9WXCOrus5s8L_AOkZYnAcwVDpEgGFAV-tOA08WIDfhSO0Bx73QFbzpK9gQauESlEv-hDWwKjNHNJblgMio2f2mvk5gRCZeasaMZJ-4FX9EmvQSFF9uKHmfe4s_FQIikb3T40TJaFRwsdNkpbCbdu038eSpS2crYGGhJ1vilrbM5bv7AK5DZaOO89O3mKibTx9SSiP1DBXZXtQlfrmOEukWeBUJWXCfMlRvAeH5Pbf5WZQNg4bDYdTtCkVHaLlbSQtHhKH-RNStSS70WCSSc09Z4FotaIfe-imFJp5W0KD_K1DZsh3Maz6MZ6aZ3LV46TD5qmPdnLM-xGnjRfJ7-We56e7Ieo9oqngheg56fam7Xu8qz5ecXeZUhtBnEZimM39-yg9PqEmVM5nyT8LklWmyPTRduyj-Oq6JCBSLQjxiQdseHoYphJqtUEYQ-KUtR9S0qSoSysN3YHnG4eI0Wl0M52i37Ed3295wtsPcSB8CScCjHHD1MZh8_8OO_Ao9BOwwe7L6rN7nF_G-E8aqAg3aHRpv0sMBiYGppactcbuby7xRnrnHhCrDG47tyLSXfiIG1svHN2865rSK0CJSDZDXP6F8Mw2zDJY_05avxix0P3y39T5vvcFX5q10B891C1cvRtWThiw2_iiYTtDpiqSGs7_9h8GbUhokhzOJRtGNZw3QfXkH1OC1j1Tjl0HwQ8dhJjGvsASKTjE8cW7gsdSz4mAcwxX2A7H4mR6JZ8NDEIzGAuWXr3GMtgMd3y2Cm0UYvhk1wLGEug3JJWbYxZSxvVtMy9cr3WMOuavvAIW7AfjLyZ7LBQFdMN8VwJpcdGFP6NvBLKmPH9JRV0F5xeozvWQ4evt_XJXyg-y6BAid79feIr-_nczgFe2N0bkt-kuNeuzNYtJDdV7uwauNZYPQBh9CzZAKSSC73lLMm1BoX_xHlR_pkcMQh3HsgYIkzWFy8_wvIRKd6L-LE4EG8i2639KauLBUEGQ3sroBJJvDpYt6AexTF62IDtcd-H0j2PBRUQLe7OBRJRV3DMEt7Up06iiaaxVdLPB-END-MlLoxpL5_K_KJmh5ehACmzcYsJdiS73AnSMhbNdpdzp_kBi-8HtBWXhxTN6lm00)

## Файлы схем

Предлагаемые имена файлов:

| Файл                             | Содержание и просмотр |
|----------------------------------|-----------------------|
| bpmn_scheme.txt                  | BPMN схема            |
| c4_level_1_scheme.txt            | C4 Context схема      |
| c4_level_2_scheme.txt            | C4 Containers схема   |
| c4_level_3_main_module_scheme.txt | C4 Components схема   |

## Соответствие BPMN и C4

Соответствие по смыслу задач BPMN:

| Задача BPMN                                                            | Контейнер C4 |
|------------------------------------------------------------------------| --- |
| Проверить доступность базы данных страниц (основной модуль)            | Основной модуль поиска и ранжирования |
| Вызвать поисковую ML-модель для генерации кандидатов (основной модуль) | Основной модуль поиска и ранжирования |
| Вызвать ML-модель для ранжирования кандидатов (основной модуль)        | Основной модуль поиска и ранжирования |
| Проверить доступность базы данных страниц (резервный модуль)           | Резервный модуль поиска и ранжирования |
| Найти кандидатов по лексическому индексу (резервный модуль)            | Резервный модуль поиска и ранжирования |
| Вычислить BM25 score и упорядочить кандидатов (резервный модуль)       | Резервный модуль поиска и ранжирования |
| Получить ранжированный список страниц                                  | Модуль обработки запроса |
| Передать топ ранжированного списка страниц процессам подготовки ответа | Модуль обработки запроса |
| Сообщить о недоступности поискового сервиса                            | Модуль обработки запроса |
