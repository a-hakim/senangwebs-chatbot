# SenangWebs Chatbot (SWC)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Esta traducción se ha realizado con ayuda de traducción automática. El [README en inglés](README.md) es la fuente de referencia. Los ejemplos de código y los identificadores de la API se conservan sin cambios.

Un chatbot JavaScript integrable con conversaciones de palabras clave, IA compatible con OpenRouter y enrutamiento híbrido. Incluye un paquete UMD JavaScript y una hoja de estilo separada, con diseños modernos y clásicos.

![SenangWebs Chatbot Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-chatbot/master/swc_preview.png)

<a id="installation"></a>
## Instalación

```bash
npm install senangwebs-chatbot
```

Con un paquete de navegador:

```javascript
import * as SWC from "senangwebs-chatbot";
import "senangwebs-chatbot/dist/swc.css";
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = SWC;
```

Con CommonJS:

```javascript
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = require("senangwebs-chatbot");
```

La entrada del paquete es UMD, destinada a CommonJS o un paquete de navegador; No es un módulo ES del navegador nativo. Se admite requerirlo sin un DOM. Para uso de CDN, fije una versión publicada:

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.css">
<script src="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.js"></script>
```

Estos ejemplos de CDN se dirigen a la próxima versión 1.4.0. Hasta que se publique, utilice los recursos locales `dist`. Tanto las distribuciones legibles como las minimizadas exponen `SWC`, `initializeChatbot`, `OpenRouterAPI` y `ContextManager` en el navegador. La clase principal de chatbot es `SWC.SenangWebsChatbot`.

<a id="keyword-conversations"></a>
## Conversaciones de palabras clave

```html
<div data-swc data-swc-bot-name="Support" data-swc-theme-color="#0D9488" data-swc-chat-display="modern"></div>
```

Los widgets se inicializan automáticamente cuando el DOM está listo. Las llamadas repetidas a `initializeChatbot()` no duplican un widget existente. Para obtener una base de conocimientos personalizada, agregue `data-swc-manual-init` antes de cargar el paquete:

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

Cada nodo requiere una cadena única `id`, una matriz `keyword` de cadenas no vacías y una cadena `reply`. El `options` opcional requiere los campos de cadena `label` y `reply_id`; cada opción de base de conocimientos debe hacer referencia a un nodo existente. Se admite una base de conocimientos vacía. La concordancia parcial de palabras clave no distingue entre mayúsculas y minúsculas. El modo híbrido utiliza IA cuando no hay coincidencias o la confianza de coincidencia es inferior a `hybridThreshold`.

Las respuestas de conocimiento admiten HTML desinfectado. DOMPurify está incluido y utiliza su perfil HTML con elementos de estilo deshabilitados. Los mensajes de usuario, la salida de IA, las respuestas alternativas y los errores se representan como texto literal. Estas mismas reglas se aplican al restaurar la historia; Los mensajes de bots heredados sin una fuente utilizan HTML desinfectado.

<a id="external-knowledge-base"></a>
## Base de conocimientos externa

Utilice un archivo JSON que contenga `{ "knowledgeBase": [...] }` con la misma estructura de nodos. Marque el contenedor para inicialización manual para que el inicio automático no instale la base de conocimientos predeterminada antes de que finalice la recuperación:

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

Hay un ejemplo ejecutable en `examples/advanced-features/03-external-knowledge-base.html`. `data-swc-load` carga el historial de conversaciones, no una base de conocimientos.

<a id="ai-and-hybrid-conversations"></a>
## IA y conversaciones híbridas

Mantenga las claves del proveedor en su servidor. Apunte el widget a un punto final de proxy exacto:

```html
<div data-swc
     data-swc-api-mode="ai-only"
     data-swc-api-endpoint="/api/chat"
     data-swc-api-model="openai/gpt-3.5-turbo"
     data-swc-api-streaming="true"
     data-swc-system-prompt="You are a concise support assistant."></div>
