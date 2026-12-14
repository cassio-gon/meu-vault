---
title: Vigia de Concorrência — 2026-12-14
date: 2026-12-14
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Correção de ontem:** o Brasil ficou fora do bloqueio da Meta a IAs de terceiros no WhatsApp por **medida preventiva do Cade**, que em 11/12 abriu processo e autuou a Meta por descumprir a medida. A exceção tem dono e base legal, mas o caso não tem decisão final.
- **Serena Notes (escriba de saúde mental) foi notificada na Anvisa como software dispositivo médico** e vende hipótese diagnóstica e conduta. É o caminho regulatório que o Calima evitou ao trazer de volta a Sugestão IA (10/12) como "não é dispositivo médico".
- **PL da interoperabilidade aprovado na Câmara (08/12):** cópia digital gratuita do prontuário e histórico de acessos viram direito do paciente; volta ao Senado, com prazo maior para autônomos.
- Varredura completa de segunda: cerca de 60 alvos e **nenhum preço de tabela mudou**. Clinicorp publicou preço (IA a partir de R$ 468,90), o Recinto trocou a licença por assinatura (R$ 99,90) e a Singulare subiu o teste para 30 dias.
- **Estudo do dia: Pulso** (sistema de clínica grátis e aberto, cobertura parcial). Sem sugestão nova com nota: a única nova, a S-026 (cópia do prontuário de um paciente só, pensando no PL da interoperabilidade), ficou a confirmar; a lista de problemas fixa na ficha reforçou a S-015.

