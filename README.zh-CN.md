# SenangWebs Chatbot (SWC)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> 本译文由机器辅助翻译。[英文 README](README.md) 是权威参考。代码示例和 API 标识符保持原样。

一种具有关键字对话、兼容 OpenRouter 的 AI 和混合路由的嵌入式 JavaScript 聊天机器人。它提供了一个 UMD JavaScript 包和一个单独的样式表，具有现代和经典的布局。

![SenangWebs Chatbot Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-chatbot/master/swc_preview.png)

<a id="installation"></a>
## 安装

```bash
npm install senangwebs-chatbot
```

使用浏览器捆绑器：

```javascript
import * as SWC from "senangwebs-chatbot";
import "senangwebs-chatbot/dist/swc.css";
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = SWC;
```

使用CommonJS:

```javascript
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = require("senangwebs-chatbot");
```

包入口是UMD，用于CommonJS或浏览器捆绑器；它不是原生浏览器 ES 模块。支持在没有 DOM 的情况下要求它。对于 CDN 使用，固定已发布的版本：

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.css">
<script src="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.js"></script>
```

这些CDN示例针对下一个1.4.0版本。在发布之前，请使用本地 `dist` 资产。可读发行版和缩小发行版都在浏览器中公开了 `SWC`、`initializeChatbot`、`OpenRouterAPI` 和 `ContextManager`。主要聊天机器人类是 `SWC.SenangWebsChatbot`。

<a id="keyword-conversations"></a>
## 关键词对话

```html
<div data-swc data-swc-bot-name="Support" data-swc-theme-color="#0D9488" data-swc-chat-display="modern"></div>
```

当DOM准备好时，小部件自动初始化。重复调用 `initializeChatbot()` 不会复制现有小部件。对于自定义知识库，请在加载捆绑包之前添加 `data-swc-manual-init`：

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

每个节点需要唯一的字符串`id`、非空字符串的`keyword`数组以及字符串`reply`。可选的 `options` 需要字符串 `label` 和 `reply_id` 字段；每个知识库选项都必须引用现有节点。支持空知识库。部分关键字匹配不区分大小写。混合模式在没有匹配或匹配置信度低于 `hybridThreshold` 时使用 AI。

知识回复支持净化的HTML。 DOMPurify 是捆绑的，使用其 HTML 配置文件并禁用样式元素。用户消息、AI 输出、后备回复和错误呈现为文字文本。恢复历史记录时也适用这些相同的规则；没有来源的旧版机器人消息使用经过净化的 HTML。

<a id="external-knowledge-base"></a>
## 外部知识库

使用包含相同节点结构的`{ "knowledgeBase": [...] }`的JSON文件。将容器标记为手动初始化，以便自动初始化在获取完成之前不会安装默认知识库：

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

`examples/advanced-features/03-external-knowledge-base.html`中有一个可运行的例子。 `data-swc-load` 加载对话历史记录，而不是知识库。

<a id="ai-and-hybrid-conversations"></a>
## AI和混合对话

将提供商密钥保存在您的服务器上。将小部件指向确切的代理端点：

```html
<div data-swc
     data-swc-api-mode="ai-only"
     data-swc-api-endpoint="/api/chat"
     data-swc-api-model="openai/gpt-3.5-turbo"
     data-swc-api-streaming="true"
     data-swc-system-prompt="You are a concise support assistant."></div>
