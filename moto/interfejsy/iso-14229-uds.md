# UDS

ISO 14229

## Zastosowanie

Usługi diagnostyczne sterowników, zwykle przez ISO-TP na CAN albo DoIP, np. odczyt DTC i identyfikatorów danych.

## Parametry elektryczne i czasowe

Warstwa aplikacji korzysta z parametrów fizycznych transportu. Czasy P2/P2* dotyczą oczekiwania na odpowiedź, a S3 utrzymania sesji.

## Inicjalizacja

Dobierz transport, adres ECU oraz sesję zgodną z dokumentacją sterownika. Odczyt w sesji domyślnej zależy od ECU.

## Adapter i Linux

Adapter CAN dla UDS na CAN lub interfejs Ethernet/DoIP dla UDS na DoIP. Użyj udsoncan z CAN_ISOTP lub can-isotp albo z klientem DoIP.

## Pułapki

Mapowanie identyfikatorów danych i obsługa usług zależą od sterownika. Odpowiedź oczekująca może wydłużyć czas zgodnie z P2*.

## Praca zdalna

`can-surowy`. Dla typowego UDS na surowym CAN brama obsługuje transport ISO-TP, a serwer wymienia kompletne komunikaty UDS.

[ISO 14229 i ISO 13400 w architekturze DoIP](https://www.iso.org/obp/ui?_escaped_fragment_=iso%3Astd%3Aiso%3A13400%3A-2%3Adis%3Aed-3%3Av1%3Aen)
