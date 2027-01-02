---
title: WCare — ficha de concorrente
estudado_em: 2027-01-02
site: https://wcare.com.br/
cobertura: parcial
area: Concorrencia
source: routine
---

## Resumo

Sistema de gestão para clínicas (equipe de Timbó/SC), voltado a fisioterapia, quiropraxia, estética, pediatria e clínicas multiprofissionais. Junta agenda, prontuário, financeiro, comercial, estoque e o WhatsApp da clínica. O registro clínico é por **ditado** (não escuta a consulta), em dois modos: "Só transcrever" e "Zoe organiza", este com a IA arrumando o texto ditado em seções, aviso para conferir e botão Desfazer. A teleconsulta é módulo à parte, e a transcrição dela é outro adicional. Não é concorrente direto do plantonista: é ERP de clínica, a partir de R$ 217/mês. Vale como referência de como explicar o ditado com IA sem prometer o que não faz (o site diz com todas as letras que não escuta a consulta e que a IA não sugere CID nem conduta).

## Público e preço

Lido em [planos](https://wcare.com.br/planos), 02/01/2027:

- **Essencial:** R$ 247/mês no mensal ou R$ 217/mês no anual (R$ 2.604/ano), por filial, 2 usuários.
- **Performance:** R$ 447/mês ou R$ 387/mês no anual, 5 usuários.
- **Prime:** R$ 697/mês ou R$ 599/mês no anual, 8 usuários. Sob medida: orçamento.
- Módulos somados: **Telemedicina + R$ 69/mês**, **Registro da conversa (transcrição da teleconsulta com rascunho da evolução) + R$ 50/mês**, usuário extra + R$ 35, site + R$ 89, CRM + R$ 240 etc. WhatsApp, nota fiscal e cobrança no banco ficam fora dos planos, com valor passado pelo consultor. Certificado A3 em nuvem R$ 189,90 (2 anos) ou A1 R$ 139,90 (1 ano).
- Teste de 7 dias liberado por consultor (pelo WhatsApp); a compra direta abre o sistema no pagamento, por Pix ou cartão.
- Médico sozinho com ditado e teleconsulta transcrita: a partir de R$ 217 + 69 + 50 = R$ 336/mês no anual. O Calima faz isso por R$ 49,90.

## Funcionalidades

| Função | Como funciona | Evidência | Fonte e data | No Calima |
|---|---|---|---|---|
| Ditado da evolução em dois modos | "Só transcrever" joga a fala no campo com comandos de pontuação; "Zoe organiza" mostra a fala num painel "Ouvindo" e, ao tocar em Parar, devolve o texto em seções com "Organizado pela Zoe. Confira antes de salvar." e Desfazer. Reconhecimento de voz do navegador (no Chrome, pelo Google); Firefox não funciona | vista em tela (print real publicado no site; demonstração aberta sem cadastro) | [prontuário](https://wcare.com.br/modulos/prontuario-eletronico), 02/01/2027 ([print](https://agente.cassiogon.tech/prints/0c83d37471755c18302208d03d391324.jpg)) | **tem**: a transcrição bruta aparece editável antes da IA (`public/index.html`, campo `inp-transcricao`) e o texto final é montado por código (`public/js/template.js`). Não entra |
| IA sem CID, diagnóstico nem conduta | A página diz que a Zoe só organiza o que foi dito e não sugere CID, diagnóstico nem conduta | só anunciada | [prontuário](https://wcare.com.br/modulos/prontuario-eletronico), 02/01/2027 | **tem**: mesma regra (invariante 1 do `CLAUDE.md` do calima; Sugestão IA retirada em 30/09). Não entra |
| Evolução assinada com senha e travada | Assinatura eletrônica com a senha do profissional (Lei 14.063/2020), selo "Assinada", não edita mais; PDF com QR Code de verificação no site do WCare | vista em tela (print real) | [prontuário](https://wcare.com.br/modulos/prontuario-eletronico), 02/01/2027 ([print](https://agente.cassiogon.tech/prints/beec399f501e38776b7dc986e2fda614.jpg)) | **tem em parte**: o Calima assina com ICP-Brasil no VIDaaS e o PDF é conferido em validar.iti.gov.br (`public/js/pdf-iti.js`, `public/js/doc-medico-folha.js`); não há QR próprio. Não entra: a assinatura ICP já é validável pela farmácia; o QR do WCare serve à evolução assinada só com senha |
| Resumo na abertura do prontuário | "Em cuidado há 27 dias", contagem de registros e cartão "Próximo passo: Agendar retorno"; abas com contador | vista em tela (print real) | [prontuário](https://wcare.com.br/modulos/prontuario-eletronico), 02/01/2027 ([print](https://agente.cassiogon.tech/prints/58a84d1db848337832ab1d80618d9dba.jpg)) | **tem em parte**: a ficha mostra atendimentos anteriores e retorno (`public/js/pacientes-ui.js`). Não entra: conforto; a parte útil (o que houve em cada atendimento) é a S-035 |
| Evolução confidencial | Só o autor abre e lê | vista em tela (chave no print) | idem | não se aplica: conta de um profissional só. Não entra |
| Cancelar em vez de apagar | Receita assinada cancelada ganha selo e motivo; registro clínico é inativado, com auditoria | só anunciada | [receituários](https://wcare.com.br/modulos/receituarios), [prontuário](https://wcare.com.br/modulos/prontuario-eletronico), 02/01/2027 | evidência acrescentada à **S-028** (só anunciada, não conta para a força) |
| Receita por voz com dicionário de posologia | "De 8 em 8 horas" vira "8/8h", "miligramas" vira "mg"; receita simples e de controle especial; CID-10; envio por e-mail e WhatsApp; modelos | só anunciada | [receituários](https://wcare.com.br/modulos/receituarios), 02/01/2027 | **tem em parte**: receita com modelos e C1 (`public/js/receita-ui.js`, `public/js/receita-c1-ui.js`), sem ditado. Evidência acrescentada à **S-036** (só anunciada) |
| Teleconsulta com sala de espera | Link por WhatsApp e e-mail, termo de consentimento antes de entrar, fila com posição, sala só abre com pagamento (opcional), prontuário e receita ao lado do vídeo; ao encerrar registra quem atendeu, início, fim, duração e aceite; nenhum vídeo gravado | só anunciada | [telemedicina](https://wcare.com.br/modulos/telemedicina), 02/01/2027 | **tem**: sala não nasce sem o termo (`public/js/tele/tele-corredor.js`), bloco fixo de teleconsulta no texto (`public/js/template.js`, `REGISTRO_TELECONSULTA`), avulsa paga antes. Não entra |
| Transcrição da teleconsulta (adicional) | "Registro da conversa": transcreve e a Zoe redige o rascunho da evolução, + R$ 50/mês | só anunciada | [planos](https://wcare.com.br/planos), [zoe](https://wcare.com.br/modulos/zoe), 02/01/2027 | **tem**: transcrição das duas pontas na teleconsulta do médico, incluída no plano (`public/js/tele/tele-transcricao.js`). Não entra |
| Zoe: assistente que executa tarefas | Chat dentro do sistema: responde pelo manual, lê financeiro e agenda, remarca e cadastra com cartão "Confirmar" que expira em 10 min; consumo em % na tela | vista em tela (prints reais) | [zoe](https://wcare.com.br/modulos/zoe), 02/01/2027 | não entra: é chatbot de gestão, o que o `PRODUCT.md` rejeita |
| WhatsApp da clínica | API oficial da Meta em coexistência; confirmação com botões; Zoe responde e agenda; documentos no chat | só anunciada | [WhatsApp](https://wcare.com.br/modulos/integracao-whatsapp), 02/01/2027 | a Secretária IA do Calima já atende e agenda; confirmação por WhatsApp fica fora (avisos ao paciente só por e-mail). Não entra |
| Financeiro, estoque, CRM, PDV, contratos, nota fiscal, site | Módulos pagos à parte | só anunciada | [planos](https://wcare.com.br/planos), 02/01/2027 | não entra: cara de ERP |

## Design e estrutura

- **Produto (prints reais publicados no site, dados de exemplo):** computador, barra lateral de ícones, prontuário com cabeçalho do paciente, abas com contador e três cartões de resumo. A janela "Nova evolução" divide dados (título, data, CID, assinatura, chave "Confidencial") à esquerda e o texto à direita, com o seletor "Só transcrever / Zoe organiza" e um painel lilás "Ouvindo" que mostra a fala ao vivo antes de virar texto. Bom: o modo fica visível antes de ditar, e o aviso "Confira antes de salvar" com Desfazer deixa claro o que a IA mexeu. Evolução assinada mostra quem, quando e "não pode mais ser editado" num bloco verde.
- **Toques:** pelo print, ditar a evolução são 3 toques (Nova evolução, Ditar, Parar), mais Salvar e Assinar com senha. Não deu para ver o fluxo no celular: só há print de celular da Zoe.
- **Contra:** é um ERP com 14 ícones na barra e módulos de financeiro, estoque e CRM; o ditado é o do navegador (não funciona no Firefox e, no Chrome, passa pelo Google), e não escuta a consulta.
- **Site:** claro e honesto (tabelas "o que é comum no mercado e como é no WCare", demonstração do ditado que não usa microfone), mas longo e empurra tudo para o consultor no WhatsApp. No celular, o topo é título, dois botões e o aviso de cookies cobrindo a tela ([print](https://agente.cassiogon.tech/prints/075a50dc26123983511022422522f301.jpg)).
- **Para o Calima:** nada a copiar que ele já não faça; a ideia de mostrar a fala ao vivo antes de organizar já existe no campo de transcrição editável.

## Lacunas

- Não achei app nas lojas (busca sem resultado), central de ajuda pública nem changelog; a Zoe cita "37 capítulos do manual oficial", que não está aberto.
- Não li os termos de uso (não estão no mapa do site) nem a política de privacidade inteira.
- Não abri as páginas de agenda, autoagendamento, anamnese, assinatura eletrônica, chat com IA nem o blog.
- Preço do módulo de WhatsApp: não público.

## Vale criar conta?

Não. As funções centrais (ditado, organização pela IA, assinatura) aparecem em prints reais e na demonstração aberta. Para registro: o teste de 7 dias é liberado por consultor pelo WhatsApp; a compra direta pede pagamento; não li os termos.

## Histórico

- 2027-01-02: primeira ficha (apareceu pela primeira vez no vigia de 31/12/2026).
