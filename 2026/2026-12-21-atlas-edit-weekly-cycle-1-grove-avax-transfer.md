---
title: "Atlas Edit Weekly Cycle Proposal - December 21, 2026 (1 of 3) - Grove AVAX Transfer"
summary: This Atlas edit proposal consents to the transfer of the full AVAX balance held in Grove's Avalanche ALM Proxy, or the proceeds of its sale, to Grove's SubProxy, beginning with the Grove Spell in the January 14, 2027 Executive Vote.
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

# Atlas Edit Weekly Cycle Proposal - December 21, 2026 (1 of 3) - Grove AVAX Transfer

The Core Facilitators have placed an [Atlas Edit Weekly Cycle Proposal](https://sky-atlas.io/#14e99d92-71fc-44d9-9dbf-933bce2e1b32) into the [voting system](https://vote.sky.money/polling) on behalf of Ranked Delegate [on behalf of Ranked Delegate cloaky](https://forum.skyeco.com/t/atlas-edit-weekly-cycle-proposal-week-of-2026-12-21/28622/3). This Governance Poll will be active for three days beginning on Monday, December 21 at 16:00 UTC.

This week's Atlas edit has been divided into three separate proposals to allow each to be voted on independently. This is **proposal 1 of 3: Grove AVAX Transfer**.

**This is a binary vote.**

- **You may vote for a single option.**
- **You should vote for the option which you prefer.**
- **If you would accept either option, you should vote 'Abstain'.**

## Review

The community may vote in this poll to express support or opposition to the following Atlas Edit Weekly Cycle Proposal:

- [Atlas Edit Pull Request](https://github.com/sky-ecosystem/next-gen-atlas/pull/417)
- [Proposal Discussion Thread](https://forum.skyeco.com/t/atlas-edit-weekly-cycle-proposal-week-of-2026-12-21/28622)

A brief summary of this Atlas Edit has been provided by the Author and is shown below:

This proposal includes the following edit:

- **Consent To Moving The AVAX In Grove's Avalanche ALM Proxy To The Grove SubProxy** - Consents to moving the entire AVAX balance held by Grove's ALM Proxy on Avalanche, or the proceeds if that AVAX is sold, to Grove's SubProxy. The transfer may begin through the Grove Spell included in the January 14, 2027 Executive Vote.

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
