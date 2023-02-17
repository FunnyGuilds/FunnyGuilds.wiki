## Sekcja aktualnie jest w trakcie tworzenia ⚠️

FunnyGuilds posiada wiele wbudowanych placeholderów. W tym miejscu znajdziesz listę oraz informację co dany placeholder zwraca jako swoją wartość.

Jeśli placeholder będzie miał nad sobą napisane `@Deprecated` oznacza to, że dany placeholder może zostać usunięty w przyszłości i nie zalecamy jego użycia. Najczęściej będzie podany zamiennik jaki zalecamy użyć.

### Placeholdery Gracza
> ### - Podstawowe -
> `name`/`player` - Zwraca nick gracza
>
> `ping` - Zwraca aktualny ping gracza 
> 
> `ping-format` - Zwraca aktualny ping gracza, sformatowany z użyciem opcji `ping-format` w `config.yml`
>
> `world` - Zwraca nazwę świata w którym gracz się aktualnie znajduje
> 
> `online` - Zwraca aktualną liczbę graczy online dla tego graczy (nie licząc graczy, których dany gracz nie widzi - przykładowo na `Vanishu`)
>
> ---
>
> ### - Rankingowe -
> `points` - Zwraca aktualną liczbę punktów rankingowych gracza
> 
> `points-format` - Zwraca aktualną liczbę punktów rankingowych gracza, sformatowanych z użyciem opcji `points-format` w `config.yml` 
> 
> `kills` - Zwraca aktualną liczbę zabójstw gracza
> 
> `deaths` - Zwraca aktualną liczbę śmierci gracza 
> 
> `assists` - Zwraca aktualną liczbę asyst gracza
> 
> `logouts` - Zwraca aktualną liczbę wylogowań gracza podczas walki 
> 
> `kdr` - Zwraca KDR gracza (zabójstwa / śmierci) 
> 
> `kda` - Zwraca KDA gracza ((zabójstwa + assysty) / śmierci) 
> 
> ***`@Deprecated`*** `- Zalecamy użycie placeholdera 'position-{typ}' opisanego niżej` <br>
> `position` - Zwraca pozycja gracza w topce punktów rankingowych 
> 
> `position-{typ}` - Pozycja gracza w topce o podanym typie (np. `deaths`). Listę dostępnych (i aktualnie włączonych) typów można znaleźć w configu pod opcją `top.enabled-user-tops` w `config.yml`.
>
> ---
>
> ### Dodatkowe zewnętrzne integracje
> `wg-region` - Aktualny region z WorldGuarda w którym znajduję się gracz
>
> `wg-regions` - Aktualna lista regionów z WorldGuarda w których znajduje się gracz - oddzielone po przecinku
>
> `vault-money` - Aktualny stan konta gracza pobranego przez plugin [Vault](https://github.com/MilkBowl/Vault)

### Placeholdery Gildyjne
TODO