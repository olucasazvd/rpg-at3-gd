# Marco 4 — Adaptação e integração

**Trabalho:** T3 — Microisles (árvore geradora mínima com Prim)
**Linguagem:** Java
**Implementação de referência:** algs4 (Sedgewick & Wayne, *Algorithms, 4th ed.*), pacote original `edu.princeton.cs.algs4`

Este documento cobre os quatro itens do Marco 4:

1. integrar e adaptar a implementação de referência algs4;
2. justificar as alterações realizadas;
3. manter no repositório todas as dependências diretas;
4. registrar uma execução reproduzível.

---

## 1. Integração da algs4

### Onde ela está

As classes da algs4 ficam em `src/algs4/`, que contém 73 arquivos `.java`. Todos foram copiados da biblioteca oficial e todos declaram `package algs4;`.

O programa do T3 fica em `src/Main.java` e usa três classes da biblioteca:

```java
import algs4.Edge;
import algs4.EdgeWeightedGraph;
import algs4.PrimMST;
```

### Papel de cada classe na solução

| Classe | Papel no T3 |
|---|---|
| `Edge` | Uma ponte entre duas ilhas `i` e `j`, com peso igual à distância euclidiana entre elas. |
| `EdgeWeightedGraph` | O grafo completo. Cada ilha é um vértice, e cada vértice tem uma lista de adjacência (`Bag<Edge>`). |
| `PrimMST` | Executa o algoritmo de Prim com fila de prioridade mínima indexada (`IndexMinPQ`). O método `weight()` devolve o custo total da árvore. |

### Como a integração funciona

O `Main` faz quatro coisas, nesta ordem:

1. Lê `T` casos. Para cada caso, lê `N` e depois as `N` coordenadas `(x, y)`.
2. Cria `new EdgeWeightedGraph(N)` e adiciona `N·(N−1)/2` arestas com `addEdge(new Edge(i, j, dist))`.
3. Chama `new PrimMST(graph)`.
4. Imprime `mst.weight()` com 10 casas decimais.

O algoritmo em si não foi reescrito. Toda a lógica de MST vem da algs4.

---

## 2. Alterações realizadas e justificativas

### 2.1 Na biblioteca algs4: só o nome do pacote

Exemplo em `src/algs4/PrimMST.java`, linha 39:

```java
// original (edu.princeton.cs.algs4)
package edu.princeton.cs.algs4;

// no repositório
package algs4;
```

O mesmo vale para todos os outros arquivos de `src/algs4/`.

