# PDF Reader Showcase

**A self-hosted PDF/EPUB reader and library where selected books are encrypted in the browser, so the server never sees their contents.**

Upload books, read them in a
focused reader with highlights, notes and bookmarks, search across the text of
your unencrypted books, and keep it all on your own server with SQLite as the only
datastore. Optional client-side encryption keeps selected books unreadable to the
server itself.

This repository is a cleaned-up public snapshot of a private project built
between April and November 2026. Infrastructure scripts, private data and
deployment details have been removed; the application code is otherwise intact.

## Features

- **Library**: upload PDF and EPUB files (EPUB is converted to PDF with Calibre),
  shelves and categories, metadata editing and enrichment, import of
  public-domain books from Project Gutenberg, Open Library, Google Books and the
  Internet Archive (host allowlist), duplicate detection, trash with restore,
  storage quotas.
- **Reader**: PDF.js rendering with a geometry-normalised text layer, single and
  double page modes, highlights and area notes, freehand drawing, bookmarks,
  in-document search, reflow and RSVP speed-reading modes, OCR (Tesseract.js,
  bundled) for scanned pages, text-to-speech.
- **Search across books**: page text is extracted server-side into SQLite and
  searched per user; extraction runs in a lease-based background queue keyed by
  file revision so stale caches are never served.
- **Study tools**: word library with dictionary/translation lookups, reading
  goals and statistics, research notebooks, cited multi-document AI answers,
  a knowledge graph of linked notes, audio notes with time-linked markers,
  side-by-side compare view.
- **Collaboration**: invite-only registration, reading groups with shared books
  and threaded annotation replies.
- **End-to-end encryption of book contents (optional, per book; title and author stay readable on the server)**: see [Security design](#security-design-optional-per-book-e2e-encryption).
- **Offline-friendly**: PWA with service worker, device sync with checkpoints,
  local IndexedDB stores for decrypted derivatives.
- **Operations**: health endpoint, unencrypted local backups, optional host copies
  and optional encrypted backups to S3-compatible storage, admin panels for users, backups and bug reports.
- **Native client prototypes** (`native/`): SwiftUI/PDFKit (macOS/iOS),
  Kotlin/Compose (Android) and Windows Forms clients against the same API.
- UI in Turkish, English and German.

## Security design: optional per-book E2E encryption

Verified against `lib/crypto.ts`, `app/page.tsx`, `app/login/page.tsx`, `lib/encryptedBookPolicy.ts`:

```mermaid
flowchart LR
  PW[Password] -->|PBKDF2-SHA256, 100k iterations, per-user salt| PK[Password key]
  RC[24-word recovery code] -->|PBKDF2-SHA256| RK[Recovery key]
  VK[Vault key: random AES-256, RAM only] -- wrapped by --> PK
  VK -- wrapped by --> RK
  FEK[Per-book file key: random AES-256] -- wrapped by --> VK
  FEK -->|AES-GCM, random 12-byte IV| ENC[Encrypted file + metadata]
```

- The browser encrypts the book contents and a metadata copy with a per-book
  AES-256-GCM key. The server stores the ciphertext and wrapped keys
  (`wrapped_fek`, `wrapped_vault_key`, `recovery_wrapped_vault_key`), but still
  receives the original filename and stores the title and author in plaintext.
  The unwrapped vault key stays in browser memory for the session
  (`components/VaultContext.tsx`).
- Every key wrap uses its own random 12-byte AES-GCM IV (stored as
  `v2:<iv>:<wrapped>`); keys wrapped by earlier versions with a zero IV can still
  be unwrapped, and newly wrapped keys always use the new format.
- Losing the password is recoverable only with the recovery code.
- For encrypted books the server refuses derived data (page text, previews,
  annotations) and returns `409 ENCRYPTED_BOOK_LOCAL_ONLY`; AI, TTS and export
  are disabled by one central policy, enforced by tests.
- Scope: this protects book contents against the server/operator at rest. It is
  a personal project and has not had an independent security audit.

## Tech stack

| Area | Tools |
| --- | --- |
| App | Next.js 16 (App Router, `proxy.ts`), React 19, TypeScript, Tailwind CSS 4 |
| Data | SQLite via `better-sqlite3`, versioned migrations |
| PDF | `pdfjs-dist`, `react-pdf`, `pdf-lib`, Tesseract.js |
| Server tools | Calibre `ebook-convert`, Ghostscript, Poppler (`pdfimages`) |
| Crypto | WebCrypto (AES-GCM, PBKDF2), HMAC-signed session cookies |
| Tests | Vitest, Testing Library, jsdom; Playwright scripts for reader QA |
| Deploy | Docker (non-root, standalone output), Nginx reverse proxy example |

## Architecture

```text
browser ── proxy.ts (auth gate, rate limit, security headers)
              │
              ├── app/            pages (library, reader, notes, groups, admin…)
              ├── app/api/        69 route handlers; private routes check the session user
              │     └── uploads/  authenticated route for stored files (book ownership check)
              └── lib/            domain logic: db + migrations, auth, crypto,
                                  text extraction/indexer, sync, quotas, backups
SQLite (data/library.db)    files (public/uploads/, never served statically)
```

More detail in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md),
[`docs/DESIGN_SYSTEM.md`](docs/DESIGN_SYSTEM.md) and
[`docs/READER_ACCESSIBILITY.md`](docs/READER_ACCESSIBILITY.md).

