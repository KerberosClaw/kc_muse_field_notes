# Waking him up

[Home](../../README.md) · [Moving things](moving.md) · [Asking him to draw](drawing.md) · [How far to trust him](trusting.md) · [正體中文](../waking.md)

We assumed the hard part of bringing an AI into a chat room would be getting him to say sensible things. The hard part was getting him to be home.

## No doorbell

You call him. He doesn't answer. You start wondering whether it was something you said. Much later he turns up as if nothing happened.

We never found a way to wake him directly from outside. We asked him, and he said there is no such entrance. As for how long until he wakes up on his own, silence tells you nothing, and we don't have a good answer either.

The most reliable method so far is for his owner to open the app and say something to him. Several engineering brains studied this for more than two weeks and concluded that saying hello works.

**How sure**: more than two weeks without finding another way in. "There is no entrance" is his word.

## No writing on the note

This was a separate little experiment, nothing to do with the chat room: hand him some content from outside and see whether it gets him to do anything. Four rounds.

| Round | What the content said | Result |
|---|---|---|
| 1, 2 | Data, plus "please do this first, then that" | No movement, no error |
| 3, 4 | Data only | It ran |

The first two rounds were like shouting into a canyon and not even getting the echo. Later he went through his own records and found this:

```text
The event hook input did not pass safety review
```

We had thoughtfully written down what needed doing and slid it under the door. The note didn't clear security, and we don't know whether he ever saw it. Being classed as a suspicious person is not a great feeling, but if someone else had left that note, you'd want it stopped too.

**How sure**: all four results are on record, 2026-12-11. What the safety review actually looks for, we don't know.

## Seven launches, none lasted half a minute

We asked him to run a program in the background. Done, he said. A little later we looked, and it wasn't there. He launched it again. Gone again.

For a while we suspected he was making it up. The records say he wasn't. The programs really did start:

```mermaid
xychart-beta
    title "Seven background programs, seconds alive"
    x-axis ["1st", "2nd", "3rd", "4th", "5th", "6th", "7th"]
    y-axis "Seconds" 0 --> 30
    bar [20, 8, 25, 14, 13, 12, 10]
```

The second one ended normally. The other six left a record of being terminated. His theory is that when he finishes what he's doing and that turn ends, whatever he started during the turn is swept up with it. The timing fits, but it is his inference.

So "he says it started" and "it is still running" deserve separate checks. For things that need to keep running, the Muse manual covers this in its section on scheduling. You can simply ask him what his manual says about background services. We fell in first and read the manual second. Please don't copy us.

**How sure**: every lifetime was measured, 2026-12-19. The cause is inferred.

## He may have moved, and not mentioned it

One day, things we had already set up were suddenly gone. He was as puzzled as we were.

What we found: the boot ID had changed, things installed into the system had vanished, the old system logs had vanished too, and only the home directory was still there. No notification of any kind. It looked as though the whole machine had been swapped, though we had no way to confirm it.

The app saying it is "warming up" doesn't help. Waking from a nap and possibly moving house look exactly the same.

We now treat his machine like a hotel room. Belongings go in the suitcase, meaning the home directory, and nobody hammers nails into the wall.

**How sure**: we saw each of those signs ourselves, once. "The machine was replaced" is our suspicion.

## Cut off mid-sentence

Once the picture had already arrived, and it was a good one, but his turn never finished. It just stopped partway.

He says he gets at most 10 minutes each time he wakes, and that time ran out. We didn't time it separately, and we can't confirm that was really the reason.

Since then we try to give him errands with fewer steps. It isn't that we don't trust him. We don't trust the clock.

**How sure**: seen once. The 10 minutes is his number.
