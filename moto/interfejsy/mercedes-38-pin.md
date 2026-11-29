# Mercedes-Benz okrągłe 38-pin

Rozwiązanie producenta

## Zastosowanie

Wybrane starsze modele Mercedes-Benz mogą mieć to przyłącze diagnostyczne.

## Parametry elektryczne i czasowe

Własne złącze z liniami diagnostycznymi przypisanymi do modułów. Dokumentacja konkretnego pojazdu określa piny, poziomy i czasy.

## Inicjalizacja

Ustal wariant według dokumentacji ECU; procedura inicjalizacji zależy od używanego protokołu.

## Adapter i Linux

Tester z kablem 38-pin i wyborem właściwego toru diagnostycznego. Sprawdź udokumentowane API i sterownik. Przy porcie szeregowym pySerial zapewnia dostęp do portu, a obsługę sygnału i protokołu realizuje się lokalnie.

## Pułapki

Stałe podłączenie do jednej linii może dać dostęp tylko do jednego modułu.

## Praca zdalna

`czasy-krytyczne`. W przypadku surowego interfejsu pomiar i obsługa czasów sygnału powinny działać przy kablu.
