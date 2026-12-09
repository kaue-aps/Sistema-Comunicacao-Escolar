# Sistema-Comunicacao-Escolar

> **Trabalho Prático 1 — Modelagem e Projeto de Banco de Dados**

## 🏛️ Identificação Institucional

* **Instituição:** Universidade Federal do Cariri (UFCA)
* **Centro:** Centro de Ciência e Tecnologia (CCT)
* **Curso:** Bacharelado em Engenharia de Software
* **Disciplina:** Banco de Dados
* **Professor:** Dr. Rafael Will M. de Araujo
* **Período:** 2026.2

---

## 🎯 Descrição e Objetivos do Trabalho

**Questão de Pesquisa (Tema 02):**  
> *"Como um sistema poderia melhorar a comunicação entre estudantes,
professores e a instituição de ensino?"*

**Descrição:**  
O projeto consiste na modelagem completa de um banco de dados relacional para um **ecossistema de comunicação universitária**. O sistema visa centralizar e padronizar o fluxo de informações entre estudantes, docentes e setores institucionais (coordenações de curso, centros acadêmicos e direção), reunindo em um único canal oficial comunicados, alterações de rotina, materiais de aula, entregáveis e um fórum estruturado de dúvidas por turma.

**Objetivos Específicos:**
* Extrair os requisitos de informação do domínio escolhido;
* Construir o Modelo Entidade-Relacionamento (MER) e o Diagrama Entidade-Relacionamento (DER);
* Mapear o modelo conceitual para o Esquema Relacional completo com chaves e restrições;
* Aplicar o processo de normalização até a Terceira Forma Normal (3FN), justificando com base nas Dependências Funcionais (DFs).

---

## 📌 Contexto e Escopo do Domínio

Na maioria das universidades, a divulgação de avisos, materiais didáticos, prazos de avaliações e mudanças na rotina acadêmica costuma ocorrer de maneira espalhada entre e-mails, grupos de Whatsapp, Instagram e diferentes ambientes virtuais. Essa fragmentação faz com que estudantes percam prazos importantes ou desconheçam alterações de última hora, ao mesmo tempo em que obriga docentes e coordenações a repetirem as mesmas orientações diversas vezes.

Para solucionar esse cenário, o escopo deste banco de dados abrange:
* **Gestão Unificada de Atores:** Diferenciação clara entre Estudantes, Docentes e Setores Institucionais por meio de uma estrutura de generalização/especialização;
* **Rastreabilidade de Comunicação:** Publicação de comunicados oficiais, avisos urgentes de alteração de rotina e materiais de aula vinculados a anexos, com controle de confirmação de leitura pelos estudantes;
* **Acompanhamento de Entregáveis e Dúvidas:** Controle de prazos e submissões de atividades avaliativas por turma, além de uma central de dúvidas compartilhadas onde as respostas dos docentes ficam acessíveis a todos os alunos matriculados.

---

## 📂 Documentação do Projeto

Toda a especificação técnica, diagramas, esquema relacional, normalização, amostra de dados e consultas está documentada no arquivo principal de modelagem:

* 📄 **[Acessar a Modelagem Completa do Banco de Dados (`tp1/modelagem.md`)](./tp1/modelagem.md)**

---

## 👥 Integrantes da Equipe

| Nome Completo | GitHub | Principais Responsabilidades |
| :--- | :--- | :--- |
| Alysson Davi Sampaio Silva | [@AlyssonDaviss](https://github.com/AlyssonDaviss) | Esquema Relacional, Diagrama DER, e Consultas em Linguagem Natural |
| Emanuel Hilley Alves Oliveira | [@emanuelhilley](https://github.com/emanuelhilley) | Identificação das DFs, Normalização (1FN–3FN) e Revisão Final do `tp1/modelagem.md` |
| Kauê Aparecido de Oliveira Silva | [@kaue-aps](https://github.com/kaue-aps) | Requisitos, MER textual, Verificação de Coerência (MER-DER) e Gestão do Repositório |
| Miguel Macêdo Ferreira | [@MiguelMF0435](https://github.com/MiguelMF0435) | Diagrama (MER) e Amostra Mínima de Dados |

A realização dos trabalhos inicialmente foi realizada em branches separadas, uma para cada integrante, buscando evitar conflitos ao editar o mesmo arquivo. Buscou-se evitar a edição das branches que não pertenciam ao integrante, exceto na etapa final do projeto, quando foram necessários ajustes pontuais pelo membro Kauê para posterior integração na `main branch`
