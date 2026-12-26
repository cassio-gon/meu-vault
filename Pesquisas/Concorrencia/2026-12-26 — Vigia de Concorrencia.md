---
title: Vigia de Concorrência — 2026-12-26
date: 2026-12-26
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **MedNoar, nova no vigia:** escriba médico a R$ 249/mês com até 50 notas (R$ 499 com 200; R$ 149 sem escriba), teste de 7 dias que pede cartão. A secretária no WhatsApp é por clínica: R$ 1.350/mês + R$ 2.700 de implantação.
- **Anvisa (24/12):** nova versão do Perguntas e Respostas de software como dispositivo médico, agora tratando IA, modelos de linguagem, "transparência do cálculo" e plataformas de telemedicina. É orientação, não norma nova.
- Fora isso, sem mudança relevante desde 2026-12-25 (CFM, ANPD, escribas globais, teleconsulta avulsa, outras profissões).
- Estudo do dia (Parte B): em andamento.

> Comparado com o relatório de **2026-12-25**. **Varredura completa:** não (sábado; a última foi em 21/12). Reabri só as páginas de quem saiu no noticiário.
> Calima conferido no repo (`origin/main` `70d2781`, sem commit novo desde 22/12): `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com padrão 4990.

## Achados

1. **MedNoar: escriba a R$ 249 com 50 notas por mês, e secretária no WhatsApp vendida por clínica a R$ 1.350.** Prontuário para médicos, psicólogos, fisioterapeutas e dentistas com registro no conselho. Só prontuário: Registra R$ 149 (consultas ilimitadas, 3 notas da IA para testar, receita Memed, assinatura digital), Escuta 50 R$ 249 (a IA ouve a consulta e entrega a nota no modelo do médico, até 50 por mês) e Escuta 200 R$ 499 (200 notas e orientações ao paciente pelo WhatsApp). Teste de 7 dias "no cartão". A secretária (plano Atende) custa R$ 1.350/mês por clínica, até 1.000 pacientes, mais R$ 2.700 de implantação; com o prontuário (Cuida), R$ 1.530 + R$ 2.550. A própria MedNoar publicou um comparativo com outros 9 sistemas, lido em 22/12 por ela. Fonte: [MedNoar, preços](https://mednoar.com.br/precos) e [comparativo](https://mednoar.com.br/comparativo), lidas em 26/12/2026 (só anunciado).
   - **E daí pro Calima:** o escriba com cota custa 5 vezes os R$ 49,90 ilimitados do Calima, e o teste pede cartão (o do Calima não). A secretária é produto de clínica, não de profissional: não serve de âncora direta para o add-on de R$ 99,90.

![MedNoar, preços no celular](https://agente.cassiogon.tech/prints/91c866d4c0c2b6a883895cb32e84e7d7.jpg)

2. **Anvisa atualiza o guia de software como dispositivo médico e passa a tratar IA e modelos de linguagem.** A versão 2 do "Perguntas e Respostas – Regularização de SaMD" (24/12/2026) substitui a de 2022, organiza o texto em nove etapas (do enquadramento à tecnovigilância) e inclui o enquadramento de software com IA, modelos de linguagem e RAG, o princípio da "transparência do cálculo" (a calculadora que mostra método e fonte, contra o sistema que entrega o resultado sem mostrar a lógica), software configurável e plataformas de telemedicina. É orientação, sem força de norma. Não consegui ler o PDF de 165 páginas (não baixou); li o comunicado oficial. Fonte: [Anvisa, 24/12/2026](https://www.gov.br/anvisa/pt-br/assuntos/noticias-anvisa/2026/anvisa-publica-nova-versao-de-perguntas-e-respostas-sobre-software-como-dispositivo-medico).
   - **E daí pro Calima:** vale ler as seções de IA e de calculadora antes de mexer nos escores e alertas (hoje só no navegador) e antes de qualquer conversa sobre trazer de volta apoio à decisão; o escriba que só organiza o que foi ditado segue o caso de menor risco.

## Regulação

- **Anvisa:** P&R de SaMD versão 2 (achado 2). Também em 21/12 a agência abriu processos para alterar a RDC 751/2022 (regularização de dispositivos médicos), segundo [CMT Adv](https://cmtadv.com.br/pt/informativo-regulatorio-sanitario-21-12-2026/); só abertura, sem texto.
- **CFM, ANPD, CFP, CFN, CFO, COFFITO, Cofen, App Store, Marco Legal da IA:** nada novo desde 25/12.
- **WhatsApp / Meta:** blogs falam em tabela nova da API em 1º/01/2027; não achei o comunicado da Meta e a página que trazia o detalhe deu erro. Fica para conferir na próxima rodada.

## Pressão de preço

- **Escriba ou prontuário com IA abaixo de R$ 49,90:** nada novo. MedNoar começa em R$ 249 com escriba.
- **Tudo-em-um:** nada novo desde a Plugmed (25/12).
- **Teleconsulta avulsa abaixo de R$ 49,90:** nada novo.
- **Secretária por profissional abaixo de R$ 99,90:** nada novo; MedNoar cobra R$ 1.350 por clínica.

## Comoditização

Nada novo: nenhum ERP novo com escriba nativo, nenhuma big tech com ditado clínico em pt-BR, Meta e n8n sem novidade confirmada.

## Posicionamento

Sem mudança de recomendação.

---
Checado hoje: 10 buscas (prontuário com IA, secretária no WhatsApp, CFM, escribas globais, teleconsulta avulsa, outras profissões, rodadas, ANPD/Anvisa/Meta, Voa/iClinic/Doctoralia/Feegow/Amplimed/Ninsaúde, preço da API do WhatsApp) e 7 páginas (Anvisa, Farma Atual, MedNoar preços e comparativo, Central de Consultas, The Seller com erro 500, PDF da Anvisa sem sucesso). Vistos e já registrados: Voa, iClinic, Life Up, liggia, HiDoctor, DoctorAssistant.ai, Escriba Médico, Santé, Klinity, Clinia, Cloudia, Secretária IA, Atendente.AI, blü, Secretar.AI, FluKAI, Clara, MEDX, GestãoDS, Samaris, ClickSaúde, LoopMed, Olá Doutor, Teledoc, Médico Online, Doutor Chamada, WhatsMED, OnDoctor, PSIO, nProntu, dietsystem. Central de Consultas é rede presencial (fora do foco).

Reserva: nenhuma página precisou dela (o PDF da Anvisa falhou também nas reservas internas do agente web e não foi tentado no Firecrawl). Nenhuma página tentou dar ordens.
