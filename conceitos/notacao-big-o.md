# Notação Big O

> Capítulo 1 — Grokking Algorithms (1ª ed.)

## Ideia

_Explique com suas palavras: o Big O mede como o número de operações cresce com o tamanho da entrada, considerando o pior caso._

## Tempos de execução comuns

| Notação | Nome | Exemplo |
|---|---|---|
| O(1) | constante | acessar `array[i]` |
| O(log n) | logarítmico | busca binária |
| O(n) | linear | busca simples |
| O(n log n) | linearítmico | quicksort (caso médio) |
| O(n²) | quadrático | selection sort |
| O(n!) | fatorial | caixeiro-viajante por força bruta |

## Exercícios

### 1.3

Numa agenda telefônica ordenada por nome, qual o Big O para encontrar o número de uma pessoa a partir do nome?

**Resposta:**

### 1.4

E para encontrar o nome de uma pessoa a partir do número?

**Resposta:**

### 1.5

E para ler os números de todas as pessoas da agenda?

**Resposta:**

### 1.6

E para ler os números de todas as pessoas cujo nome começa com "A"?

**Resposta:**

## Anotações

- Constantes são ignoradas: O(2n) vira O(n).
- 
