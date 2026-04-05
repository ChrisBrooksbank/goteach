[Home](README.md) > Phases of the Game

# Phases of the Game

A Go game naturally divides into three main phases: **fuseki** (opening), **middle game**, and **yose** (endgame). The transitions between these phases are gradual rather than sharp — there is no bell or marker that announces "the middle game has begun." Each phase requires different skills and a different mindset, and understanding where you are in a game is itself an important skill.

For broader strategic principles that apply across all phases, see [Strategy](strategy.md).

---

## Fuseki (Opening)

The **fuseki** (布石, literally "spreading stones") covers roughly the first **30-50 moves** of a game. During this phase, both players stake out claims across the board, establishing positions in the corners, along the sides, and sometimes toward the center.

### Key Principles

The fundamental principle of the opening is **efficiency**: corners are the easiest to enclose, sides are next, and the center is hardest. This gives rise to the classic order of play:

1. **Corners first** — It takes the fewest stones to secure territory in a corner (two walls are already provided by the board edge)
2. **Then sides** — One wall is provided by the edge
3. **Then center** — No walls; territory here requires the most stones

Other opening principles include:

- **Balance between territory and influence** — Some moves claim concrete territory; others build outward-facing walls (influence) that project power across the board. See [Strategy: Territory vs. Influence](strategy.md#territory-vs-influence).
- **Establish frameworks (moyos)** — A moyo is a large area of potential territory. The opening is about sketching these frameworks.
- **Don't play too close to existing strength** — Spread out; play in the biggest open areas.

### Typical Opening on a 9x9 Board

The following diagram shows a typical opening position on a 9×9 board. The numbered stones indicate a common order of play, illustrating the corner-first principle:

<svg viewBox="0 0 300 300" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <!-- Board background -->
  <rect width="300" height="300" fill="#DCB35C"/>
  
  <!-- Grid lines -->
  <g stroke="#333" stroke-width="1">
    <!-- Vertical lines -->
    <line x1="30" y1="30" x2="30" y2="270"/>
    <line x1="60" y1="30" x2="60" y2="270"/>
    <line x1="90" y1="30" x2="90" y2="270"/>
    <line x1="120" y1="30" x2="120" y2="270"/>
    <line x1="150" y1="30" x2="150" y2="270"/>
    <line x1="180" y1="30" x2="180" y2="270"/>
    <line x1="210" y1="30" x2="210" y2="270"/>
    <line x1="240" y1="30" x2="240" y2="270"/>
    <line x1="270" y1="30" x2="270" y2="270"/>
    <!-- Horizontal lines -->
    <line x1="30" y1="30" x2="270" y2="30"/>
    <line x1="30" y1="60" x2="270" y2="60"/>
    <line x1="30" y1="90" x2="270" y2="90"/>
    <line x1="30" y1="120" x2="270" y2="120"/>
    <line x1="30" y1="150" x2="270" y2="150"/>
    <line x1="30" y1="180" x2="270" y2="180"/>
    <line x1="30" y1="210" x2="270" y2="210"/>
    <line x1="30" y1="240" x2="270" y2="240"/>
    <line x1="30" y1="270" x2="270" y2="270"/>
  </g>
  
  <!-- Star points -->
  <circle cx="90" cy="90" r="3" fill="#333"/>
  <circle cx="90" cy="210" r="3" fill="#333"/>
  <circle cx="210" cy="90" r="3" fill="#333"/>
  <circle cx="210" cy="210" r="3" fill="#333"/>
  <circle cx="150" cy="150" r="3" fill="#333"/>
  
  <!-- Region labels -->
  <text x="60" y="18" font-size="9" fill="#555" text-anchor="middle">CORNER</text>
  <text x="240" y="18" font-size="9" fill="#555" text-anchor="middle">CORNER</text>
  <text x="150" y="18" font-size="9" fill="#555" text-anchor="middle">SIDE</text>
  <text x="150" y="295" font-size="9" fill="#555" text-anchor="middle">SIDE</text>
  
  <!-- Move 1: Black on upper-right 3-4 point -->
  <defs>
    <radialGradient id="black-grad" cx="40%" cy="35%" r="50%">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
    <radialGradient id="white-grad" cx="40%" cy="35%" r="50%">
      <stop offset="0%" stop-color="#FFF"/>
      <stop offset="100%" stop-color="#EEE"/>
    </radialGradient>
  </defs>
  
  <!-- Move 1: Black upper-right corner (star point) -->
  <circle cx="210" cy="90" r="13" fill="url(#black-grad)"/>
  <text x="210" y="94" font-size="11" fill="white" text-anchor="middle" font-weight="bold">1</text>
  
  <!-- Move 2: White lower-left corner (star point) -->
  <circle cx="90" cy="210" r="13" fill="url(#white-grad)" stroke="#999" stroke-width="1"/>
  <text x="90" y="214" font-size="11" fill="#333" text-anchor="middle" font-weight="bold">2</text>
  
  <!-- Move 3: Black lower-right corner (3-4 point) -->
  <circle cx="210" cy="210" r="13" fill="url(#black-grad)"/>
  <text x="210" y="214" font-size="11" fill="white" text-anchor="middle" font-weight="bold">3</text>
  
  <!-- Move 4: White upper-left corner (3-4 point) -->
  <circle cx="90" cy="90" r="13" fill="url(#white-grad)" stroke="#999" stroke-width="1"/>
  <text x="90" y="94" font-size="11" fill="#333" text-anchor="middle" font-weight="bold">4</text>
  
  <!-- Move 5: Black right side -->
  <circle cx="210" cy="150" r="13" fill="url(#black-grad)"/>
  <text x="210" y="154" font-size="11" fill="white" text-anchor="middle" font-weight="bold">5</text>
  
  <!-- Move 6: White left side -->
  <circle cx="90" cy="150" r="13" fill="url(#white-grad)" stroke="#999" stroke-width="1"/>
  <text x="90" y="154" font-size="11" fill="#333" text-anchor="middle" font-weight="bold">6</text>
  
  <!-- Arrows showing corner → side → center -->
  <text x="150" y="155" font-size="9" fill="#833" text-anchor="middle">center</text>
  <text x="150" y="165" font-size="9" fill="#833" text-anchor="middle">(last)</text>
</svg>

**Diagram**: A 9×9 opening. Both players claim corners first (moves 1-4 on star points and 3-4 points), then expand along the sides (moves 5-6). The center is typically contested last.

---

## Joseki (Corner Sequences)

**Joseki** (定石, literally "established stones") are well-studied sequences of moves in the corner that lead to a **locally equal result** for both players. Hundreds of joseki have been catalogued, and AI has introduced many new ones.

The critical insight about joseki: choosing the **right** joseki depends on the **global position**, not just the local corner. A joseki that is perfect in one game may be terrible in another. Memorizing joseki without understanding the underlying principles is, as the proverb says, "losing two stones in strength."

See the [Glossary](glossary.md#joseki) for definition, and [Resources](resources.md) for joseki study materials.

### Example: The 3-4 Point Low Approach

One of the most fundamental joseki begins when one player occupies the **3-4 point** (komoku) and the opponent makes a **low approach** (kakari). Here is a basic sequence:

<svg viewBox="0 0 240 240" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <!-- Board background (corner area only) -->
  <rect width="240" height="240" fill="#DCB35C"/>
  
  <!-- Grid lines (7x7 area representing a corner) -->
  <g stroke="#333" stroke-width="1">
    <!-- Vertical lines -->
    <line x1="30" y1="30" x2="30" y2="210"/>
    <line x1="60" y1="30" x2="60" y2="210"/>
    <line x1="90" y1="30" x2="90" y2="210"/>
    <line x1="120" y1="30" x2="120" y2="210"/>
    <line x1="150" y1="30" x2="150" y2="210"/>
    <line x1="180" y1="30" x2="180" y2="210"/>
    <line x1="210" y1="30" x2="210" y2="210"/>
    <!-- Horizontal lines -->
    <line x1="30" y1="30" x2="210" y2="30"/>
    <line x1="30" y1="60" x2="210" y2="60"/>
    <line x1="30" y1="90" x2="210" y2="90"/>
    <line x1="30" y1="120" x2="210" y2="120"/>
    <line x1="30" y1="150" x2="210" y2="150"/>
    <line x1="30" y1="180" x2="210" y2="180"/>
    <line x1="30" y1="210" x2="210" y2="210"/>
  </g>
  
  <!-- Board edge indicators -->
  <line x1="25" y1="30" x2="25" y2="210" stroke="#333" stroke-width="3"/>
  <line x1="30" y1="215" x2="210" y2="215" stroke="#333" stroke-width="3"/>
  
  <!-- Star point at 3-3 (in this local view, that's position 90,90 from edges) -->
  <circle cx="90" cy="150" r="3" fill="#333"/>
  
  <defs>
    <radialGradient id="bg" cx="40%" cy="35%" r="50%">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
    <radialGradient id="wg" cx="40%" cy="35%" r="50%">
      <stop offset="0%" stop-color="#FFF"/>
      <stop offset="100%" stop-color="#EEE"/>
    </radialGradient>
  </defs>
  
  <!-- Move 1: Black at 3-4 point (column 3, row 4 from corner = 90, 120) -->
  <circle cx="90" cy="120" r="13" fill="url(#bg)"/>
  <text x="90" y="124" font-size="11" fill="white" text-anchor="middle" font-weight="bold">1</text>
  
  <!-- Move 2: White low approach at 5-3 (column 5, row 3 = 150, 150) -->
  <circle cx="150" cy="150" r="13" fill="url(#wg)" stroke="#999" stroke-width="1"/>
  <text x="150" y="154" font-size="11" fill="#333" text-anchor="middle" font-weight="bold">2</text>
  
  <!-- Move 3: Black pincer/extension at 3-6 (two-space high extension: 60, 90) -->
  <circle cx="60" cy="180" r="13" fill="url(#bg)"/>
  <text x="60" y="184" font-size="11" fill="white" text-anchor="middle" font-weight="bold">3</text>
  
  <!-- Move 4: White jumps to 5-5 -->
  <circle cx="150" cy="90" r="13" fill="url(#wg)" stroke="#999" stroke-width="1"/>
  <text x="150" y="94" font-size="11" fill="#333" text-anchor="middle" font-weight="bold">4</text>
  
  <!-- Move 5: Black blocks at 3-5 -->
  <circle cx="90" cy="150" r="13" fill="url(#bg)"/>
  <text x="90" y="154" font-size="11" fill="white" text-anchor="middle" font-weight="bold">5</text>
  
  <!-- Move 6: White extends -->
  <circle cx="150" cy="120" r="13" fill="url(#wg)" stroke="#999" stroke-width="1"/>
  <text x="150" y="124" font-size="11" fill="#333" text-anchor="middle" font-weight="bold">6</text>
  
  <!-- Labels -->
  <text x="30" y="230" font-size="9" fill="#555">← board edge</text>
  <text x="12" y="120" font-size="9" fill="#555" transform="rotate(-90, 12, 120)">board edge →</text>
  <text x="90" y="20" font-size="10" fill="#333" text-anchor="middle" font-weight="bold">3-4 Point Low Approach Joseki</text>
</svg>

**Diagram**: A basic 3-4 point low approach joseki. Black plays at the 3-4 point (move 1), White approaches low (move 2), Black extends along the bottom (move 3), and play continues with White jumping out (move 4), Black blocking (move 5), and White extending (move 6). The result gives Black a solid corner while White develops outward influence.

---

## Middle Game

The **middle game** (中盤, chuban) is the most complex and dynamic phase. The frameworks established in the opening are now contested through fighting — attacking, defending, invading, and reducing.

### Key Principles

- **Attack to gain profit elsewhere** — The primary purpose of an attack is rarely to kill the opponent's group. Instead, attack to build territory or influence as a side benefit. Trying to kill everything leads to overplay and thin positions.

- **Keep your groups connected and strong** — Weak groups are a liability. Before attacking, make sure your own groups are secure. See [Basic Tactics](basic-tactics.md) for connection techniques.

- **The best attack gives you territory while threatening the opponent** — If your attack forces the opponent to run with a weak group while you build a wall facing your own potential territory, you've gained on both fronts.

- **Know when to tenuki (play elsewhere)** — Not every local situation needs an immediate response. Sometimes the biggest move on the board is in an entirely different area. The ability to tenuki at the right moment separates strong players from average ones. See [Glossary: Tenuki](glossary.md#tenuki).

- **Read before you play** — The middle game rewards deep reading (calculating sequences ahead). Develop reading skill through [tsumego practice](basic-tactics.md#life-and-death-tsumego).

For detailed coverage of middle-game strategy, see [Strategy](strategy.md). For tactical techniques like ladders, nets, and life-and-death, see [Basic Tactics](basic-tactics.md).

---

## Yose (Endgame)

The **yose** (寄せ) is the final phase of the game, where players fill in the boundaries between territories. It may seem mundane compared to the dramatic battles of the middle game, but **close games are won and lost in the yose**. A difference of 5-10 points from accurate endgame play is common — more than enough to swing the result.

### Key Concepts

- **Counting move values**: Each boundary move has a specific point value. Learning to count these values accurately is essential.
- **Play the biggest moves first**: Always look across the whole board for the largest remaining endgame move.
- **Sente endgame moves are worth roughly double**: A move played in sente (forcing a response) allows you to then play the next biggest move as well. See [Strategy: Sente and Gote](strategy.md#sente-and-gote-initiative).
- **Reverse sente**: A gote move that prevents a sente move by the opponent. These are especially valuable because they deny the opponent a double-value sente sequence.

See [Glossary: Yose](glossary.md#yose) for the term definition.

### Example: A 4-Point Endgame Move

The following diagram shows a boundary position where one move changes the score by 4 points. The left board shows the position before the move; the right board shows the result after Black plays.

<svg viewBox="0 0 400 180" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <defs>
    <radialGradient id="bk" cx="40%" cy="35%" r="50%">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
    <radialGradient id="wt" cx="40%" cy="35%" r="50%">
      <stop offset="0%" stop-color="#FFF"/>
      <stop offset="100%" stop-color="#EEE"/>
    </radialGradient>
  </defs>
  
  <!-- BEFORE -->
  <text x="90" y="15" font-size="12" fill="#333" text-anchor="middle" font-weight="bold">Before</text>
  <rect x="10" y="20" width="170" height="150" fill="#DCB35C"/>
  <g stroke="#333" stroke-width="1">
    <line x1="30" y1="40" x2="30" y2="150"/>
    <line x1="60" y1="40" x2="60" y2="150"/>
    <line x1="90" y1="40" x2="90" y2="150"/>
    <line x1="120" y1="40" x2="120" y2="150"/>
    <line x1="150" y1="40" x2="150" y2="150"/>
    <line x1="30" y1="40" x2="150" y2="40"/>
    <line x1="30" y1="70" x2="150" y2="70"/>
    <line x1="30" y1="100" x2="150" y2="100"/>
    <line x1="30" y1="130" x2="150" y2="130"/>
    <line x1="30" y1="150" x2="150" y2="150"/>
  </g>
  <!-- Board edge -->
  <line x1="155" y1="35" x2="155" y2="155" stroke="#333" stroke-width="3"/>
  
  <!-- Black stones (left side wall) -->
  <circle cx="60" cy="40" r="12" fill="url(#bk)"/>
  <circle cx="60" cy="70" r="12" fill="url(#bk)"/>
  <circle cx="60" cy="100" r="12" fill="url(#bk)"/>
  <circle cx="60" cy="130" r="12" fill="url(#bk)"/>
  
  <!-- White stones (right side wall) -->
  <circle cx="120" cy="40" r="12" fill="url(#wt)" stroke="#999" stroke-width="1"/>
  <circle cx="120" cy="70" r="12" fill="url(#wt)" stroke="#999" stroke-width="1"/>
  <circle cx="120" cy="100" r="12" fill="url(#wt)" stroke="#999" stroke-width="1"/>
  <circle cx="120" cy="130" r="12" fill="url(#wt)" stroke="#999" stroke-width="1"/>
  
  <!-- Contested points -->
  <rect x="84" y="35" width="12" height="12" fill="none" stroke="#C44" stroke-width="1.5" stroke-dasharray="3,2"/>
  <rect x="84" y="65" width="12" height="12" fill="none" stroke="#C44" stroke-width="1.5" stroke-dasharray="3,2"/>
  <rect x="84" y="95" width="12" height="12" fill="none" stroke="#C44" stroke-width="1.5" stroke-dasharray="3,2"/>
  <rect x="84" y="125" width="12" height="12" fill="none" stroke="#C44" stroke-width="1.5" stroke-dasharray="3,2"/>
  <text x="90" y="160" font-size="8" fill="#C44" text-anchor="middle">contested</text>
  
  <!-- Arrow -->
  <text x="200" y="95" font-size="24" fill="#333">&#8594;</text>
  
  <!-- AFTER -->
  <text x="310" y="15" font-size="12" fill="#333" text-anchor="middle" font-weight="bold">After Black plays</text>
  <rect x="220" y="20" width="170" height="150" fill="#DCB35C"/>
  <g stroke="#333" stroke-width="1">
    <line x1="240" y1="40" x2="240" y2="150"/>
    <line x1="270" y1="40" x2="270" y2="150"/>
    <line x1="300" y1="40" x2="300" y2="150"/>
    <line x1="330" y1="40" x2="330" y2="150"/>
    <line x1="360" y1="40" x2="360" y2="150"/>
    <line x1="240" y1="40" x2="360" y2="40"/>
    <line x1="240" y1="70" x2="360" y2="70"/>
    <line x1="240" y1="100" x2="360" y2="100"/>
    <line x1="240" y1="130" x2="360" y2="130"/>
    <line x1="240" y1="150" x2="360" y2="150"/>
  </g>
  <!-- Board edge -->
  <line x1="365" y1="35" x2="365" y2="155" stroke="#333" stroke-width="3"/>
  
  <!-- Black stones (wall + new move) -->
  <circle cx="270" cy="40" r="12" fill="url(#bk)"/>
  <circle cx="270" cy="70" r="12" fill="url(#bk)"/>
  <circle cx="270" cy="100" r="12" fill="url(#bk)"/>
  <circle cx="270" cy="130" r="12" fill="url(#bk)"/>
  <!-- New black stone -->
  <circle cx="300" cy="40" r="12" fill="url(#bk)"/>
  <text x="300" y="44" font-size="9" fill="white" text-anchor="middle" font-weight="bold">new</text>
  <circle cx="300" cy="70" r="12" fill="url(#bk)"/>
  <circle cx="300" cy="100" r="12" fill="url(#bk)"/>
  <circle cx="300" cy="130" r="12" fill="url(#bk)"/>
  
  <!-- White stones -->
  <circle cx="330" cy="40" r="12" fill="url(#wt)" stroke="#999" stroke-width="1"/>
  <circle cx="330" cy="70" r="12" fill="url(#wt)" stroke="#999" stroke-width="1"/>
  <circle cx="330" cy="100" r="12" fill="url(#wt)" stroke="#999" stroke-width="1"/>
  <circle cx="330" cy="130" r="12" fill="url(#wt)" stroke="#999" stroke-width="1"/>
  
  <!-- Territory markers for Black -->
  <text x="300" y="165" font-size="9" fill="#338" text-anchor="middle">+4 for Black</text>
</svg>

**Diagram**: On the left, the boundary between Black and White is undecided along the middle column. If Black plays first, Black pushes the boundary rightward, gaining 4 points (the four intersections in the middle column become Black's territory). If White played first instead, White would gain those 4 points — making the total swing of this move worth 8 points.

---

## Studying Professional Games

One of the most effective ways to improve at all phases of Go is to study professional games. Here are some approaches:

- **Guess the next move**: Play through a professional game and try to predict each move before looking. This trains your sense of direction and priorities.
- **Focus on one phase**: If you want to improve your opening, study the first 50 moves of many games. For endgame, study the last 100 moves.
- **Use AI review tools**: Modern tools like **KataGo** and **Lizzie** can show you the win rate at each move and suggest alternatives. This makes game review far more productive. See [Resources](resources.md) for software recommendations and [Playing Go](playing-go.md) for AI tool details.
- **Study commented games**: Books and websites with expert commentary on professional games provide insight that raw AI analysis does not — the "why" behind the moves.

---

## See Also

- [Strategy](strategy.md) — Strategic principles in depth
- [Basic Tactics](basic-tactics.md) — Tactical techniques for fighting
- [Resources](resources.md) — Books and tools for study
- [Glossary](glossary.md) — Definitions of Go terms
