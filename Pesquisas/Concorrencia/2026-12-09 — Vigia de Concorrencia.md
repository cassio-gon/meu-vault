---
title: Vigia de Concorrência — 2026-12-09
date: 2026-12-09
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Ordexa cortou a IA do plano grátis:** eram 30 ações de IA por mês, agora são 30 de bônus, uma vez só (tabela de 06/12). O grátis permanente deixa de ser um escriba grátis de verdade; ganhou 10 dias de acesso completo no cadastro.
- **Secretária no WhatsApp a R$ 99,90/mês como módulo:** a Gestek (sistema de clínica de estética) cobra exatamente o preço em estudo do add-on do Calima, com 300 conversas por mês e API oficial da Meta.
- **Voa conectou o prontuário também ao Claude** (07/12), pelo mesmo servidor MCP que já usava com o ChatGPT.
- Fora isso, sem mudança relevante desde 2026-12-08 (CFM, Anvisa, ANPD, Meta e escribas globais sem novidade).

> Comparado com o relatório de **2026-12-08**. **Varredura completa:** não (quarta-feira; a última completa foi em 07/12). Só as páginas de quem apareceu no noticiário foram reabertas.
> Calima conferido no repo (`origin/main` `b3e1248`, sem commit novo desde 03/12): R$ 49,90 no site, `VENDAVEIS = ['staff']`, limite do teste de 10 por dia.

## Achados

1. **Ordexa: o plano grátis passou de 30 ações de IA por mês para 30 de bônus, uma vez.** A tabela da página do plano Grátis, com "limites e preços em vigor em 06/12/2026", traz: Grátis R$ 0, sem prazo, até 50 pacientes, 1 usuário, "30 de bônus (uma vez)"; Consultório R$ 49/mês (R$ 490/ano), 100 ações por semana; Clínica R$ 69,90/mês, 200 por semana. Um ditado de até 4 minutos gasta 3 ações, então o bônus dá cerca de 10 atendimentos. Todo cadastro novo ganha 10 dias de acesso completo (30 por indicação), sem cartão. Em 18/11 este vigia registrou "30 ações de IA por mês" no Grátis. Fonte: [Ordexa, plano Grátis](https://ordexa.com.br/plano-gratis/), lida em 09/12/2026.
   - **E daí pro Calima:** o único escriba com cota grátis mensal em pt-BR para várias profissões virou teste de ~10 atendimentos, bem parecido com os 7 dias do Calima. A pressão de "escriba grátis" caiu.
   ![Ordexa, plano Grátis no celular](https://agente.cassiogon.tech/prints/fd479607fa90c933587c2861cd61beee.jpg)

2. **Gestek vende a secretária de IA no WhatsApp a R$ 99,90/mês como módulo.** A Gestek é sistema para clínicas de estética (R$ 119,90/mês, ou R$ 89,90 no anual, com 1 profissional). A "Secretária Inteligente" é somada ao plano: R$ 99,90/mês com 300 conversas (conversa, não mensagem), pacotes extras que não expiram, teste de 7 dias com até 100 conversas, API oficial da Meta. Ela só agenda e remarca: não cancela, não negocia, não fala de pagamento nem de saúde, e confirma com botões antes de reservar. Fonte: [Gestek, Secretária IA](https://www.gestek.com.br/recursos/secretaria-ia) e [preços](https://www.gestek.com.br/precos), lidas em 09/12/2026. Primeira vez neste vigia.
   - **E daí pro Calima:** os R$ 99,90 em estudo para a "Secretária por médico" batem com o preço de mercado de um módulo, e a franquia por conversa (com aviso aos 80%) é um modelo de cobrança que limita o custo da Meta e do Haiku.

3. **Voa leva o prontuário também para o Claude.** Desde 07/12 o médico conecta a conta da Voa ao Claude pelo mesmo servidor MCP (`api.voa.health/mcp`, login e consentimento na Voa) e pede comparação de consultas e rascunho de relatório; o documento só é salvo depois da revisão e não é assinado nem enviado. A própria Voa avisa que o conteúdo selecionado vai ao Claude e que revogar o acesso não apaga o que já foi enviado. Fonte: [Voa, blog "Voa no Claude"](https://voa.health/blog/voa-no-claude), lida em 09/12/2026. O conector com o ChatGPT foi registrado em 03/12.
   - **E daí pro Calima:** a Voa aposta em abrir o prontuário aos assistentes gerais; o Calima segue o caminho oposto (nome cifrado no aparelho), e isso continua sendo argumento de venda.

4. **RXSync: nova secretária de IA no WhatsApp para clínicas, a partir de R$ 299/mês.** 7 dias grátis sem cartão, contados de quando entra no ar; agenda, lembrete, urgência para a equipe, link de pagamento; no plano Gestão, lista de espera, avaliação no Google e retornos. Conecta o WhatsApp da clínica lendo um QR Code. Fonte: [RXSync](https://rxsync.com.br/), lida em 09/12/2026. Primeira vez neste vigia.
   - **E daí pro Calima:** é preço de clínica, três vezes o add-on em estudo; não muda o piso por profissional (Luna da Villo, R$ 69,90).

## Regulação

- **CFM:** nada novo; só guias e artigos sobre a 2.454/2026.
- **Anvisa, ANPD, CFP, CFN, CFO, COFFITO, Cofen:** nada novo. Um artigo sobre processo da ANPD por vazamento de 500 mil prontuários não traz data nem nome verificáveis; não entrou como achado.
- **Meta/WhatsApp:** nada novo (guias repetem a tabela em reais, a cobrança das mensagens de serviço desde 01/10 e a exclusão de assistentes de IA de uso geral desde 15/01).

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** diminuiu. O grátis do Ordexa virou bônus único (achado 1); o pago segue R$ 49. Oi Clinic (R$ 19,90–39,90) e ZenClinic anual (R$ 47,92) sem mudança.
- **Teleconsulta ao paciente:** sem mudança.
- **Secretária por profissional:** Gestek a R$ 99,90 como módulo (achado 2); piso segue Luna da Villo, R$ 69,90.

## Comoditização

- **Big tech:** a Voa agora também no Claude (achado 3). É conector de terceiro, não ditado clínico da Anthropic.
- **ERP com escriba nativo, Meta, n8n:** nada novo.

## Posicionamento

Sem mudança de recomendação. O achado 2 reforça o item (b) de 07/12: R$ 99,90 para a secretária por médico é o preço que o mercado já pratica para um módulo; vale definir uma franquia de conversas para segurar o custo.

---
Checado hoje: 11 buscas (prontuário com IA, secretária no WhatsApp, rodadas, CFM, escribas globais, teleconsulta avulsa, outras profissões, Meta/WhatsApp, Anvisa/ANPD, novidades dos ERPs, nomes da fila) e 5 páginas lidas (Ordexa plano Grátis, Voa no Claude, RXSync, Gestek Secretária e preços), com 1 print.

Vistos sem novidade ou fora do foco: Voa (números do Charcot, registrados em 08/12), Heidi (rodada de US$ 340 mi é de setembro), Suridata e Rivio (operadora e hospital), Skedia, FluKAI, Clinia, Klinity, DoctorAssistant, Pronova, HiDoctor LIVE, Santé, CLINICAPRO, WhatsMED, Teli, Ouro Verde, LoopMed, Consultar Médico (já registrados); Live Doctor (assinatura do paciente a R$ 69,90/mês, acima do Calima); Ergo IA e Wordchats (atendimento genérico, sem preço lido).

Reserva: nenhuma página precisou de reserva; tudo veio pelo agente web. Nenhuma página tentou dar ordens.
