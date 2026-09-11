# API EN

## 1. Requesting flight options with prices

### 1.1. Request examples

One Way request:

`curl 'https://example.ru/api/search?from=MOW&to=LED&date1=2017-09-25&adults=2&children=1&infants=1&cabin=Y&partner=avsl&password=pass&locale=ru&currency=rub&market=ru'`

Round Trip request:

`curl 'https://example.ru/api/search?from=MOW&to=LED&date1=2017-09-25&date2=2017-10-01&adults=2&children=1&infants=1&cabin=Y&partner=avsl&password=pass&locale=ru&currency=rub&market=ru'`

Multi-city (Open Jaw) request:

`curl 'https://example.ru/api/search?from=MOW&to=LED&date1=2017-09-25&from2=LED&to2=IKT&date2=2017-10-01&from3=IKT&to3=VVO&date3=2017-10-03&adults=2&children=1&infants=1&cabin=Y&partner=avsl&password=pass&locale=ru&currency=rub'`

The endpoint used to request flight options must be available over HTTPS.

### 1.2. Request parameters

* `from` — IATA code of the departure point;
* `to` — IATA code of the destination point;
* `date1` — departure date in `YYYY-MM-DD` format;
* `date2` — return date in `YYYY-MM-DD` format. Must be omitted for one-way searches;
* `adults` — number of adult passengers;
* `children` — number of child passengers aged 2 to 12;
* `infants` — number of infant passengers under 2;
* `cabin` — preferred cabin class:
  * `Y` — economy;
  * `W` — comfort (premium economy);
  * `C` — business;
  * `F` — first;
* `partner` — identifier of the client sending the request;
* `password` — password of the client sending the request;
* `locale` — user locale (`ru` by default);
* `currency` — user currency (`rub` by default);
* `market` — market where the request was generated (`ru` by default).

### 1.3. One Way response example

