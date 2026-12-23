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

## Co wynika z teorii uczenia się

W projekcie rozdzielamy trzy pytania. **Co użytkownik wie? Co potrafi zrobić? W jakich warunkach potrafi to powtórzyć?** Poniższe pojęcia pochodzą z różnych obszarów badań nad uczeniem się. Zestaw sześciu umiejętności w dalszej części jest propozycją projektową Notarium, a jego trafność wymaga sprawdzenia.

### Wiedza deklaratywna i proceduralna

Wiedza deklaratywna obejmuje fakty, pojęcia i zależności, które można przywołać i opisać. Wiedza proceduralna ujawnia się w sprawnym wykonaniu czynności. W modelu nabywania umiejętności Andersona praktyka może prowadzić do przekształcenia świadomie stosowanych reguł w procedury.

Ktoś może biegle poprawiać istniejące zapytania i mieć trudność z wyjaśnieniem, dlaczego poprawka działa. Możliwa jest też sytuacja odwrotna. Użytkownik bezbłędnie definiuje funkcję okna, lecz nie potrafi za jej pomocą wybrać ostatniego zdarzenia w każdej grupie. Dlatego tutor powinien czasem poprosić o **wykonanie i wyjaśnienie tego samego zadania** i zachować oba wyniki. Czytelny rysunek, tabela pośrednia albo trafne przewidywanie mogą również pokazać rozumienie mechanizmu.

### Rozpoznawanie, przypominanie i samodzielna próba

*Recognition* polega na rozpoznaniu czegoś wśród przedstawionych bodźców. Przy *recall* trzeba wydobyć odpowiedź z pamięci. Przypominanie może być swobodne lub wspomagane wskazówką. Pytanie z wariantami może dodatkowo wymagać wnioskowania, a błąd składniowy sam w sobie nie rozstrzyga o rozumieniu.

W praktyce *retrieval practice* (active recall) polega na ćwiczeniu wydobywania wiedzy z pamięci. Dlatego tutor najpierw ukrywa wzorzec, a użytkownik szkicuje rozwiązanie na pustej stronie. Dopiero potem może odsłonić przykład i zaznaczyć różnice. Gdy najpierw pokazujemy wzorzec w ramach lekcji, sprawdzian samodzielności wymaga później innego zadania.

### Kontekst, transfer i trwałość

Szablon, poprzedni notebook, autouzupełnianie, komunikat błędu i wynik uruchomienia dostarczają różnych wskazówek. Warto odnotować, które z nich były dostępne. W jednym ćwiczeniu można zmienić samą dostępność szablonu, w kolejnym zmienić dziedzinę przy zachowaniu tego samego mechanizmu. Zmiana obu naraz utrudnia interpretację błędu.

*Transfer* oznacza wykorzystanie wcześniejszej wiedzy w nowej sytuacji. Najpierw zmień nazwy i dane, później konstrukcję problemu, a na końcu poproś o samodzielny wybór metody bez jej nazwy w poleceniu. *Spaced practice* oznacza rozłożenie prób w czasie. Łącząc oba podejścia, można odróżnić pamiętanie konkretnego przykładu od ponownego zastosowania reguły.

### Delegowanie wysiłku poznawczego (cognitive offloading)

Zewnętrzne narzędzie może przejąć przechowywanie informacji, wyszukiwanie składni, sformułowanie hipotezy, wybór metody, napisanie rozwiązania lub jego weryfikację. Dla nauki ważne jest, **który krok użytkownik chciał ćwiczyć**. Jeśli celem jest debugowanie, AI może przygotować dane testowe, a wskazanie przyczyny pozostawić użytkownikowi. Jeśli celem jest odtwarzanie składni, gotowy fragment kodu ujawnia właśnie to, co miało być sprawdzone.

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

## Widoczność danych i odręczne odpowiedzi w trybie nauki

**Obserwacje z ćwiczenia SQL na telefonie, 23 grudnia 2026 r.** Podczas odpowiadania użytkownik nie widział całej tabeli źródłowej i przeoczył wiersz z wartością `NULL`. Po ponownym obejrzeniu danych uwzględnił ten przypadek. Osobną trudnością był czas potrzebny na wpisanie tabeli wynikowej na klawiaturze ekranowej. Użytkownik chciałby móc naszkicować tabelę rysikiem, mając dane stale przed oczami. Przewagę takiej pracy na tablecie trzeba jeszcze sprawdzić w praktyce.

### Panel jako wariant kontenera

Proponujemy traktować niemal każdy samodzielny element treści jako kontener albo grupę kontenerów. Panel powstaje przez przypisanie kontenerowi roli w lekcji i sposobu wyświetlania. Wspólny kontrakt obejmuje identyfikator, treść, relacje z innymi elementami i [zasady interakcji kontenerów](../source/Modules/Notebook/CONTAINER_INTERACTIONS.md). Warto sprawdzić, ile z tego można uzyskać przez składanie istniejących elementów Notatnika.

