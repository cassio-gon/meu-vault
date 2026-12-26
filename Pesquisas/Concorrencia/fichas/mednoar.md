---
title: MedNoar — ficha de concorrente
estudado_em: 2026-12-26
site: https://mednoar.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Sistema para consultório particular que junta uma secretária de IA no WhatsApp, um prontuário com escriba ("Avie Notes", que ouve a consulta e escreve a nota no modelo do médico), agenda, cobrança e nota fiscal. Operado pela AVIE TECNOLOGIA LTDA (o nome Avie aparece no app e no domínio avie.me). Nasceu no consultório de uma neuropediatra; o site diz que a secretária roda em modelos da OpenAI, com Anthropic e Google de reserva. É o concorrente mais próximo dos dois lados do Calima ao mesmo tempo (escriba para o profissional e secretária no WhatsApp), mas vendido em degraus bem mais caros e com o escriba limitado por cota.

Cobertura **parcial**: li início de preços, prontuário com IA, secretária IA, conta grátis, segurança, empresa e o comparativo, pelo mapa do site (53 URLs). Abri a **demonstração pública sem cadastro** do prontuário (paciente inventado, envios simulados) no computador e no celular: é tela real do produto. Não li termos de uso, central de ajuda (avie.me/ajuda), páginas por especialidade, psicologia, odontologia, fisioterapia, integrações, nem lojas de aplicativo (não achei app nativo nas páginas lidas).

## Público e preço

