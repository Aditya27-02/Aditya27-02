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

## Open source

Public pull requests in other people’s repositories · 28 December 2026

[**29 submitted**](https://github.com/search?q=is%3Apr+author%3AAditya27-02+-user%3AAditya27-02+is%3Apublic&type=pullrequests) &nbsp; · &nbsp; [**12 merged**](https://github.com/search?q=is%3Apr+author%3AAditya27-02+-user%3AAditya27-02+is%3Apublic+is%3Amerged&type=pullrequests) &nbsp; · &nbsp; [**12 open**](https://github.com/search?q=is%3Apr+author%3AAditya27-02+-user%3AAditya27-02+is%3Apublic+is%3Aopen&type=pullrequests) &nbsp; · &nbsp; [**5 closed without merging**](https://github.com/search?q=is%3Apr+author%3AAditya27-02+-user%3AAditya27-02+is%3Apublic+is%3Aclosed+-is%3Amerged&type=pullrequests)

### Selected merges

| Project | What changed | PR |
| :--- | :--- | :--- |
| **Postkitty** | Chat and terminal reports now list skipped checks, so a passing result shows what went untested. | [#76](https://github.com/mertkayacs/postkitty/pull/76) |
| **Tholos** | The agent editor keeps unsaved changes when the selected model disappears. | [#107](https://github.com/mertkayacs/tholos/pull/107) |
| **SNAGLINE** | Authorization rules reject blank or non-string arguments and identify the offending position. | [#1242](https://github.com/Under-Research-Labs/SNAGLINE/pull/1242) |
| **Open GPT Live** | Playback timing updates that arrive after an interruption or failure are ignored. | [#63](https://github.com/study8677/open-gpt-live/pull/63) |
| **SnowflakeKit** | Python callers can use the CLI’s `default` preset, including with an epoch of zero. | [#50](https://github.com/Iamsdt/snowflakekit/pull/50) |
| **LLM Router** | A slow save response can no longer overwrite a newer model selection. | [#48](https://github.com/study8677/llm-router/pull/48) |
| **Flight Shield** | The cache reclaims expired entries before evicting a live one. | [#67](https://github.com/mayankcodes-dev/flight-shield/pull/67) |

### Recently opened

| Project | Proposed change | PR |
| :--- | :--- | :--- |
| **Distill** | Keep the first server-sent event when a stream starts with a UTF-8 byte order mark. | [#134](https://github.com/modelpath-dev/Distill/pull/134) |
| **Open Readiness Tower** | Distinguish late events from malformed input in both the in-memory and Redis event buses. | [#146](https://github.com/PAG-droid/open-readiness-tower/pull/146) |
| **cc-otel-sink** | Accept both `--day DATE` and `--day=DATE` and report missing or invalid dates. | [#8](https://github.com/Marcello00921/cc-otel-sink/pull/8) |
| **Loadcap** | Show days and hours for runs lasting 24 hours or longer. | [#85](https://github.com/Ibrahem-al/loadcap/pull/85) |
| **Agents Hub** | Let keyboard users switch between French and English and remember the choice across visits. | [#18](https://github.com/marissa274/agents-hub/pull/18) |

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
