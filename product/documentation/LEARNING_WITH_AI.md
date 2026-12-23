# Jak Notarium może pomóc w samodzielnym rozwiązywaniu problemów

**23 grudnia 2026 · Notatka projektowa · Hipotezy do sprawdzenia**

Po poprawieniu zapytania SQL z pomocą AI użytkownik ma działający raport. Czy za tydzień potrafi znaleźć podobny błąd w innym zapytaniu? Notarium powinno pozwalać sprawdzić to osobno. Najbardziej użyteczną miarą postępu będzie **samodzielne rozwiązanie nowego wariantu problemu po upływie czasu**.

Dokument opisuje propozycję dla Notarium. Nie przesądza o implementacji, wyborze algorytmu ani skuteczności metody. Przykłady są syntetyczne.

## Co zaobserwowaliśmy

W trakcie próbnej sesji nauki programowania ujawniły się trzy sytuacje.

- **Powrót do znanego materiału.** Po kilku podejściach do tego samego tematu nadal bywa trudno odtworzyć rozwiązanie od zera. Widok poprawnego przykładu może natychmiast przywrócić poczucie znajomości tematu.
- **Doświadczenie zdobywane w pracy.** Użytkownik potrafi dostosować istniejący szablon, dobrać użyteczną operację albo poprawiać zapytanie na podstawie kolejnych wyników. Może przy tym rzadko mieć okazję przewidywać zachowanie mechanizmu w nietypowych przypadkach.
- **Część pracy przejmuje AI.** Asystent potrafi postawić hipotezę, wskazać błąd i przygotować poprawkę, zanim użytkownik spróbuje przewidzieć rezultat. Zaakceptowanie poprawki mówi niewiele o tym, które z tych kroków użytkownik potrafi wykonać sam.

Jedna sesja nie pozwala ustalić, czy ktoś zapomniał szczegół, nigdy go dokładnie nie poznał, przeoczył część pytania lub świadomie pominął niepewną opcję. Brakuje też porównywalnego pomiaru sprzed rozpoczęcia pracy z AI. Wpływ AI na trwałość wiedzy pozostaje otwartą hipotezą.

## Jak odróżniać przyczyny trudności

| Hipoteza | Jak ją sprawdzić | Co może zrobić Notarium |
|---|---|---|
| Łatwiej rozpoznać rozwiązanie niż je odtworzyć | Najpierw pusta kartka, dopiero później wybór spośród przykładów | Ćwiczyć samodzielne odtwarzanie przed pokazaniem wzorca |
| Utrwaliła się procedura, a reguła nadal jest niejasna | Poprosić o przewidzenie wyniku dla przypadku brzegowego | Pokazać minimalny kontrprzykład i poprosić o wyjaśnienie |
| Kolejne próby prowadzą do celu bez sprawdzenia hipotezy | Przed wykonaniem zmiany zapytać, który wiersz wyniku powinien się zmienić i dlaczego | Zestawić przewidywanie z wynikiem i poprosić o własną regułę |
| Rozwiązanie zależy od kontekstu pracy | Porównać równoważne zadania z szablonem, komunikatem błędu i bez tych wskazówek | Stopniowo ograniczać dostępne podpowiedzi |
| Wiedza jest dostępna tylko krótko po lekcji | Porównać wynik bezpośrednio po nauce z próbami po kilku dniach | Rozłożyć powtórki w czasie i zmieniać treść zadań |
| AI przejmuje kroki potrzebne do nauki | Porównać późniejszą samodzielność po gotowym rozwiązaniu i po stopniowanej pomocy | Pozwolić użytkownikowi wybrać, które kroki chce wykonać sam |

## Dwa cele w jednym środowisku

**Tryb pracy (Work Mode).** Użytkownik może od razu otrzymać gotowe rozwiązanie. Po jego zaakceptowaniu Notarium może zaproponować krótkie ćwiczenie na później, np. „Chcesz przećwiczyć, kiedy filtr usuwa wiersze z lewego złączenia?”. Odmowa kończy interakcję. Przyjęcie propozycji tworzy zadanie powiązane z pojęciem. Domyślnie wystarczy neutralny przykład bez kodu projektu, treści rozmowy i danych źródłowych.

