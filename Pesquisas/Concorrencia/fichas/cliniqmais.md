---
title: CliniqMais
estudado_em: 2026-12-05
site: https://cliniqmais.com/
cobertura: parcial
area: Concorrencia
source: routine
---

# CliniqMais

## Resumo

Prontuário eletrônico brasileiro, só no navegador (nenhum app achado na App Store nem no Google Play), criado por um psiquiatra e voltado primeiro à saúde mental. Atende qualquer médico e mais 7 profissões. Grava a consulta ("Escuta Ativa"), transcreve e organiza a evolução por especialidade com a OpenAI, e o médico revisa. Tem receita ICP-Brasil (BirdID ou VIDaaS), Memed, SNCR, telemedicina com sala de espera, portal do paciente sem senha, pré-consulta, escalas e financeiro. Preço: grátis sem IA; IA a R$ 89/mês; teleconsulta a R$ 239/mês por médico. A central de ajuda é pública e detalhada (é a mesma do sistema), o que dá cobertura documental boa. As telas do produto, porém, só aparecem em ilustrações do site marcadas "DADOS FICTÍCIOS", por isso a cobertura é **parcial**.

## Público e preço

- Público: psiquiatras e psicólogos em primeiro lugar; depois qualquer médico, clínicas multiprofissionais e de dependência química. Exige CRM ou CRP ativo ([termos, item 1 e 5](https://cliniqmais.com/termos)).
- [Planos, lidos em 05/12/2026](https://cliniqmais.com/planos):
  - Inicial R$ 0, sem cartão e sem prazo: pacientes e receitas sem limite, 20 evoluções, agenda, portal, pré-consulta, Memed, ICP-Brasil, 3 escalas. **Sem IA.**
  - Profissional R$ 89/mês: IA de documentação, 20 h de transcrição por mês, evoluções ilimitadas, 37 escalas, financeiro.
  - Elite R$ 239/mês por médico: telemedicina (2.000 min/mês) e 50 h de transcrição.
  - Conta nova: 14 dias do Profissional sem cartão (30 por indicação), com 3 h de transcrição. Garantia de 7 dias nos pagos; pagamento só por cartão (Stripe).
  - Avulsos: 10 h de transcrição por R$ 49; 10 h de teleconsulta por R$ 79 (Elite).
- Comparado ao Calima: voz + teleconsulta custam R$ 239 lá, contra R$ 49,90 no Calima (`server/lib/env.js`, `site/index.html`). A diferença do CliniqMais é o grátis que não expira.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Gravar a consulta inteira e virar evolução | "Escuta Ativa" liga o botão "Gravar (IA)"; a IA organiza em blocos por especialidade, inclusive a hipótese que o médico **verbalizou**; o médico revisa | documentada | [ajuda: Atendimento](https://cliniqmais.com/central-de-ajuda/atendimento), 05/12/2026 | tem em parte: presencial é ditado do médico (`public/js/recorder.js`); as duas vozes só na teleconsulta (`public/js/tele/tele-transcricao.js`). Destino: S-004 |
| Áudio guardado no navegador se a geração falhar | "O áudio fica preservado no seu navegador" e o botão "Reprocessar Áudio" tenta de novo; consulta longa vai em segmentos | documentada | [ajuda: Atendimento](https://cliniqmais.com/central-de-ajuda/atendimento), 05/12/2026 | tem em parte: só em memória (`lastAudioBlob` em `public/js/app.js`). Destino: S-010 |
| Voz do paciente na teleconsulta | No Chrome/Edge do computador, compartilhando o áudio da aba; nova gravação "em teste" pega da chamada também no celular | documentada | [ajuda: Telemedicina](https://cliniqmais.com/central-de-ajuda/telemedicina), 05/12/2026 | tem: as duas pontas, em trechos (`public/js/tele/tele-transcricao.js`) |
| Nome do paciente fora da IA | Nome trocado por iniciais nos textos enviados à OpenAI; CPF, SUS e telefone mascarados na reescrita e no assistente; o áudio vai como foi falado | documentada | [ajuda: IA de documentação](https://cliniqmais.com/central-de-ajuda/ia-de-documentacao), 05/12/2026 | tem, e mais forte: nome cifrado no aparelho e trocado por [PACIENTE] (`public/js/anonymize.js`) |
| Registro do uso de IA na evolução | Guarda modelo e momento da geração; texto inserido pelo assistente leva marca de IA | documentada | [prontuário por voz](https://cliniqmais.com/prontuario-por-voz) e [ajuda: IA](https://cliniqmais.com/central-de-ajuda/ia-de-documentacao), 05/12/2026 | tem: registro do uso de IA em produção (`PENDENCIAS.md`, item CFM 2.454); o resto do tema (D1–D4) está em espera por ordem do Cássio |
| Aceite do médico antes de usar a IA, com "informar o paciente" | Bloqueia a IA até o aceite em Configurações; ciência do paciente pode ir na evolução | documentada | [ajuda: IA](https://cliniqmais.com/central-de-ajuda/ia-de-documentacao), 05/12/2026 | fora: é o D2 da CFM 2.454 ("informei o paciente"), parado por ordem do Cássio (`PENDENCIAS.md`) |
| Assistente que lê o prontuário | Painel lateral resume evoluções, linha do tempo de remédios, "registros de risco" com data e trecho; recusa CID, conduta, dose e interação | documentada | [ajuda: IA](https://cliniqmais.com/central-de-ajuda/ia-de-documentacao), 05/12/2026 | tem em parte: atendimento integrado usa o histórico (`server/lib/atendimento-prompt.js`). Não entra: "registros de risco" esbarra no D1 (risco), em espera |
| Pauta da próxima consulta | IA monta pendências a partir das evoluções anteriores | documentada | [prontuário eletrônico](https://cliniqmais.com/prontuario-eletronico) e [termos, item 3](https://cliniqmais.com/termos), 05/12/2026 | a confirmar; não entra hoje (limite do dia; perto do atendimento integrado) |
| Partir da evolução anterior | Importa a evolução anterior do mesmo paciente como rascunho | documentada | [ajuda: Atendimento](https://cliniqmais.com/central-de-ajuda/atendimento), 05/12/2026 | tem em parte: reavaliação reaproveita HDA, HPP, alergias e HD do atendimento salvo (`public/js/reavaliacao.js`). Não entra: o Calima já cobre o caso do plantão |
| Modo guiado por cliques (HMA, exame do estado mental) | Caixas de sintomas viram texto formal | documentada | [ajuda: Atendimento](https://cliniqmais.com/central-de-ajuda/atendimento), 05/12/2026 | não entra: digitação por cliques foge do "ditar e revisar" do `PRODUCT.md` |
| Atalhos de texto (/ndt → "Nega dor torácica") | Expansão de frases próprias | só anunciada (ilustração) | [prontuário eletrônico](https://cliniqmais.com/prontuario-eletronico), 05/12/2026 | a confirmar; não entra (só anunciada, e o Calima é por voz) |
| Evolução finalizada travada, correção versionada | Rascunho editável; finalizada só aceita adendo ou correção que guarda o original | documentada | [ajuda: Atendimento](https://cliniqmais.com/central-de-ajuda/atendimento), 05/12/2026 | a confirmar: não achei trava nem versão em `server/routes/records.js` e `public/js/prontuario-leitura-ui.js` numa busca rápida. Não entra hoje (limite do dia) |
| Pré-consulta pelo portal | Link pelo celular: contato, motivo, remédios, alergias e escalas; "Importar para Evolução" com um botão | documentada | [ajuda: Pré-consulta](https://cliniqmais.com/central-de-ajuda/pre-consulta-e-escalas), 05/12/2026 | não tem: check-in de um botão (`public/js/portal/portal-checkin.js`). Destino: S-001 |
| Portal: paciente pede renovação de receita, documento ou relata piora | Aba "Solicitar"; a equipe recebe notificação e o pedido fica registrado; acesso por link com data de nascimento, sem senha | documentada | [ajuda: Portal do Paciente](https://cliniqmais.com/central-de-ajuda/portal-do-paciente), 05/12/2026 | não tem: o portal não tem pedido do paciente (módulos em `public/js/portal/`, rotas `server/routes/portal*.js`, busca por "renov", "solicit", "pedido"). Destino: S-012 |
| Diário do paciente e escalas em casa | "Como tô hoje" (humor, sono, ansiedade) e escalas respondidas no portal | documentada | [ajuda: Portal do Paciente](https://cliniqmais.com/central-de-ajuda/portal-do-paciente), 05/12/2026 | não tem; não entra: é de saúde mental e longitudinal, foge do plantonista |
| Teleconsulta com sala de espera e termo | Link por WhatsApp/e-mail, termo com data, hora e IP, médico admite o paciente; janela de vídeo flutua sobre o prontuário | documentada | [ajuda: Telemedicina](https://cliniqmais.com/central-de-ajuda/telemedicina), 05/12/2026 | tem: termo aceito antes da sala (`server/routes/portal-consultas.js`), link fixo e sala de espera (`public/js/portal/portal-espera.js`) |
| Receita simples, controle especial e antimicrobiano com ICP-Brasil | BirdID ou VIDaaS dentro do app; SNCR; Memed | documentada | [prontuário por voz](https://cliniqmais.com/prontuario-por-voz) e [ajuda](https://cliniqmais.com/central-de-ajuda), 05/12/2026 | tem em parte: receita e C1 no app, assinatura feita fora, no VIDaaS (`public/js/documento-view.js`) |
| Confirmação por WhatsApp | Automática pelo número oficial (com autorização) ou modelo pronto para envio manual | documentada | [prontuário por voz](https://cliniqmais.com/prontuario-por-voz), 05/12/2026 | fora: aviso ao paciente por modelo pago da Meta está vetado; o Calima avisa por e-mail |
| Secretária, contador e equipe sem custo | Perfis com permissões; IA bloqueada para secretária | documentada | [termos, item 3](https://cliniqmais.com/termos) e [ajuda](https://cliniqmais.com/central-de-ajuda), 05/12/2026 | fora do escopo (equipe/clínica) |
| Financeiro, Carnê-Leão, repasse | Caixa, previsão de 30 dias, exportação ao contador | só anunciada | [prontuário por voz](https://cliniqmais.com/prontuario-por-voz), 05/12/2026 | fora: cara de ERP, que o `PRODUCT.md` rejeita |
| Importar do Amplimed e de CSV/Excel | Assistente de importação com mapeamento | documentada | [planos, FAQ](https://cliniqmais.com/planos), 05/12/2026 | a confirmar; não entra hoje |

## Design e estrutura

- **Venda × produto:** o site é limpo e claro (fundo cinza-claro, azul único, tipografia grande), e funciona bem no celular. Única falha: o aviso de cookies cobre a parte de baixo da tela ([print do celular](https://agente.cassiogon.tech/prints/4c6a9ba9228f94adaa507d786b5b73c7.jpg)). As "telas" do site são ilustrações em HTML com "DADOS FICTÍCIOS" ([print da página](https://agente.cassiogon.tech/prints/d612a22858476e15aa1218cb79d40e38.jpg)): menu de 5 itens no topo (Início, Agenda, Consultas, Pacientes, Financeiro), abas no paciente (Resumo clínico, Atendimento, Prescrições, Documentos, Telemedicina) e seções à esquerda. Isso é estrutura de ERP de consultório, mais densa que o Calima. Como pode ser montagem, conta só como anunciada.
- **Fluxo:** a ajuda descreve bem os caminhos (ex.: Agenda → "Atender" → card "Pré-Consulta Preenchida" → "Importar para Evolução"), mas não dá para contar toques sem a tela real. Não deu para ver o app no celular: não há app nas lojas e a ajuda não diz como fica a gravação no telefone.
- **O que funciona e cabe no Calima:** (1) aviso de "rascunho gerado pela IA, revise antes de finalizar" colado ao botão Finalizar, com estados "Rascunho" e "Finalizar" lado a lado (ilustração); o Calima já tem a revisão obrigatória. (2) Recuperar a gravação que falhou sem perder a consulta (S-010). (3) Pré-consulta que entra na evolução com um botão, sem sobrescrever (S-001).
- **O que fica mal:** muita função e muito menu (financeiro, indicadores, chat da equipe, desfechos), justamente a "cara de ERP" que o `PRODUCT.md` rejeita. O assistente de IA em painel lateral de chat também vai contra o "sem chatbot".
- Prints deste estudo: 3 (planos no celular; prontuário no computador e no celular). Nenhuma tela real do produto.

## Lacunas

- Telas reais do app (computador e celular), estados vazios, erros e número de toques: não públicos (só ilustrações).
- Vídeos curtos citados na ajuda (1:06, 1:32 etc.): não abertos nesta leitura.
- Política de privacidade completa e página de segurança: não lidas por inteiro (a ajuda da IA resume o envio à OpenAI).
- Se a estruturação da evolução gravada recebe o CID verbalizado e o sugere: a ajuda diz só "a hipótese que você verbalizou".
- Sem avaliações de loja (não há app); avaliações no Google só citadas no site.

## Vale criar conta?

**Não.** O material público (ajuda inteira aberta, planos e termos) já responde quase tudo; o que falta é a tela real, e ela não mudaria as sugestões de hoje. Para registro: o plano grátis não pede cartão, mas exige CRM/CRP ativo, e os termos dizem que "uso não clínico ou automatizado" pode ser limitado ([termos, item 4](https://cliniqmais.com/termos)). Não achei cláusula específica sobre concorrente, engenharia reversa ou cópia nos termos lidos (versão de 11/11/2026).

## Histórico

- 2026-12-05: ficha criada (primeira vez no vigia, achado 1 do dia).