```

Establezca el modo en `hybrid` para utilizar primero las respuestas de palabras clave. Configure `data-swc-api-streaming="false"` para finalizaciones JSON ordinarias. Las solicitudes de transmisión se pueden detener cuando se configura un retraso de respuesta, incluso antes de que llegue el primer token.

`data-swc-api-base-url` / `baseURL` especifican una raíz API: el cliente agrega `/chat/completions`. `data-swc-api-endpoint` / `endpointURL` especifican el punto final completo y tienen prioridad sobre la raíz. Las URL relativas se resuelven con la URL base de la página. Migre las URL de proxy que anteriormente se mostraban en el atributo base-url al atributo de punto final.

El proxy recibe un cuerpo POST compatible con OpenAI con `model`, `messages`, `max_tokens`, `temperature` y `stream`. Devuelve un objeto JSON de finalización de chat cuando `stream` es falso, o SSE cuando es verdadero. Las solicitudes de proxy sin una clave configurada envían solo el encabezado de la aplicación `Content-Type`. Los encabezados de atribución se envían únicamente a `openrouter.ai`; una llave suministrada agrega `Authorization`. Las cookies del navegador siguen la política predeterminada del mismo origen de Fetch.

Los ejemplos de `examples/proxy-servers/` ilustran el contrato de transporte. La aplicación host debe configurar la autenticación del servidor, la prevención de abusos, CORS y los controles de costos; esos ejemplos no son una certificación de seguridad de producción.

El acceso directo a OpenRouter con `apiKey`/`data-swc-api-key` permanece disponible para experimentos locales. Cualquier clave configurada en un navegador es visible para los visitantes.

<a id="configuration"></a>
## Configuración

| Atributo | Valor predeterminado / significado |
|---|---|
| `data-swc` | Marca un contenedor de widgets |
| `data-swc-manual-init` | Omitir la inicialización de automatic/default; pasar una base de conocimientos explícitamente |
| `data-swc-bot-name` | `Bot` |
| `data-swc-theme-color` | `#007bff`; elige un color con suficiente contraste |
| `data-swc-chat-display` | `classic`; también acepta `modern` |
| `data-swc-reply-duration` | `0`; retraso no negativo en milisegundos |
| `data-swc-load` | Historial JSON o una URL de historial relative/absolute |
| `data-swc-api-mode` | `keyword-only`; `hybrid` cuando se proporciona una clave o URL de API; también acepta `ai-only` |
| `data-swc-api-key` | Opcional para apoderados; requerido para OpenRouter |
| `data-swc-api-base-url` | raíz API; predeterminado `https://openrouter.ai/api/v1` |
| `data-swc-api-endpoint` | URL exacta de proxy/completion; anula la raíz |
| `data-swc-api-model` | `openai/gpt-3.5-turbo`; utilice un modelo compatible con su proveedor |
| `data-swc-api-streaming` | `true` |
| `data-swc-api-max-tokens` | `500`; entero de 1 a 32768 |
| `data-swc-api-temperature` | `0.7`; número de 0 a 2 |
| `data-swc-system-prompt` | `You are a helpful assistant.` |
| `data-swc-hybrid-threshold` | `0.3`; número de 0 a 1 |
| `data-swc-context-max-messages` | `10`; entero de 0 a 10000 |
| `data-swc-context-max-tokens` | `2000`; entero no negativo, tokens de conversación estimados |
| `data-swc-api-timeout` | `30000`; milisegundos para toda la solicitud, incluidos los reintentos y el consumo de cuerpo; `0` deshabilita |
| `data-swc-api-retry-attempts` | `2`; entero de 0 a 10 |
| `data-swc-api-retry-delay` | `1000`; retroceso de base no negativo en milisegundos |
| `data-swc-debug` | `false`; permite el registro de diagnóstico |

Las configuraciones numéricas no válidas se rechazan en lugar de producir silenciosamente un widget roto. Se conservan los valores cero válidos. Los errores de inicialización emiten `swc:error` y no impiden que otros contenedores se inicialicen. La pregunta del usuario activo siempre se envía, incluso cuando la memoria está deshabilitada o la pregunta excede el presupuesto de memoria. La pregunta activa y la indicación del sistema están separadas del presupuesto estimado de memoria de conversación; Las estimaciones de tokens no garantizan el límite de contexto de un proveedor.

<a id="javascript-api"></a>
## API de JavaScript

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

El constructor crea el motor de conversación. `initializeChatbot(knowledgeBase)` monta la interfaz de usuario en contenedores marcados; acceda a cada motor montado a través de `element.chatbotInstance`.

| Método | Comportamiento |
|---|---|
| `init()` | Seleccione el nodo welcome/first y devuelva su reply/options |
| `handleInput(input, callbacks)` | Devolver una Promesa para obtener una respuesta; la entrada AI superpuesta devuelve `busy: true` sin grabarla |
| `handleOptionSelection(replyId)` | Devuelve una palabra clave reply/options |
| `cancelAIResponse()` | Detener generación; devolver si una solicitud de AI estaba activa |
| `getAPIStatus()` | Configuration/status sin exponer la clave API |
| `exportHistory()` | Exportar una cadena JSON |
| `getHistory()` | Devuelve un objeto de historial separado |
| `getCurrentState()` | Metadatos de recuento de mensajes y nodo actual |
| `loadHistory(data)` | Historial de importación atómica; devolver `{ success, messageCount, messages }` o `{ success: false, error, messages: [] }` |
| `clearHistory()` | Cancelar trabajo pendiente, borrar contexto AI, restaurar bienvenida |
| `destroy()` | Desmontaje idempotente; cancelar el trabajo y eliminar la interfaz de usuario propia mientras se conserva el contenido del host |

