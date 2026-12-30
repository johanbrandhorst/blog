---
title: "Hosting Two Real Apps for Four Cents a Month"
summary: "How I host trailrunn.ing and mealplann.ing on Google Cloud Run and Neon for CA$0.04 a month, without much lock-in."
date: 2026-12-30
tags: ["go", "postgres", "deployment", "serverless", "gcp", "neon"]
---

Five years ago, I wrote a post on this blog called [Serverless Application Stack](/post/serverless-application-stack/), about pairing Google Cloud Run with CockroachDB Serverless for hobby projects. At the time I tested it out with my `grpc-postgres` demo and said I'd probably use it for future experiments.

Today I'm running two live web apps on an updated version of that setup: [trailrunn.ing](https://trailrunn.ing), a trail running planner ([open source under MIT](https://github.com/bs-tools/trailrunn.ing)), and `mealplann.ing`, a meal planner.

TL;DR: in December 2026, Google Cloud charged me CA$0.04 for both apps together, and Neon hosted both Postgres databases on its free plan for $0. The only other hosting cost is the domain names. (AI development costs are excluded here; this post is just about hosting.)

In this post, I'll walk through how the stack is put together, why I moved from CockroachDB Serverless to Neon, two bugs that woke the stack up and inflated the bill, how much lock-in is involved, and how this compares to hosting on AI app builders like Lovable, Replit, Bolt.new, and v0.

## What the apps do

Both apps have real backends rather than static pages. `trailrunn.ing` alone has 183 API methods, a map database that computes routes over real trails, hourly syncs with Strava and Garmin, photo uploads, and an interface for AI agents. `mealplann.ing` runs on the same architecture.

Before October 2026, `trailrunn.ing` was mostly me exploring Go tooling in a greenfield codebase, with no real push to turn it into a finished product until AI coding tools got capable enough. Since then I've built it with Claude, and the first cloud configuration plus most of the app landed on October 11.

The hosting setup relies on three basic ideas:

1. **Rent things that sleep.** Both the server and the database shut down when nobody is using them.
2. **Design for the free allowance.** The free-tier limits shape the code and architecture so normal usage stays well below them.
3. **Depend on standards, and put the provider behind a switch.** The app is one Go binary plus Postgres, and every Google Cloud service it uses has a local fallback built in.

## The December 2026 bill

Here is the Google Cloud billing report for both apps combined, exported on December 30, 2026 (so a day or two short of a full month):

| December 2026 (CA$) | List price | Free allowance | Charged |
|---|---:|---:|---:|
| Cloud Run | 1.35 | -1.33 | 0.02 |
| Cloud Storage | 0.02 | 0.00 | 0.02 |
| **Total, both apps** | **1.37** | **-1.33** | **0.04** |

Of those 4 cents, `trailrunn.ing` accounts for about 3. The usage was also uneven: roughly 60% of the list price came from December 1 and 2 alone, before I fixed a bug that was keeping Cloud Run awake. Since mid-December, both apps together have used about 7 minutes of server CPU per day, estimated from the daily list cost at US$0.000024 per CPU-second and around CA$1.40 to the US dollar.

![Share of free allowances used](/img/hosting-four-cents/3-free-allowance-used.svg "Share of free allowances used")

Usage across both providers sits well below the monthly free limits:

- Neon compute (`trailrunn.ing`): 51.88 of 100 CU-hours (52%, Dec 2 to 30)
- Neon compute (`mealplann.ing`): 25.3 of 100 CU-hours (25%, Dec 2 to 30)
- Cloud Run CPU (both apps): ~20% of the 180,000 vCPU-second allowance (CA$1.23 at list price is about 37,000 vCPU-seconds)
- Neon storage (`trailrunn.ing`): 109 MB of 1 GB (11%)
- Neon transfer (`trailrunn.ing`): 242 MB of 5 GB (5%)

### What if the free allowances go away?

Free tiers do change or disappear, so I worked out what both apps would cost at list rates with no free allowances at all. It comes out to roughly US$9 a month (about US$8.70 in the comparison chart below): under US$0.50 for Google Cloud at list price, and around US$8.25 for both databases at Neon's [Launch rates](https://neon.com/faqs/managed-postgres-databases-free-tier) of US$0.106 per CU-hour and US$0.35 per GB-month. That's still pretty reasonable for two apps if the free plans ever vanish.

## The setup (and what changed since 2021)

The compute side of my [2021 serverless stack](/post/serverless-application-stack/) held up well. Cloud Run is still a great fit for solo projects: you give it a standard container image, it scales to zero, it bills only while handling requests, and you can run the same binary locally.

