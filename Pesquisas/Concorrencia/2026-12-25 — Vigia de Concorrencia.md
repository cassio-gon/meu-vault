---
title: Vigia de Concorrência — 2026-12-25
date: 2026-12-25
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Plugmed, nova no vigia:** prontuário + agenda + teleconsulta + receita assinada, grátis até 10 atendimentos/mês e R$ 29,99 a R$ 39,99/mês no Profissional (a página mostra os dois valores). Não achei escriba por voz nas páginas lidas; vende "diagnóstico por IA", o que o Calima tirou por causa da Anvisa.
- **GestãoDS lança a Helô (24/12):** agente que resume o histórico antes da consulta, transcreve presencial e teleconsulta, lê exames e vira retornos e exames em tarefas no CRM. Sem limite de uso; preço só na demonstração.
- **Pronto Online, nova:** teleconsulta avulsa a R$ 34,90 (R$ 29,90 no pacote de 2), por chat ou vídeo, 24 h.
- **PSIO (psicologia), novo:** grava e transcreve a sessão, grátis 5 sessões; ilimitado a R$ 109,90/mês.
- Regulação, escribas globais e secretárias no WhatsApp: sem mudança relevante desde 2026-12-24.
- **Estudo do dia: Plugmed** (parcial: site, tutoriais, Google Play e cadastro público; termos não abriram). Nenhuma sugestão nova: a S-011 (anexar exame ao atendimento, só para o médico) subiu de 6 para 7 com a Plugmed como 4ª evidência.

