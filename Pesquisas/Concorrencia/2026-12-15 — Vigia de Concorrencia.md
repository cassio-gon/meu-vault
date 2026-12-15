---
title: Vigia de Concorrência — 2026-12-15
date: 2026-12-15
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **A Meta cobra no Brasil, desde março, uma tarifa só para IA no WhatsApp**, que já tirou da Europa e da Turquia. O Cade diz que isso descumpre a medida preventiva; multa de R$ 250 mil por dia desde 17/03. A tarifa vale para os provedores de IA de uso geral; a página não diz se pega o assistente próprio de uma empresa.
- **Mederi, prontuário com IA para o médico que atende em várias clínicas:** R$ 95, 150 e 250/mês, Free até 30 pacientes, e o teste de 14 dias pede cartão. O escriba ainda está "em desenvolvimento". É o público do Calima com um preço três vezes maior.
- **Synapps Saúde, ERP de clínica com uma IA de hipóteses e condutas com CID chamada "Hippocrates"**, de R$ 199 a R$ 999 mais R$ 149 por profissional. O nome bate com o rótulo interno do plano do Calima (Hipócrates).
- Fora isso, sem mudança de preço nos alvos de sempre. A Voa pôs o MCP dela no Codex, e a Microsoft trocou o motor de transcrição do Dragon Copilot (59 línguas, ainda sem o Brasil).
- **Estudo do dia: Serena Notes** (cobertura parcial: só páginas de venda e termos, nenhuma tela do produto). Nenhuma sugestão nova: o que ela faz e o Calima não faz é apoio clínico ou já está previsto na spec do piloto de psicologia.

