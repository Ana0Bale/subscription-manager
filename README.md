# UnFee
 
**UnFee** is a subscription manager app that helps people avoid financial losses from forgotten subscriptions and small recurring charges. This repository contains the **Living Project Portal**, a website that documents UnFee's development from initial user research through a working interactive prototype.
 
Built by Team 2 for **CS 4390/5388 Project Management**.
 
**Living Project Portal:** https://subscription-manager-kohl-rho.vercel.app/index.html
 
## The Problem
 
Consumers lose money on forgotten recurring subscriptions and quiet small charges. Monthly fees feel too minor to notice until years of waste pile up. In our user research, 18 interviews confirmed that participants lost $100 or more over two years to forgotten trials and small recurring fees.
 
## The Solution
 
UnFee takes a different approach from typical expense trackers:
 
- **Multi-year cost projection.** See what a small monthly fee really costs over time.
- **Proactive renewal alerts.** Get notified at least 48 hours before a billing date.
- **Step-by-step cancellation guidance.** Plain-language, merchant-specific steps that help users get past dark patterns.
 
## Website Overview
 
The portal is a multi-page site with a light/dark theme toggle. Its pages are listed below.
 
| Page | Description |
|------|-------------|
| **Home** | A project roadmap. Each sprint appears as a card with its key findings and a link to the full document. |
| **About Us** | Team members and their project responsibilities. |
| **Sprint 1** | Market research, strategy, and the project charter. |
| **Sprint 2** | Business case, effort estimation, and ROI analysis. |
| **Sprint 3** | User interviews, competitor analysis, and dark patterns. |
| **Sprint 4** | Service level objectives, postmortem process, and paper sketches. |
| **Sprint 5** | High-fidelity Figma mockups and the UX design write-up. |
| **Prototype** | A live, interactive Figma prototype of the UnFee app. |
 
## Project Roadmap
 
### Sprint 1: Market Research, Strategy, and Project Charter
- Conducted 18 market research interviews with users about their experiences with subscriptions.
- Came up with a Strategy-to-Project chain in order to justify the need for a subscription manager app like UnFee.
- Defined the project charter 
 
### Sprint 2: Business Case and ROI Analysis
- Estimated effort with two methods. Function Points (44 FPs) gave 264–528 team hours, and Use-Case Points (30 UCPs) gave 600 hours, for a 495-hour baseline.
- Scoped a 3-month delivery at $12,375–$15,000 in labor cost, with $0 infrastructure cost using free cloud hosting.
- Reached a GO decision. About 250 active users, each saving roughly $60 per year, recover development costs in Year 1, with a 100% net ROI in Year 2.
 
### Sprint 3: Field Interviews and Competitors
- Six-stage interviews revealed difficult cancellation processes and 15-minute merchant retention loops.
- Reviewed competitors: Rocket Money (requires full bank access), Apple Settings (Apple-billed subscriptions only), and paid budgeting apps (users resist monthly fees).
- Identified our advantages: no fees in early release, coverage of non-Apple subscriptions (gyms, web trials, direct debits), and guided cancellation.
 
### Sprint 4: Service Levels, Postmortem, and Sketches
- Defined reliability targets: 99% unwanted-fee resolution and 99% of renewal alerts delivered at least 48 hours before billing.
- Established a 3-tier incident escalation matrix, a blameless review process, and a 24-hour internal freeze rule.
- Created four paper sketches: the dashboard, savings tracker, renewal alert notifications, and cancellation flow.
 
### Sprint 5: High-Fidelity Mockups and UX Write-Up
- Built a Figma design system with mobile screens for four core destinations: Home, Subscriptions, Insights, and Account.
- Designed a renewal timeline that groups upcoming charges by date, with direct "Keep" or "Cancel" actions.
- Surfaced cancellation steps within two taps of the main dashboard.
 
### Prototype
- A live, interactive Figma prototype, viewable on the site's Prototype page.

## Design Preview
 
| Subscriptions | Manage Subscriptions | Cancellation Process |
|:---:|:---:|:---:|
| <img src="https://subscription-manager-kohl-rho.vercel.app/assets/docs/mockup4.png" width="220" alt="Subscriptions screen mockup"> | <img src="https://subscription-manager-kohl-rho.vercel.app/assets/docs/mockup2.png" width="220" alt="Manage Subscriptions screen mockup"> | <img src="https://subscription-manager-kohl-rho.vercel.app/assets/docs/mockup5.png" width="220" alt="Cancellation Process screen mockup"> |
 
 
## Team
 
UnFee was conceptualized by a team of five. Each member owns a part of the project.
 
| Team Member | Role | Ownership |
|-------------|------|-----------|
| Pamela Herrera | Fixer | Living Project Portal structure, UI/UX system, and deployment pipeline |
| Anali Bailey | Incident Commander | Aggregate findings synthesis across rejected candidate ideas |
| Megan Soto | Communicator | Top-pick deep dive and project pivots |
| Tolstoi Espino | Fixer | Business strategy (the strategy-to-project chain) |
| Frank Bugarin | Support / Quality Assurance | Official project charter and scope boundaries |
 
 
## Tech and Deployment
 
- **Website:** static HTML pages, deployed on [Vercel](https://vercel.com)
- **Design and prototype:** [Figma](https://www.figma.com) with the help of Claude MCP
 
 
## Links
 
- [Live Website](https://subscription-manager-kohl-rho.vercel.app/index.html)
- [Interactive Prototype](https://subscription-manager-kohl-rho.vercel.app/prototype.html)
