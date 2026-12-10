# GPT-4 & LangChain - Create a ChatGPT Chatbot for Your PDF Docs

## What We Cannot Say

- `certifies_zero_unknowns: false`
- **Fork provenance and non-audit boundary:** This repository (`Atlas3DSS/gpt4-pdf-chatbot-langchain`) is a March 2023 fork of [`mayooear/ai-pdf-chatbot-langchain`](https://github.com/mayooear/ai-pdf-chatbot-langchain) (originally `gpt4-pdf-chatbot-langchain`, authored by `Mayooear`; archived upstream and 56 commits ahead of this snapshot as of 2026-12-09). All non-README code and assets match upstream commit `b4c88e1bbde2951d1a490698eb76951bc1c5ef8d` (`0` non-README code commits ahead of `b4c88e1bbde2951d1a490698eb76951bc1c5ef8d`); the sole Atlas3DSS addition is this README-only epistemic header. Atlas3DSS did not author the application code and has not audited, executed, or reproduced any upstream setup, ingestion, runtime, or chatbot quality claims.
- **Stale dependencies and external API drift:** We cannot say whether `pnpm install`, `pnpm run build`, `pnpm run ingest`, or `pnpm run dev` currently succeed on Node `>=18`. `package.json` pins March 2023 packages (`langchain@0.0.41`, `@pinecone-database/pinecone@^0.0.10`, `next@13.2.3`, `pdf-parse@1.1.1`, `react@18.2.0`, `typescript@^4.9.5`) and calls legacy interfaces (`PineconeClient().init({ environment, apiKey })`, environment-based Pinecone indexes, LangChain `OpenAIChat` / `ChatVectorDBQAChain`, unconfigured `OpenAIEmbeddings()` assuming 1536-dim vectors, and `gpt-4` access). Compatibility with current OpenAI, Pinecone, and Node runtimes is unverified, and `utils/makechain.ts` omits an explicit `modelName` on its `questionGenerator` `OpenAIChat` instance.
- **No tests, benchmarks, or grounding guarantees:** This repository contains zero automated test files, no `test` script in `package.json`, no CI workflows, and no retrieval recall, answer accuracy, hallucination, latency, or API cost measurements. Prompt text in `utils/makechain.ts` (`QA_PROMPT`) does not guarantee refusal of out-of-context queries or prevent fabricated hyperlinks, and behavior on PDFs larger than the bundled 56-page sample (`docs/MorseVsFrederick.pdf`) is unmeasured.
- **Security, privacy, and repository metadata limits:** We cannot endorse this application for production or sensitive documents. `pages/api/chat.ts` has no authentication, rate limiting, HTTP method check, or input-size cap, writes full responses and errors to `console.log`, and sends PDF text and user prompts to external OpenAI and Pinecone APIs. No dependency vulnerability audit has been performed. At `b4c88e1bbde2951d1a490698eb76951bc1c5ef8d`, no standalone `LICENSE` file exists in this fork (although `package.json` declares `"license": "MIT"`), `.env.example` retains an unrelated Supabase comment above the `PINECONE_*` variables, and `package.json` contains a duplicate `"engines"` key.

## What We Can Falsify

| Statement | Binary kill condition | Status |
|---|---|---|
| All non-README code and assets in this fork match upstream `mayooear/ai-pdf-chatbot-langchain` commit `b4c88e1bbde2951d1a490698eb76951bc1c5ef8d` (`0` non-README code commits ahead of `b4c88e1bbde2951d1a490698eb76951bc1c5ef8d`); the sole Atlas3DSS addition is this README-only epistemic header. | `git diff --name-only b4c88e1bbde2951d1a490698eb76951bc1c5ef8d HEAD -- ':!README.md'` outputs any path. | `not yet falsified` |
| The bundled example PDF `docs/MorseVsFrederick.pdf` has 56 pages, consistent with the upstream README note `(56 pages used in this example)`. | Counting page objects in `docs/MorseVsFrederick.pdf` (currently 56 `/Type /Page` entries in the 291,943-byte file) yields any value other than 56. | `not yet falsified` |
| Static ingestion and QA code at `b4c88e1bbde2951d1a490698eb76951bc1c5ef8d` uses `CustomPDFLoader` (`pdf-parse@1.1.1`), `RecursiveCharacterTextSplitter` (`chunkSize: 1000`, `chunkOverlap: 200`), 50-document Pinecone upserts (`config/pinecone.ts` default namespace `'pdf-test'`), and `ChatVectorDBQAChain` with `OpenAIChat` (`modelName: 'gpt-4'`, `temperature: 0`, `k: 2`, `returnSourceDocuments: true`). | Reading `scripts/ingest-data.ts`, `config/pinecone.ts`, `utils/customPDFLoader.ts`, `utils/makechain.ts`, or `package.json` contradicts any of these values. | `not yet falsified` |
| Upstream README's statement that the visual guide resides in a `visual guide` folder (with a space). | Listing the repository root at `b4c88e1bbde2951d1a490698eb76951bc1c5ef8d` finds no `visual guide` directory; the file is stored at `visual-guide/gpt-langchain-pdf.png`. | `falsified` |
| `pnpm install`, `pnpm run type-check`, `pnpm run lint`, `pnpm run build`, `pnpm run ingest`, and `pnpm run dev` succeed on a current Node `>=18` runtime against live OpenAI and Pinecone APIs using the pinned March 2023 dependencies. | Running those commands with valid OpenAI and Pinecone credentials exits non-zero or fails against current endpoints. | `untested` |
| `QA_PROMPT` in `utils/makechain.ts` prevents fabricated hyperlinks or out-of-context answers across arbitrary PDFs. | Querying `/api/chat` with an out-of-context or adversarial prompt yields a fabricated hyperlink or an answer unsupported by the `k: 2` retrieved chunks. | `untested` |

## What We Cannot Falsify

*Normative, archival, design, scope, and licensing choices below are chosen human commitments and carry zero weight inside formal or empirical verdicts.*

- **Historical fork retention:** Keeping this fork pinned to upstream commit `b4c88e1bbde2951d1a490698eb76951bc1c5ef8d` rather than syncing subsequent commits from archived upstream `mayooear/ai-pdf-chatbot-langchain` (56 commits ahead as of 2026-12-09) or migrating to newer LangChain/Pinecone SDKs.
- **Upstream stack and UX defaults:** Upstream's choice of Next.js, TypeScript, Tailwind CSS, `pnpm`, LangChain, OpenAI, Pinecone, SSE streaming (`pages/api/chat.ts`), `k: 2` retrieved chunks, and `chunkSize: 1000` / `chunkOverlap: 200` splitting parameters.
- **Attribution and licensing posture:** Preserving upstream attribution (`Mayooear` / `mayooear/ai-pdf-chatbot-langchain` and upstream's credit to `zahidkhawaja/langchain-chat-nextjs`) and upstream documentation verbatim below, and respecting the `"license": "MIT"` metadata in `package.json` while noting the missing standalone `LICENSE` file in this snapshot.
- **Maintenance scope:** Atlas3DSS's choice not to provide issue triage, security updates, or active maintenance on this archival fork.

---

> **Upstream README (preserved verbatim from `mayooear/ai-pdf-chatbot-langchain` @ `b4c88e1bbde2951d1a490698eb76951bc1c5ef8d`):**

Use the new GPT-4 api to build a chatGPT chatbot for Large PDF docs (56 pages used in this example).

Tech stack used includes LangChain, Pinecone, Typescript, Openai, and Next.js. LangChain is a framework that makes it easier to build scalable AI/LLM apps and chatbots. Pinecone is a vectorstore for storing embeddings and your PDF in text to later retrieve similar docs.

[Tutorial video](https://www.youtube.com/watch?v=ih9PBGVVOO4)

[Get in touch via twitter if you have questions](https://twitter.com/mayowaoshin)

The visual guide of this repo and tutorial is in the `visual guide` folder.

**If you run into errors, please review the troubleshooting section further down this page.**

## Development

1. Clone the repo

```
git clone [github https url]
```

2. Install packages

```
pnpm install
```

3. Set up your `.env` file

- Copy `.env.example` into `.env`
  Your `.env` file should look like this:

```
OPENAI_API_KEY=

PINECONE_API_KEY=
PINECONE_ENVIRONMENT=

PINECONE_INDEX_NAME=

```

- Visit [openai](https://help.openai.com/en/articles/4936850-where-do-i-find-my-secret-api-key) to retrieve API keys and insert into your `.env` file.
- Visit [pinecone](https://pinecone.io/) to create and retrieve your API keys, and also retrieve your environment and index name from the dashboard.

4. In the `config` folder, replace the `PINECONE_NAME_SPACE` with a `namespace` where you'd like to store your embeddings on Pinecone when you run `pnpm run ingest`. This namespace will later be used for queries and retrieval.

5. In `utils/makechain.ts` chain change the `QA_PROMPT` for your own usecase. Change `modelName` in `new OpenAIChat` to `gpt-3.5-turbo`, if you don't have access to `gpt-4`. Please verify outside this repo that you have access to `gpt-4`, otherwise the application will not work with it.

## Convert your PDF to embeddings

1. In `docs` folder replace the pdf with your own pdf doc.

2. In `scripts/ingest-data.ts` replace `filePath` with `docs/{yourdocname}.pdf`

3. Run the script `pnpm run ingest` to 'ingest' and embed your docs

4. Check Pinecone dashboard to verify your namespace and vectors have been added.

## Run the app

Once you've verified that the embeddings and content have been successfully added to your Pinecone, you can run the app `pnpm run dev` to launch the local dev environment, and then type a question in the chat interface.

## Troubleshooting

In general, keep an eye out in the `issues` and `discussions` section of this repo for solutions.

**General errors**

- Make sure you're running the latest Node version. Run `node -v`
- Make sure you're using the same versions of LangChain and Pinecone as this repo.
- Check that you've created an `.env` file that contains your valid (and working) API keys, environment and index name.
- If you change `modelName` in `OpenAIChat` note that the correct name of the alternative model is `gpt-3.5-turbo`
- Make sure you have access to `gpt-4` if you decide to use. Test your openAI keys outside the repo and make sure it works and that you have enough API credits.

**Pinecone errors**

- Make sure your pinecone dashboard `environment` and `index` matches the one in the `pinecone.ts` and `.env` files.
- Check that you've set the vector dimensions to `1536`.
- Make sure your pinecone namespace is in lowercase.
- Pinecone indexes of users on the Starter(free) plan are deleted after 7 days of inactivity. To prevent this, send an API request to Pinecone to reset the counter.
- Retry with a new Pinecone index.

If you're stuck after trying all these steps, delete `node_modules`, restart your computer, then `pnpm install` again.

## Credit

Frontend of this repo is inspired by [langchain-chat-nextjs](https://github.com/zahidkhawaja/langchain-chat-nextjs)
