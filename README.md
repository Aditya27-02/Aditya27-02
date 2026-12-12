![Aditya — Backend development and open source](assets/header.svg)

<p align="center">
  <strong>Second-year student at ABV-IIITM Gwalior · Class of 2030</strong><br>
  I like chasing down bugs that only show up when the timing is just right.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/v-aditya-354413384"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square"></a>
  <a href="https://github.com/search?q=is%3Apr+author%3AAditya27-02+is%3Aopen&amp;type=pullrequests"><img alt="Open pull requests" src="https://img.shields.io/badge/Open_PRs-12694E?style=flat-square&amp;logo=github&amp;logoColor=white"></a>
  <a href="https://github.com/search?q=is%3Apr+author%3AAditya27-02+is%3Amerged&amp;type=pullrequests"><img alt="Merged pull requests" src="https://img.shields.io/badge/Merged_PRs-7145B9?style=flat-square&amp;logo=github&amp;logoColor=white"></a>
</p>

## 🔀 Selected contributions

| Project | What I worked on | PR |
| :--- | :--- | :--- |
| **Prometheus** · Go | Check for cancellation during large index merges and report errors from individual inputs. | [Proposed · #20841](https://github.com/prometheus/prometheus/pull/20841) |
| **Vite** · TypeScript | Catch edits and deletions that happen while a module is loading for the first time, before it enters the module graph. | [Proposed · #24411](https://github.com/vitejs/vite/pull/24411) |
| **Conveno** · TypeScript | Added `conveno status --json` so scripts can read session data directly. Covered the new output with four CLI tests. | [Merged · #261](https://github.com/0xPixelNinja/conveno/pull/261) |
| **AURA** · Python | Fixed a bug that let students skip a reassessment before demonstrating the same skill on a new problem. | [Merged · #1](https://github.com/jwalith4418-Mj/aura/pull/1) |

<details>
<summary><strong>Behind the Prometheus fix</strong> · What happens after a query is canceled?</summary>

In a local test with 4,096 series, I canceled the query after the first result. The original iterator returned all **4,095** remaining series. With periodic cancellation checks, it returned **126** more before reporting `context.Canceled`.

Checking more often can stop work sooner, but every check adds overhead. The [benchmarks and regression tests](https://github.com/prometheus/prometheus/pull/20841) explore that trade-off.

</details>

## 🧰 Languages and tools

![Go](https://img.shields.io/badge/Go-087E91?logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=171C25)
![C](https://img.shields.io/badge/C-425A78?logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-306998?logo=python&logoColor=white)

![Node.js](https://img.shields.io/badge/Node.js-347743?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-252C37?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?logo=postgresql&logoColor=white)
![Git](https://img.shields.io/badge/Git-C43D22?logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-BE4720?logo=postman&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-252C37?logo=ollama&logoColor=white)

## 🌱 What I’m learning

- **Backend development** — Building REST APIs with Express and PostgreSQL, then testing how they handle unexpected inputs in Postman.
- **Algorithms** — Solving problems in C and C++ and comparing how different data structures affect runtime and memory use.
- **Local models** — Using Python and Ollama to stream responses as a model generates them.
