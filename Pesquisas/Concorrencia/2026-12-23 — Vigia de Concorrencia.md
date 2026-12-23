---
title: Vigia de Concorrência — 2026-12-23
date: 2026-12-23
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Doctor System, novo no vigia (lançado em 18/12):** consultório a R$ 69,90/mês com WhatsApp, agenda, prontuário, teleconsulta (5 por mês) e IA que grava a consulta e faz o rascunho da evolução. É um ERP pequeno que já traz escriba e secretária de IA, mas pede ao médico que não ponha dado do paciente na IA.
- **topSecretária, nova no vigia:** secretária de IA no WhatsApp com prontuário básico, a R$ 97,34/mês por clínica, sem cartão. Confirma a faixa já recomendada para o add-on.
- **Meta:** a Cloud API para de enviar mensagens de marketing em 13/10/2027 (contas novas: 13/04/2027). Não afeta a secretária do Calima, que não manda marketing.
- Fora isso, nada mudou desde 2026-12-22: CFM, Anvisa, ANPD, PL 931/2026, teleconsulta avulsa e escribas sem novidade.
- **Estudo do dia: Doctor System** (parcial: site, tutorial, termos e 3 telas reais). A S-015 (alerta de alergia fixo no topo da ficha) sobe para nota 8. Uma sugestão nova: S-034, retirar atendimento com motivo em vez de apagar, nota 5. Não vale criar conta.

