[Home](README.md) > Introduction to Go

# Introduction to Go

Welcome to the game of Go. This guide will teach you everything you need to know to play your first game.

---

## What is Go?

Go is a two-player strategy board game in which the aim is to surround more territory than your opponent. Players take turns placing black and white stones on the intersections of a grid, building walls, capturing enemy stones, and staking out areas of the board. The game rewards patience, reading ahead, and the ability to balance local battles with whole-board strategy. It is widely considered one of the most elegant abstract games ever devised.

Go is known by different names across East Asia: **Go** (碁, *igo*) in Japan, **Weiqi** (围棋) in China, and **Baduk** (바둑) in Korea. It is the oldest board game still played in its original form, with roots stretching back over 4,000 years. To learn more about its rich past, see the [History of Go](history.md).

---

## The Board

The standard Go board is a **19x19 grid** of horizontal and vertical lines. Stones are placed on the **intersections** of these lines -- not inside the squares. This gives the full board 361 playable points. Nine small dots called **star points** (hoshi) mark key reference positions on the board.

<svg viewBox="0 0 620 620" xmlns="http://www.w3.org/2000/svg" style="max-width:620px;" font-family="sans-serif">
  <rect width="620" height="620" fill="#DCB35C"/>
  <!-- Grid lines -->
  <!-- Vertical lines -->
  <line x1="40" y1="40" x2="40" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="70" y1="40" x2="70" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="100" y1="40" x2="100" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="130" y1="40" x2="130" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="160" y1="40" x2="160" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="190" y1="40" x2="190" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="220" y1="40" x2="220" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="250" y1="40" x2="250" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="280" y1="40" x2="280" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="310" y1="40" x2="310" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="340" y1="40" x2="340" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="370" y1="40" x2="370" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="400" y1="40" x2="400" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="430" y1="40" x2="430" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="460" y1="40" x2="460" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="490" y1="40" x2="490" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="520" y1="40" x2="520" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="550" y1="40" x2="550" y2="580" stroke="#333" stroke-width="1"/>
  <line x1="580" y1="40" x2="580" y2="580" stroke="#333" stroke-width="1"/>
  <!-- Horizontal lines -->
  <line x1="40" y1="40" x2="580" y2="40" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="70" x2="580" y2="70" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="100" x2="580" y2="100" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="130" x2="580" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="160" x2="580" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="190" x2="580" y2="190" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="220" x2="580" y2="220" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="250" x2="580" y2="250" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="280" x2="580" y2="280" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="310" x2="580" y2="310" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="340" x2="580" y2="340" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="370" x2="580" y2="370" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="400" x2="580" y2="400" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="430" x2="580" y2="430" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="460" x2="580" y2="460" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="490" x2="580" y2="490" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="520" x2="580" y2="520" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="550" x2="580" y2="550" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="580" x2="580" y2="580" stroke="#333" stroke-width="1"/>
  <!-- Star points (hoshi) at 4-4, 4-10, 4-16, 10-4, 10-10, 10-16, 16-4, 16-10, 16-16 -->
  <!-- row/col index 0-based: 3,9,15 => y/x = 40 + idx*30 -->
  <circle cx="130" cy="130" r="3" fill="#333"/>
  <circle cx="310" cy="130" r="3" fill="#333"/>
  <circle cx="490" cy="130" r="3" fill="#333"/>
  <circle cx="130" cy="310" r="3" fill="#333"/>
  <circle cx="310" cy="310" r="3" fill="#333"/>
  <circle cx="490" cy="310" r="3" fill="#333"/>
  <circle cx="130" cy="490" r="3" fill="#333"/>
  <circle cx="310" cy="490" r="3" fill="#333"/>
  <circle cx="490" cy="490" r="3" fill="#333"/>
  <!-- Column labels A-T (skip I) along bottom -->
  <text x="40" y="608" text-anchor="middle" font-size="11" fill="#333">A</text>
  <text x="70" y="608" text-anchor="middle" font-size="11" fill="#333">B</text>
  <text x="100" y="608" text-anchor="middle" font-size="11" fill="#333">C</text>
  <text x="130" y="608" text-anchor="middle" font-size="11" fill="#333">D</text>
  <text x="160" y="608" text-anchor="middle" font-size="11" fill="#333">E</text>
  <text x="190" y="608" text-anchor="middle" font-size="11" fill="#333">F</text>
  <text x="220" y="608" text-anchor="middle" font-size="11" fill="#333">G</text>
  <text x="250" y="608" text-anchor="middle" font-size="11" fill="#333">H</text>
  <text x="280" y="608" text-anchor="middle" font-size="11" fill="#333">J</text>
  <text x="310" y="608" text-anchor="middle" font-size="11" fill="#333">K</text>
  <text x="340" y="608" text-anchor="middle" font-size="11" fill="#333">L</text>
  <text x="370" y="608" text-anchor="middle" font-size="11" fill="#333">M</text>
  <text x="400" y="608" text-anchor="middle" font-size="11" fill="#333">N</text>
  <text x="430" y="608" text-anchor="middle" font-size="11" fill="#333">O</text>
  <text x="460" y="608" text-anchor="middle" font-size="11" fill="#333">P</text>
  <text x="490" y="608" text-anchor="middle" font-size="11" fill="#333">Q</text>
  <text x="520" y="608" text-anchor="middle" font-size="11" fill="#333">R</text>
  <text x="550" y="608" text-anchor="middle" font-size="11" fill="#333">S</text>
  <text x="580" y="608" text-anchor="middle" font-size="11" fill="#333">T</text>
  <!-- Row labels 1-19 along left -->
  <text x="25" y="584" text-anchor="middle" font-size="11" fill="#333">1</text>
  <text x="25" y="554" text-anchor="middle" font-size="11" fill="#333">2</text>
  <text x="25" y="524" text-anchor="middle" font-size="11" fill="#333">3</text>
  <text x="25" y="494" text-anchor="middle" font-size="11" fill="#333">4</text>
  <text x="25" y="464" text-anchor="middle" font-size="11" fill="#333">5</text>
  <text x="25" y="434" text-anchor="middle" font-size="11" fill="#333">6</text>
  <text x="25" y="404" text-anchor="middle" font-size="11" fill="#333">7</text>
  <text x="25" y="374" text-anchor="middle" font-size="11" fill="#333">8</text>
  <text x="25" y="344" text-anchor="middle" font-size="11" fill="#333">9</text>
  <text x="25" y="314" text-anchor="middle" font-size="11" fill="#333">10</text>
  <text x="25" y="284" text-anchor="middle" font-size="11" fill="#333">11</text>
  <text x="25" y="254" text-anchor="middle" font-size="11" fill="#333">12</text>
  <text x="25" y="224" text-anchor="middle" font-size="11" fill="#333">13</text>
  <text x="25" y="194" text-anchor="middle" font-size="11" fill="#333">14</text>
  <text x="25" y="164" text-anchor="middle" font-size="11" fill="#333">15</text>
  <text x="25" y="134" text-anchor="middle" font-size="11" fill="#333">16</text>
  <text x="25" y="104" text-anchor="middle" font-size="11" fill="#333">17</text>
  <text x="25" y="74" text-anchor="middle" font-size="11" fill="#333">18</text>
  <text x="25" y="44" text-anchor="middle" font-size="11" fill="#333">19</text>
