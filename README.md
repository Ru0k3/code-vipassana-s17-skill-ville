# Code Vipassana Season 17, Skill Ville labs

I did the five Season 17 labs on Google Cloud on 22 Dec 2026. This repo has my notes and the numbers I got. The longer write-up is in [blog.md](blog.md). A PDF summary is in [assets/code-vipassana-s17-lab-results.pdf](assets/code-vipassana-s17-lab-results.pdf), and the Lab 1 revenue chart is below.

#CodeVipassana #SkillVille

![Revenue by customer region from Lab 1](assets/lab1-revenue-chart.png)

| Lab | What I did | Result |
| --- | --- | --- |
| 1. Agentic data scientist | Loaded AuraRetail into BigQuery, built a Data Canvas, trained churn and forecast models | ROC-AUC 0.884, churn 19.3% |
| 2. Agent-ready data prep | Ran profiling and data quality scans, set up a glossary, fixed column descriptions | Scans passed, context lookup worked |
| 3. Borderless lakehouse | Iceberg table read by Spark and BigQuery, plus the official Part 3 shipment tables | 199,995 active rows in both engines, 30,000 shipments |
| 4. AlloyDB lakehouse sync | AlloyDB PG18 with bigquery_fdw, alloydb_sync and Iceberg columnar reads | Trigger protected $2,499 of revenue |
| 5. Multi-agent data app | Streamlit app over the lakehouse and AlloyDB data | 15 VIP carts at risk, $27,344.50 exposed |

## Lab 1 numbers

The dataset has 5,000 customers, 29,300 orders, 2,493 support tickets and 43,614 web events. Revenue by region came to North America $2.41M, Europe $1.63M, APAC $1.18M and LATAM $0.65M. Churn was 965 customers, which is 19.3%.

The boosted tree churn model got ROC-AUC 0.884 and accuracy 0.846. Recency was the strongest signal, then escalated tickets and return rate. The ARIMA_PLUS forecast for the next 30 days was North America $202,568, Europe $125,381, APAC $84,781 and LATAM $35,642.

Segmentation gave four groups. The best one has 652 customers with average lifetime spend of $3,786.95 and churn of only 1.4%. The semantic gap check found 6 columns with no description. That is what Lab 2 fixes.

Screenshots ss_01 to ss_06 were captured and checked in the console during the run. The PNG files are not in this repo yet, so I am not linking to files that are not here. The chart above is the one image I have as a file so far.

## Lab 2 numbers

Profiling and data quality scans both finished with SUCCEEDED status. I created glossary terms for Customer Tier, Revenue Adjustment Flag, Channel Source, Churn Risk and Net Revenue, and I set the missing column descriptions. The tier code reads 1 = Enterprise VIP, 2 = Gold, 3 = Standard. LookupContext returned the dataset context, and the MCP discovery listed 29 tools.

## Lab 3 numbers

I upgraded an Iceberg table to format version 3 and checked the deletion vector files. Spark and BigQuery read the same table and both counted 199,995 active rows. In the official Part 3 tables there were 30,000 shipments and 4,803 SLA breaches, and the zero-copy query read them in place.

## Lab 4 numbers

The AlloyDB PG18 instance came up with bigquery_fdw, alloydb_sync and the columnar engine flags on. I ran the foreign table pattern, the sync pattern and the direct Iceberg read. The rescue trigger fired on cart CART-2026-0001 and protected $2,499 of revenue. The benchmark query returned 6 rows. I deleted the cluster after I had the evidence, so it would not keep costing credits.

## Lab 5 numbers

The Streamlit agent answered with 15 VIP carts at risk and $27,344.50 exposed. Its fallback picks were Tokyo with Skyline for APAC, Amsterdam with Skyline for Europe, and Chicago with MetroHaul for North America.

## Things that did not go cleanly

The Colab notebook cells for BigFrames and Spark would not authenticate in Colab Enterprise, so I ran the same work as BigQuery SQL and labelled it that way in my notes. One Lab 5 setup script recreated a dataset and wiped the Lab 1 tables. I reloaded them and reapplied the descriptions. I recreated the BQML models after that and checked them again. The churn model came back at ROC-AUC 0.884. AlloyDB took about 39 minutes to create, which was most of the waiting time in Lab 4.

## Lab repos I used

- Lab 1: https://github.com/AbiramiSukumaran/project-01-data-science-agent
- Lab 2: https://github.com/AbiramiSukumaran/project-02-knowledge-catalog-semantics
- Lab 3: https://github.com/AbiramiSukumaran/project-03-borderless-lakehouse
- Lab 4: https://github.com/AbiramiSukumaran/project-04-alloydb-lakehouse-sync
- Lab 5: https://github.com/AbiramiSukumaran/project-05-adk-mcp-app

## Keywords

Code Vipassana, Season 17, Skill Ville, Google Cloud, BigQuery, BigQuery ML, Knowledge Catalog, Dataplex, BigLake, Apache Iceberg, AlloyDB, bigquery_fdw, alloydb_sync, ADK, MCP Toolbox, Streamlit, AuraRetail.

## Lab names

1. A Day in the Life of an Agentic Data Scientist
2. Agent-Ready Data Prep
3. Building a Borderless Lakehouse on Google Cloud
4. Turning Lakehouse Insights into Millisecond Federated Transactions
5. Building a multi-agent data app across the Data Science and Analytics Stack

## Links

Evidence repo: https://github.com/Ru0k3/code-vipassana-s17-skill-ville
Pull request: https://github.com/AbiramiSukumaran/project-01-data-science-agent/pull/7
Blog: https://github.com/Ru0k3/code-vipassana-s17-skill-ville/blob/main/blog.md
PDF report: https://github.com/Ru0k3/code-vipassana-s17-skill-ville/blob/main/assets/code-vipassana-s17-lab-results.pdf
