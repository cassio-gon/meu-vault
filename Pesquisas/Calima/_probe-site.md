---
title: Calima — probe do site (medido do Mac)
date: 2026-12-28
area: Calima
tags: [calima, probe, uptime]
source: mac-launchagent
---

# Probe de `calima.med.br` — 2026-12-28 07:56:22 (America/Sao_Paulo)

> Medido do Mac do Cássio, não da nuvem. O ambiente das Routines tem egress bloqueado
> para este host. Se o timestamp acima estiver velho, o Mac estava desligado — diga isso
> no relatório em vez de afirmar que o site caiu.

## Requisições

| Path | HTTP | Tempo total | TTFB | Bytes | Content-Type |
|---|---|---|---|---|---|
| `/` | ERRO | - | - | - |
| `/manifest.json` | ERRO | - | - | - |
| `/sw.js` | ERRO | - | - | - |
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
curl: (7) Failed to connect to calima.med.br port 443 after 97 ms: Couldn't connect to server
```
