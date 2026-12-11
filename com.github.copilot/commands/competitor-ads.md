---
description: "Research a competitor's or a niche's ads in the Meta, TikTok, LinkedIn and Google ad libraries"
argument-hint: "<brand, website or keyword> [platforms] [country] [count per platform]"
---

Research ads using the `competitor-ad-research` skill from this plugin for: $ARGUMENTS

Work out the advertiser or keyword, the platforms (all four for a brand unless named), the country and the count per platform (default 20), estimate the cost and ask first when it is above USD 0.50, start the ad library runs through the social-research MCP server, wait for every run to finish, read the dataset and the summary record, and present the per-platform line, the top-ads table sorted by days running, the observations and the Apify cost line. Only when the request also asks what the brand posts on LinkedIn or what the press says, add the LinkedIn company posts and Google News sources as the skill describes. If no brand, website or keyword was given, ask for one.
