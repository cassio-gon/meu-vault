---
title: Vigia de Concorrência — 2026-11-29
date: 2026-11-29
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **A Julia junta secretária de IA no WhatsApp e escriba por R$ 149/mês** para um profissional. Calima com o add-on custaria R$ 149,80, o que dá um empate quase exato.
- **A MedWiser cobra R$ 199/mês pelo escriba médico** e pede cartão no teste. Também tem alertas em exames e chat clínico, recursos que a Apple barrou no Calima.
- **O CLINICAPRO estrutura a voz em SOAP com CID-10** e cobra de R$ 79 a R$ 229 por profissional.
- O PsicoManager transcreve e resume a sessão de vídeo. Calima sem mudança (R$ 49,90). A recomendação (b) fica mais firme.

> Comparado com o relatório de **2026-11-28**. **Varredura completa:** não (domingo; a última foi em 23/11 e a próxima é amanhã, segunda). Reabertas só as páginas de quem apareceu na busca.
> Calima conferido no repo (`origin/main` `83516a4`): R$ 49,90 no site (7 ocorrências), `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com default 4990.

## Achados

1. **Julia: secretária de IA no WhatsApp e escriba de consulta no mesmo plano, a partir de R$ 149/mês.**
   - A capa marca como "NOVO" o recurso "A Julia agora acompanha a consulta e escreve o prontuário".
   - **No WhatsApp:** responde 24 h, passa preço, agenda sem overbooking, confirma na véspera, reativa paciente sumido e entende áudio. Assunto delicado vai para o profissional.
   - **Na consulta:** grava com consentimento registrado, preenche o prontuário da especialidade e deixa a nota para revisar e assinar. Gera atestado e manda as orientações pelo WhatsApp.
   - Atende clínica médica, odontologia, psicologia, estética, nutrição e fisioterapia. Conecta o WhatsApp por QR code, ou seja, sem a API oficial.
   - **Preço por mês:** Solo R$ 149 (1 profissional), Equipe R$ 228 (até 6) e Pro R$ 319 (até 20). O anual sai 15% mais barato. O teste dura 7 dias, sem cartão.

   Fonte: [soujulia.com.br](https://www.soujulia.com.br/), lida em 29/11/2026. Primeira vez neste vigia.
   ![Julia, capa no celular](https://agente.cassiogon.tech/prints/e69dbc04f0f477c7d078dd7f6dba1d56.jpg)
   - **E daí pro Calima:** R$ 149 pelo pacote completo é praticamente o mesmo que Calima + add-on (R$ 49,90 + R$ 99,90 = R$ 149,80). Isso confirma a âncora do add-on. Por outro lado, a Julia não tem teleconsulta, plantão nem receita, e usa WhatsApp por QR code, não a API oficial.

2. **MedWiser: escriba "agêntico" para médico por R$ 199/mês, com cartão exigido no teste.**
   - Grava a consulta e gera anamnese, SOAP, atestado, receita e pedido de exames. Faz alertas automáticos em exames (dose perigosa, interação, sugestão de exames), tem chat clínico com o histórico do paciente e atualiza sozinha o perfil (alergias, medicações, condições). Tem app nativo para iOS e Android.
   - **Preço:** plano único. A página mostra R$ 199/mês junto do anual (R$ 2.388 cobrados de uma vez, "economize R$ 360 por ano", −13%). O preço mensal sem desconto não apareceu na leitura. O teste dura 7 dias e só começa com o cadastro do cartão.

   Fonte: [medwiser.app](https://www.medwiser.app/), lida em 29/11/2026. Primeira vez neste vigia.
   ![MedWiser, capa no celular](https://agente.cassiogon.tech/prints/10d18516eca8f53b29a4895ef3dc14be.jpg)
   - **E daí pro Calima:** custa 4 vezes o preço do Calima e vende justamente o apoio à decisão que a Apple tratou como diagnóstico no Calima. Vale conferir se esse app nativo passou pela App Store com os alertas ligados.

3. **CLINICAPRO: sistema "AI First" com captura por voz em SOAP + CID-10, de R$ 79 a R$ 229 por profissional.**
   - A IA transcreve a consulta e estrutura a evolução em SOAP com CID-10. O paciente precisa consentir, e o áudio é descartado em até 24 h. Tem telemedicina nativa (a partir do plano Pro), TISS, e confirmação e lembretes por WhatsApp sem IA. Tem página própria para psicólogos.
   - **Preço por profissional por mês:** Essencial R$ 79, Pro R$ 129 e Clínica R$ 229. O anual dá 2 meses grátis. O teste dura 14 dias, sem cartão. A página não diz em qual plano entra a voz.

   Fonte: [clinicapro.com.br](https://clinicapro.com.br/), lida em 29/11/2026. Primeira vez neste vigia.
   - **E daí pro Calima:** voz + teleconsulta só a partir de R$ 129. O Calima entrega o mesmo por R$ 49,90. O CID-10 sugerido é o tipo de recurso que o Calima tirou por causa da Anvisa.

4. **PsicoManager: transcrição e "Resumo da sessão" por IA na Sala Virtual.**
   - O profissional liga a transcrição durante a sessão online. Transcrição e resumo editável ficam prontos em até 24 h na ficha do cliente. O uso é ilimitado no Individual Plus. Nos planos Básico e Pró, e nas clínicas sem o serviço de IA, o uso consome créditos de preço não público. O artigo foi atualizado em 28/11/2026.

   Fonte: [Central de Ajuda PsicoManager, 28/11/2026](https://core.psicomanager.com/central-de-ajuda/psicomanager/artigo/sala-virtual-resumo-da-sessao-ia-8-4-2026). O recurso aparece pela primeira vez neste vigia (o preço do PsicoManager está na varredura de 23/11).
   - **E daí pro Calima:** a maior vertical de psicologia já transcreve a sessão de vídeo. Isso reforça que a psicologia está saturada, e o Calima não deveria entrar nela pelo escriba.

5. **Click Atendimento: marketplace de teleconsulta que paga ao profissional por consulta e traz prontuário com IA.**
   - Recruta médico, psicólogo, fisioterapeuta e nutricionista. O paciente paga ao Click antes da consulta por vídeo, que roda no navegador. O profissional recebe R$ 60 (médico), R$ 40 (psicólogo e fisioterapeuta) ou R$ 30 (nutricionista) por consulta. Há transcrição com rascunho de relatório, com o consentimento do paciente. O preço pago pelo paciente não é público.

   Fonte: [clickatendimento.com.br](https://clickatendimento.com.br/for-professionals), lida em 29/11/2026. Primeira vez neste vigia.
   - **E daí pro Calima:** o repasse ao médico (R$ 60) sugere um preço ao paciente acima dos R$ 49,90 da avulsa do Calima. É um modelo de marketplace, diferente da teleconsulta com o próprio médico.

6. **WhatsMED: pronto-socorro online a R$ 59,90 + taxas, sem mensalidade.**
   - Clínico geral 24 h, com devolução do valor se nenhum médico assumir em 45 min. A consulta agendada com especialista vai de R$ 79,90 a R$ 700, com média de R$ 129,67 em clínica médica. Os pacotes de 3, 5 e 10 consultas custam de R$ 80,80 a R$ 72,30 por consulta. Receita, atestado e pedido de exame estão inclusos.

   Fonte: [whatsmed.com.br/precos](https://whatsmed.com.br/precos), lida em 29/11/2026. Primeira vez neste vigia.
   - **E daí pro Calima:** a avulsa do Calima (R$ 49,90) fica abaixo do pronto-socorro online da WhatsMED. Não há pressão por esse lado.

## Regulação

- **Nada novo.**
- **CFM 2.454/2026:** só textos que repetem a regra (Portal Telemedicina, Conclínica, AI Brasil e Brasil em Folhas, de 24 a 26/11).
- **Meta/WhatsApp:** guias de 27 e 28/11 (AI Brasil, Agentency) repetem a cobrança por mensagem entregue e a restrição a assistentes genéricos desde 15/01. Nada novo da Meta.
- **Anvisa, ANPD, CFP, CFN, CFO, COFFITO, Cofen e Apple:** nada nas últimas 24 h.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** nada novo hoje. Continuam valendo a Oi Clinic (R$ 19,90 a R$ 39,90) e os já registrados. MedWiser (R$ 199) e CLINICAPRO (R$ 129 com teleconsulta) ficam acima.
- **Tudo-em-um:** o CLINICAPRO cobra R$ 129 por voz + teleconsulta. Os R$ 49,90 do Calima seguem baratos para o médico.
- **Teleconsulta avulsa:** nada abaixo de R$ 49,90 que seja novo. A WhatsMED cobra R$ 59,90 + taxas.
- **Secretária por profissional:** a Julia vende secretária + escriba por R$ 149, o que deixa só a secretária implicitamente abaixo de R$ 149. Não há um preço separado só da secretária. Nada novo abaixo de R$ 99,90.

## Comoditização

- **Escriba nativo em ERP:** entram na lista o CLINICAPRO (voz em SOAP), o PsicoManager (sessão de vídeo) e a Julia (escriba dentro da secretária). O movimento de ontem continua.
- **Secretária + escriba no mesmo produto:** a Julia é a segunda nesse formato (depois da Hill Odonto, no plano de R$ 199,90). O pacote "atende no WhatsApp e escreve o prontuário" está virando categoria.
- **Meta, n8n e big techs:** nada novo.

## Posicionamento

- **(b) fica mais firme:** a Julia, com secretária + escriba por R$ 149, a Villo (R$ 89,90) e a Hill (R$ 110 acima do plano de entrada) cercam os R$ 99,90. Recomendação: vender o add-on como "Calima + Secretária por R$ 149,80", o mesmo preço da Julia, mas com teleconsulta, receita e plantão, que ela não tem.
- **(a) e (c):** sem mudança de recomendação (para (c), testar enfermagem primeiro, como ontem).

---
Checado hoje: 8 buscas (prontuário por voz, secretária no WhatsApp, rodadas, CFM, escribas globais, teleconsulta avulsa/Black Friday, outras profissões, Meta/WhatsApp) e 8 páginas lidas (MedWiser ×2, Julia, WhatsMED, Click Atendimento, CLINICAPRO, PsicoManager e a busca da Unimed-BH), com 2 prints. Calima conferido no repo.

Já registrados e não repetidos: Versatilis, FluKAI, Cloudia, Vem Consulta, Clicou Consulta, Skedia, Certu, Lima IA tech, Aura, Ordexa, Klinity, Villo, SmartDoctor, RMED, Lina (Consultório Fácil), Medcloud Laraa Max e DoctorAssistant.

Vistos sem novidade ou fora do foco: o "Novo Prontuário" com voz da Unimed-BH (interno para cooperados, já citado no Valor de 09/09/2026), Healthtech Rounds #07 (nenhuma rodada de escriba no Brasil) e o anúncio de R$ 120 mi do governo para pesquisa clínica (fora do foco).

Reserva: nenhuma página precisou de reserva. Nenhum número foi estimado.
