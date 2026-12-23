# LEFT JOIN — jak zmienia się wynik po dodaniu warunku?

Prześledź los jednej osoby w każdym wariancie. Zacznij od Barbary, później porównaj Dorotę i Edwarda. Dane są fikcyjne. Rozwiń wynik dopiero po zapisaniu swojej odpowiedzi.

## 1. Dwie tabele źródłowe

### patients · p

| patient_id | name |
|---:|---|
| 1 | Adam |
| 2 | Barbara |
| 3 | Cezary |
| 4 | Dorota |
| 5 | Edward |

### hospitalizations · h

| hospitalization_id | patient_id | status |
|---:|---:|---|
| 101 | 1 | completed |
| 102 | 1 | completed |
| 103 | 2 | cancelled |
| 104 | 3 | completed |
| 105 | 3 | cancelled |
| 106 | 4 | NULL |

## 2. Pytania przed wykonaniem zapytania

Każdy wariant zaczyna się od tych samych dwóch tabel. Oszacuj liczbę wierszy i zapisz, które identyfikatory hospitalizacji zostaną. Przy pacjencie bez dopasowania wpisz imię i `NULL`.

**A.** Zostaw tylko hospitalizacje zakończone. Kto pozostanie?

```sql
  ON p.patient_id = h.patient_id
WHERE h.status = 'completed'
```

**B.** Zachowaj każdego pacjenta i dopasuj wyłącznie zakończone hospitalizacje. Gdzie pojawi się nowy wiersz?

```sql
  ON p.patient_id = h.patient_id
 AND h.status = 'completed'
```

**C.** Dopuść też brak statusu. Czy odróżnisz brak statusu wizyty od braku wizyty?

```sql
  ON p.patient_id = h.patient_id
WHERE h.status = 'completed' OR h.status IS NULL
```

**D.** Zamiast statusu zbadaj klucz po prawej stronie. Kto zmieni się względem C?

```sql
  ON p.patient_id = h.patient_id
WHERE h.status = 'completed' OR h.patient_id IS NULL
```

## 3. Punkt odniesienia — LEFT JOIN po identyfikatorze

```sql
SELECT p.patient_id, p.name, h.hospitalization_id,
       h.patient_id AS h_patient_id, h.status
FROM patients AS p
LEFT JOIN hospitalizations AS h
  ON p.patient_id = h.patient_id
ORDER BY p.patient_id, h.hospitalization_id;
```

| p.id | Imię | hosp. | h.pid | Status |
|---:|---|---:|---:|---|
| 1 | Adam | 101 | 1 | completed |
| 1 | Adam | 102 | 1 | completed |
| 2 | Barbara | 103 | 2 | cancelled |
| 3 | Cezary | 104 | 3 | completed |
| 3 | Cezary | 105 | 3 | cancelled |
| 4 | Dorota | 106 | 4 | NULL |
| 5 | Edward | NULL | NULL | NULL |

**7 wierszy.** Adam i Cezary mają po dwie hospitalizacje. Edward nie ma dopasowania. Skróty `p.id`, `hosp.` i `h.pid` oznaczają kolejno `p.patient_id`, `h.hospitalization_id` i `h.patient_id`.

Ta tabela służy do porównania. Warianty z `WHERE` filtrują logiczny wynik złączenia po identyfikatorze. W wariancie B zmienia się samo kryterium dopasowania. Dlatego niektóre wiersze można zobaczyć dopiero w B. Wszystkie cztery zapytania zachowują te same kolumny i kolejność sortowania.

## 4. Porównanie przypadków

**•** wiersz pozostaje · **−** blady wiersz służy tylko do porównania · **+** nowy wiersz w wyniku względem bazy. Licznik pomija blade wiersze. W opisie tekstowym pod grafiką znajdziesz wyłącznie faktyczny wynik.

### A. Tylko zakończone hospitalizacje

```sql
  ON p.patient_id = h.patient_id
WHERE h.status = 'completed'
```

<details>
<summary>Pokaż porównanie i wyjaśnienie A</summary>

