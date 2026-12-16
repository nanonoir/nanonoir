<!--
Si te gustó mi perfil, conectemos en LinkedIn.
Espero que este README te sirva de inspiración.
Saludos, Nahuel 🫡
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.png" />
  <img src="./assets/banner-light.png" alt="Nahuel Nicolás Noir — Full Stack Developer | AI Engineer. I build AI-powered products from idea to production." width="100%" />
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/nahuelnicolasnoir/"><img src="https://img.shields.io/badge/LinkedIn-3D3D3D?style=for-the-badge&logo=linkedin&logoColor=F5F4EF" alt="LinkedIn" /></a>
  <a href="https://www.noirnahuel.com/en"><img src="https://img.shields.io/badge/Portfolio-3D3D3D?style=for-the-badge&logo=vercel&logoColor=F5F4EF" alt="Portfolio" /></a>
  <a href="mailto:nicolasnoir91@gmail.com"><img src="https://img.shields.io/badge/Email-3D3D3D?style=for-the-badge&logo=gmail&logoColor=F5F4EF" alt="Email" /></a>
  <a href="https://www.noirnahuel.com/Noir_Nahuel_Nicolas_EN.pdf"><img src="https://img.shields.io/badge/Resume_(EN)-FACC15?style=for-the-badge&logo=readthedocs&logoColor=111111&labelColor=FACC15&color=FACC15" alt="Resume EN" /></a>
  <a href="https://www.noirnahuel.com/Noir_Nahuel_Nicolas_ES.pdf"><img src="https://img.shields.io/badge/CV_(ES)-FACC15?style=for-the-badge&logo=readthedocs&logoColor=111111&labelColor=FACC15&color=FACC15" alt="CV ES" /></a>
</p>

I build software that runs in production: **architecture, product, AI and deployment**, end to end. For the last **3+ years** I've been shipping web apps, SaaS platforms and AI agents for real businesses.

