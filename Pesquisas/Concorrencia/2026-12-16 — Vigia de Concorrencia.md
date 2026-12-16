---
title: Vigia de Concorrência — 2026-12-16
date: 2026-12-16
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **NM Health: escriba por voz para enfermeiro da atenção primária a R$ 69,90/mês**, um add-on vendido à parte de um plano de R$ 29,90 a R$ 49,90. Também vende para médico (R$ 79,90). Foi o primeiro escriba em pt-BR feito para a enfermagem que o vigia encontrou.
- **A Abridge juntou o ditado tradicional, a nota por escuta e o assistente clínico num app de computador.** Isso confirma que o ditado continua valendo ao lado da escuta.
- **A Anvisa tirou da agenda de 2027 a "regulação da inovação em dispositivos médicos"**; o sandbox regulatório continua. Não deve sair regra nova para software de apoio à decisão em 2027.
- Fora isso, sem mudança de preço nos alvos de sempre (não houve varredura completa).
- **Estudo do dia: NM Health** (cobertura parcial: só páginas de venda e termos, nenhuma tela do app). Melhor sugestão nova: **S-027, uma nota curta no retorno** ("cobrar resultado de TSH"), com nota 5.

> Comparado com o relatório de **2026-12-15**. **Varredura completa:** não (quarta-feira; a última foi em 14/12).
> Calima conferido no repo (`origin/main` `d001e76`, igual a ontem): R$ 49,90 no site, `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com default 4990.

## Achados

1. **NM Health: escriba por voz para o enfermeiro da atenção primária, a R$ 69,90 por mês.** O NM Health é uma ferramenta de apoio à decisão para a APS, criada por um enfermeiro de São Paulo. Ela tem ambientes separados para médico e para enfermeiro, protocolos do Ministério, diagnósticos CIPE, CIAP-2 e CID, e um assistente clínico, o "Miyoshi". O módulo novo "SOAP por Voz" grava a consulta, transcreve e monta o SOAP para o profissional revisar. O áudio não é guardado. Custa R$ 79,90/mês para médico e R$ 69,90/mês para enfermeiro (R$ 10 a menos com o plano Premium) e é sempre cobrado à parte do plano clínico. Os planos de enfermeiro custam R$ 29,90 (PRO), R$ 39,90 (BLACK) e R$ 49,90 (PREMIUM); o preço do plano de médico não apareceu na página lida. Tem 7 dias grátis sem cobrança automática, e o cadastro pede COREN. Psicólogo, nutricionista, fisioterapeuta e dentista já podem se cadastrar, mas por enquanto só entram numa "área provisória". Fontes: [NM Health, página inicial](https://www.nmhealth.com.br/) e [módulos](https://www.nmhealth.com.br/addons.html#soap-voz), lidas em 16/12/2026 (só anunciada).
   - **E daí pro Calima:** a enfermagem deixa de ser terreno vazio de escriba em pt-BR. Para o enfermeiro, a voz sai por pelo menos R$ 99,80/mês (R$ 29,90 + R$ 69,90), o dobro dos R$ 49,90 do Calima. Médico com voz, lá, custa R$ 79,90 mais o plano.
   ![NM Health, SOAP por Voz no celular](https://agente.cassiogon.tech/prints/1ea6bffca9929bad384513739e6e32b5.jpg)

2. **A Abridge juntou ditado, nota por escuta e assistente clínico num único app de computador.** O médico dita do jeito tradicional, recebe o rascunho da nota gerado pela escuta e faz perguntas clínicas ao assistente (ajuste de remédio antes de exame, qual exame pedir), tudo na mesma tela. O executivo médico da Abridge disse que o ditado continua útil no ambulatório, na internação, na emergência e na cirurgia, mesmo com a escuta melhorando. Fonte: [Fierce Healthcare, 14/12/2026](https://www.fiercehealthcare.com/ai-and-machine-learning/abridge-brings-traditional-dictation-clinical-ai-together-new-desktop-tool), via [resumo da Ultra Medical Solutions](https://ultramedicalsolutions.com/abridge-adds-desktop-dictation-to-its-ambient-ai-platform/), lido em 16/12/2026.
   - **E daí pro Calima:** o maior escriba dos EUA voltou a oferecer o ditado, que é o modo principal do Calima no plantão. Serve de argumento de venda: o ditado não é coisa do passado. Fica só nos EUA.

3. **A Anvisa tirou da agenda de 2027 a "regulação da inovação em dispositivos médicos".** Pela Portaria 1.351/2026 (DOU de 10/12), a agenda regulatória ganhou 23 temas e perdeu 11. Na área de dispositivos, saiu a regulação da inovação e entrou só a revisão do certificado de boas práticas de fabricação. O sandbox regulatório e o edital de avaliação de dispositivos inovadores, de agosto, continuam. Fonte: [Saúde Insider, 14/12/2026](https://saudeinsider.com.br/anvisa-reve-agenda-regulatoria-para-2027-confira-as-principais-mudancas/), lido em 16/12/2026.
   - **E daí pro Calima:** não vem regra mais leve para software de apoio à decisão em 2027. Qualquer volta da Sugestão IA continua a depender da RDC 657/2022 como está hoje (notificação ou registro).

## Regulação

- **Anvisa:** agenda de 2027 (achado 3). Desde 09/12, o sistema Solicita tem uma função nova no pedido de registro e notificação de dispositivos ([Anvisa, 14/12/2026](https://www.gov.br/anvisa/pt-br/assuntos/noticias-anvisa/anvisa-destaca-novidades-na-solicitacao-de-registro-e-notificacao-de-dispositivos-medicos)); é só procedimento.
- **CFM:** só guias e artigos sobre a 2.454/2026, nada oficial novo.
- **Meta/WhatsApp:** nada além da tarifa de IA e do caso no Cade, já registrados ontem.
- **ANPD, CFP, CFN, CFO, COFFITO, Cofen e App Store:** nada novo desde 15/12.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** nenhum novo. O NM Health cobra a voz à parte (R$ 69,90 a R$ 79,90), acima do Calima.
- **Tudo-em-um, teleconsulta avulsa e secretária por profissional:** sem mudança. A Linkadoc segue com teleconsulta avulsa a R$ 39,90, preço já registrado em 20/11.

## Comoditização

- **ERP com escriba nativo:** sem caso novo. O NM Health vende a voz como módulo pago.
- **Big tech:** nada em pt-BR. A Abridge (achado 2) é só nos EUA.

## Posicionamento

Muda uma recomendação, a (c). Para a enfermagem já existe um escriba em pt-BR (NM Health, a partir de R$ 99,80/mês somando plano e voz). A fisioterapia continua a menos servida, como estava em 14/12. Os itens (a) e (b) ficam como estavam.

---
Checado hoje: 12 buscas (prontuário com IA, secretária no WhatsApp, rodadas, CFM, escribas no Brasil, outras profissões, Anvisa/ANPD, escribas globais, teleconsulta avulsa, preço da API do WhatsApp e novidades de iClinic, Doctoralia, Feegow, Amplimed e Ninsaúde) e 5 páginas lidas (NM Health, módulos do NM Health, Saúde Insider e Ultra Medical Solutions), com 1 print.

Vistos sem novidade ou já registrados: Suridata, Clinia, Cloudia, Super Márcia, Syntia, Medicina em Foco, MedGemma 2, Pronova Tech, Villo, ClinicSuite, RMED e Linkadoc. O Genius Clinic (geniusclinics.com.br, prontuário, agenda e WhatsApp com IA para várias profissões) apareceu pela primeira vez, mas a página não abriu nas fontes próprias; fica para amanhã.

Reserva: nenhuma página precisou de reserva. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **NM Health Intelligence** ([nmhealth.com.br](https://www.nmhealth.com.br/)), cobertura **parcial**. Li a página inicial, os módulos, o checkout, os termos de uso, o termo do SOAP por Voz e a privacidade. O app pede login, não está nas lojas, e os vídeos do YouTube pedem login. Ficha em `Pesquisas/Concorrencia/fichas/nm-health.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-027 | Motivo no retorno: uma nota curta, cifrada, junto da data do retorno ("cobrar resultado de TSH"). O lembrete do dia continua sem conteúdo e a nota aparece decifrada na ficha | função | [NM Health, Meu Assistente Pessoal](https://www.nmhealth.com.br/) (só anunciada) | tem em parte: o retorno guarda só o prazo e avisa no dia (`public/js/paciente-retorno.js`, `server/lib/lembretes-agenda.js`) | 5 (2+0+3) | Pequeno a Médio; não depende da Apple |

Evidência nova sem mudar a nota: a S-004 (escutar a consulta presencial) ganhou o SOAP por Voz do NM Health, que é só anunciado e não conta.

Ficou fora: o assistente Miyoshi, os protocolos, os rastreamentos, os encaminhamentos com critério, os diagnósticos de enfermagem e a bula com substituição. Tudo isso é apoio à decisão clínica, o mesmo motivo da retirada da Sugestão IA. O formatador de exames colados, as calculadoras (TFG e idade gestacional), o protocolo pessoal e as fichas de notificação também ficaram fora: são só anunciados e pouco acrescentam ao que o Calima já tem (a caixa aceita texto colado e há escores no navegador).

**Design:** não deu para ver o app. O site tem uma abertura animada em tela cheia e uma lista de mais de 13 módulos com limites por plano, e a voz é cobrada à parte, acima do preço do plano ([print](https://agente.cassiogon.tech/prints/1ea6bffca9929bad384513739e6e32b5.jpg)). Vale como referência, ainda só anunciada, o ambiente separado por profissão desde o cadastro.

**Vale criar conta?** Não. A voz é paga à parte, então a conta grátis não mostraria a revisão. O teste não pede cartão, pede CPF e COREN ou CRM, e os termos só proíbem copiar e revender o conteúdo ([termos, item 7](https://www.nmhealth.com.br/termos.html)).
