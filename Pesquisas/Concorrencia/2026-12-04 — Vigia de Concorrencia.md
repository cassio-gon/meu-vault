---
title: Vigia de Concorrência — 2026-12-04
date: 2026-12-04
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Google lançou o MedGemma 2 (03/12):** modelo médico aberto, com uma versão que roda no celular sem internet. Não é escriba pronto nem ditado em pt-BR, mas barateia quem quiser montar um.
- Fora isso, sem mudança relevante desde 2026-12-03: nada novo em preço, regulação, Meta ou nos escribas brasileiros. Recomendações mantidas.
- Parte B em andamento (concorrente do dia: MedWiser).

> Comparado com o relatório de **2026-12-03**. **Varredura completa:** não (sexta; a última foi 30/11). Nenhum alvo da lista apareceu no noticiário com mudança, então nenhuma página de preço foi reaberta.
> Calima conferido no repo (`origin/main` `b3e1248`, novo desde ontem: a teleconsulta longa passa a gerar prontuário, teto de 30 mil para 120 mil caracteres): R$ 49,90 no site (7 ocorrências), `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com default 4990.

## Achados

1. **Google lança o MedGemma 2, modelo médico aberto que roda offline no celular.** Saiu em 03/12, sobre o Gemma 4, em duas versões: a 26B (servidor ou nuvem privada) e a E4B, feita para rodar inteira no celular, tablet ou notebook, sem internet. O Google diz que aplicações feitas com ele podem apontar informação que falta, consultar prontuário por FHIR, calcular escores e citar diretrizes, sempre sob supervisão do médico. Os pesos estão abertos (Hugging Face, Ollama, llama.cpp). Não é produto para o médico final, e a página não fala em transcrição nem em pt-BR.
   Fonte: [blog do Google, 03/12/2026](https://blog.google/innovation-and-ai/technology/health/medgemma-2/) e [Eurisko, 03/12/2026](https://gd.eurisko.com.br/2026/12/03/google-lanca-medgemma-2-e-aproxima-a-ia-de-fluxos-de-trabalho-clinicos/), lidos em 04/12/2026. Primeira vez neste vigia.
   - **E daí pro Calima:** um modelo médico que roda no aparelho, sem mandar nada a servidor, combina com a promessa de privacidade do Calima e vale um teste futuro para organizar o texto sem sair do celular; ao mesmo tempo, baixa a barreira para escribas novos e baratos.

## Regulação

- **CFM 2.454/2026:** só artigos repetindo a norma (InfoMoney, Cescon Barrieu, guias de blog). Nada novo.
- **ANPD:** processo contra o Governo do Paraná por biometria de estudantes (fora da saúde) e edital de concurso. Nada sobre saúde.
- **Anvisa, Apple, CFP, CFN, CFO, COFFITO, Cofen:** nada novo na semana.
- **Meta/WhatsApp:** só guias repetindo a cobrança por mensagem e a isenção das respostas do Meta Business Agent (já registrada em 20/11). Nada novo.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** sem mudança (Ordexa R$ 49, Oi Clinic R$ 19,90–39,90, NurseUp, Desler grátis por tempo limitado, Aionis R$ 49,90 na psicologia).
- **Tudo-em-um:** sem mudança (iClinic com IA a partir de R$ 99 no mensal; campanha de dezembro no anual).
- **Teleconsulta ao paciente:** sem mudança de patamar (LoopMed R$ 39,90 na 1ª consulta por chat, Teledoc R$ 49,90, Conexa a partir de R$ 59,90, Meu Doutor 24h R$ 79,90; Cuidei+ por assinatura de R$ 19,90/mês).
- **Secretária por profissional:** sem mudança (piso do Dr. Agenda, R$ 70).

## Comoditização

- O MedGemma 2 (achado 1) é big tech entregando de graça a camada de modelo médico, inclusive no aparelho; não é ditado clínico em pt-BR pronto para uso. Nenhum ERP anunciou escriba nativo novo hoje: o texto do HiDoctor no TI Inside (03/12) é conteúdo pago sobre o LIVE e o Neo, já conhecidos.

## Posicionamento

- Sem mudança de recomendação.

---
Checado hoje: 11 buscas (prontuário com IA por voz, secretária no WhatsApp, rodadas, CFM, escribas globais, teleconsulta avulsa, Meta/WhatsApp, outras profissões, ANPD/Anvisa, big tech, Rivio) e 5 páginas lidas (blog do Google, Eurisko, TI Inside ×2, Dietitian).

Vistos sem novidade ou fora do foco: Rivio (agentes de IA no faturamento de hospitais, novo CTO), HiDoctor (conteúdo pago), Dietitian (software de nutrição sem escriba por voz na página inicial), AskMed AI (assistente de perguntas, não escriba), Plenne, PsiNota, Corpora, Dr. Assistente, Dora Health, Santé, CLINICAPRO, Clinia, Cloudia, Secretar.AI, Certu (já registrados).

Reserva: nenhuma página precisou de reserva; tudo veio pelo agente web.
