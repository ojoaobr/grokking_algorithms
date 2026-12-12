# Busca em largura (BFS)

> Capítulo 6 — Grokking Algorithms (1ª ed.)

## Ideia

_Explique com suas palavras: as duas perguntas que a BFS responde (existe caminho? qual o caminho mais curto?) e por que verificar vértices já visitados._

## Complexidade

| Tempo | Espaço |
|---|---|
| O(V + E) | O(V) |

## Implementação

```csharp
// Procura, a partir de "inicio", alguém que satisfaça o critério
public static string? Bfs(
    Dictionary<string, List<string>> grafo,
    string inicio,
    Func<string, bool> criterio)
{
    var fila = new Queue<string>(grafo[inicio]);
    var visitados = new HashSet<string>();

    // TODO
    throw new NotImplementedException();
}
```

## Exercícios

### 6.1

Encontre o tamanho do caminho mais curto do início ao fim no grafo da figura do livro.

**Resposta:**

### 6.2

Encontre o caminho mais curto de "cab" até "bat" no grafo da figura do livro.

**Resposta:**

### 6.3

Dada uma lista de dependências de uma rotina matinal (por exemplo, escovar os dentes antes de tomar café), diga quais das ordens propostas são válidas.

**Resposta:**

### 6.4

Monte uma ordem válida para a rotina matinal maior proposta no livro (ordenação topológica).

**Resposta:**

### 6.5

Quais dos grafos da figura do livro também são árvores?

**Resposta:**

## No .NET

`Queue<T>` para a fila e `HashSet<T>` para os visitados.

## Anotações

- Para reconstruir o caminho, guarde um `Dictionary<string, string>` de pais.
- 