</svg>

*The standard 19x19 Go board with star points and coordinate labels.*

For beginners, it is common to start on a smaller **9x9 board**. Games are shorter, tactical patterns are easier to see, and you can play many games in a single session. A **13x13 board** serves as a useful middle ground before graduating to the full board.

<svg viewBox="0 0 300 300" xmlns="http://www.w3.org/2000/svg" style="max-width:280px;" font-family="sans-serif">
  <rect width="300" height="300" fill="#DCB35C"/>
  <!-- 9x9 grid: spacing 30, offset 30 -->
  <line x1="30" y1="30" x2="270" y2="30" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="60" x2="270" y2="60" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="90" x2="270" y2="90" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="120" x2="270" y2="120" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="150" x2="270" y2="150" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="180" x2="270" y2="180" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="210" x2="270" y2="210" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="240" x2="270" y2="240" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="270" x2="270" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="30" x2="30" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="60" y1="30" x2="60" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="90" y1="30" x2="90" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="120" y1="30" x2="120" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="150" y1="30" x2="150" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="180" y1="30" x2="180" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="210" y1="30" x2="210" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="240" y1="30" x2="240" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="270" y1="30" x2="270" y2="270" stroke="#333" stroke-width="1"/>
  <!-- Star points: corners at 3-3 (idx 2) and center (idx 4) -->
  <circle cx="90" cy="90" r="3" fill="#333"/>
  <circle cx="210" cy="90" r="3" fill="#333"/>
  <circle cx="150" cy="150" r="3" fill="#333"/>
  <circle cx="90" cy="210" r="3" fill="#333"/>
  <circle cx="210" cy="210" r="3" fill="#333"/>
  <!-- Labels -->
  <text x="150" y="295" text-anchor="middle" font-size="11" fill="#333">9x9 beginner board</text>
