##### Table of Contents  
* [Get security token](https://github.com/KosyanMedia/ota-backoffice-backend/wiki/Backoffice-API#get-security-token) 
* [Base statistics](https://github.com/KosyanMedia/ota-backoffice-backend/wiki/Backoffice-API#base-statistics)
* [Clicks statistics](https://github.com/KosyanMedia/ota-backoffice-backend/wiki/Backoffice-API#clicks-statistics)
* [Сlicks by airline](https://github.com/KosyanMedia/ota-backoffice-backend/wiki/Backoffice-API#%D0%A1licks-by-airline)
* [Directions stats](https://github.com/KosyanMedia/ota-backoffice-backend/wiki/Backoffice-API#directions-stats)
* [Directions stats by hosts](https://github.com/KosyanMedia/ota-backoffice-backend/wiki/Backoffice-API#directions-stats-by-hosts)
* [Directions stats for the period by hosts](https://github.com/KosyanMedia/ota-backoffice-backend/wiki/Backoffice-API#directions-stats-for-period-by-hosts)
* [Errors stats](https://github.com/KosyanMedia/ota-backoffice-backend/wiki/Backoffice-API#errors-stats)
* [Stats by host](https://github.com/KosyanMedia/ota-backoffice-backend/wiki/Backoffice-API#stats-by-host)
## Get security token
### Request example
`curl 'http://backoffice.aviasales.ru/api/auth' -H 'Connection: keep-alive' --data-binary '{"username": "aviasales_partner", "password": "e5ee9980510a4f50b0a99b32a1301013"}'`
### Request parameters
* username - your login
* password - md5(password)
### Response example
`{"token": "eyJhbGciOiJIUzI1NiIsImvhbjsdcCI6MTUwNzcwNTQzMywiaWF0IjoxNTA3MTAwNjMzfQ.eyJnYXRlX2lkIjozMDUsImV4cCI6IjIwMTctMTAtMTEgMTI6NDY6NDMiLCJpZCI6MTA1MywicGVybWlzc2lvbnMiOlsiQmFzaWMgUmVwb3J0cyJdfQ.WbdTky6E_ljRq8TtMe7d4TZKE82DfwRDplw1KtzctqI", "permissions": ["Basic Reports"]}`
### Response parameters
* token - you need to use it for basic auth with every API request
## Basic statistics
### Request example
`http://backoffice.aviasales.ru/api/statistics?interval=1d&from=2017-09-04&to=2017-09-07`
### Request parameters
* interval - You need to group statistics by time period. The possible values are 10min, 1h, 1d, 1m.
* from - The start date. %Y-%m-%d format.
* to - The end date. %Y-%m-%d format.
### Response example
`{"recordsFiltered": 4, "data": [{"bookings": 217, "ctr": "0.52", "zeros": "42.84", "sales": 164, "clicks": 890, "searches": 170836, "duration": "1.03", "timeouts": "0.00", "errors": "0.01", "success": "99.99", "btr": "24.38", "unique_clicks": 576, "time": "2017-09-07", "str": "18.43"}, {"bookings": 278, "ctr": "0.66", "zeros": "40.22", "sales": 194, "clicks": 1191, "searches": 179547, "duration": "1.29", "timeouts": "0.00", "errors": "0.01", "success": "99.99", "btr": "23.34", "unique_clicks": 769, "time": "2017-09-06", "str": "16.29"}, {"bookings": 219, "ctr": "0.58", "zeros": "40.35", "sales": 156, "clicks": 1024, "searches": 177079, "duration": "1.16", "timeouts": "0.00", "errors": "0.01", "success": "99.99", "btr": "21.39", "unique_clicks": 690, "time": "2017-09-05", "str": "15.23"}, {"bookings": 240, "ctr": "0.66", "zeros": "40.59", "sales": 172, "clicks": 1096, "searches": 167166, "duration": "1.17", "timeouts": "0.00", "errors": "0.04", "success": "99.96", "btr": "21.90", "unique_clicks": 717, "time": "2017-09-04", "str": "15.69"}], "recordsTotal": 4}`
### Response parameters
The response is a JSON object with the following keys:
* recordsFiltered - the number of records in response
* recordsTotal - total number of records
* data - the root key containing all records
* * bookings -  all bookings for the period 
* * ctr - click-through rate (number of clicks / number of searches)
* * zeros - the percentage of zero responses
* * sales - paid bookings count
* * clicks - clicks count
* * searches - searches count
* * duration - average response time
* * timeouts - the percentage of timeouts
* * errors - the percentage of errors
* * success - the percentage of successful responses
* * btr - booking-through rate (number of bookings / number of clicks)
* * unique_clicks - unique clicks count
* * time - the time period for which statistics are calculated
* * str - sell-through rate (number of paid bookings / number of clicks)

## Clicks statistics
### Request example
`http://backoffice.aviasales.ru/api/clicks?length=2&from=2017-09-04&to=2017-09-05`
### Request parameters
* length - number of records in response. If you want to get all records use empty value '' (example: `..length=&from=..`). 
* from - The start date. %Y-%m-%d format.
* to - The end date. %Y-%m-%d format.
### Response example
`{"recordsFiltered": 2, "recordsTotal": 2, "data": [["2017-09-05 23:13:18", "18c16hiam4", true, 6790, "m.aviasales.ru", "http://booking.example.com/search?origin=LED&detination=MOW&date1=2018-01-01&adt=1", "83.102.198.50", "LED", "MOW", "OW"], ["2017-09-05 23:07:11", "18c10erxfi", false, 13580, "iphone.aviasales.ru", "http://booking.example.com/search?origin=MOW&detination=UFA&date1=2018-01-01&date2=2018-02-01&adt=1", "83.102.198.50", "MOW, UFA", "UFA, MOW", "RT"]]}`
### Response parameters
The response is a JSON object with the following keys:
* recordsFiltered - the number of records in response
* recordsTotal - total number of records
* data - the root key containing all records.
Each record is a list of 10 values. 
* * record[0] - click datetime
* * record[1] - click id
* * record[2] - is unique
* * record[3] - proposal price for click
* * record[4] - host
* * record[5] - deeplink
* * record[6] - user ip
* * record[7] - origin
* * record[8] - destination
* * record[9] - trip type ("OW"/"RT")

## Сlicks by airline
### Request example
`http://backoffice.aviasales.ru/api/clicks_by_airline?length=1000&from=2017-09-04&to=2017-09-05`
### Request parameters
* length - number of records in response. If you want to get all records use empty value '' (example: `..length=&from=..`). 
* from - The start date. %Y-%m-%d format.
* to - The end date. %Y-%m-%d format.
### Response example
`{"data": [{"avg_str": "14.36", "total_searches": 2419464, "avg_clicks_share": "37.31", "total_paid": 1057, "clicks_by_date": [{"clicks_share": 36.228813559322, "searches": 1275908, "uniq": 2229, "ctr": 0.281446624678268, "report_date": "2017-09-05", "airline_iata": "XX", "btr": 15.4831523252576, "paid": 556, "clicks": 3591}, {"clicks_share": 38.3999188805516, "searches": 1143556, "uniq": 2339, "ctr": 0.331159995662652, "report_date": "2017-09-04", "airline_iata": "XX", "btr": 13.229469236863, "paid": 501, "clicks": 3787}], "total_uniq_clicks": 4568, "iata": "XX", "total_clicks": 7378}, {"avg_str": "14.64", "total_searches": 2419464, "avg_clicks_share": "21.45", "total_paid": 481, "clicks_by_date": [{"clicks_share": 21.4533316215175, "searches": 1275908, "uniq": 1012, "ctr": 0.130965555510272, "report_date": "2017-09-05", "airline_iata": "YY", "btr": 14.6020347097546, "paid": 244, "clicks": 1671}, {"clicks_share": 21.4456550624502, "searches": 1143556, "uniq": 971, "ctr": 0.141138693688809, "report_date": "2017-09-04", "airline_iata": "YY", "btr": 14.6840148698885, "paid": 237, "clicks": 1614}], "total_uniq_clicks": 1983, "iata": "YY", "total_clicks": 3285}, {"avg_str": "17.44", "total_searches": 2419464, "avg_clicks_share": "21.11", "total_paid": 435, "clicks_by_date": [{"clicks_share": 19.5780725587342, "searches": 1275908, "uniq": 810, "ctr": 0.0960100571514561, "report_date": "2017-09-05", "airline_iata": "ZZ", "btr": 18.6938775510204, "paid": 229, "clicks": 1225}, {"clicks_share": 22.6391605904322, "searches": 1143556, "uniq": 816, "ctr": 0.111319428169674, "report_date": "2017-09-04", "airline_iata": "ZZ", "btr": 16.1822466614297, "paid": 206, "clicks": 1273}], "total_uniq_clicks": 1626, "iata": "ZZ", "total_clicks": 2498}], "recordsFiltered": 175, "recordsTotal": 175}`
### Response parameters
The response is a JSON object with the following keys:
* recordsFiltered - the number of records in response
* recordsTotal - total number of records
* data - the root key containing all records
* * avg_str - sell-through rate (number of paid bookings/number of clicks) for chosen period
* * total_searches - total searches count for the requested period of time
* * avg_clicks_share - average clicks share value
* * total_paid - paid bookings count for the requested period of time
* * total_uniq_clicks - unique clicks count for the requested period of time
* * iata - airline iata
* * total_clicks - clicks count for the requested period of time
* * clicks_by_date - key containing metrics group by day
* * * clicks_share - clicks share value for one day
* * * searches - searches count
* * * uniq - unique clicks count
* * * ctr - clicks-through rate (number of clicks on a specific airline / number of searches)
* * * report_date - date for which statistics are calculated
* * * airline_iata - airline iata
* * * btr - booking-through rate (number of bookings on a specific airline / number of clicks on a specific airline)
* * * paid - paid bookings count for the report_date
* * * clicks - clicks count

## Directions stats
### Request example
`http://backoffice.aviasales.ru/api/directions?length=100&from=2017-09-04&to=2017-09-05`
### Request parameters
* length - number of records in the response. If you want to get all records use empty value '' (example: `..length=&from=..`). 
* from - The start date. %Y-%m-%d format.
* to - The end date. %Y-%m-%d format.
### Response example
`{"data": [["JEQ=>MOW", 12290, 11, 10, 0.0008950366151342555, 3, 0.2727272727272727, 11580, 3860.0], ["MOW<=>SNG", 8797, 14, 12, 0.001591451631237922, 1, 0.07142857142857142, 13760, 13760.0], ["GQM=>MOW", 7253, 68, 45, 0.009375430856197435, 8, 0.11764705882352941, 30520, 3815.0]], "recordsTotal": 3, "recordsFiltered": 3}`
### Response parameters
The response is a JSON object with the following keys:
* recordsFiltered - the number of records in the response
* recordsTotal - total number of records
* data - the root key containing all records.
Each record is a list of 9 values. 
* * record[0] - direction. We split OW and RT stats so `=>` means OW, '<=>' means RT.
* * record[1] - searches count
* * record[2] - clicks count
* * record[3] - unique clicks count
* * record[4] - CTR
* * record[5] - paid bookings count
* * record[6] - STR
* * record[7] - turnover in RUB
* * record[8] - average check in RUB

## Directions stats by hosts
### Request example
`http://backoffice.aviasales.ru/api/directions_by_host?length=100&from=2017-09-04&to=2017-09-05`
### Request parameters
* length - number of records in the response. If you want to get all records use empty value '' (example: `..length=&from=..`). 
* from - The start date. %Y-%m-%d format.
* to - The end date. %Y-%m-%d format.
### Response example
`{"recordsTotal": 10, "data": [["2017-09-04", "search.aviasales", "AGS=>LQN", 3482, 1063, 5, 5, 0, 0, 0], ["2017-09-05", "android.aviasales", "AGS=>LQN", 3771, 520, 6, 3, 0, 0, 0], ["2017-09-05", "android.aviasales", "VHQ<=>LQN", 4628, 375, 0, 0, 0, 0, 0], ["2017-09-05", "android.aviasales", "QSM=>LAN", 2893, 333, 7, 5, 2, 5430, 136],["2017-09-05", "wl_aviasales", "AGS=>LQN", 3771, 171, 0, 0, 0, 0, 0], ["2017-09-05", "wl_aviasales", "VHQ<=>LQN", 4628, 556, 0, 0, 0, 0, 0]["2017-09-05", "m.aviasales", "QSM=>LAN", 2893, 415, 19, 14, 2, 10320, 258]], "recordsFiltered": 10, "date_start": "2017-09-04", "date_finish": "2017-09-05"}`
### Response parameters
The response is a JSON object with the following keys:
* recordsFiltered - the number of records in the response
* recordsTotal - total number of records
* date_start - the start date
* date_finish - the end date
* data - the root key containing all records.
Each record is a list of 10 values. 
* * record[0] - date for which statistics are calculated
* * record[1] - host
* * record[2] - direction. We split OW and RT stats so `=>` means OW, '<=>' means RT.
* * record[3] - total searches count for direction (for all hosts)
* * record[4] - searches count 
* * record[5] - clicks count
* * record[6] - unique clicks count
* * record[7] - paid bookings count
* * record[8] - turnover in RUB
* * record[9] - profit in RUB

## Directions stats for the period by hosts
### Request example
`http://backoffice.aviasales.ru/api/directions_for_period?length=100&from=2017-09-04&to=2017-09-05`
### Request parameters
* length - number of records in the response. If you want to get all records use empty value '' (example: `..length=&from=..`). 
* from - The start date. %Y-%m-%d format.
* to - The end date. %Y-%m-%d format.
### Response example
`{"date_finish": "2017-09-05", "data": [["search.aviasales", "PLD=>JSG", 12290, 4127, 4, 3, 2, 8240, 206], ["iphone.aviasales", "PLD=>JSG", 12290, 3184, 3, 3, 0, 0, 0], ["m.aviasales", "PLD=>JSG", 12290, 2053, 0, 0, 0, 0, 0], ["android.aviasales", "PLD=>JSG", 12290, 1796, 1, 1, 1, 3340, 84], ["wl_aviasales", "PLD=>JSG", 12290, 868, 3, 3, 0, 0, 0], ["ipad.aviasales", "PLD=>JSG", 12290, 251, 0, 0, 0, 0, 0], ["wp.aviasales", "PLD=>JSG", 12290, 11, 0, 0, 0, 0, 0], ["search.aviasales", "JSG<=>LBQ", 8797, 3709, 10, 8, 1, 13760, 344], ["iphone.aviasales", "JSG<=>LBQ", 8797, 1762, 1, 1, 0, 0, 0], ["m.aviasales", "JSG<=>LBQ", 8797, 1342, 1, 1, 0, 0, 0], ["wl_aviasales", "JSG<=>LBQ", 8797, 1113, 1, 1, 0, 0, 0]], "recordsTotal": 127, "recordsFiltered": 127, "date_start": "2017-09-04"}`
### Response parameters
The response is a JSON object with the following keys:
* recordsFiltered - the number of records in the response
* recordsTotal - total number of records
* date_start - the start date
* date_finish - the end date
* data - the root key containing all records.
Each record is a list of 9 values. 
* * record[0] - host
* * record[1] - direction. We split OW and RT stats so `=>` means OW, '<=>' means RT.
* * record[2] - total searches count for direction (for all hosts)
* * record[3] - searches count 
* * record[4] - clicks count
* * record[5] - unique clicks count
* * record[6] - paid bookings count
* * record[7] - turnover in RUB
* * record[8] - profit in RUB

## Errors stats
### Request example
`http://backoffice.aviasales.ru/api/errors?length=100&from=2017-09-04&to=2017-09-05`
### Request parameters
* length - number of records in the response. If you want to get all records use empty value '' (example: `..length=&from=..`). 
* from - The start date. %Y-%m-%d format.
* to - The end date. %Y-%m-%d format.
### Response example
`{"recordsFiltered": 2, "data": [[null, "(<class 'tornado.gen.TimeoutError'>, TimeoutError('Timeout',))", 14, 17, 461804, "SIP1209LED200"], [null, "(<class 'KeyError'>, KeyError('W',))", 3, 17, 461804, "UFA1509AER100"]], "recordsTotal": 2, "total_searches_count": 461804, "total_errors_count": 17}`
### Response parameters
The response is a JSON object with the following keys:
* recordsFiltered - the number of records in the response
* recordsTotal - total number of records
* total_searches_count - total searches count
* total_errors_count - total errors count
* data - the root key containing all records.
Each record is a list of 9 values. 
* * record[0] - HTTP error code if it is HTTP error else null value
* * record[1] - error text
* * record[2] - specific error count
* * record[3] - total error count (sum all errors)
* * record[4] - total searches count
* * record[5] - search example

## Stats by host
This is a specific report. You need use "POST" method.
### Request example
url: `http://backoffice.aviasales.ru/api/hosts`
data: `from=2017-10-02&to=2017-10-03`
### Request parameters 
* from - The start date. %Y-%m-%d format.
* to - The end date. %Y-%m-%d format.
### Response example
`{"date_start": "2017-10-02 00:00:00", "data": [{"search_aviasales_clicks": 2241, "iphone_aviasales_btr": 18.0878879404474227, "android_aviasales_paid_bookings_profit": 1000, "android_aviasales_clicks": 174, "other_aviasales_cpc": 0.0, "android_aviasales_btr": 222.182270804577701, "ipad_aviasales_paid_bookings_profit": 427, "android_aviasales_cbc": 22, "wl_aviasales_searches": 21547, "other_aviasales_pbc": 0, "iphone_aviasales_str": 20.78951985227222589, "other_aviasales_bc": 0, "search_aviasales_searches": 5057228, "other_aviasales_cbc": 0, "m_aviasales_cbc": 14, "android_aviasales_searches": 178572, "search_aviasales_btr": 25.8094519127022224, "search_aviasales_paid_bookings_profit": 757, "iphone_aviasales_cpc": 29.1404474228202249, "other_aviasales_clicks": 1, "wl_aviasales_paid_bookings_profit": 2291, "other_aviasales_paid_bookings_profit": 0, "wl_aviasales_cpc": 11.28125, "search_aviasales_str": 21.114229750149275, "wl_aviasales_cbc": 0, "ipad_aviasales_cbc": 22, "m_aviasales_searches": 247, "wl_aviasales_str": 7.2275, "android_aviasales_cpc": 22.9022448275892098, "m_aviasales_cpc": 9.571428571428571, "ipad_aviasales_searches": 17712, "date": "2017-10-02", "ipad_aviasales_bc": 7, "m_aviasales_clicks": 198, "wl_aviasales_clicks": 222, "iphone_aviasales_bc": 50, "m_aviasales_paid_bookings_profit": 1104, "iphone_aviasales_paid_bookings_profit": 49522, "other_aviasales_searches": 1198, "wl_aviasales_pbc": 22, "other_aviasales_str": 0.0, "android_aviasales_str": 17.54022788505747, "wl_aviasales_btr": 7.2275, "wl_aviasales_bc": 22, "iphone_aviasales_searches": 288922, "search_aviasales_cpc": 27.174122487722907, "m_aviasales_pbc": 10, "other_aviasales_btr": 0.0, "search_aviasales_pbc": 72, "m_aviasales_bc": 24, "iphone_aviasales_cbc": 122, "m_aviasales_str": 5.752228075222807529, "search_aviasales_bc": 88, "ipad_aviasales_pbc": 4, "ipad_aviasales_str": 22.229, "ipad_aviasales_cpc": 225.58229, "m_aviasales_btr": 14.285714285714289, "android_aviasales_pbc": 224, "iphone_aviasales_pbc": 227, "ipad_aviasales_btr": 58.229, "ipad_aviasales_clicks": 12, "android_aviasales_bc": 59, "iphone_aviasales_clicks": 178, "search_aviasales_cbc": 19}], "recordsFiltered": 1, "recordsTotal": 1, "date_finish": "2017-10-02 23:59:59"}`
### Response parameters
The response is a JSON object with the following keys:
* recordsFiltered - the number of records in the response
* recordsTotal - total number of records
* date_start - the start date
* date_finish - the end date
* data - the root key containing all records.
Each dictionary contains stats for all possible hosts: android_aviasales, ipad_aviasales, iphone_aviasales, m_aviasales, other_aviasales, search_aviasales, wl_aviasales. 
Stats metrics:
* * searches - total searches count
* * clicks - total clicks count
* * bc - total bookings count
* * cbc - cancelled bookings count
* * pbc - paid bookings count
* * paid_bookings_profit - paid bookings profit in rub
* * cpc - cost per click (paid_bookings_profit/clicks)
* * str - paid bookings / clicks
* * btr - all bookings / clicks
