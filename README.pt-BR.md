# SenangWebs Chatbot (SWC)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Esta tradução foi feita com auxílio de tradução automática. O [README em inglês](README.md) é a referência principal. Os exemplos de código e os identificadores da API foram mantidos sem alterações.

Um chatbot JavaScript incorporável com conversas de palavras-chave, IA compatível com OpenRouter e roteamento híbrido. Ele vem com um pacote UMD JavaScript e uma folha de estilo separada, com layouts modernos e clássicos.

![SenangWebs Chatbot Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-chatbot/master/swc_preview.png)

<a id="installation"></a>
## Instalação

```bash
npm install senangwebs-chatbot
```

Com um empacotador de navegador:

```javascript
import * as SWC from "senangwebs-chatbot";
import "senangwebs-chatbot/dist/swc.css";
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = SWC;
```

Com CommonJS:

```javascript
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = require("senangwebs-chatbot");
```

A entrada do pacote é UMD, destinada ao CommonJS ou a um empacotador de navegador; não é um módulo ES do navegador nativo. Há suporte para exigi-lo sem um DOM. Para uso de CDN, fixe uma versão lançada:

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.css">
<script src="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.js"></script>
```

Esses exemplos de CDN têm como alvo a próxima versão 1.4.0. Até que seja publicado, use os ativos locais `dist`. Ambas as distribuições legíveis e minificadas expõem `SWC`, `initializeChatbot`, `OpenRouterAPI` e `ContextManager` no navegador. A classe principal do chatbot é `SWC.SenangWebsChatbot`.

<a id="keyword-conversations"></a>
## Conversas de palavras-chave

```html
<div data-swc data-swc-bot-name="Support" data-swc-theme-color="#0D9488" data-swc-chat-display="modern"></div>
```

Os widgets inicializam automaticamente quando o DOM está pronto. Chamadas repetidas para `initializeChatbot()` não duplicam um widget existente. Para uma base de conhecimento personalizada, adicione `data-swc-manual-init` antes de carregar o pacote:

```html
<div data-swc data-swc-manual-init></div>
<script>
  const knowledgeBase = [
    { id: "welcome", keyword: ["hello", "hi"], reply: "Welcome!", options: [{ label: "Help", reply_id: "help" }] },
    { id: "help", keyword: ["help", "support"], reply: "How can we help?" }
  ];
  initializeChatbot(knowledgeBase);
</script>
```

Cada nó requer uma sequência exclusiva `id`, uma matriz `keyword` de sequências não vazias e uma sequência `reply`. `options` opcional requer campos de string `label` e `reply_id`; cada opção de base de conhecimento deve referir-se a um nó existente. Uma base de conhecimento vazia é suportada. A correspondência parcial de palavras-chave não diferencia maiúsculas de minúsculas. O modo híbrido usa IA quando não há correspondência ou a confiança da correspondência está abaixo de `hybridThreshold`.

As respostas do Knowledge suportam HTML higienizado. DOMPurify é empacotado, usando seu perfil HTML com elementos de estilo desabilitados. Mensagens do usuário, saída de IA, respostas substitutas e erros são renderizados como texto literal. Estas mesmas regras se aplicam ao restaurar o histórico; mensagens de bot herdadas sem fonte usam HTML limpo.

<a id="external-knowledge-base"></a>
## Base de conhecimento externa

Utilize um arquivo JSON contendo `{ "knowledgeBase": [...] }` com a mesma estrutura de nós. Marque o contêiner para inicialização manual para que a inicialização automática não instale a base de conhecimento padrão antes da conclusão da busca:

```html
<div data-swc data-swc-manual-init></div>
<script>
  document.addEventListener("DOMContentLoaded", async () => {
    try {
      const response = await fetch("./knowledge-base.json");
      if (!response.ok) throw new Error("Knowledge base unavailable");
      const data = await response.json();
      initializeChatbot(data.knowledgeBase);
    } catch (error) {
      initializeChatbot(SWC.defaultKnowledgeBase);
    }
  });