</svg>

---

## The Stones

Go uses round **black** and **white** stones. Black always plays first. On each turn, a player places one stone on any empty intersection of the board. Once placed, stones do not move -- but they can be captured and removed (more on that below).

<svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg" style="max-width:200px;" font-family="sans-serif">
  <defs>
    <radialGradient id="bg" cx="40%" cy="35%">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
    <radialGradient id="wg" cx="40%" cy="35%">
      <stop offset="0%" stop-color="#FFF"/>
      <stop offset="100%" stop-color="#EEE"/>
    </radialGradient>
  </defs>
  <rect width="200" height="200" fill="#DCB35C"/>
  <!-- 5x5 mini grid -->
  <line x1="20" y1="20" x2="180" y2="20" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="60" x2="180" y2="60" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="100" x2="180" y2="100" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="140" x2="180" y2="140" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="180" x2="180" y2="180" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="20" x2="20" y2="180" stroke="#333" stroke-width="1"/>
  <line x1="60" y1="20" x2="60" y2="180" stroke="#333" stroke-width="1"/>
  <line x1="100" y1="20" x2="100" y2="180" stroke="#333" stroke-width="1"/>
  <line x1="140" y1="20" x2="140" y2="180" stroke="#333" stroke-width="1"/>
  <line x1="180" y1="20" x2="180" y2="180" stroke="#333" stroke-width="1"/>
  <!-- Stones on intersections -->
  <circle cx="60" cy="60" r="16" fill="url(#bg)"/>
  <circle cx="140" cy="60" r="16" fill="url(#wg)" stroke="#999" stroke-width="1"/>
  <circle cx="100" cy="100" r="16" fill="url(#bg)"/>
  <circle cx="60" cy="140" r="16" fill="url(#wg)" stroke="#999" stroke-width="1"/>
  <circle cx="140" cy="140" r="16" fill="url(#bg)"/>
  <!-- Arrow pointing to intersection -->
  <text x="185" y="106" font-size="9" fill="#333">stones sit</text>
  <text x="185" y="118" font-size="9" fill="#333">on points</text>
</svg>

*Stones are placed on the intersections where lines cross, not inside the squares.*

---

## Liberties

