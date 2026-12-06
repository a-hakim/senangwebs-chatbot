# SenangWebs Chatbot (SWC)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Cette traduction a été réalisée avec une assistance automatique. Le [README en anglais](README.md) fait référence. Les exemples de code et les identifiants de l’API sont conservés tels quels.

Un chatbot JavaScript intégrable avec des conversations par mots clés, une IA compatible OpenRouter et un routage hybride. Il est livré avec un bundle JavaScript UMD et une feuille de style distincte, avec des mises en page modernes et classiques.

![SenangWebs Chatbot Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-chatbot/master/swc_preview.png)

## Installation

```bash
npm install senangwebs-chatbot
```

Avec un bundler de navigateur :

```javascript
import * as SWC from "senangwebs-chatbot";
import "senangwebs-chatbot/dist/swc.css";
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = SWC;
```

Avec CommonJS :

```javascript
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = require("senangwebs-chatbot");
```

L'entrée du package est UMD, destinée à CommonJS ou à un bundler de navigateur ; ce n'est pas un module ES de navigateur natif. L'exiger sans DOM est pris en charge. Pour une utilisation CDN, épinglez une version publiée :

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.css">
<script src="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.js"></script>
```

Ces exemples CDN ciblent la prochaine version 1.4.0. En attendant sa publication, utilisez les ressources locales `dist`. Les distributions lisibles et minifiées exposent `SWC`, `initializeChatbot`, `OpenRouterAPI` et `ContextManager` dans le navigateur. La classe principale du chatbot est `SWC.SenangWebsChatbot`.

<a id="keyword-conversations"></a>
## Conversations par mots clés

```html
<div data-swc data-swc-bot-name="Support" data-swc-theme-color="#0D9488" data-swc-chat-display="modern"></div>
```

Les widgets s'initialisent automatiquement lorsque le DOM est prêt. Les appels répétés à `initializeChatbot()` ne dupliquent pas un widget existant. Pour une base de connaissances personnalisée, ajoutez `data-swc-manual-init` avant de charger le bundle :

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

Chaque nœud nécessite une chaîne unique `id`, un tableau `keyword` de chaînes non vides et une chaîne `reply`. `options` facultatif nécessite les champs de chaîne `label` et `reply_id` ; chaque option de base de connaissances doit faire référence à un nœud existant. Une base de connaissances vide est prise en charge. La correspondance partielle des mots clés ne respecte pas la casse. Le mode hybride utilise l'IA lorsqu'il n'y a pas de correspondance ou que la confiance de la correspondance est inférieure à `hybridThreshold`.

Les réponses Knowledge prennent en charge le HTML épuré. DOMPurify est fourni, utilisant son profil HTML avec les éléments de style désactivés. Les messages utilisateur, les résultats de l'IA, les réponses de secours et les erreurs s'affichent sous forme de texte littéral. Ces mêmes règles s'appliquent lors de la restauration de l'historique ; Les anciens messages de robots sans source utilisent du HTML épuré.

<a id="external-knowledge-base"></a>
## Base de connaissances externe

Utilisez un fichier JSON contenant `{ "knowledgeBase": [...] }` avec la même structure de nœuds. Marquez le conteneur pour une initialisation manuelle afin que l'initialisation automatique n'installe pas la base de connaissances par défaut avant la fin de la récupération :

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

Il existe un exemple exécutable dans `examples/advanced-features/03-external-knowledge-base.html`. `data-swc-load` charge l'historique des conversations, pas une base de connaissances.

<a id="ai-and-hybrid-conversations"></a>
## IA et conversations hybrides

Conservez les clés du fournisseur sur votre serveur. Pointez le widget vers un point de terminaison proxy exact :

```html
<div data-swc
     data-swc-api-mode="ai-only"
     data-swc-api-endpoint="/api/chat"
     data-swc-api-model="openai/gpt-3.5-turbo"
     data-swc-api-streaming="true"
     data-swc-system-prompt="You are a concise support assistant."></div>
