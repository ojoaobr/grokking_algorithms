# Programação dinâmica

> Capítulo 9 — Grokking Algorithms (1ª ed.)

## Ideia

_Explique com suas palavras: dividir em subproblemas, montar a tabela e reaproveitar resultados anteriores._

## Complexidade

| Problema | Tempo | Espaço |
|---|---|---|
| Mochila (n itens, capacidade W) | O(n · W) | O(n · W) |
| Maior subsequência comum (m, n) | O(m · n) | O(m · n) |

## Implementação

```csharp
public record Item(string Nome, int Peso, int Valor);

public static int Mochila(Item[] itens, int capacidade)
{
    // celula[i, w] = maior valor usando os i primeiros itens com capacidade w
    var celula = new int[itens.Length + 1, capacidade + 1];

    // TODO
    throw new NotImplementedException();
}

public static int MaiorSubsequenciaComum(string a, string b)
{
    // TODO
    throw new NotImplementedException();
}
```

## Exercícios

### 9.1

Na mochila do livro aparece um novo item com peso 1 e valor alto. Você deveria levá-lo? Refaça a tabela.

**Resposta:**

### 9.2

Monte a tabela da mochila de acampamento (capacidade 6) com os itens propostos no livro. O que levar?

**Resposta:**

### 9.3

Monte a tabela da maior *substring* comum entre "blue" e "clues".

**Resposta:**

## No .NET

`int[,]` para tabelas retangulares. Para memoização *top-down*, use um `Dictionary<(int, int), int>`.

## Anotações

- *Substring* comum (contínua) ≠ *subsequência* comum (pode pular letras): as fórmulas mudam.
- 
