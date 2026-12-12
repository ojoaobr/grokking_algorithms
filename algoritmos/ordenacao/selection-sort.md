# Selection sort

> Capítulo 2 — Grokking Algorithms (1ª ed.)

## Ideia

_Explique com suas palavras: a cada passo, encontrar o menor elemento restante e movê-lo para a posição certa._

## Complexidade

| Caso | Tempo | Espaço |
|---|---|---|
| Todos | O(n²) | O(1) in-place |

## Implementação

```csharp
public static int BuscarIndiceDoMenor(List<int> lista)
{
    // TODO
    throw new NotImplementedException();
}

public static List<int> SelectionSort(List<int> lista)
{
    // TODO: versão do livro (cria uma lista nova)
    throw new NotImplementedException();
}

public static void SelectionSortInPlace(int[] array)
{
    // TODO: versão trocando elementos no próprio array
    throw new NotImplementedException();
}
```

## Exercícios

_O capítulo 2 não tem exercícios específicos de selection sort. Os de arrays e listas ligadas estão em [arrays-e-listas-ligadas.md](../../estruturas-de-dados/arrays-e-listas-ligadas.md)._

## No .NET

`Array.Sort`, `List<T>.Sort` e LINQ `OrderBy` usam algoritmos bem mais rápidos (introsort, O(n log n)).

## Anotações

- 
