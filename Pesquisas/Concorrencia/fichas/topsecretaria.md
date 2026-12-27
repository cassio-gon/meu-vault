---
title: topSecretária — ficha de concorrente
estudado_em: 2026-12-27
site: https://topgpt.com.br/topsecretaria
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Secretária de IA no WhatsApp ("Íris") com um sistema de clínica por baixo: agenda por profissional, cadastro, prontuário médico, odontológico e psicológico, anamnese por link e receita eletrônica com assinatura no servidor e numeração do SNCR. É da TOPGPT Tecnologia LTDA (CNPJ 68.949.851/0001-19, número de Minas Gerais), que também tem agentes de demonstração (topChef, topDigitador). Vende por clínica, a partir de R$ 97,34/mês, sem cartão no cadastro. Não tem escriba: o site diz, em mais de uma página, que a IA não escreve no prontuário. Concorre com a Secretária IA do Calima e com o piloto da Secretária por médico, não com o ditado.

Cobertura **parcial**: li a página principal (planos e FAQ), funcionalidades, para médicos (com print no celular), prontuário eletrônico (com print), anamnese digital, agendamento, antecipação, remarcação do dia, retorno de pacientes, receita eletrônica, a política de privacidade e um texto do blog sobre IA no WhatsApp, pelo mapa do site (56 URLs). Não há central de ajuda, changelog, termos de uso nem app nas lojas (a busca só achou o site e reels do Instagram). Não abri os vídeos de demonstração nem conversei com os números de teste no WhatsApp (seria falar com o produto, fora da regra).

## Público e preço