The main change is the database. In 2021 I picked CockroachDB Serverless for its PostgreSQL compatibility, free tier, lack of admin overhead, and explicit spending limits. This time I'm using Neon serverless Postgres instead. It gives me standard Postgres along with the PostGIS and pgRouting extensions (which let `trailrunn.ing` compute routes over real trails without paying for a routing API), suspends after 5 idle minutes, and gives each project its own free allowance. It also keeps the safety net I liked about CockroachDB: if a free-tier project runs out of compute, Neon [suspends it until the next cycle](https://neon.com/docs/introduction/plans) rather than billing overages.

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

| Piece | Choice | Why it stays cheap |
|---|---|---|
| Server | One Go binary with the web app embedded, on Google Cloud Run | 0 to 1 instances, 1 CPU, 512 MiB. Billed only while handling requests |
| Database | Neon serverless Postgres | Suspends after 5 idle minutes. PostGIS and pgRouting replace a paid routing service |
| Files | Cloud Storage | Bulky data that is never queried stays out of Postgres |
| Heavy work | Separate Cloud Run job (2 CPUs, 4 GiB) | Gets a bigger machine for a few minutes so the main server can stay small |
| Schedules | Cloud Scheduler | Three jobs are free, so two syncs share one job |
| Domain & TLS | Cloud Run domain mapping | No load balancer to pay for |
| Deployment | GitHub Actions and Terraform | Merging to `main` deploys in about 6 minutes, with no stored cloud credentials |
| Monitoring | Cloud Trace and Error Reporting | Within free allowances. No custom metrics, since those are billed |
| Guardrails | Max 1 instance, plus alerts at 50%, 90%, and 100% of CA$1/month | Alerts only warn; the instance cap is what bounds the bill |

### Free allowances

