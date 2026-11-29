# BMW okrągłe 20-pin

Rozwiązanie producenta

## Zastosowanie

Starsze BMW mogą mieć to przyłącze diagnostyczne.

## Parametry elektryczne i czasowe

Okrągłe gniazdo, często w komorze silnika; wariant toru zależy od sterownika. Dokumentacja konkretnego pojazdu określa piny, poziomy i czasy.

## Inicjalizacja

Ustal wariant według dokumentacji ECU; procedura inicjalizacji zależy od używanego protokołu.

## Adapter i Linux

Kabel 20-pin i interfejs BMW odpowiedni dla sterownika, także do starszego ADS, gdzie wymagany. Sprawdź udokumentowane API i sterownik. Przy porcie szeregowym pySerial zapewnia dostęp do portu, a obsługę sygnału i protokołu realizuje się lokalnie.

## Pułapki

Obecność przejściówki do J1962 nie gwarantuje obsługi starszego ADS.

## Praca zdalna

`czasy-krytyczne`. W przypadku surowego interfejsu pomiar i obsługa czasów sygnału powinny działać przy kablu.
