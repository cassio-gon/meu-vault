---
title: EvoluiFácil
estudado_em: 2026-12-06
site: https://www.evoluifacil.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

# EvoluiFácil

## Resumo

App brasileiro (Vitória/ES, empresa Inova Simples) que escreve a **evolução de enfermagem** do plantão com IA. Não usa voz: a enfermeira ou o técnico responde um questionário por toques no celular (o de UTI Adulto tem 47 perguntas), a IA escreve o texto e a pessoa revisa, copia e cola no prontuário do hospital (MV, Tasy, Soul). Não se liga a nenhum sistema. Tem 33 modelos por setor, modelos próprios, rascunho salvo sozinho, busca por iniciais, um "passômetro" que junta as evoluções do turno no fim do plantão e 27 calculadoras de plantão (17 abertas de graça no site). Diz ter 1.234 profissionais e 11.547 evoluções, e mede uma mediana de 6,4 min por evolução em 9.019 evoluções. R$ 29/mês ou R$ 49 por trimestre, pela Hotmart, sem teste grátis (7 dias de garantia). Também vende a hospitais (palestra grátis e modelos sob medida) e dá 10 licenças a faculdades. É o concorrente mais perto do "plantão" do Calima, mas na enfermagem, profissão que o Calima ainda não atende. Cobertura **parcial**: o app roda no navegador, atrás de login, e não foi achado nas lojas; as únicas telas reais são as calculadoras abertas do site.

## Público e preço

