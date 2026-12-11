---
title: Prontuário Verde (OVYVA)
estudado_em: 2026-12-11
site: https://www.prontuarioverde.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Sistema de gestão para clínica (odontologia, medicina e estética), da OVYVA Software (São Leopoldo e Porto Alegre, RS, com escritório em Miami). No ar desde 2019; diz ter mais de 35 mil profissionais, a maioria dentistas. É um ERP completo: agenda, prontuário, orçamentos e planos de tratamento, financeiro, estoque, convênios e guias, notas fiscais, CRM no WhatsApp ("Verdesk"), campanhas, franquias e APIs. A IA (marca OVYVA) atende pacientes no WhatsApp, escreve evoluções a partir da conversa da consulta, resume o histórico e, pelos termos, gera "sugestões de diagnósticos". Preço só por demonstração. A central de ajuda é pública e detalhada (com telas reais), mas está atrás de um CAPTCHA para prints automáticos; as páginas sobre a evolução por IA não foram achadas na ajuda, só na página de venda. Por isso a cobertura é **parcial**. Primeira vez no vigia em 11/12/2026.

## Público e preço

- Público: clínica com equipe (recepção, vários profissionais), sobretudo odontológica e estética; página própria para clínica médica ([medicina](https://www.prontuarioverde.com.br/medicina/), lida em 11/12/2026). Cobra pela clínica ("usuários ilimitados", 1 unidade inclusa), não por profissional.
- Planos: Conectado, Inteligência e Venda+, todos com "valores sob medida", só por demonstração ([planos](https://www.prontuarioverde.com.br/planos/), lida em 11/12/2026). Preço: **não público**. Serviços à parte: nota fiscal, análise de crédito, número extra de WhatsApp, pacotes de mensagens e créditos da IA (cobrança por atendimento, no máximo uma por paciente a cada 24 h, segundo a [ajuda da OVYVA IA](https://centraldeajuda.prontuarioverde.com.br/relacionamento-com-o-paciente/o-que-e-a-ovyva-ia-e-o-que-ela-faz/)).
- Plano "Começando Juntos" para formado há menos de 1 ano, válido por 1 ano ([termos](https://www.prontuarioverde.com.br/termos-e-condicoes-de-uso/)).
- Teste: o Google Play fala em "3 dias grátis"; o site só oferece demonstração agendada.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Evolução escrita pela IA a partir da conversa | "Entende a conversa da consulta e escreve a evolução"; "Evolução por voz" na tabela de planos | só anunciada | [página inicial](https://www.prontuarioverde.com.br/) e [planos](https://www.prontuarioverde.com.br/planos/), 11/12/2026 | tem (ditado → campos: `public/js/recorder.js`, `server/lib/prontuario-prompt.js`); evidência acrescentada à S-004 |
| Resumo do histórico e "sugestões de diagnósticos" por IA | Os termos descrevem análise automatizada do prontuário com resumos e sugestões, de caráter auxiliar | documentada (termos) | [termos, seção de IA](https://www.prontuarioverde.com.br/termos-e-condicoes-de-uso/), 11/12/2026 | tem em parte: Sugestão IA de volta no site e no Android desde 10/12 (`docs/superpowers/specs/2026-12-10-sugestao-ia-volta-design.md`); resumo do histórico não achado. Não vira sugestão: só está nos termos, sem tela |
| Evolução imutável e correção vinculada | Só quem lançou edita, e só no mesmo dia; "excluir" é inativar com motivo; com certificado, "Corrigir Evolução" cria nova evolução ligada à original | documentada | [ajuda: alterar ou excluir evolução](https://centraldeajuda.prontuarioverde.com.br/prontuario-do-paciente/como-alterar-ou-excluir-uma-evolucao-apos-lancada/), 11/12/2026 | tem: atendimento selado não muda e a correção é por "Reavaliar" (`public/js/app.js`, `estaSelado`; `server/routes/records.js` devolve 403 para selado) |
| Consentimento do paciente sobre a evolução | O profissional marca "solicitar consentimento"; o paciente responde "CONCORDO" no WhatsApp ou e-mail, ou assina na tela por link (24 h); a evolução fica imutável | documentada | [ajuda: consentimento digital](https://centraldeajuda.prontuarioverde.com.br/prontuario-do-paciente/como-utilizar-o-consentimento-digital-do-paciente/), 11/12/2026 | tem em parte: aceite do paciente só antes da sala da teleconsulta (`public/js/portal/portal-sala.js`). Fora da lista: pouco valor para o plantonista e o aviso ao paciente seria por WhatsApp |
| Secretária de IA no WhatsApp | Agenda, remarca e cancela só em horário livre; passa para a equipe; toda mensagem assina "Sou a OVYVA, uma inteligência artificial"; painel com indicadores; agendamento marcado "Agendado pela Assistente OVYVA" | documentada, com telas na ajuda | [ajuda: o que é a OVYVA IA](https://centraldeajuda.prontuarioverde.com.br/relacionamento-com-o-paciente/o-que-e-a-ovyva-ia-e-o-que-ela-faz/), 11/12/2026; [termos: link no início de cada atendimento e pedido de humano](https://www.prontuarioverde.com.br/termos-e-condicoes-de-uso/) | tem (Secretária IA, fora do repo calima: `workstations/Secretaria_IA/` do claude-config); a apresentação como IA vira a S-022 (a confirmar) |
| "Copiloto do Profissional" no WhatsApp | Comandos de voz no WhatsApp do profissional: agenda, bloqueios, dados do paciente e resumo do prontuário | só anunciada | [planos](https://www.prontuarioverde.com.br/planos/), 11/12/2026 | não tem; esbarra no invariante 2 do `CLAUDE.md` do calima (dado do paciente fora do aparelho, em claro); mesma família da S-021 |
| Conector MCP para ChatGPT e Claude | Listado em todos os planos, com n8n e Make | só anunciada | [planos](https://www.prontuarioverde.com.br/planos/), 11/12/2026 | não tem; evidência acrescentada à S-021 (travada) |
| Lista de antecipação | Paciente com consulta marcada pede para ser avisado se abrir horário antes do dele | documentada | [ajuda: Agenda](https://centraldeajuda.prontuarioverde.com.br/agenda/agenda-tudo-o-que-voce-precisa-saber/), 11/12/2026 | não tem (busca por "lista de espera", "antecipa", "waitlist", "fila de espera" e "vaga" só acha a fila da sala de espera em `server/routes/consulta-link.js` e a grade em `public/js/portal/portal-agendar.js`) → S-023 |
| Alerta de retorno e lista de rechamada | Na evolução, "Alerta de Retorno" com prazo, profissional e motivo; lista de rechamada com "feito contato?"; aviso automático pago à parte | documentada | [ajuda: rechamada](https://centraldeajuda.prontuarioverde.com.br/agenda/como-ver-rechamada-de-pacientes/), 11/12/2026 | tem: retorno na ficha com lembrete no dia e link ao portal (`public/js/paciente-retorno.js`) |
| Aviso de chegada do paciente | No app iOS 4.0, notificação da chegada do paciente e do chat da equipe com o app fechado | documentada (notas de versão) | [App Store](https://apps.apple.com/br/app/prontu%C3%A1rio-verde/id6444843023), 11/12/2026 | tem: push "paciente na sala de espera" (`server/routes/consulta-link.js`); mural do plantão para a equipe |
| Teleconsulta | "Ilimitada", pelo celular, com prescrição e assinatura remota | só anunciada | [medicina](https://www.prontuarioverde.com.br/medicina/), 11/12/2026 | tem (`public/js/tele/`) |
| Receita controlada digital (SNCR) | Prescrição com QR Code integrada ao SNCR da Anvisa | documentada (título na ajuda e descrição da loja) | [ajuda: receitas controladas SNCR](https://centraldeajuda.prontuarioverde.com.br/prontuario-do-paciente/receitas-controladas-digitais-sncr), [App Store](https://apps.apple.com/br/app/prontu%C3%A1rio-verde/id6444843023), 11/12/2026 | tem em parte: C1 em papel (`public/js/receita-c1-ui.js`); a C1 digital pelo SNCR **já está nas pendências** (`PENDENCIAS.md`, item do catálogo de remédios, nota de 24/11) |
| Anamnese online | Na tabela de planos | só anunciada | [planos](https://www.prontuarioverde.com.br/planos/), 11/12/2026 | não tem; evidência acrescentada à S-001 |
| Financeiro, estoque, convênios, orçamentos, CRM, campanhas, franquias | Módulos de gestão de clínica | documentada (ajuda) | [central de ajuda](https://centraldeajuda.prontuarioverde.com.br/), 11/12/2026 | fora do escopo: o `PRODUCT.md` rejeita a cara de ERP |

## Design e estrutura

- **Página de venda:** limpa, verde, com uma frase forte por seção; no celular o título e o botão "Agendar demonstração" ocupam a primeira tela, e o aviso de cookies cobre um quarto dela ([print da página para clínica médica no celular](https://agente.cassiogon.tech/prints/6facc6d126df779738ce74c8675944b7.jpg), de https://www.prontuarioverde.com.br/medicina/). Nenhum preço em lugar nenhum.
- **Produto (pela ajuda e pelas lojas):** a ajuda mostra o prontuário em abas (Evolução, Plano de Tratamento, Financeiro) e cinco ordens possíveis de atendimento (agenda → plano → orçamento → evolução → recebimento, e variações), cada uma com vídeo ([ajuda: Atendendo seus pacientes](https://centraldeajuda.prontuarioverde.com.br/relacionamento-com-o-paciente/atendendo-seus-pacientes/)). É o desenho de ERP que o `PRODUCT.md` rejeita: o atendimento clínico divide espaço com orçamento e recebimento. Não deu para contar toques da evolução por IA: não há tela dela na ajuda.
- **No celular:** o app iOS (v4.1, 11/12/2026) é uma casca do sistema web; nota 3,9 (9 avaliações) na App Store e 3,7 (22) no Google Play. Queixas repetidas: "nada intuitivo", "sistema exaustivo", foto do paciente exige salvar no computador antes, quedas ([Google Play](https://play.google.com/store/apps/details?id=br.com.ovyva.prontuarioverde.app&hl=pt_BR), [App Store](https://apps.apple.com/br/app/prontu%C3%A1rio-verde/id6444843023)).
- **O que fazem bem:** regras claras e escritas sobre o que a IA pode fazer (não inventa agendamento, marca o que ela fez, se identifica como IA); trilha de auditoria do prontuário (inativar com motivo, correção ligada à original).
- **O que fazem mal:** amplitude de ERP sobre o fluxo clínico; IA da consulta sem documentação pública; app com avaliações fracas de usabilidade.
- Prints da central de ajuda não saíram: ela pede "Confirm you are human" ao navegador automático; o texto veio, as imagens não. Não contornado.

## Lacunas

- Como a evolução por IA funciona na tela (grava a consulta inteira ou ditado? revisão campo a campo? apaga o áudio?): só a página de venda fala dela.
- Preço de qualquer plano e dos créditos da IA.
- Modelo de IA da evolução (os termos citam a OpenAI só para a assistente).
- Se a teleconsulta é própria ou integrada a terceiro.
- Páginas não lidas por falta de tempo: política de privacidade, desenvolvedores (API e MCP), artigos da OVYVA IA para o profissional.

## Vale criar conta?

Não. O teste só começa por demonstração com a equipe de vendas, e os termos proíbem acessar ou usar a plataforma "para fins de análise competitiva" e o uso de robôs para coletar dados ([termos, "Da utilização da Plataforma", itens 6 e 11](https://www.prontuarioverde.com.br/termos-e-condicoes-de-uso/), lidos em 11/12/2026). A ajuda pública já mostra o que importa, menos a evolução por IA.

## Histórico

- 2026-12-11: ficha criada (primeira vez no vigia).