**Tryb nauki (Learning Mode).** Użytkownik najpierw podaje przewidywany wynik, uzasadnienie i opcjonalnie poziom pewności. AI porównuje odpowiedź z wynikiem, dobiera pytanie naprowadzające i pozwala ponowić próbę. Pełne rozwiązanie pozostaje dostępne na żądanie. Po jego odsłonięciu samodzielność sprawdzamy na świeżym przykładzie.

### Jak stopniować pomoc

| Poziom | Co otrzymuje użytkownik |
|---|---|
| 0 | Samo zadanie |
| 1 | Pytanie naprowadzające |
| 2 | Wskazanie miejsca problemu |
| 3 | Przypomnienie mechanizmu |
| 4 | Pseudokod lub plan rozwiązania |
| 5 | Fragment rozwiązania |
| 6 | Pełne rozwiązanie z wyjaśnieniem |

Warto zapisać osobno pierwszą próbę, najwyższy poziom użytej pomocy i końcowy rezultat. Samodzielna próba po wyjaśnieniu jest kolejnym zdarzeniem. Jeśli użytkownik od razu poprosił o kod, poziom potrzebnej pomocy pozostaje nieznany.

## Przykład interakcji — brakujący klient w raporcie

Raport ma zwrócić każdego klienta i liczbę jego opłaconych zamówień. W pierwszej wersji użytkownik proponuje następujący warunek.

```sql
SELECT c.id, COUNT(o.id) AS paid_orders
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.status = 'paid' OR o.customer_id IS NULL
GROUP BY c.id;
```

Notarium przygotowuje trzy przypadki. Identyfikatory zamówień są unikalne i zawsze uzupełnione.

| Klient | Zamówienia | Oczekiwana liczba |
|---|---|---:|
| A | Jedno opłacone | 1 |
| B | Jedno anulowane | 0 |
| C | Brak | 0 |

1. **Przewidywanie.** „Które identyfikatory zwróci zapytanie? Narysuj tabelę wynikową.”
2. **Pierwsza wskazówka.** „Jaki wiersz ma B tuż po złączeniu, przed filtrowaniem?”
3. **Kontrprzykład.** Pozostaw tylko B i jego anulowane zamówienie. Poproś o obliczenie wartości obu części warunku.
4. **Poprawka i reguła.** Użytkownik poprawia zapytanie i wyjaśnia, kiedy powstaje wiersz z wartościami NULL po prawej stronie.
5. **Transfer.** Po kilku dniach pokaż zadanie o wszystkich magazynach i liczbie aktywnych dostaw. Zmień nazwy, liczbę rekordów i kolejność przypadków. Poproś o napisanie zapytania od zera.

**Kryterium dla tutora.** Pierwotne zapytanie gubi B, ponieważ anulowane zamówienie dopasowało się po identyfikatorze, a następnie odpadło w filtrze. Jedna z poprawek przenosi warunek statusu do `ON` i zachowuje `COUNT(o.id)`. Należy uznać również poprawną agregację warunkową. Przy ocenie liczy się obecność wszystkich klientów i właściwe liczby, także przy wielu zamówieniach. To kryterium pozostaje ukryte do czasu próby lub prośby o rozwiązanie.

## Profil kompetencji oparty na obserwacjach

Dla każdego pojęcia proponujemy przechowywać dowody z prób. Przykładowy wpis może brzmieć „dwa poprawne rozwiązania z szablonem, jedna samodzielna próba po trzech dniach, brak próby w nowym kontekście”. Przy małej liczbie obserwacji taki opis jest czytelniejszy od pojedynczego procentu opanowania.

| Wymiar | Obserwacja |
|---|---|
| Rozpoznawanie | Wybiera poprawny wariant i odrzuca błędne |
| Odtwarzanie | Tworzy rozwiązanie z pustej kartki |
| Rozumienie | Przewiduje wynik i wyjaśnia przyczynę |
| Zastosowanie | Rozwiązuje typowy problem praktyczny |
| Transfer | Stosuje mechanizm w zmienionym kontekście |
| Debugowanie | Wskazuje przyczynę i buduje przykład ujawniający błąd |
| Samodzielność | Wiadomo, jaka pomoc była dostępna i z jakiej skorzystano |
| Trwałość | Wiadomo, ile czasu minęło od ostatniego kontaktu z materiałem |

