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

![Liberties: center, edge, and corner stones](diagrams/liberties.svg)

**Practical advice:** Connected stones share liberties. A chain of two stones in the center has 6 liberties, not 8, because they share the connection point. Building connected groups increases your total liberties and makes your stones harder to capture. Always count liberties during tactical fights --- the player with more liberties in a capturing race wins.

For more on how stones connect, see [Introduction](introduction.md).

---

## 2. Capturing Stones

When you fill in the **last liberty** of a stone or group, those stones are **captured** --- removed from the board and kept as prisoners. Capturing is the most fundamental tactical action in Go.

![Capturing stones: before and after](diagrams/capture-before-after.svg)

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

![Eyes: two eyes alive vs one eye dead](diagrams/eyes-alive-dead.svg)

The left diagram shows a black group with **two eyes** (marked "E" in blue). White can never play in either eye, because doing so would be self-capture with the group still having the other eye. The right diagram shows a group with only **one eye** and a larger internal space. White can eventually fill the non-eye points and then capture the entire group.

**Practical advice:** When your group is under attack, your first priority is to make two eyes. When attacking, your goal is to prevent the opponent from making two eyes. This is the core of [Life and Death](#life-and-death-tsumego) problems. See [Glossary](glossary.md#eye) for more on eye terminology.

---

## 5. False Eyes

A **false eye** looks like an eye but isn't one. It occurs when the diagonal points around the "eye" are controlled by the opponent. Even though the empty point is surrounded by your stones on all four sides, the opponent can eventually collapse the formation.

![False eye diagram](diagrams/false-eye.svg)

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

![Ladder sequence](diagrams/ladder.svg)

The ladder works because at every step, the fleeing group has only one liberty, and the attacker can always reduce it back to one. The chase continues diagonally across the board until the stones reach the edge and are captured.

**Ladder breakers:** A ladder only works if the path to the edge is clear. If the fleeing player has a friendly stone somewhere along the ladder path, the fleeing stones will connect to it and gain extra liberties, breaking the ladder. Before starting a ladder, you must **read the whole path** to make sure it works.

The proverb says: **"If you don't know ladders, don't play Go."** Ladders are that fundamental.

**Practical advice:** Always check for ladder breakers before committing to a ladder. A failed ladder is catastrophic --- you've played many stones that accomplish nothing while your opponent builds a wall. On the flip side, having a ladder breaker in place can make faraway stones unexpectedly valuable. See the [Glossary](glossary.md#ladder) for more.

---

## 8. Nets (Geta)

A **net** (Japanese: *geta*, meaning "wooden clog") captures stones by loosely surrounding them so they cannot escape in any direction. Unlike a ladder, which chases stones across the board, a net captures from a distance.

![Net (geta) capture](diagrams/net-geta.svg)

The white stone in the center has liberties, but it cannot escape. If white plays right, black blocks from below. If white plays down, black blocks from the right. The key "net" stone (marked with the orange box) covers the diagonal escape route, making the capture inescapable.

**Net vs. Ladder:** A net is usually **better** than a ladder because:
- It doesn't depend on a clear path across the board (no ladder breakers)
- It uses fewer stones
- The opponent cannot escape regardless of which direction they try

**Practical advice:** When you see a chance to capture, always check if a net works before defaulting to a ladder. Nets are more efficient and less risky. See the [Glossary](glossary.md#net) for the full definition.

---

## 9. Snapback

A **snapback** is a sacrifice technique. You allow the opponent to capture one or more of your stones, but the resulting shape allows you to immediately recapture a larger group. It is one of the most satisfying tactical patterns in Go.

![Snapback sequence](diagrams/snapback.svg)

The snapback works because after White captures, the white stones themselves end up with only one liberty. Black immediately plays back on the same point and captures a larger group. It is essentially a trap --- the "free" capture actually makes things worse.

**Practical advice:** Watch for snapback opportunities both offensively and defensively. When your opponent seems to be offering you a free capture, ask yourself: "What happens after I take?" If the answer is snapback, don't take the bait. See [Glossary](glossary.md#snapback).

---

## 10. Ko

**Ko** is one of Go's most unique and exciting features. It arises when a capture would recreate the **exact previous board position**. The ko rule states: **you may not immediately recapture**. You must play at least one move elsewhere (a "ko threat") before you can recapture the ko.

![Ko position](diagrams/ko-position.svg)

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

![Seki (mutual life)](diagrams/seki.svg)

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