![Wariant A — porównanie z wynikiem bazowym](left-join/a.svg)

Warunek przepuszcza tylko wiersze, dla których porównanie zwraca `TRUE`. Barbara ma wizytę anulowaną. U Doroty i Edwarda porównanie z `NULL` daje `UNKNOWN`. Wszyscy troje wypadają z wyniku.

**Wynik SQL (3)** — Adam 101, Adam 102, Cezary 104.

</details>

### B. Wszyscy pacjenci i tylko zakończone hospitalizacje

```sql
  ON p.patient_id = h.patient_id
 AND h.status = 'completed'
```

<details>
<summary>Pokaż porównanie i wyjaśnienie B</summary>

![Wariant B — porównanie z wynikiem bazowym](left-join/b.svg)

U Barbary odpada dopasowanie 103, a u Doroty 106. Każda z nich pozostaje w wyniku z pustą prawą stroną, ponieważ żadna hospitalizacja nie spełnia całego `ON`. Cezary zachowuje 104, więc po utracie 105 nie dostaje dodatkowego wiersza. Edward już w bazie miał pustą prawą stronę.

**Wynik SQL (6)** — Adam 101, Adam 102, Barbara NULL, Cezary 104, Dorota NULL, Edward NULL.

</details>

### C. Zakończone hospitalizacje lub brak statusu

```sql
  ON p.patient_id = h.patient_id
WHERE h.status = 'completed' OR h.status IS NULL
```

<details>
<summary>Pokaż porównanie i wyjaśnienie C</summary>

![Wariant C — porównanie z wynikiem bazowym](left-join/c.svg)

Do zakończonych wizyt dochodzą dwa różne przypadki. Dorota ma realną hospitalizację 106 bez zapisanego statusu. Edward nie ma żadnej hospitalizacji. Obie sytuacje spełniają `h.status IS NULL`. Anulowana wizyta Barbary nie spełnia żadnej części warunku.

**Wynik SQL (5)** — Adam 101, Adam 102, Cezary 104, Dorota 106, Edward NULL.

</details>

### D. Zakończone hospitalizacje lub brak dopasowania

```sql
  ON p.patient_id = h.patient_id
WHERE h.status = 'completed' OR h.patient_id IS NULL
```

<details>
<summary>Pokaż porównanie i wyjaśnienie D</summary>

![Wariant D — porównanie z wynikiem bazowym](left-join/d.svg)

Przy zwykłym złączeniu przez `p.patient_id = h.patient_id` dopasowany wiersz musi mieć uzupełniony `h.patient_id`. Edward wraca do wyniku względem A. Dorota ma `h.patient_id = 4`, więc odpada. Barbara znalazła dopasowanie po ID, które odrzuca później `WHERE`. Nie dostaje ponownej szansy na dopasowanie.

**Wynik SQL (4)** — Adam 101, Adam 102, Cezary 104, Edward NULL.

</details>

<details>
<summary>Odtwórz przykład w SQLite</summary>

W pustej bazie wykonaj poniższy skrypt. Po utworzeniu tabel kolejne zapytania zwracają bazę oraz warianty A, B, C i D.

