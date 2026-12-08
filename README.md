# Kinoloft

You pause a video, open another tab, and come back later expecting your place to be saved. Kinoloft is a video-streaming demo with catalog search, watchlists, playback progress, reviews, and an admin page. Much of the work is in keeping that state consistent when requests arrive twice, out of order, or at the same time.

The backend is Node.js, Express, and MongoDB. The frontend is vanilla JavaScript with a hash router. The catalog is nine Creative Commons open movies by the Blender Foundation and Blender Studio, played through YouTube's embedded player; see [Credits and licenses](#credits-and-licenses).

**Live:** https://ott-platform-azon.onrender.com (the first visit after a pause can be slow). **Try the demo** signs you into one guest account shared by all visitors; it can keep a list and playback progress but cannot post reviews.

## Run locally

```bash
cp .env.example .env
docker compose up -d --wait
npm install
npm run seed
npm start
```

Configuration, the seed guard and startup behaviour: [Local setup notes in GUIDE](GUIDE.md#local-setup-notes).

## Checks

```bash
npm test
npm run loadtest
```

**Load test, run 15 November 2026**, before the 20 November dependency update (Mongoose 8.24.10); the table has not been re-measured since. One Node.js 24 process, which also runs the clients, and MongoDB 7.0 (single-node replica set) in Docker on an Apple M5 laptop (10 cores); 200 users, 100 concurrent clients, 20 seconds, writes concentrated on 10 titles:

| Operation | Requests | p50 ms | p95 ms | p99 ms |
|---|---:|---:|---:|---:|
| Browse catalog | 8,891 | 26.9 | 40.7 | 55.4 |
| Home rows | 4,379 | 25.3 | 40.2 | 58.7 |
| Title detail | 6,530 | 37.4 | 58.3 | 81.3 |
| Search | 3,539 | 27.2 | 42.0 | 59.9 |
| Playback heartbeat (write) | 13,007 | 48.1 | 78.2 | 109.4 |
| Add to list (write) | 3,946 | 46.8 | 72.0 | 102.6 |
| Review (write, transactional) | 3,529 | 84.2 | 235.9 | 399.0 |

43,821 requests in 20.0 s (about 2,200 requests per second) with 0 errors. The audit afterwards found 0 duplicate list entries, progress records, or reviews, and 0 titles with wrong rating sums or view counts.

Test inventory, the ratings check and what the latencies mean: [Checks and test inventory in GUIDE](GUIDE.md#checks-and-test-inventory).

## Main limits

- **Known limitation:** deleting a title is not transactional; the title and its reviews, list entries, and progress are removed in separate writes.
- Sign-in, sign-up, and demo requests are rate-limited per IP in memory, so the limit applies to a single server instance.
- These are local numbers and vary with machine load; the hosted instance has not been load-tested, and free Render services sleep when idle.

Full list: [Tests and remaining tradeoffs](GUIDE.md#tests-and-remaining-tradeoffs) · [Technical decisions](GUIDE.md#technical-decisions)

## Credits and licenses

Kinoloft is a portfolio project, not a commercial streaming service, and is not affiliated with the Blender Foundation, Blender Studio, YouTube, or Google.

The code in this repository is available under the [MIT License](LICENSE).

Film, YouTube, font and package credits: [Credits and licenses in GUIDE](GUIDE.md#credits-and-licenses).

[Setup, API, and deployment details](GUIDE.md)
