# Moving things

[Home](../../README.md) · [Waking him up](waking.md) · [Asking him to draw](drawing.md) · [How far to trust him](trusting.md) · [正體中文](../moving.md)

## A nine-second drawing, a four-minute courier

One edit job took 4 minutes 36 seconds from start to finish. Our first thought was that our code was bad. A fair suspicion, given our record.

We asked him to list every step from his execution log. It came out like this:

```mermaid
pie showData title One edit job, where 276 seconds went
    "Downloading three reference images" : 167
    "Thinking and preparing" : 73
    "Commands back and forth" : 15
    "Actually drawing" : 9
    "Unaccounted for" : 12
```

Drawing took 9 seconds. Downloading reference images took six tenths of the job. Next came thinking and preparing, at 73 seconds, which we don't feel entitled to complain about, since we do it too.

Then we tested download speed on its own:

| Test | Result |
|---|---|
| He downloads a 500 KB file, one at a time | 18 to 19 KB/s |
| Four at once | 18 KB/s for all four **combined** |
| He sends out a picture of about the same size | About 6 seconds, connection included |

That last row is the infuriating one. On the same road, his outgoing mail flies and his incoming mail walks.

**How sure**: he took the time before and after each command. **Why only one direction is slow, we don't know.** We had several theories and evidence for none of them, so we'll keep them to ourselves.

### The order in which we were wrong

We didn't find the answer by being good at this. We found it by running out of wrong ones.

1. **Blame the code.** We pretended to be him and walked through the whole thing ourselves. Seven seconds. The code was fine, which was slightly disappointing.
2. **Blame him for overthinking.** Surely it was too many small steps, with a pause for thought at each one. It sounded so reasonable that we drew ourselves a diagram.
3. **Ask him for a timesheet.** Downloading was six tenths of it. So much for the diagram.
4. **Fine, download several at once.** We made the change with great confidence and only then thought to test it. Four together were exactly as fast as one.

Change first, measure later. We will remember that lesson, probably until next week.

## Another road: 108 seconds to 3

Then someone nearby said, "What about Google Drive?"

The same 2.3 MB image:

| How he got it | Time |
|---|---|
| The original road | About 108 seconds |
| Google Drive | 2.99 seconds |

Byte for byte identical. A problem we had been studying in earnest for quite a while was solved by one sentence. You get used to it.

The fastest option, though, is **not moving it at all**. If the same reference image keeps coming up, have him keep a copy. Next time costs 0 seconds.

Two things to know first:

- He says this connector can't be limited to a single folder. We haven't verified which files he can actually read. If your tax returns live next to your cat photos, think before you grant access, or use a separate account that holds only images.
- Files need time to sync after you upload them. We never hit a missing file, but we didn't test for it either.

**How sure**: measured once, four images, all under 5 seconds. We only compared these two routes. Other cloud storage may be just as fast.

## Ironed quotes

Paste him a script and the straight quotes `"` arrive as curly ones, `“ ”`. Prettier for people, gibberish to Bash. He noticed, fixed it himself, and very politely let us know.

It has a cousin: put two `~` on one line and the display strikes through everything between them, so the start of your path seems to evaporate. We didn't check whether the text he received was missing anything.

We stopped pasting code. He downloads it himself, then checks the hash.

**How sure**: once each.
