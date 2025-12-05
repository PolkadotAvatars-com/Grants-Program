# PolkadotAvatars

- **Team Name:** PolkadotAvatars
- **Payment Details:**
  - **DOT**: 14wKMM5PkeWpt3459yhdkcNXPbHbieGFAyz4VB4of7xUYeGq
  - **Payment**: 14wKMM5PkeWpt3459yhdkcNXPbHbieGFAyz4VB4of7xUYeGq (USDC) 
- **[Level](https://grants.web3.foundation/docs/Introduction/levels):** 3

## Project Overview :page_facing_up:

This application is not a response to an RFP and is not a follow-up to any previous W3F grant.

### Overview

**Tagline:**
A unified, chain-agnostic avatar identity system for multi-engine and multi-game ecosystems.

* [Public pitch-deck presentation](https://x.com/PolkadotAvatars/status/1995749928312901899?s=20)

**Short Description:**
Polkadot Avatars is building a cross-game, cross-engine digital identity layer that allows players to use a single customizable avatar across multiple supported games (Roblox external-ID integration, Unity, Unreal).

**Relation to Polkadot/Substrate:**

* Provides real utility for Polkadot and any supported chain communities through playable digital assets.
* Prepares a framework compatible with Polkadot’s emerging DID / Proof-of-Personhood ecosystem.
* Enables future DOT-powered operations (combine/upgrade/trade) once gameplay and user-base validation are complete.
* Acts as a Web2→Web3 bridge that respects all Roblox/Epic/Unity policies (no wallets in-game, no blockchain calls inside engines).

**Why Our Team Is Interested:**
We aim to solve the long-standing fragmentation of digital identity across games by creating a neutral, portable, Polkadot-aligned identity format with real utility across mainstream gaming engines.


### Project Details

## **Technical Components**

### **1. Companion Web-App (existing, to be polished)**

* Web3 login
* NFT indexing (chain-agnostic)
* Modular avatar customization UI interface
* JSON-based avatar config storage
* External account linking (Roblox → PA app)
* Reward/Achievement system

### **2. SDKs for Game Engines**

Already functional POC:
* Roblox SDK

SDK functions:

* Load a user’s avatar config
* Build a modular character in-engine
* Apply unified avatar movement/animation system
* Trigger achievement events → external reward assignment

### **3. Modular Avatar Architecture**

* Game-ready production pipeline for multi-platform integration
* Interchangeable modules: head, torso, left arm, right arm, legs, back accessories [Animation showreel](https://x.com/Undergraphics/status/1957036290337370304?s=20)
* Costume system replacing full body
* Millions of combinations

### **4. Reward Pipeline**

* Game → PA App → User Reward
Compliant with Roblox/UEFN rules — no wallet actions inside the engine.

## **What the Project Is NOT**

* Not launching a token
* Not implementing DOT economy in this grant cycle
* Not providing a marketplace in this grant cycle
* Not doing wallet connections in games
* Not making on-chain calls from engines


### Ecosystem Fit

## **Where It Fits in the Ecosystem**

Polkadot Avatars becomes:

* a hub layer for game developers, communities, IP holders, brands, and creators,
* a shared identity standard across engines,
* an entry point for mainstream users discovering Polkadot.

## **Target Audience**

* Game studios (Roblox, Unity, Unreal)
* Chain-agnostic NFT communities / WEB3 Players
* Mainstream WEB2 Players (Roblox, UEFN)
* Developers/Creators

## **Needs It Solves**

* Real gameplay utility for digital collectibles
* Lack of portable identity across games
* Lack of gaming presence for Polkadot in mainstream engines
* Safe, compliant Web2/Web3 integration model
* Missing cultural/visual layer in Polkadot
* Onboarding non-crypto users through games

## **Similar Projects in Polkadot**

None.
Other projects offer games or NFT utilities, but not cross-engine identity infrastructure.

## **Similar Projects Outside Polkadot**

* Ready Player Me — centralized, closed, limited game-to-game logic

Polkadot Avatars is the first **chain-agnostic, multi-engine, gameplay-driven identity layer.**

## Team :busts_in_silhouette:

### Team members

- CEO Ilya Kurkin
- CTO Oliver Duedam

### Contact

- **Contact Name:** Ilya Kurkin
- **Contact Email:** comeonmoran@gmail.com
- **Website:** PolkadotAvatars.com

### Legal Structure

- **Registered Address:** N/A
- **Registered Legal Entity:** N/A

### Team's experience

### **CEO — Ilya Kurkin**

Experience:
* 6+ years in 3D game art and production pipelines development
* Extensive production experience in Web3 gaming (Moonsama, Seedify)
* Strong technical focus
* Founder of Polkadot Avatars

### **CTO — Oliver Duedam**

Experience:
* Full-stack web3 engineer
* Creator of ZeroSum (top-10 Manta testnet dApp ~500 DAU)
* Built interactive experiences for Moonbeam & SNI
* Background in engineering consulting


### Team Code Repos

- [https://github.com/PolkadotAvatars.com](https://github.com/PolkadotAvatars-com)

Please also provide the GitHub accounts of all team members. If they contain no activity, references to projects hosted elsewhere or live are also fine.

- [https://github.com/Ilya_Kurkin](https://github.com/Under777c)
- [https://github.com/Oliver_Duedam](https://github.com/redrocket94)

### Team LinkedIn Profiles (if available)

- [https://www.linkedin.com/in/Ilya_Kurkin](https://www.linkedin.com/in/undergraphics/)


## Development Status :open_book:

### [Vision](https://x.com/PolkadotAvatars/status/1990727494408745170?s=20)

Already implemented:

* PolkadotAvatars web-site
* Web-app onboarding with Web3 wallet login | [How It Works](https://x.com/PolkadotAvatars/status/1991092644056072250?s=20)
* Real-time 3D avatar customization preview page
* Chain-agnostic NFT indexing feature
* Roblox external-ID integration
* JSON avatar config system
* Reward pipeline prototype
* Modular 3D asset production pipeline and 15 game-ready modular avatar parts (3 integrated avatars IPs) | [Quality Example](https://x.com/Undergraphics/status/1994466975846994176?s=20)
* 2 Roblox game prototypes | [WIP Example](https://x.com/Undergraphics/status/1991898508652356034?s=20)

## Development Roadmap :nut_and_bolt:

## **Overview**

* **Duration:** 6 months
* **FTE:** 2
* **Total Cost:** 75,000 USD
* **DOT %:** 50% (vested DOT)


### Milestone 1 — PA launch and main-loop Completion

- **Estimated duration:** 6 months
- **FTE:**  2
- **Costs:** operating expenses 37,500 USD (not include 50% vested DOT)

 - | **0a.** | MIT License
 - | **0b.** | Inline docs + usage guide
 - | **0c.** | Unit tests + testing guide
 - | **0d.** | Dockerfile
 - | **0e.** | Article: “Building the Polkadot Identity Layer”

1. Full UI/UX refinement
2. Stable Web3 login
3. Digital asset → avatar part mapping v1
4. Final external-ID linking flow (Roblox → PA)
5. Reward claim page
6. +25 new avatar modules (total: 40)
7. 3+ New IP integration
8. Unreal SDK prototype
9. Modular 3D parts production documentation + example scene
10. Two fully playable mini-games
11. Complete achievement → reward system
12. Analytics dashboard (registrations, DAU, retention)

...

## Future Plans

After this grant cycle:

* Develop the full platform & creator ecosystem
* Implement DOT-based item operations (combine/upgrade/trade)
* Continue onboard new IP partners
* Expand in-app content
* Expand games into a connected ecosystem
* Establish a sustainable player/creator economy
* Prepare for the next grant cycle based on validated KPIs


## Additional Information :heavy_plus_sign:

- **How we heard:** Polkadot community recommendation + W3F guidelines update.
- **Previous support:** Received two Child-Bounty payments (now discontinued).
- **Reason for new proposal:** GameBounty dissolution; continuation of the same ecosystem vision under W3F.

# **Purpose of the Grant (Final Summary)**

To complete and launch the Polkadot Avatars MVP:

* production-ready web-app,
* Unreal SDK,
* 2 mini-games,
* +25 new modular parts (5 new characters)
* 3 partner IPs integrations,
* cross-game identity loop,
* achievement system loop,
* first user metrics.

This creates the foundation for a future DOT-powered platform.
