# Doing the Code Vipassana Season 17 labs in one day

I worked through the Skill Ville labs on Google Cloud in one day, on the event credits. This is what I built, what the numbers said, and where I got stuck.

## Lab 1: a day in the life of an agentic data scientist

I loaded the AuraRetail dataset into BigQuery. It has 5,000 customers, 29,300 orders, 2,493 support tickets and 43,614 web events. Then I built a Data Canvas joining customers, orders and tickets. Revenue by region was North America $2.41M, Europe $1.63M, APAC $1.18M and LATAM $0.65M. APAC and LATAM had the highest churn rates.

The data had real quality problems. 194 customers had no age band, 154 tickets had no CSAT score, 78 orders were negative and 34 orders were above $3,000. In total 965 customers had churned, which is 19.3%.

The BigQuery ML boosted tree model reached ROC-AUC 0.884 and accuracy 0.846. Recency was the strongest signal, which is just how long it has been since the customer last ordered. Escalated support tickets came next, then return rate. An ARIMA_PLUS model forecast the next 30 days of revenue, about $202,568 for North America.

Segmentation found four groups. One small group of 652 customers spends $3,786.95 on average and churns at only 1.4%. Another group of 1,652 customers last ordered about 178 days ago and churns at 40.6%.

The part I keep thinking about is the semantic gap check. Columns like cust_tier_cd and rev_adj_flg had no descriptions at all, so an agent has to guess what they mean. That is what Lab 2 is for.

## Lab 2: agent-ready data prep

I ran Dataplex profiling and data quality scans on the AuraRetail tables. Both finished with SUCCEEDED status. Then I created a business glossary with terms like Customer Tier, Revenue Adjustment Flag and Net Revenue, and I wrote the missing column descriptions. The tier code is 1 = Enterprise VIP, 2 = Gold, 3 = Standard. It reads backwards if you assume bigger means better, which is exactly the kind of thing an agent gets wrong.

After that I published the context and tested LookupContext. It returned the full dataset context for an agent, and the MCP discovery listed 29 tools. My takeaway is simple. An agent is only as good as the metadata under it.

## Lab 3: building a borderless lakehouse

With Managed Spark and Apache Iceberg I ran MERGE operations, upgraded the table to Iceberg format version 3, and checked the deletion vector files. Deletion vectors mean a delete does not rewrite whole data files. Spark and BigQuery both read the same table and agreed on 199,995 active rows. One copy of the data, two engines.

In the official Part 3 tables there were 30,000 shipments and 4,803 SLA breaches. The zero-copy query read the lakehouse tables in place, with no export step.

## Lab 4: lakehouse insights into AlloyDB

This lab runs the federation from the AlloyDB side. The PG18 instance came up with bigquery_fdw, alloydb_sync and the columnar engine flags on, though creation took about 39 minutes. I ran the foreign table pattern, the sync pattern and the direct Iceberg read, then a unified view over them.

The rescue trigger was the satisfying part. It fired on cart CART-2026-0001 and protected $2,499 of revenue. I deleted the cluster once I had the evidence, because a running cluster keeps eating credits.

## Lab 5: multi-agent data app

The Streamlit app sits over the lakehouse and AlloyDB data. I asked it about VIP carts at risk and it came back with 15 carts and $27,344.50 exposed. It also picked fallbacks by region, Tokyo with Skyline for APAC, Amsterdam with Skyline for Europe, and Chicago with MetroHaul for North America.

## What I learned

Metadata decides whether an agent answers safely. Descriptions and glossary terms are not paperwork, they are the product.

BigQuery ML is enough for a strong churn baseline without moving data anywhere.

Iceberg deletion vectors make updates cheap, and Spark and BigQuery stay in sync on one table.

Separate datasets per lab from the start. One setup script recreated a dataset and wiped my Lab 1 tables, and I had to reload them. That one hurt.

#CodeVipassana #SkillVille
