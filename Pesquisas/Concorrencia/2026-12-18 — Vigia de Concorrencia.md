---
title: Vigia de Concorrência — 2026-12-18
date: 2026-12-18
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Marco Legal da IA (PL 2.338/2023):** a Câmara aprovou a urgência em 16/12, e a votação ficou para segunda-feira, 21/12. O relator troca o comando da política de IA, que sairia da ANPD e iria para um conselho interministerial (com o Ministério da Saúde), e muda a multa para até 2% do faturamento global.
- **Prontus.ai, entrante novo (SP):** prontuário pessoal grátis para o paciente e "pré-anamnese com IA" para o médico, por R$ 200/mês (ou R$ 166,66 no anual), com 30 dias grátis sem cartão e app nas duas lojas. Não é escriba: a IA organiza o que o paciente juntou antes da consulta.
- Nenhum preço dos alvos mudou (não houve varredura completa).
- **Estudo do dia: UTecnologia Saúde** (cobertura parcial: só páginas de venda, nenhuma tela). Gestão clínica para várias profissões, a partir de R$ 179/mês, com a escuta da consulta e a teleconsulta como adicionais pagos à parte. Melhor sugestão nova: **S-028 (nota 5)**, cancelar com motivo em vez de apagar o documento emitido.

> Comparado com o relatório de **2026-12-17**. **Varredura completa:** não (sexta-feira; a última foi em 14/12).
> Calima conferido no repo (`origin/main` `d001e76`, sem commit novo desde 14/12): `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com default 4990.

## Achados

1. **Marco Legal da IA vai a voto na segunda, 21/12, com a ANPD rebaixada.** Em 16/12 a Câmara aprovou a urgência do PL 2.338/2023 por 298 votos a 154. O substitutivo do relator, Aguinaldo Ribeiro, cria o Conselho Brasileiro de Inteligência Artificial (CBIA), presidido pela Casa Civil e com o Ministério da Saúde entre os membros. A ANPD vira "Agência Nacional de Proteção de Dados e Direitos Digitais" e passa a secretaria-executiva. O teto de R$ 50 milhões por infração sai, e a multa passa a ser de até 2% do faturamento bruto global. A OpenAI e 70 entidades pediram mais prazo, porque o texto muda 86% do que o Senado aprovou. Fontes: [Convergência Digital, 17/12](https://convergenciadigital.com.br/governo/pl-de-ia-relator-rebaixa-anpd-e-cria-conselho-brasileiro-de-inteligencia-artificial/), [Agência Câmara, 18/12](https://www.camara.leg.br/noticias/1331185-camara-pode-votar-na-segunda-feira-projeto-que-regulamenta-a-inteligencia-artificial) e [Veja, 17/12](https://veja.abril.com.br/tecnologia/openai-e-setor-cobram-mais-prazo-apos-camara-aprovar-urgencia-para-marco-da-ia/), lidos em 18/12/2026. Não li o trecho do substitutivo sobre saúde. No texto do Senado, a IA que auxilia diagnóstico entra como alto risco.
   - **E daí pro Calima:** o Calima não sugere diagnóstico desde 30/09, então o risco mais alto, em princípio, não o alcança. Mas vale ler o texto aprovado na segunda para ver se o escriba (transcrever e organizar) entra em alguma lista de risco e quem fiscaliza a saúde.

2. **Prontus.ai: o paciente junta o histórico, e a IA entrega o resumo ao médico antes da consulta.** É um prontuário pessoal grátis para o paciente (exames, laudos e remédios, compartilhados por QR code ou link). O médico recebe uma "pré-anamnese com IA", a comparação de exames com resumo por IA e "insights clínicos: padrões, alertas e tendências sugeridos pela IA". Custa R$ 200/mês ou R$ 166,66/mês no anual (R$ 2.000), com 30 dias grátis sem cartão. Tem app na [App Store](https://apps.apple.com/us/app/prontus/id6760715818) e no Google Play, e a empresa é de SP. Não achei transcrição de consulta nas páginas lidas. Fontes: [início](https://prontus.ai/), [médicos](https://prontus.ai/medicos) e [preços](https://prontus.ai/precos), lidos em 18/12/2026 (só páginas de venda: só anunciada).
   - **E daí pro Calima:** não briga no preço (custa 4 vezes mais) nem no ditado. Mas é mais um a apostar no paciente que chega com tudo pronto, o que reforça a S-001 (questionário de pré-consulta no portal). Os "alertas sugeridos pela IA" esbarram no mesmo problema que tirou a Sugestão IA do Calima.

## Regulação

- **Marco Legal da IA:** achado 1.
- **CFM:** só textos de terceiros sobre a 2.454/2026 (tnh1, Afya, Jusbrasil), sem norma nova.
- **Anvisa, ANPD (fora o PL), CFP, CFN, CFO, COFFITO, Cofen, App Store e Meta/WhatsApp:** nada novo desde 17/12. O processo do Cade contra a Meta, sobre restringir IA de terceiros no WhatsApp, já tinha sido registrado em 16/12.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** nenhum novo hoje. O Prontus.ai (R$ 200) fica acima.
- **Teleconsulta avulsa:** sem caso novo. Seguem LoopMed e Blink a R$ 38–39,90 na primeira consulta, com cupom, e a Samaris a R$ 29,90 (já registrados).
- **Secretária por profissional:** sem mudança.

## Comoditização

- **ERP com escriba nativo:** sem caso novo. **Big tech:** nada em pt-BR. **SUS:** o e-SUS APS 6.0 (17/12) encaminha pedido da UBS direto ao especialista e não traz escriba. O piloto de IA para preencher prontuário em unidades do Litoral Leste do Ceará é do setor público e não concorre.

## Posicionamento

Sem mudança de recomendação.

---
Checado hoje: 10 buscas (prontuário com IA, secretária no WhatsApp, CFM, novidades de Voa, iClinic, Doctoralia, Feegow e Amplimed, escribas globais, outras profissões, Anvisa e ANPD, teleconsulta avulsa, preço da API do WhatsApp e votação do PL de IA) e 6 páginas lidas (3 do Prontus.ai, Convergência Digital e Agência Câmara).

Vistos sem novidade ou já registrados: Voa (plugin no Codex e agenda Charcot), Life Up, Cloudia, Clinia, Super Márcia, Chiko, GestãoDS, CLINICAPRO, DocsPSI, Sinthoma, Corpora, Dr. Assistente, Santé, RMED, UTecnologia, Teledoc, THM, Olá Doutor e WhatsMED. Fora do escopo: a IA que resume prontuários no INRAD (hospitalar) e a revisão de prescrição nos hospitais universitários.

Reserva: nenhuma página, nem na Parte A nem na Parte B (o print do Prontus.ai esgotou o tempo e ficou sem imagem). Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **UTecnologia Saúde** ([utecnologia.com.br](https://utecnologia.com.br/)), cobertura **parcial**. Li 10 páginas de venda (início, prontuário com IA, telemedicina, chatbot, receituário, ficha, prontuário, assinar, sobre e mapa corporal) e o mapa do site. Não há central de ajuda pública nem app nas lojas, e os termos de uso não foram achados. Ficha em `Pesquisas/Concorrencia/fichas/utecnologia.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-028 | Cancelar com motivo, em vez de apagar, a receita, o atestado, o pedido de exames ou o encaminhamento: a linha fica riscada no histórico, com a data e o motivo cifrado | função | [UTecnologia, receituário](https://utecnologia.com.br/receituario-de-controle-especial) (só anunciada: documento emitido não se edita, cancela com motivo) | não tem: a lixeira apaga de vez (`public/js/documentos-ui.js`, `DELETE` em `server/routes/receitas.js` e `server/routes/documentos-medicos.js`) | 5 (2+0+3) | Pequeno a Médio |

Nenhuma nota mudou. Evidências novas, todas só anunciadas (não contam para a nota): S-004 (escuta no consultório), S-010 (áudio reenviado quando a internet cai), S-015 (alergias em destaque), S-019 (aviso de gravação para o paciente), S-023 (lista de espera) e S-026 (exportar o prontuário de um paciente, com registro de quem exportou).

Ficaram fora: as "hipóteses para o profissional considerar" no resumo da clínica médica e a "leitura de laudo por IA" (apoio ao diagnóstico, o mesmo motivo da retirada da Sugestão IA; S-003 travada), o check-in com tempo de espera e os relatórios de gestão (cara de ERP), o mapa corporal (fisioterapia e estética ainda não têm conta) e a importação de planilha (pouco valor para o plantonista).

**Design:** não deu para ver o app, só desenhos de venda. O ponto forte é a escrita: toda página tem um bloco "o que não faz", com limites concretos, no tom que o `PRODUCT.md` pede. Os pontos fracos são o hero padrão de SaaS, com foto de banco, e um checkout com jargão interno ("tenant", "owner") que diz 7 dias de teste enquanto o site promete 30.

**Vale criar conta?** Não. As páginas descrevem as funções e os limites com detalhe, e o que falta (o preço dos adicionais) não se descobre testando.

**Pressão de preço (complemento):** a escuta com IA e a teleconsulta são adicionais por cima dos R$ 179/mês, com preço só pelo WhatsApp. O Calima inclui as duas nos R$ 49,90.
