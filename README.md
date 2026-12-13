![V Aditya · Backend engineering, algorithms and open source](assets/aurora-name-reveal.svg)

<p align="center"><strong>ABV-IIITM Gwalior &nbsp; / &nbsp; Class of 2030</strong></p>

<p align="center">
  <a href="https://www.linkedin.com/in/v-aditya-354413384">LinkedIn</a> &nbsp; · &nbsp;
  <a href="https://github.com/search?q=is%3Apr+author%3AAditya27-02+is%3Aopen&amp;type=pullrequests">Open pull requests</a> &nbsp; · &nbsp;
  <a href="https://github.com/search?q=is%3Apr+author%3AAditya27-02+is%3Amerged&amp;type=pullrequests">Merged pull requests</a>
</p>

I’m Aditya. I build backend APIs and study algorithms in C and C++. Lately I’ve been digging into two timing problems in open source projects — what happens when a query stops early, and what happens when a file changes while it’s still loading.

## Selected open source work

![Merged in AURA and Conveno, open in Prometheus and Vite](assets/timeline.svg)

<sub>Pull requests by opening date (UTC) · Status as of 14 December 2026</sub>

| Project | The problem I worked on | Pull request |
| :--- | :--- | :--- |
| **Prometheus** · Go | Stop large index merges when the caller cancels and surface errors from individual inputs. | [#20841](https://github.com/prometheus/prometheus/pull/20841) |
| **Vite** · TypeScript | Catch edits and deletions during a module’s first load, before it appears in the module graph. | [#24411](https://github.com/vitejs/vite/pull/24411) |
| **Conveno** · TypeScript | Added `conveno status --json` for scripts and covered the output with four CLI tests. | [#261](https://github.com/0xPixelNinja/conveno/pull/261) |
| **AURA** · Python | Fixed a path that let students skip reassessment before applying a skill to a new problem. | [#1](https://github.com/jwalith4418-Mj/aura/pull/1) |

## What happens when a query gets canceled?

I like chasing down bugs that only show up when the timing is just right. In [Prometheus #20841](https://github.com/prometheus/prometheus/pull/20841), I wanted to know how much work an iterator would keep doing after the caller had already stopped waiting.

![Local Prometheus test. The original iterator returned 4,095 more series after cancellation. With periodic checks it returned 126.](assets/cancellation.svg)

I canceled a local query after the first of 4,096 series. With periodic checks, the iterator reported `context.Canceled` after another 126 series. Checking more often can stop wasted work sooner, but it also adds overhead to queries that run to completion.

## At my workbench

| Focus | What I’m exploring |
| :--- | :--- |
| **Backend** | Building Express APIs backed by PostgreSQL and testing unexpected inputs with Postman. |
| **Algorithms** | Comparing runtime and memory costs of different data structures in C and C++. |
| **Local models** | Streaming model responses with Python and Ollama. |

![C, C++, Go, Python, JavaScript, TypeScript, Node.js, Express, PostgreSQL, Git, Postman and Ollama](assets/toolkit.svg)
