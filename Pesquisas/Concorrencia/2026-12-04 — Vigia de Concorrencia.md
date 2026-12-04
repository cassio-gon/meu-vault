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
- **Estudo do dia: MedWiser**, cobertura parcial. Escriba de R$ 199/mês, sem teleconsulta, que manda a consulta ao Gemini, à OpenAI e à Anthropic, sem pseudonimização descrita na política de privacidade. Melhor sugestão nova: guardar no aparelho, cifrado, o ditado que ainda não foi transcrito (S-010, nota 6).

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

## Implementações sugeridas

Concorrente estudado: **MedWiser** ([medwiser.app](https://www.medwiser.app/)), cobertura **parcial** (site, termos, política de privacidade, central de ajuda sem as respostas e as 5 telas do app na Play Store; o app iOS não foi achado na App Store), ficha em `Pesquisas/Concorrencia/fichas/medwiser.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-010 | Guardar no aparelho, cifrado, o ditado ainda não transcrito, com aviso "1 ditado não enviado" para transcrever ou descartar | função | [MedWiser, política de privacidade](https://app.medwiser.app/privacy) (documentada: áudio pendente fica no navegador até a transcrição ser confirmada) | tem em parte: o último áudio fica só em memória, com "Tentar transcrever de novo" (`public/js/app.js`, `lastAudioBlob`); fechar a aba ou o app perde o ditado | 6 (2+1+3) | Médio; não depende da Apple |
| S-011 | Anexar foto ou PDF de exame ao atendimento só para o médico, cifrado, sem enviar ao portal e sem leitura por IA | função | [MedWiser, Google Play](https://play.google.com/store/apps/details?id=com.zennex.medwiser&hl=pt_BR) (vista em tela: botão de câmera ao lado do microfone) | tem em parte: arquivo de exame só vai ao portal do paciente, e só com conta vinculada (`public/js/documentos-paciente-ui.js`) | 5 (2+1+2) | Médio |

Nenhuma nota mudou hoje. O MedWiser entrou como mais uma fonte em S-004 (escutar a consulta inteira, vista em tela; segue nota 8, com três concorrentes), S-006 (alerta de interação, só anunciada; segue a confirmar) e S-003 (exame interpretado por IA, só anunciada; segue travada). Ficaram só na ficha: chat que "valida condutas" (apoio à decisão), perfil do paciente mudado pela IA sem revisão (contraria o `PRODUCT.md`), login com Google ou Apple (quebraria o "servidor nunca vê a senha") e resumo automático do paciente (só anunciado). Teleconsulta, agenda e portal: o MedWiser não tem, e os termos dizem que ele não é telessaúde nem prontuário.

**Design:** a tela de gravação do app é boa e próxima do Calima: um microfone grande, um botão de câmera ao lado, cronômetro e onda enquanto grava, selo "Sincronizado" ao fim (vista em tela, Play Store). O resto não está à vista: SOAP, revisão e documentos só aparecem em montagens do site, e a central de ajuda não mostra as respostas. O aviso de cookies cobre meia tela do site no celular.

**Vale criar conta?** Não: o teste exige cartão (7 dias no site, 30 dias nos termos), e os termos proíbem engenharia reversa e automações não autorizadas.
