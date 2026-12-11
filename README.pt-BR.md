# Alberto Gabriel | Desenvolvedor Full Stack

[← Perfil do GitHub](https://github.com/AlbertoGRB) · [Case studies in English](./project-notes.md)

Desenvolvo sistemas web, APIs e automações com IA para reduzir trabalho manual e conectar ferramentas. Na Clínica Inovassie, desenvolvo ferramentas internas e automatizo relatórios de saúde ocupacional. Curso Sistemas de Informação na UEMG, com previsão de conclusão em 2027.

[Portfólio](https://site-production-1ce1.up.railway.app/) · [LinkedIn](https://www.linkedin.com/in/alberto-gabriel-1b7bb9238/) · [IA Explicada](https://www.instagram.com/iaexplicadaoficial/)

## Stack técnica

<p><strong>Front-end e mobile</strong><br />
<img src="./profile/typescript.svg" alt="TypeScript" height="30" /> <img src="./profile/react.svg" alt="React" height="30" /> <img src="./profile/nextjs.svg" alt="Next.js" height="30" /> <img src="./profile/tailwindcss.svg" alt="Tailwind CSS" height="30" /> <img src="./profile/react-native.svg" alt="React Native" height="30" /> <img src="./profile/expo.svg" alt="Expo" height="30" />
</p>

<p><strong>Back-end</strong><br />
<img src="./profile/nodejs.svg" alt="Node.js" height="30" /> <img src="./profile/nestjs.svg" alt="NestJS" height="30" /> <img src="./profile/express.svg" alt="Express" height="30" /> <img src="./profile/rest-apis.svg" alt="REST APIs" height="30" />
</p>

<p><strong>Dados e mensageria</strong><br />
<img src="./profile/postgresql.svg" alt="PostgreSQL" height="30" /> <img src="./profile/supabase.svg" alt="Supabase" height="30" /> <img src="./profile/prisma.svg" alt="Prisma" height="30" /> <img src="./profile/redis.svg" alt="Redis" height="30" /> <img src="./profile/rabbitmq.svg" alt="RabbitMQ" height="30" />
</p>

<p><strong>IA e automação</strong><br />
<img src="./profile/n8n.svg" alt="n8n" height="30" /> <img src="./profile/webhooks.svg" alt="Webhooks" height="30" /> <img src="./profile/llm-apis.svg" alt="LLM APIs" height="30" />
</p>

<p><strong>Testes e entrega</strong><br />
<img src="./profile/playwright.svg" alt="Playwright" height="30" /> <img src="./profile/vitest.svg" alt="Vitest" height="30" /> <img src="./profile/docker.svg" alt="Docker" height="30" /> <img src="./profile/github-actions.svg" alt="GitHub Actions" height="30" />
</p>

<p><strong>Desktop (Windows)</strong><br />
<img src="./profile/csharp.svg" alt="C#" height="30" /> <img src="./profile/dotnet.svg" alt=".NET" height="30" /> <img src="./profile/wpf.svg" alt="WPF" height="30" />
</p>

**Como eu trabalho:** começo pela especificação e pelos critérios de aceite. Uso IA como apoio na implementação, supervisiono tarefas maiores e reviso o código e os testes antes de integrar. O [dev-kit](https://github.com/AlbertoGRB/dev-kit) documenta esse fluxo.

## Estudos de caso

[Agendei](#agendei) · [Encurtaí](#encurtaí) · [Arara](#arara) · [Amanda](#amanda)

### Agendei

**Como evitar reservas duplicadas quando os pedidos chegam juntos?** Duas requisições podem encontrar o mesmo horário livre antes que qualquer uma grave a reserva. Consultar a disponibilidade na tela ou na API não resolve essa corrida.

A regra fica no PostgreSQL: o banco rejeita reservas confirmadas que se sobrepõem para o mesmo prestador, inclusive em serviços de durações diferentes. A API NestJS traduz o conflito para HTTP 409. A contrapartida é manter uma migração específica do PostgreSQL.

**Evidência:** o teste envia 10 pedidos simultâneos para o mesmo horário e verifica uma confirmação e nove conflitos. É um teste da regra de reserva, não uma medição de carga em produção.

React · NestJS · PostgreSQL · RabbitMQ

[Código](https://github.com/AlbertoGRB/agendei) · [Decisão de arquitetura](https://github.com/AlbertoGRB/agendei/blob/main/docs/adr/0002-conflito-de-horario-no-banco.md) · [Teste de concorrência](https://github.com/AlbertoGRB/agendei/blob/main/api/test/concurrency.e2e-spec.ts) · [GIF da reserva](https://github.com/AlbertoGRB/agendei/blob/main/docs/demo.gif)

### Encurtaí

**Como garantir que um link desativado pare de redirecionar mesmo após entrar no cache?** O Redis agiliza os redirecionamentos de links ativos, mas uma entrada antiga no cache pode continuar valendo após uma alteração no painel.

Ao desativar um link, a aplicação grava o novo estado no PostgreSQL e remove a entrada no Redis, em vez de esperar o cache expirar. O [registro da decisão](https://github.com/AlbertoGRB/encurtai/blob/main/docs/adr/0002-cache-do-redirecionamento.md) explica por que o projeto preferiu Redis ao cache de borda.

**Evidência:** o [teste de integração](https://github.com/AlbertoGRB/encurtai/blob/ae4bfb7a36100b7d3514134f0b895cc52559cf51/tests/integration/redis.test.ts#L20-L42) confere que o destino está no Redis antes da invalidação e que o link não é mais encontrado depois. O Playwright desativa o link pelo painel e verifica HTTP 302 antes e 404 depois no mesmo endereço. Ele usa uma sessão de teste preparada; não cobre o login real do GitHub.

Next.js · TypeScript · PostgreSQL · Redis · Playwright

[Código](https://github.com/AlbertoGRB/encurtai) · [Teste de regressão](https://github.com/AlbertoGRB/encurtai/blob/ae4bfb7a36100b7d3514134f0b895cc52559cf51/tests/e2e/links.spec.ts#L44-L62)

### Arara

**Como acompanhar uma conversa em outro idioma e escolher quando falar?** O Arara mostra legendas em português. A fala traduzida é acionada por uma tecla e enviada à chamada por um microfone virtual.

O projeto é baseado no [Cicada](https://github.com/wquguru/cicada), que fornece a base de captura, legenda e interpretação. O Arara acrescenta opções de provedores e recursos como sugestões a partir das notas do usuário.

**Evidência:** o GIF público mostra legenda e voz traduzida em uma conversa simulada. O release traz o histórico de mudanças e os arquivos para baixar.

C# · .NET · WPF

[Código e créditos](https://github.com/AlbertoGRB/arara) · [GIF da demonstração](https://raw.githubusercontent.com/AlbertoGRB/arara/9e107e2c3df80f5849e15f72d914267f713d6a14/docs/demonstracao.gif) · [Release v0.2.0](https://github.com/AlbertoGRB/arara/releases/tag/v0.2.0)

### Amanda

**Como responder pelo WhatsApp com base em documentos sem atrapalhar o atendimento humano?** No meu TCC, o assistente busca trechos relevantes antes de responder. Quando alguém assume a conversa, o fluxo pausa as respostas automáticas daquele contato até que sejam reativadas.

**Evidência:** o guia documenta dois testes separados: perguntas sobre o PDF de um produto fictício e transferência com pausa nas respostas do bot.

n8n · PostgreSQL/pgvector · WhatsApp

[Código](https://github.com/AlbertoGRB/TCC---Chatbot-Um-Sistema-de-Atendimento-Automatizado) · [Guia de testes: consulta a PDF e atendimento humano](https://github.com/AlbertoGRB/TCC---Chatbot-Um-Sistema-de-Atendimento-Automatizado/blob/main/docs/13-testar-agente.md)

## Outros projetos

- **[Conforma](https://github.com/AlbertoGRB/conforma):** MVP de conferência de documentos fiscais, ainda sem versão em produção. A [prova do motor](https://github.com/AlbertoGRB/conforma/blob/main/prova-motor/README.md) identificou as causas esperadas em 21 notas sintéticas.
- **[dev-kit](https://github.com/AlbertoGRB/dev-kit):** ferramentas para especificar, testar e revisar alterações feitas com apoio de IA.
