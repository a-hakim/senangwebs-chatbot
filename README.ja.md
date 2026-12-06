# SenangWebs Chatbot (SWC)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> この翻訳は機械翻訳を利用しています。[英語版 README](README.md) を正式な参照元としてください。コード例と API 識別子は原文のままです。

キーワード会話、OpenRouter 互換 AI、およびハイブリッド ルーティングを備えた埋め込み可能な JavaScript チャットボット。これには、モダンなレイアウトとクラシックなレイアウトを備えた UMD JavaScript バンドルと別個のスタイルシートが同梱されています。

![SenangWebs Chatbot Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-chatbot/master/swc_preview.png)

<a id="installation"></a>
## インスタレーション

```bash
npm install senangwebs-chatbot
```

ブラウザバンドラーを使用すると、次のようになります。

```javascript
import * as SWC from "senangwebs-chatbot";
import "senangwebs-chatbot/dist/swc.css";
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = SWC;
```

CommonJSの場合:

```javascript
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = require("senangwebs-chatbot");
```

パッケージエントリはUMDであり、CommonJSまたはブラウザバンドラーを対象としています。これはネイティブのブラウザ ES モジュールではありません。 DOM を使用せずに要求することはサポートされています。 CDN を使用するには、リリースされたバージョンを固定します。

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.css">
<script src="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.js"></script>
```

これらのＣＤＮの例は、次の１．４．０リリースをターゲットとしている。公開されるまでは、ローカルの `dist` アセットを使用してください。読み取り可能なディストリビューションと縮小されたディストリビューションは両方とも、ブラウザーで `SWC`、`initializeChatbot`、`OpenRouterAPI`、および `ContextManager` を公開します。メインのチャットボット クラスは `SWC.SenangWebsChatbot` です。

<a id="keyword-conversations"></a>
## キーワード会話

```html
<div data-swc data-swc-bot-name="Support" data-swc-theme-color="#0D9488" data-swc-chat-display="modern"></div>
```

ウィジェットは、ＤＯＭの準備ができると自動的に初期化される。 `initializeChatbot()` を繰り返し呼び出しても、既存のウィジェットは複製されません。カスタム ナレッジ ベースの場合は、バンドルをロードする前に `data-swc-manual-init` を追加します。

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

各ノードには、一意の文字列 `id`、空ではない文字列の `keyword` 配列、および文字列 `reply` が必要です。オプションの `options` には文字列 `label` および `reply_id` フィールドが必要です。すべてのナレッジベース オプションは既存のノードを参照する必要があります。空のナレッジ ベースがサポートされています。キーワードの部分一致では大文字と小文字が区別されません。ハイブリッド モードでは、一致がない場合、または一致の信頼度が `hybridThreshold` を下回る場合に AI が使用されます。

ナレッジ応答は、サニタイズされたＨＴＭＬをサポートする。 DOMPurify は、スタイル要素が無効になった HTML プロファイルを使用してバンドルされています。ユーザー メッセージ、AI 出力、フォールバック応答、エラーはリテラル テキストとしてレンダリングされます。履歴を復元する場合にも、これらと同じルールが適用されます。ソースのない従来のボット メッセージでは、サニタイズされた HTML が使用されます。

<a id="external-knowledge-base"></a>
## 外部知識ベース

同じノード構造を持つ `{ "knowledgeBase": [...] }` を含む JSON ファイルを使用します。フェッチが完了する前に自動初期化によってデフォルトのナレッジ ベースがインストールされないように、コンテナに手動初期化のマークを付けます。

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

`examples/advanced-features/03-external-knowledge-base.html` に実行可能なサンプルがあります。 `data-swc-load` は、ナレッジ ベースではなく、会話履歴を読み込みます。

<a id="ai-and-hybrid-conversations"></a>
## AIおよびハイブリッド会話

プロバイダキーをサーバー上に保管してください。ウィジェットを正確なプロキシ エンドポイントに向けます。

```html
<div data-swc
     data-swc-api-mode="ai-only"
     data-swc-api-endpoint="/api/chat"
     data-swc-api-model="openai/gpt-3.5-turbo"
     data-swc-api-streaming="true"
     data-swc-system-prompt="You are a concise support assistant."></div>
