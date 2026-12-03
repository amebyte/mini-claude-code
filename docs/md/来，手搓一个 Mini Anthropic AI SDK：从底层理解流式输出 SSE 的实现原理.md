# 来，手搓一个 Mini Anthropic AI SDK：从底层理解流式输出 SSE 的实现原理

### 1. 前言

Hello，大家好，我是程序员Cobyte，我们在上一小节实现了 Claude Code 的流式输出，我们知道 Claude Code 的流式输出是基于 Anthropic AI SDK 实现的，而 Anthropic AI SDK 本质上是基于 SSE 字节流实现的，那么具体是怎么实现的呢？本小节手搓实现一个 Mini Anthropic AI SDK 以及模拟实现一个 Claude 服务器返回流式内容。从更底层去了解 SSE 的实现原理。

### 2. SSE 是什么？与普通的 HTTP 请求以及 WebSocket 有什么区别？为什么需要 SSE？

普通的 HTTP 请求很好理解：客户端发一个请求给服务器，服务器把客户端要的数据处理好后，一次性返回响应，然后关闭连接，整个过程就结束了。

我们用一个 Node.js 内置的 `http` 模块，零依赖起一个 HTTP 服务器。

具体例子：D:\workspace\202608\dev-claude-code\nodejs\m1\src\test\http-server.js

```js
import { createServer } from 'node:http';
// 端口
const PORT = 9527;
const HOST = '127.0.0.1';
// 内存数据：先用一条示例数据，POST 新增后也会追加到这里
const dataList = [{ id: 1, name: '示例数据' }];

const server = createServer(async (req, res) => {
  const { method, url } = req;
  // url 里可能带查询串（GET 分支要读它），统一解析出 pathname 和 searchParams
  const { pathname, searchParams } = new URL(url, `http://${HOST}:${PORT}`);

  // ============ GET /detail?id=xxx：根据 id 获取详情 ============
  if (method === 'GET' && pathname === '/detail') {
    const id = Number(searchParams.get('id'));
    const item = dataList.find((v) => v.id === id);

    res.writeHead(200, { 'Content-Type': 'application/json; charset=utf-8' });
    res.end(JSON.stringify({ code: 200, data: item }));
    return;
  }
});

