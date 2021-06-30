Projekt na zaliczenie przedmiotu TIN.
Sam projekt polegał na stworzeniu czatu, na którym można tworzyć tematyczne kanały. Każdy użytkownik weryfikowany jest z pomocą loginu i hasła. Dodatkowo może być zalogowany z kilku urządzeń niezależnie na to samo konto.
Użytkownik, aby skorzystać z aplikacji, domyślnie korzysta z przeglądarki.



Użyte technologie:
Czat - SignalR.
Połączenie głosowe - WebRTC
Baza danych, w której przechowujemy wiadomości, loginy, hasła i składy poszczególnych grup.
Sama baza jest bazą no-sql, MongoDB, która stawiana jest z pomocą dockera.