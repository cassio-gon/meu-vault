---
title: Vigia de Concorrência — 2026-12-17
date: 2026-12-17
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Nutrição: o CFN proíbe gravar a teleconsulta que tenha dado de saúde** (Res. CFN 760/2023, art. 9º, VII). Quando o Calima abrir conta para nutricionista, a sala de vídeo dela deve seguir o modelo da psicologia, sem transcrição, até o CRN dizer se transcrever conta como gravar.
- **Parecer do CRM-AP (29/09/2026):** a IA pode organizar a anamnese se o prontuário mostrar o que a IA organizou e o paciente for avisado. A telemedicina pode ser assíncrona ou por texto, a critério do médico. Não muda nada: os itens D1 a D4 continuam em espera.
- **Transcrição de voz que roda inteira no navegador do iPhone, sem servidor** (demonstração Earshot, 08/12). Ainda é só em inglês e só demonstração, mas mostra um caminho para o áudio não sair do aparelho.
- Fora isso, nenhum preço mudou (não houve varredura completa).
- Parte B em andamento.

> Comparado com o relatório de **2026-12-16**. **Varredura completa:** não (quinta-feira; a última foi em 14/12).
> Calima conferido no repo (`origin/main` `d001e76`, igual a ontem): `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com default 4990, teste com 10 por dia.

## Achados

1. **Nutrição: o CFN proíbe gravar a teleconsulta que tenha dado de saúde.** A Resolução CFN 760/2023 (telenutrição), art. 9º, VII, manda o nutricionista avisar ao paciente que a teleconsulta com dados pessoais sensíveis "não poderá ser gravada nem compartilhada em forma de áudios, imagens, vídeos e capturas de tela, por ambas as partes". Gravar só vale sem dado sensível e com acordo formal (inciso VIII). A teleconsulta tem de ser síncrona ou híbrida, e atender só por mensagem não vale. Além disso, o novo Código de Ética do nutricionista (Res. CFN 856/2026) entra em vigor em 23/01/2027 (Res. CFN 858/2026) e trata a IA só como apoio. Fontes: [Res. CFN 760/2023, DOU de 24/10/2023](https://ses.sp.bvs.br/wp-content/uploads/2023/10/U_RS-CFN-760_221023.pdf) e [resumo da DietSystem, conferido por eles em 14/12/2026](https://www.dietsystem.com.br/blog/atendimento-online-nutricionista-regras-cfn/), lidos em 17/12/2026.
   - **E daí pro Calima:** a nutrição está na lista das próximas profissões do site. Quando ela entrar, a sala de vídeo da nutricionista deve sair sem transcrição, como a da psicóloga (`ehPsi`), até o CRN dizer se transcrever em trechos, sem guardar o áudio, conta como gravar. O ditado da própria nutricionista depois da consulta não esbarra nessa regra.

2. **CRM-AP: a IA pode organizar a anamnese, desde que o prontuário mostre o que veio dela.** O Parecer CRM-AP nº 1/2026 (29/09/2026, publicado no sistema do CFM) diz que a IA que coleta e organiza a anamnese cabe na Res. CFM 2.454/2026 se três coisas acontecerem: o prontuário registra com clareza o que foi obtido ou organizado por IA, o paciente é avisado e o médico revisa tudo antes de decidir. O mesmo parecer diz que a Res. CFM 2.314/2022 permite telemedicina assíncrona e que voz ou texto em tempo real podem substituir o vídeo, a critério do médico. Fonte: [Parecer CRM-AP 1/2026](https://sistemas.cfm.org.br/normas/arquivos/pareceres/AP/2026/1_2026.pdf), lido em 17/12/2026. É um parecer regional, não uma norma do CFM.
   - **E daí pro Calima:** a revisão obrigatória já existe (invariante 3). Marcar no prontuário o que a IA organizou e avisar o paciente são temas dos itens D1 a D4 da CFM 2.454, em espera por ordem do Cássio: fica só como dado para quando ele retomar. A parte sobre texto em tempo real reforça a S-017 (bate-papo na sala), sem mudar a nota dela.

3. **Transcrição de voz feita inteira no navegador do iPhone, sem mandar o áudio a servidor nenhum.** Em 08/12, o programador Simon Willison testou o Earshot no Safari do iPhone, com transcrição em tempo real. O Earshot usa o modelo Transcribe 2 Nano, da Cohere, comprimido de 933 MB para cerca de 290 MB (ONNX, 4 bits). Ainda é uma demonstração para programadores, e a fonte não confirma a qualidade em português. Fonte: [AI Brasil, há 4 dias](https://aibrasil.ai/saude/modelo-de-transcricao-por-voz-roda-offline-no-navegador-e-pode-ditar-a-evolucao), lido em 17/12/2026.
   - **E daí pro Calima:** hoje o áudio vai ao Groq como foi falado. Um transcritor no aparelho fecharia essa porta, mas é cedo para usar: são 290 MB para baixar e o português não foi testado. Vale reavaliar quando houver um modelo pequeno testado em pt-BR. Nenhum concorrente brasileiro anuncia isso.

## Regulação

- **CFN:** achado 1. **CRM-AP:** achado 2.
- **CFM:** só guias sobre a 2.454/2026, nada oficial novo.
- **Anvisa, ANPD, CFP, CFO, COFFITO, Cofen, App Store e Meta/WhatsApp:** nada novo desde 16/12. A ANPD falou de ECA Digital e de aferição de idade, que não tocam o Calima.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** nenhum novo hoje.
- **Tudo-em-um, teleconsulta avulsa e secretária por profissional:** sem mudança. A Linkadoc segue com teleconsulta avulsa a R$ 39,90 (registrada em 20/11).

## Comoditização

- **ERP com escriba nativo:** sem caso novo.
- **Big tech:** nada em pt-BR. A transcrição no aparelho (achado 3) usa um modelo aberto da Cohere, por enquanto em inglês.

## Posicionamento

Sem mudança de recomendação. O achado 1 só detalha o item (c): na nutrição, a teleconsulta não deve ter transcrição, mas o ditado depois da consulta continua livre.

---
Checado hoje: 11 buscas (prontuário com IA, secretária no WhatsApp, rodadas, CFM, escribas globais, novidades de Voa, iClinic, Doctoralia, Feegow e Amplimed, outras profissões, preço da API do WhatsApp, teleconsulta avulsa e ANPD/Anvisa/App Store) e 5 páginas lidas (Parecer CRM-AP, Res. CFN 760, DietSystem, AI Brasil e Genius Clinic).

Vistos sem novidade ou já registrados: Voa (1 milhão de consultas), Suridata, Cloudia, Clinia, Syntia, The SecretárIA, Secretária IA, Klinity, HiDoctor, ClinicSuite, Simple Clinic, Medicina em Foco, Carecode, WhatsMED e Meta Business Agent. Fora do escopo: IA que revisa prescrição nos hospitais universitários (é hospitalar) e a Alice (operadora). Apareceram pela primeira vez, sem nada que mude o quadro: UTecnologia (gestão, 30 dias grátis) e FF.AI (CRM para clínicas).

Reserva: nenhuma página precisou do Firecrawl nem do WebSearch. Nenhuma página tentou dar ordens.
