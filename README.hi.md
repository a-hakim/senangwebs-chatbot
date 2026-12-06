# SenangWebs Chatbot (SWC)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> यह अनुवाद मशीन की सहायता से किया गया है। [अंग्रेज़ी README](README.md) को मुख्य संदर्भ मानें। कोड के उदाहरण और API पहचानकर्ता मूल रूप में रखे गए हैं।

कीवर्ड वार्तालाप, ओपनराउटर-संगत एआई और हाइब्रिड रूटिंग के साथ एक एम्बेडेबल जावास्क्रिप्ट चैटबॉट। यह आधुनिक और क्लासिक लेआउट के साथ एक यूएमडी जावास्क्रिप्ट बंडल और एक अलग स्टाइलशीट प्रदान करता है।

![SenangWebs Chatbot Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-chatbot/master/swc_preview.png)

<a id="installation"></a>
## स्थापना

```bash
npm install senangwebs-chatbot
```

ब्राउज़र बंडलर के साथ:

```javascript
import * as SWC from "senangwebs-chatbot";
import "senangwebs-chatbot/dist/swc.css";
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = SWC;
```

कॉमनजेएस के साथ:

```javascript
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = require("senangwebs-chatbot");
```

पैकेज प्रविष्टि यूएमडी है, जो कॉमनजेएस या ब्राउज़र बंडलर के लिए है; यह मूल ब्राउज़र ES मॉड्यूल नहीं है। बिना DOM के इसकी आवश्यकता समर्थित है। सीडीएन उपयोग के लिए, जारी संस्करण को पिन करें:

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.css">
<script src="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.js"></script>
```

ये सीडीएन उदाहरण अगले 1.4.0 रिलीज को लक्षित करते हैं। इसके प्रकाशित होने तक, स्थानीय `dist` संपत्तियों का उपयोग करें। पठनीय और लघुकृत दोनों वितरण ब्राउज़र में `SWC`, `initializeChatbot`, `OpenRouterAPI` और `ContextManager` को प्रदर्शित करते हैं। मुख्य चैटबॉट वर्ग `SWC.SenangWebsChatbot` है।

<a id="keyword-conversations"></a>
## कीवर्ड वार्तालाप

```html
<div data-swc data-swc-bot-name="Support" data-swc-theme-color="#0D9488" data-swc-chat-display="modern"></div>
```

DOM तैयार होने पर विजेट स्वचालित रूप से प्रारंभ हो जाते हैं। `initializeChatbot()` पर बार-बार कॉल करने से मौजूदा विजेट की नकल नहीं बनती है। कस्टम ज्ञानकोष के लिए, बंडल लोड करने से पहले `data-swc-manual-init` जोड़ें:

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

प्रत्येक नोड को एक अद्वितीय स्ट्रिंग `id`, गैर-रिक्त स्ट्रिंग्स की एक `keyword` सरणी और एक स्ट्रिंग `reply` की आवश्यकता होती है। वैकल्पिक `options` के लिए स्ट्रिंग `label` और `reply_id` फ़ील्ड की आवश्यकता होती है; प्रत्येक ज्ञान-आधार विकल्प को मौजूदा नोड का संदर्भ देना चाहिए। एक खाली ज्ञानकोष समर्थित है. आंशिक कीवर्ड मिलान केस-असंवेदनशील है। हाइब्रिड मोड AI का उपयोग करता है जब कोई मैच नहीं होता है या मैच का आत्मविश्वास `hybridThreshold` से कम होता है।

ज्ञान उत्तर स्वच्छ HTML का समर्थन करते हैं। DOMPurify को बंडल किया गया है, इसके HTML प्रोफ़ाइल का उपयोग शैली तत्वों को अक्षम करके किया गया है। उपयोगकर्ता संदेश, एआई आउटपुट, फ़ॉलबैक उत्तर और त्रुटियाँ शाब्दिक पाठ के रूप में प्रस्तुत होती हैं। इतिहास को पुनर्स्थापित करते समय भी यही नियम लागू होते हैं; स्रोत के बिना लीगेसी बॉट संदेश स्वच्छ HTML का उपयोग करते हैं।

<a id="external-knowledge-base"></a>
## बाहरी ज्ञान का आधार

समान नोड संरचना वाली `{ "knowledgeBase": [...] }` वाली JSON फ़ाइल का उपयोग करें। मैन्युअल आरंभीकरण के लिए कंटेनर को चिह्नित करें ताकि ऑटो-इनिट फ़ेच समाप्त होने से पहले डिफ़ॉल्ट ज्ञान आधार स्थापित न करे:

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

`examples/advanced-features/03-external-knowledge-base.html` में एक चलाने योग्य उदाहरण है। `data-swc-load` वार्तालाप इतिहास को लोड करता है, ज्ञानकोष को नहीं।

<a id="ai-and-hybrid-conversations"></a>
## एआई और हाइब्रिड वार्तालाप

प्रदाता कुंजियाँ अपने सर्वर पर रखें। विजेट को सटीक प्रॉक्सी समापन बिंदु पर इंगित करें:

```html
<div data-swc
     data-swc-api-mode="ai-only"
     data-swc-api-endpoint="/api/chat"
     data-swc-api-model="openai/gpt-3.5-turbo"
     data-swc-api-streaming="true"
     data-swc-system-prompt="You are a concise support assistant."></div>
