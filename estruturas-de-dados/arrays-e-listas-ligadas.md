# Arrays e listas ligadas

> Capítulo 2 — Grokking Algorithms (1ª ed.)

## Ideia

_Explique com suas palavras a diferença de como os dois guardam elementos na memória._

## Complexidade

| Operação | Array | Lista ligada |
|---|---|---|
| Leitura por índice | O(1) | O(n) |
| Inserção | O(n) | O(1)\* |
| Remoção | O(n) | O(1)\* |

\* considerando que você já tem a referência para o nó.

## Implementação

```csharp
// Lista ligada simples implementada do zero
public class No<T>
{
    public T Valor { get; set; }
    public No<T>? Proximo { get; set; }

    public No(T valor) => Valor = valor;
}

public class ListaLigada<T>
{
    private No<T>? _cabeca;

    // TODO: AdicionarNoInicio, AdicionarNoFim, Remover, Contem, ObterPorIndice
}
```

## Exercícios

### 2.1

Num app para registrar despesas, você insere muitos itens todos os dias e só lê tudo uma vez por mês. Array ou lista ligada?

**Resposta:**

### 2.2

Um restaurante mantém a fila de pedidos: garçons adicionam no fim e o cozinheiro retira do início. Array ou lista ligada?

**Resposta:**

### 2.3

Um sistema de login faz busca binária numa lista ordenada de nomes de usuário. Array ou lista ligada?

**Resposta:**

### 2.4

Qual a desvantagem de usar um array para esses usuários, considerando que novos usuários se cadastram o tempo todo?

**Resposta:**

### 2.5

Considere uma estrutura híbrida: um array de 26 posições (uma por letra), cada uma apontando para uma lista ligada. Compare busca e inserção com array e com lista ligada.

**Resposta:**

## No .NET

- `T[]`: array de tamanho fixo.
- `List<T>`: array dinâmico (redimensiona sozinho).
- `LinkedList<T>`: lista **duplamente** ligada.

## Anotações

- 
