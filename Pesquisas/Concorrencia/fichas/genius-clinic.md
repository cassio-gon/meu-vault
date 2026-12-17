---
title: Genius Clinic
estudado_em: 2026-12-17
site: https://geniusclinics.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Sistema de gestão de clínica com IA, para equipes de 1 a 20 profissionais (médico, dentista, psicólogo, nutricionista ou fisioterapeuta). Junta agenda, prontuário, uma secretária de IA no WhatsApp (a "Nina"), escuta da consulta que vira prontuário, teleconsulta própria, financeiro, NFS-e, TISS e estoque. O site lista 75 funções. Vende por demonstração e por contratação online, com R$ 990 de implantação, e é um ERP de clínica, não um app de plantão. Concorre com o Calima na escuta da consulta e na teleconsulta com IA, e com a Secretária IA no WhatsApp.

Cobertura parcial: o site é montado por JavaScript. O agente web não conseguiu ler nenhuma página (tempo esgotado, e só o cabeçalho com metadados pela última reserva) nem tirar print, e o download direto das imagens foi barrado pela rede da sessão. Li 10 páginas pelo Firecrawl (reserva): a inicial, planos, transcrição, gravação com consentimento, prontuário ao lado da câmera, alertas e tarefas, acompanhamento, anamnese enviada ao paciente e encaixes, mais o mapa do site. Não há app nas lojas, central de ajuda pública nem changelog. Os termos e a política de privacidade não foram lidos. Não vi nenhuma tela real: o site tem um carrossel de 8 "telas atuais com dados fictícios", mas não consegui abrir as imagens.

## Público e preço

