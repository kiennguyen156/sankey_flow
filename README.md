# **SANKEY FLOW**
Welcome to my personal project!

This repository contains my mini project using Funnel Analysis framework for reporting.

## 🔍 **Customer Journey Investigation**
An analysis utilizing customer journey data to track the purchasing process and locate bottlenecks.
* **Product Page Drop-off Identification:** Discovered that despite "Mr. Fuzzy" being the star product, over 50% of users drop off at its detail page. A staggering 55% of all users—both new and returning—abandon their journey right after viewing a product detail page, indicating potential price shock or unconvincing content.
* **A/B Testing Revenue Optimization:** Identified that the "billing-2" checkout variant vastly outperforms the original "billing" page. Recommended officially concluding the checkout A/B test and routing 100% of website traffic to the winning "billing-2" variant to stop revenue leaks.
* **Device-Specific UI/UX Friction:** Highlighted a mobile checkout catastrophe where the mobile experience is critically un-user-friendly compared to desktop. Found that nearly half of mobile users abandon their purchase even after reaching the billing stage (54% completion rate on mobile vs. 64% on desktop). Proposed immediate, end-to-end usability testing to overhaul the mobile checkout flow.

🔧 Tech Stack
* **Pandas & NumPy –** Data merging, handling missing values, aggregation, and funnel step metric calculations.
* **Plotly –** Interactive data visualization, specifically utilizing `go.Sankey`, `go.Funnel`, and `make_subplots` to map user journeys and compare conversion funnels across devices and customer types.
* **Matplotlib & Seaborn –** Data visualization libraries imported for exploratory data analysis.

## 🌐 About Me

Hello, I’m Phuc Kien, a senior college student striving to achieve the milestones on my data journey.
I am passionate about data analysis and enjoy uncovering insights that help me better understand business problems through data.
