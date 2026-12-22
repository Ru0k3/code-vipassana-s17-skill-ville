# AuraRetail Column Meanings Skill

Keywords: Code Vipassana, Season 17, Skill Ville, BigQuery, Knowledge Catalog, column descriptions, semantic gap, AuraRetail.

## What this skill does

Lab 1 leaves four columns with no description. Lab 2 gives the meanings in a glossary. This skill writes those meanings back into BigQuery, so the next person or agent does not guess.

Columns:
- cust_tier_cd: 1 = Enterprise VIP, 2 = Gold, 3 = Standard.
- chnl_src_id: channel source id for the order.
- rev_adj_flg: N = clean sale, Y = returned or refunded.
- net_amount_usd: net order amount in US dollars after adjustments.

## When to use it

Use it after Lab 2, when the glossary is ready and you want INFORMATION_SCHEMA to show clear column meanings. Do not run it before Lab 1 Stage 6, because Stage 6 needs the gap visible.

## Steps

1. Check the four columns in INFORMATION_SCHEMA.COLUMN_FIELD_PATHS.
2. Run sql/04_column_descriptions.sql from the pull request.
3. Check the same view again. The four descriptions should now show.
4. If a description is still blank, stop and report the table and column name. Do not guess a new meaning.

## Links

Evidence repo: https://github.com/Ru0k3/code-vipassana-s17-skill-ville
Pull request: https://github.com/AbiramiSukumaran/project-01-data-science-agent/pull/7
Lab repo: https://github.com/AbiramiSukumaran/project-01-data-science-agent
