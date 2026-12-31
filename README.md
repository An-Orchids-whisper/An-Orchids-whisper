<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" alt="Kartik Pal, ABV-IIITM Gwalior 2023 to 2028. Web apps end to end and dev tools that check their own work. SDE intern at Inforida, open to a Summer 2027 SDE internship.">
</picture>

I'm in my fourth year of the Integrated B.Tech + M.Tech in Information Technology at ABV-IIITM Gwalior, graduating in 2028. Most of what I build starts as an annoyance in my own week: deadlines spread across mails, circulars and PDFs, a form asking a question I have already answered, a repo that looks fine until someone else opens it. Each project below takes one of those off my hands. Open source is where I learn what a change looks like when someone else has to review it.

## Selected work

| Project | What it does |
| :-- | :-- |
| **[Placement Pulse](https://placementpulse-placement-pulse.static.hf.space)**<br><sub>live</sub> | Every placement drive on one board, matched against batch, branch and CGPA, with filters, CSV and calendar export. |
| **[Deadline Radar](https://github.com/An-Orchids-whisper/deadline-radar)**<br><sub>[live](https://placementpulse-deadline-radar.static.hf.space) · JavaScript</sub> | Turns a mail, circular or PDF into one board of deadlines, grouped by overdue, today and the next seven days, with `.ics` export. |
| **[Answer Vault](https://github.com/An-Orchids-whisper/answer-vault)**<br><sub>[live](https://placementpulse-answer-vault.static.hf.space) · JavaScript</sub> | Finds the answer you already wrote when a form asks the same question again, with a match score. |
| **[Repo Health Auditor](https://github.com/An-Orchids-whisper/repo-audit)**<br><sub>[live](https://placementpulse-repo-audit.static.hf.space) · JavaScript</sub> | Scores a public repo out of 100 and lists what a reviewer spots in the first five minutes: tests, CI, secrets, README claims. |
| **[parseguard](https://github.com/An-Orchids-whisper/parseguard)**<br><sub>Python</sub> | Pulls holdings out of Indian financial-statement PDFs and flags the rows its own extraction cannot trust. |
| **[Taaza](https://github.com/An-Orchids-whisper/taaza)**<br><sub>Python</sub> | A notice that knows when it is old: checks whether a circular is still in force. Built on AWS for Winter Hacks 2026. |

<sub>Earlier: **Raksha**, which reads a live call transcript and flags digital-arrest and OTP fraud; **Prep AI**, which runs mock interviews for a role. Neither is public yet.</sub>

## Open source

Ten merged pull requests upstream, and a few more in review.

- **Sugar Labs · [po-utils](https://github.com/sugarlabs/po-utils)** — four merged ([#15](https://github.com/sugarlabs/po-utils/pull/15), [#17](https://github.com/sugarlabs/po-utils/pull/17), [#18](https://github.com/sugarlabs/po-utils/pull/18), [#19](https://github.com/sugarlabs/po-utils/pull/19)) and two open, in translation tooling: quoted messages written twice, an escaped apostrophe leaking into the msgid, translations split over several lines dropped on refresh, and an INI export with no section for the English keys.
- **Learning Equality · [ESP-Website](https://github.com/learning-unlimited/ESP-Website)** — six merged ([#5104](https://github.com/learning-unlimited/ESP-Website/pull/5104), [#5140](https://github.com/learning-unlimited/ESP-Website/pull/5140), [#5150](https://github.com/learning-unlimited/ESP-Website/pull/5150), [#5126](https://github.com/learning-unlimited/ESP-Website/pull/5126), [#5162](https://github.com/learning-unlimited/ESP-Website/pull/5162), [#5561](https://github.com/learning-unlimited/ESP-Website/pull/5561)) in a Django codebase: a wrong Content-Type on the autocomplete response, a fragile `co_varnames` check replaced with `getattr`, inline styles pulled out of the auth templates, and a bug where parallel lunches broke the schedule.
- **FOSSology** — three fixes in review, in [fossology-python](https://github.com/fossology/fossology-python) ([#225](https://github.com/fossology/fossology-python/pull/225), [#226](https://github.com/fossology/fossology-python/pull/226)) and [Nirjas](https://github.com/fossology/Nirjas) ([#93](https://github.com/fossology/Nirjas/pull/93)): a clear message when an upload is missing, upload names matched instead of path suffixes, and a path that does not exist reported instead of an empty scan.
- **AboutCode · [scancode-toolkit](https://github.com/aboutcode-org/scancode-toolkit)** — a packagedcode handler for Arch Linux `.SRCINFO` files, open as a draft ([#5730](https://github.com/aboutcode-org/scancode-toolkit/pull/5730)).

## Stack

**Languages** Python · TypeScript · JavaScript · C++<br>
**Web** React · Node.js · Flask · FastAPI<br>
**Data** MongoDB · SQL

## Elsewhere

[Portfolio](https://an-orchids-whisper.github.io/) · [LinkedIn](https://www.linkedin.com/in/kartik-pal-iiitm/)
