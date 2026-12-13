---
title: Blink Telemedicina
estudado_em: 2026-12-13
site: https://blinkmed.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Plataforma de telemedicina vendida direto ao paciente, marca da BLV Soluções Ltda (Erechim, RS), com diretor técnico médico identificado no rodapé. Dois modos: **plantão** (fila 24 h, atende o primeiro médico disponível, por vídeo ou só por mensagem) e **consulta agendada** com o médico escolhido, num catálogo de médicos credenciados que definem o próprio preço. Tudo pelo navegador, sem app nas lojas. Receita pela Memed com ICP-Brasil, atestado e pedido de exame vão ao "portal" do paciente. O site diz "+4 mil pacientes atendidos" e nota 4,9 (sem fonte da nota). Concorre com a **teleconsulta avulsa** do lado do paciente do Calima, não com o prontuário.

## Público e preço

- Público: paciente particular que quer "falar com um médico agora" (sintomas comuns, renovar receita, atestado, pedido de exame) e quem quer agendar com especialista.
- Plantão ([página inicial](https://blinkmed.com.br/) e [médico online 24 h](https://blinkmed.com.br/servicos/medico-online-24-horas), 13/12/2026): **1ª consulta R$ 38,90** com o cupom BLINK38 (automático, a qualquer hora); depois **avulsa R$ 48,90**, com **acréscimo de madrugada** entre 22 h e 7 h (valor não público, "mostrado antes do pagamento").
- **Blink Infinity R$ 98,90/mês**, no cartão, sem fidelidade: plantão "ilimitado" com espera progressiva entre as consultas grátis (24 h, 3, 7 e 14 dias, até cinco no mês); antecipar sai com 10% de desconto. Renovação de receita comum entra; controle especial paga à parte ([guia de preços](https://blinkmed.com.br/noticias/guias/quanto-custa-consulta-medica-online), publicado em 12/12/2026; [renovar receita](https://blinkmed.com.br/servicos/renovar-receita-online), 13/12/2026).
- Agendada: preço por médico, "a partir de R$ 90" em psiquiatria; perfis vistos a R$ 90, R$ 130, R$ 148,90 e R$ 150 ([psiquiatria](https://blinkmed.com.br/especialidades/psiquiatria), 13/12/2026).
- Receita de controle especial (azul B e amarela A, segundo a página inicial): acréscimo não público, só médicos "habilitados".
- Pagamento: Pix ou cartão pela Pagar.me, antes da consulta.
- O guia de preços da própria Blink lista 22 serviços em 12/12/2026, de R$ 29,60 (Octa Health) a R$ 100 (ZapVida); valores lidos por ela, não conferidos aqui.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Plantão em fila 24 h | O paciente entra na fila e o próximo médico disponível assume; tempo varia com a demanda | só anunciada | [médico online 24 h](https://blinkmed.com.br/servicos/medico-online-24-horas), 13/12/2026 | tem em parte: sala de espera do link fixo e da avulsa com o médico da casa (`server/lib/sala-espera.js`, `public/js/portal/portal-espera.js`); não há fila entre vários médicos. Não entra: plantão com médico qualquer é outro modelo de negócio, fora do `PRODUCT.md` |
| Consulta inteira por mensagem | O paciente escolhe vídeo ou só texto, com envio de foto e arquivo no chat | só anunciada ("simulação ilustrativa") | [página inicial](https://blinkmed.com.br/), 13/12/2026 | não tem chat na sala (`public/js/tele/tele-rtc.js` sem canal de texto); foto cifrada do paciente tem (`public/js/tele/tele-fotos.js`, `public/js/portal/portal-foto.js`). Evidência acrescentada à S-017, sem mudar a nota |
| Catálogo de médicos com perfil público | Página por médico com foto, CRM, formação, mini-apresentação, nota e avaliações, preço e calendário de dia e horário | vista em tela (página pública do próprio produto; print abaixo) | [perfil de médica](https://blinkmed.com.br/d/f9901aae-b9b4-4cf4-8586-da4dc5db5339/psiquiatria), 13/12/2026 | tem em parte: o médico já tem foto de perfil (`avatar` em `server/lib/db.js`), mas ela só vai aos colegas na passagem de plantão (`server/routes/handovers.js`); o seletor do portal mostra só nome e conselho (`public/js/portal/portal-medicos.js`, `server/lib/catalogo-medicos.js`); especialidade e valor na lista ficaram fora por decisão (`docs/superpowers/specs/2026-10-07-paciente-varios-medicos-fase3-design.md`, seção 11). Foto e apresentação: **S-025** |
| Avaliação dos médicos por paciente | Nota de 0 a 5 e depoimentos no perfil | vista em tela | mesmo perfil | não tem; não entra: nota pública de médico é gamificação, que o `PRODUCT.md` rejeita, e depoimento de paciente esbarra na publicidade médica (Res. CFM 2.336/2023), a conferir |
| Receita digital, atestado e pedido de exame no portal | Médico assina com ICP-Brasil (Memed); documento aparece no portal "na hora"; quem recebe o atestado pode conferir a autenticidade | só anunciada | [página inicial](https://blinkmed.com.br/) e [atestado](https://blinkmed.com.br/servicos/atestado-medico-online), 13/12/2026 | tem: documentos vão ao portal (`public/js/documentos-paciente-ui.js`, `public/js/portal/portal-documentos.js`); PDF preparado para o VALIDAR do ITI (`public/js/pdf-iti.js`); assinatura no VIDaaS, fora do app |
| Receituário azul (B) e amarelo (A) na teleconsulta | "Com médicos habilitados", com acréscimo | só anunciada | [página inicial](https://blinkmed.com.br/), 13/12/2026 | não entra: só anunciado, e a regra de notificação A e B digital é dúvida regulatória; o C1 digital pelo SNCR já está nas pendências (Lote 2) |
| Renovação de receita como serviço | Página própria; o médico decide se renova; no Infinity a comum não paga | só anunciada | [renovar receita](https://blinkmed.com.br/servicos/renovar-receita-online), 13/12/2026 | tem: card "Sua receita está perto de vencer?" no portal (`public/js/portal/portal-avisos.js`) |
| Aviso de emergência e CVV | "Quando não usar" com 192; na psiquiatria, 188 (CVV) | só anunciada | [médico online 24 h](https://blinkmed.com.br/servicos/medico-online-24-horas) e [psiquiatria](https://blinkmed.com.br/especialidades/psiquiatria), 13/12/2026 | tem: `avisoUrgencia` no agendamento e nas consultas (`public/js/portal/portal-agendar.js`) e 188 no card de saúde mental (`public/js/portal/portal-avisos.js`) |
| Entrar pelo WhatsApp, código ou e-mail | Login do portal com três abas (WhatsApp + senha, código, e-mail) | vista em tela (tela de login pública; print abaixo) | [portal do paciente](https://blinkmed.com.br/paciente), 13/12/2026 | tem em parte: e-mail e senha (`public/js/portal/portal-auth.js`). Não entra: a senha do paciente deriva a chave que abre os documentos cifrados; login só por código quebraria esse desenho (invariante 2 do `CLAUDE.md` do calima) |
| Assinatura mensal do paciente (Infinity) | R$ 98,90 com espera progressiva entre consultas | só anunciada | [guia de preços](https://blinkmed.com.br/noticias/guias/quanto-custa-consulta-medica-online), 12/12/2026 | não tem: o plano mensal do paciente está desligado (decisão de produto); não vira sugestão |
| Páginas por sintoma e especialidade (SEO) | 15 páginas de sintoma e 9 de especialidade, cada uma com "quando procurar" e "quando não usar" | só anunciada | [mapa do site](https://blinkmed.com.br/sintomas), 13/12/2026 | fora do escopo de produto (marketing do site) |

## Design e estrutura

- **Página de venda:** muito bem feita para o celular: preço e botão grande no topo, quatro passos, seletor "o que você está sentindo" que muda o texto, emergência destacada, FAQ curto. Vídeo de pessoa no sofá e animações em loop (aura, brilho no botão). É página de venda: não prova o app.
- **Telas reais vistas:** (1) login do portal, com abas grandes (WhatsApp, Código, Email), campo de telefone com máscara e "Esqueci minha senha"; (2) perfil público da médica: cartão com foto, CRM, nota, mini-bio recolhida em "Ver mais", bloco verde com preço e "Receita e atestado inclusos", calendário em dois passos (dia → horário) e estado vazio claro ("Nenhum horário disponível no momento. Tente novamente mais tarde ou escolha outro profissional", com ícone). Prints: [perfil no celular](https://agente.cassiogon.tech/prints/108a3967401b6c0436bd0397ca8c2500.jpg), [login no celular](https://agente.cassiogon.tech/prints/8651b525153558c92b1b8bed7321ba9e.jpg), [página inicial no celular](https://agente.cassiogon.tech/prints/ee8b545697dc90b761b308924ea0b17f.jpg).
- **Toques:** agendar mostra 2 passos na tela (dia, horário) antes do cadastro e do pagamento; o plantão diz "cadastro em menos de 2 minutos", "conte o que está sentindo e pague", mas a tela da fila e da consulta não deu para ver.
- **Comparado ao `DESIGN.md`/`PRODUCT.md`:** o estado vazio do calendário e a separação dia/horário são bons e cabem no portal do Calima. As estrelas e depoimentos são o oposto do que o Calima quer (gamificação). O cartão do médico com foto e texto curto ajuda o paciente a confiar antes de pagar, sem cara de ERP.

## Lacunas

- Termos de uso e política de privacidade: o link do rodapé é um botão que só abre por JavaScript; `/termos` e `/termos-de-uso` dão 404. Não foi possível ler os termos.
- Tela da fila, sala de vídeo, chat, portal logado e documentos: atrás de login.
- Valor do acréscimo de madrugada e do controle especial: não públicos.
- Não há app nas lojas (o site diz "sem aplicativo"); não há central de ajuda pública.
- Origem da nota 4,9 não informada. O Reclame AQUI dá 2 de 5 escudos no detector de site (04/11/2026), sem indício de golpe ([Reclame AQUI](https://www.reclameaqui.com.br/detector-site-confiavel/blinkmed.com.br)).
- `/sobre` redireciona para a página inicial.

## Vale criar conta?

Não. O que interessa ao Calima (preço, fluxo de agendar e perfil do médico) está público; o resto é a experiência de quem paga uma consulta, e a conta pede WhatsApp, e o uso real pede pagamento por Pix ou cartão. Os termos não puderam ser lidos.

## Histórico

- 2026-12-13: ficha criada (entrou no vigia hoje pela teleconsulta avulsa a R$ 48,90).
