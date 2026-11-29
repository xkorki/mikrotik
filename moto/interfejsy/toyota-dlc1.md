# Toyota DLC1

Rozwiązanie producenta

## Zastosowanie

Starsze pojazdy Toyota mogą mieć to przyłącze diagnostyczne.

## Parametry elektryczne i czasowe

Firmowe złącze serwisowe, często w komorze silnika; funkcje pinów zależą od modelu. Dokumentacja konkretnego pojazdu określa piny, poziomy i czasy.

## Inicjalizacja

Ustal wariant według dokumentacji ECU; procedura inicjalizacji zależy od używanego protokołu.

## Adapter i Linux

Tester i przewód Toyota pasujące do wariantu DLC1. Sprawdź udokumentowane API i sterownik. Przy porcie szeregowym pySerial zapewnia dostęp do portu, a obsługę sygnału i protokołu realizuje się lokalnie.

## Pułapki

DLC1 jest oznaczeniem złącza, a sposób odczytu zależy od wersji i sterownika.

## Praca zdalna

`czasy-krytyczne`. W przypadku surowego interfejsu pomiar i obsługa czasów sygnału powinny działać przy kablu.
