<a href="https://www.linkedin.com/in/ilian-buhovets-09b680335/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ilian-dark.svg">
    <img src="assets/ilian.svg" width="100%" alt="Ilian Buhovets — Software Engineer · Go / DevOps / SRE · LinkedIn QR code">
  </picture>
</a>


<p align="center">
  <a href="https://www.linkedin.com/in/ilian-buhovets-09b680335/">LinkedIn</a> ·
  <a href="mailto:gorni819@gmail.com">Email</a> ·
  <a href="https://leetcode.com/u/ilian_buh/">LeetCode</a>
</p>

## About me

I build backend services in **Go** and work on **DevOps and SRE**. I’m particularly interested in how distributed systems behave under load and how to keep them reliable.

I deploy services to Kubernetes, automate releases and use metrics, logs and traces to diagnose production issues. I also build web applications with **Angular**, **React** and **TypeScript**.

## Tech stack

### Backend & data

| Domain | Technologies |
| :--- | :--- |
| **Languages** | Go · Python · C |
| **APIs & protocols** | REST · gRPC · GraphQL · WebSocket · OpenAPI · Protobuf |
| **Databases** | PostgreSQL · ClickHouse · SQLite |
| **Messaging** | Apache Kafka · RabbitMQ · NATS JetStream |
| **Caching** | Redis |
| **Search** | Elasticsearch · OpenSearch · Meilisearch |

### DevOps & SRE

| Domain | Technologies |
| :--- | :--- |
| **Infrastructure** | Linux · Bash · NGINX |
| **Containers** | Docker · Docker Compose · Kubernetes · Helm |
| **CI/CD & GitOps** | GitLab CI/CD · Jenkins · Argo CD |
| **Monitoring** | Prometheus · Grafana |
| **Logging** | VictoriaLogs · Loki · ELK Stack |
| **Telemetry** | OpenTelemetry |

### Frontend

| Domain | Technologies |
| :--- | :--- |
| **Core** | TypeScript · JavaScript · HTML · CSS |
| **Angular** | RxJS · NgRx · Angular Material |
| **React** | Next.js · Redux Toolkit · React Router · React Hook Form |
| **UI & design** | SCSS · Tailwind CSS · shadcn/ui · MUI · Figma |
| **Build & test** | Vite · Webpack · Jest |

## Selected projects

**[Post service](https://github.com/IlianBuh/Post-service)**<br>
The Go service saves each new post and its event in one [PostgreSQL transaction](https://github.com/IlianBuh/Post-service/blob/main/internal/storage/postgres/postgres.go). A [background worker](https://github.com/IlianBuh/Post-service/blob/main/internal/service/event-worker/worker.go) publishes the events to Kafka in batches.

**[GraphQL gateway](https://github.com/IlianBuh/GraphQL)**<br>
[Go resolvers](https://github.com/IlianBuh/GraphQL/blob/main/internal/graph/schema.resolvers.go) translate sign-up, profile lookup and follow requests into gRPC calls to the [account service](https://github.com/IlianBuh/SSO_Service).

**[SSO service](https://github.com/IlianBuh/SSO_Service)**<br>
A Go service for account registration, authentication and user profiles over gRPC.

**[Angular client](https://github.com/IlianBuh/Blogs-Front-End)**<br>
Readers can [search for authors](https://github.com/IlianBuh/Blogs-Front-End/blob/main/src/components/search/users/search-users.component.ts) by username or open an author’s profile directly from a post. The client uses RxJS for API calls and Angular Router for navigation.

<details>
  <summary>LeetCode stats</summary>
  <br>
  <a href="https://leetcode.com/u/ilian_buh/">
    <img src="https://leetcard.jacoblin.cool/ilian_buh?theme=dark" width="500" alt="Ilian’s LeetCode statistics">
  </a>
</details>
