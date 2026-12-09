# GTU Sem 5 Study Hub (Computer Engineering · W-26)

Interactive, self-contained exam preparation hubs for **Gujarat Technological University (GTU) B.E. Semester 5 — Computer Engineering** (W-26 70-mark theory paper format).

**Live Site:** https://jayvegada.github.io/gtu-sem5-studyhub/

---

## Subjects Covered

| Code | Subject | Hub | Answers | Extras |
| :--- | :--- | :--- | :---: | :--- |
| `BE05000171` | Computer Networks | [computer-networks.html](https://jayvegada.github.io/gtu-sem5-studyhub/computer-networks.html) | 43 | 51 SVG diagrams, Comparison Hub, 4 practice sets |
| `BE05000261` | System Software | [system-software.html](https://jayvegada.github.io/gtu-sem5-studyhub/system-software.html) | 45 | 9 units, 12 comparisons, 10 practice sets |
| `BE05000231` | Python for Data Science | [python-data-science.html](https://jayvegada.github.io/gtu-sem5-studyhub/python-data-science.html) | 40 | 23 SVG diagrams, 7 units, 15 comparisons, 6 practice sets |
| `BE05000481` | Project Management | [project-management.html](https://jayvegada.github.io/gtu-sem5-studyhub/project-management.html) | 38 | 33 SVG diagrams, 5 units, 8 comparisons, 10 practice sets |
| `BE05000551` | Microprocessor and Interfacing | [microprocessor-interfacing.html](https://jayvegada.github.io/gtu-sem5-studyhub/microprocessor-interfacing.html) | 31 | 23 SVG diagrams, 8 units, 6 comparisons, 5 practice sets |
| `BE05000281` | Web Application Development | [web-application-development.html](https://jayvegada.github.io/gtu-sem5-studyhub/web-application-development.html) | 35 | 17 SVG diagrams, 7 units, 6 comparisons, 21 tables |

Total: **232 exam answers**, **181 inline SVG diagrams**, and **307 structured tables**.

---

## Post-Exam Accuracy Log (W-26)

Every subject is audited strictly against the actual GTU Winter 2026 question paper (including `OR` sub-questions) as exams conclude—splitting **Direct Hits** (matched hub form) from **Indirect / Partial / Fused Hits** so nothing is inflated.

| Subject | Exam Date | Concept Coverage | Direct Hits | Indirect / Fused | Missed | `HIGH`-Tier Yield |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Computer Networks** (`BE05000171`) | 02 Dec 2026 | **21 / 21 (100.0%)** · 119/119M | **17 / 21 (81.0%)** · 98/119M | **4 / 21 (19.0%)** · 21/119M | **0 / 21** | **20 / 21 parts** · **116 / 119M (97.5%)** (`9/9` new-syllabus) |
| **System Software** (`BE05000261`) | 04 Dec 2026 | **20 / 21 (95.2%)** · 112/119M | **14 / 21 (66.7%)** · 73/119M | **6 / 21 (28.6%)** · 39/119M | **1 / 21** (7M) | **19 / 21 parts** · **105 / 119 M (88.2%)** (`3/3` new-syl Unit 9) |
| **Python for Data Science** (`BE05000231`) | 09 Dec 2026 | _Upcoming_ | — | — | — | — |
| **Project Management** (`BE05000481`) | 15 Dec 2026 | _Upcoming_ | — | — | — | — |
| **Microprocessor & Interfacing** (`BE05000551`) | 17 Dec 2026 | _Upcoming_ | — | — | — | — |
| **Web Application Development** (`BE05000281`) | 22 Dec 2026 | _Upcoming_ | — | — | — | — |

**Honest CN Breakdown — What Was Indirect (`4 / 21`) & Caveats:**
- `Q.1(b) [4M]` *(Circuit, Packet & Message Switching)* — Circuit vs. Packet table was exact and Message switching was defined in a 7M section, but the 4M table lacked a 3rd column for Message switching.
- `Q.1(c) [7M]` *(Subnet `192.168.10.0/24` into 4 subnets)* — Hub solved Class C 4 subnets (`/26`, `255.255.255.192`, `62` hosts/subnet), while the exam asked to write out all 4 subnet ranges (network, usable IPs, broadcast).
- `Q.3(a) OR [3M]` *(HTTP/HTTPS lifecycle & SSL/TLS handshake)* — Covered across two `HIGH` cards (`Q11` HTTP/HTTPS summary + `Q4` TLS handshake diagram).
- `Q.5(a) [7M]` *(Firewalls, VPN & IDS/IPS)* — Merged two `HIGH` new-syllabus cards (`Q6` Firewalls/IDS/IPS + `Q4` VPN).
- **Note for upcoming papers:** These results cover **2 completed exams (CN + SS)**. On CN (`02 Dec 2026`), **`59 / 70 M (84.3%)`** of the compulsory best-path paper was directly solvable (`11 / 70 M` indirect, `0 / 70 M` missed); on SS (`04 Dec 2026`), **`56 / 70 M (80.0%)`** was directly solvable (`14 / 70 M` indirect, `0 / 70 M` missed), and GTU kept a strict `7+7` split in Q4/Q5 on both. Other subjects can still differ in `Q4/Q5` mark splits (`7+7`, `9+5`, `10+4` per GTU Annexure-B) and new-unit weightages.

**Honest SS Breakdown — What Was Indirect (`6 / 21`) & Missed (`1 / 21`):**
- `Q.2(c) [7M]` *(LEX C-token counter)* — `Q27` (`q035`) gave the 3-section LEX template and number/identifier rules, not a full C keyword/operator counter program.
- `Q.2(c) OR [7M]` *(YACC balanced parentheses — **Missed**)* — `Q27` explained YACC's build pipeline (`y.tab.c`), with zero `.y` YACC program code.
- `Q.3(b) OR [4M]` *(Macro Expansion Algorithm)* — `Q14` (`q016`) listed 5 expansion tasks rather than formal `MEC`/`MDTP`/`APTAB` pseudocode.
- `Q.4(b) [7M]` *(Classification of debuggers in detail)* — `Q35` (`q041`) listed all 4 debugger types, but at 4-mark depth alongside Compile-Time vs Run-Time Errors.
- `Q.5(a) [7M]` *(Pass-2 Assembler Algorithm)* — `Q06` (`q011`) gave 4 Pass-2 bullet tasks and a Pass-1 trace without formal Pass-2 pseudocode.
- `Q.5(b) [7M]` & `Q.5(b) OR [7M]` *(Unit 9 Extensibility & Functional Modularity)* — Zero-PYQ `HIGH` Unit 9 cards (`Q43`/`Q41`) hit the exact exam topics, but omitted explicit inheritance/interfaces/libraries/APIs detail and a 7M advantages breakdown.

---

## Features

- **Zero dependencies:** Each subject is a single standalone HTML file—works directly in any browser and can be saved (`Ctrl+S`) for offline revision.
- **Reading modes:** Switch between **Paper**, **Sepia**, and **Night** themes (synced across the landing page and all 6 hubs), plus `A−` / `A+` font-size controls inside every hub.
- **Progress tracking:** Mark questions as done; progress is saved per device in `localStorage` and summarized on the landing page.
- **Quick navigation:** Filter by unit, priority (`HIGH`), pairs, or keywords, and use `←` / `→` to step between questions or `D` to switch themes.

---

## Related Tool

- **[GTU SPI Calculator](https://jayvegada.github.io/gtu-spi-calculator/)** — Calculate Sem 1–5 SPI and estimate the external exam marks needed for a target SPI.

---

## Running Locally

Clone the repository and open `index.html` in any browser:

```bash
git clone https://github.com/JayVegada/gtu-sem5-studyhub.git
```

---

## License

Released under the [MIT License](LICENSE).

Curated by **Jay Vegada** ([@JayVegada](https://github.com/JayVegada) · [LinkedIn](https://www.linkedin.com/in/jay-vegada-ja045y/))