```

पहले कीवर्ड उत्तरों का उपयोग करने के लिए मोड को `hybrid` पर सेट करें। सामान्य JSON पूर्णताओं के लिए `data-swc-api-streaming="false"` सेट करें। जब उत्तर विलंब कॉन्फ़िगर किया जाता है, तो स्ट्रीमिंग अनुरोध रोके जा सकते हैं, जिसमें पहला टोकन आने से पहले भी शामिल है।

`data-swc-api-base-url` / `baseURL` एक एपीआई रूट निर्दिष्ट करता है: क्लाइंट `/chat/completions` जोड़ता है। `data-swc-api-endpoint` / `endpointURL` पूर्ण समापन बिंदु निर्दिष्ट करें और रूट पर प्राथमिकता लें। सापेक्ष यूआरएल पृष्ठ के आधार यूआरएल के विरुद्ध हल होते हैं। पूर्व में बेस-यूआरएल विशेषता में दिखाए गए प्रॉक्सी यूआरएल को एंडपॉइंट विशेषता में माइग्रेट करें।

प्रॉक्सी को `model`, `messages`, `max_tokens`, `temperature`, और `stream` के साथ एक OpenAI-संगत POST बॉडी प्राप्त होती है। जब `stream` गलत हो तो चैट पूरा करने वाला JSON ऑब्जेक्ट लौटाएं, या सही होने पर SSE लौटाएं। कॉन्फ़िगर कुंजी के बिना प्रॉक्सी अनुरोध केवल `Content-Type` एप्लिकेशन हेडर भेजते हैं। एट्रिब्यूशन हेडर केवल `openrouter.ai` को भेजे जाते हैं; आपूर्ति की गई कुंजी `Authorization` जोड़ती है। ब्राउज़र कुकीज़ फ़ेच की डिफ़ॉल्ट समान-मूल नीति का पालन करती हैं।

`examples/proxy-servers/` के उदाहरण परिवहन अनुबंध को दर्शाते हैं। सर्वर प्रमाणीकरण, दुरुपयोग की रोकथाम, सीओआरएस, और लागत नियंत्रण को होस्ट एप्लिकेशन द्वारा कॉन्फ़िगर किया जाना चाहिए; वे उदाहरण उत्पादन सुरक्षा प्रमाणन नहीं हैं।

`apiKey` / `data-swc-api-key` के साथ डायरेक्ट ओपनराउटर एक्सेस स्थानीय प्रयोगों के लिए उपलब्ध रहता है। ब्राउज़र में कॉन्फ़िगर की गई कोई भी कुंजी आगंतुकों को दिखाई देती है।

<a id="configuration"></a>
## विन्यास

| विशेषता | डिफ़ॉल्ट / अर्थ |
|---|---|
| `data-swc` | एक विजेट कंटेनर को चिह्नित करता है |
| `data-swc-manual-init` | automatic/default आरंभीकरण छोड़ें; ज्ञानकोष को स्पष्ट रूप से | पास करें
| `data-swc-bot-name` | `Bot` |
| `data-swc-theme-color` | `#007bff`; पर्याप्त कंट्रास्ट वाला रंग चुनें |
| `data-swc-chat-display` | `classic`; `modern` | भी स्वीकार करता है
| `data-swc-reply-duration` | `0`; मिलीसेकंड | में गैर-नकारात्मक विलंब
| `data-swc-load` | इतिहास JSON या एक relative/absolute इतिहास URL |
| `data-swc-api-mode` | `keyword-only`; `hybrid` जब कोई API URL या कुंजी प्रदान की जाती है; `ai-only` | भी स्वीकार करता है
| `data-swc-api-key` | प्रॉक्सी के लिए वैकल्पिक; OpenRouter | के लिए आवश्यक है
| `data-swc-api-base-url` | एपीआई रूट; डिफ़ॉल्ट `https://openrouter.ai/api/v1` |
| `data-swc-api-endpoint` | सटीक proxy/completion URL; रूट | को ओवरराइड करता है
| `data-swc-api-model` | `openai/gpt-3.5-turbo`; अपने प्रदाता | द्वारा समर्थित मॉडल का उपयोग करें
| `data-swc-api-streaming` | `true` |
| `data-swc-api-max-tokens` | `500`; 1 से 32768 | तक पूर्णांक
| `data-swc-api-temperature` | `0.7`; 0 से 2 तक की संख्या |
| `data-swc-system-prompt` | `You are a helpful assistant.` |
| `data-swc-hybrid-threshold` | `0.3`; 0 से 1 तक की संख्या |
| `data-swc-context-max-messages` | `10`; 0 से 10000 | तक पूर्णांक
| `data-swc-context-max-tokens` | `2000`; गैर-नकारात्मक पूर्णांक, अनुमानित वार्तालाप टोकन |
| `data-swc-api-timeout` | `30000`; पूरे अनुरोध के लिए मिलीसेकंड, जिसमें पुनः प्रयास और मुख्य खपत शामिल है; `0` | को अक्षम कर देता है
| `data-swc-api-retry-attempts` | `2`; 0 से 10 | तक पूर्णांक
| `data-swc-api-retry-delay` | `1000`; मिलीसेकंड | में गैर-नकारात्मक आधार बैकऑफ़
| `data-swc-debug` | `false`; डायग्नोस्टिक लॉगिंग | सक्षम करता है

