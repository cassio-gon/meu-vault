---
title: Calima — probe do site (medido do Mac)
date: 2026-12-01
area: Calima
tags: [calima, probe, uptime]
source: mac-launchagent
---

# Probe de `calima.med.br` — 2026-12-01 08:36:03 (America/Sao_Paulo)

> Medido do Mac do Cássio, não da nuvem. O ambiente das Routines tem egress bloqueado
> para este host. Se o timestamp acima estiver velho, o Mac estava desligado — diga isso
> no relatório em vez de afirmar que o site caiu.

## Requisições

| Path | HTTP | Tempo total | TTFB | Bytes | Content-Type |
|---|---|---|---|---|---|
| `/` | 200 | 0.383304s | 0.354666s | 54707 B | text/html; charset=UTF-8 |
| `/manifest.json` | 200 | 0.581286s | 0.580650s | 884 B | application/json; charset=UTF-8 |
| `/sw.js` | 200 | 0.234005s | 0.222061s | 13970 B | application/javascript; charset=UTF-8 |
| `/js/app.js` | 200 | 0.263356s | 0.228662s | 98652 B | application/javascript; charset=UTF-8 |

## Compressão (`/css/style.css` com `Accept-Encoding: gzip, br`)

```
(nenhum — servidor respondeu sem content-encoding mesmo com Accept-Encoding: gzip, br)
```

## Certificado TLS

```
(não foi possível ler o certificado)
```

## Headers de resposta de `/`

```http
curl: (7) Failed to connect to calima.med.br port 443 after 155 ms: Couldn't connect to server
```
