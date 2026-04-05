[Home](README.md) > Strategy

# Strategy

Tactics win battles; strategy wins the war. While [basic tactics](basic-tactics.md) teach you how stones interact locally, strategy is about making the right decisions across the entire board. Where should you play next? Which groups matter most? When should you fight, and when should you walk away?

This page covers the major strategic concepts in Go, from the fundamental tension between territory and influence to the wisdom distilled in centuries of Go proverbs.

---

## 1. Territory vs. Influence

This is the **central strategic tension** in Go. Every move falls somewhere on the spectrum between these two ideas:

- **Territory**: Secured empty intersections enclosed by your stones. These are guaranteed points.
- **Influence**: Outward-facing walls of stones that project power across the board. Influence does not yet enclose territory, but it shapes the flow of the game.

<svg viewBox="0 0 300 300" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <defs>
    <radialGradient id="bs-s1" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
    <radialGradient id="ws-s1" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#FFF"/>
      <stop offset="100%" stop-color="#EEE"/>
    </radialGradient>
  </defs>
  <rect x="0" y="0" width="300" height="300" rx="4" fill="#DCB35C"/>
  <text x="150" y="15" text-anchor="middle" font-size="11" font-weight="bold" fill="#333">Territory vs. Influence</text>

  <!-- 9x9 grid -->
  <line x1="22" y1="30" x2="278" y2="30" stroke="#333" stroke-width="1"/>
  <line x1="22" y1="62" x2="278" y2="62" stroke="#333" stroke-width="1"/>
  <line x1="22" y1="94" x2="278" y2="94" stroke="#333" stroke-width="1"/>
  <line x1="22" y1="126" x2="278" y2="126" stroke="#333" stroke-width="1"/>
  <line x1="22" y1="158" x2="278" y2="158" stroke="#333" stroke-width="1"/>
  <line x1="22" y1="190" x2="278" y2="190" stroke="#333" stroke-width="1"/>
  <line x1="22" y1="222" x2="278" y2="222" stroke="#333" stroke-width="1"/>
  <line x1="22" y1="254" x2="278" y2="254" stroke="#333" stroke-width="1"/>
  <line x1="22" y1="286" x2="278" y2="286" stroke="#333" stroke-width="1"/>
  <line x1="22" y1="30" x2="22" y2="286" stroke="#333" stroke-width="1"/>
  <line x1="54" y1="30" x2="54" y2="286" stroke="#333" stroke-width="1"/>
  <line x1="86" y1="30" x2="86" y2="286" stroke="#333" stroke-width="1"/>
  <line x1="118" y1="30" x2="118" y2="286" stroke="#333" stroke-width="1"/>
  <line x1="150" y1="30" x2="150" y2="286" stroke="#333" stroke-width="1"/>
  <line x1="182" y1="30" x2="182" y2="286" stroke="#333" stroke-width="1"/>
  <line x1="214" y1="30" x2="214" y2="286" stroke="#333" stroke-width="1"/>
  <line x1="246" y1="30" x2="246" y2="286" stroke="#333" stroke-width="1"/>
  <line x1="278" y1="30" x2="278" y2="286" stroke="#333" stroke-width="1"/>

  <!-- Star points -->
  <circle cx="86" cy="94" r="3" fill="#333"/>
  <circle cx="214" cy="94" r="3" fill="#333"/>
  <circle cx="86" cy="222" r="3" fill="#333"/>
  <circle cx="214" cy="222" r="3" fill="#333"/>
  <circle cx="150" cy="158" r="3" fill="#333"/>

  <!-- Black: Territory in the lower-left corner -->
  <circle cx="22" cy="222" r="12" fill="url(#bs-s1)"/>
  <circle cx="22" cy="254" r="12" fill="url(#bs-s1)"/>
  <circle cx="22" cy="286" r="12" fill="url(#bs-s1)"/>
  <circle cx="54" cy="222" r="12" fill="url(#bs-s1)"/>
  <circle cx="86" cy="222" r="12" fill="url(#bs-s1)"/>
  <circle cx="86" cy="254" r="12" fill="url(#bs-s1)"/>
  <circle cx="86" cy="286" r="12" fill="url(#bs-s1)"/>
  <circle cx="54" cy="286" r="12" fill="url(#bs-s1)"/>
  <!-- Territory shading -->
  <rect x="30" y="230" width="48" height="48" fill="#222" opacity="0.12" rx="3"/>

  <!-- White: Influence wall across the right side -->
  <circle cx="214" cy="62" r="12" fill="url(#ws-s1)" stroke="#999" stroke-width="1"/>
  <circle cx="214" cy="94" r="12" fill="url(#ws-s1)" stroke="#999" stroke-width="1"/>
  <circle cx="214" cy="126" r="12" fill="url(#ws-s1)" stroke="#999" stroke-width="1"/>
  <circle cx="214" cy="158" r="12" fill="url(#ws-s1)" stroke="#999" stroke-width="1"/>
  <circle cx="214" cy="190" r="12" fill="url(#ws-s1)" stroke="#999" stroke-width="1"/>
  <!-- Influence arrows -->
  <line x1="228" y1="94" x2="255" y2="94" stroke="#999" stroke-width="1.5" stroke-dasharray="3,2"/>
  <line x1="228" y1="126" x2="260" y2="126" stroke="#999" stroke-width="1.5" stroke-dasharray="3,2"/>
  <line x1="228" y1="158" x2="260" y2="158" stroke="#999" stroke-width="1.5" stroke-dasharray="3,2"/>

  <!-- Labels -->
  <text x="54" y="210" text-anchor="middle" font-size="10" fill="#222" font-weight="bold">Black:</text>
  <text x="54" y="198" text-anchor="middle" font-size="10" fill="#222" font-weight="bold">Territory</text>
  <text x="246" y="50" text-anchor="middle" font-size="10" fill="#555" font-weight="bold">White:</text>
  <text x="246" y="38" text-anchor="middle" font-size="10" fill="#555" font-weight="bold">Influence</text>
