# Konwencje programów diagnostycznych

Środowisko docelowe to Linux i Python 3. Każdy interfejs ma własny katalog, np. `obd2-elm327/`, `kline-kwp2000/` lub `can-uds/`. README programu powinien podać zależności, obsługiwane adaptery, miejsce wykonywania logiki i przykład odczytu.

Domyślny tryb to tylko odczyt. Każdy zapis, w tym kasowanie DTC, wymaga jawnej flagi `--zezwol-na-zapis` i jednoznacznego wskazania operacji i sterownika. Zerwanie tunelu kończy operację, a ponowne połączenie nie ponawia zapisu automatycznie.

Każda sesja zapisuje log, również przy błędzie połączenia. Zapisuj czas UTC, interfejs, typ operacji, wynik, błędy i czas wykonania. Filtruj dane identyfikujące pojazd lub klienta oraz dane dostępowe. Domyślnie zapisuj metadane i zdekodowane pola z listy dozwolonej, bez pełnego zrzutu ramek.

Przy ELM327/STN przesyłaj kompletne polecenia tekstowe i utrzymuj jedną kolejkę na adapter. Przy KKL wykonuj inicjalizację i wymianę wrażliwą na czasy na bramie. Przy surowym CAN wykonuj ISO-TP na bramie i przesyłaj całe komunikaty diagnostyczne przez tunel. Poziomy ryzyka operacji opisuje [katalog zakresu diagnozy](../katalog/zakres-diagnozy.yaml).
