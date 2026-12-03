# T3 RPG - Island Hopping

### Problema

Microisles é um país formado por várias ilhas. O governo deseja conectá-las por pontes, permitindo viajar entre quaisquer duas ilhas, diretamente ou passando por outras.

Como o custo é proporcional ao comprimento das pontes, precisamos encontrar o menor comprimento total necessário para conectar todas as ilhas.

### Integrantes

- Nycaio Bezerra
- Marcos Mendes
- Lucas Azevedo

### Linguagem

A solução foi desenvolvida em **Java**, utilizando como referência as implementações da biblioteca **algs4**, de Robert Sedgewick e Kevin Wayne.

O arquivo `src/Main.java` é independente: contém as classes necessárias à solução e utiliza apenas a biblioteca padrão do Java. Não é necessário instalar `algs4.jar`, Maven ou Gradle.

### Execução

Com um **JDK 8 ou superior** instalado, execute os comandos abaixo a partir da raiz do projeto:

```sh
javac -encoding UTF-8 -d out src/Main.java
java -cp out Main
```

Depois, informe a entrada pelo terminal. O programa imprime uma linha para cada caso de teste.

Para ler a entrada de um arquivo, no Bash ou no Prompt de Comando do Windows:

```sh
java -cp out Main < entrada.txt
```

**Submissão no Kattis:** a versão aceita foi enviada como `islandhopping.java`, com a declaração `public class islandhopping`. No repositório, o arquivo se chama `Main.java` e a declaração é `public class Main`.

### Entrada

A primeira linha contém a quantidade de casos de teste, de 1 a 10.

Cada caso começa com a quantidade de ilhas, seguida pelas coordenadas reais `x y` de cada uma delas.

- De **1 a 750 ilhas** por caso.
- Coordenadas entre **-1000 e 1000 metros**, com até **3 casas decimais**.
- Todos os pontos são distintos.

**Exemplo:**

```text
2
3
0.0 0.0
0.0 1.0
1.0 0.0
10
30.0 38.0
43.0 72.0
47.0 46.0
49.0 69.0
52.0 42.0
58.0 17.0
73.0 7.0
84.0 81.0
86.0 75.0
93.0 50.0
```

### Saída

Para cada caso, o programa imprime o comprimento total mínimo das pontes, em metros. Não é necessário imprimir quais pontes foram escolhidas.

O enunciado admite erro absoluto e relativo de `10^-3`. A implementação imprime **10 casas decimais**, com ponto como separador decimal.

**Saída produzida para o exemplo:**

```text
2.0000000000
168.0101570927
```

No primeiro caso, duas pontes de comprimento 1 conectam as três ilhas, totalizando 2 metros.

### Modelagem

- **Vértices:** as ilhas, identificadas pelos índices de `0` a `V - 1`.
- **Arestas:** as possíveis pontes entre cada par de ilhas.
- **Pesos:** o comprimento de cada ponte, calculado pela distância euclidiana: `sqrt((xi - xj)^2 + (yi - yj)^2)`.
- **Resposta:** a soma dos pesos de uma **árvore geradora mínima (MST)**.

### Características do grafo

- **Não direcionado:** uma ponte permite viajar nos dois sentidos.
- **Ponderado:** cada aresta tem peso igual ao comprimento da ponte.
- **Completo:** qualquer par de ilhas pode ser conectado diretamente.
- **Conexo:** todas as ilhas são alcançáveis a partir de qualquer outra.
- **Simples:** não há laços nem arestas paralelas; cada par é gerado uma única vez.

Para `V` ilhas, o grafo possui `E = V(V - 1) / 2` arestas. Uma árvore geradora usa `V - 1` delas.

### Algoritmo

Utilizamos **Prim com fila de prioridade mínima indexada**, baseada em um heap binário.

1. Construímos o grafo completo a partir das coordenadas.
2. Iniciamos a árvore na ilha de índice 0, com prioridade 0.
3. A operação `delMin()` retira da fila a ilha cuja melhor ponte conhecida tem o menor peso.
4. O método `scan()` marca essa ilha e examina suas arestas. Quando encontra uma ponte mais barata para uma ilha ainda fora da árvore, atualiza `distTo`, `edgeTo` e a prioridade na fila.
5. Repetimos até a fila ficar vazia. O método `weight()` soma as arestas armazenadas em `edgeTo`.

A escolha é segura pela **propriedade do corte**: uma aresta de menor peso que conecta a árvore aos vértices restantes pode fazer parte de uma árvore geradora mínima.

### Estruturas de dados

