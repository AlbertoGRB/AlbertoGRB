![Alberto Gabriel | Full-stack developer · Web apps, APIs & AI automation](./profile-banner.svg)

<p><a href="https://site-production-1ce1.up.railway.app/"><img src="./profile/portfolio.svg" alt="Portfolio" /></a> <a href="https://www.linkedin.com/in/alberto-gabriel-1b7bb9238/"><img src="./profile/linkedin.svg" alt="LinkedIn" /></a> <a href="https://www.instagram.com/iaexplicadaoficial/"><img src="./profile/ia-explicada.svg" alt="IA Explicada" /></a></p>

**Full-stack developer building web apps, APIs, and AI workflows to reduce manual work.** At Clínica Inovassie, I develop internal tools and automate occupational health reporting. I study Information Systems at UEMG (expected 2027).

[Leia em português](./README.pt-BR.md) · [Case studies](./project-notes.md)

[Stack](#core-stack) · [Projects](#selected-projects) · [Demos](#demos-and-activity)

## Core stack

<p><strong>Front end &amp; mobile</strong><br />
<img src="./profile/icons/typescript.svg" alt="" width="19" height="19" />&nbsp;TypeScript &nbsp;·&nbsp; <img src="./profile/icons/react.svg" alt="" width="19" height="19" />&nbsp;React &nbsp;·&nbsp; <img src="./profile/icons/nextjs.svg" alt="" width="19" height="19" />&nbsp;Next.js &nbsp;·&nbsp; <img src="./profile/icons/tailwindcss.svg" alt="" width="19" height="19" />&nbsp;Tailwind&nbsp;CSS &nbsp;·&nbsp; <img src="./profile/icons/react-native.svg" alt="" width="19" height="19" />&nbsp;React&nbsp;Native &nbsp;·&nbsp; <img src="./profile/icons/expo.svg" alt="" width="19" height="19" />&nbsp;Expo
</p>

<p><strong>Back end</strong><br />
<img src="./profile/icons/nodejs.svg" alt="" width="19" height="19" />&nbsp;Node.js &nbsp;·&nbsp; <img src="./profile/icons/nestjs.svg" alt="" width="19" height="19" />&nbsp;NestJS &nbsp;·&nbsp; <img src="./profile/icons/express.svg" alt="" width="19" height="19" />&nbsp;Express &nbsp;·&nbsp; <img src="./profile/icons/rest-apis.svg" alt="" width="19" height="19" />&nbsp;REST&nbsp;APIs
</p>

<p><strong>Databases &amp; messaging</strong><br />
<img src="./profile/icons/postgresql.svg" alt="" width="19" height="19" />&nbsp;PostgreSQL &nbsp;·&nbsp; <img src="./profile/icons/prisma.svg" alt="" width="19" height="19" />&nbsp;Prisma &nbsp;·&nbsp; <img src="./profile/icons/redis.svg" alt="" width="19" height="19" />&nbsp;Redis &nbsp;·&nbsp; <img src="./profile/icons/rabbitmq.svg" alt="" width="19" height="19" />&nbsp;RabbitMQ
</p>

<p><strong>AI &amp; automation</strong><br />
<img src="./profile/icons/n8n.svg" alt="" width="19" height="19" />&nbsp;n8n &nbsp;·&nbsp; <img src="./profile/icons/webhooks.svg" alt="" width="19" height="19" />&nbsp;Webhooks &nbsp;·&nbsp; <img src="./profile/icons/llm-apis.svg" alt="" width="19" height="19" />&nbsp;LLM&nbsp;APIs
</p>

<p><strong>Testing &amp; delivery</strong><br />
<img src="./profile/icons/playwright.svg" alt="" width="19" height="19" />&nbsp;Playwright &nbsp;·&nbsp; <img src="./profile/icons/vitest.svg" alt="" width="19" height="19" />&nbsp;Vitest &nbsp;·&nbsp; <img src="./profile/icons/docker.svg" alt="" width="19" height="19" />&nbsp;Docker &nbsp;·&nbsp; <img src="./profile/icons/github-actions.svg" alt="" width="19" height="19" />&nbsp;GitHub&nbsp;Actions
</p>

<p><strong>Desktop (Windows)</strong><br />
<img src="./profile/icons/csharp.svg" alt="" width="19" height="19" />&nbsp;C# &nbsp;·&nbsp; <img src="./profile/icons/dotnet.svg" alt="" width="19" height="19" />&nbsp;.NET &nbsp;·&nbsp; <img src="./profile/icons/wpf.svg" alt="" width="19" height="19" />&nbsp;WPF
</p>

## Selected projects

<p><a href="https://github.com/AlbertoGRB/agendei/blob/main/api/test/concurrency.e2e-spec.ts"><img src="./profile/project-agendei.svg" width="390" alt="Agendei: 10 requests for one slot. One booking confirmed. Concurrency test." /></a>
<a href="https://github.com/AlbertoGRB/encurtai/blob/ae4bfb7a36100b7d3514134f0b895cc52559cf51/tests/e2e/links.spec.ts#L44-L62"><img src="./profile/project-encurtai.svg" width="390" alt="Encurtaí: A disabled link returns 404, even after caching. Playwright test." /></a></p>

<p><a href="https://github.com/AlbertoGRB/arara/releases/tag/v0.2.0"><img src="./profile/project-arara.svg" width="390" alt="Arara: Live captions and voice translation for Windows. Release v0.2.0." /></a>
<a href="https://github.com/AlbertoGRB/TCC---Chatbot-Um-Sistema-de-Atendimento-Automatizado/blob/main/docs/13-testar-agente.md"><img src="./profile/project-amanda.svg" width="390" alt="Amanda: Answers from documents. Hands off to a person. Test guide." /></a></p>

**Also on GitHub:** [Conforma](https://github.com/AlbertoGRB/conforma), a Brazilian tax-document validation MVP with [synthetic test cases](https://github.com/AlbertoGRB/conforma/blob/main/prova-motor/README.md) · [dev-kit](https://github.com/AlbertoGRB/dev-kit), a toolkit for writing specs, testing changes, and reviewing AI-assisted code.

### Featured test: Agendei

[![Agendei concurrency test: 10 requests for the same slot, 1 booking confirmed and 9 conflicts.](./profile/agendei-result-en.svg)](https://github.com/AlbertoGRB/agendei/blob/main/api/test/concurrency.e2e-spec.ts)

In an end-to-end test, **one of 10 simultaneous requests** booked the slot. PostgreSQL enforced the overlap rule.

[Watch the booking demo (GIF)](https://github.com/AlbertoGRB/agendei/blob/cb0d3c43105d1946e09ad0867894f9f886e60e90/docs/demo.gif) · [Read the database decision](https://github.com/AlbertoGRB/agendei/blob/main/docs/adr/0002-conflito-de-horario-no-banco.md) · [Open the test](https://github.com/AlbertoGRB/agendei/blob/main/api/test/concurrency.e2e-spec.ts)

## How I work

![Specify, implement, test and review, merge.](./profile/workflow-en.svg)

I start with a spec and acceptance criteria. I use AI to help implement changes and supervise larger tasks, then review the code and check the tests before merging. The [dev-kit](https://github.com/AlbertoGRB/dev-kit) documents that workflow.

## Demos and activity

**Agendei:** [watch a booking from selecting a time to confirmation](https://github.com/AlbertoGRB/agendei/blob/cb0d3c43105d1946e09ad0867894f9f886e60e90/docs/demo.gif).

<details>
<summary>Watch Arara in action (GIF)</summary>

Arara shows live captions and voice translation in a simulated conversation. Built on [Cicada](https://github.com/wquguru/cicada).

[![Arara demo: live captions in Portuguese and translated speech in a simulated call.](https://raw.githubusercontent.com/AlbertoGRB/arara/9e107e2c3df80f5849e15f72d914267f713d6a14/docs/demonstracao.gif)](https://github.com/AlbertoGRB/arara#o-que-ele-faz)

</details>

<details>
<summary>Play the GitHub contribution snake</summary>

![Contribution snake based on AlbertoGRB's public GitHub contribution calendar from June 14 to December 11, 2026.](./profile/contribution-snake.svg)

[Public GitHub contribution calendar](https://github.com/AlbertoGRB). This animation is a snapshot taken on December 11, 2026.

</details>