> Comparado com o relatório de **2026-12-13**. **Varredura completa:** sim (segunda-feira; a anterior foi em 07/12).
> Calima conferido no repo (`origin/main` `868d767`, sem commit novo desde 10/12): R$ 49,90 no site, `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com default 4990.

## Achados

1. **Cade segura o WhatsApp aberto a IAs de terceiros no Brasil e abre processo contra a Meta.** Desde hoje (14/12) a Meta tira da API do WhatsApp Business os assistentes de IA de uso geral (Instinct, Twin) na maior parte do mundo. No Brasil, eles seguem por uma medida preventiva do Cade, que mandou a Meta restabelecer o acesso anterior à mudança contratual. Na sexta (11/12), o Cade abriu processo administrativo e lavrou auto de infração por descumprimento. A investigação nasceu de denúncias da Luzia e da Zapia, há um ano. A Meta diz que o WhatsApp não é canal de distribuição de chatbots e vai se defender. Isto corrige o relatório de 13/12, que dizia que a Meta "não explicou a isenção". Fontes: [O Globo, 13/12/2026](https://oglobo.globo.com/economia/tecnologia/noticia/2026/12/13/cade-abre-processo-contra-a-meta-retricoes-a-oferta-de-servicos-de-ia-no-whatsapp.ghtml) e [Painel Político, 13/12/2026](https://painelpolitico.com/whatsapp-fecha-para-ias-rivais-menos-no-brasil), lidas em 14/12/2026.
   - **E daí pro Calima:** a conclusão de ontem fica de pé: a Secretária IA é atendimento especializado do consultório e não está na mira da regra. A proteção brasileira vem de uma liminar administrativa, não de uma decisão final, e por isso o escopo fechado no prompt continua sendo o seguro.

2. **Serena Notes, escriba de saúde mental, passa a ser software dispositivo médico notificado na Anvisa.** É um copiloto para psiquiatra, psicólogo e generalista: transcreve a consulta presencial ou online, sugere perguntas durante a consulta, gera ao fim uma minuta com hipóteses diagnósticas (DSM-5, CID-11) e sugestões de conduta, e acompanha PHQ-9 e GAD-7 com gráfico. O rodapé do site traz a "Notificação Anvisa nº 81915610004" e o responsável técnico, um psiquiatra com CRM. Teste de 7 dias sem cartão; preço não público. Na mesma linha, a Ninsaúde renomeou o copiloto de R$ 99 por clínica para "Ninsaúde Safe", que discute diagnósticos e ajuda a escolher exames. Fontes: [Serena Notes](https://serenanotes.ai/) e [Serena para psicólogos](https://serenanotes.ai/ia-para-psicologos/), lidas em 14/12/2026 (página de venda); anúncio do registro no [Instagram do fundador, 13/12/2026](https://www.instagram.com/p/Dg5hS4xlvCo/); [Ninsaúde, preços](https://www.ninsaude.com/pt-br/precos/), lida em 14/12/2026.
   - **E daí pro Calima:** a spec da volta da Sugestão IA (`docs/superpowers/specs/2026-12-10-sugestao-ia-volta-design.md`) aceita o risco de enquadramento como SaMD (RDC 657/2022) no navegador e no Android. Um concorrente que vende a mesma coisa já se notificou, o que enfraquece a tese do "não é dispositivo médico" se alguém comparar. Vale o Cássio decidir se o Calima notifica também ou mantém a Sugestão como está.
   ![Serena Notes no celular](https://agente.cassiogon.tech/prints/768b64e6b4d902580372435386201497.jpg)

3. **Câmara aprova o PL da interoperabilidade: cópia gratuita do prontuário e histórico de acessos para o paciente.** O PL 5875/2013 dá força de lei à RNDS. O paciente passa a ter direito a ver quem acessou o prontuário (instituição, data, hora e finalidade), a receber uma cópia gratuita, integral e digital dos seus dados de saúde, e a revogar autorizações. Proíbe vender dados de saúde. Como a Câmara mudou o texto, ele volta ao Senado; a implantação será gradual, com prazos diferentes para profissionais autônomos e microempresas. Fonte: [fisnews, 08/12/2026](https://fis.org.br/news/pl-da-interoperabilidade-e-aprovado-na-camara-e-preve-copia-gratuita-do-prontuario-ao-paciente) e [Agência Câmara](https://www.camara.leg.br/noticias/1327450-camara-aprova-projeto-que-regulamenta-em-lei-a-rede-nacional-de-dados-em-saude), lidas em 14/12/2026.
   - **E daí pro Calima:** se virar lei, o médico vai precisar entregar a cópia de um paciente em minutos. O Calima já exporta todos os registros num PDF decifrado no aparelho (`public/js/exportar-tudo.js`); falta conferir se dá para exportar só um paciente. Nada a fazer antes do Senado.

4. **Clinicorp publica preço: IA com prontuário por voz a partir de R$ 468,90.** Standard R$ 159,90, Premium R$ 369,90 e Combo IA R$ 468,90, com "Voice Control", anamnese e prontuário por voz e receita pelo WhatsApp. O Combo Agentes (9 agentes de IA no WhatsApp: agenda, faltas, inadimplência, orçamento) é sob consulta. A implantação é obrigatória: R$ 149,90 ou R$ 299 com migração. Antes, sem preço público. Fonte: [Clinicorp, planos](https://www.clinicorp.com/planos), lida em 14/12/2026.
   - **E daí pro Calima:** na odontologia e na estética, o ditado já vem no pacote, mas a R$ 468,90 mais a implantação. Se o Calima abrir a odontologia, R$ 49,90 é um preço que esse mercado não tem.
   ![Clinicorp, planos no celular](https://agente.cassiogon.tech/prints/c5489a611c3df20e9393e24bbbc99c5c.jpg)

5. **Recinto troca a licença única de R$ 879 por assinatura: R$ 99,90 por 60 horas ou R$ 199,90 por 140 horas.** Também vende 10 horas avulsas por R$ 29,90. Só para Mac, "em breve na Mac App Store". Agora atende psicólogo, médico, fisioterapeuta e fonoaudiólogo; para médico, confere a nota contra a fala e checa interação entre remédios. Os dados ficam cifrados no Mac e o áudio passa pela Groq com retenção zero. Fonte: [Recinto](https://recintoapp.com.br/), lida em 14/12/2026.
   - **E daí pro Calima:** mais um escriba com cota de horas que custa o dobro dos R$ 49,90 ilimitados. É o mesmo argumento de privacidade do Calima (cifra local e Groq), mas preso ao Mac.

6. **Secretária no WhatsApp: Singulare estende o teste grátis para 30 dias, sem cartão.** O preço segue R$ 197 e R$ 397, com atendente humano à parte desde R$ 297. A descrição indexada da mesma página ainda fala em 7 dias, por isso a mudança é recente. Na mesma semana, a Dietbox abriu a página de planos com 30 dias grátis para o profissional, e o topo da página da iClinic fala em "teste grátis por 5 dias, sem cartão" ao lado da campanha de 30 dias com cupom. Fontes: [Singulare, preços](https://singulare.org/precos), [Dietbox, planos](https://pay.dietbox.me/) e [iClinic, preços](https://iclinic.com.br/precos/), lidas em 14/12/2026.
   - **E daí pro Calima:** 30 dias de teste viram o padrão de dezembro. Os 7 dias do Calima continuam bons para o plantonista, que testa num plantão, mas ficam curtos para quem atende consultório uma vez por semana.
   ![Singulare, preços no celular](https://agente.cassiogon.tech/prints/5eed644bc95b77bc81b527151ee94f7a.jpg)

## Regulação

- **CFM:** saiu a Resolução 2.475/2026 (publicada em 11/12), que exige conferir documento com foto e CPF do examinado na perícia (altera a 2.381/2024); não toca IA nem telemedicina. Sobre a 2.454/2026, só guias e artigos.
- **Anvisa:** a notificação da Serena Notes (achado 2). A Anvisa abriu revisão da tecnovigilância, e o anexo do edital cita software como dispositivo médico e IA como desafio ([Borduchi, 11/12](https://www.borduchiseguros.com.br/radar-medico/anvisa-tecnovigilancia-chamamento-dispositivos-medicos/)); sem regra nova por ora.
- **ANPD/LGPD:** o PL da interoperabilidade (achado 3), em que a ANPD pediu mais ajuste à LGPD.
- **Meta/WhatsApp:** Cade × Meta (achado 1).
- **CFP, CFN, CFO, COFFITO, Cofen:** nada novo.

## Pressão de preço

- **Escriba abaixo de R$ 49,90:** sem mudança. Ordexa R$ 49 (grátis até 50 pacientes com 30 ações de IA de bônus), Oi Clinic R$ 19,90–39,90, DietSystem R$ 29,90–79,90, NurseUp R$ 39,95 por 3 meses, EvoluiFácil R$ 29 (sem voz). Nutrição na entrada a R$ 49,90 por 3 meses (Dietbox e WebDiet).
- **Tudo-em-um:** ZenClinic segue a R$ 47,92 no anual (R$ 59,90 no mensal), o único com escriba e teleconsulta abaixo dos R$ 49,90. Nenhum novo.
- **Teleconsulta ao paciente:** sem preço novo abaixo de R$ 49,90 (Samaris R$ 29,90, Octa R$ 29,60, Pronto Doutor R$ 29,99, LoopMed e Blink na primeira). A THM mostra também um plano de R$ 79,90/mês com clínico ilimitado, e a Samaris uma consulta de 45 min com clínico a R$ 150 (não dá para dizer se são novos).
- **Secretária por profissional:** piso igual, Luna da Villo a R$ 69,90 por número; Gestek R$ 99,90 com 300 conversas; Dr. Agenda R$ 70 com o sistema. A Sofia do clina.ai segue grátis no Essencial.

## Comoditização

- **ERP com escriba nativo:** a Clinicorp agora mostra o ditado no Combo IA, com preço (achado 4). Medora tem a "Evolução Inteligente" como add-on sem preço; Pronova põe transcrição na teleconsulta no Solo Plus. Nada grátis.
- **Meta:** o agente do WhatsApp Business (Meta One) segue em teste limitado, sem preço em reais. O fechamento da API a IAs de terceiros não alcança o Brasil (achado 1).
- **Big tech:** nada de ditado clínico em pt-BR. Nenhum de Nabla, Abridge, Suki ou Dragon Copilot anunciou o Brasil; a Abridge juntou ditado e assistente no computador (EUA).

## Posicionamento

1. **O plano único de R$ 49,90 com 7 dias grátis sem cartão continua defensável.** Nenhum preço de escriba ou tudo-em-um caiu nesta semana; os únicos abaixo seguem verticais ou com cota. O teste é o ponto fraco, agora com Singulare, Dietbox e a campanha da iClinic em 30 dias: manter os 7 dias para o plantonista, mas considerar 14 dias para quem se cadastra pela página de consultório.
2. **Add-on Secretária por médico: R$ 79,90/mês, sem mudança.** O mercado ficou parado: Luna a R$ 69,90, Dr. Agenda a R$ 70, Gestek a R$ 99,90 com 300 conversas. Os R$ 99,90 só se defendem com agenda, cobrança e sala do Calima integradas.
3. **Profissão menos servida por escriba em pt-BR: fisioterapia, sem mudança.** A busca de hoje só achou escribas multiprofissão (Dr. Assistente, Recinto), nenhum próprio da fisioterapia. A psicologia ficou mais disputada (Serena Notes notificada na Anvisa, Theravus, PsicoManager, Oi Clinic), o que pesa contra abrir o piloto de psicologia como aposta de diferenciação.

## Varredura completa: preços lidos em 14/12/2026

Só as linhas que mudaram ou foram lidas pela primeira vez; os demais alvos da tabela de 07/12 foram lidos hoje e estão iguais (iClinic, Shosp, Feegow, Amplimed, Doctoralia Pro, Dr. Agenda, clina.ai, MEDC, Darwin, SimDoctor, Medora, Desler, Pronova, CliniqMais, Greenbook, iazzo, ZenClinic, ByDoctor, ProDoctor, Simples Dental, WebDiet, DietSystem, PsicoManager, Theravus, NurseUp, EvoluiFácil, Voa, Vokkari, Ordexa, Oi Clinic, Escriba Médico, VoicIA, Julia, MedWiser, CLINICAPRO, Heidi, Freed, Secretar.AI, AgendaCare, The SecretárIA, Villo, Hill Odonto, ClinistIA, Gestek, OneTik Med, WhatsMED, Conexa, Dr. Minuto, Telemedicina 360, Cuidei+, Clicou Consulta, LoopMed, Samaris, Blink, Teledoc, THM, Octa, Pronto Doutor).

| Alvo | Preço lido hoje | URL | Mudou desde 07/12? |
|---|---|---|---|
| **Clinicorp** | Standard R$ 159,90 · Premium R$ 369,90 · Combo IA R$ 468,90 · Combo Agentes sob consulta; implantação R$ 149,90 ou R$ 299 | [clinicorp.com/planos](https://www.clinicorp.com/planos) | **Preço publicado** |
| **Recinto** | Essencial R$ 99,90 (60 h) · Profissional R$ 199,90 (140 h) · 10 h avulsas R$ 29,90 | [recintoapp.com.br](https://recintoapp.com.br/) | **Licença de R$ 879 saiu** |
| **Singulare** | R$ 197 / 397; humano desde R$ 297; 30 dias grátis sem cartão | [singulare.org/precos](https://singulare.org/precos) | **Teste de 7 para 30 dias** |
| **Ninsaúde** | R$ 199 por agenda (169 anual, até 45); Maria R$ 999; Safe R$ 99 | [ninsaude.com/pt-br/precos](https://www.ninsaude.com/pt-br/precos/) | **Houdini virou "Safe"**, preço igual |
| **Dietbox** | Profissional R$ 49,90 por 3 meses → R$ 91,90; Premium R$ 133,90; 30 dias grátis | [pay.dietbox.me](https://pay.dietbox.me/) | Primeiro registro (não abria) |
| Serena Notes | não público; 7 dias grátis sem cartão | [serenanotes.ai](https://serenanotes.ai/) | Novo alvo |
| Hill Odonto | R$ 89,90/129,90/199,90/249,90; campanha "Virada 2027" só pelo WhatsApp | [hillodonto.com.br](https://hillodonto.com.br/) | Campanha nova, preço igual |
| Dr. Consulta | página de telemedicina sem preço; "desde R$ 45" não apareceu | [drconsulta.com/telemedicina](https://drconsulta.com/telemedicina) | A confirmar |
| Einstein Conecta | não abriu (acesso negado) | — | — |
| Nabla, Abridge, Suki, Dragon Copilot | não público; nenhum em pt-BR | — | — |

---
Checado hoje: 10 buscas (prontuário com IA, secretária no WhatsApp, CFM, rodadas, Meta/WhatsApp, escribas globais, outras profissões, Anvisa/ANPD, Telemedy, Serena Notes) e cerca de 65 páginas lidas (60 da varredura, feita por 3 subagentes, mais O Globo, Painel Político, fisnews, Serena e o Pulso), com 4 prints.

Vistos sem novidade ou fora do foco: Telemedy (escriba dentro de software de telemedicina, só posts de Instagram, sem página oficial lida); Agentes Clinicorp IA no BGEx (já registrados em 11/12); Cora da Clinia, Aria, Viki (Leadclinic), Wortic, FF.AI, Aurora (secretárias para clínica, sem preço novo); Suridata (rodada já registrada); RMED, HiDoctor, ClinicSuite, Iatra, Clinu (já registrados).

Reserva: 3 páginas precisaram de reserva (PsicoManager e Freed no Firecrawl, porque o agente web estourou o tempo e a cota da nuvem dele acabou; Einstein Conecta falhou também no Firecrawl). Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **Pulso** ([github.com/matheusmongarde/pulse](https://github.com/matheusmongarde/pulse)), cobertura **parcial** (README inteiro com as atualizações de 05 e 09/12, 10 prints de tela do produto com dados de demonstração e o código da IA do WhatsApp; sem telas de celular, sem app nas lojas, termos não lidos inteiros). Ficha em `Pesquisas/Concorrencia/fichas/pulso.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-026 (nova) | Cópia do prontuário de um paciente só, a partir da ficha: PDF decifrado no aparelho com a ficha e todos os atendimentos dele, pelo motor do "exportar tudo" | função | [Pulso, README: Baixar dados](https://github.com/matheusmongarde/pulse#lgpd-termos-e-privacidade) (documentada) | a confirmar: `public/js/exportar-tudo.js` exporta a conta inteira; não achei o botão por paciente em `public/js/paciente-ficha.js`, mas o arquivo de pendências cita exportação "só por paciente" | — (falta confirmar se já existe) | Pequeno; não depende da Apple |

Evidência nova sem mudar a nota: S-001 (triagem por link, documentada), S-011 (abas Exames e Anexos, vista em tela) e S-015 (lista "Problemas do paciente" fixa na ficha, vista em tela); S-016 ganhou a Serena Notes, só anunciada, que não conta.

Ficaram só na ficha: site da clínica com sinal no Pix, recepção e caixa, TV da recepção, BPA do SUS, financeiro e CRM Kanban (fora do escopo ou cara de ERP, que o `PRODUCT.md` rejeita); mapa do corpo em 3D (enfeite para quem dita); teto de gasto da IA e perfis por função (não se aplicam: no Calima a IA é custo da casa e cada profissional tem a sua DEK); arquivar paciente por 20 anos e registro de auditoria (a confirmar, baixo valor hoje; a trilha de acessos só vira obrigação se o PL passar no Senado). Agendar, remarcar, secretária no WhatsApp com passagem para humano e escriba por voz o Calima já tem, e o Pulso não mostra escriba.

**Design:** o Pulso é bonito e coerente, mas é ERP de computador: barra lateral com uns 15 itens e uma tela inicial que abre com dinheiro ("caixa garantido", "dinheiro em risco") antes da agenda. No prontuário, o "valor em jogo" aparece acima da clínica. O que funciona: a lista de problemas pendentes e resolvidos, de um toque, e a barra fixa "Em atendimento / Finalizar atendimento" ([print do prontuário](https://agente.cassiogon.tech/prints/2e7325db7b0a596841558c5892d0cac3.jpg)). A versão no celular não deu para ver.

**Vale criar conta?** Não: não existe conta; código e telas são públicos (licença MIT).

