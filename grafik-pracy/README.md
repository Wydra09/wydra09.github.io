# Grafik pracy

Aplikacja webowa do grafiku zmianowego 12 h (cykl A A W B B W W W), z komentarzami żony, podsumowaniem miesiąca, paskiem płacowym i saldem urlopu. Działa na telefonie i komputerze. Cała aplikacja to jeden plik `index.html` — bez budowania i bez instalacji.

## Tryb lokalny (demo, bez Firebase)

Otwórz `index.html` w przeglądarce albo wrzuć na GitHub Pages (niżej) i zaloguj się PIN-em:

- właściciel: `1234` (pełna edycja grafiku i ustawień)
- żona: `5678` (tylko komentarze do dni)

PIN-y zmień w sekcji **Ustawienia** po zalogowaniu jako właściciel. W trybie lokalnym dane zapisują się tylko w tej jednej przeglądarce (`localStorage`) — zmiany nie synchronizują się między telefonami. Do synchronizacji potrzebny jest Firebase.

> Uwaga: PIN w trybie lokalnym to tylko wygodny podział ról, nie prawdziwe zabezpieczenie. Prawdziwe logowanie daje Firebase Auth.

## Wrzucenie na GitHub Pages

1. Załóż konto na [github.com](https://github.com), jeśli jeszcze nie masz.
2. Utwórz nowe repozytorium, np. `grafik-pracy` (może być publiczne — w kodzie nie ma danych osobowych ani haseł; dane grafiku trzyma Firebase/localStorage, nie repozytorium).
3. Wgraj pliki `index.html`, `README.md` i `firestore.rules` (przycisk **Add file → Upload files** albo `git push`).
4. W repozytorium wejdź w **Settings → Pages**.
5. W sekcji **Build and deployment** wybierz **Deploy from a branch**, gałąź `main`, folder `/ (root)` i zapisz.
6. Po chwili aplikacja będzie dostępna pod adresem `https://TWOJ-LOGIN.github.io/grafik-pracy/`. Otwórz ten link na telefonie i komputerze; na telefonie możesz dodać go do ekranu głównego.

Aktualizacje: po zmianie `index.html` wgraj plik ponownie — GitHub Pages odświeży stronę automatycznie.

## Firebase (synchronizacja właściciel ↔ żona)

Aplikacja używa Firebase Authentication (e-mail/hasło) i Firestore (jeden wspólny dokument `schedule/main` z polami `overrides`, `comments`, `settings`, `monthSettings`). Darmowy plan Spark w zupełności wystarcza.

### 1. Utwórz projekt

1. Wejdź na [console.firebase.google.com](https://console.firebase.google.com) i kliknij **Add project** (Dodaj projekt), np. `grafik-pracy`. Google Analytics możesz wyłączyć.
2. W projekcie kliknij ikonę **`</>`** (Web), zarejestruj aplikację (nazwa dowolna, bez Firebase Hosting) i skopiuj pokazany obiekt `firebaseConfig`.

### 2. Włącz logowanie e-mail/hasło

1. Menu po lewej: **Build → Authentication → Get started**.
2. Zakładka **Sign-in method** → włącz **Email/Password**.
3. Zakładka **Users → Add user**: dodaj dwa konta — swoje i żony (e-mail + hasło).

### 3. Utwórz bazę Firestore

1. Menu po lewej: **Build → Firestore Database → Create database**.
2. Wybierz lokalizację `eur3 (europe-west)` i tryb **production mode**.
3. Zakładka **Rules**: wklej zawartość pliku `firestore.rules` z tego repozytorium, **podmień placeholdery e-maili** na Wasze adresy i kliknij **Publish**.

### 4. Podłącz aplikację

1. Otwórz aplikację (GitHub Pages), zaloguj się PIN-em właściciela (`1234`).
2. W **Ustawieniach** wpisz e-mail właściciela i e-mail żony (te same co w Firebase Authentication) i zapisz ustawienia.
3. W sekcji **Firebase** wklej skopiowany `firebaseConfig` i kliknij **Zapisz config i połącz**. Strona się przeładuje.
4. Zaloguj się e-mailem i hasłem właściciela. Przy pierwszym logowaniu aplikacja utworzy dokument `schedule/main` z bieżącymi danymi.
5. Na telefonie żony otwórz ten sam link, zaloguj się PIN-em właściciela, wklej ten sam `firebaseConfig`, a potem zaloguj się e-mailem żony. Od tej chwili grafik i komentarze synchronizują się na żywo.

Config Firebase (apiKey itd.) nie jest sekretem — bezpieczeństwa pilnują reguły Firestore i logowanie. Config zapisuje się tylko w przeglądarce (`localStorage`), nie w repozytorium.

### Role i reguły bezpieczeństwa

- **Właściciel** (e-mail właściciela): edytuje grafik, ustawienia i komentarze.
- **Żona** (e-mail żony): widzi grafik, dodaje/edytuje tylko komentarze. Aplikacja wysyła za nią wyłącznie pole `comments`.
- **Inni zalogowani**: brak dostępu (reguły dopuszczają tylko dwa adresy z listy).

Ograniczenie: ponieważ wszystkie dane są w jednym dokumencie Firestore, reguły nie potrafią w pełni wymusić, że żona zmieni *tylko* komentarze (Firestore ocenia cały dokument; da się porównać pola przed/po, co robi załączony plik `firestore.rules` — żona może zmienić wyłącznie pole `comments`, reszta musi zostać bez zmian). To wystarcza przy zaufanych użytkownikach. Gdybyś chciał twardszy podział, trzeba by rozdzielić komentarze do osobnej kolekcji.

## Jak działa grafik

- Cykl 8-dniowy: **A A W B B W W W**, kotwica **14.12.2026 = A**. Generowanie od listopada 2026; cały listopad 2026 domyślnie **CH** (L4).
- Święta polskie (stałe + Wielkanoc, Poniedziałek Wielkanocny, Zielone Świątki, Boże Ciało liczone algorytmem; w tym Wigilia 24.12) domyślnie **S** i **przesuwają cykl** (cykl nie posuwa się w święto).
- Kody: `A` poranna 6–18, `B` nocna 18–6, `W` wolne, `U` urlop wypoczynkowy, `UP` urlop planowany, `S` święto, `CH` choroba, `188` opieka, `A+`/`B+` dodatkowa zmiana (nadgodziny, też praca w święto), `A10`/`B10`/`A8`/`B8` zmiany 10/8 h.
- Kliknij dzień, aby zmienić kod lub dodać komentarz. **Szybka edycja zakresu** ustawia kod dla wielu dat naraz, a **Regeneracja grafiku** czyści ręczne nadpisania od wybranej daty (powrót do cyklu ze świętami).
- Widok roku (miesiące wierszami, jak na screenie) i widok miesiąca; lata przełączasz strzałkami — stare lata zostają do wglądu, dane są zapisane per data.

## Pasek płacowy — zasady wyliczeń

- Dodatek nocny: 20% godzinowej stawki z płacy minimalnej (płaca minimalna / nominał miesiąca × 20%) za godziny nocne 22:00–6:00: `B`/`B+` = 8 h, `B10` = 8 h, `B8` = 6 h.
- Nadgodziny 100%: `A+`/`B+` = 12 h. Okres rozliczeniowy 3-miesięczny, miesiąc startowy ustawialny (domyślnie listopad: lis–gru–sty, lut–mar–kwi…). W 1. i 2. miesiącu okresu z każdej dodatkowej zmiany rozliczane jest 4 h, reszta 8 h w ostatnim miesiącu; w ostatnim miesiącu rozliczane są wszystkie nadgodziny okresu. Kwota: godziny × stawka (wynagrodzenie nadliczbowe) + godziny × stawka (dodatek 100%).
- Premia edytowalna per miesiąc (domyślnie 500 zł). Ręczne nadgodziny, zasiłek chorobowy i korekta zasadniczej (np. za L4) wpisywane per miesiąc.
- Netto: składki emerytalna 9,76%, rentowa 1,5%, chorobowa 2,45%, zdrowotna 9%, podatek 12% po kosztach uzyskania i uldze, PPK pracownika, potrącenia medyczne. Zasiłek chorobowy bez składek.
- Urlop: saldo startowe 196 h (24,5 dnia po 8 h) na 17.12.2026, +26 dni po 8 h każdego 1 stycznia; dzień `U` odejmuje 12 h, `UP` pokazywany osobno. Saldo w godzinach, dniach po 8 h i dniach po 12 h.

Wszystkie kwoty i procenty zmienisz w **Ustawieniach**. Pasek jest wyliczeniem orientacyjnym do porównania z paskiem firmowym — firma może liczyć np. podstawę składek lub zaokrąglenia nieco inaczej.

## Eksport / import

Właściciel może wyeksportować wszystkie dane do pliku JSON (kopia zapasowa) i zaimportować je z powrotem. Przydatne przed większą edycją grafiku.

## Ikona na ekranie głównym telefonu (PWA)

W repozytorium, obok `index.html`, wrzuć też `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` i `apple-touch-icon.png` (wszystkie są w paczce zip).

- **Android / Chrome:** otwórz link aplikacji → menu ⋮ → **Dodaj do ekranu głównego** (albo **Zainstaluj aplikację**). Pojawi się ikona „Grafik” i aplikacja będzie otwierać się na pełnym ekranie, bez paska adresu.
- **iPhone / Safari:** otwórz link → **Udostępnij** → **Do ekranu początkowego**.
- Po pierwszym otwarciu powłoka aplikacji zapisuje się w pamięci przeglądarki, więc grafik otworzy się też bez internetu. Uwaga: synchronizacja z Firebase i komentarze żony nadal wymagają połączenia — offline zobaczysz ostatnio wczytany stan.
- Na Chromebooku nic się nie instaluje — dalej korzystasz z linku w Chrome, jak dotychczas.
