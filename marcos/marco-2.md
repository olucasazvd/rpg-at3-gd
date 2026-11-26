# Marco 2 - Escolha do algoritmo: Island Hopping

### Algoritmo escolhido

Será utilizado **Prim**, na versão com vetores e busca linear pelo próximo vértice. Começando em uma ilha, o algoritmo amplia a árvore escolhendo a ponte de menor comprimento que conecta uma ilha já incluída a uma ilha ainda fora da árvore.

A escolha é segura pela propriedade do corte: uma aresta de menor peso que atravessa o corte entre os vértices incluídos e os restantes pode fazer parte de uma árvore geradora mínima. Repetindo essa escolha, Prim conecta todas as ilhas com comprimento total mínimo.

### Justificativa

O grafo completo possui Θ(m²) arestas. Prim permite trabalhar diretamente com as coordenadas e calcular distâncias durante a execução, sem armazenar todas as pontes possíveis. A versão escolhida utiliza tempo O(m²) e espaço O(m), sendo adequada ao limite de 750 ilhas.

Kruskal também resolveria o problema, mas sua implementação usual geraria e ordenaria todas as arestas, utilizando tempo O(m² log m) e espaço O(m²).

### Representação da instância pequena

| Ilha | Coordenadas |
| --- | --- |
| A | (0, 0) |
| B | (0, 1) |
| C | (1, 0) |

| Aresta possível | Peso em metros | Selecionada |
| --- | --- | --- |
| A–B | 1 | Sim |
| A–C | 1 | Sim |
| B–C | √2 ≈ 1,414214 | Não |

```mermaid
graph TD
    A["A (0, 0)"] ---|1| B["B (0, 1)"]
    A ---|1| C["C (1, 0)"]
    B ---|"√2"| C
```

O desenho representa todas as pontes possíveis; a AGM contém apenas A–B e A–C.

### Validação de entrada e saída esperada

Na entrada pequena do Marco 1, há um caso com três pontos distintos. As pontes A–B e A–C conectam todas as ilhas e somam 2 metros. As outras duas árvores possíveis somam 1 + √2, confirmando a saída esperada `2.000`.

Para os dois casos do exemplo original, as saídas esperadas são:

```text
2.000
168.01015709273446
```

Com apenas uma ilha, o resultado esperado é zero. Com duas ilhas, é a distância euclidiana entre elas.

O programa deverá usar ponto flutuante para coordenadas e soma. A saída poderá ter 10 casas decimais e ponto como separador decimal, sem arredondamentos intermediários, para atender à tolerância de 10⁻³.

### Complexidade de pior caso

Aqui, **m é a quantidade de ilhas de um caso de teste**, ou seja, m = |V|. A análise abaixo considera a versão de Prim com busca linear e distâncias calculadas sob demanda.

**Tempo: O(m²) por caso.** São realizadas m inclusões. Cada uma percorre até m posições para selecionar a próxima ilha e até m posições para atualizar distâncias. Cada distância é calculada em tempo constante. Portanto, O(m × (m + m)) = O(m²).

**Espaço: O(m) por caso, incluindo a entrada armazenada.** Os vetores de coordenadas, inclusão e menor distância possuem tamanho m. As Θ(m²) arestas não são armazenadas, pois seus pesos são calculados sob demanda.

Para n casos processados sequencialmente, o tempo total é O(Σ mᵢ²), limitado por O(n · m_max²), e o espaço de trabalho é O(m_max), reutilizando as estruturas entre os casos.

