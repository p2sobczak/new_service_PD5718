# Telekonsultacje zdrowotne

Projekt dokumentuje plan wdrożenia usługi, która pozwala pacjentom umówić
konsultację z lekarzem przez telefon lub wideorozmowę. Celem jest ułatwienie
dostępu do konsultacji i ograniczenie dojazdów do placówki w sprawach,
które można omówić zdalnie.

## Dokumenty projektu

| Plik | Zawartość |
|---|---|
| `opis_uslugi.txt` | Opis telekonsultacji, cele usługi i korzyści dla pacjentów |
| `plan_wdrozenia.txt` | Pięciotygodniowy harmonogram przygotowania i uruchomienia usługi |
| `ryzyka.txt` | Ryzyka związane z połączeniem internetowym, przebiegiem konsultacji, poufnością i rejestracją |
| `kampania_marketingowa.txt` | Plan komunikacji z pacjentami i placówkami partnerskimi |
| `ankieta_pacjentow.txt` | Pytania o doświadczenia, potrzeby i preferencje pacjentów |
| `images/logo.png` | Przykładowe logo usługi |

Plik `.gitignore` zawiera regułę ignorującą lokalne notatki w `moje_notatki.txt`.
Plik `images/.gitkeep` pozwolił zapisać katalog `images` w repozytorium,
zanim pojawiło się w nim logo. Reguła w `.gitattributes` oznacza logo
jako plik binarny.

## Praca z repozytorium

### Pobranie projektu

```bash
git clone https://github.com/p2sobczak/new_service_PD5718.git
cd new_service_PD5718
git branch -a
```

### Przełączanie gałęzi

Gałąź `main` zawiera dokumentację projektu. Gałąź `marketing` zachowuje
historię prac nad kampanią i ankietą. Po sklonowaniu repozytorium można
utworzyć jej lokalną kopię i wrócić na gałąź główną:

```bash
git switch --track origin/marketing
git switch main
```

Gdy lokalna gałąź `marketing` już istnieje, wystarczy `git switch marketing`.

### Oglądanie i przywracanie wcześniejszych wersji

Najpierw wyświetl historię wybranego pliku i skopiuj identyfikator commita:

```bash
git log --oneline -- opis_uslugi.txt
```

Podstaw identyfikator w miejsce `HASH_COMMITA`, aby obejrzeć wersję pliku
bez zmiany katalogu roboczego:

```bash
git show HASH_COMMITA:opis_uslugi.txt
```

Aby przywrócić tę wersję do katalogu roboczego, najpierw zapisz swoje
bieżące edycje, a następnie wykonaj:

```bash
git restore --source=HASH_COMMITA -- opis_uslugi.txt
git diff -- opis_uslugi.txt
```

Jeśli przywrócona wersja ma trafić do historii projektu, dodaj plik za
pomocą `git add` i zapisz zmianę poleceniem `git commit`.

## Polecenia Git użyte w projekcie

| Polecenie | Zastosowanie |
|---|---|
| `git init -b main` | Utworzenie lokalnego repozytorium z gałęzią `main` |
| `git add` i `git commit` | Przygotowanie i zapisywanie kolejnych wersji dokumentów |
| `git status` i `git check-ignore` | Kontrola stanu katalogu roboczego i reguły ignorowania notatek |
| `git switch -c marketing` | Utworzenie osobnej gałęzi na kampanię i ankietę |
| `git rebase main` | Przeniesienie commitów `marketing` na uzupełnioną historię `main` |
| `git merge marketing` | Włączenie kampanii i ankiety do gałęzi głównej |
| `git log --oneline --graph --decorate --all` | Sprawdzenie historii oraz położenia gałęzi i tagów |
| `git check-attr binary -- images/logo.png` | Potwierdzenie, że logo ma ustawiony atrybut binarny |
| `git tag -a v1.0` | Oznaczenie gotowego planu wdrożenia tagiem z opisem |
| `git push` | Opublikowanie gałęzi i tagu na GitHubie |

## Napotkane problemy i rozwiązania

1. **Brak `.gitignore` i `images/.gitkeep` w historii.** `git status`
   pokazał te pliki jako nieśledzone. Dodałem je w osobnym commicie na
   `main`. Następnie wykonałem `git rebase main` na gałęzi `marketing`,
   aby oba commity marketingowe znalazły się nad tym commitem.
2. **Połączenie `origin` już istniało.** Próba ponownego dodania go zwróciła
   komunikat o istniejącym połączeniu. Publikacja gałęzi i tagu potwierdziła,
   że `origin` kierował do właściwego repozytorium.
3. **Wklejenie Markdown do terminala.** Powłoka próbowała zinterpretować
   znaki tabeli jako składnię polecenia. Rozwiązaniem było zapisanie
   treści bezpośrednio do pliku `README.md`.

## Scalenie gałęzi `marketing`

Git wyświetlił komunikat `Fast-forward`. Po wykonaniu `git rebase main`
commit `eee4906`, na który wskazywała gałąź `main`, był przodkiem ostatniego
commita gałęzi `marketing` (`2e80bcf`). Git mógł więc przesunąć wskaźnik
`main` na `2e80bcf` bez tworzenia osobnego commita scalającego.
Bezpośrednio po scaleniu obie gałęzie wskazywały ten sam commit.

### Porównanie z zadaniem GIT_7

W zadaniu `GIT_7` gałęzie `main` i `test` miały własne commity po
rozgałęzieniu. W obu gałęziach dopisano różne treści na końcu `README.md`.
Polecenie `git merge test` uruchomiło scalenie trójstronne. Git zgłosił
konflikt w tym pliku. Po ręcznym rozwiązaniu konfliktu i dodaniu zmian
do indeksu zadanie przewidywało utworzenie commita scalającego
z dwoma rodzicami.

W tym projekcie po `git rebase main` commit `eee4906` na gałęzi `main`
był przodkiem ostatniego commita `marketing` (`2e80bcf`). Git wykonał
więc fast-forward i przesunął wskaźnik `main` na `2e80bcf` bez
tworzenia osobnego commita scalającego.
