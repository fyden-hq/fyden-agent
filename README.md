# Fyden agent plugin

[Fyden](https://fyden.co) brings your LinkedIn data into your AI assistant (Claude, Grok Build), so you can ask questions about your own performance and plan what to post next.

- **Analyze your content.** Find your best posts over any period, compare two periods, see which days, hours and post lengths get the most engagement, and follow your follower growth.
- **Write in your own voice.** Your assistant reads your recent posts to describe your writing style, resurfaces what you posted a year ago, and finds strong opening lines you haven't reused.
- **Plan your posts.** Save drafts to your Fyden content calendar, add images, and schedule them on LinkedIn once you confirm the time slot.
- **Review your engagement.** List and search the comments you left on other creators' posts, browse your custom feeds of creators, and find the people you saved.
- **Share your results.** Generate a stats card as an image to post or paste into a deck.

A Fyden account with an active plan or trial is required.

## What this plugin contains

- **The Fyden MCP server**, declared in `.mcp.json` (and in `.grok-plugin/` for Grok Build): a remote server at `https://mcp.fyden.co`. Nothing is installed or run on your machine.
- **Three skills** in `skills/`, plain instructions that teach the assistant which Fyden tool answers which question:
  - `linkedin-performance`: best posts, period comparisons, best time to post, followers, stats cards.
  - `write-linkedin-post`: write in your voice, save a draft, schedule it once you confirm.
  - `linkedin-engagement`: your comments, your feeds of creators, the people you saved.

## Install

**Claude**: from Claude's connector and plugin directory, search for Fyden. In Claude Code:

```
/plugin marketplace add axelschapmann/fyden-agent
/plugin install fyden@fyden-agent
```

**Grok Build**: this repo carries its own `.grok-plugin/plugin.json` manifest and `.grok-plugin/marketplace.json` catalog, so it can be added as a marketplace source directly.

The first time your assistant uses a Fyden tool, a browser window opens to sign in to Fyden (OAuth). On the consent screen you choose the access level:

- **Read only**: posts, analytics, comments, feeds, saved people and your calendar.
- **Read and draft**: also write and edit drafts. Nothing goes out on LinkedIn.
- **Full access**: also schedule posts on LinkedIn.

You can disconnect at any time in Fyden, under Settings, MCP & API.

## Data this plugin sends and reads

The plugin itself runs no code. Everything goes through the Fyden MCP server at `https://mcp.fyden.co`, over HTTPS, with the OAuth token you granted:

- **What the assistant reads from Fyden**: the LinkedIn data the Fyden Chrome extension synced for your account. Your own published posts and their engagement (impressions, likes, comments, reposts), the comments you left on other people's posts, your custom feeds and the people saved in them, your follower count and gains, and the posts on your Fyden content calendar. Fyden has no access to your LinkedIn inbox or to other people's feeds.
- **What the assistant sends to Fyden**: the arguments of each tool call, such as a search keyword, a date range, the text of a draft, images you attach to a draft, and the time slot of a post you schedule.
- **What Fyden stores**: drafts and their images on your content calendar. Stats cards are saved as images with a public link so you can share them.
- **What reaches LinkedIn**: a post you scheduled, at the time you confirmed, on the LinkedIn account you connected in Fyden. Fyden posts no comments.
- **Legacy Outreach accounts**: Fyden no longer sells its Outreach product. The few accounts that still have it also see campaign tools, which can send LinkedIn invitations and messages through their connected account when they ask for it. Other accounts never see these tools.

Fyden's [privacy policy](https://fyden.co/privacy-policy) and [terms](https://fyden.co/tos) apply.

## Documentation and support

- Documentation: https://fyden.co/documentation/mcp
- Support: axel@fyden.co

## License

MIT, see [LICENSE](LICENSE).
