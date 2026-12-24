---
title: liggia
estudado_em: 2026-12-24
site: https://liggia.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Prontuário eletrônico com IA "para médicos especialistas", da Liggia Tecnologia para Saúde LTDA. (CNPJ 69.728.979/0001-15, contato com DDD 11). Irmã do Nattal, prontuário obstétrico com cartão da gestante digital. O centro do produto é a leitura de exames por IA (a página de login diz "caixa de entrada para exames"), mais transcrição da consulta, pré-anamnese por link, agendamento online, confirmação pelo WhatsApp e financeiro com maquininha Stone. Tem módulo forte de ginecologia: esquemas do exame, colposcopia, endometriose, climatério e antecedentes gineco-obstétricos preenchidos pela IA. Roda só no navegador, sem app nas lojas. O canal do YouTube posta vídeos curtos de recursos desde dezembro de 2026.

Cobertura **parcial**: li a página inicial inteira (com planos e FAQ), a página de ginecologia, a tela de login, os termos de uso e a descrição de um vídeo do YouTube (o vídeo pede login para tocar). O mapa do site tem só 3 páginas: não há central de ajuda, changelog nem app nas lojas. As "telas" do site são montagens em HTML com dados fictícios, então contam como só anunciadas. Não abri a página de obstetrícia.

## Público e preço

