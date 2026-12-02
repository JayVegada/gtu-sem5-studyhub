# GTU Sem 5 Study Hub (Computer Engineering · W-26)

Interactive, self-contained exam preparation hubs for **Gujarat Technological University (GTU) B.E. Semester 5 — Computer Engineering** (W-26 70-mark theory paper format).

**Live Site:** https://jayvegada.github.io/gtu-sem5-studyhub/

---

## Subjects Covered

| Code | Subject | Hub | Answers | Extras |
| :--- | :--- | :--- | :---: | :--- |
| `BE05000171` | Computer Networks | [computer-networks.html](https://jayvegada.github.io/gtu-sem5-studyhub/computer-networks.html) | 43 | 51 SVG diagrams, Comparison Hub, 4 practice sets |
| `BE05000261` | System Software | [system-software.html](https://jayvegada.github.io/gtu-sem5-studyhub/system-software.html) | 45 | 9 units, 12 comparisons, 10 practice sets |
| `BE05000231` | Python for Data Science | [python-data-science.html](https://jayvegada.github.io/gtu-sem5-studyhub/python-data-science.html) | 19 | 7 units, 9 comparisons, 6 practice sets |
| `BE05000481` | Project Management | [project-management.html](https://jayvegada.github.io/gtu-sem5-studyhub/project-management.html) | 16 | 5 units, 9 comparisons, 5 practice sets |
| `BE05000551` | Microprocessor and Interfacing | [microprocessor-interfacing.html](https://jayvegada.github.io/gtu-sem5-studyhub/microprocessor-interfacing.html) | 17 | 8 units, 7 comparisons, 4 practice sets |
| `BE05000281` | Web Application Development | [web-application-development.html](https://jayvegada.github.io/gtu-sem5-studyhub/web-application-development.html) | 18 | 7 units, 13 comparisons, 37 tables |

Total: **158 exam answers**, **131 inline SVG diagrams**, and **247 structured tables**.

---

## Post-Exam Accuracy Log (W-26)

Every subject is audited strictly against the actual GTU Winter 2026 question paper (including `OR` sub-questions) as exams conclude—splitting **Direct Hits** (matched hub form) from **Indirect / Partial / Fused Hits** so nothing is inflated.

| Subject | Exam Date | Concept Coverage | Direct Hits | Indirect / Fused | Missed | `HIGH`-Tier Yield |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Computer Networks** (`BE05000171`) | 02 Dec 2026 | **21 / 21 (100.0%)** · 119/119M | **17 / 21 (81.0%)** · 94/119M | **4 / 21 (19.0%)** · 25/119M | **0 / 21** | **20 / 21 parts** · **116 / 119M (97.5%)** (`9/9` new-syllabus) |
| **System Software** (`BE05000261`) | 04 Dec 2026 | _Upcoming_ | — | — | — | — |
| **Python for Data Science** (`BE05000231`) | 09 Dec 2026 | _Upcoming_ | — | — | — | — |
| **Project Management** (`BE05000481`) | 15 Dec 2026 | _Upcoming_ | — | — | — | — |
| **Microprocessor & Interfacing** (`BE05000551`) | 17 Dec 2026 | _Upcoming_ | — | — | — | — |
| **Web Application Development** (`BE05000281`) | 22 Dec 2026 | _Upcoming_ | — | — | — | — |

**Honest CN Breakdown — What Was Indirect (`4 / 21`) & Caveats:**
- `Q.1(b) [4M]` *(Circuit, Packet & Message Switching)* — Circuit vs. Packet table was exact and Message switching was defined in a 7M section, but the 4M table lacked a 3rd column for Message switching.
- `Q.1(c) [7M]` *(Subnet `192.168.10.0/24` into 4 subnets)* — Hub solved Class C 4 subnets (`/26`, `255.255.255.192`, `62` hosts/subnet), while the exam asked to write out all 4 subnet ranges (network, usable IPs, broadcast).
- `Q.3(a) OR [3M]` *(HTTP/HTTPS lifecycle & SSL/TLS handshake)* — Covered across two `HIGH` cards (`Q11` HTTP/HTTPS summary + `Q4` TLS handshake diagram).
- `Q.5(a) [7M]` *(Firewalls, VPN & IDS/IPS)* — Merged two `HIGH` new-syllabus cards (`Q6` Firewalls/IDS/IPS + `Q4` VPN).
- **Note for upcoming papers:** CN's result covers **1 completed exam**. Other subjects can differ in `Q4/Q5` mark splits (`7+7`, `9+5`, `10+4` per GTU Annexure-B) and new-unit weightages (for example, CN's new units were ~40% of the syllabus, whereas SS's new Unit 9 is 10%).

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
