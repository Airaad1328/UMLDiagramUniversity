# Ticket Service

## Опис
В нас є основні класи для зберігання 
Ticket це абстрактний клас 
а AirTicket, BusTicket, TrainTicket це наслідники 

Також є клас User для зберігання користувачів сервісу 
User
Тобто мається на увазі шо корисутвач авторизуеться и може 
подивитися квитки придбати їх можна використовувати JWT наприклад

## API
### GET 
 - /ticket
### POST
 - /ticket/air
 - /ticket/bus
 - /ticket/train

## Що потрібно
 - JDK 17+
 - Sring Boot
 - Spring Web
 - Spring Security
