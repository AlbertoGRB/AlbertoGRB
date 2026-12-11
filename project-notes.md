# Project case studies

[← GitHub profile](https://github.com/AlbertoGRB) · [Português](./README.pt-BR.md)

Four projects, the decisions behind them, and the code, test, or demo you can inspect.

[Agendei](#agendei) · [Encurtaí](#encurtaí) · [Arara](#arara) · [Amanda](#amanda)

## Agendei

**How do you stop double bookings when requests arrive together?** Two requests can both see a slot as free before either saves. An availability check in the web app or API alone can't guarantee the slot stays free.

PostgreSQL rejects overlapping confirmed bookings for the same provider, even for services of different lengths. The NestJS API maps a booking conflict to HTTP 409. This keeps the rule at the point where bookings are written, at the cost of a PostgreSQL-specific migration.

**Evidence:** An end-to-end test sends 10 simultaneous requests for one slot and asserts one 201 and nine 409s. It's a test of the booking rule, not a production load benchmark.

React · NestJS · PostgreSQL · RabbitMQ

[Source](https://github.com/AlbertoGRB/agendei) · [Design decision](https://github.com/AlbertoGRB/agendei/blob/main/docs/adr/0002-conflito-de-horario-no-banco.md) · [Concurrency test](https://github.com/AlbertoGRB/agendei/blob/main/api/test/concurrency.e2e-spec.ts) · [Booking GIF](https://github.com/AlbertoGRB/agendei/blob/main/docs/demo.gif)

## Encurtaí

**How do you make a disabled link stop redirecting, even after it has been cached?** Keeping active redirects in Redis is useful, but a stale redirect can outlive a change in the dashboard.

When a link is disabled, the app updates PostgreSQL and evicts that link’s Redis entry instead of waiting for it to expire. The [design decision](https://github.com/AlbertoGRB/encurtai/blob/main/docs/adr/0002-cache-do-redirecionamento.md) explains why the project uses Redis rather than caching redirects at the edge.

**Evidence:** The [integration test](https://github.com/AlbertoGRB/encurtai/blob/ae4bfb7a36100b7d3514134f0b895cc52559cf51/tests/integration/redis.test.ts#L20-L42) verifies that Redis held the destination before eviction and that the redirect lookup returns no result afterward. Playwright disables the link in the dashboard and checks the same public URL for 302 before and 404 afterward. It uses a prepared test session, so it doesn’t cover live GitHub sign-in.

Next.js · TypeScript · PostgreSQL · Redis · Playwright

[Source](https://github.com/AlbertoGRB/encurtai) · [Playwright regression](https://github.com/AlbertoGRB/encurtai/blob/ae4bfb7a36100b7d3514134f0b895cc52559cf51/tests/e2e/links.spec.ts#L44-L62)

## Arara

**How can someone follow a conversation in another language and choose when to speak?** Arara displays live captions in Portuguese. For translated speech, it uses a push-to-talk key and routes the resulting audio through a virtual microphone.

Arara extends [Cicada](https://github.com/wquguru/cicada). Cicada provides the base for capture, captions, and interpretation; Arara adds provider choices and features such as suggestions based on the user's notes.

**Evidence:** The public GIF shows captions and translated speech in a simulated call. The release has a changelog and download.

C# · .NET · WPF

[Source and attribution](https://github.com/AlbertoGRB/arara) · [Demo GIF](https://raw.githubusercontent.com/AlbertoGRB/arara/9e107e2c3df80f5849e15f72d914267f713d6a14/docs/demonstracao.gif) · [Release v0.2.0](https://github.com/AlbertoGRB/arara/releases/tag/v0.2.0)

## Amanda

**How can a WhatsApp assistant answer from a document without getting in the way of a human agent?** My capstone project retrieves relevant passages before answering. When a person takes over, the workflow pauses automated replies for that contact until they are re-enabled.

**Evidence:** The public test guide covers two separate checks: answers based on a fictional product PDF, and a handoff that stops bot replies until reactivation.

n8n · PostgreSQL/pgvector · WhatsApp

[Source](https://github.com/AlbertoGRB/TCC---Chatbot-Um-Sistema-de-Atendimento-Automatizado) · [Test guide: document retrieval and human handoff](https://github.com/AlbertoGRB/TCC---Chatbot-Um-Sistema-de-Atendimento-Automatizado/blob/main/docs/13-testar-agente.md)
