# UNFILTERED (Wordora)

A quiet journaling app with no likes or follower counts, just an "I relate" toggle. Built in my final year to learn Supabase Auth, Postgres RLS, and React in a real deployed app.

Live: https://untold-wordora.vercel.app/

## Features

- Publish stories with category and tags, or save private drafts
- Anonymous posting (hides display name in the UI)
- "I relate" toggle backed by Postgres triggers
- Category filter, search, and latest / relatable sort
- Reading mode: serif/sans toggle, font size, scroll progress bar
- Story reporting and community guidelines
- Sandbox mode using `localStorage` when Supabase is not configured

## Tech stack

- Frontend: React 19, Vite 8, React Router 7
- Styling: plain CSS (`src/index.css`), Lucide React
- Backend / DB: Supabase (Auth, Postgres, RLS, triggers)
- Lint / Deploy: oxlint, Vercel

## Architecture

No custom backend server. React talks directly to Supabase, so access control lives in Postgres RLS.

```mermaid
flowchart TD
    UI["React App"] --> Auth["AuthContext"]
    UI --> Reading["ReadingModeContext"]
    UI --> Service["postService.js"]
    Service -->|"configured"| Supabase[("Supabase + RLS")]
    Service -->|"not configured"| Sandbox[("localStorage sandbox")]
```

- `src/components/`: `AuthModal`, `Navbar`, `Footer`, `PostCard`, `RelateButton`, `ReportModal`, `SupabaseConfigModal`
- `src/context/`: `AuthContext`, `ReadingModeContext`
- `src/pages/`: `HomePage`, `PostDetailPage`, `WritePage`, `DraftsPage`, `ProfilePage`, `GuidelinesPage`
- `src/lib/`: `supabase.js`, `seedData.js`
- `src/services/`: `postService.js`

Routes: `/` feed, `/post/:id` story, `/write` and `/edit/:id` editor, `/drafts` private drafts, `/profile` and `/author/:userId` profiles, `/guidelines` rules.

## Database and RLS

Schema is in [`supabase_schema.sql`](./supabase_schema.sql): `profiles`, `posts`, `post_relates` (unique `post_id, user_id`), and `reports`.

- Drafts (`is_published = false`) are readable only by `auth.uid() = user_id`
- Only authors can update/delete their own posts
- Triggers: `handle_new_user()` creates profiles on signup; `update_relate_count()` keeps `posts.relate_count` in sync

## What went wrong and what I learned

1. **Broken email redirects on Vercel:** Had to pass `emailRedirectTo` in `AuthContext.jsx` and allow-list the deployed URL in Supabase.
2. **Supabase email rate limit:** Default mailer only allows a few emails/hr. My first fix hid the error, which confused users. Replaced it with a 60s resend cooldown and a clear warning in `AuthModal.jsx`.
3. **UI anonymity vs DB anonymity:** Anonymous posts hide `author_name` in `postService.js`, but `user_id` is still returned in network responses. Needs a Postgres view/RPC to truly hide it.
4. **Silent sandbox fallback:** Some `catch` blocks in `postService.js` fall back to `localStorage` on live DB errors, hiding real bugs. Fallbacks should only trigger when unconfigured.
5. **Relate counts on the client:** Moved to a unique constraint + Postgres trigger so counts stay consistent across refreshes and double clicks.
6. **Vercel 404s on refresh:** Added a catch-all rewrite to `index.html` in `vercel.json`.
7. **Too much color:** Cut back to dark monochrome in `src/index.css` so the writing stays the focus.

## Run locally

```bash
git clone https://github.com/DrawathyJ/untold-wordora.git
cd untold-wordora
npm install
npm run dev
```

Runs at `http://localhost:5173` in sandbox mode without any `.env`. Scripts: `dev`, `build`, `preview`, `lint`.

To connect Supabase, run [`supabase_schema.sql`](./supabase_schema.sql) in the SQL editor, copy `.env.example` to `.env`, and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` (or paste them via the Sandbox DB badge in the navbar). On Vercel, add the same two env vars and allow-list your domain in Supabase Auth.

## Next steps

- [ ] Strip `user_id` on anonymous posts via a Postgres view/RPC
- [ ] Only use sandbox fallback when Supabase is unconfigured
- [ ] Single joined query + Postgres full-text search in `getPublishedPosts`
- [ ] Custom SMTP, TypeScript, and basic auth/RLS tests

## Author

Drawathy Jayaraj - B.Tech Computer Engineering, Karunya Institute of Technology and Sciences  
GitHub: [@DrawathyJ](https://github.com/DrawathyJ)