</script>
```

Há um exemplo executável em `examples/advanced-features/03-external-knowledge-base.html`. `data-swc-load` carrega o histórico de conversas, não uma base de conhecimento.

<a id="ai-and-hybrid-conversations"></a>
## IA e conversas híbridas

Mantenha as chaves do provedor em seu servidor. Aponte o widget para um endpoint de proxy exato:

```html
<div data-swc
     data-swc-api-mode="ai-only"
     data-swc-api-endpoint="/api/chat"
     data-swc-api-model="openai/gpt-3.5-turbo"
     data-swc-api-streaming="true"
     data-swc-system-prompt="You are a concise support assistant."></div>
```

Defina o modo como `hybrid` para usar respostas de palavras-chave primeiro. Defina `data-swc-api-streaming="false"` para conclusões JSON comuns. As solicitações de streaming permanecem interrompíveis quando um atraso de resposta é configurado, inclusive antes da chegada do primeiro token.

`data-swc-api-base-url` / `baseURL` especifica uma raiz de API: o cliente anexa `/chat/completions`. `data-swc-api-endpoint` / `endpointURL` especificam o terminal completo e têm precedência sobre a raiz. URLs relativos são resolvidos em relação ao URL base da página. Migre URLs de proxy mostrados anteriormente no atributo base-url para o atributo endpoint.

O proxy recebe um corpo POST compatível com OpenAI com `model`, `messages`, `max_tokens`, `temperature` e `stream`. Retorne um objeto JSON de conclusão de bate-papo quando `stream` for falso ou SSE quando for verdadeiro. Solicitações de proxy sem chave configurada enviam apenas o cabeçalho do aplicativo `Content-Type`. Os cabeçalhos de atribuição são enviados apenas para `openrouter.ai`; uma chave fornecida adiciona `Authorization`. Os cookies do navegador seguem a política padrão de mesma origem da busca.

Os exemplos em `examples/proxy-servers/` ilustram o contrato de transporte. Autenticação de servidor, prevenção de abuso, CORS e controles de custos devem ser configurados pelo aplicativo host; esses exemplos não são uma certificação de segurança de produção.

O acesso direto ao OpenRouter com `apiKey`/`data-swc-api-key` permanece disponível para experimentos locais. Qualquer chave configurada em um navegador fica visível para os visitantes.

<a id="configuration"></a>
## Configuração

| Atributo | Padrão/significado |
|---|---|
| `data-swc` | Marca um contêiner de widget |
| `data-swc-manual-init` | Ignorar inicialização de automatic/default; passar uma base de conhecimento explicitamente |
| `data-swc-bot-name` | `Bot` |
| `data-swc-theme-color` | `#007bff`; escolha uma cor com contraste suficiente |
| `data-swc-chat-display` | `classic`; também aceita `modern` |
| `data-swc-reply-duration` | `0`; atraso não negativo em milissegundos |
| `data-swc-load` | Histórico JSON ou um URL de histórico relative/absolute |
| `data-swc-api-mode` | `keyword-only`; `hybrid` quando uma URL ou chave de API é fornecida; também aceita `ai-only` |
| `data-swc-api-key` | Opcional para proxies; necessário para OpenRouter |
| `data-swc-api-base-url` | raiz de API; padrão `https://openrouter.ai/api/v1` |
| `data-swc-api-endpoint` | URL proxy/completion exato; substitui a raiz |
| `data-swc-api-model` | `openai/gpt-3.5-turbo`; use um modelo suportado pelo seu provedor |
| `data-swc-api-streaming` | `true` |
| `data-swc-api-max-tokens` | `500`; número inteiro de 1 a 32768 |
| `data-swc-api-temperature` | `0.7`; número de 0 a 2 |
| `data-swc-system-prompt` | `You are a helpful assistant.` |
| `data-swc-hybrid-threshold` | `0.3`; número de 0 a 1 |
| `data-swc-context-max-messages` | `10`; inteiro de 0 a 10000 |
| `data-swc-context-max-tokens` | `2000`; número inteiro não negativo, tokens de conversação estimados |
| `data-swc-api-timeout` | `30000`; milissegundos para toda a solicitação, incluindo novas tentativas e consumo de corpo; `0` desativa |
| `data-swc-api-retry-attempts` | `2`; inteiro de 0 a 10 |
| `data-swc-api-retry-delay` | `1000`; espera de base não negativa em milissegundos |
| `data-swc-debug` | `false`; ativa o registro de diagnóstico |

