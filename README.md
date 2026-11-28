# Awesome TypeScript AI Agents

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey.svg)](LICENSE)

Open-source tools for building AI agents in TypeScript and Node.js: agent frameworks such as Mastra, LangGraph.js, the Vercel AI SDK and the OpenAI Agents SDK, plus MCP servers and clients, chat UI, browser automation, local models, durable workflows, evals and tracing.

Most agent tooling is written for Python first. This list collects the projects that treat TypeScript as the main language and says when each one fits. Every entry is a public repository. Licences come from GitHub, and "see repository" means GitHub couldn't classify the licence file, so read it before you adopt the project. Some entries have a hosted product next to the open-source code; check what is free before you commit.

## Contents

- [Which tool do I need?](#which-tool-do-i-need)
- [Which TypeScript AI agent framework should I use?](#which-typescript-ai-agent-framework-should-i-use)
- [Agent frameworks](#agent-frameworks)
- [MCP in TypeScript](#mcp-in-typescript)
- [UI and chat](#ui-and-chat)
- [Browser and tool use](#browser-and-tool-use)
- [Local models from Node](#local-models-from-node)
- [Durable workflows and queues](#durable-workflows-and-queues)
- [Evals and tracing](#evals-and-tracing)
- [FAQ](#faq)
- [Contributing](#contributing)
- [Related lists](#related-lists)
- [Related repositories](#related-repositories)

## Which tool do I need?

| You want to | Look at |
|---|---|
| Build an agent with workflows, memory and evals in one TypeScript framework | [Mastra](https://github.com/mastra-ai/mastra). |
| Control every step of a stateful agent as a graph | [LangGraph.js](https://github.com/langchain-ai/langgraphjs). |
| Call models and stream to a React or Next.js UI | [Vercel AI SDK](https://github.com/vercel/ai) with [assistant-ui](https://github.com/assistant-ui/assistant-ui). |
| Build multi-agent handoffs with guardrails and tracing | [OpenAI Agents SDK for JS](https://github.com/openai/openai-agents-js). |
| Expose your own tools to any MCP client | [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) or [FastMCP](https://github.com/punkpeye/fastmcp). |
| Let an agent drive a web browser | [Stagehand](https://github.com/browserbase/stagehand) or [Playwright MCP](https://github.com/microsoft/playwright-mcp). |
| Run a model on your own machine from Node | [Ollama JS](https://github.com/ollama/ollama-js). |
| Make a long agent run survive crashes and retries | [Inngest](https://github.com/inngest/inngest) or [Trigger.dev](https://github.com/triggerdotdev/trigger.dev). |
| Test prompts and trace what your agent did | [Promptfoo](https://github.com/promptfoo/promptfoo) and [Langfuse](https://github.com/langfuse/langfuse). |

## Which TypeScript AI agent framework should I use?

What each framework's README says, and when to take it:

| Framework | From its README | Best when |
|---|---|---|
| [Mastra](https://github.com/mastra-ai/mastra) | Bundles agents, a graph workflow engine, memory, evals and observability in one package. | You want an all-in-one stack. |
| [LangGraph.js](https://github.com/langchain-ai/langgraphjs) | Calls itself a low-level orchestration framework with durable execution and human-in-the-loop. | You want explicit control over state. |
| [Vercel AI SDK](https://github.com/vercel/ai) | A provider-agnostic toolkit that targets UI frameworks and Node.js alike. | The UI is the centre of the app. |
| [OpenAI Agents SDK for JS](https://github.com/openai/openai-agents-js) | Centres on handoffs, guardrails and built-in tracing, and isn't limited to OpenAI models. | Handoffs between agents are the core idea. |

That is a rough rule, not a ranking.

## Agent frameworks

- [Mastra](https://github.com/mastra-ai/mastra) — A TypeScript framework with agents, workflows, memory, evals and observability built in, plus MCP server authoring. Licence: see repository.
- [LangGraph.js](https://github.com/langchain-ai/langgraphjs) — Lets you model an agent as a graph with durable execution and human review points. MIT.
- [LangChain.js](https://github.com/langchain-ai/langchainjs) — A large set of model, vector store and tool integrations behind a common interface. MIT.
- [Deep Agents JS](https://github.com/langchain-ai/deepagentsjs) — A higher-level harness on LangChain for agents that plan, spawn subagents and use a file system. MIT.
- [VoltAgent](https://github.com/VoltAgent/voltagent) — An open-source TypeScript framework with memory, RAG, guardrails and MCP, paired with an optional hosted console. MIT.
- [OpenAI Agents SDK for JS](https://github.com/openai/openai-agents-js) — A small framework for multi-agent workflows and realtime voice agents that works with providers beyond OpenAI. MIT.
- [Vercel AI SDK](https://github.com/vercel/ai) — One API over many model providers, with helpers for Next.js, React, Svelte, Vue and plain Node. Licence: see repository.
- [Genkit](https://github.com/genkit-ai/genkit) — Google's framework for AI apps; the JavaScript and TypeScript SDK is the one its README calls production-ready. Apache-2.0.
- [Inngest AgentKit](https://github.com/inngest/agent-kit) — Builds networks of agents with deterministic routing and MCP tools. Apache-2.0.
- [Cloudflare Agents](https://github.com/cloudflare/agents) — Build and deploy agents on Cloudflare. MIT.
- [Claude Agent SDK for TypeScript](https://github.com/anthropics/claude-agent-sdk-typescript) — Embeds the agent loop from Claude Code in your own program, with file, command and codebase abilities. Licence: see repository.
- [ElizaOS](https://github.com/elizaOS/eliza) — An open-source project that describes itself as an agentic operating system. MIT.

## MCP in TypeScript

- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) — The official SDK for writing MCP servers and clients in TypeScript. Licence: see repository.
- [FastMCP](https://github.com/punkpeye/fastmcp) — A TypeScript framework for building MCP servers. MIT.
- [mcp-use](https://github.com/mcp-use/mcp-use) — A full-stack framework for MCP servers and for MCP apps shown inside ChatGPT or Claude. MIT.
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) — Testing tools for MCP servers, from the protocol's maintainers. Licence: see repository.
- [MCP reference servers](https://github.com/modelcontextprotocol/servers) — The protocol's own reference servers. Licence: see repository.

## UI and chat

- [assistant-ui](https://github.com/assistant-ui/assistant-ui) — React components for building an AI chat interface. MIT.
- [CopilotKit](https://github.com/CopilotKit/CopilotKit) — Front-end pieces for agent-driven and generative UI; its makers also created the AG-UI protocol. MIT.
- [Vercel chatbot template](https://github.com/vercel/chatbot) — A full Next.js chatbot you can fork and change, useful as a worked example. Licence: see repository.

## Browser and tool use

- [Stagehand](https://github.com/browserbase/stagehand) — An SDK for extracting data from, and interacting with, any website. MIT.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) — Gives an MCP client control of a Playwright browser. Apache-2.0.
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) — Hands a coding agent the Chrome DevTools for inspecting and debugging pages. Apache-2.0.
- [E2B](https://github.com/e2b-dev/E2B) — A secure environment that gives agents real-world tools. Apache-2.0.

## Local models from Node

- [Ollama JS](https://github.com/ollama/ollama-js) — The JavaScript client for talking to a local Ollama server. MIT.

## Durable workflows and queues

- [Inngest](https://github.com/inngest/inngest) — Step functions that keep their state, for AI workflows on serverless, servers or the edge. Licence: see repository.
- [Trigger.dev](https://github.com/triggerdotdev/trigger.dev) — Deploys long-running agents and background jobs as durable tasks. Apache-2.0.
- [Workflow SDK](https://github.com/vercel/workflow) — Turns ordinary TypeScript functions into durable ones that retry failed steps and can pause without using compute. Apache-2.0.

## Evals and tracing

- [Promptfoo](https://github.com/promptfoo/promptfoo) — Declarative test configs for prompts, agents and RAG, plus red-team scans, run from the CLI or CI. MIT.
- [Langfuse](https://github.com/langfuse/langfuse) — The self-hostable platform for agent traces, evals and prompt management, built on OpenTelemetry. Licence: see repository.
- [Langfuse JS](https://github.com/langfuse/langfuse-js) — The TypeScript SDK that sends your traces to the platform above. MIT.
- [OpenInference](https://github.com/Arize-ai/openinference) — OpenTelemetry conventions and instrumentation for LLM calls, tools and retrieval, with JavaScript packages. Apache-2.0.
- [OpenLLMetry JS](https://github.com/traceloop/openllmetry-js) — OpenTelemetry-based observability for LLM apps in TypeScript. Apache-2.0.

## FAQ

### Which TypeScript AI agent framework should I use?

Mastra for an all-in-one stack, LangGraph.js when you want explicit control over state, the Vercel AI SDK when the UI is the centre of the app, and the OpenAI Agents SDK when handoffs between agents are the core idea. The [comparison table](#which-typescript-ai-agent-framework-should-i-use) has the details.

### Can I build AI agents without Python?

Yes. Every entry in this list treats TypeScript as its main language, from [agent frameworks](#agent-frameworks) to MCP, evals and tracing.

### How do I build an MCP server in TypeScript?

Start with the official [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk), or [FastMCP](https://github.com/punkpeye/fastmcp) if you want less boilerplate. See [MCP in TypeScript](#mcp-in-typescript).

## Contributing

Suggestions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first; it's short. One project per pull request, a public repository, and one honest sentence about when to pick it.

## Related lists

- [Awesome](https://github.com/sindresorhus/awesome) — the index of awesome lists this one follows.

## Related repositories

- [AI Engineering Toolkit](https://github.com/arslanramay/ai-engineering-toolkit) — the wider list of tools for agents, MCP, RAG, local models and evaluation.
- [Awesome AWS AI Engineering](https://github.com/arslanramay/awesome-aws-ai-engineering) — the same kind of list for AWS: Bedrock, AgentCore, Strands, SageMaker and CDK.
- [Awesome GCP AI Engineering](https://github.com/arslanramay/awesome-gcp-ai-engineering) — the same kind of list for Google Cloud: ADK, A2A, Gemini, Vertex AI and Cloud Run.
- [Claude Code Engineering Playbook](https://github.com/arslanramay/claude-code-engineering-playbook) — global CLAUDE.md rules, hooks and skills for Claude Code, each with the reason behind it.
- [Production AI Backend](https://github.com/arslanramay/production-ai-backend) — a tested FastAPI reference service for putting an LLM behind an API: API keys, rate limits, idempotency, retries, streaming and evals.
- [AI Agent Frameworks Compared](https://github.com/arslanramay/ai-agent-frameworks-compared) — one research-assistant agent built eight ways, with measured results and a decision guide.
- [RAG Pipeline Cookbook](https://github.com/arslanramay/rag-pipeline-cookbook) — a RAG pipeline built from scratch in plain Python, from chunking to retrieval evals.
- [MCP Server Cookbook](https://github.com/arslanramay/mcp-server-cookbook) — runnable lessons for building, securing, testing and deploying MCP servers in Python and TypeScript.
- [LLM Evals and Guardrails Guide](https://github.com/arslanramay/llm-evals-and-guardrails-guide) — tested Python code for evals on LLM apps, RAG and agents, and guardrails against prompt injection.
