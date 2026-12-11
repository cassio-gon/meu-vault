---
title: Vigia de Concorrência — 2026-12-11
date: 2026-12-11
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Prontuário Verde (novo no vigia):** sistema de clínica da OVYVA (Porto Alegre), forte em odontologia e estética, que agora se vende também para clínica médica com "Evoluções por IA", teleconsulta ilimitada e conector MCP para ChatGPT e Claude. Preço não público (só por demonstração).
- Não pressiona o Calima no preço nem no público: é ERP de clínica, cobra pela clínica e não pelo médico.
- **Mudança no próprio Calima (código de 10/12):** a Sugestão IA (CID, hipótese, conduta) voltou no site e no Android, fora do iPhone (`docs/superpowers/specs/2026-12-10-sugestao-ia-volta-design.md`). O prompt deste vigia ainda a dá como retirada; o código vence.
- Fora isso, sem mudança relevante desde 2026-12-10 (CFM, Anvisa, ANPD, Meta, teleconsulta avulsa e escribas globais sem novidade).
- **Estudo do dia: Prontuário Verde** (cobertura parcial; ajuda pública detalhada, evolução por IA só na página de venda). Sem sugestão de nota 8 ou mais; a nova com nota é a S-023 (nota 4, lista de antecipação no portal) e a S-022 (Secretária se apresentar como IA) ficou a confirmar.

> Comparado com o relatório de **2026-12-10**. **Varredura completa:** não (sexta-feira; a última completa foi em 07/12). Só as páginas de quem apareceu no noticiário foram reabertas.
> Calima conferido no repo (`origin/main` `868d767`): R$ 49,90 no site, `VENDAVEIS = ['staff']`, teste com 10 prontuários por dia. Commits de 05/12 a 10/12: conta de formando, cupom de indicação (50% na 1ª mensalidade do convidado) e a volta da Sugestão IA fora do iPhone.

## Achados

