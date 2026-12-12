# K-vizinhos mais próximos (k-NN)

> Capítulo 10 — Grokking Algorithms (1ª ed.)

## Ideia

_Explique com suas palavras: extração de características, classificação vs. regressão e a escolha de k._

## Complexidade

| Operação | Tempo |
|---|---|
| Classificar um ponto (força bruta) | O(n · d) |

n = pontos conhecidos, d = número de características.

## Implementação

```csharp
public static double Distancia(double[] a, double[] b)
{
    // TODO: distância euclidiana (ou similaridade do cosseno)
    throw new NotImplementedException();
}

public static double Regressao(List<(double[] Caracteristicas, double Valor)> dados, double[] ponto, int k)
{
    // TODO: média dos valores dos k vizinhos mais próximos
    throw new NotImplementedException();
}
```

## Exercícios

### 10.1

No exemplo de recomendação de filmes, um usuário dá nota 5 a tudo e outro é mais exigente. Como deixar as notas comparáveis?

**Resposta:**

### 10.2

Como dar mais peso às notas de usuários "influenciadores" nas recomendações?

**Resposta:**

### 10.3

Se o sistema tem milhões de usuários, considerar só 5 vizinhos é pouco?

**Resposta:**

## No .NET

LINQ ajuda bastante: `dados.OrderBy(d => Distancia(d.Caracteristicas, ponto)).Take(k)`. Para machine learning de verdade, veja ML.NET.

## Anotações

- 
