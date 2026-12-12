# Algoritmo de Dijkstra

> Capítulo 7 — Grokking Algorithms (1ª ed.)

## Ideia

_Explique com suas palavras: as tabelas de custos e de pais, o vértice mais barato ainda não processado e por que pesos negativos quebram o algoritmo._

## Complexidade

| Versão | Tempo |
|---|---|
| Busca linear pelo menor custo (livro) | O(V²) |
| Com fila de prioridade | O((V + E) log V) |

## Implementação

```csharp
public static (Dictionary<string, int> Custos, Dictionary<string, string?> Pais) Dijkstra(
    Dictionary<string, Dictionary<string, int>> grafo,
    string inicio)
{
    var custos = new Dictionary<string, int>();
    var pais = new Dictionary<string, string?>();
    var processados = new HashSet<string>();

    // TODO
    throw new NotImplementedException();
}
```

## Exercícios

### 7.1

Para cada um dos três grafos da figura do livro (A, B e C), qual o peso do caminho mais curto do início ao fim?

**Resposta:**

## No .NET

`PriorityQueue<TElement, TPriority>` (.NET 6+). Ela não atualiza prioridades: enfileire de novo e ignore os vértices já processados ao desenfileirar.

## Anotações

- Pesos negativos: use Bellman-Ford.
- 
