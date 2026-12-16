---
title: NM Health Intelligence
estudado_em: 2026-12-16
site: https://www.nmhealth.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Ferramenta web (PWA que funciona offline) de apoio à decisão para médicos e enfermeiros da Atenção Primária (APS/UBS), criada por um enfermeiro de São Paulo. O centro é o assistente clínico "Miyoshi", mais protocolos do Ministério e da SMS-SP, a evolução SOAP montada a partir de campos preenchidos e várias calculadoras. Em dezembro de 2026 passou a vender o "SOAP por Voz" (escuta da consulta que vira SOAP), sempre como módulo pago à parte. Não é prontuário: a política de privacidade diz que a plataforma "não foi projetada para armazenar dados de pacientes". Também não tem agenda, documentos nem teleconsulta. Concorre com o Calima pela voz, sobretudo com o enfermeiro da APS, que o Calima ainda não atende.

Cobertura parcial: li a página inicial, a de módulos, o checkout, os termos de uso, o termo do SOAP por Voz e a política de privacidade. As páginas do app (`/medico/app.html`, `/enfermeiro/app`) voltam para o site sem login. Não há app nas lojas nem central de ajuda pública. Os 5 vídeos do canal no YouTube (2 a 5 min, de cerca de 5 meses atrás) pedem login para assistir. Não vi nenhuma tela real do produto.

## Público e preço