- **Rodzaj treści** określa, co zawiera element, np. tabelę, kod, tekst, odręczną odpowiedź lub grupę.
- **Rola w lekcji** określa, do czego służy, np. jako źródło, pytanie, próba, baza porównawcza, wynik lub wyjaśnienie.
- **Widok** określa, jak element jest pokazany. Przypięcie, zwinięcie, wyróżnienie zmian i niezależne przewijanie można stosować do różnych rodzajów treści. Przypięty panel pokazuje ten sam obiekt bez kopiowania danych.
- **Powiązania** pozwalają kilku pytaniom korzystać ze wspólnych danych. Przeniesienie grupy zachowuje odwołania. Usunięcie źródła wymaga pokazania, które wyniki stracą podstawę do obliczeń.

Przykładowo tabela może być źródłem w jednym ćwiczeniu i punktem odniesienia w następnym. Oba zastosowania korzystają z tego samego edytora. Nie trzeba mnożyć klas dla każdej kombinacji treści, roli i położenia. Pojedyncza komórka, przycisk lub uchwyt mogą pozostać częścią właściciela, jeśli nie wymagają własnego miejsca w dokumencie.

[Przykład lekcji z LEFT JOIN](SQL_LEFT_JOIN.md) pokazuje dwie tabele, pytania, bazę oraz cztery warianty z osobno odsłanianymi wynikami i wyjaśnieniami. Ten sam układ można sprawdzić przy porównywaniu wersji kodu lub kolejnych przekształceń danych.

### Jak zaprojektować ćwiczenie

- **Źródło w zasięgu wzroku.** Na tablecie pozwól przypiąć obie tabele i zapytanie obok kartki z odpowiedzią albo nad nią. Przewijanie kartki nie powinno przesuwać danych. Przy dłuższych tabelach zachowaj nagłówki i pokaż, które wiersze są widoczne, np. „1–5 z 6”.
- **Odpowiedź rysikiem.** Daj wybór między pustą kartką a siatką z nagłówkami. Użytkownik może dopisywać wiersze, skreślać wartości i łączyć odpowiadające sobie rekordy strzałkami. Gdy celem jest przewidzenie liczby wierszy, siatka nie może zdradzać jej z góry.
- **Odczyt pisma.** Zachowaj oryginalny szkic. Przed oceną pozwól poprawić odczyt komórek, zwłaszcza gdy system nie jest pewien, czy użytkownik wpisał `NULL`, zero, czy zostawił puste miejsce.
- **Krótka odpowiedź na telefonie.** Udostępnij podgląd danych bez utraty wpisanej odpowiedzi i pozwól podać same identyfikatory, jeśli wystarczą do oceny. Formatowanie tabeli nie powinno być warunkiem zaliczenia ćwiczenia z logiki SQL.

### Jak oceniać próbę

Gdy w odpowiedzi brakuje rekordu, tutor może najpierw ponownie pokazać komplet danych bez zaznaczania szczególnego wiersza. Jeśli odpowiedź się zmieni, warto zapytać, co użytkownik zauważył. Samo otwarcie danych źródłowych w zadaniu z jawnymi danymi pozostaje na poziomie pomocy 0. Wskazanie konkretnego pominiętego wiersza jest już podpowiedzią.

W historii próby rozróżnij zgłoszone przeoczenie, błąd rozpoznania pisma i błąd rozumowania. Użytkownik może zarówno przeoczyć rekord, jak i błędnie zinterpretować warunek. Wątpliwość dotyczącą mechanizmu sprawdź na kolejnym krótkim przykładzie. Czas przepisywania tabeli jest słabą podstawą do oceny znajomości SQL.

### Jak sprawdzić pomysł na prototypie

Najpierw porównaj dwa układy na tym samym urządzeniu z tą samą metodą wpisywania odpowiedzi. W jednym dane przewijają się razem z rozmową, w drugim są przypięte. Policz pominięte wiersze i powroty do źródła. Następnie przy stałym układzie na tablecie porównaj klawiaturę i rysik na równoważnych zadaniach. Zmierz czas wprowadzania odpowiedzi, liczbę korekt i poprawność rozumowania. Zmieniaj kolejność wariantów, żeby ograniczyć wpływ wprawy.

### Pytania interaktywne podczas krótkiej sesji na telefonie

**Obserwacja.** W podróży użytkownik ukończył analizę kodu, ale odłożył serię czterech pytań do tabeli. Czytanie, przewijanie i wpisywanie kilku uzasadnień zajmowało zbyt dużo czasu. Taki przypadek oznaczamy jako „odłożone”. Poziom wiedzy pozostaje do sprawdzenia.

