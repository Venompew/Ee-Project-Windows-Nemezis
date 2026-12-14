# Enemy Eye — Nemezis (Windows)

Ta kopia Enemy Eye jest przygotowana dla świata **Third**. Program monitoruje otwarte karty Minibia, wykrywa graczy z lokalnej listy enemy i wysyła alerty Discord z miejscem przypisanym do postaci. Obsługuje też prywatne polecenia `Status` oraz `Search "Player name"`.

## Uruchomienie

1. Zainstaluj Node.js 22 lub nowszy.
2. Uruchom `start-enemy-eye.cmd`. Przy pierwszym starcie aplikacja utworzy lokalne pliki ustawień z szablonów.
3. Zaloguj się do Minibia w oknie Enemy Eye Chrome. Monitorowanie rusza po załadowaniu postaci.
4. Uzupełnij pliki lokalne opisane niżej. Zmiany są wczytywane w trakcie działania programu.

Przy każdym starcie program sprawdza gałąź `main` tego publicznego repozytorium. Gdy pojawi się nowy commit, pobiera aktualizacje plików programu i szablonów, zachowuje lokalne ustawienia oraz uruchamia się ponownie. GitHub CLI ani logowanie nie są potrzebne. Jeśli kiedyś repozytorium stanie się prywatne, można uwierzytelnić pobieranie przez GitHub CLI.

## Pliki ustawień

- `config.json` — ustawienia działania i Chrome, takie jak ścieżka do Chrome, port CDP, profil, tryb Low-RAM, interwał anty connection loss oraz obsługa many. `manaF3Enabled` włącza F3 poniżej `manaF3Threshold`; `manaF3CooldownSeconds` ustawia odstęp ponownego użycia. Utworzone z `config.example.json`.
- `monitors.json` — przypisania postaci do lokalizacji. Każdy wpis ma `playerName` i `locationLabel`. Szablon `monitors.example.json` zawiera dostępne miejsca z pustymi nickami.
- `discord.json` — webhook Discorda w polu `webhookUrl`. Traktuj ten plik jak hasło.
- `enemy-list.json` — własne nicki i gildie enemy oraz `statusGuilds`, czyli gildie uprawnione do poleceń prywatnych. Członkowie `statusGuilds` są pomijani w alertach. Dodatkowe sojusznicze gildie wpisz w `allyGuilds`; alerty obejmują pozostałe gildie i nicki z `enemyNames`.
- `guild-members.json` — lista członków obserwowanych gildii; ich nicki są dodawane do enemy. Ten plik jest częścią danych projektu i może być aktualizowany osobno.

Pliki `config.json`, `monitors.json`, `discord.json` i `enemy-list.json` są lokalne i pomijane przez Git. Aktualizacje repozytorium mogą więc zmieniać rdzeń programu i szablony bez nadpisywania Twoich przypisań ani webhooka. Starszy `config.json` zostanie użyty do jednorazowego przeniesienia istniejących przypisań, webhooka i listy enemy przy pierwszym uruchomieniu tej wersji.

## Funkcje

- Monitorowanie wielu kart i postaci Chrome przez dane klienta gry.
- Alerty enemy z nazwą postaci monitorującej i przypisaną lokalizacją.
- Lista gildii i nicków w oddzielnych plikach JSON.
- Prywatne `Status` zwraca stan działania i wykryte postacie na skonfigurowanych miejscach.
- Prywatne `Search "Player name"` uruchamia Exiva dla zalogowanych postaci i zwraca odpowiedzi serwera. Dostęp do poleceń kontroluje `statusGuilds`.
- Uprawniony członek `statusGuilds` może napisać prywatnie `Alarm <lokalizacja>`. Alarm działa godzinę, potwierdza ustawienie i wysyła prywatne `Watch Out!` po wykryciu członka enemy guild w tym miejscu. `Alarm Off` wyłącza alarmy tego nadawcy.
- Opcjonalny sygnał ruchu co najmniej co 5 minut można włączyć w `config.json`.
- Alert masowego ruchu gildii enemy wysyła `@everyone`, gdy co najmniej 5 unikalnych członków gildii pojawi się w tej samej lokalizacji w ciągu 60 sekund. Próg, okno i 15-minutowy cooldown można zmienić w `config.json`.
- Co 10 minut Discord dostaje podsumowanie unikalnych enemy wykrytych w tym okresie; puste podsumowania są pomijane. Odstęp można zmienić przez `discordSummaryIntervalMinutes`, a funkcję wyłączyć przez `discordSummaryEnabled: false`.
- Pełne logi konsoli są dopisywane po każdym uruchomieniu do `enemy-eye.log` obok programu. Plik jest lokalny i nie trafia do repozytorium.

Zmiana ustawień Chrome zadziała po zamknięciu profilu Enemy Eye i ponownym uruchomieniu programu.
