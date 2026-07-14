# Web Development & System Design Notes

*A study notebook that starts from first principles (what even is localhost?) and builds up to designing real distributed systems — with original diagrams for every concept.*

Every explanation here follows the same rule: **simple enough for a newcomer, precise enough for an engineer.** Analogies open each topic; trade-offs, failure modes, and metrics close it — because in system design, knowing *what breaks and what you gave up* is the actual expertise.

---

## Table of Contents

**Part 1 — Foundations: Localhost, Webhooks, and Tunnels**
1. [What Is Localhost, Really?](#1-what-is-localhost-really)
2. [Ports: The Apartment Numbers of Your Machine](#2-ports-the-apartment-numbers-of-your-machine)
3. [APIs vs. Webhooks: Who Starts the Conversation?](#3-apis-vs-webhooks-who-starts-the-conversation)
4. [Polling vs. Push: Why Webhooks Exist at All](#4-polling-vs-push-why-webhooks-exist-at-all)
5. [Tunnels: Giving Localhost a Public Front Door](#5-tunnels-giving-localhost-a-public-front-door)

**Part 2 — Three System Design Projects**
6. [Project 1: A Distributed Load Testing Platform](#6-project-1-a-distributed-load-testing-platform)
7. [Project 2: A Video Processing Pipeline](#7-project-2-a-video-processing-pipeline)
8. [Project 3: A Distributed Job Queue](#8-project-3-a-distributed-job-queue)

**Part 3 — The Big Picture**
9. [The Shared Patterns Behind Everything](#9-the-shared-patterns-behind-everything)
10. [Glossary](#10-glossary)

---

# Part 1 — Foundations: Localhost, Webhooks, and Tunnels

## 1. What Is Localhost, Really?

When you start ("spin up") a web server on your machine, it does **not** join the public internet. It binds to **localhost** — a special hostname that maps to the IP address `127.0.0.1`, known as the **loopback address**. The name is literal: any packet sent to it makes a U-turn *inside* your operating system's network stack. It never reaches your network card, your WiFi, or your router. The traffic loops back before it can leave.

Think of localhost as a **private practice room**:

- **It is a complete testing environment.** Your whole site runs there — you can break things safely and restart in seconds.
- **It serves your static files faithfully.** Pages, styles, and images load exactly as they would in production, so what you see is a trustworthy preview.
- **Your machine plays both roles.** It is simultaneously the *server* (handing out pages) and the *client* (the browser requesting them).
- **It is invisible to the outside world.** Two independent mechanisms guarantee this: the loopback design (packets physically never leave the machine) and your home router's NAT (unsolicited inbound connections are dropped by default).

![Localhost is a private practice room](images/01_localhost.png)

> **The professor's aside:** loopback isolation is a *feature*, not a limitation. It means you can run a half-finished, insecure, bug-ridden app all day without exposing it to the internet's constant background noise of scanners and bots. The trouble only begins when you *need* the outside world to reach you — which brings us to webhooks.

## 2. Ports: The Apartment Numbers of Your Machine

You've seen addresses like `localhost:3000`. The number after the colon is the **port**, and the mental model is simple: if the IP address is the **street address of a building**, the port is the **apartment number** inside it.

![Ports are apartment numbers](images/07_ports_apartments.png)

One machine runs many network programs at once — a web app, a database, a cache. Each one *listens* on its own port so the operating system knows which program should receive which incoming connection. Two programs cannot listen on the same port at the same time; if you've ever seen the error `EADDRINUSE: address already in use`, you tried to move a second tenant into an occupied apartment.

A few conventions worth memorizing:

| Port | Conventional tenant |
|---|---|
| 80 | HTTP (plain web traffic) |
| 443 | HTTPS (encrypted web traffic) |
| 3000, 5173, 8080 | common dev-server defaults |
| 5432 | PostgreSQL |
| 6379 | Redis |

Ports below 1024 are "privileged" (historically requiring administrator rights to bind), which is one reason dev servers default to high numbers like 3000.

## 3. APIs vs. Webhooks: Who Starts the Conversation?

The internet's application layer runs on two complementary communication patterns, and the entire difference is **who dials first.**

**An API is checking the mailbox.** Your app sends a request — *"What's the weather?"* — and receives a response — *"Sunny, 75°F."* This is the **request/response (pull)** model. You initiate; they answer. Crucially, this works fine from localhost, because *outgoing* connections are always allowed to leave your machine. It's *incoming* visitors who are blocked.

**A webhook is a doorbell.** Another service pushes an update **to you** the instant something happens — *"Someone just paid you!"* This is the **push** model. To set it up, you register a **webhook URL**: the address where the service should deliver the news.

And there's the failure: if the address you register is `localhost:3000`, you have registered an address that only exists inside your own computer. It is like telling the pizza driver to deliver to *"my bedroom."* The driver cannot find your bedroom from the street. The payment service cannot find your localhost from the internet. **Your APIs will work from localhost; your webhooks will fail — every time.**

![APIs work from localhost, webhooks don't](images/02_api_vs_webhook.png)

Webhooks are everywhere in modern development, which is why this matters so much in practice:

- A payment provider notifying your server that a charge succeeded
- GitHub notifying your CI system that new code was pushed
- A chat platform notifying your bot that a message arrived
- A calendar service notifying your app that an event changed

## 4. Polling vs. Push: Why Webhooks Exist at All

A fair question: if push is so troublesome, why not just ask repeatedly? You can — it's called **polling** — and understanding *why it's worse* is the real lesson.

![Polling wastes effort and adds delay](images/08_polling_vs_webhook.png)

With polling, you ask "*any news yet?*" on a timer. Two costs follow immediately:

1. **Waste.** Almost every poll returns "nothing new." Multiply that by thousands of clients polling every few seconds and you've built a machine for converting electricity into pointless HTTP requests. Providers hate it; many rate-limit you for it.
2. **Latency.** News arrives, on average, *half your polling interval* late. Poll every 60 seconds and you learn about a payment up to a minute after it happened.

Push (webhooks) eliminates both: total silence until the moment of the event, then instant delivery. The price of admission is the one requirement polling never had — **you must be publicly reachable.** That trade-off (efficiency and immediacy in exchange for reachability) is the entire reason tunneling tools exist.

## 5. Tunnels: Giving Localhost a Public Front Door

A tunneling tool (ngrok is the most famous; many alternatives exist) lends your localhost a **temporary public address**. The mechanism is genuinely clever and worth understanding precisely:

1. Your machine runs the tunnel client, which makes an **outgoing** connection to the tunnel provider's servers. Outgoing is always allowed — this is the same reason your APIs worked.
2. The client **keeps that connection open**, like propping a door ajar from the inside.
3. The provider assigns you a public URL (e.g., `abc123.ngrok.io`) on *their* infrastructure.
4. When a webhook arrives at that public URL, the provider forwards it **back down the connection you opened**, straight to your localhost.

The traffic effectively sneaks in through a door that you opened from the inside — no router configuration, no firewall changes, no public IP required.

![A tunnel gives localhost a public address](images/03_ngrok_tunnel.png)

### What an experienced developer knows about tunnels

- **Development tool, not production hosting.** A tunnel exposes your laptop to the entire internet. Perfect for testing a webhook integration for an afternoon; a terrible foundation for a real product.
- **URLs are ephemeral on free tiers.** Restart the tunnel, get a new random URL, re-register your webhook. (Paid tiers offer stable subdomains.)
- **Treat the open tunnel as an attack surface.** While it's up, anyone who knows or guesses the URL can send requests to your machine. Two habits mitigate this: *verify webhook signatures* (every serious provider signs its webhook payloads so you can confirm authenticity), and *close the tunnel when you're done*.
- **The concept outlives any brand.** ngrok, Cloudflare Tunnel, localtunnel, and others all implement the same idea. (The speaker whose video inspired these notes was blocked by ngrok and simply switched tools — the architecture didn't care.)

---

# Part 2 — Three System Design Projects

> **Why projects instead of more reading?** Reading about system design is like reading about swimming. These three builds each force you into the water: coordinating machines, absorbing traffic bursts, surviving failures. And they overlap *on purpose* — patterns learned in one keep resurfacing in the others, exactly as they do in industry.
>
> **The unifying theme:** distributed systems engineering is largely the discipline of accepting that machines **will** fail, networks **will** drop messages, and traffic **will** spike — then designing so none of it takes you down.

## 6. Project 1: A Distributed Load Testing Platform

### The plain-words version

You own a store and want to know: *what happens if 10,000 customers show up at once?* So you hire a crowd of robot shoppers to flood the store on purpose — and watch what breaks. A load testing platform does this for software: it generates enormous volumes of synthetic traffic so you discover your app's breaking point **before** real users do.

The word *distributed* is where the design challenge lives. One computer can only generate so much traffic (its CPU, memory, and network all saturate). Real load requires a **fleet** of machines working in concert — and coordinating fleets is where system design truly begins.

![Load testing platform architecture](images/04_load_testing.png)

### The components, and the decisions hiding inside each

**The controller (the coach).** Where you define the scenario: how many simulated users, how fast they ramp up, which endpoints they hit, in what sequence, for how long. The controller splits the plan into assignments and distributes them to workers. *Design question to wrestle with:* what happens if the controller itself crashes mid-test? (Options: checkpoint its state so a replacement can resume; or accept that a controller crash aborts the test and make aborting clean.)

**The test fleet of containers (the robot crowd).** Containers are lightweight, disposable, identical boxes — ideal here for three reasons: they start in seconds, their uniformity makes results reproducible, and they can be created or destroyed by the hundreds with one command. This project is your practical introduction to **container orchestration**.

**Auto-scaling (growing and shrinking the crowd).** The platform should detect on its own that the current fleet can't produce the requested load — workers pinned at 100% CPU, or achieved requests-per-second falling short of the target — and add containers automatically, then shrink when the test winds down so you aren't paying for idle machines.

Auto-scaling is best understood as a **feedback loop**, exactly like a thermostat:

![Auto-scaling feedback loop](images/10_autoscaling_loop.png)

The subtle step is the **cooldown**. Scale too eagerly and the system *oscillates* — add machines, overshoot, remove machines, undershoot, repeat forever. Engineers call this **flapping**, and every real auto-scaler has damping built in to prevent it. Your choice of *scaling signal* matters too: scaling on CPU, on achieved-vs-requested throughput, and on queue depth all behave differently under different failure conditions. There is no universally correct answer — only trade-offs you should be able to defend.

**Monitoring — of BOTH sides.** The detail most beginners miss, and the one that most reliably signals experience. You must observe the **target** (latency, error rate, throughput, resource usage) *and* your **own fleet** (are workers alive? are they actually producing the load you requested?). If a worker silently dies and you don't notice, your report claims the target survived a load that was never fully delivered. **In any measurement system, monitoring the measurer is as important as monitoring the measured.**

### Reporting results like a professional: percentiles, not averages

When your platform reports the target's latency, resist the average. Averages hide pain.

![Latency percentiles](images/09_latency_percentiles.png)

Latency distributions have **long tails**: most requests are fast, but a meaningful minority are dramatically slow (garbage-collection pauses, cache misses, lock contention). The standard vocabulary:

- **p50 (median):** half of requests were faster than this. The "typical" experience.
- **p95:** 1 in 20 requests was slower than this. Where problems start to show.
- **p99:** 1 in 100 requests was slower than this. Your unluckiest users — and at scale, "1 in 100" is thousands of people per minute.

A system with a lovely 80 ms average can simultaneously have a 2-second p99. The average says "fine"; the p99 says "one percent of your users think your site is broken." Report p50/p95/p99 and you're speaking the language of production engineering.

### Failure scenarios worth designing for

- **A worker dies mid-test.** The classic detection tool is a **heartbeat**: workers ping the controller every few seconds; missed heartbeats mark a worker dead, triggering replacement (and honest annotation of the results).
- **Clock skew.** Merging metrics from hundreds of machines onto one timeline is complicated by the fact that no two machine clocks agree perfectly. Aggregate with humility.
- **The load generator becomes the bottleneck.** If your workers saturate before the target does, you'll wrongly conclude the target is fine. Fleet-side monitoring exists precisely to catch this.
- **Runaway tests.** Build a big red STOP button that halts the entire fleet instantly. And a hard rule: **only ever point this tool at systems you own or have explicit permission to test.** Uninvited load testing is indistinguishable from a denial-of-service attack, legally and technically.

### Metrics that matter

| Side | Metrics |
|---|---|
| Target | latency p50/p95/p99, error rate, throughput, CPU/memory |
| Fleet | requests generated vs. requested, worker health, connection errors |

### Tech you could reach for

Docker (containers) · Kubernetes, ECS, or Nomad (orchestration & scaling) · Prometheus + Grafana (metrics & dashboards) · Redis or NATS (controller→worker command bus). Writing the traffic generator yourself is a superb exercise in **async I/O** — one machine simulating thousands of users must juggle thousands of concurrent connections without a thread per user.

### What this project teaches

Container orchestration · horizontal scaling · distributed coordination · heartbeats & failure detection · honest metrics aggregation · how systems behave at their breaking point.

---

## 7. Project 2: A Video Processing Pipeline

### The plain-words version

A factory assembly line, but for videos. A user uploads one raw file; your pipeline transforms it into everything needed to stream smoothly to any device, anywhere. Video is a superb teaching domain because the files are huge, the processing is genuinely heavy (transcoding can take longer than the video's runtime), and users expect it all to "just work" — precisely the combination that forces good architecture.

![Video pipeline architecture](images/05_video_pipeline.png)

### The four stations, with the engineering underneath

**Station 1 — Upload.** The raw file lands in **object storage** (the S3-style "infinite bucket of files" model — flat, cheap, effectively limitless, built for exactly this). Two production-grade details:

- **Pre-signed URLs:** rather than funneling a 2 GB video *through* your application server, the server hands the browser a short-lived, permission-scoped URL to upload **directly to storage**. Your server coordinates; it never touches the bytes.
- **Resumable, chunked uploads:** the file travels as many small pieces, and a dropped connection resumes from the last confirmed chunk. Nobody accepts restarting a 2 GB upload at 99%.

**Station 2 — Transcode to multiple resolutions.** Processors produce several renditions: 1080p for big screens on fast connections, 720p and 480p for phones and weak WiFi. This is the foundation of **adaptive bitrate streaming (ABR)** — the player measures the viewer's bandwidth continuously and switches renditions mid-playback:

![Adaptive bitrate streaming](images/11_adaptive_bitrate.png)

This is why a video rarely freezes on your phone: the moment your connection dips, the player silently drops to 480p rather than stalling, then climbs back up when bandwidth recovers. Buffering was traded for a moment of softness — an excellent bargain. (The formats implementing this are **HLS** and **DASH**: the video is cut into small segments at each quality, and a manifest file tells the player what exists.)

**Station 3 — Generate thumbnails.** Extract frames so users see a preview before pressing play. Simple version: grab the frame at the 10% mark. Fancier: score frames for sharpness and colorfulness and pick the best, or produce an animated hover-preview.

**Station 4 — Serve via CDN.** A **Content Delivery Network** keeps cached copies of your files on servers scattered worldwide, so a viewer in Tokyo is served from Tokyo, not from your origin across an ocean. Two enormous wins: startup latency drops (physics — shorter round trips), and your origin's load collapses. The health metric here is **cache hit ratio**: at 95%, only 1 request in 20 ever reaches your storage. The CDN is absorbing the internet for you.

### The architecture decisions hiding inside

- **Decouple upload from processing.** The upload should complete and tell the user "got it!" *immediately*, with transcoding proceeding in the background. Concretely: put a **queue** between the stations (see Project 3 — not a coincidence). A thousand simultaneous uploads then simply lengthen the queue rather than crushing the transcoders.
- **Track job state durably.** Every video walks a state machine: `uploaded → queued → processing → ready` (or `failed`). Users *will* ask "where is my video?" — the answer must survive a server crash, so state lives in a database, not in memory.
- **Idempotency — make redoing safe.** If a transcoding worker crashes at 90% and the job retries, the retry must not corrupt output or produce duplicates. Design each step so running it twice is harmless (e.g., write to a temp location, then atomically rename). This habit is one of the most important in all of distributed systems.
- **Fan-out and parallelism.** One upload becomes many independent jobs (1080p, 720p, 480p, thumbnails) that run in parallel on different machines. The advanced version: split one long video into segments, transcode segments *in parallel across many workers*, then stitch — how the big platforms make an hour-long upload playable in minutes.

### Failure scenarios worth designing for

- **Corrupted or hostile uploads.** Validate before processing. A malformed file must not crash a worker — and must not become a **poison message** that clogs the pipeline by retrying forever (Project 3's dead letter queue is the antidote).
- **Partial completion.** The 720p rendition succeeded; the 1080p failed. Is the video "ready"? You need an explicit policy — publish what's done, or all-or-nothing. Real teams argue about exactly this.
- **Storage economics.** Every video becomes four or more files. Do you keep the giant raw original forever (re-processable later, expensive) or delete it after transcoding (cheap, irreversible)? A genuine business trade-off, not just a technical one.

### Metrics that matter

Time-to-ready (upload finished → playable) · processing backlog depth · transcode failure rate · CDN cache hit ratio · viewer start-up time.

### Tech you could reach for

**FFmpeg** (the universal transcoding Swiss-army knife) · S3 or MinIO (object storage) · any queue from Project 3's world · CloudFront or Cloudflare (CDN) · HLS/DASH (adaptive streaming formats).

### What this project teaches

Object storage at scale · background processing · fan-out parallelism · state machines · idempotency · CDNs & caching · multi-stage pipelines with independent failure domains.

---

## 8. Project 3: A Distributed Job Queue

### The plain-words version

The ticket machine at a deli counter. Customers (users) take a ticket (submit a job) and go about their day instead of standing around. Behind the counter, several employees (workers) serve tickets in order. That's a job queue: submit work, let it wait in line, process it **asynchronously** — nobody waits.

This is the quiet workhorse inside almost every serious application: sending emails, generating reports, resizing images, crunching data — anything too slow to make a user stand there for.

![Distributed job queue](images/06_job_queue.png)

### The components

- **Job submission.** The user hands over a task and *immediately* receives a **job ID** — a receipt for checking status later. This instant-receipt pattern is what makes applications feel fast even when the underlying work is slow.
- **The queue.** Jobs wait in an orderly line. The queue is the system's **shock absorber**: a million jobs arriving at once simply make the line longer instead of crashing anything downstream. This property — absorbing bursts so downstream components see a steady, survivable flow — is called **buffering**, and it's among the most valuable ideas in all of system design.
- **Workers.** Independent processes that loop forever: grab the next job, do the work, report the result. Need more throughput? Add workers — the queue doesn't care whether there are 2 or 200. Horizontal scaling in its purest form.
- **Retries with exponential backoff.** Real systems fail *constantly* in small ways — a network blip, a briefly-overloaded database. Failed jobs return to the queue and retry, waiting longer between each attempt:

![Exponential backoff](images/13_exponential_backoff.png)

  The doubling delay embodies a theory of failure: a first failure was *probably* a blip (retry quickly), but repeated failures suggest something genuinely wrong (back off and stop hammering a struggling service). The professional touch is **jitter** — adding randomness to each delay so that thousands of jobs which failed together don't all retry in the same instant, re-creating the very stampede that hurt the service the first time (the "thundering herd").

- **The dead letter queue (the lost & found bin).** A job that exhausts all retries is neither retried forever nor silently discarded. It moves to the **DLQ** — a holding area where a human inspects it, fixes the root cause, and replays it. Without a DLQ, a single **poison job** either vanishes mysteriously or clogs your queue for eternity. A sudden spike in DLQ arrivals is usually the very first symptom of a freshly-shipped bug.

### The full life of a job

Every job walks a state machine, and every transition is an event your system must record durably:

![Job state machine](images/12_job_state_machine.png)

### The deep questions a job queue forces you to answer

These four questions are where this project earns its reputation. Each is a genuine open trade-off, and being able to articulate them *is* system design fluency.

**1. Delivery guarantees — and why "exactly once" is nearly impossible.**
If a worker grabs a job and then crashes, did the job happen? The standard answer is **at-least-once delivery**: the job will be retried, so it *might* execute twice — which is why jobs must be **idempotent** (safe to redo). But why not exactly-once? Here is the famous argument, compressed: the worker can crash *after completing the work but before recording the acknowledgment*. From the outside, that state is **indistinguishable** from crashing before the work started. No protocol can tell the two apart, so the system must choose: retry (risking duplication — at-least-once) or don't (risking loss — at-most-once). "Exactly-once processing" in practice always means *at-least-once delivery plus idempotent handlers*. Knowing this argument cold is a hallmark of real understanding.

**2. Visibility timeouts (job leases).**
When a worker claims a job, the job turns invisible to other workers for a lease period. If the worker dies without finishing, the lease expires and the job reappears for someone else — automatic crash recovery with zero coordination. Choosing the timeout is a trade-off: too short, and slow-but-healthy jobs get claimed twice; too long, and crashed jobs sit in limbo. (Sophisticated systems let workers *extend* their lease while making progress.)

**3. Ordering and priority.**
Strict first-in-first-out across many parallel workers is surprisingly expensive and usually unnecessary. Sharper questions: do some jobs deserve to skip the line (**priority queues**)? Must jobs *for the same user* run in order even if global order is relaxed (**per-key ordering**)? Relaxing guarantees you don't need is how systems get fast.

**4. Backpressure.**
What happens when work arrives faster than workers can *ever* finish? The queue grows without bound until memory or disk runs out — unless you choose a policy: **reject** new submissions (fail fast, callers retry later), **shed** low-priority work, or **scale** workers up (Project 1's feedback loop again). Pretending unbounded input can't happen is not a policy.

### Metrics that matter

**Queue depth** (the single most important signal — a steadily growing line means you are falling behind) · job wait time · job processing time · retry rate · DLQ arrival rate.

### Tech you could reach for

Ready-made: RabbitMQ, AWS SQS, Redis + BullMQ or Celery, Kafka for the heavy-duty log-based flavor. **The best learning path, though, is building a simple one yourself** on Redis or Postgres — you will rediscover, firsthand and unforgettably, exactly why visibility timeouts and idempotency exist.

### What this project teaches

Asynchronous processing · buffering & backpressure · retry strategies & exponential backoff with jitter · at-least-once vs. exactly-once semantics · idempotency · visibility timeouts · operational debugging via dead letter queues.

---

# Part 3 — The Big Picture

## 9. The Shared Patterns Behind Everything

These were never three unrelated projects. Project 3's queue sits *literally inside* Project 2's pipeline (the buffer between upload and transcoding). Project 1's controller-to-worker command channel is queue-shaped too. Project 1's auto-scaling loop is the answer to Project 3's backpressure question. The overlaps are the curriculum.

![The shared patterns](images/14_shared_patterns.png)

The patterns, stated once, plainly:

1. **Scale horizontally.** Many identical, disposable workers beat one heroic machine — they're cheaper, and any one of them can die without drama.
2. **Put queues between stages.** Buffers turn traffic spikes into longer lines instead of outages, and let each stage scale independently.
3. **Expect failure everywhere.** Machines crash, networks drop, disks fill. Design *for* it: heartbeats to detect it, retries to absorb it, DLQs to quarantine it.
4. **Make work idempotent.** If redoing a step is harmless, retries become safe, and at-least-once delivery becomes good enough — which is fortunate, because it's also all you can get.
5. **Back off with jitter.** Patient, randomized retries protect struggling services from stampedes.
6. **Monitor everything — including your own tooling.** An unobserved system is an unknown system, and a measurement tool that isn't itself measured produces lies.
7. **Report percentiles, not averages.** The long tail is where users actually suffer.

Learn these once, and you will start recognizing them in every architecture you meet — because every large system you've ever used is built from them.

## 10. Glossary

| Term | Meaning |
|---|---|
| **Loopback (127.0.0.1)** | The IP address that routes traffic back into your own machine; what `localhost` resolves to |
| **Port** | The "apartment number" that directs traffic to a specific program on a machine |
| **Webhook** | An HTTP callback: a service pushes event notifications to a URL you register |
| **Polling** | Repeatedly asking for updates; wasteful and laggy compared to push |
| **Tunnel** | An outbound connection held open so inbound traffic can be forwarded to a private machine |
| **Container** | A lightweight, isolated, disposable environment for running one program identically anywhere |
| **Orchestration** | Automated management of many containers: placement, scaling, healing |
| **Horizontal scaling** | Adding more machines (vs. vertical: a bigger machine) |
| **Heartbeat** | A periodic "I'm alive" signal used to detect dead workers |
| **p50 / p95 / p99** | Latency percentiles; the tail (p99) reveals what averages hide |
| **Object storage** | Flat, effectively-infinite file storage (the S3 model) |
| **Pre-signed URL** | A short-lived, permission-scoped URL letting a client upload/download directly to storage |
| **Transcoding** | Converting a video into different resolutions/formats |
| **Adaptive bitrate (ABR)** | Player switches quality levels in real time to match bandwidth (HLS/DASH) |
| **CDN** | Globally distributed cache serving content from near the viewer |
| **Cache hit ratio** | Fraction of requests served by the cache without touching the origin |
| **Idempotent** | Safe to execute more than once with the same result |
| **At-least-once delivery** | Guarantee that a job runs ≥1 time; duplicates possible, so pair with idempotency |
| **Visibility timeout** | The lease during which a claimed job is hidden from other workers |
| **Exponential backoff** | Doubling the wait between retries; add **jitter** (randomness) to avoid stampedes |
| **Dead letter queue (DLQ)** | Quarantine for jobs that failed all retries, awaiting human inspection |
| **Backpressure** | Strategy for when work arrives faster than it can ever be processed |
| **Poison message** | A malformed job that fails every attempt and would clog the queue without a DLQ |
| **Thundering herd** | Many clients retrying/requesting simultaneously, overwhelming a recovering service |
| **Flapping** | An auto-scaler oscillating up and down because it reacts too eagerly |

---

## About the Author

**Alireza Minagar, MD, MBA, MS (Bioinformatics), MS (Software Engineering)**
*AI/ML Software Engineer • AWS Certified Machine Learning Engineer • Neurologist & Neuroimmunologist*

Alireza Minagar is a physician-engineer working at the intersection of clinical medicine, bioinformatics, and software engineering. A neurologist and neuroimmunologist by training, he builds production AI/ML systems for healthcare — pairing first-hand clinical domain knowledge with full-stack engineering. His flagship portfolio project, [TrialMatch AI](https://github.com/aliminagar/TrialMatch_2026), is a clinically-grounded, engineering-rigorous take on a real trial-enrollment problem.

- **Physician + engineer** — an MD and clinician with 290+ peer-reviewed publications who also designs, builds, and ships production software.
- **AI/ML depth** — AWS Certified Machine Learning Engineer, with graduate training in both Bioinformatics and Software Engineering.
- **Clinical-AI focus** — decision-support tools grounded in real clinical workflows and source-of-truth data, not black-box scores.

🔗 [LinkedIn](https://www.linkedin.com/in/alireza-minagar-ai) · 🔗 [GitHub](https://github.com/aliminagar)

---

*All diagrams in this repository are original, generated programmatically. Notes are written from scratch as a learning exercise — corrections and discussion welcome via issues.*
