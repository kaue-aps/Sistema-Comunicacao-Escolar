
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

## 1. USUARIO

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

## 2. ESTUDANTE

| id_usuario (PK/FK) | matricula_discente | data_nascimento | semestre_ingresso | id_curso (FK) |
|---|---|---|---|---|
| 1 | 202610001 | 2005-03-12 | 2026.1 | 1 |
| 2 | 202610002 | 2004-07-21 | 2026.1 | 2 |
| 3 | 202610003 | 2005-11-08 | 2026.1 | 3 |
| 4 | 202610004 | 2003-05-17 | 2026.1 | 1 |
| 5 | 202610005 | 2004-09-30 | 2026.1 | 2 |

## 3. DOCENTE

| id_usuario (PK/FK) | matricula_funcional | area_atuacao |
|---|---|---|
| 6 | DOC001 | Engenharia de Software |
| 7 | DOC002 | Banco de Dados |
| 8 | DOC003 | Redes de Computadores |
| 9 | DOC004 | Matemática Aplicada |
| 10 | DOC005 | Sistemas de Informação |

## 4. SETOR_INSTITUCIONAL

| id_usuario (PK/FK) | sigla_setor | tipo_setor |
|---|---|---|
| 11 | DAE | Administrativo |
| 12 | CCT | Acadêmico |
| 13 | CCA | Acadêmico |
| 14 | DTI | Tecnológico |
| 15 | PROGRAD | Administrativo |

## 5. SETOR_TELEFONE

| id_setor (PK/FK) | telefone_contato (PK) |
|---|---|
| 11 | (88) 3102-1001 |
| 12 | (88) 3102-1002 |
| 13 | (88) 3102-1003 |
| 14 | (88) 3102-1004 |
| 15 | (88) 3102-1005 |

## 6. CURSO

| id_curso (PK) | nome_curso | turno | carga_horaria_total | id_setor (FK) |
|---|---|---|---|---|
| 1 | Engenharia de Software | Noturno | 3200 | 12 |
| 2 | Ciência da Computação | Integral | 3200 | 12 |
| 3 | Administração | Noturno | 3000 | 13 |
| 4 | Sistemas de Informação | Integral | 3000 | 12 |
| 5 | Engenharia Elétrica | Integral | 3600 | 13 |

## 7. DISCIPLINA

| id_disciplina (PK) | nome_disciplina | carga_horaria | id_curso (FK) |
|---|---|---|---|
| 1 | Programação Orientada a Objetos | 80 | 1 |
| 2 | Banco de Dados | 80 | 2 |
| 3 | Algoritmos e Estruturas de Dados | 80 | 1 |
| 4 | Gestão Empresarial | 60 | 3 |
| 5 | Redes de Computadores | 80 | 4 |

## 8. TURMA

| id_turma (PK) | codigo_turma | semestre_letivo | sala | horario | id_disciplina (FK) |
|---|---|---|---|---|---|
| 1 | ESO-2026A | 2026.1 | B101 | Seg/Qua 19:00 | 1 |
| 2 | CC-2026A | 2026.1 | B102 | Ter/Qui 08:00 | 2 |
| 3 | ESO-2026B | 2026.1 | B103 | Seg/Qua 20:40 | 3 |
| 4 | ADM-2026A | 2026.1 | C201 | Ter/Qui 19:00 | 4 |
| 5 | SI-2026A | 2026.1 | B104 | Sex 19:00 | 5 |

## 9. CURSA

| id_estudante (PK/FK) | id_turma (PK/FK) | situacao_matricula |
|---|---|---|
| 1 | 1 | Ativa |
| 2 | 2 | Ativa |
| 3 | 4 | Ativa |
| 4 | 3 | Ativa |
| 5 | 5 | Trancada |

## 10. MINISTRA

| id_docente (PK/FK) | id_turma (PK/FK) | funcao |
|---|---|---|
| 6 | 1 | Professor titular |
| 7 | 2 | Professor titular |
| 8 | 3 | Professor titular |
| 9 | 4 | Professor titular |
| 10 | 5 | Professor titular |

## 11. PUBLICACAO

| id_publicacao (PK) | titulo | mensagem | tipo_publicacao | data_postagem | prioridade | id_emissor (FK) | id_curso (FK) | id_turma (FK) |
|---|---|---|---|---|---|---|---|---|
| 1 | Prova de POO | A avaliação será realizada na próxima quarta-feira. | Avaliação | 2026-02-10 | Alta | 6 | 1 | 1 |
| 2 | Semana Acadêmica | Inscrições abertas para a semana acadêmica. | Evento | 2026-02-11 | Média | 7 | 2 | 2 |
| 3 | Aula Cancelada | A aula de algoritmos foi cancelada. | Aviso | 2026-02-12 | Alta | 8 | 1 | 3 |
| 4 | Palestra de Gestão | Palestra sobre empreendedorismo na sexta-feira. | Evento | 2026-02-13 | Baixa | 9 | 3 | 4 |
| 5 | Material de Redes | Novo material disponível para consulta. | Material | 2026-02-14 | Média | 10 | 4 | 5 |

## 12. VISUALIZA