Clínicas e consultórios de médicos, dentistas e psicólogos (há também uma página para pet shop). Preços lidos em 27/12/2026 em [topSecretária](https://topgpt.com.br/topsecretaria):

| Plano | Preço/mês | O que traz |
|---|---|---|
| Básico | R$ 97,34 | IA 24 h no número da clínica, agenda com confirmação e lembrete, retomada de conversas, cadastro, prontuário e anamnese, 50 confirmações e lembretes por mês |
| Master | R$ 149,90 | + 20 GB de arquivos, 100 confirmações/mês; ativação com especialista |
| Avançado | R$ 290,90 | + mensagens personalizadas, 100 GB, 300 confirmações/mês |

Mensal, sem fidelidade, cadastro com nome, WhatsApp e e-mail, sem cartão. Clínica recém-aberta ganha 3 meses do Básico (a equipe confere a data de abertura). O preço é por clínica, não por profissional; o site não diz quantos profissionais cabem em cada plano. O FAQ manda ver o "período de teste" nos cartões, mas os cartões não mostram nenhum.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Agendamento pelo WhatsApp | Texto ou áudio, 24 h, só horários livres; com vários médicos pergunta com quem; paciente novo vira cadastro; não sincroniza com Google Agenda | só anunciada | [agendamento](https://topgpt.com.br/topsecretaria/agendamento), 27/12 | tem: Secretária IA no WhatsApp (n8n, fora do repo; `workstations/Secretaria_IA/MEMORY.md` no claude-config) e agendamento pelo portal (`public/js/portal/portal-agendar.js`) |
| Confirmação e lembrete | WhatsApp 48 h antes e no dia; cota mensal por plano | só anunciada | [funcionalidades](https://topgpt.com.br/topsecretaria/funcionalidades), 27/12 | tem em parte: lembrete na véspera por e-mail (`server/lib/lembrete-paciente.js`); por WhatsApp não, e não entra sugestão (avisos ao paciente só por e-mail) |
| Antecipação de consultas | Fila de quem já tem consulta; o horário que o paciente cancela é oferecido a um de cada vez, com prazo; uma oferta por dia, das 8h às 20h; dois silêncios tiram da fila | só anunciada | [antecipação](https://topgpt.com.br/topsecretaria/antecipacao-de-consultas), 27/12 | não tem → já é a S-023 (evidência acrescentada) |
| Remarcar o dia inteiro | O profissional pede na conversa ("todos do dia 14 para o 16"); a Íris lista quem muda e quem fica de fora (horário ocupado no dia novo, sem telefone), espera o SIM e avisa cada paciente, que aceita ou pede outro horário | só anunciada | [remarcação do dia](https://topgpt.com.br/topsecretaria/remarcacao-do-dia), 27/12 | não tem: só remarca uma consulta por vez (`public/js/agenda-remarcar.js`); busca por "em lote", "dia inteiro" (só evento de dia inteiro, `public/js/agenda-form.js`), "imprevisto" vazia → S-038 |
| Retorno | Data, motivo e profissional no cadastro; no dia, a Íris reserva um horário e convida; envio manual pela lista do dia ou automático | só anunciada | [retorno](https://topgpt.com.br/topsecretaria/retorno-de-pacientes), 27/12 | tem em parte: retorno com prazo e link ao portal, sem motivo (`public/js/paciente-retorno.js`) → S-027 (evidência acrescentada); convite por WhatsApp fica fora (avisos só por e-mail) |
| Retomada de conversas paradas | Mensagem em horário comercial a quem sumiu depois da avaliação; começa desligada | só anunciada | [funcionalidades](https://topgpt.com.br/topsecretaria/funcionalidades), 27/12 | não entra: é captação comercial pelo WhatsApp, fora do produto e da regra de avisos |
| Prontuário | Por área (médico, odonto, psico) no mesmo paciente; problemas com CID opcional; evolução que não se edita nem apaga (correção é novo registro); só perfis clínico e gestor leem, com cada acesso registrado | só anunciada | [prontuário](https://topgpt.com.br/topsecretaria/prontuario-eletronico) e [para médicos](https://topgpt.com.br/topsecretaria/para-medicos), 27/12 | tem em parte: prontuário por ditado; excluir atendimento é definitivo (`server/routes/records.js`) → S-034 (evidência acrescentada); registro de acesso da equipe não se aplica (conta de um profissional) |
| Alertas no topo da ficha | Alergia, anticoagulante, gestação, anotados ou vindos da anamnese | só anunciada | [prontuário](https://topgpt.com.br/topsecretaria/prontuario-eletronico), 27/12 | tem em parte → S-015 (evidência acrescentada) |
| Anamnese por link | O paciente responde no celular, sem senha, retoma pelo mesmo link; validade de 1 a 90 dias; modelos clonáveis; respostas marcadas viram alertas; fechada fica imutável | só anunciada | [anamnese digital](https://topgpt.com.br/topsecretaria/anamnese-digital), 27/12 | não tem → S-001 (evidência acrescentada) |
| Arquivo do paciente na ficha | O que o paciente manda na conversa (ex.: radiografia) vai para a aba Arquivos | só anunciada | [prontuário](https://topgpt.com.br/topsecretaria/prontuario-eletronico) (print), 27/12 | tem em parte: foto só durante a teleconsulta (`server/routes/portal-fotos.js`) → S-029 (evidência acrescentada) |
| Receita eletrônica | Simples, antimicrobiano, controle especial e notificações nos modelos oficiais; tipo escolhido pela substância; número do SNCR com o login gov.br do médico; assinatura com e-CPF A1 guardado no servidor (A3 não serve); PDF na conversa do paciente; conferência e cancelamento visíveis à farmácia | só anunciada | [receita eletrônica](https://topgpt.com.br/topsecretaria/receita-eletronica), 27/12 | tem em parte: receita e C1 em papel; assinatura no VIDaaS, fora do app (`docs/superpowers/specs/2026-08-13-assinatura-digital-vidaas-design.md`); "a C1 eletrônica só vale emitida por sistema ligado ao SNCR (RDC 1.000/2025), que o Calima não é" (`public/js/receita-c1-texto.js`). **Já está nas pendências** (Lote 2, `PENDENCIAS.md`: "Faltam a C1 digital, que exige sistema ligado ao SNCR"). Cancelamento visível → S-028 (evidência acrescentada) |
| Orçamento assinado | Odontologia: o paciente assina no celular com biometria, PDF e protocolo | só anunciada | [funcionalidades](https://topgpt.com.br/topsecretaria/funcionalidades), 27/12 | não entra: odontologia não tem conta no Calima |
| Bloqueio de agenda pelo WhatsApp | O profissional pede à Íris e o horário fica ocupado | só anunciada | [para médicos](https://topgpt.com.br/topsecretaria/para-medicos), 27/12 | tem em parte: compromisso na agenda do app (`public/js/agenda-form.js`); pedido por WhatsApp é coisa do piloto da Secretária por médico, sem sugestão |
| Supervisão humana | Todas as conversas no painel; responder pelo painel pausa a IA naquela conversa | só anunciada | [topSecretária, FAQ](https://topgpt.com.br/topsecretaria), 27/12 | tem: Chatwoot da Secretária IA (`workstations/Secretaria_IA/MEMORY.md`) |
| Diz que é IA | FAQ: "É uma inteligência artificial, não uma pessoa"; o blog responde de forma vaga se o paciente precisa saber | só anunciada | [FAQ](https://topgpt.com.br/topsecretaria) e [blog, 16/11](https://topgpt.com.br/blog/ia-no-whatsapp-e-permitida-regras-para-clinicas), 27/12 | a confirmar → S-022 (contexto acrescentado; não deu para ver a primeira mensagem da Íris) |
| O que não faz | Atestado; cobrança e pagamento; escrever no prontuário | só anunciada | [funcionalidades, FAQ](https://topgpt.com.br/topsecretaria/funcionalidades), 27/12 | o Calima tem atestado (fora do iOS) e cobra a teleconsulta avulsa (`server/lib/planos.js`, `CONSULTA_AVULSA_CENTS`) |

## Design e estrutura

- **Não deu para ver o app.** Não há tela do painel no site, só simulações de conversa de WhatsApp em HTML e uma ilustração da "Íris" (personagem). A personagem tem nome e rosto; o PRODUCT.md do Calima rejeita chatbot como interface do produto, então isso não se aplica ao app, só à secretária.
- **O que o site faz bem:** cada função tem a mesma estrutura de quatro blocos: "Como funciona" em 3 passos, "O que a clínica decide", "O que fica de fora" e FAQ. Os limites são ditos sem rodeio ("Atestado ainda não faz parte do produto", "A agenda não sincroniza com o Google Agenda", "A Íris não escreve no prontuário"). É um bom modelo de honestidade para as páginas do Calima, sem copiar o texto.
- **Fluxo com confirmação explícita:** na remarcação do dia, a IA mostra a lista e quem ficou de fora com o motivo, e só age depois de um "SIM" que vale só para aquela lista. É o mesmo princípio da revisão obrigatória do Calima, aplicado à agenda.
- **Celular:** a página para médicos no iPhone é legível, com botões grandes, mas o banner de cookies cobre um terço da tela ([print](https://agente.cassiogon.tech/prints/9fc2c4c8b77b7873f3e6dc4b09981b85.jpg)).
- Prints: [prontuário, computador](https://agente.cassiogon.tech/prints/ebb9d5922d155aa3e83150a9c05a8137.jpg) (conversa simulada em que o paciente manda uma radiografia e a Íris guarda na ficha); [para médicos, celular](https://agente.cassiogon.tech/prints/9fc2c4c8b77b7873f3e6dc4b09981b85.jpg) (título, dois botões de WhatsApp e a oferta de 3 meses).
- Contagem de toques, estados vazios, revisão e erros: não deu para ver.

## Lacunas

- Termos de uso: não há link no site; a política de privacidade (vigente desde 02/06/2025) é genérica de aplicativo e não fala de dado de saúde, do modelo de IA usado nem de onde os dados ficam.
- Qual modelo de IA a Íris usa e se o conteúdo das conversas vai a terceiros: não encontrado nas páginas lidas.
- Quantos profissionais cabem em cada plano e qual é o período de teste: não encontrado.
- Telas reais do painel, da agenda e do prontuário: não encontradas.
- Vídeos de demonstração (21 a 40 s): não abertos.
- Páginas para dentistas, psicólogos, WhatsApp para clínicas, follow-up, orçamento assinado e o resto do blog: não lidas.

## Vale criar conta?

Não. O que importa para o Calima (como a Íris conversa e como ela trata o pedido clínico) se vê melhor pelo número de teste "como paciente" do que por uma conta, e falar com o produto é decisão do Cássio, fora desta rotina. O cadastro não pede cartão nem registro profissional, mas cria uma clínica e liga um número à API da Meta. Não há termos de uso publicados para conferir o que dizem sobre robôs, concorrentes ou dados de teste.

## Histórico

- 2026-12-27: ficha criada (topSecretária apareceu no vigia de 23/12).
