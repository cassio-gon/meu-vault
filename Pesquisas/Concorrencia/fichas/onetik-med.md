---
title: OneTik Med — ficha de concorrente
estudado_em: 2026-12-10
site: https://onetikmed.com/
cobertura: parcial
area: Concorrencia
source: routine
---

# OneTik Med

## Resumo

Sistema brasileiro para consultório e clínica (Foz do Iguaçu, PR), versão para saúde da OneTik, plataforma de agendamento com secretária de IA no WhatsApp que também atende barbearias e salões. Lançou o vídeo da versão "Med" no início de dezembro de 2026. Junta secretária de IA no WhatsApp (responde, agenda, lembra, cobra por Mercado Pago, faz follow-up de quem sumiu), gravação da consulta que escreve resumo e sugere o prontuário campo a campo, anamnese por link, receita pela Memed, comparativo de exames lido por IA, ferramentas de marketing (edição de vídeo, posts, anúncios na Meta e no Google) e conector MCP para Claude, ChatGPT, Grok e Muse. O diferencial que vendem é o serviço: a equipe deles monta a conta, treina a secretária e migra os pacientes. Usa a OpenAI para a secretária, a transcrição e o resumo. A ajuda é o blog, com tutoriais passo a passo e telas reais, o que dá boa documentação; o painel não foi visto ao vivo e o app nas lojas é o genérico da OneTik (5+ downloads no Google Play), por isso a cobertura é **parcial**.

## Público e preço

