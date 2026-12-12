# Kill It! — Build Plan

## Brief
- **Theme:** Halloween. Defend your house from ghosts and monsters until sunrise.
- **Type:** Shooting gallery on one fixed screen. Aim with the mouse, click to shoot.
- **Round:** 60 seconds. It's a high-score game, not win/lose.
- **Targets:**
  - Ghost: +1 point
  - Monster: +3 points
  - Trick-or-treater: −5 points (don't shoot!). The score never goes below 0.
- **Movement:** Some targets pop up at fixed spots (windows, gravestones, bushes). Others float across the screen. All of them vanish after a moment.
- **Misses:** Free, no penalty.
- **Sunrise:** The sky turns from night to dawn as the timer runs down. The round ends with a "Sunrise! You survived" screen.
- **Leave for later:** sound, power-ups, levels, saved high scores.

## Technical rules
- One single file: `index.html`, with the HTML, CSS and JavaScript inside.
- No libraries, frameworks, downloads, images or sound files.
- Draw everything with the HTML canvas. If sound is added later, use the Web Audio API.
- It must run by double-clicking the file. No server, no install.
- After every step, the game must still open and run.

---

## Step 1 — First playable
**Build:**
- A night scene: dark sky, moon, a house with lit windows, gravestones and bushes.
- A crosshair that follows the mouse.
- Ghosts, monsters and trick-or-treaters appear. Some pop up at fixed spots, some float across, and each vanishes after a moment.
- Clicking a target makes it react (a flash or burst) and disappear.
- No score, timer or end screens yet.

**Acceptance checks:**
- [ ] Double-click `index.html`. The night scene with the house appears, and the crosshair moves with the mouse.
- [ ] Watch for about 20 seconds. Targets keep popping up in different spots and floating across, and they disappear on their own if left alone.
- [ ] Click a ghost, a monster and a trick-or-treater. Each one reacts and disappears. Clicking empty sky does nothing.

---

## Step 2 — The full game
**Build:**
- A start screen with a "Start" button.
- The score and a 60-second countdown shown at the top during play.
- Scoring: ghost +1, monster +3, trick-or-treater −5. The score never goes below 0. Misses are free.
- The sky slowly changes from night to dawn as time runs out.
- At 0 seconds, targets stop and a "Sunrise! You survived" screen shows the final score and a "Play again" button.
- "Play again" resets the score, the timer, the targets and the sky.

**Acceptance checks:**
- [ ] Click Start. The timer counts down from 60. The score goes up by 1 for a ghost and by 3 for a monster, and goes down by 5 for a trick-or-treater.
- [ ] Let the timer run out. The sky gets lighter along the way. At 0, the Sunrise screen shows the same score you had.
- [ ] Click "Play again". The score is 0, the timer is back at 60, and the sky is dark again.

---

## Step 3 — Ready to share
**Build:**
- "Kill It!" shown as the browser tab title.
- A short controls line on screen: "Move the mouse to aim, click to shoot. Don't hit the trick-or-treaters!"
- A credits line: "Made by Jozhua with Claude".
- On phone-sized screens, a friendly "Best on a computer!" message appears instead of the game.

**Acceptance checks:**
- [ ] The browser tab reads "Kill It!", and the controls line and the credits line are visible.
- [ ] Make the browser window very narrow, or open the file on a phone. The "Best on a computer!" message appears.
- [ ] Widen the window again. The game comes back and plays normally.