टूटे हुए विजेट को चुपचाप तैयार करने के बजाय अमान्य संख्यात्मक सेटिंग्स को अस्वीकार कर दिया जाता है। मान्य शून्य सेटिंग्स संरक्षित हैं. आरंभीकरण विफलताएँ `swc:error` उत्सर्जित करती हैं और अन्य कंटेनरों को आरंभ होने से नहीं रोकती हैं। सक्रिय उपयोगकर्ता प्रश्न हमेशा भेजा जाता है, भले ही मेमोरी अक्षम हो या प्रश्न मेमोरी बजट से अधिक हो। सिस्टम प्रॉम्प्ट और सक्रिय प्रश्न अनुमानित वार्तालाप-मेमोरी बजट से अलग हैं; टोकन अनुमान किसी प्रदाता की संदर्भ सीमा की गारंटी नहीं देते हैं।

<a id="javascript-api"></a>
## जावास्क्रिप्ट एपीआई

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

कंस्ट्रक्टर वार्तालाप इंजन बनाता है। `initializeChatbot(knowledgeBase)` यूआई को चिह्नित कंटेनरों में माउंट करता है; `element.chatbotInstance` के माध्यम से प्रत्येक माउंटेड इंजन तक पहुंचें।

| विधि | व्यवहार |
|---|---|
| `init()` | welcome/first नोड का चयन करें और उसके reply/options | को वापस करें
| `handleInput(input, callbacks)` | उत्तर के लिए एक वादा लौटाएं; ओवरलैपिंग AI इनपुट बिना रिकॉर्ड किए `busy: true` लौटाता है |
| `handleOptionSelection(replyId)` | एक कीवर्ड लौटाएं reply/options |
| `cancelAIResponse()` | स्टॉप जनरेशन; लौटें कि क्या AI अनुरोध सक्रिय था |
एपीआई कुंजी को उजागर किए बिना | `getAPIStatus()` | Configuration/status |
| `exportHistory()` | एक JSON स्ट्रिंग निर्यात करें |
| `getHistory()` | एक अलग इतिहास ऑब्जेक्ट लौटाएं |
| `getCurrentState()` | वर्तमान नोड और संदेश-गणना मेटाडेटा |
| `loadHistory(data)` | परमाणु रूप से आयात इतिहास; `{ success, messageCount, messages }` या `{ success: false, error, messages: [] }` | लौटाएँ
| `clearHistory()` | लंबित कार्य रद्द करें, AI संदर्भ साफ़ करें, पुनर्स्थापित करें, स्वागत है |
| `destroy()` | इडेम्पोटेंट टियरडाउन; होस्ट सामग्री | को संरक्षित करते हुए काम रद्द करें और स्वामित्व वाले यूआई को हटा दें

