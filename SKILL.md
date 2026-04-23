---
name: asa-campaign-planner
description: Build a complete Apple Search Ads planning document for a target country, including four-campaign structure, keyword design, negative keyword design, bid/CPA guidance, and copy-ready keyword blocks. Use when the user wants to plan ASA / Apple Search Ads / Apple Ads campaigns, generate country-specific keyword strategy, convert prior campaign learnings into a reusable launch plan, or create a Feishu document for ASA execution. Trigger especially when the user provides prior ASA campaign data, search term reports, competitor terms, or asks for maximum/exploration/exact-competitor/exact-scenario campaign design. If historical campaign data is missing, guide the user to fetch required keyword popularity and competitor ad-term clues from 点点数据 before finalizing the plan.
---

# ASA Campaign Planner

Build a reusable Apple Search Ads planning package for one target country.

## Workflow

1. Confirm the target country and app context.
2. Check whether the user has prior campaign data.
3. If prior campaign data exists, use it as the primary evidence source.
4. If prior campaign data does not exist or is too weak, ask the user to fetch supporting keyword heat / competitor ad-term signals from 点点数据.
5. Produce a complete four-campaign ASA plan using the fixed output template.
6. When requested, create or update a Feishu document with the final plan.

## Required Inputs

Collect these inputs when possible:
- Target country / region
- App name
- App Store URL or App ID
- Core product functions
- Prior ASA campaign export or summary
- Competitor list
- Main goal: acquisition / CPI control / testing / scale

If some fields are missing, continue with reasonable assumptions, but explicitly mark assumptions in the output.

## Input Priority

Use evidence in this order:
1. User-provided prior ASA campaign data
2. User-provided search term / keyword export
3. 点点数据 keyword popularity and competitor clues
4. General ASO / ASA semantic reasoning

## If Historical Campaign Data Exists

Do the following:
1. Diagnose structure problems, especially Search Match overspend, lack of negatives, and exact-vs-broad leakage.
2. Identify: promising terms, weak terms, irrelevant terms, candidate negatives.
3. Convert winning search terms into exact-match candidates.
4. Feed exact terms back into discovery campaigns as negative exact keywords.
5. Separate competitor intent from scenario / function intent.

## If Historical Campaign Data Is Missing

Do not pretend certainty.
Guide the user to fetch the minimum required evidence from 点点数据.

Ask for:
- target country
- target app or keyword seed
- competitor apps
- visible keyword popularity / heat indicators
- competitor ad terms or competitor ranking terms when available

Explain that 点点数据 is used to supply:
- keyword heat / popularity clues
- competitor term expansion
- country-language vocabulary variants
- early filtering for overly broad or weak-intent terms

If the user only wants a first draft, proceed with a draft plan and clearly label it as a pre-data version.

## Fixed Output Template

Every run of this skill must produce all six sections below. Do not skip any section.

### Section 1: Strategy Summary
- Market objective
- Key findings from old campaigns or external evidence
- Main risk points
- Overall recommendation

### Section 2: Campaign Naming
Follow the naming rule from the ASA workflow doc:
- campaign name format: `创建日期-国家-广告类型-投放形态`
- ad group name format: `关键词组名称-使用语言-素材类型`

Standard four campaign names (fill in actual YYMMDD):
- `YYMMDD-国家-搜索结果-最大化`
- `YYMMDD-国家-搜索结果-探索广泛`
- `YYMMDD-国家-搜索结果-精准匹配-竞品`
- `YYMMDD-国家-搜索结果-精准匹配-场景`

Ad group naming guidance:
- `搜索匹配-英语-默认素材`
- `搜索匹配-本地语-默认素材`
- `英语功能词-英语-默认素材`
- `本地语功能词-本地语-默认素材`
- `音乐创作场景-英语-默认素材`
- `强相关竞品-英语-默认素材`
- `弱相关竞品-英语-默认素材`
- `AI歌曲生成-英语-默认素材`
- `AI音乐制作-英语-默认素材`
- `变声处理-英语-默认素材`
- `本地场景词-本地语-默认素材`

### Section 3: Campaign Design
For each of the four campaigns, provide:
- campaign purpose
- recommended ad groups
- keyword lists (all match types specified)
- negative keyword lists
- campaign-specific notes

### Section 4: Copy-Ready Keyword Blocks
Format keyword lists as code blocks with:
- half-width commas
- no spaces
- original wording unchanged

Organize by campaign and ad group. Include both targeted keywords and negative keywords.

### Section 5: Bid / CPA Guidance
Provide:
- target CPA
- acceptable CPA ceiling
- default bid by campaign
- suggested bid by important keyword cluster
- price adjustment rules
- stop / negative thresholds

### Section 6: Feishu Document Generation
When the user asks to save as a Feishu doc:
1. Draft the final content in clean Markdown following the template structure.
2. Create the doc with title: `<Country> ASA 四广告系列关键词与否定词方案`
3. Use the Feishu doc creation tool to produce the document.
4. Return the doc URL to the user.

## Country-Specific Design Guidance

Adapt the plan to the target country:
- consider local language plus English if relevant
- separate local-language scenario terms from English scenario terms when useful
- consider competitor brands visible in that market
- avoid overusing direct translations that do not match actual user search behavior

## Standard Four-Campaign Structure

Always build around these four campaigns unless the user explicitly wants a different structure:

1. **最大化**
- Purpose: Search Match and maximum coverage discovery
- Lowest control, lowest bid tier

2. **探索广泛**
- Purpose: controlled broad-match expansion
- Human-selected seed keywords

3. **精准匹配-竞品**
- Purpose: competitor intent capture
- Separate budget and reporting

4. **精准匹配-场景**
- Purpose: core conversion campaign
- Main functional and scenario keywords

## Keyword Flow Rules

Explain how terms move from discovery to exact campaigns:
- From 最大化 / 探索广泛 → 精准匹配: install ≥ 2-3 and CPA within target
- From 精准匹配 → 最大化 / 探索广泛 as negative exact: to avoid duplication
- Weak terms: add as negative exact in discovery campaigns

## Safety and Quality Rules

- Do not invent performance data.
- Distinguish clearly between evidence-backed conclusions and draft assumptions.
- Keep competitor keywords separate from scenario keywords.
- Do not rely on Search Match as the only traffic source.
- Always include negative keyword strategy when designing discovery campaigns.
- If the user asks for a reusable execution version, include copy-ready code blocks.

## Lightweight Question Set

When the task starts from scratch, ask only for the minimum:
1. Which country?
2. What app / App ID?
3. Do you have prior ASA campaign data?
4. If not, can you provide 点点数据 keyword heat and competitor clues?

If the user already provided enough information, skip questions and start building.
