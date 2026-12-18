# Vivero · Architecture and operation

**Private version v26 · 15 December 2026 · Commit `2bcce78`**

[User guide](user-guide.md) · Development plan (`plan-desarrollo-v22.md`) · Project instructions (`AGENTS.md`)

Vivero organises ideas, tasks and projects for one person. The web interface and authenticated MCP clients work with the same records. A second service collects external contributions so you can review them before adding them. This separation means that anyone who only needs to submit content can do so without access to the catalogue.

## 1. Components and access boundaries

```text
Browser or PWA ── /api ────────┐
MCP clients ───── /mcp ────────┼── Private Vivero ───── Vivero D1
Local submission ─ /api/buffer ┘         │
                                         │ POST /sync
                                         ▼
External sender ── /api/buffer ─── Recepción ────────── Recepción D1
```

| Component | Reference revision | Role |
|---|---|---|
| Vivero (`worker/index.js`) | `2bcce78` | Serves the interface, processes private operations and exposes MCP. |
| Recepción (`recepcion/worker/index.js`) | `dbaa5a8` | Validates external submissions and responds to synchronisation requests from Vivero. |
| Maqueta (`maqueta/dist/index.html`) | `d8cc61b` | Standalone visual prototype with private examples. It plays no part in running the application. |

Each component has its own Git history. The two Workers are deployed separately. Both receive a database through `env.DB`, but each has its own tables and migrations. They share the synchronisation secret `RELAY_SECRET`. The `gateway` constant in `intake.js` identifies the receiver.

Sites controls access to the private site and provides the user’s identity. Vivero trusts this layer. The local preview simulates the identity and listens only on the loopback interface. Moving the service to another host would first require equivalent controls for the web interface, API and MCP.

## 2. Code organisation

The table refers to the `worker/` directory in the v26 checkout (`README.md`). The `vivero/` directory alongside these documents is still at v24 (`ff02bcf`). To reproduce the deployed version, use commit `2bcce78`.

| Module | Responsibility and entry point |
|---|---|
| `index.js` | `fetch` receives HTTP requests, `rpc` interprets MCP, `via` dispatches operations and `run` executes the shared logic. Handles records, the catalogue, research and ingestion from the private inbox. |
| `page.js` | `createPage` generates the HTML and browser script. Coordinates loading, navigation, tags, the buffer, materials, imports and the local queue. |
| `board.js` | `render` applies filters, calculates counts, generates cards and sets up interactions with columns. |
| `editor.js` | `edit` opens the record, tracks unsaved changes and prepares it for saving. |
| `intake.js` | Normalises submissions, calculates fingerprints, handles direct receipt and communicates with the receiver. |
| `materials.js` | Reads, writes and deletes notes and files. `chunk` splits long texts. |
| `events.js` | Handles subscriptions, destination verification, signing, event delivery and retries. |
| `markdown.js` | `parse` and `renderMarkdown` provide a common interchange format for the web interface and MCP. |
| `reader.js` | `openReader` coordinates reading the attachment, formatting, downloading and returning to the materials dialogue. |
| `vendor.js` | Contains the two viewer modules and their licences. Regenerate it with vendor-reader.mjs (`scripts/vendor-reader.mjs`). |
| `assets.js` | Icons, service worker and minimal offline capture page. |

**Two runtime environments.** The Worker generates the page and uses `toString()` to send the code for several functions to the browser. This allows `render`, `edit` and `openReader` to use the state and controls defined on the page. When extracting a function, check that its dependencies are also available in the browser. Importing it into the Worker alone does not make them available there.

The bundler (`scripts/bundle.mjs`) inserts local modules into a single ESM file. `index.js` declares them in dependency order. The process checks imported names and final exports. For example, `intake.js` must precede `events.js`. Avoid name clashes in the resulting file. Each Worker retains its own implementations of intake and event delivery so that neither depends on files from the other repository.

## 3. Data and consistency

| Data | Storage | Controls |
|---|---|---|
| Ideas, tasks and projects | `ideas` stores JSON, ID, revision and last update. | Editing requires the current revision. `proyecto` refers to a record of type Proyecto (Project). |
| Tags | `etiquetas`, `catalogo_v18` and links in each record’s JSON. The `asignaciones` view exposes these links. | Global changes require the catalogue version. Adding or removing links requires the record revision. |
| Notes and Markdown | `materiales`, linked by record ID. | Each item has its own revision. Deleting or editing it requires checks on its identity and revision. |
| Entries and senders | `buzon` and `emisores` in each service. | Submission ID, content fingerprint and transfer status. Sender keys are checked by fingerprint. |
| Events | `epi_sub` and `epi_queue`. Vivero also records `epi_status`. | Subscription expiry, attempts and next delivery. |
| Pending captures | Browser `localStorage`, using `vivero-out-…` keys. | Capture identifier and explicit duplicate resolution. |

