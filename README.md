# Global B2B Sales Pipeline Analytics
## Power BI Dashboard

## Overview
Interactive Power BI dashboard analysing 
a global B2B SaaS sales pipeline covering 
11,750 deals across 5 tables and 4 regions.

## Dataset

### Source
Enterprise Sales Pipeline Challenge #35
FP20 Analytics · ZoomCharts February 2026

Download original dataset:
https://zoomcharts.com/en/microsoft-power-bi-custom-visuals/challenges/fp20-analytics-february-2026

### Included Files (smaller tables)
data/raw/DimCompany.csv (1,000 rows)
data/raw/DimSalesRep.csv (55 rows)
data/raw/DimDate.csv (1,826 rows)

### Large Files (download from source)
FactDeal.csv (11,750 rows) → download above
FactActivities.csv (117,500 rows) → download above

## Data Model

![Data Model](screenshots/Data_model.png)

### Relationships

## Dashboard Pages

### Page 1 — Executive Overview
- 4 KPI cards: Open Pipeline, 
  Closed Revenue, Win Rate, 
  Weighted Pipeline
- Pipeline trend combo chart
- Deal flow by stage
- Churn risk table
- Regional map

### Page 2 — Engagement Analysis
- Total Activities KPI
- Deal closure rate by activity type
- Activities by employee status
- Win rate by engagement level
- Underperforming reps by activity gap

### Page 3 — Performance Analysis
- Win rate by product category
- Avg sales cycle by company size
- Pipeline health score by rep
- Seasonal patterns in closed deals
- High value deals by stage

### Page 4 — AI Insights
- Claude AI generated executive narrative
- Automated weekly via Python script
- Live SQL Server data connection

## DAX Measures
- Open Pipeline
- Weighted Pipeline
- Closed Revenue
- Win Rate + YoY
- Forecast Gap
- Avg Win Probability
- Slow Deals (21-89 days inactive)
- Stuck Deals (90+ days inactive)
- At Risk Pipeline Value
- Days Since Activity
- Pipeline Health Score
- Avg Sales Cycle Days
- Activity Count Per Deal
- Engagement Level classification

## Key Findings & Business Insights

### Executive Summary
Strong revenue achievement of €240.8M closed 
with a healthy 60.2% win rate, however pipeline 
velocity is a critical concern with 66.5% of 
open deals stalled beyond 90 days.

### Pipeline Health
- Total Open Pipeline: €606M
- Closed Revenue (Won): €241M  
- Weighted Pipeline (Forecast): €252M
- Forecast Gap: €11.6M
- Average Win Probability: 43%

### Regional Analysis
| Region | Pipeline Value | Share |
|--------|---------------|-------|
| Europe | €350.9M | 58% |
| North America | €99.4M | 16% |
| Asia-Pacific | €93.3M | 15% |
| Latin America | €62.4M | 10% |

**Finding:** Europe dominates at 58% of pipeline 
creating geographic concentration risk. North 
America and Asia-Pacific are significantly 
underrepresented relative to market size.

### Pipeline by Stage
| Stage | Value | Deals |
|-------|-------|-------|
| Lead In | €175.4M | 1,843 |
| Qualified | €134.2M | 1,456 |
| Proposal | €120.4M | 1,289 |
| Negotiation | €104.6M | 1,102 |
| Contracting | €50.3M | 548 |
| Closing | €21.2M | 531 |

**Finding:** €225M combined in Proposal and 
Negotiation stages represents the highest 
conversion probability opportunity for 
immediate revenue acceleration.

### Risk Analysis
- Stuck Deals (90+ days inactive): 4,504
- At-Risk Pipeline Value: €370M
- High Risk % of Open Pipeline: 61%

**Finding:** 66.5% of open deals have had no 
activity in 90+ days. This represents a 
critical pipeline velocity issue requiring 
immediate sales leadership intervention.

### Product Category Performance
| Category | Pipeline | Win Rate |
|----------|----------|----------|
| Cloud Migration | €139.3M | 64.5% |
| Data Platform | €97.4M | 61.8% |
| Integration Services | €96.7M | 61.1% |
| Security | €96.1M | 59.1% |
| Professional Services | €88.4M | 58.2% |