- **Público:** clínicas e consultórios de 1 a 20 profissionais, de várias profissões; não atende hospital ([página inicial](https://geniusclinics.com.br/), 17/12/2026). Na parte de segurança, o site fala em "verificação de CRM obrigatória" e diz que "apenas médicos" acessam, o que não bate com a lista de profissões ([planos](https://geniusclinics.com.br/planos), 17/12/2026).
- **Preço:** um plano só, o "Genius AI Individual", a **R$ 149/mês** para 1 profissional e R$ 74,50 por profissional a partir do segundo, mais **R$ 990 de implantação** cobrados uma vez (em até 3 vezes). O anual tem 20% de desconto. Recepção, secretária, financeiro e gestor entram sem custo. Franquias do plano: 5.000 interações da Nina, **100 consultas com IA**, 25 imagens, 75 assinaturas, 300 NFS-e e 150 GB por mês; segundo o site, "franquias de uso nunca bloqueiam o atendimento" ([planos](https://geniusclinics.com.br/planos), 17/12/2026).
- **Teste e pagamento:** não há teste grátis anunciado, só demonstração de 30 minutos. A contratação pede cartão de crédito, com checkout por Pix ou cartão. O plano mensal cancela com 30 dias de aviso e sem multa ([página inicial, perguntas frequentes](https://geniusclinics.com.br/), 17/12/2026).

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Escuta da consulta (GeniusIA) | Um clique grava o atendimento, separa as vozes de médico e paciente e organiza em seções para revisão e assinatura; áudio e transcrição ficam guardados | só anunciada | [transcrição clínica](https://geniusclinics.com.br/funcionalidades/geniusia-transcricao-clinica), 17/12/2026 | **tem em parte**: ditado no presencial (`public/js/recorder.js`) e duas pontas só na teleconsulta (`public/js/tele/tele-transcricao.js`); o áudio não fica guardado. É a **S-004** (evidência só anunciada, não muda a nota) |
| Prontuário gerado por IA com diagnóstico e conduta | "Gera anamnese, exames, diagnóstico, conduta, prescrição e evolução"; também "sugere possíveis diagnósticos, exames complementares" | só anunciada | [página inicial](https://geniusclinics.com.br/), 17/12/2026 | **fora**: o Calima monta o texto por código, só com o que foi ditado (`public/js/template.js`), e a Sugestão IA foi retirada em 30/09/2026. Não vira sugestão |
| Assistente clínico (bulário, interações, CID) e sugestão de condutas | Chat clínico e sugestões "baseadas em guidelines" | só anunciada | [página inicial, cartões de funções](https://geniusclinics.com.br/), 17/12/2026 | **fora**: apoio à decisão clínica, o mesmo motivo da retirada da Sugestão IA. A parte de interações soma evidência só anunciada à **S-006** (a confirmar) |
| Gravação da teleconsulta com consentimento e aviso na tela | O paciente autoriza antes; "um aviso visível mostra para os dois lados que a consulta está sendo gravada"; quem recusa segue sem gravação | só anunciada | [gravação com consentimento](https://geniusclinics.com.br/funcionalidades/gravacao-com-consentimento), 17/12/2026 | **tem em parte**: termo antes da sala, com o aceite registrado (`public/js/portal/portal-sala.js`); durante a chamada, nada avisa o paciente. É a **S-019** (evidência só anunciada, não muda a nota) |
| Chat ao lado do vídeo | Orientações, links e arquivos sem sair da chamada; o histórico vai para o prontuário | só anunciada | [planos, seção da teleconsulta](https://geniusclinics.com.br/planos), 17/12/2026 | **não tem**: é a **S-017** (evidência só anunciada, não muda a nota) |
| Prontuário ao lado da câmera | Tela dividida entre vídeo e prontuário editável; em tela pequena, alterna por abas; salva mesmo se a conexão oscilar | só anunciada | [prontuário ao lado da câmera](https://geniusclinics.com.br/funcionalidades/prontuario-ao-lado-da-camera), 17/12/2026 | **tem**: anotações do médico durante a teleconsulta (`public/js/tele/tele-ui.js`, `public/js/tele/tele-notas.js`) |
| Sala de espera virtual com teste de câmera e microfone | O paciente testa câmera, microfone e conexão, e o médico decide quando ele entra | só anunciada | [planos, seção da teleconsulta](https://geniusclinics.com.br/planos), 17/12/2026 | **tem**: prévia de câmera e microfone nas duas salas de espera (`public/js/tele/tele-previa.js`, `public/js/portal/portal-espera.js`) |
| Teleconsulta por link público, sem instalar nada e sem cota | Sala WebRTC própria, link pelo WhatsApp, sem cobrança por teleconsulta | só anunciada | [página inicial](https://geniusclinics.com.br/), 17/12/2026 | **tem**: teleconsulta por link fixo incluída no plano (`public/js/teleatendimento-ui.js`, `site/index.html`) |
| Anamnese enviada ao paciente | Formulário próprio enviado por link, que o paciente responde no celular; as respostas chegam ao prontuário para revisão | só anunciada | [anamnese enviada ao paciente](https://geniusclinics.com.br/funcionalidades/anamnese-online), 17/12/2026 | **não tem**: é a **S-001** (evidência só anunciada, não muda a nota) |
| Encaixes e lista de espera | Lista de quem quer antecipar, com dia e turno preferidos; quando alguém cancela, o sistema mostra quem cabe no horário e o convite vai pelo WhatsApp | só anunciada | [encaixes e lista de espera](https://geniusclinics.com.br/funcionalidades/encaixes-e-lista-de-espera), 17/12/2026 | **não tem**: é a **S-023** (evidência só anunciada, não muda a nota) |
| Alertas e tarefas do dia | Pendências financeiras, clínicas e de agenda (ex.: "paciente sem retorno") viram alertas por perfil, com link para resolver | só anunciada | [alertas e tarefas](https://geniusclinics.com.br/funcionalidades/alertas-e-tarefas), 17/12/2026 | **tem em parte**: lembrete do retorno no dia (`server/lib/lembretes-agenda.js`, `public/js/paciente-retorno.js`). A nota do retorno é a **S-027** (só anunciada, não muda a nota) |
| Acompanhamento de protocolo | Sessões com datas calculadas, faltas e pausas destacadas e aviso perto do fim para marcar o retorno | só anunciada | [acompanhamento e repescagem](https://geniusclinics.com.br/funcionalidades/acompanhamento-e-repescagem), 17/12/2026 | **a confirmar**; fora do foco do plantonista e só anunciada. Não vira sugestão |
| Secretária de IA no WhatsApp ("Nina") | Responde, agenda, confirma, remarca, "tenta salvar o cancelamento" e reativa quem sumiu; há página de passagem para humano | só anunciada | [página inicial](https://geniusclinics.com.br/), 17/12/2026 | **tem** (Secretária IA no WhatsApp pelo n8n, fora do repo calima; ver `workstations/Secretaria_IA/`). "Salvar o cancelamento" e "reativar quem sumiu" são marketing ativo: fora do escopo |
| Assinatura digital no sistema | Receita, atestado e laudo assinados dentro do sistema (75 assinaturas por mês no plano) | só anunciada | [página inicial](https://geniusclinics.com.br/), [planos](https://geniusclinics.com.br/planos), 17/12/2026 | **tem em parte**: o PDF sai do app e a assinatura é feita no assinador do médico (VIDaaS), fora do app (`public/js/documento-view.js`). Assinar dentro do app já é tema conhecido: sem sugestão hoje |
| Gestão (financeiro, NFS-e, TISS, glosas, estoque, CRM, painel de TV, predição de falta) | Módulos de ERP de clínica | só anunciada | [página inicial](https://geniusclinics.com.br/) e [mapa do site](https://geniusclinics.com.br/funcionalidades), 17/12/2026 | **fora**: cara de ERP, que o `PRODUCT.md` rejeita |
| Segurança | AES-256, MFA obrigatório, termo de responsabilidade assinado pelo médico e trilha de auditoria; "dados anonimizados" sem dizer o quê | só anunciada | [planos, Segurança & Compliance](https://geniusclinics.com.br/planos), 17/12/2026 | **tem**, por outro caminho: nome cifrado no aparelho e trocado por [PACIENTE] antes da IA (`public/js/anonymize.js`) |

## Design e estrutura

Não deu para ver o app: nenhuma tela abriu (veja a Cobertura). A página de venda é longa, com argumentos de faturamento ("toda falta é uma cadeira que você já pagou"), conta de quanto se perde com faltas e uma tabela "Genius Clinic vs. outros". É o tom de ERP com painel e indicadores que o `PRODUCT.md` rejeita. Duas ideias de estrutura valem como referência, ainda só anunciadas: em tela pequena, o vídeo e o prontuário alternam por abas em vez de se espremerem lado a lado; e o aviso de gravação aparece para os dois lados (base da S-019). Não dá para contar toques nem avaliar primeiro uso, estados vazios ou erros.

## Lacunas

- Nenhuma tela real do produto. O carrossel do site não abriu, e não há app nas lojas, central de ajuda nem vídeo público.
- Termos de uso e política de privacidade não lidos (a página existe em `/politica-de-privacidade`).
- Onde fica a transcrição, qual modelo de IA e se o nome do paciente vai à IA: o site não diz.
- Se o plano tem versão para psicólogo e nutricionista (o texto de segurança fala só em CRM).
- O que acontece quando passa das 100 consultas com IA por mês ("nunca bloqueiam", sem preço do excedente).
- Fontes que não abriram: todas as páginas pelo agente web (tempo esgotado), os prints e as imagens do carrossel (rede barrada).

## Vale criar conta?

Não. Não há teste grátis: a contratação pede cartão e cobra R$ 990 de implantação, além da mensalidade ([planos](https://geniusclinics.com.br/planos), 17/12/2026). O que falta descobrir (as telas) não justifica pagar.
