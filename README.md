<a href="https://siddheshfulawade.com">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img src="assets/hero-dark.svg" width="100%" alt="Siddhesh Fulawade, full stack Java engineer: distributed systems and resilient backends. I engineer systems designed to stay correct under partial failure.">
  </picture>
</a>

<p align="center">
  <a href="https://siddheshfulawade.com"><img src="https://img.shields.io/badge/Portfolio-siddheshfulawade.com-0969da?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/siddhesh-fulawade-761903216/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:hello@siddheshfulawade.com"><img src="https://img.shields.io/badge/Email-hello%40siddheshfulawade.com-1a7f37?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email"></a>
  <img src="https://komarev.com/ghpvc/?username=TheSiddheshFulawade&label=Profile%20views&color=9a6700&style=for-the-badge" alt="Profile views">
</p>

---

### 👋 About me

I'm a **full stack Java engineer** who likes the hard part of backend work: keeping a system **correct when things go wrong**.
Two requests collide, a message arrives twice, a broker restarts, a service dies mid-request. I design that failure path first,
then write the tests that try to break it.

- 🏦 **Now:** Spring Boot microservices for central bank payment systems: ISO 20022 messages, Kafka and IBM MQ pipelines,
  thread-safe transaction processing, and recovery when a dependency fails.
- 🤖 **Before:** cloud and applied-AI backends for an AI startup in Espoo, Finland (remote): Azure Functions, vector search,
  GPT summaries. Earlier, backends for four med-tech research projects at a university lab.
- 🏆 **Rising Star Award**, September 2025.
- 🌍 Open to **backend and full stack engineering roles** where reliability, scale and clean design matter, in any industry.

---

### 🧰 Tech stack

<p align="center">
  <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=java,spring,kafka,postgres,docker,maven,angular,ts,js,html,css,azure,git,githubactions,idea&perline=8" alt="Java, Spring, Kafka, PostgreSQL, Docker, Maven, Angular, TypeScript, JavaScript, HTML, CSS, Azure, Git, GitHub Actions, IntelliJ IDEA"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/IBM%20MQ-052FAD?style=flat-square&logo=ibm&logoColor=white" alt="IBM MQ">
  <img src="https://img.shields.io/badge/Spring%20Batch-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring Batch">
  <img src="https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white" alt="Keycloak">
  <img src="https://img.shields.io/badge/Hazelcast-1A2B3C?style=flat-square" alt="Hazelcast">
  <img src="https://img.shields.io/badge/Resilience4j-555555?style=flat-square" alt="Resilience4j">
  <img src="https://img.shields.io/badge/JUnit%205-25A162?style=flat-square&logo=junit5&logoColor=white" alt="JUnit 5">
  <img src="https://img.shields.io/badge/Testcontainers-2496ED?style=flat-square" alt="Testcontainers">
  <img src="https://img.shields.io/badge/jqwik-property%20tests-8250df?style=flat-square" alt="jqwik property tests">
  <img src="https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white" alt="Flyway">
  <img src="https://img.shields.io/badge/Cloudflare%20Pages-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Pages">
</p>

**What I work with:** event-driven microservices · concurrency control (locks, CAS, optimistic versions) · idempotency ·
transactional outbox and inbox · sagas and compensation · retries and circuit breakers · property-based and chaos testing.

---

### 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

#### [PayFlow](https://github.com/TheSiddheshFulawade/payflow)

Three Spring Boot services run each payment as a **saga over Kafka**: hold the money, check risk, capture.
Transactional **outbox**, idempotent **inbox**, a timeout **sweeper**, Keycloak JWTs and Hazelcast velocity checks.
**Chaos tests** kill a service, restart Kafka or pause the orchestrator mid-batch, then six invariants are checked
against the databases.

`Java 21` `Spring Boot` `Kafka` `PostgreSQL` `Docker Compose`

</td>
<td width="50%" valign="top">

#### [Settlement Lab](https://github.com/TheSiddheshFulawade/settlement-lab)

A Java 21 engine that moves money between accounts from many threads at once: **ordered locking vs lock-free CAS**,
idempotency, a bounded queue with **backpressure**, and an outbox with **retry and circuit breaker** in front of a
deliberately failing downstream ledger. Six invariants checked across a 12-cell scenario matrix.

`Java 21` `Virtual threads` `Resilience4j` `jqwik` `Spring Boot API`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### [Portfolio](https://github.com/TheSiddheshFulawade/portfolio) · [siddheshfulawade.com](https://siddheshfulawade.com)

Angular (standalone, signals, zoneless), prerendered and served from Cloudflare Pages, with interactive in-browser
models of both projects. Spec-driven, with content tests, an end-to-end smoke test, and accessibility and performance budgets.

`Angular` `TypeScript` `SSG` `Playwright` `Cloudflare Pages`

</td>
</tr>
</table>

---

### 🐍 Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TheSiddheshFulawade/TheSiddheshFulawade/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/TheSiddheshFulawade/TheSiddheshFulawade/output/github-snake.svg">
  <img src="https://raw.githubusercontent.com/TheSiddheshFulawade/TheSiddheshFulawade/output/github-snake.svg" width="100%" alt="A snake eating my GitHub contribution graph">
</picture>

---

<p align="center">
  <sub>Building something that has to be right? <a href="mailto:hello@siddheshfulawade.com">Let's talk.</a></sub>
</p>
