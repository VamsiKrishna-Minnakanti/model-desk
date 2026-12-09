<!-- Modified for Model Desk. -->

# Model Desk

Model Desk is a workspace for chatting with AI models through Vercel AI Gateway. It supports streaming replies, saved conversations, and a local demo mode with canned replies.

## Run locally

1. Install Node.js and the pnpm version pinned in `package.json`.
2. Copy `.env.example` to `.env.local`. Set `POSTGRES_URL` to your PostgreSQL connection string and generate `AUTH_SECRET` with `openssl rand -base64 32`.
3. Set `AI_GATEWAY_API_KEY` for live replies. To try canned replies without a Gateway key, set `PLAYWRIGHT=true` instead. Remove that setting when switching to live replies.
4. Install dependencies, apply migrations, and start the development server.

```sh
pnpm install
pnpm db:migrate
pnpm dev --hostname 127.0.0.1
```

Open [localhost:3000](http://127.0.0.1:3000). Set `BLOB_READ_WRITE_TOKEN` for image uploads and `REDIS_URL` for features that use Redis. Keep `.env.local` out of Git.

## Attribution and license

Model Desk is based on [Vercel Chatbot](https://github.com/vercel/chatbot). See the [original copyright notice](VERCEL-LICENSE.txt), the [full Apache 2.0 license](LICENSE), and the [modification notice](NOTICE).
