
<p align="center">
  <img src="./docs/imagens/banner.png" width="100%" alt="Natureza e Identidade Indígena">
</p># Vozes Ancestrais
<p align="center">
  <img src="https://img.shields.io/badge/Oracle%20APEX-Database-red?logo=oracle" />
  <img src="https://img.shields.io/badge/SQL-Relational%20Database-blue" />
  <img src="https://img.shields.io/badge/Draw.io-Modeling-orange" />
</p>
**Banco de Dados Relacional para organização de informações sobre povos indígenas, línguas e patrimônio linguístico.**

---

## Sobre o projeto

O projeto Vozes Ancestrais consiste no desenvolvimento de um banco de dados relacional voltado à organização e ao armazenamento de informações sobre povos indígenas, suas línguas, palavras e respectivas fontes documentais.

A proposta surgiu como um projeto acadêmico, com o objetivo de aplicar conceitos de modelagem de dados e linguagem SQL na construção de uma estrutura capaz de representar e relacionar diferentes informações sobre a diversidade linguística indígena.

Além do desenvolvimento técnico, o projeto busca contribuir para a organização e valorização de informações relacionadas ao patrimônio linguístico e cultural indígena.

## Objetivos

- Desenvolver um banco de dados relacional estruturado.
- Representar os relacionamentos entre povos indígenas, línguas e palavras.
- Organizar informações linguísticas e suas respectivas fontes.
- Aplicar conceitos de modelagem, integridade referencial e manipulação de dados.
- Desenvolver consultas SQL para recuperação e análise das informações armazenadas.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Oracle Database | Sistema gerenciador de banco de dados |
| Oracle APEX | Ambiente de desenvolvimento e execução SQL |
| SQL | Criação, manipulação e consulta dos dados |
| Draw.io | Elaboração dos diagramas de modelagem |

## Estrutura do banco de dados

O banco de dados foi organizado em entidades que representam diferentes aspectos das informações culturais e linguísticas.

Entre as principais entidades estão:

- **PovoIndigena:** informações sobre os povos indígenas.
- **Linguas:** registro das línguas.
- **PovosLinguas:** relacionamento entre povos e línguas.
- **FamiliaLinguistica:** classificação das famílias linguísticas.
- **Palavras:** armazenamento de informações sobre palavras.
- **LinguasPalavras:** relacionamento entre línguas e palavras.
- **PalavrasRelacionamento:** representação das relações entre palavras.
- **PalavrasFontes:** associação entre palavras e suas fontes.

## Recursos SQL implementados

Durante o desenvolvimento, foram aplicados diferentes recursos da linguagem SQL:

- Criação e alteração de tabelas (`CREATE TABLE` e `ALTER TABLE`).
- Definição de chaves primárias e estrangeiras (PK e FK).
- Inserção e organização de registros (`INSERT INTO`).
- Criação de índices (`CREATE INDEX`).
- Criação de visões (`CREATE VIEW`).
- Consultas com `SELECT`, `INNER JOIN` e `LEFT JOIN`.
- Consultas com funções de agregação e `GROUP BY`.
- Consultas com subconsultas.

## Modelagem do banco de dados

Os diagramas abaixo representam a estrutura do banco de dados, incluindo suas entidades, atributos e relacionamentos.

### Modelo conceitual


![Modelo lógico](./docs/modelo-logico.png)

### Modelo lógico

![Modelo conceitual](./docs/modelo-conceitual.png)

## Origem dos dados

O banco utiliza uma combinação de informações obtidas por meio de pesquisa documental e dados demonstrativos para composição e teste dos registros.

As fontes consultadas serão identificadas na documentação do projeto, respeitando a distinção entre informações documentadas e dados utilizados para demonstração.

## Desenvolvimento

Projeto desenvolvido como atividade acadêmica da disciplina de Banco de Dados II, no curso de Análise e Desenvolvimento de Sistemas do Instituto Federal de Educação, Ciência e Tecnologia do Rio Grande do Sul (IFRS).

---

**Projeto acadêmico | Banco de Dados II | IFRS**
