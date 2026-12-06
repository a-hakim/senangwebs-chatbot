# SenangWebs Chatbot (SWC)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> أُنجزت هذه الترجمة بمساعدة الترجمة الآلية. يُرجى الرجوع إلى [ملف README باللغة الإنجليزية](README.md) بوصفه المرجع الأساسي. تبقى أمثلة الشيفرة ومعرّفات API كما هي.

برنامج دردشة جافا سكريبت قابل للتضمين مع محادثات الكلمات الرئيسية، وذكاء اصطناعي متوافق مع OpenRouter، وتوجيه مختلط. إنه يشحن حزمة UMD JavaScript وورقة أنماط منفصلة، ​​​​مع تخطيطات حديثة وكلاسيكية.

![SenangWebs Chatbot Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-chatbot/master/swc_preview.png)

<a id="installation"></a>
## التثبيت

```bash
npm install senangwebs-chatbot
```

مع مُحزم المتصفح:

```javascript
import * as SWC from "senangwebs-chatbot";
import "senangwebs-chatbot/dist/swc.css";
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = SWC;
```

مع CommonJS:

```javascript
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = require("senangwebs-chatbot");
```

إدخال الحزمة هو UMD، وهو مخصص لـ CommonJS أو أداة تجميع المتصفح؛ إنها ليست وحدة ES للمتصفح الأصلي. يتم دعم طلب ذلك بدون DOM. لاستخدام CDN، قم بتثبيت الإصدار الذي تم إصداره:

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.css">
<script src="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.js"></script>
```

تستهدف أمثلة CDN هذه الإصدار 1.4.0 التالي. حتى يتم نشره، استخدم أصول `dist` المحلية. تعرض كل من التوزيعات المقروءة والمصغرة `SWC` و`initializeChatbot` و`OpenRouterAPI` و`ContextManager` في المتصفح. فئة chatbot الرئيسية هي `SWC.SenangWebsChatbot`.

<a id="keyword-conversations"></a>
## محادثات الكلمات الأساسية

```html
<div data-swc data-swc-bot-name="Support" data-swc-theme-color="#0D9488" data-swc-chat-display="modern"></div>
```

تتم تهيئة عناصر واجهة المستخدم تلقائيًا عندما يكون DOM جاهزًا. لا تؤدي المكالمات المتكررة إلى `initializeChatbot()` إلى تكرار عنصر واجهة مستخدم موجود. للحصول على قاعدة معرفية مخصصة، أضف `data-swc-manual-init` قبل تحميل الحزمة:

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

تتطلب كل عقدة سلسلة `id` فريدة ومصفوفة `keyword` من السلاسل غير الفارغة وسلسلة `reply`. تتطلب `options` الاختيارية حقول السلسلة `label` و`reply_id`؛ يجب أن يشير كل خيار لقاعدة المعرفة إلى عقدة موجودة. يتم دعم قاعدة المعرفة الفارغة. تعتبر المطابقة الجزئية للكلمات الرئيسية غير حساسة لحالة الأحرف. يستخدم الوضع المختلط الذكاء الاصطناعي عندما لا يكون هناك تطابق أو عندما تكون ثقة المطابقة أقل من `hybridThreshold`.

تدعم ردود المعرفة HTML المعقم. يتم تجميع DOMPurify باستخدام ملف تعريف HTML الخاص به مع تعطيل عناصر النمط. يتم عرض رسائل المستخدم ومخرجات الذكاء الاصطناعي والردود الاحتياطية والأخطاء كنص حرفي. تنطبق هذه القواعد نفسها عند استعادة التاريخ؛ تستخدم رسائل الروبوت القديمة بدون مصدر HTML المعقم.

<a id="external-knowledge-base"></a>
## قاعدة المعرفة الخارجية

استخدم ملف JSON يحتوي على `{ "knowledgeBase": [...] }` بنفس بنية العقدة. قم بوضع علامة على الحاوية للتهيئة اليدوية حتى لا يقوم التهيئة التلقائية بتثبيت قاعدة المعرفة الافتراضية قبل انتهاء عملية الجلب:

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

يوجد مثال قابل للتشغيل في `examples/advanced-features/03-external-knowledge-base.html`. يقوم `data-swc-load` بتحميل محفوظات المحادثات، وليس قاعدة المعرفة.

<a id="ai-and-hybrid-conversations"></a>
## الذكاء الاصطناعي والمحادثات الهجينة

احتفظ بمفاتيح الموفر على الخادم الخاص بك. قم بتوجيه الأداة إلى نقطة نهاية الوكيل المحددة:

```html
<div data-swc
     data-swc-api-mode="ai-only"
     data-swc-api-endpoint="/api/chat"
     data-swc-api-model="openai/gpt-3.5-turbo"
     data-swc-api-streaming="true"
     data-swc-system-prompt="You are a concise support assistant."></div>