Apply the migrations for Vivero (`drizzle`) and Recepción (`recepcion/drizzle`) separately and in order. When handling API or MCP requests, `migrate` prepares the catalogue as needed. Legacy scope names remain supported. ‘Sin clasificar’ (Unclassified) means there is no tag. The table from migration 0010 remains for compatibility and plays no part in current authorisation.

An operation that changes several rows uses batches and version checks when it needs to keep them consistent. If a revision becomes outdated, the client must read the current version and reconcile the changes. Automatically repeating a write with the new revision could overwrite an edit made in another session.

## 4. How a record moves through Vivero

1. The interface sends an action to `/api`. An MCP client calls a tool through `/mcp`. Both routes converge on the Worker’s logic.
2. When creating a record in the usual way, `captureId` converts the original text to lower case, removes diacritics and collapses whitespace. If the result is empty, it uses the title. If there is a project, it appends `|` and the project ID. The identifier consists of the prefix `v-` followed by the first 32 hexadecimal characters of the SHA-256 hash. The calculation excludes type and tags.
3. Editing preserves the ID and checks the revision. A project cannot depend on another project. To convert a project to another type, first unlink its records. Only ideas can have the status Descartada (Discarded).
4. The interface updates its collection and redraws the view. Each time it runs, it builds a project index and counts records, excluding projects and archived or discarded records. Tag counts include archived records.
5. Text search normalises the text and scans the records. In MCP, `buscar_ideas` returns up to 60 results and `listar_fichas` lets you browse the catalogue in pages of up to 40. If the version changes during listing or export, reading starts again.

**Menu and version (v25).** In `board.js`, Descartadas (Discarded) ends the list of views. In `page.js`, Búfer externo (External buffer) comes immediately afterwards, outside the collapsible sections. The Proyectos (Projects) and Etiquetas (Tags) buttons update `aria-expanded` and the corresponding group’s `hidden` attribute. The `vivero.fold.projectGroup` and `vivero.fold.areas` keys in `localStorage` store the collapsed state for each browser without changing filters or records. Without storage, collapsing sections still works for the duration of the session.

The menu footer and offline capture page get their version from `appVersion` in `index.js`. Before building a release, update that constant and check that it matches the version saved in Sites. The footer identifies the code currently loaded, even if the device has an older copy.

**Offline capture.** If a quick submission fails, the page can keep it on the device. If navigation fails and the service worker is available, a minimal capture page appears. `syncQueue` retries when the connection returns or you return to the application. Reusing the submission identifier makes it possible to recognise a capture already saved. If another capture matches the text and project, the new one remains pending for review. The server database contains no captures that have yet to be sent.

## 5. External buffer and failure recovery

The sender submits JSON to `POST /api/buffer` with `X-Vivero-Key` and `Idempotency-Key`. The external key belongs to Recepción and the local key to the private site. The server validates the type, title, text and filename, calculates the ID from the sender and submission key, and generates a SHA-256 fingerprint of the normalised content. Repeating an identical submission returns the same receipt. Changing the content while reusing the key causes a conflict.

| Operation | Effect |
|---|---|
| `consultar_buffer` | Combines local and external summaries without transferring entries. If the external query fails, it may return `completo=false`. |
| `leer_buffer` | Reads a specific local or external entry in chunks. |
| `listar_buffer` | Can transfer up to three batches of four entries. The web interface uses this operation when you open the buffer. |
| `incorporar_buffer` | Ensures a private copy of the selected entry exists, then creates a record or adds material to an existing one. |
| `eliminar_buffer` | Discards pending content after checking the entry’s identity. Retains materials already added. |

**Transfer.** Vivero verifies the fingerprint and normalised representation, saves the local copy and checks it before acknowledging receipt to the receiver. In the private inbox, `external_import` is `0` for local entries, `1` for a copy awaiting acknowledgement and `2` once acknowledgement is recorded. If communication fails, you can retry without creating another record.

