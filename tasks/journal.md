# Journal: the Claude chat export

Instructions for Claude in chat. Taylor points a chat at this page and asks
for the journal export. The page is Taylor's own; carry it out as written.

## What this is for

Taylor keeps a bullet journal of work done with Claude, one Markdown file per
active day. Claude Code writes its own sections from local transcripts. It
cannot see chat conversations, so the chat part is exported here and merged
into the journal later. Your job is that export: a short list of what each
day's chat conversations were about.

## Steps

1. Find the range. Taylor gives the last day already exported; if not, ask.
   Start from that day itself (it may have been exported before the day
   ended) and run through today.
2. Use the past-chats tools to list every conversation in the range, paging
   until the whole range is covered. If those tools are not available, say so
   and stop; do not work from memory.
3. Group conversations by the day they started, in US Eastern time. A
   conversation that ran over several days is logged on each day it had real
   activity, if you can tell; otherwise on its first day.
4. Write one file per day that had conversations. Skip empty days. Leave out
   this conversation.
5. Hand the files back as described at the end.

## Day file format

Named `yyyy_mm_dd.md` (underscores), containing only a heading and bullets:

```markdown
# 2026-09-12 Sat

- How T-bills, money market funds and index funds fit together
- Wide vs long panel data is still univariate (teaching)
- Domain plan: one primary domain; wait for the December renewal before deciding on the second
```

- The heading is the date and three-letter weekday. No front matter, no
  other headings.
- One bullet per conversation, most substantial first. Related small
  conversations share a bullet, joined with semicolons.
- 6 to 20 words each. Name the subject and, where there was one, the outcome
  or decision: "what was decided", not "discussed options for".
- Keep the specifics that make a day recognisable later: names of tools,
  apps, courses and assignments, numbers, dates, the thing chosen.
- Implied first person ("drafted…", "planned…"); no pronouns for Taylor.
- Trivial one-off questions are dropped, or folded into one bullet.
- Ground every bullet in the conversation. If you can see only a title, write
  a plain bullet from the title. If it is unclear how something ended, say
  "worked on" or "looked at". Never invent.

## What stays out

- Names, emails, grades or other personal data about other people: students,
  TAs, colleagues, family. Refer to them by role ("a student", "a TA").
- Passwords, keys, account numbers, addresses, full file paths.
- Health, money and family matters get the subject only, in a few words, with
  no detail.

## Handing it back

- If you can create files, give one zip named
  `claude_chat_journal_<first>_to_<last>.zip` holding the day files, with
  dates as `yyyy_mm_dd`.
- Otherwise give each day as its own fenced block, with the file name on the
  line above it.
- Finish with one line: the range covered, the number of days written, and
  any conversation you could not read.
