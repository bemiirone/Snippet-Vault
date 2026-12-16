# 📜 SnippetVault

A lightweight web dashboard for managing code snippets across machines via a central REST API. Save, search, copy, and organize snippets with an intuitive UI. Built for solo developers who want speed, clarity, and visual organization without heavy SaaS overhead.

**Design Philosophy:** Web-first dashboard for visual search, tag management, stats, and inline editing. No bloat, no complex auth, no WebSockets—just instant sync and one source of truth.

---

## 📦 Tech Stack

| Layer            | Technology           | Version | Purpose                                           |
| ---------------- | -------------------- | ------- | ------------------------------------------------- |
| **Frontend**     | Angular (Standalone) | 21.2    | Lightweight dashboard, routing, state via Signals |
| **Backend**      | NestJS + Express     | 10.0    | REST API, validation, auth middleware             |
| **Database**     | MongoDB + Mongoose   | 8.0     | Snippet storage, full-text search, indexing       |
| **Testing**      | Vitest               | Latest  | Unit tests, fast iteration                        |
| **Styling**      | SCSS + CSS Variables | -       | Global theming, lightweight utilities             |
| **Code Quality** | Prettier             | 3.8     | Unified formatting across monorepo                |

---

## 🗂️ Project Structure

This is an **npm workspaces monorepo** with two packages:

```
snippet-vault/
├── web/                    # Angular dashboard
├── api/                    # NestJS REST API
├── package.json           # Root workspace config
└── tsconfig.json          # Shared TypeScript base
```

### `/web` — Angular Dashboard

- **Routing:** `/` (Dashboard), `/library` (Full Search/Filter), `/snippet/:id` (View/Edit)
- **Components:** Standalone, with Signals for state management
- **Features:** Global search, tag filtering, language filtering, inline editor, copy to clipboard
- **UI Library:** PrimeNG for components, custom SCSS styling

### `/api` — NestJS Backend

- **Modules:** Auth (API key middleware), Snippet (CRUD + search)
- **Database:** Mongoose schemas with full-text indexing on title/content
- **Endpoints:** Standard REST (POST/GET/PATCH/DELETE) + `/stats` + `/export/json`
- **Validation:** class-validator + class-transformer DTOs

---

## 📐 Architecture Notes

- **State Management:** Angular Signals + HttpClient (no NgRx)
- **Styling:** SCSS with CSS Variables for theming; minimal utility classes
- **Single-User:** One API key per deployment; no OAuth or role-based access
- **Offline Resilience:** Web shows loading skeletons on network issues
- **Security:** All DTOs validated server-side; rate limiting recommended (100 req/min)

---

## 📄 License

MIT
rt form (`App`, `Dashboard`) — not `AppComponent`

```

```
