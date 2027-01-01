# Revert points

## 000000000000. Back to the letter with the Arabic heading, visible before the birthday

That is commit `e478ecd`, tagged `pre-azhead-e478ecd`: the A-to-Z section had the heading «من الألف إلى الياء» and was visible to anyone with the password, before the 3rd.

    git push --force origin pre-azhead-e478ecd:main

## 00000000000. Back to the site before his A-to-Z letter

That is commit `3e160e8`, tagged `pre-az-3e160e8`: the sequence ended with «بقينا بنتكلم من», and there was no A-to-Z section after it.

    git push --force origin pre-az-3e160e8:main

## 0000000000. Back to the site before his greeting went inside the envelope

That is commit `c76c74d`, tagged `pre-greeting-c76c74d`: the greeting card still showed the empty ruled lines.

    git push --force origin pre-greeting-c76c74d:main

## 000000000. Back to the title in the Arabic family

That is commit `7f9fa7d`, tagged `pre-script-7f9fa7d`: the title above his message read "Missed you so much" in the site's Arabic typeface, with no Latin face of its own.

    git push --force origin pre-script-7f9fa7d:main

## 00000000. Back to the site with the earlier title words

That is commit `bc8ae7b`, tagged `pre-title2-bc8ae7b`: the title above his message read "I miss you".

    git push --force origin pre-title2-bc8ae7b:main

## 0000000. Back to the site before the title went above his message

That is commit `cc99a36`, tagged `pre-title-cc99a36`: his message card sat alone, with no "I miss you" above it.

    git push --force origin pre-title-cc99a36:main

## 000000. Back to the site before his own message went into the second card

That is commit `965affa`, tagged `pre-msg-965affa`: the second card was still the empty ruled card.

    git push --force origin pre-msg-965affa:main

## 00000. Back to the site before the page grid photo was swapped

That is commit `6dc2158`, tagged `pre-gridphoto-6dc2158`: the page's own photo grid still showed the tighter crop instead of the new photo.

    git push --force origin pre-gridphoto-6dc2158:main

## 0000. Back to the site before the new photo replaced the duplicate crop

That is commit `d23f8cf`, tagged `pre-photo-d23f8cf`: the deck still had the tighter crop of the same standing photo (5 cards, the fourth photo of that day).

    git push --force origin pre-photo-d23f8cf:main

## 000. Back to the site before the birthday scene and حكايتنا in the pre-birthday path

That is commit `152f601`, tagged `pre-bday-152f601`.

    git push --force origin pre-bday-152f601:main

## 00. Back to the site before the empty slots were cleared

That is commit `8d96999`, tagged `pre-notes-8d96999` (the slots still carried the notes to him).

    git push --force origin pre-notes-8d96999:main

## 0. Back to the site before the pre-birthday order, his new line and the page counter

That is commit `29f5c66`, tagged `pre-flow-29f5c66`.

    git push --force origin pre-flow-29f5c66:main

## 1. Back to the site before the countdown split and the photo slider fix

That is commit `ec92731`, tagged `pre-gate-ec92731`: the sequence for everyone, no envelope/page split, three photos that did not move.

One command:

    git push --force origin pre-gate-ec92731:main

## 2. Back to the site before the opening sequence

That is commit `82cd705`, tagged `pre-sequence-82cd705`: the deep plum page, the closing line, no opening sequence.

    git push --force origin pre-sequence-82cd705:main

## 3. Back to the site before the deep-plum colour change

That is commit `41b089b`, tagged `pre-dark-41b089b`: the light page, before the plum colour and before the closing line.

    git push --force origin pre-dark-41b089b:main

After any revert, the photo files stay in the folder. A reverted page that does not use them is unaffected.
