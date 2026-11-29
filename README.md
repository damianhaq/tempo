# TEMPO

Lekka aplikacja webowa (PWA) w czystym HTML, CSS i JavaScript do mierzenia tempa pracy powtarzalnej z ustawianym progiem docelowym i podglądem bilansu czasu na żywo. Zaprojektowana z myślą o obsłudze jedną ręką na telefonie, działaniu w trybie offline oraz odporności na blokowanie ekranu.

**Podgląd (GitHub Pages):** `https://damianhaq.github.io/tempo/`  
**Aktualna wersja:** `1.6`

## Funkcje

- **Trzy tryby pracy (`Cel | Slow Flow | Etapy`):** szybkie przełączanie między pracą z progiem docelowym, spokojnym trybem bez presji i trybem podziału cyklu na etapy.
- **Zsynchronizowany próg docelowy:** ustawianie celu jako czasu na jedną pozycję (np. `06:00`) albo liczby pozycji na godzinę (np. `10,0/h`) — oba parametry przeliczają się automatycznie.
- **Bilans na żywo (+/-):** bieżąca informacja o zapasie lub stracie czasu względem zadanego progu oraz pasek postępu dla aktualnej pozycji.
- **Tryb Slow Flow:** spokojny tryb pracy bez progu docelowego, bez oceniania kolorami (zielony/czerwony), z licznikiem `MM:SS` bez setnych sekundy oraz uproszczoną siatką statystyk (`Pozycje`, `Czas łączny`) — z pełnym zapisem wszystkich danych i statystyk w historii oraz eksporcie.
- **Tryb etapowy (Etapy):** podział pojedynczego cyklu na 2–8 konfigurowalnych etapów z banerem aktualnego etapu i ścieżką postępu, jednoczesnym podglądem czasu bieżącego etapu oraz całego cyklu, wykresem warstwowym SVG, analizą wąskich gardeł, rozrzutu i wyliczeniem „idealnego cyklu”.
- **Przycisk pod kciuk z zabezpieczeniem:** duży obszar kliknięcia, krótka wibracja i opcjonalna blokada 1,5 s chroniąca przed przypadkowym podwójnym tapnięciem.
- **Szybka korekta pomiarów:** usuwanie pojedynczych błędnych wpisów z listy oraz cofanie ostatniej pozycji z przywróceniem jej czasu do bieżącego okrążenia.
- **Statystyki, tagi i wykres:** średnia, mediana, tempo na godzinę, najkrótszy i najdłuższy czas, szybkie oznaczanie bieżącego cyklu hashtagami (np. `#odłożyłem palety`, `#pomyliłem lokalizację`) widocznymi na liście, wykresach oraz w eksporcie, a także interaktywny wykres słupkowy SVG zarówno w bieżącej sesji, jak i w historii.
- **Odporność na minimalizację i blokadę ekranu:** czas wyliczany jest na podstawie znaczników zegara systemowego (`Date.now()`), dzięki czemu odliczanie nie gubi sekund w tle ani po wygaszeniu ekranu.
- **Zapis w przeglądarce i eksport:** pełna trwałość aktywnej sesji, ustawień oraz historii w `localStorage`, grupowanie i rozwijane szczegóły sesji w historii, kopiowanie listy w formacie tekstowym, eksport sesji (bieżącej i archiwalnej) do CSV oraz kopia zapasowa historii (eksport/import JSON).
- **Tryb offline (PWA):** instalacja na ekranie głównym telefonu i uruchamianie bez dostępu do sieci dzięki Service Workerowi.

## Struktura projektu

```text
.
├── index.html             # Główny plik aplikacji (HTML, CSS i JS w jednym pliku)
├── manifest.json          # Konfiguracja PWA (ikony, kolory, tryb pełnoekranowy)
├── sw.js                  # Service Worker obsługujący pamięć podręczną i tryb offline
├── icon.svg               # Minimalistyczna ikona wektorowa aplikacji
├── icon-192.png           # Ikona PWA (192x192)
├── icon-512.png           # Ikona PWA (512x512)
├── icon-maskable-512.png  # Ikona maskowalna PWA (512x512)
├── apple-touch-icon.png   # Ikona dla ekranu głównego iOS (180x180)
└── README.md              # Dokumentacja projektu
```

## Historia zmian

