![V Aditya · Backend engineering, algorithms and open source](assets/aurora-aditya.svg)

<p align="center"><strong>ABV-IIITM Gwalior &nbsp; / &nbsp; Class of 2030</strong></p>

<p align="center">
  <a href="https://www.linkedin.com/in/v-aditya-354413384">LinkedIn</a> &nbsp; · &nbsp;
  <a href="https://github.com/search?q=is%3Apr+author%3AAditya27-02+is%3Aopen&amp;type=pullrequests">Open pull requests</a> &nbsp; · &nbsp;
  <a href="https://github.com/search?q=is%3Apr+author%3AAditya27-02+is%3Amerged&amp;type=pullrequests">Merged pull requests</a>
</p>

## What happens when a query gets canceled?

I like chasing down bugs that only show up when the timing is just right. In [Prometheus #20841](https://github.com/prometheus/prometheus/pull/20841), I wanted to know how much work an iterator would keep doing after the caller had already stopped waiting.

![Local Prometheus test. The original iterator returned 4,095 more series after cancellation. With periodic checks it returned 126.](assets/cancellation.svg)

I canceled a local query after the first of 4,096 series. With periodic checks, the iterator reported `context.Canceled` after another 126 series. Checking more often can stop wasted work sooner, but it also adds overhead to queries that run to completion.

## Selected open source work

| Project | The problem I worked on | Pull request |
| :--- | :--- | :--- |
| **Prometheus** · Go | Stop large index merges when the caller cancels and surface errors from individual inputs. | [#20841](https://github.com/prometheus/prometheus/pull/20841) |
| **Vite** · TypeScript | Catch edits and deletions during a module’s first load, before it appears in the module graph. | [#24411](https://github.com/vitejs/vite/pull/24411) |
| **Conveno** · TypeScript | Added `conveno status --json` for scripts and covered the output with four CLI tests. | [#261](https://github.com/0xPixelNinja/conveno/pull/261) |
| **AURA** · Python | Fixed a path that let students skip reassessment before applying a skill to a new problem. | [#1](https://github.com/jwalith4418-Mj/aura/pull/1) |

## At my workbench

| Focus | What I’m exploring |
| :--- | :--- |
| **Backend** | Building Express APIs backed by PostgreSQL and testing unexpected inputs with Postman. |
| **Algorithms** | Comparing runtime and memory costs of different data structures in C and C++. |
| **Local models** | Streaming model responses with Python and Ollama. |

<details>
<summary><strong>Languages and tools</strong></summary>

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

</details>
