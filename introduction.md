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

![Standard 19x19 Go board with star points and coordinate labels](diagrams/board-19x19.svg)

*The standard 19x19 Go board with star points and coordinate labels.*

For beginners, it is common to start on a smaller **9x9 board**. Games are shorter, tactical patterns are easier to see, and you can play many games in a single session. A **13x13 board** serves as a useful middle ground before graduating to the full board.

![9x9 beginner Go board](diagrams/board-9x9.svg)

---

## The Stones

Go uses round **black** and **white** stones. Black always plays first. On each turn, a player places one stone on any empty intersection of the board. Once placed, stones do not move -- but they can be captured and removed (more on that below).

![Stones placed on intersections of the board](diagrams/stones-on-intersections.svg)

*Stones are placed on the intersections where lines cross, not inside the squares.*

---

## Liberties

Every stone on the board has **liberties** -- the empty intersections directly adjacent to it (up, down, left, right; not diagonal). A stone in the center of the board has **4 liberties**. A stone on the edge has **3**, and a stone in the corner has only **2**. Connected groups of the same color share their liberties. Understanding liberties is the foundation of everything in Go; see [Basic Tactics -- Liberties](basic-tactics.md#liberties) for more.

![Liberties of stones in center, corner, and edge positions](diagrams/liberties.svg)

*Green dots show the 4 liberties of a center stone. Red dots show the 2 liberties of a corner stone. Blue dots show the 3 liberties of an edge stone.*

---

## Capturing

When an opponent's stone (or connected group of stones) has **zero liberties** remaining, it is **captured** and removed from the board. You reduce an opponent's liberties by placing your stones on the adjacent points. Capturing is one of the core mechanics of Go; see [Basic Tactics](basic-tactics.md) for patterns and techniques.

![Capturing a stone by filling its last liberty](diagrams/capturing.svg)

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

![Scored end-of-game position showing territory](diagrams/scored-position.svg)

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