| Service | Free each month |
|---|---|
| [Cloud Run](https://cloud.google.com/run/pricing) | 180,000 CPU-seconds (50 hours), 360,000 GiB-seconds, and 2 million requests (shared across a billing account) |
| [Cloud Storage](https://cloud.google.com/storage/pricing) | 5 GB, 5,000 writes, and 50,000 reads in three US regions |
| [Neon](https://neon.com/docs/introduction/plans) | 100 CU-hours, 1 GB of storage, and 5 GB of transfer (per project) |

The shared vs. per-project split matters once you run more than one app. Every app on my GCP billing account shares the same 50 hours of Cloud Run CPU, while each Neon project gets its own 100 CU-hours.

A CU-hour is one Neon compute unit running for an hour. At the smallest size (0.25 CU), 100 CU-hours works out to about 400 hours awake per month. A month has roughly 730 hours, so an always-on 0.25 CU database would need 182.5 CU-hours and wouldn't fit on the free plan. Auto-suspend is what makes it work.

![Neon compute against the free plan](/img/hosting-four-cents/2-neon-compute.svg "Neon compute against the free plan")

## Designing for the limits

Once the app went live in October, the resource limits pushed me to make a handful of changes in the codebase:

| When | Change |
|---|---|
| Oct 12 | Reworked background syncs for a server that only runs during requests |
| Oct 13-15 | The single instance hit 532 MiB of its 512 MiB limit and requests failed; bounded memory use instead of buying a bigger instance |
| Oct 14-15 | Batched database calls to cut round-trip wait time (each round trip takes about 28 ms, and waiting is billed time on Cloud Run) |
| Oct 17 | Moved activity recordings out of Postgres into Cloud Storage (they were taking up 198 MB of a 250 MB database) |
| Dec 2 | Fixed open AI client connections |
| Dec 15 | Cached the calendar feed |

Most of these were worth doing anyway. Batching queries, bounding memory, and keeping large blobs out of Postgres are good practice at any budget.

## What wakes it up

With small personal apps, automated traffic can easily cost more than actual users. Both of the cost spikes I ran into came from background clients keeping the stack awake.

### AI clients holding connections open

In November, the two apps racked up CA$16.42 of Google Cloud usage at list price, more than twice the free CPU allowance (roughly CA$10 charged after the free tier, as an estimate). In December, list price dropped to CA$1.37.

The logs showed back-to-back requests lasting exactly 120 seconds whenever an AI client was connected. A library default was advertising that the server's list of tools might change, so Claude's clients opened a stream to listen for updates. Cloud Run cut each stream off after two minutes, and the client immediately opened another one.

Because Cloud Run bills for the whole time a request stays open, an idle stream costs as much as active work. Billable time on `trailrunn.ing` had jumped from about 2 hours a week to about 15. [The fix (PR #281)](https://github.com/bs-tools/trailrunn.ing/pull/281) was to stop advertising tool-list changes that never happen. Both apps got the fix around December 2, and daily usage dropped by about 95%.

![Daily Google Cloud usage in December](/img/hosting-four-cents/1-daily-cost.svg "Daily Google Cloud usage in December")

The small bump on December 5-7 likely lines up with re-importing the map data. Since then, daily list usage has usually stayed under CA$0.02.

### Home Assistant polling the calendar

The second issue was on the database side. My Home Assistant setup was fetching a calendar feed from `trailrunn.ing` every 15 minutes, about 2,900 times a month. Each fetch woke Neon for at least 5 minutes. By my estimate, that single calendar feed was burning about 33 CU-hours a month (a third of the free plan) for a schedule that rarely changed.

[The fix (PR #310)](https://github.com/bs-tools/trailrunn.ing/pull/310) serves the feed from a cached file and clears the cache when a workout changes. A second change stopped a freshly started server from querying Postgres just to verify its schema. I didn't measure the exact drop on Neon afterwards, so the 33 CU-hour saving is an estimate, but caching anything a machine polls on a timer is an easy win when your database sleeps.

## How locked in is it?

There is some lock-in, mostly in places that are easy to see.

The server runs on my laptop with `make run` using Postgres in a local container, with no Google account needed. Each Google service is wired behind an optional config setting with a local default:

| Google or Neon piece | Without it | Effort to replace |
|---|---|---|
| Cloud Run | One Linux binary in a standard container image; runs on any container host or small VPS | Low |
| Neon | Standard Postgres; dump and restore to any host offering PostGIS and pgRouting (which narrows the field) | Low to medium |
| Cloud Storage | Falls back to a local directory; the storage interface has three core methods, so another provider is a small adapter | Low |
| Cloud Scheduler | On an always-on server, syncs run in the background on their own; the map refresh would need a new trigger | Low |
| Cloud Run job | Imports run inside the server process, which would then need more memory | Low |
| Cloud Trace | Uses OpenTelemetry; point it at another collector | Very low |
| Error Reporting | Optional | Very low |
| Terraform | About 1,000 lines describing Google Cloud, which would need to be rewritten | The real lock-in |

Out of roughly 63,000 lines of Go in `trailrunn.ing`, only about 400 talk to Google's storage, scheduler, job, and error services. Users sign in with passkeys, which are tied to the domain name rather than the hosting provider, so moving hosts while keeping the domain and database should keep logins working.

One caveat: I haven't actually migrated the app to another provider yet. Running locally with `make run` proves the code doesn't require Google Cloud, but it doesn't prove a production migration would be completely smooth.

There is also a softer kind of lock-in on price. Plenty of hosts can run a Go container and a Postgres database, but fewer let both sleep for free. Moving the app off GCP and Neon would be straightforward, though keeping the bill at four cents a month might take more work.

## Compared with AI app builders

AI app builders like Lovable, Replit, Bolt.new, and v0 bundle an AI editor, hosting, and often a database into a single subscription. This setup keeps building and hosting separate, so you can write the code however you want and pay for hosting by use.

![Prices compared](/img/hosting-four-cents/4-monthly-price.svg "Prices compared")

That chart is not like for like: the builder subscriptions include AI credits or tokens for building, while the blue bars are hosting only. (On the first bar, CA$0.04 is under US$0.04.)

| | This setup | Lovable | Replit | Bolt.new | v0 |
|---|---|---|---|---|---|
| Entry paid plan (USD) | None | $25/month ([Pro](https://lovable.dev/pricing)) | $20/month ([Core](https://replit.com/pricing)) | $25/month ([Pro](https://bolt.new/pricing)) | $30/user/month ([Plus](https://v0.app/pricing)) |
| Hosting a live app | By use, after free allowances | From credits; 20 monthly Cloud credits included on Free and Pro | From credits; [Autoscale](https://docs.replit.com/billing/deployment-pricing) is $2/month base + use; shared VM from $15/month | Included | Deploys to Vercel |

To be fair about free plans, Lovable's free tier also includes 20 monthly Cloud credits, so a small app hosted there may also cost nothing.

### What you can take with you

The old complaint that builders trap your code is mostly out of date. Getting the source code out is usually easy enough; the trickier parts are the database, logins, secrets, and surrounding services:

| Builder | Code | Database | Logins and the rest |
|---|---|---|---|
| Lovable | Syncs to GitHub; [official docs](https://docs.lovable.dev/tips-tricks/deployment-hosting-ownership) cover self-hosting | Schema exports automatically, data via CSV; [no automatic move](https://axonbuild.com/blog/lovable-export-database) to your own Supabase | Files, secrets, and auth settings [move by hand](https://www.lovablemigration.com/guide/export-lovable-project) (sources disagree on whether passwords survive) |
| Replit | Downloads or pushes to a repo | Standard Postgres [dump and restore](https://dev.to/noahcontrolplane/how-to-take-a-replit-app-to-production-stay-on-replit-or-move-off-and-what-has-to-change-either-kbm) | Replit's built-in sign-in [stops working elsewhere](https://livemy.app/blog/host-replit-app) and has to be replaced |
| Bolt.new | Exports to GitHub or ZIP as an [ordinary project](https://hostwares.com/guides/bolt-app-own-hosting) | Can be transferred to your own Supabase organization | Secrets and version history stay behind |
| v0 | Not researched | Not researched | Not researched |

Moving off a builder is definitely possible, it's just a migration project you take on later. With this setup, the app already runs locally without the cloud provider from the start.

### Which should you choose?

| Situation | Better fit |
|---|---|
| Testing an idea this week, or not comfortable in a cloud console | An app builder |
| One small app on a builder you already pay for | Stay; hosting is probably covered |
| Several small apps that sit mostly idle | This setup |
| Unusual requirements: Postgres extensions, heavy batch jobs, custom protocols | This setup |
| Paying customers who expect uptime | Neither as described; budget for paid tiers and redundancy |

You can also split the difference: prototype in a builder, export the code if the project sticks, and move it onto a setup like this.

## A recipe you can follow

If you want to set up something similar for your own apps, here's the checklist I'd use:

1. **Ship one container.** Embed the web frontend inside your server binary so there is only one thing to build and deploy.
2. **Pick a host that scales to zero and bills by request.** Set minimum instances to `0` and maximum instances to `1`.
3. **Pick a Postgres host that suspends when idle.** Stick to standard Postgres features or widely available extensions.
4. **Keep state out of the server.** Anything written to local disk disappears when the container sleeps.
5. **Put bulky files in object storage** behind a small interface with a local-directory implementation.
6. **Let a scheduler and webhooks wake the app.** Background loops don't run while the server is asleep.
7. **Move heavy work into a separate job.** Don't size the main server for its worst few minutes of the week.
8. **Batch database calls.** Each 28 ms round trip to a remote serverless database counts as billed server time.
9. **Cache anything machines poll** so automated fetches don't wake the database.
10. **Set a budget alert at $1 and check the bill monthly.** Look at list price before free allowances as well as the final charge, since that shows waste before it crosses the line.
11. **Keep it runnable locally without the cloud.** `make run` is the easiest portability test you can have.

## Downsides

There are real trade-offs with this setup:

- **Cold starts.** The first visit after a quiet stretch waits for both Cloud Run and Neon to wake up. I haven't measured the latency, but it's noticeable.
- **No redundancy.** Capping Cloud Run at one 512 MiB instance keeps the bill bounded, which also means a traffic spike will queue or fail.
- **Hard stops on the database.** When a Neon project runs out of free compute, it suspends until the next billing cycle. The app goes down instead of costing more, which is fine for personal projects and bad for paying customers.
- **Setup work.** Cloud accounts, IAM permissions, ~1,000 lines of Terraform, and a GitHub Actions pipeline take real effort compared to clicking "Publish" in a builder.
- **Unproven at scale.** This is built for small, mostly idle audiences. I haven't tested how it behaves with thousands of users.

## Wrapping up

Five years after my first serverless stack post, I'm happy with how well this approach works for real side projects. A few things stood out after running it for a couple of months:

- Most personal apps sit idle nearly all the time, so idle cost is usually the main number worth comparing.
- As more AI agents and home automations talk to small apps, "scales to zero" depends on how those clients behave, and a lot of library defaults still assume an always-on server.
- Free allowances hide waste until you cross them, so it's worth checking list usage before discounts.
- Some lock-in is fine if you know where it is. A thousand lines of Terraform and 400 lines of Go glue code are an easy trade for four-cent hosting, whereas tying user auth to a proprietary platform is harder to undo.
- Letting users bring their own AI (by exposing tools to their own assistant instead of running a built-in chatbot) keeps LLM costs completely off my bill. A hosted chatbot could easily cost more than all of this infrastructure combined.

If you enjoyed this blog post, have any questions or input, don't hesitate to contact me on [@jbrandhorst.com](https://bsky.app/profile/jbrandhorst.com) or under `jbrandhorst` on the Gophers Slack. I'd love to hear your thoughts!
