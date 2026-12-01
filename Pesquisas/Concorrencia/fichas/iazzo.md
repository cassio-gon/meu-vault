---
title: iazzo — ficha de concorrente
estudado_em: 2026-12-01
site: https://www.iazzo.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

# iazzo

## Resumo

Sistema de gestão de consultório e clínica com IA, da Vinci Agência Digital (Petrópolis, RJ). Junta agenda, prontuário com gravação da consulta e nota por IA, recepcionista de IA no WhatsApp da clínica, a assistente "Íris" (opera o sistema por comando, no painel e no WhatsApp do médico, e busca no PubMed), teleconsulta com sala de espera, formulário de pré-consulta que cai no prontuário, integração com laboratórios da região serrana do RJ, financeiro, NFS-e, estoque e app para o paciente (iOS e Android) com Apple Health / Health Connect e dependentes. É o pacote mais completo e mais parecido com o Calima + Secretária que o vigia achou, mas mira o consultório e a clínica, não o plantão. Produto pequeno: 50+ downloads no Google Play e 1 avaliação na App Store em 01/12/2026.

Primeira vez no vigia em 26/11/2026 ([relatório](../2026-11-26%20—%20Vigia%20de%20Concorrencia.md)).

## Público e preço

- **Público:** "médicos em consultório próprio e clínicas de todas as especialidades", com páginas por especialidade (60). O acesso do profissional é por **convite da clínica**; não há cadastro aberto ([termos, 2.1](https://www.iazzo.com.br/termos.html), lidos em 01/12/2026).
- **Preço:** não público. Um plano único, **anual**, "tudo incluído", montado depois de demonstração pedida pelo WhatsApp ([site, seção "O plano IAZZO"](https://www.iazzo.com.br/), 01/12/2026). Sem teste grátis anunciado.
- **App do paciente:** grátis nas lojas ([App Store](https://apps.apple.com/br/app/iazzo/id6760678662), [Google Play](https://play.google.com/store/apps/details?id=com.iazzo.iazzo_app), 01/12/2026).

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Prontuário por gravação da conversa | O médico grava a consulta; a IA transcreve e monta a nota no modelo de anamnese dele (queixa, exame, hipótese, conduta); revisão antes de salvar; áudio descartado depois | só anunciada (site) + descrição da loja | [site, FAQ](https://www.iazzo.com.br/), [Google Play](https://play.google.com/store/apps/details?id=com.iazzo.iazzo_app), 01/12/2026 | **tem em parte**: o Calima é por ditado do médico no presencial e transcreve as duas pontas só na teleconsulta (`public/js/tele/tele-transcricao.js`); a IA não inventa campo não ditado (`public/js/template.js`). Destino: S-004 |
| Recepcionista de IA no WhatsApp da clínica | Atende 24 h, entende áudio, oferece horário, confirma e lembra | só anunciada | [site](https://www.iazzo.com.br/), 01/12/2026 | **tem** no lado do paciente (Secretária IA, `public/js/portal/portal-whats.js`); por médico, em piloto |
| Íris: operar o sistema por comando | Pergunta e executa (agendar, remarcar, bloquear, lançar recebimento) no painel e no WhatsApp do médico, com confirmação e auditoria; conector MCP para ChatGPT/Claude | só anunciada | [iazzo.com.br/iris](https://www.iazzo.com.br/iris), 01/12/2026 | **não tem** para o médico (a "Atendimento integrado" conversa sobre o atendimento, não opera agenda: `public/js/atendimento-integrado.js`). Não vira sugestão: chat/assistente é anti-referência do `PRODUCT.md` |
| Evidência do PubMed | Pergunta em português, busca no PubMed, cita cada estudo; nada do paciente vai à busca | só anunciada | [iazzo.com.br/iris](https://www.iazzo.com.br/iris), 01/12/2026 | a confirmar (sem arquivo que comprove); não sugerido (apoio à decisão clínica em formato de chat; ver Lacunas) |
| Formulário de pré-consulta | Editor visual com ramificação; vai sozinho quando o paciente confirma pelo WhatsApp (novo sempre; antigo após N meses); uma pergunta por tela, salva a cada resposta; vira anotação no prontuário, preenche só campos vazios do cadastro (divergência vira pendência) e foto de exame vira exame | só anunciada (página de venda detalhada) | [iazzo.com.br/formularios](https://www.iazzo.com.br/formularios), 01/12/2026 | **não tem**: busca por pré-consulta, questionário, anamnese prévia, triagem e intake em `public/`, `server/` e `site/` sem resultado; o check-in do portal é um botão só e pede no máximo e-mail e telefone (`public/js/portal/portal-checkin.js`) |
| Teleconsulta com sala de espera | Link por push e WhatsApp; a recepção vê quem chegou e há quanto tempo; conversa escrita com quem espera; compartilhar tela; prontuário e receita na mesma tela | só anunciada | [site](https://www.iazzo.com.br/), 01/12/2026 | **tem em parte**: sala de espera com tempo de espera (`public/js/portal/portal-espera.js`, `public/js/tele/tele-fila.js`); não achei compartilhar tela (`getDisplayMedia`) nem recado escrito para quem espera em `public/js/tele/` |
| Termo de teleconsulta (CFM 2.314) versionado | Aceite registrado com data, hora, IP e aparelho | documentada (termos, notas de versão 2.0.0) | [termos, 7](https://www.iazzo.com.br/termos.html); [App Store](https://apps.apple.com/br/app/iazzo/id6760678662), 01/12/2026 | **tem**: aceite com versão e hora (`public/js/portal/portal-sala.js`, `portal-checkin.js`) |
| Prescrição digital | Pela Mevo, ICP-Brasil, também no celular; atestados | documentada (termos, 6) | [termos](https://www.iazzo.com.br/termos.html), 01/12/2026 | **tem em parte**: receitas, C1 e atestados no Calima; assinatura no assinador do médico (VIDaaS), fora do app |
| Análise de exames por IA | Sob pedido do médico, GPT-4o analisa exame laboratorial, "caráter auxiliar" | documentada (termos, 10) | [termos, 10](https://www.iazzo.com.br/termos.html), 01/12/2026 | a confirmar (a busca por "laborat" nos prompts e rotas do servidor não achou análise de exame; falta ler o fluxo inteiro); **travada** (S-003) |
| App do paciente com dependentes | Consultas, receitas, atestados e exames de todas as clínicas iazzo; dependentes (filhos, pais); Face ID; confirma presença no app | documentada (notas da versão 2.0.1, 07/06) | [App Store, histórico de versões](https://apps.apple.com/br/app/iazzo/id6760678662), 01/12/2026 | **tem em parte**: portal com consultas, check-in e documentos; **sem dependentes** (uma conta por pessoa, `cadastrar` em `public/js/portal/portal-auth.js`; busca por dependente, filho, menor e responsável no portal sem resultado) |
| Apple Health / Health Connect | Paciente escolhe que dados (30+ métricas) cada médico vê | documentada (termos, 9; notas 2.0.1) | [termos](https://www.iazzo.com.br/termos.html), 01/12/2026 | a confirmar (não procurado a fundo; fora do fluxo do plantão) |
| Calculadoras e escores | Dose pediátrica, curvas OMS, CKD-EPI, risco CV, eco etc., dentro da ficha | só anunciada | [site](https://www.iazzo.com.br/), 01/12/2026 | **tem em parte**: escores só no navegador (`public/js/scores.js`); a Apple barrou no iOS |
| Integração com laboratório e imagem | Resultado de laboratórios parceiros (Petrópolis, Teresópolis, Nova Iguaçu, Três Rios, Nova Friburgo) e laudos da Clínica Radiológica Pedro II entram pela ficha | só anunciada | [site](https://www.iazzo.com.br/), 01/12/2026 | a confirmar (sem arquivo que comprove); regional, fora do encaixe |
| Gestão (financeiro, NFS-e, estoque, CRM kanban, convênios, mapa de cirurgias e partos, multi-unidade) | Módulos de ERP de clínica | só anunciada / loja | [site](https://www.iazzo.com.br/), 01/12/2026 | fora do escopo (cara de ERP é anti-referência do `PRODUCT.md`) |
| Extensão para o WhatsApp Web | Recepção manda mensagens, fotos e PDFs da conversa para o prontuário | só anunciada (link da Chrome Web Store) | [site](https://www.iazzo.com.br/), 01/12/2026 | a confirmar (sem arquivo que comprove); serve à recepção de clínica, não ao plantonista |

## Design e estrutura

- **Página de venda:** azul-marinho com dourado, título em serifa, muito texto em cada bloco e telas de produto desenhadas em HTML (painel com "A receber R$ 24,5k", nota gerada por IA, conversa de WhatsApp). São montagens de venda: contam como só anunciadas. Print do celular: [hero no iPhone](https://agente.cassiogon.tech/prints/4448ee716fb196d778708bc62fa98083.jpg) — o botão "Agendar demonstração" ocupa o topo e o resto é parágrafo longo.
- **App (telas da loja, vistas em tela no Google Play):** [print da página da loja](https://agente.cassiogon.tech/prints/5d55637c0c754105dcd96611ed0bce5a.jpg). Tema claro, barra inferior com quatro abas (Dashboard, Agenda, Pacientes, Financeiro). O início é um painel de números (pacientes ativos, consultas hoje, gráfico da agenda da semana, resumo financeiro): o "dashboard de SaaS" que o `PRODUCT.md` rejeita. A fila de atendimento tem um botão "Chamar" por paciente e status coloridos (Agendado, Confirmado, Em atendimento, Concluído); a agenda do dia é uma grade com blocos coloridos e botão flutuante "+". A lista de pacientes é alfabética com inicial em círculo. As telas parecem do app real (dados "Demo iazzo"), não montagem.
- **Fluxo e toques:** não deu para ver a gravação da consulta, a revisão da nota, a teleconsulta nem o primeiro uso nas telas abertas; não contei toques.
- **O que vale adaptar (sem copiar):** a pré-consulta com "uma pergunta por tela, salva a cada resposta" e "só preenche campo vazio; divergência vira pendência" é um bom desenho de revisão, coerente com o "médico revisa" do Calima. O resto (painel de números, ERP) vai contra o `PRODUCT.md`.

## Lacunas

- Preço, contrato e teste: não públicos (só por WhatsApp, que esta rotina não usa).
- Qual modelo transcreve e qual estrutura a nota; se o nome do paciente vai à IA: não dito nas páginas lidas.
- Se a nota inventa campo não falado: não dito. A FAQ fala em "hipótese diagnóstica e conduta" estruturadas a partir do áudio.
- A página `/pubmed` e a política de privacidade não foram lidas; as avaliações das lojas são só 1 (sem queixas para ler).
- Central de ajuda e changelog públicos: não encontrados no sitemap.
- Se a Íris e a análise de exames por GPT-4o rodam no app de iOS (a App Store não as cita).

## Vale criar conta?

**Não.** Não há cadastro aberto de profissional: o acesso é por convite da clínica, depois de demonstração pelo WhatsApp com vendas ([termos, 2.1](https://www.iazzo.com.br/termos.html)). O material público já mostra o essencial. Para registro: os termos proíbem "engenharia reversa, scraping em massa, ataques automatizados" (item 4) e reservam código, design, layouts e fluxos (item 12); não falam de uso por concorrente nem de dados de teste. Termos lidos inteiros (versão de 02/06/2026). Não é parecer jurídico.

## Sugestões desta ficha

- S-004 Escutar a consulta presencial inteira (nota 7; documentada na ajuda da iClinic e só anunciada pela iazzo).
- S-001 Questionário de pré-consulta pelo portal (nota 6).
- S-002 Dependentes no portal do paciente (nota 5).
- S-003 Análise de exames por IA (travada, 2).
- Só na ficha, sem entrar na lista: compartilhar tela na teleconsulta (1+0+2 = 3, só anunciada; no iPhone o Safari não compartilha tela) e recado escrito do médico para quem espera na sala (1+0+3 = 4, só anunciada; a sala do Calima já diz se o médico está com alguém e quantos estão à frente, `public/js/portal/portal-espera.js`).

## Histórico

- 2026-12-01: conferida numa sessão local: cobertura de boa para parcial (não deu para ver a gravação, a revisão nem a teleconsulta), quatro "não tem" sem arquivo viraram "a confirmar", e a S-004 entrou.
- 2026-12-01: ficha criada (rodada manual; site, Íris, formulários, termos, App Store e Google Play).
