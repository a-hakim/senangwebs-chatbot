# SenangWebs Chatbot (SWC)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Diese Übersetzung wurde maschinell unterstützt. Das [englische README](README.md) ist die maßgebliche Referenz. Codebeispiele und API-Bezeichner bleiben unverändert.

Ein einbettbarer JavaScript-Chatbot mit Schlüsselwortkonversationen, OpenRouter-kompatibler KI und Hybrid-Routing. Es enthält ein UMD-JavaScript-Bundle und ein separates Stylesheet mit modernen und klassischen Layouts.

![SenangWebs Chatbot Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-chatbot/master/swc_preview.png)

## Installation

```bash
npm install senangwebs-chatbot
```

Mit einem Browser-Bundler:

```javascript
import * as SWC from "senangwebs-chatbot";
import "senangwebs-chatbot/dist/swc.css";
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = SWC;
```

Mit CommonJS:

```javascript
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = require("senangwebs-chatbot");
```

Der Paketeintrag ist UMD, gedacht für CommonJS oder einen Browser-Bundler; Es handelt sich nicht um ein natives Browser-ES-Modul. Die Anforderung ohne DOM wird unterstützt. Für die CDN-Nutzung pinnen Sie eine veröffentlichte Version an:

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.css">
<script src="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.js"></script>
```

Diese CDN-Beispiele zielen auf die nächste Version 1.4.0 ab. Verwenden Sie bis zur Veröffentlichung die lokalen `dist`-Assets. Sowohl lesbare als auch minimierte Distributionen stellen `SWC`, `initializeChatbot`, `OpenRouterAPI` und `ContextManager` im Browser bereit. Die Haupt-Chatbot-Klasse ist `SWC.SenangWebsChatbot`.

<a id="keyword-conversations"></a>
## Stichwortgespräche

```html
<div data-swc data-swc-bot-name="Support" data-swc-theme-color="#0D9488" data-swc-chat-display="modern"></div>
```

Widgets werden automatisch initialisiert, wenn das DOM bereit ist. Wiederholte Aufrufe von `initializeChatbot()` duplizieren kein vorhandenes Widget. Für eine benutzerdefinierte Wissensdatenbank fügen Sie `data-swc-manual-init` hinzu, bevor Sie das Bundle laden:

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

Jeder Knoten erfordert eine eindeutige Zeichenfolge `id`, ein `keyword`-Array nicht leerer Zeichenfolgen und eine Zeichenfolge `reply`. Optional sind die Felder `options` mit den Zeichenfolgen `label` und `reply_id` erforderlich. Jede Wissensdatenbankoption muss auf einen vorhandenen Knoten verweisen. Eine leere Wissensdatenbank wird unterstützt. Beim teilweisen Keyword-Matching wird die Groß-/Kleinschreibung nicht beachtet. Der Hybridmodus verwendet KI, wenn keine Übereinstimmung vorliegt oder die Übereinstimmungskonfidenz unter `hybridThreshold` liegt.

Wissensantworten unterstützen bereinigtes HTML. DOMPurify ist gebündelt und verwendet sein HTML-Profil mit deaktivierten Stilelementen. Benutzernachrichten, KI-Ausgaben, Ersatzantworten und Fehler werden als wörtlicher Text gerendert. Beim Wiederherstellen des Verlaufs gelten dieselben Regeln. Ältere Bot-Nachrichten ohne Quelle verwenden bereinigtes HTML.

<a id="external-knowledge-base"></a>
## Externe Wissensdatenbank

Verwenden Sie eine JSON-Datei, die `{ "knowledgeBase": [...] }` mit derselben Knotenstruktur enthält. Markieren Sie den Container für die manuelle Initialisierung, damit die automatische Initialisierung die Standard-Wissensdatenbank nicht installiert, bevor der Abruf abgeschlossen ist:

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

Ein lauffähiges Beispiel gibt es in `examples/advanced-features/03-external-knowledge-base.html`. `data-swc-load` lädt den Gesprächsverlauf, keine Wissensdatenbank.

<a id="ai-and-hybrid-conversations"></a>
## KI und Hybridgespräche

Bewahren Sie Anbieterschlüssel auf Ihrem Server auf. Richten Sie das Widget auf einen genauen Proxy-Endpunkt:

```html
<div data-swc
     data-swc-api-mode="ai-only"
     data-swc-api-endpoint="/api/chat"
     data-swc-api-model="openai/gpt-3.5-turbo"
     data-swc-api-streaming="true"
     data-swc-system-prompt="You are a concise support assistant."></div>
