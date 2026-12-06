# SenangWebs Chatbot (SWC)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Terjemahan ini dibantu mesin. Rujuk [README bahasa Inggeris](README.md) sebagai sumber rujukan utama. Contoh kod dan pengecam API dikekalkan seperti asal.

Bot sembang JavaScript boleh dibenam dengan perbualan kata kunci, AI serasi OpenRouter dan penghalaan hibrid. Ia menghantar berkas JavaScript UMD dan helaian gaya yang berasingan, dengan reka letak moden dan klasik.

![SenangWebs Chatbot Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-chatbot/master/swc_preview.png)

<a id="installation"></a>
## Pemasangan

```bash
npm install senangwebs-chatbot
```

Dengan pengikat penyemak imbas:

```javascript
import * as SWC from "senangwebs-chatbot";
import "senangwebs-chatbot/dist/swc.css";
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = SWC;
```

Dengan CommonJS:

```javascript
const { SenangWebsChatbot, initializeChatbot, defaultKnowledgeBase, OpenRouterAPI, ContextManager } = require("senangwebs-chatbot");
```

Kemasukan pakej ialah UMD, bertujuan untuk CommonJS atau pengikat penyemak imbas; ia bukan modul ES pelayar asli. Memerlukannya tanpa DOM disokong. Untuk kegunaan CDN, sematkan versi yang dikeluarkan:

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.css">
<script src="https://unpkg.com/senangwebs-chatbot@1.4.0/dist/swc.min.js"></script>
```

Contoh CDN ini menyasarkan keluaran 1.4.0 seterusnya. Sehingga diterbitkan, gunakan aset `dist` tempatan. Kedua-dua pengedaran yang boleh dibaca dan dikecilkan mendedahkan `SWC`, `initializeChatbot`, `OpenRouterAPI` dan `ContextManager` dalam penyemak imbas. Kelas chatbot utama ialah `SWC.SenangWebsChatbot`.

<a id="keyword-conversations"></a>
## Perbualan kata kunci

```html
<div data-swc data-swc-bot-name="Support" data-swc-theme-color="#0D9488" data-swc-chat-display="modern"></div>
```

Widget dimulakan secara automatik apabila DOM sedia. Panggilan berulang kepada `initializeChatbot()` tidak menduplikasi widget sedia ada. Untuk pangkalan pengetahuan tersuai, tambahkan `data-swc-manual-init` sebelum memuatkan berkas:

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

Setiap nod memerlukan rentetan unik `id`, tatasusunan rentetan kosong `keyword` dan rentetan `reply`. `options` pilihan memerlukan medan `label` dan `reply_id` rentetan; setiap pilihan asas pengetahuan mesti merujuk kepada nod sedia ada. Pangkalan pengetahuan kosong disokong. Pemadanan kata kunci separa adalah tidak peka huruf besar-besaran. Mod hibrid menggunakan AI apabila tiada padanan atau keyakinan padanan di bawah `hybridThreshold`.

Balasan pengetahuan menyokong HTML yang telah dibersihkan. DOMPurify digabungkan, menggunakan profil HTMLnya dengan elemen gaya dilumpuhkan. Mesej pengguna, output AI, balasan sandaran, dan ralat yang dipaparkan sebagai teks literal. Peraturan yang sama ini digunakan semasa memulihkan sejarah; mesej bot lama tanpa sumber menggunakan HTML yang telah dibersihkan.

<a id="external-knowledge-base"></a>
## Pangkalan pengetahuan luaran

Gunakan fail JSON yang mengandungi `{ "knowledgeBase": [...] }` dengan struktur nod yang sama. Tandai bekas untuk pemulaan manual supaya auto-init tidak memasang pangkalan pengetahuan lalai sebelum pengambilan selesai:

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

Terdapat contoh yang boleh dijalankan dalam `examples/advanced-features/03-external-knowledge-base.html`. `data-swc-load` memuatkan sejarah perbualan, bukan pangkalan pengetahuan.

<a id="ai-and-hybrid-conversations"></a>
## AI dan perbualan hibrid

Simpan kunci pembekal pada pelayan anda. Halakan widget pada titik akhir proksi yang tepat:

```html
<div data-swc
     data-swc-api-mode="ai-only"
     data-swc-api-endpoint="/api/chat"
     data-swc-api-model="openai/gpt-3.5-turbo"
     data-swc-api-streaming="true"
     data-swc-system-prompt="You are a concise support assistant."></div>
