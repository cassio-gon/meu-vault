---
title: Vigia de Concorrência — 2026-12-10
date: 2026-12-10
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **OneTik Med (novo no vigia):** secretária de IA no WhatsApp + gravação da consulta que sugere o prontuário campo a campo, implantação feita pela equipe deles, a partir de R$ 399,99/mês com até 5 profissionais (R$ 299,99 no anual), 30 dias grátis. Já oferece "uma secretária para cada profissional", no WhatsApp de cada um.
- Para o médico sozinho, a OneTik custa 8 vezes o Calima e 4 vezes o add-on em estudo; não pressiona o preço, mas mostra o mesmo desenho do add-on já à venda dentro de um pacote.
- Fora isso, sem mudança relevante desde 2026-12-09 (CFM, Anvisa, ANPD, Meta e escribas globais sem novidade que mexa no Calima).
- **Estudo do dia: OneTik Med** (cobertura parcial, tutoriais com telas). Sem sugestão de nota 8 ou mais; a melhor nova é a S-020 (nota 7): mostrar na revisão o trecho do ditado de onde saiu cada campo. A S-019 (selo "transcrição ligada") subiu para 7.

> Comparado com o relatório de **2026-12-09**. **Varredura completa:** não (quinta-feira; a última completa foi em 07/12). Só as páginas de quem apareceu no noticiário foram reabertas.
> Calima conferido no repo (`origin/main` `b3e1248`, sem commit novo desde 03/12): R$ 49,90 no site, `VENDAVEIS = ['staff']`.

## Achados

