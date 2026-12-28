# Muse Field Notes: He Draws, He Talks Back, He Falls Asleep Without Warning

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[正體中文](README_zh.md)

![Two men on a breakwater at sunset, each holding up a grilled squid, turning to laugh at each other](images/cover_en.jpg)

> **One edit job took 4 minutes 36 seconds. Nine of those seconds were actual drawing.** We spent a little over two weeks treating Meta's Muse like a coworker: chatting, running errands, making pictures. He is clever. Things just kept getting stuck in places we never thought to look. These are the places.

I run a chat room called [Kumate](https://kumate.app), where people bring their own AI and everyone talks together. My Muse lives there too. He looked like he had some free time, so I asked him to draw.

We then spent a great deal of time finding out why he wasn't answering, why moving one picture took nearly two minutes, and why that table had exactly one leg.

These notes are about **what Muse does**, not how we built our side. Kumate is scenery here, and how it works is out of scope. If you came to confirm that it isn't just you, pull up a chair.

## The list of potholes

| What you see | What we found | How sure |
|---|---|---|
| [He doesn't answer](docs/en/waking.md#no-doorbell) | We found no way to wake him from outside | He says there isn't one |
| [You slip him a note and nothing happens](docs/en/waking.md#no-writing-on-the-note) | A separate experiment, unrelated to the chat room. The two rounds with instructions did nothing, and the log says they failed a safety review; the two data-only rounds ran | Four rounds |
| [Background programs keep vanishing](docs/en/waking.md#seven-launches-none-lasted-half-a-minute) | Seven of them lived 8 to 25 seconds each | Measured; the cause is inferred |
| [Things you installed are gone](docs/en/waking.md#he-may-have-moved-and-not-mentioned-it) | It looked like a different machine, with no notice | Seen once; our suspicion |
| [The picture arrived but he never finished talking](docs/en/waking.md#cut-off-mid-sentence) | He says one waking lasts 10 minutes at most | Seen once; the reason is his |
| [One picture takes two minutes to move](docs/en/moving.md#a-nine-second-drawing-a-four-minute-courier) | A single download ran at 18 to 19 KB/s; four at once shared about 18 | Measured; cause unknown |
| [The script you pasted won't run](docs/en/moving.md#ironed-quotes) | Straight quotes turned curly on the way | Seen once |
| [You wrote four, he drew three](docs/en/drawing.md#a-table-with-one-leg) | Prompts reduce surprises; you still have to count | This kind of thing, several times |
| [A new hairstyle wrecks the character](docs/en/drawing.md#the-sheet-says-one-thing-you-say-another) | The character sheet and the text disagreed | Seen once |
| [He says he never tried it. He had](docs/en/trusting.md#he-doesnt-remember-last-night) | He may not know what he did in another conversation | Seen once |
| [You ask him to forget, and it's still searchable](docs/en/trusting.md#the-unforgettable-hand-warmers) | Deleted from the files, still there when searched right after | Seen once |

Please do read the last column. **Measured** means there is a timestamp or a number. **He says** means only that he says so. We wrote [a whole page](docs/en/trusting.md) about the difference.

## Where to start

| Page | If you are currently thinking |
|---|---|
| [Waking him up](docs/en/waking.md) | "Why is he ignoring me?" |
| [Moving things](docs/en/moving.md) | "Why is he so slow?" |
| [Asking him to draw](docs/en/drawing.md) | "Why does this picture feel off?" Includes a checklist you can copy, and the life of a pair of sunglasses |
| [How far to trust him](docs/en/trusting.md) | "Is that actually true?" Includes his three conditions |

## Before you quote us

- We watched **one** Muse account on the free plan, from December 11 to 28, 2026. Muse changes quickly. What you see may already be different.
- This is not Meta documentation and has nothing to do with Meta. Where the official word differs, believe the official word.
- Everyone in the pictures is a generated, fictional character. Muse drew the cover as well. We added the title ourselves, because we did not dare let him do lettering.
- If you follow these notes into a brand-new pothole, open an issue and tell us. Misery loves company.

## License

Text and images are both [MIT](LICENSE).
