
# Modelagem do Banco de Dados — [Sistema de Comunicação Escolar]

> **Documentação Técnica — Trabalho Prático 1 (Banco de Dados - UFCA)**

---

## 1. Especificação dos Requisitos e Modelo Conceitual
<!-- Responsável: Integrante 1 (Modelo Conceitual) -->

### 1.1. Descrição do Minimundo e Regras de Negócio
*(Preencher aqui)*

### 1.2. Requisitos Funcionais de Dados
*(Preencher aqui)*

---

## 2. Modelo Entidade-Relacionamento (MER)
<!-- Responsável: Integrante 1 -->

### 2.1. Entidades e Atributos
*(Preencher aqui — garantir ≥ 8 entidades)*

### 2.2. Relacionamentos, Cardinalidades e Papéis
*(Preencher aqui — garantir ≥ 2 relacionamentos N:M)*

### 2.3. Entidade Fraca ou Hierarquia (Generalização/Especialização)
*(Preencher aqui)*

---

## 3. Diagrama Entidade-Relacionamento (DER)
<!-- Responsável: Integrante 2 -->

### 3.1. Diagrama ([Notação Chen / Crow's Foot])
*(Inserir aqui a imagem legível do diagrama salva em `tp1/img/`)*

### 3.2. Checklist de Coerência MER ↔ DER
*(Preencher aqui)*

---

## 4. Esquema Relacional
<!-- Responsável: Integrante 3 -->

### 4.1. Mapeamento das Tabelas, Colunas e Chaves (PK/FK)
*(Preencher aqui)*

### 4.2. Justificativa da Estratégia de Mapeamento (Entidade Fraca / Hierarquia)
*(Preencher aqui)*

---

## 5. Normalização (1FN → 2FN → 3FN)
<!-- Responsável: Integrante 4 -->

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
<!-- Responsável: Integrante 3 -->

### 6.1. Instâncias das Tabelas (5 a 10 tuplas relevantes)
*(Preencher aqui em formato de tabela Markdown)*

---

## 7. Consultas em Linguagem Natural
<!-- Responsável: Integrante 2 -->

### 7.1. Perguntas de Negócio Respondidas pelo Banco (3 a 5 consultas)
*(Preencher aqui)*
```[cite: 1, 2, 6, 7]
