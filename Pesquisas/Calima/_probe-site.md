---
title: Calima — probe do site (medido do Mac)
date: 2026-12-04
area: Calima
tags: [calima, probe, uptime]
source: mac-launchagent
---

# Probe de `calima.med.br` — 2026-12-04 08:20:11 (America/Sao_Paulo)

> Medido do Mac do Cássio, não da nuvem. O ambiente das Routines tem egress bloqueado
> para este host. Se o timestamp acima estiver velho, o Mac estava desligado — diga isso
> no relatório em vez de afirmar que o site caiu.

## Requisições

| Path | HTTP | Tempo total | TTFB | Bytes | Content-Type |
|---|---|---|---|---|---|
| `/` | 200 | 12.052889s | 2.925126s | 56656 B | text/html; charset=UTF-8 |
| `/manifest.json` | 200 | 4.953178s | 4.601228s | 884 B | application/json; charset=UTF-8 |
| `/sw.js` | 200 | 2.390909s | 2.180770s | 14104 B | application/javascript; charset=UTF-8 |
| `/js/app.js` | ERRO | - | - | - |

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
curl: (7) Failed to connect to calima.med.br port 443 after 672 ms: Couldn't connect to server
```
