---
title: ClinistIA
estudado_em: 2026-12-07
site: https://clinistia.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

# ClinistIA

## Resumo

Secretária de IA no WhatsApp do consultório, pela API oficial da Meta (Cloud API, com Coexistência), com agenda, cobrança por Pix, orçamento e um prontuário simples. Responde, marca, confirma, remarca e passa para uma pessoa qualquer pergunta clínica. O que ela mais vende é a "leitura do consultório": a IA lê agenda, conversas e dinheiro e propõe ações (retorno vencido, orçamento parado, horário vazio) para o dono aprovar. Público: médicos e dentistas autônomos, e também psicologia, fisioterapia, nutrição e estética. De R$ 149,90 a R$ 1.399,90/mês, com teto de respostas da IA. Diz com todas as letras que não emite receita nem atestado com ICP-Brasil e não é certificada SBIS/CFM. Não achei ditado nem IA escrevendo o prontuário. É a referência mais próxima do add-on "Secretária por médico", não do prontuário por voz. Cobertura **parcial**: o site e os termos são detalhados e funcionam como documentação, mas não há app nas lojas, central de ajuda nem changelog, e as telas do painel no site são montagens com dados inventados. A única tela real vista é a de login.

## Público e preço

- Público declarado: "médicos e dentistas que atendem no próprio consultório", com páginas para psicologia, fisioterapia, nutrição, dermatologia e estética ([sobre](https://clinistia.com.br/sobre), [médicos](https://clinistia.com.br/medicos), [psicólogos](https://clinistia.com.br/psicologos), lidos em 07/12/2026).
- Preço ([planos](https://clinistia.com.br/planos), 07/12/2026; igual a 05/12, mais o Clínica+):

| Plano | Mensal | Anual | Respostas da IA/mês | Profissionais |
|---|---|---|---|---|
| Essencial | R$ 149,90 | R$ 1.499 | 300 | 1 |
| Pro | R$ 299,90 | R$ 2.999 | 700 | 1 |
| Pro Duo | R$ 449,90 | R$ 4.499 | 1.000 | 2 |
| Clínica | R$ 799,90 | R$ 7.999 | 2.000 | até 5 |
| Clínica+ | R$ 1.399,90 | R$ 13.999 | 4.000 | até 15 |

- Mensagens ilimitadas; os modelos aprovados da Meta (lembretes) são pagos pela clínica direto à Meta, "R$ 10 a R$ 30/mês" num consultório solo. Sem fidelidade.
- Teste de 7 dias **com cartão** (10 dias no Clínica+), que só começa a contar quando o WhatsApp é conectado ([sobre](https://clinistia.com.br/sobre)).
- Programa para agências com comissão recorrente ([agências](https://clinistia.com.br/agencias)): fora do escopo do Calima.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Atendimento no WhatsApp pela API oficial | Cloud API no número da clínica; a Coexistência mantém o app Business no celular | documentada | [sobre](https://clinistia.com.br/sobre), [transparência da IA](https://clinistia.com.br/transparencia-da-ia), 07/12/2026 | tem, fora do repo: a Secretária IA do Cássio usa a Cloud API (n8n + Chatwoot; `workstations/Secretaria_IA/MEMORY.md`); no repo, só o botão do portal (`public/js/portal/portal-whats.js`). O add-on por médico está em piloto |
| Áudio e foto do paciente | Transcreve o áudio e responde em texto; áudio ambíguo vai para a equipe; "entende foto" | documentada | [blog: áudio no WhatsApp](https://clinistia.com.br/blogs/audio-no-whatsapp-da-clinica), [transparência](https://clinistia.com.br/transparencia-da-ia), 07/12/2026 | a confirmar: depende do workflow da secretária (fora do repo calima). A v2.12 tem marcador para foto sem legenda (`workstations/Secretaria_IA/MEMORY.md`) |
| Passar para uma pessoa | Pergunta clínica, remédio, sintoma ou urgência interrompe a IA e avisa por e-mail; "Assumir conversa" cala a IA por um tempo; responder pelo celular também cala | documentada | [transparência](https://clinistia.com.br/transparencia-da-ia), [blog: IA responde errado](https://clinistia.com.br/blogs/ia-responde-errado-para-meu-paciente), 07/12/2026 | tem, fora do repo: pausa da IA quando o humano responde e encaminhamento com motivo (v2.10 e v2.12, `workstations/Secretaria_IA/MEMORY.md`) |
| Tom da IA e instruções próprias | Três tons, instruções livres, espera de 1 a 20 s antes de responder, mostrar ou não o valor | documentada (painel "Ajustar a IA" na demo pública) | [demo](https://clinistia.com.br/demo), [blog: o que a IA precisa saber](https://clinistia.com.br/blogs/o-que-a-ia-precisa-saber-sobre-sua-clinica), 07/12/2026 | não tem tela: no piloto, "personalizar" é o Cássio mudar o prompt (`workstations/Secretaria_IA/PILOTO-MULTI-MEDICO.md`). Fora das sugestões: a tela de ajuste é o passo 4 do roteiro do add-on, já planejado |
| Filtro de quem não é paciente | Reconhece fornecedor ou currículo e para de responder, com o motivo escrito | documentada | [sobre](https://clinistia.com.br/sobre), 07/12/2026 | a confirmar (fora do repo). Fora das sugestões: conforto, valor baixo |
| Agenda própria, vários profissionais e locais | Lê a agenda real; nunca marca sobre horário ocupado; sessão recorrente | documentada; montagem no site | [sobre](https://clinistia.com.br/sobre), [planos](https://clinistia.com.br/planos), 07/12/2026 | tem: agenda e locais (`public/js/agenda-form.js`, `server/lib/agenda-paciente.js`). A secretária ainda não usa a agenda do Calima: é a fase de "retaguarda" (`docs/superpowers/specs/2026-10-01-secretaria-retaguarda-calima-design.md`, citado em `PILOTO-MULTI-MEDICO.md`) |
| Página pública de autoagendamento | Link próprio da clínica | documentada | [planos](https://clinistia.com.br/planos), 07/12/2026 | tem: portal com agenda e link fixo de teleconsulta (`public/js/portal/`, `server/routes/consulta-link.js`) |
| Confirmação, lembrete e pós-consulta | Confirma dias antes com botão de remarcar, lembra na véspera; quem não responde vira pendência | documentada | [sobre](https://clinistia.com.br/sobre), 07/12/2026 | tem em parte: lembretes de agenda (`server/lib/lembretes-agenda.js`); aviso ao paciente só por e-mail, por decisão (modelo pago da Meta fica fora). Fora das sugestões: regra do vigia |
| Retorno por tipo de consulta e reativação | Prazo de retorno, follow-up, reaquecimento, campanhas | documentada | [médicos](https://clinistia.com.br/medicos), 07/12/2026 | tem em parte: "retorno em X dias" decidido na ficha, com lembrete e retorno vencido (`server/lib/retorno.js`, `public/js/paciente-retorno.js`); campanha de reativação é busca de cliente, que o próprio `retorno.js` descarta (CFM) |
| Assistente de negócio ("leitura do consultório") | Propostas diárias com número e origem (retorno vencido, orçamento parado, horário vazio), aprovadas com um clique; chat de perguntas sobre o negócio | documentada; montagem no site | [médicos](https://clinistia.com.br/medicos), [sobre](https://clinistia.com.br/sobre), 07/12/2026 | não tem. Fora das sugestões: é painel de gestão; o `PRODUCT.md` rejeita cara de painel de SaaS genérico e o Calima não vende gestão |
| Orçamento, Pix e comprovante | Orçamento por link; comprovante de Pix enviado na conversa vira recebimento com um clique; sem boleto, NF nem TISS | documentada | [planos](https://clinistia.com.br/planos), [sobre](https://clinistia.com.br/sobre), 07/12/2026 | tem de outro jeito: cobrança automática pelo Asaas, Pix ou cartão (`server/lib/agenda-paciente.js`); orçamento não se aplica ao Calima |
| Prontuário com modelos por especialidade | Modelos editáveis, salva sozinho, odontograma, medidas em série, IMC, idade gestacional, anexos até 2 GB | documentada | [sobre](https://clinistia.com.br/sobre), [planos](https://clinistia.com.br/planos), 07/12/2026 | tem em parte: prontuário por voz com seções fixas (`public/js/prontuario-secoes.js`) e rascunho no aparelho (`public/js/rascunho.js`); medidas em série e IG fora do público de plantão, só na ficha |
| Registro finalizado não se edita | A correção vira registro novo | documentada | [sobre](https://clinistia.com.br/sobre), 07/12/2026 | tem: registro selado, correção por "Reavaliar" (`server/routes/records.js`, barreira de imutabilidade) |
| Alertas clínicos no topo da ficha | Alerta fixo mostrado no topo do paciente | documentada (só citado, sem tela) | [sobre](https://clinistia.com.br/sobre), 07/12/2026 | tem em parte: alergia é campo de cada atendimento e a reavaliação a carrega (`public/js/prontuario-secoes.js`, `docs/superpowers/specs/2026-07-16-reavaliacao-rapida-design.md`); a ficha não guarda alerta nem alergia (busca por "alerg" vazia em `public/js/paciente*.js`). Destino: **S-015** |
| Anamnese que o paciente responde por link | Página por link, resposta entra no cadastro | documentada | [sobre](https://clinistia.com.br/sobre), 07/12/2026 | não tem: check-in de um botão (`public/js/portal/portal-checkin.js`). Destino: **S-001** (nova fonte) |
| Dependente na ficha do responsável | Ligação entre fichas do lado da clínica | documentada | [sobre](https://clinistia.com.br/sobre), 07/12/2026 | não tem; a S-002 trata do lado do paciente (portal), não é a mesma função. Fora das sugestões hoje: valor baixo para o plantão |
| Receita, atestado e assinatura | Negativa clara: não emite com ICP-Brasil e indica Memed ou o assinador do CFM | documentada (negativa) | [sobre](https://clinistia.com.br/sobre), 07/12/2026 | tem: receita, C1, atestado, exames e encaminhamento, assinatura no VIDaaS (`public/js/receita-ui.js`, `public/js/documento-view.js`) |
| Ditado ou IA no prontuário | Nada encontrado, nem a favor nem contra | — | — | tem: é o centro do Calima (`public/js/recorder.js`, `server/lib/prontuario-prompt.js`) |
| Teleconsulta | Só "o local pode ser o link da sessão online" na psicologia; sem vídeo próprio anunciado | só anunciada (indireta) | [psicólogos](https://clinistia.com.br/psicologos), 07/12/2026 | tem: sala própria e transcrição das duas pontas (`public/js/tele/`) |
| Papéis da equipe | Dono, administrador, profissional, recepção e marketing; o marketing é barrado no servidor em pacientes e prontuário | documentada | [blog: quem vê o quê](https://clinistia.com.br/blogs/quem-ve-o-que-no-sistema-da-clinica), 07/12/2026 | tem em parte: admin e supervisão (`public/js/admin-medicos.js`); sem papel de recepção, mas a venda a clínica está fora do escopo |
| Login sem senha (Google ou código por e-mail) | Conta criada no primeiro acesso | vista em tela (login real) | [login](https://app.clinistia.com.br/login), 07/12/2026 | não tem, e não deve: a chave do Calima nasce da senha e o servidor nunca a vê (invariante 2 do `CLAUDE.md` do calima) |
| Página pública de transparência da IA | Quais IAs usa (Anthropic, OpenAI, Google), o que faz e não faz, quanto tempo guarda o log | documentada | [transparência](https://clinistia.com.br/transparencia-da-ia), [privacidade](https://clinistia.com.br/privacidade), 07/12/2026 | tem em parte: a política de privacidade cita os fornecedores de IA (`site/privacidade.html`). Fora das sugestões: texto do site, assunto da agência |
| Demo pública da IA sem cadastro | Chat com o mesmo agente de produção, em 6 especialidades, sem gravar nada | documentada (não usada) | [demo](https://clinistia.com.br/demo), 07/12/2026 | não tem no `site/`. Fora das sugestões: aquisição, assunto da agência |
| Dados e LGPD | Clínica controladora; banco no Supabase em São Paulo, aplicação nos EUA; log da IA por 14 dias; dados apagados 60 dias após o fim | documentada | [termos](https://clinistia.com.br/termos), [privacidade](https://clinistia.com.br/privacidade), 07/12/2026 | tem, mais forte: nome cifrado no aparelho e trocado por [PACIENTE] antes da IA (`public/js/anonymize.js`) |

## Design e estrutura

- **Venda × produto:** o site é preto, branco e cinza, com rótulos em fonte mono e caixa alta e painéis desenhados em HTML com "dados inventados". Isso é página de venda, não prova de app bom. Prints: [início (montagem)](https://agente.cassiogon.tech/prints/b678068559ed32757f63e5b4b3f0f78d.jpg), [demo no celular](https://agente.cassiogon.tech/prints/748442b4ab114d45040d35e1d7e8fda6.jpg), [página de dentistas (montagem)](https://agente.cassiogon.tech/prints/d4c2ac6f4a83057d8b649b04ef6a2ab2.jpg), [login real](https://agente.cassiogon.tech/prints/59e92d61d3e5993b2b9e2a1eae646b28.jpg).
- **Estrutura do painel (pela montagem):** barra lateral escura com uns 15 itens (Painel, ClinistIA, Pendências, Pacientes, Agenda, Conversas, Acompanhamento, Catálogo, Financeiro, Automações, Campanhas, Mensagens automáticas, Análises, Teste a IA, Configurações). O painel inicial abre com o alerta de conversa escalada, as propostas da IA com botão "Decidir", números da semana e o gráfico "IA × você". É a cara de painel de gestão que o `PRODUCT.md` rejeita para o Calima.
- **O que funciona:** o alerta de "pediu para falar com você" no topo, antes de qualquer número, é a ordem certa para um consultório. A espera configurável antes de responder (1 a 20 s) evita a resposta instantânea que soa robótica.
- **Toques e celular:** não deu para contar toques nem ver o app no celular; não há tela real além do login.

## Lacunas

- Telas reais do app depois do login, versão no celular e número de toques.
- Ditado ou IA no prontuário: nada achado, nem negativa.
- Teleconsulta com vídeo próprio: nada achado.
- App nas lojas, avaliações (lojas e Reclame Aqui), central de ajuda e changelog: não achados.
- O que é o "áudio humanizado" do Pro.
- Contradição entre páginas: a de psicólogos diz que o prontuário "continua onde está", o `/sobre` descreve evolução por sessão, e os termos (cláusula 2) dizem que a plataforma "não substitui prontuário".
- Não lidos: `/parceiros`, `/parceiros/termos` e a maior parte dos 85 posts do blog; o vídeo e a demo não foram usados.

## Vale criar conta?

**Não.** O teste pede cartão ([sobre](https://clinistia.com.br/sobre)). Para registro: os termos e a privacidade, atualizados em 23/11/2026 e lidos inteiros, não exigem registro profissional; proíbem "coleta excessiva de dados, tentativa de acesso não autorizado, engenharia reversa" (cláusula 4); dizem que marca, software, interfaces e textos são deles (cláusula 8); não falam de robôs, de concorrente nem de dados de teste ([termos](https://clinistia.com.br/termos), [privacidade](https://clinistia.com.br/privacidade)). A demo pública já mostra o comportamento da IA sem conta.

## Histórico

- 2026-12-07: primeira ficha (cobertura parcial; site, planos, transparência, termos, privacidade e blog lidos; telas só de montagem e do login).
