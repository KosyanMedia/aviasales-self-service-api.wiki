## Запрос вариантов перелета с ценами

### Пример запроса

`curl 'http://example.ru/api/search?from=MOW&to=LED&date1=2017-09-25&date2=2017-10-01&adults=2&children=1&infants=1&cabin=Y&partner=avsl&password=pass&locale=ru&currency=rub&market=ru'` 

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
* **locale** - Локаль (по умолчанию ru).
* **currency** - Валюта (по умолчанию rub).
* **market** - Рынок, на котором планируется запуск интеграции (по умолчанию ru).

### Пример ответа
    <?xml version='1.0' encoding='utf-8' ?>
    <variants>
        <variant>
            <price>2664</price>
            <currency>rub</currency>
            <url>BOOKING_PAGE_DEEPLINK</url>
            <seats>3</seats>
            <isCharter>false</isCharter>
            <commission>0.0493</commission>
            <segment>
                <flight>
                    <operatingCarrier>UN</operatingCarrier>
                    <marketingCarrier>SU</marketingCarrier>
                    <number>3</number>
                    <departure>DME</departure>
                    <departureDate>2017-09-25</departureDate>
                    <departureTime>09:55</departureTime>
                    <arrival>LED</arrival>
                    <arrivalDate>2017-09-25</arrivalDate>
                    <arrivalTime>11:10</arrivalTime>
                    <equipment>735</equipment>
                    <cabin>Y</cabin>
                    <baggage>1PC23</baggage>
                    <handbags>1PC5</handbags>
                    <baggageRecheck>false</baggageRecheck>
                    <virtualInterline>false</virtualInterline>
                    <fareCode>WOW1</fareCode>
                    <isBus>false</isBus>
                    <isTrain>false</isTrain>
                    <fare>
                        <returnBeforeFlight>
                            <available>true</available>
                            <currency>RUB</currency>
                            <penalty>0</penalty> --- возврат до вылета возможен бесплатно
                        </returnBeforeFlight>
                        <returnAfterFlight>
                            <available>true</available>
                            <currency>RUB</currency>
                            <penalty>2940.00</penalty> --- возврат после вылета возможен за доплату
                        </returnAfterFlight>
                        <changeBeforeFlight>
                            <available>false</available> --- обмен до вылета невозможен
                        </changeBeforeFlight>
                        <changeAfterFlight>
                            <available>true</available>
                            <currency>RUB</currency>
                            <penalty>7640.00</penalty>
                        </changeAfterFlight>
                    </fare>
                </flight>
            </segment>
            <segment>
                <flight>
                    <operatingCarrier>UN</operatingCarrier>
                    <marketingCarrier>SU</marketingCarrier>
                    <number>3</number>
                    <departure>LED</departure>
                    <departureDate>2017-10-01</departureDate>
                    <departureTime>09:55</departureTime>
                    <arrival>DME</arrival>
                    <arrivalDate>2017-10-01</arrivalDate>
                    <arrivalTime>11:10</arrivalTime>
                    <equipment>736</equipment>
                    <cabin>Y</cabin>
                    <baggage>1PC23</baggage>
                    <handbags>1PC5</handbags>
                    <baggageRecheck>false</baggageRecheck>
                    <virtualInterline>false</virtualInterline>
                    <fareCode>WOW1</fareCode>
                    <isBus>false</isBus>
                    <isTrain>false</isTrain>
                    <technicalStop>
                        <airportCode>AER</airportCode>
                    </technicalStop>
                    <technicalStop>
                        <airportCode>AAQ</airportCode>
                    </technicalStop>
                    <fare>
                        <returnBeforeFlight>
                            <available>true</available>
                            <currency>RUB</currency>
                            <penalty>0</penalty> --- возврат до вылета возможен бесплатно
                        </returnBeforeFlight>
                        <returnAfterFlight>
                            <available>true</available>
                            <currency>RUB</currency>
                            <penalty>2940.00</penalty> --- возврат после вылета возможен за доплату
                        </returnAfterFlight>
                        <changeBeforeFlight>
                            <available>false</available> --- обмен до вылета невозможен
                        </changeBeforeFlight>
                        <changeAfterFlight>
                            <available>true</available>
                            <currency>RUB</currency>
                            <penalty>7640.00</penalty>
                        </changeAfterFlight>
                    </fare>
                </flight>
            </segment>
        </variant>
        <variant>
        ...more variants...
        </variant>
    </variants>

