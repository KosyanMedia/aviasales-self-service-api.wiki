## Содержание
* [Deprecated endpoints](#deprecated)
* [Получение авторизационного токена /auth](#auth_token)
* [Передача токена](#use_token)
* [Базовая статистика /statistics](#statistics)
* [Детализация кликов /clicks](#clicks)
* [Статистика по кликам в разрезе авиакомпаний /airlines](#airlines)
* [Статистика по бронированиям /bookings](#bookings)
* [Статистика по направлениям /directions](#directions)
* [Статистика ошибок /errors](#errors)
* [Статистика по хостам /hosts](#hosts)
* [Дашборд /dashboard](#dashboard)
* [Рынки /markets](#markets)
* [Информация о пользователе /user_info](#user_info)
* [Список выгруженных отчётов /downloads](#downloads)
* [Отчёт с основной статистикой в виде графика /statistics/chartdata](#chartdata)
* [Уведомления /notifications](#notifications)
* [Уведомления /notifications/edit](#notifications_edit)
***
Все эндпоинты новой версии API имеют общий url: [https://backoffice.aviasales.ru/api/v2/](https://backoffice.aviasales.ru/api/v2/).

Исключение: запрос для получения авторизационного токена — для него сохранился url старой версии [https://backoffice.aviasales.ru/api/](https://backoffice.aviasales.ru/api/).
## Deprecated endpoints <a name="deprecated"></a>
* **/directions_by_host** — статистика по направлениям в разбивке по хостам. Отчёт не используется.
* **/debug** — эндпоинт не работает.
* **/contact** — технический эндпоинт для отправки писем на почту и в слак, дёргается из другого сервиса. Сейчас не работает. 
* **/notifications/create** — эндпоинт не работает. Планируется обновление всех эндпоинтов, связанных с уведомлениями. 
## Получение авторизационного токена /auth <a name="auth_token"></a> 
**Метод:** POST
### Пример запроса
https://backoffice.aviasales.ru/api/auth
### Параметры запроса
* **username** — логин.
* **password** — md5-хеш от пароля.
### Пример ответа
```json
{
 "token": "eyJhbGciOiJIUzI1NiIsImvhbjsdcCI6MTUwNzcwNTQzMywiaWF0IjoxNTA3MTAwNjMzfQ.eyJnYXRlX2lkIjozMDUsImV4cCI6IjIwMTctMTAtMTEgMTI6NDY6NDMiLCJpZCI6MTA1MywicGVybWlzc2lvbnMiOlsiQmFzaWMgUmVwb3J0cyJdfQ.WbdTky6E_ljRq8TtMe7d4TZKE82DfwRDplw1KtzctqI",
 "permissions": [
 "Basic Reports"
 ]
}
```
### Параметры ответа
* **token** — авторизационный токен.
* **permissions** — уровни доступа.
## Передача токена <a name="use_token"></a>
Полученный токен необходимо использовать для базовой аутентификации при каждом запросе к API.
Авторизация осуществляется с помощью bearer token. В поле token вводится полученный токен, prefix остаётся пустым.
При попытке отправить любой запрос без авторизации возвращается ответ:
```json
{
  "description": "Authorization header was missing",
  "error": "Authorization Required",
  "status_code": 401
}
```
### Параметры ответа
* **description** — описание ошибки.
* **error** — наименование ошибки.
* **status_code** — HTTP-код ошибки.
## Базовая статистика /statistics <a name="statistics"></a> 
**Метод:** GET
### Пример запроса
https://backoffice.aviasales.ru/api/v2/statistics?gate_id=21&from=2019-11-04&to=2019-11-07&interval=10min
### Параметры запроса
Обязательные параметры:
* **interval** — временной период для группировки данных. Возможные значения: 
  * 10min (10 минут), 
  * 1h (1 час), 
  * 1d (1 день), 
  * 1m (1 месяц).
* **from** — дата начала периода выборки данных.
* **to** — дата окончания периода выборки данных.

Необязательные параметры:
* **gate_id** — gate id партнёра.
* **length** — количество записей в ответе. 
* **start** — номер записи, с которой начнётся ответ.
* **market** — рынок, на котором работает гейт. All — для всех рынков.
### Пример ответа
```json
{
  "data": [
    {
      "zeros": "9.15",
      "bookings": 0,
      "str": "0.00",
      "success": "89.08",
      "sales": 0,
      "ctr": "0.00",
      "btr": "0.00",
      "time": "2019-11-06 18:40:00",
      "errors": "1.41",
      "searches": 568,
      "timeouts": "0.35",
      "duration": "6.84",
      "clicks": 0,

      "unique_clicks": 0
    },
 ],
  "recordsTotal": 288
}
```
### Параметры ответа
* **recordsTotal** — общее количество записей за запрошенный период.
* **data** — корневой элемент, значением которого является массив записей. Каждая запись содержит следующие значения:
  * **zeros** — количество пустых ответов.
  * **bookings** — количество всех бронирований за запрошенный период.
  * **str** — конверсия из кликов в продажи, %.
  * **success** — процент успешных ответов от общего количества поисков.
  * **sales** — количество оплаченных продаж.
  * **ctr** — конверсия из поисков в клики, %.
  * **btr** — отношение общего количества продаж к кликам, %.  
  * **time** — период времени, за который была посчитана статистика.
  * **errors** — процент ошибок от общего количества поисков.
  * **searches** — количество поисков.
  * **timeouts** — процент таймаутов от общего количества поисков.
  * **duration** — среднее время ответа на поисковый запрос.
  * **clicks** — количество кликов.
  * **unique_clicks** — количество уникальных кликов.
## Детализация кликов /clicks <a name="clicks"></a>
**Метод:** GET
### Пример запроса
https://backoffice.aviasales.ru/api/v2/clicks?length%20=10&from=2020-01-21&to=2020-01-22&sort=date&order=descend
### Параметры запроса
Обязательные параметры: 
* **from** — дата начала периода выборки данных.
* **to** — дата окончания периода выборки данных.
* **sort** — вид сортировки записей: date (по дате), price (по цене).
* **order** — порядок расположения записей с учётом сортировки: descend (по убыванию), ascend (по возрастанию).

Необязательные параметры:
* **start** — номер записи, с которой начнётся ответ.
* **length** — количество записей в ответе.
* **market** — рынок, на котором работает гейт. All — для всех рынков.
### Пример ответа
```json
{
  "data": [
    {
      "date": "2020-01-21 00:00:15",
      "id": "cqu5aa1bql1c",
      "unique": true,
      "price": 26791,
      "host": "www.aviasales.ru",
      "deeplink": "https://www.kupibilet.ru/booking/step0/Y10025JANPEECMB/WV8xMDBfMjVKQU5QRUVDTUJfZ2hlMDU2X18xNTc5NTY0MDMz:128?agent=ghe056&tag=aaa0000&marker=cqu5aa1bql1c&locale=ru",
      "ip": "2402:4000:13c2:1897:7df5:f184:6a7a:cbe9",
      "origin_0": "PEE",
      "destination_0": "CMB",
      "origin_1": null,
      "destination_1": null,
      "origin": [
        "PEE",
        null
      ],
      "destination": [
        "CMB",
        null
      ]
    },
],
  "recordsTotal": [
    [
      29946
    ]
  ]
}
```
### Параметры ответа
Ответ является JSON-объектом, содержащим следующие ключи:
* **recordsTotal** — общее количество записей за запрошенный период.
* **data** — корневой элемент, значением которого является массив записей. Каждая запись содержит следующие значения:
  * **date** — дата и время клика (по UTC).
  * **id** — уникальный идентификатор клика.
  * **unique** —  True, если клик уникальный. False, если клик не уникальный.
  * **price** — цена предложения, на которое был сделан клик (в рублях).
  * **host** — хост.
  * **deeplink** — диплинк.
  * **ip** — IP-адрес пользователя.
  * **origin_0** — iata вылета туда.
  * **destination_0** — iata прилёта туда.
  * **origin_1** — iata вылета обратно.
  * **destination_1** — iata прилёта обратно.
  * **origin** — массив значений origin_0 и origin_1.
  * **destination** — массив значений destination_0 и destination_1. 
## Статистика по кликам в разрезе авиакомпаний /airlines <a name="airlines"></a>
**Метод:** GET
### Пример запроса
https://backoffice.aviasales.ru/api/v2/airlines?length=5&from=2020-01-15&to=2020-01-22&sort=total_clicks&order=descend&iata=AD 
### Параметры запроса
Обязательные параметры:
* **from** — дата начала периода выборки данных.
* **to** — дата окончания периода выборки данных.
* **sort** — вид сортировки записей. Возможные значения: 
  * iata (iata авиакомпании),
  * total_clicks (всего кликов),
  * total_uniq_clicks (всего уникальных кликов), 
  * avg_str (средние STR),
  * avg_clicks_share (средний процент кликов).

Необязательные параметры:
* **length**— количество записей в ответе.
* **order** — порядок расположения записей с учётом сортировки: descend (по убыванию), ascend (по возрастанию).
* **gate_id** — gate id партнёра.
* **start** — номер записи, с которой начнётся ответ.
* **iata** — iata авиакомпании. 
### Пример ответа
```json
{
  "data": [
    {
      "iata": "AD",
      "clicks_by_date": [
        {
          "airline_iata": "AD",
          "report_date": "2020-01-22",
          "searches": 1444725,
          "clicks": 1,
          "uniq": 1,
          "paid": 0,
          "ctr": 6.92173250964716e-05,
          "btr": 0.0,
          "clicks_share": 0.87719298245614
        },
      ],
      "total_clicks": 2,
      "total_uniq_clicks": 2,
      "total_searches": 3683801,
      "total_paid": 0,
      "avg_str": "0.00",
      "avg_clicks_share": "0.61"
    }
  ],
  "recordsTotal": 1,
  "recordsFiltered": 1
}
```
### Параметры ответа
Ответ является JSON-объектом, содержащим следующие ключи:
* **recordsFiltered** — количество записей в ответе. Параметр возвращается, только когда в запросе был указан параметр iata.
* **recordsTotal** — общее количество записей за запрошенный период.
* **data** — корневой элемент, значением которого является массив записей. Каждая запись содержит следующие значения:  
  * **iata** — iata авиакомпании.
  * **clicks_by_date** — ключ, содержащий в себе статистику по дням: 
    * **airline_iata** — iata авиакомпании.
    * **report_date** — дата, за которую посчитана статистика.
    * **searches** — количество поисков.
    * **clicks** — количество кликов.
    * **uniq** — количество уникальных кликов.
    * **paid** — количество оплаченных бронирований.
    * **ctr** — конверсия из поисков в клики, %.
    * **btr** — отношение общего количества продаж к кликам, %.
    * **clicks_share** — процент доли кликов по авиакомпании за день.
  * **total_clicks** — общее количество кликов за выбранный период времени.
  * **total_uniq_clicks** — общее количество уникальных кликов за выбранный период времени.
  * **total_searches** — общее количество поисков за выбранный период времени.
  * **total_paid** — общее количество оплаченных продаж за выбранный период времени.
  * **avg_str** — среднее значение отношения оплаченных продаж к кликам за выбранный период времени.
  * **avg_clicks_share** — средний процент доли кликов по авиакомпании за выбранный период времени.
## Статистика по бронированиям /bookings <a name="bookings"></a>
**Метод:** GET
### Пример запроса
https://backoffice.aviasales.ru/api/v2/bookings?gate_id=7&length=10&start=0&sort=date&order=descend&market=all&booking_state=paid&from=2020-01-15&to=2020-01-22
### Параметры запроса
Обязательные параметры:
* **from** — дата начала периода выборки данных.
* **to** — дата окончания периода выборки данных.
* **booking_state** — статус бронирования. Возможные значения:
  * processing (обрабатывается), 
  * paid (оплачено), 
  * cancelled (отменено), 
  * допустимо выбрать все три статуса paid,processing,cancelled.
* **sort** — вид сортировки записей: date (по дате).
* **order** — порядок расположения записей с учётом сортировки: descend (по убыванию), ascend (по возрастанию).
* **length** — количество записей в ответе. 

Необязательные параметры:
* **gate_id** — gate id партнёра.
* **market** — рынок, на котором работает гейт. All — для всех рынков.
* **start** — номер записи, с которой начнётся ответ.
* **last_hour** — статистика за последний час: true/false.
### Пример ответа
```json
{
  "data": [
    {
      "date": "2020-01-22 23:59:00",
      "order_number": "6377760491",
      "state": "paid",
      "price": 1749,
      "host": "phone.android.aviasales.ru",
      "deeplink": "https://www.kupibilet.ru/booking/step0/Y10027JANLEDMOW/WV8xMDBfMjdKQU5MRURNT1dfZ2hlMDU2X18xNTc5NzM3MTY3:140?agent=ghe056&tag=aaa0000&marker=cr8dx7682a74&locale=ru",
      "ip": "213.87.147.176",
      "direction": "LED=>MOW"
    },
     ],
  "recordsTotal": [
    52208
  ]
}
```
### Параметры ответа
Ответ является JSON-объектом, содержащим следующие ключи:
* **recordsTotal** — общее количество записей за запрошенный период.
* **data** — корневой элемент, значением которого является массив записей. Каждая запись содержит следующие значения:  
  * **date** — дата и время бронирования (по UTC);
  * **order_number** — номер заказа;
  * **state** — статус бронирования;
  * **price** — цена (в рублях);
  * **host** — хост;
  * **deeplink** — диплинк;
  * **ip** — IP-адрес пользователя;
  * **direction** —  направление поиска. Конструируется следующим образом: {origin city iata}{=>/<=>}{destination city iata}, где origin city iata — IATA-код города вылета, destination city iata — IATA-код города прилёта, => — поиск в одну сторону, <=> — поиск туда-обратно.
## Статистика по направлениям /directions <a name="directions"></a>
**Метод:** GET
### Пример запроса 
https://backoffice.aviasales.ru/api/v2/directions?length=100&from=2020-01-04&to=2020-01-06 
### Параметры запроса
Обязательные параметры:
* **from** — дата начала периода выборки данных.
* **to** — дата окончания периода выборки данных.
* **length** — количество записей в ответе. 

Необязательные параметры:
* **sort** — вид сортировки записей. Возможные значения: 
  * direction (направление), 
  * total_searches (всего поисков),
  * total_profit (общая прибыль), 
  * str (конверсия из кликов в продажи, %), 
  * ctr (конверсия из поисков в клики, %), 
  * avg_check (средний чек),
  * total_clicks (всего кликов), 
  * total_unique_clicks (всего уникальных кликов), 
  * total_timeouts (процент таймаутов), 
  * total_paid_bookings (всего оплаченных бронирований), 
  * total_turnover (оборот продаж), 
  * total_errors (процент ошибок от общего количества поисков), 
  * total_zeros (всего пустых ответов).
* **order** — порядок расположения записей с учётом сортировки: descend (по убыванию), ascend (по возрастанию).
* **gate_id** — gate id партнёра.
* **start** — номер записи, с которой начнётся ответ.
* **market** — рынок, на котором работает гейт. All — для всех рынков.
* **page** — страница, на которой собирается статистика: AllDirections, dashboard.
### Пример ответа
```json
{
  "data": [
    {
      "avg_check": "11216.56",
      "total_errors": "0.04",
      "str": "12.66",
      "total_turnover": 661777,
      "total_timeouts": "0.10",
      "total_paid_bookings": 59,
      "ctr": "0.87",
      "total_zeros": "16.42",
      "total_searches": 53316,
      "total_clicks": 466,
      "direction": "MOW<=>AER",
      "total_profit": "26965.14",
      "total_unique_clicks": 466
    },
     ],
  "recordsTotal": [
    278264
  ]
}
```
### Параметры ответа
Ответ является JSON-объектом, содержащим следующие ключи:
* **recordsTotal** — общее количество записей за запрошенный период.
* **data** — корневой элемент, значением которого является массив записей. Каждая запись содержит следующие значения:  
  * **avg_check** — средний чек за бронирование (в рублях).
  * **total_errors** — процент ошибок от общего количества поисков.
  * **str** — конверсия из кликов в продажи, %.
  * **total_turnover** — оборот продаж (в рублях).
  * **total_timeouts** — процент таймаутов от общего количества поисков.
  * **total_paid_bookings** — всего оплаченных бронирований.
  * **ctr** — конверсия из поисков в клики, %.
  * **total_zeros** — всего пустых ответов.
  * **total_searches** — общее количество поисков за выбранный период времени.
  * **total_clicks** — общее количество кликов за выбранный период времени.
  * **direction** —  направление поиска. Конструируется следующим образом: {origin city iata}{=>/<=>}{destination city iata}, где origin city iata — IATA-код города вылета, destination city iata — IATA-код города прилёта, => — поиск в одну сторону, <=> — поиск туда-обратно.
  * **total_profit**  — общая прибыль (в рублях).
  * **total_uniq_clicks** — общее количество уникальных кликов за выбранный период времени.
## Статистика ошибок /errors <a name="errors"></a>
**Метод:** GET
### Пример запроса
https://backoffice.aviasales.ru/api/v2/errors?gate_id=37&length=10&sort=count&order=ascend&from=2020-01-16&to=2020-01-23   
### Параметры запроса
Обязательные параметры:
* **from** — дата начала периода выборки данных.
* **to** — дата окончания периода выборки данных.
* **length** — количество записей в ответе. 
* **sort** — вид сортировки записей. Возможные значения: 
  * count (количество ошибок), 
  * errors_share (процент ошибок), 
  * searches_share (процент поисков).

Необязательные параметры:
* **order** — порядок расположения записей с учётом сортировки: descend (по убыванию), ascend (по возрастанию).
* **gate_id** — gate id партнёра.
* **start** — номер записи, с которой начнётся ответ.
### Пример ответа
```json
{
  "data": [
    {
      "description": "Internal gate error",
      "error_type": "PartnerError",
      "code": 500,
      "url": null,
      "count": 15023,
      "errors_share": 68.61697268658074,
      "searches_share": 0.06991331316924737,
      "total_rows": 1512
    },
    ],
  "recordsTotal": 1512
}
```
### Параметры ответа
Ответ является JSON-объектом, содержащим следующие ключи:
* **recordsTotal** — общее количество записей за запрошенный период.
* **data** — корневой элемент, значением которого является массив записей. Каждая запись содержит следующие значения:  
  * **description** — описание ошибки.
  * **error_type** — тип ошибки. Возможные значения: PartnerError, InfrastructureError, DeltaError.
  * **code** — HTTP-код ошибки, если это серверная проблема, и null в противном случае.
  * **url** — пример поиска с ошибкой.
  * **count** — количество ошибок.
  * **errors_share** — процент ошибок.
  * **searches_share** — процент поисков.
  * **total_rows** — всего строк. Параметр неинформативный и нигде не участвует.
## Статистика по хостам /hosts <a name="hosts"></a>
**Метод:** GET
### Пример запроса:
https://backoffice.aviasales.ru/api/v2/hosts?gate_id=52&length=10&start=0&from=2020-01-16&to=2020-01-23
### Параметры запроса
Обязательные параметры:
* **from** — дата начала периода выборки данных.
* **to** — дата окончания периода выборки данных.

Необязательные параметры:
* **length** — количество записей в ответе.
* **gate_id** — gate id партнёра.
* **start** — номер записи, с которой начнётся ответ.
### Пример ответа
```json
{
  "data": {
    "android": [
      {
        "searches": 478743,
        "clicks": 3209,
        "bc": 741,
        "pbc": 644,
        "cbc": 97,
        "paid_bookings_profit": 245191,
        "date": "2020-01-16",
        "btr": 23.09,
        "str": 20.07,
        "cpc": 51.22
      },
        ]
  },
  "recordsTotal": 2
}
```
### Параметры ответа
Ответ является JSON-объектом, содержащим следующие ключи:
* **recordsTotal** — общее количество записей за запрошенный период.
* **data** — корневой элемент, значением которого является массив записей. Каждая запись содержит следующие значения:  
  * **android** — хост. Возможные значения: web, android, iphone, ipad, mobile, wl_jetradar, other. 
    * **searches** — количество поисков.
    * **clicks** — количество кликов.
    * **bc** — количество продаж.
    * **pbc** — количество оплаченных продаж.
    * **cbc** — количество отменённых продаж.
    * **paid_bookings_profit** — прибыль с оплаченных продаж в рублях.
    * **date** — дата, за которую посчитана статистика.
    * **btr** — конверсия из кликов в бронирования, %.
    * **str** — конверсия из кликов в продажи, %.
    * **cpc** — цена за клик (оплаченные продажи/клики).
## Дашборд /dashboard <a name="dashboard"></a>
**Метод:** GET
### Пример запроса:
https://backoffice.aviasales.ru/api/v2/dashboard?gate_id=14
### Параметры запроса
Для запроса параметры не требуются, вся информация берётся из токена.
### Пример ответа
```json
{
  "data": [
    {
      "gate_id": 70,
      "bookings_current_last_hour": 161,
      "bookings_previous_last_hour": 374,
      "bookings_current_yesterday": null,
      "bookings_previous_yesterday": null,
      "bookings_current_last_3days": 11479,
      "bookings_previous_last_3days": 40251,
      "avg_price_last_hour": 9449.14414414414,
      "avg_price_yesterday": 10853.2745098039,
      "avg_price_last_3days": 10475.5262347,
      "str_last_hour": null,
      "str_yesterday": null,
      "str_last_3days": 19.9384543923823,
      "clicks_current_last_hour": 1556,
      "clicks_previous_last_hour": 1465,
      "clicks_current_yesterday": 11353,
      "clicks_previous_yesterday": 12797,
      "clicks_current_last_3days": 51669,
      "clicks_previous_last_3days": 178174,
      "ctr_last_hour": 0.0,
      "ctr_yesterday": 0.698919269991658,
      "ctr_last_3days": 0.587521337432304,
      "searches_current_last_hour": 0,
      "searches_previous_last_hour": 166980,
      "searches_current_yesterday": 1624365,
      "searches_previous_yesterday": 1656754,
      "searches_current_last_3days": 8794404,
      "searches_previous_last_3days": 27213678,
      "errors_last_hour": 0.0742226912683962,
      "zeroes_last_hour": 17.4481310958285,
      "timeout_last_hour": 0.0,
      "errors_yesterday": 0.689684892250202,
      "zeroes_yesterday": 3.31249442089678,
      "timeout_yesterday": 0.624674872950353,
      "errors_last_3days": 0.0962430199931684,
      "zeroes_last_3days": 17.1015795953882,
      "timeout_last_3days": 0.0,
      "web_pessimizer": 100.0,
      "mobile_pessimizer": 100.0
    }
  ],
  "errors_last_hour": [
    {
      "code": 404,
      "count": 2
    },
    {
      "code": null,
      "count": 15
    }
  ],
  "errors_yesterday": [
    {
      "code": 404,
      "count": 10
    },
    {
      "code": null,
      "count": 536
    }
  ],
  "errors_last_3days": [
    {
      "code": 404,
      "count": 37
    },
    {
      "code": null,
      "count": 1723
    }
  ]
}
```
### Параметры ответа
* **data** — корневой элемент, значением которого является массив записей. Каждая запись содержит следующие значения:  
  * **gate_id** — gate id партнёра.
  * **bookings_current_last_hour** — количество бронирований за последний час.
  * **bookings_previous_last_hour** — количество бронирований за последний час неделю назад.
  * **bookings_current_yesterday** — количество бронирований за вчера.
  * **bookings_previous_yesterday** — количество бронирований за предыдущий день неделю назад.
  * **bookings_current_last_3days** — количество бронирований за последние три дня.
  * **bookings_previous_last_3days** — количество бронирований за последние три дня неделю назад.
  * **avg_price_last_hour** — средняя цена за последний час.
  * **avg_price_yesterday** — средняя цена за вчера.
  * **avg_price_last_3days** — средняя цена за последние три дня.
  * **str_last_hour** — str за последний час.
  * **str_yesterday** — str за вчера.
  * **str_last_3days** — str за последние три дня.
  * **clicks_current_last_hour** — количество кликов за последний час.
  * **clicks_previous_last_hour** —  количество кликов за последний час неделю назад.
  * **clicks_current_yesterday** — количество кликов за вчера.
  * **clicks_previous_yesterday** — количество кликов за предыдущий день неделю назад.
  * **clicks_current_last_3days** — количество кликов за последние три дня.
  * **clicks_previous_last_3days** — количество кликов за последние три дня неделю назад.
  * **ctr_last_hour** — ctr за последний час.
  * **ctr_yesterday** — ctr за вчера.
  * **ctr_last_3days** — ctr за последние три дня.
  * **searches_current_last_hour** — количество поисков за последний час.
  * **searches_previous_last_hour** — количество поисков за последний час неделю назад.
  * **searches_current_yesterday** — количество поисков за вчера.
  * **searches_previous_yesterday** — количество поисков за предыдущий день неделю назад.
  * **searches_current_last_3days** — количество поисков за последние три дня.
  * **searches_previous_last_3days** — количество поисков за последние три дня неделю назад.
  * **errors_last_hour** — процент ошибок за последний час.
  * **zeroes_last_hour** — процент пустых ответов за последний час.
  * **timeout_last_hour** — процент таймаутов за последний час.
  * **errors_yesterday** — процент ошибок за вчера.
  * **zeroes_yesterday** — процент пустых ответов за вчера.
  * **timeout_yesterday** — процент таймаутов за вчера.
  * **errors_last_3days** —  процент ошибок за последние три дня.
  * **zeroes_last_3days** — процент пустых ответов за последние три дня.
  * **timeout_last_3days** — процент таймаутов за последние три дня.
  * **web_pessimizer** — значения юнита pessomizer для web-трафика.
  * **mobile_pessimizer** — значения юнита pessomizer для mobile-трафика.
* **errors_last_hour** — список ошибок за последний час в виде массива записей, каждая из которых состоит из:
  * **code** — HTTP-код ошибки.
  * **count** — количество таких ошибок.
* **errors_yesterday** — список ошибок за вчера в виде массива записей, каждая из которых состоит из:
  * **code** — HTTP-код ошибки.
  * **count** — количество таких ошибок.
* **errors_last_3days** — список ошибок за три дня в виде массива записей, каждая из которых состоит из:
  * **code** — HTTP-код ошибки.
  * **count** — количество таких ошибок. 
## Рынки /markets <a name="markets"></a>
**Метод:** GET
### Пример запроса:
https://backoffice.aviasales.ru/api/v2/markets
### Параметры запроса
Для запроса параметры не требуются, вся информация берётся из токена.
### Пример ответа
Возвращает список доступных маркетов:
```json
[
  "ru",
  "ua",
  "kz",
  "by",
  "uz",
  "az",
  "kg",
  "am",
  "None",
  "in"
]
```
## Информация о пользователе /user_info <a name="user_info"></a>
**Метод:** GET
### Пример запроса:
https://backoffice.aviasales.ru/api/v2/user_info
### Параметры запроса
Для запроса параметры не требуются, вся информация берётся из токена.
### Пример ответа
```json
{
  "is_first_login": false
}
```
### Параметры ответа: 
**is_first_login** — пользователь зашёл в бэкофис впервые: true/false. Если в ответе "is_first_login": true, пользователю включится онбординг. 
## Список выгруженных отчётов /downloads <a name="downloads"></a>
**Метод:** GET
### Пример запроса
https://backoffice.aviasales.ru/api/downloads?gate_id=7&length=10&start=0
### Параметры запроса
Обязательные параметры:
* **from** — дата начала периода выборки данных.
* **to** — дата окончания периода выборки данных.

Необязательные параметры:
* **gate_id** — gate id партнёра.
* **start** — номер записи, с которой начнётся ответ.
### Пример ответа
```json
{
  "data": [
    [
      "airlines",
      "2020-01-14 08:23",
      "5.4 sec",
      "2019-12-15 to 2020-01-14",
      "796 KB",
      "Ready",
      "0c1b395c849003ede417a5d6c0e74afa"
    ],
 ]
}
```
### Параметры ответа 
* **data** — корневой элемент, значением которого является массив записей. Каждая запись содержит следующие значения:  
  * **тип отчёта**. Возможные значения: 
     * airlines, 
     * bookings,
     * conversions, 
     * clicks, 
     * all_routes, 
     * directions_by_host, 
     * feedbacks, 
     * bookings_detailed, 
     * clicks_detailed. 
  * **дата создания отчёта**.
  * **скорость создания отчёта**.
  * **интервал**.
  * **размер**.
  * **статус**. Возможные значения: ready, in_progress. 
  * **ссылка**. 
## Отчёт с основной статистикой в виде графика /statistics/chartdata <a name="chartdata"></a>
**Метод:** GET
### Пример запроса
https://backoffice.aviasales.ru/api/v2/statistics/chartdata?gate_id=6&market=all&length=9&start=0&sort=time&order=descend&interval=1h&from=2020-01-16&to=2020-01-23&metrics=Searches&compare=1w 
### Параметры запроса
Обязательные параметры:
* **compare** — с каким предыдущим периодом сравнивается. Значения: 
  * 1w (прошлая неделя), 
  * 1d (прошлый день), 
  * 1m (прошлый месяц), 
  * 1y (прошлый год).
* **metrics** — метрика. Значения параметров пишутся с прописной буквы:
  * Searches (поиски),
  * Sales (продажи), 
  * Clicks (клики), 
  * Errors (ошибки), 
  * Zeros (пустые ответы), 
  * Timeouts (таймауты), 
  * Ctr (конверсия из поисков в клики, %), 
  * Str (конверсия из кликов в продажи, %), 
  * Search_results (результаты поисков). 
* **interval** — временной период для группировки данных. Возможные значения: 
  * 1h (1 час), 
  * 1d (1 день), 
  * 1m (1 месяц).
* **from** — дата начала периода выборки данных.
* **to** — дата окончания периода выборки данных.

Необязательные параметры:
* **gate_id** — gate id партнёра.
* **sort** — вид сортировки записей: time. 
* **start** — номер записи, с которой начнётся ответ.
* **order** — порядок расположения записей с учётом сортировки: descend (по убыванию), ascend (по возрастанию).
* **length** — количество записей в ответе.
### Пример ответа
```json
{
  "data": [
    {
      "compare_to_searches": 29100,
      "time": "2020-01-20 00:00",
      "searches": 37345
    }
     ]
}
```
### Параметры ответа:
* **data** — корневой элемент, значением которого является массив записей. Каждая запись содержит следующие значения:  
  * **compare_to_searches** — количество поисков, с которым сравниваем. Параметр зависит от параметра запроса metrics. 
  * **time** — дата и время по UTC, за которые посчитана статистика.
  * **searches** — количество поисков. Параметр зависит от параметра запроса metrics. 
## Уведомления /notifications <a name="notifications"></a>
**Метод:** GET
### Пример запроса
https://backoffice.aviasales.ru/api/v2/notifications
### Параметры запроса
Для запроса параметры не требуются, вся информация берётся из токена.
### Пример ответа
```json
{
  "newNotifications": [],
  "archivedNotifications": [
    {
      "id": 902,
      "header": "Monitoring",
      "description": "Error rate is 76%",
      "checked": true,
      "deleted": false,
      "type": "error",
      "report": "errors",
      "created_at": "2018-10-04T09:28:00.762347"
      }
  ]
}
```
### Параметры ответа
* **newNotifications** — массив записей для новых уведомлений. 
* **archivedNotifications** — массив записей для уведомлений в архиве.  Каждая запись содержит следующие значения:  
  * **id** — id определённого уведомления.
  * **header** — заголовок уведомления.
  * **description** — описание уведомления, тип ошибки.
  * **checked** — отмечено ли уведомление: true/false.
  * **deleted** — удалено ли уведомление: true/false.
  * **type** — тип уведомления.
  * **report** — на какой отчёт в уведомлении генерируется ссылка. Обычно значение errors.
  * **created_at** — дата и время создания уведомления.
## Уведомления /notifications/edit <a name="notifications_edit"></a>
**Метод:** GET
### Пример запроса
https://backoffice.aviasales.ru/api/v2/notifications/edit?gate_id=80&id=477
### Параметры запроса
Обязательные параметры:
* **gate_id** — gate id партнёра.
* **id** — id определённого уведомления.
### Пример ответа
```json
{
  "status": "ok"
}
```
### Параметры ответа
**Status** — статус уведомления. Возможно только значение "ok".

