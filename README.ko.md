# SenangWebs Chatbot (SWC)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> 이 번역은 기계 번역의 도움을 받았습니다. [영문 README](README.md)를 기준으로 참고하세요. 코드 예제와 API 식별자는 원문 그대로 유지됩니다.

키워드 대화, OpenRouter 호환 AI 및 하이브리드 라우팅을 갖춘 내장형 JavaScript 챗봇입니다. 현대적이고 고전적인 레이아웃을 갖춘 UMD JavaScript 번들과 별도의 스타일시트를 제공합니다.

![SenangWebs Chatbot Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-chatbot/master/swc_preview.png)

<a id="installation"></a>
## 설치

```bash
npm install senangwebs-chatbot
```

브라우저 번들러를 사용하면 다음과 같습니다.

```javascript
import * as SWC from "senangwebs-chatbot";
import "senangwebs-chatbot/dist/swc.css";
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = SWC;
```

CommonJS를 사용하면:

```javascript
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = require("senangwebs-chatbot");
```

패키지 항목은 CommonJS 또는 브라우저 번들러용 UMD입니다. 기본 브라우저 ES 모듈이 아닙니다. DOM 없이 요구하는 것이 지원됩니다. CDN을 사용하려면 출시된 버전을 고정하세요.

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.css">
<script src="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.js"></script>
```

이러한 CDN 예제는 다음 1.4.0 릴리스를 대상으로 합니다. 게시될 때까지 로컬 `dist` 자산을 사용하세요. 읽기 가능한 배포판과 축소된 배포판 모두 브라우저에 `SWC`, `initializeChatbot`, `OpenRouterAPI` 및 `ContextManager`를 노출합니다. 주요 챗봇 클래스는 `SWC.SenangWebsChatbot`입니다.

<a id="keyword-conversations"></a>
## 키워드 대화

```html
<div data-swc data-swc-bot-name="Support" data-swc-theme-color="#0D9488" data-swc-chat-display="modern"></div>
```

DOM이 준비되면 위젯이 자동으로 초기화됩니다. `initializeChatbot()`에 대한 반복 호출은 기존 위젯을 복제하지 않습니다. 사용자 정의 기술 자료의 경우 번들을 로드하기 전에 `data-swc-manual-init`를 추가하세요.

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

각 노드에는 고유 문자열 `id`, 비어 있지 않은 문자열의 `keyword` 배열 및 문자열 `reply`가 필요합니다. 선택적 `options`에는 문자열 `label` 및 `reply_id` 필드가 필요합니다. 모든 지식 기반 옵션은 기존 노드를 참조해야 합니다. 빈 기술 자료가 지원됩니다. 부분 키워드 일치는 대소문자를 구분하지 않습니다. 하이브리드 모드에서는 일치 항목이 없거나 일치 신뢰도가 `hybridThreshold` 미만인 경우 AI를 사용합니다.

Knowledge 답변은 정리된 HTML을 지원합니다. DOMPurify는 스타일 요소가 비활성화된 HTML 프로필을 사용하여 번들로 제공됩니다. 사용자 메시지, AI 출력, 대체 응답 및 오류는 리터럴 텍스트로 렌더링됩니다. 기록을 복원할 때도 이와 동일한 규칙이 적용됩니다. 소스가 없는 레거시 봇 메시지는 삭제된 HTML을 사용합니다.

<a id="external-knowledge-base"></a>
## 외부 지식 기반

동일한 노드 구조를 가진 `{ "knowledgeBase": [...] }`가 포함된 JSON 파일을 사용하세요. 가져오기가 완료되기 전에 자동 초기화가 기본 기술 자료를 설치하지 않도록 컨테이너를 수동 초기화로 표시합니다.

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

`examples/advanced-features/03-external-knowledge-base.html`에는 실행 가능한 예제가 있습니다. `data-swc-load`는 지식 기반이 아닌 대화 기록을 로드합니다.

<a id="ai-and-hybrid-conversations"></a>
## AI 및 하이브리드 대화

공급자 키를 서버에 보관하세요. 위젯이 정확한 프록시 엔드포인트를 가리키도록 합니다.

```html
<div data-swc
     data-swc-api-mode="ai-only"
     data-swc-api-endpoint="/api/chat"
     data-swc-api-model="openai/gpt-3.5-turbo"
     data-swc-api-streaming="true"
     data-swc-system-prompt="You are a concise support assistant."></div>
