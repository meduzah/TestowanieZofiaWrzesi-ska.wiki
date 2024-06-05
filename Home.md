# Użycie
## Calculator.cs
Klasa Calculator zawiera następujące metody:

Add(double a, double b) - Dodaje dwie liczby.

Subtract(double a, double b) - Odejmuję drugą liczbę od pierwszej.

Multiply(double a, double b) - Mnoży dwie liczby.

Divide(double a, double b) - Dzieli pierwszą liczbę przez drugą. Wyrzuca wyjątek DivideByZeroException w przypadku dzielenia przez zero.

## CalculatorTests.cs

Zawiera testy jednostkowe weryfikujące działanie metod klasy Calculator. Testy wykorzystują bibliotekę NUnit oraz Moq do tworzenia mocków. Wśród testów znajdują się:

Testy poprawności operacji matematycznych.

Testy poprawności obsługi wyjątków (np. dzielenie przez zero).

Testy wykorzystujące mocki do symulacji zależności.

## Technologie

Język programowania: C#

Framework: .NET

Biblioteki testowe: NUnit, Moq

## Autorka: Zofia Wrzesińska, grupa s22-32, numer albumu 287650

