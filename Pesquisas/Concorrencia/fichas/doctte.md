---
title: Doctte
estudado_em: 2027-01-01
site: https://www.doctte.com/
cobertura: parcial
area: Concorrencia
source: routine
---

# Doctte

## Resumo

Sistema de clínica com CRM, feito em Belém (PA) pela Tecnologia Criativa Cinematográfica (CNPJ 61.110.803/0001-93, segundo os termos). Junta agenda, prontuário com escriba por voz (LiveScribe), teleconsulta, secretária de IA no WhatsApp oficial e no Instagram que manda link de Pix ou cartão e confirma o horário quando o pagamento cai, financeiro, TISS, estoque, marketing (anúncios com Meta CAPI), TV de chamada e uma "gerente de IA" (Dotti) com 46 rotinas programadas e servidor MCP. O alvo é a clínica e o consultório que querem tudo num lugar só. É o oposto do Calima em escopo: um ERP clínico completo, pensado para computador e tablet, com cotas mensais de minutos por recurso. Apareceu no vigia em 31/12/2026.

## Público e preço

- Médico, enfermeiro, gestor; diz atender psicologia, nutrição, odontologia, fisioterapia e várias especialidades médicas com abas próprias ([página inicial, FAQ](https://www.doctte.com/), 01/01/2027).
- **Start:** R$ 80/mês (R$ 67 no anual), sem escriba e sem teleconsulta; grátis por 6 meses para quem tem até 24 meses de registro ([planos](https://www.doctte.com/pricing), lido em 31/12/2026).
- **Pro:** R$ 150/mês ou R$ 1.500/ano; 2 usuários, 300 min/mês de escriba, 1.200 participante-minutos de vídeo (~600 min de consulta 1:1) e 60 min de gravação, 300 interações da secretária de IA ([página inicial](https://www.doctte.com/) e [tutorial do escriba](https://www.doctte.com/tutoriais/escriba-ia-livescribe-soap-doctte), 01/01/2027).
- **Elite:** R$ 450/mês; 900 min de escriba e 6.000 participante-minutos de vídeo.
- Excedente: R$ 0,29/min de escriba, R$ 0,09 por participante-minuto de vídeo, com teto de gasto em R$ 0 por padrão e carteira pré-paga por Pix.
- 14 dias grátis sem cartão; promoção de R$ 300 em anúncios ao pagar a primeira mensalidade do Pro; migração de dados feita pela equipe.
- Instalação como PWA, "feito para computador e tablet"; não há app nas lojas para o profissional ([download](https://www.doctte.com/download), 01/01/2027). Existe um app do paciente, "Doctte Saúde" (não aberto hoje).

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Escriba da consulta inteira (LiveScribe) | Escuta a conversa presencial ou a teleconsulta, transcreve ao vivo, monta o SOAP, lista "fatos" com o campo de destino para adicionar ou dispensar um a um; botão "Encerrar e Gerar SOAP" | vista em tela (imagem real do app no tutorial) e documentada | [tutorial do LiveScribe](https://www.doctte.com/tutoriais/escriba-ia-livescribe-soap-doctte), [print](https://agente.cassiogon.tech/prints/94977e3a34319951afe9a82a57c6eb76.jpg), 01/01/2027 | tem em parte: na teleconsulta transcreve as duas pontas (`public/js/tele/tele-transcricao.js`); no presencial só o ditado do médico (`public/js/recorder.js`). Evidência somada à S-004 |
| Consentimento do paciente antes do escriba | Modal obrigatório; se o paciente recusar, segue por digitação | documentada | [tutorial do LiveScribe](https://www.doctte.com/tutoriais/escriba-ia-livescribe-soap-doctte), 01/01/2027 | faz parte da S-004; o registro por consulta é dos D1–D4 da CFM 2.454, em espera |
| Pausar e retomar a escuta | Botões Pausar, Retomar, Parar, Cancelar | documentada | mesmo tutorial | tem: o ditado vai em partes que se somam ("Pode ditar mais", `public/js/app.js`) |
| Escolher o microfone | Caixa "Microfone" na gravação, com aviso de que trocar no meio interrompe | vista em tela | [print](https://agente.cassiogon.tech/prints/ee955f5d41511db7cf242d0ca7ba65ec.jpg), 01/01/2027 | tem em parte: só na teleconsulta (`public/js/tele/tele-previa.js`). Evidência somada à S-041 (nota 4 → 5) |
| Notas digitadas junto da escuta | "Notas silenciosas" que a IA considera no SOAP | documentada | tutorial do LiveScribe | tem: a transcrição é editável e aceita texto digitado antes de gerar (`public/index.html`, `#inp-transcricao`); há também Anotações fora da IA (`public/js/anotacoes.js`) |
| Copiloto de perguntas e alertas | Sugere perguntas que faltaram e aponta "red flags" com hipóteses (no print: síndrome compartimental, TVP) | vista em tela | [print](https://agente.cassiogon.tech/prints/ee955f5d41511db7cf242d0ca7ba65ec.jpg) | tem em parte: o atendimento integrado aponta o que falta (planos pagos). A parte de hipóteses fica fora: é o tipo de apoio diagnóstico que levou à retirada da Sugestão IA em 30/09/2026 |
| Rascunho local contra queda de internet | Texto e transcrição guardados no navegador e sincronizados em marcos | documentada | [tutorial da Sala Médica](https://www.doctte.com/tutoriais/sala-medica-da-doctte-1-0), 01/01/2027 | tem em parte: rascunho do atendimento restaurado depois de uma queda (`public/js/rascunho.js`); o áudio não transcrito se perde ao fechar. Já é a S-010 (não somei: o texto da Doctte fala de rascunho, não de áudio) |
| Alertas de interação e alergia ("Doctte Central") | Resumo com escore de risco, tendência de vitais, alertas de interação e alergia | documentada só em texto | tutorial da Sala Médica | a confirmar: evidência somada à S-006, que segue sem nota |
| Prescrição e exames sugeridos por IA | "Sugestão assistida de medicamentos e exames" | só anunciada | [página inicial](https://www.doctte.com/) | fora: sugestão clínica por IA esbarra na retirada da Sugestão IA (30/09/2026) |
| Receita com assinatura ICP-Brasil e QR de validação | Assinatura PAdES dentro do sistema, validação pública em `/validar-documento` | documentada | tutorial da Telemedicina | tem em parte: a assinatura é no VIDaaS, fora do app, e o PDF segue o padrão do validador do ITI (`public/js/pdf-iti.js`) |
| Teleconsulta com sala de espera e termo | Link por WhatsApp, sem instalar; o paciente confirma nome, cidade e UF e aceita o TCLE; se não marcar, o médico registra o consentimento verbal | documentada | [tutorial da Telemedicina](https://www.doctte.com/tutoriais/telemedicina-integrada-2a-tela-doctte), 01/01/2027 | tem: link fixo, sala pelo navegador e termo antes de entrar (portal); cidade e UF não conferido |
| Aviso de sinal baixo e "Modo Leve" | Selo "Sinal Baixo"; o Modo Leve reduz o vídeo para preservar o áudio | documentada | tutorial da Telemedicina | tem em parte: frase de conexão por sentido (`public/js/tele/tele-conexao.js`) e câmera que desliga à mão (`public/js/tele/tele-controles.js`), sem ligar uma coisa à outra → **S-045** |
| Vídeo em segunda tela e atendimento conjunto com técnico | Janela só do vídeo para quem tem dois monitores; técnico e médico na mesma sala | documentada | tutorial da Telemedicina | não entra: o Calima é feito para o celular do plantonista; atendimento a três muda a estrutura |
| Gravação da teleconsulta na nuvem | Opcional, 30 dias de retenção | documentada | tutorial da Telemedicina | fora: o Calima não grava áudio no servidor, por princípio (PRODUCT.md e invariante 2) |
| Consulta por demanda (plantão virtual) | O profissional liga "disponível agora", cobra antes e manda o link | documentada (changelog) | [changelog 1.5](https://www.doctte.com/atualizacoes/doctte-1-5-acoes-programadas-dotti-consulta-por-demanda-mcp), 01/01/2027 | tem: "Consulta agora" no portal (`public/js/portal/portal-consultas.js`, `public/js/portal/portal-api.js`) |
| Secretária de IA que confirma ao pagar | WhatsApp oficial e Instagram; link de Pix ou cartão com pré-reserva; confirma quando o pagamento cai | documentada (changelog) | changelog 1.5 | tem: a Secretária IA cobra antes de confirmar (lado do paciente); o add-on por médico está em piloto |
| Remarcar em lote | Realoca ou convida cada paciente a escolher data nova, sem perder o sinal pago | só anunciada (a página do changelog 1.4.1 deu 404) | [página inicial, FAQ](https://www.doctte.com/) | não tem: já é a S-038 (evidência somada, não conta) |
| Servidor MCP (Claude, ChatGPT etc.) | 43 ferramentas por OAuth 2.1 | documentada (changelog) | changelog 1.5 | não tem: já é a S-021, travada pelo invariante 2 (evidência somada) |
| Pré-consulta no celular | Formulário condicional que entra na anamnese em um clique | só anunciada na página inicial; o changelog 1.3.2 não foi aberto | [página inicial](https://www.doctte.com/) | já é a S-001 (não somei sem abrir a documentação) |
| Módulos por especialidade | 28 abas (odontograma, escalas de psicologia, body map, plano alimentar etc.) | documentada | tutorial da Sala Médica | tem em parte: profissões e modelos em `public/js/profissoes.js`; a psicologia em piloto. Fora do foco do dia |
| Financeiro, TISS, estoque, TV de chamada, anúncios | Módulos de gestão de clínica | só anunciada / documentada | página inicial | fora: cara de ERP, que o PRODUCT.md rejeita |

## Design e estrutura

Vi duas telas reais do app, publicadas no tutorial da Sala Médica (a página de venda e o print do site bateram numa verificação de navegador da Vercel, que não contornei):

- **Sala Médica no computador** ([print](https://agente.cassiogon.tech/prints/ee955f5d41511db7cf242d0ca7ba65ec.jpg)): três colunas. À esquerda, uma barra de "Grau de preenchimento 67%" e uma lista longa de módulos (Plano Odontológico, Prescrição de Exercícios, Avaliação Nutricional… numa consulta de cardiologia); no meio, um editor de texto rico com "DOCUMENTO", template e blocos; à direita, o painel "Consulta ao Vivo" com microfone, minutos restantes (900), abas Transcrição, SOAP, Fatos e Copiloto, e "Encerrar e Gerar SOAP". No topo, cronômetro, "Fechar ao vivo", "Focar Prontuário", "Encerrar Consulta" e selos de pendência, alerta e sincronização.
- **Fatos detectados** ([print](https://agente.cassiogon.tech/prints/94977e3a34319951afe9a82a57c6eb76.jpg)): cada fato vem com o tipo (sintoma, dor), o campo de destino ("Prontuário → Queixa / HMA") e os botões Adicionar e dispensar; um aviso verde confirma o que entrou.

O que funciona: o destino de cada informação fica visível antes de entrar no prontuário, e o selo "Prontuário sincronizado" tranquiliza quanto à queda de rede. O que não funciona para o público do Calima: é uma tela de desktop densa, com dezenas de botões e módulos de outras profissões na mesma barra, o contrário da revisão curta no celular que o DESIGN.md pede; e o copiloto mostra hipóteses diagnósticas, que o Calima não pode mostrar. Não deu para ver o primeiro uso, os estados vazios, a versão no celular nem os erros.

## Lacunas

- Não abertos: página de planos hoje (lida ontem), app do paciente "Doctte Saúde", tutorial da agenda, changelogs 1.1 a 1.4 (o 1.4.1 deu 404), política de privacidade e DPA, página de segurança, vídeos.
- Prints do site: bloqueados pela verificação de navegador da Vercel; não contornei.
- Não há app nas lojas para o profissional, então não há avaliações para ler.
- Não vi: qual provedor faz a transcrição e a IA, nem se o nome do paciente vai a ela (os termos só falam de criptografia em trânsito e em repouso, e citam Daily.co, Google Agenda e WhatsApp como terceiros).

## Vale criar conta?

Não. O que importa (escriba, revisão, teleconsulta) aparece no tutorial com telas reais, e o resto é gestão de clínica que o Calima não quer. Para registro: o teste é de 14 dias sem cartão; o primeiro acesso pede a declaração de categoria (médico com CRM, enfermeiro com Coren ou gestor) e declara que os dados do cadastro são verídicos, sob pena de falsidade; os termos proíbem engenharia reversa e "automatizar o acesso por meios não autorizados", e não falam de uso por concorrente nem de cópia manual ([termos de uso, versão 1.1, atualizada em 28/12/2026](https://www.doctte.com/legal/termos-de-uso)). Li os termos inteiros.

## Histórico

- 2027-01-01: ficha criada (cobertura parcial). Sugestão nova: S-045. Evidência somada a S-004, S-006, S-021, S-038 e S-041 (esta de 4 para 5).
