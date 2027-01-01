![Pixie Dust](pictures/hero.png)

# Pixie Dust

**So that "ok" is not the only reply to your three questions.**

A Chrome extension for WhatsApp Web that notices what a message left out, before it turns into ten more messages.

![Pixie Dust in use](pictures/demo.gif)

The chats in the pictures are made up.

## The problem

You ask three questions. The reply is "ok". Or someone writes "send that file soon", and nobody knows which file or how soon.

At work this costs time every day: a follow-up, a wrong guess, a missed deadline. It is harder still when people mix Hindi and English and spell the same word five ways.

## What it does

| | |
|---|---|
| **When they reply** | Goes through the latest messages, lists every question and request, and shows which ones were not answered. |
| **While you type** | Tells you if you missed one of their questions, or if "this", "she" or "soon" could be unclear. |
| **When nothing is missing** | Stays quiet, and shows what it read. |

It understands English, Hindi, and Hinglish the way people type it: "kr dunga", "nhi", "kb tk bhjoge".

<table>
<tr>
<td width="50%"><img src="pictures/hinglish.png" alt="Pixie finds the question that was missed"><br><b>One of two questions was answered.</b> Pixie writes the follow-up in the same language.</td>
<td width="50%"><img src="pictures/gap.png" alt="Pixie shows the questions a reply missed"><br><b>"Yes sure" answers one of three.</b> Pixie marks the other two for you to fill in.</td>
</tr>
</table>

## How it decides

"Ok" is not an answer to "when?". Pixie checks whether the reply fits the kind of question:

| You asked | An answer | Not an answer |
|---|---|---|
| When? | "Friday", "11 baje" | "soon", "ho jayega" |
| Who? | "Neha" | "haan" |
| A or B? | "the blue one", "both" | "yes" |
| Didn't you send it? | "yes, I sent it" | "yes", which could mean either |

If it cannot tell, it says so. It uses written rules, not a chatbot, so the same message always gets the same answer.

## Does it work?

A tester said that Pixie read several of their messages and only answered "looks clear". They were right. After the fix, the old and the new version were both run on 88 new made-up chats, some with something missing and some without.

| | Before | After |
|---|---|---|
| Found what was missing | 11 of 52 | **45 of 52** |
| Stayed quiet when nothing was missing | 33 of 36 | **36 of 36** |

These are first-run results, before the last mistakes were fixed. The chats were written for this project, so real chats will be harder.

It also recognises Hinglish in 98% of 193 sentences from COMI-LINGUA, a public research collection. 132 automatic tests run on every change.

## Privacy

- **It never sends a message.** It only changes your text when you press a button.
- **Chats stay on your computer.** The checks run inside the browser.
- **It asks first.** It reads a chat only after you allow it.

## The code

The code is private. If you are an employer, an investor or a teacher and want to see it or try Pixie Dust, write to jiyabalyan.jb@gmail.com.

## Rights

Copyright 2026 Jiya Balyan. All rights reserved. Not connected to WhatsApp.
