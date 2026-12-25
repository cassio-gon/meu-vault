---
title: Plugmed
estudado_em: 2026-12-25
site: https://plugmed.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Prontuário eletrônico na nuvem com agenda, teleconsulta integrada, receita e atestado assinados em ICP-Brasil, confirmação de consulta por WhatsApp, "diagnóstico por IA" e marketing para Instagram com IA. CNPJ 56.266.607/0001-72, suporte com DDD 21. Criado em 2020 a pedido de uma dermatologista (página "Sobre"). Atende médico, psicólogo, psicanalista, enfermeiro, fisioterapeuta, dentista e nutricionista, cada um com o número do conselho no cadastro. Roda no navegador e tem app Android pequeno (10+ downloads, 7 avaliações, nota 5,0). Integrou-se ao SNCR da Anvisa (RDC 1.000/2025) em outubro de 2026. Nas páginas lidas não aparece transcrição nem ditado por voz: a IA é de sugestão de diagnóstico.

## Público e preço

Lido em 25/12/2026 em [plugmed.com.br/planos](https://plugmed.com.br/planos):

- **Residente:** R$ 0, sem cartão. Agenda e pacientes ilimitados, até 10 registros de atendimento por mês, receita e atestado por SMS ou e-mail.
- **Profissional:** o cartão do plano diz **R$ 29,99**/profissional/mês; o texto, o comparativo e o FAQ da mesma página dizem **R$ 39,99**. Atendimentos e teleconsultas ilimitados, documentos e avisos por WhatsApp, secretárias ilimitadas, receituário personalizado, "diagnóstico com IA ilimitado", marketing no Instagram por IA, pedido de avaliação no Google, importação e exportação de dados, suporte prioritário.
- **Clínica:** R$ 69,99/profissional/mês. Acrescenta mural de recados e chat interno (e uma linha contraditória: "(em breve) até 10 consultas de IA por mês").

Público: profissional autônomo e consultório pequeno de várias profissões. Não fala em plantão.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Plano grátis | 10 registros de atendimento por mês, sem cartão, sem prazo | só anunciada | [planos](https://plugmed.com.br/planos), 25/12/2026 | tem em parte: teste de 7 dias com limite diário, não plano grátis permanente (`server/lib/planos.js`) |
| Cadastro multiprofissão | Perfil (médico, psicólogo, psicanalista, enfermeiro, fisioterapeuta, dentista, nutricionista, secretária), especialidade e número do conselho com UF | vista em tela (formulário público de cadastro) | [cadastro](https://app.plugmed.com.br/registrar), 25/12/2026 | tem em parte: conta aberta só para médico; psicologia em piloto (`public/js/profissoes.js`) |
| Agenda com confirmação na véspera | Pedido de confirmação por WhatsApp na manhã anterior; quem confirma fica confirmado, quem não confirma vai para o WhatsApp do consultório | documentada (tutorial) | [tutoriais](https://plugmed.com.br/tutoriais), 25/12/2026 | tem em parte: agenda e lembrete por e-mail (`public/js/agenda-ui.js`, `server/emails/consulta-paciente-lembrete.html`); por regra, aviso ao paciente só por e-mail. Lembrete de véspera e confirmação já estão nas pendências (frente 2) |
| Modelo de prontuário próprio | Editor com "Elementos do Prontuário" (ficha) e "Elementos do Atendimento" (consulta), botão "Adicionar Elemento" | vista em tela (Google Play e site) | [Google Play](https://play.google.com/store/apps/details?id=br.com.plugmed&hl=pt-BR) e [recursos](https://plugmed.com.br/recursos), 25/12/2026 | tem em parte: modelos por profissão definidos em código (`public/js/template.js`, `public/js/profissoes.js`); templates por especialidade já estão nas pendências (Lote 3, 20/09/2026) |
| Registro do atendimento | Histórico, queixa, evolução e conduta digitados; anexos; sugestões de diagnóstico | documentada (tutorial) | [tutoriais](https://plugmed.com.br/tutoriais), 25/12/2026 | tem, por voz: ditado e IA por campo (`public/js/template.js`) |
| Ditado ou transcrição | Não encontrado nas páginas lidas (início, recursos, planos, tutoriais, notícias, Google Play) | — | 25/12/2026 | tem (ditado; teleconsulta transcrita em `public/js/tele/tele-transcricao.js`) |
| Diagnóstico por IA | Botão "Sugestões de Diagnóstico" lista possíveis diagnósticos a partir de queixa e antecedentes; o médico adiciona ao prontuário; diz não enviar dado que identifique o paciente | documentada (passo a passo) | [diagnóstico por IA](https://plugmed.com.br/recursos-diagnostico-ia), 25/12/2026 | não tem, de propósito: a Sugestão IA saiu em 30/09/2026 (Apple tratou como software de diagnóstico, exigiria Anvisa). Não entra como sugestão |
| Anexos no prontuário | Fotos, exames, laudos e PDFs no atendimento, com histórico pesquisável | documentada (tutorial) | [tutoriais](https://plugmed.com.br/tutoriais), 25/12/2026 | tem em parte: só envio ao portal com conta vinculada (`public/js/documentos-paciente-ui.js`) → **S-011** (evidência acrescentada) |
| Receita e atestado assinados | Modelos com nome, logo e marca d'água; assinatura VIDaaS, SafeID ou A1 dentro do sistema; "Opções → Emitir Prescrição" | vista em tela (Google Play: atestado com menu Ver, Assinar, Enviar, Enviar por WhatsApp, Copiar link) | [Google Play](https://play.google.com/store/apps/details?id=br.com.plugmed&hl=pt-BR), [tutoriais](https://plugmed.com.br/tutoriais), 25/12/2026 | tem em parte: receita, atestado e outros documentos em PDF; assinatura no assinador do médico, fora do app (`public/js/receita-assinar.js`) |
| Receita controlada digital (SNCR) | Integração ao SNCR da Anvisa uma semana após 30/09/2026 | só anunciada (notícia própria) | [notícia, 07/10/2026](https://plugmed.com.br/noticias/9/2026/10/7/prescricao-digital-plugmed-integra-a-anvisa-adapta-RDC-1000-2025) | não tem: o próprio código diz que o Calima não é ligado ao SNCR (`public/js/receita-c1-texto.js`, linha 6). **Já está nas pendências** (C1 digital exige SNCR) |
| Documento enviado ao paciente | Por WhatsApp, SMS ou e-mail, ou link copiado | vista em tela (Google Play) | [Google Play](https://play.google.com/store/apps/details?id=br.com.plugmed&hl=pt-BR), 25/12/2026 | tem em parte: portal cifrado para o paciente com conta (`public/js/documentos-paciente-ui.js`) e folha de compartilhar do aparelho para o PDF (`public/js/export.js`, `podeCompartilhar`). Fora: o envio em claro por link contraria a cifra ponta a ponta |
| Teleconsulta integrada | Vídeo dentro do prontuário, registrando ao mesmo tempo | só anunciada (foto do site parece montagem) | [notícia, 27/03/2026](https://plugmed.com.br/noticias/6/2026/3/27/teleconsulta-integrada-plugmed) | tem (`public/js/tele/`) |
| Secretárias ilimitadas | Acesso de secretária no Profissional | só anunciada | [planos](https://plugmed.com.br/planos), 25/12/2026 | a confirmar (não achei papel de secretária humana em `server/routes/`). Fora: só anunciada e puxa para clínica |
| Pedido de avaliação no Google | Envia ao paciente, por WhatsApp, SMS ou e-mail, o pedido de avaliação | só anunciada | [recursos](https://plugmed.com.br/recursos), 25/12/2026 | a confirmar. Fora: só anunciada, marketing de consultório |
| Marketing para Instagram com IA | Artes, legendas e publicação agendada | só anunciada | [recursos](https://plugmed.com.br/recursos), 25/12/2026 | fora do escopo do produto |
| Importação e exportação | "Completa" no Profissional | só anunciada | [planos](https://plugmed.com.br/planos), 25/12/2026 | exporta CSV, não importa (`public/js/pacientes-export.js`) → **S-032** (evidência acrescentada) |
| CID-11 público | Centenas de páginas de CID-11 em pt-BR no site (SEO) | vista no site | [CID-11](https://plugmed.com.br/cid11), 25/12/2026 | — (conteúdo, não função) |

## Design e estrutura

- **Telas reais vistas:** formulário de cadastro (público) e prints da Google Play (21 telas, montadas em moldura de celular com texto de venda; o conteúdo dentro do aparelho parece tela real). O editor de modelo de prontuário aparece também no site, em tamanho de computador ([print](https://agente.cassiogon.tech/prints/a90de932148d8062915b5950855ec50d.jpg)).
- **Uso e navegação no celular:** barra inferior com seis ícones (início, pacientes, agenda, prontuário, calendário, configurações) ([print da loja](https://agente.cassiogon.tech/prints/cb48fdd4e82d9dc19c398532c2f719f3.jpg)). O atestado é um formulário curto (paciente, consultório, CID, dias) e as ações ficam num menu "Opções" no rodapé: ver, assinar, enviar, enviar por WhatsApp, copiar link ([print da loja](https://agente.cassiogon.tech/prints/dd953abb0cd5dcbfffc8f95349411376.jpg)). Esconder "Assinar" e "Enviar" num menu custa um toque a mais; o tutorial confirma o fluxo salvar → Opções → Emitir → escolher envio → enviar (5 passos).
- **Organização:** formulários brancos com rótulo em cima e botões roxos; o editor de modelo é uma lista de campos de texto que o médico monta. Simples, mas é o "prontuário configurável" de ERP: o trabalho de montar o modelo fica com o médico.
- **Primeiro uso:** 4 passos com vídeo (certificado, consultório, pacientes, atendimento). Pedir o certificado digital como primeiro passo é uma barreira antes de qualquer atendimento.
- **Não deu para ver:** estado vazio, revisão, erros, teleconsulta e a tela de sugestão de diagnóstico de verdade.
- **Comparação com o Calima:** o Calima já evita o que a Plugmed tem de ERP (montar modelo à mão, menus de opções); a única ideia de tela aproveitável é deixar a ação principal do documento (assinar/enviar) à vista, sem menu; não conferi hoje como o Calima faz isso, então fica sem sugestão.

## Lacunas

- Termos de uso e política de privacidade: no cadastro, os links abrem "#" (provavelmente janela por JavaScript); não consegui ler.
- Não há central de ajuda em texto além dos tutoriais (vídeos do YouTube não abertos), nem changelog além de 9 notícias.
- Preço do Profissional: R$ 29,99 ou R$ 39,99 (a página diz os dois).
- Sem app na App Store encontrado; avaliações da Google Play não lidas (só 7).
- Como funciona a "Sugestão de diagnóstico" (modelo, base) e o que exatamente sai do aparelho.

## Vale criar conta?

Não. O material público já mostra o essencial (plano grátis, documentos, agenda), e a parte que mais interessaria, a IA, é a sugestão de diagnóstico que o Calima não pode ter. Não há escriba para comparar. Para registro: o cadastro não pede cartão, mas exige CPF e número do conselho; os termos não puderam ser lidos.

## Histórico

- 2026-12-25: primeira ficha (nova no vigia hoje). Nenhuma sugestão nova; evidência acrescentada em S-011 (nota 6 → 7) e S-032 (sem mudar a nota).
