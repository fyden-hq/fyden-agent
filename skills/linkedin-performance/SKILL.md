---
name: linkedin-performance
description: "Analyze the user's LinkedIn performance with Fyden. Use when the user asks which posts worked, how a period compares to another, when to post, how their followers grow, or wants an image of their LinkedIn stats."
---

# LinkedIn performance with Fyden

Fyden holds the LinkedIn data its Chrome extension synced for the user: their own published posts with impressions, likes, comments and reposts, and their follower count and gains. Data is as fresh as the last sync.

## Pick the right tool

- Best posts over a period: `get_top_performing_posts`.
- Totals for a precise window, such as last month: `get_performance_summary` with `from` and `to`.
- This period against the previous one: `compare_periods`.
- Best day, hour and post length for this audience: `analyze_engagement_patterns`. Pass `timezone` so the best hour is in the user's local time.
- Every post of a window: `get_posts_by_period`. Posts about a topic: `search_my_posts` or `get_top_posts_by_keyword`.
- One post in full, with its media: `get_post`.
- Followers: `get_follower_stats`.
- A picture to share or paste into a deck: `generate_share_card` returns a hosted PNG.

## How to answer

1. If results look empty, or it is unclear whose data this is, call `get_connection_info` first. It says whether the connection is personal or a workspace, and who shares their stats.
2. Dates accept `YYYY-MM-DD` or ISO 8601. Periods such as `30d`, `90d`, `365d` and `all` are relative to today. Timestamps come back in UTC.
3. Every post carries `url`, its LinkedIn link: cite it whenever you mention a post.
4. On a workspace connection, every row carries `author`. Say whose post or number it is, and never present a teammate's post as the user's own. The `member` argument narrows a tool to one person.
5. Give the numbers, then what they suggest: which topics, formats or days stand out, and one or two concrete things to try next.
