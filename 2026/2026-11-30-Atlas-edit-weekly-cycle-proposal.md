---
title: Atlas Edit Weekly Cycle Proposal - November 30, 2026
summary: This Atlas edit proposal 1) raises the Galaxy Warehouse maximum exposure to 1,000,000,000 USD, 2) corrects the Kicker Module transfer condition, 3) updates the Diamond PAU Factory and Swap Asset Facet addresses to their latest deployments, 4) records the Controller pairing of the PAS Operators and the Spark Diamond PAU Configurator setup, 5) sets the cBEAM rate limit bounds for the Spark Diamond PAU on Ethereum Mainnet, 6) records the Test NFAT Facility Freezer Multisig as the freezer on the Test NFAT Facility Contract, 7) records the Allocators of the X Layer Spark-curated Morpho USDC Vault, 8) applies the Diamond PAU documents to all Agents, 9) reserves Reward Code ranges for Pattern, Obex and Launch Agent 7, 10) records the November 2026 Skybase Foundation grant transfer, 11) makes housekeeping updates.
discussion_link: https://forum.skyeco.com/t/atlas-edit-weekly-cycle-proposal-week-of-2026-11-30/28530
parameters:
    input_format:
        type: single-choice
        abstain: [0]
    victory_conditions:
        - {
            type: 'and',
            conditions: [
                { type : plurality },
                { type : comparison, comparator : '>=', value: 480000000 }
            ]
        }
        - {type : default, value : 2 }
    result_display: single-vote-breakdown
version: v2.0.0
options:
   0: Abstain
   1: Yes
   2: No
start_date: 2026-11-30T16:00:00
end_date: 2026-12-03T16:00:00
---

# Atlas Edit Weekly Cycle Proposal - November 30, 2026

The Core Facilitators have placed an [Atlas Edit Weekly Cycle Proposal](https://sky-atlas.io/#14e99d92-71fc-44d9-9dbf-933bce2e1b32) into the [voting system](https://vote.sky.money/polling) [on behalf of Ranked Delegate Bonapublica](https://forum.skyeco.com/t/atlas-edit-weekly-cycle-proposal-week-of-2026-11-30/28530/2). This Governance Poll will be active for three days beginning on Monday, November 30 at 16:00 UTC.

**This is a binary vote.**

- **You may vote for a single option.**
- **You should vote for the option which you prefer.**
- **If you would accept either option, you should vote 'Abstain'.**

## Review

The community may vote in this poll to express support or opposition to the following Atlas Edit Weekly Cycle Proposal:

- [Atlas Edit Pull Request](https://github.com/sky-ecosystem/next-gen-atlas/pull/394)
- [Proposal Discussion Thread](https://forum.skyeco.com/t/atlas-edit-weekly-cycle-proposal-week-of-2026-11-30/28530)

A brief summary of this Atlas Edit has been provided by the Author and is shown below:

_This proposal includes the following edits:_

- _**Raise The Galaxy Warehouse Maximum Exposure To 1,000,000,000 USD** - Raises the Galaxy Warehouse maximum exposure from 500,000,000 USD to 1,000,000,000 USD, now that its facility with Galaxy allows up to 1,000,000,000 USD in total loans._
- _**Correct The Kicker Module Transfer Condition** - Corrects the Kicker Module documents to match the deployed contract, which transfers funds from the Surplus Buffer to the Splitter when the Surplus Buffer is at or above the sum of `khump` and `kbump`; no parameter values change._
- _**Update The Diamond PAU Factory And Swap Asset Facet Addresses To Their Latest Deployments** - Updates the PAU Factory and Administered Agent Factory addresses on Ethereum Mainnet, Arbitrum and Base, and the Swap Asset Facet address on Ethereum Mainnet, ahead of the Swap Asset Facet's approval on the Beacon in the December 3, 2026 Executive Vote. It also lists the earlier factory deployments._
- _**Record The Controller Pairing Of The PAS Operators And The Spark Diamond PAU Configurator Setup** - Records that the Diamond PAU Operators are paired to their Controllers as well as their `RateLimits` contracts, and that the Spark Diamond PAU on Ethereum Mainnet and the Test NFAT Facility Diamond PAU will be set up on the Configurator in the December 3, 2026 Executive Vote._
- _**Set The cBEAM Rate Limit Bounds For The Spark Diamond PAU On Ethereum Mainnet** - Sets the `hop` and `maxChange` bounds for the Spark Diamond PAU on Ethereum Mainnet to the Ethereum Mainnet default values, as for the other Diamond PAUs._
- _**Record The Test NFAT Facility Freezer Multisig As The Freezer On The Test NFAT Facility Contract** - Records that the Test NFAT Facility Freezer Multisig will be able to halt the Test NFAT Facility Contract from the December 3, 2026 Executive Vote, and adds that duty to its Usage Standards._
- _**Record The Allocators Of The X Layer Spark-curated Morpho USDC Vault** - Records the Allocator role holder for Spark's X Layer Morpho USDC vault, and a second address that will hold the role once Spark Governance approves it and the Curator executes the change._
- _**Apply The Diamond PAU Documents To All Agents** - Applies the Diamond PAU role, parameter, shared contract and operational documents to all Agents rather than only Prime Agents, so that they also cover Test Halo, a Halo Agent._
- _**Reserve Reward Code Ranges For Pattern, Obex And Launch Agent 7** - Reserves a Reward Code range for each of Pattern, Obex and Launch Agent 7, the Prime Agents that did not yet have one._
- _**Record The November 2026 Skybase Foundation Grant Transfer** - Records the payment of the 900,000 USDS November 2026 grant to the Skybase Foundation, made in the Sky Core Spell of the November 5, 2026 Executive Vote._
- _**Housekeeping Updates** - Corrects the Type Categories listed in the Type Specification Type and fixes wording errors in A.1 and the Resilience Fund templates._

## Outcomes

This poll implements a **Minimum Positive Participation** value. The Minimum Positive Participation for Atlas Edit Weekly Cycle Proposals is currently set to **480,000,000 SKY**.

**If the votes for the 'Yes' option exceed the votes for the 'No' option AND the votes for the 'Yes' option equal or exceed 480,000,000 SKY, then the following actions will be taken:**

- The associated Pull Request will be merged into The Atlas.

---

## Resources

If you are new to voting in the Sky Protocol, please see the [voting guide](https://manual.makerdao.com/governance/voting-in-makerdao/on-chain-governance) to learn how voting works.

Additional information about the Governance process can be found in the [Operational Manual](https://manual.makerdao.com).

To add current and upcoming votes to your calendar, please see the [Sky Governance Calendar](https://manual.makerdao.com/makerdao/calendars/governance-calendar).
