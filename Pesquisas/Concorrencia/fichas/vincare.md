---
title: VinCare
estudado_em: 2026-12-29
site: https://vincare.app/
cobertura: parcial
area: Concorrencia
source: routine
---

# VinCare

## Resumo

Sistema de consultório e clínica com IA (agenda, prontuário, teleconsulta, exames, financeiro) e a assistente "Care" no WhatsApp. É o concorrente mais parecido com o Calima que o vigia achou até hoje: teleconsulta por link sem instalar nada com transcrição das duas falas e prontuário preenchido ao lado do vídeo, consulta presencial também transcrita, ditado, revisão obrigatória e campo automático "Uso de IA". Atende médico, dentista, psicólogo, nutricionista, fisioterapeuta, terapeuta ocupacional, fonoaudiólogo e enfermeiro. Apareceu pela primeira vez no vigia em 29/12/2026 (busca de outras profissões). Só li páginas de venda: o site traz uma demonstração interativa com dados fictícios, montada no próprio site, e não tela real do produto. Não achei app nas lojas, central de ajuda, changelog nem termos de uso (`/termos-de-uso/` dá 404).

## Público e preço

- Profissional autônomo e clínica, de 8 profissões. Recepção e secretária não pagam.
- [Planos](https://vincare.app/planos-comparativo/), lidos em 29/12/2026, por profissional por mês: **Consultório R$ 149** (R$ 111,75 no anual), **Care R$ 297** (R$ 222,75), **Profissional R$ 597** (R$ 447,75), Enterprise sob proposta. Teste de 7 dias sem cartão, que abre com pacientes de exemplo; devolução nos primeiros 7 dias depois de contratar.
- Tudo tem cota mensal. No Consultório: 150 min de prontuário em tempo real ("cerca de 10 consultas de 15 min"), 60 min de teleconsulta, 50 exames lidos por IA, 30 conversas da Care, 300 confirmações e 700 mensagens. No Care: 300 min, 90 min, 100 exames, 60 conversas. No Profissional: 750 min (~50 consultas), 150 min, 200 exames, 120 conversas. "Resumo do caso" só a partir do Care.
- Receita, atestado e pedido de exames pela Memed, com ICP-Brasil.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Teleconsulta por link | Sala com link pessoal, sem instalar; teste de câmera e microfone; data de nascimento em aparelho novo; termo antes de entrar; sala de espera; queda não encerra; sala fecha por inatividade | só anunciada | [teleconsulta](https://vincare.app/funcionalidades/teleconsulta-com-transcricao/), 29/12 | tem: link fixo pelo navegador, sala de espera e termo (`public/js/portal/portal-sala.js`, `public/js/portal/portal-espera.js`, `public/js/tele/`) |
| Transcrição da teleconsulta | Sem ação extra, falas do profissional e do paciente identificadas; prontuário preenchido em tempo real ao lado do vídeo; sem consentimento, nada é transcrito; na nutrição, só vídeo | só anunciada (demo do site com dados fictícios) | [teleconsulta](https://vincare.app/funcionalidades/teleconsulta-com-transcricao/), 29/12 | tem: trechos de ~50 s transcritos na chamada do médico, com revisão (`public/js/tele/tele-transcricao.js`) |
| Consulta presencial transcrita | Microfone do computador capta a conversa com o "sim" do paciente registrado; pausa e retoma | só anunciada | [funcionalidades](https://vincare.app/funcionalidades/), 29/12 | não tem: presencial é por ditado (`public/js/recorder.js`); já é a S-004 |
| Ditado | O profissional dita, a IA põe nas partes do modelo; preenche só o vazio e não troca o que ele escreveu; áudio descartado | só anunciada | [funcionalidades](https://vincare.app/funcionalidades/), 29/12 | tem: ditado → JSON por campo → texto por código (`public/js/template.js`, `server/lib/prontuario-prompt.js`) |
| Dose sinalizada | A IA aponta trechos duvidosos com medicamento e dose; o médico corrige e marca "conferido" | só anunciada (demo) | [página inicial](https://vincare.app/), 29/12 | tem em parte: a revisão destaca campo vazio e vital fora de faixa (`PRODUCT.md`), sem marca de trecho duvidoso; temas da S-007 e da S-020 |
| Vocabulário próprio da transcrição | A VinCare mantém uma lista de termos médicos e o profissional acrescenta os dele (remédios, expressões) | só anunciada | [funcionalidades](https://vincare.app/funcionalidades/), 29/12 | tem em parte: lista fixa no código, igual para todos (`WHISPER_CONTEXT_PROMPT` em `server/lib/groq.js`); sem lista do médico → **S-039** |
| Busca dentro do prontuário | Escreve remédio, sintoma ou palavra e acha em qual atendimento está | só anunciada (a Voa também anuncia "pesquisa no prontuário" no [preço](https://voa.health/precos)) | [funcionalidades](https://vincare.app/funcionalidades/), 29/12 | não tem: a busca de Atendimentos é só pelo nome do paciente (`public/js/atendimentos-ios-dados.js`, `public/js/historico-ui.js`) → **S-040** |
| Resumo do caso por IA | Três blocos antes da consulta: "Última consulta", "Desde então", "Em aberto" | só anunciada | [planos](https://vincare.app/planos-comparativo/), 29/12 | não tem; fora: texto clínico escrito pela IA contraria o invariante 1 (`CLAUDE.md` do calima); a versão por código é a S-035 |
| Campo "Uso de IA" | Frase automática diz onde a IA ajudou | só anunciada | [funcionalidades](https://vincare.app/funcionalidades/), 29/12 | a confirmar; fora: tema da CFM 2.454 (itens D1 a D4 em espera por ordem do Cássio) |
| Questionário pré-consulta | Modelos por especialidade; paciente responde no celular sem senha; respostas ao lado da nota como relato do paciente; incorpora uma a uma | só anunciada | [questionário](https://vincare.app/funcionalidades/questionario-pre-consulta/), 29/12 | não tem: já é a S-001 (evidência acrescentada) |
| Exames lidos por IA | PDF ou foto do paciente ou do WhatsApp; IA extrai valor, unidade e faixa; gráfico de evolução; "não interpreta" | só anunciada | [exames](https://vincare.app/funcionalidades/exames/), 29/12 | não tem; travada: o exame leva o nome do paciente à IA (invariante 2) — evidência na S-003 |
| Exame enviado pelo paciente | Pela área do paciente ou pelo WhatsApp; arquivo repetido descartado | só anunciada | [exames](https://vincare.app/funcionalidades/exames/), 29/12 | já é a S-029 (evidência acrescentada) |
| Registro concluído travado e adendo | Ao concluir, trava com data, hora e código de integridade; correção por adendo | só anunciada | [funcionalidades](https://vincare.app/funcionalidades/), 29/12 | já é a S-034 (evidência acrescentada) |
| Importação | Pacientes por CSV, Excel ou ZIP, com prévia; prontuários antigos pela equipe da VinCare | só anunciada | [importação](https://vincare.app/funcionalidades/importacao-de-pacientes-e-prontuarios/), 29/12 | já é a S-032 (evidência acrescentada) |
| Retorno | Prazo no atendimento; lista de vencidos; até 3 lembretes no WhatsApp | só anunciada | [funcionalidades](https://vincare.app/funcionalidades/), 29/12 | tem: retorno na ficha (`public/js/paciente-retorno.js`); lembrete por WhatsApp fica fora (avisos só por e-mail) |
| Fechar agenda | Antes de fechar feriado ou férias, mostra as consultas afetadas; a Care remarca | só anunciada | [funcionalidades](https://vincare.app/funcionalidades/), 29/12 | não tem: já é a S-038 (evidência acrescentada) |
| Agenda no calendário do celular | Link pessoal só leitura para Google, Apple ou Outlook | só anunciada | [funcionalidades](https://vincare.app/funcionalidades/), 29/12 | tem em parte: .ics no e-mail de cada consulta e espelho no Google só do dono (`server/lib/ics.js`, `server/server.js`); só na ficha: valor baixo e, com nome do paciente, esbarra no invariante 2 |
| Acompanhantes e compartilhar tela | Até 3 acompanhantes com link e aceite próprios; compartilhar tela | só anunciada | [funcionalidades](https://vincare.app/funcionalidades/), 29/12 | a confirmar (não achei `getDisplayMedia` em `public/js/tele`); só na ficha: compartilhar tela já ficou fora com nota 3 na ficha da iazzo |
| Care no WhatsApp | Marca, remarca, cancela, informa valor e convênio; retoma conversa parada; identifica-se como assistente virtual; dúvida clínica vai à equipe com filtro de dose e diagnóstico; sinal de emergência → SAMU 192; renovação de receita registrada para o médico decidir | só anunciada | [funcionalidades](https://vincare.app/funcionalidades/), 29/12 | tem: Secretária IA no WhatsApp (fora do repo; `workstations/Secretaria_IA/MEMORY.md`); evidência na S-022 |
| Confirmação e lembretes | Modelos aprovados pela Meta, botões confirmar/remarcar, avisos entre 8h e 20h | só anunciada | [confirmação](https://vincare.app/funcionalidades/confirmacao-e-lembretes/), 29/12 | fora: avisos ao paciente só por e-mail |
| Financeiro e convênios | Recebimentos, recibos, convênio e carteirinha, pagamento antecipado | só anunciada | [funcionalidades](https://vincare.app/funcionalidades/), 29/12 | fora: o Calima cobra a teleconsulta avulsa pelo portal (Asaas) e não tem financeiro de consultório |

## Design e estrutura

- **Venda × produto:** o site é caprichado e tem demonstrações interativas com dados fictícios (agenda, sala, nota SOAP com trecho de dose sublinhado para "marcar como conferido"). São montagens do próprio site, então valem como "só anunciada". Não vi tela real, app nas lojas nem ajuda: toques e fluxo de verdade, "não deu para ver".
- **O que parece bom (no que o site mostra):** a revisão gira em torno de pendências concretas ("Confira o trecho sinalizado para concluir") e o botão de concluir fica preso até o médico tratar o trecho. É o mesmo princípio do Calima (revisão óbvia, médico revisor final) aplicado à transcrição. O estado "paciente não consentiu" tem tela própria e calma, sem cara de erro.
- **O que pesa contra:** o produto é largo (258 recursos, menu lateral com Agenda, Caixa, Pacientes, Salas, Pendências, Financeiro, Relatórios, Configurações) e tudo é medido em cotas (minutos, conversas, mensagens, exames). É o desenho de gestão de clínica que o `PRODUCT.md` do Calima evita, e a cota de 150 min no plano de R$ 149 é pouco para quem dá plantão.
- Prints: [página inicial no celular](https://agente.cassiogon.tech/prints/fa9c25f27588b1632b9dfe9263d8abae.jpg) (conversa da Care e chamada ao teste), [teleconsulta no computador](https://agente.cassiogon.tech/prints/01567ba89ad9d81825ae7f9e7dfee85f.jpg) (selos "sala de espera", "transcrita", "prontuário ao lado do vídeo"), [preços no celular](https://agente.cassiogon.tech/prints/ae8d7aeb69cd54ddedfdac1486b83fb2.jpg).

## Lacunas

- Tela real do produto, central de ajuda, changelog, notas de versão: não achei.
- App iOS ou Android: a busca nas lojas não trouxe nada com esse nome.
- Termos de uso e política de privacidade: `/termos-de-uso/` dá 404; não achei o endereço certo.
- Qual IA transcreve e para onde vai o áudio e o nome do paciente: o site não diz.
- Empresa por trás (o WhatsApp de contato tem DDD 61): não conferido.

## Vale criar conta?

**Não.** As páginas públicas descrevem o fluxo com detalhe suficiente para as sugestões de hoje. O teste não pede cartão, mas não achei os termos de uso para conferir o que dizem sobre uso por concorrente e dados de teste, nem se o cadastro exige registro profissional. Decisão do Cássio.

## Histórico

- 2026-12-29: ficha criada (primeira vez no vigia).
