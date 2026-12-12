# Grokking Algorithms em C#

Anotações, exemplos e exercícios do livro *Grokking Algorithms* (Aditya Bhargava), resolvidos em C#.

Cada tema tem um `.md` com a explicação, a implementação comentada e os exercícios do capítulo.

> A numeração dos capítulos e exercícios segue a **1ª edição**. A 2ª edição acrescenta capítulos (como os de árvores) e muda parte da numeração.

## Como testar o código

Os `.md` não compilam. Escreva e teste cada solução num arquivo de rascunho e só depois cole a versão final no `.md`:

```bash
dotnet run rascunho.cs   # .NET 10+, sem precisar de .csproj
```

Os arquivos `rascunho*.cs` estão no `.gitignore`.

## Progresso

### Conceitos
- [ ] [Notação Big O](conceitos/notacao-big-o.md)

### Estruturas de dados
- [ ] [Arrays e listas ligadas](estruturas-de-dados/arrays-e-listas-ligadas.md) (cap. 2)
- [ ] [Pilha](estruturas-de-dados/pilha.md) (cap. 3)
- [ ] [Tabelas hash](estruturas-de-dados/tabelas-hash.md) (cap. 5)
- [ ] [Fila](estruturas-de-dados/fila.md) (cap. 6)
- [ ] [Grafos](estruturas-de-dados/grafos.md) (cap. 6–7)
- [ ] [Árvores](estruturas-de-dados/arvores.md) (2ª ed.)

### Algoritmos
- [ ] [Busca binária](algoritmos/busca/busca-binaria.md) (cap. 1)
- [ ] [Selection sort](algoritmos/ordenacao/selection-sort.md) (cap. 2)
- [ ] [Recursão](algoritmos/recursao.md) (cap. 3)
- [ ] [Dividir para conquistar e quicksort](algoritmos/ordenacao/quicksort.md) (cap. 4)
- [ ] [Busca em largura (BFS)](algoritmos/busca/busca-em-largura.md) (cap. 6)
- [ ] [Dijkstra](algoritmos/grafos/dijkstra.md) (cap. 7)
- [ ] [Algoritmos gulosos](algoritmos/gulosos.md) (cap. 8)
- [ ] [Programação dinâmica](algoritmos/programacao-dinamica.md) (cap. 9)
- [ ] [K-vizinhos mais próximos (k-NN)](algoritmos/knn.md) (cap. 10)

## Modelo

Para um tema novo, copie [_modelo.md](_modelo.md).
