## PL Podsumowanie
Projekt na zaliczenie przedmiotu TIN.
Sam projekt polegał na stworzeniu czatu, na którym można tworzyć tematyczne kanały. Każdy użytkownik weryfikowany jest z pomocą loginu i hasła. Dodatkowo może być zalogowany z kilku urządzeń niezależnie na to samo konto.
Użytkownik, aby skorzystać z aplikacji, domyślnie korzysta z przeglądarki.

Użyte technologie:
- Czat - SignalR.
- Baza danych, w której przechowujemy wiadomości, loginy, hasła i składy poszczególnych grup.
- Sama baza jest bazą no-sql, MongoDB, która stawiana jest z pomocą dockera.

## EN Summary
The following repository contains a course credit project for Internet Technologies subject.
Web application found here is a local network chat, allowing the users to create labelled text channels. To keep track of identities, a simple, registration-less authentication has been implemented, even allowing for one user to be logged in from multiple devices.
By default, the client is web browser based.

Technologies used:
- SignalR - Transmission of chat messages and images
- MongoDB - Storage of messages and login credentials