```

设置模式为`hybrid`优先使用关键字回复。为普通 JSON 补全设置 `data-swc-api-streaming="false"`。当配置了回复延迟时，包括在第一个令牌到达之前，流请求保持可停止状态。

`data-swc-api-base-url`/`baseURL`指定API根：客户端附加`/chat/completions`。 `data-swc-api-endpoint` / `endpointURL` 指定完整端点并优先于根。相对 URL 根据页面的基本 URL 进行解析。将以前在 base-url 属性中显示的代理 URL 迁移到端点属性。

代理接收 OpenAI 兼容的 POST 正文`model`, `messages`, `max_tokens`, `temperature`， 和`stream`。返回聊天完成 JSON 对象`stream`为 false 时，为 SSE。没有配置密钥的代理请求仅发送`Content-Type`应用程序标头。属性标头仅发送至`openrouter.ai`;提供的密钥添加`Authorization`。浏览器 cookie 遵循 fetch 的默认同源策略。

`examples/proxy-servers/`中的例子说明了运输合同。服务器身份验证、滥用防护、CORS 和成本控制必须由主机应用程序配置；这些示例不是生产安全认证。

使用`apiKey`/`data-swc-api-key`的直接OpenRouter访问仍然可用于本地实验。浏览器中配置的任何键对访问者都是可见的。

<a id="configuration"></a>
## 配置

| 属性 | 默认/含义 |
|---|---|
| `data-swc` | 标记小部件容器|
| `data-swc-manual-init` | 跳过automatic/default初始化；显式传递知识库 |
| `data-swc-bot-name` | `Bot` |
| `data-swc-theme-color` | `#007bff`;选择对比度足够的颜色 |
| `data-swc-chat-display` | `classic`;还接受 `modern` |
| `data-swc-reply-duration` | `0`;非负延迟（以毫秒为单位） |
| `data-swc-load` | 历史 JSON 或 relative/absolute 历史 URL |
| `data-swc-api-mode` | `keyword-only`; `hybrid`（当提供 API URL 或密钥时）；还接受 `ai-only` |
| `data-swc-api-key` | 代理可选； OpenRouter | 所需
| `data-swc-api-base-url` | API根；默认 `https://openrouter.ai/api/v1` |
| `data-swc-api-endpoint` | 准确的 proxy/completion URL；覆盖根|
| `data-swc-api-model` | `openai/gpt-3.5-turbo`;使用您的提供商 | 支持的型号
| `data-swc-api-streaming` | `true` |
| `data-swc-api-max-tokens` | `500`; 1 到 32768 之间的整数 |
| `data-swc-api-temperature` | `0.7`; 0 到 2 之间的数字 |
| `data-swc-system-prompt` | `You are a helpful assistant.` |
| `data-swc-hybrid-threshold` | `0.3`; 0 到 1 的数字 |
| `data-swc-context-max-messages` | `10`; 0 到 10000 之间的整数 |
| `data-swc-context-max-tokens` | `2000`;非负整数，估计的对话标记 |
| `data-swc-api-timeout` | `30000`;整个请求的毫秒数，包括重试和正文消耗； `0` 禁用 |
| `data-swc-api-retry-attempts` | `2`; 0 到 10 之间的整数 |
| `data-swc-api-retry-delay` | `1000`;非负基本退避（以毫秒为单位） |
| `data-swc-debug` | `false`;启用诊断日志记录 |

无效的数字设置被拒绝，而不是默默地产生损坏的小部件。保留有效的零设置。初始化失败会发出 `swc:error` 并且不会阻止其他容器初始化。即使内存被禁用或问题超出内存预算，活动用户问题也始终会被发送。系统提示和活动问题与估计的会话内存预算是分开的；令牌估计不能保证提供者的上下文限制。

## JavaScript API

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

构造器创建对话引擎。 `initializeChatbot(knowledgeBase)`将UI挂载到标记的容器中；通过 `element.chatbotInstance` 访问每个安装的引擎。

| 方法 | 行为 |
|---|---|
| `init()` | 选择welcome/first节点并返回其reply/options |
| `handleInput(input, callbacks)` | 返回一个回复承诺；重叠AI输入返回`busy: true`而不记录它|
| `handleOptionSelection(replyId)` | 返回关键字 reply/options |
| `cancelAIResponse()` | 停止生成；返回 AI 请求是否处于活动状态 |
| `getAPIStatus()` | Configuration/status 不暴露API密钥|
| `exportHistory()` | 导出JSON字符串|
| `getHistory()` | 返回分离的历史对象 |
| `getCurrentState()` | 当前节点和消息计数元数据 |
| `loadHistory(data)` | 原子导入历史记录；返回 `{ success, messageCount, messages }` 或 `{ success: false, error, messages: [] }` |
| `clearHistory()` | 取消待处理工作，清除AI上下文，恢复欢迎|
| `destroy()` | 幂等拆解；取消工作并删除拥有的 UI，同时保留主机内容 |

