---
title: Solara Health
estudado_em: 2026-12-20
site: https://solara.doctor/
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Escriba clínico por IA no navegador, de São Paulo (Solara Health Tecnologia Ltda., segundo o rodapé). Grava a consulta inteira, separa as falas do médico e do paciente e devolve anamnese, evolução e outros documentos para revisar e assinar. Também vende um "Copilot" que sugere diagnósticos diferenciais, sinais de alerta e interações. O cadastro já oferece três áreas: médico, psicólogo e nutricionista. Apareceu no vigia pela primeira vez em 19/12/2026. A cobertura é **parcial**: o site é uma página única de venda com demonstrações animadas, e não há central de ajuda, notas de versão nem app nas lojas. Também não achei termos nem política de privacidade publicados: os links do rodapé apontam para "#". A página tem sinais de pouca maturidade:
- o aviso "Agenda inteligente disponível em maio" ainda aparece em dezembro;
- as abas de tipos de documento marcam Receita, Atestado e Encaminhamento como "Em breve", mas o FAQ diz que eles já são gerados;
- logos de hospitais ("Hospital Albert", "Hospital Sírio"), números (8.400+ médicos, 2,4 milhões de consultas) e selos (ISO 27001, SOC 2, SBIS-NGS2) aparecem sem nenhuma fonte.

Nada disso foi conferido.

## Público e preço

