---
name: "wechat-official-content-sop"
description: "Use when planning and producing WeChat Official Account content with standardized templates, publishing cadence, visual prompt guidance, and KPI-oriented QA for company news, product campaigns, and industry reports."
---

# WeChat Official Content SOP

## When to use
- Monthly operation of WeChat Official Account (service account).
- Need repeatable production for 3 category families with multiple derived templates:
  - 企业新闻/品牌动态（合作签约、联名发布、成绩里程碑、声明公告）
  - 产品/活动信息（新品发布、节日促销、活动战报、达人/用户合集）
  - 行业研究报告（发布解读、问题洞察、方法论延展）
- Need to standardize cover, structure, copy, image instructions, prompts, and layout.

## Inputs required
- Brief (required). No brief -> do not start drafting.
- Month goal (6-8 articles)
- Current events/products/research assets
- Content ratio target (news/product/report)
- KPI priorities per category

## Workflow (strict)
1. Validate brief completeness and facts.
2. Select best-fit template from template library and explain selection logic.
3. Return content orchestration plan (what to say first/second/third and why).
4. Build monthly plan for 4 pushes.
5. Draft with template (title/subtitle/body blocks).
6. Generate visual package (both photo-first and AI-image fallback):
   - Cover image description
   - Inline image description
   - Suggested real-shot list (if event/product photos are available)
   - AI fallback image plan (if real shots are missing)
   - Prompt set (main + negative + parameter suggestion)
7. Human fact/claim review.
8. Layout in WeChat editor (typography checklist with font size, line spacing, colors).
9. Optional benchmark research (联网): provide 2-5 reference cases with links and why they match.
10. Publish QA and schedule.
11. Execute mandatory retrospective mechanism:
   - T+24h quick check
   - T+48h article review
   - Biweekly template review
   - Monthly strategy review

## Required response items after receiving brief
- Recommended template and reason for choosing it.
- Content orchestration plan (section order + intent).
- Visual decision: real-shot priority vs AI fallback.
- Layout skeleton with specific typography/color values.
- Benchmark references (when network is available).

## Template transparency rule
If user asks "现在有什么模板", always output full template catalog with:
- Template name
- Use case
- Mandatory blocks
- Cover logic
- KPI focus
- Common failure patterns

## Role split
- AI:
  - Brief validation and template selection
  - Topic candidate generation
  - Draft generation
  - Visual description + real-shot suggestions + prompt generation
  - Layout skeleton and QA checklist with concrete style specs
  - Benchmark case finding (when network is available)
- Human:
  - Fact/claim verification
  - Brand tone and risk approval
  - Final publish decision

## Time SLA
- Target: 6-8 articles/month.
- V1 practical SLA: 6-8 hours/month total.
- Per article target: 75 minutes (report type up to 90 minutes).

## Deliverables each run
- Brief validation report
- Template recommendation + selection rationale
- Content orchestration plan
- Monthly publishing matrix (4 pushes)
- Article drafts by category
- Cover + image pack (real-shot plan + AI prompt fallback)
- Layout checklist
- Benchmark reference list with links (when available)
- KPI tracking table and next-iteration notes
- Retrospective outputs (article card/template score list/next-cycle change list/risk list)

## References
- Brief template: `references/brief-template.md`
- Template library: `references/template-library.md`
- Category templates: `references/category-templates.md`
- Visual prompt library: `references/visual-prompt-pack.md`
- QA and KPI checklist: `references/qa-kpi-checklist.md`
- Layout spec: `references/layout-spec.md`
- Retrospective mechanism: `references/retrospective-mechanism.md`
