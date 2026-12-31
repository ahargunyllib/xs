# xs

My X(s): the systems I use every day, built from scratch to learn how they work.

Each folder is its own project with its own README. Nothing is shared between them. When one project needs another, it talks to it over the network. Everything is in Go, except React and Redux, which are in TypeScript.

These are for learning, not for production.

## Roadmap

Build stage 1 in order. After that, skip around freely, as long as the projects under "Needs" in an issue are done.

### 1. Foundations

Parsing, TCP and concurrency.

- [ ] **JSON parser**: accepts valid JSON and explains what is wrong with the rest ([ref][cc-json])
- [ ] **Load tester**: measures throughput and latency, and benchmarks the other projects ([ref][cc-load])
- [ ] **HTTP server**: HTTP/1.1 straight on TCP ([ref][cc-web], [ref][crafters-http])
- [ ] **Load balancer**: spreads HTTP traffic and survives a backend going down ([ref][cc-lb])
- [ ] **Redis**: an in-memory store that works with the real `redis-cli` ([ref][cc-redis], [ref][crafters-redis])
- [ ] **Rate limiter**: one accurate limit across many instances, stored in my Redis ([ref][cc-rate], [ref][bbg-rate])
- [ ] **URL shortener**: short links behind my load balancer, cached in my Redis ([ref][cc-url], [ref][bbg-url])

### 2. Data on disk

Files, crashes and indexes.

- [ ] **Compression tool**: Huffman coding that gives back the exact same file ([ref][cc-huffman])
- [ ] **Bitcask**: a simple log-based key-value store, as a warm-up for the next one ([ref][cc-bitcask])
- [ ] **Key-value database**: an LSM tree that keeps every confirmed write after a crash ([ref][bbg-kv])
- [ ] **Git**: commits that the real `git` can read ([ref][cc-git], [ref][crafters-git])
- [ ] **SQL database**: a B+tree with a small part of SQL on top ([ref][byo-db], [ref][crafters-sqlite])
- [ ] **Object storage**: an S3-style server that works with the AWS CLI ([ref][bbg-s3])

### 3. Web and search

Protocols, crawling and ranking.

- [ ] **Memcached**: a simpler cache, to compare with my Redis ([ref][cc-memcached])
- [ ] **DNS resolver**: finds an address starting from the root servers ([ref][cc-dns])
- [ ] **Forward proxy**: fetches pages for a client, with HTTPS tunnels and a blocklist ([ref][cc-proxy])
- [ ] **Uptime monitoring**: checks sites on a schedule and reports when one goes down ([ref][cc-uptime])
- [ ] **Web crawler**: crawls politely and never fetches a page twice ([ref][bbg-crawler])
- [ ] **Search engine**: an inverted index with ranked results ([ref][ir-book])
- [ ] **Search autocomplete**: the top suggestions as you type ([ref][bbg-autocomplete])

### 4. AI

Models, tools and agents.

- [ ] **LLM chatbot**: streaming, history and a context limit ([ref][cc-chatbot])
- [ ] **MCP server**: gives an AI agent tools it can call ([ref][cc-mcp])
- [ ] **Coding agent**: a small Claude Code that reads, edits and runs code ([ref][crafters-claude])

### 5. Distributed systems

Many machines, and what happens when one fails.

- [ ] **Unique ID generator**: sortable IDs from many machines without a clash ([ref][bbg-id])
- [ ] **Distributed cache**: consistent hashing across several nodes ([ref][bbg-hash])
- [ ] **Message queue**: a log with topics, partitions and consumer groups ([ref][bbg-queue], [ref][crafters-kafka])
- [ ] **Metrics system**: collects, stores and queries time series, with alerts ([ref][bbg-metrics])
- [ ] **Raft**: leader election and a log that survives losing a node ([ref][raft-home])

### 6. Products

Whole products on top of the earlier projects.

