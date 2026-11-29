# Ford EEC-IV (złącze autotestu)

Rozwiązanie producenta

## Zastosowanie

Starsze pojazdy Forda z EEC-IV mogą mieć to przyłącze diagnostyczne.

## Parametry elektryczne i czasowe

Własne przyłącze autotestu; sposób sygnalizowania wyniku zależy od wersji sterownika. Dokumentacja konkretnego pojazdu określa piny, poziomy i czasy.

## Inicjalizacja

Ustal wariant według dokumentacji ECU; procedura inicjalizacji zależy od używanego protokołu.

## Adapter i Linux

Czytnik EEC-IV przeznaczony dla danego pojazdu i rynku. Sprawdź udokumentowane API i sterownik. Przy porcie szeregowym pySerial zapewnia dostęp do portu, a obsługę sygnału i protokołu realizuje się lokalnie.

## Pułapki

Odróżnij przyłącze autotestu od późniejszego OBD-II oraz od odmiennych wersji okablowania EEC-IV.

## Praca zdalna

`czasy-krytyczne`. W przypadku surowego interfejsu pomiar i obsługa czasów sygnału powinny działać przy kablu.
