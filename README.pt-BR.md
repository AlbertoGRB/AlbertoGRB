# Alberto Gabriel | Desenvolvedor Full Stack

[← Perfil do GitHub](https://github.com/AlbertoGRB) · [Case studies in English](./project-notes.md)

[Stack](#stack-técnica) · [Estudos de caso](#estudos-de-caso) · [Outros projetos](#outros-projetos)

Desenvolvo sistemas web, APIs e automações com IA para reduzir trabalho manual e conectar ferramentas. Na Clínica Inovassie, desenvolvo ferramentas internas e automatizo relatórios de saúde ocupacional. Curso Sistemas de Informação na UEMG, com previsão de conclusão em 2027.

[Portfólio](https://site-production-1ce1.up.railway.app/) · [LinkedIn](https://www.linkedin.com/in/alberto-gabriel-1b7bb9238/) · [IA Explicada](https://www.instagram.com/iaexplicadaoficial/)

## Stack técnica

<p><strong>Front-end e mobile</strong><br />
<img src="./profile/icons/typescript.svg" alt="" width="19" height="19" />&nbsp;TypeScript &nbsp;·&nbsp; <img src="./profile/icons/react.svg" alt="" width="19" height="19" />&nbsp;React &nbsp;·&nbsp; <img src="./profile/icons/nextjs.svg" alt="" width="19" height="19" />&nbsp;Next.js &nbsp;·&nbsp; <img src="./profile/icons/tailwindcss.svg" alt="" width="19" height="19" />&nbsp;Tailwind&nbsp;CSS &nbsp;·&nbsp; <img src="./profile/icons/react-native.svg" alt="" width="19" height="19" />&nbsp;React&nbsp;Native &nbsp;·&nbsp; <img src="./profile/icons/expo.svg" alt="" width="19" height="19" />&nbsp;Expo
</p>

<p><strong>Back-end</strong><br />
<img src="./profile/icons/nodejs.svg" alt="" width="19" height="19" />&nbsp;Node.js &nbsp;·&nbsp; <img src="./profile/icons/nestjs.svg" alt="" width="19" height="19" />&nbsp;NestJS &nbsp;·&nbsp; <img src="./profile/icons/express.svg" alt="" width="19" height="19" />&nbsp;Express &nbsp;·&nbsp; <img src="./profile/icons/rest-apis.svg" alt="" width="19" height="19" />&nbsp;REST&nbsp;APIs
</p>

<p><strong>Dados e mensageria</strong><br />
<img src="./profile/icons/postgresql.svg" alt="" width="19" height="19" />&nbsp;PostgreSQL &nbsp;·&nbsp; <img src="./profile/icons/prisma.svg" alt="" width="19" height="19" />&nbsp;Prisma &nbsp;·&nbsp; <img src="./profile/icons/redis.svg" alt="" width="19" height="19" />&nbsp;Redis &nbsp;·&nbsp; <img src="./profile/icons/rabbitmq.svg" alt="" width="19" height="19" />&nbsp;RabbitMQ
</p>

<p><strong>IA e automação</strong><br />
<img src="./profile/icons/n8n.svg" alt="" width="19" height="19" />&nbsp;n8n &nbsp;·&nbsp; <img src="./profile/icons/webhooks.svg" alt="" width="19" height="19" />&nbsp;Webhooks &nbsp;·&nbsp; <img src="./profile/icons/llm-apis.svg" alt="" width="19" height="19" />&nbsp;LLM&nbsp;APIs
</p>

<p><strong>Testes e entrega</strong><br />
<img src="./profile/icons/playwright.svg" alt="" width="19" height="19" />&nbsp;Playwright &nbsp;·&nbsp; <img src="./profile/icons/vitest.svg" alt="" width="19" height="19" />&nbsp;Vitest &nbsp;·&nbsp; <img src="./profile/icons/docker.svg" alt="" width="19" height="19" />&nbsp;Docker &nbsp;·&nbsp; <img src="./profile/icons/github-actions.svg" alt="" width="19" height="19" />&nbsp;GitHub&nbsp;Actions
</p>

<p><strong>Desktop (Windows)</strong><br />
<img src="./profile/icons/csharp.svg" alt="" width="19" height="19" />&nbsp;C# &nbsp;·&nbsp; <img src="./profile/icons/dotnet.svg" alt="" width="19" height="19" />&nbsp;.NET &nbsp;·&nbsp; <img src="./profile/icons/wpf.svg" alt="" width="19" height="19" />&nbsp;WPF
</p>

## Como eu trabalho

![Especificar, implementar, testar e revisar, integrar.](./profile/workflow-pt.svg)

Começo pela especificação e pelos critérios de aceite. Uso IA como apoio na implementação, supervisiono tarefas maiores e reviso o código e os testes antes de integrar. O [dev-kit](https://github.com/AlbertoGRB/dev-kit) documenta esse fluxo.

## Estudos de caso

[Agendei](#agendei) · [Encurtaí](#encurtaí) · [Arara](#arara) · [Amanda](#amanda)

### Agendei

[![Teste de concorrência do Agendei: dez pedidos para o mesmo horário, uma reserva confirmada e nove conflitos.](./profile/agendei-result-pt.svg)](https://github.com/AlbertoGRB/agendei/blob/main/api/test/concurrency.e2e-spec.ts)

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
