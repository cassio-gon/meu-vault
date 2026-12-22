---
title: MedLite
estudado_em: 2026-12-22
site: https://www.medlite.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Software de consultório particular (Medlite Tratamento de Dados LTDA, São Paulo, fundada em 2025). Junta prontuário com campos que o médico configura, agenda, teleconsulta pelo Google Meet, assinatura digital (BirdId incluído e VIDaaS), secretária no WhatsApp conectado por QR Code (confirmação 48 h antes, lembrete e, com a IA ligada, marcar, remarcar e cancelar), agendamento online, financeiro, chat da equipe, CRM por e-mail e ASO. O "Prontuário com IA" é novo: capta a conversa pelo reconhecimento de voz do navegador (Chrome ou Edge), e ao parar a IA sugere o preenchimento de cada campo do prontuário do próprio médico. O médico marca o que entra e aplica. O que já está escrito é preservado, e o que não tem campo vai para uma lista "Para o médico conferir". Apareceu no vigia em 21/12/2026.

Cobertura **parcial**: li a página inicial pelo mapa do site (36 páginas), planos, funcionalidades, prontuário com IA, secretária virtual, teleconsulta, chat da equipe, FAQ, quem somos, termos de uso e a ficha do Google Play, e tirei 3 prints. Não há central de ajuda nem changelog públicos. As telas do site são animações "baseadas nas telas do MedLite", com dados fictícios, então as trato como só anunciadas. A única tela real vista é a 1ª captura do Google Play (painel "Visão Geral").

## Público e preço