### v1.6 (29.11.2026)
- **Oznaczanie błędnych granic między etapami (live i wstecznie):** w trakcie trwania cyklu etapowego (od 2. etapu wzwyż) w dolnym rzędzie sterowania dostępny jest przycisk `Błędna granica` umożliwiający złączenie bieżącego etapu z poprzednim, a na rozwiniętym pomiarze na liście można jednym kliknięciem (`↔` / `+`) oznaczać lub cofać dowolną granicę między sąsiednimi etapami. Usunięto zbędny w trybie `Etapy` przycisk `Cofnij etap`, pozostawiając czytelny trzyprzyciskowy układ sterowania (`Pauza`, `Błędna granica`, `Zakończ`).
- **Wykluczenie zepsutych odcinków ze statystyk przy zachowaniu całości cyklu:** całkowity czas pozycji, bilans sesji i pozostałe poprawne etapy z danego cyklu liczą się normalnie, natomiast etapy sąsiadujące z błędną granicą są pomijane w statystykach `Analiza etapów` (średnia, min/max, rozrzut, trend i udział procentowy; gdy wszystkie pomiary danego etapu są wykluczone, etap nadal figuruje jako `wykluczony`, a udziały pozostałych etapów liczą się rzetelnie względem średniego czasu cyklu zamiast zawyżać się do 100%). Na wykresach SVG (bieżącym i w historii) zachowują swoje oryginalne kolory z ukośnym paskowaniem, równym podziałem po połowie (50/50 niezależnie od przekłamanego czasu) oraz pomarańczową przerywaną linią pośrodku na zepsutej granicy.
- **Bezpieczniejsze rozwijanie kart historii:** przeniesienie rozwijania szczegółów na osobny wyraźny przycisk `Szczegóły i wykres` pod kafelkami statystyk i zwiększenie odstępu od przycisku usuwania sesji `x`, aby wykluczyć przypadkowe kliknięcia.
- **Przejrzysty układ historii bez zlewania sesji:** płaskie nagłówki okresów (`Ten tydzień`, `Poprzedni tydzień`, miesiące) z większymi odstępami, linia czasu po lewej dla wielu sesji z jednego dnia oraz wyraźne osobne karty z mocniejszym obramowaniem dla każdej sesji (z niebieskim wyróżnieniem aktualnie rozwiniętej karty).
- **Czystszy przycisk główny i kompaktowy baner w trybie `Etapy`:** usunięcie powtarzającej się nazwy i numeru etapu z głównego przycisku (pełną informację prezentuje zwarty, dwuliniowy baner etapu u góry karty bez marnowania miejsca w pionie), dzięki czemu główny przycisk pod kciuk znajduje się wyżej i skupia na zegarze etapu oraz czasie cyklu.
- **Ukrycie zbędnych wskaźników (`Mediana` i `Idealny cykl`) z interfejsu:** usunięcie wyświetlania `Mediany` oraz `Idealnego cyklu` ze statystyk sesji, nagłówków `Analizy etapów` i szczegółów historii — zastąpiono je bezpośrednio liczbą `Cykle etapowe` oraz wskaźnikiem `Bez najgorszego`.
- **Przeniesienie wykresu wyżej, kompaktowy pasek tagów pod sterowaniem, kluczowe 3 kafelki i jedna zwarta kafelka na resztę statystyk:** pasek `Tagi cyklu` przeniesiono bezpośrednio pod rząd sterowania (`Pauza / Błędna granica / Zakończ`) w postaci jednego, przewijanego poziomo wiersza z przyciskiem `+ Tag`, dzięki czemu oznaczanie cyklu jest zawsze pod kciukiem bez przewijania. Wykres słupkowy SVG znajduje się tuż poniżej, a wszystkie słupki (jednotapowe i etapowe) używają jednolitego wykończenia z zaokrągloną górną krawędzią i równymi, prostymi przejściami między etapami. Bezpośrednio pod wykresem znajdują się trzy główne kafelki (`Pozycje`, `Średnia`, `Tempo`), pod nimi jedna mniejsza, zbiorcza kafelka łącząca pozostałe dane (`Czas łączny`, `Najlepszy czas`, `Najgorszy czas`, `Ost. 5 cykli`, `W progu`, `Bez najgorszego`), a w karcie `Analiza etapów` tabela średnich i przedziałów etapów wyświetla się na górze, nad zwartym, jednowierszowym paskiem podsumowania (`Najdłuższy`, `Najw. rozrzut`, `Wykluczone`).
- **Optymalizacja baterii, odświeżanie 1 Hz i format bez setnych sekundy:** usunięto zbędne wyświetlanie setnych/milisekund z zegara, statystyk, list, raportów oraz CSV (zachowując pełną precyzję milisekundową w obliczeniach wewnętrznych). Zastąpiono pętlę `requestAnimationFrame` (60–120 Hz) lekkim odświeżaniem `1 Hz` zsynchronizowanym dokładnie ze zmianą pełnej sekundy, dodano pamięć podręczną zmian DOM (`liveUiCache`) eliminującą zbędne przebudowy klas przycisku w każdej klatce, przeniesiono pasek blokady na sprzętową animację CSS (`transform`) oraz dodano pełne zatrzymywanie pętli przy ukryciu karty/ekranu (`visibilitychange`).
- **Jeden duży pasek postępu z wtopionym trendem z ostatnich 5 cykli:** uproszczono pasek pod bilansem z powrotem do jednego, czytelnego toru (`10 px`) — na żywo rośnie w nim bieżący cykl (z kolorowymi odcinkami ukończonych etapów w trybie `Etapy`), a w tle dyskretnie widać strefę i znacznik trendu `Ost. 5 cykli` wraz z dopiskiem `· ost. 5: MM:SS`.

