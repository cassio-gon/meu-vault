---
title: Greenbook — ficha de concorrente
estudado_em: 2026-12-02
site: https://greenbookai.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

# Greenbook

## Resumo

Empresa de "IA médica" de Formiga (MG), GREENBOOK LTDA (CNPJ 65.390.103/0001-50 no rodapé do site), com dois produtos para médico: o **Greenbook Chat**, um chat clínico que responde dúvidas, analisa exames e gera receita assinada, e o **Greenbook Pro**, consultório completo (agenda, prontuário em linha do tempo, receita, documentos, teleconsulta com transcrição, financeiro, estoque, tarefas, equipe) com o mesmo chat dentro de cada tela. Os planos de cima somam secretária virtual, IA no WhatsApp, automações e o "GB Live Insight", que sugere hipótese, exame e conduta durante a consulta. A marca se vende como "IA nº 1 do mundo em consulta clínica" pelo HealthBench Professional da OpenAI. Há também um produto para estudantes (CONAES AI). Mira consultório e clínica, não o plantão. Funciona pelo navegador; no iPhone, a ajuda manda adicionar o site à tela de início (sem app na App Store encontrado).

Primeira vez no vigia em 02/12/2026 ([relatório](../2026-12-02%20—%20Vigia%20de%20Concorrencia.md)).

## Público e preço

