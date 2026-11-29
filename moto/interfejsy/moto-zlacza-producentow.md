# Złącza producentów motocykli

Przyłącza serwisowe zależne od producenta

## Zastosowanie

Starsze motocykle i część specjalistycznych układów nowszych motocykli wykorzystują przyłącza dopasowane do platformy.

## Parametry elektryczne i czasowe

Liczba styków, wyprowadzenia, poziomy i czasy zależą od pojazdu. Dobierz transceiver do toru, np. K-line albo CAN.

## Inicjalizacja

Sprawdź schemat i dobierz sposób inicjalizacji do funkcji oraz protokołu danego sterownika.

## Adapter i Linux

Użyj przewodu lub interfejsu producenta. Dla zgodnego toru CAN przydatny jest SocketCAN. Dla udokumentowanego adaptera szeregowego można użyć pySerial i lokalnej obsługi protokołu.

## Pułapki

Przed połączeniem sprawdź zarówno wtyczkę, jak i pinout. Wymagania OBD dla kategorii L oraz standaryzowane przyłącze opisano w [ISO 19689 i Euro 5](moto-iso-19689.md).

## Praca zdalna

`czasy-krytyczne`. Gdy przyłącze wyprowadza surowy tor szeregowy, brama zestawia sesję i utrzymuje jej czasy przy kablu.
