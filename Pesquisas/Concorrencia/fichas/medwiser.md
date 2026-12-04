---
title: MedWiser — ficha de concorrente
estudado_em: 2026-12-04
site: https://www.medwiser.app/
cobertura: parcial
area: Concorrencia
source: routine
---

# MedWiser

## Resumo

Escriba de IA para médico, da Zennex (empresa individual de Campo Mourão/PR, CNPJ 54.781.147/0001-95). Grava a consulta inteira, transcreve, gera anamnese, SOAP e documentos (prescrição, atestado, pedido de exames, encaminhamento, resumo para o paciente), recebe foto ou PDF de exame e se vende como "plataforma agêntica": alertas de dose, interação e achados de exame, chat clínico com o histórico do paciente e perfil do paciente atualizado pela IA. Web + app Android (5+ downloads na Play Store); o site e os termos falam em app iOS, mas não o achei na App Store. Os próprios termos dizem que **não é prontuário eletrônico, nem dispositivo médico (SaMD), nem telessaúde**: o médico copia o texto para o prontuário oficial. Sem teleconsulta, agenda ou portal do paciente. Plano único de R$ 199/mês, 4 vezes o Calima.

Primeira vez no vigia em 29/11/2026 ([relatório](../2026-11-29%20—%20Vigia%20de%20Concorrencia.md)).

## Público e preço

