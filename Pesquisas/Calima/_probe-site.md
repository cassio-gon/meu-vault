---
title: Calima — probe do site (medido do Mac)
date: 2026-12-14
area: Calima
tags: [calima, probe, uptime]
source: mac-launchagent
---

# Probe de `calima.med.br` — 2026-12-14 19:01:14 (America/Sao_Paulo)

> Medido do Mac do Cássio, não da nuvem. O ambiente das Routines tem egress bloqueado
> para este host. Se o timestamp acima estiver velho, o Mac estava desligado — diga isso
> no relatório em vez de afirmar que o site caiu.

## Requisições

| Path | HTTP | Tempo total | TTFB | Bytes | Content-Type |
|---|---|---|---|---|---|
| `/` | 200 | 0.264111s | 0.111592s | 57907 B | text/html; charset=UTF-8 |
| `/manifest.json` | 200 | 0.077753s | 0.077589s | 1032 B | application/json; charset=UTF-8 |
| `/sw.js` | 200 | 0.212206s | 0.198905s | 14198 B | application/javascript; charset=UTF-8 |
| `/js/app.js` | 200 | 0.194100s | 0.149552s | 102341 B | application/javascript; charset=UTF-8 |

## Compressão (`/css/style.css` com `Accept-Encoding: gzip, br`)

```
content-encoding: gzip
```

## Certificado TLS

```
notAfter=Feb 21 19:40:10 2027 GMT issuer= /C=US/O=Let's Encrypt/CN=YR2 
```

## Headers de resposta de `/`

```http
curl: (28) Operation timed out after 20118 milliseconds with 0 bytes received
```
