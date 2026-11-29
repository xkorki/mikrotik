# GM ALDL

Rozwiązanie producenta

## Zastosowanie

Starsze pojazdy GM, zwłaszcza północnoamerykańskie mogą mieć to przyłącze diagnostyczne.

## Parametry elektryczne i czasowe

Są różne odmiany ALDL, w tym 160 i 8192 bit/s, zależnie od ECU. Dokumentacja konkretnego pojazdu określa piny, poziomy i czasy.

## Inicjalizacja

Ustal wariant według dokumentacji ECU; procedura inicjalizacji zależy od używanego protokołu.

## Adapter i Linux

Interfejs ALDL dobrany do złącza, ECU i szybkości transmisji. Sprawdź udokumentowane API i sterownik. Przy porcie szeregowym pySerial zapewnia dostęp do portu, a obsługę sygnału i protokołu realizuje się lokalnie.

## Pułapki

Sam kształt przyłącza nie rozstrzyga odmiany ALDL ani szybkości.

## Praca zdalna

`czasy-krytyczne`. W przypadku surowego interfejsu pomiar i obsługa czasów sygnału powinny działać przy kablu.
