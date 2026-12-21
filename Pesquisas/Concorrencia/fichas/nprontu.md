---
title: nProntu
estudado_em: 2026-12-21
site: https://nprontu.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Prontuário multiprofissional com IA, para 16 profissões, de médico e enfermeiro a fono, TO e musicoterapia, e para clínicas com equipe mista. Junta agenda com lembretes, prontuário por profissão (abas, anamneses e 52 instrumentos com pontuação), transcrição da sessão com consentimento, 26 tipos de documento escritos por IA, "equipe virtual" de 8 agentes (recepção no WhatsApp, escrita clínica, consultor clínico, jurídico etc.), financeiro (NFS-e, Pix, recibo do Receita Saúde), teleconsulta e um espaço do paciente sem instalar nada. O diferencial vendido é o prontuário compartilhado entre áreas, com a "Guarda de Contradições", que mostra quando o registro de um profissional contradiz o de outro. É uma empresa pequena: os fundadores são um engenheiro de IA e uma neuropsicóloga, o foro é em Arapiraca/AL e a cobrança é por Stripe e Mercado Pago. Apareceu pela primeira vez no vigia hoje.

Cobertura **parcial**: li a página inicial, as páginas de planos, médico e sobre, os termos de uso e a página de LGPD. O site lista 34 páginas e não tem central de ajuda pública, changelog nem app nas lojas: tudo roda no navegador. Todas as funções vistas são **só anunciadas** (página de venda). Não vi nenhuma tela real do produto.

## Público e preço

