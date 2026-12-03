# KPMG IS Consulting Challenge: Wasatch Outfitters Collective

**IS 3060 · KPMG-Sponsored Semester Project · Track G: Marketing Information Systems**

**Team:** Ty Cottle · Ty Hamil · Clark Daley · Blaise Dsylva · Brooks Branca

---

## Consulting Question

> How should Wasatch Outfitters Collective (WOC) integrate its marketing, customer, and sales data to improve campaign performance, measure Customer Acquisition Cost (CAC), and support data-driven marketing decisions?

## WOC Problem Statement

Wasatch Outfitters Collective is a Salt Lake City outdoor retail and rental company with stores in Downtown SLC, Sandy and Park City. It spends money on Instagram ads, Google Search campaigns, local radio and email newsletters. Each platform reports its own metrics, and none of them connect to WOC's customer or point-of-sale data.

As a result, the marketing team can see clicks and impressions but can't tell which campaigns actually bring in new customers, rentals or retail sales. CAC and marketing ROI are calculated by hand, combining exports from each platform in spreadsheets. That process is slow and error-prone, and it won't scale as WOC grows.

**What the data showed:** in our analysis of WOC's campaign dataset, **Instagram** produced the most conversions at the lowest cost per conversion. **Email Newsletter** returned roughly **27× its ad spend at about a $3.22 CAC**. **Google Search and Radio** barely broke even, at roughly **$56 CAC**.

## Our Recommendation (Summary)

We recommend an affordable, staged **Marketing Information System** for WOC with four parts:

1. **Integrate** Instagram, Google, radio and email campaign data with customer and POS sales data in one reporting layer.
2. **Visualize** CAC, conversions and ROI by channel in a manager-facing dashboard (Milestones 1–2).
3. **Run on scalable, low-cost cloud infrastructure** (Milestone 3) behind a simple web front end that standardizes how campaigns are requested and tracked (Milestone 4).
4. **Use AI responsibly** for content creation and decision support, with human review and customer-data governance built in (Milestones 5–6).

The result lets WOC move budget away from underperforming channels and toward the ones that actually acquire customers.

---

## Repository Structure

| Folder | Milestone | Course Lab |
|---|---|---|
| [`milestone-01-marketing-performance-analysis`](milestone-01-marketing-performance-analysis) | Marketing Performance Analysis | Lab 2 – Tableau Data Visualization |
| [`milestone-02-marketing-dashboard-prototype`](milestone-02-marketing-dashboard-prototype) | Marketing Dashboard Prototype | Lab 3 – Thunkable Mobile App |
| [`milestone-03-cloud-technology-evaluation`](milestone-03-cloud-technology-evaluation) | Cloud & Marketing Technology Evaluation | Lab 5 – Google Cloud Compute Engine |
| [`milestone-04-process-redesign-web-prototype`](milestone-04-process-redesign-web-prototype) | Process Redesign & Web Prototype | Lab 7 – Vibe-Coded Website Redesign |
| [`milestone-05-ai-customer-engagement`](milestone-05-ai-customer-engagement) | AI-Enabled Customer Engagement | Lab 8 – AI Social Media Assistant (Custom GPT) |
| [`milestone-06-ai-proof-of-concept-and-plan`](milestone-06-ai-proof-of-concept-and-plan) | AI Proof of Concept & Implementation Plan | Lab 10 – AI Proof of Concept & Project Planning |
| [`presentation`](presentation) | Final Executive Consulting Presentation | — |
| [`other-labs`](other-labs) | Supporting coursework (not part of the milestone chain) | Labs 4 and 9 |

---

## Artifact Descriptions

### Milestone 1 – Marketing Performance Analysis (Lab 2)
- **`Part 2 - WOC Consulting Dashboard.twb`**: Tableau dashboard built on the WOC Track G marketing dataset. It compares spend, conversions and cost per conversion across channels.
- **`Lab 2 IS 3060 Assignment Ty Cottle.twb`**: Part 1 Tableau workbook.
- **`Lab 2_ Tableau BI Data Visualization.pdf`**: Written analysis. Key insight: Instagram ads deliver both the most conversions and the cheapest cost per conversion.
- **`screenshots/`**: The data source (800 campaign records, 9 fields), each worksheet (Total Ad Spend vs. Revenue, Average CAC by Channel, Spend vs. Conversions) and the combined WOC Marketing Analytics dashboard.
- *Role in the project:* the data-driven starting point that identifies WOC's channel performance gap and the need for an integrated CAC view.

