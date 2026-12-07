---
title: Vigia de Concorrência — 2026-12-07
date: 2026-12-07
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **A Meta já põe um agente que marca horário dentro do app WhatsApp Business**, grátis até uma cota (Meta One, em teste limitado). O "atende e agenda" básico vira commodity; o add-on do Calima tem de vender o que a Meta não faz.
- **Novo piso da secretária por profissional: R$ 69,90.** A Luna da Villo caiu de R$ 89,90 para R$ 69,90 por número de WhatsApp (1.500 mensagens), abaixo do Dr. Agenda (R$ 70).
- **Teleconsulta avulsa a R$ 29,90** (Samaris, Octa, Pronto Doutor): os R$ 49,90 do Calima ficam no teto do pronto atendimento genérico.
- **iClinic troca a Black pela "Campanha de Dezembro":** 30 dias grátis e até 40% no anual. Feegow, Doctoralia Pro e Ninsaúde publicaram preço pela primeira vez.
- Varredura completa de segunda: 56 alvos lidos, 0 escriba novo abaixo de R$ 49,90; WebDiet baixou o Premium para R$ 49,90 nos 3 primeiros meses.
- **Estudo do dia: ClinistIA** (secretária de IA no WhatsApp com prontuário simples, de R$ 149,90 a R$ 1.399,90), cobertura parcial. Sem ditado, sem receita ICP-Brasil e sem teleconsulta própria. Melhor sugestão nova: alerta clínico fixo na ficha do paciente (S-015, nota 7).

