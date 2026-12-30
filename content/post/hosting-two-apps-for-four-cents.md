---
title: "Hosting Two Real Apps for Four Cents a Month"
summary: "How I host trailrunn.ing and mealplann.ing on Google Cloud Run and Neon for CA$0.04 a month, without much lock-in."
date: 2026-12-30
tags: ["go", "postgres", "deployment", "serverless", "gcp", "neon"]
---

Five years ago, I wrote a post on this blog called [Serverless Application Stack](/post/serverless-application-stack/), pitching Google Cloud Run paired with CockroachDB Serverless as the dream portable, scale-to-zero stack for hobby projects. At the time, it was mostly an experiment—I deployed my `grpc-postgres` demo, fired off a few requests, and promised myself I'd use it for future side projects.

Well, I actually did. Sort of.

Today I'm running two real web apps in production on an evolved version of that setup: [trailrunn.ing](https://trailrunn.ing), a trail running planner ([open source under MIT](https://github.com/bs-tools/trailrunn.ing)), and `mealplann.ing`, a meal planner. **TL;DR:** In December 2026, Google Cloud charged me **CA$0.04** for both apps combined, and Neon hosted both Postgres databases on its free plan for nothing. The only other hosting cost is the domain names.

This post is strictly about hosting—not how I built the apps, and not what I spent on AI tools to write them (those costs are excluded here). I want to walk through what the stack looks like today, why I moved from CockroachDB Serverless to Neon, the two bugs that quietly woke my servers up and wrecked the bill, how locked in I actually am, and how this compares to hosting on AI app builders like Lovable, Replit, Bolt.new, and v0.

## Not static sites

To set expectations, neither of these is a toy landing page. `trailrunn.ing` alone exposes 183 API methods, runs a map database that computes routes over real trails, syncs hourly with Strava and Garmin, handles photo uploads, and exposes an interface for AI agents. `mealplann.ing` runs on the same architecture.

Before October 2026, `trailrunn.ing` was mostly me exploring Go tooling in a greenfield codebase, with no real push to turn it into a finished product until AI coding tools got capable enough. Since then I've built it with Claude, and the first cloud configuration plus the bulk of the app landed on October 11.

Everything that keeps the monthly bill at four cents comes down to three ideas:

1. **Rent things that sleep.** Both the server and the database shut down completely when nobody is using them.
2. **Design for the free allowance.** Rather than treating free-tier limits as an afterthought, let them shape the architecture and code so normal usage stays comfortably underneath.
3. **Depend on standards, and put the provider behind a switch.** The core app is one ordinary Go binary plus Postgres. Every Google Cloud service it talks to has a plain local replacement built in.

## The December 2026 bill

Here is the actual Google Cloud billing report for both apps combined, exported on December 30, 2026 (so a day or two short of a full month):

| December 2026 (CA$) | List price | Free allowance | Charged |
|---|---:|---:|---:|
| Cloud Run | 1.35 | −1.33 | 0.02 |
| Cloud Storage | 0.02 | 0.00 | 0.02 |
| **Total, both apps** | **1.37** | **−1.33** | **0.04** |

Of those 4 cents, `trailrunn.ing` accounts for about 3. Even that tiny list price wasn't evenly spread across the month: roughly 60% of it came from December 1 and 2 alone, before I fixed a bug that was keeping Cloud Run awake (more on that shortly). Since mid-December, both apps combined have used roughly 7 minutes of server CPU per day, estimated from the daily list cost at US$0.000024 per CPU-second and around CA$1.40 to the US dollar.

![Share of free allowances used](/img/hosting-four-cents/3-free-allowance-used.svg "Share of free allowances used")

Across both providers, usage is sitting well inside the free tiers:

- **Neon compute (`trailrunn.ing`):** 51.88 of 100 CU-hours (52%, Dec 2–30)
- **Neon compute (`mealplann.ing`):** 25.3 of 100 CU-hours (25%, Dec 2–30)
- **Cloud Run CPU (both apps):** ~20% of the 180,000 vCPU-second allowance (CA$1.23 at list price is roughly 37,000 vCPU-seconds)
- **Neon storage (`trailrunn.ing`):** 109 MB of 1 GB (11%)
- **Neon transfer (`trailrunn.ing`):** 242 MB of 5 GB (5%)

