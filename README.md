# Deploy Patch Atlas
1. Create a Supabase project. Run schema.sql in its SQL Editor.
2. Upload this directory to a new GitHub repository (do not include secrets).
3. Import that repository in Vercel, framework preset Other, no build command.
4. Set SUPABASE_URL and SUPABASE_SERVICE_ROLE_KEY in Vercel project environment variables. Use the project URL and server-only service role key. Redeploy.
5. Open the assigned vercel.app domain. Vote in one browser and check another within three seconds. Test switching and removing a vote, reload persistence and ticker navigation.

Anonymous browser cookie identity, one current reaction per patch entry per cookie. Clearing cookies bypasses identity; not a verified-person poll. Server rate limit is per cookie. Public launch at scale needs stronger anti-abuse, pagination/caching and load testing. Feed polls every three seconds; not a WebSocket subscription. No historical local votes imported. Do not expose the service key. Database setup and hosted integration have not been tested here.
