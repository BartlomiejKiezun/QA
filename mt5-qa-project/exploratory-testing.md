# Notatki z sesji testów eksploracyjnych — MetaTrader 5

## Sesja 1 — Eksploracja wykresów i narzędzi analizy

**Charter:** Sprawdzenie zachowania modułu wykresów pod kątem nietypowego użycia (szybkie przełączanie, wiele otwartych okien, ekstremalne wartości).

**Czas trwania:** 60 minut
**Tester:** [Imię i nazwisko]
**Data:** [uzupełnij]

### Przebieg

1. Otworzyłem 8 wykresów jednocześnie (różne pary walutowe, różne timeframes). Aplikacja działała płynnie, zużycie RAM wzrosło do ok. 400 MB.
2. Szybkie przełączanie timeframe'u (M1 → D1 → M5 → W1) przez kilkanaście razy pod rząd — bez błędów, choć przy D1 → M1 przeładowanie trwało zauważalnie dłużej.
3. Próba dodania 10+ wskaźników na jeden wykres. Aplikacja nie ogranicza liczby. Wykres staje się nieczytelny, ale technicznie wszystko działa.
4. Próba przeciągnięcia wskaźnika poza obszar wykresu — wskaźnik znika (zamierzone zachowanie? brak komunikatu).
5. Zmiana typu wykresu na `Linia` w trakcie aktywnej animacji nowej świecy — zauważyłem chwilowe zniknięcie osi cen (zgłoszone jako **BUG-001**).
6. Resize okna aplikacji do bardzo małego rozmiaru (ok. 400x300 px) — interfejs nie skaluje się elegancko, niektóre przyciski przestają być klikalne.

### Obserwacje / pomysły do dalszych testów

- Brak ostrzeżenia przy dodaniu bardzo dużej liczby wskaźników
- Warto sprawdzić zachowanie przy dwóch monitorach o różnej skali DPI
- Ciekawe jest sprawdzenie co się stanie przy utracie połączenia w trakcie aktywnej analizy

---

## Sesja 2 — Eksploracja okna składania zleceń

**Charter:** Weryfikacja walidacji i edge case'ów przy składaniu zleceń.

**Czas trwania:** 45 minut

### Przebieg

1. Próba wpisania ujemnego wolumenu (-0.01) — pole nie akceptuje znaku minus. OK.
2. Próba wpisania wolumenu z bardzo dużą liczbą miejsc po przecinku (0.0123456789) — aplikacja zaokrągla do dopuszczalnego kroku.
3. Próba wpisania liter w polu wolumenu — pole ignoruje znaki nienumeryczne.
4. Wolumen = 0 i kliknięcie `Kup rynek` — komunikat błędu pojawia się, ale jest mało opisowy, widoczny tylko przez ułamek sekundy w pasku statusu (zgłoszone jako **BUG-002**).
5. Wpisanie ceny SL po niewłaściwej stronie (SL powyżej ceny dla pozycji Buy) — aplikacja poprawnie blokuje i pokazuje komunikat.
6. Kopiuj-wklej wolumenu z Excela ze spacją („ 0.01”) — pole obsłużyło poprawnie.
7. Bardzo szybkie kliknięcie `Kup rynek` 10 razy pod rząd — otworzyło 10 pozycji. Brak ochrony przed przypadkowym wielokrotnym kliknięciem — może być problemem UX.

### Obserwacje

- Komunikaty błędów powinny być bardziej trwałe i widoczne
- Brak zabezpieczenia przed multi-klikaniem przycisku zlecenia

---

## Sesja 3 — Zachowanie aplikacji przy utracie połączenia

**Charter:** Jak aplikacja reaguje na nagłe zerwanie połączenia z serwerem brokera.

**Czas trwania:** 30 minut

### Przebieg

1. Otworzyłem pozycję, następnie wyłączyłem Wi-Fi. Status połączenia zmienił kolor na czerwony po kilku sekundach.
2. Próba zamknięcia pozycji przy braku połączenia — aplikacja pokazuje komunikat o braku połączenia. OK.
3. Po przywróceniu Wi-Fi — połączenie odzyskane automatycznie, pozycje zsynchronizowane.
4. Podczas braku połączenia wykresy przestają się aktualizować, ale nie pokazują jawnego komunikatu „brak danych” — użytkownik może nie zauważyć że dane są nieaktualne.

### Obserwacje

- Wskaźnik świeżości danych na wykresie byłby przydatny
- Synchronizacja po powrocie połączenia działa poprawnie
