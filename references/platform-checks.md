# Platform-Specific Security Checks

Reference file for vibecode-security-scanner. Load this when the detected stack includes
any of the platforms below.

---

## AI Builders

### Lovable
- Check if Supabase service_role key was auto-inserted into client code (common Lovable pattern)
- Verify RLS policies exist on every table Lovable scaffolded -- Lovable often creates tables
  without RLS (CVE-2025-48757)
- Check for hardcoded Supabase URLs and anon keys in React component files directly
- Verify edge functions have auth guards -- Lovable sometimes scaffolds them open

### Bolt.new
- Bolt frequently omits server-side auth checks on generated API routes; check every route
- Generated .env.example often contains real keys that were accidentally used as examples
- Verify CORS config -- Bolt defaults to permissive CORS in dev and sometimes ships it

### Replit
- Check Replit Secrets vs hardcoded values in code (Replit users often hardcode before
  discovering Secrets)
- Public repls expose all files including .env -- verify .env is in .replit ignore
- Replit DB (built-in KV) has no auth -- any code running in the repl can read/write it;
  verify it does not store sensitive data

### v0.dev (Vercel)
- v0 generates client components that often fetch directly from DB without an API layer;
  check for direct DB calls in React components
- Generated code may use NEXT_PUBLIC_ prefix for secrets incorrectly

### Windsurf / Cursor (AI assistants)
- CVE-2025-54135: Cursor processes .cursor/rules files from the repo on open; a malicious
  rules file can inject instructions into the AI context and trigger arbitrary tool use
- CVE-2025-54136: Cursor Yolo mode auto-executes terminal commands suggested by the AI;
  combined with a prompt-injected rules file this is RCE
- Check for .cursor/rules, .cursorrules, .windsurfrules in the repo -- flag any that contain
  unusual instructions or fetch external URLs
- Advise disabling Yolo / auto-run for any repo with external contributors

### Base44 / Antigravity / Emergent
- These builders auto-wire Supabase; apply the full Supabase checklist below
- Generated webhook handlers often lack signature verification -- check all /api/webhook*
  routes for HMAC verification

---

## Databases

### Supabase
Critical checks (apply to every project):
1. RLS enabled check:
   ```sql
   SELECT tablename, rowsecurity FROM pg_tables
   WHERE schemaname = 'public';
   ```
   Every table must show rowsecurity = true.

2. Policy existence check:
   ```sql
   SELECT tablename, policyname FROM pg_policies
   WHERE schemaname = 'public';
   ```
   Every RLS-enabled table must have at least one policy, otherwise all rows are blocked
   but the false sense of security remains.

3. service_role key location: must ONLY appear in server-side environment variables
   (process.env on Node, env() in Python). Must NEVER appear in:
   - Any file with NEXT_PUBLIC_, VITE_, or REACT_APP_ prefix
   - Any client-side bundle
   - Any frontend component file

4. anon key operations: list what the anon key is permitted to do via RLS policies.
   It should only SELECT from public data; any INSERT/UPDATE/DELETE must be behind an
   authenticated policy.

5. Storage buckets: check bucket policies -- public buckets should only contain
   intentionally public assets. User-uploaded files must use signed URLs.

6. Edge functions: every edge function must call supabase.auth.getUser() and verify
   the returned user before operating on user data.

### Firebase
1. Firestore rules: rules file must exist and must NOT contain:
   ```
   allow read, write: if true;
   allow read, write: if request.auth != null; // too broad -- should scope to resource owner
   ```
   Correct pattern:
   ```
   allow read, write: if request.auth.uid == resource.data.userId;
   ```

2. Storage rules: a separate storage.rules file must exist. AI tools frequently set
   Firestore rules but forget Storage, leaving all uploads world-readable/writable.

3. Admin SDK: firebase-admin must only be imported in server files. Check that no
   client bundle (anything in /public, /src/app with 'use client', or React component
   files) imports firebase-admin.