```

Réglez le mode sur `hybrid` pour utiliser en premier les réponses par mot-clé. Définissez `data-swc-api-streaming="false"` pour les complétions JSON ordinaires. Les requêtes de streaming restent stoppées lorsqu'un délai de réponse est configuré, y compris avant l'arrivée du premier jeton.

`data-swc-api-base-url` / `baseURL` précisent une racine API : le client ajoute `/chat/completions`. `data-swc-api-endpoint` / `endpointURL` spécifient le point de terminaison complet et sont prioritaires sur la racine. Les URL relatives sont résolues par rapport à l'URL de base de la page. Migrez les URL de proxy précédemment affichées dans l'attribut base-url vers l'attribut de point de terminaison.

Le proxy reçoit un corps POST compatible OpenAI avec `model`, `messages`, `max_tokens`, `temperature` et `stream`. Renvoie un objet JSON de fin de discussion lorsque `stream` est faux, ou SSE lorsqu'il est vrai. Les requêtes proxy sans clé configurée envoient uniquement l'en-tête d'application `Content-Type`. Les en-têtes d'attribution sont envoyés uniquement à `openrouter.ai` ; une clé fournie ajoute `Authorization`. Les cookies du navigateur suivent la politique de même origine par défaut de fetch.

Les exemples de `examples/proxy-servers/` illustrent le contrat de transport. L'authentification du serveur, la prévention des abus, CORS et les contrôles des coûts doivent être configurés par l'application hôte ; ces exemples ne constituent pas une certification de sécurité de production.

L'accès direct à OpenRouter avec `apiKey` / `data-swc-api-key` reste disponible pour les expérimentations locales. Toute clé configurée dans un navigateur est visible par les visiteurs.

## Configuration

| Attribut | Valeur par défaut/signification |
|---|---|
| `data-swc` | Marque un conteneur de widgets |
| `data-swc-manual-init` | Ignorer l'initialisation de automatic/default ; transmettre explicitement une base de connaissances |
| `data-swc-bot-name` | `Bot` |
| `data-swc-theme-color` | `#007bff` ; choisissez une couleur avec un contraste suffisant |
| `data-swc-chat-display` | `classic` ; accepte également `modern` |
| `data-swc-reply-duration` | `0` ; délai non négatif en millisecondes |
| `data-swc-load` | Historique JSON ou une URL d'historique relative/absolute |
| `data-swc-api-mode` | `keyword-only` ; `hybrid` lorsqu'une URL ou une clé API est fournie ; accepte également `ai-only` |
| `data-swc-api-key` | Facultatif pour les proxys ; requis pour OpenRouter |
Racine API | `data-swc-api-base-url` | ; par défaut `https://openrouter.ai/api/v1` |
| `data-swc-api-endpoint` | URL exacte de proxy/completion ; remplace la racine |
| `data-swc-api-model` | `openai/gpt-3.5-turbo` ; utilisez un modèle pris en charge par votre fournisseur |
| `data-swc-api-streaming` | `true` |
| `data-swc-api-max-tokens` | `500` ; entier de 1 à 32768 |
| `data-swc-api-temperature` | `0.7` ; nombre de 0 à 2 |
| `data-swc-system-prompt` | `You are a helpful assistant.` |
| `data-swc-hybrid-threshold` | `0.3` ; nombre de 0 à 1 |
| `data-swc-context-max-messages` | `10` ; entier de 0 à 10000 |
| `data-swc-context-max-tokens` | `2000` ; entier non négatif, jetons de conversation estimés |
| `data-swc-api-timeout` | `30000` ; millisecondes pour l'ensemble de la requête, y compris les tentatives et la consommation du corps ; `0` désactive |
| `data-swc-api-retry-attempts` | `2` ; entier de 0 à 10 |
| `data-swc-api-retry-delay` | `1000` ; intervalle de base non négatif en millisecondes |
| `data-swc-debug` | `false` ; permet l'enregistrement des diagnostics |

Les paramètres numériques invalides sont rejetés au lieu de produire silencieusement un widget cassé. Les réglages zéro valides sont conservés. Les échecs d'initialisation émettent `swc:error` et n'empêchent pas les autres conteneurs de s'initialiser. La question de l'utilisateur actif est toujours envoyée, même lorsque la mémoire est désactivée ou que la question dépasse le budget mémoire. L'invite du système et la question active sont distinctes du budget de mémoire de conversation estimé ; les estimations de jetons ne garantissent pas la limite de contexte d'un fournisseur.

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

Le constructeur crée le moteur de conversation. `initializeChatbot(knowledgeBase)` monte l'interface utilisateur dans des conteneurs marqués ; accédez à chaque moteur monté via `element.chatbotInstance`.

Méthode | Comportement | |
|---|---|
| `init()` | Sélectionnez le nœud welcome/first et renvoyez son reply/options |
| `handleInput(input, callbacks)` | Renvoyer une promesse pour une réponse ; L'entrée AI superposée renvoie `busy: true` sans l'enregistrer |
| `handleOptionSelection(replyId)` | Renvoyer un mot-clé reply/options |
| `cancelAIResponse()` | Arrêter la génération ; renvoyer si une requête AI était active |
| `getAPIStatus()` | Configuration/status sans exposer la clé API |
| `exportHistory()` | Exporter une chaîne JSON |
| `getHistory()` | Renvoyer un objet historique détaché |
| `getCurrentState()` | Métadonnées actuelles du nœud et du nombre de messages |
| `loadHistory(data)` | Historique d'importation atomique ; retourner `{ success, messageCount, messages }` ou `{ success: false, error, messages: [] }` |
| `clearHistory()` | Annuler le travail en attente, effacer le contexte AI, restaurer l'accueil |
| `destroy()` | Démontage idempotent ; annuler le travail et supprimer l'interface utilisateur détenue tout en préservant le contenu de l'hôte |

