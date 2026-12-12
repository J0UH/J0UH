# I'm Jodi. I love a hard problem.

I'm the co-founder of [Aryze](https://aryze.io) and the founder of [Vårdstationen](https://vardstation.se) and [Jomena Group](https://jomena.group).

I've spent much of my career building financial software and smart contracts. These days I'm also designing medical instruments, writing the software that goes with them and running most of my own infrastructure.

## Vårdstationen

I spend a lot of my time on [Vårdstationen](https://vardstation.se). We're developing a new way to visit a doctor, together with doctors and clinic owners in Sweden.

The idea is to put the time you spend waiting for a consultation to good use. While you're in the queue, an AI guide would help you describe what's wrong and take the measurements selected by the clinical team. When the doctor joins the video call, your readings, images and recordings would already be there.

The doctor makes every medical decision.

I'm building the station software, the doctor's interface and our own diagnostic handheld and dock. The handheld design brings together temperature, pulse, oxygen saturation, ECG, heart and lung sounds, and cameras for examining the ears, throat and skin.

It's taken me much deeper into electronics and mechanical engineering than anything I've worked on before.

I design the enclosures in Python and generate the circuit boards in code. If I change the shape of the grip or move a sensor on a board, I can rebuild the design and check whether everything still fits. Even the position of the little window your finger rests on matters.

Alongside the hardware and medical software, we're preparing the technical documentation for the EU Medical Device Regulation and developing a quality management system around ISO 13485.

Vårdstationen is in development. It has no medical device approval or CE marking.

[See what a visit could look like.](https://vardstation.se)

## Aryze

I co-founded [Aryze](https://aryze.io) in 2017. A great deal of my work there has been in Web3.

I've worked on decentralised exchanges, liquidity pools, trading systems, programmable vaults and the smart contracts behind financial services. I've also spent years working on how financial institutions can issue, govern and redeem stablecoins.

With [Digital Cash](https://aryze.io/products/digital-cash), that includes deciding who can issue money, who can retire it, what backs it and how holders get their money back. The contracts have to enforce permissions, support changes in governance and leave a history that someone else can verify.

We built technology for burning digital money in one currency and reissuing it in another at an agreed exchange rate. We also built the infrastructure to move it between blockchain networks under the issuer's control.

### A different way to build a stablecoin

One of the projects I'm most interested in now is a new smart contract that works as a financial ledger.

When you talk to a bank about moving money, the conversation gets very quickly to accounts and balances. How much is available? How much is reserved for payments already under way? Who can authorise a withdrawal? When can the bank consider it settled?

We're putting those concepts directly into the contract. An account can hold balances in several currencies, reserve money against an instruction and settle an exchange or transfer under defined rules.

That gives a bank a familiar way to work with programmable money. Its developers can build around accounts, payments and settlement while the underlying contracts handle the token mechanics.

### MoneyOS

[MoneyOS](https://github.com/J0UH/moneyos-platform) brings that work together with banking.

We're connecting accounts, [Pay by Bank](https://aryze.io/products/pay-by-bank), domestic and cross-border payments, currency conversion, crypto on-ramps and off-ramps, wallets and smart-contract settlement through one API. Card issuance is planned next.

I'd like a developer building an application to be able to add a financial backend without spending months integrating ten different providers.

We're building for AI agents too. They can discover the available operations, inspect their requirements, prepare requests and follow a payment through to settlement. The aim is to get much of the integration done in a couple of prompts, with permissions and approvals built into the system.

A substantial part of my work has gone into building towards an Electronic Money Institution (EMI) licence. That has shaped how we design the products, account for customer funds, support safeguarding and segregation, separate responsibilities and keep an audit trail through every movement of money.

Aryze ApS is a Danish technology company. It does not itself hold a banking, payment institution or EMI licence. [How licensing works at Aryze.](https://aryze.io/trust/licenses)

[Explore MoneyOS](https://github.com/J0UH/moneyos-platform) · [Follow a payment](https://aryze.io/platform) · [Open Banking Sandbox](https://sandbox-bank.aryze.io) · [Contact Aryze](https://aryze.io/contact)

## Flintcell

I wanted to run my applications on European servers I control, keep my data there and know what the bill would be at the end of the month.

Flintcell is the working name for the cloud platform I'm building to do that. Most of my own stack already runs on it.

I started with a fork of [Deno's celld](https://github.com/denoland/celld). I took the runtime apart, reworked how it runs and isolates multiple applications, and wrote the control plane and host layer from scratch in Rust.

It runs Workers, Durable Objects with embedded SQLite, D1, KV, R2, Queues, Workflows and dynamic functions.

The economics are what I particularly like. Small applications share a runtime, idle databases leave memory and each application can wake up when it has work to do. I can run dozens of applications, databases and scheduled jobs on one inexpensive Linux server.

I've also spent a lot of time on durability. The runtime replicates database changes and can recover application state after losing a node and its local disk.

[How I rebuilt the runtime and what it costs to run.](https://github.com/J0UH/self-hosted-cloud)

## Jomena Group

I founded [Jomena Group](https://jomena.group), a Nordic engineering and advisory group with two divisions.

I lead Jomena Systems. We build and run software, financial systems and AI applications. We also work as fractional CTOs, review architectures and conduct technical due diligence for founders, boards and investors.

[Jomena Nuclear](https://jomena.group/nuclear/) advises on nuclear decommissioning, radioactive waste management, clearance and free release, radiation protection and regulatory reporting.

## Agent harnesses and tooling

I spend quite a bit of time building harnesses and infrastructure for coding agents.

One of my tools has several models review a pull request independently. A separate judge then checks each finding against the actual code. It can throw out a finding even when every reviewer agrees.

I also build tools for research, self-hosted web crawling, long-running tasks that can pause for a human decision, and continuous integration on my own machines.

## A few other things I've built

- [goodix-5201-linux](https://github.com/J0UH/goodix-5201-linux). My laptop had a fingerprint reader that Linux thought was a USB modem. I reverse-engineered its protocol and wrote a libfprint driver for it.
- [foresight-gap](https://github.com/J0UH/foresight-gap). How much money would a battery earn if you scheduled it using tomorrow's electricity price forecast? Compare that with what it could have earned with perfect foresight. [Try it in your browser.](https://j0uh.github.io/foresight-gap/)
- A MiCA white paper generator that turns structured data into Inline XBRL documents without running Excel macros.

[About the work I can share publicly](https://github.com/J0UH/J0UH/blob/main/ABOUT.md)

[Contact Aryze](https://aryze.io/contact) · [Get in touch with me](mailto:ju@jomena.group)
