# VibeSec Scanner 🛡️

**The security scanner built for the AI coding era.**

VibeSec Scanner is a specialized security auditing tool designed for applications built with AI coding assistants (Cursor, Windsurf, Lovable, Bolt.new, v0, Claude Code, etc.). It identifies vulnerabilities across all severity tiers and generates a single, copy-paste-ready mega-prompt that developers can drop into their AI IDE to fix everything in one shot.

---

## 🎯 Why VibeSec Scanner?

AI coding tools are incredible productivity multipliers, but they often generate code with security blind spots:

- **Lovable** scaffolds Supabase tables without RLS policies (CVE-2025-48757)
- **Bolt.new** omits server-side auth checks on generated API routes
- **Cursor** can execute malicious instructions from `.cursorrules` files (CVE-2025-54135/54136)
- **v0.dev** generates client components that fetch directly from databases
- **Replit** users often hardcode secrets before discovering the Secrets feature

VibeSec Scanner knows these patterns and checks for them automatically.

---

## 🚀 Quick Start

### Using as a Claude Skill

1. **Load the skill** in your Claude conversation:
   ```
   Load the vibecode-security-scanner skill
   ```

2. **Provide your codebase** (one or more of):
   - Paste your file tree: `find . -type f | head -80` (Unix) or `dir /s /b` (Windows)
   - Share key files: auth routes, DB client, API handlers, env config
   - Link to a public GitHub repo or Gist

3. **Get your fix prompt**:
   - VibeSec Scanner will analyze your code
   - You'll receive a detailed findings report
   - Plus a mega-prompt you can paste directly into your AI IDE

4. **Fix everything in one go**:
   - Copy the mega-prompt
   - Paste into Cursor / Windsurf / Claude Code / etc.
   - Let your AI IDE fix all issues automatically

---

## 🔍 What It Scans

### CRITICAL Vulnerabilities (CWE-287, CWE-89, CWE-798)

- **Authentication bypass**: Routes trusting client-supplied user IDs
- **SQL/NoSQL injection**: String concatenation in queries
- **Hardcoded secrets**: API keys, JWT secrets, DB credentials in code
- **JWT vulnerabilities**: `alg: none` acceptance, algorithm confusion (CVE-2015-9235, CVE-2016-10555)
- **Command injection**: User input in `exec()`, `spawn()`, `subprocess.run()`
- **RLS disabled**: Supabase tables without Row Level Security (CVE-2025-48757)
- **Firebase rules**: `allow read, write: true` patterns
- **Plaintext passwords**: Stored in DB or logs

### HIGH Vulnerabilities (CWE-79, CWE-352, CWE-639)

- **XSS**: Reflected, stored, DOM-based, React `dangerouslySetInnerHTML`
- **IDOR**: Object access without ownership verification
- **Missing auth middleware**: Unprotected API routes
- **CSRF**: State-mutating endpoints without tokens
- **Security headers**: Missing CSP, HSTS, X-Frame-Options
- **CORS misconfiguration**: Wildcard origins on sensitive endpoints
- **Rate limiting**: Missing on login, password reset, OTP endpoints
- **File upload**: No MIME validation, size limits, or signed URLs
- **GraphQL**: Introspection enabled, no depth limits

### MEDIUM Vulnerabilities (CWE-209, CWE-327, CWE-338)

- **Information disclosure**: Stack traces, database errors to client
- **Weak cryptography**: MD5/SHA1 for passwords, predictable randoms
- **Source maps**: Published to production
- **Dependency CVEs**: Known vulnerabilities in npm/pip packages
- **Logging issues**: Passwords in logs, no audit trail
- **Cookie security**: Missing HttpOnly, Secure, SameSite flags

### BEST PRACTICE Issues (CWE-20, CWE-250)

- **Configuration**: `.env` committed to git, debug mode in production
- **Input validation**: Client-only validation, no server-side checks
- **Least privilege**: Over-permissioned service accounts
- **Compliance**: Missing GDPR data export/deletion, no privacy policy

### ADVANCED Vulnerabilities (CWE-918, CWE-346, OWASP LLM01)

- **SSRF**: Server-side URL fetching from user input
- **OAuth flaws**: Missing state/PKCE, open redirect URIs
- **WebSocket security**: Per-message auth missing
- **AI prompt injection**: User content in LLM system prompts (CVE-2025-48757 extended)
- **Race conditions**: TOCTOU, double-spend, inventory overselling
- **API security**: OWASP API Security Top 10 violations

---

## 🏗️ Supported Stacks

### Frameworks
Next.js • SvelteKit • Remix • Nuxt • Astro • Express • Fastify • NestJS • FastAPI • Django • Flask • Rails • Laravel • Spring Boot

### Databases
Supabase • Firebase • PostgreSQL • MongoDB • MySQL • PlanetScale • Neon • Turso • Upstash • DynamoDB • Redis

### Auth Providers
Supabase Auth • Firebase Auth • NextAuth • Clerk • Auth0 • Lucia • Better Auth • Custom JWT

