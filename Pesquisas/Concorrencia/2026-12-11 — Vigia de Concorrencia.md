---
title: Vigia de Concorrência — 2026-12-11
date: 2026-12-11
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Prontuário Verde (novo no vigia):** sistema de clínica da OVYVA (Porto Alegre), forte em odontologia e estética, que agora se vende também para clínica médica com "Evoluções por IA", teleconsulta ilimitada e conector MCP para ChatGPT e Claude. Preço não público (só por demonstração).
- Não pressiona o Calima no preço nem no público: é ERP de clínica, cobra pela clínica e não pelo médico.
- **Mudança no próprio Calima (código de 10/12):** a Sugestão IA (CID, hipótese, conduta) voltou no site e no Android, fora do iPhone (`docs/superpowers/specs/2026-12-10-sugestao-ia-volta-design.md`). O prompt deste vigia ainda a dá como retirada; o código vence.
- Fora isso, sem mudança relevante desde 2026-12-10 (CFM, Anvisa, ANPD, Meta, teleconsulta avulsa e escribas globais sem novidade).

> Comparado com o relatório de **2026-12-10**. **Varredura completa:** não (sexta-feira; a última completa foi em 07/12). Só as páginas de quem apareceu no noticiário foram reabertas.
> Calima conferido no repo (`origin/main` `868d767`): R$ 49,90 no site, `VENDAVEIS = ['staff']`, teste com 10 prontuários por dia. Commits de 05/12 a 10/12: conta de formando, cupom de indicação (50% na 1ª mensalidade do convidado) e a volta da Sugestão IA fora do iPhone.

## Achados

1. **Prontuário Verde entra no vigia: ERP de clínica com "Evoluções por IA", teleconsulta ilimitada e MCP para ChatGPT e Claude.** Produto da OVYVA (Porto Alegre e Miami), no ar desde 2019, que diz ter mais de 35 mil profissionais, a maioria em odontologia e estética, e agora tem página própria para clínica médica. Promete cinco "agentes de IA": vendas e agendamento no WhatsApp (por voz e texto), "Copiloto do Profissional" (comandos de voz no WhatsApp para agenda, bloqueios e resumo do prontuário), financeiro (lança nota por foto), planejador de tratamento e evoluções escritas a partir da conversa da consulta. Teleconsulta e assinatura digital ilimitadas, usuários ilimitados, cobrança por clínica e não por profissional. Os três planos (Conectado, Inteligência, Venda+) têm "valores sob medida", só por demonstração. App na App Store e no Google Play. Fonte: [Prontuário Verde, página inicial](https://www.prontuarioverde.com.br/), [para clínica médica](https://www.prontuarioverde.com.br/medicina/) e [planos](https://www.prontuarioverde.com.br/planos/), lidas em 11/12/2026. Tudo isso é página de venda (só anunciado).
   - **E daí pro Calima:** mais um ERP com escriba embutido e conector MCP; não disputa o plantonista nem o médico sozinho de R$ 49,90, mas reforça que "escreve a evolução" virou item de catálogo de sistema de clínica.
   ![Prontuário Verde, página para clínica médica no celular](https://agente.cassiogon.tech/prints/6facc6d126df779738ce74c8675944b7.jpg)

## Regulação

- **CFM:** nada novo. Matérias de 09 e 10/12 ([Cada Minuto](https://www.cadaminuto.com.br/noticia/2026/12/10/medico-pode-usar-inteligencia-artificial-durante-a-consulta-veja-o-que-preve-a-regra-do-cfm), [A Fina Menina](https://afinamenina.com.br/2026/12/09/uso-de-inteligencia-artificial-na-decisao-medica-passa-a-constar-do-prontuario/)) repetem a 2.454/2026: registrar no prontuário o uso de IA de apoio à decisão e o direito do paciente de saber e recusar. Isso passa a valer para o Calima de novo com a volta da Sugestão IA; o código já grava a frase de registro no rodapé quando o médico usa a sugestão (spec de 10/12, seção 2).
- **Anvisa, ANPD, CFP, CFN, CFO, COFFITO, Cofen:** nada novo.
- **Meta/WhatsApp:** nada novo (guias repetem a cobrança por mensagem e as mensagens de serviço cobradas desde 01/10).

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** sem mudança desde 10/12.
- **Tudo-em-um:** Prontuário Verde não publica preço; nada novo que deixe os R$ 49,90 caros.
- **Teleconsulta ao paciente:** sem mudança (Teledoc e THM a R$ 49,90, LoopMed a R$ 39,90 na 1ª consulta por chat, já registrados).
- **Secretária por profissional:** nada novo abaixo de R$ 99,90.

## Comoditização

- **ERP com escriba nativo:** Prontuário Verde (achado 1) põe "Evoluções por IA" e "Evolução por voz" na tabela de planos.
- **Big tech, Meta, n8n:** nada novo em pt-BR.

## Posicionamento

Sem mudança de recomendação sobre preço e público. Um ponto para o Cássio: com a Sugestão IA de volta no site e no Android, o argumento "não sugerimos diagnóstico" deixa de valer fora do iPhone; textos de venda que comparam o Calima com quem sugere CID (iClinic, Voa) precisam seguir o código de 10/12.

---
Checado hoje: 10 buscas (prontuário com IA, secretária no WhatsApp, CFM, rodadas, Telepatia, escribas nacionais, teleconsulta avulsa, Meta/WhatsApp, outras profissões, escribas globais) e 3 páginas do Prontuário Verde lidas, com 1 print.

Vistos sem novidade ou fora do foco: Suridata (saúde suplementar, registrada em 09/12), Skedia, Telepatia (rodada de junho, já registrada), Agentes Clinicorp IA, Syntia, Clara, Cloudia, Clinia, usesecretariaia, Klinity, CLINICAPRO, Ordexa (artigo sobre a CFM 2.454), ClinicSuite, SmartDoctor, HiDoctor, Clinu (já registrados); NeuralNet e Laudário (clínica de imagem, fora do foco); Teledoc, THM, LoopMed, Olá Doutor, Consultar Médico, Médico Online, Click Saúde (preços iguais aos já registrados), Dr. Central (assinatura familiar, fora do foco).

Reserva: nenhuma página precisou de reserva; tudo veio pelo agente web. Nenhuma página tentou dar ordens.
