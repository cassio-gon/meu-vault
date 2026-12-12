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
- **ProDoctor (novo no vigia):** sistema de clínica a partir de R$ 135/mês; a "Transcrição com IA" é a **Voa** dentro do prontuário, paga à parte direto à Voa: R$ 199/mês para cliente ProDoctor, R$ 289/mês para quem não é. Telemedicina a R$ 3,15 por teleconsulta.
- Nenhum dos dois pressiona os R$ 49,90 com prontuários ilimitados; os dois reforçam que escriba virou item de catálogo de ERP.
- Fora isso, sem mudança relevante desde 2026-12-11 (CFM, Anvisa, ANPD, Meta, teleconsulta avulsa e escribas globais sem novidade).
- **Estudo do dia: ProDoctor** (cobertura parcial; ajuda e termos atrás de login). Sem sugestão de nota 8 ou mais; a nova é a S-024 (nota 4, trava do app por biometria do aparelho) e a S-011 (anexo de foto/PDF só para o médico) subiu de 5 para 6.

> Comparado com o relatório de **2026-12-11**. **Varredura completa:** não (sábado; a última completa foi em 07/12, há 5 dias). Só as páginas de quem apareceu no noticiário foram reabertas.
> Calima conferido no repo (`origin/main` `868d767`, sem commit novo desde 10/12): R$ 49,90 no site, `VENDAVEIS = ['staff']`, teste com 10 prontuários por dia.

## Achados

