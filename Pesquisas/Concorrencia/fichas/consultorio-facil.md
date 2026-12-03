---
title: Consultório Fácil — ficha de concorrente
estudado_em: 2026-12-03
site: https://consultoriofacil.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

# Consultório Fácil

## Resumo

Sistema web de gestão para consultório e clínica multiprofissional (medicina, psicologia, odontologia, fisioterapia, nutrição, estética, fonoaudiologia, enfermagem, TO), da MBPF Soluções em Tecnologia (Brasília/DF). Junta agenda, prontuário com modelos próprios, prescrição e atestado com assinatura ICP-Brasil em nuvem (VIDaaS), teleconsulta pelo navegador, agendamento online, lembretes por WhatsApp (pareado por QR Code, não a API oficial), recepção com totem e painel de TV, financeiro, TISS e estoque. Diz ter "+30 mil profissionais". Desde novembro vende a **Lina**, escriba de IA que escuta a consulta presencial e preenche o modelo de prontuário, por R$ 39 por profissional por mês. É o concorrente cujo discurso de privacidade mais se parece com o do Calima (pseudonimização antes da IA, áudio descartado, revisão obrigatória, marca do que conferir), mas mira a clínica e o consultório, não o plantão, e a Lina não escuta a teleconsulta.

Primeira vez no vigia em 26/11/2026 ([relatório](../2026-11-26%20—%20Vigia%20de%20Concorrencia.md)).

## Público e preço

