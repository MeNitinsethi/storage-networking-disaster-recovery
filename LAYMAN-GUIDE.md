# Layman Guide: Storage Tiers, Networking, Backup and Disaster Recovery

## Why this exists (the one-minute version)

Every application is, underneath, just data that must not be lost and must
be reachable quickly. Two promises matter:

- **RPO (Recovery Point Objective):** "If disaster strikes, we lose at most
  this much data." Fifteen minutes of orders is an inconvenience; two days
  of orders is a business-ending argument with customers and auditors.
- **RTO (Recovery Time Objective):** "We will be serving customers again
  within this long." Thirty-five minutes is a bad morning; sixty-four
  hours is a headline.

Storage tiers, network links, replication and backups are simply the
machinery for keeping those two promises at a price the business can
afford. Fast storage near the application keeps users happy; cheap storage
far away keeps old data affordable; copies in other buildings keep the
business alive when one building fails.

Using the restaurant picture: a cook is a pod, a kitchen is a node, and
Kubernetes is the manager. Hot storage is ingredients on the counter, warm
storage is the fridge, cold storage is the pantry, and archive is a
warehouse across town. Backup is photocopying the order book every night.
Disaster recovery is the sister restaurant across town opening its doors
when yours floods — RPO is how many orders were lost, RTO is how long the
doors stayed closed.

## The ideas, one by one

**Storage tiers.** Not all data is equal. Today's orders are read
constantly; seven-year-old audit logs are read almost never but must be
kept for legal reasons. Keeping both on the fastest storage wastes
enormous money. In this project, 20 TB of audit logs cost $80/month in
archive storage versus $4,000/month on hot storage. The skill is placing
each dataset by how often it is actually accessed, and moving it as it
cools down (lifecycle policies).

**Networking.** Copies only help if data can reach them in time. Moving
45 TB over a 1 Gbps cross-region link takes about 143 hours in this
simulator. That single fact kills many DR plans drawn on whiteboards:
you cannot "restore into the other region" during an incident unless the
data was already there. Bandwidth and latency, not good intentions,
decide what recovery is possible.

**Synchronous vs asynchronous replication.** Synchronous: every write
waits until the far copy confirms — almost zero data loss, but every
write pays the round-trip (2 ms within a region, 60 ms across regions,
which most transactional databases cannot tolerate). Asynchronous: writes
finish locally and changes ship afterwards — fast, but the copy lags
behind, and if changes arrive faster than the link can carry them, the
lag grows forever. That silent falling-behind is a classic real failure.

**Backup vs replication.** Replication copies everything, including
mistakes: delete a table or encrypt it with ransomware and every replica
faithfully copies the damage within seconds. Backup is a point-in-time
copy you can go back to. **Immutable** backup cannot be edited or deleted
even by an attacker with admin credentials, which is why it is the last
line of defence. In this simulator, corruption with daily immutable
backups means an RPO of two days; without immutable backups it is
unrecoverable.

**Retention and reliability.** Keeping 30 days of backups for this estate
needs more storage (59 TB) than the live data itself (45 TB). And a daily
backup that succeeds 98% of the time still left a 72-hour gap once in a
simulated year. The honest RPO is the gap between successful backups, not
the schedule on the slide.

## Where else this shows up (concrete examples)

- **Banking and payments:** transaction ledgers need near-zero RPO, so
  they replicate synchronously inside a region and archive transaction
  logs every few minutes to another region. Regulators ask for restore
  evidence, not backup screenshots.
- **Hospitals:** patient records must survive a building fire and be back
  within hours; old scans move to archive tiers but must be retrievable
  for legal discovery years later.
- **E-commerce:** product images are huge and read constantly (warm tier
  plus a CDN), orders are small and critical (hot tier, tight RPO), and
  last year's clickstream is cold analytics data.
- **AI platforms:** training datasets are tens of terabytes read in bursts
  (cold/object storage near the GPUs), model checkpoints need fast local
  NVMe during training and cheap durable copies afterwards, and losing a
  checkpoint can mean losing days of expensive GPU time — an RPO problem
  measured in money.
