# I Hate Licking Envelopes — Servidor MCP de Correo Postal USPS (Español)

**Languages:** [English](../README.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md)

**Tú lo escribes, nosotros lo enviamos. Sin cuenta, sin lamer sobres.**

[I Hate Licking Envelopes](https://ihatelickingenvelopes.com) imprime y envía **cartas físicas reales por USPS** (correo postal tradicional) directamente desde tu asistente de IA. Sin cuenta, sin clave API, sin impresora ni sellos.

## Conexión (Streamable HTTP, sin autenticación)

- **Endpoint principal:** `https://ihatelickingenvelopes.com/mcp`
- **ID en el Registro Oficial MCP:** `com.ihatelickingenvelopes/mail`
- **OpenAPI 3.1:** https://ihatelickingenvelopes.com/openapi.json
- **Documentación para LLMs:** https://ihatelickingenvelopes.com/llms.txt
- **Operado por:** Vistar Ventures LLC

## Tarifas fijas (USD)

- **USPS First-Class Mail:** **$5** (1–5 págs.) · **$10** (6–40 págs.)
- **USPS Certified Mail (con acuse de recibo):** **$15** (acuse electrónico) · **$20** (tarjeta verde física), 1–10 págs.
- **USPS Priority Mail:** **$20** (1–10 págs.) · **$40** (11–100 págs.)
- **USPS Priority Mail Express:** **$45** (1–10 págs.) · **$60** (11–50 págs.)
- **USPS Registered Mail:** **$35** (1–10 págs.) · **$50** (11–60 págs.)

El asistente devuelve una vista previa con marca de agua y un enlace de pago único de Stripe. No se cobra ni se envía nada hasta que el usuario paga. Direcciones de destino y remitente dentro de EE. UU. (usable desde cualquier país).

## Todos los servidores MCP activos de Vistar Ventures LLC

| Servicio | Función | Endpoint MCP | Registro Oficial MCP |
|---|---|---|---|
| **I Hate Licking Envelopes** | Hub completo de correo USPS | `https://ihatelickingenvelopes.com/mcp` | `com.ihatelickingenvelopes/mail` |
| **OneTimeFirstClassMail** | Correo USPS First-Class ($5/$10) | `https://onetimefirstclassmail.com/mcp` | `com.ihatelickingenvelopes/first-class-mail` |
| **OneTimePriorityMail** | Correo USPS Priority ($20/$40) | `https://onetimeprioritymail.com/mcp` | `com.ihatelickingenvelopes/priority-mail` |
| **OneTimeExpressMail** | Correo USPS Express ($45/$60) | `https://onetimeexpressmail.com/mcp` | `com.ihatelickingenvelopes/express-mail` |
| **OneTimeRegistered** | Correo USPS Registered ($35/$50) | `https://onetimeregistered.com/mcp` | `com.ihatelickingenvelopes/registered-mail` |
| **WriteForYourRights** | Cartas en papel al Congreso de EE. UU. ($4+) | `https://writeforyourrights.com/mcp` | `com.ihatelickingenvelopes/write-for-your-rights` |

Soporte: https://ihatelickingenvelopes.com/support