> Comparado com o relatório de **2026-12-24**. **Varredura completa:** não (sexta-feira; a última foi em 21/12). Reabri só as páginas de quem saiu no noticiário.
> Calima conferido no repo (`origin/main` `70d2781`, sem commit novo desde 22/12): `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com padrão 4990.

## Achados

1. **Plugmed: tudo-em-um grátis até 10 atendimentos e R$ 29,99 a R$ 39,99 no ilimitado, com teleconsulta.** Prontuário na nuvem para médico, psicólogo, enfermeiro, fisioterapeuta e dentista. O Residente (grátis, sem cartão) dá agenda e pacientes ilimitados e 10 registros de atendimento por mês. O Profissional traz atendimentos e teleconsultas ilimitados, receita e atestado por WhatsApp, secretárias ilimitadas, "diagnóstico com IA" e marketing para Instagram com IA. O cartão do plano diz R$ 29,99; o texto e o comparativo da mesma página dizem R$ 39,99. Clínica: R$ 69,99 por profissional. Receita no padrão RDC 1000/2025, assinatura VIDaaS, SafeID ou A1. Não encontrei transcrição ou ditado por voz nas páginas lidas (início, recursos e planos). Fonte: [Plugmed, planos](https://plugmed.com.br/planos) e [recursos](https://plugmed.com.br/recursos), lidas em 25/12/2026 (só anunciado).
   - **E daí pro Calima:** é o pacote tudo-em-um mais barato já visto com teleconsulta, abaixo dos R$ 49,90. A diferença do Calima é o ditado por voz, que não aparece lá. A "sugestão de diagnóstico" é o que a Apple e a Anvisa barraram no Calima: não é diferencial a copiar.

![Plugmed, planos no celular](https://agente.cassiogon.tech/prints/dbed1977ba501a05d544d57f559a883e.jpg)

2. **GestãoDS lança a Helô, agente que acompanha a consulta do começo ao fim.** Antes da consulta, resume o histórico e sugere como retomar a conversa. Durante, transcreve (presencial ou teleconsulta, com consentimento) e preenche a anamnese no modelo da especialidade, criado conversando com a IA. Depois, lê exames e preenche a tabela de resultados, e transforma retornos, exames e orçamentos em tarefas no CRM com responsável e prazo, sempre após aprovação do médico. Também dá ao médico uma avaliação da condução (perguntas, empatia, tempo de fala) e tem chat sobre os números da clínica (beta). Áudio descartado; sem limite mensal. A transcrição sozinha pode ser contratada em qualquer plano e vem no Performance. Preço só na demonstração. Fonte: [blog GestãoDS, 24/12/2026](https://www.gestaods.com.br/blog/helo-agente-de-ia-para-medicos/) (telas no post: documentada pelo fornecedor).
   - **E daí pro Calima:** os ERPs estão passando de "transcrição" para "agente". O resumo antes da consulta e o retorno combinado que vira lembrete são as partes mais próximas do Calima (ficha com atendimentos anteriores e retorno); CRM e orçamento são cara de ERP.

3. **Pronto Online: teleconsulta avulsa a R$ 34,90, ou R$ 29,90 no pacote de 2.** Clínico geral 24 h, sem agendamento, começa no chat e vai para vídeo se o médico e o paciente combinarem. Receita (inclusive renovação de azul e amarela com a anterior), atestado, pedido de exames e encaminhamento, assinados em ICP-Brasil, na conta e no WhatsApp. Pix, débito ou crédito. Fonte: [Pronto Online](https://prontoonline.com.br/), lida em 25/12/2026.
   - **E daí pro Calima:** mais uma avulsa abaixo dos R$ 49,90, ao lado de Samaris (R$ 29,90) e LoopMed (R$ 39,90). A teleconsulta do Calima é com o médico do paciente, não pronto atendimento de fila; vale deixar isso claro no portal.

![Pronto Online no celular](https://agente.cassiogon.tech/prints/fe8d8c881ae09c20231aa34ca9b0b909.jpg)

4. **PSIO: escriba para psicólogos, grátis em 5 sessões e ilimitado a R$ 109,90.** Grava a sessão presencial ou online, transcreve e prepara Relato, Impressões, Evolução e Feedback editáveis, em 25 referenciais teóricos. Gratuito permanente (10 pacientes, 5 sessões transcritas); Essencial R$ 109,90 (R$ 87,90 no anual) com sessões ilimitadas e anamnese por link no WhatsApp; Avançado R$ 149,90. O áudio fica guardado no Brasil enquanto a conta existir. O blog deles compara 7 ferramentas: PsiNota AI R$ 49/mês, Sintropia R$ 99, Corpora R$ 94, Twofold R$ 259. Fonte: [PSIO, planos](https://psio.com.br/planos) e [comparativo de 24/12/2026](https://psio.com.br/blog/melhores-ferramentas-para-transcrever-sessoes-de-terapia/).
   - **E daí pro Calima:** a psicologia já tem cinco escribas em pt-BR com plano grátis ou teste; não é a profissão menos servida. O piloto de psicologia do Calima entra num mercado de R$ 49 a R$ 110.

## Regulação

- **CFM:** nada novo. A manchete "CFM vai divulgar nova resolução liberando telemedicina" na home do Saúde Digital News não tem notícia correspondente na semana; parece texto antigo (a norma vigente segue a 2.314/2022). Não entra como achado.
- **ANPD, Anvisa, CFP, CFN, CFO, COFFITO, Cofen, App Store, Meta, Marco Legal da IA:** nada novo desde 24/12.

## Pressão de preço

- **Escriba ou prontuário com IA abaixo de R$ 49,90:** Plugmed grátis (10/mês) e R$ 29,99–39,99, mas sem escriba encontrado; PsiNota AI R$ 49 (psicologia, já registrado). Nenhum escriba médico novo abaixo dos R$ 49,90.
- **Tudo-em-um:** Plugmed deixa prontuário + teleconsulta mais barato que o Calima; o ditado por voz segue sendo o que justifica os R$ 49,90.
- **Teleconsulta avulsa abaixo de R$ 49,90:** Pronto Online R$ 34,90 / R$ 29,90 (novo).
- **Secretária por profissional abaixo de R$ 99,90:** nada novo.

## Comoditização

GestãoDS embute transcrição e agente (Helô) no próprio ERP, com a transcrição incluída no plano Performance: mais um ERP com escriba nativo. Nenhuma big tech lançou ditado clínico em pt-BR; Meta e n8n sem novidade.

## Posicionamento

Sem mudança de recomendação.

---
Checado hoje: 7 buscas (prontuário com IA, secretária no WhatsApp, CFM, escribas globais, teleconsulta avulsa, outras profissões, CFM telemedicina) e 9 páginas (Plugmed início/planos/recursos, GestãoDS Helô, PSIO blog e planos, Pronto Online, mais 2 prints). Vistos e já registrados: Voa, iClinic, HiDoctor, DoctorAssistant.ai, Prontuário IA, MEDC/Aiva, Syntia, Secretária IA, Cloudia, MEDX, Klinity, Santé, AIONIS, LoopMed, Samaris, ClickSaúde, Ouro Verde, Telepatia, SoulClinic, dietsystem. Novos sem achado: OnDoctor (prontuário com IA para clínicas), blü (secretária no WhatsApp genérica).

Reserva: nenhuma página precisou dela. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **Plugmed** ([plugmed.com.br](https://plugmed.com.br/)), cobertura **parcial**. Li início, recursos, planos, tutoriais, diagnóstico por IA, sobre, 3 notícias, o mapa do site, a Google Play (descrição e 3 telas) e o formulário público de cadastro. Os termos de uso não abriram (link "#"). Ficha em `Pesquisas/Concorrencia/fichas/plugmed.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-011 | Anexar foto ou PDF de exame ao atendimento só para o médico, cifrado com a DEK, sem IA | função | [Plugmed, tutorial](https://plugmed.com.br/tutoriais) (documentada), somada a MedWiser, ProDoctor e Pulso | tem em parte: arquivo só vai ao portal do paciente com conta (`public/js/documentos-paciente-ui.js`) | 7 (2+3+2), antes 6 (2+2+2) | Médio; não depende da Apple |

Nenhuma sugestão nova. A Plugmed também entrou como evidência na S-032 (importar pacientes), só anunciada, sem mudar a nota. Ficaram fora: a receita controlada digital pelo SNCR (já está nas pendências), o lembrete e a confirmação de véspera (já nas pendências, e por regra só por e-mail), modelos por especialidade (já nas pendências, Lote 3), o envio do documento por link aberto (contraria a cifra ponta a ponta; o Calima já tem portal cifrado e a folha de compartilhar), a "sugestão de diagnóstico" (retirada do Calima por causa de Apple e Anvisa), secretárias, avaliação no Google e marketing no Instagram (só anunciados e fora do foco).

**Design:** as telas da Google Play mostram um app simples, de formulários brancos e barra inferior com seis ícones, mas com cara de ERP configurável: o médico monta o modelo do prontuário campo a campo, e assinar e enviar o atestado ficam escondidos num menu "Opções" (5 passos pelo tutorial). O primeiro uso pede o certificado digital antes de qualquer atendimento. Não deu para ver revisão, estados vazios nem a teleconsulta ([print da loja](https://agente.cassiogon.tech/prints/dd953abb0cd5dcbfffc8f95349411376.jpg)).

**Vale criar conta?** Não: não há escriba para comparar, e a IA é a sugestão de diagnóstico que o Calima não pode ter.