- **SaaS products:** customer data isolation, per-tenant restore ("one
  customer deleted their workspace, restore only them"), and contractual
  RPO/RTO in enterprise agreements.
- **Any company after a ransomware headline:** immutable, off-site,
  regularly test-restored backups move from an IT detail to a board topic.

## When you need this — and when you do not

You need deliberate tiering, replication and DR design when: data loss has
a legal, financial or safety cost; customers were promised an RTO/RPO;
data volume makes "just copy it during the incident" physically
impossible; or a regulator/auditor will ask for evidence.

You can keep it simple when: the data can be recreated (caches, derived
reports), the product is a prototype, or a managed database's built-in
backup already meets the business's real tolerance. Over-engineering DR
for rebuildable data burns money that should go to the product. The
professional judgement is matching the promise to the cost: every extra
"nine" of availability and every minute shaved off RPO costs
disproportionately more.

## Interview scripts

### 30-second version

> "I think about storage and DR through two numbers: RPO, how much data we
> can afford to lose, and RTO, how long we can afford to be down. I built
> a simulator that places datasets on hot, warm, cold and archive tiers by
> access frequency, models sync versus async replication over real link
> bandwidth and latency, sizes backup retention, and scores disk, zone,
> region and ransomware scenarios against RPO/RTO targets. The key
> finding: replication makes small failures boring, but region loss and
> corruption are decided by pre-positioned data and immutable backups,
> not by replicas."

### 2-minute version

> "The starting point is that not all data deserves the same storage or
> the same recovery promise. In my simulator I model six datasets, about
> 45 terabytes: an orders database, customer profiles, product images, an
> analytics warehouse, seven years of audit logs and ML training data.
> Placing them by access frequency — hot NVMe for the orders database,
> warm for images, cold for analytics, archive for audit logs — costs
> about a thousand dollars a month illustrative, versus several times
> that if everything sat on hot storage. The audit logs alone drop from
> roughly four thousand a month to eighty.
>
> Then I model the network honestly. Inside a region, synchronous
> replication adds about 2 milliseconds per write, which is fine; across
> regions it adds 60, which a transactional database usually cannot pay,
> so cross-region is asynchronous and I check the link can actually carry
> the daily change rate — if it cannot, replica lag grows without bound.
> Moving the full estate over a 1 gigabit region link takes about 143
> hours, which immediately tells you restore-into-region is not a plan;
> data must be pre-positioned.
>
> For disaster recovery I score four scenarios against per-dataset RPO
> and RTO targets. Disk and zone failures pass easily — RTOs of 35 and
> 50 minutes with near-zero data loss. Region loss fails most targets
> because of transfer time, and corruption fails all of them: replication
> copies ransomware faithfully, so recovery depends on immutable backups,
> and with daily backups the RPO is two days. I also model backup
> reliability — a 98 percent successful daily backup still produced a
> 72-hour gap in simulation — and retention, which needed 59 terabytes,
> more than the live estate.
>
> The design conclusions are: tier by access, replicate synchronously
> only where latency allows, pre-position data for region recovery, take
> frequent immutable snapshots or log archives for critical data, and
> rehearse restores, because an untested backup is a hope, not a plan."

## What not to claim

- Do **not** claim you operated a production storage cluster (Ceph, SAN,
  large object store) or performed a real region failover unless you
  actually did. This project is a simulator and a design exercise.
- Do **not** present the illustrative prices, latencies or RTO/RPO numbers
  as measurements from a real environment, or promise them to a customer.
- Do **not** claim backups exist just because jobs are scheduled; the
  honest claim requires test restores, which this project models but does
  not perform.
- Safe, truthful framing: "I designed and simulated tiering, replication
  and DR trade-offs, sized them quantitatively, and can explain where the
  plan breaks" — plus, where true, that you worked on storage, networking
  and DR topics with an architecture team. Let the interviewer pull you
  deeper; the numbers above give you plenty of depth to be pulled into.
