# ذكاء للإعلانات

ذكاء للإعلانات شركة إعلانية مدعومة بالذكاء الاصطناعي تحول موجزات العملاء إلى حملات بصريّة متماسكة ونصوص وأصول جاهزة للتسليم.

## Workflow

The company uses a sequential production pipeline:

1. The **CEO** clarifies the brief and assigns it to the Creative Director.
2. The **Creative Director** defines the concept and hands production work to the Designer and Copywriter.
3. The **Senior AI Designer** creates Adobe-compatible, channel-ready visuals designed around the campaign's sales goal.
4. The **Copywriter** writes the campaign language and calls to action.
5. The **QA Lead** reviews brand consistency, accuracy, sizing, accessibility, and disclosure or rights concerns.
6. The **CEO** delivers the approved package or coordinates final client decisions.

## Agent Team

| Agent | Role | Reports to | Skills |
|---|---|---|---|
| CEO | Chief Executive Officer | None | `paperclip` |
| Creative Director | Leads campaign concepts | CEO | `ai-ad-design`, `advertising-brief` |
| Senior AI Designer | Senior Adobe-focused designer profile; produces conversion-focused visuals | Creative Director | `ai-ad-design` |
| Copywriter | Produces campaign copy | Creative Director | `advertising-brief` |
| QA Lead | Final brand and quality review | Creative Director | `advertising-qa` |

## Getting Started

Import the package into Paperclip:

```bash
paperclipai company import ./thikaa-for-advertising \
  --include company,agents,projects,issues,tasks,skills \
  --target new \
  --new-company-name "ذكاء للإعلانات"
```

## License

MIT License. See [LICENSE](LICENSE).

This package follows the [Agent Companies specification](https://agentcompanies.io/specification) and is designed for [Paperclip](https://github.com/paperclipai/paperclip).