```

اضبط الوضع على `hybrid` لاستخدام ردود الكلمات الأساسية أولاً. قم بتعيين `data-swc-api-streaming="false"` لاستكمالات JSON العادية. تظل طلبات البث قابلة للإيقاف عند تكوين تأخير الرد، بما في ذلك قبل وصول الرمز المميز الأول.

يحدد `data-swc-api-base-url` / `baseURL` جذر API: يقوم العميل بإلحاق `/chat/completions`. يحدد `data-swc-api-endpoint` / `endpointURL` نقطة النهاية الكاملة ويكون له الأسبقية على الجذر. يتم تحليل عناوين URL النسبية مقابل عنوان URL الأساسي للصفحة. قم بترحيل عناوين URL للوكيل التي تم عرضها سابقًا في سمة عنوان URL الأساسي إلى سمة نقطة النهاية.

يتلقى الوكيل نص POST متوافق مع OpenAI مع `model`، و`messages`، و`max_tokens`، و`temperature`، و`stream`. قم بإرجاع كائن JSON لإكمال الدردشة عندما يكون `stream` خطأ، أو SSE عندما يكون صحيحًا. ترسل طلبات الوكيل بدون مفتاح مكون رأس التطبيق `Content-Type` فقط. يتم إرسال رؤوس الإسناد فقط إلى `openrouter.ai`؛ يضيف المفتاح المرفق `Authorization`. تتبع ملفات تعريف الارتباط في المتصفح سياسة الجلب الافتراضية ذات الأصل نفسه.

توضح الأمثلة الموجودة في `examples/proxy-servers/` عقد النقل. يجب تكوين مصادقة الخادم ومنع إساءة الاستخدام وCORS وضوابط التكلفة بواسطة التطبيق المضيف؛ هذه الأمثلة ليست شهادة أمان الإنتاج.

يظل الوصول المباشر إلى OpenRouter باستخدام `apiKey` / `data-swc-api-key` متاحًا للتجارب المحلية. يكون أي مفتاح تم تكوينه في المتصفح مرئيًا للزوار.

<a id="configuration"></a>
## التكوين

| السمة | الافتراضي / المعنى |
|---|---|
| `data-swc` | يضع علامة على حاوية عنصر واجهة المستخدم |
| `data-swc-manual-init` | تخطي تهيئة automatic/default؛ تمرير قاعدة المعرفة بشكل صريح |
| `data-swc-bot-name` | `Bot` |
| `data-swc-theme-color` | `#007bff`؛ اختر لونًا ذو تباين كافٍ |
| `data-swc-chat-display` | `classic`؛ يقبل أيضًا `modern` |
| `data-swc-reply-duration` | `0`؛ تأخير غير سلبي بالمللي ثانية |
| `data-swc-load` | سجل JSON أو عنوان URL لسجل relative/absolute |
| `data-swc-api-mode` | `keyword-only`؛ `hybrid` عند توفير عنوان URL أو مفتاح API؛ يقبل أيضًا `ai-only` |
| `data-swc-api-key` | اختياري للوكلاء؛ مطلوب لـ OpenRouter |
جذر | `data-swc-api-base-url` | API؛ الافتراضي `https://openrouter.ai/api/v1` |
| `data-swc-api-endpoint` | عنوان URL الدقيق لـ proxy/completion؛ يتجاوز الجذر |
| `data-swc-api-model` | `openai/gpt-3.5-turbo`؛ استخدم نموذجًا مدعومًا من قبل مزود الخدمة الخاص بك |
| `data-swc-api-streaming` | `true` |
| `data-swc-api-max-tokens` | `500`؛ عدد صحيح من 1 إلى 32768 |
| `data-swc-api-temperature` | `0.7`؛ الرقم من 0 إلى 2 |
| `data-swc-system-prompt` | `You are a helpful assistant.` |
| `data-swc-hybrid-threshold` | `0.3`؛ الرقم من 0 إلى 1 |
| `data-swc-context-max-messages` | `10`؛ عدد صحيح من 0 إلى 10000 |
| `data-swc-context-max-tokens` | `2000`؛ عدد صحيح غير سالب، رموز المحادثة المقدرة |
| `data-swc-api-timeout` | `30000`؛ ميلي ثانية للطلب بأكمله، بما في ذلك عمليات إعادة المحاولة واستهلاك الجسم؛ يقوم `0` بتعطيل |
| `data-swc-api-retry-attempts` | `2`؛ عدد صحيح من 0 إلى 10 |
| `data-swc-api-retry-delay` | `1000`؛ التراجع الأساسي غير السلبي بالمللي ثانية |
| `data-swc-debug` | `false`؛ تمكن التسجيل التشخيصي |

