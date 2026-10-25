# vrfy.lol — Key Patterns & Anti-Patterns

> Operational coding guide. Follow these when working in the codebase.

## Validation Pipeline (`validate.ts`)

The entry point for all email validation. Flow:

1. Parse email → extract domain + local part
2. Domain cache check (KV, domain-only key)
3. If miss: parallel DNS resolution (MX, SPF, DMARC, DNSSEC, etc.)
4. Yoke service binding for richer email auth signals (if available, else inline)
5. Local-part checks: role account, typo, subaddress, spam trap, pattern
6. Extended validation via service binding (if available)
7. Action determination (`allow`/`verify`/`block`)
8. Confidence classification (`valid`/`likely_valid`/`risky`/`invalid`/`unknown`)

## Validator Pattern (`validators/*.ts`)

Each validator is a self-contained module that examines one aspect of the email. Pattern:

```typescript
export function checkSomething(input: SomeInput): SomeResult {
  // Pure function — no side effects, no network calls
  // Returns structured result with findings
}
```

DNS-based validators may be async (DoH lookups). All validators fail open — an error in one check doesn't block the validation.

## Data Files (`data/*.ts`)

Static datasets are TypeScript files exporting `Set<string>` or `Map<string, T>`:
- `disposable.ts` — 141K+ disposable domains (CC0/MIT, built by `scripts/update-disposable-list.ts`)
- `free-providers.ts` — known free email providers
- `privacy-relays.ts` — relay services (Apple, SimpleLogin, etc.)
- `providers.ts` — provider MX patterns + behavior hints
- `role-accounts.ts` — role account local parts
- `typos.ts` — domain typo corrections

To update the disposable list: `bun run update-disposable`

## Service Binding Pattern (`services/domain-intel.ts`)

The first .lol family service binding. Pattern for calling sibling services:

```typescript
// Check if binding exists
if (!env.YOKE) return fallbackResult();

// Call via service binding (in-process, zero network cost)
const resp = await env.YOKE.fetch(new Request('https://internal/api/...'));

// Parse and map to vrfy's types
// Fall back to inline checks on any error
```

Key principle: **bindings are always optional**. Every binding call has a `try/catch` with a meaningful fallback. Self-hosters can remove any binding and the tool still works.

## Rate Limiting (`rate-limiter.ts`)

Durable Object-based, two windows:
- 10 requests/hour (fixed window)
- 50 requests/day (fixed window)

Batch requests (`POST /batch`, up to 20 emails) count as 1 request. vrfy is the family exception: cache hits do NOT bypass rate limiting (otherwise cached results would be free rides on another user's PoW).

When rate limited, clients can solve a PoW challenge to bypass. PoW challenges are stateless (HMAC-based); spent nonces are held in Durable Object memory for 10 minutes for replay protection.

## Caching Strategy

Two cache layers, both in the same KV namespace:

| Layer | Key | TTL | Data |
|-------|-----|-----|------|
| Domain | `domain:{hmac}` HMAC-SHA256(domain) | 7 days (604800s) | DNS, MX, security, provider |
| Extended | `extended:{hmac}` HMAC-SHA256(email) | 30 days fixed (2592000s) | Existence signals |

Domain cache keys never contain email addresses or raw domains (`domain:{hmac}`). Extended cache uses HMAC-SHA256 to pseudonymize (`extended:{hmac}`) — raw email processed in memory and discarded. 30 days fixed, no smart TTL variation. Raw email never stored.

## SPA Rendering (`spa.ts`)

Server-side HTML generation — no client-side framework. The `renderPage()` function returns complete HTML with:
- CSP with nonce (inline scripts only with a nonce)
- Embedded CSS (family design tokens)
- JS for interactivity (API calls, results rendering)

Static page paths are in the `SPA_PATHS` set in `index.ts`.

## Anti-Patterns — Don't Do These

- **No email addresses in KV keys.** Domain-only for domain cache. HMAC for extended cache.
- **No `as any`.** TypeScript strict mode, no escape hatches.
- **No SMTP connections.** This is the product identity. DNS-only analysis.
- **No bundling unlicensed data.** Bundled datasets are CC0/ISC/MIT/BSD-licensed only — including FakeFilter (BSD-3-Clause), which ships in the bundled disposable list (see `src/data/disposable.ts` header for sources and licenses).
- **No secrets in code or wrangler.toml.** Use `wrangler secret put`.
- **No bare `fetch()` without timeout.** Always use AbortSignal.timeout().
- **No hardcoded service binding URLs.** Check if binding exists, fall back gracefully.