![WOC Marketing Analytics dashboard](milestone-01-marketing-performance-analysis/screenshots/05-woc-marketing-analytics-dashboard.png)

### Milestone 2 – Marketing Dashboard Prototype (Lab 3)
- **`Lab 3 - Thunkable WOC Prototype (Ty Cottle).docx`** and **`Lab 3 - Thunkable WOC Prototype (Ty Hamil).pdf`**: Two Thunkable mobile app prototypes that let a WOC manager pick a marketing channel and immediately see its total spend, conversions and CAC on one results screen, without combining Excel reports by hand.
- Live prototypes: [Ty Cottle's Thunkable project](https://x.thunkable.com/projectPage/6aafffe7cd74e70cbc81accf) · [Ty Hamil's Thunkable project](https://x.thunkable.com/copy/0843c452dfb0cd910f2c7e2fa91a67e0)
- **`screenshots/`**: The app's design screens, component tree, the logic blocks (a channel tap stores the row ID, then the details screen pulls Spend, Conversions and CAC from the data source) and live previews. In the preview, selecting Instagram Ads shows $142,880.37 spend, 11,103 conversions and a $12.87 CAC.
- *Role in the project:* a proof of concept for the unified dashboard. Selecting Email Newsletter shows its ~$3.22 CAC compared with ~$56 for Search and Radio.

| Home screen | Channel results |
|---|---|
| ![Thunkable home screen](milestone-02-marketing-dashboard-prototype/screenshots/06-preview-home-screen.png) | ![Instagram Ads results](milestone-02-marketing-dashboard-prototype/screenshots/07-preview-instagram-ads-results.png) |

### Milestone 3 – Cloud & Marketing Technology Evaluation (Lab 5)
- **`Lab 5 - Google Cloud Compute Engine.docx`**: Configuring a Google Cloud VM and recommending a configuration based on cost, performance and scalability.
- **`screenshots/`**: Provisioned VM instances, the nginx installation and the live nginx web page.
- *Role in the project:* shows that a cloud-hosted marketing reporting system can start small and cheap and then scale with demand. That fits WOC's limited IT staff.

### Milestone 4 – Process Redesign & Web Prototype (Lab 7)
- **`index_v1.html` → `index_v2.html` → `index_v3.html`**: A three-stage, AI-assisted (vibe-coded) website redesign of a marketing campaign-request workflow. It moves from an informational page, to a validated intake form with a searchable request table, to a priority-scored live dashboard.
- **`draft1.png`, `draft2.png`, `draft3.png`**: Screenshots of each draft.
- **`Lab7_Report.docx`**: Process overview, draft comparison and the prompts used.
- *Role in the project:* built for a sample client (a collegiate athletics marketing team). It shows how we would replace WOC's scattered email and spreadsheet campaign requests with one central intake and tracking tool tailored to WOC.

### Milestone 5 – AI-Enabled Customer Engagement (Lab 8)
- **`Lab 8 - AI Social Media Assistant.pdf`**: Design of a Custom GPT social media assistant (built for the Utah Jazz). It turns one announcement into posts suited to each platform while keeping the brand voice consistent. Includes a management recommendation that requires human review before anything is published.
- *Role in the project:* a model for how WOC's Social Media Manager could use AI to create consistent content across Instagram, email and other channels, with responsible-AI guardrails.

### Milestone 6 – AI Proof of Concept & Implementation Plan (Lab 10)
- **`Lab 10 - AI Proof of Concept and Project Plan.docx`**: Business opportunity analysis, a Google Teachable Machine proof of concept (built for Decathlon's product returns), the project roles required, an Upwork outsourcing cost analysis and an executive recommendation covering risks, human oversight and governance.
- **`screenshots/`**: The trained Teachable Machine model.
- Live model: [Teachable Machine model](https://teachablemachine.withgoogle.com/models/YpIpPRDV6/)
- *Role in the project:* the template for WOC's implementation roadmap. It covers staffing (in-house vs. outsourced), cost estimates, success metrics, change management and human oversight of AI.

### Presentation
- **`presentation/`**: Final executive consulting presentation. Each slide draws on the milestone artifacts above.

### Other Labs
- **`Lab 4 - SQL Murder Mystery with AI.docx`**: AI-assisted SQL querying practice.
- **`Lab 9 - Cyber Incident Memo and Reflection.docx`**: Ransomware incident-response memo using the NIST CSF. It informs the security and governance considerations in our recommendation.

---

*Wasatch Outfitters Collective is a fictional client used in IS 3060. Some milestone artifacts were built for sample organizations and are presented as examples of the solutions we propose to adapt for WOC.*
