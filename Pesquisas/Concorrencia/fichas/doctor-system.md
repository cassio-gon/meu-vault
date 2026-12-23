---
title: Doctor System
estudado_em: 2026-12-23
site: https://doctoriasystem.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Sistema de gestão para consultório e clínica particular da ON DIGITAL (assessoria de marketing para profissionais de saúde, Belo Horizonte/MG), lançado em 18/12/2026. Medicina, odontologia, harmonização e estética, nutrição e fisioterapia. Começa pelo WhatsApp da recepção, ligado à ficha, e junta agenda, prontuário em linha do tempo, CRM com funil de vendas, financeiro, guias TISS, teleconsulta, receita pela Memed e uma série de IAs pagas por créditos: rascunho da evolução (de notas ou da consulta gravada), secretária de IA no WhatsApp, assistente de voz para a agenda, ligações por IA e o "Doctor IA", que monta os agentes por conversa. Não confundir com doctorsystem.com.br, que é outra empresa.

Cobertura **parcial**: li a página inicial, preços, funcionalidades (126 itens), prontuário, WhatsApp, Doctor IA, receita digital, sistema para médicos, o tutorial (etapas 1 a 11) e os termos de uso, pelo mapa do site (182 URLs, a maioria páginas de SEO por especialidade). Abri 3 imagens que o site chama de "telas reais do sistema, com pacientes fictícios". Não há app nas lojas (é PWA), changelog público nem central de ajuda fora do tutorial. Não abri os vídeos do YouTube.

## Público e preço

