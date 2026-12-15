# Property Tax Calculator

Calculates the total price of a property including transfer tax (ITBI): 5% for new properties and 15% for used ones.

Performance test 3, exercise 3 for the course *Fundamentos de Desenvolvimento com C#* (Instituto Infnet, Computer Engineering, 2023).

## Concepts used

| Concept | Where |
| --- | --- |
| Interface | `ITributavel` declares `CalcularValorTotal` |
| Implementation | `Imovel` applies the rate depending on whether it is new |
| Currency formatting | `:c2` format specifier |

The original exercise statement (in Portuguese) is in [`instruction.md`](instruction.md).

## Running

Requirements: .NET 7 SDK or later.

```bash
git clone https://github.com/Gabriel5595/23E3_2_TP3.3.git
cd 23E3_2_TP3.3
dotnet run
```
