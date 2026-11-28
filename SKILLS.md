---
name: senangwebs-chatbot
description: Website chatbot with keyword replies, OpenRouter-compatible AI, and hybrid mode.
version: 1.4.0
package: senangwebs-chatbot
---

# SenangWebs Chatbot (SWC)

## Quick Reference

- **Purpose**: Embeddable chat widget answering from a keyword knowledge base, an OpenRouter-compatible AI, or both (hybrid)
- **Entry**: `src/js/swc.js` → `dist/swc.js` (main/browser), `dist/swc.min.js`, `dist/swc.css`, `dist/swc.min.css`
- **Global**: `SWC` (namespace; the main class is `SWC.SenangWebsChatbot`)
- **Dependencies**: `dompurify` (bundled)
- **Scripts**: `npm run build`, `npm run dev`, `npm test`, `npm run test:browser`, `npm run check:package`

## Workflow

Work from the repository root. Read `README.md`, `package.json`, and the source modules you will touch before editing. Match existing patterns and the `swc-` CSS prefix. Preserve the 1.x signatures, attributes, and UMD bundle, and keep 1.x/2.x history compatibility. See `SECURITY.md`.

The conversation engine, transport, context, validation, default knowledge base, and DOM mounting are separate modules under `src/js/`.

## HTML Data Attributes

| Attribute | Default / meaning |
|---|---|
| `data-swc` | Marks a widget container |
| `data-swc-manual-init` | Skip automatic mounting; use it when supplying a custom or asynchronously loaded knowledge base |
| `data-swc-bot-name` | `Bot` |
| `data-swc-theme-color` | `#007bff` |
| `data-swc-chat-display` | `classic`; also accepts `modern` |
| `data-swc-reply-duration` | `0`; nonnegative delay in milliseconds |
| `data-swc-load` | History JSON or a history URL (conversation history, not a knowledge base) |
| `data-swc-api-mode` | `keyword-only`; `hybrid` when an API URL or key is supplied; also accepts `ai-only` |
| `data-swc-api-key` | Optional for proxies; required for OpenRouter (visible to visitors) |
| `data-swc-api-base-url` | API root (JS option `baseURL`); default `https://openrouter.ai/api/v1` |
| `data-swc-api-endpoint` | Exact proxy/completion URL (JS option `endpointURL`); overrides the root |
| `data-swc-api-model` | `openai/gpt-3.5-turbo` |
| `data-swc-api-streaming` | `true` |
| `data-swc-api-max-tokens` | `500`; integer from 1 to 32768 |
| `data-swc-api-temperature` | `0.7`; number from 0 to 2 |
| `data-swc-system-prompt` | `You are a helpful assistant.` |
| `data-swc-hybrid-threshold` | `0.3`; number from 0 to 1 |
| `data-swc-context-max-messages` | `10`; integer from 0 to 10000 |
| `data-swc-context-max-tokens` | `2000`; nonnegative integer |
| `data-swc-api-timeout` | `30000` ms for the whole request, including retries; `0` disables |
| `data-swc-api-retry-attempts` | `2`; integer from 0 to 10 |
| `data-swc-api-retry-delay` | `1000`; nonnegative base backoff in milliseconds |
| `data-swc-debug` | `false`; enables diagnostic logging |

Invalid numeric settings are rejected, and a failing widget emits `swc:error` without blocking other widgets. The full reference is in `README.md`.

## JavaScript API

```js
new SWC.SenangWebsChatbot(knowledgeBase, botMetadata, apiConfig)
SWC.initializeChatbot(knowledgeBase)
element.chatbotInstance           // mounted instance on its element
```

### Exports

`SenangWebsChatbot`, `initializeChatbot`, `defaultKnowledgeBase`, `OpenRouterAPI`, `ContextManager`

### Events

- `swc:history-exported` (detail `historyJSON`), `swc:history-loaded`, `swc:history-cleared`
- `swc:error` for invalid widget configuration

## Focus Areas

- Keyword, AI, and hybrid reply modes
- Exact proxy endpoint (`endpointURL`) versus API root (`baseURL`) resolution
- Conversation history export, load, and clear across 1.x/2.x formats
- Pending-work invalidation on clear/load/destroy and cancellation of streaming replies

## Implementation Guidance

- Preserve backward compatibility for all 1.x signatures, attributes, export names, and the UMD bundle
- Keep real provider API keys on the server; the widget talks to a proxy
- Sanitize keyword/legacy bot HTML with the bundled DOMPurify; user, AI, fallback, and error content stays text during live display and history restoration
- Clear, load, and destroy invalidate all pending work
- Cancellation preserves partial text once and completes with `cancelled: true`

## Validation

```bash
npm run build
npm run check:package
npm audit
npm run test:browser
npm test          # unit tests; CI only runs them through the manual workflow approval checkbox
```

Ask the user before running any unit tests, including scripts that run them, unless they have already allowed it in this session.