1. **ByDoctor põe cota de transcrição com IA no plano: 12 por mês no Consultório de R$ 147.** Sistema de clínica cobrado por clínica, não por profissional: Consultório R$ 147/mês (até 2 profissionais), Clínica R$ 347 (3 a 6) e Clínica+ R$ 747 (7 ou mais), com 2 meses grátis no anual. Cada plano traz cota mensal da clínica inteira: no Consultório, 12 teleconsultas por vídeo, 12 transcrições de consulta com IA, 3 "relatórios de saúde", 50 "resumos do dia para o paciente" e 500 mensagens de WhatsApp pela API oficial. Passou da cota, compra pacote: +25 transcrições por R$ 59,90, +50 por R$ 99,90, +100 por R$ 169,90; +10 teleconsultas por R$ 39,90. 30 dias grátis sem cartão; pagamento só no cartão. A própria página compara com iClinic a R$ 129 por profissional. Fonte: [ByDoctor, preços](https://bydoctor.com.br/precos) e [confirmação pelo WhatsApp](https://bydoctor.com.br/recursos/confirmacao-whatsapp), lidas em 12/12/2026. Em 14/08 o vigia citou o ByDoctor sem confirmar na página oficial; agora o preço está confirmado.
   - **E daí pro Calima:** um médico que atende 20 consultas por dia no ByDoctor precisaria de umas 400 transcrições/mês, o que passa de R$ 300/mês só em pacote; o "ilimitado por R$ 49,90" do Calima é argumento de venda direto contra ERP com cota.
   ![ByDoctor, página de preços no celular](https://agente.cassiogon.tech/prints/69dcf3f96c1337bbc6bd47707e4fa7eb.jpg)

2. **ProDoctor entra no vigia: a "Transcrição com IA" dele é a Voa, por R$ 199/mês à parte.** ProDoctor Cloud a partir de R$ 135/mês, +Clínica a partir de R$ 215 e +Corp a partir de R$ 390, venda por consultor. A tabela marca "Transcrição com IA" e "Telemedicina" como "serviços opcionais, contratados à parte". A página da parceria diz que a transcrição é a Voa Health dentro do prontuário (escuta o atendimento, gera anamnese e evolução, áudio descartado), contratada e paga direto à Voa: R$ 199/mês para cliente ProDoctor, de R$ 289/mês, primeiro mês grátis, sem limite de documentos, com o "Charcot" de apoio ao raciocínio clínico. A telemedicina própria custa R$ 3,15 por teleconsulta. Prescrição com SNCR da Anvisa desde outubro. Fonte: [planos e preços](https://prodoctor.net/precos/), [Voa no ProDoctor](https://prodoctor.net/voa-no-prodoctor) e [telemedicina](https://prodoctor.net/telemedicina), lidas em 12/12/2026 (páginas de venda).
   - **E daí pro Calima:** a Voa virou escriba "de canal" num ERP com 65 mil profissionais, e o preço cheio dela (R$ 289/mês) fica quase 6 vezes acima dos R$ 49,90; para o médico sozinho, o Calima segue bem mais barato que ERP + escriba.
   ![ProDoctor com Voa, página da parceria no celular](https://agente.cassiogon.tech/prints/caa86b1371a474fe6d876903ca293ffc.jpg)

## Regulação

- **CFM:** nada novo. Matérias de 09 e 10/12 (já registradas) e uma do próprio CFM ([portal do CFM](https://portal.cfm.org.br/noticias/etica-tecnica-e-acolhimento-sao-a-base-para-conquistar-pacientes-no-consultorio-orienta-especialista-em-evento-do-cfm)) só repetem a 2.454/2026 entre as normas que o médico deve conhecer.
- **Anvisa, ANPD, CFP, CFN, CFO, COFFITO, Cofen:** nada novo.
- **Meta/WhatsApp:** nada novo (guias repetem a cobrança por mensagem desde outubro).

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** nada novo. ByDoctor (R$ 147 por clínica, 12 transcrições) e ProDoctor + Voa (R$ 135 + R$ 199) ficam muito acima. Preço cheio da Voa lido hoje: R$ 289/mês.
- **Tudo-em-um:** o ByDoctor com 2 profissionais sai a R$ 73,50 por profissional, com cota pequena de IA e teleconsulta; não deixa os R$ 49,90 caros.
- **Teleconsulta ao paciente:** sem mudança (Teledoc e THM a R$ 49,90, LoopMed a R$ 39,90 na 1ª consulta por chat, já registrados).
- **Secretária por profissional:** nada novo abaixo de R$ 99,90.

## Comoditização

- **ERP com escriba por parceria de canal:** ProDoctor embute a Voa no prontuário com desconto ao cliente; ByDoctor inclui transcrição própria com cota. A Telepatia segue entrando em clínica por canal ([Itamed, 10/12](https://itamed.com.br/2026/12/10/ia-apoiar-atendimentos-medicos-centro-clinico/)), já registrada.
- **Big tech, Meta, n8n:** nada novo em pt-BR (MedGemma 2 já registrado em 04/12).

## Posicionamento

Sem mudança de recomendação. A cota do ByDoctor dá uma frase pronta para o site: "prontuários ilimitados" pesa mais contra ERP que cobra por transcrição.

---
Checado hoje: 8 buscas (prontuário com IA, secretária no WhatsApp, CFM, rodadas, teleconsulta avulsa, outras profissões, Meta/WhatsApp, escribas globais) e 3 páginas oficiais lidas (ByDoctor preços e WhatsApp, ProDoctor preços), com 1 print.

Vistos sem novidade ou fora do foco: Clinia (Cora), Plaaia, chiko.ai, usesecretariaia, Cloudia (secretárias para clínica, sem preço novo); Recinto e Iatra (já registrados); Klinity, HiDoctor, Doctoralia Pro, iClinic (páginas sem mudança no trecho lido); MV Luiza Health (hospital, fora do foco); Medicina em Foco (já registrado); Suridata (fora do foco); Teledoc, THM, LoopMed, Olá Doutor, Consultar Médico, Médico Online, Click Saúde (preços iguais).

Reserva: nenhuma página precisou de reserva; tudo veio pelo agente web. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **ProDoctor** ([prodoctor.net](https://prodoctor.net/)), cobertura **parcial** (preços, Voa no ProDoctor, transcrição, telemedicina, prontuário, prescrição, agendamento online, Cloud para aplicativos, FAQ, privacidade e App Store com avaliações e notas de versão; a central de ajuda pede login, os termos de uso não estão públicos e o Google Play não foi achado). Ficha em `Pesquisas/Concorrencia/fichas/prodoctor.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-011 (nota mudou: 5 → 6) | Anexar foto ou PDF de exame ao atendimento só para o médico, cifrado com a DEK, sem IA e sem ir ao portal | função | [MedWiser, Google Play](https://play.google.com/store/apps/details?id=com.zennex.medwiser&hl=pt_BR) (vista em tela); [ProDoctor Cloud, App Store](https://apps.apple.com/br/app/prodoctor-cloud/id1324995902) (documentada na descrição da loja: digitalizar documento e inserir foto pela câmera no prontuário) | tem em parte: só "Exame" enviado ao portal do paciente com conta vinculada (`public/js/documentos-paciente-ui.js`) | 6 (2+2+2) | Médio; não depende da Apple |
| S-024 (nova) | Trava do app ao abrir, pela biometria do aparelho (WebAuthn local), com a senha como alternativa; só trava a tela, a DEK não sai do lugar | função | [ProDoctor Cloud, App Store](https://apps.apple.com/br/app/prodoctor-cloud/id1324995902) (documentada na descrição da loja: acesso por Touch ID ou Face ID) | não tem: a DEK fica lembrada (`public/js/device-key.js`) e o app abre direto; senha só quando falta a DEK (`public/js/auth-ui.js`) | 4 (1+1+2) | Médio; passe de risco (auth); no iOS, falta ver se o WebView aceita WebAuthn, senão versão nova à Apple |

Evidência nova sem mudar a nota (só anunciada, não conta): S-004 (Voa escuta a consulta dentro do ProDoctor), S-017 (chat com anexos na teleconsulta) e S-023 (lista de espera no +Corp).

Ficaram só na ficha: C1 digital pelo SNCR e receita comum barrada para remédio controlado (já estão nas pendências, Lote 2); posologia sugerida pela base de bulas (mesma dúvida de apoio à decisão da S-006); "Charcot" de apoio ao raciocínio (o Calima já tem a Sugestão IA fora do iPhone desde 10/12); Siri, Handoff e AirPlay (recursos de app nativo Apple, pouco valor); faturamento, estoque e internação (cara de ERP, fora do `PRODUCT.md`).

**Design:** o produto é desktop primeiro: a tela de divulgação mostra a janela do Cloud +Corp com faturamento, estoque e contas na mesma barra do prontuário, e o texto da Voa em seções ao lado de um painel do paciente (imagem de divulgação, não tela real). O app iOS tem nota 3,9 com queixas de instabilidade ao imprimir receita no iPad, certificado VIDaaS que não entrava no Mac e falta de controle especial; a própria empresa fala em "limitações naturais do ambiente mobile". O fluxo do ditado não deu para ver.

**Vale criar conta?** Não: o Cloud só abre por demonstração com consultor e contrato; a transcrição é a Voa, que já tem material público próprio; e os termos de uso não estão públicos para conferir regras sobre robôs e uso por concorrente.
