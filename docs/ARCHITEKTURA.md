# Support AI — architektura (szkic v0.1, 2026-11-28)

Status: szkic do akceptacji właściciela. Nic z tego nie jest jeszcze zbudowane.

## Cel

Małe urządzenie zostawiane u klienta (firma, warsztat samochodowy, serwis), przez które
AI zdalnie diagnozuje i naprawia to, co klient zlecił — bez instalowania czegokolwiek
na sprzęcie klienta i bez zmian w jego sieci.

## Zasady

1. **Na zlecenie i za zgodą.** Dostęp tylko do celu wskazanego w zleceniu.
2. **Nieinwazyjnie i odwracalnie.** Nie zmieniamy struktur, których zlecenie nie dotyczy.
   Wypięcie urządzenia kończy dostęp.
3. **W pełni logowane.** Każda sesja ma zapis: kto, kiedy, do czego, co zmienił.
4. **Urządzenie nie trzyma sekretów.** Tylko własny klucz, unieważniany zdalnie.
   Hasła klienta i klucze AI zostają w centrum.
5. **Niezależnie od sprzętu.** Wszystko na standardach (WireGuard, SSH), żeby działało
   na MikroTiku, GL.iNet, Raspberry Pi, mini-PC.
6. **Własny kod od zera, otwarte protokoły** (OSDP, Wiegand, ONVIF/RTSP).

## Składniki

```
[cel u klienta] --port 2-- [URZĄDZENIE] --port 1/LTE--> internet --> [CENTRUM] <-- AI (T3 Code)
  serwer, laptop,           brama sieciowa              WireGuard     hub, logi,
  sterownik                 (sam dzwoni do centrum)                   zlecenia, sekrety
```

- **Urządzenie (brama).** Port 1: wyjście na internet (sieć klienta albo modem LTE).
  Port 2: cel naprawy. Zestawia tunel WireGuard do centrum; nie wymaga otwierania
  portów u klienta. Firewall przepuszcza z tunelu tylko ruch do celu ze zlecenia.
- **Centrum.** Serwer WireGuard, rejestr urządzeń i klientów, rejestr zleceń,
  sejf na dane dostępowe klienta, zapis sesji, unieważnianie kluczy.
- **Most do AI.** Udostępnia AI narzędzia w ramach zlecenia (SSH do celu, transfer
  plików, podgląd WWW). AI nie zna haseł — most wstrzykuje je po swojej stronie.
- **Baza wiedzy.** Programy i procedury diagnostyczne per branża, wspólne z innymi
  projektami.

## Ustalenia sprzętowe (RB750Gr3 / RB760iGS)

Potwierdzone w oficjalnych źródłach MikroTik:

- Oba modele to MT7621A, architektura MMIPS, 256 MB RAM, 16 MB flash (RB750Gr3
  potwierdzony na stronie produktu).
- Kontenery RouterOS działają tylko na arm, arm64 i x86 — **na tych modelach nie ruszą**.
- WireGuard jest wbudowany w RouterOS v7.

Z researchu delegata, jeszcze niesprawdzone przez zarządcę:

- OpenWrt wspiera oba modele (ramips/mt7621); po flashu zostaje 3–5 MB, więc własny
  agent wymaga extroot na microSD/USB.
- Powrót do RouterOS przez Netinstall zachowuje licencję, o ile nie nadpisze się
  partycji `hard_config`.
- WireGuard na MT7621: ok. 80–140 Mbps.
- Programy Go wymagają `GOMIPS=softfloat`; Docker na tym sprzęcie nierealny.

**Wniosek:** te MikroTiki nadają się na bramę sieciową, nie na komputer dla AI.
Praca AI odbywa się w centrum, przez tunel. Na fabrycznym RouterOS v7 brama działa
bez przeróbek; OpenWrt jest potrzebne tylko, gdyby na urządzeniu miał działać własny
program.

## Pierwszy pion: IT / serwery / WWW

Scenariusz wzorcowy: naprawa i przebudowa WordPressa w intranecie klienta.

1. Centrum na zwykłym Linuksie: WireGuard, rejestr urządzeń, zapis sesji.
2. Brama programowa (Linux/VM z dwoma interfejsami) jako zamiennik urządzenia do testów.
3. Most do AI: sesja SSH do celu w ramach zlecenia, z pełnym zapisem.
4. Test end-to-end na własnym testowym WordPressie.
5. Dopiero potem sprzęt: konfiguracja RouterOS v7 jako bramy, próba na pierwszej sztuce.

## Otwarte decyzje

- Gdzie stoi centrum (ai1, VPS, Cloudflare Tunnel jako zapas).
- RouterOS v7 kontra OpenWrt — po teście na pierwszej sztuce.
- Sposób włączania dostępu przez klienta (sam kabel, przycisk, potwierdzenie w panelu).
- Wzór zgody/zlecenia i zakres raportu dla klienta.
