# Ambiguous Prompts — Clarification Required

These are examples of prompts that lack enough context to act on, along with the clarifying questions needed before proceeding.

---

## 1. "Fix the bug"

Could you clarify which bug you'd like me to fix? For example:

- A specific file or line number
- An error message or stack trace
- A failing test (`npm test` output)
- A description of unexpected behavior

---

## 2. "Rewrite the authentication"

Could you clarify what you'd like rewritten? A few questions to scope the work:

1. **Which auth?** The repo has an example in `examples/auth/index.js` (session-based login with PBKDF2 hashing). Is that the one?
2. **What should change?** For example:
   - Replace session-based auth with JWT?
   - Swap PBKDF2 for bcrypt/argon2?
   - Add a real database instead of the in-memory object?
   - Something else?
3. **Is there a bug in the current implementation**, or is this a full redesign?

---

## 3. "Use the XYZ library for caching"

There's no library called "XYZ" that I'm aware of. Could you clarify:

- Did you mean a specific library like **Redis**, **Memcached**, **node-cache**, or **lru-cache**?
- Which part of the codebase should use caching — responses, sessions, view rendering, something else?
