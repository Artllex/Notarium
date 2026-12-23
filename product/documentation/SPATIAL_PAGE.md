# Kartka przestrzenna, pismo odręczne i widok treści

**23 grudnia 2026 · Koncepcja do prototypowania**  
[Oryginalna wiadomość użytkownika](SPATIAL_PAGE_ORIGINAL.txt) · [Interakcje kontenerów](../source/Modules/Notebook/CONTAINER_INTERACTIONS.md) · [Kontenery w trybie nauki](LEARNING_WITH_AI.md#panel-jako-wariant-kontenera)

## 1. Oczekiwane zachowanie

Po uruchomieniu Notarium użytkownik widzi białą kartkę, która jest zarazem głównym kontenerem. W prawym górnym rogu ma wybór trybu. Może od razu pisać rysikiem w dowolnym miejscu i przechodzić między stronami gestami.

- Program rozpoznaje pismo w tle. Widok treści można włączyć dla całej strony albo dla wybranego kontenera. Tekst napisany w połowie wysokości kartki pozostaje tam po zmianie widoku.
- Użytkownik decyduje o podziale tekstu na kontenery. Dopisywanie kolejnych linii nie zaśmieca kartki ramkami.
- Przytrzymanie tekstu pokazuje obrys zaznaczenia i udostępnia polecenie „Wydziel jako kontener”. Zaznaczenie można przesuwać i skalować. Zmiana skali pisma ma odpowiednik w wielkości czcionki.
- Zaznaczenie dwóch kontenerów umożliwia scalenie treści.
- Aplikacja sama rozpoznaje typ treści. Wyraźnie odrębny rysunek ma automatycznie otrzymać własny kontener.
- W widoku treści użytkownik może dalej pisać odręcznie w panelu u dołu ekranu. Rozpoznane słowa trafiają do tekstu zapisanego czcionką.

## 2. Propozycja modelu strony

Dalsze sekcje opisują propozycje projektowe. Nie stanowią opisu wdrożonych funkcji ani zatwierdzonego formatu dokumentu.

**Rekomendacja do sprawdzenia w prototypie** — zachować jeden główny kontener przestrzenny z niezależnie pozycjonowanymi obiektami. Puste miejsce wynika z ich współrzędnych. Nie wymaga podziału strony, pustych akapitów ani dodatkowych kontenerów.

| Poziom | Odpowiedzialność |
|---|---|
| Strona | Format i granice powierzchni, np. A4. Udostępnia kontener główny. |
| Kontener | Układ, zgrupowanie treści, ustawienia widoku. Może być elementem innego kontenera. |
| Obiekt | Treść z własną geometrią, oryginałem i rozpoznaną reprezentacją. |

### Przykład od środka do góry

1. Użytkownik pisze „Machine Learning polega na…” w punkcie X = 25 mm, Y = 148 mm na kartce A4. Obszar zajmuje przykładowo 150 × 12 mm. Program zapisuje położenie względem rodzica w jednostkach dokumentu, niezależnie od powiększenia ekranu.
2. Po przełączeniu na Content początek pierwszej linii pozostaje w miejscu pisma. Powyżej nadal można swobodnie pisać.
3. Użytkownik dodaje tytuł „Wprowadzenie do ML” w punkcie X = 20 mm, Y = 15 mm. Powstają dwa rozpoznane obszary w jednym kontenerze. Tytuł nie przesuwa wcześniejszego akapitu.
4. Kolejne linie pod tytułem mogą dołączyć do tego samego obszaru. Dopiero „Wydziel” tworzy osobny kontener tekstowy. Przy zmianie rodzica przeliczamy pozycje lokalne tak, aby treść pozostała w miejscu.

### Dwa sposoby układania zawartości

| Właściwość | Spatial Layout | Flow Layout |
|---|---|---|
| Lokalizacja | Współrzędne X i Y | Kolejność elementów |
| Dopisanie akapitu | Sąsiednie obiekty zachowują pozycje | Kolejne akapity przesuwają się |
| Odstępy | Wolna powierzchnia | Odstępy i akapity |
| Typowe zastosowanie | Domyślna kartka, szkice, matematyka | Dłuższy tekst, artykuł, raport |

Na jednej kartce przestrzennej mogą współistnieć tytuł, kontener Flow z kilkoma akapitami, rysunek oraz tabela. Układ i sposób wyświetlania są niezależne. Przełączenie na Content nie przełącza automatycznie strony na Flow.

## 3. Rozpoznawanie a granice kontenerów

Silnik może łączyć pociągnięcia w znaki, słowa, linie, akapity i obszary. Przy grupowaniu warto sprawdzić odstępy, wyrównanie początków linii, rozmiar i kierunek pisma, czas między ruchami, odległość oraz ciągłość wypowiedzi. To wskazówki, które użytkownik może skorygować.

| Cecha | Rozpoznany obszar | Kontener wydzielony ręcznie |
|---|---|---|
| Granice | Aktualizowane wraz z rozpoznaniem, domyślnie niewidoczne | Utrwalone zgodnie z decyzją użytkownika, obrys opcjonalny |
| Operacje | Zaznaczenie, ruch, skala, korekta grupowania | Dodatkowo własny widok, tytuł, stopka i zagnieżdżanie |
| Ponowne rozpoznanie | Może zmienić grupowanie wewnętrzne | Respektuje ręcznie ustawioną granicę |

**Typ zawartości.** Kandydatami są tekst sformatowany, kod Python lub SQL, wzór, tabela, rysunek, diagram, wykres i lista zadań. Typ może określać sposób edycji wewnątrz wspólnego kontenera.

**Przypadek graniczny.** Strzałka w zdaniu albo prostokąt wokół wyniku mogą być częścią zapisu, ilustracją lub gestem. Przy wysokiej pewności klasyfikacji i wyraźnej odrębności rysunku aplikacja może utworzyć kontener graficzny z niewidocznym obrysem. Przy średniej pewności proponuje zmianę, przy niskiej pozostawia oryginalne pociągnięcia. Automatyczne wydzielenie można cofnąć i skorygować. Ponowne rozpoznanie powinno respektować taką korektę.

## 4. Widoki i geometria

Obiekt zachowuje oryginalne pociągnięcia, rozpoznaną treść, geometrię i metadane. Powiązanie fragmentów tekstu z pociągnięciami pozwoli w przyszłości wskazać, które słowa pochodzą z pisma, a które zostały dopisane cyfrowo. Wynik rozpoznawania powinien odnosić się do wersji źródła, aby spóźniona odpowiedź nie nadpisała ręcznej korekty.

| Widok | Co widać |
|---|---|
| Handwriting | Oryginalne pismo odręczne |
| Content | Rozpoznaną, edytowalną treść |
| Hybrid | Wybrane obiekty odręczne obok rozpoznanych |
| Review | Oryginał i rozpoznaną treść do porównania |

Proponowana kolejność dziedziczenia ustawień to dokument → strona → kontener → obiekt. Lokalny wybór ma pierwszeństwo, a „Dziedzicz” przywraca ustawienie rodzica. Pozwala to np. zostawić jeden wzór w piśmie odręcznym na stronie wyświetlanej jako Content.

Kotwicą jest początek pierwszej linii. Zachowujemy wysokość na stronie, wyrównanie, szerokość i położenie względem sąsiadów. Rozmiar czcionki można oszacować z pisma. Gdy skład się nie mieści, pokaż przepełnienie i podgląd możliwego dopasowania. Nie przesuwaj automatycznie innych obiektów przestrzennych.

| Operacja | Efekt |
|---|---|
| Zoom | Zmienia powiększenie widoku bez zmiany dokumentu |
| Resize | Zmienia wymiary kontenera i może zmienić zawijanie tekstu |
| Scale | Proporcjonalnie skaluje geometrię pisma i czcionkę. Dla 150% wysokość 4 mm przechodzi w 6 mm, czcionka 12 pt w 18 pt, szerokość 100 mm w 150 mm. |

## 5. Zaznaczenie, grupowanie i scalanie

Ruch rysika od razu pozostawia ślad. Przytrzymanie bez ruchu zaznacza obszar. Alternatywą jest lasso obejmujące np. wzór i część schematu. Na pasku kontekstowym można udostępnić przenoszenie, skalowanie, obrót, kopiowanie, duplikowanie, wydzielanie, scalanie, zmianę typu i widoku, ponowne rozpoznanie oraz operacje AI.

| Polecenie | Wynik dla tytułu u góry i tekstu pośrodku |
|---|---|
| Group | Oba elementy można przesuwać razem. Zachowują niezależność. |
| Merge spatially | Jeden kontener zachowuje odstęp i położenie obu fragmentów. |
| Merge content | Powstaje jeden ciąg tekstu z dwoma akapitami w wybranej kolejności. |

Przed scaleniem pokaż podgląd i kolejność czytania. Przy treściach różnych typów zaproponuj grupowanie lub scalenie przestrzenne. Jedno cofnięcie powinno przywrócić treść, położenie i granice sprzed operacji.

## 6. Dolny panel pisma w Content

Użytkownik ustawia kursor, wysuwa panel od dolnej krawędzi i pisze rysikiem. Rozpoznane słowa trafiają do wskazanego miejsca. Panel zwalnia miejsce na kolejne słowa. Warto powiązać rozpoczętą partię pisma z jej miejscem wstawienia, aby przełączenie strony podczas rozpoznawania nie przeniosło tekstu do innej notatki.

W prototypie warto przetestować regulowaną wysokość, liniaturę, alternatywy rozpoznania, gesty usuwania słowa, spacji i nowej linii, wybór języka, tryb matematyczny i programistyczny oraz rozmieszczenie kontrolek dla obu dłoni.

## 7. Decyzja otwarta — zmiana treści po rozpoznaniu

Użytkownik pisze ręcznie pięć zdań, w Content edytuje trzecie klawiaturą i wraca do Handwriting. Co powinien zobaczyć?

| Opcja do sprawdzenia | Konsekwencja |
|---|---|
| Oryginał z oznaczeniem zmiany | Zachowuje autentyczny zapis. Trzeba wskazać, gdzie odczytać aktualną wersję. |
| Zmieniony fragment składem komputerowym | Pokazuje bieżącą treść. Wymaga ustalenia miejsca dla dłuższej poprawki. |
| Syntetyczne pismo | Wymaga osobnej decyzji o generowaniu i wyraźnego oznaczenia pochodzenia fragmentu. |

Rozróżnij korektę błędnego rozpoznania od świadomej zmiany wypowiedzi. Do rozstrzygnięcia pozostają też usunięcia, wstawki z dolnego panelu i konflikty przestrzenne. Żadna z opcji nie została wybrana. W każdym wariancie warto zachować źródłowe pociągnięcia i historię zmian.

## 8. Próby do wykonania na prototypie

- Napisać akapit na środku, dodać tytuł u góry i siedem linii pod nim. Zmienić widok i ponownie otworzyć dokument. Sprawdzić położenie pierwszej linii i liczbę jawnych kontenerów.
- Wydzielić fragment lassem, zmienić lokalny widok, przeskalować i cofnąć operację. Sprawdzić oba widoki oraz sąsiednie elementy.
- Porównać trzy rodzaje łączenia na tych samych dwóch fragmentach. Zweryfikować kolejność, odstęp i odwracalność.
- Porównać strzałkę w zdaniu, obramowanie wzoru i samodzielny szkic. Po korekcie typu ponowić rozpoznawanie.
- Przełączyć stronę podczas wprowadzania tekstu w dolnym panelu. Sprawdzić miejsce wstawienia po zakończeniu rozpoznawania.
