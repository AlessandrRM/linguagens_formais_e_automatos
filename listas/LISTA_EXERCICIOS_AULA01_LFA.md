# Lista de Exercícios — Aula 01

## Linguagens Formais e Autômatos

**Tema:** sintaxe, semântica e análise de código  
**Professor:** Murillo Edson de Carvalho Souza  
**Aluno(a):** Alessandro Ribeiro Moreira  
**Turma:** ENGCDM3B **Data:** 09/08/2026

---

## Objetivos

Ao concluir esta lista, você deverá ser capaz de:

- diferenciar sintaxe e semântica;
- reconhecer problemas de escrita, concordância e ordenação;
- classificar erros básicos em trechos de código;
- explicar como o contexto altera o significado;
- distinguir um erro detectado pelo compilador de um erro lógico;
- ordenar as etapas iniciais do processamento realizado por um compilador.

## Orientações

1. Leia cada enunciado com atenção.
2. Não apresente apenas a classificação: escreva uma justificativa curta.
3. Nos exemplos de programação, considere a seguinte pseudolinguagem:
   - `inteiro`, `real` e `lógico` representam tipos;
   - `:=` é o operador de atribuição;
   - variáveis precisam ser declaradas antes do uso;
   - a forma condicional é `se condição então comando`.
4. Quando mais de uma classificação for defensável, indique o critério utilizado.

> **Nota conceitual:** na língua natural, um problema como “vou corre” é mais precisamente um erro gramatical ou de forma verbal. Na análise de compiladores, **erro léxico** possui um sentido técnico: ocorre quando uma sequência de caracteres não pode ser reconhecida como um token válido.

---

## Exercício 1 — Classificação em linguagem natural

Classifique cada sentença utilizando uma das categorias:

- **A — Adequada:** construção sintaticamente adequada no português usual;
- **B — Problema sintático:** problema de ordem, concordância ou estrutura;
- **C — Problema de formação/escrita:** palavra escrita ou flexionada de forma inadequada para o contexto.

| Item | Sentença | Classificação | Justificativa |
|---:|---|:---:|---|
| 1 | “As flores são belas.” | A | Está com concordância adequada do verbo com o sujeito |
| 2 | “As flores é bela.” | B | Tem erro de concordância com o verbo, deveria ser são e belas deveria está no plural |
| 3 | “Vou corre hoje no parque.” | C | Falta o identificador de ação, o certo deveria ser "correr" |
| 4 | “Água bebeu José.” | C |  | Possui confusão dentro do contexto, por exemplo, a água não pode beber joão, mas joão pode beber água
| 5 | “O aluno acabou a prova.” | B | Falta um acento de crase no "a" antes de prova |

### Questões complementares

1. A sentença do item 4 é impossível em português ou apenas incomum na ordem mais frequente? Explique.

   **Resposta:**  
   A senteça está em um sentido incomum dentro da escrita. Não é algo possível dentro do contexto real.  
   ____________________________________________________________________________

2. Reescreva todas as sentenças problemáticas de maneira adequada ao português usual.

   **Resposta:**  
   As flores são belas
   As flores são belas  
   Vou correr hoje no parque
   José bebeu água
   O aluno acabou à prova
   ____________________________________________________________________________
---

## Exercício 2 — Sintaxe e semântica na programação

Analise os trechos abaixo. Classifique o problema predominante como:

- **S — Sintático:** a estrutura não segue a gramática da pseudolinguagem;
- **M — Semântico:** a estrutura pode ser reconhecida, mas seus elementos não são válidos ou compatíveis;
- **V — Válido:** não há erro considerando apenas as regras fornecidas.

> Alguns compiladores podem classificar determinadas situações em fases diferentes. Considere as regras da pseudolinguagem apresentadas no início da lista.

### Item 1

```text
45 := a;
```

Classificação: Sintático

Justificativa:  
Não segue o padrão de estrutura de uma pseudolinguagem de programação.  
____________________________________________________________________________

### Item 2

```text
então (a < 10) se;
```

Classificação: Sintático

Justificativa:  
Não segue o padrão de estrutura de uma pseudolinguagem de programação.  
____________________________________________________________________________

### Item 3

```text
inteiro soma;
soma := 4.5;
```

Classificação: Válido

Justificativa:  
Não apresenta erro de linguagem nem de sentido  
____________________________________________________________________________

### Item 4

```text
media := 10.0;
```

Considere que `media` não foi declarada anteriormente.

Classificação: Sintático

Justificativa:  
Não segue o padrão de estrutura de uma pseudolinguagem de programação.  
____________________________________________________________________________

### Item 5

```text
real media;
media := 10.0;
```

Classificação: Válido

Justificativa:  
A estrutura foi reconhecida dentro de um padrão. Possui sua declaração e logo após sua atribuição.  
____________________________________________________________________________

### Item 6

```text
se a < 10 então
    a := a + 1;
```

Considere que `a` foi declarada como inteira.

Classificação: Válido

Justificativa:  
A estrutura é valida e apresenta uma prática correta.  
____________________________________________________________________________

---

## Exercício 3 — Ambiguidade e contexto

Explique a classe gramatical e o significado da palavra destacada em cada frase.

### Caso A — “caminho”

1. “Eu **caminho** todos os dias.”
2. “O **caminho** é longo.”