**Propozycja dla kontenera pytania.** Użytkownik może przełączyć zestaw na krótkie karty obsługiwane jedną ręką. Nad pytaniem pozostaje przypięta tabela lub fragment kodu. W razie potrzeby można je powiększyć bez utraty odpowiedzi. Każda karta pokazuje jedno pytanie, postęp (np. 2 z 4) i przyciski odpowiedzi w zasięgu kciuka.

| Rodzaj pytania | Interakcja |
|---|---|
| Jedna odpowiedź | Dotknięcie opcji i możliwość zmiany przed zatwierdzeniem |
| Wiele odpowiedzi | Niezależne przełączniki i „Zatwierdź” bez sugerowania liczby trafień |
| Porównanie modeli | Wskazanie kolumny lub wiersza w tabeli bez przepisywania wartości |
| Wynik kodu | Krótkie pole liczbowe albo wybór wyniku, zależnie od sprawdzanej umiejętności |
| Uzasadnienie | Zachowanie wstępnej decyzji i możliwość dokończenia wyjaśnienia po powrocie do klawiatury lub rysika |

**Przykład.** Jedna tabela zawiera wyniki dwóch modeli dla treningu, walidacji i późniejszego okresu oraz wskaźnik stabilności. Kolejne karty proszą o wskazanie okresu najlepiej odzwierciedlającego przyszłe zastosowanie, ocenę przeuczenia, interpretację stabilności i decyzję o wdrożeniu. Jeśli wcześniejsze wyjaśnienie zdradzałoby wynik następnej karty, tutor omawia odpowiedzi po zakończeniu zestawu.

**Ciągłość i ocena.** „Nie wiem”, „Wrócę później” i błędna odpowiedź to osobne stany. Zachowujemy wersję zadania, miejsce w zestawie, wybory i oczekujące uzasadnienia. Po przerwie wracamy do pierwszej niedokończonej karty. Zastąpienie odpowiedzi otwartej wyborem zmienia to, co mierzymy. Rozpoznanie właściwej opcji zapisujemy oddzielnie od samodzielnego odtworzenia reguły. Jeśli potrzebne jest wyjaśnienie, wybór nie zamyka tej części ćwiczenia.

**Próba prototypu.** Przerwać sesję po dwóch kartach, wznowić ją i sprawdzić, czy tabela, odpowiedzi i kolejność zostały zachowane. Porównać liczbę ukończonych zadań, czas wpisywania i liczbę powrotów do danych z wariantem tekstowym. Sprawdzić później samodzielne uzasadnienie na nowym przykładzie.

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

## Jak projektować zadania dla sześciu umiejętności

Poniższa macierz pokazuje, jak z jednej notatki o funkcjach okna utworzyć różne próby. To niezależne cele edukacyjne. Użytkownik może dobrze debugować kod, choć bez autouzupełniania zapomina składnię.

| Umiejętność | Przykładowe zadanie | Jak zareagować na trudność |
|---|---|---|
| Rozpoznawanie (recognition) | Wybierz, które z trzech zapytań zwracają po jednym rekordzie na urządzenie. | Poproś o odrzucenie każdego błędnego wariantu na konkretnym przykładzie. |
| Odtwarzanie (recall) | Napisz z pamięci wyrażenie z funkcją ROW_NUMBER dla daty i identyfikatora. | Odsłoń pojedynczą wskazówkę. Wróć do pustej kartki w kolejnej próbie. |
| Rozumienie (understanding) | Przewidź numerację wierszy po usunięciu PARTITION BY. Wyjaśnij różnicę. | Pozwól ręcznie ponumerować kilka wierszy i sprawdzić hipotezę. |
| Zastosowanie (application) | Znajdź najnowszy pomiar każdego urządzenia według podanej reguły rozstrzygania remisów. | Rozdziel wybór grupy, kolejność i filtrowanie wyniku. |
| Transfer (transfer) | Z historii zmian cen odtwórz cenę każdego produktu obowiązującą w wybranym dniu. | Zapytaj, które elementy obu zadań pełnią tę samą rolę. Wróć do wyboru metody bez podpowiedzi. |
| Debugowanie (debugging) | Raport czasem zwraca inny rekord przy tej samej dacie. Przygotuj dane odtwarzające błąd i zaproponuj poprawkę. | Poproś o najmniejszy kontrprzykład, przewidywanie wyniku i test po poprawce. |

**Samodzielność i trwałość** opisują warunki wykonania każdej z sześciu umiejętności. Dla każdej próby warto też zebrać deklarowaną pewność odpowiedzi przed informacją zwrotną. Pewny błąd uzasadnia sprawdzenie błędnej reguły przez kontrprzykład. Trafienie z niską pewnością wymaga ponownej próby. Obie interpretacje są hipotezami, które kolejna próba może skorygować.