- Público: consultórios e clínicas pequenas (até 5 profissionais no plano), de várias áreas: médicos, nutricionistas, endocrinologistas, cirurgia plástica, tricologia, dentistas, fisioterapeutas, osteopatas, psicólogos. Parceiros na vitrine são sobretudo estética, nutrição e nutrologia.
- Preço: plano único "a partir de R$ 399,99/mês" (R$ 299,99/mês no anual, R$ 3.599,91/ano), até 5 profissionais, créditos de IA inclusos e recarga pelo painel; acima de 5 profissionais, sob consulta. 30 dias grátis, sem fidelidade; o teste é liberado numa conversa de WhatsApp com a equipe. Fonte: [onetikmed.com](https://onetikmed.com/) e [/medicos](https://onetikmed.com/medicos), lidas em 10/12/2026.
- Termos: cobrança por Stripe ou Mercado Pago; aviso de 30 dias para mudar preço ([termos, seção 4](https://onetikmed.com/termos), em vigor desde 04/12/2026).

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Gravar a consulta presencial inteira | Botão Gravar no agendamento confirmado; antes, a tela pergunta "O cliente autorizou a gravação?" e registra o aceite no nome do profissional; sobe em partes de 2 min; o app grava com a tela bloqueada | documentada (tutorial com telas) | [blog: gravação](https://onetikmed.com/blog/gravacao-da-consulta-prontuario-com-ia) (29/11) e [gravar pelo celular](https://onetikmed.com/blog/gravar-consulta-presencial-pelo-celular) (03/12), lidos em 10/12/2026 | tem em parte: no presencial, só o ditado do médico (`public/js/recorder.js`, `public/js/app.js`); as duas pontas só na teleconsulta (`public/js/tele/tele-transcricao.js`). Destino: S-004 (evidência acrescentada) |
| Gravação da consulta online | A "secretária" entra sozinha na sala do Google Meet 5 min antes, com o nome "Gravação", e avisa no chat da sala | documentada | [blog: gravação](https://onetikmed.com/blog/gravacao-da-consulta-prontuario-com-ia); [privacidade, seção 6](https://onetikmed.com/privacidade) | tem: a teleconsulta própria transcreve as duas pontas (`public/js/tele/tele-transcricao.js`), com termo antes da sala (`public/js/portal/portal-sala.js`). O aviso durante a chamada: S-019 (evidência acrescentada) |
| Prontuário sugerido campo a campo | Cada campo do modelo recebe uma sugestão com Aceitar e Ignorar; "Aceitar todas"; não sobrescreve o que o médico já escreveu; campo numérico só com número dito | documentada | [blog: gravação](https://onetikmed.com/blog/gravacao-da-consulta-prontuario-com-ia) | tem: IA devolve JSON por campo e o texto é montado por código; revisão obrigatória (`server/lib/prontuario-prompt.js`, `public/js/template.js`, `public/js/prontuario-leitura-ui.js`) |
| Trecho de origem de cada sugestão | Ícone de aspas abre o "Trecho da gravação" de onde veio a sugestão; no resumo, clicar numa frase mostra o trecho falado; transcrição com busca | documentada | [blog: gravação](https://onetikmed.com/blog/gravacao-da-consulta-prontuario-com-ia) | tem em parte: a transcrição fica visível e editável antes de gerar (`public/js/app.js`, `#inp-transcricao`); a revisão não mostra de que trecho veio cada campo (`public/js/prontuario-leitura-ui.js`, sem "trecho"/"origem"). Destino: **S-020** |
| Áudio guardado sem internet | Sem conexão, o aviso mostra "sem conexão, guardando" e envia quando a rede volta | documentada | [blog: gravar pelo celular](https://onetikmed.com/blog/gravar-consulta-presencial-pelo-celular) | tem em parte: último áudio só em memória, com "Tentar transcrever de novo" (`public/js/app.js`). Destino: S-010 (evidência acrescentada) |
| Avaliação física ditada | Em nutrição, nutrologia e endocrinologia, "peso 82 e 4", "dobra tríceps 12" viram campos da avaliação; avisa quando o lado não foi dito ou o valor está longe da última avaliação | documentada | [blog: gravar pelo celular](https://onetikmed.com/blog/gravar-consulta-presencial-pelo-celular) | tem em parte: vitais detectados no ditado (`public/js/app.js`, `public/js/vitals.js`); sem antropometria nem comparação com a medida anterior. Fica só na ficha: nutrição ainda não tem conta no Calima |
| Anotações sobre o paciente | Até 5 anotações por consulta do que o paciente contou (rotina, preferências), usadas pela secretária no WhatsApp | documentada | [blog: gravação](https://onetikmed.com/blog/gravacao-da-consulta-prontuario-com-ia) | a confirmar: há cartão de Anotações do médico (`public/js/anotacoes.js`), sem extração pela IA. Fica só na ficha: levar o que o paciente contou à secretária esbarra no invariante 2 do `CLAUDE.md` do calima |
| Comparativo de exames por IA | A IA lê os laudos (PDF ou foto), junta o mesmo exame entre laboratórios, monta tabela por data com "O que mudou" (saiu, voltou, segue fora da referência do laudo); clicar no valor mostra o trecho do laudo; PDF ao paciente | vista em tela (tela no tutorial) | [blog: comparar exames](https://onetikmed.com/blog/como-comparar-exames-do-paciente) (27/11), lido em 10/12/2026 | não tem: sem leitura de exame por IA (`server/lib/` só tem prontuário, atendimento e registro psi). Destino: S-003 (travada; evidência acrescentada) |
| Anamnese por link antes da consulta | A secretária envia o link; respostas ficam na ficha com data | só anunciada | [FAQ da página inicial](https://onetikmed.com/) | não tem (check-in de um botão, `public/js/portal/portal-checkin.js`). Destino: S-001 (evidência acrescentada; não conta na nota) |
| Secretária de IA no WhatsApp | Responde com o cadastro e a base de conhecimento; oferece horário livre e marca após confirmação; remarca e cancela; entende áudio; dúvida clínica vai ao profissional; o profissional assume a conversa e a IA pausa | documentada | [termos, seção 5](https://onetikmed.com/termos); [página inicial](https://onetikmed.com/); [Google Play](https://play.google.com/store/apps/details?id=io.onetik.app&hl=pt_BR) | tem: Secretária IA do lado do paciente (n8n + Chatwoot + Cloud API + Haiku; `workstations/Secretaria_IA/MEMORY.md` do claude-config) |
| Uma secretária por profissional | Cada profissional conecta o próprio WhatsApp e ganha uma secretária só dele, com a agenda e os valores dele | só anunciada | [página inicial, "Modelos de atendimento"](https://onetikmed.com/) | em piloto: add-on "Secretária por médico" (`workstations/Secretaria_IA/PILOTO-MULTI-MEDICO.md`). Referência de preço, não sugestão |
| Follow-up automático | A IA volta a escrever para quem parou de responder (leads, faltou, tentou agendar); no máximo 1 por dia, até 30 por número; para quando a pessoa pede | documentada (tela no tutorial) | [blog: follow-up](https://onetikmed.com/blog/follow-up-no-whatsapp-com-ia) | não tem. Fica de fora: escrever fora da janela de 24 h pede modelo pago da Meta, e os avisos do Calima ao paciente são só por e-mail (`PENDENCIAS.md`, Notificações, decisão de 12/11) |
| Lembretes por WhatsApp | Véspera e 1 h antes; o paciente confirma ou remarca respondendo | só anunciada | [página inicial](https://onetikmed.com/) | tem por e-mail (confirmação e lembrete da véspera, `PENDENCIAS.md`, Notificações frente 2). WhatsApp fica de fora pelo mesmo motivo |
| Pagamento antes da consulta | Pix, cartão ou link no WhatsApp, pelo Mercado Pago na conta do profissional; pacotes e planos mensais | só anunciada | [página inicial](https://onetikmed.com/); [termos, seção 8](https://onetikmed.com/termos) | tem em parte: teleconsulta avulsa paga pelo portal (Asaas); pacotes ao paciente desligados (`docs/superpowers/specs/2026-09-14-plano-paciente-desligado-design.md`) |
| Receita | Pela Memed, com o certificado do médico, registrada na ficha | só anunciada | [página para médicos](https://onetikmed.com/medicos) | tem: receita própria, C1 e modelos (`public/js/receita-ui.js`, `public/js/receita-c1-ui.js`) |
| Conector MCP para IAs externas | Claude, ChatGPT, Grok, Muse, Codex: a IA vê agenda, fichas, prontuários e resumos das consultas com o cargo de quem conectou, e pode agir (remarcar, mandar recado) | documentada | [blog: conectar a sua IA](https://onetikmed.com/blog/conectar-onetik-med-a-sua-ia) (05/12); [privacidade, seção 8](https://onetikmed.com/privacidade) | não tem: nenhuma menção a MCP ou conector em `public/`, `server/` ou `site/`; o servidor não consegue ler os dados cifrados. Destino: **S-021** (travada) |
| Marketing (vídeo, posts, anúncios, tendências) | IA edita vídeo, faz carrossel e story, posta no Instagram, Facebook e YouTube, cria campanha na Meta e no Google | só anunciada | [página inicial](https://onetikmed.com/) | não tem. Fica de fora: fora do escopo do produto (PRODUCT.md) |
| Implantação e migração pela equipe | Equipe cadastra serviços, monta modelos, treina a secretária, conecta o WhatsApp e traz pacientes de iClinic, Feegow, Doctoralia, Amplimed, PsicoManager etc. | só anunciada | [página inicial](https://onetikmed.com/) | não tem migração assistida. Fica de fora: serviço, não função; muda a estrutura |
| Login sem senha | Celular + código no WhatsApp | documentada | [termos, seção 3](https://onetikmed.com/termos) | não se aplica: o Calima deriva a chave da senha (invariante 2) |

## Design e estrutura

- **Página de venda:** clara, laranja e lilás com mascote de gato em 3D, frases curtas ("Você só atende. A gente cuida do resto."), e cada função ilustrada por um mini cartão de interface (gravação, resumo, Aceitar/Ignorar). No celular, o topo é legível e o botão "Testar grátis" abre o WhatsApp ([print](https://agente.cassiogon.tech/prints/cb9cdfaf8ebd7e7b5c32b14a6e09d749.jpg)). É página de venda: não prova o app.
- **Telas reais vistas (tutoriais do blog):** o comparativo de exames é uma folha limpa, com datas em pílulas, o bloco "O que mudou" no topo e tabela com Δ e referência ([print](https://agente.cassiogon.tech/prints/361a12ce48c3929898fc2a0fdc731e4e.jpg)); a chave "Gravar agendamentos" é um modal simples com duas chaves ([print](https://agente.cassiogon.tech/prints/526311632f8cc82fd909776f759a6ee0.jpg)). O que funciona: cada sugestão da IA tem um caminho de volta à fonte (aspas → trecho), e "Nada entra sem você aceitar" aparece em todo lugar.
- **App:** o do Google Play é o genérico da OneTik (agenda, faturamento, fechamento, conversas), tema escuro com mascote nas capturas ([print](https://agente.cassiogon.tech/prints/1ce82e2f43ae60336e27a697595b8187.jpg)). As capturas são de divulgação. 5+ downloads, sem avaliações.
- **Toques:** gravar no presencial = abrir o agendamento → Gravar → Autorizou (3 toques, pelo tutorial). Aceitar o prontuário = aba Prontuário → Aceitar todas, ou campo a campo. Não deu para ver o primeiro uso, os estados vazios nem os erros.
- **Comparação com PRODUCT.md e DESIGN.md:** a ideia boa para o Calima é o trecho de origem na revisão (S-020), que reforça o "revisão obrigatória" sem mudar a cara. O resto (marketing, painel de anúncios, Galeria, comissões e PDV) é cara de ERP e de SaaS genérico, que o PRODUCT.md rejeita.

## Lacunas

- Painel do profissional ao vivo (só telas dos tutoriais).
- Preço exato acima do "a partir de" e o custo dos créditos de IA por consulta gravada.
- Se a receita Memed e a gravação funcionam no app iOS (não achei o app na App Store; o Google Play é o genérico).
- Como o prontuário é guardado (cifra, guarda de 20 anos, assinatura do prontuário).
- Teleconsulta própria: não há; o online é pelo Google Meet do profissional.

## Vale criar conta?

Não. O material público (tutoriais com telas, termos e privacidade inteiros) já mostra as funções centrais; o que falta (painel ao vivo, créditos) não muda as sugestões. Além disso, o teste só é liberado numa conversa de WhatsApp com a equipe, e os termos proíbem copiar, modificar ou fazer engenharia reversa da plataforma sem autorização ([termos, seção 9](https://onetikmed.com/termos)).

## Histórico

- 2026-12-10: ficha criada (rotina das 04h30), cobertura parcial. Sugestões: S-020 nova, S-021 travada; evidência acrescentada em S-001, S-003, S-004, S-010 e S-019 (esta subiu de 6 para 7).
