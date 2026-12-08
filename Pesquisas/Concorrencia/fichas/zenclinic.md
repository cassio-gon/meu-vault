---
title: ZenClinic
estudado_em: 2026-12-08
site: https://www.zenclinic.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

# ZenClinic

## Resumo

Sistema web de gestão para clínica e consultório (agenda, recepção com fila e totem, prontuário, documentos, financeiro, faturamento TISS, teleconsulta, portal do paciente) com transcrição da consulta por IA e um agente de IA no WhatsApp vendido à parte. Atende médicos e mais de dez outras áreas (odontologia, psicologia, nutrição, fisioterapia, podologia, estética). É feito e mantido pela Agência 365 (L&L Shop Soluções e Serviços Ltda, CNPJ 09.525.174/0001-42, São Paulo/SP), que vende também o "Método 365" de marketing; o responsável citado é Leonardo da Mata ([sobre](https://www.zenclinic.com.br/sobre)). Preço público de R$ 59,90 por profissional (R$ 47,92 no anual), sem teste grátis: venda por demonstração guiada e 30 dias de garantia. Primeira vez no vigia em 08/12/2026.

A diferença para o Calima: é um ERP de clínica com secretária no balcão, faturamento de convênio e relatórios, e a IA é um módulo dele. O Calima é o celular do médico (ditado, documentos, teleconsulta), sem clínica em volta.

## Público e preço

- **Público:** clínicas e consultórios com recepção; páginas por especialidade médica e por outras áreas da saúde, e páginas "alternativa ao" iClinic, Feegow, Doctoralia, Amplimed, Ninsaúde, Shosp, Simples Dental, Clinicorp e Codental.
- **Preço** ([preços](https://www.zenclinic.com.br/precos), lido em 08/12/2026): R$ 59,90 por profissional no mensal, R$ 47,92/mês no anual (−20%). Inclui agenda com confirmação e lembrete, agendamento online, prontuário, transcrição com IA, receita, atestado e exames, financeiro, TISS, recepção com fila, teleconsulta e uma franquia de IA de cerca de 10 marcações por mês pelo agente.
- **À parte, sem preço público:** agente de IA completo no WhatsApp (add-on por número, com 2 agentes, segundo a [página dos agentes](https://www.zenclinic.com.br/funcionalidades/chatbots-whatsapp-agentes-ia)), uso de IA acima da franquia (por consumo), conciliação bancária e outros módulos, Método 365.
- **Teste:** não há. Demonstração guiada; 30 dias de garantia com devolução do valor ([preços](https://www.zenclinic.com.br/precos), [tour](https://www.zenclinic.com.br/tour-do-sistema)).
- **Contrato:** mensal sem fidelidade; cancelamento com 7 dias de aviso e dados para exportar por 30 dias ([termos](https://www.zenclinic.com.br/termos-de-uso), atualizados em 06/12/2026).

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Transcrição da consulta | Médico pede o consentimento, grava a consulta inteira com o prontuário aberto; ao encerrar, a IA transcreve e organiza queixa, HDA e sintomas; o médico corrige, completa o exame físico e assina. Gravação opcional a cada atendimento | só anunciada (página de venda; o exemplo é ilustração) | [transcrição com IA](https://www.zenclinic.com.br/funcionalidades/transcricao-ia), 08/12/2026 | **tem em parte**: ditado do médico (`public/js/recorder.js`); as duas pontas só na teleconsulta (`public/js/tele/tele-transcricao.js`). Destino: evidência a mais na S-004 |
| Limites da IA | Não sugere diagnóstico nem conduta e não escreve receita a partir da gravação | só anunciada | [IA para clínicas](https://www.zenclinic.com.br/ia-para-clinicas), [segurança](https://www.zenclinic.com.br/seguranca-e-lgpd), 08/12/2026 | **tem**: texto montado por código e revisão obrigatória (`public/js/template.js`, invariantes do `CLAUDE.md` do calima) |
| Prontuário | Abre pela consulta da agenda; aba "Última consulta", histórico, modelos de anamnese por especialidade, evolução | só anunciada | [prontuário](https://www.zenclinic.com.br/funcionalidades/prontuario-eletronico), 08/12/2026 | **tem**: ficha com atendimentos anteriores (`public/js/paciente-ficha.js`) |
| Escalas no prontuário | EVA de dor, PHQ-9, GAD-7 e WHO-5 prontas para aplicar, resultado guardado no prontuário | documentada (changelog de 02/12/2026) | [novidades](https://www.zenclinic.com.br/novidades), 08/12/2026 | **tem em parte**: só EVA, qSOFA, Glasgow, CURB-65 e Wells, e só no navegador (`public/js/scores.js`, trava em `public/js/app.js` linha do `btn-escore`). Destino: S-016 |
| Documentos com QR de verificação | Documento guardado na ficha e com QR para conferir | documentada (changelog) | [novidades](https://www.zenclinic.com.br/novidades), 08/12/2026 | **tem** o equivalente: assinatura ICP-Brasil no VIDaaS com os códigos do ITI para o validador oficial (`public/js/pdf-iti.js`); não entra |
| Receita, atestado, exames, Receita Saúde | Receita com base de medicamentos da Anvisa, kits de exames, atestados, recibo do Receita Saúde | só anunciada | [funcionalidades](https://www.zenclinic.com.br/funcionalidades), 08/12/2026 | **tem** receita, C1, atestado, exames com conjuntos e encaminhamento (`public/js/receita-ui.js`, `public/js/atestado-ui.js`, `public/js/exames-pdf.js`); recibo fiscal fora do escopo |
| Teleconsulta | Sala no navegador, link único que expira, sala de espera com o médico admitindo, chat, compartilhamento de tela, gravação opcional com consentimento, sem custo por minuto | só anunciada | [teleconsulta](https://www.zenclinic.com.br/funcionalidades/teleconsulta), 08/12/2026 | **tem em parte**: sala, espera e foto do paciente (`public/js/portal/portal-sala.js`, `public/js/tele/tele-fotos.js`); sem chat de texto e sem compartilhar tela (busca por "getDisplayMedia", "createDataChannel" e "chat" vazia em `public/js/tele/` e `public/js/portal/`). Destino do chat: S-017; tela: só na ficha (valor baixo) |
| Portal do paciente | Próximas consultas, histórico e documentos em PDF; entrada sem senha com CPF + nascimento + código de 6 dígitos no e-mail (10 min, 5 tentativas); link de download vale 15 min | só anunciada (tela é montagem) | [portal do paciente](https://www.zenclinic.com.br/funcionalidades/portal-do-paciente), 08/12/2026 | **tem** portal com consultas e documentos (`public/js/portal/`); entrada sem senha não entra (a chave do paciente nasce da senha, como na ClinistIA) |
| Horário de atendimento e bloqueios | Horário por profissional, bloqueio de férias, congresso e feriados na agenda; "horas vagas" e relatório de ocupação | vista em tela (prints na ajuda, conta "Carlos Demo") | [guia de horários](https://www.zenclinic.com.br/guias/horarios-e-horas-vagas), 08/12/2026 | **não tem**: grade fixa sem disponibilidade nem bloqueio (`server/lib/agenda-paciente.js`, comentário do `gradeHorarios`). **Já está nas pendências**: "Grade de horários do paciente não olha a agenda do médico" (`PENDENCIAS.md`); não vira sugestão |
| Aviso de agenda fechada | Ao fechar um dia com consultas marcadas, o sistema oferece avisar os pacientes; nada sai sem confirmação | documentada (changelog) | [novidades](https://www.zenclinic.com.br/novidades), 08/12/2026 | **não tem** (depende do item acima, já nas pendências); anotar junto quando ele for feito |
| Segurar novo agendamento depois de falta | Ao registrar falta, a IA do WhatsApp e o agendamento online só oferecem horário depois de 7 a 30 dias; selo na ficha; a equipe marca qualquer dia | vista em tela (prints na ajuda) | [guia de horários, passo 9](https://www.zenclinic.com.br/guias/horarios-e-horas-vagas), 08/12/2026 | **não tem**: o Calima marca a falta (`nao_compareceu` em `server/lib/agenda-paciente.js`) mas não trava a nova marcação. Não entra: a teleconsulta do Calima é paga antes, então a falta não custa ao médico; valor baixo |
| Lista de espera | Nos horários livres, botão "Avisar" mostra quem espera e a mensagem pronta; nada sai sem confirmar | documentada (ajuda, sem print) | [guia de horários, passo 6](https://www.zenclinic.com.br/guias/horarios-e-horas-vagas), 08/12/2026 | **não tem** (busca por "lista de espera", "lista_espera" e "waitlist" vazia em `public/js`, `server`, `site`). Não entra: conforto, num só concorrente, e a grade ainda não tem disponibilidade real |
| Agente de IA no WhatsApp | Pergunta especialidade, médico e período, oferece horários reais, cria a consulta com selo "IA", confirma com endereço, lembra na véspera; para quando alguém da equipe responde; opção de aprovar cada marcação; reconhece paciente pelo telefone | só anunciada (conversa é exemplo) | [secretária virtual](https://www.zenclinic.com.br/secretaria-virtual-com-ia-para-clinicas), [agentes](https://www.zenclinic.com.br/funcionalidades/chatbots-whatsapp-agentes-ia), 08/12/2026 | **tem**: Secretária IA do Calima no WhatsApp (`workstations/Secretaria_IA/`, fora do repo); add-on por médico em piloto |
| Paciente que não quer mensagens | Marcado na ficha, sai de todos os envios automáticos | documentada (changelog) | [novidades](https://www.zenclinic.com.br/novidades), 08/12/2026 | **tem**: lista de descadastrados por hash do e-mail, que o lembrete ao paciente respeita (`server/lib/lembrete-paciente.js`, `server/lib/convites-pendentes.js`); não entra |
| Painel do dia, fechar o dia em lote, relatórios de ocupação e frequentes | Telas de gestão da clínica | documentada (changelog) | [novidades](https://www.zenclinic.com.br/novidades), 08/12/2026 | fora: painel de gestão, que o `PRODUCT.md` rejeita |
| TISS, financeiro, conciliação, fila e totem | Gestão de clínica | só anunciada | [preços](https://www.zenclinic.com.br/precos), 08/12/2026 | fora do escopo (clínica/B2B) |
| Segurança | 2 etapas por código no e-mail, perfis (secretária não vê prontuário por padrão), criptografia no armazenamento, clínica controladora e ZenClinic operador | só anunciada | [segurança e LGPD](https://www.zenclinic.com.br/seguranca-e-lgpd), 08/12/2026 | **tem** e vai além: cifra no aparelho, servidor sem a chave (invariante 2 do calima, `public/js/escrow.js`) |
| App nas lojas | Nenhum app achado na busca; site diz que funciona no navegador | não encontrado nas páginas lidas | busca de 08/12/2026 | **tem**: app iOS na App Store e PWA |

## Design e estrutura

- **Telas vistas:** o tour do site ([print](https://agente.cassiogon.tech/prints/5a7b028216f2415ec6afae2aef671367.jpg)) mostra a agenda do dia com dados fictícios: lista por hora com faixa colorida por status (em atendimento, confirmado, aguardando, livre), e à direita o cartão do paciente escolhido com "Confirmou pelo WhatsApp ontem às 18:12" e dois botões, "Abrir prontuário" e "Remarcar". O próprio site diz que o tour é uma simulação, então conta como página de venda. As imagens da ajuda parecem do produto (conta "Carlos Demo"): a janela de horários de atendimento ([print](https://agente.cassiogon.tech/prints/c7a55131f56dfc816f33111cef386217.jpg)) é uma lista de faixas dia + início + fim com lixeira, e um aviso âmbar no topo quando o horário difere do que a IA usa, com o conserto em um clique ("Usar os do agendamento online").
- **O que fazem bem:** a ajuda é boa: cada guia abre com uma "resposta curta", passos numerados com o nome exato de cada botão e o print, e uma seção de dúvidas do suporte. O changelog é datado e escrito para o usuário ("Paciente faltou? Segure o próximo agendamento"). Os avisos não mandam nada sozinhos ("nada é enviado sem a clínica confirmar"), que é a mesma linha do Calima.
- **O que fazem mal ou não deu para ver:** o produto é de recepção e gestão (painel do dia, relatórios, totem, TISS), com o médico como mais um usuário; o `PRODUCT.md` do Calima rejeita essa cara de ERP. A página de venda é genérica (fundo escuro, verde, foto de banco de imagem com fone de ouvido, CTA "Agendar demonstração" fixo no rodapé do celular, [print](https://agente.cassiogon.tech/prints/4feff32377e986bb03bdd0e764938a67.jpg)). Não deu para ver a tela do prontuário, a da gravação nem a da teleconsulta reais, nem o uso no celular: não há app e o tour só mostrou a agenda. Toques e fluxo do atendimento: não deu para ver.
- **Para o Calima, sem copiar:** o aviso "estes horários estão diferentes" com o conserto ao lado é um bom padrão para quando a grade do portal ganhar disponibilidade (item já nas pendências).

## Lacunas

- Telas reais do prontuário, da transcrição, da teleconsulta e do portal (só montagens ou ilustrações nas páginas de venda).
- Preço do agente de IA completo e do uso acima da franquia.
- Modelo de IA e fornecedor da transcrição; onde fica o áudio e por quanto tempo.
- Se o WhatsApp usa a API oficial da Meta (não dito nas páginas lidas; há um post do blog sobre oficial × não oficial que não foi lido).
- Assinatura digital: os documentos têm QR, mas as páginas lidas não falam em ICP-Brasil (o blog tem um post sobre receita ICP-Brasil, não lido).
- As respostas da FAQ da secretária não vieram no texto lido.
- Os outros guias (TISS, Receita Saúde, agendamento online, pacotes, odontograma, financeiro) não foram lidos.
- Fontes que não abriram: nenhuma; nenhuma página tentou dar ordens.

## Vale criar conta?

**Não.** Não há conta para criar: o ZenClinic não tem teste grátis e só vende depois de uma demonstração com a equipe, o que exigiria falar com vendas. Para registro: os [termos](https://www.zenclinic.com.br/termos-de-uso) (06/12/2026, texto curto de 10 seções) pedem informações verídicas no cadastro, proíbem compartilhar login e "tentar acessar ou modificar funcionalidades do sistema sem autorização", e não falam de robôs, engenharia reversa, uso por concorrente ou registro profissional. O que falta (telas do prontuário e da gravação) não mudaria as sugestões de hoje.

## Histórico

- 2026-12-08: ficha criada (rotina das 04h30), cobertura parcial.
