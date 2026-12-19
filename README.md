<<<<<<< HEAD
# Library Book Search: MCP App

A campus library tool built on the **Model Context Protocol (MCP)**. Students ask an LLM host (such as Claude) to find books, read descriptions, and save titles to a shared reading list. Results appear in an interactive view inside the chat.

- **Problem:** finding a book and remembering it for later is slow across catalogues and chat.
- **Solution:** an MCP server exposes four tools, a reading-list resource and an interactive UI resource. Search and details results render in an MCP Apps view (`ui://`).
- **Data:** live search and metadata from the public [Open Library API](https://openlibrary.org/developers/api).

Project planning, architecture, testing and viva material live in [`docs/`](docs/). The rubric-to-evidence map is in [`docs/RUBRIC_MAPPING.md`](docs/RUBRIC_MAPPING.md).

Download [the project source](library-mcp-app-source.zip) and extract it to run the app.

---

## Features

| Capability | Type | Access |
|---|---|---|
| `search_books`: search Open Library by title, author or topic | Tool, with UI | Public, read-only, rate limited |
| `get_book_details`: description and subjects for one work | Tool, with UI | Public, read-only |
| `get_reading_list`: show the saved books, newest first | Tool, with UI | Public, read-only |
| `add_to_reading_list`: save a book to the shared list | Tool | **API key required** |
| `library://reading-list`: the saved list as JSON | Resource | Read-only |
| `ui://library/books.html`: interactive search and details view | UI resource | Served to the host |

The project uses four MCP tools, a reading-list resource, and an interactive MCP Apps resource. The embedded host uses stdio and the standalone browser app uses local Streamable HTTP.

## Architecture at a glance

```mermaid
flowchart LR
  U[Student] --> H[Host: Claude / VS Code]
  subgraph Host
    LLM[LLM]
    V[Sandboxed view<br/>ui://library/books.html]
  end
  H -- "JSON-RPC over stdio" --> S[MCP server<br/>library-mcp-app]
  S --> OL[(Open Library API)]
  S --> FS[(reading-list.json)]
  V -- "callServerTool via host" --> S
```

Full details, sequence diagrams and design decisions are in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## Web application (recommended)

A full interactive app that runs in any browser. It is served by the same server and uses the same MCP tools.

```bash
npm install
npm run build
LIBRARY_API_KEY=your-librarian-key npm run web     # then open http://localhost:3000
```

Set `PORT` to change the port. The server listens on 127.0.0.1 only and refuses any other host address.

What the page does:

- **Search:** search box with a result-count selector, Enter to search, `/` to focus the box, recent searches, clear results, and sort by relevance, newest or title. Skeleton cards show while results load.
- **Result cards:** cover image (hidden if unavailable), authors, year and edition count, with **Details** and **Save to list** buttons. Saved books show "Saved ✓".
- **Details dialog:** description and subject tags, a link to the book on Open Library, and a Save button. Escape or the backdrop closes it.
- **Reading list tab:** filter by title or author, sort by title or saved date, a count badge, Refresh, and an Open Library link per book.
- **Export:** CSV (with formula-injection protection) and JSON of the current filtered list.
- **Librarian key panel:** the key is kept in this tab's memory only, with show/hide and a Clear button. Saving without a key explains what to do.
- **Connection:** the header shows online or offline status with a Retry button. Errors appear as messages and toasts.

Security notes for the web mode: loopback-only binding, Host and Origin checks against DNS rebinding, a 64 KB request limit, a Content-Security-Policy on the page, and a stateless MCP endpoint (no session ids).

## Quick start

Requirements: **Node.js 20+** (tested on 22).

```bash
npm install
npm run build          # bundles the UI, then compiles the server to dist/
npm test               # 35 unit and end-to-end tests
npm run test:ui        # browser test of the interactive view (see "Testing")
```

Try it with the MCP Inspector (a browser UI for calling tools by hand):

```bash
npm run inspect
```

Then, in the Inspector's left sidebar, open **Environment Variables** and add `LIBRARY_API_KEY` (and optionally `LIBRARY_DATA_DIR`). Click **Connect** again. The Inspector starts the server with only the variables you list there, so a key exported in your shell does not reach it. Fill in `api_key` in the tool form to save books.

### Connect to a host

Add the server to your MCP host configuration. For Claude Desktop, edit `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "library": {
      "command": "node",
      "args": ["/ABSOLUTE/PATH/TO/library-mcp-app/dist/index.js"],
      "env": {
        "LIBRARY_API_KEY": "paste-the-librarian-key-here",
        "LIBRARY_DATA_DIR": "/ABSOLUTE/PATH/TO/library-mcp-app/data"
      }
    }
  }
}
```

### The interactive view

The view has three areas:

- **Search:** search box, recent searches, sort (relevance, newest, title A–Z), result cards with cover, authors, year and edition count. Each card has **Details** and **Save to list**. A saved book shows **Saved ✓**.
- **Details:** description and subjects for one book, opened in place. Press Escape or Close to dismiss.
- **Reading list:** the saved books, newest first, with a Refresh button and a count badge on the tab.

The librarian key is entered once in a collapsible box and kept only in memory. Results that the model produces through a tool call appear in the view automatically, so the chat and the view stay in step.

Restart the host, then ask: *"Find me books about distributed systems and save the second one."* The LLM calls `search_books`, the results render in the view, and the save goes through `add_to_reading_list` after the key is supplied.

---

## Terminal assistant (`groq-client/`)

A second client that uses an LLM (Groq) to drive the same MCP server from a terminal. It converts the server's tool list into LLM tool definitions, so the model decides when to search, look up details, or save. It is the "LLM-driven tool use" part of the rubric.

```bash
cd groq-client && npm install
GROQ_API_KEY=your-groq-key LIBRARY_API_KEY=your-librarian-key node index.js
```

Design points:

- **The library key never reaches the model.** `add_to_reading_list` has `api_key` removed from the schema the model sees, and the client adds the key itself when it calls the tool.
- **Every tool call gets an answer.** A malformed argument string becomes a tool error the model can read, so the conversation stays valid for the next request.
- **Bounded loop.** At most eight rounds of tool calls per question.

## Configuration

All configuration comes from environment variables. See [`.env.example`](.env.example).

| Variable | Default | Purpose |
|---|---|---|
| `LIBRARY_API_KEY` | *(unset)* | Unlocks `add_to_reading_list`. If unset, writes are disabled. |
| `LIBRARY_DATA_DIR` | `./data` | Folder for `reading-list.json` |
| `OPEN_LIBRARY_BASE_URL` | `https://openlibrary.org` | Must be https (http is allowed only for localhost) |
| `LIBRARY_REQUEST_TIMEOUT_MS` | `8000` | Upstream timeout, 500 to 60000 |

Never commit `.env` or put real keys in the repository. `.gitignore` already excludes `.env`, `data/` and `dist/`.

---

## Security

| Concern | Control | Where |
|---|---|---|
| Malformed or hostile input | Zod schemas: length limits, character allow-list, work-key format | `src/validation.ts` |
| Unauthorised writes | API key compared with SHA-256 digests and `timingSafeEqual`; writes disabled when no key is set | `src/auth.ts`, `src/server.ts` |
| Secrets in code | Key read from environment only; never logged or echoed back | `src/config.ts` |
| Abuse of upstream API | Per-process search rate limit (30 per minute) | `src/auth.ts` |
| Hanging upstream calls | Abort signal timeout on every request | `src/openLibrary.ts` |
| Oversized or malformed upstream data | Response size cap, JSON shape checks, field truncation | `src/openLibrary.ts` |
| Corrupt or concurrent storage | Serialised writes, temp file then atomic rename, corrupt file reported not overwritten | `src/store.ts` |
| XSS in the view | Server text written with `textContent`, never `innerHTML` | `src/ui/app.ts` |
| Plain-text transport risk | Remote (HTTP) transport is out of scope; stdio runs locally under the user's account | `docs/ARCHITECTURE.md` |

**Known limitations:** the API key is a shared secret held by the host configuration, not per-user OAuth. The reading list is a single shared file. Both are reasonable for a campus pilot and are listed as next steps in `docs/PROJECT_PLAN.md`.

---

## Project layout

```
src/
  index.ts          stdio entry point (logs to stderr only)
  server.ts         tools, resources and the ui:// view registration
  openLibrary.ts    Open Library client with timeouts and typed errors
  store.ts          reading-list persistence (atomic writes, queued)
  validation.ts     input schemas (zod)
  auth.ts           API-key check and rate limiter
  config.ts         environment configuration
  ui/app.ts         view logic (runs in the sandboxed iframe)
ui/template.html    view markup and styles
scripts/build-ui.mjs  bundles the view into one self-contained HTML file
groq-client/        terminal assistant: Groq LLM driving the MCP tools
src/http.ts         HTTP host: serves the web page and the /mcp endpoint (stateless Streamable HTTP)
src/http-index.ts   web server entry point (`npm run web`)
src/web/app.ts      web application: MCP client over HTTP, all page features
web/template.html   web page markup and styles
test/               unit, HTTP and end-to-end tests; test/ui/ holds the browser tests
test/ui/            mock host and browser test for the view
docs/               planning, architecture, testing, rubric map, viva prep
```

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Run the server from TypeScript source with `tsx` |
| `npm run build` | Build the UI bundle, then compile the server |
| `npm start` | Run the compiled server (stdio) |
| `npm test` | Run all tests with the Node test runner |
| `npm run typecheck` | Type-check server and UI code |
| `npm run inspect` | Open the MCP Inspector against the built server |
| `npm run web` | Start the web application on http://localhost:3000 |
| `npm run dev:web` | Same, from TypeScript source |
| `npm run test:ui` | Browser test of the chat-host view through a mock host (needs Playwright) |
| `npm run test:web` | End-to-end browser test of the web application against the real HTTP server (needs Playwright) |

### Testing

- `npm test`: 35 tests. Unit tests for validation, the Open Library client, auth, config and the store. An end-to-end test that runs a real MCP client against the server over an in-memory transport, with only the Open Library HTTP calls faked.
- `npm test` also covers the HTTP layer: routes, the 64 KB limit, 415/405/413 responses, and Host and Origin rejection.
- `npm run test:web`: starts a fixture Open Library and the built web server on a random port, then runs 29 checks in Chromium covering every page feature, CSV and JSON exports, the 390 px layout, CSP and console errors, and the offline state.
- `npm run test:ui`: opens the built view in Chromium inside `test/ui/mock-host.html`. The mock host performs the same `ui/initialize` handshake a real host does, answers tool calls with fixture data, and pushes results. It checks search, save (with and without a key), details, sorting, the reading-list tab, model-pushed results, and phone-width layout. It needs `npm i -D playwright` and a Chromium build. Set `CHROME_PATH` to an installed Chromium if Playwright's own download is unavailable.

The mock host is a stand-in. The final check is a run inside your chosen host (see `docs/TESTING.md`, tests M13 to M15).

---

## Limitations and next steps

- Open Library covers books well but not every local holding. A future version would query the university catalogue (for example through its API) and show availability.
- The view is verified in a browser through a mock host and in the protocol tests. Final checks should be done inside the target host (Claude Desktop or VS Code).
- Cover images load from `covers.openlibrary.org`. A host may block that domain, in which case the view hides the image and keeps the text.
- Next security step: per-user OAuth instead of a shared key, and an HTTP transport with a bearer token for remote deployment.

## Licence

MIT. See `package.json`.
=======
# library-management
MCP server for library book search using Open Library API. Includes tools, resources, interactive UI (MCP Apps), and a standalone web app
>>>>>>> 97ffeadfc249b7406d86a5444fbc3f4cbcd061e7
