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
