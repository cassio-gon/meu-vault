---
title: Sugestões de implementação — concorrentes do Calima
area: Concorrencia
tags: [concorrencia, calima, sugestoes]
source: routine
---

# Sugestões de implementação (lista única)

> Alimentada todo dia pela rotina "Vigia de concorrência — diário". As fichas dos concorrentes ficam em `fichas/`.
> **Nota (0 a 10)** = valor para o médico ou paciente (0–4) + força no mercado (0–3) + encaixe no Calima (0–3).
> O esforço não entra na nota. Se esbarrar em privacidade, Anvisa, Apple ou CFM, a nota é no máximo 2.
> **Status:** nova, aprovada, descartada ou feita. Só o Cássio aprova ou descarta. A aprovada vai para
> `workstations/Calima/PENDENCIAS.md` numa sessão local, e nada é implementado sozinho.
> A descartada só volta com fato novo. Os IDs (S-001, S-002…) são únicos no arquivo inteiro e não são reutilizados.
> **Conferência antes de entregar:** na ficha, toda linha "tem em parte", "não tem" ou "a confirmar" diz o destino: o ID
> da sugestão ou o motivo de não entrar (já nas pendências, fora do escopo, só anunciada, limite do dia…). "Só anunciada"
> não basta para deixar de fora uma função central (escutar a consulta, prontuário, documentos, teleconsulta): antes,
> procure a função na ajuda de outros concorrentes. "Não tem" sem arquivo citado vira "a confirmar". A cobertura só é
> "boa" se as telas ou a ajuda mostrarem as funções centrais; senão, é "parcial".

## Com nota (da maior para a menor)

| ID | Sugestão | Tipo | Nota (V+M+E) | Esforço | Visto em (link e evidência) | Calima hoje (arquivo) | Status | Criada | Atualizada |
|---|---|---|---|---|---|---|---|---|---|
| S-004 | Escutar e transcrever a consulta presencial inteira (médico e paciente), com consentimento do paciente e revisão do médico | função | 7 (4+1+2) | Grande (gravação longa em trechos, consentimento presencial, textos do site e de privacidade, passe de risco) | [iClinic, ajuda](https://suporte.iclinic.com.br/pt-br/como-utilizar-o-prontu%C3%A1rio-por-voz-no-afya-iclinic) (documentada; só no computador, separa as vozes, e o resumo é copiado e colado no prontuário); [iazzo](https://www.iazzo.com.br/) (só anunciada) | tem em parte: no presencial, o gravador é o do ditado (`public/js/recorder.js`, `public/js/app.js`), com envio de até 25 MB (`server/routes/transcribe.js`); as duas pontas só são transcritas na teleconsulta (`public/js/tele/tele-transcricao.js`) | nova | 2026-12-01 | 2026-12-01 |
| S-001 | Questionário de pré-consulta no portal: o paciente responde antes (uma pergunta por tela, salva a cada resposta) e a resposta entra como anotação para o médico revisar, sem sobrescrever o que já existe; resposta cifrada para o médico | função | 6 (2+2+2) | Médio a Grande (portal novo, cifra pelo escrow, leitura na ficha; não depende da Apple) | [Feegow, ajuda](https://ajuda.feegow.com/support/solutions/articles/67000700260-como-enviar-formul%C3%A1rio-de-pr%C3%A9-atendimento-ao-paciente-) (documentada); [Amplimed, ajuda](https://conhecimento.amplimed.com.br/question%C3%A1rios-amplimed) (documentada); [iazzo](https://www.iazzo.com.br/formularios) (só anunciada) | não tem: check-in de um botão (`public/js/portal/portal-checkin.js`); sem pré-consulta/questionário/triagem em `public/`, `server/`, `site/` | nova | 2026-12-01 | 2026-12-01 |
| S-002 | Dependentes no portal do paciente: o responsável marca e acompanha consulta de filho ou pai na própria conta | função | 5 (2+1+2) | Grande (conta e cifra por pessoa no escrow; passe de risco de cripto) | [iazzo, notas da versão 2.0.1 na App Store](https://apps.apple.com/br/app/iazzo/id6760678662) (documentada) | não tem: uma conta por pessoa (`cadastrar` em `public/js/portal/portal-auth.js`) | nova | 2026-12-01 | 2026-12-01 |

## A confirmar (sem nota)

| ID | Sugestão | Tipo | Visto em (link e evidência) | O que falta confirmar | Status | Criada | Atualizada |
|---|---|---|---|---|---|---|---|

## Travadas (nota máxima 2)

| ID | Sugestão | Tipo | Nota (V+M+E, limitada a 2) | Motivo e fonte da regra | Visto em (link e evidência) | Status | Criada | Atualizada |
|---|---|---|---|---|---|---|---|---|
| S-003 | Análise de exame laboratorial por IA, sob pedido do médico | função | 2 (bruta 3+1+1) | Interpretar exame é apoio à decisão clínica: o mesmo motivo que tirou a "Sugestão IA" em 30/09/2026 (Apple tratou como software de diagnóstico; registro na Anvisa pela RDC 657/2022). Fonte: `workstations/Calima/MEMORY.md` e `APP-STORE.md` (claude-config) | [iazzo, termos item 10](https://www.iazzo.com.br/termos.html) (documentada, GPT-4o) | nova | 2026-12-01 | 2026-12-01 |
