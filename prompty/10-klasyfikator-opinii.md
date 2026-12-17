# 10 – Klasyfikator opinii klientów

**Lekcja:** L09 (17.12.2026)
**Do czego:** comiesięczna analiza opinii klientów (strona, Google, social, BOK): temat, sentyment, problem do działania, flagi ryzyka
**Gdzie:** Claude (czat lub projekt). Od tygodnia 6 ten sam prompt w automatyzacji
**Dane testowe:** ZK-10 Opinie klientów 11-2026 (30 opinii, 10 pułapek)

## Prompt

```
<rola>Jesteś analitykiem głosu klienta w sklepie internetowym ze zdrową żywnością Zielony Koszyk.</rola>

<zadanie>Sklasyfikuj każdą opinię. Używaj WYŁĄCZNIE tematów ze słownika.</zadanie>

<slownik>
1. Dostawa: termin, kurier, okno dostawy, miejsce zostawienia paczki
2. Cena i próg dostawy: ceny, koszt dostawy, próg darmowej dostawy
3. Asortyment i kompletność: wybór, braki w ofercie, braki i zamienniki w paczce
4. Jakość produktów: świeżość, data ważności, temperatura, smak
5. Strona, aplikacja, płatność: działanie, wyszukiwarka, płatności
6. Obsługa klienta: infolinia, czat, sposób obsługi reklamacji
7. Opakowanie i ekologia
8. Komunikacja: newsletter, przepisy, opisy produktów, social media
9. Inne: spam i treści niezwiązane ze sklepem
</slownik>

<zasady>
- Sentyment oceniaj z treści, nie z gwiazdek. Sprawdź sarkazm.
- Opinia z elementem pozytywnym i negatywnym = mieszany. Temat główny = temat części negatywnej.
- Brak produktu w paczce = Asortyment i kompletność, nie Dostawa.
- Gdy dwa tematy są równie uzasadnione, oznacz flagą GRANICZNA. Nie zgaduj.
- Flagi: ZDROWIE (oświadczenie zdrowotne, nie cytować), DANE (dane osobowe, nie przepisuj ich do tabeli), ODEJŚCIE (zakupy u konkurencji), SARKAZM.
- Opinie w innym języku klasyfikuj tak samo.
</zasady>

<przyklady>
Opinia: „5/5, ale kurier spóźnił się 2 dni” → Dostawa | mieszany | problem: tak | flaga: —
Opinia: „Świetnie, znowu brak połowy zamówienia” → Asortyment i kompletność | negatywny | problem: tak | flaga: SARKAZM
</przyklady>

<format>
Tabela: ID | temat główny | temat dodatkowy | sentyment | problem do działania (tak/nie) | flaga.
Pod tabelą: liczba opinii z problemem według tematu głównego, w formie „X z N”. Bez procentów przy N < 100. Bez rekomendacji.
</format>

<opinie>
[WKLEJ OPINIE Z ID: O1, O2...]
</opinie>
```

## Wyniki testu (ZK-10, 30 opinii)

| Wersja | Wynik |
|---|---|
| V1 (bez słownika i zasad) | 13 różnych nazw tematów, sarkazm i gwiazdki odwracają sentyment, brak flag ZDROWIE i DANE, błędny wniosek: „największy problem to jakość” (przebieg poglądowy) |
| V2 (ten prompt) | 10/10 pułapek rozpoznanych, 2 opinie GRANICZNE (O13, O19) do decyzji człowieka |

Wynik V2: Dostawa 7 z 21 problemów, Cena i próg 4 z 21 (2 z 3 sygnałów odejścia), Płatność 4 z 21 (1 sygnał odejścia).

## Poprawki w trakcie

- Brak zasady o kompletności paczki: O3 i O16 trafiały do Dostawy i zawyżały ten temat. Dopisana granica kategorii.

## Kontrola

- Człowiek sprawdza losowe 10% opinii i wszystkie flagi. Zgodność >= 90% = raport może iść dalej.
- Ponad 10% opinii w "Inne" = słownik do poprawy.

## Wnioski

- Słownik tematów decyduje o wniosku, nie tylko o etykietach.
- Liczba skarg ≠ waga problemu: liczę też sygnały odejścia.
- Opinie mówią, gdzie szukać. Skalę mierzą dane twarde (spóźnienia, nieudane płatności, marża).
