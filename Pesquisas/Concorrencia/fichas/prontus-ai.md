---
title: Prontus.ai
estudado_em: 2026-12-19
site: https://prontus.ai/
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Prontuário pessoal **do paciente** (app Flutter para iOS e Android, grátis para ele) com um painel web pago para o médico (app.prontus.ai). O paciente junta exames em PDF ou foto, remédios, vacinas, alergias e histórico, e pode fazer isso também por chat e por áudio. A IA (Google Gemini, pela política de privacidade) lê os documentos e monta uma "pré-anamnese" para o médico antes da consulta, além de comparar exames. **Não é escriba:** nada nas páginas lidas mostra transcrição da consulta pelo médico, receita, atestado ou teleconsulta. O vendedor na App Store é a Fraktal Desenvolvimento de Sistemas e Aplicativos Ltda (São Paulo/SP); o copyright e o Google Play citam a Lumnia.dev, uma agência de MVP que lista o Prontus entre seus ventures. Tem 10+ downloads no Google Play e nenhuma avaliação nas duas lojas. Cobertura **parcial**: as telas oficiais existem (5 do painel do médico, 14 do app na Play), mas não abriram nesta sessão; vi só as legendas. Apareceu no vigia pela primeira vez em 18/12/2026.

## Público e preço

- **Paciente:** grátis, "sem propaganda, sem venda de dados" ([pacientes](https://prontus.ai/pacientes), 19/12/2026).
- **Médico:** R$ 200/mês, ou R$ 166,66/mês no anual (R$ 2.000 por ano), com 30 dias grátis sem cartão e sem multa para cancelar ([preços](https://prontus.ai/precos), 19/12/2026). A landing antiga diz "mais os impostos aplicáveis" ([landing antiga](https://prontus-landingpage.vercel.app/index.html)).
- Os dois planos têm os mesmos itens: pré-anamnese ilimitada, linha do tempo, QR e link, "LGPD + AES-256" e suporte prioritário.
- Exigência de CRM no cadastro: não encontrada nas páginas lidas. O cadastro (e-mail e senha) parece ser o mesmo para paciente e médico.
- Comparado com o Calima: custa 4 vezes os R$ 49,90 e entrega outra coisa (preparo da consulta, não registro dela).

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Prontuário pessoal do paciente | O paciente registra consultas, exames, remédios (dose e horário), vacinas, alergias, cirurgias, doenças crônicas e estilo de vida | documentada (descrição e notas de versão nas lojas) | [Google Play](https://play.google.com/store/apps/details?id=com.fraktal.prontus), 19/12/2026 | não tem, e não é a proposta: o portal guarda consultas e documentos que o médico envia (`public/js/portal/portal-documentos.js`). Fora do escopo |
| Paciente envia exames (PDF ou foto), vários num arquivo | O app extrai os exames do arquivo e guarda na linha do tempo; pode compartilhar com o médico | documentada (notas da versão 1.1.9) | [App Store](https://apps.apple.com/br/app/prontus/id6760715818), 19/12/2026 | tem em parte: foto só durante a teleconsulta em andamento (`server/routes/portal-fotos.js`, `public/js/portal/portal-foto.js`). Destino: **S-029** (sem a leitura por IA) |
| Pré-anamnese com IA para o médico | Resumo do paciente antes da consulta, "lido em 30 segundos"; a landing antiga fala em questionários por especialidade | só anunciada | [médicos](https://prontus.ai/medicos), 19/12/2026 | não tem pré-consulta: **S-001** (questionário, sem IA). Evidência acrescentada |
| Comparação de exames com resumo e "alertas" por IA | Linha do tempo dos exames, resumo e "padrões, alertas e tendências sugeridos pela IA" | só anunciada (legenda de tela que não abriu) | [médicos](https://prontus.ai/medicos), [tela](https://prontus.ai/assets/screen-comparacao-BfH82COE.png), 19/12/2026 | não tem, de propósito: **S-003 travada** (apoio ao diagnóstico; motivo da retirada da Sugestão IA). Evidência acrescentada |
| Chat e áudio do paciente para registrar dados | O paciente conversa ou manda áudio; o Gemini transcreve e extrai os dados | documentada (política de privacidade, §4; notas da versão 1.1) | [política na Vercel](https://prontus-landingpage.vercel.app/politica-de-privacidade.html), 19/12/2026 | fora do escopo (o Calima não tem prontuário mantido pelo paciente) |
| Perfis familiares e dependentes | Convite de perfil familiar, quem é convidado vê e gerencia conforme as permissões | documentada (notas das versões 1.2.1 e 1.2.2) | [App Store](https://apps.apple.com/br/app/prontus/id6760715818), 19/12/2026 | não tem: uma conta por pessoa (`public/js/portal/portal-auth.js`). **S-002**, nota de 5 para 6 |
| Compartilhar o resumo por QR code ou link revogável | PDF do resumo de saúde com QR; o link pode ser revogado; a landing antiga fala em expiração e trilha de acesso | documentada (política, §6) | [política na Vercel](https://prontus-landingpage.vercel.app/politica-de-privacidade.html), 19/12/2026 | fora do escopo (o paciente do Calima não tem resumo próprio para levar) |
| Painel do médico com lista de pacientes | Estatísticas, próximos atendimentos, status da pré-anamnese, favoritos, busca por CPF | só anunciada (legendas de tela que não abriram) | [dashboard](https://prontus.ai/assets/screen-dashboard-DEpVztib.png), [pacientes](https://prontus.ai/assets/screen-pacientes-w2-SBi4z.png), 19/12/2026 | tem em parte: fichas e busca (`public/js/pacientes-ui.js`). Sem sugestão: painel de estatísticas é cara de SaaS que o `PRODUCT.md` rejeita |
| Agenda com confirmação por WhatsApp e upload pelo QR da recepção | Só na landing antiga; sumiu do site atual | só anunciada | [landing antiga](https://prontus-landingpage.vercel.app/index.html), 19/12/2026 | tem agenda (`public/js/agenda-ui.js`). Fora: confirmação por modelo pago da Meta está vetada |
| Biometria para abrir o app | Notas da versão 1.2.0 | documentada | [App Store](https://apps.apple.com/br/app/prontus/id6760715818), 19/12/2026 | não tem: já é a **S-024** (lado do médico). Só esta evidência, sem mudar nota (aqui é o app do paciente) |
| Segurança | O site cita AES-256, TLS 1.3, logs imutáveis e "ISO 27001 em curso"; a política ligada nas lojas diz Supabase nos EUA e dados enviados ao Google Gemini. O Google Play declara "não compartilhado com terceiros" | documentada (política) e só anunciada (site), contraditórias | [privacidade](https://prontus.ai/privacidade), [política na Vercel](https://prontus-landingpage.vercel.app/politica-de-privacidade.html), 19/12/2026 | o Calima cifra no aparelho e troca o nome por [PACIENTE] antes da IA (`public/js/anonymize.js`) |

Não encontrado nas páginas lidas: escuta ou transcrição da consulta pelo médico, receita, atestado, assinatura, teleconsulta, cobrança do paciente, equipe e integrações (laboratórios, TISS, RNDS).

## Design e estrutura

- **Site:** claro, azul (#0A7AE2) como cor de destaque, rótulos numerados ("/ 01 — Tela"). Os contadores da página aparecem como "0" sem JavaScript.
- **Produto:** não deu para ver. As 5 telas do painel do médico e as 14 do app na Play existem, mas a rede desta sessão bloqueou as imagens. Por isso não conto toques nem descrevo navegação.
- **Ideia aproveitável:** o paciente chega com os exames já organizados. No Calima, a versão segura é o arquivo cifrado que o médico lê sozinho (S-029), sem resumo nem comparação por IA.
- **Prints:** os prints do agente web falharam 3 vezes. As telas oficiais ficam nos links da tabela (dashboard, pacientes, [exames](https://prontus.ai/assets/screen-exames-ff6pDwFE.png), comparação e [resumo em PDF](https://prontus.ai/assets/screen-resumo-pdf-aA7WVtSX.png)).

## Lacunas

- Exigência de CRM, modelo de IA do lado do médico e uso dos dados para treinar IA.
- Se agenda, WhatsApp e QR da recepção ainda existem (só a landing antiga cita).
- Respostas das FAQs (acordeões fechados) e avaliações de usuários (nenhuma nas lojas).
- Não abriram: as imagens das telas, o mapa do site pelo agente web (li o sitemap.xml, com 7 páginas) e o site do desenvolvedor que a App Store indica (prontus.ia, parece domínio errado). O app.prontus.ai pede login e não foi acessado.

## Vale criar conta?

Não. O que importa (não é escriba, custa R$ 200 e o foco é o paciente) está nas páginas públicas e nas lojas. O que falta (as telas) é visual e não muda o encaixe. Para registro: o teste é de 30 dias sem cartão, e os termos ([termos](https://prontus.ai/termos), 15/05/2026, 8 seções curtas) não falam de robôs, engenharia reversa, uso por concorrente nem dados de teste.

## Histórico

- 2026-12-19: ficha criada.