- [ ] **Leaderboard**: live ranks for many players ([ref][bbg-leaderboard])
- [ ] **Realtime chat**: messages arrive in order, even after a reconnect ([ref][cc-chat], [ref][bbg-chat])
- [ ] **Notification system**: sends through several channels, and retries until each message is out ([ref][bbg-notification])
- [ ] **News feed**: fan-out on write and on read, compared ([ref][bbg-feed])
- [ ] **Proximity service**: finds places near a location ([ref][bbg-proximity])
- [ ] **Payment system**: never charges twice, and its ledger always balances ([ref][bbg-payment])

### 7. Languages and tools

Compilers and the terminal.

- [ ] **Regex engine**: matches in linear time ([ref][go-regex])
- [ ] **Template engine**: variables, loops, conditions and safe escaping ([ref][tiny-compiler])
- [ ] **Interpreter**: a small programming language ([ref][crafters-interpreter])
- [ ] **Language server**: errors, hover and go to definition for my language ([ref][cc-lsp])
- [ ] **Shell**: pipes, redirects and job control ([ref][cc-shell], [ref][crafters-shell])
- [ ] **Text editor**: edits files in the terminal, with undo and search ([ref][cc-editor])

### 8. Deep dives

User interfaces, the kernel, the network and the model.

- [ ] **React**: rendering, reconciliation and hooks ([ref][pomb-react])
- [ ] **Redux**: a predictable store that works with my React ([ref][zapier-redux])
- [ ] **Web browser**: turns simple HTML and CSS into pixels ([ref][browser-book])
- [ ] **Container runtime**: runs an isolated process with Linux namespaces and cgroups ([ref][cc-docker], [ref][infoq-container])
- [ ] **Emulator**: runs programs made for another machine ([ref][chip8-guide])
- [ ] **Firewall**: allows or drops packets by rule ([ref][crafters-firewall])
- [ ] **TCP/IP stack**: from Ethernet frames to a working TCP connection ([ref][tcp-stack])
- [ ] **Inference engine**: runs a small language model ([ref][crafters-inference])

A project is done when it passes its acceptance tests and its README covers how it works, its trade-offs, its benchmarks and what it does not handle.

## Read first

Each issue lists its own reading. These help with all of them:

- [Learn Concurrency][go-concurrency]: the beginner part, before the first project
- [Data Race Detector][go-race]: what `go test -race` finds, and what it misses
- [Designing Data-Intensive Applications][ddia]: one chapter at a time, when a project needs it

Read for two or three hours at most, build a bad first version, then go back to the text.

## References

The project ideas come from these. The requirements and acceptance tests are written for this repo.

- [Coding Challenges][cc] by John Crickett: short project briefs
- [CodeCrafters][crafters]: projects split into small stages
- [build-your-own-x][byox]: a collection of tutorials, grouped by what you build
- [ByteByteGo: System Design Interview][bbg]: design choices and trade-offs