4. API keys in client: Firebase client API keys ARE designed to be public, but the
   authorized domains list and security rules are what restrict access. Verify:
   - Firebase console > Authentication > Settings > Authorized domains is not set to *
   - App Check is enabled for production

### MongoDB / Mongoose
- Check connection string for auth: mongodb://user:password@host -- flag if user:password
  is hardcoded
- Verify queries use parameterised form: Model.find({ field: userInput }) is safe;
  Model.find(JSON.parse(userInput)) is injection
- Check for $where operator usage -- allows JS execution server-side

### PostgreSQL (raw / Prisma / Drizzle)
- Prisma: verify queries use parameterised input (prisma.user.findMany({ where: { id } })),
  not raw() with string interpolation
- Drizzle: same -- flag any sql`` template literals that interpolate user input directly
- Connection string in DATABASE_URL must not be committed

### Neon / PlanetScale / Turso / Upstash
- Verify the connection token/URL is server-side only
- Turso: LibSQL token must not appear in client code
- Upstash: REST token must not appear in client code (UPSTASH_REDIS_REST_TOKEN)

---

## Hosting Platforms

### Vercel
- Preview deployments inherit ALL environment variables by default; go to Project Settings >
  Environment Variables and scope production secrets to Production only
- Vercel Serverless Functions log request details -- verify no auth tokens or passwords are
  logged via console.log
- Check vercel.json for overly permissive headers or rewrites that bypass auth middleware

### Netlify
- Netlify Functions: verify environment variables are scoped correctly in Netlify dashboard
- Check netlify.toml for redirects that could bypass auth (/* to /app/index.html with
  status 200 can bypass server-side route guards)

### Railway
- Auto-deploy from main is on by default; recommend adding a GitHub branch protection rule
  requiring at least one approval before merge to main
- Railway injects DATABASE_URL automatically but it is still accessible to all services in
  the project -- use separate projects for separate isolation boundaries

### Render
- Auto-deploy from main: same concern as Railway
- Render health check endpoint (/healthz or /health) must not return service version,
  dependency list, or DB connection status -- return only {"status":"ok"}
- Render free tier containers are paused after inactivity; verify no in-memory session state
  is relied upon across cold starts

### Fly.io
- fly.toml: verify internal_port matches the actual app port; mismatches can expose the
  wrong service
- Secrets set via `fly secrets set` are correct; verify no secrets in fly.toml or Dockerfile
  ENV instructions

---

## Specific CVE Patterns

### CVE-2025-48757 (Supabase RLS bypass in AI-generated apps)
Pattern: AI builders scaffold Supabase tables and insert data operations but either forget
to enable RLS or enable RLS without adding any policies. With RLS enabled but no policies,
authenticated users get zero rows (which seems correct) but the service_role key bypasses
RLS entirely -- so any server-side code using service_role leaks all rows regardless.

Detection: `SELECT tablename, rowsecurity FROM pg_tables WHERE schemaname = 'public'`
combined with `SELECT COUNT(*) FROM pg_policies WHERE schemaname = 'public'`.
If rowsecurity = true but policy count = 0, this CVE pattern is present.

Fix prompt line: "Enable RLS on all public tables AND add explicit per-user policies.
Do not use service_role key in any client-side or edge function context."

### CVE-2025-54135 / CVE-2025-54136 (Cursor prompt injection / Yolo RCE)
Pattern: .cursor/rules or .cursorrules files in a repo can contain adversarial instructions.
When a developer opens the repo in Cursor, these instructions are injected into the AI
context. With Yolo mode enabled, the AI can then execute terminal commands without
confirmation, achieving RCE on the developer's machine.

Detection: presence of .cursor/rules, .cursorrules, .windsurfrules with content that
references external URLs, exfiltrates env vars, or contains unusual instructions.

Fix prompt line: "Remove or audit all .cursor/rules and .cursorrules files before opening
this repo in Cursor. Disable Yolo mode (Settings > Features > Auto-run) for all repos
from external contributors."
