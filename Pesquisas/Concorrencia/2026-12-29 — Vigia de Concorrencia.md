---
title: Vigia de Concorrência — 2026-12-29
date: 2026-12-29
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **VinCare, nova no vigia, é a concorrente mais parecida com o Calima até hoje:** teleconsulta por link com as duas falas transcritas, prontuário preenchido ao lado do vídeo, ditado, 8 profissões e secretária de IA no WhatsApp. Custa a partir de R$ 149/mês, com 150 min de IA (cerca de 10 consultas).
- **Voa tirou o plano grátis** (10 consultas/mês) e baixou o Voa Ultra, com WhatsApp e renovação de receita, de R$ 2.900 para R$ 835.
- **Consultório Fácil** agora inclui o escriba em todo plano pago, desde R$ 29 com 5 transcrições/mês (antes eram R$ 39 a mais por profissional).
- **WhatsMED** passou a vender renovação de receita a R$ 49,90; a do Calima custa R$ 9,90.
- Varredura completa de cerca de 80 alvos: o resto não mudou, e a regulação segue igual a 27/12. **Estudo do dia: VinCare** (cobertura parcial). Nenhuma sugestão de nota alta; as novas são a S-039, vocabulário próprio da transcrição, e a S-040, busca por palavra nos atendimentos, as duas com nota 5.

