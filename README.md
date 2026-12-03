# seen ✓✓ he's judging this too

A group chat name for the one chat where the other member scores everything you send. Even this name. Especially this name.

[![make.fun · u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39](https://make.fun/badge/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39.svg)](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39?utm_source=github&utm_medium=readme&utm_campaign=u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)
[![rank](https://make.fun/badge/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/khaliefk/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/rank.svg)](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)
[![reward](https://make.fun/badge/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/khaliefk/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/reward.svg)](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39?utm_source=github&utm_medium=readme&utm_campaign=u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)

## The entry

> seen ✓✓ he's judging this too

## Why this name

Two blue ticks. That tiny moment every chat has: your message landed, they read it, and now you wait.

Here the wait has a twist. The reader on the other side grades contest entries for a living. So the ticks mean more than "read". They mean your words are in the pile, getting weighed against someone else's words.

And the name turns on itself. Pick this title for the chat, and the judge still has to read it, compare it, and score it. The joke lands because the name is true while you read it: he really is judging this too.

Short enough to sit at the top of a chat window. Plain enough to sound like a title a person would actually set, then forget about until the next verdict drops.

## Run it

```
python3 main.py
```

The script writes the entry to `/output/entry.txt`. When that folder is not writable, it falls back to `entry.txt` in the current directory. Either way it prints the path, the text, and the character count so you can check the output at a glance.

## The gate

The scorer accepts UTF-8 text from 1 to 140 characters, with at least one non-space character. This entry uses 29 characters, so it sits well inside the limit. The double tick counts as one character each in Python's `len()`, even though each tick takes three bytes in UTF-8. The script asserts the length before writing, so an overlong edit fails loudly instead of shipping a dead entry.

## Files

`main.py` holds the entry and the write logic. `LICENSE` carries the MIT terms. This file explains the joke, which the entry itself never needs.
