# Algoritmos gulosos

> Capítulo 8 — Grokking Algorithms (1ª ed.)

## Ideia

_Explique com suas palavras: escolher a melhor opção local em cada passo, algoritmos de aproximação e problemas NP-completos._

## Complexidade

| Problema | Exato | Guloso (aproximação) |
|---|---|---|
| Cobertura de conjuntos | O(2ⁿ) | O(n²) |

## Implementação

```csharp
// Cobertura de conjuntos: escolher estações de rádio que cubram todos os estados
var estadosNecessarios = new HashSet<string> { "mt", "wa", "or", "id", "nv", "ut", "ca", "az" };

var estacoes = new Dictionary<string, HashSet<string>>
{
    ["kum"]   = ["id", "nv", "ut"],
    ["kdois"] = ["wa", "id", "mt"],
    ["ktres"] = ["or", "nv", "ca"],
    ["kquatro"] = ["nv", "ut"],
    ["kcinco"] = ["ca", "az"],
};

// TODO: enquanto houver estados não cobertos, escolher a estação que cobre mais deles
```

## Exercícios

### 8.1

Você precisa carregar um caminhão com caixas de tamanhos diferentes usando o mínimo de viagens. Proponha um algoritmo guloso. Ele dá a solução ótima?

**Resposta:**

### 8.2

Numa viagem de 7 dias, cada atração tem uma pontuação e uma duração. Proponha um algoritmo guloso para maximizar os pontos. Ele dá a solução ótima?

**Resposta:**

### 8.3 a 8.5

Quais destes são algoritmos gulosos?

- 8.3: quicksort.
- 8.4: busca em largura.
- 8.5: Dijkstra.

**Resposta:**

### 8.6 a 8.8

Quais destes problemas são NP-completos?

- 8.6: um carteiro que precisa entregar em 20 casas pelo caminho mais curto.
- 8.7: encontrar o maior grupo em que todos se conhecem (clique máximo).
- 8.8: colorir um mapa sem que estados vizinhos tenham a mesma cor.

**Resposta:**

## No .NET

`HashSet<T>` tem `IntersectWith`, `ExceptWith` e `UnionWith`. Atenção: eles **modificam** o conjunto. Para não alterar o original, crie uma cópia com `new HashSet<T>(conjunto)` ou use LINQ (`Intersect`, `Except`).

## Anotações

- 
