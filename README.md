# FixFlow — from guest problem to fixed

**Big Berlin Hack · {Tech: Europe} · Arbio track · November 2026**

An autonomous property manager for short-stay apartments. It answers the guest, diagnoses the
problem, books the work, **calls the technician**, and writes the ticket itself — and it stops at
money, at urgency, and at decisions it should not make alone.

| | |
|---|---|
| **Demo video (2 min)** | https://drive.google.com/file/d/1wqDgHynChGyIkBWfA0d-rzq3TRTlpJmr/view?usp=sharing |
| **Guest side (live)** | https://fixflow-arbio.vercel.app/stay?chat=1 |
| **The rulebook, public** | https://fixflow-arbio.vercel.app/rulebook |

<img src="media/qr-chat.png" alt="QR code to the guest chat" width="160">

> **The engine is switched off.** It ran on a private machine during the event. The Vercel pages
> still load and say so. To see it working, watch the two-minute video.

## The thing we found before writing any agent

We pointed FixFlow at the operator's own data and asked one question: *does what you tell guests
match what you have actually done?*

> The Kanalblick door-code article says `4471#`.
> An email nobody opened says it changed to `8124#`.
> Ten arriving guests would have been sent to a door that does not open.

Nobody had complained yet. That finding needs no AI conversation, no training and no setup — it
falls out of reconciling two systems the operator already runs. It is in the product as
**Stale knowledge**, and it is why the system refuses to read that code aloud to a guest: two
written sources disagree, so it sends a person instead.

## What it does

- **Tries first, on a leash.** A new issue does not become a ticket. A guided repair loop asks the
  guest *one* step at a time, capped at 3 steps and 12 minutes, with a list of things no guest
  should be asked to touch — fuse boxes, boilers. Past that it stops, because it is now annoying
  the guest rather than helping them.
- **Opens tickets that already know things.** This flat's history, and the building's — three flats
  with one fault is one fault, not three coincidences. Plus whose problem it even is:
  `ours` / `not_ours` / `already_refused`. Some faults belong to the building and we do not hold the
  boiler-room key; saying so beats promising a repair.
- **Works the operations mailbox as a queue.** A Hausverwaltung notice gets resolved to a building,
  its flats, and the named guests arriving into them.
- **Does several things at once.** For a cold flat at night it phones the technician *and* looks for
  somewhere warm in parallel, ranking free flats same building → same property → same city, which is
  the operator's own written process.
- **Actually dials.** Ask it to call you and it calls — any number, no setup.
- **Reads photos.** Attach a picture of anything broken and vision acts on what it sees.
- **The ticket writes itself.** It logs the technician's spoken answer verbatim, sets the due time
  from it, reroutes on a decline, retries after 15 minutes on no answer — and treats a job as
  *transmitted, not accepted* until it is read back.
- **Stops at the line.** Push it toward spending money and it halts, names who must approve, and
  says it is confirming rather than promising a time nobody signed off.

## Stack

Python · FastAPI · a deterministic rule engine that answers in place of the models when no API key
is present · vision for photo diagnosis · Tavily for faults it has never seen · real outbound
telephony · Vercel front end.

---

**The source code is in a private repository.** This page is the public write-up. Code walkthrough or
access on request.
