---
title: Calima — probe do site (medido do Mac)
date: 2026-11-30
area: Calima
tags: [calima, probe, uptime]
source: mac-launchagent
---

# Probe de `calima.med.br` — 2026-11-30 07:58:01 (America/Sao_Paulo)

> Medido do Mac do Cássio, não da nuvem. O ambiente das Routines tem egress bloqueado
> para este host. Se o timestamp acima estiver velho, o Mac estava desligado — diga isso
> no relatório em vez de afirmar que o site caiu.

## Requisições

| Path | HTTP | Tempo total | TTFB | Bytes | Content-Type |
|---|---|---|---|---|---|
| `/` | ERRO | - | - | - |
| `/manifest.json` | 200 | 1.093491s | 1.093331s | 884 B | application/json; charset=UTF-8 |
| `/sw.js` | 200 | 0.335547s | 0.288604s | 13970 B | application/javascript; charset=UTF-8 |
| `/js/app.js` | 200 | 0.324574s | 0.197046s | 98652 B | application/javascript; charset=UTF-8 |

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
curl: (7) Failed to connect to calima.med.br port 443 after 69 ms: Couldn't connect to server
```
