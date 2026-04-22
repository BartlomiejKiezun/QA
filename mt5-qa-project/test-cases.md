# Przypadki testowe — MetaTrader 5

Format: każdy przypadek zawiera ID, tytuł, priorytet, warunki wstępne, kroki, oczekiwany rezultat.

---

## Moduł: Logowanie

### TC-001 | Logowanie z poprawnymi danymi
- **Priorytet:** High
- **Warunki wstępne:** Aplikacja MT5 uruchomiona, użytkownik ma aktywne konto demo.
- **Kroki:**
  1. Kliknąć `Plik` → `Zaloguj się do konta handlowego`.
  2. Wprowadzić poprawny login.
  3. Wprowadzić poprawne hasło.
  4. Wybrać właściwy serwer z listy.
  5. Kliknąć `OK`.
- **Oczekiwany rezultat:** Użytkownik zalogowany. Na dole ekranu widać zielony status połączenia. Saldo konta widoczne w zakładce `Handel`.

### TC-002 | Logowanie z niepoprawnym hasłem
- **Priorytet:** High
- **Warunki wstępne:** Aplikacja uruchomiona.
- **Kroki:**
  1. Otworzyć okno logowania.
  2. Wprowadzić poprawny login.
  3. Wprowadzić niepoprawne hasło.
  4. Kliknąć `OK`.
- **Oczekiwany rezultat:** Logowanie nieudane. Komunikat o błędnych danych. Status połączenia pozostaje czerwony.

### TC-003 | Logowanie z pustymi polami
- **Priorytet:** Medium
- **Kroki:**
  1. Otworzyć okno logowania.
  2. Pozostawić pola login i hasło puste.
  3. Kliknąć `OK`.
- **Oczekiwany rezultat:** Aplikacja nie próbuje się łączyć. Walidacja pól lub komunikat o brakujących danych.

### TC-004 | Logowanie przy braku połączenia z internetem
- **Priorytet:** Medium
- **Warunki wstępne:** Wyłączone połączenie sieciowe.
- **Kroki:**
  1. Wyłączyć Wi-Fi / Ethernet.
  2. Wprowadzić poprawne dane.
  3. Kliknąć `OK`.
- **Oczekiwany rezultat:** Komunikat o braku połączenia. Aplikacja nie zawiesza się.

---

## Moduł: Market Watch (Widok rynku)

### TC-005 | Dodanie instrumentu do Market Watch
- **Priorytet:** Medium
- **Kroki:**
  1. Kliknąć prawym przyciskiem w oknie Market Watch.
  2. Wybrać `Symbole`.
  3. Wybrać parę walutową (np. EURUSD) i kliknąć `Pokaż`.
  4. Zamknąć okno.
- **Oczekiwany rezultat:** Instrument widoczny na liście Market Watch z aktualnymi cenami Bid/Ask.

### TC-006 | Usunięcie instrumentu z Market Watch
- **Priorytet:** Low
- **Kroki:**
  1. Kliknąć prawym na instrument na liście.
  2. Wybrać `Ukryj`.
- **Oczekiwany rezultat:** Instrument znika z listy.

---

## Moduł: Wykresy

### TC-007 | Otwarcie wykresu dla wybranego instrumentu
- **Priorytet:** High
- **Kroki:**
  1. Kliknąć prawym na instrument w Market Watch.
  2. Wybrać `Okno wykresu`.
- **Oczekiwany rezultat:** Nowy wykres otwarty. Widać świece/słupki, aktualna cena odświeżana w czasie rzeczywistym.

### TC-008 | Zmiana timeframe wykresu
- **Priorytet:** High
- **Warunki wstępne:** Otwarty wykres.
- **Kroki:**
  1. Na pasku narzędzi wybrać M1.
  2. Następnie H1.
  3. Następnie D1.
- **Oczekiwany rezultat:** Wykres poprawnie przeładowuje się dla każdego timeframe'u. Oś czasu zmienia się zgodnie z wyborem.

### TC-009 | Dodanie wskaźnika technicznego (MA)
- **Priorytet:** Medium
- **Kroki:**
  1. Otworzyć `Wstaw` → `Wskaźniki` → `Trend` → `Moving Average`.
  2. Ustawić okres na 20.
  3. Kliknąć `OK`.
- **Oczekiwany rezultat:** Linia średniej kroczącej pojawia się na wykresie.

### TC-010 | Zmiana typu wykresu (świece / słupki / linia)
- **Priorytet:** Low
- **Kroki:**
  1. Zmienić typ wykresu na świece.
  2. Zmienić na słupki.
  3. Zmienić na linię.
