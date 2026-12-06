---
title: Vigia de Concorrência — 2026-12-06
date: 2026-12-06
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Escuta da consulta vira risco jurídico nos EUA:** duas ações coletivas novas contra hospitais que usam a Abridge dizem que a consulta foi gravada sem consentimento real. Para o Calima, isso mostra que o consentimento é o centro da S-004, não um detalhe.
- **Dr. Minuto (novo):** teleconsulta ao paciente cobrada por minuto, R$ 7/min. A consulta de 5 min sai por R$ 35, abaixo dos R$ 49,90 da avulsa do Calima.
- **Feegow refez o prontuário:** cada consulta vira um "episódio", que salva sozinho 1,5 s depois de cada digitação, com ditado e a IA Noa dentro. O Calima já guarda o texto no aparelho, mas não o áudio (S-010).
- Fora isso, sem mudança relevante desde 2026-12-05 em preço de escriba, regulação ou WhatsApp.
- **Estudo do dia: EvoluiFácil** (evolução de enfermagem de plantão, R$ 29/mês), cobertura parcial. Melhor sugestão nova: passar vários casos de uma vez no fim do plantão (S-013, nota 6). A calculadora de drogas vasoativas (S-014) ficou a confirmar por causa da Anvisa.

> Comparado com o relatório de **2026-12-05**. **Varredura completa:** não (domingo; a última foi 30/11, há 6 dias). Nenhum alvo da lista apareceu no noticiário com mudança de preço, então nenhuma página de preço da lista foi reaberta.
> Calima conferido no repo (`origin/main` `b3e1248`, sem commit novo desde 05/12): R$ 49,90 no site, `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com default 4990.

## Achados

1. **Abridge: duas ações coletivas novas por gravar consultas sem consentimento real.** Uma em Ohio, contra o Dayton Children's Hospital (pais de pacientes crianças, protocolada em 20/11/2026), e outra na Pensilvânia, contra a Allegheny Health Network (paciente com 11 consultas sobre saúde mental e dependência). As duas dizem que ninguém avisou, antes ou durante a consulta, que a ferramenta estava ouvindo, e que as gravações treinavam os modelos da Abridge. Por ora são só alegações, sem decisão. O hospital diz que as famílias "sempre são informadas e podem recusar". Fonte: [Clinical AI Weekly, 03/12/2026](https://www.clinicalaiweekly.com/blog/scribe-recording-suits-consent), lido em 06/12/2026.
   - **E daí pro Calima:** se a S-004 (escutar a consulta presencial) for aprovada, o consentimento tem de ser registrado a cada consulta, com recusa fácil, e o texto tem de dizer que o áudio não fica guardado nem treina modelo. É o que já dá ao Calima um argumento de venda: o áudio não fica no servidor.

2. **Dr. Minuto: teleconsulta ao paciente a R$ 7 por minuto, a partir de R$ 35.** Consulta por vídeo com médicos registrados no CREMESP, sem mensalidade. O paciente escolhe a duração antes: 5 min por R$ 35 (renovar receita, dúvida objetiva), 10 min por R$ 70, 15 min por R$ 105, até 60 min por R$ 420. Receita, pedido de exame e atestado chegam por e-mail com assinatura digital. Pagamento online no agendamento. Fonte: [drminuto.com](https://drminuto.com/), lido em 06/12/2026. Primeira vez neste vigia.
   - **E daí pro Calima:** o bloco de 5 min fica abaixo dos R$ 49,90 da avulsa, mas a consulta de 10 min já custa R$ 70. O preço único do Calima segue no meio do mercado, e o "cobrar por tempo" não serve ao Calima, que não vende o médico.
   ![Dr. Minuto, capa no celular](https://agente.cassiogon.tech/prints/ac7f5c515572da7dc7f0467cd822876b.jpg)

3. **Feegow lança o novo prontuário: consulta como "episódio", salvamento automático e IA Noa dentro da nota.** Desde 30/11, cada consulta é uma pasta com notas, anexos, diagnósticos, exames e receitas. O texto salva sozinho cerca de 1,5 s depois que o médico para de digitar, e sair com mudança pendente mostra um aviso. A nota pode ser escrita, ditada ou preenchida com o resumo do Noa (a IA de escuta da Feegow). O episódio finalizado fica só para leitura e reabre pelo lápis, com trava "está sendo editado por" para outro usuário. Há também uma nota privada por episódio, que nunca é impressa nem exportada e não aparece ao paciente. Fonte: [ajuda da Feegow, atualizada em 30/11/2026](https://ajuda.feegow.com/support/solutions/articles/67000758004-novo-prontu%C3%A1rio-feegow-atendimento-epis%C3%B3dio-notas-e-faq), lido em 06/12/2026.
   - **E daí pro Calima:** o texto do atendimento em andamento o Calima já guarda no aparelho (`public/js/rascunho.js`), mas o áudio ainda não, e é isso que a S-010 cobre. A Feegow entra como mais uma fonte documentada da escuta (S-004).

4. **Divam: plataforma de psicologia, nutrição e psiquiatria com agenda e "CRM" grátis e IA no plano pago.** O profissional atende os pacientes que a Divam traz e os próprios, por vídeo próprio. A Divam fica com uma taxa e repassa toda segunda. A IA (resumo da sessão, checklist de evolução) só está no plano Destaque, sem preço público. O site diz que substitui o PsicoManager e informa 231 psicólogos, 47 nutricionistas e 23 psiquiatras ativos. Fonte: [divam.com.br/profissionais](https://divam.com.br/profissionais), lido em 06/12/2026. Primeira vez neste vigia.
   - **E daí pro Calima:** é mais um sistema de psicologia que dá a gestão de graça e cobra pela rede de pacientes. Na psicologia, o Calima concorre com grátis e não ganha no preço. Ganha no registro rápido.

## Regulação

- **CFM:** nada novo sobre IA ou telemedicina. As notícias da semana são decisões do TRF1 sobre PRP e publicidade (fora do tema).
- **CFM 2.454/2026, Anvisa, ANPD, Apple, CFP, CFN, CFO, COFFITO, Cofen:** só artigos de opinião repetindo as normas.
- **Meta/WhatsApp:** só guias repetindo a cobrança das mensagens de serviço desde 01/10/2026. Nada novo.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** sem mudança (Ordexa R$ 49, Oi Clinic R$ 19,90–39,90, Desler grátis por tempo limitado, Aionis R$ 49,90).
- **Tudo-em-um:** sem mudança. A Divam dá agenda e "CRM" de graça na psicologia, mas cobra taxa sobre a consulta e não diz o preço da IA.
- **Teleconsulta ao paciente:** o Dr. Minuto (achado 2) põe a consulta de 5 min a R$ 35, mas a de 10 min já sai por R$ 70. A [Telemedicina 360](https://www.telemedicina360.com.br/) (lida em 06/12/2026, primeira vez no vigia) vende assinatura de consultas ilimitadas a partir de R$ 39,90/mês, no modelo do Cuidei+. A Clicou Consulta segue a R$ 39,90 e a LoopMed a R$ 39,90 na 1ª consulta.
- **Secretária por profissional:** sem mudança no piso (Dr. Agenda, R$ 70).

## Comoditização

- Nenhum ERP anunciou escriba nativo novo hoje. A Feegow só pôs o Noa, que já existia, dentro do novo prontuário. Nenhuma novidade da Meta, do n8n ou de big tech em ditado clínico pt-BR desde o Muse (05/12).

## Posicionamento

- Sem mudança de recomendação. O achado 1 reforça um argumento que o Calima já tem: o áudio vai à transcrição e não fica guardado no servidor. Vale usar isso no site quando a escuta da consulta inteira entrar.

---
Checado hoje: 9 buscas (prontuário com IA por voz, secretária no WhatsApp, rodadas, CFM/Anvisa, escribas globais, teleconsulta avulsa, outras profissões, Meta/WhatsApp, novidades dos ERPs da lista) e 7 páginas lidas (Clinical AI Weekly, Dr. Minuto, Feegow ajuda, Divam, Telemedicina 360, novidades da Voa, TI Inside), com 1 print.

Vistos sem novidade ou fora do foco: TI Inside (texto patrocinado sobre IA dentro do prontuário, sem produto novo), Voa/Charcot (uso dobrou em dois meses; blog sem função nova desde o MCP de 30/11), MedGemma 2 (já registrado em 04/12), Innovaccer com Grok Voice (EUA), Rivio e Skedia (já registrados), Klinity, RMED, iazzo (post de blog), Moderna by Benner e Versatilis (páginas sem novidade datada), Clinia, Cloudia, Certu, Super Márcia, ClinistIA e Secretar.AI (já registrados).

Reserva: nenhuma página precisou de reserva; tudo veio pelo agente web.

## Implementações sugeridas

Concorrente estudado: **EvoluiFácil** ([evoluifacil.com.br](https://www.evoluifacil.com.br/)), cobertura **parcial** (site inteiro, 57 páginas no mapa: capa, 33 modelos com as perguntas, 27 ferramentas, hospitais, faculdades, termos e privacidade; app atrás de login e não achado nas lojas; telas reais só das calculadoras abertas). Ficha em `Pesquisas/Concorrencia/fichas/evoluifacil.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-013 (nova) | Passar o plantão inteiro de uma vez: escolher vários atendimentos de hoje, cada um com a sua pendência, e mandar ao colega num só envio; ele aceita caso a caso | função | [EvoluiFácil, página inicial](https://www.evoluifacil.com.br/) (só anunciada: "o passômetro sai pronto") | tem em parte: um caso por vez (`public/js/handover-ui.js`, `server/routes/handovers.js`); a multisseleção ficou para a v2 na spec de 16/07 | 6 (3+0+3) | Médio; não depende da Apple |
| S-014 (nova) | Calculadora de drogas vasoativas e gotejamento só no navegador: dose prescrita em mL/h e o contrário, sem sugerir dose | função | [EvoluiFácil, drogas vasoativas](https://www.evoluifacil.com.br/ferramentas/drogas-vasoativas) (vista em tela) | não tem (nenhuma conta de dose em `public/js/`; `public/js/scores.js` só tem escores) | — (a confirmar: no iOS a regra 1.4.2 da App Store barra; falta saber se a Anvisa, pela RDC 657/2022, trata calculadora de dose como dispositivo médico) | Pequeno a Médio |
| S-004 (nova fonte) | Escutar e transcrever a consulta presencial inteira | função | [Feegow, ajuda do novo prontuário](https://ajuda.feegow.com/support/solutions/articles/67000758004-novo-prontu%C3%A1rio-feegow-atendimento-epis%C3%B3dio-notas-e-faq) (documentada) | tem em parte: as duas vozes só na teleconsulta (`public/js/tele/tele-transcricao.js`) | 9 (4+3+2), sem mudança | Grande |

Ficaram só na ficha: questionário de toques no lugar da voz (contraria a escolha do `PRODUCT.md`); modelos e escalas de enfermagem (o Calima ainda não tem conta de enfermagem); diagnóstico de enfermagem sugerido pelo app (o equivalente médico foi retirado em 30/09 por Apple e Anvisa); calculadoras grátis no site e "tempo medido por evolução" (são aquisição e marketing, assunto da agência).

**Design:** o que dá para ver de verdade são as calculadoras abertas, e elas são boas: lista grande de opções com o ponto à direita, uma folha fixa embaixo dizendo o que falta preencher e a conta com as fontes no fim ([print do Glasgow](https://agente.cassiogon.tech/prints/54c31b25e49d0c8c38cad22b154eedf0.jpg)). O resto do site é landing de infoproduto (vídeo que toca sozinho, botão de compra a cada seção, mascote). Não deu para ver o app, a revisão nem o passômetro: as "telas" do site são animações.

**Vale criar conta?** Não: não há teste grátis e entrar exige pagar a assinatura pela Hotmart. Os termos não pedem registro profissional nem falam de robôs, concorrente ou cópia.
