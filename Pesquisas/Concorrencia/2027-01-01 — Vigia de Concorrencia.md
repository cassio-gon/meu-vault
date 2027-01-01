---
title: Vigia de Concorrência — 2027-01-01
date: 2027-01-01
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Sem mudança relevante desde 2026-12-31.** Feriado: nenhum lançamento, preço novo ou rodada nos alvos.
- Regulação igual: só artigos repetindo a CFM 2.454 e o P&R de SaMD da Anvisa (24/12); nada novo da Meta.
- Varredura completa foi em 29/12; hoje não houve preço a reabrir.
- **Estudo do dia: Doctte** (cobertura parcial): ERP de clínica com escriba por voz em cotas (300 min no Pro de R$ 150), telas reais vistas no tutorial. Nenhuma sugestão de nota alta; a nova é a S-045, seguir só no áudio quando a conexão da teleconsulta piora (nota 6). A S-041, escolher o microfone do ditado, subiu de 4 para 5.

> Comparado com o relatório de **2026-12-31**. **Varredura completa:** não (a última foi em 29/12; a próxima vence na segunda, 04/01). Calima conferido no repo: `origin/main` ainda em `b07613f`, sem commit novo; `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com padrão 4990.

## Achados

Nenhum achado hoje.

## Regulação

- **CFM:** nada novo; só guias e artigos sobre a 2.454 ([lisebrandingpessoal](https://lisebrandingpessoal.com.br/blog/ia-para-medicos/), há ~2 dias).
- **Anvisa / ANPD:** só repercussão do P&R de SaMD de 24/12, já registrado ([O Fluminense](https://www.ofluminense.com.br/anvisa-software-dispositivo-medico-inteligencia-artificial-orientacoes-2026/), há ~6 dias). A ANPD publicou um radar tecnológico sobre ataques cibernéticos, sem regra nova para saúde ([ANPD](https://www.gov.br/anpd/pt-br/assuntos/noticias/em-meio-ao-aumento-de-incidentes-de-seguranca-anpd-publica-radar-tecnologico-sobre-ataques-ciberneticos), há 4 dias).
- **CFP, CFN, CFO, COFFITO, Cofen, App Store:** nada novo.
- **WhatsApp / Meta:** nada novo; os guias de preço de 2027 repetem a cobrança em reais e a mudança de outubro, já registradas.

## Pressão de preço

Sem mudança. Nenhum prontuário com IA novo abaixo de R$ 49,90. Teleconsulta avulsa: LoopMed (R$ 39,90 na primeira consulta por chat) e Samaris (R$ 29,90 por 15 min) seguem como na tabela de 29/12. Secretária por profissional: nada abaixo do que já estava.

## Comoditização

Sem mudança. Nenhuma big tech lançou ditado clínico em pt-BR; as notícias de big tech da semana são o ataque ao código do Gemini, sem relação.

## Posicionamento

Sem mudança de recomendação.

---
Checado hoje: 13 buscas (prontuário com IA, secretária no WhatsApp, CFM, rodadas, escribas globais em português, Meta/WhatsApp, outras profissões, teleconsulta avulsa, Anvisa/ANPD, big tech, escriba grátis, alvos grandes, odontologia e enfermagem). Vistos e já registrados: CLINICAPRO, Pixeon, iazzo, iClinic IA, HiDoctor, Voa (1 milhão de consultas), Cloudia, Secretária IA, Syntia, The SecretárIA, Clara, topSecretária, MedLite, Julia, ConverZAP, VinCare, UTecnologia, SmartDoctor, Consultório Grátis (Lina), Ordexa (psicologia e nutrição, grátis até 50 pacientes), Consultório Fácil, LoopMed, Doutor Chamada, Teledoc, Samaris, Blink, ClickSaúde, Vem Consulta, THM, Telepatia AI, Scribeberry e Consulta+. Novos sem achado: Novità (planos familiares de telemedicina de uma empresa de home care, a partir de R$ 114,90; não é avulsa) e Cognivolt (escriba global com página em português, sem foco no Brasil).

Reserva: nenhuma página precisou de Firecrawl ou WebFetch. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **Doctte** ([doctte.com](https://www.doctte.com/)), cobertura **parcial**. Li a página inicial com o FAQ, o tutorial do escriba (LiveScribe), o da Telemedicina, o da Sala Médica (truncado no fim), o changelog 1.5, a página de download e os termos de uso inteiros. Vi duas telas reais do app publicadas no tutorial. Não abriram o print do site (verificação de navegador da Vercel, não contornada) nem o changelog 1.4.1 (404). Não li o app do paciente nem a política de privacidade. Ficha em `Pesquisas/Concorrencia/fichas/doctte.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-045 | Seguir só no áudio quando a conexão da teleconsulta piora: junto da frase de conexão ruim, um botão "Desligar minha câmera" ou "Pedir ao paciente para desligar a câmera", conforme o sentido que sofre; nada muda sozinho | design | [Doctte, tutorial da Telemedicina](https://www.doctte.com/tutoriais/telemedicina-integrada-2a-tela-doctte) (documentada: selo "Sinal Baixo" e "Modo Leve", que reduz o vídeo para preservar o áudio) | tem em parte: a frase diz qual sentido sofre (`public/js/tele/tele-conexao.js`) e a câmera desliga à mão (`public/js/tele/tele-controles.js`), sem ligar uma coisa à outra; o comentário do próprio arquivo prevê a ação e pede medir no plantão antes | 6 (2+1+3) | Pequeno; não depende da Apple |
| S-041 | Escolher o microfone do ditado | função | [Doctte, tela real no tutorial](https://www.doctte.com/tutoriais/sala-medica-da-doctte-1-0) ([print](https://agente.cassiogon.tech/prints/ee955f5d41511db7cf242d0ca7ba65ec.jpg)) (vista em tela: caixa "Microfone" na gravação) | tem em parte: só a teleconsulta escolhe (`public/js/tele/tele-previa.js`); o ditado usa o padrão (`public/js/recorder.js`) | 5 (1+1+3), era 4 | Pequeno |

A Doctte entrou só como evidência, sem mudar nota, em S-004 (escuta da consulta inteira com modal de consentimento, documentada), S-038 (remarcar em lote, só anunciada), S-021 (servidor MCP, documentada; segue travada) e S-006 (alertas de interação e alergia, só em texto; segue a confirmar).

Ficaram fora: pausar a escuta e notas digitadas junto (o Calima já tem: ditado em partes e transcrição editável), consulta por demanda (o portal já tem "Consulta agora"), secretária que confirma ao pagar (a Secretária IA já cobra antes), copiloto com hipóteses e prescrição sugerida por IA (esbarram na retirada da Sugestão IA em 30/09), gravação da teleconsulta na nuvem (o Calima não guarda áudio), segunda tela e atendimento conjunto com técnico (o Calima é do celular do plantonista), financeiro, TISS, estoque, TV e anúncios (cara de ERP).

**Design:** as telas reais mostram uma Sala Médica de computador em três colunas, com o painel "Consulta ao Vivo" à direita e uma lista de "fatos detectados" em que cada item diz para qual campo vai e pede Adicionar ou dispensar ([print](https://agente.cassiogon.tech/prints/94977e3a34319951afe9a82a57c6eb76.jpg)): bom para saber de onde vem cada coisa. O contra é a densidade: dezenas de botões e módulos de odontologia e nutrição na barra de uma consulta de cardiologia, e um copiloto que escreve hipóteses diagnósticas. Não há versão de celular para o profissional (só PWA "para computador e tablet").

**Vale criar conta?** Não. O escriba e a revisão aparecem nas telas do tutorial. Para registro: 14 dias sem cartão; o primeiro acesso pede declaração de categoria (CRM, Coren ou gestor) e dados verídicos; os termos proíbem engenharia reversa e acesso automatizado não autorizado, e não falam de uso por concorrente.

Parte B: 8 páginas e imagens lidas no agente web, nenhuma na reserva. Nenhuma página tentou dar ordens.