// ============ 启动 ============
server.listen(PORT, HOST, () => {
  console.log('本地 Node.js 服务器已经启动，监听地址：', `http://${HOST}:${PORT}`);
});
```

我们这里通过 `createServer` 函数创建了一个 HTTP 服务器实例对象，然后这个 createServer 函数的参数是一个回调函数，每个请求进来时都会执行这个回调函数"；

但是 createServer 只是创建了服务器对象，还没监听端口，还需要通过 server.listen 去监听地址和端口。

然后我们这里模拟了一个 HTTP 的 GET 请求，根据 id 获取详情数据，然后返回出去。

但如果服务器处理数据需要比较长的时间，客户端就得一直干等，体验就很差。比如我们模拟 Anthropic 服务器返回的数据。

具体例子：D:\workspace\202608\dev-claude-code\nodejs\m1\src\test\claude-server.js

首先通过 buildReply 函数拼一条「模拟回复」，然后通过 splitDeltas 函数把完整回复切成一小段一小段的「增量」（text_delta），模拟大模型逐 token 吐字。每生成一段就 setTimeout 停顿，模拟 token 逐个吐出。

然后通过 buildFullMessage 函数一次性返回完整 JSON 数据，虽然现在还是非流式没有逐段吐字，但服务端同样要「一个 token 一个 token」地把文字生成完，因为真实场景也是这样的。

最后我们看到测试结果明显看到需要等待一段时间才返回数据。那么怎么办呢？

SSE 就是为这种场景服务的。

具体例子：D:\workspace\202608\dev-claude-code\nodejs\m1\src\test\claude-server2.js

SSE（Server-Sent Events，服务器推送事件）是一种**让服务器主动向浏览器推送数据**的技术，同样基于 HTTP 协议：客户端先发一个请求给服务器，服务器马上返回响应，但**不关闭连接**；之后服务器处理出多少数据，就持续往这个连接里写多少数据，直到全部处理完。

一句话概括：**客户端发起一个 HTTP 请求，服务器保持这个连接不关闭，之后持续往这个连接里写入数据，客户端就能源源不断地收到消息。**

接下来，我们来了解一下 SSE 的**技术规范与协议**。

具体例子：

通常，我们会使用 `EventSource` API 来建立 SSE 连接，但该 API 仅支持 GET 方法，且无法携带请求体（body）。因此，我们需要设计一个只接受 GET 请求的接口，也就是示例中的 `/v1/messages/stream`。至于返回数据的格式和内容，则由 `writeSseStream` 函数具体负责构造和输出。

接下来，我们来看一下 writeSseStream 函数的设置，首先设置了 SSE 的标准响应头，也就是这一些：

```
'content-type': 'text/event-stream; charset=utf-8',
'cache-control': 'no-cache',
'connection': 'keep-alive',
```
同时我们这里为了方便本地前端跨域调用这个模拟 API，设置允许跨域访问：

```js
const CORS_HEADERS = {
  'access-control-allow-origin': '*',
  'access-control-allow-methods': 'GET, POST, OPTIONS',
  'access-control-allow-headers': 'content-type, authorization, anthropic-version',
};
```

然后我们这里就可以看到 SSE 跟普通 HTTP 请求的不同的地方就是收到前端的请求，马上通过 res.flushHeaders 函数把响应头返回给客户端

正常情况下，Node 会攒着响应头等数据一起发。这里我们先手动把头「刷」出去，让客户端立刻知道「这是一个 SSE 流」，进入流式接收状态。
**不设 `Content-Length`**：因为服务器自己都不知道要写多少段，所以让 HTTP 自动走 `chunked`（分块）编码，写一段、发一段。

后面就发送如下格式的数据给客户端：

```
field: value\n
```
field 可以取四个值：“data”, “event”, “id”, or “retry”，也就是说有四类头信息。每次HTTP通信可以包含这四类头信息中的一类或多类。\n代表换行符。

比如说发送一个 JSON 的数据：

可以这样一行表示，以“\n\n”结尾

```
data: {"name": "cobyte", desc": "小小技术博主"}\n\n
```

如果数据有多行，则最后一行用“\n\n”结尾，前面行都用“\n”结尾。

```
data: {\n
data: "name": "cobyte",\n
data: "desc": "小小技术博主"\n
data: }\n\n
```

上述数据格式默认会触发浏览器端的 message 事件：

也就是这样：

```js
const es = new EventSource(url);
es.onmessage = function(event) { 
    const data = event.data;
};
```

当然服务器也可以与浏览器约定自定义事件，可以通过 event 头信息表示自定义的数据类型：

```
event: content_block_delta\n
data: {"name": "cobyte", desc": "小小技术博主"}\n\n
```

上面这个 content_block_delta 就是我们上小节讲到过的 Anthropic AI SDK 返回的事件类型

上述这种方式就需要通过这样进行监听：

```js
const es = new EventSource(url);
es.addEventListener("content_block_delta", function(event) { 
    const data = event.data; 
}, false);
```

那么了解了这些基础 SSE 知识之后，我们来看 Claude 服务端是怎么设置 SSE 的事件类型的。

主要是设置了这样的 6 种时间类型：

 *   message_start        —— 整条消息的骨架（content 还空着，usage 先占位）
 *   content_block_start  —— 声明第一个文本块（text 为空）
 *   content_block_delta × N —— 逐块吐字，delta.text 是新吐出的一小段文字
 *   content_block_stop   —— 文本块结束
 *   message_delta        —— 携带 stop_reason 与最终 token 用量
 *   message_stop         —— 整条消息结束

为什么要这样设计呢？因为 Claude 的回复不是一段扁平文本，而是这样一个数据模型：

```
message（一条消息）
 └── content block 0  （比如 text 块）
 │      ├── delta 0
 │      ├── delta 1
 │      └── ...
 ├── content block 1  （比如 tool_use 块）
 │      ├── delta 0
 │      └── ...
 └── ...
```

所以发送的第一条事件类型就是：

```
  events.push(sseEvent('message_start', {
    type: 'message_start',
    message: {
      id: messageId, type: 'message', role: 'assistant', model,
      content: [],
      stop_reason: null, stop_sequence: null,
      usage: { input_tokens: 4, output_tokens: 1 },
    },
  }));
```

通过 message_start 消息事件发生整条消息的骨架，content 恒为空，文本靠后面的 delta 一点点填


这段代码里最关键的是 `sseEvent` 这个函数：

```js
function sseEvent(type, data) {
  return `event: ${type}\ndata: ${JSON.stringify(data)}\n\n`;
}
```

它就是组装 Anthropic 流式协议的「编码器」：把任意一个事件对象，序列化成一段文本。它的返回值长这样：

```
event: content_block_delta\n
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"这"}}\n\n

