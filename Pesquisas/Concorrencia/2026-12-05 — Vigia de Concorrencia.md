---
title: Vigia de Concorrência — 2026-12-05
date: 2026-12-05
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **CliniqMais (novo no vigia):** prontuário para médico com plano grátis sem cartão, mas a IA por voz só no plano de R$ 89/mês (20 h de transcrição) e a teleconsulta só no de R$ 239/mês por médico. O Calima dá as duas coisas por R$ 49,90.
- **ClinistIA (novo):** secretária de IA no WhatsApp com prontuário simples, de R$ 149,90 a R$ 1.399,90/mês. O piso de mercado para o add-on segue no Dr. Agenda (R$ 70).
- **Meta Muse chegou ao Brasil (03/12):** agente pessoal grátis, também no WhatsApp. É para o consumidor, não para a clínica. Corrige o relatório de 02/12, que dizia "sem data para o Brasil".
- Fora isso, sem mudança relevante desde 2026-12-04 em preço, regulação ou escribas brasileiros.
- Estudo do dia (Parte B): em andamento; atualizado mais abaixo.

> Comparado com o relatório de **2026-12-04**. **Varredura completa:** não (sábado; a última foi 30/11). Nenhum alvo da lista apareceu no noticiário com mudança, então nenhuma página de preço da lista foi reaberta.
> Calima conferido no repo (`origin/main` `b3e1248`, sem commit novo desde ontem): R$ 49,90 no site, `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com default 4990.

## Achados

1. **CliniqMais: prontuário com IA por voz a R$ 89/mês, teleconsulta só a R$ 239/mês, e plano grátis sem IA.** Software brasileiro "concebido por um médico psiquiatra", com 26 perfis (18 especialidades médicas, psicologia, enfermagem, fisioterapia, nutrição e outras). Plano Inicial: R$ 0, sem cartão e sem prazo, com pacientes e receitas sem limite, 20 evoluções, agenda, portal do paciente com pré-consulta, Memed e assinatura ICP-Brasil (BirdID ou VIDaaS). Profissional: R$ 89/mês, com IA de documentação, 20 h de transcrição por mês, resumo de evoluções e financeiro. Elite: R$ 239/mês por médico, com telemedicina (2.000 min) e 50 h de transcrição. Conta nova ganha 14 dias do Profissional sem cartão (3 h de transcrição). Hora extra: 10 h de transcrição por R$ 49. Fonte: [CliniqMais, planos](https://cliniqmais.com/planos) e [prontuário eletrônico](https://cliniqmais.com/prontuario-eletronico), lidos em 05/12/2026. Primeira vez neste vigia.
   - **E daí pro Calima:** é o concorrente mais parecido achado nesta semana (médico, voz, teleconsulta, portal, ICP-Brasil), e voz mais teleconsulta lá custa R$ 239 contra os R$ 49,90 do Calima. Mas o "grátis sem cartão e sem prazo" pesa contra os 7 dias do Calima na hora da decisão.
   ![CliniqMais, planos no celular](https://agente.cassiogon.tech/prints/b7e19c52b7c28f1afdddc90b4ed84474.jpg)

2. **ClinistIA: secretária de IA no WhatsApp com prontuário, a partir de R$ 149,90/mês.** Atende, agenda e confirma pela API oficial da Meta, entende áudio e imagem e passa a conversa para uma pessoa. Também cobra orçamento e reativa paciente sumido (só do Pro, R$ 299,90, para cima). Mensagens ilimitadas; os modelos de lembrete são cobrados pela Meta direto ao cliente ("R$ 10 a R$ 30/mês" num consultório solo). Essencial: R$ 149,90 (300 respostas da IA por mês). Pro Duo: R$ 449,90. Clínica: R$ 799,90 (até 5 profissionais). Tem prontuário com modelos por especialidade e anexo do exame vindo pelo WhatsApp, mas diz que não tem certificação SBIS/CFM nem prescrição ICP-Brasil. Teste de 7 dias. Fonte: [ClinistIA, planos](https://clinistia.com.br/planos), lido em 05/12/2026. Primeira vez neste vigia.
   - **E daí pro Calima:** mais uma referência acima dos R$ 99,90 do add-on, e com teto de respostas. Mantém a recomendação de 30/11 (R$ 89,90 com respostas sem teto apertado).
   ![ClinistIA, planos no celular](https://agente.cassiogon.tech/prints/932ab89a4ba8512a8e720dcfc6ceacec.jpg)

3. **Meta lança no Brasil o Muse, agente pessoal de IA grátis, inclusive no WhatsApp.** Desde 03/12, o agente executa tarefas para o usuário (comparar preços, comprar ingressos, preencher formulários, mandar e-mail), com mais de 20 conectores de parceiros (compras, viagens, beleza, carros, entretenimento). Ações sensíveis pedem aprovação. A maior parte é grátis, com planos pagos sem preço divulgado. Não há conector de saúde nem de agenda médica na lista citada. Fonte: [Forbes Brasil, 03/12/2026](https://forbes.com.br/forbes-tech/2026/12/meta-lanca-no-brasil-o-muse-agente-de-ia-que-executa-tarefas-pelo-usuario/), lido em 05/12/2026. **Correção:** o relatório de 02/12 dizia que o Muse estava só no Reino Unido, sem data para o Brasil.
   - **E daí pro Calima:** ainda não substitui a secretária (não marca no sistema do médico), mas o paciente vai se acostumar a "pedir ao agente". Vale vigiar se a Meta abre conector para agenda de saúde.

## Regulação

- **CFM:** nada novo sobre IA. A apresentação na Confemel (03/12) só repetiu a prescrição eletrônica e a RDC 1.000/2025 da Anvisa, já conhecidas.
- **CFM 2.454/2026, Anvisa, ANPD, Apple, CFP, CFN, CFO, COFFITO, Cofen:** só artigos de opinião repetindo as normas; nada novo.
- **Meta/WhatsApp:** só guias repetindo a cobrança por mensagem desde outubro (respostas grátis até 1.000 por mês). Nada novo.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** sem mudança (Ordexa R$ 49, Oi Clinic R$ 19,90–39,90, Desler grátis por tempo limitado, Aionis R$ 49,90). O plano grátis do CliniqMais **não tem IA**: só 14 dias de teste e uma reativação de 14 dias; IA a partir de R$ 89.
- **Tudo-em-um:** o CliniqMais confirma o padrão de cobrar teleconsulta à parte (R$ 239 por médico). Os R$ 49,90 do Calima com voz e teleconsulta seguem baratos.
- **Teleconsulta ao paciente:** sem mudança de patamar (LoopMed R$ 39,90 na 1ª consulta por chat, Teledoc e THM R$ 49,90, ClickSaúde a partir de R$ 49).
- **Secretária por profissional:** sem mudança no piso (Dr. Agenda R$ 70). A ClinistIA entra a R$ 149,90.

## Comoditização

- O Muse (achado 3) põe um agente da Meta grátis no WhatsApp do paciente, mas sem conector de saúde. Nenhum ERP anunciou escriba nativo novo hoje (o CliniqMais já nasceu com IA paga). Nenhuma big tech lançou ditado clínico em pt-BR.

## Posicionamento

- Sem mudança de recomendação. Nota para (a): o "grátis para sempre com limite" (CliniqMais com 20 evoluções; Oi Clinic com 5 pacientes) está virando o padrão de entrada. Os 7 dias sem cartão continuam defensáveis, porque o grátis deles não inclui a IA.

---
Checado hoje: 8 buscas (prontuário com IA por voz, secretária no WhatsApp, rodadas, CFM/Anvisa, escribas globais, teleconsulta avulsa, outras profissões, Meta/WhatsApp) e 5 páginas lidas (Forbes, CliniqMais ×2, ClinistIA, mapa do CliniqMais), com 2 prints.

Vistos sem novidade ou fora do foco: Voa Health/Charcot (reportagem de expansão, sem função nova além do MCP de 03/12), MedGemma 2 (já registrado), Google Cloud Gemini para saúde (só nos EUA), Skedia (1ª rodada, fora do foco), Roger Healthcare (EUA, atendimento domiciliar), Rivio, iazzo (post de blog), Health Voice, Versatilis, Villo, RMED, HumanTrack e ClinicSuite (sistemas, sem novidade datada), Densya e Oi Clin (secretária odontológica, a confirmar depois), Secretar.AI, Certu, Klinity.

Reserva: nenhuma página precisou de reserva; tudo veio pelo agente web.
