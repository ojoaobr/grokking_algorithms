# Busca binária

> Capítulo 1 — Grokking Algorithms (1ª ed.)

## Ideia

_Para realizar uma busca binária, a lista de elementos deve estar ordenada, para que a cada iteração a busca possa eliminar metade dos elementos da lista para encontrar o alvo. Sendo uma operação com **tempo de execução definido em O(log n)**._

## Complexidade

| Caso | Tempo | Espaço |
|---|---|---|
| Melhor | O(1) | O(1) |
| Pior | O(log n) | O(1) |

## Implementação

```csharp
// Receber a lista de números e realizar a conversão de string para inteiro e ordenar
Console.WriteLine("Digite uma lista de números separados por vírgula:");
string input = Console.ReadLine();
string[] parts = input.Split(',');
int[] numbers = new int[parts.Length];
for (int i = 0; i < parts.Length; i++)
{
    numbers[i] = int.Parse(parts[i].Trim());
}
Array.Sort(numbers);

// Receber o número alvo para ser encontrado na lista
Console.WriteLine("Número para encontrar na lista:");
string targetInput = Console.ReadLine();
int target = int.Parse(targetInput.Trim());

// Ponteiros para delimitar o início e o fim da lista
// 0 = primeira posição do array e length - 1 = última posição do array
int min = 0;
int max = numbers.Length - 1;

// Loop para realizar a busca binária
while (min <= max)
{
    // Encontrar o meio do array
    int mid = (min + max) / 2;

    // Se o meio do array for o alvo, retorna para o usuário
    // Caso O(1)
    if (numbers[mid] == target)
    {
        Console.WriteLine($"Número {target} encontrado na lista na posição {mid}.");
        return;
    }
    // Se o meio do array ainda for menor que o alvo, o 'min' passa a ser o meio +1
    else if (numbers[mid] < target)
    {
        min = mid + 1;
    }
    // Se o meio do array ainda for maior que o alvo, o 'max' passa a ser o meio -1
    else
    {
        max = mid - 1;
    }
}

// Caso o número alvo não esteja na lista enviada pelo usuário, retorna uma mensagem
Console.WriteLine($"Número {target} não encontrado na lista.");

```

## Exercícios

### 1.1

Uma lista ordenada tem 128 nomes. Qual o número máximo de passos da busca binária?

**Resposta:**
_A cada iteração, a busca binária remove metade dos itens da lista. Portanto, no pior cenário a busca precisaria de 7 passos._

### 1.2

E se a lista dobrar de tamanho?

**Resposta:**
_Com 256 nomes, no pior caso seria necessário realizar 8 passos._

## No .NET

`Array.BinarySearch` e `List<T>.BinarySearch`. Quando não encontram, retornam um número negativo (o complemento bit a bit de onde o item deveria estar).

## Anotações

- Receber os parâmetros: `Lista e Alvo`.
- Converter de _string_ para _int_.
- Ordenar a Lista.
- Calcular o `mid` com `min + (max - min) / 2` para evitar overflow.
- Verificar se o `mid` é **menor** que o `target`, se for, definir `min` como `mid + 1`
- Verificar se o `mid` é **maior** que o `target`, se for, definir `max` como `mid - 1`
