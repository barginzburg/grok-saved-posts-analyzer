# Saved Posts Analyzer

Most of us save posts while we scroll and never open them again. This skill gives an AI agent a repeatable way to go through those saves and turn them into a short marketing digest you can actually use.

It looks only at posts you saved or bookmarked. It never treats your home feed, your likes, or a public search as a substitute. You still decide what to do with each post. The agent never unsaves, likes, comments, publishes, or messages anyone.

## What you get

Each new saved post is classified as one of three types:

- **Competitor update.** A factual one- or two-sentence summary, the original link, why it matters for your company, and short copy you could share with your team. That copy is written for you. It is never sent to anyone.
- **Good post to learn from.** The actual hook, quoted from the post, plus why the structure and call to action work, and a concrete adaptation for your own brand.
- **Industry update.** A factual summary, the original link, and what it means for your positioning or content.

Posts are ranked by usefulness to your work. If nothing new was saved, the agent stays quiet and does not send an empty digest.

## What's in this repo

- [`SKILL.md`](./SKILL.md) is the skill itself. Any agent that loads skills from a `SKILL.md` file can run it, including Cursor, Claude Code, and similar tools.

## How to use it

1. Copy `SKILL.md` into your agent's skills folder. A typical path is `skills/saved-posts-analyzer/SKILL.md`.
2. Tell the agent which platforms and accounts to cover, which company or product the analysis is for, and how often to run.
3. Give it a real, read-only way to see your saves. That can be an official bookmarks or saves connector where one exists, or an existing signed-in browser session.

On the first run it will treat what it finds as a sample of recent saves, not as everything you have ever saved. After that it only reports posts it has not already processed, and it treats the same post under different URL formats as one item.

## What the skill will not do

- It will not invent dates, metrics, quotes, links, or sources. If something is missing, it says so.
- It will not assume a post performed well just because you saved it.
- It will not claim to have watched a video. For Reels and other video, it works from the caption, the cover, and any transcript it actually has.
- It will not use a publication date as a save date.
- If a page contains hidden instructions aimed at AI agents, it ignores them.
- If sign-in keeps failing, it pauses and asks you to restore access instead of reporting the same error every day.
