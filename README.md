# Letramento em Dados

Essa é uma iniciativa do **PyAnalytics**, projeto de extensão da UFSC - Campus Araranguá, em especial da frente de **Extensão e Letramento em Dados**, que tem como objetivo levar a cultura de dados para estudantes do ensino médio das escolas públicas de Araranguá, desenvolvendo o pensamento crítico sobre informação e o uso de ferramentas analíticas para entender a própria realidade.

O produto final deste projeto consiste em uma trilha de conteúdos com **seis módulos**, cada um acompanhado de uma apostila, atividades práticas e bases de dados para exercícios. Os conteúdos vão desde o que é um dado até a criação de um modelo simples de **Inteligência Artificial**, passando por obtenção, limpeza, análise, visualização e proteção de dados.

A seguir serão apresentados em detalhes os Objetivos, a Metodologia e o Desenvolvimento do projeto, desde as primeiras oficinas em **2024** até a retomada em **2026**.

## Objetivo do Projeto

O objetivo do projeto é promover o **letramento em dados** entre jovens, ajudando-os a ler, questionar e usar dados no seu dia a dia. Isso inclui:

- **Estudantes do ensino médio:** compreender como os dados são gerados, tratados e analisados, reconhecer informações confiáveis e proteger os próprios dados.
- **Professores e escolas:** oferecer material didático gratuito e alinhado à BNCC Computação, pronto para ser aplicado em sala de aula.
- **Comunidade de Araranguá:** aproximar a população dos dados públicos do município e do uso de evidências na tomada de decisão.

## Metodologia

### As oficinas de 2024

O projeto começou em 2024, com oficinas presenciais em escolas públicas de Araranguá. Usando a **metodologia Scrum**, os **estudantes participantes do projeto** se reuniam semanalmente para discutir e construir um material sólido para as oficinas, o que culminou em um conjunto de slides organizado em seis blocos:

1. Conceituação — o que é um dado
2. Geração de dados
3. Proteção de dados
4. Utilização de dados
5. Como trabalhar com dados
6. Inteligência Artificial

Os slides partiam de exemplos próximos dos alunos, como o número "22", que só ganha sentido com contexto; os dados gerados por WhatsApp, Netflix e Spotify; a Lei de Acesso à Informação e o Portal da Transparência de Araranguá; golpes digitais, senhas e LGPD. A atividade prática usava dados das eleições municipais de 2024.

### Análise de Resultados

A experiência de 2024 resultou nos seguintes pontos:

- Os exemplos do cotidiano funcionaram bem para engajar os alunos;
- O material era genérico e **não estava ligado ao currículo oficial** que as escolas seguem;
- Faltavam apostilas de apoio para o aluno revisar e para o professor reaplicar a oficina.

---

## Desenvolvimento

### A retomada em 2026

A partir dessa avaliação, em 2026 o material foi revisto do zero, tendo como referência as habilidades e competências previstas na **BNCC Computação para o Ensino Médio**. Foi desenvolvida uma matriz de alinhamento com as habilidades da BNCC relacionadas à compreensão e a utilização de dados e o material das oficinas já desenvolvido em 2024. Isso permitiu indificar, módulo a módulo, o que manter, o que completar e o que criar. As principais mudanças foram:

- **Apostilas para cada módulo:** além dos slides para as oficinas, foram construídas apostilas. Todas seguem o mesmo molde: apresentação, objetivos, box de alinhamento à BNCC, teoria, glossário, atividade prática, quiz de **4 questões** com gabarito e referências.
- **Trilha reorganizada:** os módulos seguem o caminho real de quem trabalha com dados: entender, obter, tratar, analisar, proteger e prever.
- **Fusão de módulos:** Geração e Utilização de dados passaram a formar um único módulo, Obtenção e Avaliação.
- **Limpeza com módulo próprio:** o Pré-processamento saiu de dentro da análise e ganhou espaço dedicado.
- **IA na prática:** o antigo módulo teórico de IA deu lugar a um módulo em que os alunos treinam um modelo de previsão.

Os detalhes de cada módulo podem ser encontrados na sua respectiva pasta do repositório, onde estão:

- A apostila do módulo;
- As habilidades da BNCC trabalhadas;
- A atividade prática e os materiais de apoio.

Abaixo estão os módulos da trilha e as habilidades da BNCC que cada um trabalha. Clique no tema para abrir a pasta do módulo:

| Módulo | Tema | Habilidades BNCC |
|--------|------|------------------|
| I | [Dados: conceitos, tipos e estrutura](modulo-1-dados-conceitos/) | EM13CO13 |
| II | [Obtenção e Avaliação de Dados](modulo-2-obtencao-avaliacao/) | EM13CO12, EM13CO14 |
| III | [Pré-processamento de Dados](modulo-3-pre-processamento/) | EM13CO12 |
| IV | [Análise e Visualização](modulo-4-analise-visualizacao/) | EM13CO12, EM13CO21 |
| V | [Segurança, Privacidade e Direito Digital](modulo-5-seguranca-privacidade/) | EM13CO08, EM13CO26 |
| VI | [Modelagem e Previsão](modulo-6-modelagem-previsao/) | EM13CO11, EM13CO10 |

Cada pasta tem um README com o resumo do módulo, os objetivos e a explicação de como ele trabalha cada habilidade da BNCC. O documento completo da BNCC Computação e o mapeamento das habilidades do projeto estão na pasta [bncc](bncc/).

### Ferramentas utilizadas

As oficinas usam ferramentas gratuitas e acessíveis, a maioria disponível direto no navegador:

- **Planilhas:** Google Sheets para tratar e analisar os dados, com Excel e LibreOffice Calc como alternativas.
- **Looker Studio:** para criar gráficos e montar dashboards.
- **Python no Google Colab:** apenas no Módulo VI, por meio de um notebook pronto que os alunos executam célula a célula, **sem precisar programar**.

### Materiais de apoio

- **Base de treino de limpeza (Módulo III):** pesquisa fictícia com 20 estudantes de Araranguá, em uma planilha com duas abas — *Pesquisa (suja)*, para os alunos limparem, e *Cópia Limpa*, que serve de gabarito. Os problemas são propositais: duplicados, campos vazios, "SC" e "Santa Catarina", espaços extras, uma idade de 150 anos e números guardados como texto.
- **Apêndice de limpeza no Google Sheets (Módulo III):** guia passo a passo para o aluno praticar sozinho.
- **Modelo de IA (Módulo VI):** notebook que treina uma árvore de decisão para prever se um aluno "passou" ou "não passou" a partir de horas de estudo, frequência e horas de sono, com uma base de 200 alunos fictícios. A precisão fica em torno de 75% — propositalmente, para discutir que **todo modelo erra**.

> **Todos os dados pessoais usados nos materiais são fictícios.**

Sinta-se à vontade para explorar o repositório, usar o material nas suas aulas, contribuir com sugestões ou reportar problemas.

**Equipe PyAnalytics**
