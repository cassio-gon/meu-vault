---
title: Vigia de Concorrência — 2026-12-01
date: 2026-12-01
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **O Cuidei+ vende telemedicina por assinatura a R$ 19,90/mês por pessoa** (R$ 23,90 no mensal), com clínico 24 h e 17 especialidades sem custo por consulta. É a nova referência de preço que o paciente vê contra a avulsa de R$ 49,90.
- **O Senado pode votar o PL 931/2026 (IA na saúde) na CAS**: cadastro nacional de sistemas de IA no SUS, avaliação de impacto, pseudonimização "sempre que possível".
- A Veja expôs software de IA vendido a hospitais sem registro na Anvisa. Calima sem mudança (R$ 49,90); recomendações mantidas.

> Comparado com o relatório de **2026-11-30**. **Varredura completa:** não (terça; a última foi ontem, 30/11). Reabertas só as páginas de quem apareceu no noticiário.
> Calima conferido no repo (`origin/main` `83516a4`): R$ 49,90 no site (7 ocorrências), `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com default 4990.

## Achados

1. **Cuidei+: assinatura de telemedicina a R$ 19,90 por pessoa/mês, consulta incluída.**
   - R$ 19,90/mês no anual (R$ 238,80/ano) ou R$ 23,90 no mensal, de 1 a 5 pessoas, sem adesão. Clínico geral 24 h por vídeo e 17 especialidades com hora marcada, sem custo por consulta. Psicólogo e nutricionista à parte, a R$ 50 por sessão.
   - É um cartão de benefícios (não é plano, não é ANS), vendido pela Kit Bell; quem atende é a Lifeprix, pelo navegador. Acesso liberado em até 72 h. Adicionais "em breve": consulta presencial (R$ 15,90), auxílio medicamento (R$ 8,90).
   - O site tem páginas de SEO por especialidade ("Neurologista online desde R$ 16,90/mês") e um comparativo SUS × avulsa × cartão × assinatura.

   Fonte: [cuideimais.com/quanto-custa](https://cuideimais.com/quanto-custa), preços conferidos pelo próprio site em 30/11/2026 e lidos em 01/12/2026. Primeira vez neste vigia.
   ![Cuidei+, preço no celular](https://agente.cassiogon.tech/prints/d0057510b7a140dff8fd80d8d2449306.jpg)
   - **E daí pro Calima:** a teleconsulta avulsa de R$ 49,90 não deve se vender como "consulta barata" (perde para R$ 19,90 com consultas ilimitadas); o argumento é "com o seu médico, que tem o seu histórico", que o Cuidei+ (médico de plantão da Lifeprix) não entrega.

2. **PL 931/2026: Senado pode votar regras de certificação e auditoria de IA na saúde.**
   - A CAS pode votar o projeto (Dra. Eudócia, AL), sem data marcada (Agência Senado, 27/11).
   - Prevê Cadastro Nacional de Sistemas de IA em Saúde Pública, certificação e auditoria periódica no SUS, avaliação de impacto ético, sanitário e de proteção de dados antes da adoção, anonimização ou pseudonimização "sempre que possível", direito do paciente de saber que houve IA no atendimento e de pedir revisão. Gestores públicos **e privados** teriam de ter política interna de uso de IA. Entraria em vigor na publicação, sem transição.

   Fonte: [Telesíntese, 27/11/2026](https://telesintese.com.br/senado-pode-votar-regras-para-certificacao-e-auditoria-de-ia-na-saude/).
   - **E daí pro Calima:** o cadastro e a certificação miram o SUS, mas a pseudonimização e a transparência ao paciente valem para todos; o Calima já troca o nome por [PACIENTE] antes da IA. Vale ter pronta uma frase de "uso de IA" para o paciente no portal e um parágrafo de política interna, caso o texto passe como está.

3. **Veja: empresas vendem IA para hospitais sem registro na Anvisa.**
   - Caso citado: o TurboMR (MPS Cloud), IA para acelerar ressonância, vendido com o número de registro de outro produto da empresa; o pedido próprio, de setembro, segue em análise.

   Fonte: [Veja, 27/11/2026](https://veja.abril.com.br/brasil/empresas-driblam-anvisa-e-vendem-ia-para-hospitais-sem-registro-da-agencia/).
   - **E daí pro Calima:** a imprensa começou a cobrar registro de software de IA em saúde. Reforça a decisão de 30/09 de tirar a "Sugestão IA" e manter o Calima como documentação, não diagnóstico; concorrentes com CID sugerido e alertas clínicos (MedWiser, CLINICAPRO) ficam mais expostos.

## Regulação

- **PL 931/2026** e **Veja/Anvisa:** nos achados 2 e 3.
- **CFM 2.454/2026:** só artigos repetindo a regra (Papope 30/11, Revista Médica, InfoMoney). Sem norma nova.
- **Cofen:** a Resolução 818 (25/11) aprova um guia de normativas da enfermagem na APS; nada sobre IA ou prontuário eletrônico. CFP, CFN, CFO e COFFITO sem novidade.
- **Meta/WhatsApp:** guias de 28/11 a 01/12 repetem a cobrança das respostas de serviço depois das 1.000 por número desde 01/10 e a proibição de assistente de IA genérico (desde 15/01/2026); bot de atendimento da própria empresa segue liberado. Nada novo da Meta.
- **ANPD e Apple:** nada na semana.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** sem mudança desde ontem (Ordexa R$ 49, Oi Clinic R$ 19,90–39,90, NurseUp R$ 39,95 por 3 meses, Desler grátis por tempo limitado).
- **Tudo-em-um:** sem mudança.
- **Teleconsulta ao paciente:** **sim, por assinatura.** Cuidei+ a R$ 19,90–23,90/mês com consultas incluídas (achado 1), ao lado do Dr. Consulta (12x R$ 9,90, já registrado). Avulsa abaixo de R$ 49,90: nada novo.
- **Secretária por profissional:** sem mudança (piso do Dr. Agenda, R$ 70).

## Comoditização

- Nada novo: nenhum ERP anunciou escriba nativo hoje, e Meta, n8n e big techs não lançaram nada em pt-BR.

## Posicionamento

- Sem mudança de recomendação. Nota para o lado do paciente: a avulsa de R$ 49,90 se defende pela continuidade com o próprio médico, não pelo preço (achado 1).

---
Checado hoje: 13 buscas (prontuário por voz, secretária no WhatsApp, rodadas, CFM, teleconsulta avulsa, outras profissões, escriba do dia, Meta/WhatsApp, Anvisa/ANPD, ERPs grandes, Cyber Monday, conselhos) e 7 páginas lidas (Cuidei+ ×2, MedSimples, PL 931, Veja, Lauduz), com 1 print.

Vistos sem novidade ou fora do foco: MedSimples (projeção de 150 mil médicos; produto financeiro e de gestão de escala hospitalar, sem escriba), Lauduz Telekit 3.0 (telessaúde pública com hardware), Unimed-BH "Novo Prontuário" (já registrado em 29/11), Conclínica e Aura (já registrados), Toolzz, BotMI e Beeia (chatbots genéricos de WhatsApp, sem preço).

Reserva: nenhuma página precisou de reserva; tudo veio pelo agente web.
