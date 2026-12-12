# Busca binária

> Capítulo 1 — Grokking Algorithms (1ª ed.)

## Ideia

_Explique com suas palavras: por que a lista precisa estar ordenada e por que cada passo elimina metade._

## Complexidade

| Caso | Tempo | Espaço |
|---|---|---|
| Melhor | O(1) | O(1) |
| Pior | O(log n) | O(1) |

## Implementação

```csharp
// Retorna o índice do item ou null se não encontrar
public static int? BuscaBinaria(int[] lista, int item)
{
    // TODO
    throw new NotImplementedException();
}
```

## Exercícios

### 1.1

Uma lista ordenada tem 128 nomes. Qual o número máximo de passos da busca binária?

**Resposta:**

### 1.2

E se a lista dobrar de tamanho?

**Resposta:**

## No .NET

`Array.BinarySearch` e `List<T>.BinarySearch`. Quando não encontram, retornam um número negativo (o complemento bit a bit de onde o item deveria estar).

## Anotações

- Calcule o meio com `baixo + (alto - baixo) / 2` para evitar overflow.
- 
