# Wand & Quill

An unofficial wizarding quiz for a reader who already knows all seven books inside out. It runs in the browser, saves progress on the device, and works offline once it has been opened.

Live at **https://hp.seangoodwin.blog**

## What's in it

- **The Trials**: ten questions that get harder after every two right answers and easier after a miss. The next round starts at the level you finished on.
- **Lightning Round**: sixty seconds, as many as you can.
- **Which Book?**: name the book a moment comes from.
- **Who Am I?**: guess the character from as few clues as possible.
- **Spells & Potions**, **Pick a Book**, **Book Purist** (where the books and films differ), **Sudden Death**, a once-a-day **Daily Owl**, and **Second Chances** for missed questions.
- **Year Exams**: one exam per book, marked O to T only at the end. An A or better unlocks the next year.
- **Who Said It?**: a moment someone speaks, told in our own words, to match to the speaker.
- **Chapter Titles** (name the book) and **Timeline** (put four moments from different books in order).
- **Stump the Grown-up**: the player writes their own questions, then a grown-up answers them on the same device. Every miss earns the player 10 points.
- **Wizard Duel**: two players take turns on one screen, with tie-breaks.
- **Beat My Score**: ten seeded questions and a link that lets someone else play the exact same ten.
- House points, ranks, badges, and a library of stats by book and subject.
- An "I think this is wrong" button that saves the player's note for a grown-up to check in Settings.

Questions come from the books and are written in our own words. Film details appear only in Book Purist questions, which say so.

## Put it on a home screen

**iPad or iPhone (Safari):** open the site, tap the Share button, then **Add to Home Screen**.

**Android (Chrome):** open the site, tap **⋮**, then **Add to Home screen** or **Install app**.

Open it once while online after adding it, so the offline copy is saved.

## Editing questions

The question bank sits near the top of `index.html` in five lists: `Q` (multiple choice), `WB` (which book), `WHO` (who am I), `SAID` (who said it, paraphrased) and `CHAPS` (chapter titles). After changing `index.html`, bump `CACHE` in `sw.js` so devices pick up the new version.

---

Fan-made and not connected with J.K. Rowling, Warner Bros. or the official Harry Potter brand.