`destroy()`之后，再次初始化容器。对于`data-swc-manual-init`的容器，再次传递知识库。已损坏引擎上的新输入或历史突变将被拒绝。

取消将任何部分AI文本保留为一条机器人消息，返回`cancelled: true`，并使用该标志而不是`onError`调用`onComplete`。 Clear/load/destroy 使挂起的回调无效并丢弃其结果。瞬时网络故障、HTTP 429 和 HTTP 5xx 可能会在内容传送之前重试；取消、超时、malformed/provider 流事件、消费者回调异常和部分响应不会重试。完成回调和错误回调是互斥的。

`OpenRouterAPI`和`ContextManager`也被出口。客户端支持`sendMessage(messages, onChunk, onComplete, onError)`、`cancel()`、`getModelInfo()`。上下文支持`addMessage(role, content)`、`getContext(includeSystem)`、`clear()`、`getStats()`、`getLastMessages(count)`、`setSystemPrompt(prompt)`、`summarize()`、`export()`、`import(data)`和`injectKnowledge(text)`。独立客户端接受上述传输字段，但不带 `mode` 或上下文字段。相对端点需要浏览器文档；服务器端客户端需要绝对 URL。

<a id="history-and-events"></a>
## 历史和事件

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

1.x和2.x历史格式都被接受。类型必须为 `user` 或 `bot`；内容必须是字符串。可选 `source` 为 `keyword`、`api`、`fallback` 或 `error`。无效的导入会使当前对话保持不变。失败的声明性历史记录加载恢复欢迎。外部历史加载会禁用输入，直到它稳定下来； clear/load/destroy 可以使该负载无效。

已安装的小部件在其容器上分派这些事件：

| 事件 | 详细字段（加上 `timestamp`） |
|---|---|
| `swc:history-exported` | `messageCount`, `historyJSON` |
| `swc:history-loaded` | `messageCount` |
| `swc:history-cleared` | 无附加字段 |
| `swc:error` | `code: "configuration"`, `message` |

```javascript
const element = document.querySelector("[data-swc]");
element.addEventListener("swc:history-exported", event => {
  const history = JSON.parse(event.detail.historyJSON);
});
```

历史可能包含个人信息。存储、保留和导出控制属于主机应用程序；该库不会自动保留历史记录。

<a id="styling-and-accessibility"></a>
## 样式和可访问性

覆盖应用程序样式表中的`.swc-bot-message`、`.swc-user-message`、`.swc-input-container`和`.swc-options-container`。文字记录是一个带标签、可聚焦的日志；一个单独的礼貌状态区域宣布已完成的回复和加载状态，而无需宣布每个流式令牌。输入具有可访问的标签，按钮不提交封闭表单，并且焦点仍然可见。减少运动设置会禁用动画和平滑滚动。自定义主题颜色需要主机端对比度验证。

<a id="development-and-release"></a>
## 开发发布

```bash
npm ci
npm run build
npm run check:package
npx playwright install chromium firefox webkit
npm run test:browser
```

该构建准确地发出 `dist/swc.css`、`dist/swc.min.css`、`dist/swc.js` 和 `dist/swc.min.js`。仅在明确许可 ** 后，按照 AGENTS.md 运行带有 `npm test` ** 的单元套件。 CI 运行构建、打包、咨询和浏览器检查；单元检查需要手动工作流程的批准复选框。请参阅 [SECURITY.md](SECURITY.md) 以报告漏洞。

使用`node scripts/serve-examples.cjs`提供示例，然后打开`http://127.0.0.1:8777/examples/index.html`。 `npm run dev` 在观看模式下重建资产。

记录的浏览器基准仍然是Chrome 90+、Firefox 88+、Safari 14+、Edge 90+和Opera 76+。自动浏览器检查使用当前的 Chromium、Firefox 和 WebKit；这些检查并不验证每个历史最低版本。

<a id="license"></a>
## 许可证

麻省理工学院。捆绑的 DOMPurify 许可复制在 [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) 中。