```

키워드 응답을 먼저 사용하려면 모드를 `hybrid`로 설정하세요. 일반적인 JSON 완성을 위해 `data-swc-api-streaming="false"`를 설정합니다. 첫 번째 토큰이 도착하기 전을 포함하여 응답 지연이 구성되면 스트리밍 요청은 중지 가능한 상태로 유지됩니다.

`data-swc-api-base-url` / `baseURL`는 API 루트를 지정합니다. 클라이언트는 `/chat/completions`를 추가합니다. `data-swc-api-endpoint` / `endpointURL`는 전체 엔드포인트를 지정하고 루트보다 우선순위를 갖습니다. 상대 URL은 페이지의 기본 URL을 기준으로 확인됩니다. 이전에 base-url 속성에 표시된 프록시 URL을 엔드포인트 속성으로 마이그레이션합니다.

프록시는 `model`, `messages`, `max_tokens`, `temperature` 및 `stream`가 포함된 OpenAI 호환 POST 본문을 수신합니다. `stream`가 false인 경우 채팅 완료 JSON 객체를 반환하고, true인 경우 SSE를 반환합니다. 구성된 키가 없는 프록시 요청은 `Content-Type` 애플리케이션 헤더만 보냅니다. 속성 헤더는 `openrouter.ai`로만 전송됩니다. 제공된 키는 `Authorization`를 추가합니다. 브라우저 쿠키는 가져오기의 기본 동일 출처 정책을 따릅니다.

`examples/proxy-servers/`의 예는 전송 계약을 보여줍니다. 서버 인증, 남용 방지, CORS 및 비용 제어는 호스트 애플리케이션에서 구성해야 합니다. 이러한 예는 프로덕션 보안 인증이 아닙니다.

`apiKey` / `data-swc-api-key`를 통한 직접 OpenRouter 액세스는 로컬 실험에 계속 사용할 수 있습니다. 브라우저에 구성된 모든 키는 방문자에게 표시됩니다.

<a id="configuration"></a>
## 구성

| 속성 | 기본값 / 의미 |
|---|---|
| `data-swc` | 위젯 컨테이너를 표시합니다. |
| `data-swc-manual-init` | automatic/default 초기화 건너뛰기; 기술 자료를 명시적으로 | 전달
| `data-swc-bot-name` | `Bot` |
| `data-swc-theme-color` | `#007bff`; 대비가 충분한 색상을 선택하세요 |
| `data-swc-chat-display` | `classic`; `modern` |도 허용됩니다.
| `data-swc-reply-duration` | `0`; 음이 아닌 지연(밀리초) |
| `data-swc-load` | 기록 JSON 또는 relative/absolute 기록 URL |
| `data-swc-api-mode` | `keyword-only`; API URL 또는 키가 제공되는 경우 `hybrid`; `ai-only` |도 허용됩니다.
| `data-swc-api-key` | 프록시의 경우 선택 사항입니다. OpenRouter |에 필요
| `data-swc-api-base-url` | API 루트; 기본 `https://openrouter.ai/api/v1` |
| `data-swc-api-endpoint` | 정확한 proxy/completion URL; 루트 |를 재정의합니다.
| `data-swc-api-model` | `openai/gpt-3.5-turbo`; 제공업체 |에서 지원하는 모델을 사용하세요.
| `data-swc-api-streaming` | `true` |
| `data-swc-api-max-tokens` | `500`; 1부터 32768까지의 정수 |
| `data-swc-api-temperature` | `0.7`; 0에서 2까지의 숫자 |
| `data-swc-system-prompt` | `You are a helpful assistant.` |
| `data-swc-hybrid-threshold` | `0.3`; 0에서 1까지의 숫자|
| `data-swc-context-max-messages` | `10`; 0부터 10000까지의 정수 |
| `data-swc-context-max-tokens` | `2000`; 음수가 아닌 정수, 예상 대화 토큰 |
| `data-swc-api-timeout` | `30000`; 재시도 및 본문 소비를 포함한 전체 요청에 대한 밀리초 `0`는 |를 비활성화합니다.
| `data-swc-api-retry-attempts` | `2`; 0에서 10 사이의 정수 |
| `data-swc-api-retry-delay` | `1000`; 음이 아닌 기본 백오프(밀리초) |
| `data-swc-debug` | `false`; 진단 로깅 |를 활성화합니다.

