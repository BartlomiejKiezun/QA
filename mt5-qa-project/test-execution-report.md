# Raport z wykonania testów — MetaTrader 5

**Okres testów:** 10.0.2026 - 22.04.2026
**Tester:** Bartłomiej Kieżun
**Środowisko:** MT5 Desktop, Windows 11, konto demo

## Podsumowanie

| Metryka | Wartość |
|---|---|
| Zaplanowane przypadki testowe | 20 |
| Wykonane | 20 |
| Passed | 17 |
| Failed | 3 |
| Blocked | 0 |
| Pokrycie | 100% |

## Wyniki wg modułów

| Moduł | Passed | Failed | Blocked |
|---|---|---|---|
| Logowanie | 4 | 0 | 0 |
| Market Watch | 2 | 0 | 0 |
| Wykresy | 3 | 1 | 0 |
| Zlecenia | 5 | 1 | 0 |
| Alerty | 1 | 0 | 0 |
| Ustawienia | 2 | 1 | 0 |

## Szczegóły wykonania

| ID | Status | Uwagi | Bug ID |
|---|---|---|---|
| TC-001 |  Passed | — | — |
| TC-002 |  Passed | — | — |
| TC-003 |  Passed | — | — |
| TC-004 |  Passed | — | — |
| TC-005 |  Passed | — | — |
| TC-006 |  Passed | — | — |
| TC-007 |  Passed | — | — |
| TC-008 |  Passed | — | — |
| TC-009 |  Passed | — | — |
| TC-010 | Failed | Przełączanie typu wykresu na linię powoduje chwilowe zniknięcie osi cen | BUG-001 |
| TC-011 |  Passed | — | — |
| TC-012 |  Passed | — | — |
| TC-013 |  Failed | Komunikat błędu mało informatywny | BUG-002 |
| TC-014 |  Passed | — | — |
| TC-015 |  Passed | — | — |
| TC-016 |  Passed | — | — |
| TC-017 |  Passed | — | — |
| TC-018 |  Passed | — | — |
| TC-019 |  Passed | — | — |
| TC-020 |  Failed | Kolor świec spadkowych nie jest zapamiętywany po restarcie | BUG-003 |

## Znalezione błędy

| Bug ID | Tytuł | Priorytet | Severity |
|---|---|---|---|
| BUG-001 | Oś cen znika na chwilę przy zmianie typu wykresu na linię | Low | Minor |
| BUG-002 | Nieinformatywny komunikat błędu przy wolumenie = 0 | Medium | Minor |
| BUG-003 | Ustawienia kolorów świec nie zapisują się po restarcie | Medium | Major |

## Wnioski

Platforma MetaTrader 5 działa stabilnie w zakresie głównych funkcji (logowanie, składanie zleceń, zarządzanie pozycjami). Znalezione błędy mają charakter kosmetyczny lub dotyczą UX — żaden nie blokuje podstawowego przepływu handlowego. Warto zwrócić szczególną uwagę na BUG-003, ponieważ brak zapisu ustawień jest frustrujący dla użytkownika w codziennym użytkowaniu.

## Rekomendacje

- Poprawić komunikaty walidacji w oknie składania zleceń (konkretny opis co jest nie tak)
- Zweryfikować mechanizm zapisu ustawień interfejsu
- Rozszerzyć testy o pozostałe funkcje (kreator EA, kalendarz ekonomiczny, wiadomości)