### v1.5 (29.11.2026)
- **Tagowanie bieżącego cyklu (`#powody`):** szybki pasek tagów pod przyciskami sterującymi umożliwiający oznaczanie trwającego cyklu jednym tapnięciem (np. `#odłożyłem palety`, `#pomyliłem lokalizację`) oraz dodawanie własnych hashtagów (`+ Własny`) z automatycznym zapisem jako szybkie presety (zarządzanie zapisanymi tagami w ustawieniach).
- **Widoczność tagów w całej aplikacji:** wybrane hashtagi zapisują się przy zaliczonej pozycji (wraz z obsługą cofania ostatniej pozycji), są wyświetlane na liście pomiarów, oznaczane bursztynową kropką nad słupkami wykresu SVG (z podglądem po kliknięciu słupka) oraz dołączane do raportu tekstowego, pliku CSV i kopii zapasowej JSON.
- **Wykres słupkowy w szczegółach historii:** zastąpienie długiego spisu pojedynczych pomiarów w rozwiniętej karcie historii interaktywnym wykresem słupkowym SVG (współdzielonym z wykresem sesji bieżącej) wraz z filtrowaniem etapów w legendzie oraz podglądem czasu, bilansu i hashtagów po kliknięciu wybranego słupka.

### v1.4 (27.11.2026)
- **Rozwijane karty w historii sesji:** po kliknięciu karty lub przycisku szczegółów wyświetlane są dodatkowe statystyki (`Mediana`, `Najlepszy`, `Czas łączny`/`Najgorszy`, `Próg`/`Rozrzut`), pełna tabela analizy etapów dla sesji etapowych, lista wszystkich zapisanych pomiarów z tamtej sesji (wraz z chipami etapów) oraz przycisk **Eksport CSV** dla danej sesji archiwalnej.
- **Inteligentne grupowanie historii:** automatyczny podział sesji na okresy (`Ten tydzień`, `Poprzedni tydzień`, kolejne miesiące) z podsumowaniem łącznej liczby sesji, pozycji i czasu pracy, oraz grupowanie sesji z tego samego dnia wyłącznie wtedy, gdy w danym dniu zapisano co najmniej 2 sesje (pojedyncza sesja w dniu wyświetla się bezpośrednio bez dodatkowej ramki).
- **Kopia zapasowa historii (Eksport / Import JSON):** możliwość pobrania całej historii do pliku `.json` oraz wczytania kopii z pliku z wyborem scalenia nowych sesji bez duplikatów lub zastąpienia obecnej historii.

### v1.3 (27.11.2026)
- **Widok trybu `Etapy` (Wariant A):** neutralny ciemny przycisk z górnym paskiem koloru etapu (bez kolidującej kolorowej ramki), wyraźna nazwa aktualnego etapu, usunięcie zbędnej dolnej linijki akcji podczas pracy oraz baner aktualnego etapu ze stabilną ścieżką kroków (bez zawijania linii po ukończeniu etapu).
- **Uproszczony tryb `Slow Flow`:** ukrycie kafelków `Średnia`, `Mediana`, `Tempo` i `Najlepszy czas` w widoku bieżącej sesji (przy zachowaniu pełnych statystyk w Historii).
- **Poprawki działania i stabilności:** zachowanie legendy i filtra wykresu po zmianie rozmiaru okna (`resize`), blokada przestawiania i usuwania etapów w trakcie aktywnego cyklu, bezpieczne cofanie na granicy cyklu (`Cofnij etap`), poprawne rysowanie etapu `0 ms` w filtrze wykresu, synchronizacja pól przy zamknięciu ustawień klawiszem `Escape` oraz izolacja widoku `Slow Flow` w sesjach mieszanych.

### v1.2 (25.11.2026)
- **Tryb etapowy (`Etapy`):** podział cyklu na 2–8 nazwanych etapów, przełącznik 3 trybów (`Cel | Slow Flow | Etapy`), dwa czasy na głównym przycisku (czas etapu + czas bieżącego cyklu) oraz cofanie po pojedynczych etapach.
- **Rozszerzona analiza:** pasek trendów (`Ost. 5 cykli`, `W progu`, `Idealny cykl` / `Bez najgorszego`), wykres warstwowy SVG z filtrowaniem pojedynczego etapu, tabela `Analiza etapów` (średnia, mediana, min–max, udział %, trend) oraz rozwijane wiersze na liście pomiarów i kolumny etapów w CSV.

### v1.1 (25.11.2026)
- **Tryb `Slow Flow`:** praca bez progu docelowego i bez czerwono-zielonego oceniania, z licznikiem `MM:SS` bez setnych sekundy.
- **Poprawki PWA, wykresu i walidacji:** wygenerowane ikony PNG (`192x192`, `512x512`, `maskable`, `apple-touch-icon`), poprawki Service Workera, responsywny `viewBox` wykresu SVG, walidacja `localStorage`, obsługa przecinka w polu wydajności oraz poprawiony eksport CSV i kopiowanie do schowka.

### v1.0 (22.11.2026)
- Pierwsze wydanie aplikacji **TEMPO**: stoper oparty o `Date.now()`, zsynchronizowany próg docelowy (`MM:SS` / `szt./h`), bilans na żywo `+/-`, blokada podwójnego kliknięcia, podstawowe statystyki, wykres SVG, historia w `localStorage`, eksport CSV oraz wsparcie offline PWA.