Configurações numéricas inválidas são rejeitadas em vez de produzir silenciosamente um widget quebrado. As configurações de zero válidas são preservadas. Falhas de inicialização emitem `swc:error` e não impedem a inicialização de outros contêineres. A pergunta do usuário ativo é sempre enviada, mesmo quando a memória está desativada ou a pergunta excede o limite de memória. O prompt do sistema e a pergunta ativa são separados do orçamento estimado de memória de conversação; estimativas de token não garantem o limite de contexto de um provedor.

<a id="javascript-api"></a>
## API JavaScript

```javascript
const bot = new SWC.SenangWebsChatbot(knowledgeBase, { botName: "Support", themeColor: "#0D9488" }, {
  mode: "hybrid", endpointURL: "https://example.com/api/chat", streaming: true,
  maxTokens: 500, temperature: 0.7, systemPrompt: "Be helpful.",
  contextMaxMessages: 10, contextMaxTokens: 2000, hybridThreshold: 0.3,
  timeout: 30000, retryAttempts: 2, retryDelay: 1000
});
bot.init();
const response = await bot.handleInput("hello", {
  onStart: () => {},
  onChunk: ({ content, fullContent }) => {},
  onComplete: ({ content, model, cancelled }) => {},
  onError: error => {}
});
```

O construtor cria o mecanismo de conversação. `initializeChatbot(knowledgeBase)` monta UI em contêineres marcados; acesse cada motor montado através de `element.chatbotInstance`.

Método | | Comportamento |
|---|---|
| `init()` | Selecione o nó welcome/first e retorne seu nó reply/options |
| `handleInput(input, callbacks)` | Retornar uma promessa para uma resposta; a entrada AI sobreposta retorna `busy: true` sem gravá-la |
| `handleOptionSelection(replyId)` | Retorna uma palavra-chave reply/options |
| `cancelAIResponse()` | Parar geração; retornar se uma solicitação de IA estava ativa |
| `getAPIStatus()` | Configuration/status sem expor a chave API |
| `exportHistory()` | Exportar uma sequência JSON |
| `getHistory()` | Retornar um objeto de histórico desanexado |
| `getCurrentState()` | Nó atual e metadados de contagem de mensagens |
| `loadHistory(data)` | Importar histórico atomicamente; retornar `{ success, messageCount, messages }` ou `{ success: false, error, messages: [] }` |
| `clearHistory()` | Cancelar trabalho pendente, limpar contexto de IA, restaurar boas-vindas |
| `destroy()` | Desmontagem idempotente; cancelar o trabalho e remover a UI de propriedade, preservando o conteúdo do host |

Após `destroy()`, inicialize novamente o contêiner. Para contêineres com `data-swc-manual-init`, passe novamente a base de conhecimento. Novas mutações de entrada ou histórico em um mecanismo destruído são rejeitadas.

O cancelamento retém qualquer texto AI parcial como uma mensagem de bot, retorna `cancelled: true` e invoca `onComplete` com esse sinalizador em vez de `onError`. Clear/load/destroy invalida retornos de chamada pendentes e descarta seus resultados. Falhas transitórias de rede, HTTP 429 e HTTP 5xx podem tentar novamente antes que o conteúdo seja entregue; cancelamento, tempo limite, eventos de fluxo malformed/provider, exceções de retorno de chamada do consumidor e respostas parciais não tentam novamente. Os retornos de chamada de conclusão e erro são mutuamente exclusivos.

