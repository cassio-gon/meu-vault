---
title: Vigia de Concorrência — 2026-12-24
date: 2026-12-24
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **liggia, nova no vigia:** prontuário com IA para médico especialista, com plano grátis (10 pacientes/mês, sem transcrição). O escriba começa no Completo, a R$ 289/mês. Traz pré-anamnese e envio de exames pelo paciente sem login, lidos pela IA.
- **Healz "time da Carol", novo no vigia:** secretária de IA no WhatsApp vendida só para um profissional por vez (a versão para clínicas ainda não existe), com uma secretária humana de reserva no plano Plus. Preço só na conversa. É o formato do add-on do Calima.
- **ANPD:** a agenda regulatória 2027-2028 (22/12) inclui regras para dado de saúde e para pseudonimização. Sem efeito imediato.
- Fora isso, nada mudou desde 2026-12-23: CFM, Anvisa, Marco Legal da IA (em fevereiro), teleconsulta avulsa e escribas sem novidade.

> Comparado com o relatório de **2026-12-23**. **Varredura completa:** não (quinta-feira; a última foi em 21/12). Reabri só as páginas de quem saiu no noticiário.
> Calima conferido no repo (`origin/main` `70d2781`, sem commit novo desde 22/12): `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com padrão 4990, teste com 10 por dia.

## Achados

1. **liggia: prontuário com IA grátis até 10 pacientes por mês; o escriba custa R$ 289.** Prontuário para médico especialista (com módulos de ginecologia e obstetrícia, ligado ao Nattal). Planos: Gratuito (10 pacientes e 10 exames por mês), Iniciante R$ 139, Completo R$ 289 e Clínica R$ 99 de base + R$ 190 por médico. A transcrição da consulta só entra no Completo: grava até 2 h, guarda os trechos no navegador quando a rede cai, descarta o áudio e organiza no modelo do médico (SOAP, primeira consulta, retorno). A IA extrai alergias, medicações e sinais vitais para a ficha e escreve uma "capa" com queixa e conduta de cada registro. O registro só pode ser editado por 6 h; depois, só com adendo. A teleconsulta é pelo Google Meet. Sem cartão. Termos e empresa não aparecem no site. Fonte: [liggia](https://liggia.com.br/), lida em 24/12/2026 (só anunciado; as telas do site são montagens).
   - **E daí pro Calima:** o "grátis" da liggia não inclui o escriba, então não pressiona os R$ 49,90. O Calima entrega por R$ 49,90 o que lá custa R$ 289, mais a teleconsulta própria. Vale olhar duas ideias: a gravação que continua com a rede caindo e o envio de exames pelo paciente sem login (perto da S-029).

![liggia no celular](https://agente.cassiogon.tech/prints/545aa2d250a43aac537a9b21e6425469.jpg)

2. **Healz: secretária de IA no WhatsApp para um médico só, com uma pessoa de reserva.** A Healz, incubada no InovaHC (Hospital das Clínicas de SP), vende o "time da Carol": seis agentes de IA que atendem, fazem a triagem (o que é clínico vai direto ao médico), agendam, confirmam, lembram e fazem o pós-consulta. Funciona com a agenda própria, o Google Agenda ou o Feegow. No Starter, quem assume quando o paciente precisa de uma pessoa é a equipe do consultório. No Plus, é uma secretária da Healz. Promete estar no ar em 7 dias, com 7 dias de garantia. A página diz que a versão atual é "exclusiva para atendimento de um único profissional", e a de clínicas está em desenvolvimento. Preço só na conversa. Fonte: [Healz, time da Carol](https://healz.com.br/produtos/carol-secretaria-ia-para-medicos/), lida em 24/12/2026 (só anunciado).
   - **E daí pro Calima:** confirma que existe demanda por secretária vendida por médico, como o add-on. O diferencial do Plus (uma pessoa de reserva) é algo que o Calima não oferece. Sem preço público, não muda a âncora de R$ 59,90 a R$ 69,90.

![Healz, time da Carol, no celular](https://agente.cassiogon.tech/prints/8e11cf7b24ad93b0dfe1962ea579f85e.jpg)

3. **ANPD publica a agenda regulatória 2027-2028, com dado de saúde e pseudonimização.** São 21 ações. Entre as 10 de LGPD estão o tratamento de dados na área da saúde, a anonimização e a pseudonimização, e o uso de dados pessoais em IA generativa (legítimo interesse, dados sensíveis, transparência). Não há texto de norma nem prazo por item. Fonte: [JOTA, 22/12/2026](https://www.jota.info/executivo/anpd-divulga-nova-agenda-regulatoria-com-foco-no-eca-digital-e-em-ia).
   - **E daí pro Calima:** a troca do nome por [PACIENTE] antes da IA é pseudonimização. Quando a ANPD abrir a consulta pública, vale conferir se o desenho do Calima atende e usar isso no site.

## Regulação

- **ANPD:** agenda 2027-2028 (achado 3).
- **Marco Legal da IA (PL 2.338):** segue adiado para fevereiro de 2027 ([Câmara, 22/12](https://www.camara.leg.br/radio/1332068-DEPUTADOS-ADIAM-REGULAMENTACAO-DA-INTELIGENCIA-ARTIFICIAL-PARA-FEVEREIRO)). Já registrado em 22/12.
- **CFM, Anvisa, CFP, CFN, CFO, COFFITO, Cofen, App Store e Meta:** nada novo. Os textos da semana sobre a CFM 2.454 só repetem o que já está registrado.

## Pressão de preço

- **Escriba ou prontuário com IA abaixo de R$ 49,90:** a liggia tem plano grátis, mas sem transcrição. O escriba dela custa R$ 289. Nada novo abaixo dos R$ 49,90.
- **Tudo-em-um:** nada novo.
- **Teleconsulta avulsa abaixo de R$ 49,90:** igual a 23/12 (Linkadoc R$ 39,90 e Samaris R$ 29,90 por 15 min, já registrados).
- **Secretária por profissional abaixo de R$ 99,90:** Healz vende por profissional, mas sem preço público.

## Comoditização

Nada novo. Nenhuma big tech lançou ditado clínico em pt-BR, e nem a Meta nem o n8n passaram a dar de graça o que a secretária faz.

## Posicionamento

Sem mudança de recomendação.

---
Checado hoje: 8 buscas (prontuário com IA, secretária no WhatsApp, CFM, escribas globais, teleconsulta avulsa, outras profissões, ANPD/Anvisa, Marco Legal da IA) e 5 páginas (liggia, Healz, Atendente.AI, JOTA, mais 2 prints). Vistos e já registrados: Voa, iClinic, Prontus.ai, MedGemma 2, HiDoctor, DoctorAssistant.ai, Darwin Saúde, Clinia, Secretária IA, Cloudia, Secretar.AI, MEDX, Avie, GestãoDS, Linkadoc, Samaris, Doutor Chamada, CLINICAPRO, SmartDoctor e Telepatia. Novo, sem achado: Atendente.AI (agente de IA genérico para vários ramos, com página para clínicas).

Reserva: nenhuma página precisou dela. Nenhuma página tentou dar ordens.
