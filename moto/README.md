# Diagnostyka pojazdów

Baza wiedzy projektu Support AI. Opisuje połączenie z pojazdem, dostępne dane diagnostyczne i podział pracy między bramę USB w warsztacie a serwer.

- [interfejsy/](interfejsy/) zawiera opisy złączy, magistral i protokołów według warstw.
- [katalog/](katalog/) zawiera indeks interfejsów, grupy producentów, adaptery i zakres diagnozy.
- [pojazdy/](pojazdy/) zawiera karty konkretnych wariantów pojazdów i [szablon](pojazdy/_szablon.yaml).
- [programy/](programy/) zawiera konwencje dla przyszłych narzędzi.

Dodając interfejs, utwórz opis Markdown i wpis w [indeksie](katalog/interfejsy.yaml). Klucze oraz identyfikatory zapisuj małymi literami ASCII z myślnikami. Ścieżki w polu `plik` są względne wobec `moto/`. W polach `zlacze` i `protokoly` używaj identyfikatorów z indeksu. Przy niepewnej informacji dodaj `pewnosc: do-weryfikacji` lub **DO WERYFIKACJI** w Markdown. Podawaj rynek i wariant, jeśli wpływają na ustalenia. Wpisy i przykłady powinny dotyczyć typu pojazdu oraz nie zawierać identyfikatorów egzemplarza, danych osobowych ani danych dostępowych.

Daty w katalogu marek są orientacyjne i dotyczą epok użycia, które mogą się pokrywać. W jednej epoce różne platformy mogą używać innych torów. Pole `protokol-producenta` podaje nazwę protokołu, rodziny usług lub testera, jeśli komunikację handlowo oznacza nazwa narzędzia, jak CONSULT-II. Pusta lista oznacza brak przypisania na poziomie grupy.

## Praca zdalna

Czasy dotyczą pierwszego wyboru architektury na odcinku między bramą USB a serwerem przy opóźnieniu 20–150 ms i jego wahaniach. Dla złączy oraz protokołów działających na różnych transportach wpis opisuje wskazany wariant.

| Tryb | Podział pracy |
| --- | --- |
| `adapter-inteligentny` | Adapter wykonuje operacje czasowe magistrali, a serwer wymienia z nim kompletne polecenia przez tunel TCP. |
| `czasy-krytyczne` | Brama obsługuje inicjalizację, potwierdzenia i utrzymanie sesji przy pojeździe, a serwer wysyła żądania wysokiego poziomu. |
| `can-surowy` | Brama obsługuje surowe CAN oraz lokalny transport, np. ISO-TP i jego sterowanie przepływem. Serwer wymienia gotowe żądania i odpowiedzi. |

## Daty odniesienia

- W USA rok modelowy 1996 to punkt odniesienia dla pełnego obowiązku OBD-II w lekkich pojazdach. [EPA](https://nepis.epa.gov/Exe/ZyPURL.cgi?Dockey=P1007UXP.TXT)
- W UE dla typowych samochodów osobowych EOBD objęło nowe typy benzynowe w 2000 r. i wszystkie objęte typy w 2001 r. Dla typowych diesli M1 analogiczne daty to 2003 i 2004 r. Dla części pojazdów, m.in. cięższych i użytkowych, obowiązywały inne terminy. [Dyrektywa 98/69/WE](https://eur-lex.europa.eu/legal-content/pl/TXT/?uri=CELEX%3A31998L0069)
- W USA od roku modelowego 2008 ISO 15765-4 (CAN) jest wymaganym protokołem standardowej komunikacji OBD dla objętych tym przepisem pojazdów poniżej 8500 lb. [40 CFR, część 86](https://www.govinfo.gov/content/pkg/CFR-2008-title40-vol18/pdf/CFR-2008-title40-vol18-part86.pdf)

## Skala pewności

- `sprawdzone-na-aucie` — potwierdzone naszym pomiarem na konkretnym pojeździe.
- `wg-zrodel` — zebrane z dokumentacji i źródeł publicznych, jeszcze niesprawdzone przez nas na aucie.
- `do-weryfikacji` — informacja niepewna.

Stan na 2026-11-29: żaden wpis nie ma jeszcze statusu `sprawdzone-na-aucie`.
