---
layout: default
title: "Vector - podstawy - sprawdź, co już umiesz"
---

# Vector - podstawy - sprawdź, co już umiesz

W każdym zadaniu przechowuj dane w jednowymiarowym `vector`. Dane pobieraj ze standardowego wejścia, a wyniki wypisuj na standardowe wyjście. Przyjmij, że wejście spełnia ograniczenia. Używaj C++23, podstawowych typów, warunków i pętli.

Nie korzystaj z biblioteki `<algorithm>`, zbiorów, słowników, wektorów wielowymiarowych ani operacji na plikach. Nie wypisuj dodatkowych pytań ani komunikatów. Liczby w jednym wierszu wyniku oddzielaj spacjami. Dodatkowa spacja na końcu wiersza nie ma znaczenia.

## Poziom 1 - łatwe

### Zadanie 1 - Wskazane odczyty

Rejestrator zapisał pomiary. Osoba kontrolująca podaje numery miejsc, z których chce otrzymać odczyty. Może kilka razy wskazać to samo miejsce.

#### Polecenie

Wypisz wartości ze wskazanych miejsc w kolejności podanych zapytań.

#### Dane wejściowe

- Pierwszy wiersz: liczba pomiarów `n`.
- Drugi wiersz: `n` pomiarów całkowitych.
- Trzeci wiersz: liczba zapytań `q`.
- Czwarty wiersz: `q` indeksów wskazujących miejsca w danych.

#### Ograniczenia

- `1 <= n <= 1000`.
- `1 <= q <= 1000`.
- Każdy pomiar należy do zakresu od `-1000` do `1000`.
- Indeksy liczymy od `0`. Każdy należy do zakresu od `0` do `n - 1`.
- Pomiary i indeksy mogą się powtarzać.

#### Dane wyjściowe

Jeden wiersz z `q` wartościami. Każde zapytanie daje osobną wartość, także gdy powtarza wcześniejszy indeks.

#### Przykładowe wejście

```text
5
14 8 14 -3 20
4
4 1 4 0
```

<details markdown="1">
<summary>Przykładowe wyjście</summary>

```text
20 8 20 14
```

</details>

<details markdown="1">
<summary>Podpowiedź</summary>

Indeks jest numerem miejsca, a nie wartością pomiaru.

</details>

### Zadanie 2 - Sygnały kontrolek

Każdy czujnik ma własną kontrolkę. Kontrolka świeci, gdy odczyt czujnika jest nie mniejszy od wspólnego progu.

#### Polecenie

Wypisz stan kontrolki dla każdego odczytu: `1`, jeśli kontrolka świeci, albo `0`, jeśli nie świeci.

#### Dane wejściowe

- Pierwszy wiersz: liczba czujników `n` i próg `t`.
- Drugi wiersz: `n` odczytów całkowitych.

#### Ograniczenia

- `1 <= n <= 1000`.
- Próg i odczyty należą do zakresu od `-1000` do `1000`.
- Odczyty mogą się powtarzać. Każdy czujnik ma osobną kontrolkę.

#### Dane wyjściowe

Jeden wiersz z `n` stanami w kolejności czujników na wejściu. Odczyt równy progowi oznacza zapaloną kontrolkę.

#### Przykładowe wejście

```text
6 5
5 -2 8 4 5 0
```

<details markdown="1">
<summary>Przykładowe wyjście</summary>

```text
1 0 1 0 1 0
```

</details>

<details markdown="1">
<summary>Podpowiedź</summary>

Stan kontrolki dotyczy jednego odczytu, a nie łącznej liczby zapalonych kontrolek.

</details>

## Poziom 2 - średnie

### Zadanie 3 - Miejsca dla par

W sali miejsca są ponumerowane od zera. Tworzą stałe pary: `(0, 1)`, `(2, 3)`, `(4, 5)` i tak dalej. `0` oznacza miejsce wolne, a `1` zajęte. Jeśli liczba miejsc jest nieparzysta, ostatnie miejsce nie ma partnera.

#### Polecenie

Wypisz indeksy pierwszych miejsc tych par, w których oba miejsca są wolne.

#### Dane wejściowe

- Pierwszy wiersz: liczba miejsc `n`.
- Następnie `n` stanów miejsc w kolejności indeksów. Dla `n = 0` nie ma stanów do wczytania.

#### Ograniczenia

- `0 <= n <= 1000`.
- Każdy stan to `0` albo `1`.
- Pary są rozłączne i ustalone przez podaną numerację.
- Ostatnie miejsce bez partnera nie jest parą, nawet jeśli jest wolne.

#### Dane wyjściowe

Jeden wiersz z indeksami pierwszych miejsc pasujących par, od najmniejszego do największego. Każdą parę wypisz raz. Jeśli nie ma takiej pary, wypisz `BRAK`.

#### Przykładowe wejście

```text
9
0 0 1 0 0 0 0 1 0
```

<details markdown="1">
<summary>Przykładowe wyjście</summary>

```text
0 4
```

</details>

<details markdown="1">
<summary>Podpowiedź</summary>

Sprawdź, czy rozpatrywane miejsce ma partnera.

</details>

### Zadanie 4 - Dyżury dwóch grup