يتم رفض الإعدادات الرقمية غير الصالحة بدلاً من إنتاج عنصر واجهة مستخدم معطل بصمت. يتم الاحتفاظ بإعدادات الصفر الصالحة. تؤدي حالات فشل التهيئة إلى ظهور `swc:error` ولا تمنع الحاويات الأخرى من التهيئة. يتم دائمًا إرسال سؤال المستخدم النشط، حتى عند تعطيل الذاكرة أو تجاوز السؤال لميزانية الذاكرة. السؤال الفوري والنشط للنظام منفصلان عن الميزانية المقدرة لذاكرة المحادثة؛ لا تضمن تقديرات الرمز المميز حد السياق الخاص بالموفر.

<a id="javascript-api"></a>
## واجهة برمجة تطبيقات جافا سكريبت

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

يقوم المنشئ بإنشاء محرك المحادثة. يقوم `initializeChatbot(knowledgeBase)` بتركيب واجهة المستخدم في حاويات محددة؛ الوصول إلى كل محرك مثبت من خلال `element.chatbotInstance`.

طريقة | سلوك | |
|---|---|
| `init()` | حدد عقدة welcome/first وأعد reply/options |
| `handleInput(input, callbacks)` | قم بإرجاع وعد للرد؛ يُرجع إدخال الذكاء الاصطناعي المتداخل `busy: true` دون تسجيله |
| `handleOptionSelection(replyId)` | إرجاع كلمة أساسية reply/options |
| `cancelAIResponse()` | إيقاف التوليد؛ إرجاع ما إذا كان طلب AI نشطًا |
| `getAPIStatus()` | Configuration/status بدون تعريض مفتاح API |
| `exportHistory()` | تصدير سلسلة JSON |
| `getHistory()` | إرجاع كائن تاريخ منفصل |
| `getCurrentState()` | العقدة الحالية وبيانات تعريف عدد الرسائل |
| `loadHistory(data)` | تاريخ الاستيراد ذريًا؛ إرجاع `{ success, messageCount, messages }` أو `{ success: false, error, messages: [] }` |
| `clearHistory()` | إلغاء العمل المعلق، مسح سياق الذكاء الاصطناعي، استعادة الترحيب |
| `destroy()` | تفكيك غير فعال؛ إلغاء العمل وإزالة واجهة المستخدم المملوكة مع الحفاظ على محتوى المضيف |

بعد `destroy()`، قم بتهيئة الحاوية مرة أخرى. بالنسبة للحاويات التي تحتوي على `data-swc-manual-init`، قم بتمرير قاعدة المعرفة مرة أخرى. يتم رفض المدخلات الجديدة أو طفرات التاريخ على المحرك المدمر.

يحتفظ الإلغاء بأي نص AI جزئي كرسالة روبوت واحدة، ويعيد `cancelled: true`، ويستدعي `onComplete` بهذه العلامة بدلاً من `onError`. يقوم Clear/load/destroy بإبطال عمليات الاسترجاعات المعلقة وتجاهل نتائجها. قد تتم إعادة المحاولة في حالات فشل الشبكة العابرة، وHTTP 429، وHTTP 5xx قبل تسليم المحتوى؛ لا تتم إعادة المحاولة، والمهلة، وأحداث البث malformed/provider، واستثناءات رد اتصال المستهلك، والاستجابات الجزئية. عمليات الاسترجاعات الخاصة بالإكمال والخطأ متنافية.