```

Tetapkan mod kepada `hybrid` untuk menggunakan balasan kata kunci dahulu. Tetapkan `data-swc-api-streaming="false"` untuk penyiapan JSON biasa. Permintaan penstriman kekal boleh dihentikan apabila kelewatan balasan dikonfigurasikan, termasuk sebelum token pertama tiba.

`data-swc-api-base-url` / `baseURL` tentukan punca API: pelanggan menambah `/chat/completions`. `data-swc-api-endpoint` / `endpointURL` tentukan titik akhir yang lengkap dan diutamakan daripada akar. URL relatif diselesaikan terhadap URL asas halaman. Pindahkan URL proksi yang dahulunya ditunjukkan dalam atribut url asas kepada atribut titik akhir.

Proksi menerima badan POST serasi OpenAI dengan `model`, `messages`, `max_tokens`, `temperature` dan `stream`. Kembalikan objek JSON pelengkap sembang apabila `stream` adalah palsu atau SSE apabila ia benar. Permintaan proksi tanpa kunci yang dikonfigurasikan hanya menghantar pengepala aplikasi `Content-Type`. Pengepala atribusi dihantar hanya kepada `openrouter.ai`; kunci yang dibekalkan menambah `Authorization`. Kuki penyemak imbas mengikut dasar asal sama lalai pengambilan.

Contoh dalam `examples/proxy-servers/` menggambarkan kontrak pengangkutan. Pengesahan pelayan, pencegahan penyalahgunaan, CORS dan kawalan kos mesti dikonfigurasikan oleh aplikasi hos; contoh tersebut bukanlah pensijilan keselamatan pengeluaran.

Akses OpenRouter terus dengan `apiKey` / `data-swc-api-key` kekal tersedia untuk percubaan tempatan. Sebarang kunci yang dikonfigurasikan dalam penyemak imbas boleh dilihat oleh pelawat.

<a id="configuration"></a>
## Konfigurasi

| Atribut | Lalai / bermakna |
|---|---|
| `data-swc` | Menandakan bekas widget |
| `data-swc-manual-init` | Langkau pemula automatic/default; lulus pangkalan pengetahuan secara eksplisit |
| `data-swc-bot-name` | `Bot` |
| `data-swc-theme-color` | `#007bff`; pilih warna dengan kontras yang mencukupi |
| `data-swc-chat-display` | `classic`; juga menerima `modern` |
| `data-swc-reply-duration` | `0`; kelewatan bukan negatif dalam milisaat |
| `data-swc-load` | Sejarah JSON atau URL sejarah relative/absolute |
| `data-swc-api-mode` | `keyword-only`; `hybrid` apabila URL atau kunci API dibekalkan; juga menerima `ai-only` |
| `data-swc-api-key` | Pilihan untuk proksi; diperlukan untuk OpenRouter |
| `data-swc-api-base-url` | Akar API; lalai `https://openrouter.ai/api/v1` |
| `data-swc-api-endpoint` | URL proxy/completion Tepat; mengatasi akar |
| `data-swc-api-model` | `openai/gpt-3.5-turbo`; gunakan model yang disokong oleh pembekal anda |
| `data-swc-api-streaming` | `true` |
| `data-swc-api-max-tokens` | `500`; integer dari 1 hingga 32768 |
| `data-swc-api-temperature` | `0.7`; nombor dari 0 hingga 2 |
| `data-swc-system-prompt` | `You are a helpful assistant.` |
| `data-swc-hybrid-threshold` | `0.3`; nombor dari 0 hingga 1 |
| `data-swc-context-max-messages` | `10`; integer dari 0 hingga 10000 |
| `data-swc-context-max-tokens` | `2000`; integer bukan negatif, anggaran token perbualan |
| `data-swc-api-timeout` | `30000`; milisaat untuk keseluruhan permintaan, termasuk percubaan semula dan penggunaan badan; `0` melumpuhkan |
| `data-swc-api-retry-attempts` | `2`; integer dari 0 hingga 10 |
| `data-swc-api-retry-delay` | `1000`; backoff asas bukan negatif dalam milisaat |
| `data-swc-debug` | `false`; membolehkan pengelogan diagnostik |

