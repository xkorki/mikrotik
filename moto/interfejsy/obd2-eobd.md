# Ogólne OBD-II i EOBD

SAE J1979 / ISO 15031-5 (klasyczne usługi)

## Zastosowanie

Standardowe usługi diagnostyczne związane z emisjami, m.in. DTC, dane bieżące i freeze frame.

## Parametry elektryczne i czasowe

Warstwę elektryczną, prędkość i czasy wymiany określa użyty protokół niższej warstwy.

## Inicjalizacja

Po zestawieniu komunikacji sprawdź obsługiwane PID-y i usługi.

## Adapter i Linux

ELM327 lub STN z obsługą magistrali pojazdu. Użyj python-OBD lub pySerial z interpreterem szeregowym.

## Pułapki

Dostęp do układów spoza standardowego zakresu zależy od diagnostyki producenta. Kasowanie DTC może usuwać ramki zamrożone i resetować gotowość monitorów.

## Praca zdalna

`adapter-inteligentny`. Interpreter lokalnie prowadzi transmisję pojazdową, a serwer wysyła kompletne polecenia i odbiera odpowiedzi.

[Dokumentacja ELM327](https://www.elmelectronics.com/wp-content/uploads/2017/01/ELM327DS.pdf)
