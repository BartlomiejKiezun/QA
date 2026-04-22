# Plan testów — MetaTrader 5

## 1. Cel testów

Weryfikacja podstawowej funkcjonalności platformy MetaTrader 5 w wersji desktop pod kątem zgodności z oczekiwanym zachowaniem, użyteczności oraz stabilności. Projekt wykonany w celach edukacyjnych / portfolio.

## 2. Zakres testów

### W zakresie (In scope)
- Logowanie do konta demo (poprawne i niepoprawne dane)
- Widok rynku (Market Watch) — dodawanie/usuwanie instrumentów
- Wykresy — zmiana timeframe, typu wykresu, dodawanie wskaźników
- Składanie zleceń rynkowych (Buy / Sell)
- Składanie zleceń oczekujących (Buy Limit, Sell Limit, Buy Stop, Sell Stop)
- Modyfikacja i zamykanie pozycji
- Alerty cenowe
- Ustawienia aplikacji (język, kolory, dźwięki)

### Poza zakresem (Out of scope)
- Testy wydajnościowe pod obciążeniem
- Testy bezpieczeństwa (penetracyjne)
- Algorithmic trading / MQL5 / Expert Advisors
- Wersja mobilna i webowa platformy

## 3. Podejście testowe

| Typ testów | Opis |
|---|---|
| Testy funkcjonalne | Weryfikacja zgodności zachowania z oczekiwanym dla każdej funkcji |
| Testy eksploracyjne | Swobodna eksploracja aplikacji w poszukiwaniu nieoczywistych błędów |
| Testy wartości brzegowych | Sprawdzenie min/max wartości przy składaniu zleceń (np. minimalny wolumen) |
| Testy negatywne | Wprowadzanie niepoprawnych danych (złe hasło, ujemny wolumen, itp.) |
| Testy użyteczności | Ogólna ocena UX — komunikaty błędów, responsywność interfejsu |

## 4. Kryteria wejścia i wyjścia

**Kryteria wejścia:**
- Aplikacja MT5 poprawnie zainstalowana
- Aktywne konto demo u brokera
- Stabilne połączenie z internetem

**Kryteria wyjścia:**
- Wykonane wszystkie zaplanowane przypadki testowe
- Każdy znaleziony błąd zaraportowany

## 5. Ryzyka

| Ryzyko | Mitygacja |
|---|---|
| Różnice w zachowaniu między brokerami | Jasne zaznaczenie brokera w środowisku testowym |
| Zmienność rynku wpływająca na wyniki testów zleceń | Testy głównie poza godzinami wysokiej zmienności |
| Brak dostępu do dokumentacji deweloperskiej | Oparcie testów o publiczną dokumentację użytkownika MT5 |

## 6. Metryki

- Liczba wykonanych przypadków testowych
- Liczba przypadków: passed / failed / blocked
- Liczba znalezionych błędów wg priorytetu (Critical / High / Medium / Low)

## 7. Harmonogram

Projekt realizowany w trybie indywidualnym, w czasie wolnym. Szacowany czas: ok. 10–15 godzin.