> Comparado com o relatório de **2026-12-22**. **Varredura completa:** não (quarta-feira; a última foi em 21/12). Reabri só as páginas de quem saiu no noticiário.
> Calima conferido no repo (`origin/main` `70d2781`, sem commit novo desde 22/12): `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com padrão 4990.

## Achados

1. **Doctor System: prontuário, WhatsApp e teleconsulta por R$ 69,90, com rascunho da evolução por IA.** A ON DIGITAL, de Belo Horizonte, lançou em 18/12 um sistema para consultório particular (medicina, odontologia, estética, nutrição, fisioterapia). O plano Essencial custa R$ 69,90/mês por profissional e traz agenda, WhatsApp do consultório ligado à ficha, prontuário em linha do tempo, CRM, financeiro, guias TISS, 5 teleconsultas por mês (R$ 4,90 cada a mais) e 1.000 créditos de IA. O Pro (R$ 109,90) e o Premium (R$ 149,90) só aumentam os créditos. A IA faz o rascunho da evolução a partir de notas ou da consulta gravada, que só é salvo depois da revisão. A página avisa que o texto vai a um parceiro que pode estar fora do Brasil e pede: "não inclua dados que identifiquem o paciente". O teste é de 30 dias, sem cartão e sem fidelidade. Fontes: [preços](https://doctoriasystem.com.br/precos), [prontuário](https://doctoriasystem.com.br/prontuario-eletronico) e [nota de lançamento](https://gazetadasemana.com.br/noticia/314445/doctor-system-empresa-de-belo-horizonte-lanca-sistema-para-consultorio-que-integra-whatsapp-agenda-e-prontuario), lidos em 23/12/2026.
   - **E daí pro Calima:** o Calima continua R$ 20 mais barato e com prontuários ilimitados. Contra o Doctor System, o argumento é a LGPD: o Calima troca o nome do paciente por [PACIENTE] sozinho, e lá essa tarefa fica com o médico.

![Doctor System, preços no celular](https://agente.cassiogon.tech/prints/b11408eca0df35150206b3856bad99b1.jpg)

2. **topSecretária: secretária de IA no WhatsApp a R$ 97,34/mês por clínica.** A "Íris" atende no número da clínica pela API oficial da Meta, por texto ou áudio, 24 h. Ela agenda só nos horários livres, confirma 48 h antes e no dia, põe o horário cancelado numa fila de antecipação, remarca o dia inteiro quando o profissional falta e chama o paciente no retorno combinado. O Básico (R$ 97,34) traz ainda cadastro, prontuário e anamnese e 50 confirmações por mês. O Master custa R$ 149,90 e o Avançado R$ 290,90. Os planos são mensais, sem cartão no cadastro; clínica recém-aberta ganha 3 meses do Básico. A equipe vê todas as conversas, e a IA para quando alguém responde pelo painel. Fonte: [topSecretária](https://topgpt.com.br/topsecretaria), lida em 23/12/2026 (só anunciado).
   - **E daí pro Calima:** mais um preço logo abaixo dos R$ 99,90 do add-on, mas por clínica e com cota de confirmações. A faixa de R$ 59,90 a R$ 69,90 por médico, recomendada em 21/12, continua de pé.

![topSecretária no celular](https://agente.cassiogon.tech/prints/4feb00d072e40cef6ccbcbd3a1ec9edc.jpg)

3. **Sugestão S-015 (nota 8): alerta clínico fixo no topo da ficha do paciente.** O médico escreve ou dita uma nota curta ("alergia a dipirona", "anticoagulado"), guardada cifrada na ficha e mostrada no topo ao abrir a ficha e ao começar ou reavaliar o atendimento. Não há conferência automática com a receita nem IA. Hoje o Doctor System mostrou numa tela real a faixa "Atenção — Alergia a medicamento: Penicilina" acima da anamnese ([Doctor System, prontuário](https://doctoriasystem.com.br/prontuario-eletronico), 23/12/2026). Com ClinistIA, Consultório Fácil e Pulso, são 4 concorrentes com evidência. No Calima, a alergia é campo de cada atendimento e a reavaliação a carrega (`public/js/prontuario-secoes.js`), mas a ficha não guarda alerta. Nota 8 (2+3+3), esforço Pequeno a Médio, sem depender da Apple.
   - **E daí pro Calima:** é barata, protege o paciente e cabe no fluxo atual. É a melhor relação entre nota e esforço da lista.

![Doctor System, alerta de alergia na ficha](https://agente.cassiogon.tech/prints/3f9d7f254f3311981b953c0877a8f64e.jpg)

## Regulação

- **Meta/WhatsApp:** guia da Zenvia de 22/12, com base na documentação da Meta conferida em 24/11, registra que a Cloud API deixa de enviar marketing em 13/04/2027 para contas novas e em 13/10/2027 para todas. O marketing passa à Marketing Messages API, e as outras categorias continuam iguais. A cobrança em reais termina de migrar até 30/06/2027. Fonte: [Zenvia, 22/12/2026](https://zenvia.com/blog/disparo-de-mensagens-whatsapp/). A secretária do Calima só responde dentro da janela de atendimento, e os avisos ao paciente vão por e-mail: sem ação.
- **PL 931/2026 (IA na saúde):** segue na CAS do Senado, sem votação marcada ([Diag, 21/12](https://diag.app.br/blog/ia-na-saude-senado-analisa-o-pl-931-2026/)). Sem novidade desde 01/12.
- **Anvisa:** a Agenda Regulatória 2026-2027, atualizada em 18/12, traz 23 temas novos e nenhum sobre software ou IA como dispositivo médico ([Anvisa](https://www.gov.br/anvisa/pt-br/assuntos/noticias-anvisa/2026/anvisa-atualiza-agenda-regulatoria-e-inclui-23-novos-temas-para-2027)).
- **CFM, ANPD, CFP, CFN, CFO, COFFITO, Cofen e App Store:** nada novo. Os textos da semana sobre a CFM 2.454 só repetem o que já está registrado.

## Pressão de preço

- **Escriba ou prontuário com IA abaixo de R$ 49,90:** nada novo. O Doctor System (R$ 69,90, com IA por créditos) fica acima.
- **Tudo-em-um:** o Doctor System põe prontuário, WhatsApp, IA e teleconsulta a R$ 69,90. Isso deixa os R$ 49,90 do Calima baratos para quem só precisa do prontuário e da teleconsulta.
- **Teleconsulta avulsa abaixo de R$ 49,90:** igual a 22/12 (LoopMed R$ 39,90 por chat na primeira consulta, já registrado).
- **Secretária por profissional abaixo de R$ 99,90:** topSecretária a R$ 97,34 por clínica. Dentro do Doctor System, a Secretária IA entra em todos os planos e consome os créditos (o Pro, de R$ 109,90, é "para quem usa a Secretária IA no dia a dia").

## Comoditização

Mais um sistema de gestão pequeno já nasce com escriba: o Doctor System grava a consulta e faz o rascunho da evolução por créditos, sem cobrar à parte. Nenhuma big tech lançou ditado clínico em pt-BR, e nem a Meta nem o n8n passaram a dar de graça o que a secretária faz.

## Posicionamento

Sem mudança de recomendação. O achado 1 reforça um argumento que o site pode usar: o Calima protege o nome do paciente sozinho, e concorrentes como o Doctor System passam essa tarefa ao médico.

---
Checado hoje: 11 buscas (prontuário com IA, secretária no WhatsApp, rodadas, CFM, escribas globais, teleconsulta avulsa, Meta/WhatsApp, Anvisa/ANPD, outras profissões) e 9 páginas (Gazeta da Semana, Doctor System: início, preços e prontuário, topSecretária, Zenvia, Anvisa, Diag, mais 2 prints). Vistos e já registrados: SoulClinic, GestãoDS, Clinia, Rabi, MedGemma 2, e-SUS APS 6.0, Voa, Corpora, DocsPSI, Psipront, MindFlow, FlowPsi, HumanTrack, THM Saúde, Teledoc, Olá Doutor, Dr. Central, LoopMed e Doutor Chamada. Novos, sem achado: Clouvi e CLIOPsi (prontuário para psicólogos com IA), NodCare e Sinergia Aí (só artigos).

Reserva: nenhuma página precisou dela. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **Doctor System** ([doctoriasystem.com.br](https://doctoriasystem.com.br/)), cobertura **parcial**. Li página inicial, preços, funcionalidades, prontuário, WhatsApp, Doctor IA, receita digital, sistema para médicos, tutorial e termos, e abri 3 telas reais. Não há app nas lojas nem changelog. Ficha em `Pesquisas/Concorrencia/fichas/doctor-system.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-015 | Alerta clínico fixo no topo da ficha (alergia, anticoagulante), cifrado, sem IA | função | [Doctor System, prontuário](https://doctoriasystem.com.br/prontuario-eletronico) (vista em tela) + ClinistIA, Consultório Fácil e Pulso | tem em parte: alergia só por atendimento (`public/js/prontuario-secoes.js`), nada na ficha (`public/js/paciente*.js`) | 8 (2+3+3), era 7 | Pequeno a Médio; não depende da Apple |
| S-032 | Importar pacientes de planilha, lida no aparelho, com conferência antes de gravar | função | [Doctor System, tutorial etapa 6](https://doctoriasystem.com.br/tutorial) (documentada com tela) + iClinic | não tem: a planilha só sai (`public/js/pacientes-export.js`) | 6 (1+2+3), era 5 | Pequeno a Médio; não depende da Apple |
| S-034 | Retirar atendimento com motivo em vez de apagar: sai da lista, fica guardado selado com data, autor e motivo | função | [Doctor System, "Registro preservado"](https://doctoriasystem.com.br/prontuario-eletronico) (vista em tela) | não tem: "Excluir atendimento" é definitivo (`server/routes/records.js`, `DELETE FROM records`) | 5 (2+1+2) | Médio; mexe em `records` (passe de risco); não depende da Apple |

Evidência nova sem mudar a nota: S-004 (botão "Gravar consulta" com aviso ao paciente; áudio apagado em 7 dias) e S-001 (anamnese por link com prazo). Ficaram fora: rascunho da evolução (o Calima já faz, com mais proteção), lembretes e confirmação pelo WhatsApp (os avisos são só por e-mail), assistente de voz da agenda (valor baixo para o plantonista, um concorrente só), atestado com QR Code (só anunciado), Doctor IA (chatbot) e CRM, financeiro, estoque e TISS (cara de ERP, que o `PRODUCT.md` rejeita).

**Design:** as telas reais são claras. A faixa de alergia no topo e a "versão atual, autor e hora" são boas ([print](https://agente.cassiogon.tech/prints/3f9d7f254f3311981b953c0877a8f64e.jpg)). O rascunho por IA é fraco: são dois campos de texto livre parecidos, sem campos clínicos nem marca do que faltou, e a própria tela pede ao médico que não ponha dado do paciente ([print](https://agente.cassiogon.tech/prints/0502c3778beafa97b1e9197c508b8b0f.jpg)). O conjunto é um ERP de consultório com sete áreas no menu. Não deu para ver o atendimento inteiro nem o celular.

**Vale criar conta?** Não. O material público basta. Para registro: o teste é de 30 dias, sem cartão, e pede o número do conselho. Os termos proíbem cópia, engenharia reversa e robôs não autorizados, e não falam de concorrentes ([termos, item 8](https://doctoriasystem.com.br/termos)).
