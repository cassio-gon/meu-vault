---
title: Serena Notes
estudado_em: 2026-12-15
site: https://serenanotes.ai/
cobertura: parcial
area: Concorrencia
source: routine
---

# Serena Notes

## Resumo

Copiloto de IA para saúde mental: psiquiatra, psicólogo e também o clínico e o médico de família que atendem ansiedade, depressão e insônia. Escuta a consulta presencial ou online em tempo real, sugere perguntas durante a consulta e, ao fim, gera uma minuta com anamnese ou evolução, hipóteses diagnósticas (CID e DSM-5) e sugestões de conduta, para o profissional revisar e copiar para o prontuário que já usa. Acompanha PHQ-9 e GAD-7. Não é prontuário completo: não tem agenda, teleconsulta própria nem cobrança do paciente nas páginas lidas. É da SERENA TECNOLOGIA E BEM ESTAR LTDA (CNPJ 55.051.986/0001-10, Brasília/DF), a mesma do app de conversa "Serena" ([serenaapp.com](https://www.serenaapp.com/)). O fundador e responsável técnico é o psiquiatra Marco Abud. Anunciou em 13/12/2026 a notificação na Anvisa como software dispositivo médico (nº 81915610004 no rodapé do site). Primeira vez no vigia em 14/12/2026.

A diferença para o Calima: a Serena é um copiloto clínico de uma área só, que vende justamente o apoio à decisão (hipóteses, conduta, perguntas). O Calima é o prontuário e o atendimento do médico, com ditado, documentos, teleconsulta e portal. Ele também tem a Sugestão IA, mas não a vende como dispositivo médico.

## Público e preço

- **Público:** psiquiatra, psicólogo e terapeuta (psicanálise, humanista, TCC, ACT), e o clínico e o médico de família na saúde mental da atenção primária ([página inicial](https://serenanotes.ai/), [IA para médicos](https://serenanotes.ai/ia-para-medicos), lidas em 15/12/2026).
- **Preço:** não público. As páginas só têm a calculadora de ganho. Os termos dizem que é assinatura recorrente pela Stripe, com reajuste anual pelo IPCA, e que o valor aparece antes da compra ([termos, cl. 5.1](https://serenanotes.ai/terms), versão de 24/11/2025).
- **Teste:** 7 dias grátis; o FAQ diz "sem necessidade de cartão de crédito" ([página inicial](https://serenanotes.ai/)). Os termos não falam de cartão.
- **Cancelamento:** a qualquer momento, sem multa; reembolso só nos 7 dias de arrependimento ([termos, cl. 6](https://serenanotes.ai/terms)).

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Escutar a consulta inteira | Presencial ou por telemedicina, em tempo real, sem digitar; o áudio é processado e descartado e só o texto cifrado fica | só anunciada | [página inicial](https://serenanotes.ai/), [prontuário de saúde mental](https://serenanotes.ai/prontuario-saude-mental), 15/12/2026 | **tem em parte**: ditado no presencial (`public/js/recorder.js`); as duas pontas só na teleconsulta do médico (`public/js/tele/tele-transcricao.js`). Destino: evidência a mais na S-004 (só anunciada, não conta) |
| Perguntas sugeridas durante a consulta | A IA sugere perguntas-chave de protocolos e mostra o que já foi explorado | só anunciada | [IA para psicólogos](https://serenanotes.ai/ia-para-psicologos), 15/12/2026 | **tem em parte**: o atendimento integrado conversa com o médico e aponta o que falta, nos planos pagos (`public/js/atendimento-integrado.js`). Destino: sem sugestão; é apoio clínico (RDC 657/2022 e itens D1–D4 da CFM 2.454 em espera) |
| Hipóteses diagnósticas e conduta | Minuta com hipótese principal, diferenciais, CID e DSM-5, formulação 4P e plano terapêutico | só anunciada | [anamnese psiquiátrica](https://serenanotes.ai/anamnese-psiquiatrica), [software para psiquiatra](https://serenanotes.ai/software-para-psiquiatra), 15/12/2026 | **tem**: Sugestão IA no navegador e no Android (`public/js/sugestao-ui.js`, `server/routes/sugerir.js`), de volta desde 10/12 |
| Anamnese e evolução estruturadas | 10 blocos na anamnese psiquiátrica; 4 campos do CFP no registro psicológico; SOAP ou descritivo; campos sem registro sinalizados; achado inferido marcado como inferência; risco não explorado dito no texto | só anunciada | [anamnese psiquiátrica](https://serenanotes.ai/anamnese-psiquiatrica), [prontuário psicológico](https://serenanotes.ai/prontuario-psicologico), 15/12/2026 | **tem**: template por campo, campo não ditado vazio e destacado na revisão (`public/js/template.js`, `public/js/prontuario-leitura-ui.js`); registro psi do CFP (`public/js/registro-psi.js`). "Marcar inferência" é parente da S-020 (só anunciada, não conta) |
| Resumo da consulta anterior no retorno | "Comece o retorno com o resumo da última consulta" | só anunciada | [página inicial](https://serenanotes.ai/), 15/12/2026 | **tem**: linha do tempo com os 3 últimos atendimentos do paciente na tela de Atendimento (`public/js/paciente-timeline.js`) |
| PHQ-9 e GAD-7 com gráfico e aviso de reaplicação | Escalas entre as sessões, com histórico | só anunciada | [página inicial](https://serenanotes.ai/), 15/12/2026 | **tem em parte**: escores de urgência e EVA (`public/js/scores.js`). Destino: S-016 (a Serena já está lá desde 14/12) |
| Documentos psicológicos | Declaração de acompanhamento pronta; atestado, relatório e outros por modelo próprio descrito pela psicóloga; finalidade e destinatário antes de gerar; "[preencher]" no que falta | só anunciada | [documentos psicológicos](https://serenanotes.ai/documentos-psicologicos), 15/12/2026 | **tem em parte**: a psicóloga emite só a declaração de comparecimento (`public/js/profissoes.js`, comentário do `arquivoLivre`). Destino: atestado, relatório e laudo psicológicos já estão previstos para depois do piloto na spec (`docs/superpowers/specs/2026-10-25-psicologos-piloto-design.md`, seções 2, item 14, e 3); sem sugestão nova |
| Atestado, encaminhamento e relatório para o INSS (médico) | Gerados a partir da consulta | só anunciada | [IA para médicos](https://serenanotes.ai/ia-para-medicos), 15/12/2026 | **tem** atestado e encaminhamento/relatório com finalidade e "Trazer do último atendimento" (`public/js/atestado-ui.js`, `public/js/encaminhamento-ui.js`); relatório no formato do INSS **a confirmar** (só anunciada; não vira sugestão) |
| Exportar | Copiar e colar no prontuário que já usa; sem integração | só anunciada | [anamnese psiquiátrica](https://serenanotes.ai/anamnese-psiquiatrica), 15/12/2026 | **tem**: copiar, PDF e Word (`public/js/app.js`) |
| Consentimento do paciente | Não há tela nem termo de consentimento nas páginas; os termos põem no profissional toda a responsabilidade de informar o paciente | documentada (termos) | [privacidade, cl. 3.2.2](https://serenanotes.ai/privacy), [termos, cl. 7.2.3 e 8.3.9](https://serenanotes.ai/terms), 15/12/2026 | **tem**: termo antes da sala na teleconsulta (`public/js/portal/portal-sala.js`); no piloto de psicologia, consentimento na ficha com data (spec do piloto, item 11) |
| IA e dados | Google Vertex AI para transcrição e minuta; Cloudflare; Azure como infraestrutura; transferência aos EUA com cláusulas da ANPD; os termos admitem que a OpenAI pode processar os dados | documentada (termos) | [termos, cl. 3.1.3, 3.1.4 e 8.5](https://serenanotes.ai/terms), [privacidade, cl. 3.3 e 3.5](https://serenanotes.ai/privacy), 15/12/2026 | Diferente: no Calima, o nome vira [PACIENTE] antes da IA e é cifrado no aparelho (`public/js/anonymize.js`). Nada a sugerir |
| Notificação na Anvisa | Rodapé com o nº 81915610004 e o responsável técnico; anúncio em 13/12 | documentada (rodapé e anúncio) | [página inicial](https://serenanotes.ai/), [Instagram, 13/12/2026](https://www.instagram.com/p/Dg5hS4xlvCo/) | Contexto para a Sugestão IA (relatório de 14/12, achado 2); decisão do Cássio, não é sugestão |

## Design e estrutura

- **Não deu para ver o app.** O site só tem ilustrações animadas de uma janela escura "Serena - Sua Assistente Clínica" com balões vazios, sem tela real. Não há app nas lojas: as "Serena" do Google Play são o app de conversa da mesma empresa e apps de outros ([print da página inicial](https://agente.cassiogon.tech/prints/9449345b3367964ed425752caa5e1f63.jpg); [print de documentos, celular](https://agente.cassiogon.tech/prints/43b60ce86105fc1d70ee2aa1322fc264.jpg)). O produto abre em `app.serenanotes.ai/login`; não entrei.
- **Página de venda:** uma página por público (médico, psiquiatra, psicólogo, documentos, anamnese), todas com o mesmo miolo: diretrizes "OMS, APA, NICE", calculadora de receita e um comparativo direto contra "Scriba, Voa Health, Doctoralia". O tom vende o apoio à decisão, que é o que o `PRODUCT.md` do Calima trata com cuidado.
- **O que vale olhar:** a lógica de escrever no texto quando um tema crítico (risco) não foi explorado, em vez de deixar o campo vazio, e o "[preencher]" nos documentos. O Calima já destaca campo vazio na revisão; a diferença é que a Serena leva o aviso para o texto final (só anunciado).
- **O que não vale:** a mascote ilustrada e a calculadora de "receita adicional" puxam para o lado de marketing que o `DESIGN.md` evita.

## Lacunas

- Preço, limites de uso e planos: não públicos.
- Telas reais do produto, número de toques, versão no celular, estados vazios e erros: não vistos.
- Se grava pelo celular, pelo computador ou por extensão, e se aceita áudio enviado: não consta.
- Exportação em PDF ou Word e assinatura digital (o "Aprovar e Assinar" aparece só em ilustração): não consta.
- Os termos citam a OpenAI na cláusula de responsabilidade e o Google Vertex na lista de fornecedores; não dá para saber qual modelo roda hoje.
- Fontes que não abriram: nenhuma; o app (`app.serenanotes.ai`) exige login e não foi aberto.

## Vale criar conta?

**Talvez.** O material público não mostra nenhuma tela real, e o que falta é ver como aparecem a revisão, as hipóteses e o aviso de risco não explorado, que é a parte que interessa ao Calima (a Sugestão IA e o piloto de psicologia).
- **Cartão:** o FAQ diz que o teste de 7 dias não pede cartão ([página inicial](https://serenanotes.ai/)); os termos não falam disso.
- **Registro profissional:** os termos não exigem CRM ou CRP. O cadastro pede nome, e-mail, profissão ou especialização, CPF e endereço ([privacidade, cl. 5.1](https://serenanotes.ai/privacy)).
- **Termos** ([termos, 24/11/2025](https://serenanotes.ai/terms)): proíbem engenharia reversa (cl. 10.4); proíbem "imitação, cópia, plágio… reprodução, integral ou parcial" do conteúdo, sem separar cópia manual de automática (cl. 10.4); proíbem usar os Resultados para desenvolver produto concorrente sem autorização escrita (cl. 10.3). Não falam de robôs, scraping, monitoramento nem benchmarking. Proíbem inserir dados "falsos" ou de terceiros sem autorização (cl. 9.1.4), o que pode alcançar paciente fictício de teste; não há regra própria para dados de teste. A Serena pode suspender a conta por suspeita de uso indevido (cl. 9.2).
- Li os termos, a privacidade e a política de segurança pela extração do agente web; a resposta pareceu completa nos termos e foi cortada no fim da parte de retenção de dados.
- Isto é só informação para o Cássio decidir; não é parecer jurídico.

## Histórico

- 2026-12-15: ficha criada (cobertura parcial: só páginas de venda, termos, privacidade e segurança; sem tela do produto).
