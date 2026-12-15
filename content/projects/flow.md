---
title: "Network collector"
company: "SevOne"
role: "UX Designer + 6 months"
thumbnail: "/assets/projects/flow.png"
weight: 2
---

#### Overview

Making network monitoring easier to set up and manage. Network collectors are essential for gathering performance data, but deploying and maintaining them can be complex, especially for first-time users. I worked on designing a more intuitive experience that guides users through their initial collector deployment and provides the tools needed to monitor, manage, and troubleshoot collectors afterward. 

My focus was on simplifying first-time setup and collector deployment, improving visibility into collector health and status, streamlining maintenance and troubleshooting workflows, and creating a consistent experience from onboarding to ongoing management.


#### The challenge

Designing for two different user needs. Users interact with network collectors at different stages of their journey. 
- First-time users need guidance to deploy collectors, configure their environment, and begin monitoring their network. 
- Returning users need quick access to collector health, operational details, and troubleshooting actions. 
The challenge was to support both needs without introducing unnecessary complexity. How might we make collector deployment approachable for new users while keeping ongoing management efficient for experienced users?


#### Design approach

In designing around the collector lifecycle, I focused on three principles.
- Guide, don't overwhelm by breaking initial setup into manageable steps with clear instructions and next actions. 
- Prioritize operational visibility by surfacing essential collector information so users can quickly understand system health. 
- Make troubleshooting actionable by connecting collector status and operational details with relevant maintenance actions.


#### The solution

Guided first-time onboarding
- Helping users get from initial setup to network monitoring. I designed an onboarding experience that organizes setup into three sequential steps. Deploy collectors to establish the infrastructure needed to collect network data. Add devices to connect devices or scan subnets to begin monitoring. Complete setup to finish configuration and access network insights.
- Key design decisions included introducing a step-by-step structure to clarify setup order, using progressive disclosure to keep users focused on the current task, adding estimated completion times to set expectations, incorporating contextual resources for users needing additional guidance, and using step availability to communicate dependencies. This matters because users have a clear starting point and can understand how each task contributes to getting their monitoring environment ready.

Centralized collector management
- Making collector health and operational information easier to understand. I designed a centralized management page that provides an overview of deployed collectors and their operational status.
- Key design decisions included prioritizing health status and last-seen information for quick assessment, surfacing collector version, monitored devices, and deployment date, using recognizable status indicators to communicate collector health, adding search functionality to help users locate specific collectors, and consolidating collector-specific actions into a contextual overflow menu. This matters because users can quickly assess collector health and access management actions without navigating across multiple interfaces.

Streamlined maintenance & troubleshooting
- Helping users move from identifying problems to taking action. Beyond deployment, collectors require ongoing maintenance to remain operational. The management experience supports workflows such as upgrading to keep collectors on the appropriate software version, redeploying to reinitiate collector deployment when needed, and regenerating an API key to replace credentials used for collector connectivity. Rather than exposing every action at once, I used contextual controls to keep the interface focused while making maintenance options accessible. This matters because users have a centralized place to investigate collector issues and initiate corrective actions.


#### Design validation

The design focused on two usability goals. For onboarding, I evaluated whether users can identify where to begin, if the setup sequence is understandable, and whether next steps and dependencies are clear. For collector management, I evaluated whether users can quickly identify collector health, if relevant maintenance actions are discoverable, and whether users can understand what action to take when issues arise.

#### Outcome and impact

The design established a cohesive experience across the collector lifecycle, with four intended benefits. 
- Clearer onboarding makes collector deployment more approachable for first-time users through a guided setup sequence. 
- Better operational visibility surfaces essential collector health and deployment information via a centralized management interface. 
- More accessible troubleshooting supports common maintenance and recovery workflows through contextual actions. 
- Greater experience consistency connects onboarding and management experiences to support users from initial setup through ongoing operations. 

#### Reflection

The biggest design consideration was supporting users with different levels of experience and different goals. First-time users benefit from structured guidance, while experienced users need quick access to information and controls. This project reinforced the importance of designing for the complete user journey rather than optimizing individual workflows in isolation. By connecting onboarding, monitoring, and maintenance, I aimed to make a technically complex experience more approachable without sacrificing the functionality users need.


