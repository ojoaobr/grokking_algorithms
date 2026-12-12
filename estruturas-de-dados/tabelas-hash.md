# Tabelas hash

> Capítulo 5 — Grokking Algorithms (1ª ed.)

## Ideia

_Explique com suas palavras: função hash, colisões e fator de carga._

## Complexidade

| Operação | Caso médio | Pior caso |
|---|---|---|
| Busca | O(1) | O(n) |
| Inserção | O(1) | O(n) |
| Remoção | O(1) | O(n) |

## Implementação

```csharp
// Tabela hash com encadeamento (cada posição guarda uma lista de pares)
public class TabelaHash<TChave, TValor> where TChave : notnull
{
    private LinkedList<KeyValuePair<TChave, TValor>>[] _posicoes = new LinkedList<KeyValuePair<TChave, TValor>>[8];

    private int Indice(TChave chave) => (chave.GetHashCode() & int.MaxValue) % _posicoes.Length;

    // TODO: Adicionar, Obter, Remover, redimensionar quando fator de carga > 0.7
}
```

## Exercícios

### 5.1 a 5.4

Para cada função hash proposta no livro, diga se ela é **consistente** (mesma entrada, mesma saída):

- 5.1: sempre retorna 1.
- 5.2: usa um número aleatório.
- 5.3: retorna o índice do próximo espaço vazio.
- 5.4: usa o tamanho da string.

**Resposta:**

### 5.5 a 5.7

Para cada cenário (agenda telefônica com poucos nomes, mapeamento de tamanhos de bateria e títulos de livros para autores), diga quais funções hash propostas no livro dariam uma **boa distribuição**.

**Resposta:**

## No .NET

- `Dictionary<TKey, TValue>`: tabela hash chave → valor.
- `HashSet<T>`: conjunto (só chaves).
- Ao usar uma classe sua como chave, sobrescreva `Equals` e `GetHashCode` (ou use `record`).

## Anotações

- Casos de uso do livro: busca, evitar duplicatas e cache.
- 
