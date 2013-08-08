## Requesting price/availability

Request example:
  `curl 'http://hostname.com/api/search?from=BKK&to=BOM&date1=2012-09-25&date2=2012-10-01&adults=2&children=1&infants=1&cabin=Y&partner=jtrdr&password=pass'` 

Request parameters:
*  from - IATA code of departure city/airport
*  to - IATA code of arrival city/airport
*  date1 - YYYY-MM-DD date of departure
*  date2 - YYYY-MM-DD date of departure for a roundtrip journey. Sould be omitted for oneway searches
*  adults - "1" if omitted!
*  children - "0" by default
*  infants - "0" by default
*  cabin -  preferred booking class. "Y" for economy, "C" for business, "F" for first/premium. Empty by default (no preference)
*  partner - partner company identificator. We will send 'aviasales' value
*  password - password of current partner

Response example:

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
         <departure>BKK</departure>
         <departureDate>2012-09-25</departureDate>
         <departureTime>09:55</departureTime>
         <arrival>BOM</arrival>
         <arrivalDate>2012-09-25</arrivalDate>
         <arrivalTime>11:10</arrivalTime>
         <equipment>735</equipment> 
         <cabin>Y</cabin>
        </flight>
       </segment>
      </variant>
    <variant>
    ...more variants...
    </variants>


* Server should respond in 30 seconds or less.
* All non HTTP 200 responses are errors. Response should contain text description of error.
* All HTTP 200 responses are successful responses.

Response content:
* /variants - root element containing ticket variants.
* //variant - full flight variant
* variant/price - total price for all the passengers.
* variant/currency - code of currency used in price. For example RUB.
* variant/url - deeplink to variant page for booking.
* variant/validatingCarrier - IATA code of ticket issuing airline
* variant/segment - 1 elements for one way, 2 for roundtrip
* variant/segment/flight - 1..n, more than one if there're connecting points in the requested leg
* //flight - one hop flight information 
* flight/operatingCarrier - airline IATA code (2 latin letters) aircraft belongs to this airline
* flight/marketingCarrier - airline IATA code (2 latin letters) of code sharing airline. Should be specified if differs with operatingCarrier
* flight/number - 2..4 digits, full flight number is (operatingCarrier + number)
* flight/departure - departure airport IATA code (3 latin letters)
* flight/departureDate - departure date, 'YYYY-MM-DD', local
* flight/departureTime - departure time, 'HH:MM', local
* flight/arrival - arrival airport IATA code (3 latin letters)
* flight/arrivalDate - arrival date, 'YYYY-MM-DD', local
* flight/arrivalTime - arrival time, 'HH:MM', local
* flight/equipment - IATA (or russian domestic) aircraft/bus/train equipment type code. several letters/digits
* flight/cabin - cabin class. could be 'F' for 'first', 'C' for 'business', 'Y' for 'economy/couch'

Client redirects user browser to the url from variant/url tag. Client is also able to add tracking marker (also called sub-id) string to variant/url URL to track customers.
Full deeplink booking URL built as follows: variant/url + '&marker' + marker_value. marker_value is a string containing 256 characters or less.
Markers should be returned as a part of booking information in statistics.

## Sales reporting

Statistics request example:

  `curl 'http://hostname.com/api/statistics?date1=2012-05-01&date2=2012-06-01&partner=aviasales&password=secret'`

Statistics request parameters:

*  date1 - YYYY-MM-DD date
*  date2 - YYYY-MM-DD date
*  partner - partner identifier
*  password - password of current partner

response should contain all bookings created between date1 and date2

Statistics response example:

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

Statistics response content:

* /bookings - root element containgin all bookings
* //booking - information on one booking
* booking/id - unique identifier of booking
* booking/created_at - YYYY-MM-DD HH:MM date and time of booking in UTC time
* booking/marker - marker sent to booking deeplink in GET parameter marker
* booking/from - origin IATA
* booking/to - destination IATA
* booking/price - prices of tickets
* booking/profit - metasearch agency profit for this booking
* booking/currency - currency for fields price and profit
* booking/state - state of booking. Possible values PROCESSING/PAID/CANCELLED
* bookings/segment - same as in search results
* bookings/validatingCarrier - same as in search results
* bookings/adults - Adults
* bookings/children - Children 
* bookings/infants - Infants 

**Please use this online tool to validate your implementation of gate API: http://gate-checker.appspot.com/**