```

Stellen Sie den Modus auf `hybrid` ein, um zuerst Schlüsselwortantworten zu verwenden. Legen Sie `data-swc-api-streaming="false"` für normale JSON-Vervollständigungen fest. Streaming-Anfragen bleiben stoppbar, wenn eine Antwortverzögerung konfiguriert ist, auch bevor das erste Token eintrifft.

`data-swc-api-base-url` / `baseURL` geben einen API-Root an: Der Client hängt `/chat/completions` an. `data-swc-api-endpoint` / `endpointURL` geben den vollständigen Endpunkt an und haben Vorrang vor dem Root. Relative URLs werden anhand der Basis-URL der Seite aufgelöst. Migrieren Sie Proxy-URLs, die zuvor im Attribut „base-url“ angezeigt wurden, in das Attribut „endpoint“.

Der Proxy erhält einen OpenAI-kompatiblen POST-Body mit `model`, `messages`, `max_tokens`, `temperature` und `stream`. Gibt ein JSON-Objekt zum Vervollständigen des Chats zurück, wenn `stream` „false“ ist, oder SSE, wenn es „true“ ist. Proxy-Anfragen ohne konfigurierten Schlüssel senden nur den `Content-Type`-Anwendungsheader. Attributionsheader werden nur an `openrouter.ai` gesendet; Ein mitgelieferter Schlüssel fügt `Authorization` hinzu. Browser-Cookies folgen der standardmäßigen Same-Origin-Richtlinie von fetch.

Die Beispiele in `examples/proxy-servers/` veranschaulichen den Transportvertrag. Serverauthentifizierung, Missbrauchsprävention, CORS und Kostenkontrollen müssen von der Hostanwendung konfiguriert werden; Bei diesen Beispielen handelt es sich nicht um eine Produktionssicherheitszertifizierung.

Der direkte OpenRouter-Zugriff mit `apiKey` / `data-swc-api-key` bleibt für lokale Experimente verfügbar. Jeder in einem Browser konfigurierte Schlüssel ist für Besucher sichtbar.

<a id="configuration"></a>
## Konfiguration

| Attribut | Standard/Bedeutung |
|---|---|
| `data-swc` | Markiert einen Widget-Container |
| `data-swc-manual-init` | automatic/default-Initialisierung überspringen; Übergeben Sie eine Wissensdatenbank explizit |
| `data-swc-bot-name` | `Bot` |
| `data-swc-theme-color` | `#007bff`; Wählen Sie eine Farbe mit ausreichendem Kontrast |
| `data-swc-chat-display` | `classic`; akzeptiert auch `modern` |
| `data-swc-reply-duration` | `0`; nichtnegative Verzögerung in Millisekunden |
| `data-swc-load` | Verlaufs-JSON oder eine relative/absolute Verlaufs-URL |
| `data-swc-api-mode` | `keyword-only`; `hybrid`, wenn eine API-URL oder ein API-Schlüssel angegeben wird; akzeptiert auch `ai-only` |
| `data-swc-api-key` | Optional für Proxys; erforderlich für OpenRouter |
| `data-swc-api-base-url` | API-Root; Standard `https://openrouter.ai/api/v1` |
| `data-swc-api-endpoint` | Genaue proxy/completion URL; überschreibt den Stamm |
| `data-swc-api-model` | `openai/gpt-3.5-turbo`; Verwenden Sie ein von Ihrem Anbieter unterstütztes Modell |
| `data-swc-api-streaming` | `true` |
| `data-swc-api-max-tokens` | `500`; Ganzzahl von 1 bis 32768 |
| `data-swc-api-temperature` | `0.7`; Zahl von 0 bis 2 |
| `data-swc-system-prompt` | `You are a helpful assistant.` |
| `data-swc-hybrid-threshold` | `0.3`; Zahl von 0 bis 1 |
| `data-swc-context-max-messages` | `10`; Ganzzahl von 0 bis 10000 |
| `data-swc-context-max-tokens` | `2000`; Nichtnegative Ganzzahl, geschätzte Konversationstoken |
| `data-swc-api-timeout` | `30000`; Millisekunden für die gesamte Anfrage, einschließlich Wiederholungsversuchen und Textverbrauch; `0` deaktiviert |
| `data-swc-api-retry-attempts` | `2`; Ganzzahl von 0 bis 10 |
| `data-swc-api-retry-delay` | `1000`; nicht negativer Basis-Backoff in Millisekunden |
| `data-swc-debug` | `false`; Aktiviert die Diagnoseprotokollierung |

