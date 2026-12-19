# Epoch Fail

A retro adventure-style learning game about how AI systems are built, secured and deployed.

You play the new junior AI developer at radicality.ai (a fictional company). Your job is to take a frontier language model from raw data to an enterprise rollout on ServiceNow, one decision at a time, while Chief Hardcastle barks at you and may or may not fire you.

The game started as interview preparation. Every decision teaches a term or an idea, wrong answers explain why they are wrong, and some mistakes only come back to bite several acts later.

## Play

**[Play it in your browser](https://edwardravn.github.io/epoch-fail/)**

Or download `epoch-fail.html` and open it in a web browser. That one file is the whole game.

- It works offline. The game makes no network requests, and nothing is sent anywhere.
- Your best scores and the cards you miss are saved in that browser's local storage only.
- Keyboard: the arrow keys select, Enter presses the selection, the number keys pick an option, and H opens the help file.

## What is in it

- **Seven acts:** data, feature preparation (classic machine learning), pretraining, post-training, a safety review (bias, jailbreaks and misuse for hacking), deployment, and an enterprise rollout on ServiceNow.
- **90 decision scenarios.** A full run asks 40 of them and a short run asks 20, chosen with a lean toward what you have missed or not seen.
- **Delayed consequences.** Thirteen decisions get no verdict when you make them. The outcome arrives later, and for some it depends on which wrong choice you made.
- **A help file for every decision,** with plain-language definitions of the terms in play and an optional hint.
- **A "How it works" explanation after every verdict.**
- **A glossary of 249 terms and 127 flashcards,** with a review deck for the ones you miss.
- **Practice mode** for drilling a single act with no risk of being fired.

## Files

| File | What it is |
|---|---|
| `epoch-fail.html` | The game. One self-contained file with no outside resources. |
| `index.html` | The start page for GitHub Pages, with a link to the game. |
| `title.png`, `social.png` | The title scene, used on the start page and as the preview image when the link is shared. |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are. |

## How current it is

The content reflects late 2026. ServiceNow product names follow the Brazil release, and the OWASP Top 10 for LLM Applications is the August 2026 edition. Products and standards keep changing, so check anything you plan to rely on. This is a study aid, not professional advice.

## How it was made

Epoch Fail was built with AI assistance. The author set the design, the content and the revisions, and Anthropic's Claude generated the code, the text and the pixel art.

## Fiction and trademarks

The company in the story, its customer Brightwater Mutual and every character are invented. ServiceNow and the other product, company and standard names that appear belong to their owners and are used only to describe them. This project is not affiliated with or endorsed by any of them.

## Licenses

This project uses two licenses.

| Part | License | File |
|---|---|---|
| Code: the HTML structure, the CSS and the JavaScript, including the drawing routines | MIT License | [LICENSE](LICENSE) |
| Content: scenario and question text, answer options, explanations, lessons, glossary, flashcards, story and dialogue, and the pixel art the code draws | Creative Commons Attribution 4.0 International (CC BY 4.0) | [LICENSE-CONTENT.md](LICENSE-CONTENT.md) |

`epoch-fail.html` holds both. If you copy or adapt the whole file, keep the notice at the top of it and give credit, for example:

> "Epoch Fail" by e.ravn@pseudonymic.com, licensed under CC BY 4.0.

The licenses apply to the extent that copyright exists in the material. They grant no rights in the names and trademarks mentioned above.

Copyright © 2026 e.ravn@pseudonymic.com
