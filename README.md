# Storage, Networking and Disaster Recovery — a simulator

## The story first: one restaurant, then a whole city of them

Imagine a restaurant. Each **cook is a pod** — one worker doing one job.
Each **kitchen is a node** — the room, burners and counters the cooks stand
in. **Kubernetes is the manager** — it decides which cook works in which
kitchen, replaces a cook who falls sick, and opens more kitchens when the
dinner rush arrives.

That picture explains compute. It says nothing about the food itself, and
food is where restaurants actually die. So extend the story:

| Restaurant | Platform |
|---|---|
| Ingredients on the counter, within arm's reach | **Hot storage** (local NVMe): fastest, most expensive per GB |
| Ingredients in the kitchen fridge | **Warm storage** (SSD / fast object storage) |
| Sacks in the back pantry | **Cold storage** (HDD / standard object storage) |
| A rented warehouse across town, delivery tomorrow | **Archive storage**: cheapest, first byte takes minutes to hours |
| Corridors between kitchens in the same building | **Networking inside one availability zone** (fast, ~2 ms) |
| Delivery vans to a sister restaurant in another city | **Cross-region networking** (slow, ~60 ms, limited bandwidth) |
| Photocopying the order book every night | **Backup** |
| A copy of the order book nobody is allowed to edit, kept off-site | **Immutable backup** (ransomware defence) |
| The sister restaurant opening its doors when yours floods | **Disaster recovery (DR) / failover** |
| "How many of today's orders did we lose?" | **RPO** — Recovery Point Objective |
| "How long were our doors closed?" | **RTO** — Recovery Time Objective |

Two questions decide every design in this project:

1. **RPO** — if disaster strikes now, how much data do we lose? Minutes of
   orders, or two days of them?
2. **RTO** — how long until we are serving customers again? Thirty-five
   minutes, or sixty-four hours?

Everything else — tiers, links, replication, backup schedules — is just
machinery for buying a better answer to those two questions at a price the
business can pay.

## What this project does

An original, dependency-free Python simulator (standard library only) that
does the arithmetic a platform team does *before* buying storage or signing
a DR promise:

- **Tier placement** — six datasets (45,100 GB total) placed on
  hot/warm/cold/archive by access frequency, with a rule that critical data
  never goes to archive. Result: **$1,044/month** illustrative cost and
  **5.56 ms** access-weighted latency. The 20 TB of seven-year audit logs
  cost $80/month in archive; on hot storage they would cost $4,000/month
  for data read once a day.
- **Networking** — how long data takes to move over a 10 Gbps in-region
  link versus a 1 Gbps cross-region link, and how much bandwidth each
  dataset's daily changes need just to keep a replica current.
- **Sync vs async replication** — synchronous replication loses ~zero data
  but adds the full round-trip to every write (2 ms inside a region,
  60 ms across regions — usually unacceptable for a transactional
  database). Asynchronous replication is fast locally but the replica lags,
  and if the link cannot carry the change rate, lag grows forever.
- **Backup sizing** — a 30-day retention policy for this estate needs
  **59,165 GB** of backup storage, more than the 45,100 GB of live data.
  Retention is where backup bills quietly explode.
- **Backup reliability** — a daily backup that succeeds 98% of the time
  still produced a **72-hour gap** between successful backups in a seeded
  one-year simulation. The honest RPO is the gap, not the schedule.
- **DR scenarios** — disk failure, availability-zone loss, region loss and
  corruption/ransomware, each scored against per-dataset RPO/RTO targets.

## Headline results (from `outputs/metrics.json`)

| Scenario | Worst RPO | Worst RTO | Datasets meeting both targets |
|---|---:|---:|---:|
| Disk failure | ~0 min | 35 min | 6 / 6 |
| Availability-zone loss | ~0 min | 50 min | 6 / 6 |
| Region loss | ~0 min | 3,840 min (~64 h) | 2 / 6 |
| Corruption / ransomware | 2,880 min (2 days) | 1,363 min (~23 h) | 0 / 6 |

The story those numbers tell: **replication makes small failures boring,
and does almost nothing for the two failures that actually kill
companies.** Losing a whole region means moving terabytes over a thin
link — the full estate needs **143 hours** on a 1 Gbps link. And
corruption is faithfully replicated to every copy, so the only way back
is an older immutable backup, which is why its RPO is measured in days
unless backups (or write-ahead-log archiving) run far more often than
nightly. Without immutable backups, the corruption scenario is simply
unrecoverable in this model — as it often is in real incidents.

The fixes the numbers point to: pre-position data in the second region
instead of restoring into it, take immutable snapshots hourly (or archive
transaction logs every few minutes) for critical datasets, and rehearse
restores — an untested backup is a hope, not a plan.

## Run it

```bash
python3 -m src.evaluate          # prints the tables, writes outputs/metrics.json
python3 -m unittest discover -s tests -v   # 18 tests
```

Open `notebook.ipynb` and choose **Run All** (standard library +
matplotlib only; it also runs unchanged in Google Colab). The notebook
rebuilds the same story step by step with charts: tier cost vs latency,
RPO vs backup interval, RTO by scenario, and backup-reliability gaps.
`LAYMAN-GUIDE.md` explains the same ideas without jargon, with interview
scripts.

## Layout

```
README.md            this story
LAYMAN-GUIDE.md      plain-English guide + interview scripts + claim limits
notebook.ipynb       executed notebook, charts, Run All
src/simulator.py     tiers, links, replication, backup, RPO/RTO engine
src/evaluate.py      runs the default estate, writes outputs/metrics.json
tests/               18 unittest tests (pytest-compatible)
outputs/metrics.json generated results
requirements.txt     matplotlib (notebook only; src/ is stdlib-only)
```

## Honest limits

This is a **simulator, not a storage system**. It does not run Ceph,
Kubernetes CSI, S3, database replication or a real network, and no real
failover was performed. Prices, latencies and throughputs are illustrative
defaults — replace them with quotes and measurements from your own cloud
or data centre. Real DR also involves DNS, identity, secrets, application
warm-up, third-party dependencies and tired humans at 3 a.m.; a formula
can size the data movement, but only a rehearsed game-day proves the
recovery. Treat every number here as a planning estimate to be validated,
never as a guarantee to give a customer.