Os arquivos de `src/algs4/` foram comparados com os originais do repositório oficial da algs4 ([github.com/kevin-wayne/algs4](https://github.com/kevin-wayne/algs4), ramo `master`, consultado em 30/11/2026). A comparação cobriu as 12 classes usadas pela solução e procurou diferenças linha a linha.

**Única diferença encontrada:**

```diff
- package edu.princeton.cs.algs4;
+ package algs4;
```

Fora a declaração de pacote, o conteúdo de `PrimMST`, `IndexMinPQ`, `EdgeWeightedGraph`, `Edge` e das demais dependências é idêntico ao original. Os outros 61 arquivos também usam `package algs4;`, mas não foram comparados linha a linha porque não fazem parte da execução.

**Justificativa:** com o pacote curto `algs4`, a biblioteca fica em uma pasta simples (`src/algs4/`) dentro do repositório. Assim é possível compilar tudo com um único `javac`, sem baixar o `algs4.jar` e sem configurar o classpath. O código dos algoritmos fica intacto, o que mantém a solução fiel ao material da disciplina.

### 2.2 No programa: um `Main` próprio

As adaptações ao problema ficam todas em `src/Main.java`, sem tocar na biblioteca. Os trechos abaixo foram copiados do arquivo como ele está no repositório.

#### a) Importação das classes da algs4 pelo pacote adaptado

```java
import algs4.Edge;
import algs4.EdgeWeightedGraph;
import algs4.PrimMST;
```

No original, a importação seria `import edu.princeton.cs.algs4.PrimMST;`. Com o pacote renomeado (seção 2.1), as classes são importadas direto da pasta `src/algs4/` do repositório.

#### b) Construção do grafo completo a partir das coordenadas

```java
EdgeWeightedGraph graph = new EdgeWeightedGraph(n);

for (int i = 0; i < n; i++) {
    for (int j = i + 1; j < n; j++) {
        double dx = x[i] - x[j];
        double dy = y[i] - y[j];
        double distance = Math.sqrt(dx * dx + dy * dy);
        graph.addEdge(new Edge(i, j, distance));
    }
}
```

**Por que foi feita:** o construtor `EdgeWeightedGraph(In)` da algs4 lê um arquivo com as arestas já prontas, no formato `V`, `E` e depois uma linha `v w peso` por aresta. A entrada do problema, porém, traz pontos, não arestas. Por isso o grafo é criado vazio com `new EdgeWeightedGraph(n)` e preenchido com `addEdge`, gerando uma aresta para cada par `i < j`. O peso é a distância euclidiana, que representa o custo da ponte. Com `j` começando em `i + 1`, cada par entra uma única vez, num total de `N·(N−1)/2` arestas.

#### c) Cálculo da MST e saída

```java
PrimMST mst = new PrimMST(graph);
output.append(String.format(Locale.US, "%.10f%n", mst.weight()));
```

e, depois do laço de casos:

```java
System.out.print(output);
```

**Por que foi feita:**
- O problema pede só o custo total, então o código usa `mst.weight()` em vez de listar as arestas com `mst.edges()`.
- `Locale.US` garante o ponto decimal mesmo em máquinas configuradas em português, que imprimiriam `2,0000000000`.
- As 10 casas decimais atendem à tolerância de erro do enunciado.
- A saída é acumulada num `StringBuilder` e impressa uma única vez, o que evita muitas chamadas de escrita quando há muitos casos.

#### d) Leitura rápida com `FastScanner` no lugar de `StdIn`

```java
private static final class FastScanner {
    private static final int BUFFER_SIZE = 1 << 16;
    private final BufferedInputStream in = new BufferedInputStream(System.in);
    private final byte[] buffer = new byte[BUFFER_SIZE];
    private int ptr = 0;
    private int len = 0;

    private int read() throws IOException {
        if (ptr >= len) {
            len = in.read(buffer);
            ptr = 0;
            if (len <= 0) {
                return -1;
            }
        }
        return buffer[ptr++];
    }
```

```java
    double nextDouble() throws IOException {
        int c = skipWhitespace();
        int sign = 1;
        if (c == '-') {
            sign = -1;
            c = read();
        }

        long intPart = 0;
        while (c > ' ' && c != '.') {
            intPart = intPart * 10 + (c - '0');
            c = read();
        }

        double value = intPart;
        if (c == '.') {
            double place = 0.1;
            c = read();
            while (c > ' ') {
                value += (c - '0') * place;
                place *= 0.1;
                c = read();
            }
        }

        return value * sign;
    }
```

O uso no `main` fica assim:

```java
FastScanner scanner = new FastScanner();
int testCases = scanner.nextInt();
...
int n = scanner.nextInt();
x[i] = scanner.nextDouble();
y[i] = scanner.nextDouble();
```

**Por que foi feita:**
- O `StdIn` da algs4 usa `java.util.Scanner`, que é lento para entradas grandes. O `FastScanner` lê blocos de 64 KB (`1 << 16`) de bytes e converte os números à mão, o que é bem mais rápido no juiz online.
- O `FastScanner` interpreta sempre o `.` como separador decimal, sem depender do *locale* da máquina.
- O método `nextInt()`, omitido acima, segue a mesma lógica sem a parte decimal.

**Limitação conhecida (inferida pela leitura do código):** o `FastScanner` não aceita notação científica (`1e3`) nem sinal `+`. Isso só importa se a entrada do juiz usar esses formatos.
### 2.3 O que não foi alterado, e por quê

O código de `PrimMST`, `IndexMinPQ` e `EdgeWeightedGraph` foi mantido exatamente como no original. São implementações já testadas e de referência da disciplina. Mexer nelas poderia introduzir erros e afastaria a solução do material estudado.

---

## 3. Dependências diretas mantidas no repositório

Compilando só `src/Main.java` com `-sourcepath src`, o `javac` puxa exatamente estas **12 classes** da algs4. Elas formam o fecho de dependências da solução:

| Classe | Usada por | Motivo |
|---|---|---|
| `Edge` | `Main`, `EdgeWeightedGraph`, `PrimMST` | Representa a aresta (ponte). |
| `EdgeWeightedGraph` | `Main`, `PrimMST` | Representa o grafo. |
| `PrimMST` | `Main` | Calcula a MST. |
| `IndexMinPQ` | `PrimMST` | Fila de prioridade indexada (heap com `pq`, `qp`, `keys`). |
| `Bag` | `EdgeWeightedGraph` | Lista de adjacência. |
| `Queue` | `PrimMST` | Guarda as arestas da MST em `edges()`. |
| `UF` | `PrimMST` | Union-Find usado pela verificação `check()`. |
| `Stack` | `EdgeWeightedGraph` | Usado no construtor de cópia. |
| `In` | `EdgeWeightedGraph`, `PrimMST` | Leitura de arquivo, nos construtores e no `main` de teste. |
| `StdOut` | várias | Saída padrão da algs4. |
| `StdIn` | `In`, `StdOut` e outras | Entrada padrão da algs4. |
| `StdRandom` | `EdgeWeightedGraph` | Usado no construtor de grafo aleatório. |

Todas estão versionadas em `src/algs4/`. O repositório contém 73 arquivos da biblioteca. Os 61 restantes, como `KruskalMST`, `Digraph` e `FlowNetwork`, não entram na solução.

Os arquivos `.class` não são versionados: o `.gitignore` ignora `*.class`, `out/` e `bin/`. Com isso, o repositório guarda só código-fonte e não há nenhuma dependência externa, nem `.jar`, nem Maven, nem Gradle.

---

## 4. Execução reproduzível

### Ambiente usado no registro

| Item | Valor |
|---|---|
| Sistema | Linux (Ubuntu 24.04) |
| Java | OpenJDK 21.0.13.1 (`javac 21.0.13.1`) |
| Data do registro | 30/11/2026 |

O código usa apenas recursos padrão do Java. Qualquer JDK 11 ou mais recente deve funcionar, mas só o JDK 21 foi testado.

### Passos (a partir de um clone limpo, na raiz do repositório)

```bash
javac src/Main.java src/algs4/*.java
java -cp src Main < dados/casos-de-teste.txt
```

O `javac` mostra avisos (`Note: ... deprecated API` e `unchecked`) vindos de `In.java` e de outras classes da algs4. São avisos da própria biblioteca e não impedem a compilação.

### Entrada (`dados/casos-de-teste.txt`)

```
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

### Saída obtida

```
2.0000000000
168.0101570927
```

**Conferência do caso 1:** as três ilhas formam um "L" de lado 1. A MST usa as duas pontes de comprimento 1, então o total é 2.

**Conferência do caso 2:** as 9 pontes escolhidas pelo Prim foram 1-3 (6,71), 0-2 (18,79), 2-3 (23,09), 2-4 (6,40), 4-5 (25,71), 5-6 (18,03), 3-7 (37,00), 7-8 (6,32) e 8-9 (25,96). A soma é 168,0101570927.

### Verificações extras feitas

- **Asserções da algs4 ligadas.** Rodando com `java -ea`, o `PrimMST` executa o próprio `check()`. Esse método confirma que o resultado é uma floresta geradora e que satisfaz a condição de otimalidade por cortes. Não houve falha.
- **Comparação com Kruskal.** Em 200 instâncias aleatórias, com 1 a 60 ilhas e coordenadas entre −100 e 100, o peso do `PrimMST` coincidiu com o do `KruskalMST` da algs4 em todos os casos (diferença menor que 10⁻⁶). Esse teste foi feito com um programa auxiliar fora do repositório.
- **Casos de borda.** `N = 1` dá `0.0000000000`. Duas ilhas em (−1,5; 0) e (1,5; 4) dão `5.0000000000`.
V
---

## Complexidade

Para `N` ilhas, o grafo completo tem `E = N(N−1)/2` arestas.

- Construção do grafo: O(N²).
- Prim com heap binária indexada: O(E log V) = O(N² log N).
- Memória: O(N²). Cada aresta aparece em duas listas de adjacência.
