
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
*(Preencher aqui)*

### 5.2. Aplicação e Justificativa (1FN, 2FN e 3FN)
*(Demonstrar passo a passo em pelo menos uma tabela problemática)*

---

## 6. Amostra Mínima de Dados
<!-- Responsável: Integrante 3 -->


### 6.1. Instâncias das Tabelas (5 a 10 tuplas relevantes)
### `USUARIO`
| id_usuario | nome | email_institucional | data_cadastro |
| :--- | :--- | :--- | :--- |
| 1 | Carlos Silva | carlos@universidade.edu.br | 2026-01-10 |
| 2 | Ana Souza | ana@universidade.edu.br | 2026-01-12 |

### `DOCENTE`
| id_usuario | matricula_funcional | area_atuacao |
| :--- | :--- | :--- |
| 1 | DOC001 | Tecnologia da Informação |

### `ESTUDANTE`
| id_usuario | matricula_discente | data_nascimento | semestre_ingresso | id_curso |
| :--- | :--- | :--- | :--- | :--- |
| 2 | 20261001 | 2005-08-15 | 20261 | 5 |

### `PUBLICACAO`
| id_publicacao | titulo | mensagem | tipo_publicacao | data_postagem | prioridade | id_emissor | id_curso | id_turma |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 101 | Introdução à Programação | Material introdutório sobre lógica de programação. | material | 2026-02-01 | alta | 1 | 5 | 2 |

### `ANEXO`

| id_publicacao | numero_sequencial | nome_arquivo | tipo_arquivo | url_arquivo | data_upload |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 101 | 1 | apostila.pdf | pdf | https://universidade.edu.br/arquivos/apostila.pdf | 2026-02-01 |
No esquema relacional não existe `id_anexo`; a chave primária é composta por `(id_publicacao, numero_sequencial)`

### `ENTREGAVEL`
| id_entregavel | titulo | descricao | tipo_entregavel | data_postagem | data_limite | id_turma | id_docente |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 301 | Atividade 01 - Algoritmos | Desenvolver um algoritmo utilizando estruturas condicionais. | arquivo | 2026-02-02 | 2026-02-15 | 2 | 1 |

### `DUVIDA`

| id_duvida | titulo_duvida | pergunta | data_pergunta | resposta | data_resposta | status | id_estudante | id_turma | id_docente_resposta |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 401 | Dúvida sobre estruturas condicionais | Como utilizar o comando if em Python? | 2026-02-05 | Utilize a estrutura if seguida da condição e dos comandos que deseja executar. | 2026-02-06 | RESPONDIDA | 2 | 2 | 1 |

### `SUBMETE`
| id_estudante | id_entregavel | data_envio | url_submissao | status_entrega | nota |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2 | 301 | 2026-02-14 | https://universidade.edu.br/submissoes/atividade01.pdf | ENTREGUE | 9.5 |
---

## 7. Consultas em Linguagem Natural
<!-- Responsável: Integrante 2 -->

### 7.1. Perguntas de Negócio Respondidas pelo Banco (3 a 5 consultas)
*(Preencher aqui)*
```[cite: 1, 2, 6, 7]
