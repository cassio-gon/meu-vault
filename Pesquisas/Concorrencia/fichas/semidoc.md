---
title: SemiDoc
estudado_em: 2026-12-31
site: https://www.semidoc.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

# SemiDoc

## Resumo

Prontuário com escriba de IA para médico, de Fortaleza (SEMIDOC TECNOLOGIAS MEDICAS LTDA., CNPJ 63.612.164/0001-90), criado por uma cardiologista e nutróloga. Escuta a consulta pelo computador ou pelo celular, transcreve e distribui o conteúdo nas seções da anamnese da especialidade; o médico revisa e finaliza. Em volta: agenda com atendente convidada, histórico do paciente, leitura de exames por IA, receitas e atestados (com Memed), financeiro e lembretes no WhatsApp. App no iPhone, iPad e Android (versão 2.8.0 de 25/11/2026), mais a versão web. É o desenho de "escriba + prontuário de consultório", mais caro que o Calima e sem teleconsulta nas páginas lidas.

## Público e preço

- "Exclusivo para médicos de alto nível"; a política de privacidade fala em CRM entre os dados do profissional e a ciência do paciente só "para profissionais com registro CRM". O cadastro aceita conta Google ([FAQ](https://www.semidoc.com.br/), lido em 31/12/2026). Não deu para ver se o cadastro exige CRM.
- [Planos](https://www.semidoc.com.br/), lidos em 31/12/2026, "promocionais de lançamento": **Teste grátis** de 15 dias sem cartão, com 1.000 créditos, que vira Básico; **Básico R$ 229/mês** (R$ 2.290/ano) com 1.000 créditos por mês e crédito extra pago; **Premium R$ 379/mês** (R$ 3.790/ano) com créditos ilimitados, suporte prioritário e agendamento pelo WhatsApp "em breve". Os créditos pagam transcrição, análise de conteúdo e documentos gerados por IA ([termos 8.1](https://ia.semidoc.com.br/terms-of-service)). A página não diz quantos créditos gasta uma consulta.
- Um reel do Instagram de 10/11/2026 fala em "teste gratuito por 30 dias" ([busca](https://www.instagram.com/reel/DRM8o6TjcZw/), só o trecho); a página hoje diz 15 dias.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Consulta presencial escutada e transcrita | "Iniciar Atendimento", escolhe "Captura pelo computador" ou "Captura pelo Smartphone"; o sistema ouve, transcreve e preenche as seções da anamnese escolhidas pela especialidade; o médico revisa e toca em "Finalizar Atendimento" | documentada (FAQ) | [FAQ](https://www.semidoc.com.br/), 31/12 | não tem: no presencial o profissional dita (`public/js/app.js`, `public/js/recorder.js`); só a teleconsulta transcreve as duas pontas. Já é a S-004 (evidência acrescentada) |
| Áudio longo em trechos | Consultas longas enviam o áudio em trechos de até 15 minutos, sem o médico perceber | documentada (notas da versão 2.5.0, 22/09) | [App Store](https://apps.apple.com/br/app/semidoc-ia/id6784487458), 31/12 | não tem: o ditado vira um arquivo só (`public/js/recorder.js`), a rota recusa acima de 25 MB (`MAX_AUDIO_BYTES` em `server/routes/transcribe.js`) e o app pede "Dite o atendimento em trechos mais curtos" (`public/js/app.js`). **S-043** |
| Anamnese por especialidade | Campos e modelos por especialidade; "templates personalizáveis para cada tipo de atendimento" | documentada (FAQ) / só anunciada (Google Play) | [FAQ](https://www.semidoc.com.br/) e [Google Play](https://play.google.com/store/apps/details?id=br.com.semidoc.app), 31/12 | tem em parte: seções fixas por modalidade em `public/js/template.js`; fora: modelo próprio por médico já foi avaliado (Turi, 30/12) e segue só anunciado |
| Detalhe da consulta | Tela "Detalhes da Consulta" com data, paciente e a anamnese por seções (idade, HDA, história familiar, antecedentes, exames, hipóteses diagnósticas) | vista em tela (Google Play) | [print da loja](https://agente.cassiogon.tech/prints/a0f005dcc1d463c59f81d2081b5afcec.jpg), 31/12 | tem: prontuário por campos montado por código (`public/js/template.js`) |
| Histórico com prévia da anamnese | Aba "Histórico": busca por nome, filtro, e cada cartão mostra data, status "Finalizado", paciente e as primeiras linhas da anamnese | vista em tela (Google Play, celular e iPad) | [print celular](https://agente.cassiogon.tech/prints/57c833e4642d3f12ed6b8976bd003888.jpg) e [print iPad](https://agente.cassiogon.tech/prints/a9518ea64742879ef8f84ffee399f826.jpg), 31/12 | tem em parte: a lista de atendimentos anteriores mostra data, hora e unidade (`public/js/paciente-atendimentos.js`). Já é a S-035 (evidência acrescentada; força sobe para 2) |
| Atendimento sem cadastro do paciente | Anamnese "anônima" com a IA; no fim copia o texto ou exporta em PDF para usar em outro prontuário | documentada (FAQ) | [FAQ](https://www.semidoc.com.br/), 31/12 | tem: o atendimento não exige ficha (o export agrupa "sem ficha, pelo nome" em `public/js/exportar-tudo.js`) e sai copiado, em PDF ou Word (`public/js/export.js`) |
| Ciência do paciente sobre a IA, por consulta | Antes de captar, o médico registra a manifestação verbal do paciente; vale só para aquela consulta; recusa bloqueia captura e IA na tela e no servidor; recusas anteriores aparecem para o médico; registro só de acréscimo | documentada (termos 2.3 e privacidade 14.2; notas da versão 2.4.0) | [termos](https://ia.semidoc.com.br/terms-of-service) e [privacidade](https://ia.semidoc.com.br/privacy-policy), 31/12 | fora: é o item "informei o paciente" da CFM 2.454, entre os D1–D4 em espera por ordem do Cássio (`workstations/Calima/PENDENCIAS.md`, nota de 18/09) |
| Leitura de exames por IA | "Cruzamento e interpretação" de exames; o arquivo vai inteiro à OpenAI, com dados identificáveis | só anunciada (site) / documentada (privacidade 14.3) | [página inicial](https://www.semidoc.com.br/) e [privacidade](https://ia.semidoc.com.br/privacy-policy), 31/12 | não tem; travada: já é a S-003 (exame leva o nome do paciente à IA, invariante 2 do `CLAUDE.md` do calima) |
| Sugestão de CID | "Sugestão de CIDs a partir do contexto da anamnese"; a descrição da App Store não cita | só anunciada (FAQ) | [FAQ](https://www.semidoc.com.br/), 31/12 | não tem; fora: a "Sugestão IA" (CID, hipótese, conduta) foi retirada em 30/09/2026 por exigir registro na Anvisa segundo a leitura da Apple |
| Insights e copiloto | "Insights clínicos configuráveis" e "copiloto de apoio durante o atendimento" (copiloto com nome, CPF e contato retirados antes da IA) | documentada (privacidade 14.1 e 14.3) | [privacidade](https://ia.semidoc.com.br/privacy-policy), 31/12 | tem em parte: atendimento integrado que aponta o que falta (`public/js/atendimento-integrado.js`); fora: insight clínico com hipótese esbarra na mesma regra da Sugestão IA |
| Agenda | Locais, tipos de agenda, disponibilidade por dia, bloqueio de período, agenda semanal, confirmar, cancelar, "Marcar como Recepção" (chegada) | documentada (FAQ) e vista em tela (agenda do celular na loja) | [FAQ](https://www.semidoc.com.br/) e [print](https://agente.cassiogon.tech/prints/f33c0ac9a8a279d42212f2f9f9855012.jpg), 31/12 | tem: locais, disponibilidade e bloqueios (`public/js/disponibilidade-ui.js`, `server/lib/disponibilidade.js`); check-in do paciente no portal (`public/js/tele/tele-api.js`) |
| Atendente convidada | O médico convida por e-mail uma atendente, que ativa a conta e passa a agendar, confirmar e marcar chegada | documentada (FAQ) | [FAQ](https://www.semidoc.com.br/), 31/12 | a confirmar: não achei papel de atendente em `public/js/` nem em `server/routes/`; a agenda conversa com o Google e trata remarcação feita lá pela "secretária" (`public/js/agenda-form.js`). **S-044** (a confirmar) |
| Importar e exportar pacientes | Importa pacientes por CSV no formato da tela (Configurações > Importar/Exportar); exporta a lista em planilha | documentada (FAQ) | [FAQ](https://www.semidoc.com.br/), 31/12 | importar: não tem, já é a S-032 (evidência acrescentada); exportar: tem em parte, CSV de nome e e-mail (`public/js/pacientes-export.js`); fora: valor baixo |
| Receitas e documentos | Receitas, atestados e declarações impressos; receita pela Memed (assinatura digital), ligada em Configurações | documentada (FAQ) | [FAQ](https://www.semidoc.com.br/) e [App Store](https://apps.apple.com/br/app/semidoc-ia/id6784487458), 31/12 | tem: receita, atestado, exames e encaminhamento (`TIPOS_DOC` em `public/js/documentos-ui.js`); fora: integração Memed (o Calima tem receita própria) |
| Lembretes no WhatsApp | Confirmação de consulta e lembrete de retorno | só anunciada | [página inicial](https://www.semidoc.com.br/), 31/12 | fora: aviso ao paciente fica só por e-mail (regra da rotina; `server/lib/lembretes-agenda.js`) |
| Financeiro | Faturamento, consultas e caixa; gráficos no app | só anunciada | [página inicial](https://www.semidoc.com.br/) e [App Store](https://apps.apple.com/br/app/semidoc-ia/id6784487458), 31/12 | a confirmar; fora: painel financeiro puxa para ERP, que o `PRODUCT.md` rejeita |
| Privacidade | Transcrição e anamnese vão à OpenAI com a transcrição inteira e o nome do paciente; copiloto pseudonimizado; AES-256 em repouso; cita ISO 27001, SOC 2 e HIPAA sem certificado mostrado | documentada (privacidade 6.2, 7.3, 13.3 e 14.3) | [privacidade](https://ia.semidoc.com.br/privacy-policy), 31/12 | diferença a favor: o Calima troca o nome por [PACIENTE] antes da IA e cifra no aparelho (`public/js/anonymize.js`) |

## Design e estrutura

- **Telas reais (Google Play, 12 capturas):** app claro, com uma barra inferior de 5 ícones (atendimento, agenda, pacientes, histórico, gráficos) em que só o ativo mostra o rótulo. A agenda é uma faixa da semana com o dia em destaque e cartões por consulta (hora, nome, tipo e status "Confirmado"/"Agendado") ([print](https://agente.cassiogon.tech/prints/f33c0ac9a8a279d42212f2f9f9855012.jpg)). O "Histórico" mostra a prévia da anamnese no cartão, o que poupa abrir cada consulta ([print](https://agente.cassiogon.tech/prints/57c833e4642d3f12ed6b8976bd003888.jpg)). No iPad a mesma tela só estica ([print](https://agente.cassiogon.tech/prints/a9518ea64742879ef8f84ffee399f826.jpg)).
- **Contras vistos:** ícones sem rótulo na barra (o médico tem de adivinhar 4 de 5), botão flutuante "Atualizar" em vez de atualizar sozinho, e o detalhe da consulta é uma lista longa de seções sem marcar o que veio da IA nem o que ficou vazio ([print](https://agente.cassiogon.tech/prints/a0f005dcc1d463c59f81d2081b5afcec.jpg)). As notas da versão 2.3.0 citam um "botão de oferta no início da tela".
- **Fluxo:** pela ajuda, atender com IA leva 4 passos (Atendimento → paciente → Iniciar → tipo de captura) e agendar leva 5 campos; exige cadastrar local, tipo e disponibilidade antes do primeiro agendamento. Não deu para ver a tela de gravação, a revisão nem os estados vazios.
- **Página de venda:** foto grande, frases curtas e cinco passos ilustrados; bonita, mas as imagens dos passos são montagens. O site é uma página só, sem central de ajuda além do FAQ.
- Diante do `PRODUCT.md`/`DESIGN.md`: vale adaptar a prévia do conteúdo no histórico (já é a S-035, por código e sem IA). Não vale o financeiro nem o botão de oferta.

## Lacunas

- Não deu para ver: tela de gravação e revisão, quantos créditos gasta uma consulta, se o cadastro pede CRM, se há teleconsulta (não aparece nas páginas lidas), se a sugestão de CID aparece no app do iPhone, os três vídeos tutoriais do site (não abriram como texto) e o trailer da loja.
- Fontes abertas: página inicial com FAQ inteiro, termos e política de privacidade inteiros (atualizados em 31/12/2026), App Store (descrição e notas de versão), Google Play (descrição e 4 das 12 capturas). O `web_map` só achou a página inicial e a versão web (login).
- Avaliações: 2 na App Store (5,0) e 5+ downloads no Google Play; sem queixa recorrente para ler.

## Vale criar conta?

**Não.** O que falta ver (tela de gravação e revisão) é um fluxo que o Calima já tem, e as telas da loja e a ajuda bastaram para as ideias de hoje. O teste é de 15 dias sem cartão. Os termos lidos inteiros não falam de robôs, engenharia reversa, uso por concorrente nem cópia; proíbem "inserir informações falsas ou enganosas", o que pesa contra testar com dado inventado. Só informação para o Cássio; não é parecer jurídico.

## Histórico

- 2026-12-31: ficha criada (nova no vigia hoje). Sugestões: S-043 nova (nota 6) e S-044 a confirmar; evidência acrescentada em S-004, S-035 (nota 6 → 7), S-032, S-031 e S-003.
