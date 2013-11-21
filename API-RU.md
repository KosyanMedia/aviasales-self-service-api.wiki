## Запрос вариантов перелета с ценами

### Параметры запроса

* **from** - IATA код пункта отправления.
* **to** - IATA пункта назначения.
* **date1** - YYYY-MM-DD дата вылета.
* **date2** - YYYY-MM-DD дата возвращения. Для перелётов в одну сторону не передаётся.
* **adults** - Количество взрослых пассажиров.
* **children** - Количество пассажиров детей от 2 до 12 лет.
* **infants** - Количество пассажиров детей до 2х лет.
* **cabin** -  Класс перелёта. "Y" - эконом , "C" - бизнес, "F" - первый.
* **partner** - Идентификатор клиента делающего запрос.
* **password** - Пароль клиента делающего запрос.

### Пример запроса

  `curl 'http://host/api/search?from=MOW&to=LED&date1=2012-09-25&date2=2012-10-01&adults=2&children=1&infants=1&cabin=Y&partner=avsl&password=pass'` 

### Пример ответа
    <?xml version='1.0' encoding='utf-8' ?>
    <variants>
        <variant>
            <price>2664</price>
            <currency>rub</currency>
            <url>BOOKING_PAGE_DEEPLINK</url>
            <validatingCarrier>UN</validatingCarrier>
            <segment>
                <flight>
                    <operatingCarrier>UN</operatingCarrier>
                    <number>3</number>
                    <departure>DME</departure>
                    <departureDate>2012-09-25</departureDate>
                    <departureTime>09:55</departureTime>
                    <arrival>LED</arrival>
                    <arrivalDate>2012-09-25</arrivalDate>
                    <arrivalTime>11:10</arrivalTime>
                    <equipment>735</equipment>
                    <cabin>Y</cabin>
                </flight>
            </segment>
        </variant>
        <variant>
        ...more variants...
        </variant>
    </variants>

*  Сервер должен вернуть результаты поиска менее чем за 30 секунд.
*  Ответы с любым статусом кроме HTTP 200 считаются ошибками. Тело ответа должно содержать описание ошибки.
*  Все ответы со статусом HTTP 200 считаются успешными ответами.

#### Содержание ответа

*  **/variants** - корневой элемент, содержащий варианты перелётов.
*  **//variant** - полный вариант перелёта.
*  **variant/price** - полная цена за всех пассажиров для данного перелёта.
*  **variant/currency** - валюта используемая в цене билетов.
*  **variant/url** - URL приземляющий пользователя на страницу бронирования билетов.
*  **variant/validatingCarrier** - IATA код авиакомпании - ответственного перевозчика.
*  **variant/segment** - сегменты перелёта. Первый сегмент перелёт туда, второй обратно.
*  **variant/segment/flight** - 1..n, все перелёты в одну сторону.
*  **//flight** - информация об одном перелёте.
*  **flight/operatingCarrier** - код авиакомпании осуществляющей рейс.
*  **flight/marketingCarrier** - код авиакомпании продающей рейс, указывается если отличается от авиакомпании осуществляющей рейс (code share).
*  **flight/number** - номер рейса.
*  **flight/departure** - IATA код аэропорта отправления.
*  **flight/departureDate** - дата отправления, 'YYYY-MM-DD', местное время.
*  **flight/departureTime** - время отправления, 'HH:MM', местное время.
*  **flight/arrival** - IATA код аэропорта назначения.
*  **flight/arrivalDate** - дата прибытия, 'YYYY-MM-DD', местное время.
*  **flight/arrivalTime** - время прибытия, 'HH:MM', местное время.
*  **flight/equipment** - IATA транспортного средства осуществляющего перевозку.
*  **flight/cabin** -  класс перелёта. "Y" - эконом , "C" - бизнес, "F" - первый.

Для покупки билетов пользователь будет отправлен на URL из тега **variant/url**. Для отслеживания продаж и привязывания к посетителям передаётся дополнительный GET параметр marker.

Полный URL бронирования строится следующим образом: 
`variant/url + '&marker' + marker_value. marker_value` - строка содержащая не более 256 символов. Маркер переданный при переходе на бронирование должен быть частью информации о бронировании в статистике, если пользователь после перехода сделал бронирование.

## Статистика продаж

### Пример запроса
  `curl 'http://hostname.com/api/statistics?date1=2012-05-01&date2=2012-06-01&partner=aviasales&password=secret'`

#### Параметры запроса
* **date1** - YYYY-MM-DD дата.
* **date2** - YYYY-MM-DD дата.
* **partner** - идентификатор партнёра.
* **password** - пароль партнёра.

Ответ должен содержать все брони осуществлённые в период с date1 по date2

### Пример ответа

    <bookings>
      <booking>
        <id>JHKHVR</id>
        <created_at>2012-05-02 00:02:01</created_at>
        <marker>1232:1222.t</marker>
        <price>1199</price>
        <profit>200</profit>
        <currency>RUB</currency>
        <state>PAID</state>
        <validatingCarrier>UN</validatingCarrier>
        <segment>
          <flight>
            <operatingCarrier>UN</operatingCarrier>
            <number>3</number>
            <departure>DME</departure>
            <departureDate>2012-09-25</departureDate>
            <departureTime>09:55</departureTime>
            <arrival>LED</arrival>
            <arrivalDate>2012-09-25</arrivalDate>
            <arrivalTime>11:10</arrivalTime>
            <equipment>735</equipment>
            <cabin>Y</cabin>
          </flight>
        </segment>
        <adults>1</adults>
        <children>0</children>
        <infants>0</infants>
      </booking>
      ...more bookings...
    </bookings>

#### Содержание ответа
	
*  **/bookings** - корневой элемент содержащий информацию о бронированиях.
*  **//booking** - информации об одном бронировании.
*  **booking/id** - уникальный идентификатор бронирования.
*  **booking/created_at** - YYYY-MM-DD HH:MM  время и дата бронирования в таймзоне UTC.
*  **booking/marker** - маркер переданные в GET параметре marker при переходе на бронирование.
*  **booking/from** - IATA код аэропорта отправления.
*  **booking/to** - IATA код аэропорта назначения.
*  **booking/price** - цена билетов.
*  **booking/profit** - прибыль партнёра от данного бронирования.
*  **booking/currency** - валюта в которой указаны прибыль и цена билета.
*  **booking/state** - состояние брони. Допустимые значения PROCESSING/PAID/CANCELLED.
*  **bookings/segments** - информация о перелётах (аналогично поисковому запросу).
*  **bookings/validatingCarrier** - информация о бронировании (аналогично поисковому запросу).
*  **bookings/adults** - кол-во взрослых пассажиров.
*  **bookings/children** - кол-во детей.
*  **bookings/infants** - кол-во детей до 2 лет.

**Используйте онлайн-инструмент http://gate-checker.appspot.com/ для проверки соответствия гейта API**