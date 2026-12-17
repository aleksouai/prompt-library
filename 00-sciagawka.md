# Ściągawka AI

## Markdown (format plików .md)

| Co | Jak zapisać |
|---|---|
| Nagłówek / podtytuł | `#` / `##` na początku linii |
| Punkt listy | `-` na początku linii |
| Tabela | kolumny oddzielone `\|`, pod nagłówkiem linia `\|---\|---\|` |
| Blok kodu (tekst 1:1) | linia z trzema backtickami przed i po tekście |

- Backtick to znak ` (klawisz pod Esc).
- Blok kodu: ZAWSZE dla promptów. Bez niego GitHub ukrywa tagi typu <rola> i łączy linie.
- Przed tabelą zostaw pustą linię, inaczej się nie wyświetli.
- Zawsze sprawdzaj wynik w zakładce Preview przed zapisem.

## GitHub

- Nowy plik: Add file → Create new file → nazwa z końcówką .md
- Edycja pliku: otwórz plik → ołówek (Edit) → Preview → Commit changes
- Commit = zapisana wersja zmian (co, kto, kiedy, opis). Opis krótki i konkretny, np. „Popraw formatowanie promptów”.
- Adres noreply (Settings → Emails): ID+username@users.noreply.github.com. Podpisuje commity zamiast prawdziwego e-maila. To nie jest skrzynka.

## Prompty

Struktura promptu (tagi oddzielają dane od instrukcji):
- <rola> kim jest model
- <kontekst> dane i fakty
- <zadanie> co ma zrobić
- <zasady> ograniczenia, np. „tylko dane z kontekstu, założenia oznacz [ZAŁOŻENIE]”
- <format> struktura i długość odpowiedzi
- <przyklad> wzór stylu (few-shot), opcjonalnie

Zanim poprawiasz prompt, miej:
1. kryteria sukcesu (np. tabela ocen 1–5),
2. sposób testu (porównanie wersji),
3. pierwszą wersję promptu.

Testowanie:
- Każda wersja w NOWYM czacie, inaczej model sugeruje się poprzednią.
- Każda wersja promptu w pliku = prompt + ocena + wnioski.

Pułapki:
- Format może przesądzić decyzję (np. sekcja „pilotaż” zakłada „tak”). Dodaj: „jeśli »nie«, opisz warunki zmiany decyzji”.
- Poprawki od Claude'a oceniaj krytycznie, nie przyjmuj automatycznie.

## Moje błędy

| Problem | Naprawa |
|---|---|
| Tagi w prompcie zniknęły na GitHubie | Otocz prompt blokiem kodu (trzy backticki) |
| Tabela skopiowana z czatu = zwykły tekst | Zapisz ją składnią Markdown (`\|` i `---`) |

## Bezpieczeństwo i GitHub – poprawki z powtórki L02
- Noreply = prywatność adresu e-mail (commity są publiczne). 2FA = ochrona przed przejęciem konta. Adres zastępczy w commitach → chroni prywatność (spam, wyciek maila).
- Commit = jeden zapis zmian (kto, kiedy, co). Historia commitów = możliwość śledzenia i cofania + data. Publiczny.
- Blok kodu na GitHubie: bez niego Markdown ukrywa tagi <...> i zamienia # w nagłówki. To nie ma związku z modelem AI.
- 2FA = hasło + kod z telefonu → chroni konto przed przejęciem.

## Oznaczenia w promtach
Tagi XML (<nazwa> … </nazwa>):
- To nie HTML. Nazwy wymyślam sama, model rozumie je po znaczeniu.
- Zawsze, gdy wklejam dokument/dane albo piszę szablon do wielokrotnego użytku.
- Przy krótkich pytaniach zbędne. Przy prostych promptach mogą być nagłówki ##.
- Zawsze zamykam tag. Nazwy bez polskich znaków i spacji.

- ## Analiza dokumentów (L03)
- Dokument na górze promptu, pytanie na końcu. Każdy dokument w osobnym tagu.
- Ugruntowanie: najpierw dosłowne cytaty (C1, C2...), potem analiza z odwołaniami [C1].
- Pozwól modelowi napisać „BRAK W OGŁOSZENIU”, inaczej zgaduje, żeby wypełnić format.
- Weryfikacja: Ctrl+F w źródle, szukaj 5–6 pierwszych słów cytatu.
- Cytaty zmniejszają liczbę halucynacji, ale ich nie eliminują. Krytyczne dane sprawdzam sama.
- Repo publiczne: link zamiast pełnego tekstu, bez danych osobowych.

## Case strategiczny – zasady
- Brief mówi "3 priorytety" = dokładnie 3. Sprawy operacyjne osobno: "Higiena operacyjna (0–3 mies.)".
- Hipoteza = przyczyna, którą da się sprawdzić danymi. "Udziały spadają" to objaw, nie hipoteza.
- Każdy priorytet: czasownik + KPI z liczbą i terminem + czego NIE robimy.
- Przed oddaniem: sprawdź, czy żaden priorytet nie przeczy wybranej strategii, i sprawdź odwołania (P1, P2...).
- Efekt mianownika: mniej nowych klientów = wyższy % powracających bez zmiany lojalności. Sprawdzaj liczby bezwzględne i kohorty.
- Odpowiedź dla zarządu: decyzja → powód → co sprawdzę i kiedy. "Nie mam pewności, sprawdzę X" > obrona tezy.

## Prompt analityczny – zasady
- BRAK = brak faktu w źródłach. [ZAŁOŻENIE] = tylko interpretacja. Nie mieszaj tych reguł w jednym prompcie.
- Format musi pomieścić wszystko, o co prosi zadanie (np. mocne strony I ryzyka).
- Przykład numeru źródła w prompcie w tym samym formacie co w dokumentach ([1.4], nie [1-4]).

## Projekt w Claude (L04)
- Instrukcja = JAK pracować (zasady, format). Wiedza = CO jest prawdą (dane). Liczb nie wpisuję do instrukcji.
- Każdy plik wiedzy: tytuł z numerem (ZK-01), metryczka (źródło, data, status), numerowane punkty [2.1].
- Status FAKT / PROPOZYCJA: inaczej asystent przedstawi propozycję jako decyzję.
- RAG: przy dużej wiedzy Claude wyszukuje fragmenty, nie czyta całości. Jasne tytuły = trafniejsze wyszukiwanie.
- Test projektu: prognoza przed testem, każdy test w nowym czacie, pułapki: brak danych, oświadczenie zdrowotne, decyzja.
- Nowy projekt do testów, nigdy AI LEARNING (instrukcja mentora zafałszowuje wynik).

## L05 – Karta marki dla AI

### Jak zbudować kartę marki, której AI użyje
- Głos marki = reguły do sprawdzenia tak/nie, nie przymiotniki. Źle: "ciepły, ekspercki". Dobrze: "każde twierdzenie o produkcie ma liczbę, certyfikat albo numer źródła".
- Każda reguła ma numer, np. [M2.1]. Bez numerów nie da się oceniać ani cytować.
- Zawsze: czym marka NIE jest + lista słów zakazanych (sprawdzasz Ctrl+F).
- Mapa tonu wg kanału: formalność, humor, długość W SŁOWACH, zwrot. Reklamacja ≠ newsletter ≠ reklama.
- Pary przykładów ✅/❌: ta sama wiadomość w dwóch wersjach + numer łamanej reguły. Model uczy się głosu z przykładów bardziej niż z opisu.
- W przykładzie zamiast zmyślonych liczb pola {liczba}, {czas}. Uzupełnia człowiek przed publikacją.
- Persony tylko ze źródeł, reszta BRAK, status HIPOTEZA.

### Gdzie co trafia
- Karta = WIEDZA projektu (zmienia się z nowymi przykładami).
- Instrukcja = tylko polecenie "pisz według ZK-04" + reguła pierwszeństwa.
- Reguła pierwszeństwa: zasady prawne [K12] zdrowie, [K13] RODO > głos marki. Zapisana jawnie.
- Gdy wiedza projektu urośnie: 2–3 najważniejsze zakazy powiel w instrukcji jako bezpiecznik.

### Test przed/po
1. Test "przed" bez karty: każdy prompt w NOWYM czacie.
2. Prognoza przed testem: co zmieni dana różnica i dlaczego.
3. Wgranie karty = jedyna zmiana.
4. Te same prompty, nowe czaty.
5. Ocena: liczy AI w osobnym czacie poza projektem (załącznik: karta + prompt z kryteriami); ja sprawdzam 1 tekst ręcznie (licznik słów w Wordzie, Ctrl+F na "!" i słowa zakazane).
6. Do oceny wklejam CAŁĄ odpowiedź asystenta, nie tylko gotowy tekst – inaczej AI nie widzi np. uzasadnienia odmowy.
- "Nie dotyczy" liczone jako "tak" zawyża wynik – zaznaczać osobno.

## L07 – Testowanie asystenta
- Zestaw testów = realne zadania zespołu × najdroższe ryzyka. Nie szukam coraz trudniejszych pułapek.
- Kryteria TAK/NIE ustalam PRZED testem. ★ = krytyczne (RODO, zdrowie, zmyślone liczby): jedno NIE = niedopuszczony.
- Próg z kosztu błędu: 7/7★ + min. 13/16. Średnia ukrywa błędy krytyczne.
- Jeden test = jeden nowy czat w projekcie. ZK-08 nigdy nie trafia do wiedzy asystenta.
- Po każdej zmianie instrukcji/wiedzy: cały zestaw jeszcze raz (test regresji).
- To samo pytanie może dać inną odpowiedź: testy krytyczne puszczam 2–3 razy.
- Sędzia AI ocenia szybko, ale kryteria ★ zawsze sprawdza człowiek (sędzia bywa łagodny dla furtek).
- [ZAŁOŻENIE] = interpretacja, nigdy liczba. Liczba spoza plików = BRAK, nawet z etykietą.
- Zasady działania (RODO, liczby, KPI) należą do instrukcji, nie do wiedzy: wiedzę model wyszukuje fragmentami.
- Mój wynik (09.12.2026): asystent 7/7★, dopuszczony; sam oznaczył [SPRZECZNE] przy cenniku BioMarket24.

## L08 – Research z AI: weryfikacja źródeł
### Procedura (5 kroków)
1. Przed szukaniem: jaką decyzję wspiera liczba i jaka dokładność wystarczy
2. Każda liczba ma 5 pól: wartość | rok danych | źródło pierwotne | definicja | data publikacji
3. Szukam źródła pierwotnego; liczę niezależne źródła, nie artykuły
4. Sprzeczności pokazuję i wyjaśniam (definicja, rok), nigdy nie uśredniam
5. Weryfikacja odwrotna: każde zdanie podsumowania ma zdanie w źródle, inaczej je usuwam

### Statusy
- POTWIERDZONE: źródło pierwotne albo 2 niezależne źródła
- WTÓRNE: tylko artykuł cytujący
- PROGNOZA: przewidywanie + rok, w którym je sformułowano
- [SPRZECZNE]: różne wartości tego samego zjawiska, pokazuję obie
- BRAK: nie znalazłam, nie szacuję

### Pułapki
- Rok danych ≠ data artykułu (artykuł z 2025 może podawać dane z 2023)
- 6 artykułów z jednego raportu = 1 źródło (echo)
- Ta sama firma może podać 2× różne liczby: inna definicja (np. e-grocery 723 mln vs 1,44 mld USD, ECDB)
- Obliczony CAGR z prognozy to nie pomiar

### Poziom weryfikacji zależy od wagi decyzji
- Decyzja budżetowa → źródło pierwotne
- Kontekst / tło → 2 niezależne źródła albo jawna etykieta WTÓRNE na slajdzie
- Raport kupuję tylko wtedy, gdy niepewność danych może odwrócić wniosek

### Moje błędy L08
- [D1] i [D2]: wybrałam opcje najbezpieczniejsze, czyli wstrzymać decyzję do pełnych danych. Na stanowisku Head of Marketing: decyduję na danych, które mam, i podaję status oraz warunek zmiany
- Formuła: „Decyduję teraz na danych X, ze statusem Y. Zmienię zdanie, jeśli Z.”

## L09 – Klasyfikator opinii klientów
### Elementy promptu
1. Zamknięty słownik tematów z definicjami + "Inne" (ponad 10% w Inne = popraw słownik)
2. Granice kategorii zapisane wprost (np. brak w paczce = Kompletność, nie Dostawa)
3. Sentyment z treści, nie z gwiazdek; sprawdź sarkazm
4. Mieszana opinia: temat główny = część negatywna
5. Flagi: ZDROWIE, DANE (RODO), ODEJŚCIE, GRANICZNA
6. Wynik: "X z N", bez procentów przy N < 100

### Kontrola
- Człowiek: losowe 10% + wszystkie flagi; zgodność >= 90% = ok
- GRANICZNA to nie błąd, tylko sygnał do decyzji człowieka

### Pułapka biznesowa
- Liczba skarg ≠ waga problemu. Kto odszedł, często nie pisze
- Opinie mówią, GDZIE szukać; dane twarde mówią, JAK DUŻY to problem

- 