## Engineering notes

- **Canonical page text model** (`lib/pdfTextModel.ts`): PDF.js text items are
  normalised into a versioned model with stable word identity and rotation-free
  normalised coordinates, so selections, highlights, search and TTS all agree
  regardless of zoom or rotation.
- **Revision-aware extraction queue** (`lib/indexer.ts`): page text is cached per
  file revision fingerprint; a SQLite lease table prevents multiple processes
  from claiming the same job.
- **Encrypted-book policy** (`lib/encryptedBookPolicy.ts`): one place decides
  which server features (AI, TTS, export, previews) are disabled for encrypted
  books, and tests enforce it.
- **Session security** (`lib/auth.ts`, `proxy.ts`): HMAC-SHA256 signed cookies
  with a per-user session version for instant revocation, constant-time
  signature comparison, PBKDF2 password hashing.
- **Upload hardening** (`app/api/upload/route.ts`): size limits, per-user upload
  lock against quota races, file signature sniffing, ZIP-bomb checks for EPUB,
  and shell-free conversion (`execFile`, timeouts, unprivileged user).
- **Static audit** (`scripts/security-audit.js`): source check that non-public
  route handlers contain a session lookup, selected file routes contain an
  ownership check, and uploads are only rewritten to the guarded handler.

## Getting started

Requirements: Node.js 22 (as in CI), npm. For EPUB conversion and PDF compression you also
need `calibre`, `ghostscript` and `poppler-utils` on the PATH (the Docker image
installs them).

```bash
npm install
cp .env.example .env.local      # then edit the values
npm run dev                      # http://localhost:3000
```

In development an `owner` admin account and a `test` account are created on
first start. Set `PDF_LIBRARY_PASSWORD` in `.env.local` to choose the owner
password; production refuses to start without `PDF_LIBRARY_PASSWORD` and
`PDF_LIBRARY_SESSION_SECRET`. Additional users can be created with
`npm run user:create -- <username>` or via invite codes (`npm run invite:create`).

Environment variables are documented in [`.env.example`](.env.example). All AI,
OCR, TTS, translation, email and S3 integrations are optional.

### Scripts

```bash
npm run lint            # ESLint
npm run typecheck       # tsc --noEmit
npm test                # Vitest (47 files, 292 tests)
npm run build           # production build (standalone)
npm run security:audit  # static route/auth audit
```

### Docker

On Linux, make `./data` and `./public/uploads` writable by the container's `node`
user (UID/GID 1000). If you use host backups, create the backup directory and
grant the same access.

If you haven't already, copy `.env.example` to `.env.local` and set
`PDF_LIBRARY_PASSWORD` and `PDF_LIBRARY_SESSION_SECRET`.

```bash
docker compose up -d --build                        # app on 127.0.0.1:3000
docker compose --profile bundled-proxy up -d        # plus the example Nginx proxy
```

Edit `nginx.conf` (domain and certificate paths are placeholders) before using
the bundled proxy. Set `PUBLIC_APP_URL` in `.env.local` to your public HTTPS URL
before enabling the proxy, so verification links point to your domain.
Before starting the proxy, grant its container user access to the certificate
directories and group-read access to the private key. Do not make the key
world-readable.

## Status

Feature-complete for personal and small-group use and was run on a single VPS.
The native clients are prototypes. There is no hosted demo and no screenshots
in this snapshot; run it locally (see above) to try it.

## Built with AI coding tools — my role

Developed with AI coding tools (Claude Code and OpenAI Codex); they wrote most
of the code. I defined the features and priorities, tested the app with my own
books and course materials, reported bugs and checked the fixes.

## License

[MIT](LICENSE). Bundled third-party assets and dependencies keep their own
licenses; see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
