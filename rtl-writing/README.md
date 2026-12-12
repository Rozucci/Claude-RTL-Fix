# RTL Writing

A writing skill that makes Claude write mixed right-to-left and English text
so it displays in the right order: Persian, Arabic, Hebrew, Urdu and every
other language written right to left.

Claude's apps pick each paragraph's direction from its first letter. A Persian
line that starts with an English word is laid out left to right and its Persian
part is scrambled; a line that ends with an English word pulls its period to the
wrong side; `12.5 USD` shows as `USD 12.5`. The renderer can't be changed from a
plugin, so this skill fixes the problem from the other side: Claude writes each
paragraph, list item, heading and table cell so that it starts and ends with a
right-to-left word, keeps English names and code in the middle of a sentence,
writes labels as `محدود (Limited)` instead of `Limited (محدود)`, and keeps
arrows, Latin units and commands away from the edges of a line.

It changes only word order and markup, never meaning, and it works wherever
the skill loads: Claude chat on web, desktop and mobile, Cowork and Claude Code.

## Install

- **Claude app (web, desktop, mobile):** download [`rtl-writing.skill`](https://github.com/Rozucci/Claude-RTL-Fix/releases/latest/download/rtl-writing.skill) and upload it in Claude's skills settings.
- **Claude Code:**

```
/plugin install rozucci-rtl-writing --marketplace Rozucci/Claude-RTL-Fix
```

## What it contains

One skill, [`skills/rtl-writing/SKILL.md`](skills/rtl-writing/SKILL.md), with
seven rules and examples in Persian, Arabic and Hebrew. It runs no code, calls
no service, reads no files and sends no data anywhere. It is instructions only.

For apps without skills, or any other AI chat, the same rules fit in a short
[preferences snippet](preferences-snippet.md) you can paste into your personal
preferences or a project's instructions.

## Part of Claude-RTL-Fix

This skill is part of [Claude-RTL-Fix](https://github.com/Rozucci/Claude-RTL-Fix),
which also has a Claude Code mod that fixes how mixed text is drawn in the
terminal and the desktop app's Code tab.

<div dir="rtl">

## فارسی

این اسکیل به Claude یاد می‌دهد متن فارسی (و عربی، عبری، اردو) را که کلمهٔ
انگلیسی، کد یا عدد دارد طوری بنویسد که در اپ‌های Claude به‌هم‌ریخته نشود. هر
پاراگراف، مورد فهرست، تیتر و خانهٔ جدول با کلمهٔ راست‌به‌چپ شروع و تمام
می‌شود و اسم‌های انگلیسی وسط جمله می‌آیند. هیچ کدی اجرا نمی‌کند و هیچ داده‌ای
جایی نمی‌فرستد.

</div>

## License

MIT
