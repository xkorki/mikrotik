# SAE J1850 PWM

SAE J1850

## Zastosowanie

Dwuliniowy wariant J1850 spotykany w starszych pojazdach Forda, głównie na rynku północnoamerykańskim.

## Parametry elektryczne i czasowe

Używa pary Bus+ i Bus−, nominalnego poziomu sygnału około 5 V i kodowania szerokością impulsu przy 41,6 kbit/s.

## Inicjalizacja

Adapter nasłuchuje stanu magistrali przed pierwszą ramką i obsługuje jej synchronizację oraz arbitraż.

## Adapter i Linux

ELM327 lub STN z fizycznym stopniem PWM. Komendy interpretera przez pySerial lub python-OBD.

## Pułapki

Sprawdź faktyczną obecność obu linii w adapterze. Przewody TTL i adaptery CAN nie obsłużą tego wariantu.

## Praca zdalna

`adapter-inteligentny`. Adapter z transceiverem PWM utrzymuje czasy impulsów i obsługuje ramkę lokalnie.

[Dokumentacja ELM327](https://www.elmelectronics.com/wp-content/uploads/2017/01/ELM327DS.pdf)
