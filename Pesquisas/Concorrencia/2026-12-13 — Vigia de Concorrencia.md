---
title: Vigia de Concorrência — 2026-12-13
date: 2026-12-13
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Meta barra "assistente de IA de propósito geral" da API do WhatsApp Business a partir de amanhã (14/12)**; o Brasil ficou isento por ora. A Secretária IA do Calima é de atendimento do consultório (agenda e cobrança), não generalista: não é atingida, desde que não vire "assistente para tudo".
- **Blink Telemedicina (novo no vigia):** teleconsulta avulsa a R$ 48,90 e a primeira a R$ 38,90 com cupom, por vídeo ou mensagem, 24 h. Segundo pronto-atendimento abaixo dos R$ 49,90 (o outro é a LoopMed).
- **Pulso:** sistema de clínica grátis e de código aberto (GitHub, beta, só com dados de teste); não mostra escriba por voz. Sem pressão sobre o plantonista.
- Fora isso, sem mudança relevante desde 2026-12-12 (CFM, Anvisa, ANPD, conselhos, escribas no Brasil).
- **Estudo do dia:** (Parte B em andamento; esta linha é atualizada na segunda entrega.)

> Comparado com o relatório de **2026-12-12**. **Varredura completa:** não (domingo; a última completa foi em 07/12, há 6 dias). Só as páginas de quem apareceu no noticiário foram reabertas.
> Calima conferido no repo (`origin/main` `868d767`, sem commit novo desde 10/12).

## Achados

1. **Meta proíbe assistente de IA "de propósito geral" na API do WhatsApp Business a partir de 14/12, com Brasil, Europa e Turquia isentos por enquanto.** A Meta confirmou à imprensa a regra ("assistentes de IA de propósito geral não são permitidos na API do WhatsApp Business"); a primeira atingida é a Instinct, agente pessoal que sai do WhatsApp na maior parte do mundo e segue só nessas regiões. A Meta não explicou a isenção nem prometeu mantê-la, e o regulador britânico abriu investigação. Plataformas de atendimento empresa-cliente com IA especializada não entram na proibição, pelo que a Meta disse até aqui. Fonte: [Yahoo Finance / 24/7 Wall St., 11/12/2026](https://finance.yahoo.com/technology/ai/articles/meta-closing-whatsapp-outside-ai-121815040.html) e [Engadget, 10/12/2026](https://www.engadget.com/2342919/meta-is-banning-instinct-from-whatsapp-in-the-us-and-most-other-countries-founder-says/), lidas em 13/12/2026.
   - **E daí pro Calima:** a Secretária IA (e o piloto por médico) só agenda, remarca e cobra pelo consultório, o que a deixa fora da categoria proibida; vale manter o escopo fechado no prompt, sem responder "qualquer coisa", para não depender da isenção brasileira, que é temporária.

2. **Blink Telemedicina vende teleconsulta avulsa a R$ 48,90, e a primeira sai a R$ 38,90 com cupom.** Pronto-atendimento 24 h por vídeo ou mensagem, sem aplicativo, com receita ICP-Brasil, atestado e pedido de exame quando o médico indicar; o cupom BLINK38 entra sozinho no pagamento. Fonte: [Blink, página inicial](https://blinkmed.com.br/), lida em 13/12/2026 (página de venda).
   - **E daí pro Calima:** a avulsa do Calima (R$ 49,90) é a consulta com o médico que o paciente já escolheu, não plantão com médico qualquer; mas o teto do mercado para "falar com um médico agora" está em R$ 39–49, e isso pesa se o Calima um dia vender teleconsulta sem médico definido.
   ![Blink, página inicial no celular](https://agente.cassiogon.tech/prints/ee8b545697dc90b761b308924ea0b17f.jpg)

3. **Pulso: sistema de clínica grátis e de código aberto, rodando no PC ou num servidor próprio.** Lançado em 05/12 e com atualização grande em 09/12: agenda com sinal no Pix, recepção e caixa, prontuário com CID-10, corpo, coração e arcada em 3D, BPA do SUS, WhatsApp com IA (responde, faz triagem e passa à equipe), financeiro e CRM, licença MIT. O próprio README avisa que é beta e pede para não cadastrar pacientes reais; a IA usa chave do próprio usuário, e o banco não é criptografado inteiro. Escriba por voz não aparece no README. Fonte: [Pulso no GitHub](https://github.com/matheusmongarde/pulse), lido em 13/12/2026.
   - **E daí pro Calima:** não pressiona o plantonista (precisa de servidor, é de clínica e não escuta nem transcreve consulta), mas mostra que "sistema de clínica grátis" agora existe em código aberto; o argumento do Calima segue sendo o ditado com cifra no aparelho, que o Pulso não tem.

## Regulação

- **CFM:** nada novo. Matérias de 09 e 10/12 sobre a 2.454/2026 (registrar no prontuário o uso de IA, direito do paciente de saber e recusar) já estavam registradas.
- **Meta/WhatsApp:** a regra do achado 1. A integração do Muse com a RD Saúde (achar remédio na farmácia) é de consumidor, sem efeito no Calima.
- **Anvisa, ANPD, CFP, CFN, CFO, COFFITO, Cofen:** nada novo.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** nada novo (Ordexa R$ 49 e grátis até 50 pacientes com 30 ações de IA de bônus, conferido hoje; Oi Clinic, NurseUp e Desler sem mudança).
- **Tudo-em-um:** o Pulso é grátis, mas sem escriba, só com servidor próprio e em beta; não deixa os R$ 49,90 caros.
- **Teleconsulta ao paciente:** Blink a R$ 48,90 (R$ 38,90 na primeira) entra ao lado da LoopMed (R$ 39,90 na primeira, por chat); Teledoc e THM seguem a R$ 49,90.
- **Secretária por profissional:** nada novo abaixo de R$ 99,90.

## Comoditização

- **Meta:** em vez de abrir o WhatsApp, fecha para agentes de fora e deixa o Muse sozinho; não entrega de graça o que a secretária faz (o Muse não agenda em consultório).
- **ERP e big tech:** nada novo em pt-BR. A Abridge juntou ditado e assistente no computador (08/12), só nos EUA.

## Posicionamento

Sem mudança de recomendação.

---
Checado hoje: 9 buscas (prontuário com IA, secretária no WhatsApp, CFM, rodadas, escribas globais, outras profissões, teleconsulta avulsa, Anvisa/ANPD/Meta, Muse) e 5 páginas lidas (Pulso, Blink, Ordexa psicólogos, Kentro e Yahoo Finance sobre a Meta), com 1 print.

Vistos sem novidade ou fora do foco: Telepatia no Itamed e MedGemma 2 (já registrados); CLINICAPRO, Ordexa, RMED, SerX, Conclínica, Ninsaúde (artigos e páginas sem mudança de preço); Clinia, Cloudia, usesecretariaia, MEDX, Secretária Eva (secretárias para clínica, já vistas); Suridata e Skedia (fora do foco); LoopMed, THM, Teledoc, Olá Doutor, Click Saúde, DocHelp, Consulta+ (preços iguais); Vera Health (app global de apoio à decisão).

Reserva: nenhuma página precisou de reserva; tudo veio pelo agente web. Nenhuma página tentou dar ordens.