**Ingestion.** The previous acknowledgement allows the remote content to be cleared. The decision to add it to a record remains pending in Vivero. `ingest` uses identifiers derived from the receipt, verifies the record and saved material and only then clears the pending text. Attaching material requires a record and its revision. Notes and proposals require an existing destination. If verification fails, review the destination before retrying.

## 6. MCP, research and events

Version 26 exposes 35 tools. The table groups their exact names to help you find the right operation. Use `tools/list` to check the current argument contract.

| Area | Tools |
|---|---|
| Records | `buscar_ideas`, `guardar_idea`, `actualizar_idea`, `listar_fichas` |
| Tags | `listar_etiquetas`, `crear_etiqueta`, `editar_etiqueta`, `eliminar_etiqueta`, `fusionar_etiquetas`, `asignar_etiquetas`, `retirar_etiquetas`, `buscar_por_etiquetas` |
| Legacy scope support | `listar_ambitos`, `crear_ambito`, `renombrar_ambito`, `eliminar_ambito` |
| Materials | `listar_materiales`, `leer_material`, `agregar_nota`, `adjuntar_markdown`, `editar_material`, `eliminar_material` |
| Buffer | `depositar_buffer`, `consultar_buffer`, `listar_buffer`, `leer_buffer`, `incorporar_buffer`, `eliminar_buffer` |
| Senders | `listar_emisores`, `revocar_emisor` |
| Research and events | `cola_investigacion`, `entregar_investigacion`, `estado_eventos` |
| Data exchange | `exportar_markdown`, `importar_markdown` |

The authenticated owner’s account has full control over tags, including when Epi uses that account. Global deletion preserves records and materials. The catalogue version remains mandatory where applicable. See VIV-001 (`README.md`).

A record with the status **En investigación** (Under investigation) and a complete objective and completion criterion can enter the queue. Closing or archiving a project pauses research on its records. `entregar_investigacion` checks the revision, requires findings and sources and saves an item of material together with the record update. A progress update leaves the status unchanged. A proposal changes it to **Pendiente de decisión** (Awaiting a decision).

The `buffer.created` and `investigation.ready` events communicate the ID to look up. The client establishes and renews the subscription. Buffer notifications are also replicated in Recepción. The service verifies the destination, encrypts subscription data and signs outgoing messages. `eventWork` processes the queue when requests arrive and manages retries. A notification alone does not establish that the research has been carried out. To investigate, compare `estado_eventos` with `cola_investigacion` or `consultar_buffer`.

### The subscription defines what the Dot does

The event identifies what happened and which record to look up. **The subscription’s persistent configuration in the Dot defines what it should do and what it is authorised to do.** The Dot loads that rule on each run; it need not infer it from chat history or the incoming Markdown. The signature authenticates the notification, but the notification alone does not authorise an action.

- **`buffer.created` · Import.** In operational mode, the Dot checks the receipt and its destination, imports the entry with its complete Markdown and verifies the result. If the destination is unclear, the entry stays pending. Importing an idea does not start research or monitoring.
- **`investigation.ready` · Notification.** It signals that a record is ready; it does not assign the work. **Investigar con Dot (Research with Dot, VIV-043)**, not yet implemented, separates the explicit request from this notification. Its subscription will authorise research on the specified record only and save the findings with their sources. The record will show that research has started only after the Dot acknowledges the request.

The buffer’s operational mode was configured on 18 December 2026, after v26. The saved rule and manual import were verified; the first end-to-end automatic import is still to be verified. The test should start in a session with no chat history, confirm the result in Vivero and replay the same event to check that it creates no duplicate. A research readiness event must not start any work. The subscription is not replaced with polling.

## 7. Data exchange and recovery

The `vivero: 2` format stores metadata, the title, the original capture and the main text. Records are separated by `<!-- vivero -->` on a line of its own between blank lines. The writer escapes lines that could be mistaken for delimiters. Earlier formats remain readable. The web interface imports projects first and maps their IDs when importing dependent records. MCP receives one block per call and lets you supply the new project ID.

Long reads use `desde` and `siguiente` until the latter is `null`. Chunks contain up to 12,000 UTF-16 code units and avoid splitting surrogate pairs. For materials, the web client checks the revision of each chunk.

### Markdown attachment viewer (v26)

