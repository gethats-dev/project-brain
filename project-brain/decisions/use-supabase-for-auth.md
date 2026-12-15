---
status: current
date: 2026-12-15
---
# Use Supabase for sign-in

Decided: Sign-in goes through Supabase Auth with email codes.

Why: The database is already on Supabase, and row level security can use the signed-in user directly.

Turned down: Clerk, because it would be a second service to pay for and keep in sync.
