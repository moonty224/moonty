# Revert points

## 1. Back to the site as it was before the opening sequence

That is commit `82cd705`, tagged `pre-sequence-82cd705`: the deep plum page, the closing line, no opening sequence.

To put the site back exactly as it was, one command:

    git push --force origin pre-sequence-82cd705:main

That restores `index.html` and `core.bin` byte for byte to the page as it was before the sequence was added.

## 2. Back to the site before the deep-plum colour change

That is commit `41b089b`, tagged `pre-dark-41b089b`: the light page, before the plum colour and before the closing line.

    git push --force origin pre-dark-41b089b:main

After either revert, `p1.jpg`, `p2.jpg` and `p5.jpg` stay in the folder. The reverted page does not use them, so they are harmless.
