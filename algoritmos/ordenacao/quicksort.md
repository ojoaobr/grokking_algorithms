# Dividir para conquistar e quicksort

> Capítulo 4 — Grokking Algorithms (1ª ed.)

## Ideia

_Explique com suas palavras: caso-base, como reduzir o problema, escolha do pivô e particionamento._

## Complexidade

| Caso | Tempo | Espaço |
|---|---|---|
| Melhor / médio | O(n log n) | O(log n) |
| Pior (pivô ruim) | O(n²) | O(n) |

## Implementação

```csharp
public static List<int> Quicksort(List<int> lista)
{
    // Caso-base: listas com 0 ou 1 elemento já estão ordenadas
    // TODO
    throw new NotImplementedException();
}
```

## Exercícios

### 4.1

Escreva a função `Soma` de forma recursiva.

**Resposta:**

```csharp
```

### 4.2

Escreva uma função recursiva que conte os itens de uma lista.

**Resposta:**

```csharp
```

### 4.3

Encontre o maior valor de uma lista de forma recursiva.

**Resposta:**

```csharp
```

### 4.4

Quais seriam o caso-base e o caso recursivo da busca binária?

**Resposta:**

### 4.5 a 4.8

Qual o Big O de cada operação?

- 4.5: imprimir o valor de cada elemento de um array.
- 4.6: dobrar o valor de cada elemento de um array.
- 4.7: dobrar o valor apenas do primeiro elemento.
- 4.8: montar a tabuada multiplicando cada elemento por todos os outros.

**Resposta:**

## No .NET

`Array.Sort` usa introsort, que começa com quicksort e muda para heapsort se a recursão ficar profunda demais.

## Anotações

- Escolher o pivô aleatoriamente torna o pior caso muito improvável.
- 
