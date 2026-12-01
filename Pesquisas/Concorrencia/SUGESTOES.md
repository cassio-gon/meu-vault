---
title: Sugestões de implementação — concorrentes do Calima
area: Concorrencia
tags: [concorrencia, calima, sugestoes]
source: routine
---

# Sugestões de implementação (lista única)

> Alimentada todo dia pela rotina "Vigia de concorrência — diário". As fichas dos concorrentes ficam em `fichas/`.
> **Nota (0 a 10)** = valor para o médico ou paciente (0–4) + força no mercado (0–3) + encaixe no Calima (0–3).
> O esforço não entra na nota. Se esbarrar em privacidade, Anvisa, Apple ou CFM, a nota é no máximo 2.
> **Status:** nova, aprovada, descartada ou feita. Só o Cássio aprova ou descarta. A aprovada vai para
> `workstations/Calima/PENDENCIAS.md` numa sessão local, e nada é implementado sozinho.
> A descartada só volta com fato novo. Os IDs (S-001, S-002…) são únicos no arquivo inteiro e não são reutilizados.

## Com nota (da maior para a menor)

| ID | Sugestão | Tipo | Nota (V+M+E) | Esforço | Visto em (link e evidência) | Calima hoje (arquivo) | Status | Criada | Atualizada |
|---|---|---|---|---|---|---|---|---|---|

## A confirmar (sem nota)

| ID | Sugestão | Tipo | Visto em (link e evidência) | O que falta confirmar | Status | Criada | Atualizada |
|---|---|---|---|---|---|---|---|

## Travadas (nota máxima 2)

| ID | Sugestão | Tipo | Nota (V+M+E, limitada a 2) | Motivo e fonte da regra | Visto em (link e evidência) | Status | Criada | Atualizada |
|---|---|---|---|---|---|---|---|---|