```

最初にキーワード応答を使用するには、モードを `hybrid` に設定します。通常の JSON 補完には `data-swc-api-streaming="false"` を設定します。最初のトークンが到着する前を含め、応答遅延が設定されている場合でも、ストリーミング リクエストは停止可能なままです。

`data-swc-api-base-url` / `baseURL` は API ルートを指定します。クライアントは `/chat/completions` を追加します。 `data-swc-api-endpoint` / `endpointURL` は完全なエンドポイントを指定し、ルートより優先されます。相対 URL は、ページのベース URL に対して解決されます。以前、base-url 属性に表示されていたプロキシ URL を endpoint 属性に移行します。

プロキシは、`model`、`messages`、`max_tokens`、`temperature`、および `stream` を含む OpenAI 互換の POST ボディを受信します。 `stream` が false の場合はチャット完了 JSON オブジェクトを返し、true の場合は SSE を返します。キーが構成されていないプロキシ リクエストは、`Content-Type` アプリケーション ヘッダーのみを送信します。アトリビューションヘッダーは `openrouter.ai` にのみ送信されます。指定されたキーにより `Authorization` が追加されます。ブラウザの Cookie は、フェッチのデフォルトの同一オリジン ポリシーに従います。

`examples/proxy-servers/` の例は、トランスポート コントラクトを示しています。サーバー認証、悪用防止、CORS、およびコスト制御は、ホスト アプリケーションによって構成する必要があります。これらの例は、実稼働環境のセキュリティ認定ではありません。

`apiKey` / `data-swc-api-key` による OpenRouter への直接アクセスは、ローカル実験に引き続き利用できます。ブラウザで設定されたキーはすべて、訪問者に表示されます。

<a id="configuration"></a>
## 構成

| 属性 | デフォルト / | の意味
|---|---|
| `data-swc` | ウィジェットコンテナをマークします |
| `data-swc-manual-init` | automatic/default 初期化をスキップします。知識ベースを明示的に渡す |
| `data-swc-bot-name` | `Bot` |
| `data-swc-theme-color` | `#007bff`;十分なコントラストのある色を選択してください |
| `data-swc-chat-display` | `classic`; `modern` | も受け入れます
| `data-swc-reply-duration` | `0`;非負の遅延 (ミリ秒単位) |
| `data-swc-load` | 履歴 JSON または relative/absolute 履歴 URL |
| `data-swc-api-mode` | `keyword-only`; `hybrid` API URL またはキーが指定された場合。 `ai-only` | も受け入れます
| `data-swc-api-key` | プロキシの場合はオプション。 OpenRouter | に必要
| `data-swc-api-base-url` | API ルート。デフォルト `https://openrouter.ai/api/v1` |
| `data-swc-api-endpoint` | proxy/completion の正確な URL。ルート | をオーバーライドします
| `data-swc-api-model` | `openai/gpt-3.5-turbo`;プロバイダーがサポートするモデル | を使用してください
| `data-swc-api-streaming` | `true` |
| `data-swc-api-max-tokens` | `500`; 1 ～ 32768 の整数 |
| `data-swc-api-temperature` | `0.7`; 0から2までの数字 |
| `data-swc-system-prompt` | `You are a helpful assistant.` |
| `data-swc-hybrid-threshold` | `0.3`; 0から1までの数字 |
| `data-swc-context-max-messages` | `10`; 0 ～ 10000 の整数 |
| `data-swc-context-max-tokens` | `2000`;非負の整数、推定会話トークン |
| `data-swc-api-timeout` | `30000`;再試行と本文の消費を含むリクエスト全体のミリ秒。 `0` は | を無効にします
| `data-swc-api-retry-attempts` | `2`; 0 ～ 10 の整数 |
| `data-swc-api-retry-delay` | `1000`;非負のベース バックオフ (ミリ秒単位) |
| `data-swc-debug` | `false`;診断ログを有効にします |

無効な数値設定は、壊れたウィジェットを黙って生成する代わりに拒否される。有効なゼロ設定は保持されます。初期化エラーでは `swc:error` が発行されますが、他のコンテナーの初期化は妨げられません。アクティブなユーザーの質問は、メモリが無効になっている場合や質問がメモリ バジェットを超えている場合でも、常に送信されます。システム プロンプトとアクティブな質問は、推定される会話メモリの予算とは別のものです。トークンの推定値は、プロバイダーのコンテキスト制限を保証するものではありません。

<a id="javascript-api"></a>
## ＪａｖａＳｃｒｉｐｔ ＡＰＩ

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

コンストラクタは、会話エンジンを作成する。 `initializeChatbot(knowledgeBase)` は、マークされたコンテナーに UI をマウントします。 `element.chatbotInstance` を通じて、搭載されている各エンジンにアクセスします。

| メソッド | 動作 |
|---|---|
| `init()` | welcome/first ノードを選択し、その reply/options を返す |
| `handleInput(input, callbacks)` | 応答の Promise を返します。重複する AI 入力は記録せずに `busy: true` を返します |
| `handleOptionSelection(replyId)` | キーワードを返す reply/options |
| `cancelAIResponse()` | 生成を停止します。 AI リクエストがアクティブだったかどうかを返す |
| `getAPIStatus()` | API キーを公開せずに設定と状態を取得します |
| `exportHistory()` | JSON文字列をエクスポートします |
| `getHistory()` | 切り離された履歴オブジェクトを返す |
| `getCurrentState()` | 現在のノードおよびメッセージ数メタデータ |
| `loadHistory(data)` | 履歴をアトミックにインポートします。 `{ success, messageCount, messages }` または `{ success: false, error, messages: [] }` | を返します
| `clearHistory()` | 保留中の作業をキャンセル、AI コンテキストをクリア、復元へようこそ |
| `destroy()` | 冪等分解。作業をキャンセルし、ホスト コンテンツを保持しながら所有する UI を削除します |

