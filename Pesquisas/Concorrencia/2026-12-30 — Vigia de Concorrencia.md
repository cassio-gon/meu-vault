---
title: Vigia de Concorrência — 2026-12-30
date: 2026-12-30
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Sem mudança relevante desde 2026-12-29.** Nenhum lançamento, rodada, preço ou regra nova nas buscas de hoje.
- Regulação igual: CFM 2.454 só em artigos de fim de ano; Anvisa só repercussão do P&R de SaMD (24/12); Meta confirma que a tabela de 1º/01/2027 não muda no Brasil.
- Varredura completa foi ontem (29/12); hoje não houve concorrente no noticiário que pedisse reabrir página de preço.
- **Estudo do dia: Turi Saúde** (escriba de R$ 249,90 com 10 transcrições grátis por mês; cobertura parcial). Nenhuma sugestão de nota alta: as novas são a S-041, escolher o microfone do ditado, e a S-042, formulário LME por código, as duas com nota 4.

> Comparado com o relatório de **2026-12-29**. **Varredura completa:** não (a última foi em 29/12). Calima conferido no repo: `origin/main` segue em `6f5061d`, o mesmo de ontem; preço e planos iguais.

## Achados

Nenhum achado hoje.

## Regulação

- **CFM:** nada novo. Só artigos sobre a 2.454 em vigor desde 26/08 ([Medicina S/A](https://medicinasa.com.br/ia-decisoes-saude/), há ~2 dias). A 2.475 (documento com foto para pedir documento médico) já foi registrada em 14/12.
- **Anvisa / ANPD:** só repercussão do P&R de software como dispositivo médico de 24/12, já registrado ([Farma Atual](https://www.farmaatual.com.br/noticia/software-de-saude-com-ia-anvisa-atualiza-guia-e-explica-quando-precisa-de-registro)).
- **CFP, CFN, CFO, COFFITO, Cofen, App Store:** nada novo.
- **WhatsApp / Meta:** a atualização trimestral de 1º/01/2027 não muda as tarifas em reais do Brasil ([Growsoft](https://growsoft.io/calculadora-custo-api-whatsapp/), há ~5 dias), o que já estava registrado em 27/12.

## Pressão de preço

Sem mudança desde 29/12. A tabela de escribas com cota abaixo de R$ 49,90, de teleconsulta avulsa abaixo de R$ 49,90 e de secretárias abaixo de R$ 99,90 está no relatório de ontem.

## Comoditização

Sem mudança. Nenhum ERP anunciou escriba nativo novo; nenhuma big tech lançou ditado clínico em pt-BR; nada novo da Meta ou do n8n.

## Posicionamento

Sem mudança de recomendação.

---
Checado hoje: 13 buscas (prontuário com IA, secretária no WhatsApp, CFM, rodadas, escribas globais, teleconsulta avulsa, Meta/WhatsApp, outras profissões, Anvisa/ANPD, TIC Saúde, ERPs grandes, escriba grátis, big tech). Vistos e já registrados: Voa, Ordexa (páginas de psicologia e TO), PsicoManager, PsiNota, Twofold, Telepatia, Pixeon (retrospectiva 2026), Consultório Live, Ninsaúde (Maria e Safe, preços iguais aos de 07/12 e 14/12), Amplimed, Feegow, Shosp, WhatsMED, Doutor Chamada, THM, Cuidei+ e Versatilis. Novos sem achado: ConverZAP (secretária genérica no WhatsApp, sem preço no trecho), Akatú (psiquiatria online, fora da faixa da avulsa) e artigos comparativos (Mube Virtual, x5ma, Foxx99) que só repetem preços já registrados.

Reserva: nenhuma página precisou de Firecrawl ou WebFetch. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **Turi Saúde** ([turisaude.com.br](https://turisaude.com.br/)), cobertura **parcial**. Li a página inicial, os planos, os termos de uso inteiros, o Turi Saúde Lab e a tela pública de cadastro, e abri as 5 imagens das abas do site (são montagens de divulgação). Não há app nas lojas, central de ajuda, changelog nem tela real do produto. Ficha em `Pesquisas/Concorrencia/fichas/turi-saude.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-041 | Escolher o microfone do ditado: seletor ao lado do gravar mostra qual microfone está captando (aparelho, fone, microfone de mesa) e guarda a escolha no aparelho | função | [Turi Saúde](https://turisaude.com.br/) e [montagem da tela](https://agente.cassiogon.tech/prints/309978790f697fd81c22c37c059eeb7a.jpg) (só anunciada) | tem em parte: a teleconsulta escolhe o microfone (`public/js/tele/tele-previa.js`); o ditado usa sempre o padrão (`public/js/recorder.js`) | 4 (1+0+3) | Pequeno; não depende da Apple (conferir a lista de microfones no WebView do iOS) |
| S-042 | Formulário LME (remédio de alto custo do SUS) como documento novo, preenchido por código a partir da receita e dos dados que o app já tem; CID e o resto ficam para o médico; sem IA | função | [Turi Saúde, planos](https://turisaude.com.br/planos) e [Lab](https://lab.turisaude.com.br/) (só anunciada) | não tem: documentos são receita, atestado, exames e encaminhamento (`TIPOS_DOC` em `public/js/documentos-ui.js`); busca por LME, alto custo, CEAF e componente especializado sem resultado | 4 (2+0+2) | Médio; no iOS fica atrás de `isNativo()` até a Apple aprovar |

Nenhuma nota mudou. A Turi entrou só como evidência (só anunciada, sem mudar a força no mercado) em S-004 (consulta presencial transcrita), S-039 (correção de termos), S-036 (documentos tirados da nota), S-018 (relatório ao paciente, que lá é reescrito pela IA) e S-003 (travada: resumo de exame por foto com o alterado destacado).

Ficaram fora: relatório ao paciente, relatório para plano de saúde e relatório cirúrgico escritos pela IA (texto clínico gerado pela IA contraria o invariante 1 do `CLAUDE.md` do calima), modelo de nota do próprio médico (só anunciado; o Calima tem seções fixas por modalidade), integração com outros prontuários e com a Memed (só anunciada, e o Calima é o próprio prontuário) e agendamento pelo WhatsApp (já é a Secretária IA).

**Design:** a página explica bem o produto em uma rolagem ("pré, durante, pós", cinco abas), e a montagem da gravação mostra qual microfone está captando, um cuidado útil para quem grava longe do aparelho. O contra é o "Adquirir PRO" no topo da tela de atendimento e o Lab como vitrine de agentes com contador de uso, perto do painel de SaaS que o `PRODUCT.md` rejeita. Não deu para ver o app de verdade: as telas do site são montagens ([print da gravação](https://agente.cassiogon.tech/prints/309978790f697fd81c22c37c059eeb7a.jpg)).

**Vale criar conta?** Não. O que falta ver é a revisão da nota, um fluxo que o Calima já tem. O cadastro não pede cartão nem CRM. Os termos proíbem copiar e fazer engenharia reversa, e restringem o cadastro a quem tem vínculo com instituição contratante, o que contradiz a página de preço.

Parte B: 9 páginas e imagens lidas no agente web, nenhuma na reserva.