Après `destroy()`, initialisez à nouveau le conteneur. Pour les conteneurs avec `data-swc-manual-init`, passez à nouveau la base de connaissances. Les nouvelles mutations d'entrée ou d'historique sur un moteur détruit sont rejetées.

L'annulation conserve tout texte AI partiel sous la forme d'un message de robot, renvoie `cancelled: true` et invoque `onComplete` avec cet indicateur plutôt que `onError`. Clear/load/destroy invalide les rappels en attente et ignore leurs résultats. Les pannes réseau transitoires, HTTP 429 et HTTP 5xx peuvent réessayer avant que le contenu ne soit livré ; l'annulation, le délai d'attente, les événements de flux malformed/provider, les exceptions de rappel du consommateur et les réponses partielles ne réessayent pas. Les rappels d’achèvement et d’erreur s’excluent mutuellement.

`OpenRouterAPI` et `ContextManager` sont également exportés. Le client prend en charge `sendMessage(messages, onChunk, onComplete, onError)`, `cancel()` et `getModelInfo()`. Le contexte prend en charge `addMessage(role, content)`, `getContext(includeSystem)`, `clear()`, `getStats()`, `getLastMessages(count)`, `setSystemPrompt(prompt)`, `summarize()`, `export()`, `import(data)` et `injectKnowledge(text)`. Les clients autonomes acceptent les champs de transport ci-dessus sans le `mode` ou les champs de contexte. Les points de terminaison relatifs nécessitent un document de navigateur ; les clients côté serveur ont besoin d'URL absolues.

<a id="history-and-events"></a>
## Histoire et événements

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

Les formats d'historique 1.x et 2.x sont acceptés. Les types doivent être `user` ou `bot` ; le contenu doit être une chaîne. Le `source` en option est `keyword`, `api`, `fallback` ou `error`. Les importations non valides laissent la conversation en cours inchangée. L'échec du chargement de l'historique déclaratif restaure l'accueil. Le chargement de l'historique externe désactive l'entrée jusqu'à ce qu'elle se stabilise ; clear/load/destroy peut invalider cette charge.

Les widgets montés répartissent ces événements sur leur conteneur :

Événement | | Champs de détail (plus `timestamp`) |
|---|---|
| `swc:history-exported` | `messageCount`, `historyJSON` |
| `swc:history-loaded` | `messageCount` |
| `swc:history-cleared` | Aucun champ supplémentaire |
| `swc:error` | `code: "configuration"`, `message` |

```javascript
const element = document.querySelector("[data-swc]");
element.addEventListener("swc:history-exported", event => {
  const history = JSON.parse(event.detail.historyJSON);
});
```

L'historique peut contenir des informations personnelles. Les contrôles de stockage, de conservation et d’exportation appartiennent à l’application hôte ; la bibliothèque ne conserve pas automatiquement l'historique.

<a id="styling-and-accessibility"></a>
## Style et accessibilité

Remplacez `.swc-bot-message`, `.swc-user-message`, `.swc-input-container` et `.swc-options-container` dans votre feuille de style d'application. La transcription est un journal étiqueté et focalisable ; une région de statut poli distincte annonce les réponses terminées et l'état de chargement sans annoncer chaque jeton diffusé. Les entrées ont des étiquettes accessibles, les boutons ne soumettent pas de formulaires englobants et le focus reste visible. Les paramètres de mouvement réduit désactivent les animations et le défilement fluide. Les couleurs du thème personnalisé nécessitent une vérification du contraste côté hôte.

<a id="development-and-release"></a>
## Développement et publication

```bash
npm ci
npm run build
npm run check:package
npx playwright install chromium firefox webkit
npm run test:browser
```

La version émet exactement `dist/swc.css`, `dist/swc.min.css`, `dist/swc.js` et `dist/swc.min.js`. Exécutez la suite d'unités avec `npm test` ** uniquement après autorisation explicite **, en suivant AGENTS.md. CI exécute des vérifications de build, d'empaquetage, de conseil et de navigateur ; les contrôles d'unité nécessitent la case à cocher d'approbation du flux de travail manuel. Voir [SECURITY.md](SECURITY.md) pour signaler les vulnérabilités.

Servez des exemples avec `node scripts/serve-examples.cjs`, puis ouvrez `http://127.0.0.1:8777/examples/index.html`. `npm run dev` reconstruit les actifs en mode surveillance.

La référence de navigateur documentée reste Chrome 90+, Firefox 88+, Safari 14+, Edge 90+ et Opera 76+. Les vérifications automatisées du navigateur utilisent Chromium, Firefox et WebKit actuels ; ces contrôles ne certifient pas chaque version minimale historique.

<a id="license"></a>
## Licence

MIT. Les licences DOMPurify groupées sont reproduites dans [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
