[Home](README.md) > Basic Tactics

# Basic Tactics

Tactics are the building blocks of Go. Before you can plan a grand strategy, you need to understand how stones live, die, and interact on a local level. This page covers every fundamental tactical concept you need, with diagrams to make each one concrete.

If you are brand new to Go, start with the [Introduction](introduction.md) to learn the rules first, then come back here.

---

## 1. Liberties

A **liberty** is an empty point directly adjacent to a stone --- horizontally or vertically, **not** diagonally. Liberties are the "breathing room" for your stones. When a stone or connected group has zero liberties left, it is captured and removed from the board.

The number of liberties a stone has depends on its position:

- **Center stone**: 4 liberties
- **Edge stone**: 3 liberties
- **Corner stone**: 2 liberties

This is why corner and edge stones are easier to capture --- they start with fewer liberties.

<svg viewBox="0 0 460 160" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <!-- Board backgrounds -->
  <rect x="0" y="0" width="150" height="160" rx="4" fill="#DCB35C"/>
  <rect x="155" y="0" width="150" height="160" rx="4" fill="#DCB35C"/>
  <rect x="310" y="0" width="150" height="160" rx="4" fill="#DCB35C"/>

  <!-- CENTER STONE (4 liberties) -->
  <!-- Grid lines -->
  <line x1="25" y1="30" x2="125" y2="30" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="55" x2="125" y2="55" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="80" x2="125" y2="80" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="105" x2="125" y2="105" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="130" x2="125" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="30" x2="25" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="50" y1="30" x2="50" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="75" y1="30" x2="75" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="100" y1="30" x2="100" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="125" y1="30" x2="125" y2="130" stroke="#333" stroke-width="1"/>
  <!-- Black stone in center -->
  <defs>
    <radialGradient id="black-stone" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
    <radialGradient id="white-stone" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#FFF"/>
      <stop offset="100%" stop-color="#EEE"/>
    </radialGradient>
  </defs>
  <circle cx="75" cy="80" r="11" fill="url(#black-stone)"/>
  <!-- Liberty markers -->
  <circle cx="75" cy="55" r="5" fill="#4CAF50" opacity="0.8"/>
  <circle cx="75" cy="105" r="5" fill="#4CAF50" opacity="0.8"/>
  <circle cx="50" cy="80" r="5" fill="#4CAF50" opacity="0.8"/>
  <circle cx="100" cy="80" r="5" fill="#4CAF50" opacity="0.8"/>
  <text x="75" y="150" text-anchor="middle" font-size="10" fill="#333">Center: 4 liberties</text>

  <!-- EDGE STONE (3 liberties) -->
  <line x1="180" y1="30" x2="280" y2="30" stroke="#333" stroke-width="1"/>
  <line x1="180" y1="55" x2="280" y2="55" stroke="#333" stroke-width="1"/>
  <line x1="180" y1="80" x2="280" y2="80" stroke="#333" stroke-width="1"/>
  <line x1="180" y1="105" x2="280" y2="105" stroke="#333" stroke-width="1"/>
  <line x1="180" y1="130" x2="280" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="180" y1="30" x2="180" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="205" y1="30" x2="205" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="230" y1="30" x2="230" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="255" y1="30" x2="255" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="280" y1="30" x2="280" y2="130" stroke="#333" stroke-width="1"/>
  <!-- Black stone on edge -->
  <circle cx="180" cy="80" r="11" fill="url(#black-stone)"/>
  <!-- Liberty markers -->
  <circle cx="180" cy="55" r="5" fill="#4CAF50" opacity="0.8"/>
  <circle cx="180" cy="105" r="5" fill="#4CAF50" opacity="0.8"/>
  <circle cx="205" cy="80" r="5" fill="#4CAF50" opacity="0.8"/>
  <text x="230" y="150" text-anchor="middle" font-size="10" fill="#333">Edge: 3 liberties</text>

  <!-- CORNER STONE (2 liberties) -->
  <line x1="335" y1="30" x2="435" y2="30" stroke="#333" stroke-width="1"/>
  <line x1="335" y1="55" x2="435" y2="55" stroke="#333" stroke-width="1"/>
  <line x1="335" y1="80" x2="435" y2="80" stroke="#333" stroke-width="1"/>
  <line x1="335" y1="105" x2="435" y2="105" stroke="#333" stroke-width="1"/>
  <line x1="335" y1="130" x2="435" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="335" y1="30" x2="335" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="360" y1="30" x2="360" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="385" y1="30" x2="385" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="410" y1="30" x2="410" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="435" y1="30" x2="435" y2="130" stroke="#333" stroke-width="1"/>
  <!-- Black stone in corner -->
  <circle cx="335" cy="30" r="11" fill="url(#black-stone)"/>
  <!-- Liberty markers -->
  <circle cx="360" cy="30" r="5" fill="#4CAF50" opacity="0.8"/>
  <circle cx="335" cy="55" r="5" fill="#4CAF50" opacity="0.8"/>
  <text x="385" y="150" text-anchor="middle" font-size="10" fill="#333">Corner: 2 liberties</text>
</svg>

**Practical advice:** Connected stones share liberties. A chain of two stones in the center has 6 liberties, not 8, because they share the connection point. Building connected groups increases your total liberties and makes your stones harder to capture. Always count liberties during tactical fights --- the player with more liberties in a capturing race wins.

For more on how stones connect, see [Introduction](introduction.md).

---

## 2. Capturing Stones

When you fill in the **last liberty** of a stone or group, those stones are **captured** --- removed from the board and kept as prisoners. Capturing is the most fundamental tactical action in Go.

