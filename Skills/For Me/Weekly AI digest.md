# Weekly AI Digest

## What this does
Sends me a weekly email with the most relevant AI update, how it connects to what I'm actually working on, and one thing to try. Runs automatically every week.

## Where to pull context from
- /Newsletter Ideas/ — 5 most recent drafts in progress
- /Projects/ — list of active project names
- /Daily Notes/ — last 3 days of notes
- /My Product Ideas.md — current business ideas

## Instructions
1. Research AI product updates from the past week (new launches, features, model releases — not trends or predictions)
2. Pick the single most relevant update for my work
3. Write three sections:
   - **This Week in AI** — what happened, 1-2 sentences
   - **How This Connects to Your Work** — connect it to something specific I'm working on. Reference my actual projects, newsletter ideas, or recent notes. No generic advice.
   - **One Thing to Try** — a specific prompt or technique I could use this week, with an example I can paste
4. If nothing relevant happened this week, say so. Don't invent relevance.

## Tone
Direct, concise, practical. Like a smart colleague who reads the news so I don't have to.

## How to evaluate the output
- Does the "connects" section reference something I'm actually working on?
- Would I forward this to someone?
- Is the "one thing to try" specific enough to paste and use?

---

# What this looks like in code

The skill file above is the same thing as the Python automation below. Same structure — just a different tool running it.

```python
# WHERE TO PULL CONTEXT FROM
# The code reads these folders before generating the email:

ideas_dir  = "~/obsidian/content/newsletter/ideas/"   # 5 most recent drafts
projects   = "~/obsidian/projects/"                     # active project names
notes      = "~/obsidian/admin/schedule/"               # last 3 daily notes
ideas_file = "~/obsidian/My Product Ideas.md"           # business ideas


# INSTRUCTIONS
# This is the prompt that generates the email:

prompt = """
Pick the single most important AI update from this week —
the one that matters most to Hilary's work.
Write it in 1-2 sentences.

Write 1-2 short paragraphs connecting that update to something
specific she's actually working on. Be concrete — reference her
real projects and newsletter ideas, not generic advice.

One specific, actionable prompt or technique she could try this
week. Include an example prompt in quotes she could paste.

If nothing relevant happened, say so honestly.
"""


# TRIGGER
# Runs automatically every week via a scheduled script.
# The script researches AI news, reads the context folders,
# passes both to the prompt above, and emails the result.
```

The skill file and the code do the same thing:
- **Context** = which folders to read
- **Instructions** = what to produce and how
- **Trigger** = when it runs (weekly, automatically)

The only difference is the tool. The skill file works with Claude in a browser. The code works with Claude's API and sends the result as an email. Same instructions, same context — different delivery.
