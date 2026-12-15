# 09 – Research rynku z weryfikacją źródeł

**Lekcja:** L08 (15.12.2026)
**Do czego:** research danych rynkowych z internetu (wartość rynku, dynamika, udziały) do materiałów dla zarządu
**Gdzie:** Claude z włączonym wyszukiwaniem w internecie

## Prompt

```
<rola>Jesteś analitykiem rynku dla Head of Marketing sklepu internetowego ze zdrową żywnością w Polsce.</rola>
<zadanie>Znajdź w internecie: [TEMAT, np. wartość i dynamikę rynku żywności ekologicznej w Polsce]. Dane z lat [ZAKRES LAT].</zadanie>
<zasady>
1. Każda liczba: wartość, rok, którego dotyczy, źródło pierwotne (kto zmierzył), gdzie ją znalazłeś, data publikacji, link.
2. Jeśli nie dotarłeś do źródła pierwotnego, oznacz: WTÓRNE.
3. Licz niezależne źródła, nie artykuły. Kilka artykułów cytujących ten sam raport to jedno źródło.
4. Jeśli źródła podają różne wartości dla tego samego zjawiska, nie wybieraj i nie uśredniaj. Pokaż obie i oznacz [SPRZECZNE]. Sprawdź, czy różnicę wyjaśnia definicja albo rok.
5. Prognoza to nie fakt. Oznacz PROGNOZA i rok, w którym ją sformułowano.
6. Jeśli czegoś nie znalazłeś, napisz BRAK. Nie szacuj.
7. Na koniec sprawdź każde zdanie podsumowania: wskaż zdanie w źródle, które je potwierdza. Jeśli go nie ma, usuń zdanie.
</zasady>
<format>Tabela: Liczba | Rok danych | Źródło pierwotne | Gdzie znalezione (data) | Definicja | Status | Uwagi</format>
```

## Wynik testu (rynek bio i e-grocery w Polsce, 12.2026)

| Wersja | Wynik |
|---|---|
| V1: prompt bez zasad | 4 błędy: echo jednego portalu jako pewnik, brak roku danych, inna definicja rynku (2× różnica), prognoza jako fakt |
| V2: prompt z zasadami | Wszystkie 4 wyłapane: statusy WTÓRNE, [SPRZECZNE], PROGNOZA; definicje rozdzielone |

## Wnioski
- Największe ryzyko to nie zmyślona liczba, tylko prawdziwa liczba z innego roku albo innej definicji.
- Zasada 3 (licz źródła, nie artykuły) wyłapała echo jednego portalu.
- Poziom weryfikacji dobieram do wagi decyzji.
- Pełna tabela: ZK-09 Research rynku – tabela weryfikacji 12-2026.docx