Ungültige numerische Einstellungen werden zurückgewiesen, anstatt stillschweigend ein defektes Widget zu erzeugen. Gültige Nulleinstellungen bleiben erhalten. Initialisierungsfehler geben `swc:error` aus und verhindern nicht die Initialisierung anderer Container. Die aktive Benutzerfrage wird immer gesendet, auch wenn der Speicher deaktiviert ist oder die Frage das Speicherbudget überschreitet. Die Systemaufforderung und die aktive Frage sind vom geschätzten Konversationsspeicherbudget getrennt; Token-Schätzungen garantieren nicht das Kontextlimit eines Anbieters.

<a id="javascript-api"></a>
## JavaScript-API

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

Der Konstruktor erstellt die Konversationsmaschine. `initializeChatbot(knowledgeBase)` stellt die Benutzeroberfläche in markierte Container bereit; Zugriff auf jeden montierten Motor über `element.chatbotInstance`.

| Methode | Verhalten |
|---|---|
| `init()` | Wählen Sie den Knoten welcome/first aus und geben Sie seinen Knoten reply/options | zurück
| `handleInput(input, callbacks)` | Ein Versprechen für eine Antwort zurückgeben; Überlappende AI-Eingaben geben `busy: true` zurück, ohne sie aufzuzeichnen |
| `handleOptionSelection(replyId)` | Gibt ein Schlüsselwort zurück reply/options |
| `cancelAIResponse()` | Generierung stoppen; Gibt zurück, ob eine AI-Anfrage aktiv war |
| `getAPIStatus()` | Configuration/status ohne Offenlegung des API-Schlüssels |
| `exportHistory()` | Exportieren Sie eine JSON-Zeichenfolge |
| `getHistory()` | Gibt ein abgetrenntes Verlaufsobjekt zurück |
| `getCurrentState()` | Aktuelle Knoten- und Nachrichtenanzahl-Metadaten |
| `loadHistory(data)` | Verlauf atomar importieren; Geben Sie `{ success, messageCount, messages }` oder `{ success: false, error, messages: [] }` | zurück
| `clearHistory()` | Ausstehende Arbeit abbrechen, KI-Kontext löschen, Willkommen wiederherstellen |
| `destroy()` | Idempotenter Abbau; Brechen Sie die Arbeit ab und entfernen Sie die eigene Benutzeroberfläche unter Beibehaltung des Hostinhalts |

Initialisieren Sie den Container nach `destroy()` erneut. Für Container mit `data-swc-manual-init` übergeben Sie die Wissensdatenbank erneut. Neue Eingaben oder Verlaufsänderungen auf einer zerstörten Engine werden abgelehnt.

Bei der Stornierung wird jeder teilweise AI-Text als eine Bot-Nachricht beibehalten, `cancelled: true` zurückgegeben und `onComplete` mit diesem Flag anstelle von `onError` aufgerufen. Clear/load/destroy macht ausstehende Rückrufe ungültig und verwirft ihre Ergebnisse. Vorübergehende Netzwerkausfälle, HTTP 429 und HTTP 5xx können es erneut versuchen, bevor der Inhalt bereitgestellt wird. Abbruch, Zeitüberschreitung, malformed/provider-Stream-Ereignisse, Consumer-Callback-Ausnahmen und Teilantworten werden nicht wiederholt. Abschluss- und Fehlerrückrufe schließen sich gegenseitig aus.

