![V Aditya · Backend engineering, algorithms and open source](assets/summit.svg)

<p align="center"><strong>ABV-IIITM Gwalior &nbsp; · &nbsp; Class of 2030</strong><br>
<a href="https://www.linkedin.com/in/v-aditya-354413384">LinkedIn</a> &nbsp; / &nbsp; <a href="#frostlink">FrostLink</a> &nbsp; / &nbsp; <a href="#open-source">Open source</a> &nbsp; / &nbsp; <a href="#engineering-notes">Engineering notes</a></p>

I’m Aditya. I build backend APIs and study algorithms in C and C++. My favorite bugs come down to timing. What if the first request finishes last? What if two volunteers claim the same delivery?

## Open source

![29 public external PRs submitted, 12 merged, 12 open and 5 closed without merging. Selected opening dates for Prometheus, Flight Shield, LLM Router, Tholos and Distill.](assets/route.svg)

<sub>Public external PRs · 28 Dec 2026 · Selected opening dates in UTC</sub>

[All submissions](https://github.com/search?q=is%3Apr+author%3AAditya27-02+-user%3AAditya27-02+is%3Apublic&type=pullrequests) · [Merged](https://github.com/search?q=is%3Apr+author%3AAditya27-02+-user%3AAditya27-02+is%3Apublic+is%3Amerged&type=pullrequests) · [Open](https://github.com/search?q=is%3Apr+author%3AAditya27-02+-user%3AAditya27-02+is%3Apublic+is%3Aopen&type=pullrequests)

### Three fixes that shipped

| Merged PR | The edge case |
| :--- | :--- |
| [LLM Router #48](https://github.com/study8677/llm-router/pull/48) | Save A finishes after save B. The older response can no longer undo the newer selection. |
| [Flight Shield #67](https://github.com/mayankcodes-dev/flight-shield/pull/67) | A full cache still contains expired entries. It now clears them before evicting a live one. |
| [Tholos #107](https://github.com/mertkayacs/tholos/pull/107) | A model disappears while someone is editing an agent. Their unsaved changes now survive. |

<details>
<summary><strong>More merges and five recent submissions</strong></summary>

#### More merged work

| Project | What changed | PR |
| :--- | :--- | :--- |
| **Postkitty** | Chat and terminal reports now list skipped checks, so a passing result shows what went untested. | [#76](https://github.com/mertkayacs/postkitty/pull/76) |
| **SNAGLINE** | Authorization rules reject blank or non-string arguments and identify the offending position. | [#1242](https://github.com/Under-Research-Labs/SNAGLINE/pull/1242) |
| **Open GPT Live** | Playback timing updates that arrive after an interruption or failure are ignored. | [#63](https://github.com/study8677/open-gpt-live/pull/63) |
| **SnowflakeKit** | Python callers can use the CLI’s `default` preset, including with an epoch of zero. | [#50](https://github.com/Iamsdt/snowflakekit/pull/50) |

#### Submitted on 28 December

| Project | Proposed change | PR |
| :--- | :--- | :--- |
| **Distill** | Keep the first server-sent event when a stream starts with a UTF-8 byte order mark. | [#134](https://github.com/modelpath-dev/Distill/pull/134) |
| **Open Readiness Tower** | Distinguish late events from malformed input in both the in-memory and Redis event buses. | [#146](https://github.com/PAG-droid/open-readiness-tower/pull/146) |
| **cc-otel-sink** | Accept both `--day DATE` and `--day=DATE` and report missing or invalid dates. | [#8](https://github.com/Marcello00921/cc-otel-sink/pull/8) |
| **Loadcap** | Show days and hours for runs lasting 24 hours or longer. | [#85](https://github.com/Ibrahem-al/loadcap/pull/85) |
| **Agents Hub** | Let keyboard users switch between French and English and remember the choice across visits. | [#18](https://github.com/marissa274/agents-hub/pull/18) |

</details>

## FrostLink

**Who gets the last blanket, and who can deliver it?**

I built [FrostLink](https://github.com/Aditya27-02/FrostLink) to explore winter relief dispatch. It prioritizes requests when supplies run low. Cedar policies determine who can claim a delivery and who can mark it complete.

[Run the local demo →](https://github.com/Aditya27-02/FrostLink#quick-start) &nbsp; `Node.js` `JavaScript` `Cedar`

## Engineering notes

### How much work happens after you cancel a query?

In a local test for [Prometheus #20841](https://github.com/prometheus/prometheus/pull/20841), I canceled a query after the first of 4,096 series. The original iterator returned all **4,095** remaining series. With periodic cancellation checks, it returned **126** more before reporting `context.Canceled`.

<details>
<summary>See the comparison and the trade-off</summary>

![Local Prometheus test. The original iterator returned 4,095 more series after cancellation. With periodic checks it returned 126.](assets/cancellation.svg)

Checking more often lets the iterator stop sooner. Each check also costs time on queries that run to completion. The next question is how that trade-off changes as more input lists enter the merge.

</details>

### Tools I use

![C, C++, Go, Python, JavaScript, TypeScript, Node.js, Express, PostgreSQL, Git, Postman and Ollama](assets/toolkit.svg)
