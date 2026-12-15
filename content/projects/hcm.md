---
title: "Flow rule management"
company: "SevOne Flow"
role: "UX Designer + 2 years"
thumbnail: "/assets/projects/hcm.png"
weight: 3
---

#### Overview

SevOne Flow allows administrators to create rules that control flow visibility 
across devices, interfaces, device groups, and object groups. As the rule engine 
evolved, users struggled to understand rule evaluation order, interface applicability, 
and how rules could be reordered.


My goal was to simplify the rule management experience, reduce cognitive load, 
and make the underlying rule behavior understandable without requiring users to 
learn implementation details.


#### The challenge

The existing UI exposed implementation details such as priority values while 
hiding relationships between rule categories and evaluation order. 
Administrators needed to answer three critical questions:
• Which rules are evaluated first?
• Which interfaces does a rule apply to?
• Which rules can be reordered?

Pain points
• Evaluation order was difficult to understand.
• Reordering constraints were not obvious.
• Users needed to mentally combine multiple attributes to understand rule 
behavior.
• Planned drag-and-drop interactions conflicted with backend limitations.



#### The problem 

The UI reflected the system implementation rather than the user's mental model. Users had to infer behavior rather than see it. The existing table exposed several underlying system concepts, but their relationships were unclear.



#### Design audit

The original design relied on numbered priorities to represent rule processing 
order. While technically accurate, the numbering required users to memorize what 
each priority represented rather than understanding the behavior directly.

Rules could only be reordered within their respective evaluation group. This 
restriction was not visible in the interface, making the behavior difficult to predict 
and creating potential confusion when users attempted to reorder rules.

Adding more columns increased clarity but risked making the table harder to scan. 
Several pieces of information needed to be visible at a glance.


#### Design exploration

I explored retaining the numbered priorities but visually separating them in the table to give the user a sense of the rule groups. This approach preserved the backend logic, but it did not explain why the rules belonged together.

I explored another approach to reframe priorities as rule groups. Instead of exposing backend numbered priorities, I surfaced categories that reflected user intent:
Existing and new - User rules that apply to current and future interfaces
New interfaces - User rules that apply only to newly discovered interfaces
System rule - Read-only rules managed by the platform

This shifted the conversation from "What is Priority 2?" to "How does this rule behave?" so I consolidated these concepts into a single rule group column that 
communicated both applicability and ownership while reducing visual complexity.

I also added a concise helper statement that establishes both evaluation order and reordering constraints: “Rules are evaluated by group. Drag and drop to reorder rules within the same group.”


#### Making reordering more predictable

During technical discovery, I learned the backend only supported moving rules one 
position at a time. This created a mismatch with traditional drag-and-drop 
interactions, which imply arbitrary repositioning.

Rather than exposing a drag interaction that could not fully deliver on user 
expectations, I explored lightweight reordering controls and contextual guidance 
that better reflected the system's capabilities.

To help users understand the model, I introduced supporting guidance to show 
rules are evaluated by group. Drag and drop to reorder rules within the same group. 
This established both the evaluation order and reordering constraint upfront.


#### Final direction

The redesigned experience introduced rule group classification where rules are organized using meaningful categories instead of exposing implementation-focused priorities. Within a simplified information architecture, a single rule group column communicates the most important behavioral differences between rules while reducing table complexity. 

For a clearer reordering mode, users understand that rules are evaluated by group, only within the same group, and system rules are distinct from user-created rules. Actions remain available when needed while keeping the table optimized for scanning and management to reduce visual noise.

#### Design validation

I evaluated the design against three primary user tasks.

Task 1: Identifying rule order evaluation
Question: Which rules are processed first?
Result: Users can determine evaluation precedence directly from the rule group 
classification without needing to understand internal priority values.

Task 2: Understanding rule applicability
Question: Which interfaces does a rule apply to?
Result: Users can quickly distinguish rules that apply to existing and new 
interfaces from those that apply only to new interfaces.

Task 3: Reordering rules
Question: Which rules can be reordered and how?
Result: The combination of rule grouping, interaction, and explanatory 
guidance made the reorder boundaries more discoverable and predictable.

#### Outcome

The final design reduced the need for users to understand backend implementation 
details while making rule behavior more transparent. Users can now quickly understand what type of rule they are viewing, which interfaces the rule affects, which rules are evaluated first, and how rule ordering works.

By aligning the information architecture with the user's mental model rather than 
the underlying system model, the experience became easier to learn, easier to scan, 
and easier to manage at scale.

#### Key takeaway

Complex rule engines often expose implementation concepts that are meaningful 
to the system but not to users. By replacing implementation-focused priorities with 
behavior-focused grouping, I was able to make evaluation order, applicability, and 
reordering constraints understandable through the interface itself rather than 
relying on documentation or training.



