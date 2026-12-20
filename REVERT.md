# Revert point

The site as it was before the deep-plum change is commit `41b089b`, also tagged `pre-dark-41b089b`.

To put the site back exactly as it was, one command:

    git push --force origin pre-dark-41b089b:main

That restores `index.html` and `core.bin` byte for byte to the state before the change.
