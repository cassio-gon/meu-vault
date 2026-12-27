---
title: Vigia de Concorrência — 2026-12-27
date: 2026-12-27
area: Concorrencia
tags: [concorrencia, mercado]
source: routine
aviso: brief
---

## TL;DR

- **Consultório Grátis** (mesmo grupo do Consultório Fácil): escriba "Lina" já no plano de R$ 29/mês, mas só com 5 transcrições por mês; ilimitada custa R$ 39 a mais (R$ 68). É o primeiro escriba com mensalidade abaixo dos R$ 49,90 no vigia, com cota baixa.
- **Turi Saúde, nova no vigia:** escriba a R$ 249,90/mês (R$ 199,90 no anual) e um plano grátis permanente com 10 transcrições por mês, sem cartão.
- **WhatsApp:** a tabela da Meta que vale em 1º/01/2027 não muda os preços do Brasil (utilidade e serviço a R$ 0,035; marketing a R$ 0,3217). Fecha a dúvida de ontem.
- Fora isso, sem mudança relevante desde 2026-12-26 (CFM, ANPD, Anvisa, escribas globais, teleconsulta avulsa, outras profissões).
- **Estudo do dia: topSecretária** (parcial; só páginas de venda, sem tela real do painel). Nenhuma sugestão de nota alta: a única nova é a S-038, remarcar o dia inteiro, nota 4. A S-012 (pedido do paciente pelo portal) passou a "tem em parte" com a renovação de receita que entrou no Calima em 26–27/12.

> Comparado com o relatório de **2026-12-26**. **Varredura completa:** não (domingo; a última foi em 21/12, a próxima é amanhã). Reabri só as páginas de quem saiu no noticiário.
> Calima conferido no repo (`origin/main` `5018eb4`): `VENDAVEIS = ['staff']`, `PLANO_STAFF_CENTS` e `CONSULTA_AVULSA_CENTS` com padrão 4990. Novo desde 22/12: a renovação de receita pelo portal (`RENOVACAO_RECEITA_CENTS`, padrão 990, fila "Solicitações" no app do médico, fora do iOS), ligada pela env segundo o `DEPLOY.md`.

## Achados