> Comparado com o relatório de **2026-12-06**. **Varredura completa:** sim (segunda-feira; a anterior foi em 30/11).
> Calima conferido no repo (`origin/main` `b3e1248`, sem commit novo desde 05/12): R$ 49,90 no site, `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com default 4990.

## Achados

1. **Meta põe agente que marca horário dentro do app WhatsApp Business, grátis até uma cota.** A página oficial do Meta One diz que o Meta Business Agent "responde 24 horas por dia, 7 dias por semana, marca horários e capta leads com uma configuração mínima". A FAQ da mesma página diz que ele é gratuito todo mês até um limite incluído, com mais respostas nos planos pagos. A Central de Ajuda avisa que o Meta One está em teste limitado e não chega a todos. Os preços em reais (Essencial a partir de R$ 59/mês; Avançado a partir de R$ 199, o primeiro com o agente) vêm de um levantamento de terceiro que cita o anúncio da Meta de 15/09/2026; a página oficial não mostrou os valores. Ao ligar o agente, o cliente vê que fala com a IA da Meta, e a Meta usa essas conversas para melhorar a IA dela. Fontes: [WhatsApp Business, Meta One](https://whatsappbusiness.com/pt-br/products/business-app-meta-one/) e [Central de Ajuda](https://faq.whatsapp.com/975910528178219/?locale=pt_BR), lidas em 07/12/2026; preços em [oZapGPT](https://www.ozapgpt.com.br/ia-whatsapp-business), conferidos por eles em 03/12/2026.
   - **E daí pro Calima:** o add-on por médico só se sustenta pelo que a Meta não faz: agenda e cobrança do próprio Calima, sala de teleconsulta e conversa de paciente que não treina modelo de terceiro.
   ![Meta One no WhatsApp Business, celular](https://agente.cassiogon.tech/prints/4fa5b3a82e05af1074e01ba79846ceb7.jpg)

2. **Villo baixa a secretária Luna para R$ 69,90 por número de WhatsApp.** A Luna atende 24 h, oferece os horários livres, agenda, remarca, cobra por Pix e chama a equipe quando o paciente pede uma pessoa. É cobrada à parte, por número (quem divide o número divide a Luna): 1.500 mensagens por R$ 69,90, 3.000 por R$ 209,90, 5.000 por R$ 394,90. Antes, entrava a R$ 89,90. Os planos por profissional também mudaram: Essencial R$ 79,90 (sem IA), Essencial + IA R$ 154,90 (15 h de transcrição ao vivo por semana), Completo R$ 324,90. Fonte: [Villo, preços](https://byvillo.com/precos), lida em 07/12/2026.
   - **E daí pro Calima:** vira o novo piso do mercado para secretária no WhatsApp, abaixo dos R$ 70 do Dr. Agenda. Os R$ 99,90 em estudo para o add-on ficam 43% acima; ver Posicionamento.
   ![Villo, preços no celular](https://agente.cassiogon.tech/prints/0ab16025b91e43a68b3d121f455a5294.jpg)

3. **iClinic troca a Black Friday pela "Campanha de Dezembro": 30 dias grátis e até 40% no anual.** Preço cheio igual (R$ 99/129/169/299 por profissional). Com cupom, 30 dias sem pagar, ou desconto no anual que cresce com o plano: Plus −25% (12x R$ 91,91), Pro −30% (12x R$ 112,39), Premium −40% (12x R$ 170,43). A página passa a listar dois complementos: mensageria por WhatsApp (lembrete, confirmação, convite de retorno e pesquisa) a partir de R$ 29,90/mês com 85 mensagens, e assinatura eletrônica do paciente (termo de consentimento por link no WhatsApp, anexado ao prontuário) por R$ 14,90/mês. Fonte: [iClinic, preços](https://www.iclinic.com.br/precos/), lida em 07/12/2026.
   - **E daí pro Calima:** o Plus com desconto (R$ 91,91) ainda é quase o dobro dos R$ 49,90. Os 30 dias grátis, porém, batem os 7 dias do Calima no período de teste.
   ![iClinic, Campanha de Dezembro](https://agente.cassiogon.tech/prints/9d4a768383c2334820b2ef5e4aea0ba9.jpg)

4. **Teleconsulta avulsa ao paciente chega a R$ 29,90.** A Samaris vende pronto atendimento de 15 min por vídeo, no navegador, por R$ 29,90 no Pix, sem mensalidade. Ela publica uma tabela de concorrentes conferida em 05/12: Octa (Clínico Geral Online) R$ 29,60, Pronto Doutor a partir de R$ 29,99, Linkadoc R$ 39,90, ClickSaúde de R$ 39,90 a R$ 49,90, PresençaMed R$ 49,90. A Samaris diz ter feito 40 consultas desde 09/2026, ou seja, é pequena. Fonte: [Samaris, consulta online barata](https://samaris.med.br/consulta-online-barata), lida em 07/12/2026. Primeira vez neste vigia.
   - **E daí pro Calima:** os R$ 49,90 ficam no teto do pronto atendimento genérico. O Calima não vende "qualquer clínico em minutos", vende a consulta com o médico que o paciente escolheu, e o portal tem de dizer isso ao lado do preço.
   ![Samaris, preço no celular](https://agente.cassiogon.tech/prints/77f22d29e5041dfb93eaf07a3b6e1383.jpg)

5. **Ninsaúde publica preço e lista "Maria", secretária de IA por telefone, a R$ 999/mês.** O sistema sai a R$ 199 por agenda no mensal, ou R$ 169 com 12 meses, caindo até R$ 45 por agenda conforme o volume. Complementos: Maria, que atende ligações e marca, remarca e cancela na agenda, por R$ 999/mês por clínica; e Houdini, copiloto médico, por R$ 99/mês. Fonte: [Ninsaúde, preços](https://www.ninsaude.com/pt-br/precos/), lida em 07/12/2026. Antes, "não público".
   - **E daí pro Calima:** secretária por voz ao telefone é de clínica, a R$ 999; não pressiona o add-on por médico no WhatsApp.

6. **Escriba dentro do ERP agora tem preço público: Noa Notes no VIP da Feegow (R$ 249) e por R$ 199/mês na Doctoralia.** A Feegow publica Starter R$ 129, Plus R$ 199 e VIP R$ 249 por profissional, com o Noa Notes (IA) só no VIP. A Doctoralia Pro publica Starter R$ 429, Plus R$ 529 e VIP R$ 679, e cobra o Noa Notes à parte por R$ 199/mês. Fontes: [Feegow, preços](https://feegowclinic.com.br/precos-e-planos) e [Doctoralia Pro, preço](https://pro.doctoralia.com.br/preco), lidas em 07/12/2026. Antes, a Feegow não carregava e a Doctoralia não tinha preço registrado.
   - **E daí pro Calima:** no ecossistema Docplanner, o escriba custa de R$ 249 a R$ 628 por mês somado ao sistema. Reforça o argumento de preço do Calima (escriba e teleconsulta por R$ 49,90).

7. **Nutrição: WebDiet baixa o Premium para R$ 49,90 e lança o Black com IA a R$ 139,90.** Premium a R$ 49,90/mês nos 3 primeiros meses, depois R$ 94,90 (em 30/11 era R$ 57,90). O Black, marcado como novo, custa R$ 139,90/mês e traz a assistente Clara IA e o Body3D. Na mesma área, o DietSystem segue de R$ 29,90 a R$ 79,90, com transcrição incluída. Fonte: [WebDiet](https://webdiet.com.br/), lida em 07/12/2026.
   - **E daí pro Calima:** na nutrição, a IA já vem com preço de entrada igual ou abaixo dos R$ 49,90. Se o Calima abrir a nutrição, chega num mercado com preço baixo e IA.

8. **Direct Doc: canal pago de acompanhamento depois da consulta.** Lançado em 26/11, em Porto Alegre, por dois cirurgiões vasculares. O paciente já atendido fala com o médico pelo app; o médico define como funciona, o preço e o prazo de resposta. Os fundadores dizem que não é telemedicina e não substitui consulta. Sem preço nem site achados na busca. Fonte: [Radar Digital Brasília, 04/12/2026](https://radardigitalbrasilia.com.br/brasil/healthtech-lanca-aplicativo-para-acompanhamento-pos-consulta-mirando-mercado-de-635-mil-medicos/), lido em 07/12/2026. Primeira vez neste vigia.
   - **E daí pro Calima:** há médico disposto a cobrar pela dúvida depois da consulta. É mais uma referência para a S-012 (pedido do paciente pelo portal); não muda a nota, porque não há tela nem documentação.

## Regulação

- **CFM:** nada novo sobre IA ou telemedicina; só guias e artigos sobre a 2.454/2026.
- **Anvisa:** a notícia da semana é a fiscalização com IA (EPINET permanente), fora do tema de software como dispositivo médico. Nada novo da ANPD, CFP, CFN, CFO, COFFITO ou Cofen.
- **Meta/WhatsApp:** o achado 1 (Meta One e o agente que marca horário no app Business). A Meta diz que o Meta One não muda preço nem função da API (Cloud API), que é o canal da secretária do Calima.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** sem mudança. Ordexa R$ 49, Oi Clinic R$ 19,90–39,90, DietSystem R$ 29,90–79,90 (nutrição), EvoluiFácil R$ 29 (enfermagem, sem voz), NurseUp R$ 39,95 por 3 meses. O aviso de escriba grátis por tempo limitado da Desler não apareceu hoje (não confirmado que saiu).
- **Tudo-em-um:** a iClinic com cupom fica em R$ 91,91 (Plus anual) e dá 30 dias grátis; nenhum tudo-em-um com escriba chegou a R$ 49,90. Os R$ 49,90 seguem baratos para quem compara com ERP e no meio da faixa dos escribas puros.
- **Teleconsulta ao paciente:** R$ 29,60 a R$ 29,99 no pronto atendimento genérico (achado 4). A Conexa fica em R$ 59,90 e a WhatsMED em R$ 59,90 + taxas; a Doctoralia não tem preço único (clínicos da lista de R$ 120 a R$ 200).
- **Secretária por profissional:** novo piso, Luna da Villo a R$ 69,90 (achado 2). A Sofia do clina.ai segue grátis no plano Essencial (já registrada). A The SecretárIA tirou o plano de R$ 250 e agora entra a R$ 900, com cobrança por crédito de uso.

## Comoditização

- **Meta:** o agente do app WhatsApp Business já marca horário, grátis até uma cota (achado 1). Ainda em teste limitado, sem integração com sistema de clínica citada.
- **ERP com escriba nativo:** nada novo; Feegow e Doctoralia só publicaram o preço do Noa Notes (achado 6). A VoicIA lançou uma extensão do Chrome que grava dentro do sistema da clínica.
- **Big tech:** nenhum ditado clínico novo em pt-BR. Nenhum de Nabla, Abridge, Suki ou Dragon Copilot anunciou Brasil.

## Posicionamento

1. **O plano único de R$ 49,90 com 7 dias grátis sem cartão continua defensável.** Nenhum escriba com prontuário completo, documentos e teleconsulta ficou abaixo dele; os mais baratos são verticais (nutrição, enfermagem) ou têm cota baixa. O ponto fraco é o teste: a iClinic dá 30 dias em dezembro e a WebDiet, 30. Manter os 7 dias, mas sem limite diário apertado no teste, e dizer no site que a teleconsulta já está incluída.
2. **Add-on Secretária por médico: R$ 79,90/mês**, com mensagens sem teto apertado. O piso caiu para R$ 69,90 (Luna, por número), o Dr. Agenda está em R$ 70 com o sistema junto e a Sofia é grátis. Os R$ 99,90 só se defendem se a secretária usar a agenda, a cobrança e a sala do Calima; antes disso, R$ 79,90 fica perto do mercado. Muda a recomendação de 30/11 (R$ 89,90) por causa da Luna.
3. **Profissão menos servida por escriba em pt-BR: fisioterapia.** Nutrição já tem escriba barato (DietSystem, WebDiet com IA), psicologia tem PsicoManager, Theravus e Oi Clinic, e enfermagem ganhou NurseUp com voz. Na fisioterapia, a busca de hoje não mostrou escriba próprio. O Calima ainda não atende nenhuma das cinco; a psicologia segue no piloto.

## Varredura completa: preços lidos em 07/12/2026

| Alvo | Preço lido | Mudou desde 30/11? |
|---|---|---|
| **iClinic** | R$ 99/129/169/299; Campanha de Dezembro: 30 dias grátis ou anual de −25% a −40%; mensageria WhatsApp a partir de R$ 29,90; assinatura do paciente R$ 14,90; teleconsulta 10 por R$ 34,90 | **Black saiu, campanha nova** |
| Shosp | R$ 0 (ativação R$ 299) / R$ 149 / R$ 229 por prestador | Não |
| **Ninsaúde** | R$ 199 por agenda (R$ 169 no anual, até R$ 45); Maria R$ 999; Houdini R$ 99 | **Preço publicado** |
| **Feegow** | R$ 129 / 199 / 249 (VIP com Noa Notes) | **Carregou** |
| Amplimed | R$ 89 / R$ 139; Amélia à parte, sem preço | Não |
| **Doctoralia Pro** | R$ 429 / 529 / 679; Noa Notes R$ 199/mês | **Preço publicado** |
| Dr. Agenda | R$ 70/médico (de R$ 90) com secretária IA; 30 dias grátis | Não |
| **clina.ai** | Essencial R$ 0 com a Sofia; Profissional R$ 249; Clina GO R$ 397; Clínica a partir de R$ 497 | **Carregou** |
| MEDC | R$ 99,90/169,90 no anual · R$ 159,90/229,90 no mensal; transcrição R$ 99 → R$ 199; Aiva R$ 199 → R$ 399 | Não |
| Darwin Saúde | R$ 117 / Pro + IA R$ 197 | Não |
| SimDoctor | R$ 49/69/89 (preço da IA não visto hoje) | Não |
| Medora | R$ 300,59 / 500,39 / 1.124,99 no anual | Não |
| Desler | R$ 159/198/298; aviso de escriba grátis não visto | A confirmar |
| Pronova Tech | Solo Plus R$ 189,90 no anual; Clínica R$ 343,90 | Não |
| CliniqMais | Grátis (20 evoluções) / R$ 89 / R$ 239 | Não |
| Greenbook | Chat R$ 197; Pro Air R$ 300; Air Plus R$ 500 | Primeiro registro na tabela |
| iazzo | não público | — |
| Simples Dental | sem preço; MEGABLACK ainda no ar; secretária IA "menos de R$ 6/dia", em pré-lançamento | Não |
| Clinicorp | sem preço; "Start 2027" (brinde) | Campanha nova |
| Dietbox | página de planos não abriu | — |
| **WebDiet** | Premium R$ 49,90 nos 3 primeiros meses → R$ 94,90; Black R$ 139,90 (novo) | **Baixou e lançou plano** |
| DietSystem | R$ 29,90 → 49,90 → 79,90 | Não |
| PsicoManager | Pró R$ 89; Plus R$ 119 no mensal | Cupom do anual saiu |
| **Theravus** | R$ 89,90 (70% off no 1º mês); anual R$ 671,16; Clínica R$ 159,90 | **Subiu** (era R$ 79,90) |
| NurseUp | grátis até 2 pacientes; R$ 39,95 por 3 meses → R$ 79,90 | Não |
| EvoluiFácil | R$ 29/mês ou R$ 49 por trimestre | Não |
| Voa Health | Free 10/mês / Pro R$ 349 (R$ 289 no anual) / Ultra R$ 2.900 | Não |
| Vokkari | R$ 0 / 179,99 / 449,99 | Não |
| Ordexa | R$ 0 (50 pacientes) / R$ 49 / R$ 69,90 | Não |
| Oi Clinic | R$ 0 / 19,90–39,90 / Duo 49,90 / Clínica 99,90 | Não |
| Escriba Médico | R$ 97 / R$ 997 por ano | Não |
| VoicIA | R$ 197 no anual; extensão do Chrome nova | Função nova |
| Recinto | licença única R$ 879 ou 10x R$ 87,90 | Valor registrado |
| Julia | R$ 149/228/319 | Não |
| MedWiser | R$ 199; cartão no teste | Não |
| CLINICAPRO | R$ 79/129/229 | Não |
| Heidi | Free com cota; pagos sem preço; sem pt-BR | Não |
| Freed | de US$ 39 a US$ 119 por mês (a leitura não separa mensal e anual) | Carregou |
| Nabla, Abridge, Suki, Dragon Copilot | não público; nenhum em pt-BR | — |
| Secretar.AI | R$ 360/720/1.080; agora "solicitar acesso" | Não |
| Singulare | R$ 197/397; humano a partir de R$ 297 | Não |
| AgendaCare | R$ 0 / 79,90 / 147 / 297 / 497 / 797 / 1.297 | Não |
| **The SecretárIA** | R$ 900 / 1.300 / 2.000 / 3.000 / 4.500, por crédito de uso | **Plano de R$ 250 saiu** |
| **Villo (Luna)** | Planos R$ 79,90 / 154,90 / 324,90; Luna R$ 69,90 / 209,90 / 394,90 por número | **Baixou** |
| Hill Odonto | R$ 89,90/129,90/199,90/249,90 | Não |
| ClinistIA | R$ 149,90 / 299,90 / 449,90 / 799,90 / 1.399,90 | Não |
| WhatsMED | PS R$ 59,90 + taxas; agendada R$ 79,90 a R$ 700 | Não |
| Dr. Consulta | a partir de R$ 45; assinatura online 12x R$ 9,90 | Não |
| Conexa | vídeo a partir de R$ 59,90 | Já registrado em 01/12 |
| Einstein Conecta | não abriu (acesso negado) | — |
| Doctoralia (paciente) | cada médico define; clínicos de R$ 120 a R$ 200 | Primeiro registro |
| Dr. Minuto | R$ 7/min, a partir de R$ 35 | Não |
| Telemedicina 360 | a partir de R$ 39,90/mês | Não |
| Cuidei+ | R$ 23,90/mês (R$ 19,90 no anual) por pessoa | Não |
| Clicou Consulta | a partir de R$ 39,90 | Não |
| LoopMed | R$ 39,90 na 1ª consulta; depois R$ 59,90 | Não |
| **Samaris** | pronto atendimento R$ 29,90 | **Novo alvo** |

---
Checado hoje: 12 buscas (prontuário com IA por voz, secretária no WhatsApp, rodadas, CFM, escribas globais, Meta/WhatsApp, outras profissões, teleconsulta avulsa, Anvisa/ANPD, Direct Doc e duas de apoio) e cerca de 60 páginas oficiais lidas pela varredura, com 5 prints usados.

Vistos sem novidade ou fora do foco: HiDoctor LIVE, Santé, Tivita, Klinity, MEDX e Secretária IA (usesecretariaia), já registrados; Skedia (rodada, já registrada); Lauduz Telekit 3.0 (SUS, fora do foco); Teledoc e Ouro Verde (já registrados); SmartDoctor (novidades sem IA nova).

Reserva: 3 páginas foram para a reserva (PsicoManager e Freed no Firecrawl, porque o agente web estourou o tempo; Einstein Conecta também falhou no Firecrawl). O resto veio pelo agente web. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **ClinistIA** ([clinistia.com.br](https://clinistia.com.br/)), cobertura **parcial** (site inteiro, planos com comparativo, transparência da IA, termos e privacidade lidos inteiros, posts do blog por amostra; sem app nas lojas e sem central de ajuda; telas do painel só em montagem, tela real só a de login). Ficha em `Pesquisas/Concorrencia/fichas/clinistia.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-015 (nova) | Alerta clínico fixo na ficha do paciente ("alergia a dipirona", "anticoagulado"), cifrado, mostrado no topo da ficha e ao iniciar ou reavaliar o atendimento; sem conferência automática e sem IA | função | [ClinistIA, sobre](https://clinistia.com.br/sobre) (documentada); [Consultório Fácil, ajuda da Lina](https://consultoriofacil.com.br/ajuda/lina) (documentada, 03/12) | tem em parte: alergia só dentro de cada atendimento, levada pela reavaliação (`public/js/prontuario-secoes.js`); a ficha não guarda alerta (`public/js/paciente-ficha.js`) | 7 (2+2+3) | Pequeno a Médio; não depende da Apple |
| S-001 (nova fonte) | Questionário de pré-consulta no portal | função | [ClinistIA, sobre](https://clinistia.com.br/sobre) (documentada: anamnese por link) | não tem (`public/js/portal/portal-checkin.js` é check-in de um botão) | 7 (2+3+2), sem mudança | Médio a Grande |
| S-012 (nova fonte) | Pedido do paciente pelo portal | função | [Direct Doc](https://radardigitalbrasilia.com.br/brasil/healthtech-lanca-aplicativo-para-acompanhamento-pos-consulta-mirando-mercado-de-635-mil-medicos/) (só anunciada; não conta na nota) | não tem | 5 (2+1+2), sem mudança | Médio |

Ficaram só na ficha: o assistente de negócio que propõe ações (painel de gestão, que o `PRODUCT.md` rejeita); tela para o médico ajustar o tom da secretária (já é o passo 4 do roteiro do add-on); filtro de fornecedor e currículo (conforto, valor baixo); login sem senha (contraria o invariante 2 do calima: a chave nasce da senha); orçamento e comprovante de Pix (o Calima cobra pelo Asaas); demo pública e página de transparência da IA (assunto da agência). Registro selado e passar para humano o Calima já tem.

**Design:** o site é limpo (preto, branco e cinza, rótulos em mono) e põe o alerta "pediu para falar com você" no topo do painel, antes dos números, que é a ordem certa. Mas o painel, que só aparece em montagem com dados inventados, tem uns 15 itens na barra lateral e cara de ERP de gestão. Não deu para ver o app real nem o celular: só a tela de login ([print](https://agente.cassiogon.tech/prints/59e92d61d3e5993b2b9e2a1eae646b28.jpg)).

**Vale criar conta?** Não: o teste de 7 dias pede cartão. Os termos não exigem registro profissional e proíbem engenharia reversa e "coleta excessiva de dados", sem cláusula sobre robôs ou concorrente.