يتم أيضًا تصدير `OpenRouterAPI` و`ContextManager`. يدعم العميل `sendMessage(messages, onChunk, onComplete, onError)`، `cancel()`، و`getModelInfo()`. يدعم السياق `addMessage(role, content)`، و`getContext(includeSystem)`، و`clear()`، و`getStats()`، و`getLastMessages(count)`، و`setSystemPrompt(prompt)`، و`summarize()`، و`export()`، و`import(data)`، و`injectKnowledge(text)`. يقبل العملاء المستقلون حقول النقل أعلاه بدون `mode` أو حقول السياق. تتطلب نقاط النهاية النسبية مستند متصفح؛ يحتاج العملاء من جانب الخادم إلى عناوين URL مطلقة.

<a id="history-and-events"></a>
## التاريخ والأحداث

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

يتم قبول تنسيقي السجل 1.x و2.x. يجب أن تكون الأنواع `user` أو `bot`؛ يجب أن يكون المحتوى سلسلة. `source` الاختياري هو `keyword`، `api`، `fallback`، أو `error`. عمليات الاستيراد غير الصالحة تترك المحادثة الحالية دون تغيير. يتم الترحيب بفشل تحميل السجل التعريفي. يؤدي تحميل السجل الخارجي إلى تعطيل الإدخال حتى يستقر؛ يمكن لـ clear/load/destroy إبطال هذا التحميل.

ترسل عناصر واجهة المستخدم المثبتة هذه الأحداث على حاويتها:

الحدث | | حقول التفاصيل (بالإضافة إلى `timestamp`) |
|---|---|
| `swc:history-exported` | `messageCount`, `historyJSON` |
| `swc:history-loaded` | `messageCount` |
| `swc:history-cleared` | لا توجد حقول إضافية |
| `swc:error` | `code: "configuration"`, `message` |

```javascript
const element = document.querySelector("[data-swc]");
element.addEventListener("swc:history-exported", event => {
  const history = JSON.parse(event.detail.historyJSON);
});
```

قد يحتوي السجل على معلومات شخصية. تنتمي ضوابط التخزين والاحتفاظ والتصدير إلى التطبيق المضيف؛ المكتبة لا تستمر في التاريخ تلقائيا.

<a id="styling-and-accessibility"></a>
## التصميم وإمكانية الوصول

قم بتجاوز `.swc-bot-message`، و`.swc-user-message`، و`.swc-input-container`، و`.swc-options-container` في ورقة أنماط التطبيق الخاص بك. النص عبارة عن سجل مُسمى وقابل للتركيز؛ تعلن منطقة الحالة المهذبة المنفصلة عن الردود المكتملة وحالة التحميل دون الإعلان عن كل رمز مميز متدفق. تحتوي المدخلات على تسميات يمكن الوصول إليها، ولا ترسل الأزرار نماذج متضمنة، ويظل التركيز مرئيًا. تعمل إعدادات الحركة المنخفضة على تعطيل الرسوم المتحركة والتمرير السلس. تتطلب ألوان السمات المخصصة التحقق من التباين من جانب المضيف.

<a id="development-and-release"></a>
## التطوير والإصدار

```bash
npm ci
npm run build
npm run check:package
npx playwright install chromium firefox webkit
npm run test:browser
```

يقوم الإصدار بإصدار `dist/swc.css` و`dist/swc.min.css` و`dist/swc.js` و`dist/swc.min.js` بالضبط. قم بتشغيل مجموعة الوحدات باستخدام `npm test` ** فقط بعد الحصول على إذن صريح **، باتباع AGENTS.md. تقوم CI بإجراء فحوصات البناء والتعبئة والاستشارة والمتصفح؛ تتطلب عمليات فحص الوحدات تحديد خانة اختيار الموافقة على سير العمل اليدوي. راجع [SECURITY.md](SECURITY.md) للإبلاغ عن الثغرات الأمنية.

قم بتقديم الأمثلة باستخدام `node scripts/serve-examples.cjs`، ثم افتح `http://127.0.0.1:8777/examples/index.html`. يقوم `npm run dev` بإعادة بناء الأصول في وضع المراقبة.

يظل خط الأساس الموثق للمتصفح هو Chrome 90+، وFirefox 88+، وSafari 14+، وEdge 90+، وOpera 76+. تستخدم عمليات فحص المتصفح التلقائية Chromium وFirefox وWebKit الحاليين؛ لا تصدق هذه الاختبارات على كل إصدار أدنى تاريخي.

<a id="license"></a>
## الترخيص

معهد ماساتشوستس للتكنولوجيا. تم إعادة إنتاج ترخيص DOMPurify المجمع في [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
