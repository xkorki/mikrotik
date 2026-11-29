# VAG 2x2

Rozwiązanie producenta

## Zastosowanie

Wybrane starsze modele VW i Audi mogą mieć to przyłącze diagnostyczne.

## Parametry elektryczne i czasowe

Dwie dwustykowe wtyczki oddzielają zasilanie i linie diagnostyczne, zwykle K/L. Dokumentacja konkretnego pojazdu określa piny, poziomy i czasy.

## Inicjalizacja

Ustal wariant według dokumentacji ECU; procedura inicjalizacji zależy od używanego protokołu.

## Adapter i Linux

Dedykowana przejściówka 2x2 i zgodny VAG KKL. Sprawdź udokumentowane API i sterownik. Przy porcie szeregowym pySerial zapewnia dostęp do portu, a obsługę sygnału i protokołu realizuje się lokalnie.

## Pułapki

Przejściówka fizyczna nie dodaje obsługi protokołu KWP1281.

## Praca zdalna

`czasy-krytyczne`. W przypadku surowego interfejsu pomiar i obsługa czasów sygnału powinny działać przy kablu.

[Ross-Tech, zastosowania adaptera 2x2](https://www.ross-tech.com/vag-com/cars/applications/passat.html)
