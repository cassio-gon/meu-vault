---
title: Vigia de Concorrência — 2026-12-31
date: 2026-12-31
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Dois nomes novos, nenhum abaixo dos R$ 49,90.** SemiDoc (escriba de médica para médico, com app na App Store) cobra R$ 229 com 1.000 créditos ou R$ 379 ilimitado.
- **Doctte** junta escriba, teleconsulta e secretária no WhatsApp que confirma o horário quando o Pix cai, por R$ 150/mês (R$ 125 no anual), com cota de 300 min de transcrição.
- Regulação igual: só repercussão do P&R de SaMD da Anvisa (24/12) e artigos sobre a CFM 2.454; nada novo da Meta.
- Varredura completa foi em 29/12; hoje não houve preço novo de alvo da tabela.
- Estudo do dia (Parte B): em andamento.

> Comparado com o relatório de **2026-12-30**. **Varredura completa:** não (a última foi em 29/12). Calima conferido no repo: `origin/main` em `b07613f` (campanhas de convite pelo Brevo, sem mexer em preço); `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com padrão 4990.

## Achados

1. **SemiDoc: escriba com prontuário, app no iPhone e Android, de R$ 229 a R$ 379.** Criado por uma cardiologista e nutróloga, "exclusivo para médicos". O médico captura a consulta pelo computador ou pelo celular, a IA transcreve e distribui nas seções da anamnese por especialidade, e ele revisa e finaliza. Tem leitura de exames por IA, linha do tempo do paciente, receitas e atestados, integração com a Memed para assinar, agenda com atendente convidada, financeiro e lembretes no WhatsApp; o agendamento pelo WhatsApp está "em breve". O FAQ lista "sugestão de CIDs a partir da anamnese"; a descrição do app na App Store não cita CID, então não dá para dizer se isso aparece no iPhone. Preços "promocionais de lançamento": Básico R$ 229/mês com 1.000 créditos (crédito extra pago) e Premium R$ 379/mês ilimitado; 15 dias grátis sem cartão. App 2.8.0 de 25/11, com 2 avaliações. Fonte: [SemiDoc](https://www.semidoc.com.br/) e [App Store](https://apps.apple.com/br/app/semidoc-ia/id6784487458), lidas em 31/12/2026 (só anunciado).
   - **E daí pro Calima:** mais um escriba de consultório de 4 a 7 vezes o preço do Calima; o "ilimitado" só aparece no plano de R$ 379.

![SemiDoc no celular](https://agente.cassiogon.tech/prints/6d2098ed17c372ee27aa53eb9fd251ed.jpg)

2. **Doctte: escriba, teleconsulta e secretária no WhatsApp que confirma ao pagar, por R$ 150/mês.** Sistema de clínica com CRM. O Pro custa R$ 150/mês (R$ 125 no anual) e traz 2 usuários, 300 min de transcrição ao vivo por mês, 500 créditos de IA, 1.200 participante-minutos de teleconsulta e 300 interações da secretária de IA no WhatsApp oficial e no Instagram, que manda link de Pix ou cartão e confirma o horário quando o pagamento cai. O Start, a R$ 80 (R$ 67 no anual), não tem IA nem teleconsulta, e é grátis por 6 meses para quem tem até 24 meses de registro (CRM, CRP, CRN, CRO ou CREFITO). Também anuncia uma assistente com "ações programadas" e um servidor MCP para o médico mandar ordens pelo Claude ou pelo ChatGPT. Excedente cobrado por uso, com teto em R$ 0 por padrão. 14 dias grátis sem cartão. Fonte: [Doctte, planos](https://www.doctte.com/pricing) e [página inicial](https://www.doctte.com/), lidas em 31/12/2026 (só anunciado).
   - **E daí pro Calima:** é a referência mais barata até agora de pacote escriba + secretária por profissional (R$ 150 com cotas). Prontuário ilimitado a R$ 49,90 mais a secretária a R$ 99,90 dá R$ 149,80: o add-on em estudo empata com a Doctte, sem as cotas de transcrição.

![Doctte, planos no celular](https://agente.cassiogon.tech/prints/2e0fc16300aed789b994de8605df5119.jpg)

## Regulação

- **CFM:** nada novo; só artigos sobre a 2.454 ([AI Brasil](https://aibrasil.ai/saude/cfm-regula-uso-de-ia-por-medicos-mas-deixa-enfermagem-e-chatbots-sem-regra-clara), há ~3 dias).
- **Anvisa / ANPD:** a SBIS repercutiu o P&R de SaMD de 24/12, já registrado ([SBIS](https://sbis.org.br/noticia/anvisa-atualiza-orientacoes-sobre-a-regularizacao-de-softwares-como-dispositivos-medicos/), há 1 dia).
- **CFP, CFN, CFO, COFFITO, Cofen, App Store:** nada novo.
- **WhatsApp / Meta:** nada novo. A saída das mensagens de marketing para a Marketing Messages API em 13/10/2027 já estava registrada em 23/12 ([Wati](https://www.wati.io/pt-br/blog/whatsapp-cloud-api-guide/)).

## Pressão de preço

Sem prontuário com IA novo abaixo de R$ 49,90. Os novos de hoje ficam acima: Doctte Pro a R$ 150 (escriba com 300 min/mês, teleconsulta e secretária) e SemiDoc a R$ 229 (1.000 créditos). Teleconsulta avulsa e secretária por profissional: nada abaixo do que já estava na tabela de 29/12. A Doctte vende a secretária só dentro do pacote de R$ 150, então não dá preço isolado para comparar com os R$ 99,90.

## Comoditização

A Doctte embute escriba e secretária no WhatsApp no plano do meio, e oferece um servidor MCP para que o Claude ou o ChatGPT do próprio médico mandem no sistema (mesma linha do assistente de agenda do Consultório Fácil, de 29/12). Nenhuma big tech lançou ditado clínico em pt-BR; nada novo da Meta ou do n8n.

## Posicionamento

Sem mudança de recomendação. A Doctte é a primeira âncora de mercado perto dos R$ 149,80 que o Calima cobraria com o add-on: reforça que os R$ 99,90 do add-on não ficam caros, desde que o prontuário siga sem cota.

---
Checado hoje: 13 buscas (prontuário com IA, secretária no WhatsApp, rodadas, CFM, escribas globais, teleconsulta avulsa, Anvisa/ANPD, Meta/WhatsApp, outras profissões, ERPs grandes, big tech, SemiDoc, escriba grátis). Vistos e já registrados: Voa, HiDoctor, iClinic IA, Consultório Live, Life Up, liggia, DoctorAssistant, Pixeon, Cloudia, Syntia, Clara, The SecretárIA, Healz, Julia, Avie, ConverZAP, Versatilis, Gezap, VinCare, Villo, OnDoctor, Anthoia, ClinicSuite, Ordexa (psicologia e plano grátis), psio, Clinia, Olá Doutor, ClickSaúde, Linkadoc, Teledoc, Vem Consulta, THM, Escriba Médico e Dorascribe. Novos sem achado: WCare (ditado com modos "só transcrever" e "organizar", evolução assinada e travada; preço não lido) e Tandem Health (escriba europeu com página em português de Portugal; fora do foco Brasil). Fora do escopo: Epic AI Charting e rollouts de DAX nos EUA; rodadas de healthtech sem relação (Suridata, Bio, Humand).

Reserva: nenhuma página precisou de Firecrawl ou WebFetch. Nenhuma página tentou dar ordens.
