---
name: write-linkedin-post
description: "Write a LinkedIn post in the user's own voice with Fyden, save it as a draft on their Fyden content calendar, and schedule it once they confirm. Use when the user asks to write, draft, repurpose, edit or schedule a LinkedIn post."
---

# Write and schedule a LinkedIn post with Fyden

## Write in the user's voice

1. Call `summarize_my_voice` before drafting anything. It describes how the user writes from their recent posts. In a workspace, pass `member` to write in a teammate's or client's voice.
2. Looking for an idea or an angle:
   - `find_unused_hooks`: strong opening lines the user has not reused.
   - `get_posts_one_year_ago`: what they posted a year ago, to repurpose.
   - `get_top_posts_by_keyword` or `search_my_posts`: what already worked on the topic.
3. Draft the post, show it to the user, and adjust it with them.

## Save it on the content calendar

- `create_post_draft` saves the post as a draft. It changes nothing on LinkedIn.
- Images the user shared in the conversation go on the draft through `images`, public links through `image_urls`. A file on the user's computer goes through `get_image_upload_url` when you can run a shell command.
- `update_post_draft` edits a draft. `list_my_scheduled_posts` shows what is planned and what went out, `get_scheduled_post` reads one post in full.

## Schedule it

- `schedule_post` makes Fyden publish the post on LinkedIn at the chosen time. Before calling it, confirm the slot (in the user's timezone) and the LinkedIn account it goes out on. Never schedule a post the user did not ask to schedule.
- In a workspace, `publish_as` puts the post on another member's LinkedIn account. `list_workspace_members` says whose account can publish.
- Scheduling needs a LinkedIn account connected in Fyden. If the error `code` is `account_missing`, `token_expired` or `paid_plan_required`, tell the user what is missing.
- `unschedule_post` puts a scheduled post back to draft before its slot.
- Fyden posts no first comment, and LinkedIn shows no link preview card for its posts: never promise either.