Lido em [greenbookai.com.br/planos](https://greenbookai.com.br/planos) e [/pro](https://greenbookai.com.br/pro), 02/12/2026:

| Plano | Preço | O que diferencia |
|---|---|---|
| Greenbook Chat | R$ 197/mês (R$ 2.364 à vista no ano) | 1 acesso; chat de IA, receita eletrônica, assinatura, PubMed, leitura de imagem e PDF |
| Pro Air | R$ 300/mês (R$ 3.600 no ano) | 1 acesso; agenda, prontuário, financeiro de entradas, teleconsulta 20/mês, transcrição 10 h/mês |
| Pro Air Plus | R$ 500/mês (R$ 6.000 no ano) | 1 médico + 2 da equipe; teleconsulta ilimitada na tabela (a página /pro diz 10/mês), transcrição 20 h/mês, financeiro completo |
| Air Max e Pro | Enterprise, sob consulta | estoque, secretária virtual, IA no WhatsApp, automações, GB Live Insight |

- Médico adicional: R$ 150 ou R$ 250. Anual = 10 meses pagos; mensal só no cartão.
- Teste grátis: **não encontrado** nas páginas lidas nem nos termos. Há "Agendar demonstração" e um "Concierge" de 30–45 min.
- As duas páginas divergem no limite de teleconsulta do Air Plus (ilimitada × 10/mês); fica registrado como divergência do próprio site.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Transcrição da teleconsulta | Ícone no painel lateral da sala liga a gravação e a transcrição em tempo real "conforme o plano"; o termo diz que só a transcrição é guardada, não o áudio nem o vídeo | documentada | [ajuda, telemedicina](https://greenbookai.com.br/ajuda/telemedicina/telemedicina-no-greenbook); [termos](https://greenbookai.com.br/termos-de-uso), 02/12/2026 | **tem**: as duas pontas da teleconsulta são transcritas em trechos (`public/js/tele/tele-transcricao.js`) |
| Transcrição da consulta presencial, em SOAP | "Fale naturalmente durante a consulta, presencial ou por teleconsulta"; a vitrine mostra a conversa virando SOAP com uma "Avaliação" que a IA escreveu sozinha ("quadro sugestivo de angina estável") | só anunciada | [/pro](https://greenbookai.com.br/pro), 02/12/2026 | **tem em parte**: presencial é ditado do médico (`public/js/recorder.js`) e campo não ditado fica vazio (`public/js/template.js`). Destino: S-004 (Greenbook entra em "Visto em" como só anunciada) |
| Pré-anamnese pelo link | No detalhe do agendamento, "Copiar link de pré-anamnese"; o paciente responde queixa e histórico antes; o modelo é um template montado em arrastar e soltar e ligado ao tipo de consulta | documentada | [ajuda, agendar teleconsulta](https://greenbookai.com.br/ajuda/agenda-e-atendimento/agendar-teleconsulta), [ajuda, anamnese personalizada](https://greenbookai.com.br/ajuda/agenda-e-atendimento/criar-anamnese-personalizada), 02/12/2026 | **não tem** (check-in de um botão, `public/js/portal/portal-checkin.js`). Destino: S-001 (Greenbook entra em "Visto em") |
| Duplicar receita ou documento | Documentos → ⋯ na linha → Duplicar → mesmo paciente (renovação) ou outro → abre em rascunho para conferir → Finalizar com ou sem assinatura. Vale para atestado, exames e encaminhamento | documentada | [ajuda, duplicar](https://greenbookai.com.br/ajuda/documentos-e-receitas/duplicar-receita-documento), [ajuda, renovar e criar modelo](https://greenbookai.com.br/ajuda/documentos-e-receitas/renovar-receita-e-criar-modelo), 02/12/2026 | **tem em parte**: modelos de receita (`public/js/modelos-receita.js`) e a última posologia por remédio (`public/js/receita-memoria.js`), mas a receita emitida só tem "Visualizar PDF" e "Assinar" (`public/js/documento-view.js`), sem repetir. Destino: **S-005** |
| Receita controlada com numeração oficial do SNCR | Pede números à Anvisa pelo gov.br dentro do sistema, mostra o receituário exigido por remédio, assina tudo com um PIN | documentada | [ajuda, SNCR](https://greenbookai.com.br/ajuda/documentos-e-receitas/como-emitir-receitas-de-medicamentos-controlados-com-numeracao-oficial-sncr), 02/12/2026 | **tem em parte**: a C1 do Calima é de papel, em duas vias (`public/js/receita-c1-texto.js`). Não vira sugestão: **já está nas pendências** (Lote 2 do Prontuário v3: "faltam a C1 digital, que exige sistema ligado ao SNCR, e as Notificações A e B") |
| Alerta de interação na receita | A prescrição cruza o remédio novo com o que o paciente já usa; na renovação pelo chat, a IA lista "alertas de segurança" por paciente | documentada (chat) / só anunciada (receita) | [ajuda, renovar várias pelo chat](https://greenbookai.com.br/ajuda/documentos-e-receitas/renovar-multiplas-receitas-via-chat-do-greenbook), [/pro](https://greenbookai.com.br/pro), 02/12/2026 | **não tem**: sem interação em `public/js/receita-*.js` nem em `server/lib`; o spec da receita (`docs/superpowers/specs/2026-08-12-receita-medica-design.md`) deixa a bula para depois. Destino: **S-006** (a confirmar, regra) |
| Chat clínico de IA | Pergunta clínica, carrega o prontuário do paciente, analisa exame "com sugestões de conduta", gera receita por comando | documentada | [ajuda, chat de IA](https://greenbookai.com.br/ajuda/gb-chat/chat-de-ia-greenbook), 02/12/2026 | **não tem** (de propósito). Não vira sugestão: chatbot é anti-referência do `PRODUCT.md` e a conduta por IA é a "Sugestão IA" retirada em 30/09/2026 |
| GB Live Insight | Durante a consulta, sugere hipóteses, exames e condutas numa barra lateral | só anunciada | [/pro](https://greenbookai.com.br/pro), 02/12/2026 | **não tem** (retirado em 30/09/2026). Não vira sugestão: é a mesma função que a Apple tratou como diagnóstico e que exigiria registro na Anvisa |
| Fotos de evolução | Envia ou tira fotos pela webcam, compara duas lado a lado ou em cortina, e fotografa com a foto antiga semitransparente como gabarito | documentada | [ajuda, prontuário](https://greenbookai.com.br/ajuda/prontuario/prontuario-do-paciente), 02/12/2026 | **tem em parte**: o paciente envia foto cifrada na teleconsulta (`public/js/portal/portal-foto.js`, `public/js/documentos-paciente-ui.js`); sem comparação. Não vira sugestão hoje: pouco valor no plantão (seria V1 M1 E1) |
| Teleconsulta com prontuário ao lado | Sala no navegador, prontuário e documentos no painel lateral, troca de modelo de anamnese, histórico do paciente | documentada | [ajuda, telemedicina](https://greenbookai.com.br/ajuda/telemedicina/telemedicina-no-greenbook), 02/12/2026 | **tem**: sala com anotações e documentos (`public/js/tele/`) |
| Secretária virtual e IA no WhatsApp | Responde, confirma, reagenda, lembra retorno, cobra documento e faz "triagem inicial" | só anunciada | [/pro](https://greenbookai.com.br/pro), [/planos](https://greenbookai.com.br/planos), 02/12/2026 | **tem** no lado do paciente (`public/js/portal/portal-whats.js`); por médico, em piloto. A "triagem inicial" não entra: o CFM veda triagem por robô |
| Tarefas, estoque, financeiro, equipe com permissões | Módulos de gestão de clínica (cargos, matriz criar/ver/editar/excluir por módulo) | documentada | [ajuda, tarefas](https://greenbookai.com.br/ajuda/organizacao-e-controle/modulo-tarefas), [ajuda, equipe](https://greenbookai.com.br/ajuda/equipe-e-permissoes/convidar-membros-permissoes), 02/12/2026 | fora do público do Calima (cara de ERP, rejeitada no `PRODUCT.md`) |
| Assinatura digital | Certificado A1 ICP-Brasil processado no aparelho; documento assinado não muda | documentada | [termos](https://greenbookai.com.br/termos-de-uso), 02/12/2026 | **tem em parte**: o Calima manda o PDF para o VIDaaS (`public/js/receita-assinar.js`) |

## Design e estrutura

- **Venda × produto:** o site é limpo (fundo claro, verde, cápsula de navegação flutuante; [print do /pro](https://agente.cassiogon.tech/prints/8a8f11f0ee43350f040094b0243b21d4.jpg), [print dos planos no celular](https://agente.cassiogon.tech/prints/48608e72cd57dde8123f687bcb4bd318.jpg)), mas as telas do produto no site são maquetes em HTML, não prints. Os artigos da ajuda trazem vídeo, que não carregou na leitura; **não deu para ver o app de verdade**, então nada de contar toques por tela.
- **Pela ajuda:** o caminho é de sistema de clínica para computador: menu superior com Agenda, Documentos, Chats, "⋯ Mais"; perfil do paciente com menu lateral de 8 seções; duplicar uma receita leva cerca de 6 ações. No celular, é o mesmo site salvo na tela de início.
- **Contra o `PRODUCT.md`:** o centro é um chat com bolhas e uma IA que opina (a anti-referência "chatbot"), e a transcrição escreve "Avaliação" que ninguém ditou, o oposto do "campo não ditado fica vazio". O que vale adaptar é pequeno: a renovação como **cópia em rascunho para conferir**, nunca emitida direto.

## Lacunas

- Telas reais do app e o fluxo da transcrição presencial (consentimento, revisão, onde o texto cai).
- Se o nome do paciente vai aos modelos de IA (não consta na ajuda nem no trecho lido dos termos).
- Teste grátis, cartão no cadastro e verificação de CRM (os termos dizem que "poderá exigir").
- Política de privacidade e o resto dos termos: a leitura parou no meio da seção de conduta do usuário.
- Avaliações em loja: nenhum app oficial achado (o "GreenBook Pro" do Google Play é outro produto, um CRM de ligações).

## Vale criar conta?

**Não.** Não há teste grátis anunciado; o caminho é plano pago (R$ 197 ou mais; mensal só no cartão) ou demonstração com vendas. Para registro: os termos lidos (v1, de 18/06/2026, leitura incompleta) restringem a parte clínica a profissional com registro em conselho, permitem pedir a validação do registro, e vedam "uso automatizado indevido" e engenharia reversa; não achei cláusula sobre concorrente, cópia ou dados de teste no trecho lido ([termos](https://greenbookai.com.br/termos-de-uso)). Não é parecer jurídico.

## Histórico

- 2026-12-02: ficha criada (cobertura parcial: ajuda e venda lidas; telas do app não vistas).