| id_estudante (PK/FK) | id_publicacao (PK/FK) | data_hora_leitura | confirmado |
|---|---|---|---|
| 1 | 1 | 2026-02-10 14:30:00 | Sim |
| 2 | 2 | 2026-02-11 10:15:00 | Sim |
| 3 | 3 | 2026-02-12 16:20:00 | Não |
| 4 | 4 | 2026-02-13 18:00:00 | Sim |
| 5 | 5 | 2026-02-14 09:45:00 | Não |

## 13. ENTREGAVEL

| id_entregavel (PK) | titulo | descricao | tipo_entregavel | data_postagem | data_limite | id_turma (FK) | id_docente (FK) |
|---|---|---|---|---|---|---|---|
| 1 | Projeto POO | Desenvolver sistema orientado a objetos. | Projeto | 2026-02-10 | 2026-03-10 | 1 | 6 |
| 2 | Modelo ER | Criar modelo entidade-relacionamento. | Atividade | 2026-02-11 | 2026-02-25 | 2 | 7 |
| 3 | Lista de Algoritmos | Resolver exercícios de estruturas de dados. | Lista | 2026-02-12 | 2026-02-28 | 3 | 8 |
| 4 | Plano de Negócios | Elaborar um plano de negócios. | Trabalho | 2026-02-13 | 2026-03-05 | 4 | 9 |
| 5 | Trabalho de Redes | Pesquisar protocolos de comunicação. | Trabalho | 2026-02-14 | 2026-03-15 | 5 | 10 |

## 14. SUBMETE

| id_estudante (PK/FK) | id_entregavel (PK/FK) | data_envio | url_submissao | status_entrega | nota |
|---|---|---|---|---|---|
| 1 | 1 | 2026-03-09 | https://exemplo.edu.br/entregas/1 | Entregue | 9.0 |
| 2 | 2 | 2026-02-24 | https://exemplo.edu.br/entregas/2 | Entregue | 8.5 |
| 3 | 3 | 2026-02-27 | https://exemplo.edu.br/entregas/3 | Entregue | 7.5 |
| 4 | 4 | 2026-03-04 | https://exemplo.edu.br/entregas/4 | Entregue | 9.5 |
| 5 | 5 | NULL | NULL | Pendente | NULL |

## 15. DUVIDA

| id_duvida (PK) | titulo_duvida | pergunta | data_pergunta | resposta | data_resposta | status | id_estudante (FK) | id_turma (FK) | id_docente_resposta (FK) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Dúvida sobre classes | Como implementar herança em Python? | 2026-02-15 | Utilize classes derivadas e herança. | 2026-02-16 | Respondida | 1 | 1 | 6 |
| 2 | Normalização | Qual a diferença entre 2FN e 3FN? | 2026-02-16 | A 3FN elimina dependências transitivas. | 2026-02-17 | Respondida | 2 | 2 | 7 |
| 3 | Listas encadeadas | Como inserir um elemento no início? | 2026-02-18 | Atualize a referência do primeiro nó. | 2026-02-19 | Respondida | 4 | 3 | 8 |
| 4 | Plano de negócios | Qual estrutura devemos utilizar? | 2026-02-20 | Utilize uma estrutura com análise de mercado. | 2026-02-21 | Respondida | 3 | 4 | 9 |
| 5 | Protocolo TCP | Qual a diferença entre TCP e UDP? | 2026-02-22 | NULL | NULL | Pendente | 5 | 5 | NULL |

## 16. ANEXO

| id_publicacao (PK/FK) | numero_sequencial (PK) | nome_arquivo | tipo_arquivo | url_arquivo | data_upload |
|---|---|---|---|---|---|
| 1 | 1 | roteiro_prova.pdf | PDF | https://exemplo.edu.br/anexos/roteiro.pdf | 2026-02-10 |
| 2 | 1 | programacao_evento.pdf | PDF | https://exemplo.edu.br/anexos/evento.pdf | 2026-02-11 |
| 3 | 1 | aviso_cancelamento.pdf | PDF | https://exemplo.edu.br/anexos/aviso.pdf | 2026-02-12 |
| 4 | 1 | palestra_gestao.pdf | PDF | https://exemplo.edu.br/anexos/palestra.pdf | 2026-02-13 |
| 5 | 1 | material_redes.pdf | PDF | https://exemplo.edu.br/anexos/redes.pdf | 2026-02-14 |

---

## Observações sobre a integridade dos dados

1. **USUARIO:** possui 15 registros, sendo 5 estudantes, 5 docentes e 5 representantes de setores institucionais.
2. **Especialização:** os registros das tabelas ESTUDANTE, DOCENTE e SETOR_INSTITUCIONAL referenciam corretamente usuários existentes.
3. **Chaves estrangeiras:** todos os IDs utilizados nas referências correspondem a registros existentes nas tabelas relacionadas.
4. **Relacionamentos N:N:** CURSA, MINISTRA, VISUALIZA e SUBMETE utilizam chaves primárias compostas.
5. **ANEXO:** utiliza chave primária composta por `id_publicacao` e `numero_sequencial`, permitindo vários anexos para uma mesma publicação.
6. **Valores NULL:** representam informações ainda não preenchidas, como respostas pendentes e entregas não realizadas.

---

## 7. Consultas em Linguagem Natural
<!-- Responsável: Integrante 2 -->

### 7.1. Perguntas de Negócio Respondidas pelo Banco (3 a 5 consultas)
*(Preencher aqui)*
```[cite: 1, 2, 6, 7]
