---
title: Vigia de Concorrência — 2026-12-19
date: 2026-12-19
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Solara Health, escriba novo para médico:** escuta a consulta, usa o celular como microfone (pareado por QR, sem app) e gera anamnese, evolução e documentos. Custa R$ 249/mês (R$ 233 no anual), com 7 dias grátis sem cartão. Tem um "copilot" que sugere diagnósticos diferenciais.
- **Consultório Live cobra a transcrição por minuto:** R$ 0,03 por minuto de áudio (R$ 1,80 por hora), por cima do plano a partir de R$ 73/mês (anual).
- Marco Legal da IA: a votação na Câmara segue marcada para segunda, 21/12. Nenhum preço dos alvos mudou (não houve varredura completa).
- **Estudo do dia: Prontus.ai** (cobertura parcial: as telas não abriram). Prontuário pessoal do paciente, com painel pago de R$ 200/mês para o médico. Não é escriba. Melhor sugestão nova: **S-029 (nota 5)**, o paciente envia exames pelo portal antes da consulta, cifrados para o médico e sem leitura por IA.

> Comparado com o relatório de **2026-12-18**. **Varredura completa:** não (sábado; a última foi em 14/12, há 5 dias).
> Calima conferido no repo (`origin/main` `9e33c60`): `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com default 4990, teste com 10 por dia. Desde o último relatório entrou a disponibilidade do médico editável no app, lida pelo portal e pela secretária (#11, 18/12).

## Achados

1. **Solara Health: escriba que usa o celular como microfone e cobra R$ 249/mês.** É um escriba clínico para médicos brasileiros, no navegador. Escuta a consulta, separa a fala do médico da do paciente e devolve anamnese, evolução, receita (inclusive B, A e C1), atestado, encaminhamento e laudo para revisar e assinar com ICP-Brasil. O celular na mesa vira microfone: o médico escaneia um QR no computador, confirma um código de 4 dígitos nos dois aparelhos, e a transcrição aparece no PC. Diz gravar offline e sincronizar depois, descartar o áudio e ter termo de consentimento que o paciente assina no celular. Custa R$ 249/mês por usuário (R$ 233 no anual), com 7 dias grátis sem cartão; o cadastro pede CRM. Também vende um "Copilot clínico" que sugere diagnósticos diferenciais, sinais de alerta e interações. Os números da página (8.400+ médicos, 2,4 milhões de consultas) e os selos (ISO 27001, SOC 2, logos de hospitais) não foram conferidos. Fonte: [solara.doctor](https://solara.doctor/), lido em 19/12/2026 (só página de venda: só anunciada).
   - **E daí pro Calima:** custa 5 vezes os R$ 49,90 e vende escuta da consulta presencial, que o Calima ainda não tem (S-004). O "copilot" com diagnóstico diferencial é o tipo de função que tirou a Sugestão IA do Calima. O celular como microfone do computador é uma ideia de fluxo que vale olhar junto da S-004.

![Solara Health, página inicial no celular](https://agente.cassiogon.tech/prints/aba4188fa2a41dff1dbacacabbac3e21.jpg)

2. **Consultório Live: transcrição da consulta por crédito, a R$ 0,03 por minuto.** O sistema (agenda, prontuário, teleconsulta ilimitada, app iOS e Android) custa a partir de R$ 73/mês para 1 usuário, em licença anual que pode ser dividida em 12 vezes. A transcrição com IA é à parte: R$ 0,03 por minuto de áudio (R$ 0,90 por 30 minutos e R$ 1,80 por hora), com saldo e extrato no sistema. Grava a consulta presencial e a teleconsulta, organiza o relato, deixa revisar e aprovar antes de ir para a evolução, e também resume o histórico do paciente. A página pede que o médico avise o paciente da gravação. Fontes: [transcrição por IA](https://www.consultorio.live/transcricao-por-ia/) e [planos](https://www.consultorio.live/comprar/), lidos em 19/12/2026 (a página mostra telas do produto: vista em tela, no site).
   - **E daí pro Calima:** um médico com 100 consultas de 15 minutos por mês gastaria uns R$ 45 de transcrição, fora os R$ 73 do plano. O Calima segue mais barato e com ditado ilimitado, mas o "pague o que usar" é um formato que pode aparecer em concorrente mais barato.

## Regulação

- **Marco Legal da IA (PL 2.338/2023):** a votação segue para segunda, 21/12, por acordo entre Hugo Motta e Davi Alcolumbre, às vésperas do recesso ([Rede Onda Digital, 19/12](https://redeondadigital.com.br/politica/camara-adia-votacao-do-marco-legal-da-ia-para-segunda-feira)). Especialistas criticam a troca da governança da ANPD pelo conselho interministerial ([Mobile Time, 19/12](https://www.mobiletime.com.br/noticias/19/12/2026/marco-legal-da-ia-espec-2/)). O resto já estava no relatório de 18/12.
- **CFM, Anvisa, ANPD (fora o PL), CFP, CFN, CFO, COFFITO, Cofen, App Store e Meta/WhatsApp:** nada novo desde 18/12. O código de ética novo do Cofen e o processo do Cade contra a Meta já estavam registrados.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** nenhum novo. A Solara (R$ 249) fica bem acima. O Consultório Live dá R$ 73 + uns R$ 1,80 por hora de áudio.
- **Teleconsulta avulsa:** sem caso novo (Clicou Consulta, Telemedicina 360, Dr. Minuto, Doutor Chamada e Teledoc já registrados).
- **Secretária por profissional:** sem mudança.

## Comoditização

- **ERP com escriba nativo:** o Consultório Live vende a transcrição como crédito dentro do sistema, sem parceiro (achado 2). **Big tech:** a Apple lançou o app Saúde redesenhado no iOS 27.3 (14/12), com análises do Apple Intelligence e em português, mas é para o próprio usuário, não ditado clínico ([Apple Newsroom](https://www.apple.com/newsroom/2026/12/the-redesigned-apple-health-app-is-now-available/)). O MedGemma 2 já estava registrado.

## Posicionamento

Sem mudança de recomendação.

---
Checado hoje: 13 buscas (prontuário com IA, secretária no WhatsApp, PL de IA, novidades de Voa, iClinic, Doctoralia, Feegow e Amplimed, escribas globais, Meta e WhatsApp, outras profissões, teleconsulta avulsa, conselhos e Anvisa, rodadas de investimento, escriba novo, App Store) e 5 páginas lidas (Solara, Support Health, 2 do Consultório Live e o mapa da Solara).

Vistos sem novidade ou já registrados: Voa (plugin no Codex), Aria, Clinia, Cloudia, Sinthoma, Klinity, ByDoctor, RMED, Suridata, MedGemma 2 e o e-SUS APS. Fora do escopo ou sem relação: Support Health (ERP de clínica de medicina integrativa; diz ter transcrição que sugere hipótese e prescrição, preço só por demonstração), Wublo e Sendora (automação genérica de WhatsApp) e a plataforma de receitas ilustradas do SUS.

Reserva: nenhuma página na Parte A. Na Parte B, 2 prints vieram do Firecrawl porque o agente web falhou neles; nenhuma página de texto precisou de reserva. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **Prontus.ai** ([prontus.ai](https://prontus.ai/)), cobertura **parcial**. Li o site inteiro (7 páginas no sitemap), os termos, as duas políticas de privacidade (a do site e a ligada nas lojas) e as páginas da App Store e do Google Play. As imagens das telas não abriram. Ficha em `Pesquisas/Concorrencia/fichas/prontus-ai.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-029 | O paciente envia exame (PDF ou foto) pelo portal antes da consulta, cifrado para o médico e marcado na ficha como "enviado pelo paciente"; nenhuma IA lê, resume ou compara | função | [Prontus.ai, Google Play](https://play.google.com/store/apps/details?id=com.fraktal.prontus) e [notas da versão 1.1.9](https://apps.apple.com/br/app/prontus/id6760715818) (documentada) | tem em parte: foto só com a teleconsulta em andamento (`server/routes/portal-fotos.js`, `public/js/portal/portal-foto.js`) | 5 (2+1+2) | Médio |
| S-002 | Dependentes no portal do paciente (mudou a nota) | função | [iazzo, notas da versão 2.0.1](https://apps.apple.com/br/app/iazzo/id6760678662) e agora [Prontus.ai, notas das versões 1.2.1 e 1.2.2](https://apps.apple.com/br/app/prontus/id6760715818) (as duas documentadas) | não tem: uma conta por pessoa (`public/js/portal/portal-auth.js`) | 6 (2+2+2), antes 5 | Grande |

Evidências novas sem mudar a nota: S-001, a pré-anamnese (só anunciada), e S-003 (travada), a comparação de exames com "alertas" por IA (só anunciada). Ficaram fora: o prontuário mantido pelo paciente, o chat e o áudio do paciente e o resumo por QR, porque mudam o público do Calima; o painel de estatísticas, porque é cara de SaaS; e a confirmação por WhatsApp, porque usaria modelo pago da Meta.

**Design:** não deu para ver o produto. As telas oficiais existem, mas não abriram nesta sessão. O site é limpo, mas tem contadores zerados sem JavaScript. A política de privacidade ligada nas lojas (Supabase nos EUA, documentos enviados ao Google Gemini) contradiz o "não compartilhado com terceiros" declarado no Google Play.

**Vale criar conta?** Não. O material público já mostra que não é escriba e que o foco é o paciente. O que falta são as telas, e elas não mudam o encaixe.