- Médico especialista em consultório e clínica com recepção, com destaque para ginecologia e obstetrícia. Não fala de plantão.
- **Gratuito:** R$ 0, até 10 pacientes e 10 exames processados por mês, sem transcrição, sem geração de documentos e sem agendamento online.
- **Iniciante:** R$ 139/mês (até 50 exames), "para residentes e médicos no início do consultório", também sem transcrição.
- **Completo:** R$ 289/mês (até 800 exames), com transcrição, documentos, agendamento online e maquininha. Marcado como "mais popular".
- **Clínica Completo:** R$ 99/mês de base + R$ 190 por médico.
- Sem cartão, sem fidelidade. Migração de outros prontuários e treinamento gratuitos.
- Fonte: [liggia, planos](https://liggia.com.br/#planos), lida em 24/12/2026. Print do celular: https://agente.cassiogon.tech/prints/545aa2d250a43aac537a9b21e6425469.jpg (topo da página, com "Grátis para 10 pacientes e 10 exames por mês. Sem cartão de crédito").

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Transcrição da consulta | O médico aperta o microfone e conversa com o paciente. Grava até 2 h, e a gravação continua no rodapé enquanto ele abre outras telas. O texto sai organizado no modelo (SOAP, primeira consulta, retorno). Áudio descartado depois de cada trecho; o texto fica 5 dias para revisar, e nada entra no prontuário sem o médico | só anunciada | [liggia, transcrição e FAQ](https://liggia.com.br/), 24/12/2026 | **tem em parte**: o Calima é ditado do médico no presencial e escuta as duas pontas só na teleconsulta (`public/js/tele/`, `public/js/teleatendimento-ui.js`). Escuta presencial inteira = S-004 |
| Gravação que resiste à rede | Os trechos ficam guardados no navegador e sobem quando a conexão volta | só anunciada | [liggia, transcrição](https://liggia.com.br/), 24/12/2026 | **não tem**, já é a S-010 (guardar no aparelho o ditado não transcrito). Evidência acrescentada, sem mudar a nota |
| "Capa" do atendimento | Ao salvar, a IA escreve um resumo de queixa e conduta, mostrado em cada linha do histórico do paciente | só anunciada | [liggia, prontuário](https://liggia.com.br/), 24/12/2026 | **tem em parte**: a lista "Atendimentos anteriores" mostra só data, hora e unidade (`public/js/paciente-atendimentos.js`, `linhaAtendimento`). Virou a S-035, na versão sem IA |
| Dados fixos tirados da consulta | A IA extrai antecedentes, comorbidades, alergias, medicações e sinais vitais para a ficha | só anunciada | [liggia, prontuário](https://liggia.com.br/), 24/12/2026 | **tem em parte**: os campos saem do ditado por atendimento, e a reavaliação carrega a alergia (`public/js/prontuario-secoes.js`), mas a ficha não guarda nada fixo. Alerta fixo = S-015; sinais vitais na ficha = S-030 (evidência acrescentada) |
| Registro travado, correção por adendo | Assinado com nome, CRM e UF. Editável por 6 h; depois, só adendo, com histórico de auditoria | só anunciada | [liggia, segurança jurídica](https://liggia.com.br/), 24/12/2026 | **tem**, e mais rígido: o registro é selado desde a criação e a correção é um novo atendimento (`server/routes/records.js`, `router.put` devolve 403). A exclusão definitiva continua, ver S-034 |
| Registro de colega sem expor o texto | Quem não recebeu o compartilhamento vê só a capa (queixa e conduta) e o exame físico | só anunciada | [liggia, prontuário](https://liggia.com.br/), 24/12/2026 | **a confirmar**: o Calima tem paciente com vários médicos (`docs/superpowers/specs/2026-10-07-paciente-varios-medicos-design.md`); não conferi o que cada um vê. Fora do limite de hoje |
| Pré-anamnese por link | Formulário próprio ou pronto, enviado no agendamento por WhatsApp, link ou QR. O paciente responde sem login, e as respostas entram no topo do registro | só anunciada | [liggia, pré-anamnese](https://liggia.com.br/), 24/12/2026 | **não tem**, já é a S-001. Evidência acrescentada |
| Exames enviados pelo paciente e lidos pela IA | Link sem login; foto ou PDF; a IA transcreve em tabela e destaca o que está fora da referência; caixa de entrada para conferir | só anunciada | [liggia, exames](https://liggia.com.br/), 24/12/2026 | Envio pelo paciente = S-029 (evidência acrescentada). Leitura por IA = S-003, travada (exame com dado do paciente indo à IA e interpretação clínica) |
| Agendamento online | Link com as regras do médico (antecedência, intervalo, quantas consultas futuras), paciente reconhecido pelo CPF | só anunciada | [liggia, agendamento](https://liggia.com.br/), 24/12/2026 | **tem**: o portal marca consulta na disponibilidade do médico (`public/portal/`, commit `0a20f66` "disponibilidade do médico editável") |
| Agendamento por assistentes de IA do paciente | O paciente abre o link e escolhe um assistente (Muse, Duet, Dots), pede a consulta conversando e confirma o celular por código no WhatsApp | documentada (descrição de vídeo) | [YouTube, liggia](https://www.youtube.com/watch?v=im4OddvBc9s), 24/12/2026 | Não entra: perto da S-021 (travada) e com um concorrente só. A secretária IA do Calima já agenda pelo WhatsApp |
| Confirmação pelo WhatsApp | A recepção copia uma mensagem pronta com link; o paciente confirma ou cancela e a agenda marca os dois tiques | só anunciada | [liggia, confirmação](https://liggia.com.br/), 24/12/2026 | **tem em parte**: confirmação e lembrete vão por e-mail (`PENDENCIAS.md`, frente 2 das notificações). Aviso ao paciente pela Meta está fora, por ordem do Cássio |
| Check-in e pré-atendimento | Check-in com aviso ao médico; triagem na sala de espera (PA, FC, saturação, peso, glicemia) | só anunciada | [liggia, agenda](https://liggia.com.br/), 24/12/2026 | Check-in: **a confirmar** (há estilo de check-in em `public/portal/portal.css`, mas não achei a rota em `server/routes/`; fora do limite de hoje). Triagem pela recepção: não entra (equipe de recepção, fora do plantonista) |
| Teleconsulta | Pelo Google Meet, integrado à agenda | só anunciada | [liggia, planos](https://liggia.com.br/#planos), 24/12/2026 | **tem**, própria, no navegador e com transcrição (`public/js/tele/`, `public/js/teleatendimento-ui.js`) |
| Prescrição e documentos | Prescrição com assinatura digital em todos os planos; declarações, termos e contratos só no Completo; guias SADT | só anunciada | [liggia, resumo](https://liggia.com.br/), 24/12/2026 | **tem**: receita, C1, atestado, declaração, exames e encaminhamento (`public/js/exames-*.js`, `public/js/documentos-paciente-ui.js`); a assinatura é no VIDaaS, fora do app |
| Esquemas de ginecologia | Sete desenhos (colo, vulva, pelve sagital…), colposcopia IFCPC 2011, laudo em um clique, A.G.O. preenchido pela IA, climatério com questionário | só anunciada (GIF de demonstração) | [liggia, ginecologia](https://liggia.com.br/ginecologia), 24/12/2026 | Não entra: especialidade de consultório, fora do público principal |
| Migração de outros prontuários | Importa de iClinic, Feegow, Amigo, Ninsaúde, GestãoDS, Personalmed e VSaúde; relatório do que entrou | só anunciada | [liggia, FAQ](https://liggia.com.br/), 24/12/2026 | **não tem**, já é a S-032. Evidência acrescentada |
| Financeiro e maquininha | Recebimentos por dinheiro, Pix e cartão, maquininha Stone, caixa por recepcionista | só anunciada | [liggia, financeiro](https://liggia.com.br/), 24/12/2026 | Não entra: cara de ERP, que o `PRODUCT.md` rejeita |
| Recepção sem a parte clínica | A recepção vê agenda e cadastro; o prontuário é fechado por padrão | só anunciada | [liggia, agenda](https://liggia.com.br/), 24/12/2026 | **a confirmar**; fora do limite de hoje e longe do plantonista |

## Design e estrutura

- **Página de venda:** limpa, clara, com azul e muito espaço. Cada recurso vem com uma "tela" em HTML ao lado, todas com os mesmos dados fictícios (Dra. Helena Prado, Maria Andrade). São montagens, não prints do produto.
- **O que a montagem sugere, sem prova:** prontuário com abas Prontuário, Exames e Arquivos; linha do tempo com cor por tipo; cada atendimento com Queixa e Conduta em destaque e o texto completo abaixo. A tela do paciente pode ser montada em linhas e colunas pelo médico.
- **Celular:** a página de venda se ajusta bem ao celular ([print](https://agente.cassiogon.tech/prints/545aa2d250a43aac537a9b21e6425469.jpg)). Já o produto é feito para o computador do consultório: o FAQ diz "roda no navegador, no computador do consultório". Do lado do paciente, tudo é por link no celular, sem login.
- **Tela real vista:** só a de login ([print](https://agente.cassiogon.tech/prints/dee692eebe712808be414c414201d6a0.jpg)), com Google ou e-mail. Não deu para ver o primeiro uso, os estados vazios, a revisão nem os toques.
- **Contra o `PRODUCT.md` e o `DESIGN.md` do Calima:** a parte de recepção, financeiro e maquininha puxa para o ERP. A boa ideia é ler o histórico pela queixa e pela conduta, sem abrir cada atendimento. No Calima, isso pode sair do JSON por campo que já existe, sem IA.

## Lacunas

- Não há central de ajuda, changelog, app nas lojas nem avaliações. O vídeo do YouTube pede login para tocar, então só a descrição foi lida.
- Não consegui ver onde roda a IA, se o nome do paciente vai a ela, nem o que acontece com os exames enviados. Os termos falam só de "criptografia em repouso e em trânsito".
- Não deu para ver o fluxo do atendimento, a revisão do texto da transcrição nem a tela no celular do médico.
- A página de obstetrícia não foi aberta.

## Vale criar conta?

**Talvez.** Falta ver o principal: como a transcrição chega na revisão, como a "capa" aparece no histórico e o que o médico vê no celular. O material público é só montagem.
- **Cartão:** não pede ("Sem cartão de crédito", [liggia](https://liggia.com.br/)). Mas o plano grátis não tem transcrição, e o teste do Completo não aparece. Para ver a transcrição, seria preciso assinar.
- **Registro profissional:** o cadastro não foi aberto. A página de ginecologia diz que, "com RQE de G.O. no CFM", os módulos vêm ligados, o que sugere uma consulta ao CRM.
- **Termos** ([termos de uso, out/2026](https://app.liggia.com.br/termos)): li inteiros. São curtos e não falam de robôs, engenharia reversa, concorrentes, monitoramento, cópia nem de dados de teste. Só proíbem compartilhar a senha. Isso não é parecer jurídico.

## Histórico

- 2026-12-24: primeira ficha (nova no vigia hoje).
