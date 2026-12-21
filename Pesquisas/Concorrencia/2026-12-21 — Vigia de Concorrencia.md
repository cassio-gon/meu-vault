---
title: Vigia de Concorrência — 2026-12-21
date: 2026-12-21
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Doctoralia/Feegow lançaram o "Doctoralia Practice":** agenda, prontuário, teleconsulta e o escriba Noa Notes por R$ 178/mês com impostos (preço de lançamento, de R$ 249). O escriba deixou de ser vendido à parte.
- **Secretária no WhatsApp ficou mais barata:** o módulo da Gestek caiu de R$ 99,90 para R$ 39,90/mês (300 conversas). Baixa a âncora do add-on "Secretária por médico".
- **nProntu, prontuário multiprofissional com IA (16 profissões):** R$ 79/mês com 15 transcrições; no Pro (R$ 179), uma recepcionista de IA atende no WhatsApp.
- **Psicologia de graça:** o Theravus criou um plano grátis e sem prazo, com IA por cota. A enfermagem de consultório é hoje a profissão menos servida por escriba em pt-BR. A fisioterapia já tem pelo menos 4 produtos dedicados, o que corrige a recomendação de 14/12.
- Marco Legal da IA: votação hoje (21/12), com diagnóstico de saúde no alto risco. **Estudo do dia: nProntu** (parcial, só página de venda). Uma sugestão nova: S-032, importar pacientes de planilha, nota 5. Os termos proíbem conta para análise competitiva.

