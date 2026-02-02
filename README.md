<div align="center">

# 🌟 OpenAI-Gemini API Proxy

**一个免费的个人 OpenAI 兼容端点，基于 Google Gemini API**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/Yeshenyue11/gemini?style=social)](https://github.com/Yeshenyue11/gemini/stargazers)
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Yeshenyue11/gemini&repository-name=my-openai-gemini)
[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/Yeshenyue11/gemini)
[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/Yeshenyue11/gemini)

[![Node.js](https://img.shields.io/badge/Node.js-43853D?style=flat&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Deno](https://img.shields.io/badge/Deno-000000?style=flat&logo=deno&logoColor=white)](https://deno.com/)
[![Bun](https://img.shields.io/badge/Bun-000000?style=flat&logo=bun&logoColor=white)](https://bun.sh/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

</div>

---

## 💡 Why

The [Gemini API](https://ai.google.dev/gemini-api/docs/pricing#free) has a **Free Tier** with generous limits, but many tools work exclusively with the OpenAI API.

This project provides a **personal OpenAI-compatible endpoint for free**.

---

## 🚀 Serverless?

Although it runs in the cloud, it does not require server maintenance.
It can be easily deployed to various providers for free
(with generous limits suitable for personal use).

> [!TIP]
> Running the proxy endpoint locally is also an [option](#serve-locally---with-node-deno-bun)!

---

## 🏁 Quick Start

You will need a personal Google [API key](https://aistudio.google.com/app/api-keys).

> [!IMPORTANT]
> Even if you are located outside of the [supported regions](https://ai.google.dev/gemini-api/docs/available-regions#available_regions),
> it is still possible to acquire one using a VPN.

---

## 📦 Deployment

### Vercel

 [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Yeshenyue11/gemini&repository-name=my-openai-gemini)

```bash
vercel deploy    # Deploy
vercel dev       # Local development
```

### Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/Yeshenyue11/gemini)

```bash
netlify deploy   # Deploy
netlify dev      # Local development
```

Two API bases:
- `/v1` - Functions
- `/edge/v1` - Edge Functions

### Cloudflare Workers

[![Deploy to Cloudflare Workers](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/Yeshenyue11/gemini)

```bash
wrangler deploy  # Deploy
wrangler dev     # Local development
```

### Local Deployment

```bash
npm install          # Node only
npm run start        # Node
npm run start:deno   # Deno
npm run start:bun    # Bun
```

#### Dev Mode (watch changes)

```bash
npm install --include=dev
npm run dev / npm run dev:deno / npm run dev:bun
```

---

## 📖 Usage

After deployment, use your API address in this format:

```
https://your-deployed-url.vercel.app/v1
```

Set the environment variable:
```sh
OPENAI_BASE_URL="https://your-deployed-url.vercel.app/v1"
```

> [!NOTE]
> Not all software tools allow overriding the OpenAI endpoint.

---

## 🤖 Models

Requests use the specified [model] if its name starts with "gemini-", "gemma-", or "models/".

**Defaults:**
- `chat/completions`: `gemini-flash-latest`
- `embeddings`: `gemini-embedding-001`

[model]: https://ai.google.dev/gemini-api/docs/models

---

## 🛠️ Built-in Tools

To use **web search**, append `:search` to the model name (e.g., `gemini-2.5-flash:search`).

---

## 🎨 Media Support

- ✅ Vision input
- ✅ Audio input
- ✅ Inline data support

---

## ⚙️ Supported Endpoints

- ✅ `chat/completions`
- ✅ `embeddings`
- ✅ `models`

---

<div align="center">

### ⭐ Star this repo if it helps you!

Made with ❤️ by [Yeshenyue11](https://github.com/Yeshenyue11)

</div>
