# Algoritmo e Pensamento Computacional

Exercícios de lógica de programação, organizados por aula e acompanhados de materiais de estudo.

![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)
![Estudos acadêmicos](https://img.shields.io/badge/Estudos-acad%C3%AAmicos-334155?style=flat)

[Aulas](#aulas) · [Catálogo](docs/CATALOGO_DE_EXERCICIOS.md) · [Exemplos](#exemplos) · [Como executar](#como-executar) · [Materiais](#materiais)

## Sobre o repositório

Sou **Gabriel Conti Araújo** e reúno aqui os exercícios desenvolvidos na disciplina de **Algoritmo e Pensamento Computacional**. Os registros começam na **Aula 2**, com meu primeiro contato com C, e acompanham a evolução dos estudos de entrada e saída até estruturas de decisão, repetição e vetores.

O objetivo é desenvolver o raciocínio lógico, consolidar a sintaxe da linguagem e praticar com atividades de aula, listas para casa e exercícios extras. A linguagem principal dos exemplos é **C**; parte dos primeiros exercícios está salva em arquivos `.cpp`.

## Aulas

| Pasta | Conteúdo encontrado | Por onde começar |
| --- | --- | --- |
| [Aula 2](Aula%202/) | Tipos básicos, variáveis, `printf`, `scanf`, área e perímetro. | [Leitura de dados](Aula%202/main.cpp) · [Cálculo do jardim](Aula%202/main2.cpp) |
| [Aula 3](Aula%203/) | Operadores aritméticos, relacionais e lógicos; soma, conversão de horários e consumo de energia. | [Operadores](Aula%203/main.cpp) · [Conversão para minutos](Aula%203/main3.cpp) |
| [Aula 4](Aula%204/) | Cálculos com valores reais: IMC, área, médias e distância entre pontos. | [Média ponderada](Aula%204/main4.c) · [Distância entre pontos](Aula%204/main5.c) |
| [Aula 5](Aula%205/) | Condicionais, `switch`, comparações, cálculos e uma lista de 23 exercícios para casa. | [Bônus e comissão](Aula%205/main.c) · [Lista para casa](Aula%205/Exercicios-para-casa/) |
| [Aula 6](Aula%206/) | Pasta reservada; ainda sem código de exercícios. | — |
| [Aula 7](Aula%207/Exercicios-Blackboard/) | Dez exercícios do Blackboard com `for`, `while`, `do...while`, contadores e acumuladores. | [Tabuada](Aula%207/Exercicios-Blackboard/quest4.c) · [Soma de 1 até N](Aula%207/Exercicios-Blackboard/quest5.c) |
| [Aula 8](Aula%208/) | Vetores, leitura de salários, médias e dez exercícios de revisão. | [Leitura de um vetor](Aula%208/exerc1.c) · [Salários e média](Aula%208/exerc3.c) |
| [Aula 9](Aula%209/) | Estrutura inicial; `exerc1.c` ainda está vazio. | — |
| [Exercícios extras](Exercicio-extras/) | Cadastro simples, conversão de idade de um cão e média de notas. | [Abrir os exercícios](Exercicio-extras/) |

Consulte o **[catálogo de exercícios](docs/CATALOGO_DE_EXERCICIOS.md)** para abrir cada atividade da lista para casa da Aula 5 e comparar as listas de repetição e revisão das Aulas 7 e 8.

## Exemplos

Uma seleção para explorar os conceitos na prática:

| Conceito | Programa | O que observar |
| --- | --- | --- |
| Entrada, saída e operações | [Área e perímetro de um jardim](Aula%202/main2.cpp) | Leitura de medidas e uso de variáveis reais. |
| Decisões | [Bônus e comissão](Aula%205/main.c) | Seleção de percentuais com `if` e `else if`. |
| Repetição | [Tabuada](Aula%207/Exercicios-Blackboard/quest4.c) | Construção dos resultados com um laço `for`. |
| Vetores | [Salários e média](Aula%208/exerc3.c) | Armazenamento, cálculo da média e comparação dos elementos. |
| Menu de opções | [Tipos de média](Aula%205/Exercicios-para-casa/exerc24.c) | Seleção de uma fórmula com `switch`. |

## Como executar

É necessário um compilador C/C++, como GCC/G++, disponível no terminal. Cada exercício tem sua própria função `main`: **compile um arquivo de cada vez**.

### 1. Baixe o repositório

```bash
git clone https://github.com/Contiaraujo/Algoritmo-e-Pensamento-Computacional.git
cd Algoritmo-e-Pensamento-Computacional
```

### 2. Compile um exercício em C

Na raiz do repositório:

```bash
mkdir -p build
gcc -std=c11 -Wall -Wextra "Aula 7/Exercicios-Blackboard/quest4.c" -o build/tabuada
./build/tabuada
```

Ao informar `7`, esse exemplo imprime a tabuada de `7 x 0 = 0` até `7 x 10 = 70`.

### 3. Para arquivos `.cpp`

```bash
g++ -std=c++17 -Wall -Wextra "Aula 2/main2.cpp" -o build/jardim
./build/jardim
```

Com comprimento `4` e largura `3`, o programa calcula perímetro `14` e área `12`.

<details>
<summary>Windows e exercícios que usam funções matemáticas</summary>

**Windows, com GCC/MinGW disponível no terminal:**

```powershell
New-Item -ItemType Directory -Force -Path build | Out-Null
gcc -std=c11 -Wall -Wextra "Aula 7/Exercicios-Blackboard/quest4.c" -o build/tabuada.exe
.\build\tabuada.exe
```

**Funções matemáticas:** exemplos como [distância entre pontos](Aula%204/main5.c) e [equação do segundo grau](Aula%205/Exercicios-para-casa/exerc11.c) usam `math.h`. No GCC/Linux, vincule a biblioteca matemática com `-lm`:

```bash
gcc -std=c11 -Wall -Wextra "Aula 4/main5.c" -lm -o build/distancia
./build/distancia
```

Os comandos usam a pasta `build` para guardar os executáveis. As aspas nos caminhos são necessárias porque as pastas das aulas têm espaços no nome. Os exemplos usam entrada pelo terminal; informe números decimais com ponto, como `1.75`.

</details>

## Materiais

| Material versionado | Arquivo |
| --- | --- |
| Aula 2 | [Aula02_APC_NM.pdf](Aula%202/Aula02_APC_NM.pdf) |
| Aula 3 | [Aula03_APC_NM.pdf](Aula%203/Aula03_APC_NM.pdf) |
| Material presente na pasta da Aula 4 | [Aula03_APC_NM.pdf](Aula%204/Aula03_APC_NM.pdf) |

## Estado dos estudos

Este é um registro de aprendizagem. Os arquivos preservam as soluções desenvolvidas durante as aulas e podem conter avisos de compilação, casos ainda não tratados ou pontos de revisão. As pastas da Aula 6 e da Aula 9 ainda não têm exercícios implementados.

<details>
<summary>Pontos de revisão já identificados</summary>

- [Aula 4/main2.c](Aula%204/main2.c) e [Aula 4/main3.c](Aula%204/main3.c): revisar a correspondência entre tipos de variáveis e formatos de `scanf`/`printf`.
- [Aula 5/exerc15.c](Aula%205/Exercicios-para-casa/exerc15.c) e [Aula 8/exerc2.c](Aula%208/exerc2.c): revisar a inicialização de valores antes dos cálculos.
- [Extra 2](Exercicio-extras/exer2.cpp) e [Extra 3](Exercicio-extras/exer3.cpp): a função `main` está sem tipo de retorno explícito, o que pode impedir a compilação em C++ estrito.
- [Aula 9/exerc1.c](Aula%209/exerc1.c): arquivo ainda vazio.

Esses pontos orientam futuras revisões; não representam uma validação completa de todas as soluções.

</details>

---

**Gabriel Conti Araújo** · [Perfil no GitHub](https://github.com/Contiaraujo) · [Estudos de Desenvolvimento Front-End](https://github.com/Contiaraujo/Desenvolvimento_Front-End)