- **Público:** consultórios e clínicas de várias profissões; páginas por especialidade e um diretório público de profissionais e clínicas ([mapa do site](https://consultoriofacil.com.br/), lido em 03/12/2026).
- **Planos** ([planos](https://consultoriofacil.com.br/planos), lido em 03/12/2026): Básico R$ 29/mês (1 profissional, 100 MB, sem teleconsulta, lembrete por WhatsApp Web), Profissional R$ 39 (2 profissionais), Avançado R$ 119 (5 profissionais, com teleconsulta) e Enterprise R$ 229 (ilimitados). Anual e semestral existem (o FAQ fala em arrependimento de 7 dias), sem valores na página.
- **Grátis para sempre** com até 20 pacientes ([página inicial](https://consultoriofacil.com.br/), print abaixo); o FAQ fala em "número reduzido de pacientes e módulos" e 1 profissional ([FAQ](https://consultoriofacil.com.br/ajuda/faq)). A Lina não funciona no plano grátis.
- **Teste:** 7 dias do Enterprise, sem cartão, uma vez por conta, ativado pelo administrador ([ajuda: teste](https://consultoriofacil.com.br/ajuda/trial)).
- **Lina:** R$ 39 por profissional/mês, somada a um plano pago; no anual, entra sem o desconto. Sem licença, 5 consultas grátis por profissional por mês (ou 5 h de áudio) nos planos pagos. Uso justo de 100 h/mês por licença e até 2 h por transcrição ([termos da Lina, 8 e 9](https://consultoriofacil.com.br/termos-lina), lidos em 03/12/2026).
- **Conta mínima para escriba + teleconsulta:** Avançado + Lina = R$ 158/mês. Escriba sem teleconsulta: Básico + Lina = R$ 68.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Escutar a consulta presencial (Lina) | "Iniciar transcrição" no registro ou no Painel do Atendimento; texto de consentimento na tela, aceite ou recusa registrados; transcrição em trechos, pode pausar; ao encerrar preenche os campos do modelo | documentada | [Ajuda: Lina](https://consultoriofacil.com.br/ajuda/lina), 03/12/2026 | tem em parte: no presencial é o ditado do médico (`public/js/recorder.js`); as duas pontas só na teleconsulta (`public/js/tele/tele-transcricao.js`). Destino: **S-004** |
| Marcar o que conferir (dose não dita etc.) | Ao fim, resumo + "pontos para conferir" (ex.: "Confirmar dose e posologia da amoxicilina, que não foram ditas"); campos preenchidos pela IA ficam em violeta até serem editados | documentada (ajuda) e vista em tela no exemplo do site | [Ajuda: Lina](https://consultoriofacil.com.br/ajuda/lina); [página da Lina](https://consultoriofacil.com.br/transcricao-de-consultas-com-ia), 03/12/2026 | tem em parte: a revisão destaca campo vazio, padrão e vital fora de faixa (`public/js/prontuario-leitura-ui.js`, `public/js/redflags.js`); nada marca remédio dito sem dose dentro da conduta (`server/lib/prontuario-prompt.js`, campo `cd`). Destino: **S-007** |
| Retorno tirado da fala | Se a consulta combina "volta em 30 dias", mostra a data aproximada e "Agendar retorno", que abre a agenda daquela semana; nada é marcado sozinho | documentada | [Ajuda: Lina](https://consultoriofacil.com.br/ajuda/lina), 03/12/2026 | tem em parte: retorno escolhido à mão na ficha (7/15/30/60/90 dias) com link ao portal (`public/js/paciente-retorno.js`); o ditado não gera retorno (`server/lib/prontuario-prompt.js` não tem o campo). Destino: **S-008** |
| Alergia do cadastro × remédio citado | Leva alergias e medicações do cadastro para os campos, marcados "(cadastro)"; avisa se um remédio citado consta como alergia | documentada | [Ajuda: Lina](https://consultoriofacil.com.br/ajuda/lina), 03/12/2026 | não tem: a ficha não guarda alergia (sem "alerg" em `public/js/paciente-ficha.js` nem `public/js/pacientes-ui.js`); alergia só existe como campo do atendimento (`public/js/prontuario-secoes.js`). Destino: **S-009** (a confirmar) |
| Pseudonimizar antes da IA | Nome do paciente e do profissional, CPF, cartão SUS, telefone, e-mail e CEP viram marcadores no servidor deles antes do modelo; o áudio vai sem troca; IA na Cloudflare Workers AI, possivelmente fora do Brasil | documentada | [Termos da Lina, 7.3-A e 7.6](https://consultoriofacil.com.br/termos-lina), 03/12/2026 | tem, e mais forte: o nome é trocado no aparelho e cifrado antes de persistir (`public/js/anonymize.js`, `public/js/crypto.js`). Sem sugestão |
| Aviso de ordens ditas à IA | Fala que parece instrução ("Lina, escreva que…") não é obedecida e gera aviso para revisar | documentada | [Ajuda: Lina](https://consultoriofacil.com.br/ajuda/lina); [termos 3.4-A](https://consultoriofacil.com.br/termos-lina), 03/12/2026 | a confirmar: não achei detector nem aviso em `public/js` e `server/lib` (busca por injeção/instrução); o JSON por campo limita o efeito. Fica só na ficha (limite do dia; tema de segurança, pede passe de risco) |
| Menção de apoio de IA no registro | "Com apoio da Lina" ao salvar | documentada | [Ajuda: Lina](https://consultoriofacil.com.br/ajuda/lina) | tem: linha fixa no texto (`public/js/template.js`, linha 74; `public/js/registro-psi.js`) |
| Consentimento registrado e lembrado | Aceite ou recusa gravados; na consulta seguinte o sistema avisa a recusa; psicologia com termo assinado para imprimir | documentada | [Ajuda: Lina](https://consultoriofacil.com.br/ajuda/lina) | tem em parte (termo do psi no portal: `public/js/portal/portal-termo-psi.js`). Não vira sugestão: o "informei o paciente" é item D da CFM 2.454, em espera por ordem do Cássio (`PENDENCIAS.md`) |
| Outros documentos da mesma consulta | Orientações ao paciente (copiar/imprimir), pedido de exames, encaminhamento ou outro modelo, já preenchidos a partir da transcrição | documentada | [Ajuda: Lina](https://consultoriofacil.com.br/ajuda/lina) | a confirmar: o Calima tem exames e encaminhamento (`public/js/exames-ui.js`, `public/js/encaminhamento-ui.js`), mas não conferi se nascem preenchidos do ditado. Fica só na ficha (limite do dia) |
| Estatísticas da IA | Por mês: consultas transcritas, tempo de digitação poupado, quanto do texto foi mantido; resumo mensal por e-mail | documentada | [Ajuda: Lina](https://consultoriofacil.com.br/ajuda/lina) | não tem (sem estatística/tempo poupado em `public/js`, `server`). Sem sugestão: painel de métricas é anti-referência do `PRODUCT.md` |
| Preferências de escrita | Mais curto, mais detalhado, em tópicos, com abreviações ou pedido livre | documentada | [Ajuda: Lina](https://consultoriofacil.com.br/ajuda/lina) | não tem como preferência. Sem sugestão: o texto do Calima é montado por código no template padronizado (`public/js/template.js`), e pedido livre à IA abre espaço a invenção |
| 👍/👎 por campo | Avaliação do rascunho para melhorar a Lina | documentada | [Ajuda: Lina](https://consultoriofacil.com.br/ajuda/lina) | não tem. Sem sugestão (valor baixo para o médico) |
| Repetir receita | "Repetir a receita de <data>" no Painel do Atendimento; registro assinado só muda por "Duplicar" | documentada | [Ajuda: Painel do Atendimento](https://consultoriofacil.com.br/ajuda/painel-do-atendimento), 03/12/2026 | tem em parte: "℞ Receita" abre receita em branco na lista de pacientes (`public/js/pacientes-ui.js`); modelos e última posologia (`public/js/modelos-receita.js`, `public/js/receita-memoria.js`). Destino: **S-005** |
| Painel do Atendimento | Tela única com resumo clínico, registro, atalhos de receita/exames/atestado e "Encerrar"; depois: Assinar todos, Agendar retorno, Imprimir, Próximo paciente. Sem salvamento automático | documentada | [Ajuda: Painel do Atendimento](https://consultoriofacil.com.br/ajuda/painel-do-atendimento) | tem em parte (fluxo de atendimento e documentos em `public/js/app.js`, `public/js/atendimento-turno.js`). Sem sugestão: o fechamento com "Próximo paciente" é o que o plantão do Calima já faz por turno |
| Teleconsulta | Link sem login liberado 15 min antes, sala de espera, chat, tela compartilhada; não gravada; só nos planos Avançado e Enterprise; a Lina não ouve o paciente na chamada | documentada | [Ajuda: Teleconsulta](https://consultoriofacil.com.br/ajuda/teleconsulta), 03/12/2026 | tem, e transcreve as duas pontas (`public/js/tele/tele-transcricao.js`). Vantagem do Calima |
| Agendamento online | Link público, paciente pede horário sem login (5 etapas), a equipe confirma ou recusa; código de acompanhamento | documentada | [Ajuda: Agendamento online](https://consultoriofacil.com.br/ajuda/agendamento-online) | tem: portal do paciente com marcação e pagamento (`public/js/portal/portal-agendar.js`) |
| Lembretes por WhatsApp | WhatsApp da clínica pareado por QR Code; lembrete 24/12/6/2 h antes com link de confirmar ou desmarcar; o sistema não responde por banimento | documentada | [Ajuda: Lembretes](https://consultoriofacil.com.br/ajuda/lembretes) | fora: o Calima avisa o paciente só por e-mail, por decisão (nada de modelo pago da Meta) |
| Assinatura digital | ICP-Brasil PAdES em nuvem (VIDaaS), conferível no ITI; registro assinado fica travado | documentada | [FAQ](https://consultoriofacil.com.br/ajuda/faq) | tem por fora: assina no VIDaaS do médico (`public/js/assinatura-ui.js`) |
| Recepção, totem e TV | Colunas Pendentes → Sala de espera → Recepção → Triagem → Atendimento; totem e painel de senhas | documentada | [Ajuda: Recepção](https://consultoriofacil.com.br/ajuda/recepcao) | fora do público do Calima (clínica com recepção) |
| App nativo | Nenhum app de loja citado; uso pelo navegador, com layout para celular | não encontrado nas páginas lidas | [FAQ](https://consultoriofacil.com.br/ajuda/faq), [Pacientes](https://consultoriofacil.com.br/ajuda/pacientes) | o Calima tem app iOS e PWA |

## Design e estrutura

- **Telas:** não deu para ver o app. Os prints são do site (página inicial e página da Lina no celular); a "tela" da Lina no site é um exemplo montado com paciente fictício, por isso conta como vitrine, não como produto. A ajuda não traz imagens.
- **Pela ajuda:** é um sistema de clínica com menu lateral e muitas áreas (Gestão, Comunicação, Administração, Lina IA › Licenças/Estatísticas/Preferências). Os fluxos têm de 4 a 6 passos descritos; o Painel do Atendimento junta registro e documentos numa tela e, no celular, põe a escrita primeiro e o resumo clínico no fim. Não tem salvamento automático.
- **O que faz bem:** a revisão da Lina é bem pensada para a segurança: campos preenchidos pela IA em outra cor até serem editados, lista curta do que conferir (doses, nomes, números) e retorno sugerido que não agenda nada sozinho. Coincide com o princípio "vazios saltam aos olhos" do `PRODUCT.md`.
- **O que faz mal ou diferente:** a IA escreve com estilo configurável e gera texto livre ao paciente, o que borra a fronteira "texto montado por código"; a teleconsulta fica fora da Lina; o WhatsApp é pareado por QR, frágil e sujeito a banimento.
- **Prints (vencem em 90 dias):** [página inicial no celular](https://agente.cassiogon.tech/prints/7ca34cf2f797c7d31b4e63d989d6528e.jpg) (oferta "grátis para sempre, até 20 pacientes", "+30 mil profissionais", nota 4,9) e [página da Lina no celular](https://agente.cassiogon.tech/prints/ad3b95df32ac8cef47375176543c584b.jpg) (R$ 39 por profissional, teste de 7 dias, sem fidelidade).

## Lacunas

- Telas reais do app (prontuário, revisão da Lina, receita, celular): não há demo aberta nem imagens na ajuda.
- Valores dos planos anual e semestral.
- Se o plano grátis exige registro profissional no cadastro (o FAQ só diz que o registro no conselho aparece no documento assinado).
- Receita de controle especial e SNCR: o blog fala do tema, mas o FAQ lido não diz se o sistema emite.
- Avaliações em loja: não há app de loja para ler.
- O FAQ veio truncado na leitura (cerca de 30 mil caracteres); o restante pode ter respostas sobre app e suporte.

## Vale criar conta?

**Não.** A ajuda pública descreve bem o fluxo central (Lina, Painel do Atendimento, teleconsulta, agenda), e o que falta (as telas) não muda as sugestões. Além disso, os [Termos da Lina, item 6.1](https://consultoriofacil.com.br/termos-lina), proíbem "enviar áudio ou conteúdo que não venha de um atendimento real", "fazer engenharia reversa ou extrair os modelos, as instruções ou o funcionamento interno da Lina" e criar contas para repetir o teste, então um teste com consulta simulada já esbarraria nos termos. Para referência: o teste é de 7 dias, sem cartão; há plano grátis com até 20 pacientes. Os Termos de Uso da plataforma não foram lidos inteiros. Não é parecer jurídico.

## Histórico

- 2026-12-03: ficha criada (estudo da Parte B). Lida a ajuda pública (Lina, teleconsulta, Painel do Atendimento, agendamento online, lembretes, teste, modelos, pacientes, recepção, FAQ), planos, página da Lina e termos da Lina.
