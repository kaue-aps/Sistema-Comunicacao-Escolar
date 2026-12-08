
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

## **1. USUARIO**

| id_usuario | nome           | email_institucional           | data_cadastro |
| ---------- | -------------- | ----------------------------- | ------------- |
| 1          | Carlos Silva   | carlos\@universidade.edu.br   | 2026-01-10    |
| 2          | Ana Souza      | ana\@universidade.edu.br      | 2026-01-12    |
| 3          | Mariana Costa  | mariana\@universidade.edu.br  | 2026-01-15    |
| 4          | Pedro Oliveira | pedro\@universidade.edu.br    | 2026-01-18    |
| 5          | Juliana Santos | juliana\@universidade.edu.br  | 2026-01-20    |
| 6          | Roberto Lima   | roberto\@universidade.edu.br  | 2026-01-22    |
| 7          | Beatriz Alves  | beatriz\@universidade.edu.br  | 2026-01-25    |
| 8          | Lucas Ferreira | lucas\@universidade.edu.br    | 2026-01-27    |
| 9          | Fernanda Rocha | fernanda\@universidade.edu.br | 2026-01-29    |
| 10         | Gabriel Mendes | gabriel\@universidade.edu.br  | 2026-02-01    |

## **2. DOCENTE**

| id_usuario | matricula_funcional | area_atuacao             |
| ---------- | ------------------- | ------------------------ |
| 1          | DOC001              | Tecnologia da Informação |
| 3          | DOC002              | Engenharia de Software   |
| 6          | DOC003              | Banco de Dados           |
| 8          | DOC004              | Redes de Computadores    |
| 10         | DOC005              | Inteligência Artificial  |

## **3. ESTUDANTE**

| id_usuario | matricula_discente | semestre_ingresso | data_nascimento |
| ---------- | ------------------ | ----------------- | --------------- |
| 2          | 20261001           | 2026.1            | 2005-08-15      |
| 4          | 20261002           | 2026.1            | 2004-03-20      |
| 5          | 20261003           | 2026.1            | 2005-11-10      |
| 7          | 20261004           | 2026.1            | 2006-02-05      |
| 9          | 20261005           | 2026.1            | 2004-07-22      |

## **4. PUBLICACAO**

| id_publicacao | id_docente | titulo                   | mensagem                                            | tipo_publicacao | data_postagem | prioridade |
| ------------- | ---------- | ------------------------ | --------------------------------------------------- | --------------- | ------------- | ---------- |
| 101           | 1          | Introdução à Programação | Material introdutório sobre lógica de programação.  | material        | 2026-02-01    | alta       |
| 102           | 3          | Engenharia de Software   | Conteúdo sobre ciclo de vida de software.           | aviso           | 2026-02-03    | média      |
| 103           | 6          | Banco de Dados           | Material sobre modelagem relacional.                | material        | 2026-02-05    | alta       |
| 104           | 8          | Redes de Computadores    | Orientações sobre protocolos de rede.               | aviso           | 2026-02-07    | baixa      |
| 105           | 10         | Inteligência Artificial  | Introdução aos conceitos de aprendizado de máquina. | material        | 2026-02-09    | média      |

## **5. ANEXO**

