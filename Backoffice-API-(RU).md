##### Содержание
* [Получение авторизационного токена](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(RU)#%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D1%82%D0%BE%D0%BA%D0%B5%D0%BD%D0%B0) 
* [Базовая статистика](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(RU)#%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%B0%D1%8F-%D1%81%D1%82%D0%B0%D1%82%D0%B8%D1%81%D1%82%D0%B8%D0%BA%D0%B0)
* [Детализация кликов](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(RU)#%D0%94%D0%B5%D1%82%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F-%D0%BA%D0%BB%D0%B8%D0%BA%D0%BE%D0%B2)
* [Статистика по кликам в разрезе авиакомпаний](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(RU)#%D0%A1%D1%82%D0%B0%D1%82%D0%B8%D1%81%D1%82%D0%B8%D0%BA%D0%B0-%D0%BF%D0%BE-%D0%BA%D0%BB%D0%B8%D0%BA%D0%B0%D0%BC-%D0%B2-%D1%80%D0%B0%D0%B7%D1%80%D0%B5%D0%B7%D0%B5-%D0%B0%D0%B2%D0%B8%D0%B0%D0%BA%D0%BE%D0%BC%D0%BF%D0%B0%D0%BD%D0%B8%D0%B9)
* [Статистика по направлениям](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(RU)#%D0%A1%D1%82%D0%B0%D1%82%D0%B8%D1%81%D1%82%D0%B8%D0%BA%D0%B0-%D0%BF%D0%BE-%D0%BD%D0%B0%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F%D0%BC)
* [Статистика по направлениям в разбивке по хостам (в разбивке по дням)](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(RU)#%D0%A1%D1%82%D0%B0%D1%82%D0%B8%D1%81%D1%82%D0%B8%D0%BA%D0%B0-%D0%BF%D0%BE-%D0%BD%D0%B0%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F%D0%BC-%D0%B2-%D1%80%D0%B0%D0%B7%D0%B1%D0%B8%D0%B2%D0%BA%D0%B5-%D0%BF%D0%BE-%D1%85%D0%BE%D1%81%D1%82%D0%B0%D0%BC-%D0%B2-%D1%80%D0%B0%D0%B7%D0%B1%D0%B8%D0%B2%D0%BA%D0%B5-%D0%BF%D0%BE-%D0%B4%D0%BD%D1%8F%D0%BC)
* [Статистика по направлениям в разбивке по хостам (суммарная)](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(RU)#%D0%A1%D1%82%D0%B0%D1%82%D0%B8%D1%81%D1%82%D0%B8%D0%BA%D0%B0-%D0%BF%D0%BE-%D0%BD%D0%B0%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F%D0%BC-%D0%B2-%D1%80%D0%B0%D0%B7%D0%B1%D0%B8%D0%B2%D0%BA%D0%B5-%D0%BF%D0%BE-%D1%85%D0%BE%D1%81%D1%82%D0%B0%D0%BC-%D1%81%D1%83%D0%BC%D0%BC%D0%B0%D1%80%D0%BD%D0%B0%D1%8F)
* [Статистика ошибок](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(RU)#%D0%A1%D1%82%D0%B0%D1%82%D0%B8%D1%81%D1%82%D0%B8%D0%BA%D0%B0-%D0%BE%D1%88%D0%B8%D0%B1%D0%BE%D0%BA)
* [Статистика по хостам](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(RU)#%D0%A1%D1%82%D0%B0%D1%82%D0%B8%D1%81%D1%82%D0%B8%D0%BA%D0%B0-%D0%BF%D0%BE-%D1%85%D0%BE%D1%81%D1%82%D0%B0%D0%BC)
## Получение токена
### Пример запроса
`curl 'https://backoffice.aviasales.ru/api/auth' -H 'Connection: keep-alive' --data-binary '{"username": "aviasales_partner", "password": "e5ee9980510a4f50b0a99b32a1301013"}'`
### Параметры запроса
* username - Логин
* password - md5-хеш от пароля
### Пример ответа
`{"token": "eyJhbGciOiJIUzI1NiIsImvhbjsdcCI6MTUwNzcwNTQzMywiaWF0IjoxNTA3MTAwNjMzfQ.eyJnYXRlX2lkIjozMDUsImV4cCI6IjIwMTctMTAtMTEgMTI6NDY6NDMiLCJpZCI6MTA1MywicGVybWlzc2lvbnMiOlsiQmFzaWMgUmVwb3J0cyJdfQ.WbdTky6E_ljRq8TtMe7d4TZKE82DfwRDplw1KtzctqI", "permissions": ["Basic Reports"]}`
### Параметры ответа
* token - необходимо использовать полученный токен для базовой аутентификации при каждом запросе к API
## Базовая статистика
### Пример запроса
`https://backoffice.aviasales.ru/api/statistics?interval=1d&from=2017-09-04&to=2017-09-07`
### Параметры запроса
* interval - Обязательный параметр, определяющий временной период для группировки данных. Возможные значения - 10min, 1h, 1d, 1m (10 минут, 1 час, 1 день, 1 месяц).
* from - Дата начала периода выборки данных
* to - Дата окончания периода выборки данных
### Пример ответа
`{"recordsFiltered": 4, "data": [{"bookings": 217, "ctr": "0.52", "zeros": "42.84", "sales": 164, "clicks": 890, "searches": 170836, "duration": "1.03", "timeouts": "0.00", "errors": "0.01", "success": "99.99", "btr": "24.38", "unique_clicks": 576, "time": "2017-09-07", "str": "18.43"}, {"bookings": 278, "ctr": "0.66", "zeros": "40.22", "sales": 194, "clicks": 1191, "searches": 179547, "duration": "1.29", "timeouts": "0.00", "errors": "0.01", "success": "99.99", "btr": "23.34", "unique_clicks": 769, "time": "2017-09-06", "str": "16.29"}, {"bookings": 219, "ctr": "0.58", "zeros": "40.35", "sales": 156, "clicks": 1024, "searches": 177079, "duration": "1.16", "timeouts": "0.00", "errors": "0.01", "success": "99.99", "btr": "21.39", "unique_clicks": 690, "time": "2017-09-05", "str": "15.23"}, {"bookings": 240, "ctr": "0.66", "zeros": "40.59", "sales": 172, "clicks": 1096, "searches": 167166, "duration": "1.17", "timeouts": "0.00", "errors": "0.04", "success": "99.96", "btr": "21.90", "unique_clicks": 717, "time": "2017-09-04", "str": "15.69"}], "recordsTotal": 4}`
### Параметры ответа
Ответ является JSON-объектом, содержащим следующие ключи:
* recordsFiltered - Количество записей в ответе
* recordsTotal - Общее количество записей за запрошенный период
* data - Корневой элемент, значением которого является массив записей.
Каждая запись содержит следующие значения:
* * bookings -  Количество всех бронирований за запрошенный период
* * ctr - Отношение кликов к поискам, %
* * zeros - Количество пустых ответов
* * sales - Количество оплаченных продаж
* * clicks - Количество кликов
* * searches - Количество поисков
* * duration - Среднее время ответа на поисковый запрос
* * timeouts - Процент таймаутов от общего количества поисков
* * errors - Процент ошибок от общего количества поисков
* * success - Процент успешных ответов от общего количества поисков
* * btr - Отношение общего количества продаж к кликам, %
* * unique_clicks - Количество уникальных кликов
* * time - Период времени, за который статистика была посчитана
* * str - Отношение оплаченных продаж к кликам, %

## Детализация кликов
### Пример запроса
`https://backoffice.aviasales.ru/api/clicks?length=2&from=2017-09-04&to=2017-09-05`
### Параметры запроса
* length - Количество записей  в ответе. Если вы хотите выбрать все записи за период, используйте пустую строку в качестве значения параметра ''. (пример: `..length=&from=..`). 
* from - Дата начала периода выборки данных
* to - Дата окончания периода выборки данных
### Пример ответа
`{"recordsFiltered": 2, "recordsTotal": 2, "data": [["2017-09-05 23:13:18", "18c16hiam4", true, 6790, "m.aviasales.ru", "http://booking.example.com/search?origin=LED&detination=MOW&date1=2018-01-01&adt=1", "83.102.198.50", "LED", "MOW", "OW"], ["2017-09-05 23:07:11", "18c10erxfi", false, 13580, "iphone.aviasales.ru", "http://booking.example.com/search?origin=MOW&detination=UFA&date1=2018-01-01&date2=2018-02-01&adt=1", "83.102.198.50", "MOW, UFA", "UFA, MOW", "RT"]]}`
### Параметры ответа
Ответ является JSON-объектом, содержащим следующие ключи:
* recordsFiltered - Количество записей в ответе
* recordsTotal - Общее количество записей за запрошенный период
* data - Корневой элемент, значением которого является массив записей со нижеследующими значениями
Каждая запись содержит 10 значений:
* * record[0] - Дата и время клика
* * record[1] - Уникальный идентификатор клика
* * record[2] - True - если клик уникальный. False - если клик не уникальный.
* * record[3] - Цена предложения, на которое был сделан клик.
* * record[4] - Хост
* * record[5] - Диплинк
* * record[6] - IP-адрес пользователя
* * record[7] - iata вылета
* * record[8] - iata прилёта
* * record[9] - "OW" -  если перелёт в одну сторону. "RT" - если перелёт туда и обратно.

## Статистика по кликам в разрезе авиакомпаний
### Пример запроса
`https://backoffice.aviasales.ru/api/clicks_by_airline?length=1000&from=2017-09-04&to=2017-09-05`
### Параметры запроса
* length - Количество записей  в ответе. Если вы хотите выбрать все записи за период, используйте пустую строку в качестве значения параметра ''. (пример: `..length=&from=..`). 
* from - Дата начала периода выборки данных
* to - Дата окончания периода выборки данных
### Пример ответа
`{"data": [{"avg_str": "14.36", "total_searches": 2419464, "avg_clicks_share": "37.31", "total_paid": 1057, "clicks_by_date": [{"clicks_share": 36.228813559322, "searches": 1275908, "uniq": 2229, "ctr": 0.281446624678268, "report_date": "2017-09-05", "airline_iata": "XX", "btr": 15.4831523252576, "paid": 556, "clicks": 3591}, {"clicks_share": 38.3999188805516, "searches": 1143556, "uniq": 2339, "ctr": 0.331159995662652, "report_date": "2017-09-04", "airline_iata": "XX", "btr": 13.229469236863, "paid": 501, "clicks": 3787}], "total_uniq_clicks": 4568, "iata": "XX", "total_clicks": 7378}, {"avg_str": "14.64", "total_searches": 2419464, "avg_clicks_share": "21.45", "total_paid": 481, "clicks_by_date": [{"clicks_share": 21.4533316215175, "searches": 1275908, "uniq": 1012, "ctr": 0.130965555510272, "report_date": "2017-09-05", "airline_iata": "YY", "btr": 14.6020347097546, "paid": 244, "clicks": 1671}, {"clicks_share": 21.4456550624502, "searches": 1143556, "uniq": 971, "ctr": 0.141138693688809, "report_date": "2017-09-04", "airline_iata": "YY", "btr": 14.6840148698885, "paid": 237, "clicks": 1614}], "total_uniq_clicks": 1983, "iata": "YY", "total_clicks": 3285}, {"avg_str": "17.44", "total_searches": 2419464, "avg_clicks_share": "21.11", "total_paid": 435, "clicks_by_date": [{"clicks_share": 19.5780725587342, "searches": 1275908, "uniq": 810, "ctr": 0.0960100571514561, "report_date": "2017-09-05", "airline_iata": "ZZ", "btr": 18.6938775510204, "paid": 229, "clicks": 1225}, {"clicks_share": 22.6391605904322, "searches": 1143556, "uniq": 816, "ctr": 0.111319428169674, "report_date": "2017-09-04", "airline_iata": "ZZ", "btr": 16.1822466614297, "paid": 206, "clicks": 1273}], "total_uniq_clicks": 1626, "iata": "ZZ", "total_clicks": 2498}], "recordsFiltered": 175, "recordsTotal": 175}`
### Параметры ответа
Ответ является JSON-объектом, содержащим следующие ключи:
* recordsFiltered - Количество записей в ответе
* recordsTotal - Общее количество записей за запрошенный период
* data - Корневой элемент, значением которого является массив записей.
Каждая запись содержит следующие значения:
* * avg_str - Усреднённое значение отношения оплаченных продаж к кликам за выбранный период времени
* * total_searches - Общее количество поисков за выбранный период времени
* * avg_clicks_share - Средний процент доли кликов по авиакомпании за выбранный период времени
* * total_paid - Общее количество оплаченных продаж за выбранный период времени
* * total_uniq_clicks - Общее количество уникальных кликов за выбранный период времени
* * iata - iata авиакомпании
* * total_clicks - Общее количество кликов за выбранный период времени
* * clicks_by_date - Ключ, содержащий в себе статистику по дням
* * * clicks_share - Процент доли кликов по авиакомпании за день
* * * searches - Количество поисков
* * * uniq - Количество уникальных кликов
* * * ctr - Отношение кликов  на конкретную авиакомпанию к поискам, % 
* * * report_date - Дата, за которую посчитана статистика
* * * airline_iata - iata авиакомпании
* * * btr - Отношение общего количества продаж к кликам, % 
* * * paid - Количество оплаченных бронирований
* * * clicks - Количество кликов

## Статистика по направлениям
### Пример запроса
`https://backoffice.aviasales.ru/api/directions?length=100&from=2017-09-04&to=2017-09-05`
### Параметры запроса
* length - Количество записей  в ответе. Если вы хотите выбрать все записи за период, используйте пустую строку в качестве значения параметра ''. (пример: `..length=&from=..`). 
* from - Дата начала периода выборки данных
* to - Дата окончания периода выборки данных
### Пример ответа
`{"data": [["JEQ=>MOW", 12290, 11, 10, 0.0008950366151342555, 3, 0.2727272727272727, 11580, 3860.0], ["MOW<=>SNG", 8797, 14, 12, 0.001591451631237922, 1, 0.07142857142857142, 13760, 13760.0], ["GQM=>MOW", 7253, 68, 45, 0.009375430856197435, 8, 0.11764705882352941, 30520, 3815.0]], "recordsTotal": 3, "recordsFiltered": 3}`
### Параметры ответа
Ответ является JSON-объектом, содержащим следующие ключи:
* recordsFiltered - Количество записей в ответе
* recordsTotal - Общее количество записей за запрошенный период
* data - Корневой элемент, значением которого является массив записей.
Каждая запись содержит 9 значений:
* * record[0] - Направление. Мы разделяем данные по поискам в одну сторону (=>) и по поискам туда-обратно (<=>).
* * record[1] - Количество поисков
* * record[2] - Количество кликов
* * record[3] - Количество уникальных кликов
* * record[4] - CTR - Отношение кликов к поискам, %
* * record[5] - Количество оплаченных продаж
* * record[6] - STR - Отношение оплаченных продаж к кликам, %
* * record[7] - Оборот в рублях
* * record[8] - Средний чек в рублях

## Статистика по направлениям в разбивке по хостам (в разбивке по дням)
### Пример запроса
`https://backoffice.aviasales.ru/api/directions_by_host?length=100&from=2017-09-04&to=2017-09-05`
### Параметры запроса
* length - Количество записей  в ответе. Если вы хотите выбрать все записи за период, используйте пустую строку в качестве значения параметра ''. (пример: `..length=&from=..`). 
* from - Дата начала периода выборки данных
* to - Дата окончания периода выборки данных
### Пример ответа
`{"recordsTotal": 10, "data": [["2017-09-04", "search.aviasales", "AGS=>LQN", 3482, 1063, 5, 5, 0, 0, 0], ["2017-09-05", "android.aviasales", "AGS=>LQN", 3771, 520, 6, 3, 0, 0, 0], ["2017-09-05", "android.aviasales", "VHQ<=>LQN", 4628, 375, 0, 0, 0, 0, 0], ["2017-09-05", "android.aviasales", "QSM=>LAN", 2893, 333, 7, 5, 2, 5430, 136],["2017-09-05", "wl_aviasales", "AGS=>LQN", 3771, 171, 0, 0, 0, 0, 0], ["2017-09-05", "wl_aviasales", "VHQ<=>LQN", 4628, 556, 0, 0, 0, 0, 0]["2017-09-05", "m.aviasales", "QSM=>LAN", 2893, 415, 19, 14, 2, 10320, 258]], "recordsFiltered": 10, "date_start": "2017-09-04", "date_finish": "2017-09-05"}`
### Параметры ответа
Ответ является JSON-объектом, содержащим следующие ключи:
* recordsFiltered - Количество записей в ответе
* recordsTotal - Общее количество записей за запрошенный период
* date_start -  Дата начала периода выборки данных
* date_finish - Дата окончания периода выборки данных
* data - Корневой элемент, значением которого является массив записей.
Каждая запись содержит 10 значений:
* * record[0] - Дата, за которую посчитана статистика
* * record[1] - Хост
* * record[2] - Направление. Мы разделяем данные по поискам в одну сторону (=>) и по поискам туда-обратно (<=>).
* * record[3] - Количество поисков по направлению (по всем хостам)
* * record[4] - Количество поисков по направлению для конкретного хоста
* * record[5] - Количество кликов
* * record[6] - Количество уникальных кликов
* * record[7] - Количество оплаченных продаж
* * record[8] - Оборот в рублях
* * record[9] - Профит в рублях

## Статистика по направлениям в разбивке по хостам (суммарная)
### Пример запроса
`https://backoffice.aviasales.ru/api/directions_for_period?length=100&from=2017-09-04&to=2017-09-05`
### Параметры запроса
* length - Количество записей  в ответе. Если вы хотите выбрать все записи за период, используйте пустую строку в качестве значения параметра ''. (пример: `..length=&from=..`). 
* from - Дата начала периода выборки данных
* to - Дата окончания периода выборки данных
### Пример ответа
`{"date_finish": "2017-09-05", "data": [["search.aviasales", "PLD=>JSG", 12290, 4127, 4, 3, 2, 8240, 206], ["iphone.aviasales", "PLD=>JSG", 12290, 3184, 3, 3, 0, 0, 0], ["m.aviasales", "PLD=>JSG", 12290, 2053, 0, 0, 0, 0, 0], ["android.aviasales", "PLD=>JSG", 12290, 1796, 1, 1, 1, 3340, 84], ["wl_aviasales", "PLD=>JSG", 12290, 868, 3, 3, 0, 0, 0], ["ipad.aviasales", "PLD=>JSG", 12290, 251, 0, 0, 0, 0, 0], ["wp.aviasales", "PLD=>JSG", 12290, 11, 0, 0, 0, 0, 0], ["search.aviasales", "JSG<=>LBQ", 8797, 3709, 10, 8, 1, 13760, 344], ["iphone.aviasales", "JSG<=>LBQ", 8797, 1762, 1, 1, 0, 0, 0], ["m.aviasales", "JSG<=>LBQ", 8797, 1342, 1, 1, 0, 0, 0], ["wl_aviasales", "JSG<=>LBQ", 8797, 1113, 1, 1, 0, 0, 0]], "recordsTotal": 127, "recordsFiltered": 127, "date_start": "2017-09-04"}`
### Параметры ответа
Ответ является JSON-объектом, содержащим следующие ключи:
* recordsFiltered - Количество записей в ответе
* recordsTotal - Общее количество записей за запрошенный период
* date_start -  Дата начала периода выборки данных
* date_finish - Дата окончания периода выборки данных
* data - Корневой элемент, значением которого является массив записей.
Каждая запись содержит 9 значений:
* * record[0] - Хост
* * record[1] - Направление. Мы разделяем данные по поискам в одну сторону (=>) и по поискам туда-обратно (<=>).
* * record[2] - Количество поисков по направлению (по всем хостам)
* * record[3] - Количество поисков по направлению для конкретного хоста
* * record[4] - Количество кликов
* * record[5] - Количество уникальных кликов
* * record[6] - Количество оплаченных продаж
* * record[7] - Оборот в рублях
* * record[8] - Профит в рублях

## Статистика ошибок
### Пример запроса
`https://backoffice.aviasales.ru/api/errors?length=100&from=2017-09-04&to=2017-09-05`
### Параметры запроса
* length - Количество записей  в ответе. Если вы хотите выбрать все записи за период, используйте пустую строку в качестве значения параметра ''. (пример: `..length=&from=..`). 
* from - Дата начала периода выборки данных
* to - Дата окончания периода выборки данных
### Пример ответа
`{"recordsFiltered": 2, "data": [[null, "(<class 'tornado.gen.TimeoutError'>, TimeoutError('Timeout',))", 14, 17, 461804, "SIP1209LED200"], [null, "(<class 'KeyError'>, KeyError('W',))", 3, 17, 461804, "UFA1509AER100"]], "recordsTotal": 2, "total_searches_count": 461804, "total_errors_count": 17}`
### Параметры ответа
Ответ является JSON-объектом, содержащим следующие ключи:
* recordsFiltered - Количество записей в ответе
* recordsTotal - Общее количество записей за запрошенный период
* date_start -  Дата начала периода выборки данных
* date_finish - Дата окончания периода выборки данных
* data - Корневой элемент, значением которого является массив записей.
Каждая запись содержит 9 значений:
* * record[0] - HTTP код ошибки, если это серверная проблема, и null в противном случае
* * record[1] - Текст ошибки
* * record[2] - Количество ошибок конкретного типа
* * record[3] - Количество ошибок
* * record[4] - Количество поисков
* * record[5] - Пример поиска с ошибкой

## Статистика по хостам
Это специфический отчёт. Для него необходимо использовать метод "POST".
### Пример запроса
url: `https://backoffice.aviasales.ru/api/hosts`
data: `from=2017-10-02&to=2017-10-03`
### Параметры запроса
* from - Дата начала периода выборки данных
* to - Дата окончания периода выборки данных
### Пример ответа
`{"date_start": "2017-10-02 00:00:00", "data": [{"search_aviasales_clicks": 2241, "iphone_aviasales_btr": 18.0878879404474227, "android_aviasales_paid_bookings_profit": 1000, "android_aviasales_clicks": 174, "other_aviasales_cpc": 0.0, "android_aviasales_btr": 222.182270804577701, "ipad_aviasales_paid_bookings_profit": 427, "android_aviasales_cbc": 22, "wl_aviasales_searches": 21547, "other_aviasales_pbc": 0, "iphone_aviasales_str": 20.78951985227222589, "other_aviasales_bc": 0, "search_aviasales_searches": 5057228, "other_aviasales_cbc": 0, "m_aviasales_cbc": 14, "android_aviasales_searches": 178572, "search_aviasales_btr": 25.8094519127022224, "search_aviasales_paid_bookings_profit": 757, "iphone_aviasales_cpc": 29.1404474228202249, "other_aviasales_clicks": 1, "wl_aviasales_paid_bookings_profit": 2291, "other_aviasales_paid_bookings_profit": 0, "wl_aviasales_cpc": 11.28125, "search_aviasales_str": 21.114229750149275, "wl_aviasales_cbc": 0, "ipad_aviasales_cbc": 22, "m_aviasales_searches": 247, "wl_aviasales_str": 7.2275, "android_aviasales_cpc": 22.9022448275892098, "m_aviasales_cpc": 9.571428571428571, "ipad_aviasales_searches": 17712, "date": "2017-10-02", "ipad_aviasales_bc": 7, "m_aviasales_clicks": 198, "wl_aviasales_clicks": 222, "iphone_aviasales_bc": 50, "m_aviasales_paid_bookings_profit": 1104, "iphone_aviasales_paid_bookings_profit": 49522, "other_aviasales_searches": 1198, "wl_aviasales_pbc": 22, "other_aviasales_str": 0.0, "android_aviasales_str": 17.54022788505747, "wl_aviasales_btr": 7.2275, "wl_aviasales_bc": 22, "iphone_aviasales_searches": 288922, "search_aviasales_cpc": 27.174122487722907, "m_aviasales_pbc": 10, "other_aviasales_btr": 0.0, "search_aviasales_pbc": 72, "m_aviasales_bc": 24, "iphone_aviasales_cbc": 122, "m_aviasales_str": 5.752228075222807529, "search_aviasales_bc": 88, "ipad_aviasales_pbc": 4, "ipad_aviasales_str": 22.229, "ipad_aviasales_cpc": 225.58229, "m_aviasales_btr": 14.285714285714289, "android_aviasales_pbc": 224, "iphone_aviasales_pbc": 227, "ipad_aviasales_btr": 58.229, "ipad_aviasales_clicks": 12, "android_aviasales_bc": 59, "iphone_aviasales_clicks": 178, "search_aviasales_cbc": 19}], "recordsFiltered": 1, "recordsTotal": 1, "date_finish": "2017-10-02 23:59:59"}`
### Параметры ответа
Ответ является JSON-объектом, содержащим следующие ключи:
* recordsFiltered - Количество записей в ответе
* recordsTotal - Общее количество записей за запрошенный период
* date_start -  Дата начала периода выборки данных
* date_finish - Дата окончания периода выборки данных
* data - Корневой элемент, значением которого является массив записей.
Каждая запись содержит статистику по  всем возможным хостам:android_aviasales, ipad_aviasales, iphone_aviasales, m_aviasales, other_aviasales, search_aviasales, wl_aviasales. 
Stats metrics:
* * date - Дата, за которую посчитана статистика
* * searches - Количество поисков
* * clicks - Количество кликов
* * bc - Количество продаж
* * cbc - Количество отменённых продаж
* * pbc - Количество оплаченных продаж
* * paid_bookings_profit - Профит с оплаченных продаж в рублях
* * cpc - Цена за клик (оплаченные продажи/клики)
* * str - Отношение оплаченных продаж к кликам, %
* * btr - Отношение всех продаж к кликам, % 
