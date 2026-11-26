# Marco 1 - Formulação: Island Hopping

### Problema

Microisles é um país formado por várias ilhas. O governo deseja construir pontes para conectar todas elas, permitindo viagens diretas ou passando por outras ilhas. Como o custo é proporcional ao comprimento das pontes, precisamos minimizar a soma dos comprimentos construídos.

### Entendimento

O programa receberá as coordenadas das ilhas e calculará o menor comprimento total de pontes necessário para conectar todas elas. Não é necessário ligar diretamente cada par de ilhas: conexões indiretas também atendem ao problema.

### Entrada, saída, objetivo e restrições

- **Entrada:** um inteiro n, indicando a quantidade de casos. Cada caso começa com um inteiro m, indicando a quantidade de ilhas, seguido por m pares de coordenadas reais (x, y).
- **Saída:** uma linha por caso com o comprimento total mínimo das pontes, em metros. Não é necessário imprimir quais pontes foram escolhidas.
- **Objetivo:** conectar todas as ilhas minimizando a soma dos comprimentos das pontes.
- **Restrições:** 1 ≤ n ≤ 10; 1 ≤ m ≤ 750; coordenadas entre −1000 e 1000 metros, com até 3 casas decimais; todos os pontos são distintos. A tolerância indicada para o erro absoluto e relativo é 10⁻³ metros.

### Modelagem

- **Vértices:** as m ilhas, cada uma associada às suas coordenadas.
- **Arestas:** as possíveis pontes entre cada par de ilhas distintas.
- **Direção:** não direcionadas, pois uma ponte permite deslocamento nos dois sentidos.
- **Pesos:** o comprimento de cada ponte, calculado pela distância euclidiana.

$$w(i,j)=\sqrt{(x_i-x_j)^2+(y_i-y_j)^2}.$$

Não há capacidades. Como o custo é proporcional à distância, minimizar o comprimento total também minimiza o custo.

### Características do grafo

- Não direcionado e ponderado.
- Simples: sem laços ou arestas paralelas.
- Completo: qualquer par de ilhas pode ser ligado por uma ponte.
- Conexo, com |V| = m e |E| = m(m − 1)/2.
- Pesos positivos entre ilhas distintas.

### Família do problema

O problema pertence à família de **árvore geradora mínima (AGM)**: selecionar arestas que conectem todos os vértices com a menor soma de pesos possível.

Uma solução mínima não contém ciclos. Se existisse um ciclo, poderíamos remover uma de suas arestas sem perder a conectividade e reduzir o comprimento total. Portanto, a solução contém m − 1 pontes. Para uma única ilha, nenhuma ponte é necessária e o resultado é zero.

### Entrada e saída (instância pequena)

**Entrada**

```text
1
3
0.0 0.0
0.0 1.0
1.0 0.0
```

**Saída esperada**

```text
2.000
```

Chamando as ilhas de A = (0,0), B = (0,1) e C = (1,0), temos AB = 1, AC = 1 e BC = √2. Escolher AB e AC conecta as três ilhas com comprimento total de 2 metros.