[cc]: https://codingchallenges.fyi/challenges/intro
[cc-lb]: https://codingchallenges.fyi/challenges/challenge-load-balancer
[cc-load]: https://codingchallenges.fyi/challenges/challenge-load-tester
[cc-web]: https://codingchallenges.fyi/challenges/challenge-webserver
[cc-redis]: https://codingchallenges.fyi/challenges/challenge-redis
[cc-rate]: https://codingchallenges.fyi/challenges/challenge-rate-limiter
[cc-dns]: https://codingchallenges.fyi/challenges/challenge-dns-resolver
[cc-bitcask]: https://codingchallenges.fyi/challenges/challenge-bitcask
[cc-git]: https://codingchallenges.fyi/challenges/challenge-git
[cc-docker]: https://codingchallenges.fyi/challenges/challenge-docker
[cc-mcp]: https://codingchallenges.fyi/challenges/challenge-mcp-server
[crafters]: https://codecrafters.io
[crafters-http]: https://app.codecrafters.io/courses/http-server/overview
[crafters-redis]: https://app.codecrafters.io/courses/redis/overview
[crafters-sqlite]: https://app.codecrafters.io/courses/sqlite/overview
[crafters-git]: https://app.codecrafters.io/courses/git/overview
[crafters-kafka]: https://app.codecrafters.io/courses/kafka/overview
[crafters-interpreter]: https://app.codecrafters.io/courses/interpreter/overview
[crafters-claude]: https://app.codecrafters.io/courses/claude-code/overview
[crafters-inference]: https://app.codecrafters.io/courses/inference-engine/overview
[byox]: https://github.com/codecrafters-io/build-your-own-x
[byo-db]: https://build-your-own.org/database/
[infoq-container]: https://www.infoq.com/articles/build-a-container-golang
[pomb-react]: https://pomb.us/build-your-own-react/
[bbg]: https://bytebytego.com/courses/system-design-interview/foreword
[bbg-rate]: https://bytebytego.com/courses/system-design-interview/design-a-rate-limiter
[bbg-kv]: https://bytebytego.com/courses/system-design-interview/design-a-key-value-store
[bbg-s3]: https://bytebytego.com/courses/system-design-interview/s3-like-object-storage
[bbg-id]: https://bytebytego.com/courses/system-design-interview/design-a-unique-id-generator-in-distributed-systems
[bbg-hash]: https://bytebytego.com/courses/system-design-interview/design-consistent-hashing
[bbg-queue]: https://bytebytego.com/courses/system-design-interview/distributed-message-queue
[bbg-metrics]: https://bytebytego.com/courses/system-design-interview/metrics-monitoring-and-alerting-system
[bbg-crawler]: https://bytebytego.com/courses/system-design-interview/design-a-web-crawler
[cc-proxy]: https://codingchallenges.fyi/challenges/challenge-forward-proxy
[cc-memcached]: https://codingchallenges.fyi/challenges/challenge-memcached
[cc-huffman]: https://codingchallenges.fyi/challenges/challenge-huffman
[cc-url]: https://codingchallenges.fyi/challenges/challenge-url-shortener
[cc-uptime]: https://codingchallenges.fyi/challenges/challenge-uptime-monitoring
[cc-chat]: https://codingchallenges.fyi/challenges/challenge-realtime-chat
[cc-json]: https://codingchallenges.fyi/challenges/challenge-json-parser
[cc-lsp]: https://codingchallenges.fyi/challenges/challenge-lsp
[cc-shell]: https://codingchallenges.fyi/challenges/challenge-shell
[cc-editor]: https://codingchallenges.fyi/challenges/challenge-text-editor
[cc-chatbot]: https://codingchallenges.fyi/challenges/challenge-llm.chatbot
[crafters-firewall]: https://app.codecrafters.io/courses/firewall/overview
[crafters-shell]: https://app.codecrafters.io/courses/shell/overview
[bbg-autocomplete]: https://bytebytego.com/courses/system-design-interview/design-a-search-autocomplete-system
[bbg-url]: https://bytebytego.com/courses/system-design-interview/design-a-url-shortener
[bbg-leaderboard]: https://bytebytego.com/courses/system-design-interview/real-time-gaming-leaderboard
[bbg-chat]: https://bytebytego.com/courses/system-design-interview/design-a-chat-system
[bbg-notification]: https://bytebytego.com/courses/system-design-interview/design-a-notification-system
[bbg-feed]: https://bytebytego.com/courses/system-design-interview/design-a-news-feed-system
[bbg-proximity]: https://bytebytego.com/courses/system-design-interview/proximity-service
[bbg-payment]: https://bytebytego.com/courses/system-design-interview/payment-system
[tcp-stack]: http://www.saminiir.com/lets-code-tcp-ip-stack-1-ethernet-arp/
[go-regex]: https://rhaeguard.github.io/posts/regex
[zapier-redux]: https://zapier.com/engineering/how-to-build-redux/
[raft-home]: https://raft.github.io/
[ir-book]: https://nlp.stanford.edu/IR-book/html/htmledition/irbook.html
[tiny-compiler]: https://github.com/hazbo/the-super-tiny-compiler
[chip8-guide]: https://tobiasvl.github.io/blog/write-a-chip-8-emulator/
[browser-book]: https://browser.engineering/
[go-concurrency]: https://go.googlesource.com/wiki/+/3a883e16fe92849193b855116b55529846844d98/LearnConcurrency.md
[go-race]: https://go.dev/doc/articles/race_detector
[ddia]: https://martin.kleppmann.com/2026/03/24/designing-data-intensive-applications-2e.html
