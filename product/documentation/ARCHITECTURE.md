# Notarium — przewodnik po całej strukturze

Stan: 2026-09-26, po refaktoryzacji i dodaniu DEV.

## 1. Główna zasada

Notarium ma trzy warstwy: powłokę programu, wspólne komponenty i niezależne moduły. Notatnik jest jednym z modułów, nie fundamentem całej aplikacji. Powłoka nie zna notatek, kontenerów ani danych konkretnego modułu.

### Zasady rozwoju silnika Notarium

Poniższe zasady wyznaczają kierunek dalszych prac. Nie przesądzają o przyszłej licencji ani o przekazaniu projektu fundacji.

1. **Niezależność silnika od interfejsu użytkownika.** Logika dokumentu i operacje na jego treści powinny działać bez zależności od kontrolek i okien aplikacji.
2. **Modularność architektury.** Każdy moduł ma określony zakres odpowiedzialności i jawne zależności.
3. **Jednoznaczne API.** Dla publicznych operacji opisujemy dane wejściowe, wyniki, skutki uboczne i możliwe błędy.
4. **Dokumentacja decyzji architektonicznych.** Zapisujemy kontekst, rozważane warianty, uzasadnienie wyboru i jego konsekwencje.
5. **Automatyczne testy.** Sprawdzamy zachowanie silnika bez uruchamiania interfejsu oraz współpracę modułów przez ich API.
6. **Ewidencja pochodzenia kodu.** Dla przejętych fragmentów zapisujemy źródło, autora, wersję, warunki użycia i zakres modyfikacji.
7. **Kompatybilność licencji zależności.** Przed dodaniem lub aktualizacją zależności sprawdzamy jej licencję i obowiązki związane z planowaną dystrybucją.
8. **Niezależność od konkretnego dostawcy AI.** Integracje umieszczamy w wymiennych adapterach. Format dokumentu pozostaje niezależny od API dostawcy.
9. **Możliwość uruchamiania silnika poza Notarium.** Silnik powinien udostępniać operacje na dokumentach innym aplikacjom, narzędziom CLI i testom bez uruchamiania powłoki Notarium.

## 2. Organizacja projektu

```text
C:/NOTARIUM
├── product
│   ├── source             kod źródłowy
│   ├── builds             zbudowane aplikacje
│   ├── releases           wydania i kopie bezpieczeństwa
│   ├── environment        środowiska i kopie do weryfikacji
│   ├── test_installation  instalacje testowe
│   ├── runtime            miejsce na zasoby uruchomieniowe
│   ├── documentation      dokumentacja produktu
│   └── operations/tests   raporty weryfikacji
├── management/documentation
│   ├── notes
│   ├── comments
│   └── milestones
├── AI/chatgpt
└── .project-control
```

To organizacja projektu, nie lista wdrożonych funkcji. Pusty katalog nie oznacza działającego backendu. Dane notatek pozostają w dotychczasowym katalogu użytkownika.

## 3. Organizacja kodu

```text
product/source
├── App.xaml / App.xaml.cs  uruchomienie
├── Shell                   panel i wykrywanie modułów
├── Shared
│   ├── Contracts           umowa powłoka–moduł
│   ├── UI                  wspólne komponenty WPF
│   ├── Web/UI              wspólne komponenty JavaScript
│   └── WebHost             inicjalizacja WebView2
├── Modules
│   ├── Notebook            działający Notatnik
│   ├── Dev                 działająca galeria
│   ├── Calendar            planowany Kalendarz
│   ├── Collections         planowane Kolekcje
│   └── Prompting           planowany Prompting
├── Tests                   testy natywne i architektury
├── Assets                  zasoby aplikacji
└── build.ps1               budowanie, testy i pakowanie
```

## 4. Powłoka i kontrakt

App uruchamia Shell/MainPanel. MainPanel tworzy panel i otwiera moduły. Ponowne kliknięcie modułu aktywuje istniejące okno zamiast tworzyć duplikat.