Médicos, psicólogos, fisioterapeutas e dentistas com registro no conselho; foco em consultório particular, sem convênio (o comparativo diz que não faz TISS). Preços lidos em 26/12/2026 em [preços](https://mednoar.com.br/precos) e [conta grátis](https://mednoar.com.br/conta-gratis):

| Plano | Preço/mês | O que traz |
|---|---|---|
| Registra | R$ 149 | consultas ilimitadas, nota escrita pelo médico, 3 notas da IA para testar, receita Memed, assinatura digital |
| Escuta 50 | R$ 249 | até 50 notas da IA por mês, resumo ao paciente, relatório e carta ao colega |
| Escuta 200 | R$ 499 | até 200 notas; orientações, receita e data do retorno saem do WhatsApp do médico (até 10 mensagens/dia) |
| Atende (secretária) | R$ 1.350 por clínica + R$ 2.700 de implantação | secretária IA, agenda com Google Agenda, 13 "programas de mensagem", site, sem prontuário |
| Cuida | R$ 1.530 por clínica + R$ 2.550 | Atende + prontuário com IA, cobrança e NFS-e |
| Cresce | sob proposta | Cuida + anúncios no Google |

Teste de 7 dias **com cartão** (Asaas); no Pix paga na hora, sem teste. Secretária e clínica limitadas a 1.000 pacientes/mês, sem cobrança por mensagem.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Escuta da consulta presencial | Médico marca que avisou o paciente (sem isso não liga); barra "Ouvindo" com tempo, pausar e encerrar; transcrição ao vivo com o nome de quem fala | vista em tela (demonstração) | [demonstração](https://app.mednoar.com.br/prontuario-medico/exemplo?especialidade=clinica-geral), 26/12/2026 | tem em parte: ditado do médico no presencial; as duas pontas só na teleconsulta (`public/js/tele/tele-transcricao.js`). Destino: S-004 (evidência somada) |
| Teleconsulta | Botão "Iniciar teleconsulta" na ficha; a IA ouve o médico e o som da chamada no Chrome/Edge | vista em tela (botão) / só anunciada (escuta) | demonstração e [prontuário com IA](https://mednoar.com.br/prontuario-com-ia), 26/12 | tem: sala por link fixo com transcrição das duas pontas (`public/js/tele/tele-transcricao.js`) |
| Nota no modelo do médico | Encerrar → nota em Evolução/Exame/Avaliação/Plano; o médico mostra até 3 notas suas e a IA aprende o formato | vista em tela (nota) / só anunciada (aprender o formato) | demonstração, 26/12 | tem em parte: template fixo montado por código (`public/js/template.js`); aprender formato livre contraria o invariante 1. Não vira sugestão |
| Trecho de origem | Cada item que a IA pôs na nota tem "Por quê?" com a frase falada ("renovar a receita da losartana") e Desfazer/Ok; "Cada trecho mostra a fala" | vista em tela | demonstração, 26/12 | tem em parte: transcrição editável antes de gerar (`public/js/app.js`), sem ligação campo-trecho (`public/js/prontuario-leitura-ui.js`). Destino: S-020 (sobe para 8) |
| Receita e exames tirados da fala, sem emitir | Da conversa saem "Receita, sem emitir: Losartana 50 mg" e "Pedido de exames, sem emitir: hemograma, creatinina…", marcados "Só na nota", com contador "2 na nota sem emitir" no botão da Memed | vista em tela | demonstração, 26/12 | não tem: a IA só devolve os campos clínicos (`RECORD_FIELDS` em `server/lib/prontuario-prompt.js`); receita e exames abrem do atendimento sem itens (`abrirReceita` em `public/js/receita-ui.js`, `abrirExames` em `public/js/exames-ui.js`). Destino: S-036 |
| Retorno tirado da fala | "Próxima consulta em 3 meses (26/03/27)" com "Por quê? daqui a três meses", vai para o bloco Próxima consulta | vista em tela | demonstração, 26/12 | tem em parte: retorno manual na ficha (`public/js/paciente-retorno.js`). Destino: S-008 (sobe para 6) |
| Resumo antes da consulta | Bloco "Antes da consulta" com a última conduta ("Hipertensão em uso de losartana…") e "Ler última conduta"; "O que mudou" | vista em tela | demonstração, 26/12 | tem em parte: lista de atendimentos anteriores só com data, hora e unidade. Destino: S-035 (sobe para 6) |
| Resumo / orientações ao paciente | "Resumo do paciente" pronto ao encerrar; "Entregar resumo"; botão "Orientações Paciente"; envio por WhatsApp (um toque abre o WhatsApp do médico; no Escuta 200 sai direto) | vista em tela (botões) / só anunciada (envio) | demonstração e prontuário com IA, 26/12 | tem em parte: e-mail ao paciente editável (`public/js/resumo-consulta.js`); orientações não saem da Conduta. Destino: S-018 (sobe para 7). Envio por WhatsApp: fora (avisos só por e-mail) |
| Anexar exame, fotos e vídeos, medidas | Botões na lateral da consulta | vista em tela (botões) | demonstração, 26/12 | tem em parte: arquivo só vai ao portal (`public/js/documentos-paciente-ui.js`). Destino: S-011 (evidência somada) |
| Escalas e testes | Botão "Escalas e Testes"; na psiquiatria, escalas separadas por quem respondeu (pais, escola, paciente), respondidas pelo celular | vista em tela (botão) / só anunciada (escalas) | demonstração e [comparativo](https://mednoar.com.br/comparativo), 26/12 | tem em parte: só escores de urgência e EVA (`public/js/scores.js`). Destino: S-016 (evidência, sem mudar a nota: não deu para ver quais escalas) |
| Ficha por especialidade | Curva e vacinas na pediatria, foto antiga ao lado da nova na dermatologia; 12 especialidades na demonstração | só anunciada | prontuário com IA, 26/12 | a confirmar; modelos por especialidade já estão nas pendências (Lote 3). Não vira sugestão |
| Nota assinada imutável | Correção entra como registro novo, com data e autor; PDF traz "Rascunho inicial assistido por IA, revisado e assinado" | só anunciada | prontuário com IA, 26/12 | a confirmar; tema já coberto por S-028 e S-034. Sem evidência nova que conte |
| Assinatura e receita | Memed dentro da ficha; VIDaaS, BirdID ou A1; dá para começar sem certificado | só anunciada | prontuário com IA, 26/12 | tem: receita própria e VIDaaS fora do app (`public/js/receita-assinar.js`) |
| Importar dados e ficha de papel | Equipe importa o sistema antigo em 24 h; ficha de papel fotografada é lida pela IA (até 60/mês) | só anunciada | prontuário com IA, 26/12 | não tem importação de pacientes. Destino: S-032 (evidência só anunciada). Ler ficha de papel com IA mandaria nome de paciente à IA: contraria o invariante 2 |
| Secretária IA no WhatsApp | Responde 24 h, entende áudio, diz o valor, marca e remarca; lembretes 7 e 4 dias antes e confirmação 2 dias antes; pedido clínico vai ao médico com contexto; diz que é virtual quando perguntam | só anunciada (conversas de exemplo) | [secretária IA](https://mednoar.com.br/secretaria-ia) e [segurança](https://mednoar.com.br/seguranca), 26/12 | tem: secretária IA do Calima no WhatsApp (`workstations/Secretaria_IA`). Lembretes pela Meta: fora (avisos só por e-mail) |
| Assistente pessoal do médico no WhatsApp | O médico escreve "fecha quinta à tarde"; ela confere quem está marcado, bloqueia só com confirmação e pede autorização para avisar pacientes; resumo do dia | só anunciada | secretária IA, 26/12 | a confirmar; é referência para o piloto "Secretária por médico", não sugestão de hoje |
| Registro de acesso | "Quem abriu os prontuários" por período e pessoa, inclusive o suporte da MedNoar; recepção não abre prontuário | só anunciada | segurança, 26/12 | fora: o Calima é de um profissional, sem equipe lendo a ficha |
| Guarda de dados | Áudio até 48 h, transcrição 30 dias; servidores na França, backup e modelos nos EUA, cláusulas da ANPD | só anunciada | segurança, 26/12 | diferente: áudio não fica no servidor do Calima e o nome é cifrado no aparelho (`public/js/anonymize.js`) |
| Demonstração aberta | Ficha de exemplo com paciente inventado, roteiro em 4 passos e a consulta tocando sozinha | vista em tela | demonstração, 26/12 | não tem: o site tem só o vídeo do topo (`site/index.html`). Destino: S-037 |

## Design e estrutura

**Produto (demonstração, telas reais):** no computador, três áreas: barra lateral estreita (Buscar, Exemplo, Planos), a nota no centro com a barra vinho "Ouvindo" e a transcrição ao vivo, e à direita uma coluna de botões grandes (Emitir via Memed com contador, Anexar exame, Fotos e vídeos, Medidas, Escalas, Orientações, Próxima consulta, Pasta, Conversa, Pendências) com "Fechar a consulta" fixo embaixo. No celular, a coluna vira barra inferior de 5 itens (Avie Notes, Memed, Anexar, Paciente, Fechar). O melhor: o que a IA tirou da fala aparece como cartões "A Avie pôs na nota", cada um com "Por quê?" (a frase dita) e Desfazer/Ok, e receita e exames ficam marcados "Só na nota" até o médico emitir: a revisão é item por item e nada sai sem ação. O pior: muitos botões ao mesmo tempo (13 na lateral) e jargão interno ("Avie Notes", "Raciocínio da IA", "Frases rápidas"), mais perto de ERP que do "um toque" do Calima. Não deu para ver estados vazios reais, erros nem a assinatura (são simulados).
Prints: [consulta no celular, ouvindo](https://agente.cassiogon.tech/prints/ec6d51d9e7431a1681c154a4962456cc.jpg); [computador, ouvindo](https://agente.cassiogon.tech/prints/6a05582b3196d965f3a736b662f340fa.jpg); [computador, nota pronta com receita e exames "Só na nota"](https://agente.cassiogon.tech/prints/5bc9d3dac6eb1a507d5b2c46d60c43d3.jpg); [preços no celular](https://agente.cassiogon.tech/prints/91c866d4c0c2b6a883895cb32e84e7d7.jpg). Página original: https://app.mednoar.com.br/prontuario-medico/exemplo

**Site:** fundo vinho, títulos em serifa, muitas afirmações de "a melhor do Brasil" e números próprios (4 h contra 10 s). Comparado ao DESIGN.md do Calima: a ideia de revisão por cartão com a fonte casa com "o médico é sempre o revisor final"; a coluna de 13 botões e o CRM com 13 programas de mensagem são o que o PRODUCT.md rejeita (cara de ERP).

## Lacunas

- Termos de uso e central de ajuda (avie.me/ajuda) não lidos; política de privacidade do prontuário (app.mednoar.com.br/cadastro/privacidade) não aberta.
- App nativo nas lojas: não procurado nesta rodada.
- Páginas de psicologia, odontologia, fisioterapia, especialidades e integrações não lidas.
- Teste da secretária "como paciente" exige o código por WhatsApp: não usado (regra da rotina).
- Não deu para ver como o modelo da nota é configurado nem o fluxo de assinatura real.

## Vale criar conta?

**Não.** O teste pede cartão (Asaas) e registro no conselho ([conta grátis](https://mednoar.com.br/conta-gratis)). Além disso, a demonstração pública já mostra a escuta, a nota e a revisão com telas reais.

## Histórico

- 2026-12-26: ficha criada (primeira vez no vigia).
