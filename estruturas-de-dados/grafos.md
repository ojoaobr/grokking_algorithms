# Grafos

> Capítulos 6 e 7 — Grokking Algorithms (1ª ed.)

## Ideia

_Explique com suas palavras: vértices, arestas, grafos direcionados, não direcionados e ponderados._

## Representação

```csharp
// Lista de adjacência (não ponderado), como no livro
var grafo = new Dictionary<string, List<string>>
{
    ["voce"]  = ["alice", "bob", "claire"],
    ["bob"]   = ["anuj", "peggy"],
    ["alice"] = ["peggy"],
    ["claire"] = ["thom", "jonny"],
    ["anuj"] = [], ["peggy"] = [], ["thom"] = [], ["jonny"] = [],
};

// Ponderado: vértice -> (vizinho -> peso)
var ponderado = new Dictionary<string, Dictionary<string, int>>
{
    ["inicio"] = new() { ["a"] = 6, ["b"] = 2 },
    ["a"]      = new() { ["fim"] = 1 },
    ["b"]      = new() { ["a"] = 3, ["fim"] = 5 },
    ["fim"]    = new(),
};
```

## Complexidade

| Representação | Espaço | Verificar aresta |
|---|---|---|
| Lista de adjacência | O(V + E) | O(grau) |
| Matriz de adjacência | O(V²) | O(1) |

## Exercícios

_Os exercícios estão em [busca-em-largura.md](../algoritmos/busca/busca-em-largura.md) e [dijkstra.md](../algoritmos/grafos/dijkstra.md)._

## No .NET

Não existe um tipo de grafo pronto. Use `Dictionary` com `List`, `HashSet` ou outro `Dictionary`.

## Anotações

- Árvore = grafo sem ciclos e conectado.
- 