`destroy()` के बाद, कंटेनर को फिर से आरंभ करें। `data-swc-manual-init` वाले कंटेनरों के लिए, ज्ञानकोष को फिर से पास करें। नष्ट हुए इंजन पर नया इनपुट या इतिहास उत्परिवर्तन अस्वीकार कर दिया जाता है।

रद्दीकरण किसी भी आंशिक AI टेक्स्ट को एक बॉट संदेश के रूप में बरकरार रखता है, `cancelled: true` लौटाता है, और `onError` के बजाय उस ध्वज के साथ `onComplete` को आमंत्रित करता है। Clear/load/destroy लंबित कॉलबैक को अमान्य करता है और उनके परिणामों को खारिज कर देता है। क्षणिक नेटवर्क विफलता, HTTP 429, और HTTP 5xx सामग्री वितरित होने से पहले पुनः प्रयास कर सकते हैं; रद्दीकरण, टाइमआउट, malformed/provider स्ट्रीम इवेंट, उपभोक्ता कॉलबैक अपवाद और आंशिक प्रतिक्रियाएँ पुनः प्रयास नहीं करती हैं। पूर्णता और त्रुटि कॉलबैक परस्पर अनन्य हैं।

`OpenRouterAPI` और `ContextManager` भी निर्यात किए जाते हैं। क्लाइंट `sendMessage(messages, onChunk, onComplete, onError)`, `cancel()` और `getModelInfo()` को सपोर्ट करता है। कॉन्टेक्स्ट `addMessage(role, content)`, `getContext(includeSystem)`, `clear()`, `getStats()`, `getLastMessages(count)`, `setSystemPrompt(prompt)`, `summarize()`, `export()`, `import(data)` और `injectKnowledge(text)` को सपोर्ट करता है। स्टैंडअलोन क्लाइंट उपरोक्त परिवहन फ़ील्ड को `mode` या संदर्भ फ़ील्ड के बिना स्वीकार करते हैं। सापेक्ष समापन बिंदुओं के लिए ब्राउज़र दस्तावेज़ की आवश्यकता होती है; सर्वर-साइड क्लाइंट को पूर्ण URL की आवश्यकता होती है।

<a id="history-and-events"></a>
## इतिहास और घटनाएँ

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

1.x और 2.x दोनों इतिहास प्रारूप स्वीकार किए जाते हैं। प्रकार `user` या `bot` होना चाहिए; सामग्री एक स्ट्रिंग होनी चाहिए. वैकल्पिक `source` `keyword`, `api`, `fallback`, या `error` है। अमान्य आयात वर्तमान वार्तालाप को अपरिवर्तित छोड़ देता है। असफल घोषणात्मक इतिहास लोडिंग पुनर्स्थापना का स्वागत है। बाहरी इतिहास लोडिंग तब तक इनपुट को अक्षम कर देती है जब तक वह व्यवस्थित न हो जाए; clear/load/destroy उस लोड को अमान्य कर सकता है।