1. **Prontuário Verde entra no vigia: ERP de clínica com "Evoluções por IA", teleconsulta ilimitada e MCP para ChatGPT e Claude.** Produto da OVYVA (Porto Alegre e Miami), no ar desde 2019, que diz ter mais de 35 mil profissionais, a maioria em odontologia e estética, e agora tem página própria para clínica médica. Promete cinco "agentes de IA": vendas e agendamento no WhatsApp (por voz e texto), "Copiloto do Profissional" (comandos de voz no WhatsApp para agenda, bloqueios e resumo do prontuário), financeiro (lança nota por foto), planejador de tratamento e evoluções escritas a partir da conversa da consulta. Teleconsulta e assinatura digital ilimitadas, usuários ilimitados, cobrança por clínica e não por profissional. Os três planos (Conectado, Inteligência, Venda+) têm "valores sob medida", só por demonstração. App na App Store e no Google Play. Fonte: [Prontuário Verde, página inicial](https://www.prontuarioverde.com.br/), [para clínica médica](https://www.prontuarioverde.com.br/medicina/) e [planos](https://www.prontuarioverde.com.br/planos/), lidas em 11/12/2026. Tudo isso é página de venda (só anunciado).
   - **E daí pro Calima:** mais um ERP com escriba embutido e conector MCP; não disputa o plantonista nem o médico sozinho de R$ 49,90, mas reforça que "escreve a evolução" virou item de catálogo de sistema de clínica.
   ![Prontuário Verde, página para clínica médica no celular](https://agente.cassiogon.tech/prints/6facc6d126df779738ce74c8675944b7.jpg)

## Regulação

- **CFM:** nada novo. Matérias de 09 e 10/12 ([Cada Minuto](https://www.cadaminuto.com.br/noticia/2026/12/10/medico-pode-usar-inteligencia-artificial-durante-a-consulta-veja-o-que-preve-a-regra-do-cfm), [A Fina Menina](https://afinamenina.com.br/2026/12/09/uso-de-inteligencia-artificial-na-decisao-medica-passa-a-constar-do-prontuario/)) repetem a 2.454/2026: registrar no prontuário o uso de IA de apoio à decisão e o direito do paciente de saber e recusar. Isso passa a valer para o Calima de novo com a volta da Sugestão IA; o código já grava a frase de registro no rodapé quando o médico usa a sugestão (spec de 10/12, seção 2).
- **Anvisa, ANPD, CFP, CFN, CFO, COFFITO, Cofen:** nada novo.
- **Meta/WhatsApp:** nada novo (guias repetem a cobrança por mensagem e as mensagens de serviço cobradas desde 01/10).

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** sem mudança desde 10/12.
- **Tudo-em-um:** Prontuário Verde não publica preço; nada novo que deixe os R$ 49,90 caros.
- **Teleconsulta ao paciente:** sem mudança (Teledoc e THM a R$ 49,90, LoopMed a R$ 39,90 na 1ª consulta por chat, já registrados).
- **Secretária por profissional:** nada novo abaixo de R$ 99,90.

## Comoditização

- **ERP com escriba nativo:** Prontuário Verde (achado 1) põe "Evoluções por IA" e "Evolução por voz" na tabela de planos.
- **Big tech, Meta, n8n:** nada novo em pt-BR.

## Posicionamento

Sem mudança de recomendação sobre preço e público. Um ponto para o Cássio: com a Sugestão IA de volta no site e no Android, o argumento "não sugerimos diagnóstico" deixa de valer fora do iPhone; textos de venda que comparam o Calima com quem sugere CID (iClinic, Voa) precisam seguir o código de 10/12.

---
Checado hoje: 10 buscas (prontuário com IA, secretária no WhatsApp, CFM, rodadas, Telepatia, escribas nacionais, teleconsulta avulsa, Meta/WhatsApp, outras profissões, escribas globais) e 3 páginas do Prontuário Verde lidas, com 1 print.

Vistos sem novidade ou fora do foco: Suridata (saúde suplementar, registrada em 09/12), Skedia, Telepatia (rodada de junho, já registrada), Agentes Clinicorp IA, Syntia, Clara, Cloudia, Clinia, usesecretariaia, Klinity, CLINICAPRO, Ordexa (artigo sobre a CFM 2.454), ClinicSuite, SmartDoctor, HiDoctor, Clinu (já registrados); NeuralNet e Laudário (clínica de imagem, fora do foco); Teledoc, THM, LoopMed, Olá Doutor, Consultar Médico, Médico Online, Click Saúde (preços iguais aos já registrados), Dr. Central (assinatura familiar, fora do foco).

Reserva: nenhuma página precisou de reserva; tudo veio pelo agente web. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **Prontuário Verde** ([prontuarioverde.com.br](https://www.prontuarioverde.com.br/)), cobertura **parcial** (página inicial, medicina, planos, termos inteiros, 6 artigos da central de ajuda, App Store e Google Play; a evolução por IA não aparece na ajuda e os prints da ajuda foram barrados por CAPTCHA, não contornado). Ficha em `Pesquisas/Concorrencia/fichas/prontuario-verde.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-023 (nova) | Lista de antecipação no portal: quem tem consulta marcada pede aviso por e-mail se abrir horário antes com o mesmo médico; o primeiro que confirmar fica com a vaga | função | [Prontuário Verde, ajuda: Agenda](https://centraldeajuda.prontuarioverde.com.br/agenda/agenda-tudo-o-que-voce-precisa-saber/) (documentada); [RXSync](https://rxsync.com.br/) (só anunciada, não conta) | não tem (só a fila da sala de espera em `server/routes/consulta-link.js` e a grade em `public/js/portal/portal-agendar.js`) | 4 (1+1+2) | Médio; não depende da Apple |
| S-022 (nova, a confirmar) | A Secretária IA se apresenta como IA na primeira mensagem, diz como pedir uma pessoa e responde "sim" a "é IA?" | design | [Prontuário Verde, ajuda: OVYVA IA](https://centraldeajuda.prontuarioverde.com.br/relacionamento-com-o-paciente/o-que-e-a-ovyva-ia-e-o-que-ela-faz/) (documentada: toda mensagem assina "Sou a OVYVA, uma inteligência artificial") | a confirmar: os modelos da workstation `Secretaria_IA` (claude-config) mandam responder só "Sou a secretária virtual…"; falta ver o prompt em produção no n8n e se alguma regra exige a apresentação | — | Pequeno (texto do prompt) |

Evidência nova sem mudar a nota: S-004 (evolução pela conversa da consulta), S-001 (anamnese online) e S-021 (MCP para ChatGPT e Claude, travada), todas só anunciadas no Prontuário Verde.

Ficaram só na ficha: consentimento do paciente sobre a evolução por WhatsApp (pouco valor para o plantonista; aviso ao paciente seria por WhatsApp); "Copiloto do Profissional" no WhatsApp (esbarra no invariante 2, mesma família da S-021); C1 digital pelo SNCR (já está nas pendências); financeiro, estoque, convênios, CRM e campanhas (cara de ERP, fora do `PRODUCT.md`); correção vinculada da evolução, rechamada e aviso de chegada (o Calima já tem).

**Para o Cássio, por causa do código de 10/12:** com a Sugestão IA de volta no site e no Android, a S-003 (análise de exame por IA) continua travada pela regra deste vigia (Anvisa e Apple), mas o motivo escrito nela ("o mesmo que tirou a Sugestão IA") deixou de descrever o produto fora do iPhone. Se quiser reavaliar a S-003, a S-006 e a S-009 à luz dessa decisão, é decisão sua; o vigia não muda status.

**Design:** a ajuda é o ponto forte: regras escritas e com tela sobre o que a IA faz (não inventa horário, marca o que agendou, se identifica como IA) e um prontuário com trilha de auditoria (inativar com motivo, correção ligada à original). O ponto fraco é o tamanho: atendimento clínico dividido com orçamento, recebimento e CRM, e apps com nota 3,7 a 3,9 e queixas de "nada intuitivo". A tela da evolução por IA não foi vista.

**Vale criar conta?** Não: o teste começa por demonstração com vendas, e os termos proíbem o uso "para fins de análise competitiva" e robôs de coleta.
