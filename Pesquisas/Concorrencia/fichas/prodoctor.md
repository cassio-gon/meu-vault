---
title: ProDoctor (ProDoctor Cloud)
estudado_em: 2026-12-12
site: https://prodoctor.net/
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Software de gestão para clínica e consultório da ProDoctor Software S/A (Juiz de Fora, MG), no mercado há cerca de 30 anos e com "mais de 65 mil profissionais" segundo o site. Linha em nuvem (ProDoctor Cloud, +Clínica, +Corp) com apps nativos para Windows, macOS, iOS e Android, e linhas locais (Corp, Plus). É um ERP completo: agenda, prontuário, prescrição com base própria de medicamentos e SNCR, faturamento TISS, financeiro, estoque e internação. A transcrição por IA não é deles: é a **Voa Health** dentro do prontuário, contratada à parte e paga direto à Voa. A telemedicina é própria e cobrada por teleconsulta. Não disputa o plantonista; disputa a clínica que quer tudo num sistema.

## Público e preço

- Público: clínicas e consultórios de todos os tamanhos, todas as especialidades médicas e, "conforme as funcionalidades", psicologia, fisioterapia e nutrição ([FAQ](https://prodoctor.net/faq), lida em 12/12/2026).
- Preço ([planos e preços](https://prodoctor.net/precos/), 12/12/2026): Cloud **a partir de R$ 135/mês**, +Clínica a partir de R$ 215, +Corp a partir de R$ 390. Contrato mensal de licenciamento; valor "conforme o perfil de uso" (funcionalidades e número de usuários). Venda por consultor.
- **Transcrição (Voa):** R$ 199/mês para cliente ProDoctor (de R$ 289), primeiro mês grátis; o texto diz "para até cinco usuários" e, noutra resposta, que a assinatura é "por usuário", sem limite de documentos. Para quem não é cliente, R$ 289/mês. Contratação e pagamento direto com a Voa ([Voa no ProDoctor](https://prodoctor.net/voa-no-prodoctor), 12/12/2026). Página também oferece "7 dias gratuitos sem cartão" por formulário.
- **Telemedicina:** R$ 3,15 por teleconsulta realizada, só para quem usa o ProDoctor ([telemedicina](https://prodoctor.net/telemedicina), 12/12/2026).
- Confirmação de consulta por WhatsApp e chatbots: serviços à parte, sem preço público.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Transcrição da consulta por IA (Voa) | Escuta o atendimento em tempo real e gera anamnese e evolução no prontuário; áudio descartado e dados "anonimizados"; revisão do médico; funciona na telemedicina se contratada; no Corp, abre em janela separada | só anunciada (imagem de divulgação com o texto pronto e "Consulta pausada 02m 18s") | [Voa no ProDoctor](https://prodoctor.net/voa-no-prodoctor) e [transcrição](https://prodoctor.net/funcionalidades/transcricao), 12/12/2026 | tem em parte: ditado do médico no presencial (`public/js/recorder.js`) e as duas pontas só na teleconsulta (`public/js/tele/tele-transcricao.js`); evidência acrescentada à S-004 |
| "Apoio ao raciocínio clínico com o Charcot" | Incluso no plano PRO Voa | só anunciada | [Voa no ProDoctor](https://prodoctor.net/voa-no-prodoctor), 12/12/2026 | tem: a Sugestão IA voltou fora do iPhone em 10/12 (`docs/superpowers/specs/2026-12-10-sugestao-ia-volta-design.md`); não vira sugestão |
| Ditado por voz do sistema (iOS) | Voz para inserir anamnese e evolução e buscar paciente, pelo reconhecimento do aparelho; atalhos da Siri | só anunciada | [Cloud para aplicativos](https://prodoctor.net/cloud-aplicativo), 12/12/2026 | tem (ditado com transcrição e IA, `public/js/app.js`); atalho de Siri fica de fora (pouco valor) |
| Anexar foto e PDF ao prontuário pela câmera | "Anexe imagens e PDF relacionados ao Prontuário"; no app, "digitalização de documentos e inserção de fotos utilizando a própria câmera do dispositivo"; "comparativo de imagens e documentos" | documentada (descrição da loja) | [App Store](https://apps.apple.com/br/app/prodoctor-cloud/id1324995902) e [prontuário](https://prodoctor.net/funcionalidades/prontuario), 12/12/2026 | tem em parte: o médico só sobe arquivo como "Exame" para o portal do paciente (`public/js/documentos-paciente-ui.js`); evidência acrescentada à S-011 |
| Prescrição com SNCR e numeração | Receita eletrônica numerada integrada ao SNCR da Anvisa (versão 4.3.0 do app, 05/10) | documentada (notas de versão) | [App Store](https://apps.apple.com/br/app/prodoctor-cloud/id1324995902) e [prescrição](https://prodoctor.net/funcionalidades/prescricao), 12/12/2026 | tem em parte: C1 em papel (`public/js/receita-c1-ui.js`); a C1 digital pelo SNCR **já está nas pendências** (Lote 2, `PENDENCIAS.md`) |
| Posologia lembrada e sugerida pela base | Aprende a posologia que o médico usa por remédio; sugere posologia da base de bulas | só anunciada | [FAQ, item 6](https://prodoctor.net/faq) e [prescrição](https://prodoctor.net/funcionalidades/prescricao), 12/12/2026 | tem a parte do médico: última posologia por remédio (`public/js/receita-memoria.js`); a sugestão da base fica de fora (mesma dúvida de apoio à decisão da S-006) |
| Receita comum barrada para remédio controlado | Queixa na loja: o app deixa gerar receita comum de remédio que exige controle especial | vista em tela (avaliação na loja) | [App Store, avaliações](https://apps.apple.com/br/app/prodoctor-cloud/id1324995902), 12/12/2026 | já está nas pendências: "o catálogo ainda não marca nenhum remédio como controlado" (Lote 2, `PENDENCIAS.md`) |
| PEP assinado ICP-Brasil sem custo | Prontuário e receitas assinados no padrão ICP-Brasil; no Mac só certificados físicos homologados | só anunciada | [Cloud para aplicativos](https://prodoctor.net/cloud-aplicativo), 12/12/2026 | tem em parte: assinatura no VIDaaS, fora do app (descrição do produto); não vira sugestão (decisão de arquitetura já tomada) |
| Telemedicina própria | Paciente entra pelo navegador sem instalar nada; sala de espera; até 60 min + 10 de tolerância; chat com anexos nas duas pontas; documentos assinados ficam 4 meses para o paciente baixar; cobra por teleconsulta | só anunciada (FAQ da página de venda) | [telemedicina](https://prodoctor.net/telemedicina), 12/12/2026 | tem (`public/js/tele/`, foto do paciente em `public/js/tele/tele-fotos.js`, documentos no portal em `public/js/portal/portal-documentos.js`); o chat não tem (S-017, evidência acrescentada, só anunciada) |
| Trava do app por Face ID ou Touch ID | Entrar no app com biometria | documentada (descrição da loja) | [App Store](https://apps.apple.com/br/app/prodoctor-cloud/id1324995902), 12/12/2026 | não tem: a DEK fica lembrada no aparelho (`public/js/device-key.js`) e o app abre sem trava própria; só há tela de senha quando falta a DEK (`public/js/auth-ui.js`, `telaDesbloquear`); busca por "biometr", "webauthn", "face id", "passkey" e "inatividade" vazia em `public/` e `server/` → **S-024** |
| Lista de espera | Na agenda do +Corp | só anunciada | [planos](https://prodoctor.net/precos/), 12/12/2026 | não tem; evidência acrescentada à S-023 (não conta) |
| Agendamento online e confirmação por WhatsApp com IA | Agendamento 24 h com "IA humanizada"; confirmação por número verificado da Meta, à parte | só anunciada | [agendamento online](https://prodoctor.net/funcionalidades/agendamento-online), 12/12/2026 | tem: agenda no portal e Secretária IA no WhatsApp |
| Handoff e AirPlay | Continuar no Mac o que começou no iPhone; mostrar imagens na TV | só anunciada | [Cloud para aplicativos](https://prodoctor.net/cloud-aplicativo), 12/12/2026 | fora: recurso de app nativo Apple, pouco valor para o plantonista |
| Faturamento TISS, financeiro, estoque, internação, painéis | Módulos de gestão | só anunciada | [planos](https://prodoctor.net/precos/), 12/12/2026 | fora do escopo: o `PRODUCT.md` rejeita a cara de ERP |

## Design e estrutura

- **Venda × produto:** o site é página de venda com formulário de demonstração em toda seção; as telas mostradas são recortes de divulgação. O print da página da Voa ([print, celular](https://agente.cassiogon.tech/prints/caa86b1371a474fe6d876903ca293ffc.jpg)) mostra a janela de desktop do Cloud +Corp: barra de abas no topo (Agenda, Pacientes, Faturas, Repasses, Contas, Estoque…), paciente em abas, e o texto da Voa em seções (Queixa principal, HDA, Exame físico, Dados antropométricos, Hipóteses diagnósticas com CID, Medicações) ao lado de um painel "Informações"; há um contador "Consulta pausada 02m 18s". É imagem de divulgação: trato como só anunciada.
- **Uso e toques:** não deu para ver o fluxo do ditado nem contar toques; a central de ajuda (suporte online) pede login de cliente.
- **Celular:** o app iOS é "extensão" do desktop. Avaliações (nota 3,9 com 20 avaliações): instabilidade ao imprimir receita no iPad, VIDaaS que não entrava no Mac, falta de receituário em duas vias e de controle especial correto; a resposta da empresa admite as "limitações naturais do ambiente mobile". O Calima, feito celular primeiro, ganha aqui.
- **Comparação com o `PRODUCT.md`:** é o oposto do Calima (menu de ERP com faturamento e estoque na mesma barra do prontuário). Vale adaptar só a ideia da trava rápida do app e do anexo pela câmera.

## Lacunas

- Central de ajuda (`/suporte_online`) e área do cliente pedem login: não abertas.
- Termos de uso do serviço não encontrados em página pública; só a política de privacidade (atualizada em 21/10/2020).
- Google Play: a página do app não apareceu na busca; não lida.
- Preço real do Cloud por usuário e preço da confirmação por WhatsApp: não públicos.
- Como a Voa anonimiza o nome dentro do ProDoctor (antes ou depois de sair do sistema): não explicado.
- Vídeos de demonstração (prontuário, prescrição) não assistidos: só arquivos de vídeo sem descrição.

## Vale criar conta?

Não. O Cloud só abre por demonstração com consultor e contrato de licenciamento; o que importa (a transcrição) é a Voa, que já é concorrente direta e tem material próprio. Os termos de uso não estão públicos, então não dá para checar regras sobre robôs, uso por concorrente ou dados de teste.

## Histórico

- 2026-12-12: ficha criada (primeiro estudo; ProDoctor apareceu no vigia pela primeira vez hoje).