- **Público:** médicos e enfermeiros da APS, escolhidos no cadastro (o cadastro pede CPF, COREN ou CRM com UF, município e WhatsApp). Os termos também aceitam "estudantes da área" ([termos, item 2](https://www.nmhealth.com.br/termos.html)). Psicólogo, nutricionista, fisioterapeuta, dentista, farmacêutico e outros da eMulti já podem se cadastrar, mas entram numa "área provisória" ([página inicial, formulário de cadastro](https://www.nmhealth.com.br/), 16/12/2026).
- **Planos** (mensal; o anual tem até 25% de desconto): PRO R$ 29,90, BLACK R$ 39,90 e PREMIUM R$ 49,90. A vitrine da página inicial mostra só a aba de enfermeiro; o checkout com `origem=medico` mostra os mesmos valores ([checkout](https://www.nmhealth.com.br/assinar.html?plano=pro&periodo=mensal&origem=medico&vitrine=1), 16/12/2026).
- **SOAP por Voz** (add-on, não entra em nenhum plano): Médico R$ 79,90/mês e Enfermeiro R$ 69,90/mês, com R$ 10 a menos para quem tem o PREMIUM. Exige um plano clínico ativo ([módulos](https://www.nmhealth.com.br/addons.html#soap-voz), 16/12/2026). A voz custa, no mínimo, R$ 99,80/mês para o enfermeiro e R$ 109,80/mês para o médico.
- **Extensões:** NM Hub Gestão de Pessoas a R$ 19,90/mês e NM Hub Gestão DCNTs a R$ 97 pagos uma vez (apps instalados no computador).
- **Teste:** 7 dias grátis "sem cobrança automática". Não pede cartão no cadastro (o formulário não tem campo de cartão).
- **Pagamento:** cartão recorrente pelo Mercado Pago, ou Pix para a chave do autor, com comprovante pelo WhatsApp e liberação manual.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| SOAP por Voz (escuta da consulta) | Grava a conversa, transcreve e monta o SOAP para revisão; o áudio não é guardado e a transcrição "não é gravada em bancos de dados" deles; o profissional aceita um termo e é quem pede o consentimento do paciente | só anunciada (venda) + documentada (termo) | [módulos](https://www.nmhealth.com.br/addons.html#soap-voz), [termo do SOAP por Voz](https://www.nmhealth.com.br/termo-soap-voz.html), 16/12/2026 | **tem em parte**: ditado do profissional (`public/js/recorder.js`) e transcrição das duas pontas só na teleconsulta (`public/js/tele/`). Escutar a consulta presencial é a **S-004** (evidência nova; só anunciada não muda a nota) |
| Evolução SOAP a partir de campos | O profissional preenche os dados e o sistema escreve a evolução em prosa, por linha de cuidado, com exame físico dirigido à queixa e diagnósticos CIPE/CIAP-2/CID | só anunciada | [página inicial](https://www.nmhealth.com.br/), 16/12/2026 | **tem**: template por campo montado em código (`public/js/template.js`, `public/js/prontuario-secoes.js`). O CID sugerido não entra: Sugestão IA retirada (fora) |
| Assistente clínico "Miyoshi" | Recebe o caso ou a pergunta, pede o que falta e organiza a conduta, os exames, o retorno e o encaminhamento | só anunciada | [página inicial, seção Assistente Clínico](https://www.nmhealth.com.br/), 16/12/2026 | **tem em parte**: o atendimento integrado aponta o que falta, mas não sugere conduta (`public/js/atendimento-integrado.js`). Conduta sugerida fica fora: apoio à decisão (RDC 657/2022; Sugestão IA retirada em 30/09/2026, `workstations/Calima/MEMORY.md`) |
| Protocolos em linguagem natural, rastreamentos, encaminhamentos com critérios, vigilância (TB, sífilis, hepatites), bula com risco na gestação e substituição | Respostas e esquemas prontos (dose, esquema, quem encaminhar), com texto para copiar na evolução | só anunciada | [página inicial](https://www.nmhealth.com.br/), 16/12/2026 | fora: é apoio à decisão clínica (mesmo motivo da Sugestão IA). Não vira sugestão |
| Diagnósticos de enfermagem por queixa (CIPE) | Busca por queixa e devolve diagnósticos, resultados esperados e intervenções | só anunciada | [página inicial](https://www.nmhealth.com.br/), 16/12/2026 | fora: apoio à decisão, e a enfermagem ainda não tem conta no Calima (`public/js/profissoes.js`) |
| Formatar laudos colados | O profissional cola o resultado bruto do exame e recebe os valores organizados, com unidades | só anunciada | [página inicial](https://www.nmhealth.com.br/), 16/12/2026 | **tem em parte**: a caixa do atendimento aceita texto digitado ou colado ("Dite pelo microfone ou digite aqui", `public/index.html`, `#inp-transcricao`) e a IA o distribui pelos campos. Não há um formatador só de exames. Não entra: só anunciada, ganho pequeno |
| Calculadoras (TFG, risco CV, idade gestacional, dose pediátrica) | Acesso rápido às contas | só anunciada | [página inicial](https://www.nmhealth.com.br/), 16/12/2026 | **tem em parte**: escores no navegador (qSOFA, Glasgow, CURB-65, Wells TVP/TEP e EVA em `public/js/scores.js`), sem TFG nem IG. Não entra: só anunciada; a dose pediátrica é sugestão de dose (fora) |
| Meu Assistente Pessoal (tarefas e lembretes) | Tarefas com data e hora; ao entrar, mostra as pendências do dia (ex.: "cobrar resultado de TSH") | só anunciada | [página inicial, seção Meu Assistente Pessoal](https://www.nmhealth.com.br/), 16/12/2026 | **tem em parte**: o retorno da ficha vira data no servidor e lembrete ao médico no dia, mas só aceita o prazo (7 a 90 dias), sem dizer o motivo (`public/js/paciente-retorno.js`, `pedirRetorno(id, dias)` em `public/js/pacientes-api.js`, `server/lib/lembretes-agenda.js`). Também há anotações livres sem data (`public/js/anotacoes.js`). → **S-027** |
| Meu Protocolo Pessoal (painel lateral) | Textos próprios do profissional (3 a 20 itens, conforme o plano), abertos ao lado da tela | só anunciada | [página inicial](https://www.nmhealth.com.br/), 16/12/2026 | **tem em parte**: modelos de receita próprios e importados (`public/js/modelos-receita.js`, `public/js/importar-modelos.js`). Não entra: só anunciada, e o ditado já resolve o texto livre |
| Fichas de notificação compulsória | Link para o PDF oficial do CVE-SP de cada agravo | só anunciada | [página inicial](https://www.nmhealth.com.br/), 16/12/2026 | a confirmar (não procurei a fundo). Não entra: só anunciada, valor baixo, e o formulário é de São Paulo |
| Funciona offline | PWA; depois da primeira abertura, os módulos clínicos funcionam sem internet | só anunciada (FAQ) | [página inicial, FAQ](https://www.nmhealth.com.br/), 16/12/2026 | **tem em parte**: shell do service worker abre offline (`public/sw.js`); o ditado depende da rede. Guardar o ditado não enviado é a **S-010** |
| Dados de paciente | A política diz que a plataforma não deve receber dado identificável; o profissional vira controlador se puser algum | documentada | [privacidade, itens 5 e 6](https://www.nmhealth.com.br/privacidade.html), 16/12/2026 | Diferente: o Calima guarda o prontuário cifrado com a DEK e anonimiza o nome antes da IA (`public/js/anonymize.js`). Nada a sugerir |
| Infraestrutura e cobrança | Supabase (banco e login), Mercado Pago, Pix manual por WhatsApp | documentada | [privacidade, item 4](https://www.nmhealth.com.br/privacidade.html), [checkout](https://www.nmhealth.com.br/assinar.html?plano=pro&periodo=mensal&origem=medico&vitrine=1), 16/12/2026 | Diferente: Asaas e Apple (`server/lib/planos.js`). Nada a sugerir |

## Design e estrutura

- **Página de venda, não produto.** O site abre com uma abertura animada em tela cheia ("A forma de cuidar também precisa mudar", com o botão "Pular"), vista no print de computador ([print](https://agente.cassiogon.tech/prints/67f45a7708043d7c30afcbcebff68d4c.jpg)) e no de celular ([print](https://agente.cassiogon.tech/prints/0d13eed8749a7d131a733d87cb7b83b5.jpg)). Depois vem um título grande em caixa alta e condensada, gradiente azul-ciano e botão fixo de WhatsApp ([print no celular](https://agente.cassiogon.tech/prints/facedb3989c232c0e8a18a1c10c34b04.jpg)). A página de módulos mostra o preço da voz logo no primeiro cartão ([print](https://agente.cassiogon.tech/prints/1ea6bffca9929bad384513739e6e32b5.jpg)).
- **Estrutura:** pela lista da página inicial são mais de 13 módulos (SOAP, Protocolo, Encaminhamentos, Rastreamentos, Laudos, Vigilância, Protocolo Pessoal, Assistente Pessoal, Diagnósticos por queixa, Notificação, Bulas e dois NM Hub), separados por ambiente (Médico ou Enfermeiro) e com limites por plano (número e tamanho dos protocolos pessoais, cota do Miyoshi). É o oposto do "uma tela, um fluxo" do Calima (`PRODUCT.md`). Não deu para ver as telas, os toques, a revisão, os estados vazios nem os erros.
- **O que é bom:** separar o ambiente pela profissão logo no cadastro, e o "Meu Protocolo Pessoal" abrir como painel lateral sem tirar o profissional da tela (só anunciado). O texto do termo da voz é claro sobre revisão obrigatória e consentimento.
- **O que é ruim:** a voz é cobrada à parte e custa mais que o plano, com limites por plano em quase tudo. O Pix manual, com comprovante por WhatsApp, atrasa a liberação. A abertura animada cobre o conteúdo no primeiro acesso.

## Lacunas

- Nenhuma tela real do app: login obrigatório, sem app nas lojas, vídeos do YouTube atrás de login.
- Não há central de ajuda nem changelog públicos.
- Não ficou claro se o preço do plano de médico é igual ao de enfermeiro (a vitrine só mostra a aba de enfermeiro).
- Não diz quem transcreve nem qual modelo de IA usa, nem onde os dados são processados.
- Não diz como a transcrição longa funciona (tempo máximo, trechos, celular ou computador).
- Não achei menção a notificação ou registro na Anvisa nas páginas lidas, apesar das funções de conduta e dose.

## Vale criar conta?

**Não.** O que falta ver (a revisão do SOAP por Voz numa tela real) não mudaria nenhuma sugestão de hoje. A voz é paga à parte, então a conta grátis não mostraria o que importa. Para registro: o teste de 7 dias não pede cartão, o cadastro pede CPF e COREN ou CRM, e os termos proíbem "copiar, redistribuir ou revender o conteúdo" sem citar robôs, engenharia reversa nem uso por concorrente ([termos, item 7](https://www.nmhealth.com.br/termos.html)).

## Histórico

- 2026-12-16: primeira ficha (cobertura parcial), no mesmo dia em que o NM Health apareceu no vigia (relatório de 16/12, achado 1).
