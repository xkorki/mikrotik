# LIN

ISO 17987

## Zastosowanie

Lokalna magistrala nadwozia stosowana m.in. dla lusterek, czujników i siłowników klimatyzacji.

## Parametry elektryczne i czasowe

Jednoprzewodowa linia odniesiona do masy, typowo przy instalacji 12 V. Ramki są uruchamiane z harmonogramu przez węzeł nadrzędny.

## Inicjalizacja

Interfejs pasywny synchronizuje się z istniejącymi nagłówkami, a normalna diagnostyka warsztatowa często dochodzi przez sterownik nadrzędny.

## Adapter i Linux

Dedykowany interfejs LIN i samochodowy transceiver. Użyj sterownika lub API adaptera; pySerial może obsługiwać interfejs, jeśli jego API jest szeregowe.

## Pułapki

Dostęp bezpośredni do LIN i dostęp przez bramę pojazdu to odrębne przypadki. Drugi nadajnik inicjujący ramki może zaburzyć harmonogram.

## Praca zdalna

`czasy-krytyczne`. Wymiana na bezpośrednio podłączonym LIN zależy od lokalnego harmonogramu ramek i powinna działać przy adapterze.

[ISO 17987-2](https://www.iso.org/standard/85126.html)
