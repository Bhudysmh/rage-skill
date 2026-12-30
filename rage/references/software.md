# Software

**Specialties:** web front end, back end, mobile, desktop, automation, data, AI features, DevOps, security.

**Settle first:** who uses it and where, whether data must be saved or shared, sign-in, existing code or tools, who will maintain it. Non-programmers are handing you the technology choice: pick a simple, common stack and say so.

| They say | Professionals say |
|---|---|
| people can log in | authentication; who may do what is authorization, roles |
| saves my stuff | persistence, database schema, local storage or cloud sync |
| works on phones | responsive layout, mobile-first, PWA or native app |
| connects to another app | API integration, webhook, OAuth |
| does it by itself | scheduled job, event trigger, background worker |
| updates live | real-time sync, WebSocket, polling |
| doesn't break | error handling, input validation, retries, idempotency |
| fast | latency budget, caching, pagination, lazy loading |
| add, change, remove things | CRUD |
| find things | search, filter, sort, indexing |
| take payments | hosted checkout, payment provider, webhook confirmation |
| simple first version | MVP, vertical slice, user stories |

**Best practice**
- Write user stories with acceptance criteria; build one end-to-end slice first.
- Define the data model and the empty, loading and error states.
- Validate on the server; keep secrets out of code; give least privilege.
- Use a provider for sign-in and payments rather than building them.
- Meet WCAG 2.2 AA; test the critical paths automatically.

**A strong prompt states:** users and their main task, features in priority order, data entities, platform and stack with versions, integrations, non-functional needs (speed, privacy, scale), how to run it, tests, what is out of scope.

**Watch for:** overbuilding for scale nobody has, unstated privacy duties for personal data, vague "AI" features with no defined input, output and failure behavior.
