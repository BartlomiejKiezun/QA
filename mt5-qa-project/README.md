# MetaTrader 5 — Projekt testerski (manual QA)

Projekt portfolio QA przedstawiający testy manualne platformy **MetaTrader 5 (MT5)** w wersji desktop na Windows. Celem projektu było przećwiczenie pełnego cyklu testowania: od planu testów, przez projektowanie przypadków testowych, wykonanie testów funkcjonalnych i eksploracyjnych, po raportowanie błędów i podsumowanie.

## Zakres projektu

Testy obejmowały wybrane kluczowe funkcjonalności platformy MT5:
- Logowanie do konta demo
- Moduł wykresów (zmiana timeframe, narzędzia analizy)
- Składanie zleceń rynkowych i oczekujących
- Zarządzanie otwartymi pozycjami
- Alerty cenowe
- Ustawienia aplikacji

## Środowisko testowe

| Element | Szczegóły |
|---|---|
| Platforma | MetaTrader 5 (desktop, Windows 11) |
| Wersja aplikacji | build 4xxx (uzupełnij zgodnie ze swoją wersją) |
| Typ konta | Demo |
| Broker | XTB Demo / inny (uzupełnij) |
| System operacyjny | Windows 11 Home 23H2 |

> **Uwaga:** wszystkie testy wykonywane wyłącznie na koncie demo. Żadne testy nie dotyczyły realnych środków.

## Struktura repozytorium

```
├── README.md                    — ten plik
├── test-plan.md                 — plan testów (cel, zakres, podejście)
├── test-cases.md                — przypadki testowe
├── test-execution-report.md     — raport z wykonania testów
├── exploratory-testing.md       — notatki z sesji testów eksploracyjnych
└── bug-reports/
    ├── BUG-001.md
    ├── BUG-002.md
    └── BUG-003.md
```

## Użyte narzędzia i techniki

- **Techniki projektowania testów:** klasy równoważności, wartości brzegowe, testowanie eksploracyjne
- **Dokumentacja:** Markdown
- **Śledzenie błędów:** raporty w formacie Markdown (w repo)
- **Zrzuty ekranu:** narzędzie Windows Snipping Tool

## Autor

Bartłomiej Kieżun — student III roku informatyki, kierunek Inżynieria Aplikacji mobilnych 