`OpenRouterAPI` e `ContextManager` também são exportados. O cliente suporta `sendMessage(messages, onChunk, onComplete, onError)`, `cancel()` e `getModelInfo()`. O contexto suporta `addMessage(role, content)`, `getContext(includeSystem)`, `clear()`, `getStats()`, `getLastMessages(count)`, `setSystemPrompt(prompt)`, `summarize()`, `export()`, `import(data)` e `injectKnowledge(text)`. Os clientes autônomos aceitam os campos de transporte acima sem `mode` ou campos de contexto. Os pontos finais relativos requerem um documento do navegador; os clientes do lado do servidor precisam de URLs absolutos.

<a id="history-and-events"></a>
## História e eventos

```json
{
  "version": "2.0",
  "botName": "Support",
  "themeColor": "#0D9488",
  "messages": [
    { "type": "user", "content": "Hello" },
    { "type": "bot", "content": "Welcome", "source": "keyword", "nodeId": "welcome" }
  ],
  "currentNodeId": "welcome"
}
```

Os formatos de histórico 1.x e 2.x são aceitos. Os tipos devem ser `user` ou `bot`; o conteúdo deve ser uma string. `source` opcional é `keyword`, `api`, `fallback` ou `error`. As importações inválidas deixam a conversa atual inalterada. Falha no carregamento do histórico declarativo restaura as boas-vindas. O carregamento do histórico externo desativa a entrada até que ela seja resolvida; clear/load/destroy pode invalidar essa carga.

Os widgets montados despacham estes eventos em seu contêiner:

| Evento | Campos de detalhe (mais `timestamp`) |
|---|---|
| `swc:history-exported` | `messageCount`, `historyJSON` |
| `swc:history-loaded` | `messageCount` |
| `swc:history-cleared` | Sem campos adicionais |
| `swc:error` | `code: "configuration"`, `message` |

```javascript
const element = document.querySelector("[data-swc]");
element.addEventListener("swc:history-exported", event => {
  const history = JSON.parse(event.detail.historyJSON);
});
```

O histórico pode conter informações pessoais. Os controles de armazenamento, retenção e exportação pertencem ao aplicativo host; a biblioteca não persiste o histórico automaticamente.

<a id="styling-and-accessibility"></a>
## Estilo e acessibilidade

Substitua `.swc-bot-message`, `.swc-user-message`, `.swc-input-container` e `.swc-options-container` na folha de estilo do seu aplicativo. A transcrição é um registro rotulado e focalizável; uma região de status educado separada anuncia respostas concluídas e estado de carregamento sem anunciar cada token transmitido. As entradas têm rótulos acessíveis, os botões não enviam formulários anexos e o foco permanece visível. As configurações de movimento reduzido desativam animações e rolagem suave. As cores do tema personalizado exigem verificação de contraste do lado do host.

<a id="development-and-release"></a>
## Desenvolvimento e lançamento

```bash
npm ci
npm run build
npm run check:package
npx playwright install chromium firefox webkit
npm run test:browser
```

A construção emite exatamente `dist/swc.css`, `dist/swc.min.css`, `dist/swc.js` e `dist/swc.min.js`. Execute o conjunto de unidades com `npm test` ** somente após permissão explícita**, seguindo AGENTS.md. CI executa verificações de construção, empacotamento, consultoria e navegador; as verificações de unidade exigem a caixa de seleção de aprovação do fluxo de trabalho manual. Consulte [SECURITY.md](SECURITY.md) para relatar vulnerabilidades.

Servir exemplos com `node scripts/serve-examples.cjs` e depois abrir `http://127.0.0.1:8777/examples/index.html`. `npm run dev` reconstrói ativos no modo de observação.

A linha de base do navegador documentada permanece Chrome 90+, Firefox 88+, Safari 14+, Edge 90+ e Opera 76+. As verificações automatizadas do navegador usam Chromium, Firefox e WebKit atuais; essas verificações não certificam todas as versões históricas mínimas.

<a id="license"></a>
## Licença

MIT. O licenciamento DOMPurify incluído é reproduzido em [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
