# PopChoice 🍿

PopChoice recommends a movie based on your taste and mood. You answer a few questions, and the app picks the best match from its movie list and explains why.

This repository is my implementation of the PopChoice solo project from [The AI Engineer Path](https://scrimba.com/ai-engineer-path-c02v) on Scrimba. The starter code comes from [this lesson](https://scrimba.com/ai-engineer-path-c02v/~023).

## How it works

The app follows the retrieval-augmented generation (RAG) pattern taught in the course:

1. The movie descriptions are turned into vector embeddings with the OpenAI embeddings API and stored in Supabase (Postgres with the `pgvector` extension).
2. The user's answers are turned into an embedding the same way.
3. A similarity search in Supabase finds the movie that matches the answers best.
4. An OpenAI chat model turns that match into a short, friendly recommendation.

## Tech stack

- [Vite](https://vite.dev/) and vanilla JavaScript
- [OpenAI Node SDK](https://github.com/openai/openai-node) (v4) for embeddings and chat completions
- [Supabase](https://supabase.com/) with [pgvector](https://github.com/pgvector/pgvector) as the vector store

## Project structure

| File                                  | Purpose                                         |
| ------------------------------------- | ----------------------------------------------- |
| `index.html`, `index.css`, `index.js` | UI and app entry point                          |
| `config.js`                           | Sets up the OpenAI and Supabase clients         |
| `content.js`                          | Movie data: title, release year and description |
| `movies.txt`                          | Movie descriptions as plain text                |
| `vite.config.js`                      | Vite configuration                              |

## Getting started

You need:

- Node.js 20.19+ or 22.12+
- An [OpenAI API key](https://platform.openai.com/api-keys)
- A Supabase project with the `vector` extension enabled

Install the dependencies and start the dev server:

```bash
npm install
npm start
```

| Script                      | What it does                        |
| --------------------------- | ----------------------------------- |
| `npm start` / `npm run dev` | Starts the Vite dev server          |
| `npm run build`             | Builds the app into `dist/`         |
| `npm run preview`           | Serves the production build locally |

### Environment variables

| Variable           | Description                          |
| ------------------ | ------------------------------------ |
| `OPENAI_API_KEY`   | Your OpenAI API key                  |
| `SUPABASE_URL`     | The URL of your Supabase project     |
| `SUPABASE_API_KEY` | The API key of your Supabase project |

`config.js` reads these values from `process.env`, which the Scrimba editor provides. Vite does not expose `process.env` to browser code, so to run the app locally you have to pass the values to the client yourself, for example with `define` in `vite.config.js` or by switching to `import.meta.env.VITE_*` variables.

> [!WARNING]
> The OpenAI client runs in the browser (`dangerouslyAllowBrowser: true`), so the API keys end up in the client bundle. That is fine for learning, but before you deploy the app, move the API calls to a backend or serverless function. On the client, use only the Supabase `anon` key together with row-level security, never the `service_role` key.

## Credits

The project idea, the starter code and the movie data come from [Scrimba](https://scrimba.com/) and its [AI Engineer Path](https://scrimba.com/ai-engineer-path-c02v).