Después de `destroy()`, inicialice el contenedor nuevamente. Para contenedores con `data-swc-manual-init`, vuelva a pasar la base de conocimientos. Se rechazan nuevas entradas o mutaciones históricas en un motor destruido.

La cancelación retiene cualquier texto AI parcial como un mensaje de bot, devuelve `cancelled: true` e invoca `onComplete` con esa bandera en lugar de `onError`. Clear/load/destroy invalida las devoluciones de llamada pendientes y descarta sus resultados. Las fallas transitorias de la red, HTTP 429 y HTTP 5xx pueden volver a intentarlo antes de que se entregue el contenido; cancelación, tiempo de espera, eventos de transmisión malformed/provider, excepciones de devolución de llamada del consumidor y respuestas parciales no se reintentan. Las devoluciones de llamada de finalización y error son mutuamente excluyentes.

También se exportan `OpenRouterAPI` y `ContextManager`. El cliente admite `sendMessage(messages, onChunk, onComplete, onError)`, `cancel()` y `getModelInfo()`. El contexto admite `addMessage(role, content)`, `getContext(includeSystem)`, `clear()`, `getStats()`, `getLastMessages(count)`, `setSystemPrompt(prompt)`, `summarize()`, `export()`, `import(data)` y `injectKnowledge(text)`. Los clientes independientes aceptan los campos de transporte anteriores sin el `mode` o los campos de contexto. Los puntos finales relativos requieren un documento de navegador; Los clientes del lado del servidor necesitan URL absolutas.

<a id="history-and-events"></a>
## Historia y eventos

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

Se aceptan los formatos de historial 1.x y 2.x. Los tipos deben ser `user` o `bot`; El contenido debe ser una cadena. El `source` opcional es `keyword`, `api`, `fallback` o `error`. Las importaciones no válidas dejan la conversación actual sin cambios. Las restauraciones fallidas del historial declarativo son bienvenidas. La carga del historial externo desactiva la entrada hasta que se estabilice; clear/load/destroy puede invalidar esa carga.

Los widgets montados envían estos eventos en su contenedor:

| Evento | Campos de detalle (más `timestamp`) |
|---|---|
| `swc:history-exported` | `messageCount`, `historyJSON` |
| `swc:history-loaded` | `messageCount` |
| `swc:history-cleared` | Sin campos adicionales |
| `swc:error` | `code: "configuration"`, `message` |

```javascript
const element = document.querySelector("[data-swc]");
element.addEventListener("swc:history-exported", event => {
  const history = JSON.parse(event.detail.historyJSON);
});
```

El historial puede contener información personal. Los controles de almacenamiento, retención y exportación pertenecen a la aplicación host; la biblioteca no conserva el historial automáticamente.

<a id="styling-and-accessibility"></a>
## Estilo y accesibilidad

Anule `.swc-bot-message`, `.swc-user-message`, `.swc-input-container` y `.swc-options-container` en la hoja de estilo de su aplicación. La transcripción es un registro etiquetado y enfocable; una región de estado cortés separada anuncia las respuestas completadas y el estado de carga sin anunciar cada token transmitido. Las entradas tienen etiquetas accesibles, los botones no envían formularios adjuntos y el foco permanece visible. La configuración de movimiento reducido desactiva las animaciones y el desplazamiento suave. Los colores de tema personalizados requieren verificación de contraste por parte del host.

<a id="development-and-release"></a>
## Desarrollo y lanzamiento

```bash
npm ci
npm run build
npm run check:package
npx playwright install chromium firefox webkit
npm run test:browser
```

La compilación emite exactamente `dist/swc.css`, `dist/swc.min.css`, `dist/swc.js` y `dist/swc.min.js`. Ejecute el conjunto de unidades con `npm test` **solo después del permiso explícito**, siguiendo AGENTS.md. CI ejecuta comprobaciones de compilación, empaquetado, asesoramiento y navegador; Las comprobaciones unitarias requieren la casilla de verificación de aprobación del flujo de trabajo manual. Consulte [SECURITY.md](SECURITY.md) para informar sobre vulnerabilidades.

Sirve ejemplos con `node scripts/serve-examples.cjs`, luego abre `http://127.0.0.1:8777/examples/index.html`. `npm run dev` reconstruye activos en modo de vigilancia.

La línea base del navegador documentada sigue siendo Chrome 90+, Firefox 88+, Safari 14+, Edge 90+ y Opera 76+. Las comprobaciones automáticas del navegador utilizan Chromium, Firefox y WebKit actuales; estos controles no certifican todas las versiones mínimas históricas.

<a id="license"></a>
## Licencia

MIT. Las licencias DOMPurify incluidas se reproducen en [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
