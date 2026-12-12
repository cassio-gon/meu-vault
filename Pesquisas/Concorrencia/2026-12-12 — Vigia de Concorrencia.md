---
title: Vigia de Concorrência — 2026-12-12
date: 2026-12-12
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **ByDoctor publica preço com cota de IA:** R$ 147/mês por clínica (até 2 profissionais) com só 12 transcrições de consulta e 12 teleconsultas por mês; transcrição extra a R$ 1,70–2,40 cada. 30 dias grátis sem cartão.
- **ProDoctor (novo no vigia):** sistema de clínica a partir de R$ 135/mês; a "Transcrição com IA" e a telemedicina são serviços opcionais, contratados à parte, sem preço público.
- Nenhum dos dois pressiona os R$ 49,90 com prontuários ilimitados; os dois reforçam que escriba virou item de catálogo de ERP.
- Fora isso, sem mudança relevante desde 2026-12-11 (CFM, Anvisa, ANPD, Meta, teleconsulta avulsa e escribas globais sem novidade).
- Estudo do dia (Parte B): em andamento.

> Comparado com o relatório de **2026-12-11**. **Varredura completa:** não (sábado; a última completa foi em 07/12, há 5 dias). Só as páginas de quem apareceu no noticiário foram reabertas.
> Calima conferido no repo (`origin/main` `868d767`, sem commit novo desde 10/12): R$ 49,90 no site, `VENDAVEIS = ['staff']`, teste com 10 prontuários por dia.

## Achados

1. **ByDoctor põe cota de transcrição com IA no plano: 12 por mês no Consultório de R$ 147.** Sistema de clínica cobrado por clínica, não por profissional: Consultório R$ 147/mês (até 2 profissionais), Clínica R$ 347 (3 a 6) e Clínica+ R$ 747 (7 ou mais), com 2 meses grátis no anual. Cada plano traz cota mensal da clínica inteira: no Consultório, 12 teleconsultas por vídeo, 12 transcrições de consulta com IA, 3 "relatórios de saúde", 50 "resumos do dia para o paciente" e 500 mensagens de WhatsApp pela API oficial. Passou da cota, compra pacote: +25 transcrições por R$ 59,90, +50 por R$ 99,90, +100 por R$ 169,90; +10 teleconsultas por R$ 39,90. 30 dias grátis sem cartão; pagamento só no cartão. A própria página compara com iClinic a R$ 129 por profissional. Fonte: [ByDoctor, preços](https://bydoctor.com.br/precos) e [confirmação pelo WhatsApp](https://bydoctor.com.br/recursos/confirmacao-whatsapp), lidas em 12/12/2026. Em 14/08 o vigia citou o ByDoctor sem confirmar na página oficial; agora o preço está confirmado.
   - **E daí pro Calima:** um médico que atende 20 consultas por dia no ByDoctor precisaria de uns 400 transcrições/mês, o que passa de R$ 300/mês só em pacote; o "ilimitado por R$ 49,90" do Calima é argumento de venda direto contra ERP com cota.
   ![ByDoctor, página de preços no celular](https://agente.cassiogon.tech/prints/69dcf3f96c1337bbc6bd47707e4fa7eb.jpg)

2. **ProDoctor entra no vigia: ERP de clínica com transcrição por IA vendida à parte.** ProDoctor Cloud a partir de R$ 135/mês, +Clínica a partir de R$ 215 e +Corp a partir de R$ 390. A tabela lista "Transcrição com IA", "ProDoctor Telemedicina" e "Confirmação de Consultas" em todos os planos, mas com asterisco: "serviços opcionais, contratados à parte", sem preço na página. Traz também integração nativa ao SNCR da Anvisa na prescrição, "IA no Prontuário" e, no ecossistema, chatbot e "Telefonia/VoIP com IA" a partir do +Clínica. Venda por consultor. Fonte: [ProDoctor, planos e preços](https://prodoctor.net/precos/), lida em 12/12/2026 (página de venda; só anunciado).
   - **E daí pro Calima:** mais um ERP com escriba no catálogo, mas cobrado à parte e sem preço público; não disputa o plantonista. O SNCR nativo reforça um item que já está nas pendências (C1 digital).

## Regulação

- **CFM:** nada novo. Matérias de 09 e 10/12 (já registradas) e uma do próprio CFM ([portal do CFM](https://portal.cfm.org.br/noticias/etica-tecnica-e-acolhimento-sao-a-base-para-conquistar-pacientes-no-consultorio-orienta-especialista-em-evento-do-cfm)) só repetem a 2.454/2026 entre as normas que o médico deve conhecer.
- **Anvisa, ANPD, CFP, CFN, CFO, COFFITO, Cofen:** nada novo.
- **Meta/WhatsApp:** nada novo (guias repetem a cobrança por mensagem desde outubro).

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** nada novo. ByDoctor (R$ 147 por clínica, 12 transcrições) e ProDoctor (transcrição à parte) ficam acima.
- **Tudo-em-um:** o ByDoctor com 2 profissionais sai a R$ 73,50 por profissional, com cota pequena de IA e teleconsulta; não deixa os R$ 49,90 caros.
- **Teleconsulta ao paciente:** sem mudança (Teledoc e THM a R$ 49,90, LoopMed a R$ 39,90 na 1ª consulta por chat, já registrados).
- **Secretária por profissional:** nada novo abaixo de R$ 99,90.

## Comoditização

- **ERP com escriba nativo:** ByDoctor (incluso, com cota) e ProDoctor (opcional, à parte). A Telepatia segue entrando em clínica por canal ([Itamed, 10/12](https://itamed.com.br/2026/12/10/ia-apoiar-atendimentos-medicos-centro-clinico/)), já registrada.
- **Big tech, Meta, n8n:** nada novo em pt-BR (MedGemma 2 já registrado em 04/12).

## Posicionamento

Sem mudança de recomendação. A cota do ByDoctor dá uma frase pronta para o site: "prontuários ilimitados" pesa mais contra ERP que cobra por transcrição.

---
Checado hoje: 8 buscas (prontuário com IA, secretária no WhatsApp, CFM, rodadas, teleconsulta avulsa, outras profissões, Meta/WhatsApp, escribas globais) e 3 páginas oficiais lidas (ByDoctor preços e WhatsApp, ProDoctor preços), com 1 print.

Vistos sem novidade ou fora do foco: Clinia (Cora), Plaaia, chiko.ai, usesecretariaia, Cloudia (secretárias para clínica, sem preço novo); Recinto e Iatra (já registrados); Klinity, HiDoctor, Doctoralia Pro, iClinic (páginas sem mudança no trecho lido); MV Luiza Health (hospital, fora do foco); Medicina em Foco (já registrado); Suridata (fora do foco); Teledoc, THM, LoopMed, Olá Doutor, Consultar Médico, Médico Online, Click Saúde (preços iguais).

Reserva: nenhuma página precisou de reserva; tudo veio pelo agente web. Nenhuma página tentou dar ordens.
