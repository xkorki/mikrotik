# DoIP

ISO 13400

## Zastosowanie

Transport diagnostyczny sieci IP, m.in. dla UDS. Na przyłączu OBD wariant Ethernet podlega ISO 13400-4; wyprowadzenia zależą od połączenia.

## Parametry elektryczne i czasowe

Typowe przewodowe połączenie testera to Ethernet 100BASE-TX. DoIP używa UDP do wykrywania i TCP do sesji diagnostycznej.

## Inicjalizacja

Brama uzyskuje łączność IP z pojazdem, wykrywa DoIP, zestawia TCP i wykonuje aktywację routingu.

## Adapter i Linux

Kabel lub interfejs DoIP o wyprowadzeniach i sygnale aktywacji zgodnych z pojazdem. Użyj systemowego interfejsu Ethernet, lokalnego klienta DoIP i warstwy UDS, np. udsoncan.

## Pułapki

Rozgłoszenia UDP zwykle nie przechodzą przez tunel trasowany. Sprawdź aktywację Ethernetu i czasy sesji bramy pojazdu.

## Praca zdalna

`czasy-krytyczne`. Brama prowadzi lokalne wykrywanie, aktywację i utrzymanie sesji DoIP, a serwer przekazuje żądania diagnostyczne przez tunel.

[ISO 13400-2](https://www.iso.org/standard/13400-2)
