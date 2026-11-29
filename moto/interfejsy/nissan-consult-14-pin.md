# Nissan CONSULT 14-pin

Rozwiązanie producenta

## Zastosowanie

Wybrane starsze Nissany mogą mieć to przyłącze diagnostyczne.

## Parametry elektryczne i czasowe

Własne przyłącze i szeregowa komunikacja CONSULT pierwszej generacji. Dokumentacja konkretnego pojazdu określa piny, poziomy i czasy.

## Inicjalizacja

Ustal wariant według dokumentacji ECU; procedura inicjalizacji zależy od używanego protokołu.

## Adapter i Linux

Interfejs CONSULT 14-pin obsługujący sygnały danego ECU. Sprawdź udokumentowane API i sterownik. Przy porcie szeregowym pySerial zapewnia dostęp do portu, a obsługę sygnału i protokołu realizuje się lokalnie.

## Pułapki

Nie utożsamiaj sprzętu 14-pin z testerem CONSULT-II i jego obsługą nowszych złączy.

## Praca zdalna

`czasy-krytyczne`. W przypadku surowego interfejsu pomiar i obsługa czasów sygnału powinny działać przy kablu.