[XML](https://github.com/KosyanMedia/aviasales-self-service-api/blob/master/search_response_examples/search_oneway.xml)

[JSON](https://github.com/KosyanMedia/aviasales-self-service-api/blob/master/search_response_examples/search_oneway.json)

These files contain examples of the following tags/keys:

* `seats`;
* `totalBaggageCount`;
* `returnBeforeFlight`;
* `returnAfterFlight`;
* `changeBeforeFlight`;
* `changeAfterFlight`;
* `isCharter`;
* `charterType`;
* `technicalStops`.

### 1.4. Round Trip response example

[XML](https://github.com/KosyanMedia/aviasales-self-service-api/blob/master/search_response_examples/search_roundtrip.xml)

[JSON](https://github.com/KosyanMedia/aviasales-self-service-api/blob/master/search_response_examples/search_roundtrip.json)

These files contain an example of the `virtualInterline` tag/key. In the second segment of the second variant, there is a virtual interline connection between flights VZ-3718 and S7-6312.

### 1.5. Open Jaw response example

[XML](https://github.com/KosyanMedia/aviasales-self-service-api/blob/master/search_response_examples/search_openjaw.xml)

[JSON](https://github.com/KosyanMedia/aviasales-self-service-api/blob/master/search_response_examples/search_openjaw.json)

These files contain an Open Jaw itinerary example: HKT-SIN, SIN-KUL, KUL-HKT.

### 1.6. Empty response example

```xml
<?xml version='1.0' encoding='utf-8' ?>
<variants></variants>
```

### 1.7. Response requirements

* The server must return search results in less than 20 seconds.
* All responses with a status other than `HTTP 200` are treated as errors. The response body must contain an error description.
* All responses with the `HTTP 200` status are treated as successful.
* The `BOOKING_PAGE_DEEPLINK` string is a URL leading to the booking page. The booking page language and currency must match the language and currency provided in the request.

### 1.8. Response content

* `/variants` — root element containing flight variants;
* `//variant` — a complete flight variant;
* `price` (required) — total price for all passengers for this flight variant;
* `currency` (required) — currency in which the flight price is specified;
* `url` (required) — deeplink taking the user to the ticket booking page;
* `seats` (optional) — number of tickets available for booking at the specified fare. The value must be a number in the `0..9` range. `0` means that no tickets are available. `9` means that 9 or more tickets are available;
* `commission` (optional) — commission rate for a specific proposal;
* `segment` — flight segments. The first segment is the outbound journey, and the second segment is the return journey;
* `segment/flight` — one or more flights. All flights within a segment are in the same direction;
* `//flight` — information about one flight:
  * `operatingCarrier` (required) — IATA code of the airline operating the flight;
  * `marketingCarrier` (optional) — IATA code of the airline marketing the flight. Must be specified if it differs from the operating airline's IATA code (that is, for a codeshare flight);
  * `number` (required) — flight number;
  * `departure` (required) — IATA code of the departure airport;
  * `departureDate` (required) — departure date in `'YYYY-MM-DD'` format, local time;
  * `departureTime` (required) — departure time in `'HH:MM'` format, local time;
  * `arrival` (required) — IATA code of the arrival airport;
  * `arrivalDate` (required) — arrival date in `'YYYY-MM-DD'` format, local time;
  * `arrivalTime` (required) — arrival time in `'HH:MM'` format, local time;
  * `equipment` (optional) — IATA code of the aircraft or other vehicle operating the service;
  * `cabin` (optional) — cabin class. `"Y"` — economy, `"W"` — comfort or premium economy, `"C"` — business, `"F"` — first;
  * `baggage` (optional) — baggage allowance string in the `{N}PC{WW}x{DDD}` or `{N}PC{WW}x{D}x{D}x{D}` format, where `N` is the number of checked baggage pieces included in the current fare, `WW` is the maximum weight of each piece, `{DDD}` is the sum of dimensions, and `x{D}x{D}x{D}` contains the individual dimensions. Pass an empty value when baggage information is unavailable. Use `0PC` for fares that do not include checked baggage. Dimensions may be omitted. When provided, only one of the following formats is supported: `x{DDD}` or `x{D}x{D}x{D}`;
  * `handbags` (optional) — cabin baggage allowance string in the `{N}PC{WW}x{DDD}` or `{N}PC{WW}x{D}x{D}x{D}` format, where `N` is the number of cabin baggage pieces included in the current fare, `WW` is the maximum weight of each piece, `{DDD}` is the sum of dimensions, and `x{D}x{D}x{D}` contains the individual dimensions. Pass an empty value when cabin baggage information is unavailable. Use `0PC` for fares that do not include cabin baggage. Dimensions may be omitted. When provided, only one of the following formats is supported: `x{DDD}` or `x{D}x{D}x{D}`;
  * `personalItem` (optional) — personal item allowance string in the `{N}PC{WW}x{DDD}` or `{N}PC{WW}x{D}x{D}x{D}` format, where `N` is the number of personal items included in the current fare and `WW` is the maximum weight of each item. Pass an empty value when personal item information is unavailable. Use `0PC` for fares that do not include a personal item. Dimensions may be omitted. When provided, only one of the following formats is supported: `x{DDD}` or `x{D}x{D}x{D}`;
  * `totalBaggageCount` (optional) — total number of checked baggage pieces for all passengers on this flight. Use this field when the number of baggage pieces offered differs from the number of passengers;
  * `virtualInterline` (optional) — indicates that the passenger must check in again between the flight carrying this flag and the next flight. Possible values: `true|false`;
  * `isCharter` (optional) — indicates a charter flight. Possible values: `true|false`;
  * `charterType` (optional) — charter flight type. Possible values: `regular|block`;
  * `fareCode` (optional) — fare code or fare basis for this flight variant. Please provide the actual `fareCode` value. In some cases, it helps us display fare conditions to the user;
  * `isBus` (optional)/`isTrain` (optional) — indicates that the segment is part of a multimodal itinerary and is operated by bus/train. Possible values: `true|false`;
  * `//technicalStop` (optional) — list of technical stops:
    * `airportCode` — IATA code of the technical stop airport;
  * `//fare` (optional) — extended fare conditions for this flight. See section 1.9 for combination examples:
    * `returnBeforeFlight` — information on whether the ticket can be returned before departure:
      * `available` — accepts `true` or `false`;
      * `currency` — penalty currency;
      * `penalty` — penalty amount. If the service is available free of charge, we expect to receive `0`;
    * `returnAfterFlight` — information on whether the ticket can be returned after departure. The nested tags are the same as for `returnBeforeFlight`;
    * `changeBeforeFlight` — information on whether the ticket can be exchanged before departure. The nested tags are the same as for `returnBeforeFlight`;
    * `changeAfterFlight` — information on whether the ticket can be exchanged after departure. The nested tags are the same as for `returnBeforeFlight`.

### 1.9. Fare condition combination examples

**Free return or exchange**

In this example, a return before departure is available. No penalty is charged. The penalty amount is specified as 0 RUB. The currency may be either the currency in which the airline charges its penalties or the ticket price currency.

```xml
<returnBeforeFlight>
  <available>true</available>
  <currency>RUB</currency>
  <penalty>0.00</penalty>
</returnBeforeFlight>
```

**Paid return or exchange without a specified penalty amount**

In this example, a penalty is charged for a return before departure. The penalty amount and currency are not specified.

```xml
<returnBeforeFlight>
  <available>true</available>
</returnBeforeFlight>
```

**Paid return or exchange with a specified penalty amount**

In this example, a penalty is charged for a return before departure. The penalty amount is 2,000 RUB. The currency matches the currency in which the airline charges its penalties.

```xml
<returnBeforeFlight>
  <available>true</available>
  <currency>RUB</currency>
  <penalty>2000.00</penalty>
</returnBeforeFlight>
```

**Return or exchange is not allowed**

In this example, return or exchange is not available. The penalty amount and currency are not specified.

```xml
<returnBeforeFlight>
  <available>false</available>
</returnBeforeFlight>
```

### 1.10. Ticket purchase URL

The user will be redirected to the URL from the `variant/url` tag to purchase tickets. Make sure that the query parameters in the `variant/url` URL comply with the [RFC 3986 standard](https://datatracker.ietf.org/doc/html/rfc3986#section-3.4).

An additional GET parameter, `marker`, is passed to track sales and associate them with visitors.

The ticket purchase URL must be available over HTTPS.

The full booking URL is built as follows:

1. Parse the original deeplink URL from the `variant/url` tag.
2. Add `marker=<marker_value>` to the query parameters.
3. Encode the query parameter section using `urlencode`.

`marker_value` is a string containing no more than 256 characters. We pass this marker when redirecting the user to the ticket purchase page. If the user makes a booking after the redirect, the marker must be included in the booking information returned in sales statistics.

### 1.11. API response validation

A [Fast API testing tool](https://backoffice.aviasales.ru/gate-tester) is available in Aviasales Backoffice. You can use it to check whether your API complies with our format. Contact Integrations Support to request Backoffice access.

An XML API response can be validated against the [XSD schema](https://github.com/KosyanMedia/aviasales-self-service-api/blob/master/search_response_examples/schema.xsd). Example:

```bash
xmllint --noout --schema schema.xsd search_oneway.xml

search_oneway.xml validates
```

A JSON API response can be validated against the [JSON schema](https://github.com/KosyanMedia/aviasales-self-service-api/blob/master/search_response_examples/schema.json). Example:

```bash
pip install check-jsonschema
check-jsonschema --schemafile schema.json search_oneway.json

ok -- validation done
```

## 2. Sales reporting

### 2.1. Request example

```bash
curl 'https://example.ru/api/statistics?date1=2012-05-01&date2=2012-06-01&partner=aviasales&password=secret&locale=ru'
```

The endpoint used to request sales statistics must be available over HTTPS.

### 2.2. Request parameters

* `date1` — date in `YYYY-MM-DD` format;
* `date2` — date in `YYYY-MM-DD` format;
* `partner` — partner identifier;
* `password` — partner password;
* `locale` — locale (`ru` by default).

### 2.3. Response example

The response must contain all bookings made during the period from `date1` through `date2`, inclusive. Regardless of the requested date range, the API response always returns bookings in the final state.

[XML](https://github.com/KosyanMedia/aviasales-self-service-api/blob/master/stat_response_examples/stat.xml)

[JSON](https://github.com/KosyanMedia/aviasales-self-service-api/blob/master/stat_response_examples/stat.json)

`ABC1000` is an example of an order priced at 70,000 RUB with a 4.5% commission. The order state is `PROCESSING`. This example also applies to orders in the `PAID`, `CANCELLED`, `REFUND`, and `PAID_REFUND` states.

The `ABC1000` order also shows the flights that were actually purchased: two segments, where the first segment is the outbound journey and the second segment is the return journey. Each segment contains two flights with a connection between them.

`DEF2000` is an example of an order priced at 100,000 RUB with a 2.5% commission. The order state is `PART_REFUND`. The order contains two segments, outbound and return. One of the segments, priced at 40,000 RUB, was refunded. The order price in sales statistics was changed to 60,000 RUB, and the order commission was recalculated based on the new price. There is no need to remove the refunded segment from the order.

### 2.4. Response content

* `/bookings` — root element containing booking descriptions;
* `//booking` — information about one booking;
* `id` (required) — unique booking identifier;
* `PNR` (required) — booking PNR. This tag may contain multiple PNRs separated by spaces. Example: `W8W8W Y7Y7Y`;
* `created_at` (required) — booking date and time in UTC, in `YYYY-MM-DD HH:MM:SS` format;
* `marker` (required) — marker passed in the `marker` GET parameter when redirecting the user to the ticket purchase page;
* `price` (required) — booking price;
* `profit` (required) — Aviasales profit from this booking;
* `currency` (required) — currency in which the profit and ticket price are specified;
* `state` (required) — booking state. See section 2.5 for details;
* `adults` (required) — number of adult passengers;
* `children` (required) — number of child passengers aged 2 to 12;
* `infants` (required) — number of infant passengers under 2;
* `segment` (optional) — information about the flights included in the purchased ticket. The `segment` and `flight` tags/keys in the booking statistics response follow the same structure as the `segment` and `flight` tags/keys in the search response;
* `//flight` — information about one flight:
  * `operatingCarrier` — IATA code of the airline operating the flight;
  * `number` — flight number;
  * `departure` — IATA code of the departure airport;
  * `departureDate` — departure date in `'YYYY-MM-DD'` format, local time;
  * `departureTime` — departure time in `'HH:MM'` format, local time;
  * `arrival` — IATA code of the arrival airport;
  * `arrivalDate` — arrival date in `'YYYY-MM-DD'` format, local time;
  * `arrivalTime` — arrival time in `'HH:MM'` format, local time;
  * `equipment` — IATA code of the aircraft or other vehicle operating the service;
  * `cabin` — cabin class: `"Y"` — economy, `"W"` — comfort or premium economy, `"C"` — business, `"F"` — first.

### 2.5. Valid `state` tag values

**`PROCESSING`**

Temporary state. Payment or payment confirmation has not yet been received. An order in the `PROCESSING` state must move to either `PAID` or `CANCELLED` within 3 days.

The `price` and `profit` tags/keys must contain the actual order price and profit. Both values must be greater than zero.

Orders in the `PROCESSING` state are not included in the invoice. However, we expect orders in the `PROCESSING` state to be finalized within 3 days. Therefore, the final monthly report must not contain non-finalized bookings.

**`PAID`**

This state indicates that the order has been paid. If no changes are made to the order, the `PAID` state remains until the end of the statistics retention period. If an order in the `PAID` state is changed, it may move to any state except `PROCESSING`.

The `price` and `profit` tags/keys must contain the actual order price and profit. Both values must be greater than zero.

Aviasales expects to receive the commission specified in the `profit` tag/key for orders in the `PAID` state.

**`CANCELLED`**

This state indicates that the order has been cancelled. An order may move to this state from either `PROCESSING` or `PAID`.

The `price` and `profit` tag/key values must be greater than zero. The `price` tag/key must contain the price of the order the user attempted to book. The `profit` tag/key must contain the commission calculated as a percentage of that price.

Orders in the `CANCELLED` state are not included in the final monthly invoice. Aviasales does not expect to receive commission for them.

**`REFUND`**

This state is assigned to an order when both of the following conditions are met:

* all tickets/segments in the order have been refunded;
* the agreement with Aviasales states that Aviasales returns commission for refunds.

An order may move to this state only from the `PAID` state.

The `price` and `profit` tag/key values must be greater than zero. The values must remain the same as they were when the order was in the `PAID` state.

If both the purchase and refund took place in the current month, the order is not included in the final monthly invoice. Aviasales does not expect to receive commission for it.

If the purchase took place earlier and Aviasales has already received commission for the order, the order must be moved to the `REFUND` state in the API. Aviasales will return the commission for this order. To recalculate the total commission amount, attach a list of involuntary refunds to the monthly financial report.

**`PAID_REFUND`**

This state is assigned to an order when both of the following conditions are met:

* all tickets/segments in the order have been refunded;
* the agreement with Aviasales states that Aviasales does not return commission for refunds.

An order may move to this state only from the `PAID` state.

The `price` and `profit` tag/key values must be greater than zero. The values must remain the same as they were when the order was in the `PAID` state.

Aviasales expects to receive the commission specified in the `profit` tag/key for orders in the `PAID_REFUND` state.

**`PART_REFUND`**

This state is assigned to an order when only some of the tickets/segments have been refunded and at least one paid ticket/segment remains in the order.

An order may move to this state only from the `PAID` state.

The `price` and `profit` tag/key values for an order in the `PART_REFUND` state must be changed when all of the following conditions are met:

* the agreement with Aviasales states that Aviasales returns commission for refunds;
* the order was moved from the `PAID` state to the `PART_REFUND` state;
* the refunded tickets/segments are covered by the commission refund terms in the agreement.

In this case, the `price` tag/key value is reduced by the refund amount. The `profit` tag/key value is calculated as a percentage of the new `price` tag/key value, that is, the price reduced by the refund amount.

If the agreement with Aviasales states that Aviasales does not return commission for refunds, Aviasales expects to receive the full commission for the entire order, including the refunded tickets/segments. The `price` and `profit` tag/key values must not change.

### 2.6. Valid order state transitions

![Valid order state transitions](https://github.com/KosyanMedia/aviasales-self-service-api/blob/master/states_transitions.png)

### 2.7. Booking lifecycle

![Booking lifecycle](https://github.com/KosyanMedia/aviasales-self-service-api/blob/master/lifecycle.png)

### 2.8. API response validation

A [Fast API testing tool](https://backoffice.aviasales.ru/gate-tester) is available in Aviasales Backoffice. You can use it to check whether your API complies with our format. Contact Integrations Support to request Backoffice access.

An XML API response can be validated against the [XSD schema](https://github.com/KosyanMedia/aviasales-self-service-api/blob/master/stat_response_examples/schema.xsd). Example:

```bash
xmllint --noout --schema schema.xsd stat.xml

stat.xml validates
```

A JSON API response can be validated against the [JSON schema](https://github.com/KosyanMedia/aviasales-self-service-api/blob/master/stat_response_examples/schema.json). Example:

```bash
pip install check-jsonschema
check-jsonschema --schemafile schema.json stat.json

ok -- validation done
```

## 3. Requesting the list of supported routes

### 3.1. Request example

```bash
curl 'https://example.ru/api/supported_directions?partner=aviasales&password=secret'
```

The endpoint used to request the list of supported routes must be available over HTTPS.

### 3.2. Response example

```text
MOW,LED
LED,MOW
...
MOW,KUF
KUF,MOW
```

### 3.3. Response content

The response must contain pairs of departure and arrival city IATA codes. The IATA codes in each pair are separated by a comma. Each response line contains one pair.
