# I Hate Licking Envelopes — Serveur MCP de Courrier Postal USPS (Français)

**Languages:** [English](../README.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md)

**Vous écrivez, nous postons. Sans compte, sans lécher d'enveloppe.**

[I Hate Licking Envelopes](https://ihatelickingenvelopes.com) imprime et expédie de vrais **courriers papier par la poste américaine (USPS)** directement depuis votre assistant IA — sans compte, sans clé API, sans imprimante ni timbre. Idéal également pour envoyer un courrier aux États-Unis depuis la France ou l'étranger.

## Connexion (Streamable HTTP, sans authentification)

- **Endpoint principal :** `https://ihatelickingenvelopes.com/mcp`
- **ID Registre Officiel MCP :** `com.ihatelickingenvelopes/mail`
- **OpenAPI 3.1 :** https://ihatelickingenvelopes.com/openapi.json
- **Documentation LLM :** https://ihatelickingenvelopes.com/llms.txt
- **Exploitant :** Vistar Ventures LLC

## Tarifs forfaitaires (USD)

- **USPS First-Class Mail :** **5 $** (1–5 pages) · **10 $** (6–40 pages)
- **USPS Certified Mail (recommandé avec avis de réception) :** **15 $** (avis électronique) · **20 $** (carte verte papier), 1–10 pages
- **USPS Priority Mail :** **20 $** (1–10 pages) · **40 $** (11–100 pages)
- **USPS Priority Mail Express :** **45 $** (1–10 pages) · **60 $** (11–50 pages)
- **USPS Registered Mail :** **35 $** (1–10 pages) · **50 $** (11–60 pages)

L'assistant retourne un aperçu filigrané et un lien de paiement unique Stripe. Rien n'est facturé ni posté avant votre paiement. Adresses d'expédition et de destination aux États-Unis.

## Tous les serveurs MCP actifs de Vistar Ventures LLC

| Service | Usage | Endpoint MCP | ID Registre Officiel |
|---|---|---|---|
| **I Hate Licking Envelopes** | Hub complet USPS | `https://ihatelickingenvelopes.com/mcp` | `com.ihatelickingenvelopes/mail` |
| **OneTimeFirstClassMail** | USPS First-Class (5 $/10 $) | `https://onetimefirstclassmail.com/mcp` | `com.ihatelickingenvelopes/first-class-mail` |
| **OneTimePriorityMail** | USPS Priority Mail (20 $/40 $) | `https://onetimeprioritymail.com/mcp` | `com.ihatelickingenvelopes/priority-mail` |
| **OneTimeExpressMail** | USPS Express Mail (45 $/60 $) | `https://onetimeexpressmail.com/mcp` | `com.ihatelickingenvelopes/express-mail` |
| **OneTimeRegistered** | USPS Registered Mail (35 $/50 $) | `https://onetimeregistered.com/mcp` | `com.ihatelickingenvelopes/registered-mail` |
| **WriteForYourRights** | Courrier papier au Congrès américain (4 $+) | `https://writeforyourrights.com/mcp` | `com.ihatelickingenvelopes/write-for-your-rights` |

Support : https://ihatelickingenvelopes.com/support