- Profissional autônomo de qualquer das 16 profissões e clínicas multiprofissionais. Há também um "modo ILPI" para casas de repouso. A página inicial abre para psicólogos, a origem da empresa.
- **Essencial:** R$ 79/mês (R$ 65,83 no anual). Pacientes ilimitados, prontuário, triagens, teleconsulta, 15 transcrições de sessão por mês, 30 documentos com IA, 150 mensagens aos assistentes e a recepcionista virtual Aurora.
- **Pro:** R$ 179/mês (R$ 149,17 no anual). Os 8 agentes, 60 transcrições, documentos e mensagens sem limite (com uso justo) e a Aurora no WhatsApp (300 conversas por mês).
- **Clínica:** R$ 149 por profissional no mensal (R$ 124,17 no anual), mínimo de 2. A equipe tem 20 transcrições por profissional, painel de recepção e controle de acesso por paciente.
- **Opcionais:** WhatsApp oficial gerenciado por R$ 49 por número/mês; "IA avançada" por R$ 49 para 100 análises; nVoz (fono) por R$ 39 por profissional, incluído até 31/01/2027.
- **Teste:** 14 dias do Pro, sem cartão, com até 10 pacientes, 5 relatórios, 3 transcrições e 50 mensagens. Há programa de indicação (dias extras para os dois).
- Fonte: [planos](https://nprontu.com.br/planos) e [médico](https://nprontu.com.br/medico), lidos em 21/12/2026.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Transcrição da sessão | Grava no navegador ou recebe um áudio enviado; vira rascunho de evolução no modelo da profissão (resumo, temas, tarefas, próximo foco). Só roda com consentimento do paciente, que pode retirar; o áudio é apagado depois; o rascunho fica marcado "gerado por IA, não revisado" até a revisão. Cota mensal | só anunciada | [página inicial](https://nprontu.com.br/), 21/12/2026 | tem em parte: transcrição das duas pontas só na teleconsulta do médico, com consentimento (`public/js/tele/tele-corredor.js`); no presencial, só o ditado do médico → S-004 (nova evidência, só anunciada) |
| Receita com conferência | Simples, controle especial e antimicrobiano; alerta de interação, duplicidade, alergia, gestação e função renal, inclusive com dado registrado por outro profissional; regras curadas de fontes abertas | só anunciada | [médico](https://nprontu.com.br/medico), 21/12/2026 | tem em parte: receita e C1 sem conferência (`public/js/receita-folha.js`); alerta de interação e de alergia → S-006 e S-009 (a confirmar, dúvida de Anvisa e Apple) |
| Integração com a Memed | Prescrição pela Memed, além do receituário próprio | só anunciada | [médico](https://nprontu.com.br/medico), 21/12/2026 | não tem: nenhum `memed` em `public/` nem em `server/`; a receita é própria (`public/js/receita-folha.js`). Não vira sugestão: o Calima já tem receita própria com assinatura no VIDaaS |
| Atestado, pedido de exames, encaminhamento | Documentos do prontuário médico | só anunciada | [médico](https://nprontu.com.br/medico), 21/12/2026 | tem (`public/js/atestado-folha.js`, `public/js/exames-folha.js`, `public/js/encaminhamento-folha.js`) |
| Documentos escritos por IA | 26 tipos (relatório circunstanciado, evolução, alta, devolutiva à família etc.); cada mudança da IA chega marcada para aceitar ou recusar, e toda versão fica guardada | só anunciada | [página inicial](https://nprontu.com.br/), 21/12/2026 | não se aplica: no Calima a IA não redige texto livre; o texto é montado por código (`public/js/template.js`, invariante 1) |
| Triagens e instrumentos | 52 instrumentos com pontuação automática (PHQ-9, GAD-7, ASRS, Braden, Morse, NRS-2002 etc.); 31 triagens para o médico; também por link antes da consulta | só anunciada | [médico](https://nprontu.com.br/medico), 21/12/2026 | tem em parte: Glasgow, CURB-65, Wells e qSOFA só no navegador (`public/js/scores.js`) → S-016 (nova evidência) |
| Calculadoras clínicas | MRPA, risco cardiovascular PREVENT (SBC 2025), idade gestacional e DPP | só anunciada | [médico](https://nprontu.com.br/medico), 21/12/2026 | a confirmar: não achei PREVENT nem DPP em `public/js/scores.js`; não vira sugestão hoje (só anunciada e sem segunda fonte) |
| Pré-consulta | Questionário por link antes da consulta, com lembrete na véspera e pontuação automática | só anunciada | [página inicial](https://nprontu.com.br/), 21/12/2026 | não tem: o portal faz check-in de um toque (`public/js/portal/portal-checkin.js`) → S-001 (nova evidência) |
| Leitura de laudo (nLaudo) | Lê PDF ou foto de exame, põe os valores ao lado para conferir e leva cada exame a um gráfico | só anunciada | [médico](https://nprontu.com.br/medico), 21/12/2026 | não tem → mesma família da S-003 (travada: interpretação de exame por IA); o gráfico de vitais é a S-030 (nova evidência) |
| Medidas por foto (nLente) | Cintura, quadril e % de gordura estimados por duas fotos, com rótulo de estimativa | só anunciada | [médico](https://nprontu.com.br/medico), 21/12/2026 | não tem; fora do público (plantonista) e perto de dispositivo médico (Anvisa); não entra |
| Equipe virtual de agentes | 8 agentes: Aurora (recepção), Clara (escrita), Dr. Mendes (consultor clínico), Sofia (avaliação), Lucas (plano terapêutico), Dr. Augusto (jurídico e tributário), Íris e Téo (discussão de caso) | só anunciada | [página inicial](https://nprontu.com.br/), 21/12/2026 | não tem; o consultor clínico e o plano terapêutico são apoio à decisão, a mesma razão que tirou a "Sugestão IA" em 30/09 (Apple e Anvisa, `workstations/Calima/MEMORY.md`); não entra. O `PRODUCT.md` também rejeita chatbot |
| Recepcionista no WhatsApp | A Aurora responde o paciente, inclusive por áudio, e confirma, remarca ou cancela; no Pro, 300 conversas por mês; número oficial gerenciado por R$ 49 | só anunciada | [planos](https://nprontu.com.br/planos), 21/12/2026 | tem: Secretária IA no WhatsApp pelo portal (`workstations/Secretaria_IA/MEMORY.md`); a secretária própria por médico está em piloto (`PILOTO-MULTI-MEDICO.md`) |
| Lembretes ao paciente | WhatsApp, e-mail, SMS e push; sincroniza com o Google Agenda | só anunciada | [página inicial](https://nprontu.com.br/), 21/12/2026 | tem em parte: confirmação e lembrete da véspera só por e-mail, com .ics e botão do Google Agenda (`workstations/Calima/PENDENCIAS.md`, notificações frente 2); WhatsApp fica fora por decisão (aviso só por e-mail) |
| Teleconsulta | No navegador, com aceite do paciente pelo app antes | só anunciada | [página inicial](https://nprontu.com.br/), 21/12/2026 | tem (`public/js/tele/`, termo em `public/js/portal/portal-termo-psi.js` para a psicologia) |
| Espaço do paciente | Confirma presença, responde a pré-consulta e faz em casa as tarefas prescritas (com lembrete à família) | só anunciada | [página inicial](https://nprontu.com.br/) e [psicólogo](https://nprontu.com.br/psicologo), 21/12/2026 | tem em parte: portal com consultas, check-in, sala e documentos (`public/js/portal/portal-app.js`); tarefas de casa não, e fazem sentido só no piloto de psicologia; não entra hoje |
| Importar pacientes | Planilha exportada do sistema anterior, com colunas reconhecidas pelo nome e conferência antes de salvar; o histórico clínico não vem | só anunciada | [página inicial](https://nprontu.com.br/), 21/12/2026 | não tem (`public/js/pacientes-ui.js` só cadastra à mão; `public/js/admin-pacientes.js` só exporta) → **S-032** |
| Exportar dados | Prontuário completo em arquivos abertos, a qualquer momento | só anunciada | [planos](https://nprontu.com.br/planos), 21/12/2026 | tem (`public/js/exportar-tudo.js`) |
| Financeiro | NFS-e, cobrança por Pix, recibo do Receita Saúde preparado depois da consulta, repasse por regra na clínica | só anunciada | [página inicial](https://nprontu.com.br/), 21/12/2026 | não tem NFS-e (nenhum `nfs-e` em `public/` ou `server/`); o Receita Saúde aparece só como aviso à psicóloga (`public/js/profissoes.js`); fora do escopo hoje (financeiro de consultório, cara de ERP no `PRODUCT.md`) |
| Sigilo dentro da clínica | O conteúdo clínico é do profissional; a administração vê agenda e financeiro, não as evoluções; cada acesso é registrado | só anunciada | [médico](https://nprontu.com.br/medico), 21/12/2026 | tem, por cifra: registros cifrados com a DEK do médico, que o servidor não vê (invariante 2, `CLAUDE.md` do calima) |
| Consentimento LGPD do paciente | Registro versionado de consentimento, revogação pelo app, consentimento parental, painel de conformidade | só anunciada | [conformidade LGPD](https://nprontu.com.br/conformidade-lgpd), 21/12/2026 | tem em parte: aceite antes da teleconsulta (`public/js/tele/tele-corredor.js`); não há painel de consentimentos; não entra hoje (sem segunda fonte e sem dor clara no plantão) |
| Sessão conjunta e Guarda de Contradições | Duas áreas na mesma sessão, cada uma assina a sua parte; aviso quando registros de profissionais diferentes se contradizem | só anunciada | [página inicial](https://nprontu.com.br/), 21/12/2026 | não tem; muda a estrutura (o Calima é de um médico, com cifra por médico); a contradição clínica é apoio à decisão; não entra |
| Indicação | Dias extras para quem indica e para o indicado | só anunciada | [página inicial](https://nprontu.com.br/), 21/12/2026 | tem (`public/js/indicacao-ui.js`) |

Destino do que ficou "tem em parte", "não tem" ou "a confirmar": S-004, S-006, S-009, S-016, S-001, S-030 e S-003 ganharam evidência nova sem mudar a nota (só anunciada não conta para o mercado); S-032 é nova; o resto fica fora pelos motivos escritos na linha.

## Design e estrutura

- **Não deu para ver o produto.** Não há central de ajuda pública, vídeo aberto nem app nas lojas. As imagens do site são fotos de banco (pessoas em consultório), e não telas. A única "tela" é uma lista estática com as cinco seções da "Nota da consulta". Não deu para contar toques nem ver primeiro uso, estados vazios, revisão ou erros.
- **Página de venda:** é organizada por profissão, com uma página por área (34 no total) que abre o prontuário "nas abas da sua profissão". No celular, o topo traz título, dois botões grandes e "14 dias grátis, sem cartão" ([print do celular](https://agente.cassiogon.tech/prints/028efc339b0bec682192387f302d0851.jpg)). Os planos vêm num carrossel de cartões, com o Pro em destaque escuro e o anual marcado por padrão ([print dos planos](https://agente.cassiogon.tech/prints/05445052a4ff5d5d7da714bddf560685.jpg)). A página do médico é longa e mistura receita, agentes, financeiro e reforma tributária ([print da página inteira](https://agente.cassiogon.tech/prints/c1e77704607d2c4172ac9b4b43509107.jpg)).
- **O que funciona:** a régua escrita sobre a IA ("nenhum alerta diz 'não faça', todos dizem 'confira'"; rascunho marcado "não revisado" até a revisão) conversa com o invariante 3 do Calima. A frase "o histórico clínico não vem" é honesta sobre o limite da importação.
- **O que pesa contra, pela régua do `PRODUCT.md` e do `DESIGN.md`:** 8 agentes com nome e rosto, discussão de caso com agentes e um painel de conformidade são exatamente o "chatbot" e o "painel de SaaS" que o Calima rejeita. Há também cota em quase tudo (transcrições, relatórios, mensagens), que o médico de plantão teria de vigiar. O desconto "−55%" sobre um preço cheio de R$ 332,50 que não aparece em lugar nenhum tem cara de âncora artificial.

## Lacunas

- Nenhuma tela real do produto: fluxo de transcrição, revisão, receita com alertas e app do paciente.
- Não há central de ajuda, changelog nem notas de versão. Não achei app na App Store nem na Google Play.
- Qual IA transcreve e escreve, e onde ficam os dados (a página de LGPD cita só Neon PostgreSQL, bcrypt e TLS). Não diz se o conteúdo clínico é cifrado de ponta a ponta.
- Política de privacidade não lida inteira (`/politica-privacidade`), por falta de tempo.
- Quantos usuários tem: há página de investidores, mas sem número.

## Vale criar conta?

**Não.** Os termos de uso, atualizados em 21/12/2026, proíbem expressamente "usar a conta para análise competitiva — mapear telas, funcionalidades, fluxos ou rotas da plataforma para reproduzi-los ou compará-los em outro produto". Também vedam scraping, engenharia reversa e extrair as instruções dos assistentes de IA, e dizem que monitoram uso automatizado (seções 3.3 e 3.4, [termos](https://nprontu.com.br/termos-uso)). O teste não pede cartão, mas exige registro ativo no conselho da profissão (seção 2.1). É só informação para o Cássio decidir, não parecer jurídico.

## Histórico

- 2026-12-21: primeira ficha (rotina). Cobertura parcial, só material de venda e termos.