<svg viewBox="0 0 330 160" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <defs>
    <radialGradient id="bs2" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
    <radialGradient id="ws2" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#FFF"/>
      <stop offset="100%" stop-color="#EEE"/>
    </radialGradient>
  </defs>

  <!-- BEFORE -->
  <rect x="0" y="0" width="155" height="160" rx="4" fill="#DCB35C"/>
  <text x="78" y="15" text-anchor="middle" font-size="11" font-weight="bold" fill="#333">BEFORE</text>
  <line x1="20" y1="35" x2="135" y2="35" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="60" x2="135" y2="60" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="85" x2="135" y2="85" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="110" x2="135" y2="110" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="135" x2="135" y2="135" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="35" x2="20" y2="135" stroke="#333" stroke-width="1"/>
  <line x1="45" y1="35" x2="45" y2="135" stroke="#333" stroke-width="1"/>
  <line x1="70" y1="35" x2="70" y2="135" stroke="#333" stroke-width="1"/>
  <line x1="95" y1="35" x2="95" y2="135" stroke="#333" stroke-width="1"/>
  <line x1="120" y1="35" x2="120" y2="135" stroke="#333" stroke-width="1"/>
  <line x1="135" y1="35" x2="135" y2="135" stroke="#333" stroke-width="1"/>
  <!-- Black stone (target) -->
  <circle cx="70" cy="85" r="11" fill="url(#bs2)"/>
  <!-- White stones surrounding (3 of 4) -->
  <circle cx="70" cy="60" r="11" fill="url(#ws2)" stroke="#999" stroke-width="1"/>
  <circle cx="45" cy="85" r="11" fill="url(#ws2)" stroke="#999" stroke-width="1"/>
  <circle cx="70" cy="110" r="11" fill="url(#ws2)" stroke="#999" stroke-width="1"/>
  <!-- Last liberty marked -->
  <circle cx="95" cy="85" r="5" fill="#4CAF50" opacity="0.8"/>
  <text x="95" y="75" text-anchor="middle" font-size="8" fill="#C62828">last liberty</text>

  <!-- AFTER -->
  <rect x="175" y="0" width="155" height="160" rx="4" fill="#DCB35C"/>
  <text x="253" y="15" text-anchor="middle" font-size="11" font-weight="bold" fill="#333">AFTER</text>
  <line x1="195" y1="35" x2="310" y2="35" stroke="#333" stroke-width="1"/>
  <line x1="195" y1="60" x2="310" y2="60" stroke="#333" stroke-width="1"/>
  <line x1="195" y1="85" x2="310" y2="85" stroke="#333" stroke-width="1"/>
  <line x1="195" y1="110" x2="310" y2="110" stroke="#333" stroke-width="1"/>
  <line x1="195" y1="135" x2="310" y2="135" stroke="#333" stroke-width="1"/>
  <line x1="195" y1="35" x2="195" y2="135" stroke="#333" stroke-width="1"/>
  <line x1="220" y1="35" x2="220" y2="135" stroke="#333" stroke-width="1"/>
  <line x1="245" y1="35" x2="245" y2="135" stroke="#333" stroke-width="1"/>
  <line x1="270" y1="35" x2="270" y2="135" stroke="#333" stroke-width="1"/>
  <line x1="295" y1="35" x2="295" y2="135" stroke="#333" stroke-width="1"/>
  <line x1="310" y1="35" x2="310" y2="135" stroke="#333" stroke-width="1"/>
  <!-- White stones (all 4 now) -->
  <circle cx="245" cy="60" r="11" fill="url(#ws2)" stroke="#999" stroke-width="1"/>
  <circle cx="220" cy="85" r="11" fill="url(#ws2)" stroke="#999" stroke-width="1"/>
  <circle cx="245" cy="110" r="11" fill="url(#ws2)" stroke="#999" stroke-width="1"/>
  <circle cx="270" cy="85" r="11" fill="url(#ws2)" stroke="#999" stroke-width="1"/>
  <!-- Mark where black was captured -->
  <rect x="240" y="80" width="10" height="10" fill="none" stroke="#C62828" stroke-width="2"/>
  <text x="245" y="75" text-anchor="middle" font-size="8" fill="#C62828">captured!</text>
</svg>

In the "Before" diagram, the black stone has only **one liberty** remaining (the green dot). White plays on that point, and the black stone is removed. The small red square in the "After" diagram marks where the black stone used to be.

