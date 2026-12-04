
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
### 5.1. Levantamento das Dependências Funcionais (DFs)

Com base nas regras de negócio (Seção 1.1) e nos atributos do MER (Seção 2), listam-se abaixo as Dependências Funcionais ($X \rightarrow Y$, onde $X$ determina univocamente $Y$) do sistema:

#### A. Entidades de Usuários (Hierarquia)
* **`USUARIO`:**
  * $\text{id\_usuario} \rightarrow \text{nome}, \text{email\_institucional}, \text{data\_cadastro}$
  * $\text{email\_institucional} \rightarrow \text{id\_usuario}, \text{nome}, \text{data\_cadastro}$ *(chave candidata única conforme RN01)*
* **`ESTUDANTE`:**
  * $\text{id\_usuario} \rightarrow \text{matricula\_discente}, \text{data\_nascimento}, \text{semestre\_ingresso}, \text{id\_curso}$
  * $\text{matricula\_discente} \rightarrow \text{id\_usuario}, \text{data\_nascimento}, \text{semestre\_ingresso}, \text{id\_curso}$ *(chave candidata única)*
* **`DOCENTE`:**
  * $\text{id\_usuario} \rightarrow \text{matricula\_funcional}, \text{area\_atuacao}$
  * $\text{matricula\_funcional} \rightarrow \text{id\_usuario}, \text{area\_atuacao}$ *(chave candidata única)*
* **`SETOR_INSTITUCIONAL`:**
  * $\text{id\_usuario} \rightarrow \text{sigla\_setor}, \text{tipo\_setor}$
  * $\text{sigla\_setor} \rightarrow \text{id\_usuario}, \text{tipo\_setor}$ *(chave candidata única; nota: o atributo multivalorado `telefone_contato` é tratado na 1FN)*

#### B. Estrutura Acadêmica
* **`CURSO`:**
  * $\text{id\_curso} \rightarrow \text{nome\_curso}, \text{turno}, \text{carga\_horaria\_total}, \text{id\_setor\_responsavel}$
* **`DISCIPLINA`:**
  * $\text{id\_disciplina} \rightarrow \text{nome\_disciplina}, \text{carga\_horaria}, \text{id\_curso}$
* **`TURMA`:**
  * $\text{id\_turma} \rightarrow \text{codigo\_turma}, \text{semestre\_letivo}, \text{sala}, \text{horario}, \text{id\_disciplina}$
  * $(\text{id\_disciplina}, \text{codigo\_turma}, \text{semestre\_letivo}) \rightarrow \text{id\_turma}, \text{sala}, \text{horario}$ *(chave candidata natural)*

#### C. Comunicação, Entregáveis, Dúvidas e Anexos
* **`PUBLICACAO`:**
  * $\text{id\_publicacao} \rightarrow \text{titulo}, \text{mensagem}, \text{tipo\_publicacao}, \text{data\_postagem}, \text{prioridade}, \text{id\_usuario\_emissor}, \text{id\_turma}$
* **`ENTREGAVEL`:**
  * $\text{id\_entregavel} \rightarrow \text{titulo}, \text{descricao}, \text{tipo\_entregavel}, \text{data\_postagem}, \text{data\_limite}, \text{id\_turma}$
* **`DUVIDA`:**
  * $\text{id\_duvida} \rightarrow \text{titulo\_duvida}, \text{pergunta}, \text{data\_pergunta}, \text{resposta}, \text{data\_resposta}, \text{status}, \text{id\_estudante}, \text{id\_turma}, \text{id\_docente\_respondedor}$
* **`ANEXO` (Entidade Fraca de `PUBLICACAO`):**
  * $(\text{id\_publicacao}, \text{numero\_sequencial}) \rightarrow \text{nome\_arquivo}, \text{tipo\_arquivo}, \text{url\_arquivo}, \text{data\_upload}$ *(chave composta pela PK da entidade proprietária + chave parcial)*

#### D. Relacionamentos N:M com Atributos Próprios
* **`CURSA` (`ESTUDANTE` $\times$ `TURMA`):**
  * $(\text{id\_estudante}, \text{id\_turma}) \rightarrow \text{situacao\_matricula}$
* **`MINISTRA` (`DOCENTE` $\times$ `TURMA`):**
  * $(\text{id\_docente}, \text{id\_turma}) \rightarrow \text{funcao}$
* **`VISUALIZA` (`ESTUDANTE` $\times$ `PUBLICACAO`):**
  * $(\text{id\_estudante}, \text{id\_publicacao}) \rightarrow \text{data\_hora\_leitura}, \text{confirmado}$
* **`SUBMETE` (`ESTUDANTE` $\times$ `ENTREGAVEL`):**
  * $(\text{id\_estudante}, \text{id\_entregavel}) \rightarrow \text{data\_envio}, \text{url\_submissao}, \text{status\_entrega}, \text{nota}$

### 5.2. Aplicação e Justificativa (1FN, 2FN e 3FN)
*(Demonstrar passo a passo em pelo menos uma tabela problemática)*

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