O grafo é armazenado em listas de adjacência `Bag<Edge>`. Cada aresta aparece nas listas de suas duas extremidades.

| Estrutura | O que armazena |
|---|---|
| `marked[v]` | Indica se a ilha `v` já foi incluída na árvore. |
| `distTo[v]` | Peso da melhor ponte conhecida para conectar `v` à árvore; não é a soma de um caminho. |
| `edgeTo[v]` | A própria aresta correspondente à melhor ponte conhecida. Ao final, as posições não nulas formam a MST. |
| `pq[k]` | Índice da ilha na posição `k` do heap. `pq[1]` identifica a ilha com a menor prioridade. |
| `qp[v]` | Posição da ilha `v` no heap. O valor `-1` indica que ela não está na fila. |
| `keys[v]` | Prioridade da ilha `v` na fila: o peso de sua melhor ponte conhecida. |

O campo `pq` de `PrimMST` é o objeto `IndexMinPQ<Double>`. Dentro desse objeto ficam os vetores `pq`, `qp` e `keys`.

A fila organiza **índices de ilhas**, usando o peso das pontes como prioridade. O vetor `qp` permite localizar uma ilha para atualizar sua prioridade com `decreaseKey()`.

### Implementação de referência

A solução foi adaptada das classes da biblioteca [algs4](https://algs4.cs.princeton.edu/43mst/), especialmente [PrimMST.java](https://algs4.cs.princeton.edu/code/edu/princeton/cs/algs4/PrimMST.java).

As classes necessárias estão reunidas em `src/Main.java`:

| Classe | Papel |
|---|---|
| `Main` e `FastScanner` | Leitura dos casos, construção do grafo e impressão da resposta. |
| `Edge` | Representação de uma ponte e de seu peso. |
| `EdgeWeightedGraph` | Representação do grafo por listas de adjacência. |
| `PrimMST` | Construção da árvore geradora mínima. |
| `IndexMinPQ` | Fila de prioridade com os vetores `pq`, `qp` e `keys`. |
| `Bag` | Lista encadeada usada nas listas de adjacência. |

### Alterações e justificativas

- **Entrada própria:** `FastScanner` lê a quantidade de casos e as coordenadas no formato do problema.
- **Construção das arestas:** como a entrada fornece pontos, o programa calcula as distâncias entre todos os pares de ilhas.
- **Arquivo independente:** as classes necessárias foram reunidas no mesmo arquivo, sem declarações de pacote nem dependência externa da algs4.
- **Soma direta:** `weight()` percorre `edgeTo` e soma as arestas não nulas, dispensando uma fila auxiliar para listar a MST.
- **Saída:** `Locale.US` garante o ponto decimal; o resultado é impresso com 10 casas decimais.

Foram mantidos o funcionamento de Prim, as atualizações da fila indexada e os vetores usados no rastreamento manual.

### Complexidade de tempo e memória

Sejam `V` a quantidade de ilhas e `E` a quantidade de possíveis pontes.

| Etapa ou estrutura | Complexidade por caso |
|---|---|
| Construção do grafo completo | O(V²) de tempo |
| Prim com heap binário indexado | O(E log V) de tempo |
| Soma final das arestas | O(V) de tempo |
| Grafo com listas de adjacência | O(V + E) de memória |
| Vetores de Prim e da fila indexada | O(V) de memória auxiliar |

Como `E = V(V - 1) / 2`, o custo total é **O(V² log V) de tempo** e **O(V²) de memória** por caso de teste.

### Casos especiais

| Caso | Comportamento |
|---|---|
| Uma única ilha | Não precisa de pontes; o resultado é `0.0000000000`. |
| Duas ilhas | O resultado é a distância entre elas. |
| Coordenadas negativas ou decimais | As distâncias são calculadas normalmente com `double`. |
| Pontes de mesmo comprimento | Pode haver mais de uma MST, todas com o mesmo peso mínimo. |
| Vários casos na entrada | Um novo grafo e uma nova execução de Prim são criados para cada caso. |

### Organização do repositório

| Caminho | Conteúdo |
|---|---|
| `src/Main.java` | Solucionador independente em Java. |
| `marcos/marco-1.md` | Formulação do problema. |
| `marcos/marco-2.md` | Escolha do algoritmo. |
| `marcos/marco-3.md` | Rastreamento manual. |
| `marcos/marco-4.md` | Adaptação e integração. |
| `apresentacao/apresentacao.pdf` | Slides da apresentação. |
| `evidencias/accepted.png` | Evidência da submissão aceita no Kattis. |

### Evidências

A solução foi submetida ao **Kattis** e recebeu **Accepted**.
