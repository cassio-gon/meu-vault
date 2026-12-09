---
title: Divam
estudado_em: 2026-12-09
site: https://divam.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

# Divam

## Resumo

Marketplace de terapia online (Divam Ltda., Ribeirão Preto/SP) que também se vende como ferramenta de gestão grátis para psicólogos, nutricionistas e psiquiatras. O profissional atende os pacientes que a Divam capta e os próprios (link exclusivo), na videochamada da plataforma; a Divam cobra taxa por sessão e repassa toda segunda. A IA resume a sessão a partir de uma transcrição feita durante a videochamada, que não pode ser desligada e que também é lida por uma IA de "compliance" para achar desintermediação (paciente levado para fora da plataforma). Parecido com o Calima só na teleconsulta com transcrição e no lado do paciente; o centro do negócio é a rede de pacientes, não o registro.

## Público e preço

- **Profissionais:** psicólogos (CRP ativo, 231 ativos segundo o site), nutricionistas (CRN, 47) e psiquiatras (CRM, 23). Os planos de psiquiatra aparecem como "Em breve" ([área do psiquiatra](https://divam.com.br/area-psiquiatra), 09/12/2026).
- **Planos do psicólogo** ([área do psicólogo](https://divam.com.br/area-psicologo), 09/12/2026):
  - Base: grátis, lista de espera; R$ 25 fixos por sessão para o profissional nos pacientes da Divam.
  - Gestão: grátis, acesso imediato; a Divam fica com 20% das sessões dos pacientes do próprio profissional.
  - Destaque: R$ 79,90/mês, ativação por fila; 10% nos pacientes próprios e 35% nos captados pela Divam; "IA assistente gratuita" e "secretaria virtual".
- **Para o paciente** ([preços](https://divam.com.br/precos), 09/12/2026): sessão de psicologia avulsa a R$ 79,90; 4 por mês a R$ 299,60; 12 por trimestre a R$ 838,80; nutrição R$ 149,90; psiquiatria R$ 299,90. Parcela em até 6x.
- **Onde está a IA:** a página [profissionais](https://divam.com.br/profissionais) diz "Disponível no Plano Destaque"; a do psicólogo lista "IA assistente para resumos" também no Base, e a do psiquiatra lista IA no Gestão. As páginas se contradizem; não há preço separado da IA.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Videochamada própria | Sala da plataforma, no app ou no navegador, "criptografada de ponta a ponta", sem Zoom ou Meet | documentada (termos 18.7) | [Termos, paciente](https://divam.com.br/termos), 09/12/2026 | tem: sala WebRTC própria (`public/js/tele/tele-rtc.js`, `public/js/portal/portal-sala.js`) |
| Transcrição da sessão por vídeo | O áudio passa pelo servidor da Divam para virar texto; a transcrição fica 90 dias e alimenta o rascunho da IA; não há arquivo de áudio guardado; não dá para desligar na videochamada | documentada (termos 19.1, 19.1.1 e 19.5) | [Termos, paciente](https://divam.com.br/termos), 09/12/2026 | tem para médico: trechos de ~50 s transcritos durante a chamada (`public/js/tele/tele-transcricao.js`); a psicóloga abre a sala sem transcrição (`public/js/tele/tele-ui.js`, comentário da Fase 4) |
| Aviso de transcrição ativa ao paciente | Os termos obrigam a Divam a "exibir indicação clara enquanto a captura estiver ativa" e a colher aceite específico antes | documentada (termos 19.4, itens e e g) | [Termos, paciente](https://divam.com.br/termos), 09/12/2026 | tem em parte: termo de consentimento antes de entrar, que diz que a conversa é transcrita, com registro do aceite (`public/js/portal/portal-sala.js`); durante a chamada a tela do paciente não mostra que a transcrição está ligada (busca por "transcri" em `public/js/portal/` e `public/portal/` só acha o termo). Destino: **S-019** |
| Resumo da sessão por IA | Rascunho de resumo e "checklist de evolução" para o profissional revisar | só anunciada (site) e documentada nos termos (19.6) | [Profissionais](https://divam.com.br/profissionais); [termos](https://divam.com.br/termos), 09/12/2026 | tem: prontuário por campo, montado por código e revisado (`public/js/template.js`, `server/lib/prontuario-prompt.js`) |
| "Sugestões de abordagem" pela IA | A IA sugere abordagem e acompanha o progresso do paciente | só anunciada | [Área do psicólogo](https://divam.com.br/area-psicologo), 09/12/2026 | não tem, de propósito: conduta sugerida por IA saiu em 30/09/2026 (Apple/Anvisa). Fora: travaria (ver S-003) |
| Resumo liberado ao paciente | O paciente vê só o resumo que o profissional decide liberar, não a transcrição | documentada (termos 19.6) | [Termos, paciente](https://divam.com.br/termos), 09/12/2026 | tem em parte: o médico envia arquivo ao portal como Receita, Atestado, Exame, Encaminhamento, Foto ou "Outro" (`public/js/documentos-paciente-ui.js`), e a receita aceita itens de orientação; não há documento de orientações tirado da conduta ditada. Destino: **S-018** |
| IA de compliance sobre a transcrição | Análise automática da transcrição atrás de oferta de atendimento externo, troca de contato, pagamento por fora, fraude ou assédio; trecho sinalizado pode ser lido por uma pessoa da Divam | documentada (termos 19.2, 20.3 a 20.7) | [Termos, paciente](https://divam.com.br/termos), 09/12/2026 | não tem, e não deve ter: contraria o invariante 2 do `CLAUDE.md` do calima (servidor não lê registro em claro). Fora; serve de argumento de venda |
| Agenda separada (plataforma e particular), bloqueios, lembrete por e-mail e WhatsApp | Horários próprios para cada tipo de paciente; o paciente só vê os do seu tipo | só anunciada | [Área do psicólogo](https://divam.com.br/area-psicologo), 09/12/2026 | tem em parte: agenda e grade do portal (`public/js/portal/portal-agendar.js`); horário e bloqueio do médico na grade **já estão nas pendências** ("Grade de horários do paciente não olha a agenda do médico"); lembrete por WhatsApp fica fora (avisos do Calima só por e-mail) |
| Cobrança e repasse semanal | Pix, cartão e pacotes pagos na plataforma; repasse toda segunda | só anunciada | [Profissionais](https://divam.com.br/profissionais), 09/12/2026 | tem em parte: teleconsulta avulsa paga antes (Asaas); repasse ao médico não se aplica ao modelo do Calima. Fora do escopo |
| Pacotes de sessões para o paciente | 4 por mês ou 12 por trimestre com desconto | só anunciada | [Preços](https://divam.com.br/precos), 09/12/2026 | não tem, por decisão: plano mensal do paciente desligado em 14/09/2026 (`docs/superpowers/specs/2026-09-14-plano-paciente-desligado-design.md`). Fora |
| Marketplace, busca pública, quiz de abordagem, indicação cruzada entre profissionais | Paciente busca e escolhe profissional; psicólogo indica psiquiatra dentro do app | só anunciada | [Para pacientes](https://divam.com.br/para-pacientes), [psiquiatra](https://divam.com.br/area-psiquiatra), 09/12/2026 | a confirmar se cabe: o portal tem lista de médicos (`public/js/portal/portal-medicos.js`), mas marketplace muda o público. Fora (muda o modelo de negócio) |
| Histórico compartilhado entre profissionais | Psiquiatra vê o contexto vindo do psicólogo | só anunciada | [Psiquiatra](https://divam.com.br/area-psiquiatra), 09/12/2026 | tem em parte: paciente com vários médicos (`docs/superpowers/specs/2026-10-07-paciente-varios-medicos-design.md`); entre profissões diferentes, a confirmar. Fora hoje (só anunciada, esbarra em sigilo entre profissões) |
| Receita e documentos médicos | O psiquiatra usa as próprias ferramentas; a Divam só registra o histórico | documentada (FAQ do psiquiatra) | [Psiquiatra](https://divam.com.br/area-psiquiatra), 09/12/2026 | tem: receita, C1, atestado, exames, encaminhamento (`public/js/receita-*.js`, `public/js/documentos-ui.js`) |
| Secretaria 24h | "Suporte 24h com secretaria virtual" no Destaque, sem descrição | só anunciada | [Área do psicólogo](https://divam.com.br/area-psicologo), 09/12/2026 | tem: secretária IA no WhatsApp do portal (`public/js/portal/portal-whats.js`) |
| App do paciente | Android e iOS; 10 mil+ downloads e nota 4,0 (77 avaliações) no Google Play; última atualização 29/07/2026 | vista em tela (loja) | [Google Play](https://play.google.com/store/apps/details?id=br.com.app.divam&hl=pt_BR), 09/12/2026 | tem em parte: portal PWA no navegador; o app da App Store é do médico |

## Design e estrutura

- **Página de venda:** roxo e laranja, emojis como ícones, números grandes ("50 mil+ atendimentos", "R$ 6.800 de faturamento médio"), simulador de ganho e tabela "Divam vs concorrentes". Tom de captação, não de ferramenta clínica. No celular, a primeira tela é título e dois botões, com faixa fixa "Baixe nosso aplicativo" e aviso de cookies cobrindo o rodapé ([print, área do psicólogo no celular](https://agente.cassiogon.tech/prints/00fd8e5e9791510b3e3bc54c4b8e04bf.jpg), de https://divam.com.br/area-psicologo).
- **App do paciente (telas da loja):** fundo roxo, cards laranja, lista de psicólogos com nome e abordagem, e uma tela de conversa em bolhas com o psicólogo ([print da loja](https://agente.cassiogon.tech/prints/129bc7ef395ce460de7eb9de1420f237.jpg), de https://play.google.com/store/apps/details?id=br.com.app.divam&hl=pt_BR). São telas de divulgação, com montagem; tratar como só anunciada.
- **Avaliações na loja:** elogios ao preço e ao suporte; a queixa mais útil (10 votos) é de profissional que não apareceu duas vezes e suporte que levou 20 minutos.
- **Não deu para ver:** o painel do profissional, a tela de resumo da IA, a sala de vídeo, os toques do agendamento. Nada a medir de fluxo.
- **Comparação com o `PRODUCT.md`:** quase tudo o que a Divam destaca (painel de faturamento, ranking na busca, gamificação de visibilidade, conversa em bolhas) é o que o Calima rejeita. O que serve: os termos explicam a transcrição em linguagem direta ("sem gravação não significa sem transcrição"), com prazo de guarda e o que o paciente vê. É um bom modelo de transparência.

## Lacunas

- Termos do psicólogo (a aba "Psicólogo" de https://divam.com.br/termos não carregou; só a versão do paciente foi lida inteira).
- Política de privacidade (https://divam.com.br/politica e /policy) não lida.
- Fornecedor da transcrição e da IA: os termos dizem "servidor próprio" e "IA própria", sem nome.
- Página da App Store (iOS) não aberta.
- Sem central de ajuda pública encontrada; sem changelog.
- Preço e plano exatos da IA (páginas se contradizem).

## Vale criar conta?

Não. Para o médico, os planos de psiquiatra estão "Em breve"; o cadastro de psicólogo exige CRP ativo validado. O que falta ver (painel e resumo da IA) não muda as sugestões. Os termos do paciente proíbem "automatizar acesso, extrair dados ou copiar base de Psicólogos sem autorização" (cláusula 22, e) e copiar ou descompilar elementos da plataforma (23.3); os termos do profissional não foram lidos.

## Sugestões geradas

- **S-018** Orientações ao paciente no portal, tiradas da Conduta ditada (nota 6).
- **S-019** Selo "transcrição ligada" na sala do paciente durante a teleconsulta do médico (nota 6).

## Histórico

- 2026-12-09: primeira ficha.
