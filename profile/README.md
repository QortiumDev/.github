# Qortium Development

[Qortium](https://qortium.app) is a Qortal-family blockchain and data network
for publishing media, messaging, apps, files, identity, and community-run services on
one network.

Qortium is currently running **Previewnet**, a live but temporary network where
the protocol, desktop experience, and QDN app model are still being shaped.
Qortium Core is a Java fork of Qortal Core, but Qortium is not Qortal and is not
intended as a replacement for it. The projects share a lineage while pursuing
different goals and tradeoffs around networking, names, apps, chat, trust,
governance, and whether the network needs a native coin.

> **Early preview:** Qortium has not yet had a production security review.
> Expect resets, incomplete features, and breaking changes. Do not use Qortium
> Home or any wallet-related Qortium code with wallets holding meaningful funds.

## Start here

| Repository | What it is |
| --- | --- |
| [`qortium-home`](https://github.com/QortiumDev/qortium-home) | The desktop and Android app shell for wallets, node status and management, account-aware tabs, and QDN browsing. |
| [`qortium-core`](https://github.com/QortiumDev/qortium-core) | The Java core node—a fork of Qortal Core containing the blockchain, networking, local APIs, QDN, and Previewnet tooling. |
| [`qortium-site`](https://github.com/QortiumDev/qortium-site) | Source for [qortium.app](https://qortium.app), including the plain-language platform overview, comparisons, and setup paths. |
| [`qortium-chat`](https://github.com/QortiumDev/qortium-chat) | A standout QDN app for direct messages, automatically encrypted private groups, and open public rooms without a room operator. |
| [`qortium-trust`](https://github.com/QortiumDev/qortium-trust) | A standout QDN explorer for community-built, on-chain account reputation, including account ratings through Home and read-only browser access. |

Chat and Trust are separate QDN apps rather than features locked into Home.
Home provides the account context and approval boundary; the apps can evolve—or
be replaced by alternatives—without handing wallet keys to app code.

## Try Previewnet

The easiest entry point is **Qortium Home**. It can connect through Previewnet
nodes for read-only browsing and can set up and manage a local Qortium Core node
on desktop.

- Read the overview at [qortium.app](https://qortium.app).
- Visit [Get Qortium](https://qortium.app/downloads.html) for current Home and
  Core releases and Previewnet guidance.
- Treat Previewnet data as disposable. The network will be reset as development
  progresses.

Running your own node helps keep the network community-operated. Core can run on
its own, while Home offers the simpler managed-node path for desktop users.

## QDN app ecosystem

The rest of the organization includes QDN apps and supporting projects for
wallets, names, groups, profiles, publishing and resource management, a document
library, chain and network exploration, minting, node inspection, help, and more.
Browse the [full repository list](https://github.com/orgs/QortiumDev/repositories)
to explore the wider ecosystem.

## Build with us

Qortium is active development software for builders and testers. Useful
contributions include focused bug reports, platform testing, documentation,
accessibility work, QDN apps, node tooling, and review of wallet, signing, and
release flows.

For questions, ideas, and general feedback, use
[Qortium Development Discussions](https://github.com/orgs/QortiumDev/discussions).
For suspected vulnerabilities, use the private reporting instructions in the
relevant repository's Security tab rather than a public issue.
