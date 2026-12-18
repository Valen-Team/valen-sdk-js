<p align="center">
  <a href="https://github.com/Valen-Team/Valen"><img src="assets/branding/valen-mark-white.png" alt="Valen" width="112"></a>
</p>
<h1 align="center">Valen JavaScript SDK</h1>
<p align="center"><strong>Fast Decisions. Continuous Evolution.</strong></p>
<p align="center">Bring Valen’s multimodal System One decisions to Node.js and the browser.</p>

<p align="center">
  <strong>English</strong> · <a href="README_zh.md">简体中文</a><br>
  <a href="https://github.com/Valen-Team/Valen">Valen</a> · <a href="https://valen-team.github.io/">Try Valen</a> · <a href="https://valen-team.github.io/docs/">Documentation</a> · <a href="https://huggingface.co/Valen-Team">Models</a>
</p>

<p align="center">
  <a href="https://github.com/Valen-Team/valen-sdk-python">Python SDK</a> · <strong>JavaScript SDK</strong> · <a href="https://github.com/Valen-Team/valen-sdk-cpp">C++ integration</a>
</p>

[Valen](https://github.com/Valen-Team/Valen) is a multimodal System One decision model that returns structured decision probabilities for your tasks. This repository provides the JavaScript SDK for Valen.

Add Valen decisions to a Node.js service or browser application. Turn text, images and video into categories, yes/no probabilities, scores and bounding boxes for routing, screening and ranking. Run local ONNX inference or call an existing HTTP service. `Valen.remote` on the hosted API reaches Valen-Decision-1.5 0.8B, 2B and 4B through the model IDs `valen-0.8b`, `valen-2b` and `valen-4b`, `bbox` questions included; `Valen.local` runs the Valen-Decision-1.5 ONNX bundles (`Valen-Decision-1.5-0.8B-ONNX` in Node.js and browser WebGPU via `web-portable`; `2B`, `4B`, `9B` and `27B` in Node.js) with results that match the native model, answers `bbox` questions with them, and also runs the Valen-Decision-1.0 ONNX models (`Valen-0.8B-ONNX`, `Valen-2B-ONNX`, `Valen-4B-ONNX`). TypeScript declarations are included.

## Complete application tutorials

Complete workflows are maintained in the [official Cookbook](https://valen-team.github.io/cookbook/): [ticket routing](https://valen-team.github.io/cookbook/ticket-routing/), [when no option fits](https://valen-team.github.io/cookbook/unknown-categories/), [product-image screening](https://valen-team.github.io/cookbook/product-screening/) and [video tagging](https://valen-team.github.io/cookbook/video-tagging/). Code, samples and measured outputs share one source. This repository retains SDK interface and installation examples. `Valen.local` loads ONNX; connect to GGUF services over HTTP. C++ support remains scoped by this repository's reference.


## Stable version 0.4.0

Published on [npm](https://www.npmjs.com/package/@valen-team/sdk/v/0.4.0):

```sh
npm install @valen-team/sdk@0.4.0
```

Import with `import { Valen } from '@valen-team/sdk'`, or `require('@valen-team/sdk')` from CommonJS. The package name is `@valen-team/sdk`; the earlier planned `@valen/sdk` was never published on npm and should no longer be used. Inference source and dependency versions are unchanged. HTTP clients need no model download; local ONNX inference additionally requires the optional runtime dependencies listed below.

[GitHub npm-v0.4.0](https://github.com/Valen-Team/valen-sdk-js/releases/tag/npm-v0.4.0) records the corresponding source and publication evidence. For a first try, you can also use the [web experience or free API](https://valen-team.github.io/).

## Node.js quick start

Use Node.js 22.12+ or 24 and Git. This example runs on CPU:

```bash
git clone --branch npm-v0.4.0 --depth 1 https://github.com/valen-team/valen-sdk-js.git
cd valen-sdk-js
npm ci --ignore-scripts
node examples/local.mjs
```

Example output:

```text
Intent: address
Address change probability: 0.998
Explicitness score (0–2): 1.921
```

[The complete example](examples/local.mjs) covers `choice`, `predicate` and `score` questions. The first run downloads required components; later runs reuse the cache. Text requests do not download vision weights. The scripts in `examples/` load the Valen-Decision-1.5 0.8B bundle. See the Valen-Decision-1.5 [0.8B](https://huggingface.co/Valen-Team/Valen-Decision-1.5-0.8B-ONNX), [2B](https://huggingface.co/Valen-Team/Valen-Decision-1.5-2B-ONNX), [4B](https://huggingface.co/Valen-Team/Valen-Decision-1.5-4B-ONNX), [9B](https://huggingface.co/Valen-Team/Valen-Decision-1.5-9B-ONNX) and [27B](https://huggingface.co/Valen-Team/Valen-Decision-1.5-27B-ONNX) cards and the [ONNX guide](https://valen-team.github.io/docs/valen/onnx/#models-and-variants) for model sizes and variants.

To install in your own application:

```bash
npm install @valen-team/sdk@0.4.0
npm install @huggingface/tokenizers@0.2.0 @huggingface/jinja@0.5.10 @huggingface/transformers@4.3.1 onnxruntime-node@1.30.0
```

Save this as `example.mjs` and run `node example.mjs`; it loads Valen-Decision-1.5:

```js
import { Valen } from '@valen-team/sdk';

const client = await Valen.local('Valen-Team/Valen-Decision-1.5-0.8B-ONNX', { variant: 'fp32' });
try {
  const result = await client.decisions({
    input: 'Please send my order to my new address.',
    questions: [{ name: 'change_address', type: 'predicate',
      instructions: 'Is the customer requesting a delivery address change?' }],
  });
  console.log('Address change probability:', result.answers[0].probability);
} finally {
  await client.close();
}
```

Yes/no probabilities range from 0 to 1. In multi-question requests, `answers` follows request order. Each example creates and closes its own client.

## Browser WebGPU

Start the included [Vite example](examples/browser). It uses the `web-portable` variant of Valen-Decision-1.5 0.8B:

```bash
cd examples/browser
npm install
npm run dev
```

Open the localhost URL printed in the terminal and click **Run locally**. First use downloads the Valen-Decision-1.5 0.8B browser model components; later runs reuse the browser cache. The example includes runtime assets, a page and error feedback. Use a WebGPU-capable browser.

From `examples/browser`, run `npm run build` to build and `npm run preview` to preview locally. Deploy over HTTPS with the example's COOP/COEP response headers. The full browser variant is about 2.456 GB. With the Valen-Decision-1.0 0.8B browser variant, single-question warm p50 was 3.13 s in Chrome on Apple M2.

## Images and video

Minimal local media interface examples remain in `examples/`. Complete inputs, dependencies, commands, outputs and uncertainty handling live in [product screening](https://valen-team.github.io/cookbook/product-screening/), [video tagging](https://valen-team.github.io/cookbook/video-tagging/) and [direct-video basics](https://valen-team.github.io/cookbook/local-inference/). Shared `Valen/assets/cookbook/` URLs remain stable.

## Bbox questions

A `bbox` question locates something in an image and returns `bbox` `[x1, y1, x2, y2]`, `point` `[x, y]` and `confidence`, normalized to 0–1. Local inference in Node.js answers it with the grounding graph of a Valen-Decision-1.5 bundle, next to other question types in one request. `Valen.remote` sends the same question to the hosted API or another Valen-Decision-1.5 service. `bbox(instructions, image = 0)` sits beside `predicate`, `choice` and `score`; the types are `BboxQuestion` and `BboxAnswer`. Download the [example image](https://valen-team.github.io/cookbook/code/media/mug-counter.jpg) as `mug-counter.jpg`:

```js
import { Valen, bbox, predicate } from '@valen-team/sdk';

const client = await Valen.local('Valen-Team/Valen-Decision-1.5-0.8B-ONNX', { variant: 'fp32' });
try {
  const result = await client.systemOne(
    { messages: [{ role: 'user', content: [{ type: 'image_url', image_url: { url: 'mug-counter.jpg' } }] }] },
    { mug: bbox('The blue mug.'), full: predicate('The mug has coffee in it.') },
  );
  const { mug, full } = result.answers;
  console.log(mug.bbox, mug.point, mug.confidence, full.noul);
} finally {
  await client.close();
}
```

Decisions requests use `{ name: 'mug', type: 'bbox', instructions: 'The blue mug.', image: 0 }`. `image` is the zero-based index of the image to search. See [bbox questions](https://valen-team.github.io/docs/valen/onnx/#bbox-questions) for measured output.

## HTTP client

For an existing Valen service, install only the SDK; inference runs on the server:

```bash
npm install @valen-team/sdk@0.4.0
```

```js
import { Valen } from '@valen-team/sdk';

const client = Valen.remote('http://127.0.0.1:8000/v1', { model: 'valen' });
try {
  const result = await client.decisions({
    input: 'Please send my order to my new address.',
    questions: [{ name: 'change_address', type: 'predicate',
      instructions: 'Is the customer requesting a delivery address change?' }],
  });
  console.log('Address change probability:', result.answers[0].probability);
} finally {
  await client.close();
}
```

This example calls `http://127.0.0.1:8000/v1`. Start a local service with the [Python SDK](https://github.com/valen-team/valen-sdk-python#local-http-service). Pass `apiKey` in the `Valen.remote` options when the server uses authentication.

`timeout` (milliseconds, default 120000) and `maxRetries` (default 2) apply to every request; 429, 502, 503, 504 and connection failures are retried with backoff. Pass `{ signal, timeout }` as request options to cancel one request or give it its own timeout, for example `client.systemOne(state, questions, { signal: AbortSignal.timeout(5000) })`. Service and network failures throw `ValenAPIError` with `statusCode`, `requestId` and the underlying `cause`; a cancelled request rejects with the signal's reason, such as `AbortError` or `TimeoutError`. Passing `signal` requires `AbortSignal.any` (Node 20.3+, Chrome 116+, Safari 17.4+, Firefox 124+).

## SystemOne and options

Run `node examples/system-one.mjs` for the same task in SystemOne format. `client.systemOne(state, questions)` uses questions keyed by ID; read answers by ID. `client.predict(request)` accepts raw JSON.

| Option | Use |
| --- | --- |
| `variant` | Node CPU: `fp32` or `q8-mlp`; browser: `web-portable` (0.8B) |
| `cacheDir` / `revision` | Choose a cache location or HF model revision |
| `localFilesOnly` | Run from an existing cache offline; a local model directory also works |
| `numThreads` | Node CPU inference threads, default 4 |
| `execution` | Default `shared_state` shares a forward pass within a request; `question` compiles questions separately |
| `temperature` | Request temperature, default 1 |
| `mediaKwargs` | Image size, video frame count or FPS |

One local client executes requests serially. For CUDA, use a [Python service](https://github.com/valen-team/valen-sdk-python#cuda) and call it over HTTP from Node.

## More

[Python SDK](https://github.com/valen-team/valen-sdk-python) · [C++ text integration](https://github.com/valen-team/valen-sdk-cpp) · [Free API documentation](https://valen-team.github.io/docs/valen/api/) · [Agent skill](https://github.com/Valen-Team/skills) · [llms.txt](https://valen-team.github.io/llms.txt)

Apache-2.0. See [LICENSE](LICENSE), [third-party notices](THIRD_PARTY_NOTICES.md) and the [Pillow license](PILLOW-LICENSE.txt).

User guides are maintained only on the website: [Documentation](https://valen-team.github.io/docs/) · [Fine-tuning](https://valen-team.github.io/docs/valen/training/) · [Probabilities](https://valen-team.github.io/docs/valen/probabilities/) · [Cookbook](https://valen-team.github.io/cookbook/).

## Typed answers and request budgets

`systemOne` / `system_one` infer question names, answer kinds and Choice candidate values. `decisions` infers answer kinds and candidate values for question tuples. Dynamically assembled questions and raw `predict` remain supported.

```ts
import { Valen, choice, predicate } from '@valen-team/sdk';
const client = Valen.remote('https://api.valen-team.workers.dev/v1', {
  timeout: 10_000,
  totalTimeout: 25_000,
  onEvent: event => console.log(event),
});
const result = await client.systemOne('Please refund my order.', {
  intent: choice('What does the customer request?', { refund: 'Refund', delivery: 'Delivery status' }),
  urgent: predicate('The customer needs urgent help.'),
});
// result.answers.intent.choice is typed as 'refund' | 'delivery'.
await client.close();
```

Durations are milliseconds. A per-call `signal` cancels network requests and retry waits. Typed methods reject missing/duplicate answers, invalid distributions and unknown candidates using `ValenResponseError`; raw `predict` retains backend JSON. Events contain metadata, never input bodies. Local `onEvent` reports loading stages, `info` reports runtime configuration, and `warmup(request)` runs a representative request.

See the [behavior contract](contracts/README.md), [runnable reliability example](examples/reliability.mjs) and [upgrade notes](CHANGELOG.md). `npm run test:package` tests the actual tarball in an isolated installation, including a browser-global module check.

Browser video decoding additionally requires `npm install mediabunny@1.62.1`; HTTP-only use installs no runtime dependencies. The included browser example declares this dependency explicitly.