- Médico e clínica particular (o termo de uso também cita dentista). O app Android tem 10+ downloads, atualizado em 21/12/2026.
- **Gratuito:** R$ 0, permanente e sem cartão. Por consultório: 1 médico, 30 pacientes e 100 prontuários (no máximo 4 por paciente, sem renovação mensal). O prontuário só aceita edição por 48 h depois de aberto. Sem IA, teleconsulta, assinatura, WhatsApp e financeiro.
- **Profissional:** R$ 89/mês por profissional de saúde, com desconto de até 15% com 20 profissionais. Ilimitado, IA de transcrição "sem limite de uso", teleconsulta, BirdId, IA no WhatsApp e financeiro. Sem fidelidade, cobrado pela Stripe.
- **Teste:** 7 dias do Profissional, **com cartão no início** e cobrança automática no fim.
- Cancelamento: os dados ficam 30 dias para exportação (um JSON por paciente, gerado pelo suporte a pedido).
- Fonte: [planos](https://www.medlite.com.br/planos/) e [FAQ](https://www.medlite.com.br/faq/), lidos em 22/12/2026.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Transcrição da consulta com sugestão por campo | "Capturar transcrição" usa a voz do navegador; o MedLite recebe só o texto. Ao parar, a IA recebe a lista de campos do médico e devolve sugestões separadas por campo, com caixa de seleção e texto editável; "Aplicar selecionados" | só anunciada (animação baseada nas telas) | [prontuário com IA](https://www.medlite.com.br/prontuario-com-ia/), 22/12/2026 | tem: ditado e teleconsulta transcritos, campos preenchidos por JSON e texto montado em código (`server/lib/prontuario-prompt.js`, `public/js/template.js`), revisão obrigatória (`public/js/prontuario-leitura-ui.js`). A escuta da consulta presencial inteira é a S-004 (evidência só anunciada) |
| Preservar o que já está escrito | Campo com anotação recebe o novo texto ao final; compara frase a frase e avisa "Este texto já está no prontuário"; sinais vitais só em campo vazio | só anunciada | [prontuário com IA](https://www.medlite.com.br/prontuario-com-ia/), 22/12/2026 | tem em parte: a reavaliação mescla os campos novos sobre os anteriores (`mergeFields` em `public/js/app.js` e `public/js/template.js`). Não entra: o fluxo do Calima é um texto por atendimento, revisado inteiro |
| "Para o médico conferir": o que não tem campo | Hipóteses, medicamentos, procedimentos citados e o que não tem campo no prontuário do médico ficam numa lista à parte, sem entrar sozinhos | só anunciada | [prontuário com IA](https://www.medlite.com.br/prontuario-com-ia/), 22/12/2026 | não tem: os campos são fixos (`RECORD_FIELDS` em `server/lib/prontuario-prompt.js`, sem campo livre), o prompt manda extrair "apenas o conteúdo clínico" e a revisão não mostra o que ficou de fora (`public/js/prontuario-leitura-ui.js`; busca por "ficou de fora", "sem campo", "não coube", "omitido" e "não classificado" sem resultado em `public/js` e `server/lib`) → **S-033** |
| Pressão dita "12 por 8" | Vira 120 × 80 mmHg com aviso; valor fora da faixa é descartado | só anunciada | [prontuário com IA](https://www.medlite.com.br/prontuario-com-ia/), 22/12/2026 | tem: `expandShorthand` em `public/js/vitals.js` e vital fora de faixa destacado na revisão (`public/js/redflags.js`) |
| Retorno tirado da conversa | O prazo combinado vira sugestão de "Lembrete de Retorno", que vem desmarcada porque ligar dispara aviso por WhatsApp | só anunciada | [prontuário com IA](https://www.medlite.com.br/prontuario-com-ia/), 22/12/2026 | tem em parte: retorno escolhido à mão na ficha (`public/js/paciente-retorno.js`) → S-008 (evidência só anunciada, não conta) |
| Anamnese digital antes da consulta | Questionário configurável, enviado sozinho pelo WhatsApp depois da confirmação; respostas ligadas à consulta | só anunciada (descrição da loja e site) | [secretária virtual](https://www.medlite.com.br/secretaria-virtual-whatsapp/) e [Google Play](https://play.google.com/store/apps/details?id=br.com.medlite.app&hl=pt_BR), 22/12/2026 | não tem → S-001 (evidência só anunciada, não conta) |
| Secretária no WhatsApp | WhatsApp conectado por QR Code; confirmação 48 h antes, lembrete depois do "sim"; com IA ligada, marca, remarca e cancela; a recepção responde pelo chat; complemento de cadastro e aviso de CPF divergente; recebe arquivos do paciente (até 10 MB) | só anunciada | [secretária virtual](https://www.medlite.com.br/secretaria-virtual-whatsapp/), 22/12/2026 | tem em parte: secretária IA do Calima no WhatsApp oficial (Cloud API), add-on por médico em piloto (`workstations/Secretaria_IA/`). Fora: a conexão por QR Code não é a API oficial, e o add-on segue em piloto |
| Teleconsulta | Link do Google Meet gerado ao salvar o agendamento com o Google Agenda do médico conectado; o link pode ir pelo WhatsApp | vista em tela (imagem do agendamento no site) | [teleconsulta](https://www.medlite.com.br/teleconsulta/), 22/12/2026 | tem: sala própria por link fixo, sem Google, com transcrição (`public/js/tele/`, `public/js/portal/portal-sala.js`) |
| Assinatura digital | BirdId incluído por médico no Profissional e integração com o VIDaaS; sem numeração SNCR | só anunciada | [planos](https://www.medlite.com.br/planos/) e [FAQ](https://www.medlite.com.br/faq/), 22/12/2026 | tem em parte: a assinatura é feita no VIDaaS, fora do app (resumo do Calima no prompt do vigia). Não entra: incluir certificado é custo e contrato, não função |
| Chat da equipe e aviso de paciente aguardando | Conversas da equipe ligadas ao paciente; o médico ouve um aviso quando a recepção abre a ficha | só anunciada | [chat da equipe](https://www.medlite.com.br/chat-da-equipe/), 22/12/2026 | não tem chat de recepção. Não entra: o Calima é do profissional sozinho, sem recepção (encaixe 1) |
| CRM por e-mail | E-mail de aniversário e convite para voltar, enviados sozinhos | só anunciada | [funcionalidades](https://www.medlite.com.br/funcionalidades/), 22/12/2026 | a confirmar. Não entra: marketing de consultório, longe do plantonista |
| Painel "Visão Geral" | Cartões com confirmações, atendimentos, faltas, recebido, previsto, contas vencidas e aniversariantes | vista em tela (1ª captura do Google Play) | [Google Play](https://play.google.com/store/apps/details?id=br.com.medlite.app&hl=pt_BR), 22/12/2026 | não tem. Não entra: é o painel de métricas que o `PRODUCT.md` rejeita |
| Financeiro, pacotes, ASO | Contas a pagar e a receber, pacotes de consultas, ASO assinado com QR Code (sem PCMSO nem eSocial) | só anunciada | [planos](https://www.medlite.com.br/planos/) e [FAQ](https://www.medlite.com.br/faq/), 22/12/2026 | não tem. Não entra: tem cara de ERP e foge do público |
| Exportação | Um JSON por paciente, gerado pelo suporte a pedido; PDF assinado por consulta | só anunciada | [planos, FAQ](https://www.medlite.com.br/planos/), 22/12/2026 | tem: exportação no próprio app (`public/js/pacientes-export.js`) |

## Design e estrutura

- **Página de venda:** clara e honesta. Cada página repete o que é do Gratuito e o que é do Profissional, avisa "cartão no início" perto do botão e descreve limites (Chrome/Edge, a voz do navegador pode processar o áudio). A animação da transcrição mostra bem a revisão: lista de sugestões por seção, "Marcar todos", "Aplicar selecionados (5)", "Para o médico conferir 2" e "Ver em" cada seção ([print, computador](https://agente.cassiogon.tech/prints/cf3de79c9299c912ad5503f53cba7135.jpg); [print, celular](https://agente.cassiogon.tech/prints/a92472a61d90ec0012dbdb02f525342b.jpg)). É animação, não tela real.
- **App:** a única tela real vista é o painel "Visão Geral", em menu horizontal de ERP (Visão Geral, Paciente, Agenda, Atendimento, Financeiro, Configurações), com 8 cartões de métricas e aniversariantes ([print da captura do Google Play](https://agente.cassiogon.tech/prints/8cfaa87da47ffea79b6d754b54494b0b.jpg)). É o oposto do que o `PRODUCT.md` pede. Não deu para contar toques no atendimento nem ver a versão no celular.
- **O que adaptar:** a ideia de não deixar sumir em silêncio o que foi dito e não tem lugar no modelo (S-033). A seleção item a item faz sentido para o MedLite, que aplica sugestões a um prontuário configurável. O Calima revisa um texto montado por código, então isso não se aplica.

## Lacunas

- Nenhuma tela real do atendimento, da revisão nem do celular: as 2 outras capturas do Google Play não foram abertas, e não há vídeo público lido.
- Sem central de ajuda nem changelog; não li segurança, privacidade, migração, assinatura digital, especialidades, agenda e financeiro em detalhe.
- O modelo de IA usado e o serviço de voz não são nomeados (a página diz "serviço de IA contratado pela MedLite" e reconhecimento de voz do navegador).
- Não está claro se a IA no WhatsApp usa a API oficial: a conexão é por QR Code, mas o termo de uso lista a "WhatsApp Business API" como suboperadora.

## Vale criar conta?

**Não.** O teste do Profissional, onde ficam a IA e a teleconsulta, pede cartão no início ([planos](https://www.medlite.com.br/planos/)). O Gratuito não pede cartão, mas não tem IA. Os termos (versão 3.0, de 31/05/2026, lidos inteiros) não têm cláusula sobre robôs, engenharia reversa ou uso por concorrente. Proíbem "uso não autorizado, cópia, reprodução" do conteúdo da plataforma (seção 8) e o uso "para fins distintos dos serviços de saúde contratados" (seção 6) ([termos](https://www.medlite.com.br/termos-de-uso/)). Não é parecer jurídico.

## Histórico

- 2026-12-22: ficha criada (parcial).
