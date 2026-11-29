# Scenariusz: zdalna diagnostyka auta (szkic v0.1, 2026-11-29)

Status: opis właściciela zebrany w kroki + wnioski techniczne. Nic nie jest zbudowane.

## Przebieg

1. **Start.** Użytkownik wchodzi na specjalny link i zaczyna rozmowę z botem na Telegramie.
2. **Urządzenie.** Dostaje od nas MikroTika albo wgrywa na własnego naszą konfigurację
   startową.
3. **Lobby.** Konfiguracja startowa łączy się tylko z siecią „lobby". Tam urządzenie
   zostaje rozpoznane, pobiera konfigurację końcową i zamyka podgląd ustawień.
   Użytkownik zawsze może urządzenie wyzerować — wtedy znika cała nasza konfiguracja
   i klucze.
4. **Zlecenie.** Użytkownik mówi botowi, co naprawia i co chce zobaczyć (parametry,
   błędy).
5. **Pomiar.** Urządzenie rozmawia z autem przez kabel wpięty w USB i zbiera dane.
6. **Podgląd.** Użytkownik dostaje stronę pod losowym adresem (np.
   `tpktw.com/szymon/<losowy-numer>`) i loguje się kodem od bota. Widzi pomiary
   na osi czasu i może je przewijać (np. dokręca coś przy aucie, potem cofa wykres
   do tej chwili).
7. **Analiza.** Program pomaga zebrać dane i wskazuje prawdopodobną przyczynę usterki.
8. **Czynności.** Odczyt błędów po wpięciu kabla, kasowanie po wymianie części,
   regulacje i adaptacje na życzenie użytkownika.
9. **Praca bez zasięgu.** Urządzenie zapisuje wszystkie dane z czasem lokalnie.
   Po odzyskaniu internetu wysyła je na serwer i dopiero wtedy jest analiza
   (jazda próbna z wpiętym kablem, auto w miejscu bez internetu).

## Wnioski techniczne

- **Praca bez zasięgu wymaga własnego programu i pamięci na urządzeniu.** Fabryczny
  RouterOS tego nie umożliwia. Dla pionu moto na RB750Gr3/RB760iGS oznacza to OpenWrt
  z kartą microSD, a docelowo mniejszy sprzęt ARM z Wi-Fi.
- **Ten sam program rozwiązuje problem kabli KKL**, bo logika protokołu działa przy aucie.
- **Zegar.** Te MikroTiki nie mają podtrzymania zegara. Offline zapisujemy czas liczony
  od startu urządzenia, a prawdziwą datę dopasowujemy przy wysyłce na serwer.
- **Zasilanie w aucie.** RB750Gr3 przyjmuje 8–30 V (potwierdzone), więc działa z instalacji
  12 V; spadek napięcia przy rozruchu może go zrestartować — zapis musi to przetrwać.
- **Zapisy do sterownika.** Odczyt jest domyślny. Kasowanie błędów i adaptacje wymagają
  potwierdzenia użytkownika w bocie; przed każdą zmianą zapisujemy wartość poprzednią.
- **Lobby.** Urządzenie w lobby nie widzi niczego poza serwerem rejestracji. Klucz końcowy
  jest unikalny dla sztuki i unieważniany zdalnie.
- **Strona z pomiarami.** Losowy adres + jednorazowy kod z bota + wygasanie sesji.

## Składniki do zbudowania

| Składnik | Gdzie działa |
|---|---|
| Konfiguracja startowa + lobby | urządzenie / centrum |
| Agent zbierający dane (kabel USB, bufor na karcie, wysyłka) | urządzenie |
| Centrum: rejestr urządzeń, odbiór danych, baza pomiarów w czasie | ai1 |
| Bot Telegram (zlecenia, kody logowania, potwierdzenia zapisów) | ai1 |
| Strona z osią czasu | ai1 / Cloudflare |
| Analiza i podpowiedź usterki (AI + katalog `moto/`) | ai1 |

## Otwarte pytania

- Domena `tpktw.com` należy do właściciela (potwierdzone 2026-11-29), ale wspólny token
  Cloudflare jej nie widzi — trzeba ją dodać do konta albo nadać tokenowi dostęp.
- Czy bot ma być nowy, czy rozszerzeniem istniejącego bota na Telegramie.
- Które kable kupujemy na start (ELM327/STN, KKL).
