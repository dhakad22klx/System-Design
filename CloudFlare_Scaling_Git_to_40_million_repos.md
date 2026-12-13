Blog Link : https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/

## Gist

- Cloudflare Artifacts grew roughly 5× in 90 days to over 40 million Git repositories, handling about 1.5 billion operations per month. The median repo was about 120 KB.
- Each repo gets its own Durable Object with embedded SQLite. This isolates repo workloads and serializes writes within each repo.
- SQLite holds compressed Git objects alongside tables for commits and directory trees. Standard Git clients use the objects, while direct file and tree APIs use the tables. Cloudflare reported a median latency of about 42 ms for direct reads.
- Streaming pushes and fetches kept memory within the 128 MB limit and made the switch from Zig to TypeScript practical. On push, incoming objects are staged in SQLite and become visible after validation.