Dwie grupy podały listy osób do dyżuru. Pierwsza dyżuruje osoba z grupy A, potem z B, znów z A, potem z B. W każdej grupie obowiązuje kolejność zgłoszeń. Gdy zabraknie osób w jednej grupie, pozostałe osoby z drugiej zajmują kolejne miejsca.

#### Polecenie

Utwórz i wypisz wspólną listę dyżurów zgodną z opisanymi zasadami.

#### Dane wejściowe

- Najpierw dwie liczby: liczba zgłoszeń `n` z grupy A i liczba zgłoszeń `m` z grupy B.
- Następnie `n` identyfikatorów z grupy A, a po nich `m` identyfikatorów z grupy B.
- Identyfikatory mogą zajmować dowolną liczbę wierszy. Pusta grupa nie dostarcza żadnego identyfikatora.

#### Ograniczenia

- `0 <= n <= 1000` i `0 <= m <= 1000`.
- Każdy identyfikator jest liczbą całkowitą od `1` do `1000000`.
- Identyfikatory mogą się powtarzać. Każde wystąpienie oznacza osobny dyżur i musi pozostać na liście.

#### Dane wyjściowe

Jeden wiersz z identyfikatorami w kolejności dyżurów. Gdy obie grupy są puste, wypisz `PUSTY`.

#### Przykładowe wejście

```text
4 2
11 12 13 14
21 22
```

<details markdown="1">
<summary>Przykładowe wyjście</summary>

```text
11 21 12 22 13 14
```

</details>

<details markdown="1">
<summary>Podpowiedź</summary>

Jedna z grup może być pusta już na początku.

</details>

## Poziom 3 - trudniejsze

### Zadanie 5 - Podwójne zgłoszenia

System zapisał kody zgłoszeń. Do sprawdzenia mają trafić wyłącznie kody występujące w całym zapisie dokładnie dwa razy. Każdy taki kod ma pojawić się na liście kontroli tylko raz.

#### Polecenie

Wypisz liczbę zakwalifikowanych kodów oraz ich listę w kolejności pierwszego wystąpienia w danych.

#### Dane wejściowe

- Pierwszy wiersz: liczba zapisów `n`.
- Następnie `n` kodów całkowitych. Dla `n = 0` nie ma kodów do wczytania.

#### Ograniczenia

- `0 <= n <= 500`.
- Każdy kod należy do zakresu od `1` do `1000`.
- Dwa wystąpienia kodu nie muszą leżeć obok siebie.
- Kod zapisany raz albo co najmniej trzy razy nie trafia na listę.

#### Dane wyjściowe

- Pierwszy wiersz: liczba różnych kodów występujących dokładnie dwa razy.
- Drugi wiersz: te kody w kolejności pierwszego wystąpienia. Jeśli żaden nie pasuje, wypisz w tym wierszu `BRAK`.

#### Przykładowe wejście

```text
12
7 3 7 9 3 5 9 9 4 8 4 5
```

<details markdown="1">
<summary>Przykładowe wyjście</summary>

```text
4
7 3 5 4
```

</details>

<details markdown="1">
<summary>Podpowiedź</summary>

Liczba wystąpień kodu i jego miejsce na liście kontroli to dwa osobne warunki.

</details>

### Zadanie 6 - Wyrównywanie odczytów

Urządzenie przechowuje odczyty w jednym rzędzie. Wykonuje `r` rund wyrównywania. W każdej rundzie odczyt mający dwóch bezpośrednich sąsiadów otrzymuje średnią z trzech wartości: swojej, lewego sąsiada i prawego sąsiada. Wynik zaokrąglamy w dół do liczby całkowitej.

Wszystkie nowe wartości w danej rundzie zależą od stanu sprzed tej rundy. Pierwszy i ostatni odczyt pozostają bez zmian. Gdy są mniej niż trzy odczyty, żadna wartość się nie zmienia.

#### Polecenie

Wypisz odczyty po `r` rundach i liczbę miejsc, w których wynik końcowy różni się od wartości na wejściu.

#### Dane wejściowe

- Pierwszy wiersz: liczba odczytów `n` i liczba rund `r`.
- Drugi wiersz: `n` odczytów całkowitych.

#### Ograniczenia

- `1 <= n <= 100`.
- `0 <= r <= 20`.
- Każdy odczyt należy do zakresu od `0` do `1000`.
- Miejsca liczymy od `0` do `n - 1`. Każde porównujemy z tym samym miejscem w danych początkowych.
- Równe odczyty w różnych miejscach są osobnymi elementami.

#### Dane wyjściowe

- Pierwszy wiersz: `n` końcowych odczytów w pierwotnej kolejności miejsc.
- Drugi wiersz: liczba miejsc, których końcowa wartość jest inna niż początkowa. Miejsce, które po drodze zmieniło wartość, ale ostatecznie wróciło do początkowej, nie jest liczone.
- Dla `r = 0` odczyty pozostają takie jak na wejściu, a drugi wiersz zawiera `0`.

#### Przykładowe wejście

```text
5 2
0 0 9 0 0
```

<details markdown="1">
<summary>Przykładowe wyjście</summary>

```text
0 2 3 2 0
3
```

</details>

<details markdown="1">
<summary>Podpowiedź</summary>

Zmiana jednego odczytu nie może wpłynąć na pozostałe wyniki tej samej rundy.

</details>
