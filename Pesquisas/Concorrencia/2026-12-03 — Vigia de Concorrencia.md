---
title: Vigia de Concorrência — 2026-12-03
date: 2026-12-03
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **A Voa abriu o prontuário dela ao ChatGPT** (conector MCP, 30/11): o médico pede ao ChatGPT para ler consultas antigas e redigir relatório, e o conteúdo clínico vai para a OpenAI. É o oposto do Calima, onde o nome nunca sai do aparelho.
- **iClinic troca a Black pela "Campanha de Dezembro":** 30 dias grátis no mensal ou 25% a 40% no anual (Plus 12x R$ 91,91). Continua acima dos R$ 49,90.
- Fora isso, sem mudança relevante desde 2026-12-02: nada novo em regulação, Meta ou big tech em pt-BR. Recomendações mantidas.
- **Estudo do dia: Consultório Fácil (Lina)**, cobertura parcial. Com a Lina documentada, escutar a consulta presencial sobe para nota 8 (S-004). Melhor sugestão nova: marcar na revisão o remédio dito sem dose (S-007, nota 7).

> Comparado com o relatório de **2026-12-02**. **Varredura completa:** não (quinta; a última foi 30/11). Reabertas só as páginas de quem apareceu no noticiário.
> Calima conferido no repo (`origin/main` `bfb9e3e`, o mesmo de ontem): R$ 49,90 no site (7 ocorrências), `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com default 4990.

## Achados

1. **Voa Health liga o prontuário ao ChatGPT por MCP.** Desde 30/11, o médico conecta a conta da Voa ao ChatGPT (servidor `api.voa.health/mcp`, login OAuth na Voa) e pede, na conversa, para achar o paciente, ler consultas e documentos anteriores, comparar atendimentos e redigir um relatório a partir de um modelo da Voa. O ChatGPT escreve; o documento só é salvo depois de o médico revisar na Voa. Assinar e enviar ao paciente ficam de fora. A própria Voa avisa que "o conteúdo clínico selecionado é compartilhado com o ChatGPT" e que desconectar não apaga o que já foi para lá. No mesmo blog (01/12), a Voa diz que o Charcot acertou 96,97% do ENAMED 2026 num estudo do JMIR Medical Education.
   Fonte: [voa.health/blog/voa-no-chatgpt](https://voa.health/blog/voa-no-chatgpt) e [voa.health/plataforma](https://voa.health/plataforma), lidas em 03/12/2026. Primeira vez neste vigia.
   - **E daí pro Calima:** é um caminho que o Calima não pode copiar (o nome do paciente não sai do aparelho e o servidor não lê o registro em claro), e isso vira argumento: "seu prontuário não vai parar no ChatGPT".

2. **iClinic: "Campanha de Dezembro" substitui a Black Friday.** No mensal, 30 dias grátis nos planos Plus (R$ 129), Pro (R$ 169) e Premium (R$ 299), com cupom; no anual, 25% (Plus, 12x R$ 91,91), 30% (Pro, 12x R$ 112,39) e 40% (Premium, 12x R$ 170,43). O Starter segue em R$ 99, com teleconsulta limitada a 10 por mês (mais R$ 34,90 para ampliar), e o teste padrão segue de 5 dias sem cartão. A página não diz a validade da campanha nem se os 30 dias pedem cartão. A iClinic repete que a IA "já vem inclusa" e mostra, na vitrine, a IA entregando "hipóteses diagnósticas".
   Fonte: [iclinic.com.br](https://iclinic.com.br/), lida em 03/12/2026. Em 30/11 o anual Plus estava a 12x R$ 79,66 (35%).
   ![iClinic, Campanha de Dezembro no celular](https://agente.cassiogon.tech/prints/18e928081c2bddb8f24705be2af7fb64.jpg)
   - **E daí pro Calima:** o anual com IA mais barato da iClinic (R$ 91,91) ficou mais caro que na Black e quase o dobro dos R$ 49,90; o teste de 30 dias é mais longo que os 7 do Calima, mas é para quem troca de sistema de clínica, não para o plantonista.

3. **Sugestão S-004 (nota 8): escutar a consulta presencial inteira, com consentimento e revisão.**
   Hoje o Calima escuta as duas pontas só na teleconsulta (`public/js/tele/tele-transcricao.js`); no presencial, grava só o ditado do médico (`public/js/recorder.js`). A Lina, do Consultório Fácil, faz o presencial: o médico toca em "Iniciar transcrição", lê ao paciente o texto que aparece na tela, registra aceite ou recusa (a recusa é lembrada na consulta seguinte), atende olhando para o paciente e, ao encerrar, recebe o modelo preenchido para revisar. A iClinic já documentava o mesmo, e com a segunda fonte documentada a nota subiu de 7 para 8 (valor 4 + mercado 2 + encaixe 2).
   Fonte: [Consultório Fácil, ajuda da Lina](https://consultoriofacil.com.br/ajuda/lina) e [ajuda da iClinic](https://suporte.iclinic.com.br/pt-br/como-utilizar-o-prontu%C3%A1rio-por-voz-no-afya-iclinic), lidas em 03/12/2026.
   ![Consultório Fácil, página da Lina no celular](https://agente.cassiogon.tech/prints/ad3b95df32ac8cef47375176543c584b.jpg)
   - **E daí pro Calima:** esforço grande (gravação longa em trechos, consentimento presencial, textos do site e da privacidade, passe de risco), sem depender da Apple. O registro do consentimento esbarra nos itens D da CFM 2.454, em espera por ordem sua: vale decidir as duas coisas juntas.

## Regulação

- **CFM 2.454/2026:** só artigos repetindo a norma (InfoMoney/NIC.br, AI Brasil, Legismap). Nada novo.
- **ANPD, Anvisa, Apple, CFP, CFN, CFO, COFFITO, Cofen:** nada novo na semana além do já registrado.
- **Meta/WhatsApp:** só guias repetindo a cobrança das respostas de serviço desde 01/10. Nada novo.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** sem mudança (Ordexa R$ 49, Oi Clinic R$ 19,90–39,90, NurseUp, Desler grátis por tempo limitado, Aionis R$ 49,90 na psicologia).
- **Tudo-em-um:** iClinic com IA a partir de R$ 99 no mensal ou 12x R$ 91,91 no anual Plus da campanha; não pressiona.
- **Teleconsulta ao paciente:** a Docfy anuncia telemedicina 24 h por R$ 39,90/mês (só o título da página, não aberta); entra ao lado do Cuidei+ (R$ 19,90–23,90/mês) como assinatura mais barata que uma avulsa de R$ 49,90. Avulsas vistas hoje (Teledoc, THM, Doutor Chamada a R$ 49,90; Meu Doutor 24h a R$ 79,90) sem mudança de patamar.
- **Secretária por profissional:** sem mudança (piso do Dr. Agenda, R$ 70).

## Comoditização

- A Voa passa a deixar o ChatGPT escrever com os dados do prontuário dela (achado 1): não é escriba grátis de big tech, mas aproxima o ChatGPT da documentação clínica em pt-BR. Nenhum ERP anunciou escriba nativo novo hoje.

## Posicionamento

- Sem mudança de recomendação.

---
Checado hoje: 13 buscas (prontuário com IA, secretária no WhatsApp, rodadas, CFM, escriba global, teleconsulta avulsa, outras profissões, Meta/WhatsApp, Anvisa/ANPD, ERPs grandes, big tech, escribas brasileiros, lançamentos de dezembro) e 6 páginas lidas (Voa ×3, iClinic ×2 com 1 print, Tecnoblog).

Vistos sem novidade ou fora do foco: Tecnoblog sobre a taxa da Meta para chatbots de IA (matéria de março, já conhecida), iazzo (post de blog), Aura, SoulClinic, Pronova, Santé, HiDoctor, Clara, Cloudia, MEDX (já registrados), Itaca (assistente de IA estrangeiro), Qure.ai e MCG (hospitais dos EUA).

Reserva: nenhuma página precisou de reserva; tudo veio pelo agente web.

## Implementações sugeridas

Concorrente estudado: **Consultório Fácil** ([consultoriofacil.com.br](https://consultoriofacil.com.br/)), cobertura **parcial** (planos, página e termos da Lina e 10 páginas da ajuda pública lidos; as telas do app não estão abertas ao público), ficha em `Pesquisas/Concorrencia/fichas/consultorio-facil.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-004 | Escutar a consulta presencial inteira, com consentimento e revisão (subiu de 7) | função | [iClinic, ajuda](https://suporte.iclinic.com.br/pt-br/como-utilizar-o-prontu%C3%A1rio-por-voz-no-afya-iclinic) (documentada); [Consultório Fácil, ajuda da Lina](https://consultoriofacil.com.br/ajuda/lina) (documentada) | tem em parte: ditado no presencial (`public/js/recorder.js`); duas pontas só na teleconsulta (`public/js/tele/tele-transcricao.js`) | 8 (4+2+2) | Grande; não depende da Apple |
| S-005 | Repetir um documento já emitido, aberto preenchido para conferir (subiu de 6) | função | [Greenbook, ajuda](https://greenbookai.com.br/ajuda/documentos-e-receitas/duplicar-receita-documento) (documentada); [Consultório Fácil, Painel do Atendimento](https://consultoriofacil.com.br/ajuda/painel-do-atendimento) (documentada: "Repetir a receita de <data>") | tem em parte: "℞ Receita" abre em branco (`public/js/pacientes-ui.js`); modelos e última posologia (`public/js/modelos-receita.js`, `public/js/receita-memoria.js`) | 7 (2+2+3) | Pequeno; não depende da Apple |
| S-007 | Na revisão, marcar remédio dito sem dose ou posologia, sem completar nada | função | [Consultório Fácil, ajuda da Lina](https://consultoriofacil.com.br/ajuda/lina) (documentada) | tem em parte: destaca vazio, padrão e vital fora de faixa (`public/js/prontuario-leitura-ui.js`, `public/js/redflags.js`); nada sobre dose dentro da conduta (`server/lib/prontuario-prompt.js`) | 7 (3+1+3) | Médio; não depende da Apple |
| S-008 | Retorno tirado do ditado ("retorno em 30 dias" vira o retorno da ficha, para confirmar) | função | [Consultório Fácil, ajuda da Lina](https://consultoriofacil.com.br/ajuda/lina) (documentada) | tem em parte: retorno manual na ficha (`public/js/paciente-retorno.js`); o ditado não gera retorno | 5 (2+1+2) | Pequeno a Médio |
| S-009 | Aviso quando o remédio ditado consta como alergia do paciente | função | [Consultório Fácil, ajuda da Lina](https://consultoriofacil.com.br/ajuda/lina) (documentada) | não tem: a ficha não guarda alergia (`public/js/paciente-ficha.js`) | — (a confirmar: se Anvisa e Apple tratam alerta de alergia como apoio à decisão, mesma dúvida da S-006) | Médio a Grande |

Ficaram só na ficha: aviso de ordens ditas à IA (a confirmar no código; tema de segurança), documentos gerados da mesma consulta (a confirmar), estatísticas de tempo poupado (painel de métricas é anti-referência do `PRODUCT.md`), estilo de escrita configurável (choca com o texto montado por código) e o registro do consentimento (itens D da CFM 2.454, em espera). A teleconsulta deles não é transcrita, e a do Calima é: vantagem do Calima.

**Design:** não deu para ver o app; os prints são do site, e o exemplo da Lina na página é montagem. Pela ajuda, a revisão é o ponto forte: campos da IA em outra cor até serem editados, poucos pontos a conferir (dose, nome de remédio, número) e retorno sugerido que não agenda sozinho. O resto é sistema de clínica com menu lateral, fluxos de 4 a 6 passos e sem salvamento automático, mais perto de um ERP que do `PRODUCT.md`.

**Vale criar conta?** Não: a ajuda pública cobre o fluxo, e os termos da Lina proíbem enviar conteúdo que não venha de atendimento real e extrair o funcionamento dela (teste de 7 dias sem cartão; plano grátis até 20 pacientes).
