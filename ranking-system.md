[Home](README.md) > The Go Ranking System

# The Go Ranking System

Go uses one of the oldest ranking systems in competitive games. Understanding how ranks work helps you gauge your progress, find well-matched opponents, and set meaningful improvement goals.

---

## Overview

The Go ranking system uses **kyu** and **dan** grades, a structure that predates most modern rating systems by centuries. Beginners start at a high kyu number and work their way down to 1 kyu. After that, they enter the dan ranks, climbing from 1 dan upward. Professional players have a separate dan scale. This system originated in China and Japan and has been adopted worldwide. For more on its origins, see the [History of Go](history.md).

---

## The Rank Scale

<svg viewBox="0 0 800 140" xmlns="http://www.w3.org/2000/svg" style="max-width:800px;" font-family="sans-serif">
  <defs>
    <linearGradient id="rankGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#4CAF50"/>
      <stop offset="25%" stop-color="#2196F3"/>
      <stop offset="50%" stop-color="#3F51B5"/>
      <stop offset="70%" stop-color="#DAA520"/>
      <stop offset="85%" stop-color="#FF9800"/>
      <stop offset="100%" stop-color="#F44336"/>
    </linearGradient>
  </defs>
  <!-- Main bar -->
  <rect x="40" y="40" width="720" height="30" rx="6" fill="url(#rankGrad)"/>
  <!-- Section dividers -->
  <line x1="520" y1="35" x2="520" y2="75" stroke="#FFF" stroke-width="2"/>
  <line x1="640" y1="35" x2="640" y2="75" stroke="#FFF" stroke-width="2"/>
  <!-- Tick marks and labels along the bar -->
  <!-- 30k -->
  <line x1="40" y1="72" x2="40" y2="82" stroke="#333" stroke-width="1"/>
  <text x="40" y="96" text-anchor="middle" font-size="10" fill="#333">30k</text>
  <!-- 20k -->
  <line x1="200" y1="72" x2="200" y2="82" stroke="#333" stroke-width="1"/>
  <text x="200" y="96" text-anchor="middle" font-size="10" fill="#333">20k</text>
  <!-- 10k -->
  <line x1="360" y1="72" x2="360" y2="82" stroke="#333" stroke-width="1"/>
  <text x="360" y="96" text-anchor="middle" font-size="10" fill="#333">10k</text>
  <!-- 1k -->
  <line x1="504" y1="72" x2="504" y2="82" stroke="#333" stroke-width="1"/>
  <text x="504" y="96" text-anchor="middle" font-size="10" fill="#333">1k</text>
  <!-- 1d -->
  <line x1="536" y1="72" x2="536" y2="82" stroke="#333" stroke-width="1"/>
  <text x="536" y="96" text-anchor="middle" font-size="10" fill="#333">1d</text>
  <!-- 7d -->
  <line x1="630" y1="72" x2="630" y2="82" stroke="#333" stroke-width="1"/>
  <text x="630" y="96" text-anchor="middle" font-size="10" fill="#333">7d</text>
  <!-- 1p -->
  <line x1="656" y1="72" x2="656" y2="82" stroke="#333" stroke-width="1"/>
  <text x="656" y="96" text-anchor="middle" font-size="10" fill="#333">1p</text>
  <!-- 9p -->
  <line x1="760" y1="72" x2="760" y2="82" stroke="#333" stroke-width="1"/>
  <text x="760" y="96" text-anchor="middle" font-size="10" fill="#333">9p</text>
  <!-- Section labels above -->
  <text x="280" y="28" text-anchor="middle" font-size="12" font-weight="bold" fill="#2E7D32">Kyu (Student)</text>
  <text x="580" y="28" text-anchor="middle" font-size="12" font-weight="bold" fill="#B8860B">Amateur Dan</text>
  <text x="708" y="28" text-anchor="middle" font-size="12" font-weight="bold" fill="#C62828">Professional</text>
  <!-- Milestone markers -->
  <circle cx="40" cy="55" r="4" fill="#FFF" stroke="#333" stroke-width="1"/>
  <text x="40" y="120" text-anchor="middle" font-size="8" fill="#666">Absolute</text>
  <text x="40" y="130" text-anchor="middle" font-size="8" fill="#666">Beginner</text>
  <circle cx="520" cy="55" r="4" fill="#FFF" stroke="#333" stroke-width="1"/>
  <text x="520" y="120" text-anchor="middle" font-size="8" fill="#666">Kyu/Dan</text>
  <text x="520" y="130" text-anchor="middle" font-size="8" fill="#666">Boundary</text>
  <circle cx="640" cy="55" r="4" fill="#FFF" stroke="#333" stroke-width="1"/>
  <text x="640" y="120" text-anchor="middle" font-size="8" fill="#666">Pro</text>
  <text x="640" y="130" text-anchor="middle" font-size="8" fill="#666">Threshold</text>
</svg>

*The rank scale from 30 kyu (absolute beginner) through amateur dan to 9p (professional). Kyu ranks count down; dan ranks count up.*

---

## Kyu Ranks (Beginner to Intermediate)

Kyu (Japanese for "grade" or "class") ranks run from **30 kyu** (sometimes 25 kyu, depending on the system) down to **1 kyu**. Lower numbers indicate stronger players. Here is a rough guide to what players at different kyu levels can typically do:

### 30-20 kyu: Learning the Rules
Players at this level are learning the basic mechanics -- how to place stones, what liberties are, and how capturing works. Games often feature large groups being captured because the player did not see the danger. The focus should be on playing many games and getting comfortable with the flow. See [Introduction](introduction.md) for a review of the fundamentals.