> Comparado com o relatório de **2026-12-20**. **Varredura completa:** sim (segunda-feira; a anterior foi em 14/12).
> Calima conferido no repo (`origin/main` `70d2781`): `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com padrão 4990, teste com 10 por dia. Nada mudou no código desde ontem.

## Achados

1. **Doctoralia Practice: escriba Noa Notes incluído por R$ 178/mês.** O plano novo é exclusivo para quem tem consultório próprio. Custa R$ 175 + impostos (R$ 178), "preço de lançamento", com o valor cheio de R$ 249 riscado. Inclui prontuário, agenda, teleconsulta, prescrição, lembretes, Noa Notes (anotação da consulta por IA), Noa Evidence (apoio clínico) e resumo do paciente por IA. Os planos da Feegow mudaram junto: saíram R$ 129, 199 e 249 por profissional. Agora o Pro custa R$ 407/mês e o VIP R$ 509/mês, os dois com 2 profissionais e o Noa Notes no Pro. Os planos de agenda da Doctoralia (R$ 429 a 679) seguem com o Noa Notes a R$ 199 à parte. Fontes: [Feegow, preços](https://feegowclinic.com.br/precos-e-planos) e [Doctoralia Practice](https://pro.doctoralia.com.br/produtos/doctoralia-practice), lidos em 21/12/2026 (página de venda).
   - **E daí pro Calima:** o maior grupo do setor passou a vender escriba e teleconsulta juntos para o médico de consultório. Mesmo assim, custa 3,6 vezes os R$ 49,90 do Calima. A comparação "ilimitado por R$ 49,90 contra R$ 178" vale para a página de consultório.

![Feegow, planos no celular](https://agente.cassiogon.tech/prints/d1fbc5a61723855e765dd62c669ba223.jpg)

2. **Gestek baixa a secretária de IA no WhatsApp para R$ 39,90/mês.** É um módulo somado ao sistema da Gestek, que é de estética e custa R$ 119,90 no mensal ou R$ 89,90 no anual. Inclui 300 conversas por mês, pacotes extras que não expiram e teste de 7 dias com até 100 conversas. A página diz que a IA usa a API oficial da Meta, só agenda e remarca, passa para a equipe quando pedem e não fala de saúde nem de pagamento. Antes custava R$ 99,90. No mesmo segmento: o The SecretárIA voltou a ter plano de entrada (Tester, R$ 400), e o MedLite, novo no vigia, põe a IA no WhatsApp no plano de R$ 89/mês por profissional, com prontuário (o teste pede cartão). Fontes: [Gestek, Secretária IA](https://www.gestek.com.br/recursos/secretaria-ia), [The SecretárIA](https://thesecretaria.com/planos) e [MedLite](https://www.medlite.com.br/secretaria-virtual-whatsapp/), lidos em 21/12/2026.
   - **E daí pro Calima:** o add-on "Secretária por médico" a R$ 99,90 fica caro perto do módulo da Gestek e da Luna (R$ 69,90). Ver Posicionamento (b).

![Gestek, Secretária IA no celular](https://agente.cassiogon.tech/prints/e76ecbc421b0f90a9120d7d39cd5a37c.jpg)

3. **nProntu: prontuário com IA para 16 profissões, de R$ 79 a R$ 179/mês.** O Essencial custa R$ 79 no mensal (R$ 65,83 no anual), com 15 transcrições de sessão por mês, 30 documentos com IA e teleconsulta. O Pro custa R$ 179 (R$ 149,17 no anual), com 60 transcrições e a recepcionista de IA "Aurora" atendendo no WhatsApp (300 conversas). O número oficial do WhatsApp gerenciado por eles custa R$ 49 por mês. O teste dura 14 dias, sem cartão, com 3 transcrições. Atende de médico a enfermeiro, fisioterapeuta, nutricionista e dentista. A transcrição só roda com o consentimento do paciente, e o áudio é apagado depois. Fonte: [nProntu, planos](https://nprontu.com.br/planos), lido em 21/12/2026 (só anunciado). É o estudo do dia (Parte B).
   - **E daí pro Calima:** para médico, o Calima custa menos e não tem cota de transcrição. Mas o nProntu já ocupa as profissões que o site do Calima cita como "próximas".

![nProntu, planos no celular](https://agente.cassiogon.tech/prints/05445052a4ff5d5d7da714bddf560685.jpg)

4. **Theravus cria plano grátis, sem prazo, para psicólogos; MindFlow abre dois planos maiores.** O Lite do Theravus custa R$ 0 e vale para até 40 pacientes. Traz prontuário e agenda sem limite, até 1.500 min de teleconsulta por mês e IA por cota ("Thera Coins"). O PRO continua a R$ 89,90, com 70% de desconto no 1º mês (R$ 26,97). O MindFlow tem agora 4 planos por horas de sessão gravada: R$ 49,90 (20 h), 89,90 (45 h), 129,90 (70 h) e 199,90 (140 h). Fontes: [Theravus, planos](https://www.theravus.com.br/planos) e [MindFlow, preços](https://mindflowai.com.br/precos), lidos em 21/12/2026.
   - **E daí pro Calima:** na psicologia, a IA já tem plano grátis. Abrir o piloto de psicologia ao público a R$ 49,90 exige outro argumento além do preço.

5. **Simples Dental passa a publicar preço:** Basic R$ 149,90, Plus R$ 249,90 e Pro R$ 349,90 por mês, com descontos de até 25% na promoção. A Secretária IA continua à parte, e o valor dela não aparece na página. Fonte: [Simples Dental, planos e preços](https://www.simplesdental.com/planos-e-precos), lido em 21/12/2026.
   - **E daí pro Calima:** só serve de referência se o Calima abrir a odontologia. O sistema mais usado do setor não fica abaixo de R$ 149,90.

6. **Marco Legal da IA vai a voto hoje, com saúde no alto risco.** O substitutivo de Aguinaldo Ribeiro ao PL 2.338/2023 (agora "Lei Geral de Inteligência Artificial") tem seis capítulos. Põe "diagnóstico de saúde" entre os sistemas de alto risco, que exigem avaliação antes do lançamento, registro de incidentes e revisão humana. Dá 12 meses para a maior parte das regras entrar em vigor e prevê multa de até 2% do faturamento. A AbraCloud mandou carta ao Congresso em 20/12 pedindo o adiamento. Fontes: [ANTI/HYPE, 20/12](https://antihype.com.br/c/ia/marco-legal-ia-o-que-muda-pl-2338-parecer-camara/) e [AbraCloud, 20/12](https://abracloud.com.br/abracloud-pede-ao-congresso-o-adiamento-da-votacao-do-pl-2338/).
   - **E daí pro Calima:** reforça a decisão de tirar a "Sugestão IA" em 30/09. Um escriba que só organiza o que foi ditado tende a ficar fora do alto risco, mas isso precisa ser conferido no texto que for aprovado.

## Regulação

- **Marco Legal da IA:** achado 6. A votação na Câmara e no Senado é hoje; o resultado entra amanhã.
- **CFM, Anvisa, ANPD, CFP, CFN, CFO, COFFITO, Cofen e App Store:** nada novo desde 20/12. Um portal mostrava "CFM vai divulgar nova resolução liberando telemedicina", mas a manchete é antiga e não há resolução nova nas buscas.
- **Meta/WhatsApp:** nada novo além do processo do Cade e da decisão britânica de 15/12, já registrados. A Gestek lembra que, quando o paciente começa a conversa, as respostas da IA em geral não são cobradas.

## Pressão de preço

- **Escriba ou prontuário com IA abaixo de R$ 49,90:** para médico, só a ZenClinic (R$ 47,92 no anual, sem mudança). Há planos grátis com cota: Voa Free com 10 por mês, Ordexa até 50 pacientes, Vokkari com 5 h, Oi Clinic até 5 pacientes e, novo hoje, Theravus Lite. Os planos grátis de Darwin (novo), clina.ai e CliniqMais não têm transcrição. Nas outras profissões há escriba abaixo de R$ 49,90: DietSystem, NurseUp, EvoluiFácil e FisioNotes (grátis em beta).
- **Tudo-em-um:** o Doctoralia Practice (R$ 178) e o nProntu (R$ 79 com 15 transcrições) deixam os R$ 49,90 baratos para quem quer escriba e teleconsulta.
- **Teleconsulta avulsa abaixo de R$ 49,90:** nenhuma nova. Seguem Octa R$ 29,60, Samaris R$ 29,90, Pronto Doutor R$ 29,99, Dr. Minuto R$ 35, Blink R$ 38,90 e LoopMed R$ 39,90 (os dois na 1ª consulta), Teli R$ 39,97 (só chat) e Clicou a partir de R$ 39,90.
- **Secretária por profissional abaixo de R$ 99,90:** sim, e caiu. Gestek R$ 39,90 (só dentro do sistema dela), nProntu R$ 49 pelo número gerenciado (a Aurora no WhatsApp vem no Pro de R$ 179), Luna R$ 69,90, MedLite R$ 89 com o sistema e a Sofia do clina.ai grátis.

## Comoditização

- **ERP com escriba nativo:** a Doctoralia/Feegow passou a incluir o Noa Notes no plano de consultório e no Pro da Feegow (achado 1). A Amplimed anuncia "Amélia IA nativa em todos os planos" no banner da Black, mas a página de consultório ainda chama a transcrição de módulo adicional. Não dá para concluir.
- **Meta, WhatsApp, n8n:** nada grátis novo. **Big tech:** nada de ditado clínico em pt-BR. A Microsoft tem página em pt-BR sobre o Dragon Copilot (2025), sem oferta no Brasil.

## Posicionamento

1. **O plano único de R$ 49,90 com 7 dias grátis sem cartão continua defensável.** O lançamento do Doctoralia Practice a R$ 178 deixa o Calima 3,6 vezes mais barato, e os escribas com cota (nProntu, ByDoctor) cobram mais para dar menos transcrição. A ameaça está nos planos grátis com cota, que já chegaram a psicologia, enfermagem e fisioterapia, mas não ao médico com escriba sem limite. Sugestão: pôr na página de consultório uma comparação objetiva "ilimitado, sem cota de transcrição", sem citar concorrente.
2. **Add-on Secretária por médico: baixar a referência de R$ 79,90 para R$ 59,90 a R$ 69,90/mês, com cota de conversas.** O mercado desceu nesta semana: Gestek R$ 39,90 (300 conversas, só dentro do sistema dela), nProntu R$ 49 pelo número, Luna R$ 69,90, MedLite R$ 89 com o sistema. Os R$ 99,90 só se sustentam se o custo medido no piloto exigir. Nesse caso, a defesa é a integração com agenda, cobrança e sala do Calima. Uma cota de cerca de 300 conversas, como a Gestek e o nProntu, protege a margem.
3. **Profissão menos servida por escriba em pt-BR: enfermagem de consultório.** Isto corrige a recomendação de 14/12, que apontava a fisioterapia: a busca de hoje achou pelo menos 4 produtos dedicados com voz para fisio ([DeFisio](https://defisio.com.br/planos) R$ 129,90, [FisioNotes](https://fisionotes.com/) grátis em beta, [Ania](https://ania.app.br/fisioterapeutas) e [RMED](https://rmed.life/fisioterapeutas)), além dos multiprofissionais. Na enfermagem há o [NurseUp](https://nurseup.com.br/) (grátis até 2 pacientes, depois R$ 79,90) e o [NurseVoice](https://www.nursevoice.com.br/), sem preço. O [Néri IA](https://neri.ia.br/produtos/evolucao-rapida) é hospitalar. A odontologia já tem 2 dedicados com voz e preço (Dentall Pró a partir de R$ 79,90, Argos Dental com plano grátis), e na nutrição a IA vem dentro dos sistemas grandes. O Calima ainda não atende nenhuma dessas profissões. Se abrir uma, a enfermagem é onde há menos concorrência, e é a que está mais perto do plantonista.

## Varredura completa: preços lidos em 21/12/2026

Só as linhas que mudaram ou que foram lidas pela primeira vez. Os outros alvos da tabela de 07/12 e 14/12 foram lidos hoje e estão iguais: iClinic, Shosp, Ninsaúde, Amplimed (preço), Dr. Agenda, clina.ai, MEDC, SimDoctor, Medora, Desler, Pronova, CliniqMais, Greenbook, iazzo, ZenClinic, Clinicorp (só a campanha mudou: "Comece 2027"), Dietbox, WebDiet, DietSystem, PsicoManager, NurseUp, EvoluiFácil, FlowPsi (promoção), Recinto, Serena Notes, Voa, Vokkari, Ordexa, Oi Clinic, Julia, MedWiser, CLINICAPRO, Freed, Secretar.AI, Singulare, AgendaCare, Villo, Hill Odonto, ClinistIA, OneTik Med, WhatsMED, Conexa, Dr. Consulta (segue sem preço), Doctoralia (paciente), Dr. Minuto, Telemedicina 360, Cuidei+, Clicou, LoopMed, Samaris, Blink, Teledoc, THM, Octa, Pronto Doutor e Teli.

| Alvo | Preço lido hoje | URL | Mudou desde 14/12? |
|---|---|---|---|
| **Feegow** | Doctoralia Practice R$ 178 (com impostos) por profissional, com Noa Notes · Pro R$ 407 (2 profissionais) · VIP R$ 509 (2 profissionais) | [feegowclinic.com.br/precos-e-planos](https://feegowclinic.com.br/precos-e-planos) | **Tabela nova** (era R$ 129/199/249) |
| **Doctoralia Pro** | Starter R$ 429 · Plus 529 · VIP 679; Noa Notes R$ 199 à parte; **Practice R$ 178 (novo)** | [pro.doctoralia.com.br/preco](https://pro.doctoralia.com.br/preco) | **Produto novo** |
| **Gestek** | Sistema R$ 119,90 no mensal e R$ 89,90 no anual; **Secretária IA R$ 39,90** (300 conversas) | [gestek.com.br/precos](https://www.gestek.com.br/precos) | **Baixou** (era R$ 99,90) |
| **The SecretárIA** | **Tester R$ 400** · 900 · 1.300 · 2.000 · 3.000 · 4.500 (crédito de uso); 10 dias grátis | [thesecretaria.com/planos](https://thesecretaria.com/planos) | **Plano de entrada novo** |
| **Simples Dental** | Basic R$ 149,90 · Plus 249,90 · Pro 349,90 (com promoção, a partir de R$ 112,42); secretária à parte | [simplesdental.com/planos-e-precos](https://www.simplesdental.com/planos-e-precos) | **Preço publicado** |
| **Theravus** | **Lite R$ 0** (40 pacientes) · PRO R$ 89,90 (1º mês R$ 26,97) · Clínica 159,90 | [theravus.com.br/planos](https://www.theravus.com.br/planos) | **Plano grátis novo** |
| **MindFlow** | R$ 49,90 (20 h) · 89,90 (45 h) · **129,90 (70 h) · 199,90 (140 h)** | [mindflowai.com.br/precos](https://mindflowai.com.br/precos) | **Dois planos novos** |
| Darwin Saúde | **Gratuito R$ 0 (sem IA)** · Pro R$ 117 · Pro + IA 197 | [darwinsaude.com.br/precos](https://darwinsaude.com.br/precos/) | Plano grátis novo no registro |
| VoicIA | Profissional R$ 197 no anual · **Clínica R$ 297 por acesso (mínimo 2)** | [voicia.com.br/precos](https://voicia.com.br/precos/) | Plano Clínica registrado |
| Escriba Médico | R$ 97/mês ou R$ 997/ano; teste de 7 dias | [escribamedico.com.br](https://escribamedico.com.br/) | Teste talvez encurtado (antes 15 dias, segundo terceiro) |
| nProntu | Essencial R$ 79 (15 transcrições) · Pro 179 (60, Aurora no WhatsApp) · Clínica R$ 149 por profissional · WhatsApp gerenciado R$ 49 | [nprontu.com.br/planos](https://nprontu.com.br/planos) | Novo alvo |
| MedLite | Profissional a partir de R$ 89 por profissional, com IA no WhatsApp; teste com cartão | [medlite.com.br](https://www.medlite.com.br/secretaria-virtual-whatsapp/) | Novo alvo |
| ByDoctor | Consultório R$ 147 (12 transcrições) · Clínica 347 · Clínica+ 747 | [bydoctor.com.br/precos](https://bydoctor.com.br/precos) | Igual a 13/12 |
| ProDoctor | Cloud a partir de R$ 135 · +Clínica 215 · +Corp 390; transcrição como adicional | [prodoctor.net/precos](https://prodoctor.net/precos/) | Primeiro registro na tabela |
| DeFisio | R$ 129,90 (108,25 no anual); Equipe R$ 109,90 por profissional; Fundadores R$ 69 | [defisio.com.br/planos](https://defisio.com.br/planos) | Novo alvo (fisioterapia) |
| Dentall Pró | R$ 79,90 · 129,90 · 169,90; 15 dias grátis sem cartão | [dentallpro.com.br](https://dentallpro.com.br/) | Novo alvo (odontologia) |
| Einstein Conecta | não abriu (acesso negado, também na reserva) | — | — |
| Heidi, Nabla, Abridge, Suki, Dragon Copilot | não público; Nabla /pricing em 404; nenhum com oferta no Brasil | — | — |

---
Checado hoje: 12 buscas (prontuário com IA, PL da IA, secretária no WhatsApp, CFM, escribas e rodadas, Meta/WhatsApp, teleconsulta avulsa, outras profissões, Anvisa/ANPD, nProntu) e cerca de 110 páginas (cerca de 100 na varredura, feita por 3 subagentes, mais nProntu, Feegow, Doctoralia Practice, Gestek e a matéria do PL), com 9 prints.

Vistos sem novidade ou já registrados: Telepatia (reportagem nova do Estadão e do AI Brasil, sem fato novo além da rodada já registrada; a IA dela sugere diagnóstico), MedGemma 2, Rabi, HiDoctor, Santé, SmartDoctor, Dr. Assistente, Life Up, ByDoctor (página de transcrição), Cloudia, Syntia, MEDX, usesecretariaia, OneTik Med (agora com páginas "só a secretária" por especialidade, preço igual), ClickSaúde, Consultar Médico, Dr. Central e Doutor Chamada. Novos sem preço ou fora do foco: Cianci (secretária, desde R$ 247 com implantação), secretariavirtual.ai (R$ 499,99), Agência do Médico + Clinic In Flow, Nutri.ai, Cibus, Dietitian, Argos Dental, Doutor Script, vitanote.ai e SPIRITT.

Reserva: 3 páginas precisaram do Firecrawl (Einstein Conecta, que falhou também lá, Pronto Doutor e Nabla, em 404). A cota de nuvem do agente web acabou durante a varredura, e os buscadores Brave e Google dele ficaram suspensos por excesso de pedidos no fim. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **nProntu** ([nprontu.com.br](https://nprontu.com.br/)), cobertura **parcial**. Li página inicial, planos, médico, sobre, termos de uso e LGPD, e tirei 3 prints. Não há central de ajuda, changelog nem app nas lojas, e não vi nenhuma tela real do produto. Ficha em `Pesquisas/Concorrencia/fichas/nprontu.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-032 | Importar pacientes de uma planilha (CSV do sistema anterior), lida e cifrada no aparelho com a DEK, com conferência das colunas e prévia antes de salvar; o histórico clínico não vem | função | [iClinic, documentação de importação](https://docs.iclinic.com.br/patients.html) (documentada); [nProntu](https://nprontu.com.br/) (só anunciada) | não tem: a ficha só nasce no cadastro manual (`public/js/pacientes-ui.js`), e a planilha só sai (`public/js/admin-pacientes.js`, `public/js/pacientes-export.js`) | 5 (1+1+3) | Pequeno a Médio; não depende da Apple |

Evidência nova sem mudar a nota (o nProntu só anuncia, então não conta para o mercado): S-004 (transcrição com consentimento revogável), S-001 (pré-consulta por link), S-016 (PHQ-9, GAD-7 e mais 29 triagens), S-030 (vitais e exames em gráfico) e S-006, que segue a confirmar (interações e alergia na receita). Ficaram fora: os agentes "consultor clínico" e "plano terapêutico" e a Guarda de Contradições (apoio à decisão, a mesma razão da retirada da "Sugestão IA" em 30/09; o `PRODUCT.md` também rejeita chatbot), a leitura de laudo por IA (família da S-003, travada), as medidas por foto (fora do público e perto da Anvisa), Memed, NFS-e e Receita Saúde (o Calima já tem receita própria; financeiro de consultório tem cara de ERP) e as tarefas de casa do paciente (só fariam sentido no piloto de psicologia).

**Design:** não deu para ver o app: o site só tem fotos de banco e uma lista estática da "nota da consulta". A página de venda é bem organizada por profissão, e o celular abre com dois botões grandes e "14 dias grátis, sem cartão" ([print](https://agente.cassiogon.tech/prints/028efc339b0bec682192387f302d0851.jpg)). Pesam contra a equipe de 8 agentes com nome e rosto, que é o chatbot que o `PRODUCT.md` rejeita, as cotas em quase tudo e um "−55%" sobre um preço cheio que não aparece em lugar nenhum.

**Vale criar conta?** Não. Os termos, atualizados hoje, proíbem usar a conta para análise competitiva ("mapear telas, funcionalidades, fluxos ou rotas… para reproduzi-los ou compará-los"), além de scraping e engenharia reversa ([termos, 3.3](https://nprontu.com.br/termos-uso)). O teste não pede cartão, mas exige registro ativo no conselho.

