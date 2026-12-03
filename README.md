# Pilot Flashcards

An Anki-style study site for 366 pilot knowledge flashcards. It is plain HTML, CSS and JavaScript, so there is nothing to install or build.

## Put it on GitHub Pages

1. Create a new repository on GitHub.
2. Upload every file in this folder to the root of the repository: `index.html`, `cards.js`, `sw.js`, `manifest.webmanifest`, the three `.png` icons, and `README.md`.
3. Open **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then save.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Put it on your phone

1. Open the site address in your phone's browser.
2. iPhone (Safari): Share, then **Add to Home Screen**. Android (Chrome): menu, then **Install app** or **Add to Home screen**.
3. It opens full screen like an app and keeps working without a connection. Images still need internet.

## How studying works

Tap the card (or press Space) to see the answer, then rate it:

| Button | Key | What happens |
| --- | --- | --- |
| Missed it (red) | 1 | Comes back in a few cards |
| Got it, show me again later (yellow) | 2 | Comes back later in the session |
| Got it, done until next round (black) | 3 | Leaves the deck until the next round |

**Rounds.** When every card is either marked "Got it" or banished, the round is over. Press **Start round 2** and all the "Got it" cards come back, shuffled. Banished cards do not.

**Undo** (or the U key) reverses your last rating.

### The secret move

To banish a card so it is never shown again, **hold the black "Got it" button for about a second** (this is the move on a phone), or Shift+click it, or press Shift+3. Banished cards never return on their own, not even in the next round. A message offers Undo right after. If you ever banish one by mistake, the Progress tab lists banished cards with a Bring back button.

### Other features

- Cards are shuffled every session. Use **Reshuffle** for a new order.
- Study modes: all remaining cards, weak spots first, only cards you have missed, or only cards you have not seen.
- **Topics** filters by ACS area and topic, in plain text.
- **Stats** shows overall accuracy, your strongest and weakest topics (ranked once a topic has 3 answers), every topic, and the questions you miss most or never miss.
- Tap an image to enlarge it.

## Sync across devices

Progress is saved in each browser, and it can also sync through a private gist in your own GitHub account. It is free and needs no other service.

On your computer:

1. Open the **Progress** tab and follow the three steps under **Sync across devices**. You will create a GitHub token with only the **gist** permission and paste it in.
2. Press **Connect**. The first sync creates the gist.

On your phone:

1. On the computer, press **Copy phone setup link** and send the link to yourself (a note, a message).
2. Open that link on your phone once. It connects automatically and loads your progress.

After that, every rating syncs a moment later, and the app also syncs when you open it or come back to it. The small dot at the top right shows the status. If two devices change the same card while offline, the most recent change wins for that card. **Reset all progress** reaches your other devices too.

The setup link contains your token, so treat it like a password. To revoke access, delete the token in GitHub under Settings > Developer settings.

## Editing cards

All card data lives in `cards.js`. Each card has an `id`, a question (`q`), an answer (`a`), an optional image URL (`img`), topic keys (`t`) and the ACS subtopic wording (`s`). Keep each `id` the same if you edit a card, because progress is saved against it.

Images load from pilotinstitute.com. To make them work offline, download them into the repository and change the `img` values to local file names.