### 20-10 kyu: Understanding Territory
Players begin to grasp the concept of territory and can identify when groups are alive or dead in simple situations. They start to recognize basic shapes and can execute straightforward captures intentionally. Life-and-death problems (tsumego) become a useful study tool at this stage. See [Basic Tactics](basic-tactics.md) for patterns to study.

### 10-1 kyu: Solid Reading and Strategy
Players can read several moves ahead, know common corner patterns (joseki), and think about the whole board rather than just local fights. Opening theory and positional judgment start to develop. This range covers a wide spread of strength, and improvement often requires focused study. See [Strategy](strategy.md) and [Game Phases](game-phases.md) for guidance.

---

## Amateur Dan Ranks

After reaching 1 kyu, the next milestone is **1 dan** (often called "shodan," meaning "first grade"). Amateur dan ranks go from **1 dan** to **7 dan**, though some organizations recognize up to 8 or 9 dan amateur.

Each dan rank roughly corresponds to **one handicap stone** in difference. A 3 dan player giving a 1 dan player two handicap stones should produce an even game. Amateur dan players have strong reading ability, understand strategic concepts deeply, and can recognize and respond to complex tactical situations.

- **1 dan**: A significant achievement. The player understands all fundamental concepts and can apply them consistently.
- **3-4 dan**: Strong club player. Good positional judgment, solid reading, and creative play.
- **6-7 dan**: Among the strongest amateur players. Capable of competing in national-level tournaments.

---

## Professional Dan Ranks

Professional ranks run from **1 dan professional (1p)** to **9 dan professional (9p)**. The gap between amateur and professional ranks is substantial: a newly promoted 1p is roughly equivalent to an **8 or 9 dan amateur** in playing strength.

Professional status is earned differently across countries:

- **Japan and Korea**: Players typically enter professional training (insei) programs as children and qualify through highly competitive annual examinations. Only a handful of candidates are accepted each year.
- **China**: The national Go association administers qualifying tournaments and training programs.
- **International**: Some federations offer professional status through qualifying tournaments.

Professional dan promotions are earned through **tournament results** and **promotion matches**. A player accumulates wins in professional events; reaching certain thresholds triggers a promotion. Reaching 9p is a rare and prestigious accomplishment, held by the strongest players in the world.

---

## Handicap System

One of Go's great strengths is its **handicap system**, which allows players of different ranks to have competitive games. The weaker player places a set number of stones on the star points before play begins, and Black does not give komi (or gives reduced komi).

The general rule is **one handicap stone per rank of difference**:

| Rank Difference | Handicap Stones | Notes |
|:-:|:-:|:--|
| 0 | 0 | Even game; White gets komi |
| 1 | 0 | Black takes first move, no komi |
| 2 | 2 | Stones on opposite 4-4 points |
| 3 | 3 | Three star points |
| 4 | 4 | Four corner star points |
| 5 | 5 | Four corners + center |
| 6 | 6 | Four corners + two side points |
| 7 | 7 | |
| 8 | 8 | |
| 9 | 9 | Maximum standard handicap |

Handicap games are excellent for learning because the stronger player must take more risks, creating complex fighting situations. For an overview of how stones and rules work, see the [Introduction](introduction.md).

---

## Online vs In-Person Ranks

Ranks can vary between online servers and real-life (over-the-board) play. Each platform has its own rating algorithm and player pool, so a "5 kyu" on one server may not match a "5 kyu" on another. Here are some well-known differences:

- **OGS (Online Go Server)**: Generally well-calibrated. Ranks align reasonably with real-life strength for active players.
- **KGS (KGS Go Server)**: Historically one of the stricter servers. A KGS rank is often considered about 1-2 ranks stronger than the equivalent OGS rank.
- **Fox Weiqi (Tencent)**: Extremely popular in China with a large player pool. Ranks run on a different scale (18k to 9d) and tend to be deflated compared to Western servers.
- **Tygem / WBaduk**: Popular in Korea. Similar to Fox, ranks may be tougher than Western servers.

Do not worry too much about cross-server rank comparisons. Focus on improvement and consistent play. For a guide to online platforms, see [Playing Go](playing-go.md).

---

## Improving Your Rank

Improvement in Go comes from a combination of playing, studying, and reviewing. Here is a rough guide by level:

**Beginners (25k-15k):** Play as many games as you can, especially on 9x9 and 13x13. Learn the basic capturing patterns. Do easy [tsumego](glossary.md#tsumego) (life-and-death problems) every day.

**Intermediate (15k-5k):** Start reviewing your games to find mistakes. Study basic joseki (corner patterns). Do progressively harder tsumego. Play on the full 19x19 board regularly.

**Advanced Kyu (5k-1k):** Focus on whole-board thinking and direction of play. Study professional games. Do difficult tsumego. Work on your weakest area, whether that is the opening, middle game, or endgame. See [Game Phases](game-phases.md) for structured guidance.

**Dan Level (1d+):** Deep study of professional games, advanced tsumego, and positional judgment. Consider getting game reviews from stronger players or teachers. Participate in tournaments for serious practice.

For specific books, websites, and tools, visit [Resources](resources.md).

---

## See Also

- [Playing Go](playing-go.md) -- Where and how to play online and in person
- [Introduction](introduction.md) -- The rules of Go
- [Glossary](glossary.md) -- Go terminology explained
- [Resources](resources.md) -- Books, videos, and study tools
