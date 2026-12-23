# Curso Notebook: Modelagem de Sistemas Orientados a Objetos com UML

## Tema e objetivo
> Documentar e estruturar os fundamentos do paradigma de Orientação a Objetos e da modelagem de sistemas com UML (Unified Modeling Language), organizando conceitos, diagramas, relacionamentos e boas práticas de arquitetura de software para consulta e estudo contínuo.

## Notebook compartilhado
Acesse o notebook completo e interativo no link abaixo:
- [Abrir Segundo Cérebro no Notebook](https://notebook.google.com/notebook/9681bced-243a-4cf8-a41e-92824cdb5ee0)

## Fontes utilizadas e confiabilidade

| Fonte | Tipo | Por que confio nessa fonte |
| :--- | :--- | :--- |
| [Guia de Estudo.pdf](materiais/Guia%20de%20Estudo.pdf) | Guia de estudo (PDF, 5 páginas) | Sintetiza de forma estruturada os fundamentos de OO, UML, Análise de Robustez (Ivar Jacobson), questionário de compreensão, questões em ensaio e glossário técnico[cite: 1, 2, 3, 4, 5]. |
| [Slides.pdf](materiais/Slides.pdf) | Apresentação de slides (PDF, 15 páginas) | Dossiê técnico visual gerado pelo notebook cobrindo paradigmas, os 4 pilares da OO, visões da UML, Casos de Uso, Diagrama de Classes, padrão BCE, Diagramas de Sequência, Estados, Atividades, Design by Contract e persistência relacional[cite: 10, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24]. |
| [Mapa Mental.jpg](materiais/Mapa%20Mental.jpg) | Mapa mental (Imagem) | Visão panorâmica e hierárquica dos tópicos centrais da disciplina e suas ramificações[cite: 6]. |

## Diretriz de comportamento do notebook
Para manter as explicações claras, didáticas e acessíveis, configurei a seguinte diretriz no notebook:

> Comporte-se como um pesquisador explicando o conteúdo para alguém que esteja iniciando dentro da área.

## Perguntas, respostas e citações das fontes

### 1. Quais são os principais diagramas utilizados na UML?
- **Resposta resumida:** Na UML 2.0 existem 13 diagramas divididos principalmente em **Diagramas Estruturais** (visão estática) e **Diagramas Comportamentais** (visão dinâmica). Como cada diagrama captura apenas uma perspectiva parcial do sistema, eles se complementam para representá-lo de forma consistente. Os principais na análise e modelagem são:
  - **Análise e Modelagem Principal:** Diagrama de Casos de Uso (DCU), Diagrama de Classes, Diagramas de Interação (Sequência e Colaboração/Comunicação), Diagrama de Transições de Estados (DTE) e Diagrama de Atividades.
  - **Estruturais e Arquiteturais:** Diagrama de Objetos, Componentes, Pacotes e Implantação.
  - **Introduzidos na UML 2.0:** Estrutura Composta, Temporização e Visão Geral da Interação.
- **Fonte(s) citada(s):** Fontes internas do notebook com citações numeradas `[1]` a `[20]` diretamente na resposta (como evidenciado no print abaixo)[cite: 7].
- **Evidência visual:**
  ![Print da Pergunta 1 com citações](prints/Questão%201.jpg)

### 2. Como funciona o Diagrama de Classes?
- **Resposta resumida:** É o diagrama mais rico em notação da UML e representa a estrutura estática do sistema, acompanhando o projeto desde a análise até o detalhamento técnico. Ele se apoia em dois pilares:
  - **Representação das classes:** caixas retangulares com até três compartimentos — **Nome** (singular, iniciais maiúsculas; em itálico se for classe abstrata), **Atributos** (dados armazenados) e **Operações** (ações compartilhadas pelos objetos).
  - **Relacionamentos:** **Associação** (com multiplicidade, nome, papéis, reflexiva, classe associativa e n-ária), **Agregação e Composição** (todo-parte, losango branco e negro), **Generalização/Especialização (Herança)** (triângulo vazio apontando para a superclasse) e **Dependência**.
- **Fonte(s) citada(s):** Fontes internas do notebook com citações numeradas `[1]` a `[30]` diretamente na resposta (como evidenciado no print abaixo)[cite: 8].
- **Evidência visual:**
  ![Print da Pergunta 2 com citações](prints/Questão%202.jpg)

### 3. Quais são as diferenças entre agregação e composição?
- **Resposta resumida:** Ambas são associações especiais todo-parte assimétricas que propagam comportamento do todo para as partes, mas diferem em três pontos principais:

| Critério | Agregação | Composição |
| :--- | :--- | :--- |
| **Dependência de existência** | As partes continuam existindo se o todo for destruído (ex.: `Equipe` e `Jogador`). | As partes deixam de existir se o todo for destruído (ex.: `Pedido` e `ItemPedido`). |
| **Compartilhamento** | Compartilhada (uma parte pode pertencer a vários todos). | Não compartilhada (cada parte pertence a um único todo). |
| **Notação gráfica** | Losango branco no lado do todo. | Losango negro no lado do todo. |

- **Fonte(s) citada(s):** Fontes internas do notebook com citações numeradas `[1]` a `[9]` diretamente na resposta (como evidenciado no print abaixo)[cite: 9].
- **Evidência visual:**
  ![Print da Pergunta 3 com citações](prints/Questão%203.jpg)

## Materiais complementares
- **Guia de Estudo (PDF):** [Guia de Estudo.pdf](materiais/Guia%20de%20Estudo.pdf)[cite: 1]
- **Apresentação de Slides (PDF):** [Slides.pdf](materiais/Slides.pdf)[cite: 10]
- **Mapa Mental (Imagem):** [Mapa Mental.jpg](materiais/Mapa%20Mental.jpg)[cite: 6]