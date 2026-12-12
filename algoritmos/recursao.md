# Recursão

> Capítulo 3 — Grokking Algorithms (1ª ed.)

## Ideia

_Explique com suas palavras: caso-base, caso recursivo e o que acontece na pilha de chamadas._

## Implementação

```csharp
public static void Regressiva(int i)
{
    Console.WriteLine(i);
    // TODO: caso-base e caso recursivo
}

public static int Fatorial(int x)
{
    // TODO
    throw new NotImplementedException();
}
```

## Exercícios

### 3.1

Observando a pilha de chamadas da figura do livro, o que dá para saber sobre o estado do programa?

**Resposta:**

### 3.2

O que acontece com a pilha se uma função recursiva rodar para sempre?

**Resposta:**

## No .NET

- Pilha muito profunda gera `StackOverflowException`, que **não** pode ser capturada com `try/catch`.
- O C# não garante otimização de *tail call*. Para recursões muito profundas, prefira uma versão iterativa com `Stack<T>`.

## Anotações

- Ver também [pilha.md](../estruturas-de-dados/pilha.md).
- 
