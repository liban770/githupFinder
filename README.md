# GitHub Profile Finder

A full-stack developer discovery and repository intelligence platform that lets you search, analyze, compare, and bookmark public GitHub profiles and repositories. Built with React 19, Express, Drizzle ORM, PostgreSQL, and Firebase Authentication, it features a local read-through PostgreSQL cache, search telemetry analytics, and automatic rate-limit resilience.

---

## Features

- **Smart Profile & Name Discovery**: Search by exact GitHub username (`gaearon`, `torvalds`) or full developer name (`Dan Abramov`) with live autocomplete suggestions and automatic query resolution.
- **Read-Through PostgreSQL Caching**: Caches profile metadata and top repositories locally in PostgreSQL with a 24-hour TTL. Serves stale cached profiles transparently if the GitHub REST API rate limit is exhausted.
- **Repository & Language Breakdown**: Filter repositories by programming language, sort by stars, forks, or recent activity, and inspect language distribution bars.
- **Head-to-Head Developer Comparison**: Compare two GitHub profiles side by side across follower counts, public repositories, total stars, total forks, and primary languages.
- **Bookmarks with Custom Tags & Notes**: Save developer profiles with custom tags and notes. Supports both guest bookmarks and authenticated user accounts via Firebase Google Sign-In.
- **Search Telemetry & Cache Analytics**: Real-time metrics tracking cache hit ratio, average response latency (ms), top queried profiles, recent search logs, and cached profile snapshots.

---

## Tech Stack

- **Frontend**: React 19, TypeScript, Tailwind CSS v4, Lucide Icons
- **Backend**: Node.js, Express, `tsx`
- **Database & ORM**: PostgreSQL (`pg`), Drizzle ORM, Drizzle Kit
- **Authentication**: Firebase Authentication (Client SDK) & Firebase Admin SDK (Server-side token verification)
- **External API**: GitHub REST API v3

---

## Project Structure

```text
├── firebase-applet-config.json  # Firebase client configuration
├── index.html                   # HTML entry point
├── package.json                 # Dependencies and scripts
├── server.ts                    # Express API & Vite dev middleware entry point
└── src/
    ├── App.tsx                  # Main application layout and tab state
    ├── main.tsx                 # React DOM root
    ├── index.css                # Tailwind CSS & custom theme styles
    ├── components/
    │   ├── Header.tsx           # Navigation bar, rate-limit monitor & auth controls
    │   ├── SearchInput.tsx      # Search bar with debounce autocomplete & quick picks
    │   ├── TelemetryBar.tsx     # Cache status (HIT/MISS/STALE) & latency badge
    │   ├── ProfileCard.tsx      # Developer bio, metrics, language breakdown & bookmark modal
    │   ├── RepoList.tsx         # Filterable & sortable repository grid
    │   ├── CompareView.tsx      # Head-to-head developer comparison view
    │   ├── BookmarksView.tsx    # Saved profiles manager with tag/note editor
    │   └── AnalyticsView.tsx    # Search telemetry dashboard & cached profile directory
    ├── context/
    │   └── AuthContext.tsx      # Firebase authentication provider & user sync
    ├── db/
    │   ├── drizzle.config.ts    # Drizzle Kit configuration
    │   ├── index.ts             # PostgreSQL connection pool
    │   ├── schema.ts            # Drizzle ORM schema (users, profiles, repos, logs, bookmarks)
    │   └── users.ts             # User creation & lookup helpers
    ├── lib/
    │   ├── colors.ts            # GitHub programming language color map
    │   ├── firebase.ts          # Firebase client initialization
    │   └── firebase-admin.ts    # Firebase Admin token verification
    ├── middleware/
    │   └── auth.ts              # Express authentication middleware (requireAuth / optionalAuth)
    ├── services/
    │   ├── github.service.ts    # GitHub REST API client & rate-limit checker
    │   └── profile.service.ts   # Read-through cache, telemetry logging & bookmark CRUD
    └── types/
        └── github.ts            # TypeScript interfaces for profiles, repos & telemetry
```

---

## Database Schema

Defined in `src/db/schema.ts` using Drizzle ORM:

| Table | Description |
| :--- | :--- |
| `users` | Authenticated users linked via Firebase Auth `uid` and `email`. |
| `github_profiles` | Cached GitHub user profiles, metrics, raw JSON payload, and cache timestamps. |
| `github_repositories` | Top repositories associated with each cached profile (stars, forks, topics, language). |
| `search_logs` | Telemetry records capturing queried usernames, cache hit/miss boolean, and latency in milliseconds. |
| `bookmarked_profiles` | Saved profiles with custom JSON tags and text notes, optionally linked to an authenticated user. |

---

## REST API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/github/user/:username` | Fetch a GitHub profile and its repositories (supports `?force=true` to bypass cache). |
| `GET` | `/api/github/search-suggestions?q=` | Autocomplete GitHub user search suggestions. |
| `GET` | `/api/github/rate-limit` | Check current GitHub API rate-limit quota and reset timestamp. |
| `GET` | `/api/analytics` | Retrieve cache hit ratio, average response time, top searches, and recent logs. |
| `GET` | `/api/cached-profiles` | List all profiles currently stored in the PostgreSQL cache. |
| `POST` | `/api/auth/sync` | Synchronize an authenticated Firebase user with the local PostgreSQL `users` table. |
| `GET` | `/api/bookmarks` | List saved bookmarks for the current user (or guest bookmarks). |
| `POST` | `/api/bookmarks` | Bookmark a cached profile with optional `tags` and `notes`. |
| `PUT` | `/api/bookmarks/:id` | Update tags and notes on an existing bookmark. |
| `DELETE` | `/api/bookmarks/:id` | Remove a bookmark by ID. |

---

## Getting Started

### Prerequisites

- **Node.js** 20+
- **PostgreSQL** database instance

### Environment Variables

Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/github_finder
# Optional: Personal Access Token to increase GitHub API rate limit from 60/hr to 5,000/hr
GITHUB_TOKEN=ghp_your_optional_token_here
```

### Installation & Running

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the development server (runs on port 3000):**
   ```bash
   npm run dev
   ```

3. **Build for production:**
   ```bash
   npm run build
   npm start
   ```

4. **Type-check the codebase:**
   ```bash
   npm run lint
   ```
