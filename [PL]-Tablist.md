### UWAGA! Przedstawiona konfiguracja posiada nową składnię! Zostanie ona wprowadzona dopiero w nowej aktualizacji FunnyGuilds!
(Poradnik wiki posiada drobne różnice w konfiguracji skupiające się na cudzysłowach, apostrofach, przecinkach itd.)
***
### Lista graczy na serwerze
Lista graczy inaczej "TabList" służy do pokazywania informacji o gildii, graczu, serwerze, topce itd.
Możesz zmienić wygląd Tablisty za pomocą konfiguracji. (pliki config.yml oraz messages.yml)
Tutaj zostały opisane dokładnie wszystkie ustawienia dotyczące Tablisty.  
#### Zanim rozpoczniesz, trzy rady:
- Dobrym edytorem tekstu do zmieniania konfiguracji jest [Notepad++](https://notepad-plus-plus.org/downloads/), posiada on podświetlanie składni co bardzo ułatwi nam pracę.
- Aby szybko się poruszać po konfiguracji i znaleźć odpowiednie linijki polecam użyć skrótu `CTRL + F`, dzięki któremu będziemy mogli szybko wyszukać dany fragment konfiguracji.
- Po przesłaniu nowej konfiguracji nie reloaduj serwera po przez `/reload`! **Użyj komendy `/funnyguilds reload` lub zrestartuj serwer `/restart`.**
***

### Podstawowe ustawienia
W sekcji `player-list:` możemy ustawić wygląd wierszy tablisty.  
Można je numerować **od 1 do 80** maksymalnie. [Tutaj](https://github.com/FunnyGuilds/FunnyGuilds/wiki/%5BPL%5D-Tablist#schemat-numeracji-tablisty) pokazano w jaki sposób są numerowane wiersze tablisty.
> ```yml
> player-list:
>   '1': '&7Nick: &b{PLAYER}'
>   '2': '&7Ping: &b{PING}'
>   '3': '&7Punkty: &b{POINTS}'
>   '4': '&7Zabojstwa: &b{KILLS}'
>   '5': '&7Smierci: &b{DEATHS}'
>   '6': '&7KDR: &b{KDR}'
>   '7': '&7Gildia: &b{G-NAME}'
>   '9': '&7TAG: &b{G-TAG}'
>   '10': '&7Punkty gildii: &b{G-POINTS-FORMAT}'
>   '11': '&7Pozycja gildii: &b{G-POSITION}'
>   '12': '&7Liczba graczy online: &b{G-MEMBERS-ONLINE}'
>   '21': '&7Online: &b{ONLINE}'
>   '22': '&7TPS: &b{TPS}'
>   '41': '&bTop 3 Gildii'
>   '42': '&71. &b{GTOP-1}'
>   '43': '&72. &b{GTOP-2}'
>   '44': '&73. &b{GTOP-3}'
>   '61': '&bTop 3 Graczy'
>   '62': '&71. &b{PTOP-1}'
>   '63': '&72. &b{PTOP-2}'
>   '64': '&73. &b{PTOP-3}'
> ```
> Notka: ustawienie znajduje się w pliku **config.yml**
***
### Nagłówek i stopka
Nagłówek i stopka tablisty zostały zaprezentowane [tutaj](https://github.com/FunnyGuilds/FunnyGuilds/wiki/%5BPL%5D-Tablist#schemat-numeracji-tablisty) (nagłówek `player-list-header`) (stopka `player-list-footer`), możesz zmienić ich wygląd w pliku `config.yml`.
> ```yml
> # Wyglad naglowka w liscie graczy.
> player-list-header: '&7FunnyGuilds &b4.9.3 Tribute'
> # Wyglad stopki w liscie graczy.
> player-list-footer: '&c&lWiadomosci braku (pokazujace sie, gdy gracz nie ma gildii) mozna zmienic w pliku messages.yml!'
> ```
> Notka: ustawienie znajduje się w pliku **config.yml**
***

### Informacja o "braku"
Wszystkie informacje o Braku gildii, topki, sojuszników, zastępców itd. możesz zmienić tutaj.
> ```yml
> # <------- No Value Messages -------> #
> gNameNoValue: Brak (G-NAME/NAME)
> gTagNoValue: Brak (G-TAG/TAG)
> gOwnerNoValue: Brak (G-OWNER)
> gDeputiesNoValue: Brak (G-DEPUTIES)
> gDeputyNoValue: Brak (G-DEPUTY)
> gValidityNoValue: Brak (G-VALIDITY)
> gRegionSizeNoValue: Brak (G-REGION-SIZE)
> alliesNoValue: Brak (ALLIES)
> enemiesNoValue: Brak (ENEMIES)
> gtopNoValue: Brak (GTOP-x)
> ptopNoValue: Brak (PTOP-x)
> wgRegionNoValue: Brak (WG-REGION)
> minMembersToIncludeNoValue: Brak (guild-min-members w config.yml)
> ```
> Notka: ustawienie znajduje się w pliku **messages.yml**
***

### Ping wierszy
`player-list-ping:` Dotyczy wyświetlanego pingu przy każdym wierszu tablisty  
<br>
<img src="https://i.ytimg.com/vi/ZHfYATAEwzU/hqdefault.jpg" width="6%" alt="Ping wiersza tablisty">

> ```yml
> # Liczba pingu pokazana przy kazdej komorce.
> player-list-ping: '0'
> ```
> Notka: ustawienie znajduje się w pliku **config.yml**
***

### Zapełnienie wierszy
`player-list-fill-cells:` Jeśli ustawione na `true` wszystkie komurki graczy zostaną zapełnione, nie zważywszy na liczbę graczy online.
> ```yml
> # Czy wszystkie mozliwe komorki maja zostac zapelnione, nie zwazywszy na liczbe graczy online
> player-list-fill-cells: 'true'
> ```
> Notka: ustawienie znajduje się w pliku **config.yml**
***

### Aktywność TabListy
`player-list-enable:` Jeśli ustawione na `true` tablista będzie działała. Jeśli nie chcesz, aby tablista się wyświetlała ustaw na `false`.  
`player-list-update-interval:` Czas w którym tablista ma aktualizować informacje.  
##### UWAGA: Czas jest podawany w tickach! (20 tick to 1 sekunda)
> ```yml
> # Czy tablista ma byc wlaczona
> player-list-enable: 'true'
> # Co ile tickow lista graczy powinna zostac odswiezona
> player-list-update-interval: '20'
> ```
> Notka: ustawienie znajduje się w pliku **config.yml**
***

### Kolor zmiennych
`player-list-use-relationship-colors:` Jeśli ustawione na `true` kolory znaczników `{PTOP-%}` oraz `{GTOP-%}` będą pokolorowane w zależności od relacji gildyjnych [neutralność, sojusz, wojna]. Jeśli nie chcesz, aby kolory tych znaczników były zależne od relacji to ustaw na `false`.
> ```yml
> # Czy zmienne typu {PTOP-%} oraz {GTOP-%} powinny byc pokolorowane w zaleznosci od relacji gildyjnych
> player-list-use-relationship-colors: 'false'
> ```
> Notka: ustawienie znajduje się w pliku **config.yml**
***

### Podstawowe zmienne
Mogą zostać użyte w [skekcji `player-list`](https://github.com/FunnyGuilds/FunnyGuilds/wiki/%5BPL%5D-Tablist#podstawowe-ustawienia) oraz w [nagłówku i stopce](https://github.com/FunnyGuilds/FunnyGuilds/wiki/%5BPL%5D-Tablist#nagłówek-i-stopka)
> ### Spis zmiennych gracza:  
> `{PLAYER}` - nazwa gracza  
> `{WORLD}` - swiat, w ktorym znajduje sie gracz  
> `{PING}` - ping gracza  
> `{PING-FORMAT}` - ping gracza z formatowaniem  
> `{POINTS}` - punkty gracza  
> `{POINTS-FORMAT}` - punkty gracza z formatowaniem  
> `{POSITION}` - pozycja gracza w rankingu  
> `{KILLS}` - liczba zabojstw gracza  
> `{DEATHS}` - liczba smierci gracza  
> `{KDR}` - stosunek zabojstw do smierci gracza  
> `{WG-REGION}` - region WorldGuard'a, na ktorym znajduje sie gracz (pierwszy, jesli jest ich kilka)  
> `{WG-REGIONS}` - regiony WorldGuard'a, na ktorych znajduje sie gracz (oddzielone przecinkami)  
> `{VAULT-MONEY}` - balans konta gracza pobierany z pluginu Vault  

> ### Spis zmiennych gildyjnych:  
> `{G-NAME}` - nazwa gildii do ktorej nalezy gracz  
> `{G-TAG}` - tag gildii gracza  
> `{G-OWNER}` - wlasciciel gildii  
> `{G-DEPUTIES}` - zastepcy gildii  
> `{G-DEPUTY}` - losowy z zastepcow gildii  
> `{G-LIVES}` - liczba zyc gildii  
> `{G-ALLIES}` - liczba sojusznikow gildii  
> `{G-POINTS}` - punkty gildii  
> `{G-POINTS-FORMAT}` - punkty gildii z formatowaniem  
> `{G-POSITION}` - pozycja gildii gracza w rankingu  
> `{G-KILLS}` - suma zabojstw czlonkow gildii  
> `{G-DEATHS}` - suma smierci czlonkow gildii  
> `{G-KDR}` - stosunek zabojstw do smierci czlonkow gildii  
> `{G-MEMBERS-ONLINE}` - liczba czlonkow gildii online  
> `{G-MEMBERS-ALL}` - liczba wszystkich czlonkow gildii  
> `{G-VALIDITY}` - data wygasniecia gildii  
> `{G-REGION-SIZE}` - rozmiar gildii  

> ### Spis pozostalych zmiennych:  
> `{GUILDS}` - liczba gildii na serwerze  
> `{USERS}` - liczba uzytkownikow serwera  
> `{ONLINE}` - liczba graczy online  
> `{TPS}` - TPS serwera (wspierane tylko od wersji 1.8.8+ spigot/paperspigot)  
> `{SECOND}` - Sekunda  
> `{MINUTE}` - Minuta  
> `{HOUR}` - Godzina  
> `{DAY_OF_WEEK}` - Dzien tygodnia wyrazony w postaci nazwy dnia  
> `{DAY_OF_MONTH}` - Dzien miesiaca wyrazony w postaci liczby  
> `{MONTH}` - Miesiac wyrazony w postaci nazwy miesiaca  
> `{MONTH_NUMBER}` - Miesiac wyrazony w postaci liczby  
> `{YEAR}` - Rok  
> `{PTOP-<pozycja>}` - Gracz na podanej pozycji w rankingu (np. `{PTOP-1}`, `{PTOP-60}`)  
> `{GTOP-<pozycja>}` - Gildia na podanej pozycji w rankingu (np. `{GTOP-1}`, `{PTOP-50}`)  
***

### PlaceholderAPI
FunnyGuilds wspiera dodatkowe znaczniki od [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/). 
Po zainstalowaniu wtyczki PlaceholderAPI możesz pobrać nowe znaczniki.  
> Przykładowo, aby posiadać znaczniki dotyczące gracza wystarczy wpisać:  
> _**/papi ecloud download Player**_  
> _**/papi reload**_ 
>  
> Po wykonaniu tej komendy wszystkie znaczniki takie jak ilość HP `%player_health%` będą już obsługiwane w TabList FunnyGuilds.  

Pełną listę możliwych znaczników i komend do nich znajdziesz [tutaj](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders#papi-placeholders-1).

***

### MVdWPlaceholderAPI 
FunnyGuilds wspiera dodatkowe znaczniki od [MVdWPlaceholderAPI](https://www.spigotmc.org/resources/mvdwplaceholderapi.11182/). 
Po zainstalowaniu wtyczki możesz używać znaczników od MVdWPlaceholderAPI w tablist.
***

### BungeeTabListPlus
FunnyGuilds wspiera takze placeholdery w BungeeTabListPlus. Więcej informacji na ten temat pojawi się [tutaj](#).
***

### Schemat numeracji TabListy.  
- `player-list-header` Nagłówek  
- `player-list-footer` Stopka  
- `Slot X` Wiersz nr X  
<div align="center">
    <img src="https://imgur.com/eJ1sgRg.png" width="80%" alt="Schemat wyglądu listy">
</div>

***