### Пример пустого ответа
    <?xml version='1.0' encoding='utf-8' ?>
    <variants></variants>

*  Сервер должен вернуть результаты поиска менее чем за 30 секунд.
*  Ответы с любым статусом кроме HTTP 200 считаются ошибками. Тело ответа должно содержать описание ошибки.
*  Все ответы со статусом HTTP 200 считаются успешными ответами.
*  Строка `BOOKING_PAGE_DEEPLINK` – URL, ведущий на страницу бронирования с языком и валютой, в которых был сделан запрос. 

#### Содержание ответа

*  **/variants** - корневой элемент, содержащий варианты перелётов.
*  **//variant** - полный вариант перелёта.
*  **price (mandatory)** - полная цена за всех пассажиров для данного перелёта.
*  **currency (mandatory)** - валюта используемая в цене билетов.
*  **url (mandatory)** - URL приземляющий пользователя на страницу бронирования билетов.
*  **seats (optional)** – количество билетов, доступных для бронирования по текущему тарифу. Цифра в диапазоне `0..9`. `0` — нет доступных билетов и `9` — доступно 9 и более билетов.
*  **isCharter (optional)** — признак чартерного варианта перелёта `true|false`.
*  **commission (optional)** - процентная ставка комиссии для конкретного предложения.
*  **segment** - сегменты перелёта. Первый сегмент перелёт туда, второй обратно.
*  **segment/flight** - 1..n, все перелёты в одну сторону.
*  **//flight** - информация об одном перелёте.
  *  **operatingCarrier (mandatory)** - IATA код авиакомпании осуществляющей рейс.
  *  **marketingCarrier (optional)** - IATA код авиакомпании продающей рейс, указывается если отличается от авиакомпании осуществляющей рейс (code share).
  *  **number (mandatory)** - номер рейса.
  *  **departure (mandatory)** - IATA код аэропорта отправления.
  *  **departureDate (mandatory)** - дата отправления, 'YYYY-MM-DD', местное время.
  *  **departureTime (mandatory)** - время отправления, 'HH:MM', местное время.
  *  **arrival (mandatory)** - IATA код аэропорта назначения.
  *  **arrivalDate (mandatory)** - дата прибытия, 'YYYY-MM-DD', местное время.
  *  **arrivalTime (mandatory)** - время прибытия, 'HH:MM', местное время.
  *  **equipment (optional)** - IATA транспортного средства осуществляющего перевозку.
  *  **cabin (optional)** -  класс перелёта. "Y" - эконом , "C" - бизнес, "F" - первый.
  *  **baggage (optional)** — строка в формате {N}PC{WW} где `N` — количество мест багажа по текущему тарифу, и `WW` — максимальный вес каждого места. При отсутствии информации о багаже необходимо отправить пустое значение. Для тарифов, не предусматривающих багаж, используется строка `0PC`.
  *  **handbags (optional)** — строка в формате {N}PC{WW} где `N` — количество мест ручной клади по текущему тарифу, и `WW` — её максимальный вес. При отсутствии информации о ручной клади необходимо отправить пустое значение. Для тарифов, не предусматривающих ручную кладь, используется строка `0PC`.
  *  **baggageRecheck (optional)** — признак того, что пассажиру нужно сделать речек багажа между перелётом с признаком и *предыдущим* перелётом `true|false`.
  *  **virtualInterline (optional)** — признак того, что пассажиру нужно заново пройти регистрацию между перелётом с признаком и *предыдущим* перелётом `true|false`.
  *  **fareCode (optional)** — код тарифа для текущего варианта перелёта. Пожалуйста, передавайте нам реальное значение fareCode, это поможет нам в ряде случаев предоставить пользователю информацию об условиях тарифа.
  *  **isBus (optional)**/**isTrain (optional)** — признак того, что сегмент является частью мультимодальной перевозки и выполняется автобусом/поездом `true|false`.
  *  **//technicalStop** — список технических остановок
  *  **airportCode** — IATA-код аэропорта технической остановки
  *  **//fare (optional)** — расширенная информация по условиям тарифа для конкретного перелёта
  * * **returnBeforeFlight** — информация о возможности вернуть билет до вылета
  * * * **available** — принимает значение true/false
  * * * **currency** — Валюта пенальти
  * * * **penalty** — Стоимость пенальти. Если услуша предоставляется бесплатно, ожидаем получить 0.
  * * **returnAfterFlight** — информация о возможности вернуть билет после вылета. вложенность тегов аналогична returnBeforeFlight
  * * **changeBeforeFlight** — информация о возможности обменять билет до вылета. вложенность тегов аналогична returnBeforeFlight
  * * **changeAfterFlight** — информация о возможности обменять билет после вылета. вложенность тегов аналогична returnBeforeFlight

