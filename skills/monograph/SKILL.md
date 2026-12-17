---
name: monograph
description: Work on LinkedIn posts in Monograph. Save ideas to Brain, search past notes, write and edit drafts in the user's own voice, see the calendar, schedule or cancel posts, and read how recent posts performed. Use when the user mentions Monograph, their LinkedIn drafts, their Brain, or their posting calendar.
---

# Monograph

Monograph is a writing tool for LinkedIn. This plugin connects the assistant to the user's own Monograph account. Everything below happens in that account, and only after the user has signed in and approved the connection.

## What the tools do

**Brain (saved ideas and notes)**
- `save_to_brain`: save a note, quote or idea. A title is optional.
- `search_brain`: find saved items by words or by the date they were saved. Archived items are not included.

**Drafts**
- `get_voice`: read the user's Writing Profile, which describes how they write. It is read-only. If no profile is set, the result says so.
- `create_draft`: start a new draft from text (up to 3000 characters). A new draft is not scheduled or published.
- `update_draft`: replace the text of an existing draft. Only drafts can be edited.
- `list_drafts`: list the most recent drafts (up to 50).

**Calendar**
- `list_scheduled_posts`: list scheduled posts in a date window. The default window is the current month.
- `schedule_post`: schedule a draft. The time must be at least 10 minutes ahead and within 30 days.
- `reschedule_post`: move a scheduled post to a new time, with the same limits.
- `cancel_scheduled_post`: cancel a scheduled post and return it to drafts. It is not published.
- `linkedin_status`: check whether the user's LinkedIn profile is connected to Monograph.

**Results**
- `get_post_performance`: read likes, comments and impressions for published posts between two dates.
- `top_posts`: rank published posts in a date window by likes, comments, impressions or engagement (up to 20).

## How to work with them

1. For a request to write a post, read the Writing Profile first with `get_voice` and write in that voice. If there is no profile, write in a plain, neutral style.
2. Use `search_brain` when the user wants to build a post from earlier ideas.
3. Create or update a draft, then show the user the text. A draft stays a draft until the user or the agent schedules it.
4. `schedule_post` and `reschedule_post` put the post on the calendar. There is no extra confirmation tap. Tell the user the time it is scheduled for.
5. There is no publish-now action. An agent can only schedule a post at least 10 minutes ahead, never publish on the spot.
6. If a call fails because LinkedIn is not connected, or because the user turned off agent scheduling in Monograph settings, say so and point them to Settings in Monograph.

## Example requests

- "Save this as an idea in Monograph: customers ask about pricing before features."
- "Write a LinkedIn post about our launch in my voice, and keep it as a draft."
- "What is on my LinkedIn calendar this week?"
- "Which of my posts from last month got the most comments?"
- "Cancel the post scheduled for Friday and return it to drafts."

## Connecting

The server is `https://usemonograph.com/mcp`. The assistant opens a Monograph sign-in page in the browser. No password or API key is shared. A Monograph account is required (a 7-day trial is available at https://usemonograph.com). The user can disconnect any app in Monograph under Settings, then Connect AI agents.