### What if every free allowance disappeared?

Whenever someone shows off a near-zero cloud bill, the obvious objection is: *free tiers go away*. Fair point. So I worked out what these two apps would cost at list rates with zero free allowances: roughly **US$9 a month** total (about US$8.70 in the comparison chart later on). That breaks down to under US$0.50 for Google Cloud at list price, and around US$8.25 for both databases at Neon's [Launch rates](https://neon.com/faqs/managed-postgres-databases-free-tier) of US$0.106 per CU-hour and US$0.35 per GB-month.

Not free, obviously, but still very cheap for two full-stack apps—and comforting to know the floor isn't a cliff.

## The setup (and what changed since 2021)

The compute half of my [2021 serverless stack](/post/serverless-application-stack/) held up remarkably well. Cloud Run is still hard to beat for a lone developer: you hand it a standard container image, it scales to zero, it bills only while handling requests, and you can run the exact same binary on your laptop.

The biggest change is the database. Back in 2021, I picked CockroachDB Serverless because it offered PostgreSQL compatibility, a generous free tier, no administration, and—crucially—explicit spending limits so a runaway query couldn't generate a surprise bill. This time around, I'm using **Neon serverless Postgres**. It gives me standard Postgres (including the PostGIS and pgRouting extensions that let `trailrunn.ing` compute routes over real trails without paying for a routing API), suspends automatically after 5 idle minutes, and offers a separate free allowance *per project*. Better still, it preserves that same safety net I liked about CockroachDB: if a free-tier project runs out of compute, Neon [suspends it until the next cycle](https://neon.com/docs/introduction/plans) rather than quietly charging overages.

Here is how the pieces fit together:

{{< mermaid >}}
flowchart LR
  B[Browser] --> R
  A["User's own AI agent"] --> R
  W[Strava and Garmin webhooks] --> R
  S["Scheduler: hourly sync, daily map check"] --> R
  R["Server: one Go binary, 0 or 1 instances"] --> N[("Postgres on Neon")]
  R --> G[("Object storage: photos, bulky data, caches")]
  R --> J["Import job: large, runs for minutes"]
  J --> N
  J --> G
{{< /mermaid >}}

Each component is chosen specifically to keep idle cost at zero and active cost tiny:

| Piece | Choice | Why it stays cheap |
|---|---|---|
| Server | One Go binary with the web app embedded, on Google Cloud Run | 0 to 1 instances, 1 CPU, 512 MiB. Billed only while handling requests |
| Database | Neon serverless Postgres | Suspends after 5 idle minutes. PostGIS and pgRouting replace a paid routing service |
| Files | Cloud Storage | Bulky data that is never queried stays out of Postgres |
| Heavy work | Separate Cloud Run job (2 CPUs, 4 GiB) | Spins up a bigger machine for a few minutes so the main server can stay tiny |
| Schedules | Cloud Scheduler | Three jobs are free, so two syncs share one job |
| Domain & TLS | Cloud Run domain mapping | No load balancer to pay for |
| Deployment | GitHub Actions and Terraform | Merging to `main` deploys in about 6 minutes, with no stored cloud credentials |
| Monitoring | Cloud Trace and Error Reporting | Within free allowances. No custom metrics, because those are billed |
| Guardrails | Max 1 instance, plus alerts at 50%, 90%, and 100% of CA$1/month | Alerts only warn; the instance cap is what actually bounds the bill |

### Understanding the free allowances

| Service | Free each month |
|---|---|
| [Cloud Run](https://cloud.google.com/run/pricing) | 180,000 CPU-seconds (50 hours), 360,000 GiB-seconds, and 2 million requests—*shared across a billing account* |
| [Cloud Storage](https://cloud.google.com/storage/pricing) | 5 GB, 5,000 writes, and 50,000 reads in three US regions |
| [Neon](https://neon.com/docs/introduction/plans) | 100 CU-hours, 1 GB of storage, and 5 GB of transfer—*per project* |

That shared-vs-per-project distinction matters as soon as you host more than one app. Every app on my GCP billing account draws from the same 50 hours of Cloud Run CPU, whereas each Neon project gets its own 100 CU-hours.

A CU-hour is one Neon compute unit running for an hour. At the smallest size (0.25 CU), 100 CU-hours gives you about 400 hours awake per month. A month has roughly 730 hours, which means an always-on 0.25 CU database would need 182.5 CU-hours. **An always-on database wouldn't fit; a sleeping one does easily.**

![Neon compute against the free plan](/img/hosting-four-cents/2-neon-compute.svg "Neon compute against the free plan")

## Designing for the limits

Running within these guardrails wasn't purely a Terraform exercise. Once the app went live in October, the constraints quickly pushed me to clean up a few things in the codebase:

| When | Change |
|---|---|
| Oct 12 | Reworked background syncs for a server that only runs during requests |
| Oct 13–15 | The single instance hit 532 MiB of its 512 MiB limit and requests failed; bounded memory use instead of buying a bigger instance |
| Oct 14–15 | Batched database calls to cut round-trip wait time (each round trip takes about 28 ms, and waiting is billed time on Cloud Run) |
| Oct 17 | Moved activity recordings out of Postgres into Cloud Storage—they were taking up 198 MB of a 250 MB database |
| Dec 2 | Fixed open AI client connections |
| Dec 15 | Cached the calendar feed |

In hindsight, every single one of those changes made the app better, not just cheaper. Batching queries, bounding memory, and keeping bulky blobs out of Postgres are good engineering habits at any budget.

## What wakes it up

For a small personal app, human visitors aren't what drive the bill. Software that quietly keeps the stack awake is. Both of the real cost problems I hit were exactly that.

### AI clients that held the line open

In November, the two apps racked up **CA$16.42** of Google Cloud usage at list price—more than twice the free CPU allowance (my rough estimate is about CA$10 actually charged after the free tier). In December, list price dropped to **CA$1.37**.

When I dug into the logs, I found requests lasting *exactly* 120 seconds, back to back, whenever an AI client was connected. The culprit was a library default: the server was advertising that its list of tools might change. Claude's clients saw that flag and opened a stream to listen for updates. Cloud Run cut each stream off after two minutes, and the client immediately opened another one.

Because Cloud Run bills for the entire duration a request is open, an idle streaming connection costs just as much as a busy one. `trailrunn.ing`'s billable time had jumped from about 2 hours a week to about 15. [The fix (PR #281)](https://github.com/bs-tools/trailrunn.ing/pull/281) was straightforward: stop advertising tool-list changes that never happen. Both apps got the fix around December 2, and daily usage fell by roughly 95% overnight.

![Daily Google Cloud usage in December](/img/hosting-four-cents/1-daily-cost.svg "Daily Google Cloud usage in December")

The small bump on December 5–7 likely coincides with re-importing the map data. Since then, daily list usage has usually been under CA$0.02.

### A smart home that polled the calendar

The second wake-up call was on the database side. My Home Assistant instance was fetching a calendar feed from `trailrunn.ing` every 15 minutes—roughly 2,900 requests a month. Because Neon stays awake for at least 5 minutes after any query, every single poll woke the database back up. By my estimate, that one calendar feed was burning about **33 CU-hours a month**—a third of the entire free plan—for a schedule that rarely changed.

[The fix (PR #310)](https://github.com/bs-tools/trailrunn.ing/pull/310) serves the feed from a cached file and invalidates it only when a workout changes. A companion change stopped a freshly booted server from querying Postgres just to verify its schema. I didn't measure the exact before-and-after drop on Neon, so the 33 CU-hour saving is an estimate, but the principle holds: anything a machine polls on a timer should never touch a sleeping database.

## How locked in is it?

A little, in well-defined places.

The whole server runs on my laptop with `make run`—Postgres in a local container, no Google account required. That works because every Google service is wired behind an optional configuration setting with an ordinary local default:

| Google or Neon piece | Without it | Effort to replace |
|---|---|---|
| Cloud Run | One Linux binary in a standard container image; runs on any container host or small VPS | Low |
| Neon | Standard Postgres; dump and restore to any host offering PostGIS and pgRouting (which narrows the field) | Low to medium |
| Cloud Storage | Falls back to a local directory; the storage interface has three core methods, so another provider is a small adapter | Low |
| Cloud Scheduler | On an always-on server, syncs run in the background on their own; the map refresh would need a new trigger | Low |
| Cloud Run job | Imports run inside the server process, which would then need more memory | Low |
| Cloud Trace | Uses OpenTelemetry; point it at another collector | Very low |
| Error Reporting | Optional | Very low |
| Terraform | About 1,000 lines describing Google Cloud—this would be rewritten | **The real lock-in** |

Out of roughly 63,000 lines of Go in `trailrunn.ing`, only about 400 talk to Google's storage, scheduler, job, and error services. Users sign in with passkeys, which are bound to the domain name rather than the hosting provider, so moving hosts while keeping the domain and database should keep every login intact.

I should be honest about what hasn't been tested: I haven't actually migrated the app to another cloud. Running locally with `make run` proves the application code doesn't need Google, not that a production migration would be painless.

There is also a softer kind of lock-in: **the price**. Plenty of providers can run a Go container and a Postgres database, but far fewer let both the compute and the database sleep for free. Leaving would be straightforward; staying at four cents a month might not be.

## Compared with AI app builders

If you're building a small web app today with AI, the default pitch is an all-in-one builder—Lovable, Replit, Bolt.new, or v0—that bundles the AI editor, hosting, and often a database into one monthly subscription. My setup separates building from hosting: you write the code however you like, and you pay for hosting strictly by use.

![Prices compared](/img/hosting-four-cents/4-monthly-price.svg "Prices compared")

To be fair, that chart is **not** apples to apples: the builder subscriptions include AI credits or tokens to build with, whereas my blue bars are hosting only. (And on the first bar, CA$0.04 is under US$0.04.)

| | This setup | Lovable | Replit | Bolt.new | v0 |
|---|---|---|---|---|---|
| Entry paid plan (USD) | None | $25/month ([Pro](https://lovable.dev/pricing)) | $20/month ([Core](https://replit.com/pricing)) | $25/month ([Pro](https://bolt.new/pricing)) | $30/user/month ([Plus](https://v0.app/pricing)) |
| Hosting a live app | By use, after free allowances | From credits; 20 monthly Cloud credits included on Free and Pro | From credits; [Autoscale](https://docs.replit.com/billing/deployment-pricing) is $2/month base + use; shared VM from $15/month | Included | Deploys to Vercel |

It's also worth being fair about free plans: Lovable's free tier includes the same 20 monthly Cloud credits, so a small, quiet app hosted there can also cost nothing.

### What you can take with you

The old knock against app builders—that they trap your source code—is mostly out of date. Getting your code out is usually the easy part. The sticky pieces are the database, authentication, secrets, and surrounding services:

| Builder | Code | Database | Logins and the rest |
|---|---|---|---|
| Lovable | Syncs to GitHub; [official docs](https://docs.lovable.dev/tips-tricks/deployment-hosting-ownership) cover self-hosting | Schema exports automatically, data via CSV; [no automatic move](https://axonbuild.com/blog/lovable-export-database) to your own Supabase | Files, secrets, and auth settings [move by hand](https://www.lovablemigration.com/guide/export-lovable-project) (sources disagree on whether passwords survive) |
| Replit | Downloads or pushes to a repo | Standard Postgres [dump and restore](https://dev.to/noahcontrolplane/how-to-take-a-replit-app-to-production-stay-on-replit-or-move-off-and-what-has-to-change-either-kbm) | Replit's built-in sign-in [stops working elsewhere](https://livemy.app/blog/host-replit-app) and has to be replaced |
| Bolt.new | Exports to GitHub or ZIP as an [ordinary project](https://hostwares.com/guides/bolt-app-own-hosting) | Can be transferred to your own Supabase organization | Secrets and version history stay behind |
| v0 | Not researched | Not researched | Not researched |

So the real distinction isn't "locked in" versus "free to go." **With a builder, portability is a migration you do later. With this setup, it's a property the code has from day one.**

### Which should you choose?

| Situation | Better fit |
|---|---|
| Testing an idea this week, or not comfortable in a cloud console | An app builder |
| One small app on a builder you already pay for | Stay; hosting is probably covered |
| Several small apps that sit mostly idle | This setup |
| Unusual requirements: Postgres extensions, heavy batch jobs, custom protocols | This setup |
| Paying customers who expect uptime | Neither as described—budget for paid tiers and redundancy |

There's also a reasonable middle ground: prototype in a builder, export the code once the idea sticks, and host it this way.

## A recipe you can follow

If you want to replicate this setup for your own projects, here is the checklist I'd follow:

1. **Ship one container.** Embed the web frontend inside your server binary so there's only one artifact to build and deploy.
2. **Pick a host that scales to zero and bills by request.** Set minimum instances to `0` and maximum instances to `1`.
3. **Pick a Postgres host that suspends when idle.** Stick to standard Postgres features or widely available extensions.
4. **Keep state out of the server.** Anything written to local disk disappears the moment the container sleeps.
5. **Put bulky files in object storage** behind a tiny interface that has a local-directory implementation.
6. **Let a scheduler and webhooks wake the app.** Background goroutines or cron loops don't run while your server is asleep.
7. **Move heavy work into a separate job.** Don't size your always-available server for its worst 5 minutes of the week.
8. **Batch database calls.** Every 28 ms round trip to a remote serverless database is billed server time.
9. **Cache anything machines poll** so automated fetches never wake the database.
10. **Set a budget alert at $1, then actually read the bill monthly.** Watch *list price before free allowances*, not just the final charge—that's how you catch waste before it crosses the line.
11. **Keep it runnable locally without the cloud.** `make run` is the cheapest portability test you'll ever write.

## The honest downsides

Before anyone copies this blindly, here is what you're giving up:

- **Cold starts.** The first visit after a quiet stretch waits for both Cloud Run and Neon to wake up. I haven't formally measured the latency, but you can feel it.
- **Zero redundancy.** Capping Cloud Run at one 512 MiB instance bounds your bill, which also means a real traffic spike will queue or fail.
- **Hard stops on the database.** When a Neon project exhausts its free compute, it suspends until the next billing cycle. Your app goes down instead of costing more—great for hobby projects, bad for paying customers.
- **Upfront setup work.** Cloud accounts, IAM permissions, ~1,000 lines of Terraform, and a GitHub Actions pipeline are real work compared to clicking "Publish" in a builder.
- **Unproven at scale.** This is tailored for small, mostly idle audiences. Nothing here tells you how it behaves with thousands of concurrent users.

## Wrapping up

Five years after my first serverless stack post, the core idea feels even more relevant—especially now that AI makes it so easy to spin up personal tools. A few things stood out to me after running this setup for real:

- **Idle cost is the number to compare.** Most personal apps do nothing 99% of the time. Before picking a platform, ask what it charges you to sit still.
- **Machines are the traffic.** As more AI agents and automations connect to small apps, "scales to zero" depends heavily on how well-behaved those clients are—and library defaults still assume an always-on server.
- **Free allowances hide waste until they don't.** Watching list usage before discounts is the only way to catch a slow leak early.
- **Lock-in is a gradient.** A thousand lines of Terraform and 400 lines of Go glue code are a very fair trade for four-cent hosting. Building your user auth on a proprietary platform service is a much bigger commitment.
- **Let users bring their own AI.** By exposing tools to the user's own assistant instead of embedding a chatbot, `trailrunn.ing` has no LLM bill at all. A built-in chatbot could easily cost more than all of this hosting combined.

If you enjoyed this blog post, have any questions or input, don't hesitate to contact me on [@jbrandhorst.com](https://bsky.app/profile/jbrandhorst.com) or under `jbrandhorst` on the Gophers Slack. I'd love to hear your thoughts!
