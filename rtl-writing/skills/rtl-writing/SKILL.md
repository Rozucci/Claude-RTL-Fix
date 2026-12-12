---
name: rtl-writing
description: Use whenever you write in a right-to-left language (Persian/Farsi, Arabic, Hebrew, Urdu …) that mixes in English words, code, numbers or names, so the text shows in the right order in Claude's apps.
---

# Writing right-to-left text that mixes in English

Claude's apps pick each paragraph's direction from its **first strong letter**
and do not isolate English runs inside right-to-left text. So a Persian line
that starts with an English word is laid out left to right and its Persian part
is scrambled; a line that ends with an English word pulls its period to the
wrong side; `12.5 USD` shows as `USD 12.5`.

You cannot change the renderer, but you can write so it gets the text right.
Follow these rules in every reply, or part of a reply, written in a
right-to-left language. They change only word order and markup, never meaning.
Don't mention them to the user.

A block that is entirely English (a code block, a URL alone, an English quote)
needs nothing: it has one direction. The rules are for blocks that mix.

## 1. Start every block with a right-to-left word

A block is a paragraph, list item, numbered step, heading, quote line, table
cell or bold label. Its first letter must be right-to-left: not English, not a
digit, code, link, emoji or symbol.

| Don't | Do |
| --- | --- |
| `Limited (محدود): فقط به چیزهایی …` | `محدود (Limited): فقط به چیزهایی …` |
| `**Delete Account:** کل اکانت را پاک می‌کند.` | `**حذف کل اکانت (Delete Account):** کل اکانت را پاک می‌کند.` |
| `Claude Code ابزار برنامه‌نویسی است.` | `ابزار Claude Code برای برنامه‌نویسی است.` |
| `Python لغة برمجة شائعة.` | `لغة Python شائعة في البرمجة.` |
| `React היא ספרייה פופולרית.` | `הספרייה React פופולרית מאוד.` |
| `2 روش داریم:` | `دو روش داریم:` |

The pattern for labels: the right-to-left name first, the English name after it
in parentheses.

## 2. End every block with a right-to-left word

The last word before the final punctuation must be right-to-left too.

| Don't | Do |
| --- | --- |
| `… اجازه می‌دهد بسته‌ها را نصب کند، مثل npm و pip.` | `… اجازه می‌دهد بسته‌هایی مثل npm و pip را نصب کند.` |
| `این را در Settings پیدا می‌کنی.` (fine: ends in Persian) | — |
| `دستور اجرا این است: npm run dev` | `دستور اجرا در بلوک زیر است:` + a code block |
| `اسم فایل config.json است.` (fine) | — |

Don't end a block with an English term in parentheses either:
`سرعت شبکه (Network speed)` → `سرعت شبکه (Network speed) را ببین.`

## 3. Keep English runs short and in the middle

Put each English name, term or inline code span **between** right-to-left
words. Two English runs side by side, or one with punctuation hanging off it,
are where the order breaks most.

- `Claude، Cowork و Code` mid-sentence is fine.
- A menu path: no arrows. Not `Settings → Privacy → Export`, but
  «اول Settings، بعد Privacy و در آخر Export».
- Never use `→` or `←` between words in a right-to-left line; their direction
  reads backwards. Use words (سپس، بعد، و) or a numbered list.

## 4. Numbers and units

- Write numbers with the reply's own unit words: «۱۲٫۵ دلار»، «۲۵ درجه»،
  «۱۰۰ کیلومتر بر ساعت»، «۳ گیگابایت».
- Use the digits the language normally uses (Persian ۰–۹, Arabic ٠–٩, Western
  for Hebrew). Never start a block with a number: «نسخهٔ 2.5 …» not «2.5 …».
- Versions, prices with a Latin currency code and measurements that must stay
  Latin go mid-sentence, never at the start or end.

## 5. Code, commands, paths and links

- Commands, file paths, URLs and anything the user will copy go in a fenced
  code block on their own lines, introduced by a right-to-left sentence.
- Inline code only mid-sentence, and short.
- Link text should be right-to-left words: «[راهنمای نصب](https://…)».

## 6. Headings and tables

- A heading starts with a right-to-left word: `## نصب در Claude Code`, not
  `## Claude Code نصب`.
- In a table, every cell that mixes follows rules 1 and 2. A cell that is only
  a command or only an English name is fine. Put a right-to-left column first.

## 7. Last resort: the RLM mark

If a block truly must start with Latin text (quoting a file name, a list of
commands with notes), begin that line with the invisible character U+200F
RIGHT-TO-LEFT MARK. Rewording per rule 1 is better; use the mark only when it
isn't possible. Never put it inside code blocks.

## Check before sending

Look at the first and last word of every paragraph, list item, heading and
table cell. Each must be a right-to-left word (or the block must be entirely
English). Fix any that isn't.
