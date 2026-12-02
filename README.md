<p align="center">
  <img src="./assets/header.svg" alt="Mehrdad Dadashi — Software Engineer and AI Engineer" width="100%">
</p>

<p align="center">
  <a href="https://kacirma.app"><img src="https://img.shields.io/badge/Live_product-kacirma.app-22D3A6?style=for-the-badge&labelColor=0D1320" alt="kacirma.app"></a>
  <a href="https://www.linkedin.com/in/mehrdaddadashi"><img src="https://img.shields.io/badge/LinkedIn-mehrdaddadashi-7C6CFF?style=for-the-badge&labelColor=0D1320" alt="LinkedIn"></a>
  <a href="mailto:mehrdad.dadashi@gmail.com"><img src="https://img.shields.io/badge/Email-mehrdad.dadashi@gmail.com-8FA0BA?style=for-the-badge&labelColor=0D1320" alt="Email"></a>
</p>

### Hi, I'm Mehrdad 👋

I have been shipping backend code since 2017, and for the last few years most of it has been about putting AI to work
for real businesses. Today I build **Kaçırma**, a B2B SaaS whose AI agent answers customers on Instagram, WhatsApp and
Telegram, then books, sells and follows up for them. I am its only developer, from design to production.

What I care about: agents that stay inside clear limits (every tool call checked, risky actions sent to a human for
approval), integrations that do not break (signed webhooks, idempotency, queues), and numbers I can show.

<p align="center">
  <img src="./assets/numbers.svg" alt="49 versioned agent tools · 5 business modules · 3 messaging channels · shipping backend since 2017" width="100%">
</p>

## 🛰️ What I'm building

**[Kaçırma](https://kacirma.app)** · AI assistant for small businesses, used by real customers

- **Tool-calling agent** on the OpenAI Responses API with DeepSeek as fallback: a step loop, a tool registry and
  49 versioned tools across five business modules (booking, online shop, real estate and more).
- **Guardrails:** every tool call is schema- and policy-checked at runtime; write actions can turn into requests for
  human approval, and each module has a human handoff, runtime modes and kill switches.
- **RAG** on OpenAI embeddings with hybrid lexical and semantic retrieval; it runs the live help assistant and the shop's
  product and FAQ search.
- **Structured extraction:** reads payment-receipt images, checks the amount against the order and flags a reused receipt.
- **Measured:** a behavioural eval of the sales agent, shadow evaluation, and prompt version, tokens and latency logged
  for every AI run.

## 🧭 Journey

<p align="center">
  <img src="./assets/journey.svg" alt="dibapc.com 2017–2020 · Alpha Credit 2020–2022 · LexaGPT 2023–2025 · Kaçırma 2025–now" width="100%">
</p>

## 🧩 Open source

| Project | What it is |
|---|---|
| [**localdev-mcp**](https://github.com/mehrdad03/localdev-mcp) | Guarded MCP server (TypeScript) that lets AI assistants inspect, edit and test approved local projects: 49 focused tools, no open terminal. |
| [**clientpilot-ai**](https://github.com/mehrdad03/clientpilot-ai) | Laravel Telegram copilot for client conversations: AI suggests the reply, a human decides what is sent. |
| [**laravel-server-auto-installer**](https://github.com/mehrdad03/laravel-server-auto-installer) | One bash script that sets up a production Laravel server on Ubuntu: Nginx, PHP 8.3, MySQL, SSL, Supervisor, backups. |
| [**upwork-laravel-vue-bugfix-case-study**](https://github.com/mehrdad03/upwork-laravel-vue-bugfix-case-study) | Laravel + Vue 3 admin panel with real-world bugs, from the bug report to focused fixes. |
| [**digikala-laravel-ecommerce-spa**](https://github.com/mehrdad03/digikala-laravel-ecommerce-spa) | E-commerce single-page app on Laravel. |
| [**royal-luxury-hotel-concept**](https://github.com/mehrdad03/royal-luxury-hotel-concept) | Scroll-driven hotel website concept in plain HTML, CSS and JS. |

## 🛠️ Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=php,laravel,vue,nuxtjs,ts,nodejs,mysql,postgres,redis,docker,aws,linux,nginx,git&perline=14" alt="PHP, Laravel, Vue, Nuxt, TypeScript, Node.js, MySQL, PostgreSQL, Redis, Docker, AWS, Linux, Nginx, Git">
</p>

<p align="center">
  <code>AI agents</code> <code>tool calling</code> <code>RAG</code> <code>structured outputs</code> <code>agent evals</code>
  <code>MCP servers</code> <code>webhooks</code> <code>queues</code> <code>Livewire</code> <code>PHPUnit</code> <code>Sentry</code>
</p>

<p align="center">
  <sub>English · Türkçe · فارسی · Azərbaycanca</sub>
</p>