`destroy()` の後、コンテナを再度初期化します。 `data-swc-manual-init` のコンテナーの場合は、ナレッジ ベースを再度渡します。破壊されたエンジン上の新しい入力または履歴の突然変異は拒否されます。

キャンセルは、部分的な AI テキストを 1 つのボット メッセージとして保持し、`cancelled: true` を返し、`onError` ではなくそのフラグを使用して `onComplete` を呼び出します。 Clear/load/destroy は保留中のコールバックを無効にし、その結果を破棄します。一時的なネットワーク障害、HTTP 429、および HTTP 5xx では、コンテンツが配信される前に再試行される場合があります。キャンセル、タイムアウト、malformed/provider ストリーム イベント、コンシューマー コールバック例外、および部分応答は再試行されません。完了コールバックとエラー コールバックは相互に排他的です。

`OpenRouterAPI` および `ContextManager` もエクスポートされます。クライアントは、`sendMessage(messages, onChunk, onComplete, onError)`、`cancel()`、および `getModelInfo()` をサポートします。コンテキストは、`addMessage(role, content)`、`getContext(includeSystem)`、`clear()`、`getStats()`、`getLastMessages(count)`、`setSystemPrompt(prompt)`、`summarize()`、`export()`、`import(data)`、および `injectKnowledge(text)` をサポートします。スタンドアロン クライアントは、`mode` またはコンテキスト フィールドなしで上記のトランスポート フィールドを受け入れます。相対エンドポイントにはブラウザドキュメントが必要です。サーバー側クライアントには絶対 URL が必要です。

<a id="history-and-events"></a>
## 歴史と出来事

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

１．ｘと２．ｘの両方の履歴フォーマットが受け入れられる。タイプは `user` または `bot` である必要があります。コンテンツは文字列である必要があります。オプションの `source` は、`keyword`、`api`、`fallback`、または `error` です。無効なインポートでは、現在の会話が変更されないままになります。失敗した宣言型履歴の読み込みの復元は歓迎します。外部履歴の読み込みは、安定するまで入力を無効にします。 clear/load/destroy はそのロードを無効にすることができます。

マウントされたウィジェットは、コンテナ上で次のイベントをディスパッチします。

| イベント | 詳細フィールド (および `timestamp`) |
|---|---|
| `swc:history-exported` | `messageCount`, `historyJSON` |
| `swc:history-loaded` | `messageCount` |
| `swc:history-cleared` | 追加フィールドなし |
| `swc:error` | `code: "configuration"`, `message` |

```javascript
const element = document.querySelector("[data-swc]");
element.addEventListener("swc:history-exported", event => {
  const history = JSON.parse(event.detail.historyJSON);
});
```

履歴には個人情報が含まれる場合があります。ストレージ、保持、およびエクスポートの制御はホスト アプリケーションに属します。ライブラリは履歴を自動的に保持しません。

<a id="styling-and-accessibility"></a>
## スタイリングとアクセシビリティ

アプリケーションのスタイルシートで `.swc-bot-message`、`.swc-user-message`、`.swc-input-container`、および `.swc-options-container` をオーバーライドします。トランスクリプトはラベル付きのフォーカス可能なログです。個別のポライト ステータス リージョンは、ストリーミングされたすべてのトークンを通知することなく、完了した応答と読み込み状態を通知します。入力にはアクセス可能なラベルがあり、ボタンはそれを囲むフォームを送信せず、フォーカスは表示されたままになります。モーションを減らす設定では、アニメーションとスムーズなスクロールが無効になります。カスタム テーマの色には、ホスト側のコントラスト検証が必要です。

<a id="development-and-release"></a>
## 開発とリリース

```bash
npm ci
npm run build
npm run check:package
npx playwright install chromium firefox webkit
npm run test:browser
```

ビルドは、正確に `dist/swc.css`、`dist/swc.min.css`、`dist/swc.js`、および `dist/swc.min.js` を出力します。 AGENTS.md に従って、明示的な許可 ** の後にのみ、`npm test` ** を使用してユニット スイートを実行します。 CI は、ビルド、パッケージ化、アドバイザリー、およびブラウザーのチェックを実行します。ユニットチェックには手動ワークフローの承認チェックボックスが必要です。脆弱性の報告については、[SECURITY.md](SECURITY.md) を参照してください。

`node scripts/serve-examples.cjs` で例を提供してから、`http://127.0.0.1:8777/examples/index.html` を開きます。 `npm run dev` は監視モードでアセットを再構築します。

文書化されたブラウザのベースラインは、Chrome 90+、Firefox 88+、Safari 14+、Edge 90+、および Opera 76+ のままです。自動化されたブラウザ チェックでは、現在の Chromium、Firefox、WebKit が使用されます。これらのチェックでは、過去のすべての最小バージョンが認定されるわけではありません。

<a id="license"></a>
## ライセンス

ＭＩＴ．バンドルされた DOMPurify ライセンスは、[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) に再現されています。
