---
title: UTecnologia Saúde
estudado_em: 2026-12-18
site: https://utecnologia.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Sistema de gestão clínica 100% no navegador, para qualquer profissão de saúde (médico, psicólogo, dentista, fisioterapeuta, nutricionista, fonoaudiólogo). Tem agenda, prontuário por especialidade, documentos, ficha do paciente com campos próprios, mapa corporal, financeiro (nos planos de clínica) e WhatsApp pela API oficial da Meta, com confirmação e um chatbot de menus. A transcrição da consulta com IA e a teleconsulta são **adicionais pagos à parte**, com preço só pelo WhatsApp. O atendimento comercial é de Pernambuco (WhatsApp 81). As páginas de venda são muito francas: cada uma tem um bloco "o que não faz". Não há app nas lojas nem central de ajuda pública, e nenhuma tela real do produto foi vista. Por isso a cobertura é **parcial**. Apareceu no vigia pela primeira vez em 17/12/2026.

## Público e preço

- Profissional: **R$ 179/mês** (1 profissional, até 2 pessoas na equipe). Clínica: R$ 749/mês (até 5). Clínica Plus: R$ 1.199/mês (até 10). Rede: sob consulta. Fonte: [página inicial](https://utecnologia.com.br/) e [assinar](https://utecnologia.com.br/assinar), 18/12/2026.
- O site promete **30 dias grátis sem cartão**, mas a página de checkout (Mercado Pago) mostra "Trial: 7 dia(s)" em cada plano. As duas coisas aparecem no mesmo dia; não deu para saber qual vale.
- **Transcrição com IA:** adicional por minutos por mês, preço não público. O teste traz 120 minutos de cortesia. **Teleconsulta:** adicional à parte, preço não público. O teste traz 3 consultas.
- Frente ao Calima: o plano mais barato custa 3,6 vezes os R$ 49,90, e ainda sem a IA e a teleconsulta, que o Calima inclui.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Escuta da consulta com IA | Grava o áudio no consultório (computador ou celular) ou na chamada, até 120 min por gravação; o áudio sobe em pedaços e é reenviado se a internet cair; a OpenAI transcreve e o áudio é apagado; resumo por especialidade; não separa quem falou | só anunciada | [prontuário com IA](https://utecnologia.com.br/prontuario-com-ia), 18/12/2026 | tem em parte: ditado do médico (`public/js/recorder.js`) e conversa das duas pontas só na teleconsulta (`public/js/tele/tele-transcricao.js`). Destino: S-004 (evidência acrescentada) e S-010 (reenvio) |
| Resumo com "hipóteses para o profissional considerar" | No modelo de clínica médica, o rascunho traz hipóteses; na psicologia, sai sem diagnóstico | só anunciada | [prontuário com IA](https://utecnologia.com.br/prontuario-com-ia), 18/12/2026 | não entra: é a mesma linha da Sugestão IA retirada em 30/09/2026 (apoio ao diagnóstico) |
| Revisão antes de entrar no prontuário | Nada entra sem o profissional confirmar; escolhe o campo de destino | só anunciada | idem | tem: revisão obrigatória (invariante 3 do `CLAUDE.md` do calima) |
| Consentimento a cada gravação | O profissional confirma que o paciente autorizou antes de cada gravação; na chamada, o paciente vê o aviso de gravação | só anunciada | idem; [telemedicina](https://utecnologia.com.br/plataforma-de-telemedicina) | tem em parte: termo antes da sala (`public/js/portal/portal-sala.js`), sem aviso durante. Destino: S-019 (evidência acrescentada). A marcação do consentimento no prontuário é tema dos itens D1 a D4 da CFM 2.454, em espera |
| Sigilo da gravação na psicologia | Em psicologia, psiquiatria e terapias, só quem gravou vê a gravação | só anunciada | idem | tem: registros cifrados com a DEK de cada profissional (`CLAUDE.md` do calima, invariante 2); a psicologia não tem transcrição na sala |
| Teleconsulta | Link pelo WhatsApp (API da Meta), termo, teste de câmera e microfone, "confirmação de identidade", sala de espera, prontuário ao lado | só anunciada | [telemedicina](https://utecnologia.com.br/plataforma-de-telemedicina), 18/12/2026 | tem: link fixo, prévia e notas ao lado (`public/js/tele/tele-previa.js`, `public/js/tele/tele-notas.js`). A "confirmação de identidade" não é explicada na página: lacuna |
| Documentos | Receita simples, C1 e antimicrobianos em 2 vias, atestado, comparecimento, exames e orientações, a partir de modelos; impresso e assinado à mão (sem ICP-Brasil); não envia ao paciente; sem bulário | só anunciada | [receituário](https://utecnologia.com.br/receituario-de-controle-especial), 18/12/2026 | tem, e mais: assinatura no VIDaaS e envio ao portal (`public/js/documentos-ui.js`, `server/routes/documentos-portal.js`) |
| Documento emitido não se edita; cancela com motivo; numeração por clínica | Reimprime quantas vezes quiser; erro → cancela com motivo e emite outro; tudo no histórico | só anunciada | idem | não tem: a lixeira apaga o registro (`public/js/documentos-ui.js`, `server/routes/receitas.js`, `server/routes/documentos-medicos.js`). Destino: **S-028** |
| Ficha do paciente | Responsável legal, emergência, convênio, tipo sanguíneo, alergias, remédios, comorbidades; até 30 campos próprios; alergias em destaque no topo do prontuário | só anunciada | [ficha](https://utecnologia.com.br/ficha-de-anamnese-digital), 18/12/2026 | tem em parte: ficha com dados e atendimentos anteriores, sem alerta fixo. Destino: S-015 (evidência acrescentada) |
| Ficha preenchida pelo paciente | A própria página diz que **não**: quem preenche é a equipe | negativa clara da página | idem | não muda a S-001 |
| Exportar o prontuário de um paciente | PDF, Excel ou CSV, completo ou por período, com registro de quem exportou | só anunciada | [prontuário (FAQ)](https://utecnologia.com.br/sistema-prontuario-eletronico), 18/12/2026 | a confirmar: S-026 (evidência acrescentada) |
| Importar pacientes de planilha | CSV ou XLSX, com prévia e desfazer em até 7 dias, sem avisar os pacientes | só anunciada | [ficha](https://utecnologia.com.br/ficha-de-anamnese-digital), 18/12/2026 | não entra: pouco valor para o plantonista, que não traz carteira de pacientes; não conferi no código |
| Mapa corporal | Marcação sobre corpo, rosto ou arcada, com legenda numerada, comparação entre sessões, registro fixo | só anunciada | [mapa corporal](https://utecnologia.com.br/mapa-corporal-de-dor), 18/12/2026 | não entra: serve a fisioterapia e estética, que o Calima ainda não atende |
| Check-in e tempo de espera | "Chegou" registra a chegada; mede espera e duração; relatórios por profissional | só anunciada | [início](https://utecnologia.com.br/), 18/12/2026 | não entra: indicador de gestão de clínica (cara de ERP, que o `PRODUCT.md` rejeita); o check-in do paciente existe no portal (`public/js/portal/portal-checkin.js`) |
| Chatbot no WhatsApp | Menus fixos, sem IA: o paciente vê, remarca (com 24 h ou mais) e cancela; não marca a primeira consulta; profissional vê a agenda de hoje e amanhã | só anunciada | [chatbot](https://utecnologia.com.br/chatbot-para-clinicas), 18/12/2026 | tem, e mais: a Secretária IA atende, agenda, remarca e cobra (workstation `Secretaria_IA`) |
| "Secretária virtual no WhatsApp" com IA | Listada como "Novo" no checkout: marca, remarca, cancela e responde dúvidas | só anunciada (contradiz a página do chatbot, que diz não usar IA) | [assinar](https://utecnologia.com.br/assinar), 18/12/2026 | tem (Secretária IA) |
| Agendamento online pelo paciente e lista de espera | Link ou WhatsApp, só em horário livre; a equipe é avisada quando abre vaga | só anunciada | [assinar](https://utecnologia.com.br/assinar), 18/12/2026 | agendamento: tem (`public/js/portal/portal-agendar.js`); lista de espera: não tem, destino S-023 (evidência acrescentada) |
| "Leitura de laudo por IA" | Citada no plano Profissional, sem página própria | só anunciada | [assinar](https://utecnologia.com.br/assinar), 18/12/2026 | não entra: interpretar exame é a S-003, travada |

## Design e estrutura

Não deu para ver o app: não há central de ajuda pública, app nas lojas nem vídeo aberto lido, e as telas do site são desenhos em HTML com "exemplo fictício". O print da página inicial ([desktop](https://agente.cassiogon.tech/prints/de6a58591c73315ef25b689ac05ddb0a.jpg)) mostra o hero padrão de SaaS, com foto de banco de médico sorrindo e selos "30 dias grátis · sem cartão". O print da página de IA no celular ([mobile](https://agente.cassiogon.tech/prints/937c2fadc2aef1088ec1f0b98e4fca10.jpg)) mostra título com serifa, um botão principal grande e outro de WhatsApp: lê bem no celular. O que vale como referência é a escrita, não o visual: cada página termina com "Bom saber antes de contratar" ou "o que ainda não faz", em frases curtas e concretas (não separa quem falou, não grava vídeo, não envia ao paciente). Isso combina com o tom do `PRODUCT.md` (dizer o limite em vez de prometer). O rascunho de exemplo mostra "Destino: campo Avaliação" e os botões Editar e Confirmar, um bom modelo de revisão, mas é desenho de venda. Ponto fraco: a página de checkout tem textos internos ("tenant", "owner", "SaaS", "fluxo comercial real"), sem acento, e contradiz o site no prazo do teste.

## Lacunas

- Nenhuma tela real do produto. Não há central de ajuda nem app nas lojas (busca sem resultado), e o canal do YouTube não foi aberto.
- Preço da transcrição e da teleconsulta: não público (só pelo WhatsApp).
- Prazo do teste: 30 dias no site, 7 dias no checkout.
- O que é a "confirmação de identidade" da teleconsulta.
- Termos de uso: não achei a página (só a [política de privacidade](https://utecnologia.com.br/politica-de-privacidade), não lida inteira).
- CNPJ e razão social não aparecem nas páginas lidas.
- Páginas lidas em 18/12/2026: início, prontuário com IA, telemedicina, chatbot, receituário, ficha de anamnese, prontuário eletrônico, assinar, sobre e mapa corporal, mais o mapa do site (90 URLs). Todas pelo agente web, sem reserva.

## Vale criar conta?

Não. As páginas de venda descrevem as funções e os limites com detalhe, e o que falta (o preço dos adicionais) se descobre perguntando, não testando. O teste não pede cartão pelo site, mas o checkout pede o Mercado Pago, e os termos de uso não foram achados.

## Histórico

- 2026-12-18: primeira ficha.