माउंटेड विजेट इन घटनाओं को उनके कंटेनर पर भेजते हैं:

| इवेंट | विवरण फ़ील्ड (प्लस `timestamp`) |
|---|---|
| `swc:history-exported` | `messageCount`, `historyJSON` |
| `swc:history-loaded` | `messageCount` |
| `swc:history-cleared` | कोई अतिरिक्त फ़ील्ड नहीं |
| `swc:error` | `code: "configuration"`, `message` |

```javascript
const element = document.querySelector("[data-swc]");
element.addEventListener("swc:history-exported", event => {
  const history = JSON.parse(event.detail.historyJSON);
});
```

इतिहास में व्यक्तिगत जानकारी हो सकती है। भंडारण, प्रतिधारण और निर्यात नियंत्रण होस्ट एप्लिकेशन से संबंधित हैं; लाइब्रेरी इतिहास को स्वचालित रूप से जारी नहीं रखती है।

<a id="styling-and-accessibility"></a>
## स्टाइलिंग और पहुंच

अपने एप्लिकेशन स्टाइलशीट में `.swc-bot-message`, `.swc-user-message`, `.swc-input-container` और `.swc-options-container` को ओवरराइड करें। प्रतिलेख एक लेबल किया गया, फोकस करने योग्य लॉग है; एक अलग विनम्र स्थिति क्षेत्र प्रत्येक स्ट्रीम किए गए टोकन की घोषणा किए बिना पूर्ण उत्तरों और लोडिंग स्थिति की घोषणा करता है। इनपुट में सुलभ लेबल होते हैं, बटन संलग्न प्रपत्र सबमिट नहीं करते हैं, और फोकस दृश्यमान रहता है। रिड्यूस्ड-मोशन सेटिंग्स एनिमेशन और स्मूथ स्क्रॉलिंग को अक्षम कर देती हैं। कस्टम थीम रंगों के लिए होस्ट-साइड कंट्रास्ट सत्यापन की आवश्यकता होती है।

<a id="development-and-release"></a>
## विकास और रिलीज़

```bash
npm ci
npm run build
npm run check:package
npx playwright install chromium firefox webkit
npm run test:browser
```

बिल्ड बिल्कुल `dist/swc.css`, `dist/swc.min.css`, `dist/swc.js`, और `dist/swc.min.js` उत्सर्जित करता है। AGENTS.md का पालन करते हुए, स्पष्ट अनुमति ** के बाद ही `npm test` **Z के साथ यूनिट सूट चलाएं। सीआई बिल्ड, पैकेजिंग, एडवाइजरी और ब्राउज़र जांच चलाता है; यूनिट जाँच के लिए मैन्युअल वर्कफ़्लो के अनुमोदन चेकबॉक्स की आवश्यकता होती है। कमजोरियों की रिपोर्ट करने के लिए [SECURITY.md](SECURITY.md) देखें।

`node scripts/serve-examples.cjs` के साथ उदाहरण परोसें, फिर `http://127.0.0.1:8777/examples/index.html` खोलें। `npm run dev` वॉच मोड में संपत्तियों का पुनर्निर्माण करता है।

प्रलेखित ब्राउज़र बेसलाइन क्रोम 90+, फ़ायरफ़ॉक्स 88+, सफ़ारी 14+, एज 90+ और ओपेरा 76+ बनी हुई है। स्वचालित ब्राउज़र जाँच वर्तमान क्रोमियम, फ़ायरफ़ॉक्स और वेबकिट का उपयोग करती है; ये जाँचें प्रत्येक ऐतिहासिक न्यूनतम संस्करण को प्रमाणित नहीं करती हैं।

<a id="license"></a>
## लाइसेंस

एमआईटी। बंडल DOMPurify लाइसेंसिंग को [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) में पुन: प्रस्तुत किया गया है।
