# Ee Project Windows Nemezis — Enemy Eye Windows

Ta wersja używa tego samego modelu co bot ze zrzutu: uruchamia osobny profil Chrome z portem zdalnego debugowania i odpytuje stan gry przez JavaScript w karcie, a nie przez piksele ani rozszerzenie.

## Świat gry

Ta kopia jest przygotowana dla świata **Nemesis**. Przy logowaniu wybierz postać z tego świata. Ta wersja używa własnego profilu Chrome i portu CDP 9334, więc działa niezależnie od drugiej kopii. Enemy Eye nie wybiera świata za Ciebie — wybór postaci/świata wykonaj w Minibia.
Składy gildii Molotov i Resistencia latina nie są w tej kopii włączone, ponieważ zapisane składy pochodzą ze świata Genesis. Lista enemy zawiera członków Suicide Squads i New World Order z Nemesis; składy w `guild-members.json` są migawkami ze stron Minibia.

## Konfiguracja

1. Wymaga Node.js 22 lub nowszego.
2. Uruchom `start-enemy-eye.cmd`. Program utworzy `config.json` przy pierwszym uruchomieniu i automatycznie otworzy Chrome z Minibią.
3. Otwórz utworzony `config.json` i uzupełnij `enemyNames`, `enemyGuilds` oraz `discordWebhookUrl`. Zapisane zmiany zostaną wczytane na bieżąco. Opcjonalnie wpisz `playerName`, jeśli program ma obserwować tylko postać o tym nicku.
4. Zaloguj się do Minibia w otwartym oknie Chrome. Monitor zacznie działać po załadowaniu postaci.

Program używa portu `9334` i profilu `%LOCALAPPDATA%\EnemyEye\ChromeProfile`, osobnych od zwykłego Chrome i portu `9333` z przykładu. Port można zmienić w `config.json`.

## Ustawienia

- `chromePath` — ścieżka do `chrome.exe`.
- `profilePath` — osobny profil Chrome dla Enemy Eye.
- `debugPort` — lokalny port CDP; nasłuchuje wyłącznie na `127.0.0.1`.
- `lowRamMode` — ogranicza dodatki i usługi działające w tle oraz pamięć podręczną Chrome. Domyślnie `true`.
- `keepGameDrawingInBackground` — utrzymuje rysowanie gry w zasłoniętym oknie Chrome.
- `backgroundTabsAtFullSpeed` — wyłącza obniżanie priorytetu i ograniczanie timerów kart w tle; może zwiększyć użycie CPU.
- `antiConnectionLoss` — wysyła co zadany czas Shift + strzałka, obracając postać w miejscu zgodnie ze sterowaniem Minibia. Domyślnie `true`.
- `antiConnectionLossIntervalMinutes` — odstęp między sygnałami w minutach; minimum to 5.
- `gameUrl` — adres otwierany przy starcie Chrome.
- `playerName` — filtr postaci używany w trybie pojedynczej lokalizacji. Puste pole monitoruje wszystkie karty Minibia w tym profilu.
- `loginWaitMinutes` — ile czekać na zalogowanie przed zakończeniem bezczynnego programu.
- `locationLabel`, `enemyNames`, `discordWebhookUrl` — domyślna etykieta alertu, wspólna lista nicków i webhook.
- `guild-members.json` — lista członków obu gildii pobrana ze stron Minibia; nicki są automatycznie dodawane do listy enemy. Aktualizuj ją, edytując ten plik. Alert członka gildii zawiera `Gildia`, `Gracz` i `Lokalizacja`; pozostali enemy zachowują dotychczasowy format.
- `monitors` — lista przypisań postać–miejsce. W `config.json` znajdziesz przygotowane lokalizacje; wpisz nick w `playerName`, a puste wpisy są pomijane., np. `[{"playerName":"Rybak John","locationLabel":"Kazo North Bless"},{"playerName":"Druga Postać","locationLabel":"Inne miejsce"}]`. Gdy lista nie jest pusta, Enemy Eye przypisuje alert do właściwego miejsca na podstawie postaci w danej karcie.

Zmiany w `enemyNames`, `enemyGuilds`, `monitors`, etykietach i webhooku są wczytywane na bieżąco. Opcje uruchamiania Chrome działają dopiero przy nowym uruchomieniu profilu: zamknij wszystkie okna profilu Enemy Eye, a potem uruchom monitor ponownie. Webhook jest zapisany lokalnie w tym pliku; nie udostępniaj go.

## Diagnostyka

W konsoli powinny pojawić się linie `Minibia tabs`, `monitored characters` i `visible players`. Jeśli `Minibia tabs` jest większe od zera, ale postać pozostaje `waiting for login`, upewnij się, że strona jest w grze na `minibia.com` i sprawdź, czy `playerName` zgadza się z nickiem postaci.


## Prywatny status

Wpisanie `Status` w prywatnej wiadomości do monitorowanej postaci zwraca stan skonfigurowanych lokacji. Odpowiedź jest dostępna dla członków gildii wskazanych w `statusGuilds` w `config.json`; składy są w `guild-members.json`. Puste pola postaci przy lokacjach należy uzupełnić nickami.

Wysłanie `Search "Player name"` w prywatnej wiadomości do dowolnej zalogowanej postaci uruchamia czar Exiva na wszystkich zalogowanych postaciach i odsyła zebrane komunikaty. Polecenie jest dostępne dla członków gildii z `statusGuilds`. Wynik zależy od odpowiedzi serwera i zgody Exiva ustawionej w grze; brak komunikatu jest raportowany jako brak wyniku.
