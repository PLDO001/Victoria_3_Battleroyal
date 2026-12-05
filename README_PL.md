# Total War v0.2.6 — Shattered World 1.15

Wersja eksperymentalna dla Victoria 3 1.15.*. Wymaga [Shattered World – Every State a Country (1.15 Updated)](https://steamcommunity.com/sharedfiles/filedetails/?id=3844840157). Kuromi's AI 8.0 (3227982912) jest opcjonalny. Obie przesłane paczki deklarują zgodność z 1.15.*. Nie włączaj starego Shattered World (2879990706).

## Instalacja
Pobierz ZIP repozytorium i rozpakuj. Usuń starą nakładkę SW_TotalWar_Addon (nie Shattered World) i skopiuj nowy folder SW_TotalWar_Addon oraz SW_TotalWar_Addon.mod do Dokumenty/Paradox Interactive/Victoria 3/mod. Kolejność: Shattered World 1.15 Updated, opcjonalnie Kuromi's AI, Total War v0.2.6. Zacznij nową kampanię testową.

## Mechanika
Automatyczny start, tygodniowa szansa +1/+6/+11/+16 pp przy progach 25/50/75%, limit 100%, preferowanie słabszego sąsiada, potem dowolny kwalifikujący się sąsiad (niezależny, nie zdecentralizowany, bez rozejmu z agresorem i bez aktywnego konfliktu). Państwa AI mogą atakować gracza poza testową decyzją. Po potwierdzonym wejściu w konflikt licznik jest zerowany i nakładana blokada 90 dni. Próba niepotwierdzona nie zeruje licznika. Pobór awaryjny używa braku koszar jako przybliżenia braku armii zawodowej; to nie jest identyczne z liczbą regularnych jednostek.

## Diagnostyka
1. Sprawdź decyzję Wstrzymaj wojnę totalną.
2. Przesuń czas o 7–30 dni i sprawdź wskaźnik kraju.
3. Kliknij TEST: Wymuś jedną wojnę AI. Odczekaj jeden dzień.
4. Sprawdź error.log i zmienne kraju: sw_tw_weekly_tick_count, sw_tw_last_successful_roll, sw_tw_last_no_target, sw_tw_last_play_attempt, sw_tw_last_play_confirmed, sw_tw_last_play_failed. Potwierdzenie oznacza wejście w jakikolwiek konflikt, nie dowód utworzenia dokładnie tej wojny ani aneksji.
5. Jeśli nadal brak wojen, prześlij świeży error.log oraz wersję gry. Plik debugowy można uzyskać także przez script_docs w konsoli debug.

Nowa baza zawiera 676 państw startowych i po 5 poziomów koszar. Poprawiono identyfikator koszar w warunku poboru na building_barrack, zgodny z historią budynków nowej bazy. Nie zmieniano budynków startowych, algorytmu wojen ani harmonogramu w tej wersji. Nie testowano silnika. Szczególnej weryfikacji wymagają cel aneksji, wyświetlanie modyfikatora i tworzenie formacji w 1.15. Nie kopiujemy plików Kuromi ani Shattered World.
