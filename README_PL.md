# Shattered World — Total War v0.2.4 (Auto-start & Diagnostics)

**To pełna paczka zastępująca naszą wcześniejszą v0.2.3**, NIE modyfikacja Workshop 3269158091. Wymaga oryginalnego Shattered World 2879990706. Starszy mod z Workshop 3269158091 to „Shattered World — Balanced and BattleRoyal” (2024; opis 1.7.x), nie zawiera kodu tej nakładki.

## Najważniejszy naprawiony problem

W v0.2.3 `sw_tw_enabled` było ustawiane WYŁĄCZNIE przez kliknięcie decyzji „Uruchom wojnę totalną”. Dlatego samo włączenie moda w playsecie NIE rozpoczynało żadnej wojny. v0.2.4 domyślnie aktywuje tryb podczas startu NOWEJ kampanii (`on_game_started_after_lobby`). Dodatkowy monthly fallback próbuje zainicjalizować stare zapisy po pierwszym pulsie miesięcznym. `sw_tw_initialized` i `sw_tw_disabled` zapobiegają samoczynnemu ponownemu włączeniu po ręcznej pauzie.

## Dodatkowe usprawnienia

- Usunięto filtr `aggressive_diplomatic_plays_permitted = yes` dla **obrońców** (nadal obowiązuje dla agresora), by nie odrzucać sąsiadów z powodów niezwiązanych z możliwością ich zaatakowania.
- Zmienna `sw_tw_weekly_tick_pending` automatycznie wygasa po 14 dniach, więc jeden nieskuteczny callback nie blokuje harmonogramu na zawsze.
- Zmienna debug `sw_tw_weekly_tick_count` rośnie przy każdym obsłużonym cotygodniowym evencie. `sw_tw_last_successful_roll` i `sw_tw_last_play_attempt` są ustawiane, gdy odpowiedni etap algorytmu faktycznie zostanie osiągnięty.
- W Decyzjach dodano `TEST: Wymuś jedną wojnę AI`, który z pominięciem szansy i blokady próbuje utworzyć jeden natychmiastowy konflikt pomiędzy pokojowymi sąsiadami AI.
- Zachowano rosnącą szansę (+1/+6/+11/+16 pp), 90-dniowy cooldown, aneksję, poborowych i wskaźnik szansy na karcie kraju.

## Instalacja (Windows)

1. Wyłącz wcześniej zainstalowaną wersję `SW_TotalWar_Addon` w launcherze.
2. Skopiuj folder `SW_TotalWar_Addon` i plik `SW_TotalWar_Addon.mod` do `Dokumenty\Paradox Interactive\Victoria 3\mod\`. Zastąp starą zawartość.
3. W playsecie ustaw: (1) **Shattered World — Every state a country (2879990706)**, (2) **Shattered World — Total War v0.2.4**. **Nie włączaj** jednocześnie v0.2.3 i v0.2.4.
4. Zrób kopię zapisu, najlepiej uruchom **nową kampanię** i przesuń czas gry o 7–30 dni.
5. Wejdź w Decyzje. Powinieneś widzieć „Wstrzymaj wojnę totalną” (bo tryb jest włączony automatycznie). „Uruchom wojnę totalną” pojawia się po wyłączeniu.
6. Obserwuj wzrost wskaźnika szansy krajów AI. W testowym zapisie kliknij `TEST: Wymuś jedną wojnę AI`. Jeśli nie powstanie konflikt, problem występuje w definicji celu wojennego lub efekcie `create_diplomatic_play`, a nie w losowaniu szansy.

## Diagnostyka

Otwórz `Dokumenty\Paradox Interactive\Victoria 3\logs\error.log` po testowej próbie (NOWY PLIK LOGU po uruchomieniu). Szukaj fraz: `sw_tw_`, `create_diplomatic_play`, `war_goal`, `modifier_type`, `unknown effect`, `invalid scope`, `on_game_started_after_lobby`. Zwróć uwagę, czy modyfikator szansy rośnie co tydzień. Jeśli nie, zdarzenie nie jest wywoływane albo jego efekty nie działają.

## Ograniczenia

- **Nie uruchomiono silnika Victoria 3.** Testy archiwum, nawiasów i zgodności odniesień NIE potwierdzają działania w grze.
- Pakiet zachowuje `supported_version=1.13.*` z poprzednich paczek. Dla 1.15.X wymaga sprawdzenia API skryptowego i pliku błędów.
- Nie można stwierdzić, czy kod moda Workshop 3269158091 jest zgodny z v0.2.4, ponieważ jego strona udostępnia opis, nie pliki źródłowe. Najpewniejszy test: pozostaw aktywne tylko Shattered World 2879990706 i tę nakładkę.
- „TEST: Wymuś jedną wojnę AI” to przycisk debug: używaj w osobnym zapisie.