```sql
CREATE TABLE patients(patient_id INTEGER PRIMARY KEY, name TEXT NOT NULL);
CREATE TABLE hospitalizations(hospitalization_id INTEGER PRIMARY KEY, patient_id INTEGER, status TEXT);
INSERT INTO patients VALUES (1,'Adam'),(2,'Barbara'),(3,'Cezary'),(4,'Dorota'),(5,'Edward');
INSERT INTO hospitalizations VALUES (101,1,'completed'),
    (102,1,'completed'),
    (103,2,'cancelled'),
    (104,3,'completed'),
    (105,3,'cancelled'),
    (106,4,NULL);

-- Baza
SELECT p.patient_id, p.name, h.hospitalization_id,
       h.patient_id AS h_patient_id, h.status
FROM patients AS p
LEFT JOIN hospitalizations AS h
  ON p.patient_id = h.patient_id
ORDER BY p.patient_id, h.hospitalization_id;

-- A
SELECT p.patient_id, p.name, h.hospitalization_id,
       h.patient_id AS h_patient_id, h.status
FROM patients AS p
LEFT JOIN hospitalizations AS h
  ON p.patient_id = h.patient_id
WHERE h.status = 'completed'
ORDER BY p.patient_id, h.hospitalization_id;

-- B
SELECT p.patient_id, p.name, h.hospitalization_id,
       h.patient_id AS h_patient_id, h.status
FROM patients AS p
LEFT JOIN hospitalizations AS h
  ON p.patient_id = h.patient_id
 AND h.status = 'completed'
ORDER BY p.patient_id, h.hospitalization_id;

-- C
SELECT p.patient_id, p.name, h.hospitalization_id,
       h.patient_id AS h_patient_id, h.status
FROM patients AS p
LEFT JOIN hospitalizations AS h
  ON p.patient_id = h.patient_id
WHERE h.status = 'completed' OR h.status IS NULL
ORDER BY p.patient_id, h.hospitalization_id;

-- D
SELECT p.patient_id, p.name, h.hospitalization_id,
       h.patient_id AS h_patient_id, h.status
FROM patients AS p
LEFT JOIN hospitalizations AS h
  ON p.patient_id = h.patient_id
WHERE h.status = 'completed' OR h.patient_id IS NULL
ORDER BY p.patient_id, h.hospitalization_id;
```

</details>

## 5. Projekt kontenerów lekcji w Notarium

**Propozycja interakcji.** Dokument jest przykładem dla [trybu nauki](LEARNING_WITH_AI.md). Widoczne wyżej grafiki pokazują stan po odsłonięciu odpowiedzi. Aplikacja miałaby budować widoki z danych i zapytań.

| Element lekcji | Jaką pełni rolę | Co można z nim zrobić |
|---|---|---|
| Dwie tabele | Dwa niezależne kontenery danych | Przypiąć razem lub osobno, zobaczyć liczbę widocznych wierszy |
| Pytania | Grupa kontenerów tekstu i kodu z oznaczeniami A–D | Zapisać przewidywanie rysikiem, przejść do wariantu po tym samym oznaczeniu |
| Wynik bazowy | Kontener tabeli powiązany z zapytaniem i źródłami | Przypiąć jako wspólny punkt odniesienia, podświetlić osobę we wszystkich widokach |
| Wariant | Grupa z warunkiem, miejscem na próbę, wynikiem i wyjaśnieniem | Odsłonić tylko wybrany przypadek, porównać, wrócić do własnej próby |

### Zachowanie widoku porównania

- **Przed próbą** widoczne są dane, pytanie i miejsce na odpowiedź. Ukryte są także licznik, wysokość rozwiązania i oznaczenia odrzuconych rekordów. Jeśli uczeń ma sam wyprowadzić bazę, może ją odsłonić oddzielnie.
- **Po próbie** użytkownik przełącza „Porównanie” i „Tylko wynik”. W porównaniu dawne wiersze pozostają na swoich pozycjach względem sąsiadów z kryciem ok. 19%. Nowy wiersz pojawia się pod zastąpionym. Wyjaśnienie jest bezpośrednio pod wynikiem. Oznaczenia i opcja zwiększenia kontrastu pomagają odczytać różnice bez polegania na kolorze.
- **Zgodność danych.** W tym przykładzie porównujemy pary identyfikatorów pacjenta i hospitalizacji. W ogólnym przypadku trzeba zachować liczebność powtarzających się wierszy. Liczenie, kopiowanie wyniku, ocena odpowiedzi i eksport danych używają wyłącznie wierszy zwróconych przez SQL. Szkic z próbą pozostaje osobno.
- **Zmiana źródła.** Po edycji tabeli lub warunku oznacz zależne wyniki jako wymagające przeliczenia. Zapisana próba zachowuje odniesienie do wersji danych, na której powstała.
- **Mały ekran.** Tabele źródłowe otwierają się w przypinanym podglądzie. Na tablecie źródła mogą zostać obok kartki, na telefonie po powrocie z podglądu zachowujemy pozycję i treść odpowiedzi.
