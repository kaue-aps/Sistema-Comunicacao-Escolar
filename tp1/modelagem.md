
# Modelagem do Banco de Dados — [Sistema de Comunicação Escolar]

> **Documentação Técnica — Trabalho Prático 1 (Banco de Dados - UFCA)**

## Sumário

1. [Especificação dos Requisitos e Modelo Conceitual](#1-especificação-dos-requisitos-e-modelo-conceitual)
   
   1.1. [Descrição do Minimundo e Regras de Negócio](#11-descrição-do-minimundo-e-regras-de-negócio)
   
   1.2. [Mapa do Domínio](#12-mapa-do-domínio)

   1.3. [Requisitos Funcionais de Dados](#13-requisitos-funcionais-de-dados)

2. [Modelo Entidade-Relacionamento (MER)](#2-modelo-entidade-relacionamento-mer)
   
   2.1. [Entidades e Atributos](#21-entidades-e-atributos)
   
   2.2. [Relacionamentos, Cardinalidades e Papéis](#22-relacionamentos-cardinalidades-e-papéis)
   
   2.3. [Entidade Fraca e Hierarquia](#23-entidade-fraca-e-hierarquia-generalizaçãoespecialização)
   
   2.4. [Modelagem ER (Notação Chen)](#24-modelagem-er-notação-chen)

3. [Diagrama Entidade-Relacionamento (DER)](#3-diagrama-entidade-relacionamento-der)
   
   3.1. [Diagrama (Crow's Foot)](#31-diagrama-notação-crows-foot)
   
   3.2. [Checklist de Coerência MER ↔ DER](#32-checklist-de-coerência-mer--der)

4. [Esquema Relacional](#4-esquema-relacional)
   
   4.1. [Mapeamento das Tabelas, Colunas e Chaves (PK/FK)](#41-mapeamento-das-tabelas-colunas-e-chaves-pkfk)
   
   4.2. [Justificativa da Estratégia de Mapeamento](#42-justificativa-da-estratégia-de-mapeamento-entidade-fraca--hierarquia)

5. [Normalização (1FN → 2FN → 3FN)](#5-normalização-1fn--2fn--3fn)
   
   5.1. [Levantamento das Dependências Funcionais (DFs)](#51-levantamento-das-dependências-funcionais-dfs)
   
   5.2. [Aplicação e Justificativa (1FN, 2FN e 3FN)](#52-aplicação-e-justificativa-1fn-2fn-e-3fn)
   
   5.3. [Conformidade Geral com a Terceira Forma Normal (3FN)](#53-conformidade-geral-com-a-terceira-forma-normal-3fn)

6. [Amostra Mínima de Dados](#6-amostra-mínima-de-dados)
    
   6.1. [Instâncias das Tabelas](#61-instâncias-das-tabelas-5-a-10-tuplas-relevantes)

7. [Consultas em Linguagem Natural](#7-consultas-em-linguagem-natural)
    
   7.1. [Perguntas de Negócio Respondidas pelo Banco](#71-perguntas-de-negócio-respondidas-pelo-banco-3-a-5-consultas)                                     


---

## 1. Especificação dos Requisitos e Modelo Conceitual

> [Ir para próxima seção](#2-modelo-entidade-relacionamento-mer)

### 1.1. Descrição do Minimundo e Regras de Negócio

Em instituições de ensino, a comunicação entre estudantes, docentes e setores administrativos costuma ocorrer de forma fragmentada por meio de **múltiplos canais informais e formais** (e-mails, grupos de WhatsApp, redes sociais como Instagram, murais e ambientes virtuais distintos). Como consequência dessa dispersão, estudantes frequentemente perdem prazos de entrega de trabalhos, deixam de acessar materiais de aula ou desconhecem alterações importantes na rotina acadêmica (como mudanças de sala ou cancelamentos de aula), enquanto docentes e coordenações precisam repetir as mesmas orientações diversas vezes.

O sistema proposto visa centralizar e padronizar a comunicação institucional e acadêmica, oferecendo um canal oficial unificado para divulgação de comunicados, materiais de aula, prazos de entregáveis e esclarecimento público de dúvidas por turma.

**Principais Regras de Negócio (RN):**
* **RN01 — Perfis de Usuários:** Todo usuário possui um e-mail institucional único e pertence a exatamente uma das três categorias: Estudante, Docente ou Setor Institucional (ex.: Coordenação de Curso, Centro Acadêmico, Direção/Administração).
* **RN02 — Estrutura Acadêmica:** Cada Centro Acadêmico vincula diversos Cursos, e cada Curso possui diversas Disciplinas em sua estrutura curricular.
* **RN03 — Turmas Semestrais:** Uma Disciplina pode ser ofertada em diferentes Turmas a cada semestre letivo, podendo ser ministrada por um ou mais Docentes e cursada por vários Estudantes matriculados.
* **RN04 — Publicações Oficiais e Materiais:** Docentes e Setores Institucionais publicam conteúdos classificados como *Comunicado Oficial*, *Alteração de Rotina* ou *Material de Aula*. Publicações de setores têm alcance institucional ou por curso, enquanto materiais e avisos de aula são direcionados a uma Turma específica.
* **RN05 — Confirmação de Leitura:** Para combater a desinformação sobre avisos críticos e alterações de rotina, o sistema registra quando cada Estudante visualiza/confirma a leitura de uma Publicação.
* **RN06 — Entregáveis (Atividades Avaliativas):** Docentes cadastram Entregáveis vinculados a uma Turma com data limite de entrega, aos quais os Estudantes matriculados submetem suas resoluções.
* **RN07 — Central de Dúvidas Compartilhadas:** Estudantes podem registrar Dúvidas vinculadas a uma Turma; uma vez respondida pelo Docente responsável, a dúvida e sua resposta ficam visíveis para todos os alunos da turma, evitando perguntas repetidas.
* **RN08 — Anexos Dependentes:** Toda Publicação pode conter um ou mais Anexos (PDFs, slides, listas de exercícios), os quais dependem integralmente da existência da publicação correspondente.

### 1.2. Mapa do domínio

```mermaid
flowchart TB
    subgraph Pessoas
        USUARIO
        ESTUDANTE
        DOCENTE
        SETOR_INSTITUCIONAL
    end

    subgraph Estrutura_Academica["Estrutura acadêmica"]
        CURSO
        DISCIPLINA
        TURMA
    end

    subgraph Comunicacao["Comunicação e Atividades"]
        PUBLICACAO
        ANEXO
        ENTREGAVEL
        DUVIDA
    end
```

### 1.3. Requisitos Funcionais de Dados

* **RF01:** Gerenciar o cadastro unificado de usuários da instituição (Estudantes, Docentes e Setores Institucionais).
* **RF02:** Manter a estrutura organizacional (Centros Acadêmicos, Cursos, Disciplinas e Turmas).
* **RF03:** Controlar a matrícula de estudantes nas turmas e a vinculação dos docentes que ministram cada turma.
* **RF04:** Permitir a postagem de comunicados oficiais, avisos de alteração de rotina e materiais de aula, registrando a confirmação de leitura pelos estudantes.
* **RF05:** Gerenciar a criação de entregáveis pelos docentes e o registro das entregas/submissões realizadas pelos estudantes.
* **RF06:** Disponibilizar um registro estruturado de dúvidas dos estudantes e respostas dos docentes por turma, além do armazenamento de anexos vinculados às publicações.

---

## 2. Modelo Entidade-Relacionamento (MER)

> [Ir para próxima seção](#3-diagrama-entidade-relacionamento-der) - [Voltar para seção anterior](#1-especificação-dos-requisitos-e-modelo-conceitual)

### 2.1. Entidades e Atributos

O modelo conceitual possui **11 entidades** (superando o mínimo obrigatório de 8 entidades), detalhadas abaixo com seus identificadores (sublinhados/em negrito) e demais atributos:

1. **`USUARIO` (Superclasse / Generalização):**
   * **<u>`id_usuario`</u>** (identificador único)
   * `nome`
   * `email_institucional` (único)
   * `data_cadastro`
2. **`ESTUDANTE` (Subclasse de `USUARIO`):**
   * `matricula_discente` (único)
   * `data_nascimento`
   * `semestre_ingresso`
3. **`DOCENTE` (Subclasse de `USUARIO`):**
   * `matricula_funcional` (único)
   * `area_atuacao`
4. **`SETOR_INSTITUCIONAL` (Subclasse de `USUARIO`):**
   * `sigla_setor` (único)
   * `tipo_setor` (Administração, Coordenação de Curso, Centro Acadêmico, Reitoria)
   * `telefone_contato` *(multivalorado)*
5. **`CURSO`:**
   * **<u>`id_curso`</u>** (identificador único)
   * `nome_curso`
   * `turno`
   * `carga_horaria_total`
6. **`DISCIPLINA`:**
   * **<u>`id_disciplina`</u>** (identificador único)
   * `nome_disciplina`
   * `carga_horaria`
7. **`TURMA`:**
   * **<u>`id_turma`</u>** (identificador único)
   * `codigo_turma` 
   * `semestre_letivo` (ex.: `2026.2`)
   * `sala`
   * `horario`
8. **`PUBLICACAO` (Comunicados, Avisos de Rotina e Materiais):**
   * **<u>`id_publicacao`</u>** (identificador único)
   * `titulo`
   * `mensagem`
   * `tipo_publicacao` (Comunicado Oficial, Alteração de Rotina, Material de Aula)
   * `data_postagem`
   * `prioridade` (Normal, Urgente)
9. **`ENTREGAVEL` (Atividades e Trabalhos):**
    * **<u>`id_entregavel`</u>** (identificador único)
    * `titulo`
    * `descricao`
    * `tipo_entregavel` (Trabalho, Lista, Projeto, Seminário)
    * `data_postagem`
    * `data_limite`
10. **`DUVIDA` (Perguntas e Respostas da Turma):**
    * **<u>`id_duvida`</u>** (identificador único)
    * `titulo_duvida`
    * `pergunta`
    * `data_pergunta`
    * `resposta` *(opcional — preenchida pelo docente)*
    * `data_resposta` *(opcional)*
    * `status` (Aberta, Respondida)
11. **`ANEXO` (Entidade Fraca de `PUBLICACAO`):**
    * **<u>`numero_sequencial`</u>** *(chave parcial)*
    * `nome_arquivo`
    * `tipo_arquivo` (PDF, Slide, Documento, Planilha)
    * `url_arquivo`
    * `data_upload`

---

### 2.2. Relacionamentos, Cardinalidades e Papéis

A tabela a seguir apresenta os relacionamentos do modelo, contemplando **4 relacionamentos N:M** (acima do mínimo de 2 exigidos) e seus respectivos papéis:

| Relacionamento | Entidades Envolvidas | Cardinalidade | Papéis / Observações e Atributos do Relacionamento |
| :--- | :--- | :---: | :--- |
| **`VINCULA`** | `SETOR INSTITUCIONAL` — `CURSO` | **1:N** | Um setor institucional responsável/unidade acadêmica vincula vários cursos; cada curso está vinculado a um setor responsável `(1,1)` / `(1,N)`. |
| **`MATRICULADO_EM`** | `CURSO` — `ESTUDANTE` | **1:N** | Um curso possui vários estudantes; cada estudante pertence a um curso `(1,1)` / `(0,N)`. |
| **`COMPOE`** | `CURSO` — `DISCIPLINA` | **1:N** | Um curso possui várias disciplinas; cada disciplina pertence a um curso `(1,1)` / `(1,N)`. |
| **`OFERTA`** | `DISCIPLINA` — `TURMA` | **1:N** | Uma disciplina possui várias turmas ao longo dos semestres; cada turma refere-se a uma disciplina `(1,1)` / `(0,N)`. |
| **`CURSA` *(N:M)*** | `ESTUDANTE` — `TURMA` | **N:M** | Estudante `(aluno)` cursa várias turmas e uma turma possui vários estudantes `(0,N)` / `(1,N)`. **Atributos:** `situacao_matricula` (Ativa, Trancada). |
| **`MINISTRA` *(N:M)*** | `DOCENTE` — `TURMA` | **N:M** | Docente `(ministrante)` leciona em várias turmas e uma turma pode ter mais de um docente `(0,N)` / `(1,N)`. **Atributos:** `funcao` (Titular, Auxiliar). |
| **`EMITE`** | `USUARIO` — `PUBLICACAO` | **1:N** | Um usuário `(emissor)` posta várias publicações; cada publicação possui um único emissor `(1,1)` / `(0,N)`. |
| **`DIRECIONA_PARA`** | `TURMA` — `PUBLICACAO` | **1:N** | Uma turma recebe várias publicações (materiais e avisos específicos); uma publicação pode estar vinculada a uma turma ou ser geral `(0,1)` / `(0,N)`. |
| **`VISUALIZA` *(N:M)*** | `ESTUDANTE` — `PUBLICACAO` | **N:M** | Estudante `(leitor)` visualiza várias publicações e uma publicação é lida por vários estudantes `(0,N)` / `(0,N)`. **Atributos:** `data_hora_leitura`, `confirmado`. |
| **`PROPOE`** | `TURMA` — `ENTREGAVEL` | **1:N** | Uma turma possui vários entregáveis; cada entregável pertence a uma turma `(1,1)` / `(0,N)`. |
| **`SUBMETE` *(N:M)*** | `ESTUDANTE` — `ENTREGAVEL` | **N:M** | Estudante `(autor_entrega)` submete resoluções para vários entregáveis `(0,N)` / `(0,N)`. **Atributos:** `data_envio`, `url_submissao`, `status_entrega` (Entregue, Atrasado), `nota`. |
| **`POSTA_DUVIDA`** | `ESTUDANTE` — `DUVIDA` | **1:N** | Um estudante `(perguntador)` registra várias dúvidas; cada dúvida é criada por um estudante `(1,1)` / `(0,N)`. |
| **`PERTENCE_TURMA`** | `TURMA` — `DUVIDA` | **1:N** | Uma turma concentra várias dúvidas; cada dúvida pertence a uma turma `(1,1)` / `(0,N)`. |
| **`RESPONDE`** | `DOCENTE` — `DUVIDA` | **1:N** | Um docente `(respondedor)` responde a várias dúvidas; cada dúvida é respondida por no máximo um docente `(0,1)` / `(0,N)`. |
| **`CONTEM_ANEXO` *(Identificador)*** | `PUBLICACAO` — `ANEXO` | **1:N** | Relacionamento identificador da entidade fraca `ANEXO`. Uma publicação contém vários anexos; cada anexo pertence obrigatoriamente a uma publicação `(1,1)` / `(0,N)`. |

---

### 2.3. Entidade Fraca e Hierarquia (Generalização/Especialização)

Para atender aos requisitos de expressividade conceitual do projeto e eliminar redundâncias estruturais, o modelo emprega ambos os recursos:

1. **Hierarquia (`USUARIO` ---> `ESTUDANTE`, `DOCENTE`, `SETOR_INSTITUCIONAL`):**
   * **Restrições Semânticas:** Especialização **Total** (`t`) e **Disjunta** (`d`). Todo usuário cadastrado na plataforma deve obrigatoriamente pertencer a uma das três categorias, e cada conta institucional corresponde a apenas um perfil específico (setores como Coordenação de Curso ou Centro Acadêmico possuem contas próprias separadas das contas pessoais dos docentes/alunos).
   * **Justificativa Conceitual:** Evita duplicar atributos comuns (`nome`, `email_institucional`) e centraliza a emissão de `PUBLICACAO` em uma única entidade (`USUARIO`), evitando que cinco entidades diferentes precisem se ligar individualmente a `PUBLICACAO`.

2. **Entidade Fraca (`ANEXO` dependente de `PUBLICACAO`):**
   * **Identificação:** `ANEXO` não possui identificador global próprio; sua identificação ocorre pela composição da chave primária da entidade proprietária (`PUBLICACAO.id_publicacao`) com sua **chave parcial** (`numero_sequencial`: 1, 2, 3... dentro da respectiva publicação).
   * **Justificativa Conceitual:** Um arquivo anexo (como um slide de aula ou PDF de comunicado) não possui existência autônoma fora da publicação que o originou; caso a publicação seja removida, todos os seus anexos são eliminados em cascata.

---
### 2.4 Modelagem ER (Notação Chen)
![Diagrama MER](diagrama_MER.jpg)
* Vermelho: Entidade fraca e seu relacionamento identificador
* Amarelo: Relacionamentos sem atributos
* Verde: Relacionamentos com atributos
* Azul: Entidades fortes
---
## 3. Diagrama Entidade-Relacionamento (DER)

> [Ir para próxima seção](#4-esquema-relacional) - [Voltar para seção anterior](#2-modelo-entidade-relacionamento-mer)

### 3.1. Diagrama (Notação Crow's Foot)

![Diagrama mer](diagrama_DER.png)

### 3.2. Checklist de Coerência MER ↔ DER

#### 1. Complexidade mínima
- [x] Possui pelo menos 8 entidades (11 entidades conceituais e  16 tabelas relacionais).
- [x] Possui pelo menos 2 relacionamentos N:M (`CURSA`, `MINISTRA`, `VISUALIZA` e `SUBMETE`).
- [x] Possui entidade fraca (`ANEXO`, com chave parcial `numero_sequencial`).
- [x] Possui hierarquia de especialização (`USUARIO` → `ESTUDANTE`, `DOCENTE` e `SETOR_INSTITUCIONAL`).
- [x] Estratégias de mapeamento definidas: entidade fraca com chave composta; e especialização com tabelas próprias, compartilhando a PK/FK de `USUARIO`.

#### 2. Coerência MER ↔ DER
- [x] As entidades do MER possuem correspondência no DER.
- [x] Os relacionamentos do MER foram representados no DER por FKs ou tabelas associativas.
- [x] Os atributos e identificadores foram preservados na conversão.

#### 3. Conversão completa
- [x] Todas as entidades possuem tabelas correspondentes.
- [x] Todas as tabelas possuem chaves primárias (PK).
- [x] Os relacionamentos 1:N possuem chaves estrangeiras (FK).
- [x] Os relacionamentos N:M possuem tabelas associativas com PKs compostas.
- [x] A entidade fraca possui chave composta e FK para sua entidade proprietária.

---

## 4. Esquema Relacional

> [Ir para próxima seção](#5-normalização-1fn--2fn--3fn) - [Voltar para seção anterior](#3-diagrama-entidade-relacionamento-der)

### 4.1. Mapeamento das Tabelas, Colunas e Chaves (PK/FK)

**USUARIO**

| <u>id_usuario</u> | nome | email_institucional | data_cadastro |
|---|---|---|---|


**ESTUDANTE**

| <u>id_usuario</u> | matricula_discente | data_nascimento | semestre_ingresso | id_curso |
|---|---|---|---|---|
| FK → USUARIO.id_usuario | | | | FK → CURSO.id_curso |


**DOCENTE**

| <u>id_usuario</u> | matricula_funcional | area_atuacao |
|---|---|---|
| FK → USUARIO.id_usuario | | |


**SETOR_INSTITUCIONAL**

| <u>id_usuario</u> | sigla_setor | tipo_setor |
|---|---|---|
| FK → USUARIO.id_usuario | | |


**SETOR_TELEFONE**

| <u>id_setor</u> | <u>telefone_contato</u> |
|---|---|
| FK → SETOR_INSTITUCIONAL.id_usuario | |


**CURSO**

| <u>id_curso</u> | nome_curso | turno | carga_horaria_total | id_setor |
|---|---|---|---|---|
| | | | | FK → SETOR_INSTITUCIONAL.id_usuario |


**DISCIPLINA**

| <u>id_disciplina</u> | nome_disciplina | carga_horaria | id_curso |
|---|---|---|---|
| | | | FK → CURSO.id_curso |


**TURMA**

| <u>id_turma</u> | codigo_turma | semestre_letivo | sala | horario | id_disciplina |
|---|---|---|---|---|---|
| | | | | | FK → DISCIPLINA.id_disciplina |


**CURSA**

| <u>id_estudante</u> | <u>id_turma</u> | situacao_matricula |
|---|---|---|
| FK → ESTUDANTE.id_usuario | FK → TURMA.id_turma | |


**MINISTRA**

| <u>id_docente</u> | <u>id_turma</u> | funcao |
|---|---|---|
| FK → DOCENTE.id_usuario | FK → TURMA.id_turma | |


**PUBLICACAO**

| <u>id_publicacao</u> | titulo | mensagem | tipo_publicacao | data_postagem | prioridade | id_emissor | id_curso | id_turma |
|---|---|---|---|---|---|---|---|---|
| | | | | | | FK → USUARIO.id_usuario | FK → CURSO.id_curso | FK → TURMA.id_turma |


**VISUALIZA**

| <u>id_estudante</u> | <u>id_publicacao</u> | data_hora_leitura | confirmado |
|---|---|---|---|
| FK → ESTUDANTE.id_usuario | FK → PUBLICACAO.id_publicacao | | |


**ENTREGAVEL**

| <u>id_entregavel</u> | titulo | descricao | tipo_entregavel | data_postagem | data_limite | id_turma | id_docente |
|---|---|---|---|---|---|---|---|
| | | | | | | FK → TURMA.id_turma | FK → DOCENTE.id_usuario |


**SUBMETE**

| <u>id_estudante</u> | <u>id_entregavel</u> | data_envio | url_submissao | status_entrega | nota |
|---|---|---|---|---|---|
| FK → ESTUDANTE.id_usuario | FK → ENTREGAVEL.id_entregavel | | | | |


**DUVIDA**

| <u>id_duvida</u> | titulo_duvida | pergunta | data_pergunta | resposta | data_resposta | status | id_estudante | id_turma | id_docente_resposta |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | FK → ESTUDANTE.id_usuario | FK → TURMA.id_turma | FK → DOCENTE.id_usuario |


**ANEXO**

| <u>id_publicacao</u> | <u>numero_sequencial</u> | nome_arquivo | tipo_arquivo | url_arquivo | data_upload |
|---|---|---|---|---|---|
| FK → PUBLICACAO.id_publicacao | | | | | |

### 4.2. Justificativa da Estratégia de Mapeamento (Entidade Fraca / Hierarquia)

Na conversão do MER para o DER, convertemos a entidade fraca `ANEXO` em uma tabela com chave primária composta por `id_publicacao` e `numero_sequencial`, utilizando o identificador da publicação também como chave estrangeira. Também convertemos o atributo multivalorado `telefone_contato`, de `SETOR_INSTITUCIONAL`, em uma tabela própria (`SETOR_TELEFONE`), para que um setor possua vários telefones.

Para a especialização de `USUARIO`, criamos uma tabela para a superclasse (`USUARIO`) e uma para cada subclasse (`ESTUDANTE`, `DOCENTE` e `SETOR_INSTITUCIONAL`). Usamos o identificador de `USUARIO` como chave primária e estrangeira nas subclasses, mantendo seus atributos específicos e mantendo a regra de que cada usuário pertence a exatamente uma das três categorias, conforme a RN01.

Nos relacionamentos 1:N, representamos por chaves estrangeiras, enquanto os relacionamentos N:M foram convertidos em tabelas associativas, utilizando as chaves das entidades envolvidas. Com isso, preservamos os identificadores, atributos e relacionamentos definidos no MER, adaptando sua estrutura para o modelo relacional.

---

## 5. Normalização (1FN → 2FN → 3FN)

> [Ir para próxima seção](#6-amostra-mínima-de-dados) - [Voltar para seção anterior](#4-esquema-relacional)

### 5.1. Levantamento das Dependências Funcionais (DFs)

Listam-se abaixo as Dependências Funcionais ($X \rightarrow Y$, onde $X$ determina univocamente $Y$) do sistema:

#### A. Entidades de Usuários (Hierarquia)
* **`USUARIO`:**
  * `id_usuario` → `nome`, `email_institucional`, `data_cadastro`
  * `email_institucional` → `id_usuario`, `nome`, `data_cadastro` *(chave candidata única)*
* **`ESTUDANTE`:**
  * `id_usuario` → `matricula_discente`, `data_nascimento`, `semestre_ingresso`, `id_curso`
  * `matricula_discente` → `id_usuario`, `data_nascimento`, `semestre_ingresso`, `id_curso` *(chave candidata única)*
* **`DOCENTE`:**
  * `id_usuario` → `matricula_funcional`, `area_atuacao`
  * `matricula_funcional` → `id_usuario`, `area_atuacao` *(chave candidata única)*
* **`SETOR_INSTITUCIONAL`:**
  * `id_usuario` → `sigla_setor`, `tipo_setor`
  * `sigla_setor` → `id_usuario`, `tipo_setor` *(chave candidata única)*
* **`SETOR_TELEFONE`:**
  * `(id_setor, telefone_contato)` → *(chave primária composta; relação totalmente chaveada sem atributos não-chave)*

#### B. Estrutura Acadêmica
* **`CURSO`:**
  * `id_curso` → `nome_curso`, `turno`, `carga_horaria_total`, `id_setor`
* **`DISCIPLINA`:**
  * `id_disciplina` → `nome_disciplina`, `carga_horaria`, `id_curso`
* **`TURMA`:**
  * `id_turma` → `codigo_turma`, `semestre_letivo`, `sala`, `horario`, `id_disciplina`
  * `(id_disciplina, codigo_turma, semestre_letivo)` → `id_turma`, `sala`, `horario` *(chave candidata natural)*

#### C. Comunicação, Entregáveis, Dúvidas e Anexos
* **`PUBLICACAO`:**
  * `id_publicacao` → `titulo`, `mensagem`, `tipo_publicacao`, `data_postagem`, `prioridade`, `id_emissor`, `id_curso`, `id_turma`
* **`ENTREGAVEL`:**
  * `id_entregavel` → `titulo`, `descricao`, `tipo_entregavel`, `data_postagem`, `data_limite`, `id_turma`, `id_docente`
* **`DUVIDA`:**
  * `id_duvida` → `titulo_duvida`, `pergunta`, `data_pergunta`, `resposta`, `data_resposta`, `status`, `id_estudante`, `id_turma`, `id_docente_resposta`
* **`ANEXO` (Entidade Fraca de `PUBLICACAO`):**
  * `(id_publicacao, numero_sequencial)` → `nome_arquivo`, `tipo_arquivo`, `url_arquivo`, `data_upload` *(chave composta pela PK da entidade proprietária + chave parcial)*

#### D. Relacionamentos N:M com Atributos Próprios
* **`CURSA` (`ESTUDANTE` × `TURMA`):**
  * `(id_estudante, id_turma)` → `situacao_matricula`
* **`MINISTRA` (`DOCENTE` × `TURMA`):**
  * `(id_docente, id_turma)` → `funcao`
* **`VISUALIZA` (`ESTUDANTE` × `PUBLICACAO`):**
  * `(id_estudante, id_publicacao)` → `data_hora_leitura`, `confirmado`
* **`SUBMETE` (`ESTUDANTE` × `ENTREGAVEL`):**
  * `(id_estudante, id_entregavel)` → `data_envio`, `url_submissao`, `status_entrega`, `nota`

### 5.2. Aplicação e Justificativa (1FN, 2FN e 3FN)

Para garantir a integridade dos dados e eliminar redundâncias estruturais, demonstra-se a aplicação das formas normais até a Terceira Forma Normal (3FN) em dois cenários do domínio.

---

#### Cenário 1: Tratamento de Atributo Multivalorado (`SETOR_INSTITUCIONAL` → 1FN)

* **Problema identificado (Violação da 1FN):** No MER (Seção 2.1), a entidade `SETOR_INSTITUCIONAL` apresenta o atributo multivalorado `telefone_contato`, permitindo que um setor cadastre múltiplos telefones em um único registro.
* **Anomalias prevenidas:** Evita armazenar listas separadas por vírgula em um único campo (o que inviabiliza buscas e integridade referencial) ou criar colunas fixas e limitadas (`telefone_1`, `telefone_2`) que geram valores nulos.
* **Decomposição:** Extrai-se o atributo multivalorado para uma tabela própria com chave primária composta, garantindo a atomicidade dos valores:
  * **`SETOR_INSTITUCIONAL`** (**`id_usuario`** *(PK/FK)*, `sigla_setor`, `tipo_setor`)
  * **`SETOR_TELEFONE`** (**`id_setor`** *(PK/FK)*, **`telefone_contato`** *(PK)*)

---

#### Cenário 2: Decomposição Passo a Passo (`1FN → 2FN → 3FN`) de Tabela Problemática

Considere uma relação inicial não normalizada chamada **`REGISTRO_SUBMISSAO_BRUTO`**, que centraliza em uma única tabela o acompanhamento de entregas de atividades avaliativas:

> `REGISTRO_SUBMISSAO_BRUTO` (**`id_estudante`**, **`id_entregavel`**, `matricula_discente`, `id_curso`, `nome_curso`, `id_turma`, `semestre_letivo`, `id_disciplina`, `nome_disciplina`, `titulo_entregavel`, `data_limite`, `id_docente`, `data_envio`, `url_submissao`, `status_entrega`, `nota`)

**Dependências funcionais da relação:**
 
| DF | Descrição |
| :--- | :--- |
| DF1 | `(id_estudante, id_entregavel)` → `data_envio`, `url_submissao`, `status_entrega`, `nota` |
| DF2 | `id_estudante` → `matricula_discente`, `id_curso` |
| DF3 | `id_curso` → `nome_curso` |
| DF4 | `id_entregavel` → `titulo_entregavel`, `data_limite`, `id_turma`, `id_docente` |
| DF5 | `id_turma` → `semestre_letivo`, `id_disciplina` |
| DF6 | `id_disciplina` → `nome_disciplina` |
 
**Anomalias presentes na relação bruta:**
* **Inserção:** não é possível cadastrar um entregável (ou um estudante) sem que exista ao menos uma submissão.
* **Atualização:** alterar o `nome_curso` ou o `titulo_entregavel` exige atualizar todas as linhas em que eles se repetem; se alguma for esquecida, os dados ficam inconsistentes.
* **Remoção:** apagar a única submissão de um entregável elimina também os dados do entregável e da turma.
 
 ---
 
##### Passo 1 — Primeira Forma Normal (1FN)
 
* **Verificação:** todos os atributos da relação são atômicos e a chave primária `(id_estudante, id_entregavel)` está definida, sem grupos repetitivos. Portanto, a relação **já se encontra em 1FN**, sem necessidade de decomposição neste passo.
* **Observação:** o tratamento de um atributo multivalorado (violação da 1FN) está demonstrado no Cenário 1, com `telefone_contato`.
 
##### Passo 2 — Segunda Forma Normal (2FN)
 
* **Violação:** a relação possui chave primária composta `(id_estudante, id_entregavel)` e vários atributos não-chave dependem de **apenas uma parte** da chave (dependências parciais):
  * Dependem só de `id_estudante`: `matricula_discente`, `id_curso`, `nome_curso` (DF2 e DF3).
  * Dependem só de `id_entregavel`: `titulo_entregavel`, `data_limite`, `id_turma`, `semestre_letivo`, `id_disciplina`, `nome_disciplina`, `id_docente` (DF4, DF5 e DF6).
* **Correção:** cada grupo é movido para uma relação cuja chave é exatamente o determinante parcial:
  * **`ESTUDANTE_R`** (**`id_estudante`**, `matricula_discente`, `id_curso`, `nome_curso`)
  * **`ENTREGAVEL_R`** (**`id_entregavel`**, `titulo_entregavel`, `data_limite`, `id_turma`, `semestre_letivo`, `id_disciplina`, `nome_disciplina`, `id_docente`)
  * **`SUBMETE`** (**`id_estudante`**, **`id_entregavel`**, `data_envio`, `url_submissao`, `status_entrega`, `nota`)
 
##### Passo 3 — Terceira Forma Normal (3FN)
 
* **Violação:** há dependências transitivas, em que um atributo não-chave determina outro atributo não-chave:
  * Em `ESTUDANTE_R`: `id_estudante` → `id_curso` → `nome_curso` (DF2 e DF3).
  * Em `ENTREGAVEL_R`: `id_entregavel` → `id_turma` → `semestre_letivo`, `id_disciplina` (DF4 e DF5) e `id_turma` → `id_disciplina` → `nome_disciplina` (DF5 e DF6).
  * `SUBMETE` já está em 3FN: todos os seus atributos não-chave dependem da chave completa e apenas dela.
* **Correção:** cada dependência transitiva é isolada em sua própria relação:
  * **`ESTUDANTE`** (**`id_estudante`**, `matricula_discente`, `id_curso` *(FK)*)
  * **`CURSO`** (**`id_curso`**, `nome_curso`)
  * **`ENTREGAVEL`** (**`id_entregavel`**, `titulo_entregavel`, `data_limite`, `id_turma` *(FK)*, `id_docente` *(FK)*)
  * **`TURMA`** (**`id_turma`**, `semestre_letivo`, `id_disciplina` *(FK)*)
  * **`DISCIPLINA`** (**`id_disciplina`**, `nome_disciplina`)
  * **`SUBMETE`** (**`id_estudante`** *(FK)*, **`id_entregavel`** *(FK)*, `data_envio`, `url_submissao`, `status_entrega`, `nota`)
  
---

#### Conclusão e Observações sobre Redundâncias Controladas

* **Verificação geral:** nas tabelas que levantamos na Seção 5.1, todo determinante é chave primária ou chave candidata (`email_institucional`, `matricula_discente`, `matricula_funcional`, `sigla_setor` e a chave natural de `TURMA`), e os demais atributos dependem só da chave inteira. Ou seja, o nosso esquema relacional está em **3FN**.
* **`PUBLICACAO.id_curso` e `PUBLICACAO.id_turma`:** pela RN04, uma publicação é voltada para um curso (comunicados institucionais) **ou** para uma turma (materiais e avisos de aula). Como um campo não é preenchido para "deduzir" o outro, não existe dependência transitiva aqui.
* **Atributos derivados:** dá para saber o `DUVIDA.status` olhando se existe `resposta`, e o `SUBMETE.status_entrega` comparando `data_envio` com `ENTREGAVEL.data_limite`. Como essas dependências passam por tabelas diferentes, a 3FN não é violada. Mantivemos esses campos de propósito, porque deixam as consultas mais simples (por exemplo, listar dúvidas abertas ou entregas atrasadas) sem precisar calcular tudo a cada leitura.

---

### 5.3. Conformidade Geral com a Terceira Forma Normal (3FN)

As demais tabelas do Esquema Relacional (`USUARIO`, `DOCENTE`, `PUBLICACAO`, `ANEXO`, `DUVIDA`, `CURSA`, `MINISTRA` e `VISUALIZA`) também foram analisadas e já se encontram na **Terceira Forma Normal (3FN)**, pois contêm apenas valores atômicos (1FN), todos os seus atributos não-chave dependem integralmente da chave primária (2FN) e não há dependências transitivas entre atributos não-chave (3FN).

---

## 6. Amostra Mínima de Dados

> [Ir para próxima seção](#7-consultas-em-linguagem-natural) - [Voltar para seção anterior](#5-normalização-1fn--2fn--3fn)

### 6.1. Instâncias das Tabelas (5 a 10 tuplas relevantes)

#### 1. USUARIO

| id_usuario (PK) | nome | email_institucional | data_cadastro |
|---|---|---|---|
| 1 | Ana Beatriz Lima | ana.lima@universidade.edu.br | 2026-01-10 |
| 2 | Carlos Eduardo Souza | carlos.souza@universidade.edu.br | 2026-01-12 |
| 3 | Mariana Alves Costa | mariana.costa@universidade.edu.br | 2026-01-15 |
| 4 | João Pedro Martins | joao.martins@universidade.edu.br | 2026-01-18 |
| 5 | Fernanda Oliveira Rocha | fernanda.rocha@universidade.edu.br | 2026-01-20 |
| 6 | Ricardo Mendes Silva | ricardo.silva@universidade.edu.br | 2026-01-22 |
| 7 | Patrícia Gomes Alves | patricia.alves@universidade.edu.br | 2026-01-23 |
| 8 | Roberto Nunes Ferreira | roberto.ferreira@universidade.edu.br | 2026-01-24 |
| 9 | Camila Torres Mendes | camila.mendes@universidade.edu.br | 2026-01-25 |
| 10 | Marcelo Ribeiro Santos | marcelo.santos@universidade.edu.br | 2026-01-26 |
| 11 | Setor de Assuntos Estudantis | dae@universidade.edu.br | 2026-01-27 |
| 12 | Centro de Ciências e Tecnologia | cct@universidade.edu.br | 2026-01-28 |
| 13 | Centro de Ciências Administrativas | cca@universidade.edu.br | 2026-01-29 |
| 14 | Diretoria de Tecnologia | dti@universidade.edu.br | 2026-01-30 |
| 15 | Pró-Reitoria de Graduação | prograd@universidade.edu.br | 2026-01-31 |

#### 2. ESTUDANTE

| id_usuario (PK/FK) | matricula_discente | data_nascimento | semestre_ingresso | id_curso (FK) |
|---|---|---|---|---|
| 1 | 202610001 | 2005-03-12 | 2026.1 | 1 |
| 2 | 202610002 | 2004-07-21 | 2026.1 | 2 |
| 3 | 202610003 | 2005-11-08 | 2026.1 | 3 |
| 4 | 202610004 | 2003-05-17 | 2026.1 | 1 |
| 5 | 202610005 | 2004-09-30 | 2026.1 | 2 |

#### 3. DOCENTE

| id_usuario (PK/FK) | matricula_funcional | area_atuacao |
|---|---|---|
| 6 | DOC001 | Engenharia de Software |
| 7 | DOC002 | Banco de Dados |
| 8 | DOC003 | Redes de Computadores |
| 9 | DOC004 | Matemática Aplicada |
| 10 | DOC005 | Sistemas de Informação |

#### 4. SETOR_INSTITUCIONAL

| id_usuario (PK/FK) | sigla_setor | tipo_setor |
|---|---|---|
| 11 | DAE | Administrativo |
| 12 | CCT | Acadêmico |
| 13 | CCA | Acadêmico |
| 14 | DTI | Tecnológico |
| 15 | PROGRAD | Administrativo |

#### 5. SETOR_TELEFONE

| id_setor (PK/FK) | telefone_contato (PK) |
|---|---|
| 11 | (88) 3102-1001 |
| 12 | (88) 3102-1002 |
| 13 | (88) 3102-1003 |
| 14 | (88) 3102-1004 |
| 15 | (88) 3102-1005 |

#### 6. CURSO

| id_curso (PK) | nome_curso | turno | carga_horaria_total | id_setor (FK) |
|---|---|---|---|---|
| 1 | Engenharia de Software | Noturno | 3200 | 12 |
| 2 | Ciência da Computação | Integral | 3200 | 12 |
| 3 | Administração | Noturno | 3000 | 13 |
| 4 | Sistemas de Informação | Integral | 3000 | 12 |
| 5 | Engenharia Elétrica | Integral | 3600 | 13 |

#### 7. DISCIPLINA

| id_disciplina (PK) | nome_disciplina | carga_horaria | id_curso (FK) |
|---|---|---|---|
| 1 | Programação Orientada a Objetos | 80 | 1 |
| 2 | Banco de Dados | 80 | 2 |
| 3 | Algoritmos e Estruturas de Dados | 80 | 1 |
| 4 | Gestão Empresarial | 60 | 3 |
| 5 | Redes de Computadores | 80 | 4 |

#### 8. TURMA

| id_turma (PK) | codigo_turma | semestre_letivo | sala | horario | id_disciplina (FK) |
|---|---|---|---|---|---|
| 1 | ESO-2026A | 2026.1 | B101 | Seg/Qua 19:00 | 1 |
| 2 | CC-2026A | 2026.1 | B102 | Ter/Qui 08:00 | 2 |
| 3 | ESO-2026B | 2026.1 | B103 | Seg/Qua 20:40 | 3 |
| 4 | ADM-2026A | 2026.1 | C201 | Ter/Qui 19:00 | 4 |
| 5 | SI-2026A | 2026.1 | B104 | Sex 19:00 | 5 |

#### 9. CURSA

| id_estudante (PK/FK) | id_turma (PK/FK) | situacao_matricula |
|---|---|---|
| 1 | 1 | Ativa |
| 2 | 2 | Ativa |
| 3 | 4 | Ativa |
| 4 | 3 | Ativa |
| 5 | 5 | Trancada |

#### 10. MINISTRA

| id_docente (PK/FK) | id_turma (PK/FK) | funcao |
|---|---|---|
| 6 | 1 | Professor titular |
| 7 | 2 | Professor titular |
| 8 | 3 | Professor titular |
| 9 | 4 | Professor titular |
| 10 | 5 | Professor titular |

#### 11. PUBLICACAO

| id_publicacao (PK) | titulo | mensagem | tipo_publicacao | data_postagem | prioridade | id_emissor (FK) | id_curso (FK) | id_turma (FK) |
|---|---|---|---|---|---|---|---|---|
| 1 | Prova de POO | A avaliação será realizada na próxima quarta-feira. | Avaliação | 2026-02-10 | Alta | 6 | 1 | 1 |
| 2 | Semana Acadêmica | Inscrições abertas para a semana acadêmica. | Evento | 2026-02-11 | Média | 7 | 2 | 2 |
| 3 | Aula Cancelada | A aula de algoritmos foi cancelada. | Aviso | 2026-02-12 | Alta | 8 | 1 | 3 |
| 4 | Palestra de Gestão | Palestra sobre empreendedorismo na sexta-feira. | Evento | 2026-02-13 | Baixa | 9 | 3 | 4 |
| 5 | Material de Redes | Novo material disponível para consulta. | Material | 2026-02-14 | Média | 10 | 4 | 5 |

#### 12. VISUALIZA

| id_estudante (PK/FK) | id_publicacao (PK/FK) | data_hora_leitura | confirmado |
|---|---|---|---|
| 1 | 1 | 2026-02-10 14:30:00 | Sim |
| 2 | 2 | 2026-02-11 10:15:00 | Sim |
| 3 | 3 | 2026-02-12 16:20:00 | Não |
| 4 | 4 | 2026-02-13 18:00:00 | Sim |
| 5 | 5 | 2026-02-14 09:45:00 | Não |

#### 13. ENTREGAVEL

| id_entregavel (PK) | titulo | descricao | tipo_entregavel | data_postagem | data_limite | id_turma (FK) | id_docente (FK) |
|---|---|---|---|---|---|---|---|
| 1 | Projeto POO | Desenvolver sistema orientado a objetos. | Projeto | 2026-02-10 | 2026-03-10 | 1 | 6 |
| 2 | Modelo ER | Criar modelo entidade-relacionamento. | Atividade | 2026-02-11 | 2026-02-25 | 2 | 7 |
| 3 | Lista de Algoritmos | Resolver exercícios de estruturas de dados. | Lista | 2026-02-12 | 2026-02-28 | 3 | 8 |
| 4 | Plano de Negócios | Elaborar um plano de negócios. | Trabalho | 2026-02-13 | 2026-03-05 | 4 | 9 |
| 5 | Trabalho de Redes | Pesquisar protocolos de comunicação. | Trabalho | 2026-02-14 | 2026-03-15 | 5 | 10 |

#### 14. SUBMETE

| id_estudante (PK/FK) | id_entregavel (PK/FK) | data_envio | url_submissao | status_entrega | nota |
|---|---|---|---|---|---|
| 1 | 1 | 2026-03-09 | https://exemplo.edu.br/entregas/1 | Entregue | 9.0 |
| 2 | 2 | 2026-02-24 | https://exemplo.edu.br/entregas/2 | Entregue | 8.5 |
| 3 | 3 | 2026-02-27 | https://exemplo.edu.br/entregas/3 | Entregue | 7.5 |
| 4 | 4 | 2026-03-04 | https://exemplo.edu.br/entregas/4 | Entregue | 9.5 |
| 5 | 5 | NULL | NULL | Pendente | NULL |

#### 15. DUVIDA

| id_duvida (PK) | titulo_duvida | pergunta | data_pergunta | resposta | data_resposta | status | id_estudante (FK) | id_turma (FK) | id_docente_resposta (FK) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Dúvida sobre classes | Como implementar herança em Python? | 2026-02-15 | Utilize classes derivadas e herança. | 2026-02-16 | Respondida | 1 | 1 | 6 |
| 2 | Normalização | Qual a diferença entre 2FN e 3FN? | 2026-02-16 | A 3FN elimina dependências transitivas. | 2026-02-17 | Respondida | 2 | 2 | 7 |
| 3 | Listas encadeadas | Como inserir um elemento no início? | 2026-02-18 | Atualize a referência do primeiro nó. | 2026-02-19 | Respondida | 4 | 3 | 8 |
| 4 | Plano de negócios | Qual estrutura devemos utilizar? | 2026-02-20 | Utilize uma estrutura com análise de mercado. | 2026-02-21 | Respondida | 3 | 4 | 9 |
| 5 | Protocolo TCP | Qual a diferença entre TCP e UDP? | 2026-02-22 | NULL | NULL | Pendente | 5 | 5 | NULL |

#### 16. ANEXO

| id_publicacao (PK/FK) | numero_sequencial (PK) | nome_arquivo | tipo_arquivo | url_arquivo | data_upload |
|---|---|---|---|---|---|
| 1 | 1 | roteiro_prova.pdf | PDF | https://exemplo.edu.br/anexos/roteiro.pdf | 2026-02-10 |
| 2 | 1 | programacao_evento.pdf | PDF | https://exemplo.edu.br/anexos/evento.pdf | 2026-02-11 |
| 3 | 1 | aviso_cancelamento.pdf | PDF | https://exemplo.edu.br/anexos/aviso.pdf | 2026-02-12 |
| 4 | 1 | palestra_gestao.pdf | PDF | https://exemplo.edu.br/anexos/palestra.pdf | 2026-02-13 |
| 5 | 1 | material_redes.pdf | PDF | https://exemplo.edu.br/anexos/redes.pdf | 2026-02-14 |

---

### Observações sobre a integridade dos dados

1. **USUARIO:** possui 15 registros, sendo 5 estudantes, 5 docentes e 5 representantes de setores institucionais.
2. **Especialização:** os registros das tabelas ESTUDANTE, DOCENTE e SETOR_INSTITUCIONAL referenciam corretamente usuários existentes.
3. **Chaves estrangeiras:** todos os IDs utilizados nas referências correspondem a registros existentes nas tabelas relacionadas.
4. **Relacionamentos N:N:** CURSA, MINISTRA, VISUALIZA e SUBMETE utilizam chaves primárias compostas.
5. **ANEXO:** utiliza chave primária composta por `id_publicacao` e `numero_sequencial`, permitindo vários anexos para uma mesma publicação.
6. **Valores NULL:** representam informações ainda não preenchidas, como respostas pendentes e entregas não realizadas.

---

## 7. Consultas em Linguagem Natural

> [Voltar para seção anterior](#6-amostra-mínima-de-dados)

### 7.1. Perguntas de Negócio Respondidas pelo Banco (3 a 5 consultas)

### 1. Listar todos os estudantes de um determinado curso, exibindo o nome do estudante, sua matrícula e o nome do curso.

Podemos pegar a tabela `ESTUDANTE` e filtrar pelo `id_curso`. Daí pegaríamos a matrícula da própria tabela `ESTUDANTE`, o nome pelo `id_usuario` da tabela `USUARIO` e o nome do curso pelo `id_curso` da tabela `CURSO`.

```mermaid
flowchart TD
    F["Filtro: ESTUDANTE.id_curso = valor desejado"] --> E["ESTUDANTE"]

    E -->|"id_usuario"| U["USUARIO"]
    E -->|"id_curso"| C["CURSO"]

    E --> A["matricula_discente"]
    U --> B["nome"]
    C --> D["nome_curso"]

    A --> R["Resultado"]
    B --> R
    D --> R
```

### 2. Listar todas as disciplinas de um determinado curso, exibindo o nome de cada disciplina e as turmas oferecidas.

Podemos pegar a tabela `DISCIPLINA` e filtrar pelo `id_curso`. Assim, teríamos todas as disciplinas de um curso. Então, fazemos a filtragem na tabela `TURMA` pelo `id_disciplina` de cada disciplina que apareceu e listamos o nome das disciplinas e suas turmas.

```mermaid
flowchart TD
    F["Filtro: DISCIPLINA.id_curso = valor desejado"] --> D["DISCIPLINA"]

    D -->|"id_disciplina"| T["TURMA"]
    D --> A["nome_disciplina"]
    T --> B["codigo_turma"]
    T --> C["semestre_letivo"]

    A --> R["Resultado"]
    B --> R
    C --> R
```

### 3. Listar todos os professores que ministram uma determinada turma, exibindo o nome e a área de atuação de cada professor.

Pegamos a tabela `MINISTRA` e filtramos pela turma determinada. Depois, usaríamos o `id_docente` para buscar a área de atuação na tabela `DOCENTE` e o `id_usuario` para relacionar com a tabela `USUARIO` e pegar o nome, listando todas essas informações.

```mermaid
flowchart TD
    F["Filtro: MINISTRA.id_turma = valor desejado"] --> M["MINISTRA"]

    M -->|"id_docente"| D["DOCENTE"]
    D -->|"id_usuario"| U["USUARIO"]

    D --> A["area_atuacao"]
    U --> B["nome"]

    A --> R["Resultado"]
    B --> R
```

### 4. Listar todas as publicações de uma determinada turma, exibindo o título, a mensagem, a data de postagem e o nome de quem publicou.

Na tabela `PUBLICACAO`, filtraríamos pelo `id_turma`. Depois, pegaríamos o título, a mensagem e a data das publicações. Para sbar quem publicou, usaríamos o `id_emissor` para relacionar com a tabela `USUARIO` e pegar o nome, listando todas essas informações.

```mermaid
flowchart TD
    F["Filtro: PUBLICACAO.id_turma = valor desejado"] --> P["PUBLICACAO"]

    P -->|"id_emissor"| U["USUARIO"]

    P --> A["titulo"]
    P --> B["mensagem"]
    P --> C["data_postagem"]
    U --> D["nome"]

    A --> R["Resultado"]
    B --> R
    C --> R
    D --> R
```

### 5. Listar os estudantes que ainda não entregaram um determinado entregável, exibindo o nome e a matrícula desses estudantes.

Filtramos a tabela `CURSA` pelo `id_turma` do entregável, pegando os estudantes matriculados naquela turma. Depois, filtramos a tabela `SUBMETE` pelo `id_entregavel` e verificamos quais estudantes não possuem uma entrega registrada. Assim, listamos o nome e a matrícula dos estudantes que ainda não entregaram o entregável.

```mermaid
flowchart TD
    F["Filtro: CURSA.id_turma = turma do entregável"] --> C["CURSA"]

    C -->|"id_estudante"| E["ESTUDANTE"]
    E -->|"id_usuario"| U["USUARIO"]

    G["Filtro: SUBMETE.id_entregavel = entregável desejado"] --> S["SUBMETE"]
    S -.->|"id_estudante"| E

    E --> A["matricula_discente"]
    U --> B["nome"]

    S --> H["Verificar estudantes sem entrega registrada"]
    H --> R["Resultado"]

    A --> R
    B --> R
```