Для покупки билетов пользователь будет отправлен на URL из тега **variant/url**. Для отслеживания продаж и привязывания к посетителям передаётся дополнительный GET параметр marker.

Полный URL бронирования строится следующим образом: 
1. Парсим изначальный URL диплинка
2. В секцию параметров добавляем параметр `marker=<marker_value` (убедитесь что параметры запроса изначального URL диплинка соответствуют стандарту [RFC3986](https://datatracker.ietf.org/doc/html/rfc3986#section-3.4))
3. Кодируем секцию параметров методом urlencode

`marker_value` — строка содержащая не более 256 символов. Маркер переданный при переходе на бронирование должен быть частью информации о бронировании в статистике, если пользователь после перехода сделал бронирование.

**Используйте онлайн-инструмент https://aviasales-gate-tester.herokuapp.com/ для проверки соответствия гейта API**

### Пример запроса сложного маршрута
`curl 'http://example.ru/api/search?from=MOW&to=LED&date1=2017-09-25&from2=LED&to2=IKT&date2=2017-10-01&from3=IKT&to3=VVO&date3=2017-10-03&adults=2&children=1&infants=1&cabin=Y&partner=avsl&password=pass&locale=ru&currency=rub'`

### Пример ответа сложного маршрута
    <?xml version='1.0' encoding='utf-8' ?>
    <variants>
        <variant>**Используйте онлайн-инструмент https://aviasales-gate-tester.herokuapp.com/ для проверки соответствия гейта API**

            <price>2664</price>
            <currency>rub</currency>
            <url>BOOKING_PAGE_DEEPLINK</url>
            <seats>3</seats>
            <isCharter>false</isCharter>
            <commission>0.0493</commission>
            <segment>
                <flight>
                    <operatingCarrier>UN</operatingCarrier>
                    <marketingCarrier>SU</marketingCarrier>
                    <number>3</number>
                    <departure>DME</departure>
                    <departureDate>2017-09-25</departureDate>
                    <departureTime>09:55</departureTime>
                    <arrival>LED</arrival>
                    <arrivalDate>2017-09-25</arrivalDate>
                    <arrivalTime>11:10</arrivalTime>
                    <equipment>735</equipment>
                    <cabin>Y</cabin>
                    <baggage>1PC23</baggage>
                    <handbags>1PC5</handbags>
                    <baggageRecheck>false</baggageRecheck>
                    <virtualInterline>false</virtualInterline>
                    <fareCode>WOW1</fareCode>
                    <isBus>false</isBus>
                    <isTrain>false</isTrain>
                </flight>
            </segment>
            <segment>
                <flight>
                    <operatingCarrier>UN</operatingCarrier>
                    <marketingCarrier>SU</marketingCarrier>
                    <number>3</number>
                    <departure>LED</departure>
                    <departureDate>2017-10-01</departureDate>
                    <departureTime>09:55</departureTime>
                    <arrival>IKT</arrival>
                    <arrivalDate>2017-10-01</arrivalDate>
                    <arrivalTime>11:10</arrivalTime>
                    <equipment>736</equipment>
                    <cabin>Y</cabin>
                    <baggage>1PC23</baggage>
                    <handbags>1PC5</handbags>
                    <baggageRecheck>true</baggageRecheck>
                    <virtualInterline>true</virtualInterline>
                    <fareCode>WOW1</fareCode>
                    <isBus>false</isBus>
                    <isTrain>false</isTrain>
                    <technicalStop>
                        <airportCode>AER</airportCode>
                    </technicalStop>
                    <technicalStop>
                        <airportCode>AAQ</airportCode>
                    </technicalStop>
                </flight>
            </segment>
            <segment>
                <flight>
                    <operatingCarrier>SU</operatingCarrier>
                    <marketingCarrier>SU</marketingCarrier>
                    <number>3</number>
                    <departure>IKT</departure>
                    <departureDate>2017-10-03</departureDate>
                    <departureTime>10:55</departureTime>
                    <arrival>VVO</arrival>
                    <arrivalDate>2017-10-03</arrivalDate>
                    <arrivalTime>15:00</arrivalTime>
                    <equipment>736</equipment>
                    <cabin>Y</cabin>
                    <baggage>1PC23</baggage>
                    <handbags>1PC5</handbags>
                    <baggageRecheck>false</baggageRecheck>
                    <virtualInterline>false</virtualInterline>
                    <fareCode>WOW1</fareCode>
                    <isBus>false</isBus>
                    <isTrain>false</isTrain>
                </flight>
            </segment>
        </variant>
        <variant>
        ...more variants...
        </variant>
    </variants>



## Статистика продаж

### Пример запроса
`curl 'http://example.ru/api/statistics?date1=2012-05-01&date2=2012-06-01&partner=aviasales&password=secret&locale=ru'`

#### Параметры запроса
* **date1** - YYYY-MM-DD дата.
* **date2** - YYYY-MM-DD дата.
* **partner** - идентификатор партнёра.
* **password** - пароль партнёра.
* **locale** - Локаль (по умолчанию ru)

Ответ должен содержать все брони осуществлённые в период с date1 по date2

### Пример ответа

    <bookings>
      <booking>
        <id>JHKHVR</id>
        <PNR>VQEGQY</PNR>
        <created_at>2012-05-02 00:02:01</created_at>
        <marker>1232:1222.t</marker>
        <price>1199</price>
        <profit>200</profit>
        <currency>RUB</currency>
        <state>PAID</state>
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
*  **id** - уникальный идентификатор бронирования.
*  **PNR** - PNR бронирования
*  **created_at** - YYYY-MM-DD HH:MM:SS  время и дата бронирования в таймзоне UTC.
*  **marker** - маркер переданные в GET параметре marker при переходе на бронирование.
*  **price** - цена билетов.
*  **profit** - прибыль партнёра от данного бронирования.
*  **currency** - валюта в которой указаны прибыль и цена билета.
*  **state** - состояние брони. Подробности про допустимые состояния бронирования вы найдёте ниже.
*  **segment** - информация о перелётах (аналогично поисковому запросу).
*  **//flight** - информация об одном перелёте.
  *  **operatingCarrier** - код авиакомпании осуществляющей рейс.
  *  **number** - номер рейса.
  *  **departure** - IATA код аэропорта отправления.
  *  **departureDate** - дата отправления, 'YYYY-MM-DD', местное время.
  *  **departureTime** - время отправления, 'HH:MM', местное время.
  *  **arrival** - IATA код аэропорта назначения.
  *  **arrivalDate** - дата прибытия, 'YYYY-MM-DD', местное время.
  *  **arrivalTime** - время прибытия, 'HH:MM', местное время.
  *  **equipment** - IATA транспортного средства осуществляющего перевозку.
  *  **cabin** -  класс перелёта. "Y" - эконом , "C" - бизнес, "F" - первый.
*  **adults** - кол-во взрослых пассажиров.
*  **children** - кол-во детей.
*  **infants** - кол-во детей до 2 лет.

### Валидные значениния тега **state**

* **PROCESSING** - временный статус. Оплата/подтверждение еще не поступили, ожидаем. Должен перейти в paid или в cancelled в ближайшие сутки.
Теги <price> и <profit> должны содержать реальную стоимость заказа и профит, быть отличными от нуля.
Заказы в статусе PROCESSING в счет не включаются, но, поскольку мы ожидаем финализацию статуса в течение суток, ситуации, где по итогам месяца в сверке фигурируют нефинализированные брони, возникать не должно.

* **PAID** - заказ оплачен. Если в заказ не вносятся никакие изменения, статус paid сохраняется до конца срока жизни статистики.
В случае внесения изменений заказ в статусе Paid может перейти в любой статус, кроме processing.
Теги <price> и <profit> должны содержать реальную стоимость заказа и профит, быть отличными от нуля.
За заказы в статусе PAID мы ожидаем получить комиссию соответственно значениям в теге <profit>

* **CANCELLED** - заказ отменен. В этот статус бронирование может быть переведено из статусов processing и paid.
Теги <price> и <profit> должны быть больше нуля, в <price> мы ожидаем получить значение цены заказа, который пытался забронировать пользователь, в <profit> - рассчитанный % комиссии от этой цены.
Заказы в статусе CANCELLED не включаются в счет по итогам месяца, комиссию за них мы не ожидаем.

* **REFUND** - возвраты, за которые Aviasales возвращает комиссию, согласно договору. В этот статус бронирование может быть переведено только из статуса paid. Теги <price> и <profit> должны быть больше нуля. Значения в тегах <price> и <profit> после перехода заказа из PAID в REFUND сохраняются.
Если покупка и возврат произошли в текущем месяце, то такие заказы, переведенные в статус REFUND,  не включаются в итоговый счет, комиссию за них мы не ожидаем.
Если покупка произошла раньше, и комиссию за заказ мы уже получили, то заказ в API также нужно перевести в статус REFUND, а комиссия за него будет возвращена. Для пересчета общей суммы комиссии нужно подать список вынужденных возвратов в ежемесячном финансовом отчете.

* **PAID_REFUND** - заказы, за которые, согласно договору, комиссия агентству не возвращается. В этот статус бронирование может быть переведено только из статуса paid. Значения в тегах <price> и <profit> после перехода заказа из PAID в PAID_REFUND сохраняются.
За заказы в статусе PAID_REFUND мы ожидаем получить комиссию соответственно значениям в теге <profit>.

* **PART_REFUND** - частичный возврат. В этот статус бронирование может быть переведено только из статуса paid, если имел место возврат части билетов/сегментов, но в самом заказе остался как минимум один оплаченный билет/сегмент. В этом случае заказ должен быть переведен в статус PART_REFUND.
Если возвращенный билет/сегмент попадает под правила для REFUND (т.е. за эту часть Aviasales должны вернуть комиссию, согласно договору), то у PART_REFUND букинга price уменьшается на сумму возврата. Значение в <price> = стоимость оставшегося заказа, значение <profit> уменьшается соответственно. 
Если возвращенный билет/сегмент попадает под правила для PAID_REFUND, мы ожидаем получить полную комиссию за весь заказ, включая возвращенную часть. Изменений в  <price> и <profit> не происходит.

### Схема валидных переходов статусов
![](https://github.com/KosyanMedia/aviasales-self-service-api/blob/master/states_transitions.png)

### Жизненный цикл бронирования
![](https://github.com/KosyanMedia/aviasales-self-service-api/blob/master/lifecycle.png)

## Список направлений

### Пример запроса
`curl 'http://example.ru/api/supported_directions?partner=aviasales&password=secret'`

### Пример ответа
`MOW,LED`

`LED,MOW`

`...`

`MOW,KUF`

`KUF,MOW`

### Содержание ответа

Мы ожидаем получить в ответе пары IATA-кодов городов вылета и прилёта.