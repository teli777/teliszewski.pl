# teliszewski.pl

Strona-wizytówka: jeden statyczny plik HTML z mapą doświadczenia (canvas, bez bibliotek), CV w PDF.

## Struktura

- `public/` – dokładnie to, co leży na serwerze w `/var/www/cv` (strona, CV, obrazek do podglądu linku `podglad.jpg`).
- `serwer/nginx-cv.conf` – konfiguracja nginx: HTTPS, `www` → bez `www`, stary adres `/666` → `/`, log pobrań CV.
- `serwer/wdroz-strone` – wdrożenie z repo; kopiuje `public/` i podmienia konfigurację nginx (z `nginx -t` i powrotem przy błędzie).
- `serwer/cv-pobrania` – kto pobrał CV: `sudo cv-pobrania [ile]`.
- `serwer/instaluj_wdrazanie.txt` – jednorazowa instalacja powyższego na serwerze + certyfikat dla `www`.
- `zrodla/podglad.html` – źródło obrazka `podglad.jpg` (nie idzie na serwer).

## Aktualizacja strony

1. Zmiana w `public/` lub `serwer/`, commit, push.
2. Na serwerze: `sudo wdroz-strone` (gałąź `main`) albo `sudo wdroz-strone nazwa-gałęzi`.

Obrazek `podglad.jpg` (1200×630) generuje się z `zrodla/podglad.html` zrzutem ekranu w Chromium.

## Decyzje

- Strona ma `noindex` (meta i nagłówek `X-Robots-Tag`) – do zmiany, gdy zapadnie decyzja o widoczności w Google.
- Telefon i e-mail są składane w przeglądarce (ochrona przed prostymi botami). Pełne dane są w PDF.
- Mapa na telefonie: pionowy ruch palcem przewija stronę (`touch-action: pan-y`), poziomy obraca mapę.
  Na komputerze kółko przewija stronę, Ctrl + kółko przybliża mapę.
