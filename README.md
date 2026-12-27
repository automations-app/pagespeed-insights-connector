# PageSpeed Insights Connector by Automations.app

Connect PageSpeed Insights to your AI agent with [Automations.app](https://automations.app/). Get read-only Lighthouse performance reports for the websites you have authorized in your workspace.

## Connection URL

```text
https://mcp.automations.app/mcp
```

This connector uses the same hosted, unified Automations.app MCP gateway as the [official MCP project](https://github.com/automations-app/mcp). There is no separate server or API key to copy into a chat. Sign in to Automations.app and grant access to the specific workspace and websites you intend to share.

## What you can do

- Inspect mobile or desktop PageSpeed Insights reports where available.
- Understand performance scores and Lighthouse lab timings.
- Prioritize performance improvements based on the report.
- Compare results from authorized websites or devices.

The connector is read-only: it cannot edit your website, configure your hosting, or change Google accounts. Availability depends on eligible workspace sources, plan and AI client.

## Get started

1. Open the [PageSpeed Insights integration page](https://automations.app/data-sources/pagespeed-insights/).
2. Sign in to [Automations.app](https://app.automations.app/) and add a website to your workspace.
3. Open **Connect AI agent**, select your supported client, and use the connection URL above.
4. Complete OAuth, review the requested access and authorize the eligible website.
5. Ask your AI agent a question about that site’s PageSpeed report.

### Example questions

- Why is our homepage slow on mobile?
- Which performance metrics should my team improve first?
- How do mobile and desktop Lighthouse results differ?
- What should we prioritize before our next website release?

## Privacy

[Privacy Policy](https://automations.app/privacy/)

## Support

[Automations.app Help Center](https://automations.app/help-center/)

## Related projects

- [Automations.app MCP](https://github.com/automations-app/mcp)
- [Connector catalog](https://github.com/automations-app/connectors)
- [Documentation: PageSpeed Insights integration](https://automations.app/data-sources/pagespeed-insights/)
- [Google PageSpeed developer reference](https://developers.google.com/speed/docs/insights/v5/get-started)

This repository is a connector-only Claude plugin bundle for the hosted Automations.app gateway. It contains a remote MCP declaration and no skills, commands, agents, or hooks. Available tools are determined by the gateway's current authorized workspace capabilities. The bundle uses the shared gateway rather than a separate PageSpeed-only server; directory review is pending. PageSpeed Insights and Lighthouse are Google technologies. This integration is independently provided by Automations.app and is not affiliated with or endorsed by Google.

Do not include API credentials, access tokens, or private URLs in public issues.
