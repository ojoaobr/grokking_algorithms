# Fila

> Capítulo 6 — Grokking Algorithms (1ª ed.)

## Ideia

_Explique com suas palavras: FIFO (primeiro a entrar, primeiro a sair) e por que a BFS precisa de uma fila._

## Complexidade

| Operação | Tempo |
|---|---|
| Enqueue (enfileirar) | O(1) |
| Dequeue (desenfileirar) | O(1) |

## Implementação

```csharp
public class Fila<T>
{
    // TODO: implementar com lista ligada (cabeça e cauda)
    public void Enfileirar(T item) => throw new NotImplementedException();
    public T Desenfileirar() => throw new NotImplementedException();
    public bool EstaVazia => throw new NotImplementedException();
}
```

## Exercícios

_A fila é usada em [busca-em-largura.md](../algoritmos/busca/busca-em-largura.md)._

## No .NET

`Queue<T>`, com `Enqueue`, `Dequeue`, `Peek` e `TryDequeue`.

## Anotações

- 
