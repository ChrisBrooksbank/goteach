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

![Typical 9x9 opening position showing corner-first play order](diagrams/fuseki-opening.svg)

**Diagram**: A 9×9 opening. Both players claim corners first (moves 1-4 on star points and 3-4 points), then expand along the sides (moves 5-6). The center is typically contested last.

---

## Joseki (Corner Sequences)

**Joseki** (定石, literally "established stones") are well-studied sequences of moves in the corner that lead to a **locally equal result** for both players. Hundreds of joseki have been catalogued, and AI has introduced many new ones.

The critical insight about joseki: choosing the **right** joseki depends on the **global position**, not just the local corner. A joseki that is perfect in one game may be terrible in another. Memorizing joseki without understanding the underlying principles is, as the proverb says, "losing two stones in strength."

See the [Glossary](glossary.md#joseki) for definition, and [Resources](resources.md) for joseki study materials.

### Example: The 3-4 Point Low Approach

One of the most fundamental joseki begins when one player occupies the **3-4 point** (komoku) and the opponent makes a **low approach** (kakari). Here is a basic sequence:

![3-4 point low approach joseki sequence](diagrams/joseki-sequence.svg)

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

![4-point endgame move showing before and after positions](diagrams/endgame-move.svg)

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
