---
title: Pulso — ficha de concorrente
estudado_em: 2026-12-14
site: https://github.com/matheusmongarde/pulse
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Sistema de gestão para clínicas, grátis e de código aberto (licença MIT), lançado em 05/12/2026 e com uma atualização grande em 09/12. Roda no PC ou num servidor próprio (Node, Express, SQLite, React). Junta site da clínica que agenda com sinal no Pix, recepção com caixa, fila com chamada na TV, prontuário com CID-10 e SIGTAP e mapa do corpo em 3D, faturamento do SUS (BPA), WhatsApp com IA, financeiro e CRM. O próprio README diz que é beta e pede para não cadastrar paciente real. Não tem escriba por voz no material lido. Projeto de uma pessoa (Matheus Mongarde), com 300 estrelas e 135 forks no GitHub em 14/12. Público: clínica particular ou credenciada ao SUS com recepção e equipe, não o médico sozinho nem o plantonista.

## Público e preço

- **Preço:** grátis, sem mensalidade. O "pedágio" pedido é seguir o autor no X, visitar um site dele e dar estrela no repositório ([README](https://github.com/matheusmongarde/pulse#-ped%C3%A1gio), lido em 14/12/2026).
- **Custos indiretos:** servidor (ou PC ligado), domínio com HTTPS, chave de IA paga pela clínica (Anthropic, OpenAI, Gemini, Grok, DeepSeek, OpenRouter ou Ollama local) e conta do WhatsApp ([README, Requisitos](https://github.com/matheusmongarde/pulse#requisitos); [`server/ai.mjs`](https://github.com/matheusmongarde/pulse/blob/main/server/ai.mjs)).
- **Público:** clínicas com recepção, enfermagem e profissionais; perfis separados por função, "no espírito do PEC" ([README, Sobre](https://github.com/matheusmongarde/pulse#sobre)).

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Site da clínica com agendamento e sinal no Pix | Página pronta com serviços e horários livres; o paciente marca e paga o sinal por Pix; horário ocupado é recusado | documentada (README) e vista em tela (print "Site da clínica" no README) | [README](https://github.com/matheusmongarde/pulse#o-que-o-sistema-re%C3%BAne), 14/12/2026 | tem em parte: o portal agenda e cobra a teleconsulta pelo Asaas (`public/js/portal/portal-agendar.js`); não há site por clínica nem sinal de consulta presencial. Fora do foco (o Calima não vende para clínica) |
| Confirmação e remarcação pelo link do paciente | Link que vence 7 dias depois da consulta | documentada | [README, Atualizações 09/12](https://github.com/matheusmongarde/pulse#atualiza%C3%A7%C3%B5es), 14/12/2026 | tem: remarcar no portal (`public/js/portal/portal-consultas.js`) |
| Triagem por link antes da consulta | O paciente informa alergias e remédios; a triagem só soma, nunca apaga; consentimento sem caixa marcada | documentada | [README, Atualizações 05/12](https://github.com/matheusmongarde/pulse#atualiza%C3%A7%C3%B5es), 14/12/2026 | não tem: check-in de um botão (`public/js/portal/portal-checkin.js`). Já é a **S-001** (nova evidência) |
| Recepção e caixa | Fila do dia, Pix com QR gerado na hora, dinheiro com troco, cartão, caixa do dia por forma de pagamento | documentada e vista em tela (print "Recepção") | [README, Recepção e caixa](https://github.com/matheusmongarde/pulse#recep%C3%A7%C3%A3o-e-caixa), 14/12/2026 | não tem; fora do escopo (o Calima não tem recepção nem cobra consulta presencial) |
| Fila com chamada na TV por voz | TV da recepção chama o paciente por voz, só primeiro nome e inicial, aberta por código secreto | documentada e vista em tela (print "TV da recepção") | [README](https://github.com/matheusmongarde/pulse#o-que-o-sistema-re%C3%BAne), 14/12/2026 | não tem; fora do público (plantonista e consultório sem recepção) |
| Prontuário com lista de problemas | Na ficha, "Problemas do paciente" com pendentes e resolvidos, CID ao lado, e "Resolvidos" guardados no histórico | vista em tela (print "Prontuário" do README, dados de demonstração) | [print do prontuário](https://github.com/matheusmongarde/pulse/blob/main/.github/readme/prontuario-3d.png), 14/12/2026 | tem em parte: HPP e Alergias existem só dentro de cada atendimento (`public/js/prontuario-secoes.js`); a ficha não guarda lista fixa (`public/js/paciente-ficha.js`). Mesma ideia da **S-015** (alerta clínico fixo na ficha): entra como evidência, sem linha nova |
| Evolução com CID-10 e SIGTAP, impressão A4 | Evolução digitada com busca em 15.615 CID e 5.572 procedimentos SIGTAP | documentada | [README](https://github.com/matheusmongarde/pulse#o-que-o-sistema-re%C3%BAne), 14/12/2026 | a confirmar: o CID entra hoje pela Sugestão IA fora do iPhone (spec `docs/superpowers/specs/2026-12-10-sugestao-ia-volta-design.md`); busca manual de CID não conferida. Sem sugestão: valor baixo para o ditado |
| Mapa do corpo 3D e especialidades | Corpo 3D para marcar onde dói; coração 3D (cardiologia), arcada 3D e odontograma, mapa da dor com goniometria (fisioterapia) | vista em tela (print do prontuário) e documentada | [README, Atualizações 09/12](https://github.com/matheusmongarde/pulse#atualiza%C3%A7%C3%B5es), 14/12/2026 | não tem; sem sugestão: enfeite para o plantonista, que dita, e o `PRODUCT.md` prefere o fluxo enxuto |
| Exames e anexos no prontuário | Abas "Exames" e "Anexos" na ficha do paciente | vista em tela (print do prontuário) | [print do prontuário](https://github.com/matheusmongarde/pulse/blob/main/.github/readme/prontuario-3d.png), 14/12/2026 | tem em parte: arquivo só sobe como documento para o portal (`public/js/documentos-paciente-ui.js`). Já é a **S-011** (nova evidência) |
| BPA e auditoria do SUS | Produção do mês sai das evoluções, um arquivo por prefeitura; segura o que seria glosado | documentada | [README, Atualizações 09/12](https://github.com/matheusmongarde/pulse#atualiza%C3%A7%C3%B5es), 14/12/2026 | não tem; fora do escopo (o Calima não fatura SUS) |
| WhatsApp com IA | Conversas da clínica por setor; respostas por regra antes da IA; agentes com nome e setor; espera o paciente parar de digitar; pausa quando um humano assume; limite diário; não diagnostica nem prescreve; emergência manda ao SAMU 192; ao modelo vai só o necessário, sem prontuário | documentada (código aberto) e vista em tela (print "Conversas") | [`server/ai.mjs`](https://github.com/matheusmongarde/pulse/blob/main/server/ai.mjs), 14/12/2026 | tem: Secretária IA no WhatsApp (n8n + Chatwoot + Cloud API), com passagem para humano (workstation Secretaria_IA). Sem sugestão |
| Teto de gasto da IA | A clínica define um teto mensal em reais; passado o teto, a IA para e avisa | documentada (código) | [`server/ai.mjs`](https://github.com/matheusmongarde/pulse/blob/main/server/ai.mjs), 14/12/2026 | não se aplica: no Calima a IA é custo do Calima, não chave do médico |
| CRM e recuperação | Funil Kanban; orçamentos parados, faltas e retornos vencidos com mensagem pronta | documentada e vista em tela (print "CRM Kanban") | [README](https://github.com/matheusmongarde/pulse#o-que-o-sistema-re%C3%BAne), 14/12/2026 | tem em parte: retorno na ficha (`public/js/paciente-retorno.js`) e funil de pacientes (`public/js/pacientes-funil.js`). Sem sugestão: o Kanban de venda é cara de ERP, que o `PRODUCT.md` rejeita |
| Financeiro e relatórios | Recebido, sobra do mês, repasse por profissional, recibo A4, cobrança Pix | vista em tela (print "Raio-X do dia" e "Financeiro") | [print do Raio-X](https://github.com/matheusmongarde/pulse/blob/main/.github/readme/raiox.png), 14/12/2026 | não tem; fora do escopo (painel de gestão) |
| Cópia dos dados do paciente (LGPD, art. 18) | Na ficha, "Baixar dados" gera um arquivo com cadastro, consultas, prontuário, exames, pagamentos e conversas | documentada | [README, LGPD](https://github.com/matheusmongarde/pulse#lgpd-termos-e-privacidade), 14/12/2026 | a confirmar: o Calima exporta todos os registros da conta num PDF por paciente e data (`public/js/exportar-tudo.js`); não achei a exportação de um paciente só a partir da ficha. Vira a **S-026** (a confirmar) |
| Remover paciente com guarda de 20 anos | Quem já foi atendido é arquivado (some das listas, o prontuário fica 20 anos); quem nunca foi atendido é apagado | documentada | [README, LGPD](https://github.com/matheusmongarde/pulse#lgpd-termos-e-privacidade), 14/12/2026 | a confirmar; sem sugestão hoje (limite e baixo valor para o plantonista) |
| Registro de auditoria | Login, exportação, remoção e mudanças sensíveis ficam registrados | documentada | [README, LGPD](https://github.com/matheusmongarde/pulse#lgpd-termos-e-privacidade), 14/12/2026 | a confirmar; sem sugestão hoje: o Calima é de uma pessoa por conta, e o PL da interoperabilidade (ainda no Senado) é que pode tornar a trilha obrigatória |
| Perfis por função | Recepção nunca vê prontuário (o servidor corta, não só a tela); enfermagem faz a escuta; gestão vê tudo | documentada | [README, Sobre e Dados e segurança](https://github.com/matheusmongarde/pulse#dados-e-seguran%C3%A7a), 14/12/2026 | não se aplica: no Calima cada profissional tem a sua conta e a sua DEK |
| Primeiro acesso guiado | Passos: clínica, horário, equipe, serviços, SUS e Pix; dá para pular e voltar | documentada | [README, Primeiro acesso](https://github.com/matheusmongarde/pulse#primeiro-acesso), 14/12/2026 | tem em parte: apresentação de 6 slides na primeira vez (`public/js/onboarding.js`), sem passos de configuração; sem sugestão (o Calima pede pouco para começar) |
| Demonstração com dados de exemplo e visão por função | `npm run demo` abre uma clínica cheia, com visão de recepção, enfermagem ou médico | documentada | [README, Instalação rápida](https://github.com/matheusmongarde/pulse#instala%C3%A7%C3%A3o-r%C3%A1pida), 14/12/2026 | sem sugestão: assunto de venda (agência), não de produto |
| Segurança | Banco não criptografado inteiro (só senhas, chaves e tokens); scrypt, sessão HttpOnly, CSRF, anti-SSRF nos webhooks | documentada | [README, Dados e segurança](https://github.com/matheusmongarde/pulse#dados-e-seguran%C3%A7a), 14/12/2026 | o Calima cifra nome e registros com a DEK no aparelho (invariante 2 do `CLAUDE.md` do calima): vantagem dele |
| Escriba por voz | Não aparece no README nem nos nomes dos módulos do servidor | não encontrado nas páginas lidas | [README, Estrutura do projeto](https://github.com/matheusmongarde/pulse#estrutura-do-projeto), 14/12/2026 | o Calima tem (ditado + Groq + template) |

## Design e estrutura

Telas vistas: os prints do README (Raio-X do dia, Prontuário, Agenda, Conversas, Financeiro, CRM, Site, Relatórios, TV), todos no computador e com dados de demonstração. Não há print de celular nem app nas lojas: **a versão no celular não deu para ver**.

- **Uso e navegação:** barra lateral fixa com cerca de 15 itens em 5 grupos (Operação, Pacientes, Caixa & SUS, Crescimento, Sistema) e um seletor "Gestão / Consultório" no topo. É a cara de ERP de clínica que o `PRODUCT.md` do Calima rejeita ([print do Raio-X](https://agente.cassiogon.tech/prints/28979600b6f3e3c2887acad3496114b7.jpg)).
- **Raio-X do dia:** a tela inicial abre com dinheiro (caixa garantido, dinheiro em risco, faltas evitadas) e um gráfico grande; a agenda de hoje fica numa coluna à direita. Bom para o dono da clínica, ruim para quem atende: o primeiro olhar é financeiro, não clínico.
- **Prontuário:** cabeçalho com nome, contato e CPF; abas Folha de rosto, Cadastro e triagem, Prontuário, Exames, Anexos, Planos e Financeiro; logo abaixo, "valor em jogo" e "já pago" antes da clínica. A lista "Problemas do paciente" (pendente e resolvido, com o CID) é limpa e de um toque. Uma barra fixa no rodapé diz "Em atendimento" com o botão "Finalizar atendimento", boa ideia de estado sempre visível ([print do prontuário](https://agente.cassiogon.tech/prints/2e7325db7b0a596841558c5892d0cac3.jpg)).
- **Número de toques:** o README não mostra o fluxo de registrar uma evolução, então não deu para contar.
- **Estados vazios e erros:** o README cita um aviso quando falta a chave Pix e mensagens de erro claras da IA ("o provedor está fora do ar... confira em IA da clínica", em `server/ai.mjs`). Estados vazios não deu para ver.
- **Comparado com o Calima:** o Pulso faz tudo numa tela de computador para uma equipe; o Calima faz pouco, no celular, para uma pessoa. O que vale adaptar é pequeno: a lista de problemas fixa na ficha (S-015) e a barra de "em atendimento" sempre visível (o Calima já tem o atendimento em tela própria, sem sugestão).

## Lacunas

- Telas no celular, fluxo de registrar evolução, revisão e estados vazios: não deu para ver (só prints de computador no README).
- A "IA do consultório" (`permissoes.medico` em `server/ai.mjs`) existe, mas o trecho lido não mostra o que ela faz com os dados da consulta.
- Termos de uso e aviso de privacidade (`TERMOS-DE-USO.md`, `POLITICA-DE-PRIVACIDADE.md`) não foram lidos inteiros.
- Número de clínicas usando de verdade: não público (o README pede só dados de teste).

## Vale criar conta?

Não. Não existe conta: o código e as telas são públicos (licença MIT), e a demonstração roda localmente. Instalar e rodar o código de terceiro não é necessário para o que interessa ao Calima e fica fora desta rotina.

## Histórico

- 2026-12-14: primeira ficha (Parte B do vigia de 14/12). Evidência nova para S-001, S-011 e S-015; nova S-026 (a confirmar).