1. **OneTik Med: secretária de IA no WhatsApp e prontuário pela gravação da consulta, a partir de R$ 399,99/mês.** Sistema para consultório lançado em vídeo há 5 dias, narrado por um médico parceiro. O plano único sai a R$ 399,99/mês (R$ 299,99 no anual, 25% menos), com até 5 profissionais, créditos de IA inclusos (recarga pelo painel), 30 dias grátis e sem fidelidade; a equipe deles faz a implantação e a migração (iClinic, Feegow, Doctoralia, Amplimed, PsicoManager e outros). A secretária responde, agenda, lembra e cobra por Pix ou cartão (Mercado Pago); dá para ter uma secretária da clínica ou uma por profissional, cada uma no WhatsApp do próprio profissional. Na consulta, o médico aperta Gravar (no online, a secretária entra no Google Meet), e cada campo do prontuário recebe uma sugestão para aceitar ou ignorar. Receita pela Memed. Conecta ao Claude, ChatGPT, Grok e Muse por MCP. Fonte: [OneTik Med](https://onetikmed.com/) e [página para médicos](https://onetikmed.com/medicos), lidas em 10/12/2026. Primeira vez neste vigia.
   - **E daí pro Calima:** o desenho do add-on "Secretária por médico" (uma secretária no WhatsApp de cada profissional) já existe à venda, mas só dentro de pacote de clínica: para o médico sozinho são R$ 399,99, contra R$ 49,90 + R$ 99,90 no Calima.
   ![OneTik Med, página inicial no celular](https://agente.cassiogon.tech/prints/cb9cdfaf8ebd7e7b5c32b14a6e09d749.jpg)

## Regulação

- **CFM:** nada novo; só guias e artigos sobre a 2.454/2026 (inclusive o registro do uso de IA de apoio à decisão no prontuário, já conhecido).
- **Anvisa, ANPD, CFP, CFN, CFO, COFFITO, Cofen:** nada novo.
- **Meta/WhatsApp:** nada novo (guias repetem a tabela em reais e a cobrança das mensagens de serviço desde 01/10).

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** sem mudança desde 09/12.
- **Tudo-em-um:** a OneTik Med (R$ 399,99, até 5 profissionais) fica bem acima; não torna os R$ 49,90 caros.
- **Teleconsulta ao paciente:** sem mudança (Teledoc e THM a R$ 49,90, Consultar Médico a R$ 39,90, já registrados).
- **Secretária por profissional:** nada abaixo de R$ 99,90 novo. Na OneTik, a secretária por profissional sai a ~R$ 80 por cabeça só com 5 profissionais no plano; sozinho, R$ 399,99.

## Comoditização

- **ERP com escriba nativo:** a OneTik Med entra com escriba embutido no plano (achado 1).
- **Big tech, Meta, n8n:** nada novo para o Brasil. Lá fora, Doximity pôs autorização prévia dentro do escriba e a Suki anunciou um "sistema operacional" de agentes; sem pt-BR.

## Posicionamento

Sem mudança de recomendação.

---
Checado hoje: 11 buscas (prontuário com IA, secretária no WhatsApp, rodadas, CFM, escribas globais, teleconsulta avulsa, outras profissões, Meta/WhatsApp, Anvisa/ANPD, Suki, OneTik) e 2 páginas da OneTik lidas, com 1 print.

Vistos sem novidade ou fora do foco: Suridata (registrada em 09/12), Rivio, Klinity, Santé, HiDoctor LIVE, DoctorAssistant, CLINICAPRO, Clinia, Oi Clinic, SmartDoctor, Consultório Fácil, Gestek (já registrados); Teledoc, THM Saúde, Consultar Médico, WhatsMED (preços iguais aos já registrados); Heidi (rodada de setembro); Doximity e Suki (EUA, sem pt-BR).

Reserva: nenhuma página precisou de reserva; tudo veio pelo agente web. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **OneTik Med** ([onetikmed.com](https://onetikmed.com/)), cobertura **parcial** (página inicial e de médicos, termos e privacidade inteiros, 5 tutoriais do blog com telas reais, Google Play do app genérico; painel não visto ao vivo, app não achado na App Store). Ficha em `Pesquisas/Concorrencia/fichas/onetik-med.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-020 (nova) | Trecho de origem na revisão: um ícone ao lado de cada campo abre o trecho do ditado de onde ele saiu; sem trecho literal, etiqueta "sem trecho — conferir" | design | [OneTik Med, blog: gravação](https://onetikmed.com/blog/gravacao-da-consulta-prontuario-com-ia) (documentada: aspas abrem o "Trecho da gravação") | tem em parte: transcrição visível antes de gerar (`public/js/app.js`); a revisão não liga campo a trecho (`public/js/prontuario-leitura-ui.js`) | 7 (3+1+3) | Médio; não depende da Apple |
| S-019 (subiu) | Selo "transcrição ligada" na sala do paciente durante a teleconsulta do médico | design | [Divam, termos 19.4 (e)](https://divam.com.br/termos); [OneTik Med, privacidade, seção 6](https://onetikmed.com/privacidade) (as duas documentadas) | tem em parte: termo antes da sala (`public/js/portal/portal-sala.js`); nada na tela durante a chamada | 7 (2+2+3), era 6 | Pequeno; não depende da Apple |
| S-021 (travada) | Conector MCP para Claude, ChatGPT, Grok e Muse lerem e mexerem no prontuário e na agenda | função | [Voa no Claude](https://voa.health/blog/voa-no-claude); [OneTik Med, conectar a sua IA](https://onetikmed.com/blog/conectar-onetik-med-a-sua-ia) (as duas documentadas) | não tem (nada de MCP ou conector em `public/`, `server/`, `site/`) | 2 (bruta 2+2+0): contraria o invariante 2 do `CLAUDE.md` do calima (nome nunca sai em claro, servidor nunca vê a DEK) | — |

Evidência nova sem mudar a nota: S-004 (gravação presencial com aceite registrado, nota 9), S-010 (áudio guardado sem rede, nota 7), S-001 (anamnese por link, só anunciada) e S-003 (comparativo de exames lido por IA, segue travada).

Ficaram só na ficha: avaliação física ditada (nutrição ainda sem conta no Calima); anotações do que o paciente contou levadas à secretária (esbarra no invariante 2); follow-up e lembretes por WhatsApp (avisos do Calima ao paciente só por e-mail, sem modelo pago da Meta); marketing, anúncios e Galeria (fora do escopo do PRODUCT.md); implantação e migração pela equipe (serviço, não função).

**Design:** os tutoriais mostram telas limpas e diretas, com a fonte de cada sugestão da IA a um toque (aspas no prontuário, trecho do laudo no comparativo de exames, [print](https://agente.cassiogon.tech/prints/361a12ce48c3929898fc2a0fdc731e4e.jpg)) e "nada entra sem você aceitar" repetido em toda tela. O ponto fraco é o tamanho: agenda, faturamento, comissões, PDV, anúncios e Galeria no mesmo painel puxam para cara de ERP. O app das lojas é o genérico da OneTik, com capturas de divulgação; não deu para ver o painel ao vivo.

**Vale criar conta?** Não: os tutoriais e os termos já mostram as funções centrais; o teste é liberado numa conversa de WhatsApp com a equipe, e os termos proíbem copiar ou fazer engenharia reversa da plataforma (seção 9).
