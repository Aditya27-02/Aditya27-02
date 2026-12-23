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

[View merged contributions](https://github.com/search?q=is%3Apr+author%3AAditya27-02+-user%3AAditya27-02+is%3Apublic+is%3Amerged&type=pullrequests) · [View open pull requests](https://github.com/search?q=is%3Apr+author%3AAditya27-02+-user%3AAditya27-02+is%3Apublic+is%3Aopen&type=pullrequests)

### Merged

| Project | What changed | PR |
| :--- | :--- | :--- |
| **Flight Shield** | The cache now removes expired entries before evicting a live entry when it reaches capacity. | [#67](https://github.com/mayankcodes-dev/flight-shield/pull/67) |
| **Simple Invoicing** · TypeScript | Imported HTML opens as a draft so users can choose the document type before saving. | [#1878](https://github.com/nikhilb2/simple-invoicing-free-gst-billing-software/pull/1878) |
| **Conveno** · TypeScript | Added `conveno status --json` for scripts and covered the output with four CLI tests. | [#261](https://github.com/0xPixelNinja/conveno/pull/261) |
| **AURA** · Python | Fixed a path that let students skip reassessment before applying a skill to a new problem. | [#1](https://github.com/jwalith4418-Mj/aura/pull/1) |

### In review

| Project | Proposed fix | PR |
| :--- | :--- | :--- |
| **LLM Router** · TypeScript | Keep a late save response from undoing a newer model selection or replacing its confirmation. | [#48](https://github.com/study8677/llm-router/pull/48) |
| **Firmable** · Python and TypeScript | Report a busy port with one clear error in both servers and reject invalid port formats in TypeScript. | [#76](https://github.com/Firmable/firmable-api-gtm-starter-kit/pull/76) |
| **SnowflakeKit** · Python | Let Python callers use the same `default` preset as the CLI, including when the epoch is zero. | [#50](https://github.com/Iamsdt/snowflakekit/pull/50) |
| **Prometheus** · Go | Stop large index merges when the caller cancels and surface errors from individual inputs. | [#20841](https://github.com/prometheus/prometheus/pull/20841) |
| **Vite** · TypeScript | Catch edits and deletions during a module’s first load, before it appears in the module graph. | [#24411](https://github.com/vitejs/vite/pull/24411) |
| **Linedesk** · TypeScript | Include extra calendar dates in availability checks so a meeting added with `RDATE` can’t be booked over. | [#369](https://github.com/linedesk/linedesk/pull/369) |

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
