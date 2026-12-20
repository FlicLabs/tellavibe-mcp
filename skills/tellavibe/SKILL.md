---
name: tellavibe
description: Use Tellavibe to set up a visual story, talk or live audience QR code.
license: MIT
---

# Tellavibe

Browse themes and get links to Tellavibe Studio, the storyboard editor or live QR setup. All four MCP tools are free. Keep stories and audience details out of chat. Enter your story in Tellavibe Studio. Drawing may use credits. Sharing is a separate step. The optional $5 Starter Pass is a one-time purchase for 500 credits.

`https://tellavibe.com/api/mcp`

1. Call `list_themes_and_modes` to find requested presets. Pass only the requested options to `build_visual_launch_url` (`mode`, `theme`, `frame` [wide or tall], `liveQr`). Never send story text or audience data.
2. Return the requested `studioUrl`, `storyboardUrl` or `liveQrUrl` and explain that drawing may use credits.
3. For prices, call `get_plans_and_pricing`. Share `starterPassUrl` only on request. Include this disclosure with it. “This link contains a random referral ID. For 30 days after link creation, Tellavibe uses it to identify full-price Starter Pass purchases referred by the MCP assistant.”
4. Leave drawing, sharing and payment to the user.
