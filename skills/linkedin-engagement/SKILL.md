---
name: linkedin-engagement
description: "Review the user's LinkedIn engagement with Fyden: the comments they left on other people's posts, their custom feeds of creators and the people they saved. Use when the user asks who they support, what they commented on, or about their feeds and saved people."
---

# LinkedIn engagement with Fyden

Fyden keeps the comments the user left on other people's posts, and the custom feeds of creators they follow closely, with the people saved in them. It has no inbox and no feed of other people's posts.

## Pick the right tool

- Comments the user left, newest first, with the post they commented on (author, headline, text): `list_my_comments`. A keyword or phrase in the user's comments: `search_my_comments`.
- The user's custom feeds: `list_my_feeds`. The people in one feed: `get_feed_people`.
- Find someone the user saved, by name or headline: `search_saved_people`.
- Workspace members, and who shares their stats: `list_workspace_members`.

## How to answer

1. If results look empty, or it is unclear whose data this is, call `get_connection_info` first.
2. Group what you find in a way the user can act on: who they engage with most, the creators they have not commented on lately, the topics they keep coming back to.
3. When a result carries a LinkedIn `url`, cite it.
4. On a workspace connection, say whose comments or feeds you are reading.
