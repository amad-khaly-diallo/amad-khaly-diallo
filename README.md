# Amad Khaly Diallo

Développeur back-end **Python et TypeScript**, spécialisé dans les **agents IA** qui font un vrai travail : trier des mails, noter des candidatures, répondre à des clients sur WhatsApp. Je construis l'API, le serveur MCP, les automatisations et le tableau de bord qui va avec, et je garde toujours un humain dans la boucle avant toute action sensible.

🔎 Je cherche un poste de **développeur IA / back-end** en Île-de-France.

🛠️ Disponible en freelance pour de l'intégration d'API, des agents IA et de l'automatisation n8n.

## Projets phares

### [interim-agents](https://github.com/amad-khaly-diallo/interim-agents) : une agence d'intérim pilotée par des agents IA

Quatre agents (orchestrateur, recruteur, planificateur, suivi) travaillent sur une application métier à travers un serveur MCP. Chaque candidature est notée et expliquée, chaque action est journalisée, et le recruteur valide sur Telegram avant tout envoi. Un CV piégé (injection de prompt) est détecté et neutralisé.

[![Démo interim-agents](https://raw.githubusercontent.com/amad-khaly-diallo/interim-agents/main/docs/media/demo-preview.gif)](https://github.com/amad-khaly-diallo/interim-agents)

`FastAPI` `PostgreSQL` `SQLAlchemy` `Alembic` `MCP` `OpenClaw` `n8n` `React` `TanStack Query` `Docker` `pytest` `Vitest`

### Autres projets

| Projet | Ce que c'est | Stack |
|---|---|---|
| [artisan-ai](https://github.com/amad-khaly-diallo/artisan-ai) | Assistant WhatsApp qui répond aux clients d'un artisan pendant qu'il est sur un chantier. Webhooks Twilio signés, abonnements Stripe ([démo](https://artisan-ai-nine.vercel.app)) | Next.js · TypeScript · Supabase · Stripe · Twilio · API Claude |
| [Gmail-Manager](https://github.com/amad-khaly-diallo/Gmail-Manager) | Agent qui trie ma boîte Gmail et prépare des brouillons, sans jamais rien envoyer. Hooks qui contrôlent chaque outil avant exécution | Claude Agent SDK · FastAPI · API Gmail · Supabase · Next.js · n8n |
| [prospection-n8n](https://github.com/amad-khaly-diallo/prospection-n8n) | Prospection B2B automatisée : trouve des cabinets, lit leur site, rédige un email et attend une validation sur Telegram | n8n · Supabase · PostgreSQL · Docker · pytest |
| [facture-electronique](https://github.com/amad-khaly-diallo/facture-electronique) | Génération de factures Factur-X conformes EN 16931 et envoi à une plateforme agréée (B2Brouter) | Python · lxml · Flask · API REST |
| [reservation-api](https://github.com/amad-khaly-diallo/reservation-api) | API de réservation de terrains avec authentification et tests | FastAPI · SQLAlchemy · Alembic · PostgreSQL · JWT · pytest |
| [marsAI](https://github.com/amad-khaly-diallo/marsAI) | Plateforme d'un festival de courts métrages, lead back-end dans une équipe de 5 | Node.js · Express · MariaDB · React · Docker |

## Stack

| | |
|---|---|
| **Back-end** | Python (FastAPI, SQLAlchemy, Alembic, Pydantic), Node.js (Express), TypeScript, API REST, webhooks, JWT |
| **IA et agents** | API Claude, Claude Agent SDK, MCP (serveurs et clients), OpenClaw, n8n |
| **Données** | PostgreSQL, Supabase, MariaDB / MySQL |
| **Front** | React, Next.js, Tailwind CSS, TanStack Query |
| **Qualité et outils** | pytest, Vitest, Ruff, uv, Docker, Git, Vercel, Claude Code |

## Ma façon de travailler

- **Un humain valide avant que l'IA agisse.** Brouillons plutôt qu'envois, file de validations, journal de chaque action avec sa raison.
- **La sécurité dès le départ.** Signatures de webhooks vérifiées, secrets hors du code, moindre privilège, défense contre l'injection de prompt.
- **Des tests et de la documentation.** pytest sur les API et les schémas de base, README qui expliquent le problème, l'architecture et les choix.

📫 khalyamad.d@gmail.com · [amaddiallo.dev](https://amaddiallo.dev) · [LinkedIn](https://www.linkedin.com/in/amad-khaly-diallo/)