| id_anexo | id_publicacao | nome_arquivo     | tipo_arquivo | url_arquivo                                                                                                                       | data_upload | numero_sequencial |
| -------- | ------------- | ---------------- | ------------ | --------------------------------------------------------------------------------------------------------------------------------- | ----------- | ----------------- |
| 201      | 101           | apostila.pdf     | pdf          | [https://universidade.edu.br/arquivos/apostila.pdf](https://universidade.edu.br/arquivos/apostila.pdf?utm_source=chatgpt.com)     | 2026-02-01  | 1                 |
| 202      | 102           | engenharia.pdf   | pdf          | [https://universidade.edu.br/arquivos/engenharia.pdf](https://universidade.edu.br/arquivos/engenharia.pdf?utm_source=chatgpt.com) | 2026-02-03  | 1                 |
| 203      | 103           | banco_dados.pdf  | pdf          | [https://universidade.edu.br/arquivos/banco.pdf](https://universidade.edu.br/arquivos/banco.pdf?utm_source=chatgpt.com)           | 2026-02-05  | 1                 |
| 204      | 104           | redes.pdf        | pdf          | [https://universidade.edu.br/arquivos/redes.pdf](https://universidade.edu.br/arquivos/redes.pdf?utm_source=chatgpt.com)           | 2026-02-07  | 1                 |
| 205      | 105           | inteligencia.pdf | pdf          | [https://universidade.edu.br/arquivos/ia.pdf](https://universidade.edu.br/arquivos/ia.pdf?utm_source=chatgpt.com)                 | 2026-02-09  | 1                 |

## **6. ENTREGAVEL**

| id_entregavel | titulo                      | descricao                                                 | data_postagem | data_limite | tipo_entregavel |
| ------------- | --------------------------- | --------------------------------------------------------- | ------------- | ----------- | --------------- |
| 301           | Atividade 01 - Algoritmos   | Desenvolver algoritmo utilizando estruturas condicionais. | 2026-02-02    | 2026-02-15  | arquivo         |
| 302           | Projeto de Software         | Elaborar documentação de um sistema.                      | 2026-02-04    | 2026-02-20  | arquivo         |
| 303           | Modelagem de Banco de Dados | Criar um modelo entidade-relacionamento.                  | 2026-02-06    | 2026-02-22  | arquivo         |
| 304           | Exercício de Redes          | Resolver questões sobre protocolos de comunicação.        | 2026-02-08    | 2026-02-25  | arquivo         |
| 305           | Pesquisa sobre IA           | Elaborar uma pesquisa sobre aprendizado de máquina.       | 2026-02-10    | 2026-02-28  | arquivo         |

## **7. DUVIDA**

| id_duvida | id_estudante | titulo_duvida           | pergunta                                                    | data_pergunta | status     | resposta                                                                                       | data_resposta |
| --------- | ------------ | ----------------------- | ----------------------------------------------------------- | ------------- | ---------- | ---------------------------------------------------------------------------------------------- | ------------- |
| 401       | 2            | Estruturas condicionais | Como utilizar o comando if em Python?                       | 2026-02-05    | RESPONDIDA | Utilize if seguido da condição e dos comandos.                                                 | 2026-02-06    |
| 402       | 4            | Engenharia de Software  | Qual a diferença entre requisito funcional e não funcional? | 2026-02-07    | RESPONDIDA | Requisitos funcionais definem funcionalidades; não funcionais definem restrições e qualidades. | 2026-02-08    |
| 403       | 5            | Banco de Dados          | O que é uma chave estrangeira?                              | 2026-02-09    | RESPONDIDA | É um atributo que referencia uma chave de outra tabela.                                        | 2026-02-10    |
| 404       | 7            | Redes de Computadores   | Qual a função do protocolo TCP?                             | 2026-02-11    | PENDENTE   | NULL                                                                                           | NULL          |
| 405       | 9            | Inteligência Artificial | O que é aprendizado supervisionado?                         | 2026-02-13    | PENDENTE   | NULL                                                                                           | NULL          |

## **8. SUBMETE**

| id_estudante | id_entregavel | data_envio | url_submissao                                                                                                           | status_entrega | nota |
| ------------ | ------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------- | -------------- | ---- |
| 2            | 301           | 2026-02-14 | [https://universidade.edu.br/submissoes/301.pdf](https://universidade.edu.br/submissoes/301.pdf?utm_source=chatgpt.com) | ENTREGUE       | 9.5  |
| 4            | 302           | 2026-02-19 | [https://universidade.edu.br/submissoes/302.pdf](https://universidade.edu.br/submissoes/302.pdf?utm_source=chatgpt.com) | ENTREGUE       | 8.5  |
| 5            | 303           | 2026-02-21 | [https://universidade.edu.br/submissoes/303.pdf](https://universidade.edu.br/submissoes/303.pdf?utm_source=chatgpt.com) | ENTREGUE       | 10.0 |
| 7            | 304           | 2026-02-24 | [https://universidade.edu.br/submissoes/304.pdf](https://universidade.edu.br/submissoes/304.pdf?utm_source=chatgpt.com) | ENTREGUE       | 7.5  |
| 9            | 305           | 2026-02-27 | [https://universidade.edu.br/submissoes/305.pdf](https://universidade.edu.br/submissoes/305.pdf?utm_source=chatgpt.com) | ENTREGUE       | 9.0  |

## **9. RESPONDE**

| id_duvida | id_docente | resposta                                                                                               | data_resposta | confirmado |
| --------- | ---------- | ------------------------------------------------------------------------------------------------------ | ------------- | ---------- |
| 401       | 1          | Utilize a estrutura if seguida da condição e dos comandos que deseja executar.                         | 2026-02-06    | TRUE       |
| 402       | 3          | Requisitos funcionais descrevem o que o sistema faz; não funcionais descrevem como ele deve funcionar. | 2026-02-08    | TRUE       |
| 403       | 6          | A chave estrangeira estabelece um relacionamento entre tabelas.                                        | 2026-02-10    | TRUE       |
| 404       | 8          | O TCP garante a entrega ordenada e confiável dos dados.                                                | 2026-02-12    | TRUE       |
| 405       | 10         | Aprendizado supervisionado utiliza dados previamente rotulados para treinar modelos.                   | 2026-02-14    | TRUE       |

---

## 7. Consultas em Linguagem Natural
<!-- Responsável: Integrante 2 -->

### 7.1. Perguntas de Negócio Respondidas pelo Banco (3 a 5 consultas)
*(Preencher aqui)*
```[cite: 1, 2, 6, 7]