Tetapan angka yang tidak sah ditolak dan bukannya menghasilkan widget yang rosak secara senyap. Tetapan sifar yang sah dikekalkan. Kegagalan permulaan mengeluarkan `swc:error` dan tidak menghalang bekas lain daripada dimulakan. Soalan pengguna aktif sentiasa dihantar, walaupun apabila memori dilumpuhkan atau soalan melebihi belanjawan memori. Soalan cepat dan aktif sistem adalah berasingan daripada anggaran belanjawan memori perbualan; anggaran token tidak menjamin had konteks pembekal.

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

Pembina mencipta enjin perbualan. `initializeChatbot(knowledgeBase)` memasang UI ke dalam bekas bertanda; akses setiap enjin yang dipasang melalui `element.chatbotInstance`.

Kaedah | | Gelagat |
|---|---|
| `init()` | Pilih nod welcome/first dan kembalikan reply/options |nya
| `handleInput(input, callbacks)` | Kembalikan Janji untuk balasan; input AI bertindih mengembalikan `busy: true` tanpa merakamnya |
| `handleOptionSelection(replyId)` | Kembalikan kata kunci reply/options |
| `cancelAIResponse()` | Penjanaan hentikan; kembalikan sama ada permintaan AI telah aktif |
| `getAPIStatus()` | Configuration/status tanpa mendedahkan kunci API |
| `exportHistory()` | Eksport rentetan JSON |
| `getHistory()` | Kembalikan objek sejarah yang terpisah |
| `getCurrentState()` | Nod semasa dan metadata kiraan mesej |
| `loadHistory(data)` | Sejarah import secara atom; kembalikan `{ success, messageCount, messages }` atau `{ success: false, error, messages: [] }` |
| `clearHistory()` | Batalkan kerja yang belum selesai, kosongkan konteks AI, pulihkan selamat datang |
| `destroy()` | Idempotent teardown; batalkan kerja dan alih keluar UI yang dimiliki sambil mengekalkan kandungan hos |

Selepas `destroy()`, mulakan bekas itu semula. Untuk bekas dengan `data-swc-manual-init`, lulus pangkalan pengetahuan sekali lagi. Mutasi input atau sejarah baharu pada enjin yang musnah ditolak.

Pembatalan mengekalkan sebarang teks AI separa sebagai satu mesej bot, mengembalikan `cancelled: true` dan memanggil `onComplete` dengan bendera itu dan bukannya `onError`. Clear/load/destroy membatalkan panggilan balik yang belum selesai dan membuang keputusannya. Kegagalan rangkaian sementara, HTTP 429 dan HTTP 5xx boleh mencuba semula sebelum kandungan dihantar; pembatalan, tamat masa, acara strim malformed/provider, pengecualian panggil balik pengguna dan respons separa jangan cuba semula. Penyiapan dan panggilan balik ralat adalah saling eksklusif.

