---
title: "Atlas Edit Weekly Cycle Proposal - December 21, 2026 (3 of 3) - General Edits"
summary: This Atlas edit proposal 1) revises the SubProxyMethods governance process, 2) removes Synome Documents and the Delegated Authority Update Process, 3) extends the audit-standards deadline for existing contracts to March 1, 2027, 4) adds three recognized audit firms, and 5) records and corrects operational parameters, grants, deployed contracts, roles, and governance documentation.
discussion_link: https://forum.skyeco.com/t/atlas-edit-weekly-cycle-proposal-week-of-2026-12-21/28622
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
start_date: 2026-12-21T16:00:00
end_date: 2026-12-24T16:00:00
---

# Atlas Edit Weekly Cycle Proposal - December 21, 2026 (3 of 3): General Edits

The Core Facilitators have placed an [Atlas Edit Weekly Cycle Proposal](https://sky-atlas.io/#14e99d92-71fc-44d9-9dbf-933bce2e1b32) into the [voting system](https://vote.sky.money/polling) on behalf of Ranked Delegate [on behalf of Ranked Delegate cloaky](https://forum.skyeco.com/t/atlas-edit-weekly-cycle-proposal-week-of-2026-12-21/28622/3). This Governance Poll will be active for three days beginning on Monday, December 21 at 16:00 UTC.

This week's Atlas edit has been divided into three separate proposals to allow each to be voted on independently. This is **proposal 3 of 3: General Edits**.

**This is a binary vote.**

- **You may vote for a single option.**
- **You should vote for the option which you prefer.**
- **If you would accept either option, you should vote 'Abstain'.**

## Review

The community may vote in this poll to express support or opposition to the following Atlas Edit Weekly Cycle Proposal:

- [Atlas Edit Pull Request](https://github.com/sky-ecosystem/next-gen-atlas/pull/419)
- [Proposal Discussion Thread](https://forum.skyeco.com/t/atlas-edit-weekly-cycle-proposal-week-of-2026-12-21/28622)

A brief summary of this Atlas Edit has been provided by the Author and is shown below:

This proposal includes the following edits:

- **Remove The Agent Forum Request From The SubProxyMethods Governance Process** - Removes the requirement for an Agent to request a SubProxyMethods action through the Sky Forum. The authorizing Sky Core Atlas document must instead identify the Executive Vote containing the action and its destination address.
- **Remove Synome Documents And The Delegated Authority Update Process** - Removes the Synome Documents Article and renumbers subsequent Articles.
- **Move The Deadline For Existing Contracts To Meet The Standards For Audits Not Commissioned By Sky To March 1, 2027** - Extends the existing-contract compliance deadline from January 1, 2027 to March 1, 2027.
- **Add Nethermind Security, Unvariant And Three Sigma To The Recognized Audit Firms** - Adds these three firms to the Recognized Audit Firms.
- **Housekeeping Edits** - Makes the following recordkeeping and documentation updates:
    - Records grant transfers performed through the October 22, 2026 Executive Vote and the 0.5% Distribution Reward rate that applied from January 1 through July 8, 2026.
    - Records Skybase Reward Codes 1997–1999 as Active Instances, production rate limits for six Diamond PAU Facets, and the three Halo Rate Limit IDs for the Test NFAT Facility.
    - Records the owner, curator and sentinels of Grove's Robinhood Chain USDG Morpho vault; Spark's deployed ALM contracts and L2 PSM rate limits; and the Spark Assets Foundation's grant recipient multisig.
    - Updates Diamond PAU documentation to reflect the December 3, 2026 Executive Vote and corrects spell command names and links, five Spark ALM relayer multisig address descriptions, and the SOFR floor in Spark's offchain collateralized lending borrow rate.

## Outcomes

This poll implements a **Minimum Positive Participation** value. The Minimum Positive Participation for Atlas Edit Weekly Cycle Proposals is currently set to **480,000,000 SKY**.

**If the votes for the 'Yes' option exceed the votes for the 'No' option AND the votes for the 'Yes' option equal or exceed 480,000,000 SKY, then the following actions will be taken:**

- The associated Pull Request will be merged into The Atlas.

This proposal is voted on independently of the other two Atlas Edit Weekly Cycle Proposals submitted this week. Approval of this proposal does not require approval of either of the other proposals.

---

## Resources

If you are new to voting in the Sky Protocol, please see the [voting guide](https://manual.makerdao.com/governance/voting-in-makerdao/on-chain-governance) to learn how voting works.

Additional information about the Governance process can be found in the [Operational Manual](https://manual.makerdao.com).

To add current and upcoming votes to your calendar, please see the [Sky Governance Calendar](https://manual.makerdao.com/makerdao/calendars/governance-calendar).