```

注意最后那个**空行 `\n\n`**——它就是客户端用来切分事件的「分隔符」。没有它，客户端就没法判断「一个事件在哪结束、下一个在哪开始」。

上面发送完 message_start 事件后，
接着发生 content_block_start 消息事件声明第 1 个文本块

接着通过 content_block_delta 消息事件，发送已经生成的 token 片段，这也是流式输出的「主角」，客户端每收到一个就打印一小段

当 token 已经生成完毕，就发生 content_block_stop 消息事件，告诉客户端文本块结束了。

接着发生 message_delta 事件，说明消息停止的原因（stop_reason）以及最终 token 用量

最后发生 message_stop 事件，告诉客户端整条消息结束。

```js
/**
 * 把「一条完整回复」展开成 Anthropic 流式协议要求的【6 种事件序列】。
 * 这正是真实 API 在 stream:true 时返回的字节结构，事件按固定顺序出现：
 *
 *   message_start        —— 整条消息的骨架（content 还空着，usage 先占位）
 *   content_block_start  —— 声明第一个文本块（text 为空）
 *   content_block_delta × N —— 逐块吐字，delta.text 是新吐出的一小段文字
 *   content_block_stop   —— 文本块结束
 *   message_delta        —— 携带 stop_reason 与最终 token 用量
 *   message_stop         —— 整条消息结束
 */
function buildStreamEvents({ model, prompt }) {
  const messageId = newMessageId();
  const reply = buildReply(prompt);          // 拼一段模拟回复
  const deltas = splitDeltas(reply);         // 把回复切成 1~3 个字符的小块

  const events = [];

  // 1. message_start：整条消息的骨架，content 恒为空，文本靠后面的 delta 一点点填
  events.push(sseEvent('message_start', {
    type: 'message_start',
    message: {
      id: messageId, type: 'message', role: 'assistant', model,
      content: [],
      stop_reason: null, stop_sequence: null,
      usage: { input_tokens: 4, output_tokens: 1 },
    },
  }));

  // 2. content_block_start：声明第 0 个（唯一一个）文本块
  events.push(sseEvent('content_block_start', {
    type: 'content_block_start', index: 0,
    content_block: { type: 'text', text: '' },
  }));

  // 3. 逐块吐字：这是流式输出的「主角」，客户端每收到一个就多打印一小段
  for (const delta of deltas) {
    events.push(sseEvent('content_block_delta', {
      type: 'content_block_delta', index: 0,
      delta: { type: 'text_delta', text: delta },
    }));
  }

  // 4. content_block_stop：文本块结束
  events.push(sseEvent('content_block_stop', { type: 'content_block_stop', index: 0 }));

  // 5. message_delta：stop_reason 与最终 token 用量
  events.push(sseEvent('message_delta', {
    type: 'message_delta',
    delta: { stop_reason: 'end_turn', stop_sequence: null },
    usage: { output_tokens: deltas.length },
  }));

  // 6. message_stop：整条消息结束
  events.push(sseEvent('message_stop', { type: 'message_stop' }));

  return events;
}
```

这段代码揭示了流式协议的一个关键设计：**一条完整的回复，被拆成了「骨架 + 无数个增量 + 收尾」**。

- `message_start` 先告诉你「整条消息要来了」，但 `content` 是空的；
- 真正的文字，全部藏在后面那 N 个 `content_block_delta` 的 `delta.text` 里，每个就一两个字符；
- 最后 `message_delta` 补上 `stop_reason`（结束原因）和 token 用量，`message_stop` 收尾。

客户端要做的，就是把所有这些 `delta.text` 拼起来，还原出完整回答。这，就是「流式」的全部秘密。

我们上面讲了通常，我们会使用 `EventSource` API 来建立 SSE 连接，那么我们就来看看怎么通过 `EventSource` API 来建立 SSE 连接。

我们前面讲到默认我们可以通过 message 事件来监听 SSE 服务端返回的数据，但 Claude 服务器返回的是自定义事件，所以我们需要通过 EventSource 实例的 addEventListener API 来监听具体的自定义事件。

具体实现：D:\workspace\202608\dev-claude-code\nodejs\m1\src\test\event-source.js

但 `EventSource` 有几个**硬限制**，让它经常「想用都用不了」：

| 限制 | 后果 |
| --- | --- |
| 只能发 `GET` | 不能 POST |
| 不能自定义请求头 | 带不了 `Authorization` / `x-api-key` |
| 不能带请求体 | 带不了 JSON body |
| 只存在于浏览器 | Node 里没有（Node 22 才加实验性支持） |

而调大模型 API 恰恰需要 **POST + `Authorization` 头 + JSON body**，`EventSource` 一个都满足不了。

所以 `@anthropic-ai/sdk` 根本不用 `EventSource`——它用 **`fetch` + 手动解析 SSE 格式**，也就是 `fetch` 拿到流 → `SSEDecoder` 按 `\n\n` 切块 → 剥 `data:` 前缀 → `JSON.parse`。OpenAI SDK、Anthropic SDK 这类 Node API 客户端全是这个套路：**它们把「解析 SSE 文本」这件小事自己实现了**

接下来，看看重戏 Mini Anthropic AI SDK 的实现：

具体例子：D:\workspace\202608\dev-claude-code\nodejs\m1\src\test\mini-anthropic-ai-sdk.js

客户端不依赖任何 SDK，只用 Node 内置的 `fetch`。我们一步步来，先发起请求：

```js
// raw-stream.ts
import 'dotenv/config';

