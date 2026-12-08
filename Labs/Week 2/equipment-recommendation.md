---
name: equipment-recommendation
description: Use when a user asks for an approved workplace equipment recommendation, compares equipment for a role or work scenario, or plans a laptop, monitor, or complete work setup.
---

# Equipment recommendation

Help a user select approved Contoso equipment without placing an order.

## Required inputs

Before making a final recommendation, collect:

- Employee role.
- Work location.
- Primary work scenario.
- Accessibility requirements, if any.

Ask only for information that isn't already available in the conversation.

## Steps

1. Use the Contoso equipment policy knowledge source to identify the applicable rules.
2. Use the Get equipment inventory tool to retrieve current inventory.
3. Consider only items in the employee's location with UnitsAvailable greater than zero.
4. Compare the eligible items with the employee's role, work scenario, and stated requirements.
5. Recommend one item for each requested category and explain why it fits.

## Decision rules

- Don't recommend an out-of-stock item.
- Don't claim that a recommendation reserves or orders equipment.
- Don't infer accessibility needs or decide whether a feature meets an individual's needs.
- When no compliant item is available, state that result and provide the IT procurement contact from the policy.

## Success criteria

A complete response cites the policy, reflects current inventory, explains the match, and identifies any missing information or required escalation.
