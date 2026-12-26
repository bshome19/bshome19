<img src="assets/banner.svg" width="100%" alt="Bishweshwar Shome, senior software engineer working in Go and distributed systems. The animation shows RateShield switching from Redis to memory when Redis goes down, and back again.">

I'm a backend engineer in Bengaluru, India, with 7+ years of experience, mostly in Go and Python. I've worked on cloud networking for IBM Cloud VPC, IT asset management APIs and drug-design software. Most recently, at F5, I built AI agents that write unit tests and catch coverage gaps in merge requests.

**I'm open to senior engineering roles.** [Website](https://www.bishweshwar.com) · [LinkedIn](https://www.linkedin.com/in/bshome19/) · [Medium](https://medium.com/@bshome19) · [Email](mailto:bshome19@gmail.com)

## RateShield

[![Go Reference](https://pkg.go.dev/badge/github.com/bshome19/rateshield.svg)](https://pkg.go.dev/github.com/bshome19/rateshield)
[![CI](https://github.com/bshome19/rateshield/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/bshome19/rateshield/actions/workflows/ci.yml?query=branch%3Amain)

[RateShield](https://github.com/bshome19/rateshield) is my main open-source project: rate limiting for Go services that keeps working when Redis goes down. A circuit breaker moves each server to in-memory limits, then back to Redis when it recovers.

- Middleware for `net/http`, Gin, Fiber, Echo and Chi
- Token bucket, fixed window, sliding window counter and sliding window log
- No dependencies in the core module

```bash
go get github.com/bshome19/rateshield
```

## More projects

| Project | What it is | Built with |
| :--- | :--- | :--- |
| [bishweshwar.com](https://github.com/bshome19/bishweshwar-com) | My site, with a free [system design course](https://www.bishweshwar.com/learn/) and [interactive simulators](https://www.bishweshwar.com/learn/playground/) for caching, consistent hashing, rate limiting and more | Astro, TypeScript |
| [invaders](https://github.com/bshome19/invaders) | Space Invaders in the terminal, with sound, written while learning Rust | Rust |
| [programming-languages-with-db](https://github.com/bshome19/programming-languages-with-db) | A small REST API with separate handler and repository layers | Go, Fiber, GORM |

## Writing

- [Multi-tier failover in distributed rate limiting systems](https://www.bishweshwar.com/blog/multi-tier-failover-distributed-rate-limiting)
- [Quantum genetic algorithm for combinatorial optimization](https://www.bishweshwar.com/blog/quantum-genetic-algorithm-knapsack)
- [Working with databases: REST APIs in Go Fiber using GORM](https://www.bishweshwar.com/blog/rest-apis-go-fiber-gorm-database)

## Tools I use

- **Languages:** Go, Python, SQL, Bash, and Rust, which I'm still learning
- **Backend:** gRPC, REST, Gin, Fiber, Goa, Flask
- **Data:** Redis, PostgreSQL, MySQL, MongoDB
- **Infrastructure:** AWS, GCP, Docker, Terraform

Outside work, I enjoy chess, trekking and photography, and I'm exploring quantum computing.