**Finding:** Cloud Migration leads both in 
pipeline value and win rate — strong 
product-market fit suggesting resource 
concentration here yields optimal ROI.

### Sales Cycle Analysis
- Average Sales Cycle (Won deals): 138 days
- Minimum Sales Cycle: 1 day
- Maximum Sales Cycle: 667 days
- Enterprise deals take 141 days on average
- SMB deals close in 125 days on average

**Finding:** Enterprise deals take 13% longer 
to close than SMB. Stage-gated acceleration 
programs could reduce cycle time by 20-30 days.

### Engagement Analysis
- Total Activities: 117,500
- Average Activities Per Deal: 10
- Most Common Activity: Email (32.5%)
- Highest Win Rate Activity: Meeting (60.6%)

**Finding:** Email dominates at 32.5% of 
activities but meetings drive the highest 
win rate at 60.6%. Reps should prioritise 
face-to-face engagement over email-heavy 
approaches.

### Win Rate by Engagement Level
| Engagement Level | Activities | Win Rate |
|-----------------|------------|----------|
| Low (3-6) | 3-6 | 62.8% |
| Medium (7-11) | 7-11 | 59.4% |
| High (12-16) | 12-16 | 60.4% |
| Very High (17+) | 17+ | 59.6% |

**Finding:** Surprisingly, low engagement deals 
have the highest win rate at 62.8% suggesting 
quality of engagement matters more than quantity.

## Recommendations

### Immediate Actions (This Week)
1. **Launch Stuck Deal Recovery Program**
   Target all 4,504 deals inactive 90+ days
   Assign deal surgeons with 30-day targets
   Expected impact: Recover €50-100M pipeline

2. **Prioritise Proposal/Negotiation Stage**
   €225M combined in advanced stages
   Focused executive engagement needed
   Expected impact: Close €11.6M forecast gap

3. **Shift Activity Mix from Email to Meetings**
   Email at 32.5% with lowest impact
   Meetings drive 60.6% win rate
   Expected impact: 2-3% win rate improvement

### Short Term (30 Days)
4. **Launch North America Growth Initiative**
   Currently only 16% of pipeline
   Significant market opportunity untapped
   Target: Grow to 25% within 2 quarters

5. **Implement Stage Gate Qualification**
   €175.4M stuck in Lead In stage
   Enforce clear progression criteria
   Expected impact: Reduce qualification backlog

### Strategic (90 Days)
6. **Reduce European Concentration Risk**
   58% geographic concentration is high risk
   Develop APAC and LATAM go-to-market plans
   Target: No region exceeds 40% of pipeline

7. **Establish Pipeline Health Score KPI**
   Current score: 2.59 / 10
   Track weekly with executive visibility
   Target: Achieve 4.0 by end of quarter
   
## Tech Stack
Power BI · DAX · SQL Server · 
Python · Claude AI API

## AI Integration
This dashboard connects to an automated 
Python pipeline that:
→ Queries live SQL Server every Monday
→ Generates AI narrative via Claude API
→ Updates the AI Insights page
→ Sends executive email report

Full AI pipeline code:
github.com/IbehAmaka/AI-powered-sales-pipeline-intelligence-system

## Screenshots

### Executive Overview
![Overview](screenshots/overview_page.png)

### Engagement Analysis
![Engagement](screenshots/engagement_page.png)

### Performance Analysis
![Performance](screenshots/performance_page.png)

### AI Insights
![AI Insights](screenshots/ai_insights_page.png)


Built by: Amaka Ibeh
---
**Part of:** [Data Analytics Portfolio](https://github.com/IbehAmaka) by Amaka Ibeh  
**Companion project:** The AI narrative and automation pipeline for this dashboard lives here:  
→ [AI-Powered Sales Pipeline Intelligence System](https://github.com/IbehAmaka/AI-powered-sales-pipeline-intelligence-system)  
**Other projects:** [Starbucks Climate Risk](https://github.com/IbehAmaka/starbucks-climate-risk-analysis) · [German Banking SQL](https://github.com/IbehAmaka/german-banking-sql-analysis)
