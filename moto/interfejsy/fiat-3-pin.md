# Fiat 3-pin

Rozwiązanie producenta

## Zastosowanie

Wybrane starsze modele grupy Fiat mogą mieć to przyłącze diagnostyczne.

## Parametry elektryczne i czasowe

Trzystykowe złącze przyłączane do konkretnego sterownika, zwykle dla toru K-line. Dokumentacja konkretnego pojazdu określa piny, poziomy i czasy.

## Inicjalizacja

Ustal wariant według dokumentacji ECU; procedura inicjalizacji zależy od używanego protokołu.

## Adapter i Linux

Przejściówka Fiat 3-pin z odpowiednim zasilaniem interfejsu i kompatybilnym KKL. Sprawdź udokumentowane API i sterownik. Przy porcie szeregowym pySerial zapewnia dostęp do portu, a obsługę sygnału i protokołu realizuje się lokalnie.

## Pułapki

Sprawdź osobne zasilanie adaptera i dobór gniazda sterownika przed połączeniem.

## Praca zdalna

`czasy-krytyczne`. W przypadku surowego interfejsu pomiar i obsługa czasów sygnału powinny działać przy kablu.
