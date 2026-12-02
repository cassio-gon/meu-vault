---
title: Vigia de Concorrência — 2026-12-02
date: 2026-12-02
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Greenbook entra no radar:** consultório completo com chat clínico de IA, transcrição, teleconsulta e secretária no WhatsApp, a partir de R$ 300/mês (o chat sozinho, R$ 197). Caro perto dos R$ 49,90, mas aposta no que o Calima tirou de propósito: IA que sugere conduta e diagnóstico.
- Fora isso, sem mudança relevante desde 2026-12-01: nada novo de preço, regulação, Meta ou big tech em pt-BR. Recomendações mantidas.
- **Estudo do dia: Greenbook** (cobertura parcial). Melhor sugestão nova: repetir uma receita já emitida, abrindo-a preenchida para conferir (S-005, nota 6, esforço pequeno).

> Comparado com o relatório de **2026-12-01**. **Varredura completa:** não (quarta; a última foi 30/11). Reabertas só as páginas de quem apareceu no noticiário.
> Calima conferido no repo (`origin/main` `bfb9e3e`): R$ 49,90 no site (7 ocorrências), `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com default 4990.

## Achados

1. **Greenbook: tudo-em-um com "IA clínica" que sugere conduta, a partir de R$ 300/mês.**
   - Dois produtos. **Greenbook Chat**, R$ 197/mês: chat clínico de IA com busca no PubMed, leitura de imagem e PDF, receita eletrônica e assinatura digital. **Greenbook Pro**, de R$ 300 (Air, 1 acesso) a R$ 500 (Air Plus, 1 médico + 2 da equipe), mais planos Enterprise: agenda, prontuário, teleconsulta (20/mês no Air, ilimitada no Air Plus), transcrição da consulta (10 h ou 20 h/mês), financeiro, estoque; secretária virtual, IA no WhatsApp e lembretes aparecem na tabela dos planos maiores. Anual com 2 meses de desconto; mensal só no cartão.
   - A vitrine mostra a IA dizendo "a metformina deve ser suspensa", montando prescrição de antibiótico e fechando diagnóstico de lúpus. A empresa (Formiga, MG) se apresenta como "nº 1 do mundo" no HealthBench Professional e anuncia parceria com a Oracle (23/11). A parceria com a testfy, republicada no Valor em 01/12, é de junho.

   Fonte: [greenbookai.com.br/planos](https://greenbookai.com.br/planos) e [página inicial](https://greenbookai.com.br/), lidas em 02/12/2026. Primeira vez neste vigia.
   ![Greenbook, planos no celular](https://agente.cassiogon.tech/prints/48608e72cd57dde8123f687bcb4bd318.jpg)
   - **E daí pro Calima:** o Greenbook cobra 4 a 6 vezes mais e vende justamente o apoio à decisão que o Calima tirou em 30/09 por causa da Apple e da Anvisa (RDC 657/2022). Não é ameaça de preço; é um bom contraste para a comunicação: "o Calima escreve, quem decide é você".

## Regulação

- **CFM 2.454/2026:** só artigos repetindo a regra (Revista Médica, InfoMoney, Papope, bra1). Nada novo.
- **CFM 2.464/2026 (PRP):** a Justiça negou o pedido do Cofen para suspender a norma (portal CFM, 01/12). Fora do escopo do Calima.
- **ANPD:** a rede ibero-americana presidida por ela aprovou diretrizes de dados pessoais em IA, com foco em biometria e sistemas que priorizam pessoas (divulgadas em 18/11; matéria de 01/12). Nada específico de saúde.
- **Meta/WhatsApp:** só guias repetindo a cobrança das respostas de serviço acima de 1.000 por número desde 01/10. Nada novo.
- **Anvisa, Apple, CFP, CFN, CFO, COFFITO, Cofen (IA):** nada na semana além do já registrado.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** sem mudança (Ordexa R$ 49, Oi Clinic R$ 19,90–39,90, NurseUp R$ 39,95 por 3 meses, Desler grátis por tempo limitado; Aionis, psicologia, R$ 49,90 já registrado em 28/11).
- **Tudo-em-um:** Greenbook entra no topo (R$ 300–500/mês); não pressiona o Calima para baixo.
- **Teleconsulta ao paciente:** sem mudança (Cuidei+ R$ 19,90–23,90/mês por assinatura; Doutor Chamada R$ 49,90 avulsa; WhatsMED a partir de R$ 79,90).
- **Secretária por profissional:** sem mudança (piso do Dr. Agenda, R$ 70). No Greenbook ela vem dentro dos planos de R$ 500 ou mais.

## Comoditização

- Nada novo. A Meta lançou o agente Muse só no Reino Unido, sem data para o Brasil; nenhum ERP anunciou escriba nativo hoje.

## Posicionamento

- Sem mudança de recomendação.

---
Checado hoje: 11 buscas (prontuário com IA, secretária no WhatsApp, rodadas, CFM, escriba global, teleconsulta avulsa, outras profissões, Meta/WhatsApp, Anvisa/ANPD, ERPs grandes, scribes dos EUA) e 4 páginas lidas (Greenbook ×3, com 1 print).

Vistos sem novidade ou fora do foco: iazzo (post de blog novo sobre gravação, já na ficha), Aura e CLINICAPRO e MedWiser (já registrados), Omnifox (agente genérico de WhatsApp, sem preço), Abridge (apoio à decisão para hospitais dos EUA), Nothing Ear (note) (gravador de uso geral).

Reserva: nenhuma página precisou de reserva; tudo veio pelo agente web.

## Implementações sugeridas

Concorrente estudado: **Greenbook** ([greenbookai.com.br](https://greenbookai.com.br/)), cobertura **parcial** (página de venda, planos, 16 artigos da ajuda e termos lidos; as telas do app não abriram), ficha em `Pesquisas/Concorrencia/fichas/greenbook.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-005 | Repetir um documento já emitido para o mesmo paciente: abre a receita preenchida para conferir e mudar antes de exportar; nunca emite direto | função | [Greenbook, ajuda: duplicar](https://greenbookai.com.br/ajuda/documentos-e-receitas/duplicar-receita-documento) (documentada) | tem em parte: modelos (`public/js/modelos-receita.js`) e última posologia (`public/js/receita-memoria.js`); a receita emitida só tem "Visualizar PDF" e "Assinar" (`public/js/documento-view.js`) | 6 (2+1+3) | Pequeno; não depende da Apple |
| S-006 | Alerta de interação entre os remédios da receita e os que o paciente já usa, por base de bula | função | [Greenbook, ajuda: renovar pelo chat](https://greenbookai.com.br/ajuda/documentos-e-receitas/renovar-multiplas-receitas-via-chat-do-greenbook) (documentada); [/pro](https://greenbookai.com.br/pro) (só anunciada) | não tem (nada em `public/js/receita-*.js` nem `server/lib`) | — (a confirmar: se Anvisa, RDC 657/2022, e Apple tratam isso como apoio à decisão, como trataram a Sugestão IA) | Grande (falta base de interações) |

Também atualizadas, sem mudar a nota: **S-001** (pré-consulta) ganhou o Greenbook como documentado, mas continua com 3 concorrentes (força 2); **S-004** (escutar a consulta presencial) ganhou o Greenbook como só anunciado, que não conta. Nenhuma sugestão chegou a 8. A C1 eletrônica com numeração do SNCR, que o Greenbook já emite, **já está nas pendências** (Lote 2 do Prontuário v3), então não virou sugestão. O GB Live Insight e o chat que sugere conduta ficaram só na ficha: são a "Sugestão IA" que o Calima retirou em 30/09.

**Design:** não deu para ver o app; as telas do site são maquetes e os vídeos da ajuda não carregaram. Pela ajuda, é um sistema de clínica feito para o computador (menu superior, perfil do paciente com 8 seções, duplicar uma receita em cerca de 6 ações) e, no iPhone, é o site salvo na tela de início. O centro do produto é um chat que opina e uma transcrição que escreve a "Avaliação" sozinha, o contrário do `PRODUCT.md`; vale adaptar só a renovação como cópia em rascunho para conferir.

**Vale criar conta?** Não: sem teste grátis anunciado; só plano pago (a partir de R$ 197; mensal só no cartão) ou demonstração.
