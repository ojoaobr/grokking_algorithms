# Árvores

> Capítulos novos da 2ª edição. Na 1ª edição aparecem só no capítulo 11 ("Próximos passos").

## Ideia

_Explique com suas palavras: árvore binária de busca, altura da árvore, árvores balanceadas (AVL) e B-trees._

## Complexidade (árvore binária de busca)

| Operação | Balanceada | Desbalanceada (pior caso) |
|---|---|---|
| Busca | O(log n) | O(n) |
| Inserção | O(log n) | O(n) |
| Remoção | O(log n) | O(n) |

## Implementação

```csharp
public class NoArvore
{
    public int Valor { get; set; }
    public NoArvore? Esquerda { get; set; }
    public NoArvore? Direita { get; set; }

    public NoArvore(int valor) => Valor = valor;
}

public class ArvoreBinariaDeBusca
{
    private NoArvore? _raiz;

    // TODO: Inserir, Contem, Remover, percursos (em ordem, pré-ordem, pós-ordem)
}
```

## Exercícios

### 

_Adicione aqui os exercícios da sua edição._

**Resposta:**

## No .NET

- `SortedSet<T>` e `SortedDictionary<TKey, TValue>`: árvores rubro-negras (balanceadas).

## Anotações

- 
