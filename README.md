# Sistema de Migração de Notas com Lista Duplamente Encadeada

Projeto acadêmico desenvolvido para a disciplina de Estrutura de Dados/Algoritmos (Apl2) do curso de Ciência da Computação — Universidade Presbiteriana Mackenzie.

## Problema

Um sistema legado armazena registros de alunos (id, nome e nota em dois campos separados: parte inteira e parte decimal) em uma **lista simplesmente encadeada**. O objetivo é migrar esses dados para uma nova estrutura — uma **lista duplamente encadeada** — com um modelo de dados mais adequado (nota unificada em `float`), e a partir daí realizar operações de filtragem, transformação e análise sobre os dados migrados.

## O que o projeto implementa

- **`DLinkedList`** — lista duplamente encadeada (com referências `head`/`tail` e contador de nós), implementada do zero, com operações de inserção no início/fim, busca e remoção por chave, e limpeza da lista.
- **`Operation`** — camada de transformação e análise sobre a lista, incluindo:
  - `map()` — migra os dados do modelo legado (`LinkedListOriginal`) para o novo modelo (`DLinkedList`)
  - `filterRemoveNonGraded()` / `filterRemoveGraded()` — filtragem por presença de nota
  - `filterRemoveBelowAverage()` — filtragem por desempenho relativo à média
  - `reduce()` — cálculo da média das notas válidas
  - `mapToString()` — serialização dos dados para exportação (CSV)
- **`Data`** — camada de I/O (leitura de `dados.txt`, escrita de `dados.csv`).
- **`MainApl2`** — carrega a base original, executa a migração, aplica as operações de filtragem/análise e persiste o resultado.

## Como rodar

```bash
cd src
javac apl2/*.java MainApl2.java
java MainApl2
```

O programa lê `dados.txt` (base original) e gera `dados.csv` (base migrada e processada).

## Conceitos aplicados

- Estruturas de dados lineares (listas encadeadas simples e duplamente encadeadas)
- Migração e transformação de modelos de dados
- Filtragem, agregação (média) e derivação de subconjuntos a partir de uma coleção
- Separação de responsabilidades entre modelo de dados, regras de negócio (`Operation`) e I/O (`Data`)

## Autoria

Projeto em grupo (4 integrantes) — Universidade Presbiteriana Mackenzie, 2025.
