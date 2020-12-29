## Table of Contents
* [Deprecated endpoints](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#deprecated-endpoints)
* [Get security token](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#get-security-token)
* [Use security token](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#use-security-token)
* [Basic statistics](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#basic-statistics)
* [Clicks stats](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#clicks-stats)
* [Clicks by airline](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#clicks-by-airline)
* [Bookings stats](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#bookings-stats)
* [Directions stats](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#directions-stats)
* [Dynamic Auction stats](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#dynamic-auction-stats)
* [Errors stats](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#errors-stats)
* [Hosts stats](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#hosts-stats) 
* [Dashboard](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#dashboard)
* [Markets](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#markets)
* [User info](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#user-info)
* [Downloads](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#downloads)
* [Basic statistics in chart](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#basic-statistics-in-chart)
* [Notifications](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#notifications)
* [Edit notifications](https://github.com/KosyanMedia/aviasales-self-service-api/wiki/Backoffice-API-(EN)#edit-notifications)
* [Feedbacks stats](#feedbacks)
* [Filtered Airlines Report](#airlines_productivity)
## Deprecated endpoints
* **/directions_by_host** — directions stats by hosts. The report is deprecated.
* **/debug** — the endpoint does not work at the moment.
* **/contact** — technical endpoint from the external service, used for sending emails and slack texts. Does not work at the moment.
* **/notifications/create** — does not work at the moment. We are planning to update all the notifications endpoints.
## Get security token
**Path:**  /auth

**Method:** POST
### Request example
https://backoffice.aviasales.ru/api/auth
### Request parameters
* **username** — your login.
* **password** — md5 (password).
### Response example
```json
{
 "token": "eyJhbGciOiJIUzI1NiIsImvhbjsdcCI6MTUwNzcwNTQzMywiaWF0IjoxNTA3MTAwNjMzfQ.eyJnYXRlX2lkIjozMDUsImV4cCI6IjIwMTctMTAtMTEgMTI6NDY6NDMiLCJpZCI6MTA1MywicGVybWlzc2lvbnMiOlsiQmFzaWMgUmVwb3J0cyJdfQ.WbdTky6E_ljRq8TtMe7d4TZKE82DfwRDplw1KtzctqI",
 "permissions": [
 "Basic Reports"
 ]
}
```
### Response parameters
* **token** — security token.
* **permissions** — user permissions.
## Use security token
You need to use your security token for basic authentication with every API request. Enter your token as a bearer token without prefix. 

If a request does not contain a proper token, the following response returns: 
```json
{
  "description": "Authorization header was missing",
  "error": "Authorization Required",
  "status_code": 401
}
```
### Response parameters
* **description** — error description.
* **error** — error name.
* **status_code** — HTTP status code.

## Basic statistics
**Path:**  /statistics

**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/v2/statistics?gate_id=21&from=2020-03-25&to=2020-03-25&interval=10d
### Request parameters
Required parameters:
* **interval** — grouping statistics by time period. The possible values are 
  * 10min,
  * 1h,
  * 1d,
  * 1m.
* **from** — the start date. %Y-%m-%d format.
* **to** — the end date. %Y-%m-%d format.

Optional parameters:
* **gate_id** — partner id.
* **length** — number of records in response. 
* **start** — record number which starts the response. 
* **market** — market where the partner operates. If you want to get all markets, use “All” value.
### Response example
```json
{
  "data": [
    {
      "timeouts": "0.56",
      "zeros": "13.93",
      "sales": 4769,
      "errors": "0.04",
      "duration": "3.95",
      "str": "23.28",
      "success": "85.48",
      "unique_clicks": 15372,
      "btr": "25.26",
      "time": "2020-03-25",
      "productivity": "0.95",
      "ctr": "1.34",
      "clicks": 20482,
      "searches": 1531858,
      "bookings": 5174
    },
 ],
  "recordsTotal": 288
}
```
### Response parameters
The response is a JSON object with the following keys:
* **recordsTotal** — total number of records.
* **data** — the root key containing all records. Each record is a list of values:
  * **zeros** — zero responses share.
  * **bookings**  — all bookings for the period.
  * **str** — sell-through rate (number of paid bookings / number of clicks).
  * **success** — successful responses share.
  * **sales** — paid bookings count.
  * **ctr** — click-through rate (number of clicks / number of searches).
  * **btr** — booking-through rate (number of bookings / number of clicks).
  * **time** — the time period for which statistics is calculated.
  * **errors** — errors share.
  * **searches** — searches count.
  * **duration** — average response time.
  * **timeouts** — timeouts share.
  * **clicks** — clicks count.
  * **productivity** — number of paid bookings, divided by predicted number of bookings. Today's productivity is always 0, since we calculate it based on historical data.
  * **unique_clicks** — unique clicks count.
## Clicks stats
**Path:**  /clicks

**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/v2/clicks?length%20=10&from=2020-01-21&to=2020-01-22&sort=date&order=descend
### Request parameters
Required parameters:
* **from** — the start date. %Y-%m-%d format.
* **to** — the end date. %Y-%m-%d format.
* **sort** — type of sorting. The possible values are “date”, “price”.
* **order** — the order how the records are sorted. The possible values are “descend” and “ascend”.

Optional parameters:
* **length** — number of records in response. 
* **start** — record number which starts the response. 
* **market** — market where the partner operates. If you want to get all the markets, use “All” value.
* **currency** — the currency of the ticket price with uppercase characters. If the parameter is not passed, the price returns in RUB.
### Response example
```json
{
  "data": [
    {
      "date": "2020-01-22 23:59:35",
      "id": "cr8ezmn3cqcg",
      "unique": true,
      "price": 5632,
      "host": "www.aviasales.ru",
      "deeplink": "https://www.kupibilet.ru/booking/step0/Y10023JANMCXMOW/WV8xMDBfMjNKQU5NQ1hNT1dfZ2hlMDU2X18xNTc5NzM3NTIw:3?agent=ghe056&tag=aaa0000&marker=cr8ezmn3cqcg&locale=ru",
      "ip": "213.5.20.146",
      "prediction": "0.21129",
      "platform": "web",
      "market": "ru",
      "main_airline": null,
      "ticket_info": null,
      "origin": [
        "MCX",
        null
      ],
      "destination": [
        "MOW",
        null
      ],
      "is_mixed": false
    }
```
### Response parameters
The response is a JSON object with the following keys:
* **recordsTotal** — total number of records.
* **data** — the root key containing all records. Each record is a list of values:
  * **date** — click datetime.
  * **id** — click id.
  * **unique** — is click unique: true / false.
  * **price** — proposal price for click (in RUB if the currency parameter was not passed in the request).
  * **host**.
  * **deeplink**.
  * **ip** — user IP.
  * **prediction** — probability that click will be converted into paid booking.
  * **platform** — user platform (web/iphone/android/mobile web/other).
  * **market** — user market.
  * **main_airline** — ticket main airline or longest segment airline.
  * **origin_0** — origin iata.
  * **destination_0** — destination iata.
  * **origin_1** — origin iata for return flight. 
  * **destination_1** — destination iata for return flight.
  * **origin** — contains values origin_0 and origin_1.
  * **destination** — contains values destination_0 and destination_1.
  * **is_mixed** — the ticket is mixed if includes more than one airline. If the marketing carriers of all flights are the same the ticket is not mixed.  
## Clicks by airline
**Path:**  /airlines

**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/v2/airlines?length=5&from=2020-03-25&to=2020-03-25&sort=total_clicks&order=descend&iata=DP
### Request parameters
Required parameters:
* **from** — the start date. %Y-%m-%d format.
* **to** — the end date. %Y-%m-%d format.
* **sort** — type of sorting. The possible values are
  * iata,
  * total_clicks,
  * avg_str,
  * total_uniq_clicks,
  * avg_clicks_share.

Optional parameters:
* **length** — number of records in response.
* **order** — the order how the records are sorted. The possible values are “descend” and “ascend”.
* **start** — record number which starts the response.
* **gate_id** — partner id.
* **iata** — airline iata.
### Response example
```json
{
  "data": [
    {
      "iata": "AD",
      "clicks_by_date": [
        {
          "report_date": "2020-03-25 00:00:00",
          "airline_iata": "DP",
          "clicks": 10172,
          "uniq": 7596,
          "paid": 2712,
          "clicks_share": 42.29697700528088486000,
          "str": 26.66142351553283523400,
          "productivity": "0.94"
        },
      ],
      "total_clicks": 10172,
      "total_uniq_clicks": 7596,
      "total_paid": 2712,
      "avg_str": "26.66",
      "avg_clicks_share": "42.30",
      "productivity": "0.94"
    }
  ],
  "recordsTotal": 78,
  "recordsFiltered": 78
}
```
### Response parameters
The response is a JSON object with the following keys:
* **recordsFiltered** — the number of records in response. Returns when the request contains iata.
* **recordsTotal** — total number of records.
* **data** — the root key containing all records. Each record is a list of values:
  * **iata** — airline iata.
  * **clicks_by_date** — key containing metrics group by day:
    * **airline_iata** — airline iata.
    * **report_date** — date for which statistics is calculated.
    * **clicks** — clicks count.
    * **uniq** — unique clicks count.
    * **paid** — paid bookings count for the “report_date” parameter.
    * **str** — sell-through rate (number of paid bookings/number of clicks) for chosen period.
    * **clicks_share** — clicks share for one day.
    * **productivity** — number of paid bookings, divided by predicted number of bookings. Today's productivity is always 0, since we calculate it based on historical data.
  * **total_clicks** — clicks count for the requested period of time.
  * **total_uniq_clicks** — unique clicks count for the requested period of time.
  * **total_paid** — paid bookings count for the requested period of time.
  * **avg_str** — average sell-through rate (number of paid bookings/number of clicks) for chosen period.
  * **avg_clicks_share** — average clicks share.
  * **productivity** — number of paid bookings, divided by predicted number of bookings.
## Bookings stats
**Path:**  /bookings

**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/v2/bookings?gate_id=7&length=10&start=0&sort=date&order=descend&market=all&booking_state=paid&from=2020-01-15&to=2020-01-22
### Request parameters
Required parameters:
* **from** — the start date. %Y-%m-%d format.
* **to** — the end date. %Y-%m-%d format.
* **booking_state** — booking status. The possible values are 
  * processing,
  * paid,
  * cancelled,
  * you can also use the value of all statuses “paid,processing,cancelled”.
* **sort** — type of sorting. The possible value is “date”.
* **length** — number of records in response. 
* **order** —  the order how the records are sorted. The possible values are “descend” and “ascend”.

Optional parameters:
* **start** — record number which starts the response. 
* **gate_id** — partner id.
* **market** — market where the partner operates. If you want to get all markets, use “All”.
* **currency** — the currency of the ticket price with uppercase characters. If the parameter is not passed, the price returns in RUB.
* **last_hour** — is it last hour statistics: true / false.
### Response example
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
### Response parameters
The response is a JSON object with the following keys:
* **recordsTotal** — total number of records.
* **data** — the root key containing all records. Each record is a list of values:
  * **date** — booking datetime.
  * **order_number**.
  * **state** — booking status.
  * **price** — booking price (in RUB if the currency parameter was not passed in the request).
  * **host**.
  * **deeplink**.
  * **ip** — user IP.
  * **direction** — direction. We split OW and RT stats so “=>” means OW, “<=>” means RT.
## Directions stats
**Path:**/directions

**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/v2/directions?length=100&from=2020-01-04&to=2020-01-06
### Request parameters
Required parameters:
* **from** — the start date. %Y-%m-%d format.
* **to** — the end date. %Y-%m-%d format.
* **length** — number of records in response. 

Optional parameters:
* **sort** — type of sorting. The possible values are
  * direction,
  * total_searches,
  * total_profit,
  * str,
  * ctr,
  * avg_check,
  * total_clicks,
  * total_unique_clicks,
  * total_timeouts,
  * total_paid_bookings,
  * total_turnover,
  * total_errors,
  * total_zeros.
* **start** — record number which starts the response. 
* **market** — market where the partner operates. If you want to get all markets, use “All”.
* **currency** — the currency of the ticket price with uppercase characters. If the parameter is not passed, the price returns in RUB.
* **order** —  the order how the records are sorted. The possible values are “descend” and “ascend”.
* **gate_id** — partner id.
* **page** — the page where statistics is taken. The possible values are “All Directions”, “dashboard”.
### Response example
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
### Response parameters
The response is a JSON object with the following keys:
* **recordsTotal** — total number of records.
* **data** — the root key containing all records. Each record is a list of values:
  * **avg_check** — average check (in RUB if the currency parameter was not passed in the request).
  * **total_errors** — errors share. 
  * **str** — sell-through rate (number of paid bookings/number of clicks) for chosen period.
  * **total_turnover** —  turnover (in RUB if the currency parameter was not passed in the request).
  * **total_timeouts** — timeouts share.
  * **total_paid_bookings** — paid bookings count.
  * **ctr** — clicks-through rate (number of clicks on a specific airline / number of searches).
  * **total_zeros** — zero responses count.
  * **total_searches**  — searches count.
  * **total_clicks** — clicks count.
  * **direction** — direction. We split OW and RT stats so “=>” means OW, “<=>” means RT.
  * **total_profit** —  profit (in RUB if the currency parameter was not passed in the request).
  * **total_uniq_clicks** — unique clicks count.
## Dynamic Auction stats
**Path:**  /auction

**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/v2/auction?gate_id=4&length=10&start=0&sort=avg_str&order=descend&market=all&currency=RUB&from=2020-05-25&to=2020-05-26
### Request parameters
Required parameters:
* **from** — the start date. %Y-%m-%d format.
* **to** — the end date. %Y-%m-%d format.
* **sort** — type of sorting. The possible values are 
  * avg_str, 
  * avg_commission, 
  * iata, 
  * avg_price.

Optional parameters:
* **length** — number of records in response.
* **order** — the order how the records are sorted. The possible values are “descend” and “ascend”.
* **start** — record number which starts the response.
* **gate_id** — partner id.
* **iata** — airline iata. 
* **market** — market where the partner operates. If you want to get all markets, use “All”.
* **currency** — the currency of the ticket price with uppercase characters. If the parameter is not passed, the price returns in RUB.
### Response example
```json
{
  "data": [
    {
      "iata": "",
      "avg_str": "19.78",
      "avg_commission": "0.50",
      "avg_price": "2738",
      "values_by_date": [
        {
          "iata": "",
          "report_date": "2020-05-26",
          "str": 16.0337552742616034,
          "avg_commission": 0.500000000000002,
          "avg_price": 2801.4
        },
      ]
    }
  ],
  "recordsTotal": 1,
  "recordsFiltered": 1
}
```
### Response parameters
The response is a JSON object with the following keys:
* **recordsFiltered** — the number of records in response. 
* **recordsTotal** — total number of records.
* **data** — the root key containing all records. Each record is a list of values:
  * **iata** — airline iata.
  * **avg_str** — average sell-through rate (number of paid bookings / number of clicks).
  * **avg_commission** — the average commission of Dynamic Auction for the selected interval of time.
  * **avg_price** — the average price of the paid bookings for the selected interval of time.
  * **values_by_date** — detailed data by date:
    * **iata** — airline iata.
    * **report_date** — date for which statistics is calculated.
    * **str** — sell-through rate (number of paid bookings / number of clicks).
    * **avg_commission** — the average commission of Dynamic Auction for the day.
    * **avg_price** — the average price of the paid bookings for the day.
## Errors stats
**Path:**  /errors

**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/v2/errors?gate_id=37&length=10&sort=count&order=ascend&from=2020-01-16&to=2020-01-23
### Request parameters
Required parameters:
* **from** — the start date. %Y-%m-%d format.
* **to** — the end date. %Y-%m-%d format.
* **length** — number of records in response. 
* **sort** — type of sorting. The possible values are
  * count,
  * errors_share,
  * searches_share.

Optional parameters:
* **start** — record number which starts the response. 
* **order** —  the order how the records are sorted. The possible values are “descend” and “ascend”.
* **gate_id** — partner id.
### Response example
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
### Response parameters
* **recordsTotal** — total number of records.
* **data** — the root key containing all records. Each record is a list of values:
  * **description** — error description. 
  * **error_type** — error type. The possible values are “PartnerError”, “InfrastructureError”, “DeltaError”. 
  * **code** — HTTP status code.
  * **url** — example of search with error.
  * **count** — errors count.
  * **errors_share**.
  * **searches_share**.
  * **total_rows** — the parameter is inconclusive and we do not use it. 
## Hosts stats
**Path:**  /hosts

**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/v2/hosts?gate_id=52&length=10&start=0&from=2020-01-16&to=2020-01-23
### Request parameters
Required parameters:
* **from** — the start date. %Y-%m-%d format.
* **to** — the end date. %Y-%m-%d format.

Optional parameters:
* **length** — number of records in response. 
* **start** — record number which starts the response. 
* **gate_id** — partner id.

### Response example
```json
{
  "data": {
    "android": [
      {
        "bc": 1057,
        "pbc": 945,
        "str": 24.40,
        "productivity": 0.97,
        "cbc": 2,
        "date": "2020-01-16",
        "host": "android",
        "btr": 27.29,
        "clicks": 3873,
        "searches": 288173
      },
        ]
  },
  "recordsTotal": 2
}
```
### Response parameters
* **recordsTotal** — total number of records.
* **data** — the root key containing all records. Each record is a list of values:
  * **adroid** — host. The possible values are “web”, “android”, “iphone”, “ipad”, “mobile”, “wl_jetradar”, “other”.
    * **searches** — searches count.
    * **clicks** — clicks count.
    * **bc** — bookings count.
    * **pbc** — paid bookings count.
    * **cbc** — cancelled bookings count.
    * **productivity** — number of paid bookings, divided by predicted number of bookings. Today's productivity is always 0, since we calculate it based on historical data.
    * **date** — date for which statistics is calculated.
    * **host** — host.
    * **btr** — booking-through rate (number of bookings on a specific airline / number of clicks on a specific airline).
    * **str** — sell-through rate (number of paid bookings/number of clicks) for chosen period.
## Dashboard
**Path:**  /dashboard

**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/v2/dashboard?gate_id=14

### Request parameters
For this request no parameters are required. Security token provides all the information.

Optional parameters:
* **currency** — the currency of the ticket price with uppercase characters. If the parameter is not passed, the price returns in RUB.  
### Response example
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
### Response parameters
* **data** — the root key containing all records. Each record is a list of values:
  * **gate_id** — partner id.
  * **bookings_current_last_hour** — bookings count for the last hour. 
  * **bookings_previous_last_hour** —  bookings count for the last hour last week.
  * **bookings_current_yesterday** —  bookings count for yesterday.
  * **bookings_previous_yesterday** — bookings count for the previous day a week ago.
  * **bookings_current_last_3days** — bookings count for the last three days. 
  * **bookings_previous_last_3days** — bookings count for the last three days a week ago. 
  * **avg_price_last_hour** — average price for the last hour (in RUB if the currency parameter was not passed in the request).
  * **avg_price_yesterday** — average price for yesterday (in RUB if the currency parameter was not passed in the request).
  * **avg_price_last_3days** —  average price for the last three days (in RUB if the currency parameter was not passed in the request). 
  * **str_last_hour**— str for the last hour.
  * **str_yesterday** — str for yesterday.
  * **str_last_3days** — str for the last three days. 
  * **clicks_current_last_hour** — clicks count for the last hour. 
  * **clicks_previous_last_hour** — clicks count for the last hour a week ago.
  * **clicks_current_yesterday** — clicks count for yesterday.
  * **clicks_previous_yesterday** — clicks count for the previous day a week ago. 
  * **clicks_current_last_3days** — clicks count for the last three days.
  * **clicks_previous_last_3days** — clicks count for the last three days a week ago.
  * **ctr_last_hour** — ctr for the last hour.
  * **ctr_yesterday** — ctr for yesterday.
  * **ctr_last_3days** — ctr for the last three days.
  * **searches_current_last_hour** — searches count for the last hour. 
  * **searches_previous_last_hour** — searches count for the last hour a week ago. 
  * **searches_current_yesterday** — searches count for yesterday.
  * **searches_previous_yesterday** — searches count for the previous day a week ago.
  * **searches_current_last_3days** — searches count for the last three days.
  * **searches_previous_last_3days** — searches count for the last three days a week ago.
  * **errors_last_hour** — errors share for the last hour. 
  * **zeroes_last_hour** — zeroes share for the last hour.
  * **timeout_last_hour** — timeouts share for the last hour. 
  * **errors_yesterday** — errors share for yesterday. 
  * **zeroes_yesterday** — zeroes share for yesterday.
  * **timeout_yesterday** — timeouts share for yesterday.
  * **errors_last_3days** — errors share for the last three days.
  * **zeroes_last_3days** — zeroes share for the last three days.
  * **timeout_last_3days** — timeouts share for the last three days.
  * **web_pessimizer** — pessimizer value for web-traffic.
  * **mobile_pessimizer** — pessimizer value for mobile-traffic.
* **errors_last_hour** — list of errors for the last hour. Each record is a list of values:
  * **code** — HTTP status code.
  * **count** — errors of this type count.
* **errors_yesterday** — list of errors for the last hour. Each record is a list of values:
  * **code** — HTTP status code.
  * **count** — errors of this type count.
* **errors_last_3days** — list of errors for the last hour. Each record is a list of values:
  * **code** — HTTP status code.
  * **count** — errors of this type count.
## Markets
**Path:**  /markets

**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/v2/markets
### Request parameters
For this request no parameters are required. Security token provides all the information. 
### Response example
Returns the list of available markets.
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
## User info
**Path:**  /user_info

**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/v2/user_info
### Request parameters
For this request no parameters are required. Security token provides all the information. 
### Response example
```json
{
  "is_first_login": false
}
```
### Response parameters
**is_first_login** — is it the first login in backoffice for the user:  true / false. If true, the user will get the onboarding.
## Downloads
**Path:**  /downloads

**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/downloads?gate_id=7&length=10&start=0
### Request parameters
Required parameters:
* **from** — the start date. %Y-%m-%d format.
* **to** — the end date. %Y-%m-%d format.

Optional parameters:
* **start** — record number which starts the response. 
* **gate_id** — partner id.
### Response example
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
### Response parameters
* **data** — the root key containing all records. Each record is a list of values:
  * **repot type**. The possible values are 
    * airlines,
    * bookings,
    * conversions,
    * clicks,
    * all_routes,
    * directions_by_host,
    * feedbacks,
    * bookings_detailed,
    * clicks_detailed.
  * **the date of report generation**.
  * **the speed of report generation**.
  * **time interval**.
  * **report size**.
  * **status**. The possible values are “ready”, “in_progress”.
  * **link**.
## Basic statistics in chart 
**Path:**  /statistics/chartdata

**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/v2/statistics/chartdata?gate_id=6&market=all&length=9&start=0&sort=time&order=descend&interval=1h&from=2020-01-16&to=2020-01-23&metrics=Searches&compare=1w

### Request parameters
Required parameters:
* **from** — the start date. %Y-%m-%d format.
* **to** — the end date. %Y-%m-%d format.
* **compare** — the time period for which we compare the values. The possible values are: 
  * 1w (last week),
  * 1d (last day),
  * 1m (last month),
  * 1y (last year).
* **metrics** — type of metrics. For the values of this parameter use capital letters. The possible values are: 
  * Searches,
  * Sales,
  * Clicks,
  * Errors,
  * Zeros,
  * Timeouts,
  * Ctr,
  * Str,
  * Search_results.
* **interval** — time period for which statistics is calculated. The possible values are: 
  * 1h,
  * 1d,
  * 1m.

Optional parameters:
* **start** — record number which starts the response. 
* **gate_id** — partner id.
* **length** — number of records in response. 
* **sort** — type of sorting. The possible value is “time”.
* **order** — the order how the records are sorted. The possible values are “descend” and “ascend”.
### Response example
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
### Response parameters
* **data** — the root key containing all records. Each record is a list of values:
  * **compare_to_searches** — searches count to which we compare the value. Depends on the “metrics“ request parameter.
  * **time** — statistics datetime.
  * **searches** — searches count. Depends on the “metrics“ request parameter.
## Notifications
**Path:**  /notifications

**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/v2/notifications
### Request parameters
For this request no parameters are required. Security token provides all the information. 
### Response example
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
### Response parameters
* **newNotifications** — contains the records for new notifications.
* **archivedNotifications** — contains the records for the notifications in the archive. Each record is a list of values:
  * **id** — notification id. 
  * **header** — notification header.
  * **description** — notification description, error type.
  * **checked** — is the notification checked: true / false.
  * **deleted** —  is the notification deleted: true / false.
  * **type** — notification type.
  * **report**  — type of the report, which the notification refers to. Typically, the value is “errors“. 
  * **created_at** — notification generation datetime. 
## Edit notifications  
**Path:**  /notifications/edit

**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/v2/notifications/edit?gate_id=80&id=477
### Request parameters
Required parameters:
* **gate_id** — partner id.
* **id** — notification id. 
### Response example
```json
{
  "status": "ok"
}
```
### Response parameters
**Status** — notification status. The only possible value is “ok“.
## Feedbacks stats /feedbacks <a name="feedbacks"></a>
**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/v2/feedbacks?gate_id=4&length=10&start=0&market=all&currency=RUB&order=descend&sort=created_at&from=2020-04-07&to=2020-04-14 
### Request parameters
Required parameters:
* **from** — the start date. %Y-%m-%d format.
* **to** — the end date. %Y-%m-%d format.
* **sort** — type of sorting. The possible value is “created_at”.

Optional parameters:
* **start** — record number which starts the response. 
* **gate_id** — partner id.
* **length** — number of records in response. 
* **order** — the order how the records are sorted. The possible values are “descend” and “ascend”.
* **currency** — the currency of the ticket price with uppercase characters. If the parameter is not passed, the price returns in RUB.
* **market** — market where the partner operates. If you want to get all markets, use “All” value.
### Response example
```json
"data": [
    {
      "rating": null,
      "created_at": "2020-04-07 12:45:05",
      "reasons": [
        "wrong_price"
      ],
      "host": "iphone.aviasales.ru                                                                                                                                                                                                                                            ",
      "proposal_price": 4695,
      "feedback_comment": "                                                                                                                                                                                                                                                               ",
      "deeplink": "{\"url\":\"https://www.kupibilet.ru/booking/step0/Y10011APRLEDMRV/WV8xMDBfMTFBUFJMRURNUlZfZ2hlMDU2X18xNTg2MjYyODk3:1?agent=ghe056&tag=aaa0000&marker=d67ef7e1n8jk&locale=ru\"}"
    },
 ],
  "recordsTotal": 36
}   
```
### Response parameters
* **recordsTotal** — total number of records.
* **data** — the root key containing all records. Each record is a list of values:
  * **rating** — the rating that the user sets: from 1 to 5.
  * **created_at** — user response datetime.
  * **reasons** — the reason why the user did not buy the ticket. Possible values: no_wish, no_card, buy_later, wrong_price, site_error, buy_at_official, no_trust, no_ticket, card_error, use_problem, null. 
  * **host** — host. Host 'other' corresponds to a click from an affiliated site.
  * **proposal_price** — proposal price (in RUB if the currency parameter was not passed in the request). 
  * **feedback_comment** — user's feedback.
  * **deeplink** — the link in the search results that was clicked on by a user.
## Filtered Airlines Report /airlines_productivity <a name="airlines_productivity"></a>
**Method:** GET
### Request example
https://backoffice.aviasales.ru/api/v2/airlines_productivity?iata=DP&productivity=medium&gate_id=70
### Request parameters
Optional parameters:
* **gate_id** — partner id.
* **iata** — Airline IATA
* **productivity** — level of productivity. Allowed values: 🟩 - `good`, 🟨 - `medium`, 🟥 - `bad`
### Response example
```json
{
  "data": [
    {
      "main_airline": "DP",
      "clicks_count": 65533,
      "predicted": 18811.0,
      "sales": 20485,
      "productivity": 1.065,
      "alpha": 0.881682206124937,
      "threshold": 0.982,
      "minimum_productivity": 1.18617569089491,
      "details": [
        {
          "pdate": "2020-12-22",
          "main_airline": "DP",
          "clicks_count": 9474,
          "predicted": 2731,
          "sales": 3009
        }
      ]
    }
  ]
}
```
### Response parameters
* **data** — the root key containing all records. Each record is a list of values:
  * **main_airline** — Airline IATA
  * **clicks_count** — Total clicks
  * **predicted** — Total predicted sales
  * **sales** — Total sales
  * **productivity** — Productivity
  * **threshold** — Threshold for productivity
  * **details** — Detailed information by days. Each record is a list of values:
      * **pdate** - Date
      * **main_airline** - Airline IATA
      * **clicks_count** - Total clicks for the date
      * **predicted** -  Total predicted sales for the date
      * **sales** -  Total sales for the date
