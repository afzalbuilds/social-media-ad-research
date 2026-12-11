# Changelog

## 1.1.0 (2026-12-11)

- Added three sources: LinkedIn company page posts (`linkedin-company-posts-scraper`), Google News headlines (`google-news-scraper`) and link-in-bio pages on Linktree, Beacons, Komi and eight more (`bio-link-scraper`).
- Competitor ad research can add a brand's LinkedIn posts and press coverage next to its ads on request, and the `competitor-intel-reporter` agent includes both in its report unless told "ads only".
- Checked every Actor's inputs, limits and prices against its live Apify listing. Corrected the per-run limits for YouTube (500 video links, 100 channels), transcripts (500 videos), Reddit comments (20 post links), LinkedIn ad links (100) and Google search terms (200), and the Reddit sort and timeframe options.
- If the plugin was connected before this version, disconnect and reconnect the `social-research` server once so the new tools appear.

## 1.0.0 (2026-11-25)

- First release: Meta, TikTok, LinkedIn and Google ad libraries, YouTube videos, channels and transcripts, Instagram trending Reels, Threads and Reddit, with four skills, three commands and the `competitor-intel-reporter` agent.