ModuleCatalog wykrywa implementacje w Modules/*/Notarium.*.dll. ModuleEntry oddziela widoczną pozycję produktu od dostępnej implementacji. Pięć znanych pozycji pozostaje widocznych bez plików; dodatkowe wykryte moduły też trafiają na listę. Brak implementacji daje komunikat, nie awarię. Problemy z ładowaniem są raportowane oddzielnie.

Shared/Contracts/INotariumModule wymaga identyfikatora, nazwy i funkcji CreateWindow. To kontrakt uruchamiania interfejsu, nie wspólna struktura danych.

Opcjonalny IRecentDocumentsModule udostępnia powłoce ostatnio używane pozycje i pozwala otworzyć wybraną pozycję w oknie modułu. Powłoka nie odczytuje formatu biblioteki Notatnika ani nie importuje plików samodzielnie. Ekran startowy sortuje wspólną listę „Proponowane” według czasu ostatniego użycia i odświeża ją po powrocie z modułu.

## 5. Wspólny interfejs

WPF i WebView mają różne środowiska wykonania. Nie współdzielą jednej klasy uruchamianej w C# i JavaScript, ale mają wspólne zasady i parametry.

Shared/UI zawiera ActionButton, MenuBar, DropDownMenu, ToolPanel, TabCard, CompositePanel, DialogService i Theme.xaml. Dropdown obsługuje pasek File/Edit/View/Help, formatowanie, zoom i menu kart. MenuItem pozostaje definicją akcji, nie osobnym rendererem. Pozycja menu jest zakotwiczona do lewego dołu przycisku niezależnie od systemowej polityki wyrównywania.

ApplicationFrame umieszcza pasek stanu w osobnym dolnym wierszu rozciągniętym na wszystkie kolumny okna. Panel boczny, separator i workspace zajmują tylko wiersz nad nim; dlatego pasek stanu pozostaje pełnej szerokości także na ekranie startowym.

Shared/Web/UI zawiera przyciski, panele, pola, przełączniki, etykiety, uchwyty i dialogi. DropDownMenu obsługuje akcje, wybory formularzy, PPM i sugestie. Native select przechowuje wartość, ale nie renderuje własnej listy. VisualRegistry obejmuje również elementy dodawane dynamicznie.

Obie implementacje menu czytają Shared/UI/ui-policy.json: kolory, minimalną wysokość pozycji i maksymalną wysokość listy. DialogService jest wspólnym wejściem do natywnych okien wyboru pliku, koloru i komunikatów.

Shared/WebHost/ModuleWebRuntime inicjalizuje loader WebView2 tylko raz w procesie. DEV i Notatnik używają tej samej biblioteki, aby kolejność otwierania nie wymuszała ponownej konfiguracji już uruchomionego loadera. Powłoka nie zależy od WebHost.

## 6. Moduł Notatnika

NotebookModule jest wejściem dla powłoki. MainWindow.xaml definiuje układ, a MainWindow.xaml.cs składa części i zarządza cyklem życia. MainWindow.ViewRouting.cs oraz Views/MainWindow.*.cs kierują zdarzenia do usług.

Controls/NotebookLibraryPanel i NotebookTabsPanel są własnymi widokami biblioteki i kart.

| Usługa | Odpowiedzialność |
|---|---|
| NotebookLibrary | Notatki, nazwy, ulubione, import, usuwanie i zapis |
| NotebookTabs | Otwarte karty, aktywacja, szerokości i paginacja |
| NotebookAutosave | Harmonogram zapisu |
| NotebookFormatting | Polecenia formatowania i definicje wyborów |
| NotebookRuntime | Adapter wspólnej inicjalizacji WebView2 |

Note i OpenNote są modelami notatki i karty. NoteStore zapisuje bibliotekę. Core zawiera pomocnicze mechanizmy i konwersje dokumentów; jest częścią Notatnika, nie przyszłym backendem całego Notarium. Legacy to stary edytor wyłączony z aplikacji.

Notatnik zapisuje w notes.json także czas ostatniego otwarcia notatki. RecentFilesStore przechowuje osobno historię ścieżek plików `.md`/`.txt` i identyfikator powiązanej notatki; ta historia nie zawiera treści plików. Ponowne otwarcie znanego pliku aktywuje powiązaną notatkę zamiast tworzyć jej duplikat. Niedostępne już pliki nie są proponowane.

## 7. Edytor i kontenery

WebEditorControl jest mostem: przekazuje dokument i polecenia, odbiera zmiany, zaznaczenie i błędy. Wiadomości zmian zawierają ID notatki, więc spóźniona wiadomość nie zmienia innej notatki.

NotebookWebView przekazuje każde naciśnięcie lewego przycisku myszy dokładnie raz. W WebView2 1.0.3719.77 obsługa WPF `OnMouseDoubleClick` wysyła dodatkowe naciśnięcie oprócz `OnMouseDown`; adapter pomija tylko tę dodatkową ścieżkę. Chromium otrzymuje zwykłe down/up i sam rozpoznaje dwuklik oraz trójklik. Test `Tests/MouseInputRegression.cs` uruchamia rzeczywisty WebEditorControl z odizolowanymi danymi i sprawdza liczbę zdarzeń, zaznaczanie wiersza/kontenera, Ctrl+klik i przeciąganie tekstu; testy samej przeglądarki nie pokrywają przekazywania zdarzeń przez WPF.

Tiptap/ProseMirror obsługuje dokument i transakcje. CodeMirror obsługuje kod; jego zmiany trafiają do wspólnej historii dokumentu. Cropper obsługuje kadrowanie, KaTeX matematykę. Elementy wewnętrzne tych silników pozostają ich własnością.

Ctrl+klik dodaje zaznaczenia wyrazów; Ctrl+dwuklik dodaje całe wiersze wizualne, również nieprzylegające i w różnych kontenerach. Drugi klik rozszerza zaznaczenie wyrazu z pierwszego kliknięcia do wiersza bez pozostawiania nakładających się zakresów. Powtórzenie Ctrl+dwukliku na zaznaczonym wierszu nie dubluje zakresu. Zaznaczone wiersze są kopiowane z podziałami linii; ESC i zwykłe kliknięcie usuwają dodatkowe zakresy.

`indentation.js` odpowiada za Tab/Shift+Tab w tekście. Krok wynosi 12,7 mm: na początku akapitu Tab zmienia wcięcie pierwszej linii, w środku tekstu wstawia tabulator, a przy zaznaczeniu zmienia lokalne wcięcie wybranych akapitów. Cała zaznaczona lista przesuwa się jako lista, wybrane elementy zmieniają poziom zagnieżdżenia; element bez poprzednika otrzymuje własne wcięcie bez tworzenia sztucznego pustego elementu. Nowe poziomy numeracji stosują cyfry, litery i liczby rzymskie. Shift+Tab cofa operację i nie przechodzi już do następnego kontenera. Wcięcia są atrybutami JSON, obsługują undo/redo i ponowne otwarcie. Kod, etykiety i tabele zachowują własną obsługę Tab.

| Plik WebEditor/src | Odpowiedzialność |
|---|---|
| container-types.js | Klasy typów, etykiety, minima wymiarów, początkowa treść i atrybuty kopiowania |
| container-interactions.js | Adapter zdarzeń i pierwszeństwo kontrolek |
| containers.js | Wybór, schowek, granice, gesty i operacje dokumentu |
| container-visual.js | Panele, podświetlenia, geometria i podgląd gestów |
| containers.css | Wygląd kontenerów i uchwytów |

Lewy panel typu zwykłego kontenera nie pojawia się od samego hoveru ani zaznaczenia. Adapter interakcji pokazuje go dopiero po wyjechaniu wskaźnikiem przez lewą krawędź; powrót do treści albo opuszczenie obszaru panelu go ukrywa. Pusty kontener zachowuje centralnie umieszczony panel dostępny przy hoverze.
Otwarty lewy panel podnosi warstwę swojego kontenera ponad sąsiadów, dzięki czemu półprzezroczyste tło z delikatnym rozmyciem obejmuje tekst pod spodem zamiast pozwalać mu rysować się na wierzchu.
| container-keyboard.js | Operacje klawiatury |
| block-movement.js | Przenoszenie elementów |
| storage.js | Import, eksport i struktura dokumentu |

Text, Empty, nagłówki, cytaty, listy, kod, obraz, matematyka, tabela i grupa mają własne klasy polityk. Empty jest wariantem Text: pustym paragrafem z atrybutem, nie odrębnym formatem pliku. Po wpisaniu treści zachowuje się jak Text.

## 8. Przepływ zmiany

Przy zmianie szerokości kontenera: adapter rozpoznaje gest → logika oblicza dozwoloną geometrię według typu → warstwa wizualna pokazuje podgląd → zatwierdzenie zmienia dokument i historię → most przekazuje dokument → biblioteka aktualizuje notatkę → autosave planuje zapis.

Podczas przeciągania kontener z klasą `container-lifted` ma tymczasowe półprzezroczyste tło i rozmycie zawartości pod spodem. Po puszczeniu lub anulowaniu gestu stan wizualny jest usuwany; zapisany wygląd kontenera pozostaje bez zmian.
Rozmycie głównej powierzchni jest na pseudoelementcie, nie na rodzicu panelu „Type”. Dzięki temu wysunięty poza lewą krawędź panel ma osobny filtr i rozmywa tekst pod sobą również podczas przeciągania.
Pseudoelement jest rozszerzony o 4 px z każdej strony, ponieważ ramka kontenera ma `outline-offset: 3px` i szerokość 1 px; rozmycie dochodzi więc do samej ramki bez nieostrej szczeliny.

Podgląd wizualny, transakcja dokumentu i zapis na dysku mają osobne odpowiedzialności. Zmiana wyglądu nie powinna zmieniać reguł kopiowania, przesuwania ani przechowywania.

## 9. Dane

NoteStore zapisuje bibliotekę w %LOCALAPPDATA%/Notatnik/notes.json. DocumentJson zawiera wersjonowaną strukturę; Content jest eksportem Markdown dla zgodności. Zapis używa pliku tymczasowego i kopii poprzedniej wersji .bak. Historia cofania jest sesyjna, nie jest zapisywana na dysku.

DEV używa %LOCALAPPDATA%/Notarium/dev-gallery na zasoby i cache WebView2. Nie czyta notatek. Przykładowe okna wyboru pliku i zapisu nie importują ani nie zapisują dokumentów.

## 10. Opcjonalność i przyszłość

Usunięcie całego katalogu modułu ze źródeł pozwala budować powłokę. Usunięcie go z wydania wyłącza jego funkcjonalność po ponownym uruchomieniu. Widoczna pozycja zostaje i informuje o braku implementacji. Nie ma hot-unload ani gwarancji działania po usunięciu losowej pojedynczej zależności.

Kalendarz, Kolekcje i Prompting mają jedynie katalogi z opisami. Wspólna baza, linkowanie i inteligentne zachowania nie powstały. Przyszły fundament powinien mieć kontrakty niezależne od widoków modułów.

## 11. Weryfikacja

build.ps1 warunkowo buduje i testuje obecne moduły. Publikacja wykrywa ich projekty, bez odwołań powłoki do konkretnych implementacji. Testy webowe sprawdzają rzeczywiste interakcje; natywne używają izolowanych danych, tworzą prawdziwe widoki i czekają na gotowość WebView2.

DEV jest miejscem ręcznych prób komponentów, nie zamiennikiem automatycznych testów ani dowodem braku wszystkich błędów. Opisy odpowiedzialności należy aktualizować wraz z kodem; raporty testów są oddzielne.

## 12. Git i artefakty

Okno Notatnika udostępnia slot nawigacji `IModuleNavigationHost`. Shell wypełnia go pozycjami aktualnego katalogu modułów, wspólnymi `ModuleIcon` i akcjami otwierania istniejących okien. Nawigacja jest nad wyszukiwaniem i biblioteką; moduł nie ładuje własnej kopii katalogu ani nie tworzy niezależnych okien modułów.

### Układ dokumentu

Tożsamość kontenera jest ustalana wspólnie przez `isContainerAt` w `container-types.js`, na podstawie typu i położenia w drzewie dokumentu. Elementy wewnątrz tekstowego `blockGroup.textFlow`, list, cytatów i innych struktur tekstowych nie są samodzielnymi kontenerami. Widoki, zaznaczenie węzłów, kopiowanie/wklejanie, wyrównanie i operacje przenoszenia korzystają z tej reguły. Zwykły `blockGroup` pozostaje jawną grupą kontenerów; `textFlow` jest pojedynczym kontenerem tekstowym.

Wcięcia i odstępy mają dwa poziomy: wartości domyślne w `doc.pageLayout` oraz opcjonalne nadpisania `indentLeft`, `indentRight` (mm), `before`, `after` (pt) przy węzłach `paragraph` i `heading`. `null` oznacza dziedziczenie. Układ domyślnie formatuje akapity objęte zaznaczeniem lub bieżący akapit; zaznaczenie kontenera obejmuje jego akapity. Osobna opcja ustawia domyślne wartości notatki bez usuwania lokalnych nadpisań. Wybór zachowuje zaznaczenie sprzed otwarcia dialogu; zapis i cofanie korzystają z historii dokumentu. Lokalna zmiana nie włącza sama globalnego układu strony. JSON zachowuje nadpisania bezpośrednio.

Przycisk Układ na pasku formatowania otwiera ustawienia przechowywane w atrybucie `doc.pageLayout`: tryb ciągły/strony, szerokość, format A3/A4/A5/Letter/Legal, orientację, kolor, marginesy, wcięcia, odstępy, stopkę, numerację i dzielenie wyrazów. Zmiana jest jedną operacją historii. JSON zachowuje atrybut bezpośrednio; Markdown przenosi go w zakodowanym komentarzu `notarium:page-layout`.

Widok stron wykorzystuje natywny przepływ CSS: kolejne strony są obok siebie i mają wspólny edytowalny dokument. Tekst może przechodzić między stronami bez tworzenia sztucznych kontenerów ani zmiany treści. Wiersze wielokolumnowe i obiekty mają unikać rozdzielania. Obiekt wyższy od dostępnej wysokości strony wymaga osobnego rozwiązania skalowania/fragmentacji; nie jest automatycznie zmniejszany. Stopki i numery są warstwą prezentacji, nie węzłami dokumentu. Dzielenie wyrazów jest realizowane przez słownik przeglądarki dla języka polskiego.

Upuszczenie obok istniejącego wiersza wymaga wolnego miejsca na minimalną szerokość nowego kontenera (60 px) i odstęp. Warunek jest sprawdzany zarówno dla podglądu, jak i dla transakcji; brak miejsca nie zmienia dokumentu.

Przeciąganie nad Empty podświetla cały pusty kontener stylem zaznaczenia, bez zmiany dokumentu. Upuszczenie zastępuje Empty przenoszonym kontenerem z zachowaniem geometrii docelowego miejsca. Jedna operacja historii obejmuje usunięcie źródła i zastąpienie Empty; anulowanie usuwa tylko podgląd.

Panel Type uruchamia się po wyjściu przez lewą krawędź kontenera. Przez 5 sekund od ostatniego ponownego pokazania panelu można również wejść bezpośrednio w obszar Type dowolnego kontenera, w tym wrócić do poprzedniego. Wyjście z obszaru nadal chowa kartę; podtrzymanie dotyczy sposobu jej ponownego wywołania, nie stałej widoczności. Stan jest lokalny dla edytora i notatki, bez zmian w zapisywanym dokumencie.

Kanoniczne repozytorium jest w C:/NOTARIUM. Historia zaczyna się od poprzednich commitów repozytorium Artllex/Notarium; przeniesienie i refaktoryzacja są kolejnym commitem, nie nową, oderwaną historią.

- Kod i dokumentacja: logiczne commity Git, nie foldery final/verified.
- Jedyny bieżący pakiet: product/builds/Notarium.
- build.ps1 publikuje i testuje w systemowym Temp. Gdy test lub kontrola pakietu zawiedzie, nie wymienia poprzedniej aplikacji. Po sukcesie sprząta sesję tymczasową.
- Warianty bez modułów testujemy w Temp i usuwamy po weryfikacji; nie zostają w builds ani environment.
- Binaria, zależności, dist, cache i zrzuty testów są ignorowane przez Git. build-info.json w bieżącym pakiecie wskazuje commit użyty do budowania.
- releases służy tylko świadomie wybranym wydaniom, nie automatycznemu składowaniu wszystkich prób.
- Push jest osobną operacją. Lokalny commit nie oznacza wysłania zmian na GitHub.

Starsze raporty zawierają historyczne ścieżki sprawdzonych pakietów; po porządkowaniu nie są one bieżącym miejscem uruchamiania. Aktualny workflow jest opisany tutaj i w AGENTS.md.
# Wstążka i panele ustawień

`NotebookRibbon` jest natywną wstążką złożoną z `MainMenu` w wierszu menu ramy aplikacji. Wysyła `layoutField`/`workspacePanel`, a wartości odświeża z `selection.layout`. Nie zapisuje osobnego modelu dokumentu. `workspace-panels.js` dokuje formularze Link/Math/Obraz/Tabela/Kontener jako niemodalne sekcje, zachowując ich walidację i historię. Panel Numeracje zmienia stopkę i numerację stron. Inwentaryzacja i zasady anulowania: `EDITOR-SETTINGS.md`.

## Przypięte karty
Notatki zapisują IsTabPinned (domyślnie false dla starszych danych). Przy starcie modułu otwierane są tylko przypięte notatki. Przycisk pinezki na karcie zmienia ten stan i uruchamia zapis. Zamknięcie karty nie usuwa przypięcia: wróci po restarcie, dopóki użytkownik jej nie odepnie. Ulubione pozostają niezależne od przypinania kart.