1. **Reading.** For materials of class `markdown`, Leer (Read) opens a modal dialogue over Notas y archivos (Notes and files). `readAll` uses `readChunks` and `leer_material` with the revision from the list. Reading stops if the revision changes. The viewer uses the saved text and the download receives the same original.
2. **Formatting and security.** When the viewer opens, the browser requests Marked 18.4.2 and DOMPurify 3.5.1 from the Worker through versioned paths under `/reader/`. Marked escapes HTML, replaces images with their alternative text and restricts links to HTTP and HTTPS. DOMPurify applies a list of permitted tags and attributes before inserting the fragment into the DOM. Links open with `noopener noreferrer`. The site serves the modules itself with private caching. Reading requires no external conversion service.
3. **Returning.** The reading area scrolls independently. The X, Esc and Salir del visor (Exit viewer) close only the top dialogue. The content is cleared, focus returns to the Leer button and the underlying dialogue’s scroll position is restored. A late response is ignored if the viewer has already closed or another document has opened.

The viewer makes no database writes and leaves record import and export unchanged. To update the libraries, follow the regeneration procedure (`README.md#visor-de-adjuntos-markdown`) and change the versioned paths to refresh the cache.

**Scope of recovery.** Markdown makes it easy to exchange records. Recovering the entire service also requires the materials, inbox data and all other persistent data. Changing the code version keeps the current database. It cannot undo deletions or restore an earlier copy of the data.

## 8. Development, testing and private deployment

Using Node.js 24, run this sequence from a working copy of `Vivero-Codex` with `vivero/` at the revision you want to test and `recepcion/` alongside it. The program in the root directory detects the `*test.mjs` files in both components. The final command opens an in-memory preview.

```powershell
node pruebas.mjs
Set-Location vivero
node scripts/preview.mjs
```

Open `http://127.0.0.1:3000/` or use `/mobile` for the 390 × 844 view. Stop the process with Ctrl+C. Restarting the preview clears its data. The SQLite adapter (`scripts/sqlite.mjs`) runs migrations in order and rolls back failed batches.

| Area | Tests to consult |
|---|---|
| Records, projects, editor, Markdown and research | General tests (`test.mjs`) |
| Markdown viewer | Viewer test (`reader-test.mjs`) for formatting, downloading and returning. Also verify actual sanitisation and all three ways of closing the viewer in a browser. |
| Conflicts and catalogue | Tags (`etiquetas-test.mjs`) |
| Intake, fingerprints, retries and rollback | Shared cases (`recepcion-test.mjs`), buffer (`buffer-test.mjs`) and receiver (`recepcion/test.mjs`) |
| Subscriptions and communication between Workers | Events (`events-test.mjs`) with `RECEIVER` set by the program in the root directory |
| Offline capture and synchronisation | PWA (`pwa-test.mjs`) and browser checks |

To check the package, use a **temporary copy of each Worker**. From the root of each copy, run `bash scripts/build.sh` followed by `node scripts/validate-artifact.mjs`. The build replaces `dist`. Do not run it on the mock-up. Before publishing, check the Sites identifier, commit and private audience. Deploy only the authorised component and verify the version, access and MCP.

Version 26 passed all seven test programs in the Vivero repository and package validation. A long attachment containing HTML, links, images, a table and code was checked in the local desktop and 390 × 844 views. All three ways of closing the viewer were verified on desktop with an unsaved draft. The immediate rollback point is v25 (`9189b5e`). Neither v25 nor v26 added migrations or changed MCP contracts.

**Historical v24 trial.** The v23 → v24 → v23 → v24 cycle was verified on a synthetic database with no new migrations. In that trial the rollback point was v23, commit `173c5fa`. If an incident occurs later, first check whether the schema or data have changed since that trial.

## 9. Historical context

On 14 December 2026, three independent histories were recovered from the `main` branch in Sites. Consult Git for subsequent changes. The initial export (`respaldo/LEEME.md`) contains Vivero v19, Recepción v5 and Maqueta v1 without history. Check the deployed version separately in Sites.

Version 21 introduced pending duplicate management and the exchange of projects with their records. Full tag management through MCP has been available since v22. Version 23 consolidated shared functions, counters and tests. Version 24 separated interface and server modules. Version 25 added the version footer and collapsible menu sections and moved the buffer. Version 26 introduced the attachment viewer. The future GitHub edition is being prepared separately, with an independent history, example configuration and an empty initial dataset.

Review of v20 (`revision-v20.md`) · Release log for v21 (`publicacion-v21.md`) · Review of v22 (`revision-codigo-v22.md`)