1. **Consultório Grátis põe escriba com IA num plano de R$ 29, com 5 transcrições por mês.** O sistema (agenda, prontuário, receita com ICP-Brasil e receita controlada com SNCR) tem plano gratuito sem prazo para 1 profissional e até 20 pacientes, sem IA. Os pagos trazem a Lina, a mesma IA do Consultório Fácil (o suporte é o do Consultório Fácil): Básico R$ 29 (1 profissional, 5 transcrições/mês), Profissional R$ 39 (2 profissionais, 10/mês), Avançado R$ 119 (5, 20/mês, com teleconsulta) e Enterprise R$ 229 (30/mês). Transcrição ilimitada, "dentro do uso justo", custa R$ 39 por profissional por mês. A tela de exemplo mostra a Lina gravando com o consentimento registrado e uma lista "3 de 10" do que ela já tem para o registro. Fonte: [Consultório Grátis, página inicial e planos](https://consultoriogratis.com.br/), lida em 27/12/2026 (só anunciado).
   - **E daí pro Calima:** a entrada com IA mais barata do mercado agora é R$ 29, mas com 5 consultas por mês; o uso real (ilimitado) sai a R$ 68, acima dos R$ 49,90 ilimitados do Calima, e a teleconsulta só vem no plano de R$ 119.

2. **Turi Saúde: escriba a R$ 249,90 com plano grátis de 10 transcrições por mês.** A Turi (São Paulo, diz atender Colo Saúde e Amil Espaço Saúde) não é prontuário: transcreve a consulta em tempo real, monta a nota por modelo, gera documentos pós-consulta (mais de 100 modelos, inclusive LME de alto custo), resume laudos e receitas por foto ou PDF destacando o alterado, e agenda pelo WhatsApp. O plano grátis tem 10 transcrições por mês, sem cartão; o Pro custa R$ 249,90 no mensal ou R$ 199,90 no anual (R$ 2.399), com brinde de microfone. O FAQ diz que o médico precisa avisar o paciente e cita a CFM 2.454/2026. Fonte: [Turi Saúde, planos](https://turisaude.com.br/planos) e [página inicial](https://turisaude.com.br/), lidas em 27/12/2026 (só anunciado).
   - **E daí pro Calima:** mais um escriba puro cinco vezes mais caro que o Calima; o plano grátis com cota mensal é o formato que ameaça o teste de 7 dias, mas 10 consultas por mês não sustentam um plantão.

![Turi Saúde, planos no celular](https://agente.cassiogon.tech/prints/a19fcb0a1a89df07318b923d7326098b.jpg)

3. **Tabela do WhatsApp de 1º/01/2027 mantém os preços do Brasil.** A Meta publicou a tabela em 11/12; mudam Índia, Indonésia e Colômbia. No Brasil seguem R$ 0,035 por mensagem de utilidade, autenticação e serviço (esta depois das 1.000 grátis por mês em cada número, regra desde 1º/10) e R$ 0,3217 por marketing; o próximo reajuste possível é 1º/04/2027. Sem forma de pagamento cadastrada, a Meta só entrega as 1.000 grátis. Fonte: [Instituto Davis, 23/12/2026](https://institutodavis.com.br/noticias/vendas/whatsapp-business-tarifas-2027-brasil-franquia/), que cita fornecedores credenciados; não achei o comunicado da própria Meta.
   - **E daí pro Calima:** o custo por mensagem do piloto da Secretária por médico não muda em janeiro; vale conferir se cada número do piloto tem forma de pagamento cadastrada, para não parar depois das 1.000 respostas do mês.

## Regulação

- **Anvisa:** só repercussão do P&R de SaMD versão 2 (já no relatório de 26/12), como em [O Fluminense](https://ofluminense.com.br/anvisa-software-dispositivo-medico-inteligencia-artificial-orientacoes-2026/).
- **CFM, ANPD, CFP, CFN, CFO, COFFITO, Cofen, App Store:** nada novo desde 26/12 (só artigos de blog sobre a CFM 2.454).
- **WhatsApp / Meta:** achado 3.

## Pressão de preço

- **Escriba ou prontuário com IA abaixo de R$ 49,90:** sim, com cota. Consultório Grátis a R$ 29 com 5 transcrições/mês (ilimitado a R$ 68). Turi Saúde de graça com 10 transcrições/mês. Nenhum ilimitado abaixo de R$ 49,90.
- **Tudo-em-um:** Consultório Grátis Avançado (R$ 119, com teleconsulta e 20 transcrições) não deixa os R$ 49,90 caros.
- **Teleconsulta avulsa abaixo de R$ 49,90:** nada novo (Samaris R$ 29,90 e ClickSaúde "a partir de R$ 19" já registrados).
- **Secretária por profissional abaixo de R$ 99,90:** nada novo.

## Comoditização

Consultório Grátis mostra o escriba virando item de ERP barato, mas por cota. Nenhuma big tech com ditado clínico em pt-BR; Meta e n8n sem novidade.

## Posicionamento

Sem mudança de recomendação. Nota para a varredura de amanhã: dois concorrentes passaram a ter escriba grátis ou barato com cota mensal (5 e 10); o argumento do Calima é "ilimitado por R$ 49,90".

---
Checado hoje: 10 buscas (prontuário com IA, secretária no WhatsApp, CFM, preço da API do WhatsApp, rodadas, outras profissões, teleconsulta avulsa, escribas globais, ANPD/Anvisa, Voa/iClinic/Doctoralia/Feegow/Amplimed) e 4 páginas (Instituto Davis, Turi Saúde início e planos, Consultório Grátis). Vistos e já registrados: SoulClinic, iClinic, Voa, MEDC/Aiva, HiDoctor, Prontuário IA, RMED, GestãoDS/Helô, Secretária IA, Cloudia, Syntia (R$ 247), Clara, blü, MEDX, Secretária Médica CRM, Telepatia, nProntu, Santé, Villo, ZenClinic, Doutor Chamada, Samaris, Teledoc, Consultar Médico, ClickSaúde, Escriba Médico, ProDoctor, Serena Notes. Dr. Smart Saúde é assinatura do paciente (R$ 29,90/mês), fora da avulsa.

Reserva: nenhuma página precisou dela. Nenhuma página tentou dar ordens.

## Implementações sugeridas

Concorrente estudado: **topSecretária** ([topgpt.com.br/topsecretaria](https://topgpt.com.br/topsecretaria)), cobertura **parcial**. Li planos e FAQ, funcionalidades, para médicos, prontuário, anamnese, agendamento, antecipação, remarcação do dia, retorno, receita eletrônica, a política de privacidade e um texto do blog, e tirei 2 prints. Não há central de ajuda, changelog, termos de uso, app nas lojas nem tela real do painel. Ficha em `Pesquisas/Concorrencia/fichas/topsecretaria.md`.

| ID | Sugestão | Tipo | Visto em (link e evidência) | Calima hoje | Nota | Esforço |
|---|---|---|---|---|---|---|
| S-038 | Remarcar o dia inteiro: o médico escolhe o dia do imprevisto e o dia novo, confere a lista de quem cabe e de quem fica de fora, e só então o app move cada consulta como hoje, com e-mail ao paciente | função | [topSecretária, remarcação do dia](https://topgpt.com.br/topsecretaria/remarcacao-do-dia) (só anunciada) | não tem: uma consulta por vez (`public/js/agenda-remarcar.js`) | 4 (1+0+3) | Pequeno a Médio; não depende da Apple |

Nenhuma nota mudou. A topSecretária entrou só como evidência (só anunciada, sem mudar a força no mercado) em S-001 (anamnese por link), S-015 (alertas no topo), S-023 (antecipação), S-027 (motivo no retorno), S-028 (receita cancelada visível à farmácia), S-029 (arquivo do paciente na ficha), S-034 (evolução que não se apaga) e S-022 (diz que é IA, a confirmar). A S-012 mudou de "não tem" para "tem em parte": a renovação de receita pelo portal já está no `main` do Calima (`server/lib/solicitacoes.js`, `public/js/portal/portal-solicitacoes.js`), dormente até a env; faltam pedir outro documento e avisar piora, então segue "nova".

Ficaram fora: C1 eletrônica com número do SNCR (já está nas pendências, Lote 2 do `PENDENCIAS.md`; a numeração passa a ser exigida na receita eletrônica de controle especial em 4/03/2027, pela RDC 1.000/2025, segundo a própria topSecretária), confirmação, retorno e retomada por WhatsApp (avisos ao paciente só por e-mail), orçamento assinado (odontologia sem conta no Calima) e registro de acesso da equipe (conta de um profissional).

**Design:** o site é honesto e bem organizado: toda função tem "Como funciona", "O que a clínica decide" e "O que fica de fora", e diz sem rodeio o que não faz (atestado, cobrança, escrever no prontuário). A remarcação do dia mostra a lista e espera um "SIM" antes de agir, o mesmo princípio da revisão obrigatória do Calima. O app em si não aparece: são só conversas simuladas e uma personagem ilustrada ([print no celular](https://agente.cassiogon.tech/prints/9fc2c4c8b77b7873f3e6dc4b09981b85.jpg)).

**Vale criar conta?** Não: as páginas públicas cobrem as funções, o cadastro liga um número à API da Meta e não há termos de uso publicados para conferir.
