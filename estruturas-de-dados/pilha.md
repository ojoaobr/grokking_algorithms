# Pilha

> Capítulo 3 — Grokking Algorithms (1ª ed.)

## Ideia

_Explique com suas palavras: LIFO (último a entrar, primeiro a sair) e a relação com a pilha de chamadas._

## Complexidade

| Operação | Tempo |
|---|---|
| Push (empilhar) | O(1) |
| Pop (desempilhar) | O(1) |
| Peek (ver o topo) | O(1) |

## Implementação

```csharp
public class Pilha<T>
{
    // TODO: implementar com array ou lista ligada
    public void Empilhar(T item) => throw new NotImplementedException();
    public T Desempilhar() => throw new NotImplementedException();
    public T Topo() => throw new NotImplementedException();
    public bool EstaVazia => throw new NotImplementedException();
}
```

## Exercícios

_Os exercícios da pilha de chamadas (3.1 e 3.2) estão em [recursao.md](../algoritmos/recursao.md)._

## No .NET

`Stack<T>`, com `Push`, `Pop`, `Peek` e `TryPop`.

## Anotações

- Cada chamada de função empilha um *frame*. Recursão sem caso-base gera `StackOverflowException`.
- 
