![Awesome Serverless Backend & App Services Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome-Serverless-Backend-App-Services

## Top Serverless Backend & App Services Ecosystem


**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  
*Focused on Backend-as-a-Service (BaaS), Instant REST/GraphQL APIs, Realtime Database Sync, Managed Auth, File Storage & Edge Functions*  
**Last updated: December 2026**


This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Serverless Backend & App Services**. These Backend-as-a-Service (BaaS) platforms accelerate web and mobile app development by providing instant databases, auto-generated REST/GraphQL/realtime APIs, built-in user authentication, role-based access control, object storage, and serverless cloud functions out of the box.


**Examples** include MongoDB Atlas App Services, Supabase, Firebase, AWS Amplify, Appwrite, Nhost, PocketBase, Backendless, Xano, and Convex (the category leaders).


**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted Firebase/Supabase alternatives, single-binary embedded backends, instant PostgreSQL REST/GraphQL engines, headless CMS/BaaS platforms, and local-first sync engines — ideal for full-stack developers, mobile engineers, indie hackers, and startup teams building self-owned backends.


Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.


## 📈 Sector Overview & Market Dynamics

The global **Backend-as-a-Service (BaaS)** and **serverless application platform** market is estimated at **$8.5B–$12.2B in 2026**, growing at a **22%–28% CAGR** driven by mobile/web app proliferation, edge computing adoption, and developer demand for managed backend infrastructure. The sector is **moderately concentrated at the top** — dominated by hyperscale cloud vendors (Google Firebase, AWS Amplify, MongoDB Atlas) and well-funded platform players (Supabase, Appwrite) — while retaining a **vibrant, fragmented open-source layer** (PocketBase, Convex, Nhost, Directus, Strapi) where single-binary backends and local-first sync engines are rapidly gaining traction among indie developers and startups seeking vendor independence.


## ☁️ SaaS/Hosted Platforms

| Platform | Description | Company Size (Revenue / Valuation) | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Firebase](https://firebase.google.com/)** | Comprehensive mobile and web app development platform featuring Cloud Firestore, Realtime Database, Firebase Auth, Cloud Functions, Cloud Messaging, and Hosting. | ~$2.1T+ market cap (Alphabet / Google Cloud); ~$43B+ Google Cloud revenue (FY25) | **Pay-as-you-go (Blaze plan)**: ~$0.18/GB/day Firestore storage; $0.06/100K reads; $0.18/100K writes; $0.40M function invocations | **Spark (Free forever)**: 1 GB Firestore storage, 50K reads/day, 20K writes/day, 20K deletes/day, 10 GB/mo outbound bandwidth, 125K Cloud Functions invocations/mo, 10 GB Hosting storage, 360 MB/day Hosting bandwidth |
| **[AWS Amplify](https://aws.amazon.com/amplify/)** | Full-stack cloud app platform enabling frontend and mobile developers to provision GraphQL/REST APIs, auth, storage, and SSR hosting backed by AWS services. | ~$2.0T+ market cap (Amazon); ~$107B+ AWS revenue (FY25) | **Pay-as-you-go**: $0.15/GB/mo DataStore storage; $0.09/GB/mo API request/response; $0.30/M Lambda@Edge invocations; $0.023/GB Hosting storage | **AWS Free Tier (12 months)**: 1 GB DataStore storage, 15 GB/mo data transfer, 125K Lambda@Edge invocations/mo, 5 GB Hosting storage, 15 GB Hosting bandwidth/mo; **Always Free**: 1M Lambda@Edge requests/mo, 1 GB Hosting storage |
| **[MongoDB Atlas App Services (Realm)](https://www.mongodb.com/atlas/app-services)** | Serverless application backend offering Device Sync, GraphQL/REST data APIs, serverless functions, database triggers, and user authentication atop MongoDB Atlas. | ~$28B+ market cap (MongoDB); ~$1.7B+ revenue (FY25) | **M2 Shared**: $9/mo (2 GB storage, 10K ops/sec); **M10 Dedicated**: $57/mo (10 GB storage, 100K ops/sec); **M30+**: $157+/mo | **M0 Free Forever (Shared)**: 512 MB storage, shared CPU, 100 connections, 10K reads/day, 1K writes/day, 1M sync operations/mo, 1M function executions/mo, 1 GB data transfer/mo |
| **[Supabase Cloud](https://supabase.com/)** | Hosted open-source Firebase alternative providing managed PostgreSQL, authentication, instant REST/GraphQL APIs, realtime subscriptions, vector search, and edge functions. | ~$2B+ valuation (Series B, 2024); ~$50M+ ARR (est. 2025) | **Pro**: $25/mo per project (8 GB DB, 100 GB file storage, 2M edge function invocations, 250M realtime messages); **Team**: $599/mo org | **Free Forever**: 500 MB database, 1 GB file storage, 2M edge function invocations/mo, 50K monthly active users, 1M realtime messages/mo, 50 MB vector storage, 1 project |
| **[Appwrite Cloud](https://cloud.appwrite.io/)** | Managed end-to-end Backend-as-a-Service platform offering databases, authentication, storage, serverless functions, and realtime APIs with multi-language SDKs. | ~$200M+ valuation (Series A, 2023); ~$10M+ ARR (est. 2025) | **Pro**: $15/mo per project (10 GB DB, 50 GB storage, 5M function executions, 10M realtime messages); **Scale**: Custom | **Free Forever**: 1 project, 1 GB database, 5 GB file storage, 1M function executions/mo, 1M realtime messages/mo, 100K MAU, 3 team members |
| **[Convex](https://convex.dev/)** | Reactive, TypeScript-first serverless backend platform offering end-to-end type safety, automatic realtime query caching, ACID transactions, and scheduled functions. | ~$500M+ valuation (Series A, 2024); ~$5M+ ARR (est. 2025) | **Pro**: $25/mo per team (10 GB DB, 50 GB bandwidth, 10M function calls, 100M row reads); **Scale**: Custom | **Free Forever**: 1 project, 100 MB database, 1 GB bandwidth/mo, 1M function calls/mo, 10M row reads/mo, 5 team members, 14-day log retention |
| **[Nhost](https://nhost.io/)** | Open-source-powered GraphQL Backend-as-a-Service uniting PostgreSQL, Hasura GraphQL, authentication, file storage, and serverless functions with Git-based workflows. | ~$100M+ valuation (Seed, 2023); ~$2M+ ARR (est. 2025) | **Pro**: $25/mo per project (2 GB DB, 10 GB storage, 1M function invocations, 10M GraphQL ops); **Team**: $99/mo | **Free Forever**: 1 project, 500 MB database, 1 GB file storage, 1M function invocations/mo, 10M GraphQL operations/mo, 10K MAU |
| **[Xano](https://xano.com/)** | Scalable no-code/low-code backend platform providing a managed PostgreSQL database, visual API builder, authentication, and background task orchestration. | ~$100M+ valuation (Series A, 2023); ~$5M+ ARR (est. 2025) | **Launch**: $85/mo (100K records, 10 GB storage, 1M API calls); **Scale**: $275/mo (1M records, 50 GB, 10M API); **Enterprise**: Custom | **Free Forever**: 10K records, 1 GB storage, 100K API calls/mo, 1 workspace, 1 team member, 7-day log retention |
| **[Backendless](https://backendless.com/)** | Visual app development and mBaaS platform combining a real-time database, codeless API logic, user management, push notifications, and UI builder. | ~$50M+ valuation; ~$5M+ ARR (est. 2025) | **Scale**: $25/mo (1M API calls, 1 GB file storage, 1 GB DB, 50K push); **Pro**: $99/mo (10M API, 10 GB each) | **Free Forever**: 1M API calls/mo, 1 GB file storage, 1 GB database, 50K push notifications/mo, 1 app, 3 team members |
| **[Instant (InstantDB)](https://instantdb.com/)** | Modern client-side database and serverless sync backend bringing local-first optimistic updates, relational queries, and auth to React and mobile apps. | ~$50M+ valuation (Seed, 2024); ~$1M+ ARR (est. 2025) | **Pro**: $49/mo per project (1M docs, 10 GB storage, 10M sync ops); **Team**: $199/mo | **Free Forever**: 1 project, 10K documents, 1 GB storage, 1M sync operations/mo, 10K MAU, 14-day history |


## 💻 Open-Source GitHub Projects

| Project | GitHub_Stars | Description |
| :--- | :--- | :--- |
| **[Supabase (`supabase/supabase`)](https://github.com/supabase/supabase)** [![GitHub_Stars](https://img.shields.io/github/stars/supabase/supabase?style=social&color=white)](https://github.com/supabase/supabase/stargazers) | 72K+ | Flagship open-source Firebase alternative built around PostgreSQL, PostgREST, GoTrue auth, Realtime Elixir servers, S3-compatible storage, and Deno Edge Functions. |
| **[Appwrite (`appwrite/appwrite`)](https://github.com/appwrite/appwrite)** [![GitHub_Stars](https://img.shields.io/github/stars/appwrite/appwrite?style=social&color=white)](https://github.com/appwrite/appwrite/stargazers) | 45K+ | All-in-one, self-hosted Backend-as-a-Service platform providing databases, 30+ auth methods, file storage with image transformations, messaging, and 15+ function runtimes. |
| **[PocketBase](https://github.com/pocketbase/pocketbase)** [![GitHub_Stars](https://img.shields.io/github/stars/pocketbase/pocketbase?style=social&color=white)](https://github.com/pocketbase/pocketbase/stargazers) | 38K+ | Ultra-lightweight open-source backend compiled into a single Go binary featuring embedded SQLite, realtime subscriptions, built-in auth, file storage, and an admin dashboard. |
| **[Directus](https://github.com/directus/directus)** [![GitHub_Stars](https://img.shields.io/github/stars/directus/directus?style=social&color=white)](https://github.com/directus/directus/stargazers) | 28K+ | Open-source composable data platform and headless BaaS wrapping any SQL database with instant REST/GraphQL APIs, auth, file asset management, and an intuitive Data Studio. |
| **[Strapi](https://github.com/strapi/strapi)** [![GitHub_Stars](https://img.shields.io/github/stars/strapi/strapi?style=social&color=white)](https://github.com/strapi/strapi/stargazers) | 62K+ | Leading open-source Node.js headless CMS and API backend enabling rapid content-type modeling, customizable REST/GraphQL endpoints, RBAC, and media management. |
| **[Hasura GraphQL Engine](https://github.com/hasura/graphql-engine)** [![GitHub_Stars](https://img.shields.io/github/stars/hasura/graphql-engine?style=social&color=white)](https://github.com/hasura/graphql-engine/stargazers) | 33K+ | Blazing-fast open-source GraphQL and REST API server that instantly exposes PostgreSQL, MySQL, SQL Server, and MongoDB schemas with granular role-based permissions. |
| **[Parse Server](https://github.com/parse-community/parse-server)** [![GitHub_Stars](https://img.shields.io/github/stars/parse-community/parse-server?style=social&color=white)](https://github.com/parse-community/parse-server/stargazers) | 22K+ | Battle-tested open-source Backend-as-a-Service framework (originating from Facebook Parse) providing MongoDB/PostgreSQL data storage, push notifications, Cloud Code, and LiveQueries. |
| **[Convex Open Source (`get-convex/convex-backend`)](https://github.com/get-convex/convex-backend)** [![GitHub_Stars](https://img.shields.io/github/stars/get-convex/convex-backend?style=social&color=white)](https://github.com/get-convex/convex-backend/stargazers) | 12K+ | Open-source reactive backend engine written in Rust delivering deterministic TypeScript queries/mutations, realtime subscriptions, file storage, and cron jobs. |
| **[PostgREST](https://github.com/PostgREST/postgrest)** [![GitHub_Stars](https://img.shields.io/github/stars/PostgREST/postgrest?style=social&color=white)](https://github.com/PostgREST/postgrest/stargazers) | 21K+ | Standalone open-source web server that turns any PostgreSQL database directly into a fast, standards-compliant RESTful API with JWT authentication and row-level security. |
| **[Payload CMS](https://github.com/payloadcms/payload)** [![GitHub_Stars](https://img.shields.io/github/stars/payloadcms/payload?style=social&color=white)](https://github.com/payloadcms/payload/stargazers) | 18K+ | Code-first, TypeScript-native open-source headless CMS and application framework offering instant REST/GraphQL/Local APIs, authentication, and file storage on Postgres or MongoDB. |
| **[Amplication](https://github.com/amplication/amplication)** [![GitHub_Stars](https://img.shields.io/github/stars/amplication/amplication?style=social&color=white)](https://github.com/amplication/amplication/stargazers) | 14K+ | Open-source backend development platform that auto-generates production-ready Node.js/.NET microservices with GraphQL/REST APIs, Prisma, auth, and Kafka integration. |
| **[ElectricSQL](https://github.com/electric-sql/electric)** [![GitHub_Stars](https://img.shields.io/github/stars/electric-sql/electric?style=social&color=white)](https://github.com/electric-sql/electric/stargazers) | 8K+ | Open-source Postgres sync engine enabling local-first, reactive web and mobile applications to sync subsets of PostgreSQL data directly into client-side SQLite/state. |
| **[PowerSync](https://github.com/powersync-ja/powersync)** [![GitHub_Stars](https://img.shields.io/github/stars/powersync-ja/powersync?style=social&color=white)](https://github.com/powersync-ja/powersync/stargazers) | 4K+ | Open-source sync layer bridging backend PostgreSQL/MongoDB databases with client-side SQLite for offline-first mobile and web apps with conflict resolution. |
| **[RxDB](https://github.com/pubkey/rxdb)** [![GitHub_Stars](https://img.shields.io/github/stars/pubkey/rxdb?style=social&color=white)](https://github.com/pubkey/rxdb/stargazers) | 20K+ | Reactive, offline-first JavaScript client database supporting real-time replication protocols with Supabase, GraphQL, CouchDB, and custom REST backends. |
| **[Apache CouchDB](https://github.com/apache/couchdb)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/couchdb?style=social&color=white)](https://github.com/apache/couchdb/stargazers) | 5K+ | Pioneering open-source document database engineered around HTTP/JSON APIs and multi-master replication protocol for seamless offline-first mobile sync (PouchDB). |
| **[TrailBase](https://github.com/trailbaseio/trailbase)** [![GitHub_Stars](https://img.shields.io/github/stars/trailbaseio/trailbase?style=social&color=white)](https://github.com/trailbaseio/trailbase/stargazers) | 3K+ | Blazing-fast, single-executable open-source application server written in Rust combining SQLite, V8/JS runtime, auth, admin UI, and sub-millisecond REST/realtime APIs. |
| **[Supabase Edge Runtime (`supabase/edge-runtime`)](https://github.com/supabase/edge-runtime)** [![GitHub_Stars](https://img.shields.io/github/stars/supabase/edge-runtime?style=social&color=white)](https://github.com/supabase/edge-runtime/stargazers) | 2K+ | Open-source Deno-based server for running globally distributed or self-hosted TypeScript/JavaScript edge functions and WebAssembly workloads. |
| **[Novu](https://github.com/novuhq/novu)** [![GitHub_Stars](https://img.shields.io/github/stars/novuhq/novu?style=social&color=white)](https://github.com/novuhq/novu/stargazers) | 35K+ | Open-source notification infrastructure providing unified APIs and in-app notification centers across email, SMS, push, and chat for serverless app backends. |
| **[FeathersJS](https://github.com/feathersjs/feathers)** [![GitHub_Stars](https://img.shields.io/github/stars/feathersjs/feathers?style=social&color=white)](https://github.com/feathersjs/feathers/stargazers) | 14K+ | Lightweight open-source real-time API and microservice framework for TypeScript/JavaScript automatically exposing database services over REST and WebSockets. |
| **[Kuzzle](https://github.com/kuzzleio/kuzzle)** [![GitHub_Stars](https://img.shields.io/github/stars/kuzzleio/kuzzle?style=social&color=white)](https://github.com/kuzzleio/kuzzle/stargazers) | 3K+ | Open-source backend platform tailored for web, mobile, and IoT applications featuring real-time pub/sub, geofencing, Elasticsearch/Redis persistence, and RBAC. |


### Additional Strong Open-Source Options

- **[Better Auth](https://github.com/better-auth/better-auth)** for a comprehensive, framework-agnostic TypeScript authentication and authorization library with passkeys, 2FA, and multi-tenancy.
- **[MinIO](https://github.com/minio/minio)** for high-performance, S3-compatible object storage powering self-hosted user file uploads, media assets, and backups.
- **[Imgproxy](https://github.com/imgproxy/imgproxy)** for fast, secure on-the-fly image resizing, cropping, and WebP/AVIF conversion alongside BaaS storage buckets.
- **[ntfy / Gotify](https://github.com/binwiederhier/ntfy)** for lightweight, self-hosted HTTP-based push notification services for mobile and desktop applications.
- **[n8n](https://github.com/n8n-io/n8n)** for visual webhook orchestration, background cron jobs, and third-party SaaS integrations triggered by database events.
- **[WunderGraph](https://github.com/wundergraph/wundergraph)** for BFF (Backend-for-Frontend) framework unifying GraphQL, REST, and databases into a type-safe, secure API layer.
- **[Graphile](https://github.com/graphile/postgraphile)** for instant, high-performance GraphQL API generation from PostgreSQL schemas with plugin extensibility.
- **[Turso / libSQL](https://github.com/tursodatabase/libsql)** for embedded, replicated SQLite fork enabling edge-native, multi-region database deployments.
- **[SurrealDB](https://github.com/surrealdb/surrealdb)** for multi-model database (document, graph, relational) with realtime queries, WebSocket sync, and edge deployment.
- **[FerretDB](https://github.com/FerretDB/FerretDB)** for open-source MongoDB alternative built on PostgreSQL, enabling MongoDB wire protocol compatibility.


**Frameworks for building custom systems**: Combine **Supabase** or **Appwrite** (full-featured self-hosted BaaS), **PocketBase** or **TrailBase** (single-binary SQLite app backends), **Hasura** or **PostgREST** (instant GraphQL/REST APIs over PostgreSQL), **ElectricSQL** (local-first client sync), **MinIO + Novu** (file storage & multi-channel notifications), and **n8n** (workflow automation) for a complete open-source Serverless Backend & App Services stack.


## 🤝 How to Contribute


1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.


Star the repo if you find it useful!


## ⚠️ Disclaimer


- This is a **community-curated** list — not exhaustive and not an endorsement.
- Pricing, free tiers, and company valuations are estimates based on publicly available data as of December 2026; verify current offerings on official sites before making decisions.
- Open-source projects may include software with varying licenses, quality, and maintenance status; verify before adopting in production.
- Commercial platforms have their own terms, pricing, and review policies—check current offerings on official sites.


## 💖 Support


Thank you for exploring **Awesome-Serverless-Backend-App-Services**! If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your backend & serverless community
- ☕ **[Buy me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007)**


## 📊 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Serverless-Backend-App-Services&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Serverless-Backend-App-Services&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Serverless-Backend-App-Services&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Serverless-Backend-App-Services&type=date&legend=top-left)