- **AI agents in production** with LangGraph, RAG and provider-agnostic LLMs: **300+ users**, answers in **under 3 seconds**.
- **Architecture that scales**: hexagonal, multi-tenant and microservices on Next.js, NestJS and PostgreSQL.
- **Reliability you can measure**: **99.9% uptime**, real-time alerting with Grafana and Sentry, **90%+ test coverage** on critical modules.
- **My own agent harness**, [**bloant**](https://github.com/nanonoir/bloant), is how I ship faster without compromising quality.

## Featured products

<table>
  <tr>
    <td width="52%" valign="middle">
      <a href="https://agendoxa.onflowlabs.com"><img src="./assets/agendoxa.png" alt="Agendoxa — AI scheduling agent and CRM" width="100%" /></a>
    </td>
    <td width="48%" valign="top">
      <h3><a href="https://github.com/nanonoir/Agendoxa">Agendoxa</a></h3>
      <p>Multi-tenant scheduling platform where an AI agent books appointments over WhatsApp and a CRM keeps each business in sync.</p>
      <p>
        <b>300+</b> users served<br />
        <b>&lt;3s</b> AI agent responses<br />
        <b>49%</b> lower estimated infrastructure cost
      </p>
      <p><code>Next.js</code> <code>NestJS</code> <code>PostgreSQL</code> <code>pg-boss</code> <code>LangGraph</code></p>
      <p><a href="https://agendoxa.onflowlabs.com"><b>agendoxa.onflowlabs.com →</b></a></p>
    </td>
  </tr>
  <tr>
    <td width="52%" valign="middle">
      <a href="https://butaca.lat"><img src="./assets/butaca.png" alt="Butaca — AI movie recommendation platform" width="100%" /></a>
    </td>
    <td width="48%" valign="top">
      <h3><a href="https://github.com/nanonoir/butaca">Butaca</a></h3>
      <p>Movie discovery platform with a custom content-based recommendation engine and a Gemini assistant grounded with RAG on pgvector.</p>
      <p>
        <b>1.4M+</b> movies in the catalog<br />
        <b>89%</b> test coverage<br />
        <b>3</b>-person team
      </p>
      <p><code>Next.js</code> <code>Supabase</code> <code>pgvector</code> <code>Vercel AI SDK</code> <code>Gemini</code></p>
      <p><a href="https://butaca.lat"><b>butaca.lat →</b></a></p>
    </td>
  </tr>
  <tr>
    <td width="52%" valign="middle">
      <a href="https://entrenar.shop"><img src="./assets/entrenar.png" alt="EntrenAR — sports nutrition e-commerce" width="100%" /></a>
    </td>
    <td width="48%" valign="top">
      <h3><a href="https://github.com/nanonoir/entrenAR">EntrenAR</a></h3>
      <p>Production e-commerce for sports nutrition with Google Auth, Mercado Pago checkout and location-based shipping.</p>
      <p>
        <b>600+</b> products<br />
        <b>94%</b> faster initial load
      </p>
      <p><code>Next.js</code> <code>TypeScript</code> <code>PostgreSQL</code> <code>Prisma</code> <code>Mercado Pago</code></p>
      <p><a href="https://entrenar.shop"><b>entrenar.shop →</b></a></p>
    </td>
  </tr>
</table>

## Tools I needed, so I built them

| Tool | Problem → fix | Stack |
| --- | --- | --- |
| [**bloant**](https://github.com/nanonoir/bloant) | Every coding harness needs its own setup → one portable agent setup for OpenCode, Pi, Antigravity CLI, Claude Code and Codex CLI. Fast by default, complexity on demand. | `Agents` `Multi-harness` |
| [**pi-subagents-bar**](https://github.com/nanonoir/pi-subagents-bar) | Background subagents run blind → a live sidebar panel with task, model, duration and tokens for every subagent. | `TypeScript` `Pi` |
| [**pi-profile-cycler**](https://github.com/nanonoir/pi-profile-cycler) | Changing the model behind an orchestrator means editing every subagent → one keystroke switches them all. Published on npm. | `TypeScript` `npm` |
| [**pi-subscription-panel**](https://github.com/nanonoir/pi-subscription-panel) | Checking Codex or Claude Code limits means leaving the terminal → quota panels with % left and reset countdowns, right inside Pi. | `Node.js` `MIT` |

## Hackathons

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./assets/neatech.png" alt="NEA Tech 2026 award ceremony, GALCOA team" width="100%" />
      <h3>🥉 3rd place · NEA Tech 2026</h3>
      <p><a href="https://github.com/nanonoir/galcoa"><b>GALCOA+</b></a>: verifiable delivery records for distributors. The customer confirms each delivery and its document fingerprint is registered on Hedera, so it can be proven at any time.</p>
      <p><code>Blockchain</code> <code>Hedera</code> <code>AI</code> <code>TypeScript</code></p>
    </td>
    <td width="50%" valign="top">
      <img src="./assets/hackiathon.png" alt="hackIAthon by Devlights, team presentation" width="100%" />
      <h3>🥉 3rd place · hackIAthon by Devlights</h3>
      <p>AI project built and pitched live by a 5-person team.</p>
      <p><code>Python</code> <code>FastAPI</code> <code>AI</code></p>
    </td>
  </tr>
</table>

## Stack

<p>
  <img src="https://img.shields.io/badge/TypeScript-3D3D3D?style=flat-square&logo=typescript&logoColor=F5F4EF" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-3D3D3D?style=flat-square&logo=react&logoColor=F5F4EF" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-3D3D3D?style=flat-square&logo=nextdotjs&logoColor=F5F4EF" alt="Next.js" />
  <img src="https://img.shields.io/badge/Node.js-3D3D3D?style=flat-square&logo=nodedotjs&logoColor=F5F4EF" alt="Node.js" />
  <img src="https://img.shields.io/badge/NestJS-3D3D3D?style=flat-square&logo=nestjs&logoColor=F5F4EF" alt="NestJS" />
  <img src="https://img.shields.io/badge/Python-3D3D3D?style=flat-square&logo=python&logoColor=F5F4EF" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-3D3D3D?style=flat-square&logo=fastapi&logoColor=F5F4EF" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-3D3D3D?style=flat-square&logo=postgresql&logoColor=F5F4EF" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Supabase-3D3D3D?style=flat-square&logo=supabase&logoColor=F5F4EF" alt="Supabase" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3D3D3D?style=flat-square&logo=tailwindcss&logoColor=F5F4EF" alt="Tailwind CSS" />
</p>
<p>
  <img src="https://img.shields.io/badge/LangGraph-FACC15?style=flat-square&logo=langchain&logoColor=111111" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LangChain-FACC15?style=flat-square&logo=langchain&logoColor=111111" alt="LangChain" />
  <img src="https://img.shields.io/badge/RAG-FACC15?style=flat-square" alt="RAG" />
  <img src="https://img.shields.io/badge/pgvector-FACC15?style=flat-square&logo=postgresql&logoColor=111111" alt="pgvector" />
  <img src="https://img.shields.io/badge/Vercel_AI_SDK-FACC15?style=flat-square&logo=vercel&logoColor=111111" alt="Vercel AI SDK" />
  <img src="https://img.shields.io/badge/OpenAI_SDK-FACC15?style=flat-square&logo=openai&logoColor=111111" alt="OpenAI SDK" />
  <img src="https://img.shields.io/badge/Claude-FACC15?style=flat-square&logo=anthropic&logoColor=111111" alt="Claude" />
  <img src="https://img.shields.io/badge/Gemini-FACC15?style=flat-square&logo=googlegemini&logoColor=111111" alt="Gemini" />
  <img src="https://img.shields.io/badge/Groq-FACC15?style=flat-square" alt="Groq" />
</p>
<p>
  <img src="https://img.shields.io/badge/Docker-3D3D3D?style=flat-square&logo=docker&logoColor=F5F4EF" alt="Docker" />
  <img src="https://img.shields.io/badge/AWS-3D3D3D?style=flat-square&logo=amazonwebservices&logoColor=F5F4EF" alt="AWS" />
  <img src="https://img.shields.io/badge/Nginx-3D3D3D?style=flat-square&logo=nginx&logoColor=F5F4EF" alt="Nginx" />
  <img src="https://img.shields.io/badge/GitHub_Actions-3D3D3D?style=flat-square&logo=githubactions&logoColor=F5F4EF" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Grafana-3D3D3D?style=flat-square&logo=grafana&logoColor=F5F4EF" alt="Grafana" />
  <img src="https://img.shields.io/badge/Sentry-3D3D3D?style=flat-square&logo=sentry&logoColor=F5F4EF" alt="Sentry" />
  <img src="https://img.shields.io/badge/Vitest-3D3D3D?style=flat-square&logo=vitest&logoColor=F5F4EF" alt="Vitest" />
  <img src="https://img.shields.io/badge/Playwright-3D3D3D?style=flat-square&logo=playwright&logoColor=F5F4EF" alt="Playwright" />
  <img src="https://img.shields.io/badge/TDD-3D3D3D?style=flat-square" alt="TDD" />
</p>

## Let's build something useful

Open to **Full Stack and AI Engineering** roles, remote. Have a project or a role in mind? Let's talk.

<p align="center">
  <a href="https://api.whatsapp.com/send/?phone=543794657335&text=Hello%2C+Nahuel%2C+I%27m+contacting+you+through+your+GitHub.&type=phone_number&app_absent=0"><img src="https://img.shields.io/badge/Message_me_on_WhatsApp-FACC15?style=for-the-badge" alt="Message me on WhatsApp" /><img src="https://img.shields.io/badge/-FACC15?style=for-the-badge&logo=whatsapp&logoColor=111111" alt="" /></a>
</p>
