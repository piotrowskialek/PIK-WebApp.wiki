Dane predykowane są przy użyciu biblioteki Weka. Można predykować je na dwa sposoby:
1. Regresja liniowa

`List<Rate> predictRatesLinear (List<Rate> rates, long begin, long end)`

gdzie:
`rates` - dane z przeszłości, za pomocą których jest wykonywana predykcja
`begin` i `end` - zakres predykcji
2. Regresja wielomianowa (SMOReg)

`List<Rate> predictRatesPolynomial (List<Rate> rates, long begin, long end, int power)`

`power` - stopień wielomianu, którym jest przybliżana funkcja

Funkcje zwracają listę obiektów `Rate`. Klasa Rate przechowuje informacje o timestampie i cenie waluty w danym timestampie.