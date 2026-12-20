---
title: Vigia de Concorrência — 2026-12-20
date: 2026-12-20
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Escriba para psicólogo já custa menos que o Calima:** o FlowPsi cobra R$ 49,90/mês (R$ 39,90 no anual), com 40 h de transcrição por mês, e faz o 1º mês por R$ 4,99 até 26/12. O MindFlow cobra R$ 49,90 por 20 h de sessão gravada.
- **Teli, teleconsulta 24 h direto ao paciente:** chat com médico a R$ 39,97, áudio a R$ 69,97 e vídeo a R$ 99,97. Uma IA faz a triagem por chat antes de o médico entrar, e o atendimento também roda inteiro no WhatsApp.
- Marco Legal da IA: a votação continua marcada para amanhã, segunda 21/12. Nenhum preço dos alvos mudou (hoje não houve varredura completa).
- **Estudo do dia: Solara Health** (cobertura parcial: só a página de venda, sem app real e sem termos publicados). Nenhuma sugestão nova forte: as duas novas têm nota 3 (gráfico de sinais vitais na ficha e celular como microfone do computador). A Solara entrou como evidência em S-004, S-010, S-020 e S-006.

> Comparado com o relatório de **2026-12-19**. **Varredura completa:** não (domingo; a última foi em 14/12, há 6 dias).
> Calima conferido no repo (`origin/main` `70d2781`): `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com padrão 4990. Desde o último relatório entraram o e-mail de resumo ao paciente (#13) e um conserto no detalhe do atendimento (#14).

## Achados

1. **FlowPsi e MindFlow: escriba de sessão para psicólogo por R$ 39,90 a R$ 49,90.** O FlowPsi tem plano único com tudo incluso: R$ 49,90 no mensal, R$ 44,90 no semestral e R$ 39,90/mês no anual. Até 26/12, o 1º mês sai por R$ 4,99. Inclui sala de vídeo própria com 40 h de transcrição por mês (há pacotes extras de 15, 40 e 100 h), ditado, prontuário com IA no "padrão CFP", escalas GAD-7, PHQ-9 e DASS-21 por link, lembretes e cobrança pelo WhatsApp do próprio psicólogo (beta, conectado por QR Code) e uma assistente no WhatsApp. São 7 dias grátis sem cartão. O MindFlow começa em R$ 49,90 por 20 h de sessão gravada (cerca de 24 sessões), com R$ 89,90 por até 45 h, transcrição ao vivo e a secretária Mia. Oferece 10 h grátis por 14 dias, sem cartão, e conector para o Claude e o ChatGPT. Fontes: [flowpsi.com.br](https://flowpsi.com.br/#planos) e [mindflowai.com.br](https://mindflowai.com.br/#planos), lidos em 20/12/2026 (só página de venda: só anunciados).
   - **E daí pro Calima:** a psicologia, hoje em piloto no Calima, já tem escriba com gravação da sessão e teleconsulta pelo mesmo preço ou menos. Para abrir a psicologia ao público, os R$ 49,90 já não diferenciam: o argumento tem de ser outro (privacidade, nome cifrado no aparelho).

![FlowPsi no celular, com a oferta de Natal](https://agente.cassiogon.tech/prints/b849a6309b590a2960ab41642ef0493a.jpg)

2. **Teli: consulta médica 24 h por R$ 39,97 (chat), com triagem por IA e atendimento pelo WhatsApp.** O paciente entra com a conta Google ou o e-mail, escolhe chat, áudio ou vídeo, paga por Pix ou cartão e entra na fila. No chat, a IA "Sid" se apresenta como IA, faz até cinco perguntas, pergunta sempre sobre alergia e avisa o médico em sinal de gravidade. Pelo WhatsApp: chat a R$ 39,97, áudio a R$ 69,97 e vídeo a R$ 99,97. A página diz que a mediana de espera é de 0,1 min (em 11.452 consultas), que a nota no Google é 4,8 e que o fluxo foi testado com leitor de tela (NVDA). Esses números não foram conferidos. Fonte: [teli.app.br](https://teli.app.br/), lido em 20/12/2026 (página de venda e tela de cadastro: só anunciada).
   - **E daí pro Calima:** a teleconsulta avulsa do Calima (R$ 49,90, por vídeo) fica entre o chat (R$ 39,97) e o vídeo (R$ 99,97) da Teli. Em vídeo, o Calima é mais barato. O pronto-atendimento 24 h com fila é outro modelo, e o Calima não tem plantão de médicos.

![Teli, tela de entrada no celular](https://agente.cassiogon.tech/prints/fb53b175ac1a822501cf367f2515332f.jpg)

## Regulação

- **Marco Legal da IA (PL 2.338/2023):** segue para votação na Câmara e no Senado amanhã, 21/12 ([Diolinux, 19/12](https://diolinux.com.br/noticias/marco-legal-da-ia-camara.html)). Setores produtivos e startups criticam a votação direto no Plenário ([AbraCloud, 20/12](https://abracloud.com.br/o-pl-da-ia-pune-a-startup-pelo-que-ela-nunca-fez/)). Sem fato novo além do que estava em 18 e 19/12.
- **CFM, Anvisa, ANPD, CFP, CFN, CFO, COFFITO, Cofen, App Store e Meta/WhatsApp:** nada novo desde 19/12. A cobrança das mensagens de serviço desde 01/10/2026 e o processo do Cade contra a Meta já estavam registrados.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** sim, na psicologia. O FlowPsi custa R$ 39,90/mês no anual e R$ 44,90 no semestral, com transcrição de 40 h (achado 1). Para médico, nenhum caso novo.
- **Teleconsulta avulsa abaixo de R$ 49,90:** a Teli cobra R$ 39,97, mas só por chat. O vídeo custa R$ 99,97 (achado 2).
- **Secretária por profissional:** sem preço novo. O FlowPsi inclui a assistente no WhatsApp nos R$ 49,90, mas ela atende o próprio psicólogo (agenda pelo chat), não o paciente. A Mia, do MindFlow, faz o mesmo, a partir de R$ 89,90.

## Comoditização

- **ERP com escriba nativo:** na psicologia, o escriba virou item de série nos sistemas pequenos (FlowPsi, MindFlow e, já registrados, PsicoManager, Psipront, HumanTrack e Plenne). **Big tech:** nada novo em pt-BR (o MedGemma 2 já estava registrado).

## Posicionamento

Muda a recomendação (c), sobre a profissão menos servida. A psicologia **não** está mal servida: já existem pelo menos seis escribas em pt-BR, alguns abaixo de R$ 49,90. Se o Calima for abrir uma segunda profissão ao público, convém olhar primeiro a nutrição, a fisioterapia ou a enfermagem, conferindo antes a oferta de cada uma na próxima varredura completa (segunda, 21/12). (a) e (b): sem mudança.

---
Checado hoje: 7 buscas (prontuário com IA, escriba, secretária no WhatsApp, PL da IA, psicologia, teleconsulta avulsa, Meta e WhatsApp) e 6 páginas lidas (Teli, MindFlow, FlowPsi e 3 prints).

Vistos sem novidade ou já registrados: Cloudia, Syntia, Clara, The SecretárIA, Secretária IA (usesecretariaia), OneTik Med, Medora, ByDoctor, Voa, iClinic, PsicoManager (resumo da sessão), HumanTrack, Plenne, Psipront, Santé Sistemas, Ouro Verde, Conexa, MedGemma 2, e-SUS APS 6.0 e o piloto de IA no Ceará. Sem conferir: Corpora e Sintropia (psicologia) e TelemedSim (psiquiatria e psicologia online), que ficam para a varredura de segunda.

Reserva: nenhuma página precisou do Firecrawl. Uma busca no Google pedida ao agente web caiu em CAPTCHA e foi abandonada. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **Solara Health** ([solara.doctor](https://solara.doctor/)), cobertura **parcial**. Li a página inicial inteira, o cadastro e 2 dos 538 artigos de `/recursos`, e tirei 2 prints novos. Não há central de ajuda nem app nas lojas, e os links de termos e privacidade apontam para "#". Ficha em `Pesquisas/Concorrencia/fichas/solara-health.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-030 | Evolução dos sinais vitais na ficha: uma linha por vital com os valores dos atendimentos anteriores, lida no aparelho, sem interpretação | função | [Solara Health, funcionalidades](https://solara.doctor/#funcionalidades) (só anunciada) | tem em parte: a ficha lista os atendimentos (`public/js/paciente-ficha.js`) e os vitais são campos do template (`public/js/template.js`), mas não há gráfico | 3 (1+0+2) | Médio |
| S-031 | Celular como microfone do computador, pareado por QR e código curto; o texto aparece no computador | função | [Solara Health, página inicial](https://solara.doctor/) (só anunciada) | não tem: o ditado usa o microfone do aparelho onde o app está aberto (`public/js/recorder.js`), e não há pareamento em `public/` nem em `server/` | 3 (1+0+2) | Grande |

Evidências novas sem mudar a nota (a Solara só anuncia, então não conta para o mercado): S-004 (escuta da consulta com termo de consentimento no celular do paciente), S-010 (gravação offline), S-020 (rastreabilidade de cada frase) e S-006, que segue sem nota (interações). Ficaram fora: o Copilot com diagnóstico diferencial (é a Sugestão IA que o Calima tirou em 30/09, por causa da Apple e da Anvisa), a posologia sugerida pela IA e o "aprende o seu estilo" (os dois contrariam o invariante 1, de que a IA não inventa dado clínico), o painel de indicadores (cara de SaaS, anti-referência do `PRODUCT.md`) e os lembretes por WhatsApp (modelo pago da Meta). O atestado sem CID sem autorização o Calima já tem (`public/js/atestado-texto.js`).

**Design:** não deu para ver o produto. Todas as "telas" do site são demonstrações animadas, e o fluxo anunciado pede escolher o tipo de documento antes de gravar, um passo a mais que no Calima. O que funciona bem é o cadastro: a primeira tela pergunta "Você é...?" com três cartões grandes (médico, psicólogo, nutricionista) ([print](https://agente.cassiogon.tech/prints/0ba3ce6729f50aa2d52ec62f982c923c.jpg)). Pesam contra a credibilidade: "Agenda disponível em maio" ainda no ar, receita e atestado marcados como "Em breve" ao mesmo tempo que o FAQ diz que existem, e logos e selos sem nenhuma fonte.

**Vale criar conta?** Talvez. Seria a primeira chance de ver por dentro um escriba de consulta para médico (S-004, nota 9). O teste não pede cartão. Pede CRM, "validado na primeira consulta". Não deu para ler os termos: os links de termos e privacidade não levam a página nenhuma.