깨진 위젯을 자동으로 생성하는 대신 잘못된 숫자 설정이 거부됩니다. 유효한 0 설정은 유지됩니다. 초기화 실패는 `swc:error`를 방출하며 다른 컨테이너의 초기화를 방해하지 않습니다. 활성 사용자 질문은 메모리가 비활성화되거나 질문이 메모리 예산을 초과하는 경우에도 항상 전송됩니다. 시스템 프롬프트 및 활성 질문은 예상 대화 메모리 예산과 별개입니다. 토큰 추정치는 공급자의 컨텍스트 제한을 보장하지 않습니다.

<a id="javascript-api"></a>
## 자바스크립트 API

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

생성자는 대화 엔진을 생성합니다. `initializeChatbot(knowledgeBase)`는 UI를 표시된 컨테이너에 마운트합니다. `element.chatbotInstance`를 통해 장착된 각 엔진에 액세스합니다.

| 방법 | 동작 |
|---|---|
| `init()` | welcome/first 노드를 선택하고 해당 reply/options |를 반환합니다.
| `handleInput(input, callbacks)` | 응답에 대한 약속 반환; AI 입력이 겹치면 기록하지 않고 `busy: true`가 반환됩니다. |
| `handleOptionSelection(replyId)` | 키워드 반환 reply/options |
| `cancelAIResponse()` | 생성 중지; AI 요청이 활성화되었는지 여부를 반환합니다. |
| `getAPIStatus()` | Configuration/status API 키 |를 노출하지 않고
| `exportHistory()` | JSON 문자열 | 내보내기
| `getHistory()` | 분리된 기록 객체 반환 |
| `getCurrentState()` | 현재 노드 및 메시지 수 메타데이터 |
| `loadHistory(data)` | 원자적으로 기록을 가져옵니다. `{ success, messageCount, messages }` 또는 `{ success: false, error, messages: [] }` |를 반환합니다.
| `clearHistory()` | 보류 중인 작업 취소, AI 컨텍스트 지우기, 환영 복원 |
| `destroy()` | 멱등성 분해; 호스트 콘텐츠 |를 유지하면서 작업을 취소하고 소유 UI를 제거합니다.

`destroy()` 이후 컨테이너를 다시 초기화합니다. `data-swc-manual-init`가 포함된 컨테이너의 경우 지식 베이스를 다시 전달하세요. 파괴된 엔진의 새로운 입력 또는 기록 변이는 거부됩니다.

취소하면 부분 AI 텍스트가 하나의 봇 메시지로 유지되고 `cancelled: true`가 반환되며 `onError`가 아닌 해당 플래그를 사용하여 `onComplete`가 호출됩니다. Clear/load/destroy는 보류 중인 콜백을 무효화하고 해당 결과를 삭제합니다. 일시적인 네트워크 오류, HTTP 429 및 HTTP 5xx는 콘텐츠가 전달되기 전에 재시도할 수 있습니다. 취소, 시간 초과, malformed/provider 스트림 이벤트, 소비자 콜백 예외 및 부분 응답은 재시도하지 않습니다. 완료 및 오류 콜백은 상호 배타적입니다.

