# SEDI Implementation Guide — Part 2: KERI Infrastructure Stack

version 0.1.0  2026/12/17

This is Part 2 of the [SEDI Implementation Guide](README.md). [Part 1: SEDI Credentials and Exchange](sedi_guide.md) explains SEDI ACDC schemas, chain-of-authority, graduated disclosure, and how entitlements are issued and presented. [Part 3: Deploying the KERI Stack](deployment_guide.md) explains how to deploy the services described here.

## Introduction

This part describes the **KERI infrastructure stack** that makes SEDI flows runnable in practice: the services that receipt and serve key event logs, watch for duplicity, deliver messages when wallets are offline, and publish and serve dynamic credential status without forcing verifiers to phone home to issuers. The stack is built from open-source resources provided by the [KERI Foundation](https://github.com/keri-foundation).

Prior knowledge of KERI and ACDC is not assumed. The goal is to introduce the core concepts, name the components, and explain how they work together. Detailed CLI flags and API contracts live in each service repository's README.

The services covered here are:

| Service | Process / package | Role |
|---------|-------------------|------|
| [witness-hk](https://github.com/keri-foundation/witness-hk) | `witopnet` | Witnesses: receipt, store, and serve KELs |
| [watcher-hk](https://github.com/keri-foundation/watcher-hk) | `watopnet` | Watchers: observe KELs for duplicity |
| [kf-mailbox](https://github.com/keri-foundation/kf-mailbox) | `kf-mailbox` | Store-and-forward messaging between wallets |
| [kf-registrar](https://github.com/keri-foundation/kf-registrar) | `kf-registrar` | Accepts issuer-published credential tree (SIT) batches, serves them to observers, and answers authenticated issuee reads of bulk-anchor status |
| [kf-observer](https://github.com/keri-foundation/kf-observer) | `kf-observer` | Syncs complete published batches; verified status and SIT proofs for wallets and verifiers |
| [kf-boot](https://github.com/keri-foundation/kf-boot) | `kf-boot` | Onboarding, discovery, and allocation of hosted witnesses, watchers, and mailboxes |

All of these services sit on [keripy](https://github.com/WebOfTrust/keripy), the Python KERI reference implementation. They are separate packages, not a single monolith, and each can be deployed independently.

**Non-goals.** This part does not cover platform or orchestration choices (see [Part 3](deployment_guide.md), which stays host-agnostic). It does not replace the KERI, CESR, or ACDC specifications, and it does not document wallet product UX. Wallets, issuers, and verifiers appear here as **client roles** that consume the stack.

## Core Concepts

The terms below are enough to read the rest of this guide. For SEDI credential structure and legal and operational doctrine, see [Part 1](sedi_guide.md). For protocol detail, see the [KERI](https://trustoverip.github.io/kswg-keri-specification/), [CESR](https://trustoverip.github.io/kswg-cesr-specification/), and [ACDC](https://trustoverip.github.io/kswg-acdc-specification/) specifications.

### AID, controller, and KEL

An **AID** (autonomic identifier) is a cryptographically derived identifier. The **controller** of an AID is whoever holds the private keys that authorize its key events. Each AID has a **KEL** (Key Event Log): an append-only history of inception, rotation, interaction, and related events. The KEL, not a certificate authority or global ledger, is the root of trust for that AID. Perpetual control despite key rotation is a core KERI property and is foundational to SEDI's "my keys, my identity" model.

### Witness, receipt, and threshold

A **witness** receipts key events for controllers that designate it, stores those events, and serves them to others. Witnesses provide availability and accountability for KELs. They do **not** assert identity and are not certificate authorities. Controllers designate a set of witnesses and a receipt threshold (TOAD, the threshold of accountable duplicity). Receipts from witnesses are evidence that an event was published; they are not a grant of authority over the identifier.

### Watcher and duplicity

A **watcher** independently observes KELs across a controller's witnesses and can surface forks or conflicting evidence (**duplicity**). Watchers report; the relying party decides policy. For SEDI, watchers are part of the accountability layer around citizen and State AIDs.

### OOBI

An **OOBI** (Out-Of-Band Introduction) is how parties discover endpoints and key state for an AID without a global directory. Witnesses, watchers, observers, and mailboxes serve OOBI paths that return the material another party needs to establish a cryptographic relationship and a network location.

### ACDC, TEL, and registry

An **ACDC** (Authentic Chained Data Container) is the credential and data format used by SEDI. Issuance authenticity is anchored in the issuer's KEL. When an ACDC has **dynamic state** (for example, revocation), that state lives in a **registry**, a TEL (Transaction Event Log) controlled by the issuer. Part 1 distinguishes [static perpetual proof-of-issuance](sedi_guide.md#static-perpetual-proof-of-issuance-versus-dynamic-proof-of-state) (held in the wallet, no phone-home) from dynamic proof-of-state (needs a cached registry view).

### Bulk updates and the master registry

SEDI issuers do not anchor each registry event individually. Two clocks operate. A **bulk anchor** groups registry events and seals them in the issuer's KEL. An issuee can verify registration after that seal. A later **bulk update**, on a configurable window, collects the leaves from one or more bulk anchors (issuances, revocations, and **vacuous** placeholder events that change nothing) as the leaves of a **bulk-update tree**, a SAIDed Information Tree (SIT, a sparse Merkle tree). Each update tree is folded into a **main tree**. The root of each update is committed in an event in the issuer's **master registry**, and that master-registry event is anchored in the issuer's KEL. One KEL seal therefore covers every registry event in the update. Bulk anchors need not be synchronized to the bulk-update window.

Vacuous events and the mixing window provide herd privacy: a third party cannot tell which leaves reflect real state changes. The window length is governance configuration (for example, a legal revocation SLA), not a protocol constant. See [Part 1: SEDI Bulk Updates and Anchoring](sedi_guide.md#sedi-bulk-updates-and-anchoring-using-sit-smt-and-a-master-registry) for the tree construction and diagrams.

### Registrar versus Observer

Part 1 introduces two abstract infrastructure roles for dynamic ACDC state:

- A **Registrar** holds an issuer's registry state and publishes bulk updates.
- An **Observer** network caches published state so verifiers can check status without contacting the issuer at the point of presentation (anti-correlation and herd privacy).

In this stack those roles are concrete services:

| Concept in Part 1 | Service |
|-------------------|---------|
| Registrar | `kf-registrar` |
| Observer | `kf-observer` |

The issuer wallet builds each bulk-update SIT with keripy `Registrar`, anchors the seal in its own KEL, and finalizes the batch. A registrar has an **admin side**, where the wallet pushes the finished `PublishedBatch`, a **private side**, where the issuer and the issuee of a registry read that registry's status, and a **public side**, which serves only batches the registrar has accepted. Events that are anchored but not yet included in a bulk update stay off the public plane and off observers. An observer syncs those published batches, verifies them against the issuer KEL, derives and stores `sitProofs`, and answers queries.

Presentation wallets and verifiers talk to **observers** for credential status. After bulk issuance, the issuee wallet polls the registrar **private** API until the bulk anchor for that registry is visible, then sends IPEX admit. Only issuer tooling uses the admin plane. The public bulk-update feed is available to any observer; privacy comes from publishing only mixed, published state, not from restricting who may read it.

### Mailbox

A **mailbox** is store-and-forward delivery for CESR messages (including IPEX exchanges) when peers are offline. In this stack the mailbox is a standalone service (`kf-mailbox`), not a side effect of witnessing. Boot allocates mailbox registrations; the mailbox process delivers messages.

### Boot, admin, private, and public planes

Most services expose boot and public surfaces. The registrar also has admin and private surfaces:

| Plane | Who uses it | Purpose |
|-------|-------------|---------|
| **Boot / admin** | Operators, `kf-boot`, and (for the registrar) issuer tooling | Provision and manage hosted identities, registrations, and bulk-batch publication |
| **Private** | Registrar: the issuer and the issuee of a registry | Authenticated registry-status reads, including bulk-anchor state before the next bulk update |
| **Public** | Wallets, verifiers, observers, peers | Event processing, OOBIs, queries, message deposit and poll, published state |

Boot URLs must be reachable from whatever drives them (`kf-boot` for witnesses, watchers, and mailboxes; issuer tooling for the registrar). The registrar private API must be reachable by issuee wallets and authenticated by AID. Public URLs, advertised as `curls` in KERI configuration and returned in allocation payloads, must be reachable from clients. Keeping boot and admin surfaces off the public path is a security invariant. The private registrar path is access-controlled by AID and registry, not by treating issuee wallets as operators.

### CESR, signed queries, and KRAM

**CESR** is the wire encoding for KERI messages. Business routes between clients and services are CESR streams, not ad hoc JSON sessions. **KRAM** (KERI Request Authentication Mechanism) provides timeliness-based authentication for non-event messages such as signed exchanges and queries. Witness receipting in `witopnet` uses TOTP-based authentication instead; see that README for the controller registration flow.

### keripy

[keripy](https://github.com/WebOfTrust/keripy) is the shared Python runtime: habitats (Hab and Habery), CESR codecs, KEL and TEL processing, SIT and master-registry support (`Registrar.stageBulk` / `finalizeBulk` / `privateHead`, `Regery.ingestSitBatch`, IPEX `sitProofs`, durable SIT storage via `StructSuber`), KRAM, and HTTP servers. Registrar data structures and the bulk-update API are keripy concerns; `kf-registrar` and `kf-observer` wrap them over HTTP.

## Client Roles

The stack serves three client roles. One wallet product can play all three; what differs is scale and which features are used.

| Role | What it does | Stack services it uses |
|------|--------------|------------------------|
| **Holder** (citizen wallet) | Holds keys and AIDs, receives ACDCs, presents them to verifiers. After bulk issuance, as issuee, polls the registrar private API until the bulk anchor is visible, then admits | `kf-boot` for onboarding; allocated witnesses, watchers, and mailbox; registrar **private** API for bulk-issuance admit; **observer** for presentation status |
| **Issuer** (State, Organizational Unit, Issuing Agent) | Issues ACDCs; creates registry events; bulk-anchors grouped events in its KEL; builds bulk-update SITs; anchors the update seal; pushes the finished batch | Its own witnesses; the **registrar** admin, private, and public planes; mailbox for IPEX delivery |
| **Verifier** | Receives presentations, verifies issuance and current state, including bulk-update proofs | **Observer** for status and SIT proofs; witnesses and watchers for key state; mailbox for IPEX delivery |

Every useful wallet must be able to verify issuances, present, and verify presentations, because any peer-to-peer interaction makes the receiving party a verifier. Bulk issuance and bulk updates are enterprise-issuer functions; most holders never need them, but almost everyone must be able to verify a credential whose registry is maintained by bulk updates.

The registrar and observer are back-end services, not wallet components. The issuer wallet holds the issuer Hab, bulk-anchors grouped registry events, builds bulk-update SITs (`stageBulk`), anchors the update seal, finalizes the batch (`finalizeBulk`), and pushes the published batch to the registrar. The registrar holds no issuer keys. It verifies each pushed batch and serves accepted batches to observers. Citizen presentation wallets do not run the bulk path. An issuee wallet finishing bulk issuance polls the registrar private API until the bulk anchor is visible.

[Locksmith](https://github.com/keri-foundation/locksmith) is the KERI Foundation reference wallet and can fill all three roles. As an issuer it embeds keripy's `Registrar` and pushes finished batches to `kf-registrar`.

## Stack Map

![KERI_Infrastructure](assets/KERI_Infrastructure.png)

![ACDC_Infrastructure](assets/ACDC_Infrastructure.png)

| Layer | Role | Services |
|-------|------|----------|
| **Client** | Key custody, AIDs, ACDCs, IPEX, presentations | Holder, issuer, and verifier wallets |
| **Account / onboarding** | Discover options, authenticate, allocate infrastructure | `kf-boot` |
| **KERI infrastructure** | Persist and serve KELs; observe for duplicity | `witopnet`, `watopnet` |
| **Messaging** | Store-and-forward between wallets | `kf-mailbox` |
| **Credential status** | Publish bulk updates; serve verified status | `kf-registrar`, `kf-observer` |

```mermaid
flowchart TB
  subgraph clients [Clients]
    Holder[Holder_wallet]
    Issuer[Issuer]
    Verifier[Verifier]
  end
  subgraph account [Account_plane]
    Boot[kf-boot]
  end
  subgraph keri [KERI_infra]
    Wit[witness-hk]
    Wat[watcher-hk]
  end
  subgraph msg [Messaging]
    Mbx[kf-mailbox]
  end
  subgraph tel [Credential_status]
    Reg[kf-registrar]
    Obs[kf-observer]
  end
  Holder --> Boot
  Boot --> Wit
  Boot --> Wat
  Boot --> Mbx
  Holder --> Wit
  Holder --> Mbx
  Holder -->|"private: poll bulk-anchor status"| Reg
  Issuer --> Wit
  Issuer -->|"KEL anchor of bulk-update seal"| Wit
  Issuer -->|"admin: push PublishedBatch"| Reg
  Verifier --> Wat
  Verifier --> Mbx
  Verifier --> Obs
  Obs -->|"public: published batches and member TEL"| Reg
  Obs --> Wit
```

### Who talks to whom

| Source | Target | Purpose |
|--------|--------|---------|
| Wallet | `kf-boot` | Bootstrap discovery; authenticated onboarding and account management |
| `kf-boot` | Witness, watcher, mailbox **boot** APIs | Allocate hosted witnesses, watchers, and mailbox registrations |
| Wallet | Witness **public** | Register, receipt KEL events, resolve OOBIs |
| Wallet | Watcher **public** | Introduce observed AIDs; query observed key state |
| Wallet | Mailbox **public** | Deposit and poll store-and-forward CESR (for example IPEX) |
| Issuer wallet / tooling | Witness **public** | Anchor the bulk-anchor and bulk-update seals in the issuer KEL |
| Issuer wallet / tooling | `kf-registrar` **admin** | Push a finished `PublishedBatch` and read accepted batches |
| Issuee wallet | `kf-registrar` **private** | Poll bulk-anchor status for a registry issued to that issuee |
| `kf-observer` | `kf-registrar` **public** | Sync published batches and member TEL events |
| `kf-observer` | Witness **public** | Fetch issuer KELs to verify master-registry anchors |
| Verifier | `kf-observer` | Credential status, registry events, and SIT inclusion proofs |

Two planes stay intentionally separate:

1. **Account plane.** `kf-boot` allocates witnesses, watchers, and mailboxes. It does **not** configure or allocate the registrar or observer.
2. **Credential-status plane.** The issuer wallet bulk-anchors grouped registry events, then builds, anchors, and finalizes each bulk-update batch and pushes it to the registrar admin plane. Observers sync published batches. Issuee wallets poll the registrar private API until a bulk issuance is anchored. Verifiers query observers.

## Services

Sections below follow dependency order: foundational KEL services first, then messaging, then credential status, then the onboarding control plane that allocates the first group. Typical counts are practical defaults, not protocol minimums; [Part 3](deployment_guide.md#topology-and-sizing) discusses sizing.

### witness-hk (`witopnet`)

| | |
|---|---|
| **Repo** | [keri-foundation/witness-hk](https://github.com/keri-foundation/witness-hk) |
| **Process** | `witopnet` |
| **What it is** | KERI witness service |
| **SEDI purpose** | Availability and accountability for citizen, State, and agent KELs. Controllers designate witnesses so key events remain durable and independently fetchable |
| **Typical count** | Four, each in its own failure domain, to support a 3-of-4 witness threshold |

**Owns:** authenticated event receipting, KEL storage and serving, OOBI resolution for witnessed AIDs, boot-time provisioning of witness identities.

**Does not own:** identity assertion, CA-like trust decisions, credential status, or wallet key custody.

**Run shape:** Two HTTP surfaces: a **boot** management API (provision and delete witnesses) and a **public** witness server (CESR events, receipts, OOBIs). One `witopnet` process hosts many witness identities. Configuration advertises public endpoints via `curls`. The CLI entry is `witopnet marshal start`.

**Auth note:** Controllers register and then authenticate receipting with **TOTP**-based two-factor auth (see the README HTTP API).

**Depends on:** Nothing upstream in this stack. Witnesses are foundational.

**Details:** [witness-hk README](https://github.com/keri-foundation/witness-hk/blob/main/README.md)

### watcher-hk (`watopnet`)

| | |
|---|---|
| **Repo** | [keri-foundation/watcher-hk](https://github.com/keri-foundation/watcher-hk) |
| **Process** | `watopnet` |
| **What it is** | KERI watcher service |
| **SEDI purpose** | Independent observation of AID key state across witnesses so relying parties can detect forks or conflicting evidence |
| **Typical count** | At least one for allocation; co-locating one with each witness is common |

**Owns:** watcher identity provisioning (boot API), polling witnesses for observed AIDs, answering authorized key-state queries, OOBI resolution for the watcher.

**Does not own:** policy enforcement (the relying party decides), witness receipting, or credential status.

**Run shape:** Two HTTP surfaces: **boot** (provision, delete, status) and **public** (CESR intake with destination routing, OOBIs). The CLI entry is `watopnet start`. Public `curls` must match what clients and allocators advertise.

**Protocol note:** Public POST and PUT require the watcher destination header described in the README; the watcher public contract is distinct from the witness public contract.

**Depends on:** Witnesses. An AID should be incepted with witnesses and have its KEL receipted before a watcher can usefully monitor it.

**Details:** [watcher-hk README](https://github.com/keri-foundation/watcher-hk/blob/main/README.md)

### kf-mailbox

| | |
|---|---|
| **Repo** | [keri-foundation/kf-mailbox](https://github.com/keri-foundation/kf-mailbox) |
| **Process** | `kf-mailbox` |
| **What it is** | Store-and-forward CESR delivery service |
| **SEDI purpose** | Asynchronous wallet-to-wallet messaging (including IPEX) when peers are offline, without folding delivery into the witness |
| **Typical count** | One; scale out if store-and-forward volume demands it |

**Owns:** registration of controller AIDs for mailbox use, deposit and poll of messages keyed by recipient AID and topic, the operator OOBI, and shareable recipient mailbox OOBIs.

**Does not own:** KEL receipting, witnessing, onboarding UX, or message payload semantics (IPEX remains a wallet concern).

**Run shape:** Two HTTP surfaces: **boot** (register and delete mailboxes, health) and **public** (CESR deposit, query and poll, OOBIs). The CLI entry is `kf-mailbox serve`. One non-transferable **operator AID** serves all accounts on the process. `kf-boot` calls the boot API to register controllers and returns the public URL to wallets.

**Lifecycle note:** After allocation, the wallet resolves the operator OOBI and publishes recipient key history plus a recipient-signed mailbox role before peers can discover the delivery route via `/oobi/{recipient}/mailbox/{operator}`.

**Depends on:** Typically allocated through `kf-boot`. The mailbox process does not require witnesses itself, but wallets that use it already rely on the wider stack.

**Details:** [kf-mailbox README](https://github.com/keri-foundation/kf-mailbox/blob/main/README.md)

### kf-registrar

| | |
|---|---|
| **Repo** | [keri-foundation/kf-registrar](https://github.com/keri-foundation/kf-registrar) |
| **Process** | `kf-registrar` |
| **What it is** | ACDC registry registrar for an issuer |
| **SEDI purpose** | Host issuer-published bulk-update batches, serve them to observers, and answer authenticated issuee reads of bulk-anchor status before the next update |
| **Typical count** | One per issuer deployment; one registrar serves both bulk-updated and ordinary registries |

**Owns:**

- **Admin side:** accept a finished `PublishedBatch` pushed by the issuer wallet, load the issuer KEL, verify the batch with `Regery.ingestSitBatch`, and record it in a durable batch log. Admin reads return accepted batches and master heads.
- **Private side:** authenticated registry-status reads for the issuer and the issuee of that registry. After a bulk anchor, and before the next bulk update, the issuee wallet uses this path to confirm that the issued credential has been registered.
- **Verification:** the pushed reply is issuer-signed on `/acdc/bulk/create`, the master seal is in the issuer KEL, and the SIT roots bind the child events. A batch whose anchor is not yet visible is rejected so the wallet can retry.
- **Public side:** accepted batches after a master sequence cursor, one batch by update SAID, and member TEL events. Observers see published bulk-update state. Anchored-but-not-yet-updated registry state stays on the private side.
- **Restart:** on startup the registrar re-verifies the batch log in master TEL order and rebuilds in-memory SIT state.

**Does not own:** issuer keys, registry creation, SIT construction, KEL anchoring, publication-reply signing, or presentation-time status queries. There is no registrar pool analogous to a witness pool.

**Admin API (issuer wallet and tooling):**

| Capability | Role |
|------------|------|
| Push batch | `POST /batches` with optional issuer KEL and the `PublishedBatch` wire object |
| Read accepted batches | List masters and batches the public side will serve |

**Private API (issuer and issuee):** signed reads of registry status for a registry the caller controls as issuer or received as issuee. The caller signs with an AID. Authorization is AID plus registry. Verifiers and other third parties are refused. MVP issuee wallets poll this API, about once a minute, until the bulk anchor is visible.

**Public API (observers):** batches after a master cursor, one batch by update SAID, and member registry TEL. Inclusion proofs are not a registrar resource: observers derive them when they ingest a batch.

**Run shape:** HTTP surfaces: **admin** (`--boothost` / `--bootport`), **private** (authenticated issuee and issuer reads), and **public** (`--host` / `--http`). The CLI entry is `kf-registrar start`. The public surface is not a wallet status API. The private surface is the bulk-issuance admit check, not a presentation query. Ordinary non-bulk ingest remains available for presentation registries.

**Depends on:** The issuer's KEL, supplied with the push, already stored, or fetched from witnesses, so the registrar and observers can verify anchors. Observers need only the registrar's public URL.

**Details:** [kf-registrar README](https://github.com/keri-foundation/kf-registrar/blob/main/README.md)

### kf-observer

| | |
|---|---|
| **Repo** | [keri-foundation/kf-observer](https://github.com/keri-foundation/kf-observer) |
| **Process** | `kf-observer` |
| **What it is** | Verified credential-status service for wallets and verifiers |
| **SEDI purpose** | Point-of-validation credential status without contacting the issuer. For SEDI dynamic entitlements, observers are not optional |
| **Typical count** | One to start; add more for capacity or geographic proximity. Each syncs independently from the registrars it is configured for |

**Owns:** background sync of published batches from configured registrars with a per-master cursor; ingest of each **complete** batch, in master TEL order, via `Regery.ingestSitBatch` (the issuer KEL is fetched from witnesses and present locally first); verification of each update against the master-registry event and its seal in the issuer's KEL; eager retrieval of all member registries in the batch; member TEL and `sitProofs` storage; a local verified cache; and answering verifier queries with registry events, SIT inclusion proofs, and the master-registry event and anchor needed to check them.

**Does not own:** the authoritative write path (that is the issuer wallet), registrar admin pushes, blinded-attribute disclosure, or business logic about whether an ACDC satisfies a use case (verifiers still vet presentations).

**Run shape:** Client-facing HTTP for signed V2 `qry` CESR (routes such as `tels` and `tels/head`, plus proof material for bulk grants). The CLI entry is `kf-observer start`, configured with one or more registrar public URLs and witness URLs for issuer KELs.

**Trust boundary:**

```text
verifier  -->  kf-observer  -->  kf-registrar (public: published batches and member TEL only)
                   |
                   +--> witness (issuer KEL, to verify master-registry anchors)
```

A verifier query reads the local verified cache only; it never triggers a registrar round trip. Because every observer that tracks the same master registry converges on the same main-tree root, a verifier can check any observer's answer against the issuer's master-registry state. A dishonest observer cannot forge an inclusion proof for a given root.

**Depends on:** At least one `kf-registrar` public URL, and reachable witnesses for the issuers whose registries it tracks.

**Details:** [kf-observer README](https://github.com/keri-foundation/kf-observer/blob/main/README.md)

### kf-boot

| | |
|---|---|
| **Repo** | [keri-foundation/kf-boot](https://github.com/keri-foundation/kf-boot) |
| **Process** | `kf-boot` |
| **What it is** | Boot, onboarding, and account allocation service |
| **SEDI purpose** | Single discovery and allocation entry point so wallets can obtain hosted witnesses, watchers, and mailbox registrations without manually wiring every endpoint |
| **Typical count** | One per pool, behind TLS |

**Owns:** public bootstrap discovery (`GET /health`, `GET /bootstrap/config`), authenticated onboarding and approved-account surfaces, session and account metadata, signed boot-server replies, and calls to witness, watcher, and mailbox **boot** APIs.

**Does not own:** local AID creation or key custody, signing for users, witness TOTP UX, watcher protocol flows, mailbox message payloads, or **any** registrar or observer wiring.

**Run shape:** HTTP service (`kf-boot`) configured with witness backend boot and public URL pairs, a watcher boot and public URL, and an optional mailbox boot URL. Discovery is plain JSON; business routes are CESR with **KRAM** over onboarding (ephemeral AID) and account (permanent AID) trust domains. Allocation is asynchronous: clients receive an operation id and poll until success or failure.

**Product note:** Witness profile options such as `1-of-1` and `3-of-4` depend on how many witness backends Boot can allocate; `3-of-4` requires at least four. Boot allocates watchers against a single configured watcher backend. See the README "Product Rules" and "State And Retry Rules" for idempotency and retry semantics.

**Depends on:** Reachable witness boot backends (enough for the offered profiles), a watcher boot backend, and, if mailbox is enabled, a mailbox boot backend.

**Details:** [kf-boot README](https://github.com/keri-foundation/kf-boot/blob/main/README.md)

## How the Services Work Together

### Onboarding and account allocation

1. The wallet loads bootstrap configuration from `kf-boot` (account options such as `1-of-1` or `3-of-4`, and whether mailbox is enabled).
2. The user completes onboarding; `kf-boot` authenticates the wallet's AID and creates account metadata.
3. `kf-boot` calls witness, watcher, and mailbox **boot** APIs to allocate hosted endpoints.
4. The wallet receives **public** witness, watcher, and mailbox URLs and uses them for ongoing KERI and messaging traffic.

```mermaid
flowchart LR
  W[Wallet]
  BOOT[kf-boot]
  WIT[witopnet pool]
  WAT[watopnet]
  MBX[kf-mailbox]

  W -->|"onboarding / account"| BOOT
  BOOT -->|"boot API allocate"| WIT
  BOOT -->|"boot API allocate"| WAT
  BOOT -->|"boot API allocate"| MBX
  W -->|"KEL events / OOBIs"| WIT
  W -->|"observe"| WAT
  W -->|"store-and-forward"| MBX
```

### Publishing credential status through bulk updates

The issuer wallet holds the issuer Hab, unpublished TEL state, and the SITs. A bulk anchor seals grouped registry events in the issuer KEL so issuees can verify registration. The later bulk update publishes that state to observers. Citizen presentation wallets do not run this path.

1. **Create and bulk-anchor.** The issuer wallet creates child TEL events and, on the bulk-anchor period, groups them and seals them in the issuer KEL. After that seal, the anchored registry state is readable on the registrar private API so the issuee can verify registration.
2. **Stage the update.** When the bulk-update window closes, the wallet calls `stageBulk` over the registry events since the last update, including those already covered by bulk anchors.
3. **Anchor and finalize.** The issuer Hab anchors the returned update seal in its KEL. After receipts, the wallet calls `finalizeBulk`, which signs the publication reply.
4. **Push.** The wallet posts the finished `PublishedBatch` to the registrar admin plane. The registrar verifies it and records it.
5. **Sync and verify.** Each observer polls published batches with a per-master cursor, ingests each complete batch in master TEL order with `ingestSitBatch` against the issuer KEL, stores member TELs and `sitProofs`, and serves verifiers from the local cache.

```mermaid
sequenceDiagram
  participant W as Issuer wallet
  participant Wt as Issuer witnesses
  participant R as kf-registrar
  participant O as kf-observer
  W->>Wt: Bulk-anchor grouped registry events
  W->>W: stageBulk, finalizeBulk
  W->>Wt: Anchor update seal in issuer KEL
  W->>R: Push PublishedBatch (admin)
  R->>R: Verify and log batch
  O->>R: Published batches (public)
  O->>Wt: Fetch issuer KEL
  O->>O: ingestSitBatch and store sitProofs
```

### Issuee verification of a bulk issuance

After a bulk-issuance grant, the issuee wallet keeps the IPEX transaction pending and polls the registrar private API until the bulk anchor for that registry is visible. The wallet signs the read with the Citizen AID. Only the issuer and the issuee of that registry may read the private status. After verification, the wallet sends admit. Presentation status still goes to an observer.

### Verifying a presentation

When a verifier receives an IPEX grant for an ACDC with a registry maintained by bulk updates:

1. The verifier runs the IPEX auxiliary exchange to unblind the registry state disclosed to it.
2. The verifier asks an observer for the latest events of that ACDC's registry, plus SIT inclusion proofs (`sitProofs`) and the master-registry event with its KEL anchor.
3. The verifier vets with those proofs against the main-tree root, checks the master-registry event, and checks its anchor in the issuer's KEL. Stale grants that predate a later published update fail.

Static proof of issuance (the issuer KEL slice and anchors carried in the holder's wallet) is verified as usual and does not depend on the observer. See [Part 1](sedi_guide.md#static-perpetual-proof-of-issuance-versus-dynamic-proof-of-state).

## Mapping to SEDI Workflows

| SEDI concern (see Part 1) | Stack role |
|---------------------------|------------|
| Citizen, State, or agent AID inception and ongoing key management | Controller wallet plus designated **witnesses**; **watcher** observation |
| Root-of-trust and chain-of-authority delegations | Issuer AIDs with their own witnesses; ACDCs delivered over IPEX via **mailbox** |
| Static perpetual proof-of-issuance at presentation | Wallet carries issuer KEL slices and anchors; percolated discovery with no registrar phone-home |
| Dynamic status (revocation, registry state) | Issuer wallet creates events, bulk-anchors them, and later stages / anchors / finalizes the bulk update; verifiers query **observer** caches per governance refresh policy |
| Bulk anchoring of many registry events | Issuing agent groups registry events and seals them in its KEL. The issuee verifies that seal through the registrar **private** API before admit |
| Bulk updates of many registry events | Issuer wallet `stageBulk` SIT over the leaves from those anchors; the issuer Hab anchors the update seal; `finalizeBulk` publishes; the wallet pushes the batch; observers sync published batches |
| Bulk issuance of many credentials to many AIDs | The Citizen's primary AID issues a Bulk Issuance Authorization ACDC to the State over IPEX `/bulk` routes, listing the bulk-issued AIDs; the State then runs `/ipex/offer/bulk` to each AID and each `/ipex/agree/bulk` is signed by that AID (see [Part 1: SEDI Bulk Issuance](sedi_guide.md#sedi-bulk-issuance)). Each bulk-issued credential's registry is a child registry committed by a bulk batch. The issuee withholds admit until the bulk anchor is visible on the registrar private API |
| Anti-correlation at point of validation | Verifier to **observer** only; published-only state mixed by the bulk-update window and vacuous events |
| Asynchronous IPEX issuance and presentation when peers are offline | **Mailbox** store-and-forward after Boot allocation |
| First-time infrastructure discovery for a new wallet | **kf-boot** bootstrap configuration plus onboarding and account allocation |

In short, Part 1 defines *what* SEDI entitlements are and how they chain; this part defines *where* key history, messages, and dynamic status live so those entitlements remain usable and privacy-preserving in a live network. Part 3 explains how to deploy it.

## Where to Go Next

| Need | Document |
|------|----------|
| SEDI schemas, chain-of-authority, graduated disclosure, IPEX examples | [Part 1: SEDI Credentials and Exchange](sedi_guide.md) |
| Topology, configuration, exposure rules, bring-up, and operations | [Part 3: Deploying the KERI Stack](deployment_guide.md) |
| Trying the stack locally (development only) | [Supplement A: Local Docker Development Stack](supplemental/docker_development.md) |
| Witness install, config, HTTP API, TOTP receipting | [witness-hk README](https://github.com/keri-foundation/witness-hk/blob/main/README.md) |
| Watcher install, config, relationship to witnesses | [watcher-hk README](https://github.com/keri-foundation/watcher-hk/blob/main/README.md) |
| Mailbox boot and public API, wallet introduction path | [kf-mailbox README](https://github.com/keri-foundation/kf-mailbox/blob/main/README.md) |
| Registrar admin batch push, private issuee reads, and public batch surfaces | [kf-registrar README](https://github.com/keri-foundation/kf-registrar/blob/main/README.md) |
| Observer sync, `sitProofs`, and query contract | [kf-observer README](https://github.com/keri-foundation/kf-observer/blob/main/README.md) |
| Boot discovery, onboarding contract, allocation lifecycle | [kf-boot README](https://github.com/keri-foundation/kf-boot/blob/main/README.md) |
| Python KERI reference implementation | [keripy](https://github.com/WebOfTrust/keripy) |
| Protocol specifications | [KERI](https://trustoverip.github.io/kswg-keri-specification/), [CESR](https://trustoverip.github.io/kswg-cesr-specification/), [ACDC](https://trustoverip.github.io/kswg-acdc-specification/) |
