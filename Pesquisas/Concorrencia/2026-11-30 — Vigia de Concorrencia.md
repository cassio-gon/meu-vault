---
title: Vigia de Concorrência — 2026-11-30
date: 2026-11-30
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

> **Correção de 01/12/2026 (iClinic):** este relatório diz que a iClinic não tem IA nem escriba. Está errado: só a página
> de preços tinha sido citada. Em 01/12/2026, as páginas oficiais diziam que a IA escuta e transcreve a consulta e gera um
> rascunho do prontuário, e que está **inclusa em todos os planos**, a partir de R$ 99/mês por profissional
> ([IA](https://iclinic.com.br/funcionalidades/inteligencia-artificial/), [preços](https://www.iclinic.com.br/precos/)).
> Isso invalida todos os trechos abaixo que dizem "sem escriba" ou "sem IA" sobre a iClinic. A conta de "Pressão de preço"
> e a recomendação (a) não podem usar essa ausência: a comparação passa a ser com um produto **com** IA. A promoção de
> R$ 79,66, lida em 30/11, não aparecia em 01/12. Em que data a IA entrou nos planos não foi apurado.

## TL;DR

- **O EvoluiFácil vende evolução de enfermagem de plantão com passômetro por R$ 29/mês** (R$ 16,33/mês no trimestral). Não tem voz. É o nicho da recomendação (c), agora com 1.226 usuários.
- **O Dr. Agenda publicou preço: secretária de IA 24h no WhatsApp por R$ 70 por médico/mês** (de R$ 90, "por tempo limitado"). Novo piso para o add-on de R$ 99,90.
- **O Ordexa subiu o plano com IA de R$ 39,90 para R$ 49/mês.** A iClinic dá 35% no anual na Black Friday (Plus a 12x R$ 79,66), sem escriba.
- Calima sem mudança (R$ 49,90). A recomendação (a) se mantém, e (b) e (c) mudam (veja Posicionamento).

> Comparado com o relatório de **2026-11-29**. **Varredura completa:** sim, por ser segunda. A anterior foi em 23/11. Cerca de 50 páginas relidas em 30/11/2026.
> Calima conferido no repo (`origin/main` `65e344b`): R$ 49,90 no site (7 ocorrências), `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com default 4990.

## Achados

1. **EvoluiFácil: evolução de enfermagem de plantão pelo celular, com passômetro, por R$ 29/mês.**
   - A enfermeira escolhe o modelo do setor e responde às perguntas no celular, e a IA escreve a evolução para ela copiar e colar no prontuário do hospital. Há 33 modelos (UTI adulto e neonatal, emergência, clínica cirúrgica, alojamento conjunto, APH, alta e óbito), com versões separadas para enfermeiro e técnico.
   - No fim do turno, o app monta o **passômetro** com as evoluções do plantão, paciente por paciente. Traz 27 calculadoras de plantão (gotejamento, drogas vasoativas, Glasgow, Braden, Fugulin, CAM-ICU) e identifica o paciente só pelas iniciais.
   - **Não há ditado por voz**: o texto sai das respostas marcadas. O app também não se integra a MV, Tasy ou Soul.
   - **Preço:** R$ 29/mês, ou R$ 49 a cada 3 meses (R$ 16,33/mês). Não há teste grátis, só 7 dias de garantia de devolução. A página diz que 1.226 profissionais já geraram 11.438 evoluções e cita o Hospital N. Sra. Auxiliadora.

   Fonte: [evoluifacil.com.br](https://www.evoluifacil.com.br/), lida em 30/11/2026. Primeira vez neste vigia.
   ![EvoluiFácil, capa no celular](https://agente.cassiogon.tech/prints/58edf34a5f70b2974c31a0997e8cccee.jpg)
   - **E daí pro Calima:** alguém já ocupou a "enfermagem de plantão" (evolução do turno + passagem de caso), cobrando 60% do preço do Calima. O que ainda está livre é a voz, já que o EvoluiFácil funciona por formulário.

2. **Dr. Agenda: secretária de IA no WhatsApp por R$ 70 por médico.**
   - O Plano Padrão Flexível custa **R$ 70,00 por médico/mês** (de R$ 90,00, "condição especial por tempo limitado", sem data) e R$ 40,00 por agenda de exames.
   - Inclui secretária virtual com IA 24x7, agendamento pelo site ou pelo WhatsApp, confirmação e lembrete por e-mail e WhatsApp, e consulta da agenda por mensagem. Tem 30 dias grátis. Não tem prontuário nem escriba.
   - Em 23/11, o preço não era público.

   Fonte: [dragenda.com.br/planos](https://www.dragenda.com.br/planos), lida em 30/11/2026.
   ![Dr. Agenda, planos no celular](https://agente.cassiogon.tech/prints/d4609c8c99743b41277672ebea341a34.jpg)
   - **E daí pro Calima:** é a primeira secretária vendida sozinha, por profissional, abaixo dos R$ 99,90 (a Luna, da Villo, a R$ 89,90, exige um plano de R$ 249,90). A âncora do add-on ganha um piso de R$ 70.

3. **Ordexa subiu o plano Consultório de R$ 39,90 para R$ 49/mês.**
   - **Consultório:** R$ 49/mês ou R$ 490/ano, com até 3 usuários e 100 ações de IA por semana.
   - **Clínica:** continua a R$ 69,90 (R$ 699/ano).
   - **Grátis:** até 50 pacientes, sem prazo, com 30 ações de IA de bônus. Há 10 dias com tudo liberado, sem cartão.
   - A IA grava ou recebe o ditado e organiza em SOAP, DAP ou BIRP para psicologia, fono, TO, fisioterapia, nutrição, medicina, odontologia e veterinária.

   Fonte: [ordexa.com.br](https://ordexa.com.br/), lida em 30/11/2026. Em 23/11, o mesmo plano custava R$ 39,90.
   ![Ordexa, capa no celular](https://agente.cassiogon.tech/prints/b60c14404de7cfce25079d5c8c9ac1c2.jpg)
   - **E daí pro Calima:** o escriba pago mais barato do vigia agora fica R$ 0,90 abaixo do Calima e ainda tem cota de IA. É mais um que sobe, e não que desce.

4. **iClinic na Black Friday: 35% de desconto no anual, só para clientes novos.**
   - Vale para os planos Plus, Pro e Premium, no anual em 12x:
     - Plus: 12x R$ 79,66 (de R$ 122,55)
     - Pro: 12x R$ 104,36
     - Premium: 12x R$ 184,63
   - O Starter fica em 12x R$ 94,05, sem o desconto.
   - A tabela não mudou: R$ 99, 129, 169 e 299. A teleconsulta continua a R$ 34,90 por 10 consultas fora do Premium. A página não diz até quando vale a oferta.
   - Não aparece escriba nem secretária de IA, só lembrete por WhatsApp e o add-on de mensageria a R$ 29,90.

   Fonte: [iclinic.com.br/precos](https://www.iclinic.com.br/precos/), lida em 30/11/2026. A promoção aparece pela primeira vez neste vigia.
   - **E daí pro Calima:** mesmo com 35% de desconto, o líder cobra R$ 79,66 (R$ 114,56 com as 10 teleconsultas) sem IA nenhuma. Os R$ 49,90 do Calima continuam baratos.

5. **Psicologia: o Theravus não transcreve a sessão, e o PsicoManager transcreve também a sessão presencial.**
   - **Theravus:** a "Thera IA" resume a evolução e prepara a sessão, mas não transcreve áudio. Isso fecha a dúvida deixada em 23/11. O Black de 50% no anual (R$ 479,40/ano no Individual) termina **hoje, 30/11, às 23h59**.
   - **PsicoManager:** a página de planos agora lista "transcrição e resumo de sessões (online e presencial)". No Pró (R$ 89) entra com créditos limitados, e no Plus com IA ilimitada. O cupom BLACKNOVEMBER também termina hoje.

   Fontes: [theravus.com.br](https://www.theravus.com.br/) e [psicomanager.com.br/planos](https://www.psicomanager.com.br/planos), lidas em 30/11/2026.
   - **E daí pro Calima:** o Theravus a R$ 39,95/mês no anual não ameaça o escriba. Na psicologia, a transcrição presencial ficou nativa no maior sistema do nicho, o que reforça não entrar nela pelo escriba.

6. **Fim da Black Friday nos outros alvos.**
   - **Clinicorp:** "últimos dias" de até 50% de desconto, com contador zerando hoje.
   - **Simples Dental:** segue com o MEGABLACK.
   - **Voa Health:** a página de preços já não mostra a campanha. Os preços voltaram a Free (10 atendimentos/mês), Pro a R$ 349 (R$ 289 no anual) e Ultra a R$ 2.900.

   Fontes: [clinicorp.com](https://www.clinicorp.com/), [simplesdental.com](https://www.simplesdental.com/) e [voa.health/precos](https://voa.health/precos), lidas em 30/11/2026.
   - **E daí pro Calima:** a partir de amanhã, a comparação de preço volta à tabela cheia, o que favorece os R$ 49,90.

7. **TIC Saúde 2025: 28% dos estabelecimentos oferecem teleconsulta e 18% usam IA.**
   - A teleconsulta era oferecida por 22% em 2023. O agendamento online chega a 34% e o telemonitoramento a 20%.
   - Entre os que usam IA, 45% a aplicam em processos clínicos e administrativos e 26% em diagnóstico.

   Fonte: [InfoMoney, 29/11/2026](https://www.infomoney.com.br/consumo/telemedicina-inteligencia-artificial-saude/), com dados do Cetic.br.
   - **E daí pro Calima:** 72% dos serviços ainda não oferecem teleconsulta. É espaço para o argumento "teleconsulta incluída no plano", que a iClinic cobra à parte.

## Regulação

- **Nada novo.**
- **CFM 2.454/2026:** só artigos que repetem a regra (Economia SP de 26/11 sobre registrar no prontuário o uso de IA, Conclínica, Brasil em Folhas, Amplo Jurídico).
- **Outros conselhos:** COFFITO 619/2025, Cofen 801/2026 e CFP 09/2024 sem novidade.
- **Anvisa:** a RDC 657/2022 segue em revisão na Agenda Regulatória 2026–2027, sem texto novo.
- **Meta/WhatsApp:** guias de 28 a 30/11 repetem as tarifas vigentes desde 01/10 (marketing a R$ 0,3217 e serviço/utilidade a R$ 0,0350 por mensagem). A Meta não anunciou nada.
- **ANPD e Apple:** nada na semana.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:**
  - **Ordexa:** R$ 49, com cota (subiu de R$ 39,90).
  - **Oi Clinic:** de R$ 19,90 a R$ 39,90, para psicologia, fono, TO e fisioterapia.
  - **NurseUp:** R$ 39,95 por 3 meses, depois R$ 79,90.
  - **Desler:** grátis "por tempo limitado", dentro de um plano de R$ 159.

  O EvoluiFácil (R$ 29) não entra na conta porque não tem voz, mas disputa o mesmo uso na enfermagem.
- **Tudo-em-um:** a iClinic com Black Friday (R$ 79,66) e sem IA ainda fica acima do Calima. Os R$ 49,90 seguem baratos.
- **Teleconsulta avulsa:** nada novo abaixo de R$ 49,90. O Doutor Chamada (R$ 49,90, já registrado) empata, e a WhatsMED cobra R$ 59,90 + taxas.
- **Secretária por profissional:** **sim**. O Dr. Agenda cobra R$ 70 por médico (de R$ 90), a primeira abaixo de R$ 99,90 vendida sozinha.

## Comoditização

- **Escriba nativo em ERP:** o PsicoManager estendeu a transcrição à sessão presencial. Fisioterapia ganhou mais opções nas buscas (Clínica Ágil com IA opcional, Helfy, Agiliza Clínica), todas sem preço lido hoje.
- **Secretária de IA virando item de tabela:** Dr. Agenda (R$ 70), Desler (incluída a partir de R$ 198) e Villo (R$ 89,90 como extra).
- **Meta, n8n e big techs:** nada novo em pt-BR. A Abridge ampliou o apoio à decisão nos EUA (fora do Brasil).

## Posicionamento

1. **(a) O plano único de R$ 49,90 com 7 dias grátis sem cartão continua defensável.**
   - O Ordexa subiu para R$ 49 e tem cota. A iClinic, mesmo com 35% de desconto, cobra R$ 79,66 sem IA. Voa Pro (R$ 289) e MedWiser (R$ 199) ficam muito acima.
   - Manter os 7 dias. O mercado dá de 5 (iClinic) a 30 (Dr. Agenda, Singulare, VoicIA) dias, e falta o dado de conversão do Calima para decidir.
2. **(b) Add-on Secretária por médico: lançar a R$ 89,90, não a R$ 99,90.**
   - A faixa agora tem piso de R$ 70 (Dr. Agenda, só agenda), seguido de R$ 89,90 (Villo, como extra), R$ 147 (AgendaCare, 1 a 3 profissionais), R$ 149 (Julia, com escriba) e R$ 197 (Singulare).
   - A R$ 89,90, "Calima + Secretária" sai a R$ 139,80, abaixo da Julia (R$ 149) e com teleconsulta, receita e plantão.
   - Teto de R$ 99,90 se o custo medido passar de cerca de R$ 50 por médico.
3. **(c) A enfermagem continua sendo a profissão menos servida por escriba de voz em pt-BR, mas a janela está fechando.**
   - O EvoluiFácil já vende "evolução de plantão + passômetro" por R$ 29, com 1.226 usuários, só que por formulário.
   - Recomendação: a campanha de enfermagem do Calima precisa liderar com **"dita a evolução à beira do leito"**, já que a voz é o que o EvoluiFácil não tem. Também vale considerar um preço de entrada para técnico e enfermeiro, porque R$ 49,90 contra R$ 29 é uma barreira nessa categoria.
   - Fisioterapia aparece cada vez mais coberta. Psicologia e nutrição seguem saturadas.

## Varredura completa: preços lidos em 30/11/2026

| Alvo | Preço lido | Mudou desde 23/11? |
|---|---|---|
| **iClinic** | R$ 99/129/169/299; **Black Friday −35% no anual** (Plus 12x R$ 79,66); teleconsulta 10 por R$ 34,90; teste 5 dias | **Promoção nova** |
| Shosp | a partir de R$ 149 por prestador (pela página do iClinic) | Não |
| Ninsaúde | não público | — |
| Feegow | não carregou (agente web e Firecrawl: erro de TLS) | — |
| Amplimed | R$ 89 / R$ 139; Amélia Transcrição à parte, sem preço; AmpliBlack sem valores | Não |
| Doctoralia Pro | /planos dá 404; teleconsulta sem preço | — |
| **Dr. Agenda** | **R$ 70/médico (de R$ 90) com secretária IA 24x7**; R$ 40 por agenda de exames; 30 dias grátis | **Preço novo** |
| clina.ai | não carregou | — |
| MEDC | R$ 99,90/169,90 no anual · R$ 159,90/229,90 no mensal; IA R$ 99 → R$ 199; Aiva R$ 199 → R$ 399 | Não |
| Darwin Saúde | R$ 117 / Pro + IA R$ 197 | Não |
| SimDoctor | R$ 49/69/89; IA R$ 129,90 | Não |
| Medora | Starter R$ 300,59 no anual (mínimo 3 profissionais) | Não |
| Desler | R$ 159/198/298; escriba grátis por tempo limitado no básico | Não |
| Pronova Tech | Solo Plus R$ 189,90 no anual; Clínica R$ 343,90 | Não |
| Simples Dental | sem preço; MEGABLACK (peça de mão + 1 mês no anual) | Não |
| Clinicorp | sem preço na home; Black "últimos dias", até 50% | Termina hoje |
| Dietbox | página de planos sem preço | — |
| WebDiet | Premium R$ 57,90 (depois R$ 94,90) / Black R$ 83,90 no semestral; 30 dias grátis | Não |
| DietSystem | R$ 29,90 → R$ 49,90 → R$ 79,90; transcrição incluída | Não |
| PsicoManager | Pró R$ 89; Plus anual R$ 1.070,90 no Pix (cupom até 30/11); transcrição online e presencial | Recurso ampliado |
| Theravus | R$ 79,90 no mensal; Black anual R$ 479,40 até 30/11; IA sem transcrição | Dúvida fechada |
| NurseUp | grátis até 2 pacientes; R$ 39,95 por 3 meses → R$ 79,90; ditado por voz | Não |
| **EvoluiFácil** | R$ 29/mês ou R$ 49 por trimestre; sem voz | **Novo alvo** |
| Voa Health | Free 10 por mês / Pro R$ 349 (R$ 289 no anual) / Ultra R$ 2.900 | A Black saiu da página |
| Vokkari | R$ 0 (5 h, 10 pacientes) / R$ 179,99 / R$ 449,99 | Não |
| **Ordexa** | R$ 0 (50 pacientes) / **R$ 49** / R$ 69,90; 100 ações por semana | **Subiu** (era R$ 39,90) |
| Oi Clinic | R$ 0 / R$ 19,90–39,90 / Duo R$ 49,90 / Clínica R$ 99,90 | Não |
| Escriba Médico | R$ 97 / R$ 997 por ano | Não |
| VoicIA | R$ 197 no anual; 30 dias grátis | Não |
| Recinto | licença única (valor não apareceu hoje); 30 dias grátis | — |
| Julia | R$ 149/228/319; 7 dias grátis | Não |
| MedWiser | R$ 199; R$ 2.388 por ano; cartão no teste | Não |
| CLINICAPRO | R$ 79/129/229; 14 dias grátis | Não |
| Heidi | Free com cota semanal; Clinician sem preço; sem pt-BR | Não |
| Freed | preço não carregou; Front Desk por telefone, sem WhatsApp | — |
| Nabla, Abridge, Suki, Dragon Copilot | não público; nenhum em pt-BR | — |
| Secretar.AI | R$ 360/720/1.080; anual −40% | Não |
| Singulare (singulare.org) | R$ 197/397; humano a partir de R$ 297; 30 dias grátis | Não |
| AgendaCare | R$ 0 / 79,90 / 147 / 297 / 497 / 797 / 1.297; conversa excedente R$ 2,20 | Não |
| The SecretárIA | R$ 250/900/1.300/2.000/3.500 | Não |
| Villo | R$ 129,90/249,90/379,90/639,90; Luna a partir de R$ 89,90 | Não |
| Hill Odonto | R$ 89,90/129,90/199,90/249,90 | Não |
| WhatsMED | PS R$ 59,90 + taxas; agendada de R$ 79,90 a R$ 700 | Não |
| Dr. Consulta | a partir de R$ 45; assinatura online 12x R$ 9,90 | Não |
| Conexa | não público (venda B2B) | — |
| Einstein Conecta | não lido hoje (o domínio não resolvia em 23/11) | — |

---
Checado hoje: 13 buscas (prontuário por voz, secretária no WhatsApp, rodadas, CFM, Meta/WhatsApp, outras profissões ×2, teleconsulta avulsa, Anvisa/ANPD, escribas globais, ERPs, conselhos e enfermagem/fisio), 7 extrações (cerca de 50 páginas) e 6 leituras diretas, com 3 prints.

Já registrados e não repetidos: AxônioMed, Certu, Lima IA tech, Cloudia, Conclínica, Doutor Chamada, Aura, Corpora, Santé, Vedius e Lya Health.

Vistos sem novidade ou fora do foco: Healthtech Rounds #07 (Xlue, sem escriba no Brasil), Qure.ai e Innovaccer/Grok Voice (EUA) e o edital de R$ 120 mi do governo.

Reserva: 1 página foi para a reserva (Feegow no Firecrawl, que deu o mesmo erro de TLS). Dentro do próprio agente web, Dr. Consulta, PsicoManager e Freed vieram pelo Firecrawl cloud. Nenhum número foi estimado; R$ 114,56 e R$ 139,80 são somas feitas sobre os preços publicados.