const BASE_URL = 'http://localhost:8787'; // 本地模拟服务器，替代 https://api.deepseek.com/anthropic
const MODEL = process.env.MODEL_ID ?? 'deepseek-v4-pro';
const PROMPT = process.argv[2] ?? '用一句话解释什么是流式输出';

const url = `${BASE_URL}/v1/messages`;

const response = await fetch(url, {
  method: 'POST',
  headers: {
    'x-api-key': 'local-dev',               // 鉴权（本地服务器不校验，随便填）
    'anthropic-version': '2023-06-01',      // 锁定 API 版本
    'content-type': 'application/json',
  },
  body: JSON.stringify({
    model: MODEL,
    max_tokens: 1024,
    messages: [{ role: 'user', content: PROMPT }],
    stream: true,   // ← 关键：让服务端别一次性返回，而是保持连接、持续吐字
  }),
});
```

注意到最关键的 `stream: true` 了吗？它就是告诉服务端「别一次性返回，保持连接、持续吐字」的开关。

接下来，`await fetch(...)` 一返回，我们要先看懂一件事：**此刻 `response.body` 是什么？**

```js
// response.body 是一个 Web ReadableStream<Uint8Array>，异步迭代它，
// 每次 yield 一段「网络刚送达」的字节。这正是 SDK 里 for await 的来源。
const decoder = new TextDecoder();
let buffer = '';   // 尚未切出完整事件的字节残留（可能正好被 chunk 边界切断）
let fullText = ''; // 用来在最后还原完整回复

