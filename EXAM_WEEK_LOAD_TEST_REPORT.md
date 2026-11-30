# Exam-week load test report (US-96) - Sprint 5

Owner: Lea Tass (M3). Tester: Ali Shammakh (M2).

**Acceptance (sprint plan):** course, question-bank and mock-exam start pages tested at exam-week volume on the deployed build; latency and error rate recorded against a threshold stated before the run; results kept for comparison.

**Result:** the deployed app handles **200 students at once** within the target (95th percentile 423 ms, 0 errors). Its limit is somewhere between **200 and 350 students** (about 90–95 requests per second); at 400 students pages take over 2 seconds.

## Threshold (set before the runs)

A load level **passes** when **95% of page loads take under 1 second** and **fewer than 1% of requests fail**. Load was increased step by step and stopped at the first step that failed.

## What was tested

- **Tool:** JMeter 5.6.3 (command line). Plan: `tests/load/jmeter/exam-week.jmx`.
- **Target:** `https://upcomer-web-production.up.railway.app`, 2026-11-30.
- **Pages** (EECE350, as a visitor): course home, exams, question bank, Upcomer Exam, mock exams start page.
- Each virtual student opens the 5 pages with a 1–3 s pause between them, 10–20 times. Anything other than HTTP 200 counts as an error.
- **Not tested:** logged-in pages and actions (practice, marking, mock exams, uploads, AI). The test writes no data.

## Results

| Students at once | Requests | Errors | Average | 95th pct | Result |
| ---: | ---: | ---: | ---: | ---: | --- |
| 25 | 1,250 | 0% | 241 ms | 330 ms | ✅ Pass |
| 50 | 2,500 | 0% | 270 ms | 382 ms | ✅ Pass |
| 100 | 5,000 | 0% | 243 ms | 367 ms | ✅ Pass |
| 200 | 20,000 | 0% | 272 ms | 423 ms | ✅ Pass |
| 400 | stopped | 0% | 2,073 ms | — | ❌ Fail |

The 400 run was stopped by hand once the average passed 1 second (850 ms at ~350 students, 2,073 ms at 400).

## What it means

- About **190 ms** of each request is network time between the test laptop and Railway.
- The limit is **speed, not errors**: requests per second stopped at about **90–95**, so extra students wait in a queue and every page slows down.
- **Likely cause:** the app runs as **one Node.js process (one CPU core)**. A local test on 2026-11-28 showed the same ceiling (~100 requests/s), with `node.exe` the only busy process.
- **To handle more students:** run several copies of the app, and cache the public pages that are the same for everyone. Logged-in use is heavier, so the real limit for mixed use is likely lower.

## Limitations

Tested from one laptop on one home connection, public pages only, one course with little data, and on the live site (other users may have been active).

## How to rerun

From the repository root, with no local app running (use a new output folder each time):

```
<path-to-jmeter>\bin\jmeter.bat -n -t tests\load\jmeter\exam-week.jmx -Jprotocol=https -Jhost=upcomer-web-production.up.railway.app -Jport=443 -Jusers=200 -Jrampup=60 -Jloops=20 -l <results>\real-200.jtl -e -o <results>\real-200
```

Without `-J` options it runs against `http://localhost:3000` (50 users). Read the Total row of the **Statistics** table in `index.html`. Tell the team before loading the live site, and stop with Ctrl+C if errors pass 1% or the average passes 1 s.

Raw results and HTML reports are kept by the owner; this table is the record for comparing the next run.