- Público: enfermeiros e técnicos de enfermagem de hospital, sobretudo UTI; também saúde da família, obstetrícia, pediatria, home care e APH ([página inicial](https://www.evoluifacil.com.br/) e [modelos](https://www.evoluifacil.com.br/modelos), lidos em 06/12/2026). Os termos dizem "ferramenta para enfermeiras de UTI" ([termos](https://www.evoluifacil.com.br/termos)).
- Preço ([página inicial](https://www.evoluifacil.com.br/), 06/12/2026): mensal R$ 29; trimestral R$ 49 (R$ 16,33/mês). Os dois planos têm tudo: evoluções ilimitadas, 33+ modelos, modelos próprios, 27 ferramentas, rascunho automático. Há um "Plano Anual" na Hotmart, sem preço na página lida ([Hotmart](https://hotmart.com/pt-br/marketplace/produtos/evolui-facil/B105321055I)).
- Sem teste grátis: 7 dias de garantia com reembolso pela Hotmart ([termos, item 2](https://www.evoluifacil.com.br/termos)).
- Hospitais: palestra grátis e proposta sob consulta ([/hospitais](https://www.evoluifacil.com.br/hospitais)). Faculdades: palestra e 10 licenças grátis por 6 meses ([/faculdades](https://www.evoluifacil.com.br/faculdades)). Venda a instituição fica fora do escopo do Calima.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Evolução por questionário de toques | Escolhe o modelo do setor, toca nas respostas (com campos livres para queixa, medicação, exames), a IA escreve o texto | documentada (lista pergunta por pergunta "na ordem do app") | [modelo UTI Adulto](https://www.evoluifacil.com.br/modelos/uti-adulto), 06/12/2026 | tem em parte: o Calima preenche os campos pela voz, com texto montado por código (`public/js/template.js`); não há questionário de toques. Fora das sugestões: a voz é a escolha do `PRODUCT.md` |
| 33 modelos por setor e por função (enfermeiro evolui, técnico anota) | Cada modelo tem suas perguntas; o de técnico não tem diagnóstico nem prescrição de enfermagem | documentada | [modelos](https://www.evoluifacil.com.br/modelos), [Anotação de Plantão](https://www.evoluifacil.com.br/modelos/anotacao-de-plantao), 06/12/2026 | não tem para enfermagem: as profissões ativas são médico e psicologia em piloto (`public/js/profissoes.js`). Fora das sugestões: enfermagem ainda não tem conta no Calima |
| Modelos próprios | "Crie seus próprios modelos personalizados"; para hospital, modelos montados com os protocolos dele | só anunciada | [página inicial](https://www.evoluifacil.com.br/), [/hospitais](https://www.evoluifacil.com.br/hospitais), 06/12/2026 | tem em parte para receita (`public/js/modelos-receita.js`, `public/js/importar-modelos.js`); prontuário com seções fixas por modalidade (`public/js/prontuario-secoes.js`). Fora das sugestões: só anunciada |
| Paciente só por iniciais | O campo do paciente pede as iniciais; nada de nome | documentada (FAQ) | [/hospitais](https://www.evoluifacil.com.br/hospitais), 06/12/2026 | tem, de outro jeito: o nome é cifrado no aparelho e trocado por [PACIENTE] antes da IA (`public/js/anonymize.js`, `public/js/crypto.js`) |
| Revisão antes de colar | "A IA escreve, quem revisa e assina é você"; texto pronto para copiar | documentada | [página inicial](https://www.evoluifacil.com.br/), [termos, item 3](https://www.evoluifacil.com.br/termos), 06/12/2026 | tem: revisão obrigatória antes de exportar (`public/js/prontuario-leitura-ui.js`) |
| Rascunho salvo sozinho | "Rascunhos salvos automaticamente" | só anunciada | [página inicial](https://www.evoluifacil.com.br/), 06/12/2026 | tem: rascunho do atendimento no aparelho, sem o nome (`public/js/rascunho.js`) |
| Passômetro do fim do plantão | "Fim do plantão? O passômetro sai pronto", com as evoluções do turno, paciente por paciente (iniciais, setor, hora) | só anunciada (animação do site, não tela real) | [página inicial](https://www.evoluifacil.com.br/), 06/12/2026 | tem em parte: passagem de **um caso por vez** a um colega, com pendências ditadas ou digitadas (`public/js/handover-ui.js`, `server/routes/handovers.js`); a multisseleção ficou para a v2 (`docs/superpowers/specs/2026-07-16-passagem-plantao-design.md`, decisão 1). Destino: **S-013** |
| Busca por iniciais, filtro por setor e período | "Ache o paciente em dois toques" | só anunciada | [página inicial](https://www.evoluifacil.com.br/), 06/12/2026 | tem: busca por nome e filtro por unidade no histórico (`public/js/historico-ui.js`) |
| Calculadora de drogas vasoativas | Converte dose prescrita (mcg/kg/min, mcg/min, UI/min) em mL/h e o contrário, com diluições prontas e fontes; "só converte, não sugere dose" | vista em tela (ferramenta aberta no site) | [drogas vasoativas](https://www.evoluifacil.com.br/ferramentas/drogas-vasoativas), 06/12/2026 | não tem: nenhuma conta de dose em `public/js/` (busca por "vasoativ", "gotejamento", "mcg/kg", "noradrenalina" vazia); os escores de `public/js/scores.js` não convertem dose. Destino: **S-014** (a confirmar) |
| Escalas (Glasgow com ECG-P, Braden, Morse, RASS, CAM-ICU, Fugulin, Apgar etc.) | Calculadoras com "não testável", faixas e fontes | vista em tela (ferramenta aberta no site) | [Glasgow](https://www.evoluifacil.com.br/ferramentas/glasgow), [lista](https://www.evoluifacil.com.br/ferramentas), 06/12/2026 | tem em parte: qSOFA, Glasgow, CURB-65, Wells e outros, só no navegador (`public/js/scores.js`, `public/js/scores-ui.js`); escalas de enfermagem (Braden, Morse, Fugulin) não, mas são de outra profissão |
| Outras calculadoras (gotejamento, balanço hídrico, gasometria, Holliday-Segar, idade gestacional, superfície corporal, PAM, IMC) | Contas de plantão abertas no site | vista em tela (algumas) | [lista](https://www.evoluifacil.com.br/ferramentas), 06/12/2026 | não tem: nenhuma em `public/js/` fora dos escores. Fora das sugestões hoje: entram na mesma dúvida da S-014 (as de dose) ou têm valor baixo para o médico de plantão |
| Diagnósticos de enfermagem (CIPE) sugeridos pelo app | "Se quiser, o app também sugere diagnósticos de enfermagem da CIPE" | só anunciada | [modelo UTI Adulto](https://www.evoluifacil.com.br/modelos/uti-adulto), 06/12/2026 | não tem, e não vai entrar: o equivalente médico é hipótese diagnóstica sugerida por IA, retirada em 30/09/2026 (Apple e Anvisa, `workstations/Calima/APP-STORE.md`) |
| Tempo medido por evolução | Mediana de 6,4 min em 9.019 evoluções reais, usada no site e na calculadora de horas para hospital | só anunciada (número do próprio site) | [/hospitais](https://www.evoluifacil.com.br/hospitais), 06/12/2026 | a confirmar: o Calima tem o cronômetro do atendimento (`public/js/atendimento-cronometro.js`), mas não achei número público medido no `site/index.html`. Fora das sugestões: é marketing, não função |
| Ferramentas grátis no site para atrair público | 17 calculadoras abertas, sem login, que levam ao app | vista em tela | [ferramentas](https://www.evoluifacil.com.br/ferramentas), 06/12/2026 | não tem: o `site/` não tem ferramenta aberta. Fora das sugestões: é aquisição, não função do produto (vale para a agência) |
| Teleconsulta, agenda, receita, atestado, portal do paciente | Não aparecem | não encontrado nas páginas lidas | site inteiro (57 URLs do mapa), 06/12/2026 | o Calima tem todas (`public/js/tele/`, `public/js/portal/`, `public/js/receita-ui.js`) |
| Pagamento | Hotmart; cancelamento pelo portal do cliente | documentada | [termos, item 2](https://www.evoluifacil.com.br/termos), 06/12/2026 | Asaas e Apple (`server/lib/planos.js`) |
| Privacidade | Coleta e-mail, nome, IP e cookies do Meta Pixel; base legal "legítimo interesse"; não diz qual IA usa nem onde o texto fica | documentada | [privacidade](https://www.evoluifacil.com.br/privacidade), 06/12/2026 | o Calima diz o que vai a cada IA e cifra o nome (`site/index.html`, `public/js/anonymize.js`) |

## Design e estrutura

- **Página de venda × produto:** o site é uma landing de infoproduto (vídeo que abre sozinho, "Quero minha evolução em 3 minutos" repetido a cada seção, garantia de 7 dias, capivara mascote). Não prova nada do app. As "telas" do app no site são animações de um celular com hora 6:48, sem dados reais; tratei como só anunciadas.
- **Telas reais vistas:** as calculadoras abertas ([print do Glasgow no celular](https://agente.cassiogon.tech/prints/54c31b25e49d0c8c38cad22b154eedf0.jpg) e [print da vasoativa no celular](https://agente.cassiogon.tech/prints/e3e23d6dd423bdf7fd0f9eb08587ced2.jpg)). Mostram um padrão bom: cada item é uma lista grande de opções com o ponto à direita, e uma folha fixa embaixo diz o que falta ("Faltam abertura ocular, resposta verbal e melhor resposta motora"). Na vasoativa, um seletor de dois modos ("Dose para mL/h" | "mL/h para dose") e a lista de drogas já com a ampola de cada uma. Toda página traz a conta e as fontes. É o mesmo princípio do Calima de dizer o que falta sem inventar.
- **Fluxo do app:** pela lista do modelo, a UTI Adulto passa por 47 perguntas em sequência, com algumas que abrem ou escondem blocos ("Sim, realizar exame físico / Ocultar exame físico"). Não deu para contar toques nem ver a revisão, o estado vazio ou os erros: o app roda no navegador atrás de login ([/hospitais](https://www.evoluifacil.com.br/hospitais)) e não foi achado nas lojas.
- **Celular:** o site e as calculadoras foram feitos primeiro para o celular ([print da capa](https://agente.cassiogon.tech/prints/8718956b163a5839e616fc4fbaef437f.jpg)).
- **Comparando com o `PRODUCT.md`/`DESIGN.md`:** o questionário de toques é o oposto da voz do Calima, mas resolve a hora em que não dá para falar. A folha "o que falta" das calculadoras é uma boa referência para os escores do Calima no navegador. Mascote, contagem e linguagem de infoproduto não servem ao Calima.

## Lacunas

- App real (cadastro, questionário, revisão, passômetro, histórico): atrás de login; a busca de 06/12 não achou app na App Store nem no Google Play (o site diz que roda no navegador do celular); vídeo do site não transcrito.
- Qual IA escreve o texto e onde o texto fica guardado: não dito nos termos nem na privacidade.
- Preço do plano anual (só o nome aparece na Hotmart).
- Avaliações da Hotmart: a página não mostrou nota.
- Instagram (@evoluifacil, 8,6 mil seguidores): os reels podem mostrar o app, mas não abriram sem login.

## Vale criar conta?

**Não.** Não há teste grátis: entrar exige pagar a assinatura (R$ 29 ou R$ 49) pela Hotmart, ou seja, dar um meio de pagamento, o que vale como "pede cartão". Para registro: os termos ([termos](https://www.evoluifacil.com.br/termos), lidos inteiros em 06/12/2026) não pedem registro profissional, não falam de robôs, engenharia reversa, uso por concorrente ou cópia, e só pedem não compartilhar a senha. O que falta descobrir (a tela do passômetro e a revisão) não muda as sugestões de hoje.

## Histórico

- 2026-12-06: ficha criada (primeira aparição no vigia em 30/11/2026).