- **Público:** médico de consultório e quem "atende na rede pública" sem notebook; o site fala ao recém-formado ("você nunca mais decide sozinho") ([página inicial](https://www.medwiser.app/), lida em 04/12/2026).
- **Preço** ([página inicial, Planos](https://www.medwiser.app/#planos), 04/12/2026): plano único, R$ 199/mês no mensal; anual de R$ 2.388 cobrados de uma vez ("economize R$ 360", −13%). Pagamento pela Stripe ([privacidade, seção 7](https://app.medwiser.app/privacy)).
- **Teste:** no site, 7 dias grátis que **exigem escolher plano e cadastrar cartão**, com cobrança automática no fim. Os [termos (seção 6)](https://app.medwiser.app/terms) dizem outra coisa: 30 dias corridos, também com cartão, e um plano "MedWiser Free" com limite mensal. As duas páginas divergem; o site é o que o médico vê ao assinar.
- **Multa:** cancelar o anual antes do fim custa 40% do valor proporcional aos meses restantes ([termos, seção 9](https://app.medwiser.app/terms)).

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Escutar a consulta inteira | Um toque no microfone grava a conversa; ao fim, a transcrição separa a fala do médico ("[Dr.]: Bom dia, João…") e aparece "Transcrição concluída" e "Sincronizado" | vista em tela (capturas 2 a 5 da Play Store) | [Google Play](https://play.google.com/store/apps/details?id=com.zennex.medwiser&hl=pt_BR), 04/12/2026 | tem em parte: no presencial, o ditado do médico (`public/js/recorder.js`, `public/js/app.js`); as duas pontas só na teleconsulta (`public/js/tele/tele-transcricao.js`). Destino: **S-004** (acrescentado o MedWiser) |
| Prontuário e documentos gerados | Da transcrição saem anamnese, SOAP, prescrição, atestado, pedido de exames, resumo para o paciente, encaminhamentos; modelos personalizáveis | documentada (termos, seção 11) e só anunciada no site | [Termos](https://app.medwiser.app/terms); [página inicial](https://www.medwiser.app/), 04/12/2026 | tem: prontuário por campo montado por código (`public/js/template.js`), receita, atestado, exames e encaminhamento (`public/js/receita-ui.js`, `public/js/atestado-ui.js`, `public/js/exames-ui.js`, `public/js/encaminhamento-ui.js`). "Resumo para o paciente" em linguagem leiga: a confirmar (só a pendência do e-mail de fim de consulta, que lista documentos); fica só na ficha até conferir no código |
| Áudio guardado no aparelho até processar | Áudios e anexos pendentes ficam no navegador, ligados à conta, até a transcrição ser confirmada ou o médico descartar; sem expiração; no servidor, o arquivo é apagado depois de processado (ou 1 h após envio sem conclusão) | documentada (política de privacidade, seções 4.3, 6 e 9) | [Privacidade](https://app.medwiser.app/privacy), 04/12/2026 | tem em parte: o último áudio fica só em memória, com "Tentar transcrever de novo" e "ditado-backup" para baixar (`public/js/app.js`, `lastAudioBlob`); fechar a aba ou o app perde o ditado. Destino: **S-010** |
| Foto ou PDF de exame na consulta | Botão de câmera ao lado do microfone; a foto fica ligada à consulta | vista em tela (botão de câmera nas capturas da Play Store) e documentada na descrição da loja | [Google Play](https://play.google.com/store/apps/details?id=com.zennex.medwiser&hl=pt_BR), 04/12/2026 | tem em parte: o médico só sobe arquivo como "Exame" para **enviar ao portal** do paciente, e só se ele tiver conta vinculada (`public/js/documentos-paciente-ui.js`); não há anexo privado no atendimento. Destino: **S-011** |
| IA lê e interpreta o exame | A IA lê o laudo, integra ao prontuário e alerta ("sugere anemia ferropriva") | só anunciada (animação do site) | [Página inicial](https://www.medwiser.app/), 04/12/2026 | não tem, de propósito. Destino: **S-003** (travada; acrescentado o MedWiser) |
| Alertas de dose e interação | "Dosagem perigosa, interação medicamentosa, sugestão de exames complementares" | só anunciada (a imagem do painel de alertas é de divulgação) | [Página inicial, Funcionalidades](https://www.medwiser.app/#funcionalidades), 04/12/2026 | não tem. Destino: **S-006** (a confirmar; acrescentado o MedWiser). Sugestão de exame complementar é apoio à decisão: mesmo motivo da S-003 |
| Chat clínico com o histórico | Conversa com uma IA que conhece o histórico do paciente para "validar condutas" e tirar dúvidas | só anunciada | [Página inicial, Copiloto](https://www.medwiser.app/#copiloto), 04/12/2026 | tem em parte: o atendimento integrado conversa e aponta o que falta no registro, sem validar conduta (`server/lib/atendimento-prompt.js`). Sem sugestão: validar conduta é apoio à decisão (motivo da retirada da "Sugestão IA") |
| Perfil do paciente atualizado pela IA | Depois de cada consulta, a IA muda alergias, medicações e condições na ficha "sem você tocar em nada" | só anunciada (animação do site) | [Página inicial](https://www.medwiser.app/), 04/12/2026 | não tem: a ficha não guarda alergia nem medicação de uso (`public/js/paciente-ficha.js`). Sem sugestão: mudar a ficha sem revisão contraria "o médico é sempre o revisor final" (`PRODUCT.md`); a versão com confirmação já está na S-009 |
| Resumo automático do paciente | Cada consulta atualiza um resumo para ler em "10 segundos" na visita seguinte | só anunciada | [Página inicial](https://www.medwiser.app/), 04/12/2026 | tem em parte: a ficha lista os atendimentos anteriores (`public/js/paciente-ficha.js`); resumo gerado: a confirmar. Fica só na ficha (só anunciada) |
| Entrar com Google ou Apple | Login social no app e na web | vista em tela (captura 1 da Play Store) | [Google Play](https://play.google.com/store/apps/details?id=com.zennex.medwiser&hl=pt_BR); [privacidade, seção 7](https://app.medwiser.app/privacy) | não tem (nada de Google/Apple Sign-In em `public/` e `server/`). Sem sugestão: no Calima a senha deriva a chave que cifra os dados; login social quebraria o "servidor nunca vê a senha" (`CLAUDE.md` do calima, invariante 2) |
| Exclusão de conta com carência | 14 dias para desistir, com faixa "Cancelar exclusão"; depois anonimiza a conta, mas **guarda o conteúdo clínico por 20 anos** | documentada (termos, seção 18; privacidade, seção 12) | [Termos](https://app.medwiser.app/terms); [privacidade](https://app.medwiser.app/privacy), 04/12/2026 | tem em parte: exclusão definitiva e imediata, sem carência (`public/js/auth-ui.js`, linha 857). Sem sugestão (valor baixo) |
| Provedores de IA | Google (Gemini), OpenAI e Anthropic, no Brasil ou no exterior; sem pseudonimização descrita; o próprio MedWiser lembra que o conteúdo retido "pode conter identificações de pacientes" | documentada (privacidade, seções 6 a 8 e 12.5) | [Privacidade](https://app.medwiser.app/privacy), 04/12/2026 | tem, e mais forte: nome trocado no aparelho antes da IA e cifrado antes de persistir (`public/js/anonymize.js`, `public/js/crypto.js`) |
| Teleconsulta, agenda, portal do paciente | Os termos dizem que não é serviço de telessaúde; nenhuma página fala em agenda ou portal | documentada (negativa clara nos termos, seção 3, só para telessaúde) | [Termos](https://app.medwiser.app/terms), 04/12/2026 | tem: teleconsulta por link (`public/js/tele/`), agenda e portal (`public/js/portal/`). Vantagem do Calima |

## Design e estrutura

- **App (vista em tela, 5 capturas da Play Store, Android):** a tela da consulta é quase vazia: título "Consulta – data", um microfone grande no centro de baixo e um botão de câmera pequeno ao lado. Gravando, o botão fica vermelho com quadrado, aparece uma onda e o cronômetro em vermelho no cartão. Ao fim, o texto aparece num cartão com o selo "Sincronizado" e um botão verde de confirmar. São 2 toques para gravar e parar. Bom para o polegar e parecido com a filosofia do Calima. O que não deu para ver: a tela do SOAP, a revisão (como marca o que não foi dito), os documentos e os erros. O app de celular parece só gravar e transcrever; a descrição da loja não fala em prontuário estruturado nele, e o resto mora na web.
- **Login (vista em tela):** Google ou e-mail e senha, com "Esqueceu a senha?" e links de privacidade, termos e suporte no rodapé. Limpo.
- **Site (prints próprios, celular):** cor verde-azulada, título grande "Você estudou medicina. Não digitação." O aviso de cookies cobre metade da primeira tela no celular. O "dashboard" e o painel de alertas do site são montagens de divulgação: não contam como tela.
- **Central de ajuda:** só perguntas sem resposta visível (acordeões que não abrem sem JavaScript) e WhatsApp de suporte em horário comercial.
- **Comparado ao `PRODUCT.md`:** a tela de gravação está no espírito do Calima (um gesto, nada para preencher). O discurso de "copiloto que valida condutas" e o perfil que muda sozinho batem de frente com "o app é uma extensão determinística do julgamento do médico" e "o médico é sempre o revisor final".

Prints: [página inicial no celular](https://agente.cassiogon.tech/prints/9e3e36e8b05fa1354f0a0528cdccaa83.jpg) (título e aviso de cookies cobrindo a tela); [Play, login](https://agente.cassiogon.tech/prints/d478469053571c4a4636c6dcc6e7ad31.jpg); [Play, gravando](https://agente.cassiogon.tech/prints/ea822184c174e5880f70c5e9d59828b3.jpg) (botão vermelho, cronômetro 00:09); [Play, transcrição concluída](https://agente.cassiogon.tech/prints/ac7bbdffd14e78f1de29f9c42b9014e5.jpg) (texto com "[Dr.]:", selo "Sincronizado"). Os links dos prints valem 90 dias; as páginas originais estão nas fontes acima.

## Lacunas

- Respostas da central de ajuda (as perguntas abrem por JavaScript e o leitor não trouxe o texto): como funciona a gravação, onde ficam os dados, quais permissões o iOS usa.
- App iOS: o site e os termos falam nele, mas não achei na App Store (busca por nome e desenvolvedor). Não dá para dizer se a Apple aprovou os alertas clínicos.
- Telas do SOAP, da revisão, dos documentos e do chat: nada público. Não há vídeo de demonstração aberto.
- Avaliações na Play Store: nenhuma visível (5+ downloads). Notas de versão: só "Bem-vindo ao MedWiser" (atualizado em 02/05/2026).
- Divergência de teste (7 dias no site, 30 dias e plano Free nos termos): não resolvida.
- Instagram (@medwiser.app): não aberto.

## Vale criar conta?

Não. O teste exige cartão de crédito (site e termos), e os termos proíbem engenharia reversa e "automações não autorizadas" ([termos, seção 10](https://app.medwiser.app/terms)). O que falta ver (SOAP e revisão) não muda as sugestões de hoje.

## Histórico

- 2026-12-04: ficha criada (cobertura parcial: site, termos, privacidade, central de ajuda sem respostas e 5 telas da Play Store).
