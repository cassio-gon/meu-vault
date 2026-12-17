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
- **Estudo do dia: Genius Clinic** (cobertura parcial: só páginas de venda, nenhuma tela). É um ERP de clínica com escuta da consulta, teleconsulta e secretária de IA no WhatsApp, a R$ 149/mês mais R$ 990 de implantação. Não houve sugestão nova: tudo o que ele anuncia já estava na lista e só reforça S-004, S-019, S-017, S-001, S-023, S-027 e S-006.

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

Reserva: na Parte A, nenhuma. Na Parte B, as 10 páginas do Genius Clinic e o mapa do site vieram pelo Firecrawl, porque o agente web esgotou o tempo nesse site. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **Genius Clinic** ([geniusclinics.com.br](https://geniusclinics.com.br/)), cobertura **parcial**. Li 10 páginas de venda (inicial, planos e 8 de funções) e o mapa do site. Não há app nas lojas nem central de ajuda, os prints e as imagens do carrossel não abriram, e os termos não foram lidos. Ficha em `Pesquisas/Concorrencia/fichas/genius-clinic.md`.

Nenhuma sugestão nova e nenhuma nota mudou. Evidências novas, todas só anunciadas (não contam para a nota):

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-004 | Escutar a consulta presencial inteira | função | [Genius Clinic, transcrição clínica](https://geniusclinics.com.br/funcionalidades/geniusia-transcricao-clinica) (só anunciada) | tem em parte (`public/js/recorder.js`, `public/js/tele/tele-transcricao.js`) | 9 (4+3+2), sem mudança | Grande |
| S-019 | Selo "transcrição ligada" na sala do paciente | design | [Genius Clinic, gravação com consentimento](https://geniusclinics.com.br/funcionalidades/gravacao-com-consentimento) (só anunciada: aviso visível para os dois lados) | tem em parte (`public/js/portal/portal-sala.js`) | 7 (2+2+3), sem mudança | Pequeno |
| S-001 | Questionário de pré-consulta no portal | função | [Genius Clinic, anamnese enviada ao paciente](https://geniusclinics.com.br/funcionalidades/anamnese-online) (só anunciada) | não tem (`public/js/portal/portal-checkin.js`) | 7 (2+3+2), sem mudança | Médio a Grande |
| S-017 | Bate-papo de texto na sala da teleconsulta | função | [Genius Clinic, planos (teleconsulta)](https://geniusclinics.com.br/planos) (só anunciada) | não tem (`public/js/tele/`) | 5 (2+1+2), sem mudança | Médio |
| S-027 | Motivo no retorno | função | [Genius Clinic, alertas e tarefas](https://geniusclinics.com.br/funcionalidades/alertas-e-tarefas) (só anunciada) | tem em parte (`public/js/paciente-retorno.js`) | 5 (2+0+3), sem mudança | Pequeno a Médio |
| S-023 | Lista de antecipação no portal | função | [Genius Clinic, encaixes e lista de espera](https://geniusclinics.com.br/funcionalidades/encaixes-e-lista-de-espera) (só anunciada) | não tem (`public/js/portal/portal-agendar.js`) | 4 (1+1+2), sem mudança | Médio |
| S-006 | Alerta de interação entre remédios | função | [Genius Clinic, página inicial](https://geniusclinics.com.br/) (só anunciada: assistente com bulário e interações) | a confirmar | — (falta a regra da Anvisa e da Apple) | — |

Ficaram fora: o prontuário que "gera diagnóstico e conduta", o assistente com CID e a sugestão de condutas (apoio à decisão clínica, o mesmo motivo da retirada da Sugestão IA), e os módulos de ERP (financeiro, NFS-e, TISS, painel de TV, predição de falta), que o `PRODUCT.md` rejeita. A sala de espera com teste de câmera e o prontuário ao lado do vídeo o Calima já tem (`public/js/tele/tele-previa.js`, `public/js/tele/tele-notas.js`).

**Design:** não deu para ver o app. A página de venda fala em faturamento e cadeira vazia e compara o produto com "outros", no tom de ERP que o `PRODUCT.md` rejeita. Vale como referência, ainda só anunciada, o aviso de gravação que aparece para os dois lados (base da S-019) e o vídeo e o prontuário que alternam por abas em tela pequena.

**Vale criar conta?** Não. Não há teste grátis: a contratação pede cartão e cobra R$ 990 de implantação ([planos](https://geniusclinics.com.br/planos)).

**Pressão de preço (complemento):** o Genius Clinic vende a escuta com IA só dentro do pacote de R$ 149/mês (mais a implantação), com franquia de 100 consultas com IA por mês. Isso fica bem acima dos R$ 49,90 do Calima, que não tem limite de prontuários.
