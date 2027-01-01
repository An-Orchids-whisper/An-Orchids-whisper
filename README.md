<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" alt="Kartik Pal, ABV-IIITM Gwalior 2023 to 2028. Web apps end to end and dev tools that check their own work. Open to a Summer 2027 SDE internship.">
</picture>

I'm in my fourth year of the Integrated B.Tech + M.Tech in Information Technology at ABV-IIITM Gwalior, graduating in 2028. Most of what I build starts as something annoying in my own week: deadlines spread across mails and PDFs, forms that ask a question I have already answered, a repo that looks fine until somebody else opens it. I like the version of a tool that can be checked, so most of mine keep the sentence or the test that justifies each answer.

<table>
<tr>
<td width="33%" valign="top">
<a href="https://an-orchids-whisper.github.io/placement-pulse/"><img src="placement-pulse.png" alt="Placement Pulse: 220 active drives, filtered by batch, branch and CGPA"></a>
<br><b><a href="https://an-orchids-whisper.github.io/placement-pulse/">Placement Pulse</a></b>
<br><sub>Every placement drive on one board, matched against batch, branch and CGPA. Pulls from public job boards, drops what I am not eligible for, exports CSV and calendar.</sub>
</td>
<td width="33%" valign="top">
<a href="https://an-orchids-whisper.github.io/deadline-radar/"><img src="deadline-radar.png" alt="Deadline Radar: deadlines grouped by when they are due, with the action for each"></a>
<br><b><a href="https://an-orchids-whisper.github.io/deadline-radar/">Deadline Radar</a></b>
<br><sub>Paste a mail or a circular and get one board of deadlines, each with the action and the sentence it came from. No model, so it works offline and a date can be traced back.</sub>
</td>
<td width="33%" valign="top">
<a href="https://an-orchids-whisper.github.io/repo-audit/"><img src="repo-audit.png" alt="Repo Health Auditor: 97 out of 100, with the one finding it raised on my own repo"></a>
<br><b><a href="https://an-orchids-whisper.github.io/repo-audit/">Repo Health Auditor</a></b>
<br><sub>Paste a repository URL and get the report a reviewer would write in the first five minutes: tests, CI, committed secrets, README claims. I ran it on my own repos first: it caught the CI I had not written, and it still flags the one thing I have not fixed, a licence.</sub>
</td>
</tr>
</table>

Also running: **[Answer Vault](https://an-orchids-whisper.github.io/answer-vault/)** finds the answer you already wrote when a form asks the same question in different words, **[parseguard](https://github.com/An-Orchids-whisper/parseguard)** pulls holdings out of Indian financial-statement PDFs and flags the rows it cannot corroborate, and **[Taaza](https://github.com/An-Orchids-whisper/taaza)** works out whether a college circular is still valid and what replaced it.

Newest: **[Repo Replay](https://github.com/An-Orchids-whisper/repo-replay)** draws a year of any public repository as one square per commit, coloured by who wrote it, and plays it back a week at a time.

## In other people's code

Fourteen pull requests merged upstream, eight open. This is where I learn what a change looks like when a stranger has to review it.

**Sugar Labs · [po-utils](https://github.com/sugarlabs/po-utils)** — seven merged ([#15](https://github.com/sugarlabs/po-utils/pull/15), [#17](https://github.com/sugarlabs/po-utils/pull/17), [#18](https://github.com/sugarlabs/po-utils/pull/18), [#19](https://github.com/sugarlabs/po-utils/pull/19), [#24](https://github.com/sugarlabs/po-utils/pull/24), [#26](https://github.com/sugarlabs/po-utils/pull/26), [#28](https://github.com/sugarlabs/po-utils/pull/28)) in translation tooling. A refresh was dropping translations that were split over several lines, quoted messages were written twice, and an escaped apostrophe leaked into the msgid.

**Learning Equality · [ESP-Website](https://github.com/learning-unlimited/ESP-Website)** — six merged ([#5104](https://github.com/learning-unlimited/ESP-Website/pull/5104), [#5126](https://github.com/learning-unlimited/ESP-Website/pull/5126), [#5140](https://github.com/learning-unlimited/ESP-Website/pull/5140), [#5150](https://github.com/learning-unlimited/ESP-Website/pull/5150), [#5162](https://github.com/learning-unlimited/ESP-Website/pull/5162), [#5561](https://github.com/learning-unlimited/ESP-Website/pull/5561)) in a Django codebase: a wrong `Content-Type` on the autocomplete response, a fragile `co_varnames` check replaced with `getattr`, inline styles pulled out of the auth templates, and a bug where parallel lunches broke the schedule.

**Jayant-Chaudhary · [hws_app](https://github.com/Jayant-Chaudhary/hws_app)** — one merged ([#1](https://github.com/Jayant-Chaudhary/hws_app/pull/1)): an NFC bag inventory toggle.

In review: two in [Music Blocks](https://github.com/sugarlabs/musicblocks/pulls?q=is%3Apr+author%3AAn-Orchids-whisper), two in ESP-Website, two in [fossology-python](https://github.com/fossology/fossology-python/pulls?q=is%3Apr+author%3AAn-Orchids-whisper), one in [Nirjas](https://github.com/fossology/Nirjas/pull/93), and a `.SRCINFO` packagedcode handler for [scancode-toolkit](https://github.com/aboutcode-org/scancode-toolkit/pull/5730).

## What I work in

Python (Django, FastAPI, Flask) · TypeScript and JavaScript (React, Node) · MongoDB, SQL · C++

## Reach me

[kartikintern4@gmail.com](mailto:kartikintern4@gmail.com) · [LinkedIn](https://www.linkedin.com/in/kartik-pal-iiitm/) · [Portfolio](https://an-orchids-whisper.github.io/)