W pytaniach wielokrotnego wyboru zachowujmy wynik za komplet oraz osobno trafienia, błędne zaznaczenia i pominięcia. Przykładowo przy kluczu ACD odpowiedź AC i odpowiedź ABCD mogą dać zero punktów. W pierwszym przypadku warto zapytać o pominiętą D, w drugim o uzasadnienie B. Użytkownik powinien móc zaznaczyć „nie wiem”. Brak odpowiedzi na całe zadanie oznacza brak pomiaru.

## Pierwszy eksperyment dla Notarium

**Pytanie.** Czy po tygodniu użytkownik częściej rozwiązuje samodzielnie nowy wariant zadania, jeśli wcześniej korzystał ze stopniowanych wskazówek?

1. Przygotować pary zadań o zbliżonej trudności i sprawdzić poziom wyjściowy bez pomocy. Oddzielić materiał nowy od wcześniej ćwiczonego.
2. Losowo przydzielić po jednym zagadnieniu z każdej pary do pracy z gotowym rozwiązaniem lub do pracy ze wskazówkami. Zachować porównywalny czas i zanotować faktyczne użycie pomocy.
3. W obu wariantach przeprowadzić próby bez pomocy po 1, 3 i 7 dniach. Stosować nowe przykłady i tę samą zasadę oceniania. To roboczy harmonogram do sprawdzenia.
4. Jako główny wynik przyjąć odsetek poprawnych pierwszych prób po 7 dniach w nowym kontekście. Osobno pokazać liczebność, pominięte próby, czas nauki, czas rozwiązania i błędy popełnione z dużą pewnością.
5. Sprawdzić, czy korzyść utrzymuje się w różnych tematach i czy uzasadnia dodatkowy czas. Wynik jednej osoby służy dopasowaniu jej nauki. Uogólnienie wymaga szerszego badania.

**Minimalny prototyp** obejmuje zamianę fragmentu pracy w anonimowe ćwiczenie za zgodą użytkownika, pierwszą próbę bez pomocy, stopniowane wskazówki i odroczony wariant zadania. Użytkownik może przejrzeć i usunąć historię prób. Na tym etapie wystarczy historia zdarzeń i prosty harmonogram.

## Pytania do rozmowy z użytkownikiem

- Co wraca po zobaczeniu przykładu — pełne rozumienie, sama znajomość tematu czy potrzeba ponownego wyjaśnienia?
- Jak często próbujesz odtworzyć rozwiązanie po zamknięciu materiałów?
- Które problemy rozwiązane samodzielnie pamiętasz po długiej przerwie? Co wyróżniało te sytuacje?
- Które kroki zwykle przejmuje AI? Kiedy sprawdzasz każdą linię, a kiedy tylko wynik?
- Po czym poznajesz, że możesz przejść do następnego tematu?
- Kiedy wracasz do materiału z własnej inicjatywy i co wywołuje taką powtórkę?

## Podstawy i ograniczenia

- [Karpicke i Roediger, *The Critical Importance of Retrieval for Learning*, Science, 2008](https://doi.org/10.1126/science.1152408). Badanie odtwarzania z pamięci uzasadnia sprawdzanie wiedzy po przerwie. Dobór odstępów dla nauki programowania wymaga osobnego sprawdzenia.
- [Shen i Tamkin, *How AI Impacts Skill Formation*, 2026](https://arxiv.org/abs/2601.20245). Eksperyment dotyczący nauki nowej biblioteki Pythona uzasadnia osobny pomiar rozumienia kodu i debugowania. Zaobserwowane style korzystania z AI nie przesądzają o efektach każdego stylu w dłuższym okresie.
- [Bastani i współautorzy, *Generative AI without guardrails can harm learning*, PNAS, 2025](https://doi.org/10.1073/pnas.2422633122). Eksperyment z matematyki szkolnej motywuje porównanie sposobów udzielania pomocy. Przeniesienie wyniku na dorosłych programistów pozostaje hipotezą.
