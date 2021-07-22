Folder ten zawiera dwa skrypty.
init.bat, służący do utworzenia bazy danych opartej na dockerze - operacja wymagana jednorazowo. Baza budowana jest na podstawie pliku dockerfile, w której można edytować dane jej dotyczące takie jak login, nazwa i hasło. Zmiana tych danych wymagałaby wprowadzenia zmiany w CONNECTION_STRING pliku MongoConnect.cs z projektu czatSerwerTin.
start.bat, służący do uruchomienia bazy danych - baza danych automatycznie zamyka się po wyłączeniu konsoli.

## EN
This folder represents the database deployed within the project.
Two scripts contained within have the following functionality:
- init.bat - initialize in-container database with Docker
  - the script is to be used once, upon first deployment
  - uses dockerfile file to inform the db structure, local network address and login credentials
  - adjusting the latter 2 requires changes in ~/czatSerwerTin/MongoConnect.cs
- start.bat - launches an instance of database container and starts listening in for requests
  - to close the instance simply terminate the terminal window