- Consultório e clínica particular, com recepção. Odontologia e estética pesam tanto quanto medicina (odontograma, análise facial, estoque, orçamento).
- **Consultório, 1 profissional:** Essencial R$ 69,90/mês (1.000 créditos de IA), Pro R$ 109,90 (2.000, "para quem usa a Secretária IA no dia a dia") e Premium R$ 149,90 (3.000). Todos com o sistema completo e secretárias ilimitadas.
- **Clínica:** Essencial R$ 169 (até 5 profissionais, 3.000 créditos), Pro R$ 319 (até 10, 6.000) e Scale sob proposta.
- Teleconsulta em todos os planos: 5 por mês, R$ 4,90 cada a mais.
- Teste de 30 dias, sem cartão. Mensal, sem fidelidade, sem adesão e sem multa. Os dados ficam 90 dias para exportar depois de cancelar.
- Fonte: [preços](https://doctoriasystem.com.br/precos) e [termos, itens 10 e 11](https://doctoriasystem.com.br/termos), lidos em 23/12/2026. Print do celular: https://agente.cassiogon.tech/prints/b11408eca0df35150206b3856bad99b1.jpg (os três planos de consultório; a página original fica no link acima).

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Rascunho da evolução por IA | O médico digita notas ou toca em "Gravar consulta". A IA devolve um rascunho no campo "Anotação", e nada é salvo antes de "Salvar entrada". A tela pede para não colar dados que identifiquem o paciente, porque o texto vai a um parceiro que pode estar fora do Brasil | vista em tela (imagem do site) | [prontuário](https://doctoriasystem.com.br/prontuario-eletronico), 23/12/2026 | **tem**, com mais proteção: ditado e IA preenchem o template por campo e o nome vira [PACIENTE] sozinho (`public/js/anonymize.js`, `public/js/template.js`). Não entra como sugestão |
| Gravar a consulta presencial | Botão ao lado das notas, com o aviso "Avise o paciente de que a consulta será gravada". O áudio é apagado em 7 dias por padrão (no máximo 30) e a transcrição fica no registro | vista em tela + documentada (termos, item 6) | [prontuário](https://doctoriasystem.com.br/prontuario-eletronico) e [termos](https://doctoriasystem.com.br/termos), 23/12/2026 | **tem em parte**: as duas pontas só são transcritas na teleconsulta (`public/js/tele/tele-transcricao.js`). Evidência somada à S-004 |
| Alerta de alergia no topo da ficha | Alergia e uso de anticoagulante marcados na anamnese viram a faixa "Atenção — Alergia a medicamento: Penicilina" no topo, e cada versão da anamnese é guardada | vista em tela (imagem do site) | [prontuário](https://doctoriasystem.com.br/prontuario-eletronico), 23/12/2026 | **tem em parte**: alergia é campo de cada atendimento (`public/js/prontuario-secoes.js`); a ficha não guarda alerta (busca por "alerg" vazia em `public/js/paciente*.js`). S-015 sobe para 8 |
| Anamnese por link | "Enviar anamnese por link" na ficha; o paciente responde no celular, com assinatura; o link tem prazo; a recepção envia sem ler as respostas | vista em tela | [prontuário](https://doctoriasystem.com.br/prontuario-eletronico), 23/12/2026 | **não tem**: o check-in do portal é de um botão (`public/js/portal/portal-checkin.js`). Evidência somada à S-001 |
| Retirar entrada com motivo | Para tirar um registro, pede o motivo. A entrada sai da ficha, mas continua guardada com data, responsável e motivo; o histórico mostra quem mudou o cadastro | vista em tela | [prontuário](https://doctoriasystem.com.br/prontuario-eletronico), 23/12/2026 | **não tem**: "Excluir atendimento" é definitivo (`server/routes/records.js`, `DELETE FROM records`). Vira a S-034 |
| Importar pacientes de planilha | Modelo para baixar, .xlsx ou .csv até 5 MB, só o nome é obrigatório, prévia antes de gravar | documentada (tutorial com tela) | [tutorial, etapa 6](https://doctoriasystem.com.br/tutorial), 23/12/2026 | **não tem**: a planilha só sai (`public/js/pacientes-export.js`). S-032 sobe para 6 |
| Receita digital | Abre na ficha pela integração com a Memed e é assinada com o e-CPF (ICP-Brasil) do profissional | documentada | [receita digital](https://doctoriasystem.com.br/receita-digital), 23/12/2026 | **tem**: receita própria e C1 em PDF, assinatura no VIDaaS (`public/js/receita-pdf.js`, `public/js/receita-c1-pdf.js`, `public/js/receita-assinar.js`) |
| Atestado com QR Code | "Documentos com a marca da clínica e QR Code que qualquer pessoa confere" | só anunciada | [funcionalidades](https://doctoriasystem.com.br/funcionalidades), 23/12/2026 | **a confirmar**: não achei QR nos PDFs (`public/js/atestado-pdf.js` e vizinhos; busca por "qr" vazia em `public/js`), mas `public/js/pdf-iti.js` trata da conferência no ITI. Fica de fora: só anunciada, e nenhuma ficha anterior mostra a função em tela |
| Teleconsulta | Criada no agendamento; o paciente entra por link, sem conta; 5 por mês no plano | documentada (FAQ) | [funcionalidades](https://doctoriasystem.com.br/funcionalidades), 23/12/2026 | **tem**, ilimitada no plano e com transcrição das duas pontas (`public/js/tele/`) |
| WhatsApp do consultório ligado à ficha | Caixa de conversas com a ficha ao lado, funil na conversa, grupos, arquivos. Conexão por QR Code ou pela API oficial; os termos avisam que o QR Code não é oficial e pode ser bloqueado | vista em tela + documentada (termos, item 5) | [WhatsApp](https://doctoriasystem.com.br/whatsapp-para-clinicas) e [termos](https://doctoriasystem.com.br/termos), 23/12/2026 | **fora do escopo**: o Calima não tem recepção; o paciente fala com a Secretária IA pelo botão do portal (`public/js/portal/portal-whats.js`) |
| Secretária de IA no WhatsApp | Responde sem revisão prévia nas conversas sem resposta humana há 24 h, marca, remarca e cancela com confirmação do paciente, passa à equipe quando pedem uma pessoa ou mandam áudio, foto ou documento; teste "como o paciente" antes de ligar; consome créditos | vista em tela + documentada (termos, item 6) | [WhatsApp](https://doctoriasystem.com.br/whatsapp-para-clinicas), [funcionalidades](https://doctoriasystem.com.br/funcionalidades) e [termos](https://doctoriasystem.com.br/termos), 23/12/2026 | **tem em parte**: a Secretária IA do Calima atende o paciente (`public/js/portal/portal-whats.js`); a por médico está em piloto. Referência de preço para o add-on, não sugestão |
| Lembretes de consulta | Painel com os lembretes de 24 h e 3 h já escritos, para enviar pelo WhatsApp; confirmação automática quando o paciente responde "sim" ou 👍 | vista em tela | [sistema para médicos](https://doctoriasystem.com.br/sistema-para-medicos), 23/12/2026 | **tem em parte**: confirmação e lembrete da véspera por e-mail (`server/lib/lembretes-agenda.js`). Não entra: os avisos ao paciente são só por e-mail, por decisão do Cássio |
| Assistente de voz para a agenda | O médico ou a secretária pede pelo microfone a agenda do dia ou marca, remarca ou cancela; um cartão pede "Confirmar" ou "Recusar" | vista em tela (imagem do site) | [página inicial](https://doctoriasystem.com.br/) e [assistente de voz](https://doctoriasystem.com.br/assistente-de-voz), 23/12/2026 | **a confirmar**: o Calima tem agenda (`public/js/agenda-ui.js`) e ditado, sem comando de voz achado (busca por "comando de voz" vazia). Fica só na ficha: valor baixo para o plantonista e um concorrente só |
| Doctor IA (assistente que configura o sistema) | Conversa que cria agentes, treinamentos e mostra os números do dia; mudar um agente pede "Confirmar" | vista em tela | [Doctor IA](https://doctoriasystem.com.br/assistente-de-ia-para-clinicas), 23/12/2026 | **não se aplica**: é chatbot de configuração, que o `PRODUCT.md` rejeita |
| CRM, funil de vendas, financeiro, estoque, TISS, orçamento, comissões | Funil de 8 etapas com valor em reais, sequências de 5 toques em 7 dias, projeção de receita, guias TISS | vista em tela (funil e financeiro) | [funcionalidades](https://doctoriasystem.com.br/funcionalidades), 23/12/2026 | **fora do escopo**: cara de ERP, que o `PRODUCT.md` rejeita |
| Exportar dados | Pacientes e prontuário (evoluções e anexos) em Configurações, durante o contrato e por 90 dias depois | documentada | [preços, FAQ](https://doctoriasystem.com.br/precos), 23/12/2026 | **tem** (`public/js/exportar-tudo.js`, `public/js/pacientes-export.js`) |
| Escores e calculadoras | CID-10, TUSS, SUS, bulas, calculadoras e escores em páginas abertas do site | só anunciada | [sistema para médicos](https://doctoriasystem.com.br/sistema-para-medicos), 23/12/2026 | **tem** no navegador (`public/js/scores-ui.js`) |

## Design e estrutura

- **O que deu para ver:** 3 imagens que o site apresenta como telas reais (prontuário com o rascunho por IA, anamnese com alerta e, só pela descrição, o cartão de confirmação do assistente de voz). Prints:
  - Rascunho da evolução: https://agente.cassiogon.tech/prints/0502c3778beafa97b1e9197c508b8b0f.jpg . Uma tela só, com "Tipo", "Anotação", "Notas da consulta", "Gerar rascunho", "Gravar consulta" com o aviso ao paciente, anexos e "Salvar entrada". Tudo à vista, mas são dois campos de texto parecidos, um embaixo do outro, e o rascunho cai no campo de cima. A tela empurra para o médico a tarefa de não pôr nome de paciente.
  - Anamnese com alerta: https://agente.cassiogon.tech/prints/3f9d7f254f3311981b953c0877a8f64e.jpg . A faixa vermelha "Atenção" fica acima das perguntas, com "Versão atual: data, hora e autor" logo abaixo. É claro e fácil de ler. As perguntas Sim/Não em botões grandes funcionam no toque.
  - Página de preços no celular: https://agente.cassiogon.tech/prints/b11408eca0df35150206b3856bad99b1.jpg
- **Navegação:** o menu tem Agenda, Pacientes, Atendimento, CRM, Financeiro, Gestão e IA, e o tutorial descreve um painel de Configurações em blocos. É um ERP de consultório, o oposto do fluxo curto que o `PRODUCT.md` pede. No celular, a ação principal fica num botão perto do polegar (anunciado, não visto).
- **Primeiro uso:** cadastro em 3 passos (dados, profissão com conselho, senha), configuração do consultório que dá para pular, tour guiado e o "Kaká", um guia em vídeo (documentado no tutorial). Não deu para contar toques do atendimento.
- **Revisão:** o rascunho é texto livre, sem campos. Não há marca do que veio da IA nem do que faltou ditar. A revisão do Calima, por campo e com o vazio à vista, é mais segura.
- **Site x produto:** o site é honesto (diz "telas reais, pacientes fictícios" e "dados ilustrativos" nas animações) e explica cada limite (créditos, parceiro fora do Brasil, QR Code não oficial). Mas tem 182 páginas, a maioria de SEO por especialidade.
- **Adaptar ao Calima:** a faixa de alerta no topo da ficha (S-015) e o "retirar com motivo" (S-034). O resto é ERP.

## Lacunas

- O app por dentro além das 3 imagens: atendimento completo, documentos, sala da teleconsulta e versão no celular.
- Os modelos de IA usados, quanto custa cada crédito ("Quanto custa cada coisa" só aparece dentro da conta) e quantos rascunhos cabem em 1.000 créditos.
- Se a teleconsulta transcreve, e quem é o parceiro de vídeo.
- A política de privacidade e o contrato de tratamento de dados (não li; os termos citam os dois).
- Os vídeos do YouTube do tutorial (não abri).

## Vale criar conta?

**Não.** O material público mostra o essencial com telas reais e tutorial, e o que falta (custo de cada crédito, telas internas) não muda nenhuma sugestão. Só para registro: o teste é de 30 dias, sem cartão, e pede profissão e número do conselho no cadastro ([tutorial, etapa 1](https://doctoriasystem.com.br/tutorial)). Os termos proíbem "copiar, modificar, revender, sublicenciar ou fazer engenharia reversa da plataforma" e "usar robôs de forma não autorizada", e não falam de concorrentes nem de dados de teste ([termos, item 8](https://doctoriasystem.com.br/termos), lidos inteiros em 23/12/2026). Não é parecer jurídico.

## Histórico

- 2026-12-23: ficha criada (novo no vigia, lançado em 18/12/2026).
