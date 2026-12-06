# lunaroute max plan: what $199.99 buys, is 4 concurrent requests enough, and who should stay on Pro? (full plan table + overflow rules)

LunaRoute's Max plan costs **$199.99 per month** and gives you **4 priority concurrent requests**, plus capacity for up to **8 additional overflow requests** that only run when the fleet has spare room. Included inference carries no monthly token cap.

Whether that is the right $199.99 comes down to one number: how many model calls your agents have in flight at the same moment on a busy afternoon. Below is the full plan table, a concrete way to count your own peak with Claude Code, the overflow rules that decide whether Max behaves like 4 slots or something closer to 12, and the cases where upgrading is the wrong fix.

> **Quick pick:** you regularly run 3–4 model calls at once (a main Claude Code session plus parallel subagents, or several worktrees), Max at **$199.99/mo** is the tier that stops the queueing. If you mostly run one session at a time, Pro at $99 covers it, and paying twice that buys slots you will not use.
> 👉 [Start LunaRoute Max at $199.99/month](https://app.lunaroute.com/start?plan=max&billing=monthly&ref=LRDMVHCWKN)

One clarification before the numbers. LunaRoute Max is a plan on an inference platform that serves open-weight models (GLM 5.3, GLM 5.3 Flash, DeepSeek 4.1 Flash, Muse Spark Open, with access varying by plan) to coding agents through an OpenAI-compatible API. It is not a Claude subscription, and holding one has no effect on the other.

## Every LunaRoute plan side by side

| Plan | Priority concurrency | Price | What actually differs | Start |
| --- | --- | --- | --- | --- |
| Personal Agent | 1, scheduled as capacity allows, **no priority scheduling** | $19.99/mo | Separate product for a single personal agent; not a coding plan | [See the Personal Agent product](https://app.lunaroute.com/start?ref=LRDMVHCWKN) |
| Pro | 2 | $99.00/mo | Overflow included, email support, change plans anytime | [Start Pro](https://app.lunaroute.com/start?plan=pro&billing=monthly&ref=LRDMVHCWKN) |
| Max | 4 (plus up to 8 overflow, capacity permitting) | **$199.99/mo** | Same feature set as Pro with twice the priority slots | [Start Max](https://app.lunaroute.com/start?plan=max&billing=monthly&ref=LRDMVHCWKN) |
| Apex | 6 | $299.00/mo | Two more priority slots than Max, priority email support | [Start Apex](https://app.lunaroute.com/start?plan=apex&billing=monthly&ref=LRDMVHCWKN) |
| Teams | 10 | $499.99/mo | Per-member concurrency caps, dedicated Slack support, add +10 priority bundles at $499.99/mo or $4,999.99/yr | [Start Teams](https://app.lunaroute.com/start?plan=teams&billing=monthly&ref=LRDMVHCWKN) |
| Enterprise | Custom | Not published | Dedicated deployments and custom routing | [Ask about Enterprise terms](https://app.lunaroute.com/start?ref=LRDMVHCWKN) |

All four coding plans run on the same infrastructure and the same curated model list. Priority scheduling is about queue position, not speed: the terms state plainly that it does not guarantee a particular response time or generation speed. Overflow is included on every coding plan, and external providers plus optional tools (web search, OCR, document conversion) are billed separately.

## What 4 concurrent requests actually runs

A concurrent request is one model call actively processing. It starts when the request reaches the model and ends when the response finishes. Requests sitting in a queue do not count, and neither does the time an agent spends running tests, editing files, or waiting for you to approve something. Agents spend a lot of their working life not calling the model, which is why the slot count you need is usually lower than the number of windows you have open.

For Claude Code specifically, the counting rule is simple: one session holds one slot while it is generating, and every parallel subagent holds one more while it runs.

- **Pro (2 priority):** one session, plus an occasional second session or a short burst of subagents. This is the common solo-developer shape.
- **Max (4 priority):** you regularly have up to four calls generating at the same time. A main session fanning out to two or three subagents fits here, and so does running two agents in separate worktrees that both happen to be thinking.
- **Apex (6 priority):** five or six simultaneous agents, with batch work pushed to the background tier.

Running one agent per git branch is where concurrency adds up fastest, and it is also where people overestimate. The peak count is how many of those branches call the model in the same second, which is almost always lower than the number of terminals on screen. If you keep six worktrees open but only two are generating at any moment, Pro handles it and Max gives you headroom.

## How overflow really behaves on Max

Max's overflow is the part most comparisons get vague about, and it has four properties that change how you size the plan.

**It is automatic and needs no special model name.** Keep sending normal requests when the 4 priority slots are busy and LunaRoute uses available overflow capacity. This applies to managed text generation on default scheduling: chat completions, legacy completions, messages, and responses. Image generation does not use overflow at all and waits for priority capacity. Embeddings and System One requests draw on their own separate limits.

**Eight is a ceiling, not a second allowance.** The documentation describes Max as 4 priority concurrent requests plus capacity for up to 8 additional overflow requests, and states that those extra requests depend on available capacity rather than forming another guaranteed priority block. Read the plan as 4 slots you can count on in a busy hour, with a burst layer on top that appears when other customers are quiet. Do not read it as 12 concurrent requests.

**Overflow is only on by default for organizations created from September 28, 2026.** If your workspace existed before that date, it kept whatever setting it had, and you have to switch overflow on yourself from the Settings page of the dashboard. Until then, extra requests simply wait under the normal queue rules. This is the single most common reason someone buys Max, sees the same queueing as before, and concludes the plan does nothing.

**You can tell an overflowed response from a background one.** Overflow responses carry `X-LunaRoute-Service-Class: background` and `X-LunaRoute-Warning: overflowed-to-background`. They run at lower priority, may take longer, and count at background weight toward fair use, while token prices stay unchanged. Two kinds of request never overflow: those that explicitly set `X-LunaRoute-Scheduler: realtime`, and those already using a `-background` model suffix. Only default-scheduled requests are eligible.

👉 [See exactly what the Max plan includes before you switch](https://app.lunaroute.com/start?plan=max&billing=monthly&ref=LRDMVHCWKN)

## Three rules that change the billing math

### 1. Slices consume concurrency in multiples

Appending `-2x` or `-4x` to a model name requests that many slices, and a sliced request costs that many concurrent requests against your plan. `-2x` takes two slots, `-4x` takes four. The token goes last, after any `-background` selector or SLA suffix, so `deepseek-4.1-flash-background-120s-2x` is a background request with a 120-second window and two slices.

When fewer slots are free than the request asks for, your organization's shortfall policy decides. The default, `downgrade`, serves it on whatever is free with at least one slice so it starts a little slower instead of failing; `reject` gives the slots back, parks the request, and returns the concurrency 429 if the full count does not free up before the deadline. The API does not report how many slices a request actually received, and billing uses the base model id. If you write routing rules, match sliced ids by prefix (`deepseek-4.1-flash*`) rather than exact model name.

### 2. The 60-second park races your client timeout

Excess priority requests park for up to 60 seconds. A full queue rejects immediately with HTTP `429`, `Retry-After: 60`, and the error code `CONCURRENT_REQUEST_LIMIT_EXCEEDED`.

Because the priority park deadline is exactly 60 seconds, a client configured with a 60-second timeout may be racing the gate rather than hitting an independent timeout, and you get failures that look like capacity problems when the real problem is your own setting. Give clients a timeout comfortably above 60 seconds plus time for generation, and keep any parallel worker pool no larger than your priority allowance. If you are seeing regular 429s, check per-member caps before assuming the plan is too small.

### 3. Background work should not be competing for slots

`-background` requests fill gaps around interactive work and can wait up to 240 seconds for a slot. The parameters and dialect stay the same, only scheduling changes: `{"model": "glm-5.3-background"}`. If your organization has no background entitlement, the request falls back to the priority pool and comes back with `X-LunaRoute-Warning: no-background-entitlement`.

Document processing, evaluations, indexing, and overnight runs belong here. If your interactive sessions feel slow while a batch job runs, moving the batch to the background tier is the fix, and it costs nothing.

## Max vs Pro vs Apex: the decision rules

Max costs **$100.99 more per month than Pro** and buys exactly two more priority slots, with the same feature list. That is the whole trade. Pay it when your bottleneck is simultaneous generation from parallel subagents or parallel sessions, because that is the only thing the extra money changes.

Check the background tier first if your bottleneck is batch-shaped. A queue full of document conversions and eval runs is not a signal to upgrade; it is a signal that those jobs should carry the `-background` suffix and wait their 240 seconds while your 2 priority slots stay free for interactive work.

Apex sits **$99.01 above Max** with 6 priority slots and priority email support. Move there when you consistently need five or six calls generating at once, or when support response time matters to you. If you are weighing Max against Apex for a two-person team, compare the combined price against Teams at $499.99, which brings 10 priority slots plus the per-member controls that neither Max nor Apex has.

The counting method that keeps people from overbuying: look at the dashboard's Usage & Metrics page, which shows the share of requests that were queued and how long they waited. If both numbers climb during your busy hours, you need more priority slots. If only overflowed responses show up occasionally, you are sized correctly.

👉 [Move from Pro to Max and keep the same models and API key](https://app.lunaroute.com/start?plan=max&billing=monthly&ref=LRDMVHCWKN)

## Who should not buy Max

**Solo developers with one session.** One Claude Code session uses one slot while generating. Pro's second slot already covers a quick parallel session, and the difference between $99 and $199.99 goes a long way toward other tools.

**Anyone whose load is mostly batch.** Pro plus `-background` handles evaluations, indexing, and overnight processing without touching your priority slots. Upgrading to Max to run more batch jobs in parallel is paying for the wrong resource.

**Teams of three or more sharing one pool.** Max has no per-member concurrency controls, so one person's batch job can occupy the whole pool. Teams at $499.99 adds 10 priority slots plus independent caps on priority and overflow for each member or service user. A cap of `0` blocks that member from a pool immediately with a 429 instead of parking, and a positive number is a ceiling rather than a reservation, so unused headroom stays available to everyone else. Changes take effect within about a minute, and can be automated per user through the org provisioning API.

Two limits apply across plans and are worth knowing before you plan capacity. System One, the decision model, runs at 5 concurrent requests on every plan unless an override says otherwise. Embedding capacity is its own entitlement and may be zero on plans that do not include embeddings. Bring-your-own-key traffic uses a flat platform-level cap and does not consume your plan allowance.

## Before you click buy

Two things to confirm, both quick.

**Check that overflow is enabled on your organization.** If your workspace predates September 28, 2026, open the dashboard Settings page and turn it on. You can verify the effective configuration, live occupancy, and a daily history of served, queued, and refused requests through `GET /v1/capacity`. Organization admin overrides always win over plan defaults, so the plan page number and your actual allowance can differ.

**Count simultaneous model calls, not terminals.** Write down the highest number of requests you have seen generating at the same instant in the past week. Four or fewer with occasional spikes means Max is right. Two means Pro is enough. Five or six sustained means Apex.

Upgrades take effect immediately and are prorated, while downgrades start at the next billing cycle. That asymmetry makes starting small cheap: buy the tier that covers your typical peak, watch the metrics for a week, and move up only if queueing persists.

👉 [Check the current Max price and start the upgrade](https://app.lunaroute.com/start?plan=max&billing=monthly&ref=LRDMVHCWKN)
