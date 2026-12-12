# I'm Jodi. I love a hard problem.

I'm the co-founder of [Aryze](https://aryze.io) and the founder of [Jomena Group](https://jomena.group).

I build financial software, run most of my own infrastructure and design hardware. Lately I've been spending a lot of time on two projects: a European cloud platform you can run yourself and a new way to visit a doctor in Sweden.

## Flintcell

Flintcell is the working name for a European alternative to Cloudflare Workers that I'm building around a simple idea. You should be able to own the machines, run the applications and keep control of the data.

Most of my own stack already runs on it.

I started with a fork of [Deno's celld](https://github.com/denoland/celld), took it apart to rework how it runs and isolates multiple applications, and rewrote the entire control plane and host layer from scratch in Rust. What runs today is a very different piece of infrastructure from where it started.

It runs Workers, Durable Objects with embedded SQLite, D1, KV, R2, Queues, Workflows and dynamic functions. Idle cells hibernate to zero memory, active cells take well under a megabyte, and dozens of real apps run comfortably on one inexpensive European server. Every acknowledged write replicates to object storage, so even if a node dies and loses its local disk, state comes back cleanly with nothing lost.

[How it works and how cheaply it runs.](https://github.com/J0UH/self-hosted-cloud)

## Vårdstationen

I'm working with doctors and clinic owners in Sweden on [Vårdstationen](https://vardstation.se), a connected station for self-service primary care.

The idea is to use the time you're waiting for a doctor to prepare for the consultation. An AI guide would help you describe what's wrong and take the measurements the clinical team has selected. By the time the doctor joins the video call, your readings, images and recordings would already be in the visit record.

The doctor makes every medical decision.

I'm building the station software and the doctor's interface, and designing our own handheld instrument and dock. The design brings together temperature, pulse and oxygen saturation, ECG, heart and lung sounds, and cameras for the throat, skin and ears.

The enclosure and circuit boards are designed in code. I can change the shape of the handheld and run a check to see whether the electronics still fit inside it.

We're also drafting the EU MDR technical documentation and an ISO 13485 quality management system. The station is in development and has no medical device approval or CE marking.

## Aryze

At [Aryze](https://aryze.io), we build money software for banks and payment companies.

- [MoneyOS](https://github.com/J0UH/moneyos-platform) coordinates payments, conversion, compliance checks and settlement, keeping a record of what happened at each step. [Follow a payment through the system.](https://aryze.io/platform)
- Digital Cash covers [issuance and redemption](https://aryze.io/products/digital-cash), [FX](https://aryze.io/products/trading-fx) and moving tokens between networks.
- Money in and out brings [Pay by Bank](https://aryze.io/products/pay-by-bank) and [smart money](https://aryze.io/products/walletless-settlement) into the same customer journey.
- The [Open Banking Sandbox](https://sandbox-bank.aryze.io) simulates seven European banks. Developers can initiate a payment through a PSD2 API, approve it and follow the ISO 20022 messages through to the receiving bank.

## Jomena Group

I founded [Jomena Group](https://jomena.group), a Nordic engineering and advisory group with two divisions.

I lead Jomena Systems. We build and run software, financial systems and AI applications. We also take on fractional CTO roles, review architectures, conduct technical due diligence and help companies prepare for compliance reviews.

[Jomena Nuclear](https://jomena.group/nuclear/) advises on nuclear decommissioning, radioactive waste management, clearance and free release, radiation protection and regulatory reporting.

## Agent harnesses and tooling

I build harnesses and tools for coding agents and run the infrastructure behind them.

One of them reviews pull requests using several models independently. A separate judge checks each finding against the code before it gets posted. Even if every reviewer agrees, the judge can throw the finding out.

I also work on portable agent skills, workflows that survive interruptions and wait for human decisions, self-hosted web crawling and research, and a pool of CI runners on our own machines.

## A few other things I've built

- [goodix-5201-linux](https://github.com/J0UH/goodix-5201-linux). My laptop had a fingerprint reader that Linux thought was a USB modem. I reverse-engineered its protocol and wrote a libfprint driver for it.
- [foresight-gap](https://github.com/J0UH/foresight-gap). How much money would a battery earn if you scheduled it using tomorrow's electricity price forecast? Compare that with what it could have earned with perfect foresight. [Try it in your browser.](https://j0uh.github.io/foresight-gap/)
- A MiCA white paper generator that turns structured data into Inline XBRL documents without running Excel macros.

[About the work I can share publicly](https://github.com/J0UH/J0UH/blob/main/ABOUT.md)

[Get in touch](mailto:ju@jomena.group)
