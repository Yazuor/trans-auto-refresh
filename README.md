# Trans Auto Refresh

Automatyczne odswiezanie ofert frachtowych w Trans.eu przez Tampermonkey.

Aktualna wersja **4.52**

### Poprawka 4.52

- Po zawieszeniu listy skrypt ponownie wyszukuje usługę i ponawia odczyt. Po dwóch zawieszeniach odśwież kartę prowadzącą klawiszem F5. Po błędzie 404 pierwszej strony skrypt ponawia odczyt raz w danym cyklu.
- Powtarzające się identyfikatory liczą się tylko raz. Skrypt pomija ukryte publikacje i przerywa cykl przy zapętlonej liście.
- Podczas weryfikacji po 429 skrypt wstrzymuje kolejne wysyłki i czeka na wynik pierwotnej operacji Trans.eu. Sam nie powtarza wysyłki w trakcie weryfikacji. Niepotwierdzony wynik nie zwiększa licznika sukcesów.
- Pozostają dotychczasowe ustawienia tempa, limitów i autorów. Po instalacji odśwież wszystkie otwarte karty Trans.eu.

### Poprawka 4.51

Auto Refresh pobiera kolejne strony ofert w tle przez usługę Trans.eu. Po aktualizacji otwórz **Frachty → Dodane** i zostaw kartę otwartą.

### Poprawka 4.50

Panel działa w kartach Trans.eu. Jedna karta odświeża oferty, a pozostałe pokazują wspólny stan i mogą przejąć pracę po jej zamknięciu. Po pięciu kolejnych błędach 404 dla różnych ofert skrypt pobiera świeżą listę. Druga taka seria wstrzymuje odświeżanie i pokazuje komunikat „Odśwież kartę Trans.eu”.

### Poprawka 4.49

Poprawiona obsługa odpowiedzi natywnego odświeżania: XHR, fetch, Promise oraz Observable. Usuwa przypadki błędnego oczekiwania na XHR przy innym sposobie obsługi odpowiedzi. Skrypt nadal korzysta z natywnej akcji platformy i nie wysyła dodatkowego żądania PUT. Zachowano limity, tempo i obsługę błędów 401/429.

## Instalacja

1. Zainstaluj rozszerzenie **Tampermonkey** w przegladarce.
2. Otworz link instalacyjny:

   https://raw.githubusercontent.com/Yazuor/trans-auto-refresh/refs/heads/main/Trans%20Auto%20Refresh.user.js

3. Tampermonkey pokaze okno instalacji skryptu. Kliknij **Zainstaluj**.
4. Wejdz na:

   https://platform.trans.eu/freights/sent

Panel uruchomi się automatycznie na stronach Trans.eu. Odświeżanie prowadzi jedna karta z dostępnym natywnym mechanizmem platformy.

## Co robi skrypt

- pobiera oferty bezposrednio z API Trans.eu,
- odswieza oferty natywnym mechanizmem Trans.eu,
- pomija oferty w cooldownie,
- ogranicza duplikaty,
- odklada oferty z bledem 429 i nadaje im priorytet w kolejnym cyklu,
- pobiera strony listy pojedynczo i bezpiecznie ponawia strone po GET 401/403,
- pilnuje, aby skrypt nie pracowal podwojnie w kilku kartach,
- pokazuje dashboard z licznikami i statusem,
- zapisuje ostatnie bledy w panelu **Logi**.

## Ustawienia

Ustawienia sa dostepne pod ikona kola zebatego w dashboardzie.

Najwazniejsze opcje:

- start cyklu co ile minut,
- lokalny cooldown,
- limit ofert na cykl z rotacyjnym przechodzeniem listy,
- pauza po bledzie 429,
- pauza prewencyjna po okreslonej liczbie ofert,
- wlaczanie i wylaczanie autorow ofert.

Zmiany w ustawieniach zaczynaja dzialac od nastepnego cyklu.

## Logi bledow

Przycisk **Logi** w dashboardzie pokazuje ostatnie bledy.

Dostepne akcje:

- **Kopiuj** - kopiuje pelna liste bledow do schowka,
- **Wyczysc** - usuwa lokalna historie bledow.

Limit historii: **50 ostatnich bledow**. Wpisy 429 zawieraja dane potrzebne do
rozpoznania ograniczenia lub wyzwania Cloudflare.

## Zdalna konfiguracja

Skrypt pobiera plik:

https://raw.githubusercontent.com/Yazuor/trans-auto-refresh/refs/heads/main/config.json

Przykladowa konfiguracja:

```json
{
  "enabled": true,
  "latestVersion": "4.52",
  "message": ""
}
```

Znaczenie pol:

- `enabled: true` - skrypt dziala,
- `enabled: false` - skrypt zostaje zdalnie zatrzymany,
- `latestVersion` - najnowsza opublikowana wersja,
- `message` - komunikat wyswietlany w dashboardzie.

Konfiguracja jest pobierana przy starcie, a podczas pracy ponownie nie czesciej
niz raz na 2 godziny. Blad pobrania nie zatrzymuje skryptu.

## Aktualizacje

Tampermonkey sprawdza aktualizacje skryptow automatycznie.

Po opublikowaniu nowej wersji:

1. wrzuc nowy plik `Trans Auto Refresh.user.js`,
2. ustaw w `config.json` nowy numer `latestVersion`,
3. uzytkownicy zobacza komunikat o dostepnej aktualizacji.
