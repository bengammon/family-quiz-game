# Family Quiz Game

An after-dinner family quiz for one phone passed round the table.

**Play it:** https://bengammon.github.io/family-quiz-game/

- Setup runs in steps after the intro screen: players, topics, questions, then game options (random player order each round, skipping on or off and how many skips each player gets per game, 50/50 on or off for players under 10 and how many they get per game, voice and sound).
- Each player picks an animal and enters a name and age. Age sets the starting level, then difficulty adapts: harder after right answers, easier after wrong ones.
- Questions are read aloud using the phone's built-in speech ("Sam. What is the capital of France?"). The host keeps it short to keep the game moving: one line to start each round ("Round 3: Disney."), and nothing spoken when an answer is marked.
- Multiple choice and open questions (the table judges open answers). Either type can be turned off at the start. With both on, each round is all one type, so every player gets the same kind of question.
- Topics: General Knowledge, Geography, Music, Science, Maths, Disney, Riddles, True or False, and Christmas (offered from 1st December to 6th January only, and switched on once each season). Riddles are pitched by level like everything else: simple "What am I?" riddles for young players, trickier wordplay for older ones. Riddle rounds are always open answer, even when multiple choice is on.
- True or False rounds always use two big True and False buttons, with a short fact after each answer. Myths are mixed in at every level, so a surprising statement isn't always true.
- Each round has one topic, so everyone answers a question on the same thing. Every chosen topic comes up once before any repeats, and never twice in a row.
- A tie for first place at the end goes to sudden death: each tied player answers one question a round (same topic and type for all). Anyone who misses while someone else gets it right is out, and the last one left wins. Sudden-death answers decide the winner but don't change the scores.
- Going back by mistake mid-game (a stray swipe while passing the phone, or the back button) shows a "Leave the game?" box instead of losing the game. Reloading or closing the page asks first too, on browsers that allow it.
- Picture questions: clock faces (players under 10 only), shapes, flags and emoji puzzles.
- Maths, clock and shape questions are generated, so they never run out.
- Questions already seen on a phone are held back until the rest have been played. The intro screen shows how many you've had on this phone and which topics are running low. This is stored on the phone only, so each phone or browser keeps its own count.
- Bright "sweet shop" look, sound effects and confetti. All text meets WCAG AA contrast (4.5:1).

## Files

- `family-quiz-game.html` is the source: question bank, logic and styles. It's written as page content only (no `<!doctype>`/`<head>`), because it's also published as a Claude artifact, which adds that wrapper.
- `index.html` is generated from it for GitHub Pages. **Don't edit it by hand.** After changing the source, rebuild it:

  ```
  node tools/build-pages.js
  ```

  Then commit both files and push. GitHub Pages updates within a minute or two.

- Bump `VERSION` in `family-quiz-game.html` with each change. It shows at the bottom of the intro screen, so you can tell which version a phone has loaded.

## Editing questions

Questions live in the `BANK` object near the top of the script. Each row is:

```
[difficulty 1-5, question, answer, wrong1, wrong2, wrong3, mcOnly?, emoji?]
```

Difficulty guide: 1 = easy for a 6–8 year old, 2 = 8–10, 3 = 11–14 / easy adult, 4 = average adult, 5 = quiz buff.
