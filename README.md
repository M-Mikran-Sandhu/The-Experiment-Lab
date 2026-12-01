# The Experiment Lab

My experiments, documented here as I build and test them.

A 30-day software engineering sprint, 28 November to 27 December 2026, building 5 projects from scratch, based on YouTube tutorials, with daily build blocks.

## Tracking board

https://github.com/users/M-Mikran-Sandhu/projects/1

## The 5 projects

| Project | Status | Due | What it is |
|---------|--------|-----|------------|
| SearXNG, Private Search Engine | Done, 29 November 2026 | 4 December 2026 | Private search engine with SearXNG, an open source metasearch engine, deployed with Docker Compose on a local Ubuntu Server. Generated a secret key, brought up caddy, searxng, and redis containers, verified search locally, and configured settings.yml with method set to GET and selected search engines. |
| Mem0 plus Qdrant, Self-Learning AI Agent | In progress | 4 December 2026 | Spin up Qdrant vector database in Docker and build a Python AI agent using open-source Mem0 that summarizes conversations, extracts facts, and persists, updates, and deletes memories across separate sessions. |
| Redis Clone in Java | To do | 11 December 2026 | Build a TCP server listening on port 6379 that parses the Redis Serialization Protocol (RESP), handles concurrent clients, and supports PING, ECHO, SET, and GET using ConcurrentHashMap. |
| Database from Scratch | To do | 18 December 2026 | Implement core database engine internals from scratch, including B+ Tree indexing, an LRU cache, and a Bloom filter for fast key lookups. |
| C Compiler in C | To do | 27 December 2026 | Build a lexer, a recursive-descent parser generating an Abstract Syntax Tree (AST), a Trie symbol table, and assembly code generation that compiles a basic C program into a working executable binary. |

## SearXNG, done

- Deployed with Docker Compose on a local Ubuntu Server, not a remote Virtual Private Server (VPS).
- Containers running: caddy, searxng, redis.
- Search verified locally, settings.yml configured, method GET.
- Completed 29 November 2026, one day early in the sprint.
- Repo: https://github.com/searxng/searxng
- LinkedIn post: https://www.linkedin.com/feed/update/urn:li:activity:7532873983939993600/
- LinkedIn article: https://www.linkedin.com/pulse/i-built-my-own-private-search-engine-here-why-worth-doing-sandhu-ncd8f/

## Why this lab exists

As a full stack developer, building software is not new to me. But going back and documenting my experiments like this, project by project, gives me a real sense of achievement now when I do them.
