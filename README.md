# “wyd” Contains Less Than One Bit: An Information-Theoretic Analysis of the Minimum-Effort Protocol, with a Proof That an Infinitely Long Dry Conversation Conveys Exactly One Bit

**Jimmy Edgar** · @jimmyedgar · Working paper, 2026

📄 **[Read the paper (PDF)](wyd.pdf)**

> someone wrote a research paper proving "wyd" contains less than one bit of information 😭😭😭😭😭

## Abstract

The opening “wyd” and its canonical reply “nm hbu” form the most widely deployed protocol in modern courtship. We give it the Shannon analysis it never asked for. A dry texter is an erasure channel: with probability $\varepsilon$ they say what they are doing, and otherwise they send an evasive string that is independent of the truth. The capacity is $\varepsilon\log_2 M$ bits per message, which at the calibrated $\varepsilon=1/20$ and $M=16$ activities is $0.2$ bits. Because honesty decays as the conversation dries out, every finite “wyd” conversation conveys less than one bit, and an infinitely long one conveys exactly one. Of the 2.17 bits of entropy in a typical reply, 91% is noise. The text “wyd” carries zero bits about the sender's intent; its timestamp carries 0.22. The probability that you ever find out what they are doing is 22%.

## Build

The paper is a single LaTeX file. Compile it with [Tectonic](https://tectonic-typesetting.github.io):

```bash
tectonic wyd.tex
```

This is satire. The math is real.