`OpenRouterAPI` 및 `ContextManager`도 내보냅니다. 클라이언트는 `sendMessage(messages, onChunk, onComplete, onError)`, `cancel()` 및 `getModelInfo()`를 지원합니다. 컨텍스트는 `addMessage(role, content)`, `getContext(includeSystem)`, `clear()`, `getStats()`, `getLastMessages(count)`, `setSystemPrompt(prompt)`, `summarize()`, `export()`, `import(data)` 및 `injectKnowledge(text)`를 지원합니다. 독립형 클라이언트는 `mode` 또는 컨텍스트 필드 없이 위의 전송 필드를 허용합니다. 상대 끝점에는 브라우저 문서가 필요합니다. 서버 측 클라이언트에는 절대 URL이 필요합니다.

<a id="history-and-events"></a>
## 역사와 사건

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

1.x 및 2.x 기록 형식이 모두 허용됩니다. 유형은 `user` 또는 `bot`여야 합니다. 내용은 문자열이어야 합니다. 옵션 `source`는 `keyword`, `api`, `fallback` 또는 `error`입니다. 잘못된 가져오기로 인해 현재 대화가 변경되지 않습니다. 실패한 선언 기록 로드 복원을 환영합니다. 외부 기록 로딩은 안정될 때까지 입력을 비활성화합니다. clear/load/destroy는 ​​해당 로드를 무효화할 수 있습니다.

탑재된 위젯은 컨테이너에 다음 이벤트를 전달합니다.

| 이벤트 | 세부 정보 필드(+ `timestamp`) |
|---|---|
| `swc:history-exported` | `messageCount`, `historyJSON` |
| `swc:history-loaded` | `messageCount` |
| `swc:history-cleared` | 추가 필드 없음 |
| `swc:error` | `code: "configuration"`, `message` |

```javascript
const element = document.querySelector("[data-swc]");
element.addEventListener("swc:history-exported", event => {
  const history = JSON.parse(event.detail.historyJSON);
});
```

기록에는 개인 정보가 포함될 수 있습니다. 저장, 보존 및 내보내기 제어는 호스트 애플리케이션에 속합니다. 라이브러리는 자동으로 기록을 유지하지 않습니다.

<a id="styling-and-accessibility"></a>
## 스타일과 접근성

애플리케이션 스타일시트에서 `.swc-bot-message`, `.swc-user-message`, `.swc-input-container` 및 `.swc-options-container`를 재정의합니다. 기록은 레이블이 지정되고 집중 가능한 로그입니다. 별도의 폴라이트 상태 영역은 스트리밍된 모든 토큰을 발표하지 않고 완료된 응답 및 로드 상태를 발표합니다. 입력에는 접근 가능한 레이블이 있고 버튼은 둘러싸는 양식을 제출하지 않으며 포커스는 계속 표시됩니다. 동작 감소 설정은 애니메이션과 부드러운 스크롤을 비활성화합니다. 사용자 정의 테마 색상에는 호스트 측 대비 확인이 필요합니다.

<a id="development-and-release"></a>
## 개발 및 출시

```bash
npm ci
npm run build
npm run check:package
npx playwright install chromium firefox webkit
npm run test:browser
```

빌드는 정확히 `dist/swc.css`, `dist/swc.min.css`, `dist/swc.js` 및 `dist/swc.min.js`를 내보냅니다. AGENTS.md에 따라 명시적인 권한 ** 후에만 `npm test` **를 사용하여 단위 제품군을 실행합니다. CI는 빌드, 패키징, 자문 및 브라우저 검사를 실행합니다. 단위 확인에는 수동 워크플로의 승인 확인란이 필요합니다. 취약점 보고는 [SECURITY.md](SECURITY.md)를 참조하세요.

`node scripts/serve-examples.cjs`로 예시를 제공한 다음 `http://127.0.0.1:8777/examples/index.html`를 엽니다. `npm run dev`는 감시 모드에서 자산을 재구축합니다.

문서화된 브라우저 기준은 Chrome 90+, Firefox 88+, Safari 14+, Edge 90+ 및 Opera 76+로 유지됩니다. 자동화된 브라우저 검사는 최신 Chromium, Firefox 및 WebKit을 사용합니다. 이러한 검사는 모든 기록 최소 버전을 인증하지 않습니다.

<a id="license"></a>
## 특허

MIT. 번들로 제공되는 DOMPurify 라이선스는 [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)에 재현되어 있습니다.
