# PulseLedger: Production-Grade Billing, Ledger & Agentic Fintech

**Billing looks simple until the first mid-cycle upgrade, retried webhook or failed card.**

A 180-day build of a multi-tenant billing platform with FastAPI, Next.js, Postgres and Stripe test mode. It starts with tenancy and auth, because that is where billing bugs begin.

[![full course: 180 days](https://img.shields.io/badge/full_course-180_days-D92B21?style=flat-square)](https://fullstackinfra.substack.com/p/the-pulseledger-curriculum?utm_source=github&utm_medium=readme&utm_campaign=pulseledger) [![Substack: Hands On FullStack Development](https://img.shields.io/badge/Substack-Hands_On_FullStack_Development-FF6719?style=flat-square)](https://fullstackinfra.substack.com/?utm_source=github&utm_medium=readme&utm_campaign=pulseledger)

### [Start with Day 1 →](https://fullstackinfra.substack.com/p/day-1-kickoff-and-scaffolding?utm_source=github&utm_medium=readme&utm_campaign=pulseledger)

**Who it is for:** Full-stack engineers who want a portfolio project with real money logic in it.

## Start with the first 3 lessons

Free to read on Substack.

| | Lesson | Code |
|---|---|---|
| **Day 1** | [Kickoff & Scaffolding](https://fullstackinfra.substack.com/p/day-1-kickoff-and-scaffolding?utm_source=github&utm_medium=readme&utm_campaign=pulseledger) | [`pulseledger-day1/`](pulseledger-day1) |
| **Day 2** | [Dev Environment](https://fullstackinfra.substack.com/p/day-2-dev-environment?utm_source=github&utm_medium=readme&utm_campaign=pulseledger) | [`pulseledger-day2/`](pulseledger-day2) |
| **Day 3** | [Multi-Tenant Data Model](https://fullstackinfra.substack.com/p/day-3-multi-tenant-data-model?utm_source=github&utm_medium=readme&utm_campaign=pulseledger) | [`pulseledger-day3/`](pulseledger-day3) |

## Run it now

You need: Python 3.12 and Node 22, or Docker.

```bash
git clone https://github.com/sysdr/pulseledger.git
cd pulseledger/pulseledger-day1
bash scripts/build.sh
bash scripts/run.sh       # frontend: http://localhost:4001
bash scripts/verify.sh
bash scripts/cleanup.sh
```

## Get the full course

**After the first 3 lessons:** Row-level tenancy, passkeys, idempotent Stripe webhooks, plan versioning, proration, dunning and revenue metrics.

### [Subscribe to Hands On FullStack Development on Substack →](https://fullstackinfra.substack.com/subscribe?utm_source=github&utm_medium=readme&utm_campaign=pulseledger)

Want the whole plan first? [Read the curriculum](https://fullstackinfra.substack.com/p/the-pulseledger-curriculum?utm_source=github&utm_medium=readme&utm_campaign=pulseledger).

---

By [SystemDR](https://systemdrd.com/?utm_source=github&utm_medium=readme&utm_campaign=pulseledger): hands-on courses in system design, distributed systems and AI engineering. You build the system, run it and break it. [All courses](https://systemdrd.com/courses/?utm_source=github&utm_medium=readme&utm_campaign=pulseledger) · [Free lessons](https://systemdrd.com/trial-lessons/?utm_source=github&utm_medium=readme&utm_campaign=pulseledger)
