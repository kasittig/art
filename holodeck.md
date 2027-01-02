---
permalink: /holodeck/
title: "The Holodeck"
description: "One letter. Two Catherines. A playable rehearsal for Sparklepony Express."
---

[Back to the portfolio]({{ '/' | relative_url }}#holodeck)

# The Holodeck

A letter is addressed to Catherine. You call out, “Who’s Catherine?” Two people answer.

Where does it go?

**[Play Where Does It Go?]({{ '/holodeck/play.html' | relative_url }}#CATHERINE)**

You’re a volunteer carrier for [Sparklepony Express]({{ '/sparklepony-express.html' | relative_url }}). Type `read addressed papergram` and press Enter. Try `help` if you get stuck. You can start over whenever you like. The story runs in your browser without an account.

[Open the player]({{ '/holodeck/play.html' | relative_url }}) and choose **New Journey** to carry the same papergram through lessons 0001–0003. Choose **Resume** to pick up where you left off in this browser. The links below start individual lessons and leave your saved journey alone.

## Lesson 0001 · Hello World

**[Play Hello World]({{ '/holodeck/play.html' | relative_url }}#HELLO-WORLD)**

Take a papergram and write a message to yourself. Try `take papergram`, then `write Hello World! on papergram`. Write again and your first words stay on the page. What happens if you turn it over, put it in the postbox and take it back out?

Type `moves` for ideas. To practice with just the postbox, start with [Lesson 0000]({{ '/holodeck/play.html' | relative_url }}#0000).

## Lesson 0002 · Addressing

[Play Addressing]({{ '/holodeck/play.html' | relative_url }}#ADDRESS). Try `take papergram`, then `address papergram to Alice Smith`. Turn it over and see which side carries the address.

## Lesson 0003 · Sending Your Papergram

[Start Sending Your Papergram]({{ '/holodeck/play.html' | relative_url }}#SEND). The Computer Postmate starts with one blank papergram. The Human Postmate keeps the addressed card from Lesson 0002. How will you know when the message has arrived?

## Lesson 0004 · Delivering Your Papergram

**[Play Delivering Your Papergram]({{ '/holodeck/play.html' | relative_url }}#0004)**

A stamped papergram is waiting in the postbox. Try `take papergram from postbox`, then `read papergram`. Both Catherines are teachers. What could you ask them to find out who should get the note?

## A rehearsal for a real post office

The Holodeck lets me try out the rules of a participatory artwork before I set up the tables. I write the objects and rules in Inform 7, a language for interactive fiction. Then I can play the part of a visitor, watch an agent try its own ideas, or ask a program to check the results of hundreds of moves.

What clues did the sender leave? Try asking each Catherine about something mentioned in the letter.

## Which standards does it use?

The postal story implements parts of CHN RFCs 1–3. They describe what makes a papergram header valid, how carriers forward packets and how people resolve addresses.

[Read the RFCs for this build (PDF)](https://github.com/kasittig/holodeck/releases/download/2027-01-02/proceedings.pdf) · [Release log and implementation notes](https://github.com/kasittig/holodeck/releases)

## Try the toolkit

[Download The Holodeck (ZIP)]({{ '/holodeck/holodeck.zip' | relative_url }}) · [Source and instructions on GitHub](https://github.com/kasittig/holodeck)

The download includes the offline game, Inform 7 source and tools for macOS. Open `play.html` to play offline. The optional watch mode sends the fictional play transcript to Codex using your own account and saves each run in `transcripts/`. The browser game doesn’t use Codex.

The original toolkit and example stories are available under the [MIT License](https://github.com/kasittig/holodeck/blob/main/LICENSE).
