# SAE J1850 VPW

SAE J1850

## Zastosowanie

Jednoprzewodowy wariant J1850 spotykany w starszych północnoamerykańskich autach GM.

## Parametry elektryczne i czasowe

Wariant VPW koduje dane zmienną długością impulsu, nominalnie 10,4 kbit/s, przy poziomie aktywnym około 8 V.

## Inicjalizacja

Adapter nadaje ramkę po wykryciu wolnej magistrali i obsługuje synchronizację oraz arbitraż.

## Adapter i Linux

ELM327 lub STN z fizycznym stopniem VPW. Komendy interpretera przez pySerial lub python-OBD.

## Pułapki

Sam pin 2 nie rozstrzyga zgodności. Dobierz adapter obsługujący VPW, w tym jego stopień elektryczny.

## Praca zdalna

`adapter-inteligentny`. Adapter z transceiverem VPW koduje czasy impulsów i obsługuje ramkę lokalnie.

[Dokumentacja ELM327](https://www.elmelectronics.com/wp-content/uploads/2017/01/ELM327DS.pdf)
