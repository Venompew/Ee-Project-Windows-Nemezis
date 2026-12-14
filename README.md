# Enemy Eye — Nemezis (Windows)

Ta kopia Enemy Eye jest przygotowana dla świata **Third**. Program monitoruje otwarte karty Minibia, wykrywa graczy z lokalnej listy enemy i wysyła alerty Discord z miejscem przypisanym do postaci. Obsługuje też prywatne polecenia `Status` oraz `Search "Player name"`.

## Uruchomienie

1. Zainstaluj Node.js 22 lub nowszy oraz GitHub CLI.
2. Zaloguj GitHub CLI do konta mającego dostęp do prywatnego repozytorium: `gh auth login`.
3. Uruchom `start-enemy-eye.cmd`. Przy pierwszym starcie aplikacja utworzy lokalne pliki ustawień z szablonów.
4. Zaloguj się do Minibia w oknie Enemy Eye Chrome. Monitorowanie rusza po załadowaniu postaci.
5. Uzupełnij pliki lokalne opisane niżej. Zmiany są wczytywane w trakcie działania programu.

Przy każdym starcie program sprawdza gałąź `main` tego repozytorium. Gdy pojawi się nowy commit, pobiera aktualizacje plików programu i szablonów, zachowuje lokalne ustawienia oraz uruchamia się ponownie. Do prywatnego repozytorium loguje się przez GitHub CLI; token nie jest zapisywany w plikach Enemy Eye. Jeśli GitHub CLI nie jest zalogowane, program zgłosi pominięcie aktualizacji i uruchomi bieżącą wersję.

## Pliki ustawień

- `config.json` — ustawienia działania i Chrome, takie jak ścieżka do Chrome, port CDP, profil, tryb Low-RAM i interwał anty connection loss. Utworzone z `config.example.json`.
- `monitors.json` — przypisania postaci do lokalizacji. Każdy wpis ma `playerName` i `locationLabel`. Szablon `monitors.example.json` zawiera dostępne miejsca z pustymi nickami.
- `discord.json` — webhook Discorda w polu `webhookUrl`. Traktuj ten plik jak hasło.
- `enemy-list.json` — własne nicki i gildie enemy oraz `statusGuilds`, czyli gildie uprawnione do poleceń prywatnych.
- `guild-members.json` — lista członków obserwowanych gildii; ich nicki są dodawane do enemy. Ten plik jest częścią danych projektu i może być aktualizowany osobno.

Pliki `config.json`, `monitors.json`, `discord.json` i `enemy-list.json` są lokalne i pomijane przez Git. Aktualizacje repozytorium mogą więc zmieniać rdzeń programu i szablony bez nadpisywania Twoich przypisań ani webhooka. Starszy `config.json` zostanie użyty do jednorazowego przeniesienia istniejących przypisań, webhooka i listy enemy przy pierwszym uruchomieniu tej wersji.

## Funkcje

- Monitorowanie wielu kart i postaci Chrome przez dane klienta gry.
- Alerty enemy z nazwą postaci monitorującej i przypisaną lokalizacją.
- Lista gildii i nicków w oddzielnych plikach JSON.
- Prywatne `Status` zwraca stan działania i wykryte postacie na skonfigurowanych miejscach.
- Prywatne `Search "Player name"` uruchamia Exiva dla zalogowanych postaci i zwraca odpowiedzi serwera. Dostęp do poleceń kontroluje `statusGuilds`.
- Opcjonalny sygnał ruchu co najmniej co 5 minut można włączyć w `config.json`.

Zmiana ustawień Chrome zadziała po zamknięciu profilu Enemy Eye i ponownym uruchomieniu programu.
