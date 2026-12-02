# Marco 3 - Rastreamento manual

## 1. Referências da algs4

| Classe | Papel na solução |
| --- | --- |
| `EdgeWeightedGraph` | Representa as ilhas e as possíveis pontes. |
| `Edge` | Guarda as duas ilhas e o comprimento da ponte. |
| `PrimMST` | Encontra a árvore geradora mínima. |
| `IndexMinPQ<Double>` | Seleciona a ilha com a menor conexão disponível. |

## 2. Instância pequena

Consideramos cinco ilhas, com índices de 0 a 4:

| Ilha | Coordenadas |
| --- | --- |
| A (0) | (0, 0) |
| B (1) | (2, 0) |
| C (2) | (5, 0) |
| D (3) | (5, 4) |
| E (4) | (5, 9) |

Todas as ilhas podem ser conectadas diretamente. Os pesos das dez arestas são:

| Aresta | Peso | Aresta | Peso |
| --- | --- | --- | --- |
| A–B | 2 | B–D | 5 |
| A–C | 5 | B–E | √90 ≈ 9,487 |
| A–D | √41 ≈ 6,403 | C–D | 4 |
| A–E | √106 ≈ 10,296 | C–E | 9 |
| B–C | 3 | D–E | 5 |

**Resultado esperado:** pontes A–B, B–C, C–D e D–E, com comprimento total de **14 metros**.

## 3. Estruturas e estados iniciais

Os vetores das ilhas seguem a ordem `[A, B, C, D, E]`.

| Estrutura | Significado | Estado inicial |
| --- | --- | --- |
| `edgeTo` | Melhor aresta conhecida para conectar cada ilha à árvore | `[null, null, null, null, null]` |
| `distTo` | Peso dessa aresta, sem acumular caminhos | `[∞, ∞, ∞, ∞, ∞]` |
| `marked` | Ilhas já incluídas na árvore | `[false, false, false, false, false]` |
| `pq` (`IndexMinPQ`) | Fila de prioridade dos candidatos | Vazia |
| `pq[]` (interno da fila) | Índice da ilha em cada posição do heap | Nenhuma posição ocupada |
| `qp[]` (interno da fila) | Posição de cada ilha no heap | Todas com `-1` |
| `keys[]` (interno da fila) | Prioridade de cada ilha na fila | Todas `null` |

## 4. Rastreamento manual

Iniciamos em A. Na tabela, `T` significa `true`, `F` significa `false` e a fila mostra pares `(ilha, peso)`, ordenados pela prioridade. Os valores decimais estão arredondados apenas para facilitar a leitura.

| Operação | `edgeTo` | `distTo` | `marked` | `pq` |
| --- | --- | --- | --- | --- |
| Inicialização | `[null, null, null, null, null]` | `[∞, ∞, ∞, ∞, ∞]` | `[F, F, F, F, F]` | Vazia |
| Iniciar por A | `[null, null, null, null, null]` | `[0, ∞, ∞, ∞, ∞]` | `[F, F, F, F, F]` | `(A, 0)` |
| Retirar A e examinar suas arestas | `[null, A–B, A–C, A–D, A–E]` | `[0, 2, 5, 6,403, 10,296]` | `[T, F, F, F, F]` | `(B, 2); (C, 5); (D, 6,403); (E, 10,296)` |
| Retirar B e examinar suas arestas | `[null, A–B, B–C, B–D, B–E]` | `[0, 2, 3, 5, 9,487]` | `[T, T, F, F, F]` | `(C, 3); (D, 5); (E, 9,487)` |
| Retirar C e examinar suas arestas | `[null, A–B, B–C, C–D, C–E]` | `[0, 2, 3, 4, 9]` | `[T, T, T, F, F]` | `(D, 4); (E, 9)` |
| Retirar D e examinar suas arestas | `[null, A–B, B–C, C–D, D–E]` | `[0, 2, 3, 4, 5]` | `[T, T, T, T, F]` | `(E, 5)` |
| Retirar E e examinar suas arestas | `[null, A–B, B–C, C–D, D–E]` | `[0, 2, 3, 4, 5]` | `[T, T, T, T, T]` | Vazia |

**Decisões:**

- Ao examinar A, suas pontes são registradas como as primeiras conexões dos candidatos.
- B entra pela ponte A–B, de peso 2. Suas arestas melhoram as conexões de C, D e E.
- C entra pela ponte B–C, de peso 3. A conexão de D diminui de 5 para 4 e a de E diminui de √90 para 9.
- D entra pela ponte C–D, de peso 4. A conexão de E diminui de 9 para 5.
- E entra pela ponte D–E, de peso 5. Todas as ilhas estão marcadas e a fila fica vazia.

Arestas para ilhas já marcadas são ignoradas. As conexões dos candidatos ainda não incluídos podem ser substituídas quando aparece uma ponte menor.

**Estado final:** a árvore contém A–B, B–C, C–D e D–E. São quatro pontes para cinco ilhas, sem ciclos, somando `2 + 3 + 4 + 5 = 14`. A cada inclusão foi escolhida a ponte de menor peso entre a árvore e as ilhas restantes; pela propriedade do corte, essas escolhas produzem uma árvore geradora mínima.

**Saída:** `14.000`.

## 5. Explicação de uma etapa no código algs4

Trecho do método `scan`:

```java
if (e.weight() < distTo[w]) {
    distTo[w] = e.weight();
    edgeTo[w] = e;
    if (pq.contains(w)) pq.decreaseKey(w, distTo[w]);
    else                pq.insert(w, distTo[w]);
}
```

Esse trecho atualiza a melhor ponte conhecida para a ilha `w`. Se a nova aresta for menor, registra seu peso e a própria aresta. Depois, atualiza a prioridade da ilha na fila ou a insere, caso ainda não esteja nela.

**No exemplo:** ao examinar B–C, o peso 3 é menor que o valor 5 registrado para C. Assim, `distTo[2]` passa de 5 para 3, `edgeTo[2]` muda de A–C para B–C e `pq.decreaseKey(2, 3.0)` atualiza a prioridade de C na fila.
