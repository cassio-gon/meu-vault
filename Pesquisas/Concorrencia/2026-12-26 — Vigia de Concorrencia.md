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
- **Estudo do dia: MedNoar** (parcial, com a demonstração pública do app). Melhor sugestão nova: S-036, receita e pedido de exames tirados do ditado em rascunho, nota 7. A S-020 (mostrar o trecho de origem de cada campo) subiu para 8.

> Comparado com o relatório de **2026-12-25**. **Varredura completa:** não (sábado; a última foi em 21/12). Reabri só as páginas de quem saiu no noticiário.
> Calima conferido no repo (`origin/main` `70d2781`, sem commit novo desde 22/12): `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com padrão 4990.

## Achados

1. **MedNoar: escriba a R$ 249 com 50 notas por mês, e secretária no WhatsApp vendida por clínica a R$ 1.350.** Prontuário para médicos, psicólogos, fisioterapeutas e dentistas com registro no conselho. Só prontuário: Registra R$ 149 (consultas ilimitadas, 3 notas da IA para testar, receita Memed, assinatura digital), Escuta 50 R$ 249 (a IA ouve a consulta e entrega a nota no modelo do médico, até 50 por mês) e Escuta 200 R$ 499 (200 notas e orientações ao paciente pelo WhatsApp). Teste de 7 dias "no cartão". A secretária (plano Atende) custa R$ 1.350/mês por clínica, até 1.000 pacientes, mais R$ 2.700 de implantação; com o prontuário (Cuida), R$ 1.530 + R$ 2.550. A própria MedNoar publicou um comparativo com outros 9 sistemas, lido em 22/12 por ela. Fonte: [MedNoar, preços](https://mednoar.com.br/precos) e [comparativo](https://mednoar.com.br/comparativo), lidas em 26/12/2026 (só anunciado).
   - **E daí pro Calima:** o escriba com cota custa 5 vezes os R$ 49,90 ilimitados do Calima, e o teste pede cartão (o do Calima não). A secretária é produto de clínica, não de profissional: não serve de âncora direta para o add-on de R$ 99,90.

![MedNoar, preços no celular](https://agente.cassiogon.tech/prints/91c866d4c0c2b6a883895cb32e84e7d7.jpg)

2. **Anvisa atualiza o guia de software como dispositivo médico e passa a tratar IA e modelos de linguagem.** A versão 2 do "Perguntas e Respostas – Regularização de SaMD" (24/12/2026) substitui a de 2022, organiza o texto em nove etapas (do enquadramento à tecnovigilância) e inclui o enquadramento de software com IA, modelos de linguagem e RAG, o princípio da "transparência do cálculo" (a calculadora que mostra método e fonte, contra o sistema que entrega o resultado sem mostrar a lógica), software configurável e plataformas de telemedicina. É orientação, sem força de norma. Não consegui ler o PDF de 165 páginas (não baixou); li o comunicado oficial. Fonte: [Anvisa, 24/12/2026](https://www.gov.br/anvisa/pt-br/assuntos/noticias-anvisa/2026/anvisa-publica-nova-versao-de-perguntas-e-respostas-sobre-software-como-dispositivo-medico).
   - **E daí pro Calima:** vale ler as seções de IA e de calculadora antes de mexer nos escores e alertas (hoje só no navegador) e antes de qualquer conversa sobre trazer de volta apoio à decisão; o escriba que só organiza o que foi ditado segue o caso de menor risco.

3. **Sugestão S-020 (nota 8): mostrar, na revisão, de que trecho do ditado saiu cada campo.** Ao lado de cada campo preenchido pela IA, um ícone abre a frase do ditado (ou da transcrição da teleconsulta) de onde a informação veio; se o código não acha o trecho literal, o campo ganha "sem trecho — conferir". Nada é preenchido a mais. Hoje a MedNoar faz isso em tela: cada item que a IA põe na nota tem "Por quê?" com a frase falada e os botões Desfazer e Ok ([demonstração pública da MedNoar](https://app.mednoar.com.br/prontuario-medico/exemplo?especialidade=clinica-geral), vista em tela em 26/12/2026); a OneTik Med já fazia o mesmo com um ícone de aspas. O Calima mostra a transcrição editável antes de gerar, mas a revisão não liga campo e trecho (`public/js/prontuario-leitura-ui.js`). Nota 8 (3+2+3), antes 7; esforço Médio, sem depender da Apple.
   - **E daí pro Calima:** é a forma mais direta de provar na tela a regra "a IA não inventa", que é o argumento central do produto.

![MedNoar, nota pronta com o Por quê de cada item](https://agente.cassiogon.tech/prints/5bc9d3dac6eb1a507d5b2c46d60c43d3.jpg)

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

## Implementações sugeridas

Concorrente estudado: **MedNoar** ([mednoar.com.br](https://mednoar.com.br/)), cobertura **parcial**. Li preços, prontuário com IA, secretária IA, conta grátis, segurança, empresa e comparativo, e abri a demonstração pública do prontuário (paciente inventado, sem cadastro) no computador e no celular. Não li termos, central de ajuda nem lojas. Ficha em `Pesquisas/Concorrencia/fichas/mednoar.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-036 | Receita e pedido de exames tirados do ditado, em rascunho, com a frase de origem; um toque abre a tela de receita ou exames já preenchida para conferir e emitir | função | [MedNoar, demonstração](https://app.mednoar.com.br/prontuario-medico/exemplo?especialidade=clinica-geral) (vista em tela); [Consultório Fácil, ajuda](https://consultoriofacil.com.br/ajuda/lina) (documentada) | não tem: a IA só devolve campos clínicos (`server/lib/prontuario-prompt.js`); receita e exames abrem sem itens (`public/js/receita-ui.js`, `public/js/exames-ui.js`) | 7 (3+2+2) | Médio a Grande; receita já no iOS, exames seguem a trava |
| S-037 | Atendimento de exemplo aberto no site, pré-gravado, sem IA nem cadastro | design | [MedNoar, demonstração](https://app.mednoar.com.br/prontuario-medico/exemplo?especialidade=clinica-geral) (vista em tela) | não tem: só o vídeo do topo (`site/index.html`) | 5 (2+1+2) | Médio; não depende da Apple |
| S-020 | Trecho de origem de cada campo na revisão | design | + [MedNoar, demonstração](https://app.mednoar.com.br/prontuario-medico/exemplo?especialidade=clinica-geral) (vista em tela) | tem em parte (`public/js/prontuario-leitura-ui.js`) | 8 (3+2+3), antes 7 | Médio |
| S-018 | Orientações ao paciente tiradas da Conduta | função | + MedNoar (vista em tela: "Resumo do paciente", "Entregar resumo") | tem em parte (`public/js/resumo-consulta.js`) | 7 (2+3+2), antes 6 | Médio |
| S-008 | Retorno tirado do ditado | função | + MedNoar (vista em tela: "Próxima consulta em 3 meses", com o Por quê) | tem em parte (`public/js/paciente-retorno.js`) | 6 (2+2+2), antes 5 | Pequeno a Médio |
| S-035 | Queixa e conduta dos atendimentos anteriores na ficha | design | + MedNoar (vista em tela: bloco "Antes da consulta" com a última conduta) | tem em parte (lista só com data, hora e unidade) | 6 (2+1+3), antes 5 | Médio |

A MedNoar também entrou como evidência, sem mudar a nota, em S-004 (escuta presencial), S-011 (anexar exame), S-016 (escalas, sem ver quais) e S-032 (importação, só anunciada). Ficaram fora: nota que aprende o formato livre do médico (contraria o texto montado por código, invariante 1), ler ficha de papel com IA (mandaria nome à IA, invariante 2), envio por WhatsApp e lembretes da secretária (avisos só por e-mail), modelos por especialidade (já nas pendências), registro de acesso da equipe (o Calima é de um profissional) e a "assistente pessoal" do médico no WhatsApp, que fica como referência para o piloto da Secretária por médico.

**Design:** o melhor da MedNoar é a revisão item por item: o que a IA tirou da fala aparece em cartões com "Por quê?" (a frase dita) e Desfazer/Ok, e receita e exames ficam "Só na nota" até o médico emitir. O pior é a densidade: 13 botões na coluna da consulta e nomes internos ("Avie Notes", "Raciocínio da IA"), mais perto de ERP que do Calima. Visto em tela real na demonstração; estados vazios, erros e assinatura são simulados ([print no celular](https://agente.cassiogon.tech/prints/ec6d51d9e7431a1681c154a4962456cc.jpg)).

**Vale criar conta?** Não: o teste pede cartão e registro no conselho, e a demonstração pública já mostra escuta, nota e revisão.
