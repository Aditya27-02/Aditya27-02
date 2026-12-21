![V Aditya · Backend engineering, algorithms and open source](assets/ascii-intro.svg)

<p align="center"><strong>ABV-IIITM Gwalior &nbsp; / &nbsp; Class of 2030</strong></p>

<p align="center">
  <a href="https://www.linkedin.com/in/v-aditya-354413384">LinkedIn</a> &nbsp; · &nbsp;
  <a href="https://github.com/search?q=is%3Apr+author%3AAditya27-02+is%3Aopen&amp;type=pullrequests">Open pull requests</a> &nbsp; · &nbsp;
  <a href="https://github.com/search?q=is%3Apr+author%3AAditya27-02+is%3Amerged&amp;type=pullrequests">Merged pull requests</a>
</p>

I’m Aditya. I build backend APIs and study algorithms in C and C++. I’m especially interested in what happens when a request gets canceled, data changes mid-load, or two people try to claim the same task.

## Featured project

**[FrostLink](https://github.com/Aditya27-02/FrostLink)** · Node.js, JavaScript and Cedar

A winter relief dispatch prototype. It allocates limited supplies by priority, then checks who can claim or complete each delivery. [Try the local demo](https://github.com/Aditya27-02/FrostLink#quick-start) to see how it handles competing claims.

## Selected open source work

[![Pull request activity — 12 submitted, 5 open, 2 merged and 5 closed unmerged, with a timeline of six selected contributions](assets/timeline.svg)](https://github.com/search?q=is%3Apr+author%3AAditya27-02&type=pullrequests)

<sub>Pull requests by opening date (UTC) · Status as of 21 December 2026</sub>

| Project | The problem I worked on | Pull request |
| :--- | :--- | :--- |
| **Simple Invoicing** · TypeScript | Let users choose a document type before saving an HTML design, so a delivery challan isn’t rejected as an incomplete tax invoice. | [#1878](https://github.com/nikhilb2/simple-invoicing-free-gst-billing-software/pull/1878) |
| **Linedesk** · TypeScript | Include extra calendar dates in availability checks so a meeting added with `RDATE` can’t be booked over. | [#369](https://github.com/linedesk/linedesk/pull/369) |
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