**Practical advice:** Look for opponent stones with few liberties. Even threatening to capture (putting a stone in [atari](#atari)) creates pressure. Captured stones count as points at the end of the game. See the [Glossary](glossary.md#atari) for related terms.

---

## 3. Atari

A stone or group with **only one liberty remaining** is said to be **in atari**. This is a direct threat to capture on the next move. The Japanese word literally means "a hit."

When your stones are in atari, you generally have three options:

1. **Extend** --- play on the last liberty to gain more liberties
2. **Connect** --- join to a friendly group that has more liberties
3. **Sacrifice** --- sometimes letting stones be captured is the best move

When you put your opponent in atari, they must respond or lose those stones. This makes atari a powerful forcing move. However, don't chase ataris mindlessly --- every atari you play that the opponent escapes from gives them an extra stone on the board.

**Practical advice:** The proverb says "Don't atari mindlessly." Every time you atari and your opponent extends, they get stronger. Only atari when you have a clear follow-up plan --- a [ladder](#ladders-shicho), a [net](#nets-geta), or when it forces your opponent into a worse shape.

---

## 4. Eyes and Life

An **eye** is an empty point completely surrounded by one player's stones. A group with **two separate eyes** is **unconditionally alive** --- it can never be captured, no matter what the opponent does. This is because the opponent cannot fill both eyes simultaneously; filling one eye would be suicide (the group still has the other eye as a liberty).

<svg viewBox="0 0 330 175" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <defs>
    <radialGradient id="bs4" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
  </defs>

  <!-- TWO EYES (Alive) -->
  <rect x="0" y="0" width="155" height="175" rx="4" fill="#DCB35C"/>
  <text x="78" y="15" text-anchor="middle" font-size="11" font-weight="bold" fill="#1B5E20">ALIVE (Two Eyes)</text>
  <line x1="15" y1="35" x2="140" y2="35" stroke="#333" stroke-width="1"/>
  <line x1="15" y1="60" x2="140" y2="60" stroke="#333" stroke-width="1"/>
  <line x1="15" y1="85" x2="140" y2="85" stroke="#333" stroke-width="1"/>
  <line x1="15" y1="110" x2="140" y2="110" stroke="#333" stroke-width="1"/>
  <line x1="15" y1="135" x2="140" y2="135" stroke="#333" stroke-width="1"/>
  <line x1="15" y1="160" x2="140" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="15" y1="35" x2="15" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="35" x2="40" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="65" y1="35" x2="65" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="90" y1="35" x2="90" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="115" y1="35" x2="115" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="140" y1="35" x2="140" y2="160" stroke="#333" stroke-width="1"/>
  <!-- Black group forming two eyes along the edge -->
  <circle cx="15" cy="60" r="11" fill="url(#bs4)"/>
  <circle cx="40" cy="60" r="11" fill="url(#bs4)"/>
  <circle cx="65" cy="60" r="11" fill="url(#bs4)"/>
  <circle cx="90" cy="60" r="11" fill="url(#bs4)"/>
  <circle cx="115" cy="60" r="11" fill="url(#bs4)"/>
  <circle cx="15" cy="85" r="11" fill="url(#bs4)"/>
  <circle cx="65" cy="85" r="11" fill="url(#bs4)"/>
  <circle cx="115" cy="85" r="11" fill="url(#bs4)"/>
  <circle cx="15" cy="110" r="11" fill="url(#bs4)"/>
  <circle cx="40" cy="110" r="11" fill="url(#bs4)"/>
  <circle cx="65" cy="110" r="11" fill="url(#bs4)"/>
  <circle cx="90" cy="110" r="11" fill="url(#bs4)"/>
  <circle cx="115" cy="110" r="11" fill="url(#bs4)"/>
  <!-- Eye 1 marker -->
  <rect x="33" y="78" width="14" height="14" fill="#2196F3" opacity="0.5" rx="2"/>
  <text x="40" y="89" text-anchor="middle" font-size="8" fill="#FFF" font-weight="bold">E</text>
  <!-- Eye 2 marker -->
  <rect x="83" y="78" width="14" height="14" fill="#2196F3" opacity="0.5" rx="2"/>
  <text x="90" y="89" text-anchor="middle" font-size="8" fill="#FFF" font-weight="bold">E</text>
  <text x="78" y="172" text-anchor="middle" font-size="9" fill="#1B5E20">Two eyes = unconditionally alive</text>

  <!-- ONE EYE (Dead) -->
  <rect x="175" y="0" width="155" height="175" rx="4" fill="#DCB35C"/>
  <text x="253" y="15" text-anchor="middle" font-size="11" font-weight="bold" fill="#C62828">DEAD (One Eye)</text>
  <line x1="190" y1="35" x2="315" y2="35" stroke="#333" stroke-width="1"/>
  <line x1="190" y1="60" x2="315" y2="60" stroke="#333" stroke-width="1"/>
  <line x1="190" y1="85" x2="315" y2="85" stroke="#333" stroke-width="1"/>
  <line x1="190" y1="110" x2="315" y2="110" stroke="#333" stroke-width="1"/>
  <line x1="190" y1="135" x2="315" y2="135" stroke="#333" stroke-width="1"/>
  <line x1="190" y1="160" x2="315" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="190" y1="35" x2="190" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="215" y1="35" x2="215" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="240" y1="35" x2="240" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="265" y1="35" x2="265" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="290" y1="35" x2="290" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="315" y1="35" x2="315" y2="160" stroke="#333" stroke-width="1"/>
  <!-- Black group with one eye -->
  <circle cx="190" cy="60" r="11" fill="url(#bs4)"/>
  <circle cx="215" cy="60" r="11" fill="url(#bs4)"/>
  <circle cx="240" cy="60" r="11" fill="url(#bs4)"/>
  <circle cx="265" cy="60" r="11" fill="url(#bs4)"/>
  <circle cx="190" cy="85" r="11" fill="url(#bs4)"/>
  <circle cx="265" cy="85" r="11" fill="url(#bs4)"/>
  <circle cx="190" cy="110" r="11" fill="url(#bs4)"/>
  <circle cx="215" cy="110" r="11" fill="url(#bs4)"/>
  <circle cx="240" cy="110" r="11" fill="url(#bs4)"/>
  <circle cx="265" cy="110" r="11" fill="url(#bs4)"/>
  <!-- Single eye marker -->
  <rect x="208" y="78" width="14" height="14" fill="#2196F3" opacity="0.5" rx="2"/>
  <text x="215" y="89" text-anchor="middle" font-size="8" fill="#FFF" font-weight="bold">E</text>
  <!-- Only one big space - opponent can fill -->
  <circle cx="240" cy="85" r="4" fill="#C62828" opacity="0.6"/>
  <text x="253" y="172" text-anchor="middle" font-size="9" fill="#C62828">One eye = can be killed</text>
</svg>

The left diagram shows a black group with **two eyes** (marked "E" in blue). White can never play in either eye, because doing so would be self-capture with the group still having the other eye. The right diagram shows a group with only **one eye** and a larger internal space. White can eventually fill the non-eye points and then capture the entire group.

**Practical advice:** When your group is under attack, your first priority is to make two eyes. When attacking, your goal is to prevent the opponent from making two eyes. This is the core of [Life and Death](#life-and-death-tsumego) problems. See [Glossary](glossary.md#eye) for more on eye terminology.

---

## 5. False Eyes

A **false eye** looks like an eye but isn't one. It occurs when the diagonal points around the "eye" are controlled by the opponent. Even though the empty point is surrounded by your stones on all four sides, the opponent can eventually collapse the formation.

<svg viewBox="0 0 200 195" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <defs>
    <radialGradient id="bs5" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
    <radialGradient id="ws5" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#FFF"/>
      <stop offset="100%" stop-color="#EEE"/>
    </radialGradient>
  </defs>
  <rect x="0" y="0" width="200" height="195" rx="4" fill="#DCB35C"/>
  <text x="100" y="15" text-anchor="middle" font-size="11" font-weight="bold" fill="#C62828">False Eye</text>

  <!-- Grid -->
  <line x1="20" y1="35" x2="180" y2="35" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="60" x2="180" y2="60" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="85" x2="180" y2="85" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="110" x2="180" y2="110" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="135" x2="180" y2="135" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="160" x2="180" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="35" x2="20" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="45" y1="35" x2="45" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="70" y1="35" x2="70" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="95" y1="35" x2="95" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="120" y1="35" x2="120" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="145" y1="35" x2="145" y2="160" stroke="#333" stroke-width="1"/>
  <line x1="170" y1="35" x2="170" y2="160" stroke="#333" stroke-width="1"/>

  <!-- Black group that bends, creating a false eye at 95,85 -->
  <circle cx="70" cy="60" r="11" fill="url(#bs5)"/>
  <circle cx="95" cy="60" r="11" fill="url(#bs5)"/>
  <circle cx="120" cy="60" r="11" fill="url(#bs5)"/>
  <circle cx="70" cy="85" r="11" fill="url(#bs5)"/>
  <!-- false eye at 95,85 -->
  <circle cx="120" cy="85" r="11" fill="url(#bs5)"/>
  <circle cx="70" cy="110" r="11" fill="url(#bs5)"/>
  <circle cx="95" cy="110" r="11" fill="url(#bs5)"/>
  <circle cx="120" cy="110" r="11" fill="url(#bs5)"/>

  <!-- White stones on critical diagonals -->
  <circle cx="45" cy="60" r="11" fill="url(#ws5)" stroke="#999" stroke-width="1"/>
  <circle cx="45" cy="110" r="11" fill="url(#ws5)" stroke="#999" stroke-width="1"/>

  <!-- Mark the false eye -->
  <circle cx="95" cy="85" r="6" fill="none" stroke="#C62828" stroke-width="2"/>
  <text x="95" y="88" text-anchor="middle" font-size="7" fill="#C62828" font-weight="bold">?</text>

  <!-- Mark critical diagonals -->
  <polygon points="42,57 48,57 45,51" fill="#FF9800" opacity="0.8"/>
  <polygon points="42,107 48,107 45,101" fill="#FF9800" opacity="0.8"/>

  <text x="100" y="185" text-anchor="middle" font-size="9" fill="#333">Orange triangles: enemy-controlled diagonals</text>
</svg>

The point marked with "?" looks like an eye --- it is surrounded by black stones on all four orthogonal sides. But two of the diagonal positions (marked with orange triangles) are occupied by white stones. This means white can eventually collapse the eye by capturing adjacent black stones.

**The rule for false eyes:** For a center eye, you need at least **three of four** diagonals to be friendly. For an edge eye, you need **both** diagonals. For a corner eye, the **single** diagonal must be friendly.

**Practical advice:** When counting your eyes, always check the diagonals. A group with one real eye and one false eye is **dead**. When attacking, placing stones on the diagonals of your opponent's potential eyes is a powerful technique.

---

## 6. Life and Death (Tsumego)

**Tsumego** (literally "life-and-death problems") are puzzles where you must determine whether a group can live, die, or be killed with correct play. This is widely considered the **single best way to improve at Go**.

In a tsumego problem, you are given a position and asked: "Black to play and live" or "White to play and kill." You must read out the sequences --- if Black plays here, White responds there, and so on --- to find the correct answer.

**Why tsumego is so important:**

- It trains your **reading** ability (calculating moves ahead)
- It teaches you to recognize **eye shapes** and vital points
- It improves your **intuition** for life-and-death in real games
- Even 5 minutes of daily practice creates steady improvement

**How to practice:**

- Start with very easy problems (one-move solutions)
- Try to solve without placing stones on a board
- Gradually increase difficulty as patterns become familiar
- See [Resources](resources.md) for recommended tsumego books and websites

**Practical advice:** Professional players often say they solved thousands of tsumego problems growing up. You don't need to go that far, but doing even a few problems per day will dramatically improve your tactical vision. Many free websites and apps offer graded tsumego collections.

---

## 7. Ladders (Shicho)

A **ladder** (Japanese: *shicho*) is a capturing technique where you repeatedly put a stone or group in atari, chasing it across the board in a zigzag pattern. The fleeing stones gain one liberty with each move, but the attacker immediately reduces it back to one.

<svg viewBox="0 0 250 250" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <defs>
    <radialGradient id="bs7" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
    <radialGradient id="ws7" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#FFF"/>
      <stop offset="100%" stop-color="#EEE"/>
    </radialGradient>
  </defs>
  <rect x="0" y="0" width="250" height="250" rx="4" fill="#DCB35C"/>
  <text x="125" y="15" text-anchor="middle" font-size="11" font-weight="bold" fill="#333">Ladder Sequence</text>

  <!-- 7x7 grid -->
  <line x1="25" y1="30" x2="205" y2="30" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="60" x2="205" y2="60" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="90" x2="205" y2="90" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="120" x2="205" y2="120" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="150" x2="205" y2="150" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="180" x2="205" y2="180" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="210" x2="205" y2="210" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="30" x2="25" y2="210" stroke="#333" stroke-width="1"/>
  <line x1="55" y1="30" x2="55" y2="210" stroke="#333" stroke-width="1"/>
  <line x1="85" y1="30" x2="85" y2="210" stroke="#333" stroke-width="1"/>
  <line x1="115" y1="30" x2="115" y2="210" stroke="#333" stroke-width="1"/>
  <line x1="145" y1="30" x2="145" y2="210" stroke="#333" stroke-width="1"/>
  <line x1="175" y1="30" x2="175" y2="210" stroke="#333" stroke-width="1"/>
  <line x1="205" y1="30" x2="205" y2="210" stroke="#333" stroke-width="1"/>

  <!-- Initial position: White stone being chased -->
  <!-- Starting white atari setup -->
  <circle cx="115" cy="60" r="12" fill="url(#bs7)"/>
  <circle cx="85" cy="90" r="12" fill="url(#bs7)"/>
  <circle cx="115" cy="90" r="12" fill="url(#ws7)" stroke="#999" stroke-width="1"/>

  <!-- Move 1: White tries to escape -->
  <circle cx="145" cy="90" r="12" fill="url(#ws7)" stroke="#999" stroke-width="1"/>
  <text x="145" y="94" text-anchor="middle" font-size="9" fill="#333" font-weight="bold">2</text>

  <!-- Move 1: Black atari -->
  <circle cx="145" cy="60" r="12" fill="url(#bs7)"/>
  <text x="145" y="64" text-anchor="middle" font-size="9" fill="#FFF" font-weight="bold">1</text>

  <!-- Move 3: Black atari again -->
  <circle cx="175" cy="120" r="12" fill="url(#bs7)"/>
  <text x="175" y="124" text-anchor="middle" font-size="9" fill="#FFF" font-weight="bold">3</text>

  <!-- Move 2: White escapes down -->
  <circle cx="145" cy="120" r="12" fill="url(#ws7)" stroke="#999" stroke-width="1"/>
  <text x="145" y="124" text-anchor="middle" font-size="9" fill="#333" font-weight="bold">4</text>

  <!-- Move 5: Black continues -->
  <circle cx="175" cy="150" r="12" fill="url(#bs7)"/>
  <text x="175" y="154" text-anchor="middle" font-size="9" fill="#FFF" font-weight="bold">5</text>

  <!-- Move 4: White keeps running -->
  <circle cx="145" cy="150" r="12" fill="url(#ws7)" stroke="#999" stroke-width="1"/>
  <text x="145" y="154" text-anchor="middle" font-size="9" fill="#333" font-weight="bold">6</text>

  <!-- Arrow showing zigzag direction -->
  <line x1="120" y1="225" x2="190" y2="225" stroke="#333" stroke-width="1" marker-end="url(#arrowhead)"/>
  <text x="125" y="240" text-anchor="middle" font-size="9" fill="#333">Zigzag chase toward edge</text>
</svg>

The ladder works because at every step, the fleeing group has only one liberty, and the attacker can always reduce it back to one. The chase continues diagonally across the board until the stones reach the edge and are captured.

**Ladder breakers:** A ladder only works if the path to the edge is clear. If the fleeing player has a friendly stone somewhere along the ladder path, the fleeing stones will connect to it and gain extra liberties, breaking the ladder. Before starting a ladder, you must **read the whole path** to make sure it works.

The proverb says: **"If you don't know ladders, don't play Go."** Ladders are that fundamental.

**Practical advice:** Always check for ladder breakers before committing to a ladder. A failed ladder is catastrophic --- you've played many stones that accomplish nothing while your opponent builds a wall. On the flip side, having a ladder breaker in place can make faraway stones unexpectedly valuable. See the [Glossary](glossary.md#ladder) for more.

---

## 8. Nets (Geta)

A **net** (Japanese: *geta*, meaning "wooden clog") captures stones by loosely surrounding them so they cannot escape in any direction. Unlike a ladder, which chases stones across the board, a net captures from a distance.

<svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <defs>
    <radialGradient id="bs8" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
    <radialGradient id="ws8" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#FFF"/>
      <stop offset="100%" stop-color="#EEE"/>
    </radialGradient>
  </defs>
  <rect x="0" y="0" width="200" height="200" rx="4" fill="#DCB35C"/>
  <text x="100" y="15" text-anchor="middle" font-size="11" font-weight="bold" fill="#333">Net (Geta)</text>

  <!-- 6x6 grid -->
  <line x1="20" y1="35" x2="170" y2="35" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="65" x2="170" y2="65" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="95" x2="170" y2="95" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="125" x2="170" y2="125" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="155" x2="170" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="185" x2="170" y2="185" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="35" x2="20" y2="185" stroke="#333" stroke-width="1"/>
  <line x1="50" y1="35" x2="50" y2="185" stroke="#333" stroke-width="1"/>
  <line x1="80" y1="35" x2="80" y2="185" stroke="#333" stroke-width="1"/>
  <line x1="110" y1="35" x2="110" y2="185" stroke="#333" stroke-width="1"/>
  <line x1="140" y1="35" x2="140" y2="185" stroke="#333" stroke-width="1"/>
  <line x1="170" y1="35" x2="170" y2="185" stroke="#333" stroke-width="1"/>

  <!-- White stone being netted -->
  <circle cx="80" cy="95" r="12" fill="url(#ws8)" stroke="#999" stroke-width="1"/>

  <!-- Black "net" stones -->
  <circle cx="50" cy="65" r="12" fill="url(#bs8)"/>
  <circle cx="80" cy="65" r="12" fill="url(#bs8)"/>
  <circle cx="50" cy="95" r="12" fill="url(#bs8)"/>
  <circle cx="50" cy="125" r="12" fill="url(#bs8)"/>

  <!-- The key net stone -->
  <circle cx="110" cy="125" r="12" fill="url(#bs8)"/>
  <rect x="102" y="117" width="16" height="16" fill="none" stroke="#FF9800" stroke-width="2.5" rx="2"/>

  <text x="100" y="195" text-anchor="middle" font-size="9" fill="#333">Orange box: key net stone</text>
</svg>

The white stone in the center has liberties, but it cannot escape. If white plays right, black blocks from below. If white plays down, black blocks from the right. The key "net" stone (marked with the orange box) covers the diagonal escape route, making the capture inescapable.

**Net vs. Ladder:** A net is usually **better** than a ladder because:
- It doesn't depend on a clear path across the board (no ladder breakers)
- It uses fewer stones
- The opponent cannot escape regardless of which direction they try

**Practical advice:** When you see a chance to capture, always check if a net works before defaulting to a ladder. Nets are more efficient and less risky. See the [Glossary](glossary.md#net) for the full definition.

---

## 9. Snapback

A **snapback** is a sacrifice technique. You allow the opponent to capture one or more of your stones, but the resulting shape allows you to immediately recapture a larger group. It is one of the most satisfying tactical patterns in Go.

<svg viewBox="0 0 450 165" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <defs>
    <radialGradient id="bs9" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
    <radialGradient id="ws9" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#FFF"/>
      <stop offset="100%" stop-color="#EEE"/>
    </radialGradient>
  </defs>

  <!-- Step 1 -->
  <rect x="0" y="0" width="140" height="165" rx="4" fill="#DCB35C"/>
  <text x="70" y="14" text-anchor="middle" font-size="10" font-weight="bold" fill="#333">Step 1: Setup</text>
  <line x1="15" y1="30" x2="125" y2="30" stroke="#333" stroke-width="1"/>
  <line x1="15" y1="55" x2="125" y2="55" stroke="#333" stroke-width="1"/>
  <line x1="15" y1="80" x2="125" y2="80" stroke="#333" stroke-width="1"/>
  <line x1="15" y1="105" x2="125" y2="105" stroke="#333" stroke-width="1"/>
  <line x1="15" y1="130" x2="125" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="15" y1="30" x2="15" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="40" y1="30" x2="40" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="65" y1="30" x2="65" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="90" y1="30" x2="90" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="125" y1="30" x2="125" y2="130" stroke="#333" stroke-width="1"/>
  <!-- Black stones surrounding with gap -->
  <circle cx="40" cy="55" r="10" fill="url(#bs9)"/>
  <circle cx="65" cy="55" r="10" fill="url(#bs9)"/>
  <circle cx="90" cy="55" r="10" fill="url(#bs9)"/>
  <circle cx="40" cy="80" r="10" fill="url(#bs9)"/>
  <circle cx="90" cy="80" r="10" fill="url(#bs9)"/>
  <circle cx="40" cy="105" r="10" fill="url(#bs9)"/>
  <circle cx="65" cy="105" r="10" fill="url(#bs9)"/>
  <!-- White stone to sacrifice -->
  <circle cx="65" cy="80" r="10" fill="url(#ws9)" stroke="#999" stroke-width="1"/>
  <text x="65" y="83" text-anchor="middle" font-size="8" fill="#333" font-weight="bold">1</text>
  <text x="70" y="150" text-anchor="middle" font-size="9" fill="#333">White plays 1</text>

  <!-- Step 2 -->
  <rect x="155" y="0" width="140" height="165" rx="4" fill="#DCB35C"/>
  <text x="225" y="14" text-anchor="middle" font-size="10" font-weight="bold" fill="#333">Step 2: Capture</text>
  <line x1="170" y1="30" x2="280" y2="30" stroke="#333" stroke-width="1"/>
  <line x1="170" y1="55" x2="280" y2="55" stroke="#333" stroke-width="1"/>
  <line x1="170" y1="80" x2="280" y2="80" stroke="#333" stroke-width="1"/>
  <line x1="170" y1="105" x2="280" y2="105" stroke="#333" stroke-width="1"/>
  <line x1="170" y1="130" x2="280" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="170" y1="30" x2="170" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="195" y1="30" x2="195" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="220" y1="30" x2="220" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="245" y1="30" x2="245" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="280" y1="30" x2="280" y2="130" stroke="#333" stroke-width="1"/>
  <!-- Black ataris but White captures -->
  <circle cx="195" cy="55" r="10" fill="url(#bs9)"/>
  <circle cx="220" cy="55" r="10" fill="url(#bs9)"/>
  <circle cx="245" cy="55" r="10" fill="url(#bs9)"/>
  <circle cx="195" cy="80" r="10" fill="url(#bs9)"/>
  <circle cx="245" cy="80" r="10" fill="url(#bs9)"/>
  <circle cx="195" cy="105" r="10" fill="url(#bs9)"/>
  <circle cx="220" cy="105" r="10" fill="url(#bs9)"/>
  <circle cx="220" cy="80" r="10" fill="url(#ws9)" stroke="#999" stroke-width="1"/>
  <!-- White captures the black stone at 90,105 equiv -->
  <circle cx="245" cy="105" r="10" fill="url(#ws9)" stroke="#999" stroke-width="1"/>
  <text x="245" y="108" text-anchor="middle" font-size="8" fill="#333" font-weight="bold">2</text>
  <text x="225" y="150" text-anchor="middle" font-size="9" fill="#333">White 2 captures</text>

  <!-- Step 3 -->
  <rect x="310" y="0" width="140" height="165" rx="4" fill="#DCB35C"/>
  <text x="380" y="14" text-anchor="middle" font-size="10" font-weight="bold" fill="#C62828">Step 3: Snapback!</text>
  <line x1="325" y1="30" x2="435" y2="30" stroke="#333" stroke-width="1"/>
  <line x1="325" y1="55" x2="435" y2="55" stroke="#333" stroke-width="1"/>
  <line x1="325" y1="80" x2="435" y2="80" stroke="#333" stroke-width="1"/>
  <line x1="325" y1="105" x2="435" y2="105" stroke="#333" stroke-width="1"/>
  <line x1="325" y1="130" x2="435" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="325" y1="30" x2="325" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="350" y1="30" x2="350" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="375" y1="30" x2="375" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="400" y1="30" x2="400" y2="130" stroke="#333" stroke-width="1"/>
  <line x1="435" y1="30" x2="435" y2="130" stroke="#333" stroke-width="1"/>
  <!-- Black recaptures! -->
  <circle cx="350" cy="55" r="10" fill="url(#bs9)"/>
  <circle cx="375" cy="55" r="10" fill="url(#bs9)"/>
  <circle cx="400" cy="55" r="10" fill="url(#bs9)"/>
  <circle cx="350" cy="80" r="10" fill="url(#bs9)"/>
  <circle cx="400" cy="80" r="10" fill="url(#bs9)"/>
  <circle cx="350" cy="105" r="10" fill="url(#bs9)"/>
  <circle cx="375" cy="105" r="10" fill="url(#bs9)"/>
  <!-- Black plays to recapture both white stones -->
  <circle cx="400" cy="105" r="10" fill="url(#bs9)"/>
  <text x="400" y="108" text-anchor="middle" font-size="8" fill="#FFF" font-weight="bold">3</text>
  <!-- Mark captured area -->
  <rect x="370" y="75" width="10" height="10" fill="none" stroke="#C62828" stroke-width="2"/>
  <text x="380" y="150" text-anchor="middle" font-size="9" fill="#C62828">Black 3 recaptures both!</text>
</svg>

The snapback works because after White captures, the white stones themselves end up with only one liberty. Black immediately plays back on the same point and captures a larger group. It is essentially a trap --- the "free" capture actually makes things worse.

**Practical advice:** Watch for snapback opportunities both offensively and defensively. When your opponent seems to be offering you a free capture, ask yourself: "What happens after I take?" If the answer is snapback, don't take the bait. See [Glossary](glossary.md#snapback).

---

## 10. Ko

**Ko** is one of Go's most unique and exciting features. It arises when a capture would recreate the **exact previous board position**. The ko rule states: **you may not immediately recapture**. You must play at least one move elsewhere (a "ko threat") before you can recapture the ko.

<svg viewBox="0 0 220 200" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <defs>
    <radialGradient id="bs10" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
    <radialGradient id="ws10" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#FFF"/>
      <stop offset="100%" stop-color="#EEE"/>
    </radialGradient>
  </defs>
  <rect x="0" y="0" width="220" height="200" rx="4" fill="#DCB35C"/>
  <text x="110" y="15" text-anchor="middle" font-size="11" font-weight="bold" fill="#333">Ko Position</text>

  <!-- 5x5 grid -->
  <line x1="30" y1="35" x2="190" y2="35" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="70" x2="190" y2="70" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="105" x2="190" y2="105" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="140" x2="190" y2="140" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="175" x2="190" y2="175" stroke="#333" stroke-width="1"/>
  <line x1="30" y1="35" x2="30" y2="175" stroke="#333" stroke-width="1"/>
  <line x1="70" y1="35" x2="70" y2="175" stroke="#333" stroke-width="1"/>
  <line x1="110" y1="35" x2="110" y2="175" stroke="#333" stroke-width="1"/>
  <line x1="150" y1="35" x2="150" y2="175" stroke="#333" stroke-width="1"/>
  <line x1="190" y1="35" x2="190" y2="175" stroke="#333" stroke-width="1"/>

  <!-- Classic ko shape -->
  <!-- Black stones -->
  <circle cx="70" cy="70" r="13" fill="url(#bs10)"/>
  <circle cx="110" cy="70" r="13" fill="url(#bs10)"/>
  <circle cx="70" cy="105" r="13" fill="url(#bs10)"/>
  <!-- White stones -->
  <circle cx="150" cy="70" r="13" fill="url(#ws10)" stroke="#999" stroke-width="1"/>
  <circle cx="110" cy="105" r="13" fill="url(#ws10)" stroke="#999" stroke-width="1"/>
  <circle cx="150" cy="105" r="13" fill="url(#ws10)" stroke="#999" stroke-width="1"/>

  <!-- Ko point marker -->
  <circle cx="110" cy="70" r="5" fill="#C62828" opacity="0"/>
  <!-- The actual ko point is where the capture/recapture happens -->
  <!-- Mark the ko point -->
  <polygon points="107,137 113,137 110,131" fill="#C62828"/>
  <text x="110" y="150" text-anchor="middle" font-size="8" fill="#C62828" font-weight="bold">ko point</text>

  <!-- Mark ko point on board -->
  <circle cx="110" cy="140" r="5" fill="#C62828" opacity="0.6"/>

  <text x="110" y="195" text-anchor="middle" font-size="9" fill="#333">Red dot: the contested ko point</text>
</svg>

In this classic ko shape, the red point is the ko. If Black captures there (taking a white stone), White cannot immediately recapture --- White must play a "ko threat" elsewhere first. Then if Black does not respond to the threat, White can recapture the ko.

**Ko threats** are moves elsewhere on the board that are valuable enough that your opponent must respond. The bigger your ko threat, the more pressure you apply. Ko fights can escalate to involve the entire board, making them some of the most complex and dramatic moments in a game.

**Types of ko:**

- **Direct ko**: Worth the same to both sides (most common)
- **Approach ko** / **Hanami ko**: One side has more to lose than the other
- **Multi-step ko**: Requires winning multiple kos to resolve

**Practical advice:** Don't be afraid of ko. Beginners often avoid ko situations, but learning to fight ko is essential. Count your ko threats before entering a ko fight. Sometimes losing a ko but spending all your threats profitably elsewhere is a net win. See [Strategy](strategy.md) for the strategic implications of ko.

---

## 11. Seki (Mutual Life)

**Seki** (also called "mutual life") is a rare and elegant situation where **neither player can capture the other** without putting their own group in atari first. Both groups live, even without two eyes each, because neither player dares to make the first move.

<svg viewBox="0 0 200 190" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <defs>
    <radialGradient id="bs11" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
    <radialGradient id="ws11" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#FFF"/>
      <stop offset="100%" stop-color="#EEE"/>
    </radialGradient>
  </defs>
  <rect x="0" y="0" width="200" height="190" rx="4" fill="#DCB35C"/>
  <text x="100" y="15" text-anchor="middle" font-size="11" font-weight="bold" fill="#333">Seki (Mutual Life)</text>

  <!-- 5x5 grid area -->
  <line x1="25" y1="35" x2="175" y2="35" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="65" x2="175" y2="65" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="95" x2="175" y2="95" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="125" x2="175" y2="125" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="155" x2="175" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="25" y1="35" x2="25" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="55" y1="35" x2="55" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="85" y1="35" x2="85" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="115" y1="35" x2="115" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="145" y1="35" x2="145" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="175" y1="35" x2="175" y2="155" stroke="#333" stroke-width="1"/>

  <!-- Black group (left side) -->
  <circle cx="25" cy="65" r="12" fill="url(#bs11)"/>
  <circle cx="25" cy="95" r="12" fill="url(#bs11)"/>
  <circle cx="25" cy="125" r="12" fill="url(#bs11)"/>
  <circle cx="55" cy="65" r="12" fill="url(#bs11)"/>
  <circle cx="55" cy="125" r="12" fill="url(#bs11)"/>

  <!-- White group (right side) -->
  <circle cx="115" cy="65" r="12" fill="url(#ws11)" stroke="#999" stroke-width="1"/>
  <circle cx="115" cy="125" r="12" fill="url(#ws11)" stroke="#999" stroke-width="1"/>
  <circle cx="145" cy="65" r="12" fill="url(#ws11)" stroke="#999" stroke-width="1"/>
  <circle cx="145" cy="95" r="12" fill="url(#ws11)" stroke="#999" stroke-width="1"/>
  <circle cx="145" cy="125" r="12" fill="url(#ws11)" stroke="#999" stroke-width="1"/>

  <!-- Shared liberties -->
  <circle cx="85" cy="95" r="5" fill="#9C27B0" opacity="0.6"/>
  <circle cx="55" cy="95" r="5" fill="#9C27B0" opacity="0.6"/>
  <circle cx="115" cy="95" r="5" fill="#9C27B0" opacity="0.6"/>

  <text x="100" y="175" text-anchor="middle" font-size="9" fill="#9C27B0">Purple dots: shared liberties (no one dares fill)</text>
</svg>

The purple dots mark the shared liberties between the black and white groups. If Black fills one of these points, Black's own group loses liberties and White can capture it. The same is true for White. So neither player plays, and both groups live.

**Scoring in seki:** In Japanese rules, the empty points in a seki are **not counted as territory** for either player. In Chinese rules, the living stones themselves still count. This is one of the few cases where the ruleset matters.

**Practical advice:** Seki is relatively rare in games, but recognizing it can save a group that otherwise looks dead. If you cannot make two eyes, sometimes engineering a seki is your best survival option. See the [Glossary](glossary.md#seki).

---

## 12. Connecting and Cutting

**Connecting** your stones and **cutting** your opponent's stones are two sides of the same coin --- and together they form perhaps the most important tactical principle in Go.

- **Connected stones** share liberties and work as a unit. They are stronger.
- **Cut stones** are separated into isolated groups. Each must survive on its own.

**Common connection shapes:**

- **Solid connection**: Two stones directly adjacent. Unbreakable but slow (uses a move to connect).
- **Bamboo joint**: Two stones in a diagonal with two shared liberties between them. Cannot be cut --- if the opponent plays on one point, you play the other. Very efficient.
- **Tiger's mouth** (Tobi): A three-stone shape that protects a key point. The opponent can play inside, but you can capture them.

**When to connect vs. when to cut:**

- Connect when your groups are weak and need mutual support
- Cut when your opponent's stones are stretched thin and the separated groups will struggle to survive
- The proverb says: **"The enemy's key point is your key point."** If a point is good for your opponent to connect, it's often good for you to cut there (and vice versa).

**Practical advice:** Always look at your opponent's shape for cutting points. A successful cut can turn one strong group into two weak ones, giving you targets to attack. Conversely, keep your own stones well-connected to avoid being cut apart. See [Strategy](strategy.md) for how connecting and cutting fit into whole-board thinking, and the [Glossary](glossary.md) for related terms.

---

## See Also

- [Introduction](introduction.md) --- Learn the rules before studying tactics
- [Strategy](strategy.md) --- How tactics serve your overall game plan
- [Game Phases](game-phases.md) --- When to use which tactics
- [Glossary](glossary.md) --- Definitions for all Go terms used here