for await (const chunk of response.body) {
  // 用 streaming 模式解码，避免一个多字节 UTF-8 字符被切在两个 chunk 里变成乱码
  const text = decoder.decode(chunk, { stream: true });
  process.stdout.write(text); // 原样打印，不加换行，保持字节流本来的样子
  buffer += text;

  // SSE 格式：事件之间用空行（\n\n）分隔。循环 indexOf 切分：能切出来的
  // 就是「已完整送达」的事件，最后一个可能还没收完，留给下一轮继续拼。
  let sep;
  while ((sep = buffer.indexOf('\n\n')) !== -1) {
    const raw = buffer.slice(0, sep);
    buffer = buffer.slice(sep + 2);
    if (raw.trim().length > 0) processEvent(raw);
  }
}
```

这一段就是「手搓 SDK」的全部精华了，我们拆开逐行讲：

**① `for await (const chunk of response.body)`** —— 这就是流式读取的核心。`response.body` 是一个 `ReadableStream<Uint8Array>`，我们用 `for await` 去「拉」它，每次循环拿到一小段刚送达的字节（`Uint8Array`）。**你不拉，数据就停在缓冲里不动。**

**② `decoder.decode(chunk, { stream: true })`** —— 拿到的 chunk 是字节，不是字符串。`TextDecoder` 负责把字节解码成文本。这里必须传 `{ stream: true }`，因为一个多字节的 UTF-8 字符（比如中文）可能被网络切成两个 chunk，前后各一半；`stream: true` 会让解码器把「不完整的尾巴」先存着，等下一段拼齐了再解。

**③ `indexOf('\n\n')` 切事件** —— 前面说过，SSE 事件用 `\n\n` 分隔。但一个 chunk 的边界不一定正好落在事件边界上，所以这里用一个 `buffer` 缓冲：能切出来的（即后面还有 `\n\n` 的）就是「完整事件」，立刻处理；切不出来的尾巴留在 `buffer` 里，等下一轮继续拼。这就是「边收边解析」——和 SDK 内部逐事件 `yield` 的行为完全等价。

最后，把「完整事件」解析出来：

```js
// 处理一个「完整」的 SSE 事件：提取 data 行 → JSON.parse → 打印 + 拼文本
function processEvent(raw) {
  const dataLines = [];
  for (const line of raw.split('\n')) {
    if (line.startsWith('data:')) {
      dataLines.push(line.slice('data:'.length).trim());
    }
  }
  if (dataLines.length === 0) return;

  try {
    const event = JSON.parse(dataLines.join('\n'));
    console.log(`[${event.type}]`, JSON.stringify(event));

    // 只把「文本增量」拼起来，等价于 SDK 示例里的
    //   if (event.type === 'content_block_delta' && event.delta.type === 'text_delta')
    //     process.stdout.write(event.delta.text);
    if (event.type === 'content_block_delta' && event.delta?.type === 'text_delta') {
      fullText += event.delta.text;
    }
  } catch {
    console.log('[无法解析]', raw);
  }
}
```

一个 SSE 事件文本里，`data:` 后面的那串才是我们真正要的 JSON。所以这里 `split('\n')` 逐行找 `data:` 前缀，抠出 JSON 字符串，`JSON.parse` 成对象，再把 `text_delta` 的 `text` 拼进 `fullText`。

到这里，一个「Mini SDK」的读流链路就完整了：**fetch 拿到流 → `for await` 拉字节 → 解码 → 按 `\n\n` 切事件 → 抠 `data:` → `JSON.parse` → 拼文本**。和 `@anthropic-ai/sdk` 内部做的事，一模一样。

#### 4.3 深入 ReadableStream：拉模型与背压

上面我们一直在用 `response.body`，但它是怎么做到「一段一段吐字节」的？这里值得专门停下来讲透——因为它是整条链路里最反直觉的一环。

一句话说清它的本质：

> **`ReadableStream` 不产生数据、也不消费数据，它只是「数据源头」和「你的消费代码」之间的一根带背压的管道。**

它内部有三个角色，对应一条数据流路径：

| 组成 | 干什么 | 对应你代码里的谁 |
| --- | --- | --- |
| **underlying source**（底层源） | 真正产生数据的源头 | 内核 socket 缓冲 + undici（Node 的 `fetch` 实现） |
| **内部队列** | source 产出的 chunk 先堆在这里排队 | 你说的「内部缓冲」 |
| **reader**（读取器） | 从队列里把 chunk 一个个取走 | `for await` 背后自动创建的 reader |

数据流方向是：`source → 内部队列 → reader → 你的代码`。

而它最重要的性质，是「**拉**」模型：

- **数据不会主动塞给你**。你每 `read()` 一次（`for await` 每次循环就是一次 `read`），它才从内部队列取一个 chunk 交给你。
- **你不读，队列就满，队列满了 source 就停**。这就叫**背压（backpressure）**：上游（网络）的生产速度，会被下游（你的消费速度）卡住。

所以整条链路里，`ReadableStream` 只干一件事：**把「网络字节流」抽象成「可以被 `for await` 逐个拉取的字节块序列」**，让下游的 SSE 解析不必关心字节是从哪来的、边界在哪——它只管「一次给我一段字节」。

不过对于「一句话这么短」的回复，字节在你开始读之前就几乎全堆在缓冲里了（中间隔了 socket 和 undici 两层缓冲），所以背压的效果你是观察不到的——但原理就是这个原理。

根据上述资料和引用的文件，重新使用 tech-article-writer 写一篇《从底层理解流式输出 SSE 的实现原理》输出到：D:\workspace\202608\dev-claude-code\nodejs\m1\src\test\从底层理解流式输出 SSE 的实现原理.md

请注意只读取上述资料引用到的文件，不要过分读取它的文件，重要！重要，请记住！