</svg>

Black has enclosed real points in the lower-left corner --- that is secure territory. White has built a wall facing the center and right side (dashed lines suggest the direction of influence). White has no enclosed territory yet, but the wall makes it very difficult for Black to operate on that side of the board.

**Neither approach is inherently better.** The right balance depends on the whole-board position. A territorial player who ignores influence may find the opponent's walls overwhelming. An influence-oriented player who never converts to territory may end the game with nothing concrete.

The interplay between territory and influence is what gives Go its strategic depth. See [Game Phases](game-phases.md#fuseki) for how this tension plays out in the opening.

---

## 2. Thickness

**Thickness** refers to strong, solid groups of stones that radiate influence outward. A thick position is one with no weaknesses --- fully connected, with ample liberties and no cutting points.

The most important thing about thickness is knowing **how to use it**:

- **Do NOT** try to make territory directly next to your thick wall. This is inefficient because the wall is already strong --- piling more stones nearby is redundant.
- **DO** use thickness to attack. Drive weak enemy groups toward your wall. The wall acts like a backstop, denying them escape space.
- **DO** use thickness for influence at a distance. A thick wall on the left side can influence a fight on the right side of the board.

The classic proverb is: **"Don't make territory near thickness."** Instead, let your thickness work for you indirectly.

**Practical advice:** After building a thick wall (from a joseki exchange, for example), look to the **opposite side** of the board for your next move. Use the wall's influence to pressure your opponent from a distance. If you play right next to your wall, you are using two moves to do one move's worth of work.

For the tactical foundations of building strong groups, see [Basic Tactics](basic-tactics.md). See also [Glossary](glossary.md#thickness) for the formal definition.

---

## 3. Shape

**Shape** describes the efficiency of stone formations. Good shape achieves maximum strength and flexibility with the minimum number of stones. Bad shape wastes moves --- you get less than you should for the stones you've invested.

<svg viewBox="0 0 340 180" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <defs>
    <radialGradient id="bs-s3" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
  </defs>

  <!-- Bad Shape -->
  <rect x="0" y="0" width="160" height="180" rx="4" fill="#DCB35C"/>
  <text x="80" y="15" text-anchor="middle" font-size="10" font-weight="bold" fill="#C62828">Bad Shape: Empty Triangle</text>
  <line x1="20" y1="35" x2="140" y2="35" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="65" x2="140" y2="65" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="95" x2="140" y2="95" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="125" x2="140" y2="125" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="155" x2="140" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="35" x2="20" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="50" y1="35" x2="50" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="80" y1="35" x2="80" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="110" y1="35" x2="110" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="140" y1="35" x2="140" y2="155" stroke="#333" stroke-width="1"/>
  <!-- Empty triangle: three stones in an L -->
  <circle cx="50" cy="65" r="12" fill="url(#bs-s3)"/>
  <circle cx="80" cy="65" r="12" fill="url(#bs-s3)"/>
  <circle cx="50" cy="95" r="12" fill="url(#bs-s3)"/>
  <!-- X marker -->
  <text x="80" y="99" text-anchor="middle" font-size="16" fill="#C62828" font-weight="bold">X</text>
  <!-- Show wasted internal liberty -->
  <circle cx="65" cy="80" r="3" fill="#C62828" opacity="0.5"/>
  <text x="80" y="145" text-anchor="middle" font-size="9" fill="#C62828">3 stones, only 7 liberties</text>
  <text x="80" y="158" text-anchor="middle" font-size="8" fill="#333">Shared liberty is wasted</text>

  <!-- Good Shape -->
  <rect x="180" y="0" width="160" height="180" rx="4" fill="#DCB35C"/>
  <text x="260" y="15" text-anchor="middle" font-size="10" font-weight="bold" fill="#1B5E20">Good Shape: Tiger's Mouth</text>
  <line x1="200" y1="35" x2="320" y2="35" stroke="#333" stroke-width="1"/>
  <line x1="200" y1="65" x2="320" y2="65" stroke="#333" stroke-width="1"/>
  <line x1="200" y1="95" x2="320" y2="95" stroke="#333" stroke-width="1"/>
  <line x1="200" y1="125" x2="320" y2="125" stroke="#333" stroke-width="1"/>
  <line x1="200" y1="155" x2="320" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="200" y1="35" x2="200" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="230" y1="35" x2="230" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="260" y1="35" x2="260" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="290" y1="35" x2="290" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="320" y1="35" x2="320" y2="155" stroke="#333" stroke-width="1"/>
  <!-- Tiger's mouth shape -->
  <circle cx="230" cy="65" r="12" fill="url(#bs-s3)"/>
  <circle cx="260" cy="95" r="12" fill="url(#bs-s3)"/>
  <circle cx="230" cy="125" r="12" fill="url(#bs-s3)"/>
  <!-- Checkmark -->
  <text x="260" y="69" text-anchor="middle" font-size="14" fill="#1B5E20" font-weight="bold">&#10003;</text>
  <!-- Protected point -->
  <circle cx="230" cy="95" r="5" fill="#1B5E20" opacity="0.4"/>
  <text x="260" y="145" text-anchor="middle" font-size="9" fill="#1B5E20">3 stones, 8 liberties</text>
  <text x="260" y="158" text-anchor="middle" font-size="8" fill="#333">Green dot: protected point</text>
</svg>

**The empty triangle** (left) is the classic example of bad shape. Three stones form an L, but the internal point between them is a wasted, shared liberty. Those three stones have only 7 total liberties --- the same as a straight line of three stones would have, but the triangle is more cramped and has less potential.

**The tiger's mouth** (right) uses three stones much more efficiently. It has 8 liberties and protects the key internal point (green dot). If the opponent plays on that point, you can capture them immediately.

**Practical advice:** Train yourself to recognize common good and bad shapes. Avoid the empty triangle unless forced. Shapes like the tiger's mouth, the bamboo joint, and the knight's move are the building blocks of strong play. See the [Glossary](glossary.md#shape) for a list of shape names.

---

## 4. Sente and Gote (Initiative)

**Sente** means having the initiative --- your move demands a response, freeing you to choose the next big point on the board. **Gote** means losing the initiative --- you are the one forced to respond.

<svg viewBox="0 0 300 210" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <defs>
    <radialGradient id="bs-s4" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#555"/>
      <stop offset="100%" stop-color="#222"/>
    </radialGradient>
    <radialGradient id="ws-s4" cx="0.4" cy="0.35">
      <stop offset="0%" stop-color="#FFF"/>
      <stop offset="100%" stop-color="#EEE"/>
    </radialGradient>
  </defs>
  <rect x="0" y="0" width="300" height="210" rx="4" fill="#DCB35C"/>
  <text x="150" y="15" text-anchor="middle" font-size="11" font-weight="bold" fill="#333">Sente: Black Keeps Initiative</text>

  <!-- 7x5 grid area -->
  <line x1="20" y1="35" x2="280" y2="35" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="65" x2="280" y2="65" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="95" x2="280" y2="95" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="125" x2="280" y2="125" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="155" x2="280" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="20" y1="35" x2="20" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="63" y1="35" x2="63" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="107" y1="35" x2="107" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="150" y1="35" x2="150" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="193" y1="35" x2="193" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="237" y1="35" x2="237" y2="155" stroke="#333" stroke-width="1"/>
  <line x1="280" y1="35" x2="280" y2="155" stroke="#333" stroke-width="1"/>

  <!-- Local position: Black threatens White's group -->
  <!-- White group with weakness -->
  <circle cx="63" cy="65" r="12" fill="url(#ws-s4)" stroke="#999" stroke-width="1"/>
  <circle cx="107" cy="65" r="12" fill="url(#ws-s4)" stroke="#999" stroke-width="1"/>
  <circle cx="63" cy="95" r="12" fill="url(#ws-s4)" stroke="#999" stroke-width="1"/>
  <circle cx="63" cy="125" r="12" fill="url(#ws-s4)" stroke="#999" stroke-width="1"/>

  <!-- Black move 1: threatens to cut/capture -->
  <circle cx="107" cy="95" r="12" fill="url(#bs-s4)"/>
  <text x="107" y="99" text-anchor="middle" font-size="10" fill="#FFF" font-weight="bold">1</text>

  <!-- White must respond -->
  <circle cx="107" cy="125" r="12" fill="url(#ws-s4)" stroke="#999" stroke-width="1"/>
  <text x="107" y="129" text-anchor="middle" font-size="10" fill="#333" font-weight="bold">2</text>

  <!-- Black gets free move elsewhere! -->
  <circle cx="237" cy="95" r="12" fill="url(#bs-s4)"/>
  <text x="237" y="99" text-anchor="middle" font-size="10" fill="#FFF" font-weight="bold">3</text>
  <!-- Highlight the free move -->
  <rect x="225" y="83" width="24" height="24" fill="none" stroke="#4CAF50" stroke-width="2.5" rx="3"/>

  <!-- Annotations -->
  <text x="107" y="47" text-anchor="middle" font-size="9" fill="#C62828">Black 1 threatens!</text>
  <text x="107" y="147" text-anchor="middle" font-size="9" fill="#555">White 2 must defend</text>
  <text x="237" y="75" text-anchor="middle" font-size="9" fill="#1B5E20">Black 3: free move!</text>

  <text x="150" y="180" text-anchor="middle" font-size="9" fill="#333">Black gains sente: move 1 forces White 2,</text>
  <text x="150" y="193" text-anchor="middle" font-size="9" fill="#333">then Black 3 plays the next big point (green box).</text>
</svg>

In this diagram, Black 1 threatens White's group (perhaps threatening to cut or capture). White **must** respond with 2 to defend. This frees Black to play move 3 at the next big point on the board (highlighted in green). Black has maintained **sente** --- the initiative.

**Key principles:**

- A move in sente that also gains points is ideal --- you get both the points AND the initiative.
- The proverb "Sente gains nothing" reminds us that a sente move the opponent responds to leaves the board balanced. The real value is that you get to choose what happens next.
- In the [endgame](game-phases.md#yose-endgame), sente is especially valuable. A 5-point sente move is often better than a 10-point gote move, because after the sente move you can still play another big point.

**Practical advice:** Before playing a move, ask: "Does my opponent have to respond?" If yes, you keep sente. If no, you are spending a move in gote. Make sure gote moves are worth enough to justify giving up the initiative.

---

## 5. Aji (Latent Potential)

**Aji** (Japanese for "taste") refers to latent possibilities left in a position. Stones that look dead or abandoned may still have aji --- the potential to cause problems later, perhaps by threatening to connect, cut, or create ko threats.

The concept of aji is what separates Go from simpler games. A stone you played 50 moves ago and apparently lost may suddenly become relevant again.

**Aji keshi** ("aji erasure") is the mistake of forcing your opponent to fix a weakness that you could have exploited later. By playing a forcing move now, you remove your own future options. This is one of the subtlest mistakes in Go.

**Example:** Imagine you have a dead stone deep in your opponent's territory. That stone has aji --- maybe later you could use it as a ko threat, or combine it with a new invasion. But if you play a move that forces your opponent to capture it now, the aji is gone. You've "erased" your own potential.

**Practical advice:**

- Don't play everything out immediately. Leave potential for later.
- When you see a dead stone in your opponent's territory, consider what it might threaten in combination with future moves.
- Before making a forcing move, ask: "Am I erasing my own aji?"
- Conversely, be aware of your opponent's aji in YOUR territory. Don't leave unnecessary weaknesses.

See [Glossary](glossary.md#aji) for the formal definition.

---

## 6. Direction of Play

**Direction of play** answers the question: "Which part of the board should I play in, and from which direction?" This is one of the hardest strategic concepts because it requires whole-board vision.

**Key principles:**

- **Play away from your own thickness.** If you have a strong wall on the left side, look for moves on the right side. Your wall's influence works at a distance without needing extra help.
- **Approach from the wider side.** When approaching an opponent's corner stone, come from the direction where there is more open space. This gives your stones more room to develop.
- **Don't reinforce a losing position.** If a group is weak and surrounded, sometimes the best move is to abandon it and play elsewhere. Adding stones to a dead group is throwing good money after bad.
- **Attack to build, don't attack to kill.** Attacks are most profitable when they build your own position (territory or influence) while pressuring the opponent. Trying to kill a group outright is risky --- if you fail, you've overextended.

**Practical advice:** After each opponent's move, pause and ask: "Where is the biggest area on the board? Which groups are weak (mine and theirs)? What direction serves my global plan?" This habit improves your play more than memorizing joseki. See [Game Phases](game-phases.md) for how direction of play shifts through the opening, middle game, and endgame.

---

## 7. Reading

**Reading** is the ability to calculate move sequences in your head --- "If I play here, they play there, then I play there..." It is the foundational skill underneath all of Go strategy and tactics.

No matter how well you understand strategic concepts, you cannot execute them without accurate reading. A beautifully planned attack fails if you misread a tactical sequence. A perfect shape concept is useless if you can't see three moves ahead.

**How to improve your reading:**

1. **Solve tsumego daily.** Life-and-death problems are pure reading practice. Start easy and gradually increase difficulty. See [Basic Tactics: Life and Death](basic-tactics.md#life-and-death-tsumego).
2. **Read before you play.** Before placing a stone, try to read at least 3-5 moves ahead. What will your opponent do? What will you do next?
3. **Don't move the stones.** When solving problems or reading during a game, resist the urge to play out sequences on the board. Train your mind to hold the positions internally.
4. **Review your games.** After each game, find the moments where your reading was wrong and understand why.

**Practical advice:** Reading speed and depth improve with practice, like a muscle. Professional players can read 20-30 moves deep in complex positions. Beginners should aim for 3-5 moves and build from there. Even a small improvement in reading depth has a dramatic effect on playing strength. See [Resources](resources.md) for recommended practice tools.

---

## 8. Go Proverbs

Go has a rich tradition of proverbs --- short, memorable sayings that encode strategic wisdom. They are guidelines, not absolute rules. The last proverb on this list is perhaps the most important.

### "Urgent before big"

Handle urgent situations (groups in danger, cutting points, life-and-death) before playing big but non-urgent moves. A 5-point move that saves a group from death is more "urgent" than a 20-point territorial extension if your group might die.

### "Don't make territory near thickness"

Your thick wall already controls the nearby area. Playing close to it is redundant --- you're using two resources to do one job. Instead, use thickness to attack distant enemy groups or support plays on the opposite side of the board.

### "Play on the point of symmetry"

When a position is symmetrical (or nearly so), the vital point is often at the center of the symmetry. This applies especially to life-and-death problems and endgame positions.

### "The enemy's key point is your key point"

If there is a point that would be excellent for your opponent to play, it is usually excellent for you to play too. This is particularly true for shape points and cutting/connecting points. See [Basic Tactics: Connecting and Cutting](basic-tactics.md#connecting-and-cutting).

### "Don't try to cut bamboo joints"

The bamboo joint (two stones diagonally with two shared liberties) cannot be cut. Trying to cut it wastes a move. Learn to recognize shapes that are already effectively connected.

### "Six die, eight live"

A group in a straight line along the edge: six spaces can be killed, eight spaces can live unconditionally, and seven is a fight. This is a practical shortcut for evaluating big eye spaces.

### "Don't go fishing while your house is on fire"

Don't play aggressive moves elsewhere when your own groups are in danger. Defend first, attack later. This is a specific case of "urgent before big."

### "Lose your first 50 games as quickly as possible"

This proverb encourages beginners to play many games without overthinking. You learn Go by playing, making mistakes, and developing intuition. Don't be afraid to lose --- every loss teaches something.

### "A rich man should not pick quarrels"

If you are ahead, play conservatively. Don't start unnecessary fights that give your opponent a chance to come back. Simplify the position, protect your territory, and coast to victory.

### "Sente gains nothing"

A sente move that the opponent answers leaves the board balanced --- you haven't gained points, only maintained the initiative. The value of sente is in choosing what comes next, not in the move itself. The best moves are sente AND profitable.

### "If you don't know ladders, don't play Go"

Ladders are so fundamental that failing to read them will cost you entire games. See [Basic Tactics: Ladders](basic-tactics.md#ladders-shicho).

### "Don't follow proverbs blindly"

Every proverb has exceptions. The board position is always the final authority. Use proverbs as starting points for your thinking, not as substitutes for reading and judgment. The strongest players know when to break the rules.

See the [Glossary](glossary.md) for definitions of all Go terms used in these proverbs.

---

## See Also

- [Basic Tactics](basic-tactics.md) --- The tactical building blocks that strategy relies on
- [Game Phases](game-phases.md) --- How strategy shifts from opening to endgame
- [Glossary](glossary.md) --- Definitions of all strategic terms
- [Resources](resources.md) --- Books, websites, and tools for deeper study
