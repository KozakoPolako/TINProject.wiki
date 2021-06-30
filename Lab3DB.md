Folder ten zawiera dwa skrypty.
init.bat, służący do utworzenia bazy danych opartej na dockerze - operacja wymagana jednorazowo. Baza budowana jest na podstawie pliku dockerfile, w której można edytować dane jej dotyczące takie jak login, nazwa i hasło. Zmiana tych danych wymagałaby wprowadzenia zmiany w CONNECTION_STRING pliku MongoConnect.cs z projektu czatSerwerTin.
start.bat, służący do uruchomienia bazy danych - baza danych automatycznie zamyka się po wyłączeniu konsoli.