`OpenRouterAPI`dan`ContextManager`turut dieksport. Klien menyokong`sendMessage(messages, onChunk, onComplete, onError)`, `cancel()`, dan`getModelInfo()`. Konteks menyokong`addMessage(role, content)`, `getContext(includeSystem)`, `clear()`, `getStats()`, `getLastMessages(count)`, `setSystemPrompt(prompt)`, `summarize()`, `export()`, `import(data)`, dan`injectKnowledge(text)`. Pelanggan yang berdiri sendiri menerima medan pengangkutan di atas tanpa`mode`atau medan konteks. Titik akhir relatif memerlukan dokumen penyemak imbas; klien sebelah pelayan memerlukan URL mutlak.

<a id="history-and-events"></a>
## Sejarah dan peristiwa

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

Kedua-dua format sejarah 1.x dan 2.x diterima. Jenis mestilah `user` atau `bot`; kandungan mestilah rentetan. `source` pilihan ialah `keyword`, `api`, `fallback` atau `error`. Import tidak sah meninggalkan perbualan semasa tidak berubah. Pemuatan sejarah deklaratif yang gagal dialu-alukan. Pemuatan sejarah luaran melumpuhkan input sehingga ia selesai; clear/load/destroy boleh membatalkan beban itu.

Widget yang dipasang menghantar acara ini pada bekasnya:

| Acara | Medan terperinci (tambah `timestamp`) |
|---|---|
| `swc:history-exported` | `messageCount`, `historyJSON` |
| `swc:history-loaded` | `messageCount` |
| `swc:history-cleared` | Tiada medan tambahan |
| `swc:error` | `code: "configuration"`, `message` |

```javascript
const element = document.querySelector("[data-swc]");
element.addEventListener("swc:history-exported", event => {
  const history = JSON.parse(event.detail.historyJSON);
});
```

Sejarah mungkin mengandungi maklumat peribadi. Kawalan storan, pengekalan dan eksport adalah milik aplikasi hos; pustaka tidak mengekalkan sejarah secara automatik.

<a id="styling-and-accessibility"></a>
## Penggayaan dan kebolehcapaian

Gantikan `.swc-bot-message`, `.swc-user-message`, `.swc-input-container` dan `.swc-options-container` dalam helaian gaya aplikasi anda. Transkrip ialah log berlabel dan boleh difokuskan; rantau status sopan yang berasingan mengumumkan balasan lengkap dan keadaan pemuatan tanpa mengumumkan setiap token yang distrim. Input mempunyai label yang boleh diakses, butang tidak menyerahkan borang yang disertakan dan fokus kekal kelihatan. Tetapan gerakan dikurangkan melumpuhkan animasi dan menatal lancar. Warna tema tersuai memerlukan pengesahan kontras sebelah hos.

<a id="development-and-release"></a>
## Pembangunan dan pelepasan

```bash
npm ci
npm run build
npm run check:package
npx playwright install chromium firefox webkit
npm run test:browser
```

Binaan mengeluarkan betul-betul `dist/swc.css`, `dist/swc.min.css`, `dist/swc.js` dan `dist/swc.min.js`. Jalankan suite unit dengan `npm test` **onhanya selepas kebenaran eksplisit**, mengikuti AGENTS.md. CI menjalankan semakan binaan, pembungkusan, nasihat dan penyemak imbas; semakan unit memerlukan kotak semak kelulusan aliran kerja manual. Lihat [SECURITY.md](SECURITY.md) untuk melaporkan kelemahan.

Layankan contoh dengan `node scripts/serve-examples.cjs`, kemudian buka `http://127.0.0.1:8777/examples/index.html`. `npm run dev` membina semula aset dalam mod jam tangan.

Garis dasar penyemak imbas yang didokumenkan kekal Chrome 90+, Firefox 88+, Safari 14+, Edge 90+ dan Opera 76+. Semakan penyemak imbas automatik menggunakan Chromium, Firefox dan WebKit semasa; semakan ini tidak memperakui setiap versi minimum sejarah.

<a id="license"></a>
## Lesen

MIT. Pelesenan DOMPurify yang digabungkan diterbitkan semula dalam [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