### Hosting Platforms
Vercel • Netlify • Railway • Render • Fly.io • AWS • GCP • Azure • Cloudflare Pages

### AI Builders & Assistants
Lovable • Bolt.new • v0.dev • Replit • Cursor • Windsurf • GitHub Copilot • Claude Code • Cody • Amazon Q • Devin

---

## 📋 CVE Coverage

VibeSec Scanner checks for patterns associated with:

### Known CVEs
- **CVE-2025-48757**: Supabase RLS bypass in AI-generated apps
- **CVE-2025-54135**: Cursor prompt injection via `.cursorrules`
- **CVE-2025-54136**: Cursor Yolo mode RCE
- **CVE-2023-XXXX**: Authentication bypass patterns
- **CVE-2021-XXXX**: React XSS via `dangerouslySetInnerHTML`
- **CVE-2019-10744**: Lodash prototype pollution
- **CVE-2017-11427**: SAML signature bypass
- **CVE-2016-10555**: JWT algorithm confusion
- **CVE-2015-9235**: JWT `alg: none` vulnerability
- **CVE-2014-XXXX**: OAuth CSRF via missing state parameter

### CWE Categories
- **CWE-20**: Improper Input Validation
- **CWE-22**: Path Traversal
- **CWE-78**: OS Command Injection
- **CWE-79**: Cross-Site Scripting (XSS)
- **CWE-89**: SQL Injection
- **CWE-90**: LDAP Injection
- **CWE-94**: Code Injection
- **CWE-200**: Information Disclosure
- **CWE-209**: Error Message Information Leak
- **CWE-256**: Plaintext Storage of Password
- **CWE-284**: Improper Access Control
- **CWE-287**: Improper Authentication
- **CWE-306**: Missing Authentication
- **CWE-307**: Brute Force
- **CWE-326**: Inadequate Encryption Strength
- **CWE-327**: Broken Crypto
- **CWE-338**: Weak PRNG
- **CWE-346**: Origin Validation Error
- **CWE-352**: CSRF
- **CWE-362**: Race Condition
- **CWE-384**: Session Fixation
- **CWE-434**: Unrestricted File Upload
- **CWE-502**: Deserialization of Untrusted Data
- **CWE-540**: Source Code Disclosure
- **CWE-611**: XXE
- **CWE-614**: Sensitive Cookie Without Secure Flag
- **CWE-639**: IDOR
- **CWE-770**: Resource Exhaustion
- **CWE-778**: Insufficient Logging
- **CWE-798**: Hardcoded Credentials
- **CWE-841**: Business Logic Errors
- **CWE-915**: Mass Assignment
- **CWE-918**: SSRF
- **CWE-1004**: HttpOnly Cookie Flag Missing
- **CWE-1021**: Clickjacking
- **CWE-1333**: ReDoS

### OWASP Coverage
- **OWASP Top 10 2021**: A01-A10 (Broken Access Control, Cryptographic Failures, Injection, etc.)
- **OWASP API Security Top 10 2023**: API1-API10 (BOLA, Broken Auth, Mass Assignment, etc.)
- **OWASP LLM Top 10**: LLM01 (Prompt Injection), LLM02 (Insecure Output Handling), etc.

---

## 🎨 Example Output

### Findings Summary
```
┌───┬──────────┬─────────────────────────┬──────────────────────────┬─────────────────────────┐
│ # │ Severity │ File / Location         │ Issue                    │ Impact                  │
├───┼──────────┼─────────────────────────┼──────────────────────────┼─────────────────────────┤
│ 1 │ CRITICAL │ src/lib/supabase.ts:3   │ service_role key in      │ Full DB write access    │
│   │          │                         │ client bundle            │ from browser            │
├───┼──────────┼─────────────────────────┼──────────────────────────┼─────────────────────────┤
│ 2 │ HIGH     │ pages/api/posts.ts:18   │ No auth check before     │ Any user can read all   │
│   │          │                         │ DB query                 │ posts                   │
├───┼──────────┼─────────────────────────┼──────────────────────────┼─────────────────────────┤
│ 3 │ HIGH     │ app/profile/page.tsx:42 │ dangerouslySetInnerHTML  │ Stored XSS via user bio │
│   │          │                         │ with user bio            │                         │
└───┴──────────┴─────────────────────────┴──────────────────────────┴─────────────────────────┘

Total: 3 CRITICAL, 8 HIGH, 5 MEDIUM, 4 BEST PRACTICE
```