- **Público:** médicos (o cadastro diz que o CRM é validado na primeira consulta), com entrada também para psicólogos e nutricionistas ([cadastro](https://solara.doctor/signup), print abaixo, 20/12/2026).
- **Profissional:** R$ 249/mês por usuário, ou R$ 233/mês no anual, com consultas ilimitadas, seis tipos de documento, agenda, lembretes por WhatsApp e assinatura ICP-Brasil ([preços](https://solara.doctor/#precos), 20/12/2026).
- **Clínica:** a partir de 5 médicos, preço sob consulta.
- **Teste:** 7 dias com acesso completo, sem cartão.
- Comparado com o Calima: custa 5 vezes os R$ 49,90.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Escuta da consulta inteira | Grava a conversa, separa médico e paciente, ignora ruído e permite pausar e retomar | só anunciada (demonstração animada no site) | [página inicial, #demo](https://solara.doctor/#demo), 20/12/2026 | **tem em parte**: no presencial, só o ditado (`public/js/recorder.js`); as duas pontas só na teleconsulta (`public/js/tele/tele-transcricao.js`). Destino: S-004 (evidência acrescentada; só anunciada não conta) |
| Celular como microfone do computador | QR no PC, código de 4 dígitos nos dois aparelhos, o celular só capta o áudio e a transcrição aparece no PC, sem app e sem login no celular | só anunciada | [página inicial](https://solara.doctor/), 20/12/2026 | **não tem**: busquei parear, pareamento, QR e pairing em `public/` e `server/`; o único "parear" é interno, de trechos do turno (`public/js/atendimento-turno.js`). O ditado usa o microfone do aparelho em que o app está aberto (`public/js/recorder.js`). Destino: S-031 |
| Gravação offline | Grava sem internet e sincroniza a transcrição depois | só anunciada | [FAQ](https://solara.doctor/#faq), 20/12/2026 | **não tem**: destino S-010 (evidência acrescentada) |
| Rastreabilidade de cada frase | "Cada frase tem rastreabilidade da gravação original" | só anunciada | [página inicial, #demo](https://solara.doctor/#demo), 20/12/2026 | **não tem**: destino S-020 (evidência acrescentada) |
| Documentos | Anamnese, evolução, receita (branca, B, A e C1), atestado, encaminhamento e laudo; a receita "sugere posologia padrão" | só anunciada (e contraditória: as abas dizem "Em breve") | [página inicial](https://solara.doctor/), 20/12/2026 | **tem**: receita e C1 (`public/js/receita-folha.js`, `public/js/receita-c1-folha.js`) e atestado (`public/js/atestado-texto.js`). A posologia sugerida contraria o invariante 1 (a IA não inventa dado clínico, `CLAUDE.md` do calima): fica fora |
| Atestado sem CID sem autorização | Só põe o CID quando o paciente autoriza | só anunciada | [página inicial](https://solara.doctor/), 20/12/2026 | **tem**: CID só com a autorização expressa registrada na folha (`public/js/atestado-texto.js`, Res. CFM 1.658/2002) |
| Modelos por especialidade e "aprende com as edições" | Modelos com seções, tom e nível de detalhe; a IA imita o estilo do médico | só anunciada | [página inicial](https://solara.doctor/), 20/12/2026 | **tem em parte**: templates montados por código (`public/js/template.js`). Um estilo aprendido pela IA borra a fronteira "texto montado por código" (`PRODUCT.md`): fica fora |
| Copilot clínico | Diagnóstico diferencial, sinais de alerta, interações e orientações de alta, com fontes citadas | só anunciada | [#copilot](https://solara.doctor/#copilot), 20/12/2026 | **não tem**, de propósito: a Sugestão IA saiu em 30/09/2026 por exigência da Apple e da Anvisa. Fica fora (travaria). As interações já estão em S-006 (evidência acrescentada) |
| Ficha com gráficos de sinais vitais | Linha do tempo, medicações, alergias e gráficos de PA, FC e peso ao longo do tempo; importa exame em PDF | só anunciada | [#funcionalidades](https://solara.doctor/#funcionalidades), 20/12/2026 | **tem em parte**: a ficha e a linha do tempo mostram os atendimentos anteriores (`public/js/paciente-ficha.js`, `public/js/paciente-timeline.js`), e os vitais são campos do template (`public/js/template.js`: tax, fc, fr, pa, sat), mas não há gráfico (busquei gráfico, chart e sparkline em `public/js`). Destino: S-030. As alergias estão em S-009 e S-015, e o exame em PDF, em S-011 e S-029 |
| Consentimento digital do paciente | Termo que o paciente assina no celular antes da consulta e que fica anexado ao prontuário | só anunciada | [FAQ](https://solara.doctor/#faq), 20/12/2026 | **a confirmar**: faz parte de S-004 (escutar a consulta exige consentimento) |
| Assinatura ICP-Brasil "em 1 clique" | Integrada | só anunciada | [preços](https://solara.doctor/#precos), 20/12/2026 | **tem em parte**: o médico assina no VIDaaS, fora do app (`public/js/receita-assinar.js`, `public/js/assinatura-ui.js`). Fica fora: não há evidência além do anúncio |
| Envio por WhatsApp ou e-mail | Envia o documento ao paciente | só anunciada | [página inicial](https://solara.doctor/), 20/12/2026 | **tem em parte**: os documentos vão para o portal do paciente (`public/js/documentos-paciente-ui.js`). O aviso pago da Meta fica fora por regra |
| Agenda e lembretes por WhatsApp | Visão de dia, semana, mês e lista, conflito detectado e arrastar para remarcar; lembrete por WhatsApp | só anunciada | [preços](https://solara.doctor/#precos), 20/12/2026 | **tem em parte**: agenda e disponibilidade (#11). O lembrete por modelo pago da Meta fica fora por regra |
| Importar pacientes em CSV e exportar tudo | Importa no cadastro; exporta 100% em PDF, FHIR e CSV | só anunciada | [FAQ](https://solara.doctor/#faq), 20/12/2026 | **tem em parte**: o CSV de pacientes serve só para o convite por e-mail (`public/js/pacientes-export.js`). A exportação por paciente está em S-026; a importação fica fora (baixo valor para o plantonista) |
| Insights da clínica | Produtividade, retorno, faltas e tempo de consulta | só anunciada | [#funcionalidades](https://solara.doctor/#funcionalidades), 20/12/2026 | fora: painel de métricas é anti-referência do `PRODUCT.md` |
| Teleconsulta | — | não encontrada nas páginas lidas | — | o Calima tem (`public/js/tele/`) |

## Design e estrutura

- **Página de venda, não produto.** Todas as "telas" do site são demonstrações animadas em HTML: uma consulta fictícia com cronômetro, o documento se formando e a conversa do Copilot. Não há print do app real nem vídeo. Não deu para contar toques nem ver estados vazios, erros ou a revisão de verdade.
- **Fluxo anunciado em três passos.** (1) escolher o paciente e o tipo de documento, (2) gravar, (3) receber o documento. O passo 1 escolhe o documento antes da consulta, o que pede uma decisão a mais do médico do que o fluxo do Calima (ditado → campos). Print da demonstração: [desktop](https://agente.cassiogon.tech/prints/cab79898ad880b3c05d041ce93431bd8.jpg).
- **Cadastro.** A primeira tela pergunta "Você é...?" com três cartões grandes (médico, psicólogo, nutricionista), cada um com uma frase sobre o que muda. É claro no celular e personaliza vocabulário e documentos desde o início. Print: [cadastro no celular](https://agente.cassiogon.tech/prints/0ba3ce6729f50aa2d52ec62f982c923c.jpg).
- **Visual.** Tema claro, creme e laranja, títulos serifados. A página inicial no celular foi registrada em 19/12: [print](https://agente.cassiogon.tech/prints/aba4188fa2a41dff1dbacacabbac3e21.jpg).
- **Comparado com o `PRODUCT.md`.** O Copilot com bolhas de conversa e "segunda opinião" é a anti-referência "chatbot / assistente que opina" e a função que o Calima tirou por regra. O "Insights e relatórios" é a anti-referência "dashboard de métricas". A ideia útil para adaptar é o celular como microfone, que resolve o microfone ruim do notebook no consultório. O plantonista, porém, já usa o próprio celular.

## Lacunas

- App real (telas, revisão, erros, celular): não visto. Não há app nas lojas (busquei "Solara Health" e o nome da empresa).
- Termos de uso, política de privacidade, LGPD e status: os links do rodapé apontam para "#", ou seja, não estão publicados.
- Quais IAs e provedores processam o áudio e o texto (só diz "AWS São Paulo"), e se o nome do paciente vai à IA: não encontrado.
- Se receita, atestado e encaminhamento já funcionam: o site se contradiz ("Em breve" × FAQ).
- Preço e funcionamento da integração (API, FHIR, HL7): só citados no FAQ.
- Fontes que não abriram: nenhuma das lidas. As 538 páginas de `/recursos` são artigos de SEO; li duas (ditado × escriba e ChatGPT × escriba).

## Vale criar conta?

**Talvez.** É o primeiro escriba de consulta para médico, com preço público e teste aberto, que o vigia encontra sem nenhuma tela real do produto. Ver o app ajudaria a avaliar a S-004 (nota 9).
- **O que falta descobrir:** a tela de revisão (se a "rastreabilidade de cada frase" existe), se receita e atestado funcionam de fato, o fluxo do celular como microfone e o que vai à IA.
- **Cartão:** o teste não pede ([preços](https://solara.doctor/#precos)).
- **Registro profissional:** pede CRM, "validado na primeira consulta" ([cadastro](https://solara.doctor/signup)).
- **Termos:** não deu para ler. Os links de termos e privacidade não levam a página nenhuma, então não sei o que dizem sobre robôs, engenharia reversa, uso por concorrente, cópia ou dados de teste. Sem termos publicados, o risco de testar fica indefinido. Isto é informação para o Cássio decidir, não parecer jurídico.

## Histórico

- 2026-12-20: ficha criada (primeiro estudo). No vigia, a Solara apareceu como achado em 19/12/2026.
