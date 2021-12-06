Lista najczęsciej zadawanych pytań w związku z pluginem FunnyGuilds.

Spis treści:
* Mgła przy wchodzeniu na teren gildii/opuszczaniu terenu gildii
* Co to jest wersja nightly i gdzie ją mogę pobrać?
* Gdzie znajdę listę uprawnień do FunnyGuilds?
* Nie działają mi tagi, scoreboardy i punkty pod nickiem
* Hologramy z najlepszymi gildiami
* Integracja z CombatLogX

<hr>

**Q: Mgła przy wchodzeniu na teren gildii/opuszczaniu terenu gildii**<br>
**A:** W pliku `config.yml` zmień
```
notification-boss-bar-flags:
- CREATE_FOG
```
na
```
notification-boss-bar-flags: []
```

<hr>

**Q: Co to jest wersja nightly i gdzie ją mogę pobrać?**<br>
**A:** Wersje nightly to najbardziej aktualne wersje pluginu zawierające wszystkie aktualne zmiany w kodzie źródłowym. Co parę wersji nightly wypuszczana jest oficjalna wersja, więc jeżeli nie chcesz czekać, możesz po prostu pobierać je tutaj:  [FunnyGuilds Nightly](https://ci.insertt.dev/job/FunnyGuilds/) <br>
**Uwaga:** Po pobraniu tej wersji będzie wyskakiwał komunikat o dostępności nowej wersji. Dzieje się tak, ponieważ updater uwzględnia tylko oficjalne wersje - bez nightly. Komunikat należy wtedy po prostu zignorować.

<hr>

**Q: Gdzie znajdę listę uprawnień do FunnyGuilds?**<br>
**A:** Listę uprawnień można znaleźć [tutaj](https://github.com/FunnyGuilds/FunnyGuilds/wiki/%5BPL%5D-Permisje).

<hr>

**Q: Nie działają mi tagi, scoreboardy i punkty pod nickiem**<br>
**A:** Najczęstszym powodem tego typu błędów jest inny plugin używający scoreboardów i elementów związanych z nimi jak np. tagi teamów nad głową czy punkty pod nickiem. Z uwagi na brak sensownego API ze strony Bukkita, każdy plugin próbuje rejestrować swoje scoreboardy, co jest powodem wielu konfliktów. Przykładem może być Scoreboard Stats, który do poprawnego działania wspiera opcję `compatibility mode`. Jeżeli plugin nie posiada podobnej opcji w configu, to jest niekompatybilny z FunnyGuilds.

<hr>

**Q: Jak ustawić hologramy z najlepszymi gildiami?**<br>
**A:** [Przykładowa konfiguracja hologramów przy użyciu PlaceholderAPI, HolographicExtension oraz HolographicDisplays](https://github.com/FunnyGuilds/FunnyGuilds/issues/1400#issuecomment-759867633)

<hr>

**Q: Jak zintegrować plugin z CombatLogX**<br>
**A:** Przede wszystkim pamiętaj, aby nie testować tego z uprawnieniami administratora/`op`, gdyż CombatLogX nie zabija takich użytkowników. 
Zwróć również uwagę na ustawienia wyświetlanych wiadomości po śmierci, gdyż CombatLogX może nadpisywać wiadomość ustawioną w FunnyGuilds.