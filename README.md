# Football Cards — Vintage Matchroom MVP

This ZIP contains a **front-end prototype**, not a completed online multiplayer game.

## Files
- `index.html` — responsive browser demo with a vintage football-card table, lobby, hand, timer, and rules panel.
- `supabase-schema.sql` — preliminary database schema outline for later multiplayer development.

## Deploy with GitHub + Render
1. Extract this ZIP.
2. Upload the contents to the root of a GitHub repository. Make sure `index.html` is at the repository root.
3. In Render, create a **Static Site** connected to that GitHub repository.
4. Set the publish directory to `.` and deploy.

## Important limitations
The current demo runs locally in one browser. It does not yet implement realtime multiplayer, room synchronization, authoritative rule validation, full card effects, or production security. The SQL file is only a starting point; its policies must be reviewed and tightened before public use.
