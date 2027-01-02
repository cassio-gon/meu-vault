---
title: Vigia de Concorrência — 2027-01-02
date: 2027-01-02
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Sem mudança relevante desde 2027-01-01.** Fim de semana de feriado: nenhum lançamento, preço novo ou rodada nos alvos.
- Regulação igual: artigos repetem a CFM 2.454, o P&R de SaMD da Anvisa (24/12) e a agenda da ANPD 2027-2028; a tabela do WhatsApp de 1º/01/2027 entrou em vigor sem mudar o Brasil, como já registrado em 30/12.
- Varredura completa foi em 29/12; a próxima vence na segunda, 04/01.
- **Estudo do dia: WCare** (cobertura parcial): ERP de clínica (fisioterapia, quiropraxia, estética) com ditado em dois modos, "Só transcrever" e "Zoe organiza", a partir de R$ 217/mês + R$ 69 da teleconsulta + R$ 50 da transcrição. Nenhuma sugestão nova: o Calima já faz o essencial; só entrou evidência (só anunciada) na S-028 e na S-036.

> Comparado com o relatório de **2027-01-01**. **Varredura completa:** não. Calima conferido no repo: `origin/main` ainda em `b07613f`, sem commit novo; `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com padrão 4990.

## Achados

Nenhum achado hoje.

## Regulação

- **CFM:** nada novo; só guias e artigos sobre a 2.454 ([A.C.Camargo](https://accamargo.org.br/sobre-o-cancer/noticias/cancer-de-pele-o-que-a-ia-e-os-apps-ja-fazem), há ~3 dias). Um texto de opinião aponta que enfermagem, fisioterapia e psicologia seguem sem regra equivalente de IA ([Radar DevOrgânico](https://radar.devorganico.com.br/articles/13715/cfm-regula-uso-de-ia-por-medicos-mas-deixa-enfermagem-e-chatbots-sem-regra-clara), há ~5 dias); não é norma.
- **Anvisa / ANPD:** só repercussão do P&R de SaMD de 24/12 ([SBIS](https://sbis.org.br/noticia/anvisa-atualiza-orientacoes-sobre-a-regularizacao-de-softwares-como-dispositivos-medicos/), há ~3 dias) e da agenda da ANPD 2027-2028, já registrados. As suspensões de dispositivos da Anvisa em 31/12 são de hardware, sem relação.
- **CFP, CFN, CFO, COFFITO, Cofen, App Store:** nada novo.
- **WhatsApp / Meta:** a tabela de 1º/01/2027 entrou em vigor ([WhaTools](https://wha.tools/blog/whatsapp-api-pricing-january-2027-now-live), 01/01); o Brasil segue igual, como registrado em 30/12.

## Pressão de preço

Sem mudança. Nenhum prontuário com IA novo abaixo de R$ 49,90. Teleconsulta avulsa: Doutor Chamada (R$ 49,90 adulto), WhatsMED (R$ 59,90) e THM (R$ 49,90) seguem como na tabela de 29/12. Secretária por profissional: nada novo.

## Comoditização

Sem mudança. Nenhuma big tech lançou ditado clínico em pt-BR.

## Posicionamento

Sem mudança de recomendação.

---
Checado hoje: 11 buscas (prontuário com IA, secretária no WhatsApp, CFM, rodadas, escribas globais, teleconsulta avulsa, Meta/WhatsApp, Anvisa/ANPD, outras profissões, ERPs grandes, escriba grátis). Vistos e já registrados: CLINICAPRO, Pixeon (retrospectiva), Voa, Cloudia, Secretária IA, Syntia, The SecretárIA, Clara, ConverZAP, topSecretária, MedLite, Julia, SoulClinic, GestãoDS, THM, Samaris, Doutor Chamada, WhatsMED, PsicoManager (resumo da sessão por IA), DietSystem, Conexa, iClinic. Notícias sem efeito: artigo de opinião do CFO da Doctoralia sobre adoção de IA; queixa no Reclame Aqui sobre queda da Amplimed (uma reclamação, sem comunicado oficial).

Reserva: nenhuma página precisou de Firecrawl ou WebFetch. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **WCare** ([wcare.com.br](https://wcare.com.br/)), cobertura **parcial**. Li prontuário (com a demonstração do ditado, aberta sem cadastro), Zoe, telemedicina, receituários, WhatsApp e planos, e o mapa do site; abri 3 prints reais do produto publicados no site e tirei 1 print do celular. Não achei app nas lojas, central de ajuda nem changelog; não li os termos de uso. Ficha em `Pesquisas/Concorrencia/fichas/wcare.md`.

Nenhuma sugestão nova nem mudança de nota hoje. O WCare entrou só como evidência, sem mudar a força: [S-028](https://wcare.com.br/modulos/receituarios) (receita assinada cancelada ganha selo e motivo; só anunciada) e [S-036](https://wcare.com.br/modulos/receituarios) (receita ditada com dicionário de posologia; só anunciada).

Ficaram fora: "Só transcrever" (o Calima já mostra a transcrição bruta editável, `public/index.html`), IA sem CID nem conduta (mesma regra do Calima), QR de verificação (a receita do Calima é ICP e se confere no validar.iti.gov.br, `public/js/pdf-iti.js`), resumo na abertura do prontuário (conforto; o útil é a S-035), evolução confidencial (conta de um profissional), sala de espera com termo e pagamento antes (o Calima já tem), Zoe de gestão (chatbot, rejeitado no `PRODUCT.md`), confirmação por WhatsApp (avisos só por e-mail), financeiro, estoque, CRM e PDV (cara de ERP).

**Design:** os prints reais mostram uma janela "Nova evolução" com o modo de ditado visível antes de falar e um painel "Ouvindo" com a fala ao vivo; o texto organizado volta com "Confira antes de salvar" e Desfazer ([print](https://agente.cassiogon.tech/prints/0c83d37471755c18302208d03d391324.jpg)). O contra é ser um ERP de computador com 14 ícones na barra, ditado do navegador (sem Firefox; no Chrome passa pelo Google) e nenhuma tela de celular do prontuário.

**Vale criar conta?** Não. Ditado, IA e assinatura aparecem em prints reais e na demonstração aberta; o teste de 7 dias sai pelo consultor no WhatsApp.

Parte B: 9 páginas e imagens lidas no agente web, nenhuma na reserva. Nenhuma página tentou dar ordens.
