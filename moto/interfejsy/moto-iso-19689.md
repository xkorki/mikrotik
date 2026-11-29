# Motocykle i złącza diagnostyczne

ISO 19689 oraz wymagania dla kategorii L (UE)

## Zastosowanie

W starszych i części dedykowanych zastosowań występują złącza producentów. ISO 19689 opisuje standaryzowane przyłącze motocykli i motorowerów.

## Parametry elektryczne i czasowe

Parametry elektryczne zależą od pojazdu i wyprowadzonej magistrali, np. K-line albo CAN. ISO 19689 opisuje również obwody złącza.

## Inicjalizacja

Potwierdź dokumentację złącza i protokół dla kategorii, modelu oraz rynku, potem zastosuj właściwą inicjalizację.

## Adapter i Linux

Kabel dopasowany do przyłącza producenta lub ISO 19689 i interfejs zgodny z magistralą. SocketCAN z ISO-TP dla zgodnego CAN albo pySerial i lokalny stos dla K-line.

## Pułapki

W UE obowiązki OBD pod Euro 5 dla kategorii L są zależne od podkategorii i etapu OBD. Sama zgodność środowiskowa nie określa pełnego zakresu diagnostyki producenta.

## Praca zdalna

`czasy-krytyczne`. Na starszym motocyklu z K-line brama utrzymuje czasy sesji przy kablu, a przy CAN stosuje się tryb can-surowy.

[ISO 19689](https://www.iso.org/standard/66030.html), [Rozporządzenie UE 168/2013](https://eur-lex.europa.eu/legal-content/PL/TXT/?uri=CELEX%3A32013R0168)