`OpenRouterAPI` und `ContextManager` werden ebenfalls exportiert. Der Client unterstützt `sendMessage(messages, onChunk, onComplete, onError)`, `cancel()` und `getModelInfo()`. Der Kontext unterstützt `addMessage(role, content)`, `getContext(includeSystem)`, `clear()`, `getStats()`, `getLastMessages(count)`, `setSystemPrompt(prompt)`, `summarize()`, `export()`, `import(data)` und `injectKnowledge(text)`. Standalone-Clients akzeptieren die oben genannten Transportfelder ohne die `mode`- oder Kontextfelder. Relative Endpunkte erfordern ein Browserdokument; Serverseitige Clients benötigen absolute URLs.

<a id="history-and-events"></a>
## Geschichte und Ereignisse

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

Sowohl 1.x- als auch 2.x-Verlaufsformate werden akzeptiert. Typen müssen `user` oder `bot` sein; Der Inhalt muss eine Zeichenfolge sein. Optional ist `source` `keyword`, `api`, `fallback` oder `error`. Ungültige Importe lassen die aktuelle Konversation unverändert. Fehler beim Laden des deklarativen Verlaufs, Wiederherstellung willkommen. Das Laden des externen Verlaufs deaktiviert die Eingabe, bis sie sich beruhigt. clear/load/destroy kann diesen Ladevorgang ungültig machen.

Gemountete Widgets versenden diese Ereignisse in ihrem Container:

| Ereignis | Detailfelder (plus `timestamp`) |
|---|---|
| `swc:history-exported` | `messageCount`, `historyJSON` |
| `swc:history-loaded` | `messageCount` |
| `swc:history-cleared` | Keine zusätzlichen Felder |
| `swc:error` | `code: "configuration"`, `message` |

```javascript
const element = document.querySelector("[data-swc]");
element.addEventListener("swc:history-exported", event => {
  const history = JSON.parse(event.detail.historyJSON);
});
```

Der Verlauf kann persönliche Informationen enthalten. Speicher-, Aufbewahrungs- und Exportkontrollen gehören zur Hostanwendung; Die Bibliothek behält den Verlauf nicht automatisch bei.

<a id="styling-and-accessibility"></a>
## Styling und Zugänglichkeit

Überschreiben Sie `.swc-bot-message`, `.swc-user-message`, `.swc-input-container` und `.swc-options-container` in Ihrem Anwendungs-Stylesheet. Das Transkript ist ein beschriftetes, fokussierbares Protokoll; Ein separater Polite-Status-Bereich kündigt abgeschlossene Antworten und den Ladestatus an, ohne jedes gestreamte Token anzukündigen. Eingaben verfügen über zugängliche Beschriftungen, Schaltflächen übermitteln keine umschließenden Formulare und der Fokus bleibt sichtbar. Einstellungen für reduzierte Bewegung deaktivieren Animationen und flüssiges Scrollen. Benutzerdefinierte Designfarben erfordern eine hostseitige Kontrastüberprüfung.

<a id="development-and-release"></a>
## Entwicklung und Veröffentlichung

```bash
npm ci
npm run build
npm run check:package
npx playwright install chromium firefox webkit
npm run test:browser
```

Der Build gibt genau `dist/swc.css`, `dist/swc.min.css`, `dist/swc.js` und `dist/swc.min.js` aus. Führen Sie die Unit-Suite mit `npm test` ** nur nach ausdrücklicher Genehmigung aus**, folgen Sie AGENTS.md. CI führt Build-, Paket-, Beratungs- und Browserprüfungen durch; Einheitenprüfungen erfordern das Genehmigungs-Kontrollkästchen des manuellen Workflows. Informationen zum Melden von Schwachstellen finden Sie unter [SECURITY.md](SECURITY.md).

Beispiele mit `node scripts/serve-examples.cjs` bereitstellen, dann `http://127.0.0.1:8777/examples/index.html` öffnen. `npm run dev` erstellt Assets im Überwachungsmodus neu.

Die dokumentierte Browser-Basislinie bleibt Chrome 90+, Firefox 88+, Safari 14+, Edge 90+ und Opera 76+. Automatisierte Browserprüfungen nutzen aktuelles Chromium, Firefox und WebKit; Diese Prüfungen zertifizieren nicht jede historische Mindestversion.

<a id="license"></a>
## Lizenz

MIT. Die gebündelte DOMPurify-Lizenzierung ist in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) wiedergegeben.
