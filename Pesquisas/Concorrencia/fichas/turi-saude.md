---
title: Turi Saúde
estudado_em: 2026-12-30
site: https://turisaude.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

# Turi Saúde

## Resumo

Escriba de IA para médico, de São Paulo (TURI SAÚDE LTDA., CNPJ 58.492.690/0001-23), apoiado pelo Google for Startups. Não é prontuário: transcreve a consulta presencial em tempo real, monta a nota por modelo e gera documentos depois da consulta (mais de 100 modelos), para o médico copiar no prontuário que já usa. Tem ainda o "Turi Saúde Lab", com agentes avulsos (resumo de exames e receitas, formulário LME, relatório para o paciente, relatório para plano de saúde, relatório cirúrgico) e o agendamento pelo WhatsApp. Diz atender Colo Saúde (3 clínicas, 25 profissionais), Daktus e Amil Espaço Saúde. Entrou no vigia em 27/12/2026. Só li páginas de venda e os termos: as "telas" do site são montagens de divulgação, não há app nas lojas, central de ajuda nem changelog.

## Público e preço

- Médico autônomo e clínica. O cadastro público pede nome, e-mail, WhatsApp e senha (ou conta Google), **sem CRM** ([cadastro](https://use.turisaude.com.br/signup), vista em tela, 30/12/2026).
- [Planos](https://turisaude.com.br/planos), lidos em 30/12/2026: **Gratuito** com 10 transcrições por mês e só os modelos "Primeira consulta" e "Retorno"; **Pro R$ 249,90/mês** ou **R$ 199,90/mês no anual** (R$ 2.399 à vista), com transcrição ilimitada, modelo de nota próprio, documentos pós-consulta e LME; **Empresas** sob proposta. O FAQ promete 7 dias com tudo liberado, sem cartão. Brinde: microfone de conferência no Pro anual.
- [Lab](https://lab.turisaude.com.br/), lido em 30/12/2026: Gratuito com 5 créditos por mês, **Turi Starter R$ 69,90/mês** (agentes do Lab sem limite, sem transcrição) e Turi Pro R$ 249,90.
- **Os termos contradizem a página de preço** ([termos](https://turisaude.com.br/termos), lidos em 30/12/2026): falam em teste de 30 dias, plano pago só por contrato com o gestor da instituição, pago por boleto, e cadastro "exclusivo para médicos e gestores vinculados a instituições contratantes". Parecem escritos para a venda a clínicas e não atualizados.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Consulta presencial transcrita | Grava a conversa em tempo real e preenche a nota; o médico precisa pedir o consentimento do paciente (o FAQ cita a CFM 2.454) | só anunciada (montagem com cronômetro e "Captando") | [página inicial](https://turisaude.com.br/) e [print da montagem](https://agente.cassiogon.tech/prints/309978790f697fd81c22c37c059eeb7a.jpg), 30/12 | não tem: presencial é por ditado (`public/js/recorder.js`); já é a S-004 (evidência acrescentada) |
| Evolução por ditado | À beira do leito ou entre consultas, o médico dita a evolução, no celular ou no computador | só anunciada | [página inicial](https://turisaude.com.br/), 30/12 | tem: ditado → JSON por campo → texto por código (`public/js/template.js`, `server/lib/prontuario-prompt.js`) |
| Modelos de nota | Grátis: "Primeira consulta" e "Retorno"; no Pro, modelo próprio; seletor "Modelos" acima da nota | só anunciada (montagem) | [planos](https://turisaude.com.br/planos) e [print](https://agente.cassiogon.tech/prints/283e81a030eef8fdd1c219d2035932c1.jpg), 30/12 | tem em parte: seções fixas por modalidade (plantão, telemedicina, ambulatório) em `public/js/template.js` e `public/js/prontuario-secoes.js`, sem modelo do médico. Fora das sugestões: só anunciada |
| Correção de termos médicos | "A IA corrige termos médicos e nomes de remédios" | só anunciada | [página inicial](https://turisaude.com.br/), 30/12 | tem em parte: lista fixa de termos para o Whisper (`WHISPER_CONTEXT_PROMPT` em `server/lib/groq.js`); já é a S-039 (evidência acrescentada) |
| Escolha do microfone e pausa | Na gravação, um seletor mostra o microfone em uso ("Iphone speaker") com a etiqueta "Captando", botão de pausa e de parar; brinde de microfone de conferência | só anunciada (montagem) | [print da montagem](https://agente.cassiogon.tech/prints/309978790f697fd81c22c37c059eeb7a.jpg) e [página inicial](https://turisaude.com.br/), 30/12 | tem em parte: a teleconsulta escolhe microfone e câmera (`public/js/tele/tele-previa.js`), mas o ditado usa sempre o microfone padrão (`public/js/recorder.js`, `getUserMedia` sem `deviceId`). Pausa: o ditado já vai em partes que se somam (`public/js/app.js`, a transcrição nova é acrescentada ao texto) → **S-041** (só o microfone) |
| Resumo de exames e receitas por foto ou PDF | Envia PDF ou foto de qualquer laboratório; volta um resumo para o prontuário com os valores alterados destacados | só anunciada (montagem; o Lab mostra o contador "7868" no agente) | [página inicial](https://turisaude.com.br/) e [Lab](https://lab.turisaude.com.br/), 30/12 | não tem; travada: o exame leva o nome do paciente à IA (invariante 2 do `CLAUDE.md` do calima) e destacar alterado é tema da S-003 (evidência acrescentada) |
| Documentos pós-consulta | Mais de 100 modelos (pedido de exames, receita, atestado, encaminhamento, relatório) gerados a partir da nota; edição manual; envio por WhatsApp | só anunciada (montagem) | [página inicial](https://turisaude.com.br/) e [print](https://agente.cassiogon.tech/prints/f851b5f94f4f3e910afda044422556cd.jpg), 30/12 | tem em parte: receita, atestado, pedido de exames e encaminhamento (`public/js/documentos-ui.js`), preenchidos pelo médico; tirar itens do ditado é a S-036 (evidência acrescentada) |
| Relatório para o paciente | A IA reescreve a nota em linguagem leiga (resumo, antecedentes, exame físico, exames) e manda pelo WhatsApp | só anunciada | [Lab](https://lab.turisaude.com.br/) e [print](https://agente.cassiogon.tech/prints/f851b5f94f4f3e910afda044422556cd.jpg), 30/12 | não tem; fora: texto clínico reescrito pela IA contraria o invariante 1 (`CLAUDE.md` do calima) e aviso ao paciente pelo WhatsApp está fora; a versão segura é a S-018 (evidência acrescentada) |
| Formulário LME | Preenche o Laudo de Solicitação de medicamento do Componente Especializado (alto custo, SUS) a partir da nota | só anunciada (Lab, "Beta", contador "896") | [planos](https://turisaude.com.br/planos) e [Lab](https://lab.turisaude.com.br/), 30/12 | não tem: os documentos são receita, atestado, exames e encaminhamento (`TIPOS_DOC` em `public/js/documentos-ui.js`); busca por LME, alto custo, componente especializado, CEAF e laudo de solicitação em public/, server/ e site/ sem resultado → **S-042** (versão por código, sem IA) |
| Relatório para plano de saúde e relatório cirúrgico | A IA monta o texto a partir da nota ou de anotações soltas; APAC "em breve" | só anunciada | [Lab](https://lab.turisaude.com.br/), 30/12 | tem em parte: encaminhamento/relatório escrito pelo médico (`public/js/encaminhamento-pdf.js`); fora: texto clínico escrito pela IA (invariante 1) |
| Agendamento pelo WhatsApp | Recepcionista 24 h no WhatsApp, ligada à agenda do médico, confirma e reduz faltas | só anunciada (montagem) | [página inicial](https://turisaude.com.br/) e [print](https://agente.cassiogon.tech/prints/a5d9dab35fcde3731503d9375784f74a.jpg), 30/12 | tem: Secretária IA no WhatsApp (lado do paciente) e o add-on por médico em piloto (`workstations/Secretaria_IA`); fora das sugestões |
| Integração com prontuários e Memed | "Nos conectamos ao que você já usa"; os termos dizem integração manual, com automática prevista para o 2º semestre de 2025; post no LinkedIn fala em receita Memed integrada | só anunciada | [página inicial](https://turisaude.com.br/), [termos 3.5](https://turisaude.com.br/termos), [post](https://www.linkedin.com/in/thiagochicaroni/), 30/12 | a confirmar; fora: o Calima é o próprio prontuário e tem receita própria |
| Privacidade | Dados de saúde em nuvem, cifrados; compartilhados com OpenAI, Microsoft e Google; pode haver transferência internacional; no teste grátis, uso dos dados para melhorar a tecnologia | documentada (termos) | [termos 5.1, 6.5 e 6.9](https://turisaude.com.br/termos), 30/12 | o Calima troca o nome por [PACIENTE] antes da IA e cifra no aparelho (`public/js/anonymize.js`); diferença a explorar no texto do site, não é função |
| Suporte | WhatsApp e reunião com vendas | só anunciada | [página inicial](https://turisaude.com.br/), 30/12 | a confirmar |

## Design e estrutura

- **Página de venda:** limpa, verde-escuro, com a jornada "pré, durante, pós" e cinco abas (agenda, consultas, evolução, exames, documentos). Bom para explicar o produto em uma rolagem ([print](https://agente.cassiogon.tech/prints/2786e6cb24462a310ae7536a3810ff64.jpg)). As imagens das abas são montagens: não provam o app.
- **O que a montagem sugere da tela de atendimento:** nome do paciente no alto, três abas (Evolução, Nota clínica, Documento) e a faixa de gravação com o microfone em uso, "Captando", pausa e parar ([print](https://agente.cassiogon.tech/prints/309978790f697fd81c22c37c059eeb7a.jpg)). Mostrar qual microfone está captando é um cuidado útil para quem grava longe do aparelho. O botão "Adquirir PRO" fica no topo da tela de atendimento, o que o `DESIGN.md` do Calima evitaria.
- **Cadastro:** uma tela, quatro campos ou Google, sem CRM ([print no celular](https://agente.cassiogon.tech/prints/9e72fd042be1267cfcd04558e6590f4b.jpg)). Mais curto que o do Calima, que pede CRM, mas abre a porta a quem não é médico.
- **Lab:** catálogo de "agentes" em cartões com versão e contador de uso ([print](https://agente.cassiogon.tech/prints/cdcfd606e21e8ba67fb4a273f98b8067.jpg)). É vitrine de ferramenta solta, perto do painel de SaaS que o `PRODUCT.md` rejeita.
- Não deu para ver: toques de um atendimento completo, revisão, estados vazios, erros, versão real no celular.

## Lacunas

- Nenhuma tela real do produto, app nas lojas (busca no Google Play não achou), central de ajuda, changelog ou vídeo de demonstração aberto.
- Não achei como a nota é revisada antes de copiar, se separa as vozes, quanto tempo guarda o áudio, nem como funciona a "integração" com prontuários.
- A página `/time` não foi lida; o Instagram e o LinkedIn da empresa não foram abertos.
- O preço e o teste divergem entre a página de planos (7 dias grátis, sem dizer como se paga) e os termos (30 dias, boleto, contrato com instituição).

## Vale criar conta?

Não. O que falta ver (revisão da nota e documentos) é o mesmo fluxo que o Calima já tem, e as duas funções novas que viraram sugestão (S-041 e S-042) não dependem de ver o app. Para registro: o teste não pede cartão nem CRM; os termos proíbem copiar, fazer engenharia reversa e explorar funções comercialmente (7.2) e restringem o cadastro a quem é vinculado a instituição contratante (4.2), mas não falam de robôs, monitoramento ou uso por concorrente ([termos](https://turisaude.com.br/termos), lidos inteiros em 30/12/2026).

## Histórico

- 2026-12-30: ficha criada (primeiro estudo).