- **Oczekiwany rezultat:** Wizualizacja zmienia się zgodnie z wyborem bez błędów.

---

## Moduł: Zlecenia

### TC-011 | Złożenie zlecenia rynkowego Buy
- **Priorytet:** Critical
- **Warunki wstępne:** Zalogowany na konto demo, otwarty wykres EURUSD.
- **Kroki:**
  1. Kliknąć `Nowe zlecenie` (F9).
  2. Wybrać symbol EURUSD.
  3. Ustawić wolumen na 0.01.
  4. Typ zlecenia: `Natychmiastowa realizacja`.
  5. Kliknąć `Kup rynek`.
- **Oczekiwany rezultat:** Pozycja otwarta. Widoczna w zakładce `Handel`. Saldo/equity zaktualizowane.

### TC-012 | Złożenie zlecenia oczekującego Buy Limit
- **Priorytet:** High
- **Kroki:**
  1. Otworzyć okno nowego zlecenia.
  2. Typ: `Zlecenie oczekujące`.
  3. Typ oczekujący: `Buy Limit`.
  4. Cena: poniżej aktualnej ceny rynkowej.
  5. Wolumen: 0.01.
  6. Kliknąć `Złóż`.
- **Oczekiwany rezultat:** Zlecenie pojawia się w zakładce `Handel` sekcja zlecenia oczekujące.

### TC-013 | Próba złożenia zlecenia z wolumenem 0
- **Priorytet:** High
- **Kroki:**
  1. Otworzyć nowe zlecenie.
  2. Ustawić wolumen na 0.
  3. Kliknąć `Kup rynek`.
- **Oczekiwany rezultat:** Zlecenie odrzucone. Komunikat o niepoprawnym wolumenie.

### TC-014 | Próba złożenia zlecenia z wolumenem poniżej minimum
- **Priorytet:** Medium
- **Kroki:**
  1. Sprawdzić w specyfikacji instrumentu minimalny wolumen (np. 0.01).
  2. Spróbować ustawić 0.001.
- **Oczekiwany rezultat:** Aplikacja nie pozwala wpisać wartości poniżej minimum lub pokazuje komunikat błędu.

### TC-015 | Zamknięcie otwartej pozycji
- **Priorytet:** Critical
- **Warunki wstępne:** Co najmniej jedna otwarta pozycja.
- **Kroki:**
  1. W zakładce `Handel` kliknąć prawym na otwartą pozycję.
  2. Wybrać `Zamknij pozycję`.
  3. Potwierdzić.
- **Oczekiwany rezultat:** Pozycja zamknięta. Wynik (profit/loss) dodany do salda. Pozycja znika z listy otwartych.

### TC-016 | Modyfikacja SL/TP otwartej pozycji
- **Priorytet:** High
- **Kroki:**
  1. Kliknąć prawym na otwartą pozycję.
  2. Wybrać `Modyfikuj lub usuń`.
  3. Ustawić Stop Loss i Take Profit.
  4. Kliknąć `Modyfikuj`.
- **Oczekiwany rezultat:** Wartości SL/TP widoczne w zakładce `Handel` przy pozycji.

---

## Moduł: Alerty

### TC-017 | Utworzenie alertu cenowego
- **Priorytet:** Low
- **Kroki:**
  1. Przejść do zakładki `Skrzynka narzędziowa` → `Alerty`.
  2. Kliknąć prawym → `Utwórz`.
  3. Ustawić symbol, warunek (Bid >) i wartość.
  4. Zapisać.
- **Oczekiwany rezultat:** Alert widoczny na liście. Po spełnieniu warunku wyzwala się dźwięk/powiadomienie.

---

## Moduł: Ustawienia

### TC-018 | Zmiana języka interfejsu
- **Priorytet:** Low
- **Kroki:**
  1. Otworzyć `Widok` → `Języki`.
  2. Wybrać inny język (np. English).
  3. Zrestartować aplikację.
- **Oczekiwany rezultat:** Interfejs w wybranym języku.

### TC-019 | Zmiana kolorystyki wykresu
- **Priorytet:** Low
- **Kroki:**
  1. Prawy klik na wykresie → `Właściwości`.
  2. Zmienić kolory świec wzrostowych i spadkowych.
  3. Kliknąć `OK`.
- **Oczekiwany rezultat:** Wykres wyświetla świece w nowych kolorach.

### TC-020 | Weryfikacja zapisu ustawień po restarcie
- **Priorytet:** Medium
- **Kroki:**
  1. Zmienić ustawienia wykresu (kolory, timeframe).
  2. Zamknąć aplikację.
  3. Uruchomić ponownie.
- **Oczekiwany rezultat:** Ustawienia zostają zachowane.