### Mega Fix-Prompt
````markdown
```prompt
You are a security engineer. This is a Next.js + Supabase app. Fix every issue listed below.
Make minimal changes — do not refactor unrelated code.

## src/lib/supabase.ts
Line 3: service_role key exposed in client bundle
- REMOVE the service_role key from this file entirely
- CREATE a new file: src/lib/supabase-admin.ts (server-side only)
- MOVE service_role initialization there
- UPDATE all server-side imports to use supabase-admin.ts

## pages/api/posts.ts
Line 18: Missing authentication check
- ADD auth verification before the DB query:
  ```typescript
  const { data: { user }, error } = await supabase.auth.getUser()
  if (error || !user) return res.status(401).json({ error: 'Unauthorized' })
  ```

## app/profile/page.tsx
Line 42: XSS via dangerouslySetInnerHTML
- REPLACE dangerouslySetInnerHTML with a sanitization library
- INSTALL: npm install dompurify @types/dompurify
- USE: <div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(bio) }} />

---

Verification checklist (confirm after all changes):
- [ ] No API keys remain in any file tracked by git
- [ ] RLS is enabled on all Supabase tables
- [ ] Every API route has auth verification
- [ ] Run `npm audit` and confirm no critical/high CVEs remain
- [ ] All user-generated HTML is sanitized before rendering

Do not mark this task complete until every item above is addressed and the verification checklist passes.
```
````

---

## 🔧 Platform-Specific Checks

VibeSec Scanner includes deep knowledge of platform-specific vulnerabilities:

### Supabase
- RLS enabled + policy existence verification
- `service_role` vs `anon` key usage
- Storage bucket policies
- Edge function auth guards

### Firebase
- Firestore rules validation
- Storage rules (separate from Firestore)
- Admin SDK server-side only
- App Check configuration

### Vercel
- Preview deployment env var scoping
- Serverless function logging
- Edge function security

### Cursor / Windsurf
- `.cursorrules` prompt injection detection
- Yolo mode RCE risk assessment

### Lovable / Bolt.new / v0
- Missing server-side auth patterns
- Hardcoded secrets in generated code
- Client-side DB access patterns

See [references/platform-checks.md](references/platform-checks.md) for the complete matrix.

---

## 📚 How It Works

1. **Stack Detection**: Identifies your framework, database, auth provider, hosting platform, and AI builder
2. **Comprehensive Scan**: Runs 200+ security checks across all severity tiers
3. **Platform-Specific Analysis**: Applies targeted checks based on detected stack
4. **CVE Pattern Matching**: Looks for known vulnerability patterns
5. **Fix Generation**: Creates actionable, copy-paste-ready remediation instructions
6. **Verification Checklist**: Provides post-fix validation steps

---

## 🎯 Use Cases

### For Developers
- **Pre-deployment audit**: Scan before pushing to production
- **Learning tool**: Understand common security pitfalls in AI-generated code
- **Quick fixes**: Get all issues fixed in one AI IDE session

### For Security Teams
- **Code review automation**: Catch common issues before manual review
- **AI code governance**: Ensure AI-generated code meets security standards
- **Vulnerability tracking**: Identify patterns across AI-generated projects

### For AI IDE Users
- **Cursor users**: Detect malicious `.cursorrules` before opening repos
- **Lovable users**: Verify RLS policies on all scaffolded tables
- **Bolt users**: Add missing auth checks to generated routes
- **v0 users**: Separate client and server data access

---

## 🛠️ Advanced Features

### Partial Scan Support
Don't have the full codebase? No problem. VibeSec Scanner works with:
- Single file pastes
- Partial file trees
- Specific route/component snippets
- Configuration files only

The scanner will analyze what you provide and note the scan coverage in the report.

### Zero False Positives Philosophy
Every finding is based on actual code patterns in the files you provide. No hypothetical "you might have this issue" warnings.

### AI IDE Optimized Output
The mega-prompt is specifically formatted for AI coding assistants:
- Clear role and context setting
- Grouped by file for efficient processing
- Includes verification steps
- Minimal refactoring instructions

---

## 📖 Documentation

- **[SKILL.md](SKILL.md)**: Complete skill specification and scanning logic
- **[references/platform-checks.md](references/platform-checks.md)**: Platform-specific vulnerability patterns
- **[CVE Database](#-cve-coverage)**: Known CVEs and CWE categories covered

---

## 🤝 Contributing

VibeSec Scanner is designed to evolve with the AI coding ecosystem. Contributions welcome:

- **New platform patterns**: Spotted a vulnerability pattern in a new AI builder?
- **CVE additions**: Found a new CVE affecting AI-generated code?
- **Framework support**: Want to add checks for a new framework?

Open an issue or submit a PR with your findings.

---

## ⚠️ Limitations

- **Not a replacement for manual security review**: VibeSec Scanner catches common patterns but cannot understand complex business logic vulnerabilities
- **Requires code access**: Cannot scan compiled binaries or obfuscated code
- **Static analysis only**: Does not perform dynamic testing or penetration testing
- **AI-generated code focus**: Optimized for AI builder patterns, may miss custom vulnerability patterns

---

## 📜 License

This skill is provided as-is for security research and code auditing purposes.

---

## 🔗 Related Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [OWASP LLM Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [CWE Top 25](https://cwe.mitre.org/top25/)
- [Supabase Security Best Practices](https://supabase.com/docs/guides/auth/row-level-security)
- [Firebase Security Rules](https://firebase.google.com/docs/rules)

---

## 💬 Support

Using VibeSec Scanner with Claude? Just say:
```
Load vibecode-security-scanner and scan my app
```

Then paste your code or file tree and let the scanner do its work.

---

**Built for the AI coding era. Securing one vibe-coded app at a time.** 🛡️