> Comparado com o relatório de **2026-12-14**. **Varredura completa:** não (terça-feira; a última foi em 14/12).
> Calima conferido no repo (`origin/main` `d001e76`, commit de 14/12: e-mail de resumo da consulta ao paciente, pelo atendimento, fora do iOS): R$ 49,90 no site, `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com default 4990.

## Achados

1. **O Cade diz que a Meta cobra no Brasil uma tarifa de IA que já tirou da Europa.** Desde março de 2026, a Meta cobra no Brasil uma tarifa própria sobre as mensagens livres (fora de modelo) que chatbots de IA mandam pela API do WhatsApp Business. Ela deixou de cobrar em países europeus a partir de maio e na Turquia em outubro. O Cade já tinha autuado a Meta por descumprir a medida preventiva, com multa diária de R$ 250 mil contada desde 17/03/2026, e rejeitou a impugnação. A Poke contou que paga a tarifa repassada pela Twilio. O alvo da regra são os assistentes de IA de uso geral (Luzia, Zapia). A reportagem não diz se a tarifa alcança o assistente próprio de uma empresa. Fontes: [Folha C-Level, 14/12/2026](https://c-level.folha.uol.com.br/negocios/2026/12/meta-deixa-de-cobrar-concorrentes-de-ia-na-europa-mas-mantem-tarifa-no-brasil-diz-cade.shtml) e [Tecnoblog, 14/12/2026](https://tecnoblog.net/noticias/cade-abre-processo-contra-meta-por-barrar-ias-rivais-no-whatsapp/), lidas em 15/12/2026.
   - **E daí pro Calima:** isto completa o achado de ontem. A ameaça ao custo da Secretária não é bloqueio, é preço. Vale olhar na fatura da Cloud API se alguma linha de "IA" aparece desde março antes de fechar o preço do add-on.

2. **Mederi: prontuário com IA para o médico que atende em várias clínicas, a R$ 150.** O médico digita ou cola a anotação do seu jeito e a IA organiza a evolução, aprende com as correções, monta receita, pedido de exames com CID e relatório, lê exame por foto, responde a perguntas sobre os pacientes de todas as clínicas e faz um "diagnóstico aprofundado". Também tem recebimentos por convênio. Os nomes, o CPF e as datas saem do texto antes da IA. O escriba (ouvir a consulta) aparece como "em desenvolvimento", e o áudio vai para a OpenAI, nos EUA. Planos: Free grátis até 30 pacientes, sem IA; Starter R$ 95; Pro R$ 150; Ultra R$ 250. O teste de 14 dias do Pro pede cartão. Fonte: [Mederi, página inicial e preços](https://www.mederi.com.br/), lida em 15/12/2026 (só anunciada).
   - **E daí pro Calima:** é o mesmo público (o médico que roda por vários lugares) e o mesmo argumento ("o paciente é seu, o histórico também"), sem voz por enquanto e por três vezes o preço. Reforça os R$ 49,90 com voz e sem cartão. A IA de diagnóstico tem o mesmo risco de Anvisa da Sugestão IA.
   ![Mederi, preços no celular](https://agente.cassiogon.tech/prints/01670191bb4b5b8c5958369b87be1b8f.jpg)

3. **Synapps Saúde: ERP de clínica com o "Hippocrates", IA de hipóteses com CID e condutas.** A Synapps vende agenda, prontuário, teleconsulta com vídeo próprio, receita no SNCR, app do paciente por link, soroterapia, estoque, clube de fidelidade e WhatsApp como CRM. O Hippocrates lê a anamnese escrita ou ditada, o exame físico e os exames e devolve hipóteses com CID, sinais de alerta, exames a pedir (que viram pedido num clique) e condutas. A transcrição da consulta só vem no Pro. Preços: Basic R$ 199, Plus R$ 399, Pro R$ 649 e Full R$ 999 por mês, mais R$ 149 por profissional; 7 dias grátis sem cartão. Não achei notificação na Anvisa nas páginas lidas. Fonte: [Synapps Saúde](https://synapps-saude.com.br/), lida em 15/12/2026 (só anunciada).
   - **E daí pro Calima:** o nome "Hippocrates" é o mesmo do rótulo interno do plano do Calima (Hipócrates, em `server/lib/planos.js`). Hoje não aparece ao público, mas vale evitar o nome em material de venda. O preço não pressiona o Calima.
   ![Synapps, planos no celular](https://agente.cassiogon.tech/prints/ad85ba87b1f02d4d6ad91511a6713aca.jpg)

4. **A Voa pôs o conector MCP dela no Codex, da OpenAI.** O plugin publicado em 14/12 deixa um agente consultar registros e preparar documentos clínicos, que só são salvos depois da confirmação humana. Por ora é para equipes que desenvolvem agentes e usam dados sintéticos. Fonte: [Voa, blog, 14/12/2026](https://voa.health/blog/voa-no-codex), lida em 15/12/2026 (documentada).
   - **E daí pro Calima:** é mais um registro na S-021 (travada pelo invariante 2). Nada a fazer.

## Regulação

- **Meta/WhatsApp:** a tarifa de IA no Brasil e a multa do Cade (achado 1).
- **CFM:** só guias e artigos sobre a 2.454/2026. A Voa publicou uma "nota técnica" sobre a resolução ([voa.health/nota-tecnica-cfm](https://voa.health/nota-tecnica-cfm)); não li inteira.
- **Anvisa, ANPD, CFP, CFN, CFO, COFFITO, Cofen e App Store:** nada novo desde 14/12.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** os mesmos de ontem. Novo na lista, o ClinixSummary (estrangeiro, site em português, sem citar o Brasil, o CFM nem a LGPD) dá 25 créditos de 10 minutos por mês de graça e cobra a partir de US$ 9,99 ([clinixsummary.ai/pt](https://clinixsummary.ai/pt/), lido em 15/12/2026). O Dorascribe usa o português de Portugal. Nenhum dos dois mira o médico brasileiro.
- **Tudo-em-um:** Mederi a R$ 95–250 e Synapps a partir de R$ 199 mais R$ 149 por profissional, os dois acima do Calima.
- **Teleconsulta ao paciente e secretária por profissional:** sem mudança.

## Comoditização

- **Big tech:** a Microsoft passou toda a escuta de consulta do Dragon Copilot para o MAI Transcribe (59 línguas, 10 milhões de consultas por mês) ([microsoft.ai, 14/12/2026](https://microsoft.ai/news/mai-transcribe-in-dragon-copilot/)). O Dragon Copilot continua sem lançamento no Brasil.
- **Meta:** em vez de dar de graça, cobra mais do que é IA (achado 1).
- **ERP com escriba nativo:** a Synapps põe a transcrição só no plano de R$ 649.

## Posicionamento

Sem mudança de recomendação. A Mederi reforça o item 1 (R$ 49,90 com voz e teste sem cartão para o médico de vários lugares), e o achado 1 pesa no item 2: o custo da Secretária por médico precisa contar uma possível tarifa de IA da Meta.

---
Checado hoje: 11 buscas (prontuário com IA, secretária no WhatsApp, rodadas, CFM, Meta/Cade, escribas no Brasil, outras profissões, Anvisa/ANPD, teleconsulta avulsa, escribas globais, notícias da Voa, iClinic, Doctoralia e Amplimed) e 10 páginas lidas (Folha, Mederi, Synapps, HumanTrack, Voa, Microsoft, ClinixSummary e Dorascribe), com 2 prints.

Vistos sem novidade ou fora do foco: Suridata (rodada já registrada), Clara, Syntia, FluKAI, Super Márcia, Cloudia, MEDX, Julia (secretárias já vistas, sem preço novo), Escriba Médico, Vokkari, iMedicina e RMED (já registrados). A HumanTrack (psicologia) lançou em 11/12 a transcrição de sessão com o responsável e a revisão de quem disse o quê ([novidades](https://humantrack.io/novidades/transcreva-sessoes-com-o-paciente-e-uma-pessoa-proxima/)); fica como referência para o piloto de psicologia. Também sem novidade: PsiPront, EW Sistemas e Life Up (só blog).

Reserva: nenhuma página precisou de reserva. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **Serena Notes** ([serenanotes.ai](https://serenanotes.ai/)), cobertura **parcial** (página inicial, as 6 páginas por público, termos, privacidade e segurança; nenhuma tela real do produto e nenhum app nas lojas). Ficha em `Pesquisas/Concorrencia/fichas/serena-notes.md`.

Nenhuma sugestão nova hoje. A Serena só anuncia (não há ajuda nem tela), e o que ela tem a mais é apoio à decisão clínica. Ficou assim:

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| — | Perguntas sugeridas durante a consulta | função | [Serena, IA para psicólogos](https://serenanotes.ai/ia-para-psicologos) (só anunciada) | tem em parte: atendimento integrado (`public/js/atendimento-integrado.js`) | fora: apoio clínico (RDC 657/2022; itens D da CFM 2.454 em espera) | — |
| — | Atestado, relatório e laudo psicológicos | função | [Serena, documentos psicológicos](https://serenanotes.ai/documentos-psicologicos) (só anunciada) | tem em parte: só a declaração de comparecimento (`public/js/profissoes.js`) | fora: já previsto para depois do piloto (`docs/superpowers/specs/2026-10-25-psicologos-piloto-design.md`, item 14 e seção 3) | — |

Evidência nova sem mudar a nota: S-004 (escuta da consulta) e S-020 (achado inferido marcado), as duas com a Serena só anunciada, que não conta; S-003 (travada) com a Synapps e a Mederi, só anunciadas. A S-018 ganhou no "Calima hoje" o e-mail de resumo ao paciente que entrou em 14/12 (`public/js/resumo-consulta.js`): ele cobre parte da ideia, mas não sai da Conduta nem fica no portal, por isso o status segue nova.

A Serena já tem o que o Calima também tem: hipóteses com CID (a Sugestão IA, em `public/js/sugestao-ui.js`), o resumo do último atendimento no retorno (`public/js/paciente-timeline.js`) e o campo sem registro marcado na revisão (`public/js/prontuario-leitura-ui.js`).

**Design:** não deu para ver o app. O site só mostra ilustrações animadas e uma mascote, uma página por público com o mesmo miolo, uma calculadora de "receita adicional" e um comparativo contra Voa e Doctoralia ([print](https://agente.cassiogon.tech/prints/9449345b3367964ed425752caa5e1f63.jpg)). Uma ideia boa, ainda só anunciada: quando o risco não foi explorado, o registro diz isso com todas as letras, em vez de deixar o campo vazio.

**Vale criar conta?** Talvez: falta ver a revisão e as hipóteses numa tela real. O FAQ diz que o teste não pede cartão, e não exige CRM nem CRP. Os termos proíbem engenharia reversa, cópia "integral ou parcial", sem separar a manual, e usar os resultados para criar produto concorrente; também proíbem inserir dado "falso", o que pode pegar paciente fictício ([termos](https://serenanotes.ai/terms)).