## Przebieg sesji i rola AI

1. **Wybór celu.** Użytkownik zaznacza fragment notatki, kod lub szkic i wybiera umiejętność. Może też przyjąć propozycję wynikającą z wcześniejszej próby.
2. **Przewidywanie.** Przed uruchomieniem kodu użytkownik zapisuje hipotezę i oczekiwany wynik. Notarium zachowuje tę wersję do porównania.
3. **Eksperyment.** Użytkownik wykonuje próbę i zestawia wynik z przewidywaniem. AI pyta o pierwszą istotną różnicę. W razie potrzeby przygotowuje kontrprzykład.
4. **Uogólnienie.** Użytkownik formułuje regułę własnymi słowami lub rysunkiem. Tutor sprawdza jej granice i pomaga doprecyzować warunki działania.
5. **Powrót bez wzorca.** Nowe zadanie sprawdza, czy użytkownik potrafi odtworzyć lub przenieść regułę. Oryginał można odsłonić na żądanie.
6. **Kolejny termin.** Po kilku godzinach można zaproponować krótkie przypomnienie, po dniu odtworzenie, po trzech dniach zmieniony przypadek, po tygodniu zadanie przekrojowe. Termin i forma zależą od celu użytkownika, wcześniejszych wyników i dostępnego czasu.

### Role tutora w interfejsie

| Rola | Co robi AI |
|---|---|
| Teacher | Wyjaśnia nowy mechanizm na przykładzie i wskazuje warunki stosowania. |
| Exercise | Generuje zadanie zgodne z wybranym celem, z osobnym kryterium oceny. |
| Socratic | Pyta o hipotezę i przewidywanie, pozwala samodzielnie odkryć regułę. |
| Hint | Odsłania jeden wybrany poziom pomocy. |
| Examiner | Zbiera odpowiedzi bez podpowiedzi. Odsłania omówienie po oddaniu próby. |
| Reviewer | Zestawia tok rozumowania z wynikiem i pomaga zaplanować następną próbę. |

Role można udostępnić jako działania w tej samej notatce. Przejście z egzaminu do pomocy wymaga świadomego wyboru i zachowuje dotychczasową próbę. AI nie powinno oznaczać przeczytania wyjaśnienia jako zaliczonej powtórki.

### Co zachować po próbie

- Pojęcie, ćwiczoną umiejętność, identyfikator wariantu oraz związek z notatką lub zadaniem źródłowym.
- Datę, czas od poprzedniego kontaktu, dostępne narzędzia i faktycznie wykorzystaną pomoc. Brak danych o pomocy ma osobny status.
- Wynik pierwszej próby, pewność, wynik po pomocy, typ błędu i regułę do sprawdzenia. Użytkownik może skorygować klasyfikację błędu.
- Proponowany termin, rodzaj następnego zadania i krótkie uzasadnienie, np. „Ostatnio rozwiązałeś zadanie z szablonem. Teraz sprawdźmy, co odtworzysz z pamięci”.

**Przykład postępu.** Pierwszego dnia użytkownik potrzebuje fragmentu rozwiązania. Po trzech dniach wystarcza pytanie naprowadzające. Po tygodniu sam wykrywa problem w innym raporcie. Wszystkie trzy zadania mogły zakończyć się poprawnym wynikiem. Dopiero historia podpowiedzi i wariantów pokazuje, co się zmieniło.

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
- [APA Dictionary of Psychology, *Recognition memory*](https://dictionary.apa.org/recognition-memory). Rozróżnienie między rozpoznawaniem a przypominaniem.
- [Anderson, *Acquisition of Cognitive Skill*, Psychological Review, 1982](https://doi.org/10.1037/0033-295X.89.4.369). Model wiedzy deklaratywnej i proceduralnej oraz roli praktyki.
- [Cepeda i współautorzy, *Distributed Practice in Verbal Recall Tasks*, Psychological Bulletin, 2006](https://pubmed.ncbi.nlm.nih.gov/16719566/). Przegląd badań nad rozłożeniem praktyki w czasie. Dotyczy zadań pamięciowych z materiałem słownym.
- [Butler, *Repeated Testing Produces Superior Transfer of Learning Relative to Repeated Studying*, 2010](https://pubmed.ncbi.nlm.nih.gov/20804289/). Uzasadnienie sprawdzania wiedzy na nowych pytaniach.
- [Risko i Gilbert, *Cognitive Offloading*, Trends in Cognitive Sciences, 2016](https://doi.org/10.1016/j.tics.2016.07.002). Szersze ujęcie delegowania wysiłku poznawczego na zewnętrzne narzędzia.
