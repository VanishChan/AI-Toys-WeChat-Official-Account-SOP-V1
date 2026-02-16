# WeChat Official Content SOP Skill for Codex

Public Codex skill for WeChat Official Account operations with:
- brief-first workflow
- multi-template library
- real-photo-first + AI fallback visual guidance
- typography/layout standards
- mandatory post-publish retrospective loop

## Repository Structure

```text
codex-wechat-content-sop/
├── wechat-official-content-sop/
│   ├── SKILL.md
│   ├── agents/
│   │   └── openai.yaml
│   └── references/
│       ├── brief-template.md
│       ├── template-library.md
│       ├── category-templates.md
│       ├── visual-prompt-pack.md
│       ├── layout-spec.md
│       ├── qa-kpi-checklist.md
│       └── retrospective-mechanism.md
├── examples/
│   ├── wechat-content-sop-v1.md
│   └── brief-review-example.md
└── LICENSE
```

## Install (for any Codex user)

```bash
mkdir -p ~/.codex/skills
cp -R ./wechat-official-content-sop ~/.codex/skills/wechat-official-content-sop
```

Then refresh/restart Codex and check the Skills panel.

## How to use

Prompt example:

```text
按 wechat-official-content-sop 跑这个公众号Brief：先推荐模板并说明理由，再输出内容编排、文章草稿、实拍图建议+AI提示词、排版骨架、对标参考，以及发布后复盘动作。
```

## Optional: publish to GitHub

```bash
git init
git add .
git commit -m "Publish WeChat content SOP skill"
git branch -M main
git remote add origin https://github.com/<your-account>/codex-wechat-content-sop.git
git push -u origin main
```

## License
MIT