**Explicação:**  
1. Caminho apresenta um sentido de verbo, ou seja, o ato de está caminhando.  
2. Aqui o caminho tem o sentido de ser uma estrada e a sua características.   
____________________________________________________________________________

### Caso B — “colher”

1. “Vou **colher** flores.”
2. “A **colher** caiu no chão.”

**Explicação:**  
1. A colher tem o sentido de retirar o resultado de algo.  
2. Aqui tem o sentido de um objeto, sendo o sujeito que sofreu da ação.  
____________________________________________________________________________

### Caso C — programação

Observe os trechos:

```text
inteiro soma;
soma := 10;
```

```text
função soma(inteiro a, inteiro b)
    retorne a + b;
fim
```

1. O que o nome `soma` representa em cada trecho?
2. Que informações o compilador precisa consultar para interpretar corretamente esse nome?

**Resposta:**  
1. No primeiro trecho é uma variável para armezenar valores que vão sendo somados dentro do sistema. 
Já a segunda opção, é responsável por juntar os valores quando é chamada.  
2.Se os tipos de valores batem entre si, se o valor que foi atribuído é um inteiro e se é possível 
somar dois inteiros dentro de um sistema.  
____________________________________________________________________________

### Debate

Por que um compilador precisa considerar declarações, tipos e escopos para decidir se um código está correto?

**Anotações:**  
Ele precisa para manter a segurança e a confiabilidade dentro de um sistema, evitando que algumas interpretações
possa acontecer de maneira errada. Isso garante uma estabilidade e minimiza os erros na aplicação.  
____________________________________________________________________________  
____________________________________________________________________________

---

## Exercício 4 — Validade e erros lógicos

Um aluno desenvolveu um programa para conceder **10% de aumento** ao salário de um funcionário. O código deveria multiplicar o salário por `1.1`, mas foi escrito assim:

```text
real salario;
real novoSalario;

novoSalario := salario * 11;
```

O programa é aceito pelo compilador e executado normalmente.

Responda:

1. O trecho está sintaticamente correto? Justifique.

   **Resposta:**  
   Sim, está correto. Tantos as declarações como na atribuições de valores.  
   __________________________________________________________________________

2. Há incompatibilidade de tipos ou uso de variável não declarada no trecho apresentado?

   **Resposta:**  
   Sim, o valor que está sendo multiplicado está errado, deveria estar sendo multiplicado por um 1.1 e não 11.  
   __________________________________________________________________________

3. O programa realiza o objetivo proposto? Justifique.

   **Resposta:**  
   Não, há um erro no valor multiplicativo, evitando que o resultado esteja certo.  
   __________________________________________________________________________

4. Classifique o problema como erro sintático, erro semântico estático ou erro lógico.

   **Resposta:**  
   Erro lógico, uma vez que o valor ficou mal interpretado pela pessoa que tentou resolver o problema.

5. Corrija a linha responsável pelo problema.

```text

novoSalario := salario * 1.1;

```

---

## Exercício 5 — Ordem de processamento

Organize as etapas abaixo na ordem didática mais comum de um compilador:

- análise semântica;
- análise léxica (*scanner*);
- análise sintática (*parser*).

### Parte A — Lista numerada

1. Léxica
2. Sintática
3. Semântica

### Parte B — O que cada etapa recebe e produz?

| Etapa | O que analisa? | Exemplo de problema detectado |
|---|---|---|
| Análise léxica | analisa os caracteres de forma individuais para formar uma palavra válida | int x = 10 @; |
| Análise sintática | analisa a estrutura e a ordem que as palavras foram formados | int = x 10; |
| Análise semântica | analisa o contexto de cada palavra e ver se está em um local adequado para seu uso | int x = "texto"; |

### Parte C — Fluxograma

Desenhe um fluxo contendo os seguintes elementos:

```text
Código-fonte → análise léxica → tokens → análise sintática → estrutura sintática
            → análise sintática → código validado para as próximas etapas
```

### Questão de reflexão

Por que a análise semântica normalmente depende dos resultados das análises léxica e sintática?

**Resposta:**  
Acredito que ela precisa ter as resposta dos dois para entender o contexto e 
ver se é valido uma ação que foi definida ou não dentro do sistema. Por exemplo
atribuir 'aaa' em um inteiro, ele veria que está certo na léxica e na sintática, mas
seu contexto não é válido.   
____________________________________________________________________________  
____________________________________________________________________________

---

## Desafio opcional — Crie seus próprios exemplos

Crie três pequenos exemplos:

1. uma frase ou código com problema de escrita/tokenização;
   10 := $; -> (Léxica) pois não existe esse caractere ou significado dentro da linguagem
2. uma construção com erro sintático;
   Inteiro = aaa -> (Semântico) pois tem diferença entre os tipos 
3. um programa sintaticamente válido, mas com erro lógico.
 função soma(int a, int b)  ->(Lógico) pois há um sinal errado para o nome da função
      soma = a-b;
      return soma;
Para cada exemplo, apresente a classificação e a justificativa.

---

## Síntese

Complete:

- **Léxico** está relacionado a caracteres individuais.
- **Sintaxe** está relacionada a estrutura e a ordem.
- **Semântica** está relacionada a significado e o contexto.
- **Erro lógico** ocorre quando um problema é mal interpretado.