Every stone on the board has **liberties** -- the empty intersections directly adjacent to it (up, down, left, right; not diagonal). A stone in the center of the board has **4 liberties**. A stone on the edge has **3**, and a stone in the corner has only **2**. Connected groups of the same color share their liberties. Understanding liberties is the foundation of everything in Go; see [Basic Tactics -- Liberties](basic-tactics.md#liberties) for more.

<svg viewBox="0 0 240 240" xmlns="http://www.w3.org/2000/svg" style="max-width:240px;" font-family="sans-serif">
  <defs>
    <radialGradient id="bg2" cx="40%" cy="35%">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
  </defs>
  <rect width="240" height="240" fill="#DCB35C"/>
  <!-- 5x5 grid -->
  <line x1="40" y1="40" x2="200" y2="40" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="80" x2="200" y2="80" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="120" x2="200" y2="120" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="160" x2="200" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="200" x2="200" y2="200" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="40" x2="40" y2="200" stroke="#333" stroke-width="1"/>
  <line x1="80" y1="40" x2="80" y2="200" stroke="#333" stroke-width="1"/>
  <line x1="120" y1="40" x2="120" y2="200" stroke="#333" stroke-width="1"/>
  <line x1="160" y1="40" x2="160" y2="200" stroke="#333" stroke-width="1"/>
  <line x1="200" y1="40" x2="200" y2="200" stroke="#333" stroke-width="1"/>
  <!-- Center stone with 4 liberties -->
  <circle cx="120" cy="120" r="16" fill="url(#bg2)"/>
  <circle cx="120" cy="80" r="5" fill="#4CAF50" opacity="0.8"/>
  <circle cx="120" cy="160" r="5" fill="#4CAF50" opacity="0.8"/>
  <circle cx="80" cy="120" r="5" fill="#4CAF50" opacity="0.8"/>
  <circle cx="160" cy="120" r="5" fill="#4CAF50" opacity="0.8"/>
  <text x="120" y="225" text-anchor="middle" font-size="10" fill="#333">Center: 4 liberties</text>
  <!-- Corner stone with 2 liberties -->
  <circle cx="40" cy="40" r="16" fill="url(#bg2)"/>
  <circle cx="80" cy="40" r="5" fill="#F44336" opacity="0.8"/>
  <circle cx="40" cy="80" r="5" fill="#F44336" opacity="0.8"/>
  <text x="40" y="18" text-anchor="middle" font-size="10" fill="#333">Corner: 2</text>
  <!-- Edge stone with 3 liberties -->
  <circle cx="200" cy="120" r="16" fill="url(#bg2)"/>
  <circle cx="200" cy="80" r="5" fill="#2196F3" opacity="0.8"/>
  <circle cx="200" cy="160" r="5" fill="#2196F3" opacity="0.8"/>
  <circle cx="160" cy="120" r="5" fill="#2196F3" opacity="0.8"/>
  <text x="210" y="18" text-anchor="end" font-size="10" fill="#333">Edge: 3</text>
</svg>

*Green dots show the 4 liberties of a center stone. Red dots show the 2 liberties of a corner stone. Blue dots show the 3 liberties of an edge stone.*

---

## Capturing

When an opponent's stone (or connected group of stones) has **zero liberties** remaining, it is **captured** and removed from the board. You reduce an opponent's liberties by placing your stones on the adjacent points. Capturing is one of the core mechanics of Go; see [Basic Tactics](basic-tactics.md) for patterns and techniques.

<svg viewBox="0 0 440 200" xmlns="http://www.w3.org/2000/svg" style="max-width:440px;" font-family="sans-serif">
  <defs>
    <radialGradient id="bg3" cx="40%" cy="35%">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
    <radialGradient id="wg3" cx="40%" cy="35%">
      <stop offset="0%" stop-color="#FFF"/>
      <stop offset="100%" stop-color="#EEE"/>
    </radialGradient>
  </defs>
  <!-- BEFORE -->
  <rect x="0" y="0" width="200" height="200" fill="#DCB35C"/>
  <line x1="20" y1="60" x2="180" y2="60" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="100" x2="180" y2="100" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="140" x2="180" y2="140" stroke="#333" stroke-width="1"/>
  <line x1="60" y1="20" x2="60" y2="180" stroke="#333" stroke-width="1"/>
  <line x1="100" y1="20" x2="100" y2="180" stroke="#333" stroke-width="1"/>
  <line x1="140" y1="20" x2="140" y2="180" stroke="#333" stroke-width="1"/>
  <!-- White stone to be captured at 100,100 -->
  <circle cx="100" cy="100" r="16" fill="url(#wg3)" stroke="#999" stroke-width="1"/>
  <!-- Black stones surrounding: top, left, right -->
  <circle cx="100" cy="60" r="16" fill="url(#bg3)"/>
  <circle cx="60" cy="100" r="16" fill="url(#bg3)"/>
  <circle cx="140" cy="100" r="16" fill="url(#bg3)"/>
  <!-- One liberty remains (bottom) -->
  <circle cx="100" cy="140" r="5" fill="#4CAF50" opacity="0.8"/>
  <text x="100" y="18" text-anchor="middle" font-size="11" fill="#333">BEFORE</text>
  <text x="100" y="185" text-anchor="middle" font-size="9" fill="#333">1 liberty left (green)</text>
  <!-- Arrow -->
  <rect x="200" y="0" width="40" height="200" fill="#f5f0e0"/>
  <text x="220" y="105" text-anchor="middle" font-size="20" fill="#333">&rarr;</text>
  <!-- AFTER -->
  <rect x="240" y="0" width="200" height="200" fill="#DCB35C"/>
  <line x1="260" y1="60" x2="420" y2="60" stroke="#333" stroke-width="1"/>
  <line x1="260" y1="100" x2="420" y2="100" stroke="#333" stroke-width="1"/>
  <line x1="260" y1="140" x2="420" y2="140" stroke="#333" stroke-width="1"/>
  <line x1="300" y1="20" x2="300" y2="180" stroke="#333" stroke-width="1"/>
  <line x1="340" y1="20" x2="340" y2="180" stroke="#333" stroke-width="1"/>
  <line x1="380" y1="20" x2="380" y2="180" stroke="#333" stroke-width="1"/>
  <!-- Black stones surrounding, now including bottom -->
  <circle cx="340" cy="60" r="16" fill="url(#bg3)"/>
  <circle cx="300" cy="100" r="16" fill="url(#bg3)"/>
  <circle cx="380" cy="100" r="16" fill="url(#bg3)"/>
  <circle cx="340" cy="140" r="16" fill="url(#bg3)"/>
  <!-- White stone is gone! -->
  <text x="340" y="18" text-anchor="middle" font-size="11" fill="#333">AFTER</text>
  <text x="340" y="185" text-anchor="middle" font-size="9" fill="#333">White captured &amp; removed</text>
</svg>

*Left: White has only 1 liberty remaining (green dot). Right: Black plays on that last liberty, capturing and removing the white stone.*

---

## The Ko Rule

Sometimes a capture would immediately recreate the exact same board position. The **ko rule** prevents this: you may **not** immediately recapture a stone that was just captured in a ko, because doing so would create an infinite loop. You must play at least one move elsewhere (a "ko threat") before recapturing. Ko fights are a deep tactical element of Go; see [Basic Tactics -- Ko](basic-tactics.md#ko) for more.

---

## Ending the Game

The game ends when **both players pass consecutively**. A player passes when they believe there are no more profitable moves to make. After both passes, the players determine which groups are alive and which are dead. Dead stones (groups that cannot avoid capture) are removed by mutual agreement. If the players disagree, play resumes until the dispute is settled.

---

## Scoring

There are two widely used scoring methods. They almost always produce the same winner.

**Territory Scoring (Japanese rules):** Your score equals the number of **empty intersections** surrounded by your stones, plus the number of opponent stones you **captured** during the game (including dead stones removed at the end).

**Area Scoring (Chinese rules):** Your score equals the number of **empty intersections** you surround plus the number of **your own stones on the board** at the end.

<svg viewBox="0 0 330 330" xmlns="http://www.w3.org/2000/svg" style="max-width:320px;" font-family="sans-serif">
  <defs>
    <radialGradient id="bg4" cx="40%" cy="35%">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
    <radialGradient id="wg4" cx="40%" cy="35%">
      <stop offset="0%" stop-color="#FFF"/>
      <stop offset="100%" stop-color="#EEE"/>
    </radialGradient>
  </defs>
  <rect width="330" height="330" fill="#DCB35C"/>
  <!-- 9x9 grid, spacing 30, offset 30 -->
  <line x1="30" y1="30" x2="270" y2="30" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="60" x2="270" y2="60" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="90" x2="270" y2="90" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="120" x2="270" y2="120" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="150" x2="270" y2="150" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="180" x2="270" y2="180" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="210" x2="270" y2="210" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="240" x2="270" y2="240" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="270" x2="270" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="30" x2="30" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="60" y1="30" x2="60" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="90" y1="30" x2="90" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="120" y1="30" x2="120" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="150" y1="30" x2="150" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="180" y1="30" x2="180" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="210" y1="30" x2="210" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="240" y1="30" x2="240" y2="270" stroke="#333" stroke-width="1"/>
  <line x1="270" y1="30" x2="270" y2="270" stroke="#333" stroke-width="1"/>
  <!-- Black territory shading (top-left region) -->
  <rect x="16" y="16" width="118" height="88" fill="rgba(34,34,34,0.15)" rx="3"/>
  <!-- White territory shading (bottom-right region) -->
  <rect x="166" y="196" width="118" height="88" fill="rgba(238,238,238,0.35)" rx="3" stroke="#999" stroke-width="0.5"/>
  <!-- Black stones forming top-left wall -->
  <circle cx="30" cy="120" r="12" fill="url(#bg4)"/>
  <circle cx="60" cy="120" r="12" fill="url(#bg4)"/>
  <circle cx="90" cy="120" r="12" fill="url(#bg4)"/>
  <circle cx="120" cy="120" r="12" fill="url(#bg4)"/>
  <circle cx="150" cy="120" r="12" fill="url(#bg4)"/>
  <circle cx="150" cy="90" r="12" fill="url(#bg4)"/>
  <circle cx="150" cy="60" r="12" fill="url(#bg4)"/>
  <circle cx="150" cy="30" r="12" fill="url(#bg4)"/>
  <!-- White stones forming bottom-right wall -->
  <circle cx="150" cy="180" r="12" fill="url(#wg4)" stroke="#999" stroke-width="1"/>
  <circle cx="180" cy="180" r="12" fill="url(#wg4)" stroke="#999" stroke-width="1"/>
  <circle cx="210" cy="180" r="12" fill="url(#wg4)" stroke="#999" stroke-width="1"/>
  <circle cx="240" cy="180" r="12" fill="url(#wg4)" stroke="#999" stroke-width="1"/>
  <circle cx="270" cy="180" r="12" fill="url(#wg4)" stroke="#999" stroke-width="1"/>
  <circle cx="150" cy="210" r="12" fill="url(#wg4)" stroke="#999" stroke-width="1"/>
  <circle cx="150" cy="240" r="12" fill="url(#wg4)" stroke="#999" stroke-width="1"/>
  <circle cx="150" cy="270" r="12" fill="url(#wg4)" stroke="#999" stroke-width="1"/>
  <!-- Labels -->
  <text x="75" y="65" text-anchor="middle" font-size="11" font-weight="bold" fill="#222">Black</text>
  <text x="75" y="78" text-anchor="middle" font-size="10" fill="#222">territory</text>
  <text x="220" y="240" text-anchor="middle" font-size="11" font-weight="bold" fill="#555">White</text>
  <text x="220" y="253" text-anchor="middle" font-size="10" fill="#555">territory</text>
  <text x="150" y="320" text-anchor="middle" font-size="10" fill="#333">Shaded areas = surrounded territory</text>
</svg>

*A simplified end-of-game position on a 9x9 board. The dark shaded area in the top-left is Black's territory; the light shaded area in the bottom-right is White's territory.*

---

## Komi

Because Black plays first and therefore has an advantage, White receives **komi** -- a set number of compensation points added to White's score at the end of the game. Under Japanese rules, komi is typically **6.5 points**. Under Chinese rules, it is **7.5 points**. The half point ensures there are no draws (ties).

---

## Your First Game

You now know enough to play your first game of Go. Start with a **9x9 board** -- it is faster, less overwhelming, and lets you practice captures and territory in a manageable space. Do not worry about playing well at first; every strong player started by losing many games.

Head to [Playing Go](playing-go.md) to find an online server or app where you can play right now. To understand where your skill level fits, read about the [Ranking System](ranking-system.md).

---

## See Also

- [Basic Tactics](basic-tactics.md) -- Captures, life and death, and essential patterns
- [Playing Go](playing-go.md) -- Where and how to play
- [Glossary](glossary.md) -- Go terminology explained
- [Ranking System](ranking-system.md) -- Understanding kyu and dan ranks