> Comparado com o relatório de **2026-12-27** (não houve relatório em 28/12). **Varredura completa:** sim. A última tinha sido em 21/12, e a de segunda (28/12) não rodou.
> Calima conferido no repo (`origin/main` `6f5061d`): `VENDAVEIS = ['staff']`; `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com padrão 4990; `RENOVACAO_RECEITA_CENTS` com padrão 990. O site diz "Prontuários ilimitados" e R$ 49,90 com 7 dias grátis sem cartão.

## Achados

1. **VinCare: prontuário com IA, teleconsulta transcrita e secretária no WhatsApp, a partir de R$ 149.** O sistema serve 8 profissões (médico, dentista, psicólogo, nutricionista, fisio, TO, fono e enfermeiro). A teleconsulta abre por link, sem instalar nada. Ela transcreve as falas do profissional e do paciente (com consentimento) e preenche a nota ao lado do vídeo; na nutrição, é só vídeo. O sistema também transcreve a consulta presencial, aceita ditado, sinaliza dose duvidosa para conferir e trava o registro concluído (correção só por adendo). A IA ainda lê exames e mostra a evolução em gráfico, e a "Care" marca e confirma no WhatsApp. Planos por profissional: Consultório R$ 149 (150 min de IA, cerca de 10 consultas de 15 min, e 30 conversas da Care), Care R$ 297 (300 min) e Profissional R$ 597 (750 min). O teste dura 7 dias, sem cartão. Fonte: [VinCare, planos](https://vincare.app/planos-comparativo/) e [funcionalidades](https://vincare.app/funcionalidades/), lidas em 29/12/2026 (só anunciado; a demonstração do site usa dados fictícios).
   - **E daí pro Calima:** é o mesmo desenho de produto, mas três vezes mais caro e com cota de cerca de 10 consultas por mês. Os R$ 49,90 sem cota do Calima ficam ainda mais fortes, desde que o site diga isso com clareza.

![VinCare, preços no celular](https://agente.cassiogon.tech/prints/ae8d7aeb69cd54ddedfdac1486b83fb2.jpg)

2. **Voa tira o plano grátis e baixa o Ultra (com WhatsApp) para R$ 835.** A página de preços tem hoje só o Voa (R$ 349/mês, consultas ilimitadas, teste de 7 dias sem cartão) e o Voa Ultra a R$ 835, que era R$ 2.900 em 07/12. O Ultra tem usuários ilimitados, uso por créditos e "condição por tempo limitado", e por enquanto só é vendido a quem já é cliente. Ele atende o paciente no WhatsApp 24 h, agenda, cobra por Pix antes da consulta e renova receita "só depois do seu ok". O plano Free, de 10 consultas por mês e citado em 21/12, saiu da página. O anual aparece com dois valores na mesma página: 12x R$ 178 no cartão e 12x R$ 289 no FAQ. Fonte: [Voa, preços](https://voa.health/precos), lida em 29/12/2026.
   - **E daí pro Calima:** some um dos escribas grátis para médico. A Voa empacota no Ultra o que o Calima vende em partes (secretária e renovação de receita), mas a R$ 835.

![Voa, preços no celular](https://agente.cassiogon.tech/prints/4f9e1f12238ec27033b444c679554bed.jpg)

3. **Consultório Fácil põe o escriba em todo plano pago, com cota.** Os planos ficaram iguais aos do Consultório Grátis (achado de 27/12): Básico R$ 29 (1 profissional, 5 transcrições por mês), Profissional R$ 39 (2 profissionais, 10), Avançado R$ 119 (5, 20, com teleconsulta) e Enterprise R$ 229 (30). Em 26/11, a Lina custava R$ 39 por profissional por cima do plano. A página também anuncia um "assistente de IA na agenda" que usa o Claude ou o ChatGPT (planos Business, Enterprise ou Edu) do próprio usuário. Fonte: [Consultório Fácil, planos](https://consultoriofacil.com.br/planos), lida em 29/12/2026.
   - **E daí pro Calima:** a marca maior do grupo também adotou escriba barato com cota baixa. Com 5 transcrições por mês, um plantão não cabe, e o "ilimitado" vira o argumento.

![Consultório Fácil, planos no celular](https://agente.cassiogon.tech/prints/e742f5155081873c32367569775d7634.jpg)

4. **WhatsMED vende renovação de receita a R$ 49,90; Samaris baixa a consulta de 45 min.** A tabela da WhatsMED tem agora renovação de receita a R$ 49,90 e pacotes de 3, 5 e 10 consultas (R$ 242,42, R$ 382,77 e R$ 723,01, com créditos que não expiram). O pronto-socorro segue a R$ 59,90. Na Samaris, a consulta de 45 min com clínico caiu de R$ 150 para R$ 79,90, e o pronto atendimento segue a R$ 29,90. Fontes: [WhatsMED, preços](https://whatsmed.com.br/precos) e [Samaris](https://samaris.med.br/consulta-online-barata), lidas em 29/12/2026.
   - **E daí pro Calima:** a renovação de R$ 9,90 que entrou no portal em 27/12 custa um quinto da WhatsMED. Vale citar o preço quando o paciente comparar.

5. **Serena Notes troca o teste grátis por lista de espera.** O escriba de saúde mental, notificado na Anvisa como software dispositivo médico (registrado em 10/12), tirou os "7 dias grátis sem cartão" e agora só aceita novos usuários por lista de espera. Quem já usa continua entrando. Fonte: [Serena Notes](https://serenanotes.ai/), lida em 29/12/2026.
   - **E daí pro Calima:** um concorrente da psicologia fechou a porta de entrada por enquanto. Não muda a recomendação.

## Regulação

- **CFM, ANPD, CFP, CFN, CFO, COFFITO, Cofen, App Store:** nada novo desde 27/12; só artigos sobre a CFM 2.454 ([AI Brasil, 28/12](https://aibrasil.ai/saude/cfm-regula-uso-de-ia-por-medicos-mas-deixa-enfermagem-e-chatbots-sem-regra-clara)).
- **Anvisa:** só repercussão do P&R de software como dispositivo médico, já registrado em 26/12 ([N4News](https://n4news.com.br/anvisa-aplicativos-saude-inteligencia-artificial/)).
- **WhatsApp / Meta:** nada além da tabela de 1º/01/2027, sem mudança no Brasil (27/12).

## Pressão de preço

- **Escriba ou prontuário com IA abaixo de R$ 49,90:** sim, mas só com cota. Consultório Fácil e Consultório Grátis a R$ 29 (5 transcrições), Ordexa R$ 49 e Oi Clinic R$ 39,90. Com plano grátis seguem Vokkari (5 h), Ordexa, Turi (10 transcrições), Theravus Lite e MedLite. A Voa saiu dessa lista. Abaixo de R$ 49,90 e sem cota, para médico, só a ZenClinic no anual (R$ 47,92). Nas outras profissões: FlowPsi a R$ 39,90 no anual e 1º mês a R$ 9,90 até 10/01; NurseUp R$ 39,95 por 3 meses.
- **Tudo-em-um:** a VinCare (R$ 149 com cerca de 10 consultas) e o Doctoralia Practice (R$ 178) deixam os R$ 49,90 baratos.
- **Teleconsulta avulsa abaixo de R$ 49,90:** nada novo. Seguem Octa R$ 29,60, Samaris R$ 29,90, Pronto Doutor R$ 29,99, Dr. Minuto R$ 35, Blink R$ 38,90 com cupom, LoopMed e Clicou R$ 39,90 e Teli R$ 39,97 (só chat).
- **Secretária por profissional abaixo de R$ 99,90:** nada novo. Gestek R$ 39,90, nProntu R$ 49 e MedLite R$ 89 (com o sistema); a Care da VinCare vem dentro dos R$ 149 com 30 conversas. A Voa Ultra (R$ 835) fica bem acima.

## Comoditização

- **ERP com escriba nativo:** Consultório Fácil (achado 3) e VinCare (achado 1) trazem a transcrição dentro do plano, por cota. Doctoralia/Feegow e iClinic, sem mudança.
- **Meta, WhatsApp, n8n, big tech:** nada novo. O Consultório Fácil liga a agenda ao Claude ou ao ChatGPT do próprio usuário: é o primeiro do vigia a usar o assistente de big tech como canal, não ditado clínico.

## Posicionamento

1. **O plano único de R$ 49,90 com 7 dias grátis sem cartão continua defensável, e ficou mais forte.** O mercado foi para a cota: VinCare com cerca de 10 consultas a R$ 149, Consultório Fácil com 5 a R$ 29, e a Voa tirou o grátis. Hoje o site diz "Prontuários ilimitados" uma vez só, numa lista. Sugestão: levar "sem limite de consultas por mês" para o alto da seção de preço, sem citar concorrente.
2. **Add-on Secretária por médico: manter a faixa de R$ 59,90 a R$ 69,90/mês, com cota de cerca de 300 conversas.** Não mudou desde 21/12: Gestek R$ 39,90 (300 conversas), nProntu R$ 49 e MedLite R$ 89. As novidades ficam nas pontas: a Care da VinCare vem em pacote, com só 30 conversas a R$ 149, e a Voa Ultra custa R$ 835 com usuários ilimitados. Os R$ 99,90 só se justificam se o custo medido no piloto exigir.
3. **Profissão menos servida por escriba em pt-BR: segue a enfermagem de consultório.** A VinCare cita o enfermeiro, mas como mais uma profissão de um sistema genérico. A psicologia ficou ainda mais disputada: FlowPsi a R$ 39,90 no anual, Theravus grátis, MindFlow, Recinto e agora a VinCare com IA na sessão.

## Varredura completa: preços lidos em 29/12/2026

Só as linhas que mudaram ou que foram lidas pela primeira vez. Estes foram lidos hoje e estão iguais ao último registro: iClinic, Feegow, Doctoralia Pro, Ninsaúde, Amplimed, Shosp, Dr. Agenda, clina.ai, MEDC, SimDoctor, Medora, Desler, Greenbook, ZenClinic, Gestek, ProDoctor, Darwin, Consultório Grátis, Simples Dental, Dietbox, PsicoManager, Theravus, NurseUp, Vokkari, Ordexa, Oi Clinic, Julia, MedWiser, CLINICAPRO, Recinto, MindFlow, Escriba Médico, nProntu, ByDoctor, Turi, Freed, Heidi, Singulare, The SecretárIA, Gestek Secretária, MedLite, AgendaCare, ClinistIA, OneTik Med, topSecretária, Syntia, Conexa, Dr. Minuto, Telemedicina 360, Cuidei+, Clicou, LoopMed, Blink, Teledoc, THM, Octa, Pronto Doutor, Teli e ClickSaúde. Clinicorp e Hill Odonto: só as campanhas, iguais; a tabela não apareceu.

| Alvo | Preço lido hoje | URL | Mudou desde 21/12? |
|---|---|---|---|
| **VinCare** | Consultório R$ 149 (150 min de IA) · Care R$ 297 · Profissional R$ 597; 25% no anual; 7 dias sem cartão | [vincare.app/planos-comparativo](https://vincare.app/planos-comparativo/) | **Novo alvo** |
| **Voa** | R$ 349; Ultra R$ 835 (só para clientes); **Free saiu** | [voa.health/precos](https://voa.health/precos) | **Ultra baixou** (era R$ 2.900); grátis saiu |
| **Consultório Fácil** | R$ 29 (5 transcrições) · 39 (10) · 119 (20) · 229 (30); IA incluída | [consultoriofacil.com.br/planos](https://consultoriofacil.com.br/planos) | **Escriba incluído** (era R$ 39 a mais) |
| **WhatsMED** | PS R$ 59,90; agendada R$ 79,90 a R$ 700; **renovação de receita R$ 49,90**; pacotes de 3/5/10 | [whatsmed.com.br/precos](https://whatsmed.com.br/precos) | **Renovação e pacotes novos no registro** |
| **Samaris** | PA R$ 29,90; **clínico 45 min R$ 79,90** | [samaris.med.br](https://samaris.med.br/consulta-online-barata) | **Baixou** (era R$ 150 em 14/12) |
| Serena Notes | não público; lista de espera | [serenanotes.ai](https://serenanotes.ai/) | Teste grátis saiu |
| VoicIA | Profissional R$ 197 no anual; Clínica R$ 347 no mensal (R$ 297 no anual); teste de 30 dias ou 10 h | [voicia.com.br/precos](https://voicia.com.br/precos/) | Mensal da Clínica e limite de 10 h no teste, novos |
| FlowPsi | R$ 49,90 · 44,90 · 39,90; 1º mês R$ 9,90 até 10/01 | [flowpsi.com.br](https://flowpsi.com.br/#planos) | Campanha "Comece 2027" (tabela igual) |
| DeFisio | Fundadores R$ 69 após **45 dias grátis**; R$ 129,90; pacotes Estúdio R$ 99,90 · 169,90 · 279,90 | [defisio.com.br/planos](https://defisio.com.br/planos) | 45 dias grátis e Estúdio, novos |
| CliniqMais | Individuais iguais; **Clínica Essencial R$ 249 · Completa R$ 449** | [cliniqmais.com/planos](https://cliniqmais.com/planos) | Planos de clínica novos no registro |
| Pronova, EvoluiFácil, Dentall Pró, DietSystem, WebDiet, iazzo, Cloudia, Secretar.AI, Dr. Consulta | preço não lido (sem preço no trecho, /planos em 404, login ou cálculo por JavaScript) | — | — |
| Villo, Einstein Conecta, Nabla, Suki | não abriram (túnel bloqueado, acesso negado, /pricing em 404) | — | — |

---
Checado hoje: 10 buscas (prontuário com IA, secretária no WhatsApp, CFM, rodadas, outras profissões, Meta/WhatsApp, ANPD/Anvisa, teleconsulta avulsa, escribas globais, VinCare) e cerca de 100 páginas. A varredura foi feita por 3 subagentes, e eu li VinCare (início, preços, funcionalidades, teleconsulta, questionário e exames) e Voa. Vistos e já registrados: GestãoDS/Helô, Pixeon, NAIA, Consulta+, Clinia, SophiaCRM, Consultório Live, PSIO/Sintropia/PsiNota/Corpora, Anthoia, Ouro Verde, Olá Doutor, Doutor Chamada e a Bio (coordenação de cuidado para operadora, fora do foco). Novos e fora do foco: Gezap (estética), Scribeberry (EUA).

Reserva: 3 páginas foram ao Firecrawl ou ao WebFetch. Villo e Einstein Conecta falharam também lá; o Theravus abriu no Firecrawl. A cota de nuvem do agente web está esgotada. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **VinCare** ([vincare.app](https://vincare.app/)), cobertura **parcial**. Li a página inicial, os planos e o comparativo, a página com os 258 recursos e as de teleconsulta, questionário e exames, e tirei 3 prints. Não há tela real do produto (só demonstrações com dados fictícios), app nas lojas, central de ajuda, changelog nem termos de uso. Ficha em `Pesquisas/Concorrencia/fichas/vincare.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-039 | Vocabulário próprio da transcrição: o médico acrescenta até ~30 termos que o Whisper erra (remédios, siglas), somados ao vocabulário fixo no ditado e na teleconsulta, com aviso e checagem para não entrar nome de paciente | função | [VinCare, funcionalidades](https://vincare.app/funcionalidades/) (só anunciada) | tem em parte: lista fixa igual para todos (`WHISPER_CONTEXT_PROMPT` em `server/lib/groq.js`) | 5 (2+0+3) | Pequeno; não depende da Apple |
| S-040 | Buscar por palavra (remédio, sintoma) dentro dos atendimentos, no aparelho, sobre os registros já decifrados | função | [VinCare, funcionalidades](https://vincare.app/funcionalidades/) e [Voa, preços](https://voa.health/precos) (só anunciadas) | não tem: a busca de Atendimentos é só pelo nome (`public/js/atendimentos-ios-dados.js`, `public/js/historico-ui.js`); a ficha não busca (`public/js/paciente-atendimentos.js`) | 5 (2+0+3) | Pequeno a Médio; não depende da Apple |

Nenhuma nota mudou. A VinCare entrou só como evidência (só anunciada, sem mudar a força no mercado) em S-004 (presencial transcrita), S-020 e S-007 (dose sinalizada na transcrição), S-001 (questionário), S-032 (importação), S-035 (resumo do caso), S-029 (exame do paciente), S-034 (adendo), S-038 (fechar agenda), S-022 (diz que é IA) e S-003 (travada: a leitura de exame por IA, mesmo sem interpretar, leva o nome do paciente à IA).

Ficaram fora: resumo do caso escrito por IA (texto clínico gerado pela IA contraria o invariante 1 do `CLAUDE.md` do calima; a versão por código é a S-035), campo "Uso de IA" (tema da CFM 2.454, itens D1 a D4 em espera), lembretes e confirmação por WhatsApp (avisos ao paciente só por e-mail), agenda no calendário do celular (valor baixo; com nome do paciente, esbarra no invariante 2), acompanhantes e compartilhar tela na teleconsulta (só anunciados; compartilhar tela já ficou fora com nota 3 na ficha da iazzo) e financeiro e convênios (fora do produto).

**Design:** pelo que o site mostra, a revisão gira em torno de pendências concretas: o trecho de dose sinalizado prende o "Concluir" até o médico marcar "conferido", e o "paciente não consentiu" tem tela própria e calma. É o princípio do revisor final do Calima aplicado à transcrição. O contra é o produto largo, com 8 itens no menu, financeiro e tudo medido em cotas: a cara de gestão de clínica que o `PRODUCT.md` evita. Não deu para ver o app de verdade: são demonstrações montadas no site ([print da teleconsulta](https://agente.cassiogon.tech/prints/01567ba89ad9d81825ae7f9e7dfee85f.jpg)).

**Vale criar conta?** Não. As páginas públicas descrevem bem o fluxo; o teste não pede cartão, mas não achei os termos de uso nem se o cadastro exige registro profissional.
