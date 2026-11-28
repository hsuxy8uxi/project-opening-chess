# Project Opening — Annotated opening catalog

**41 unofficial opening-name proposals.** These names are not official Chess.com, Lichess or FIDE opening names, and descriptive replacements have not been exhaustively checked for prior usage. See the [evidence audit](EVIDENCE.md) for the opening-name comparison, game counts and tournament records. Historical records are not claims of invention or player endorsement. The Lugovskoy Gambit and Paulsen Variation are retained player-based proposals, not claims that either player invented or endorsed the line.

## Engine and evaluation method

- Engine: **Sunfish 2023**, JavaScript port of the original piece-square tables and search logic from [upstream commit 5de486c](https://github.com/thomasahle/sunfish/blob/5de486c5d64bbe468625b9852327c60723805ede/sunfish.py), by Thomas Dybdahl Ahle and contributors.
- Nominal fixed depth: 5 plies after each position, with the engine's quiescence search, pruning and iterative deepening. Fresh search for each distinct move prefix. Evaluations are calculated search estimates using the final fail-high bound from the converged search window (15 centipawn target width), not exact values.
- Score convention: White's perspective throughout; positive favors White, negative favors Black. Scores are in pawn units (100 centipawns = 1.00). The starting position was evaluated at +0.15.
- 91 distinct nonempty move prefixes were searched, totaling 1,310,717 search nodes, excluding the initial position search. Repeated prefixes reuse the same result. Every listed move was applied and checked for king exposure by the port.
- This is preliminary lightweight-engine analysis, not Stockfish output. The port was not independently cross-validated against upstream Python execution, and depth 5 is too shallow for strong theoretical conclusions. Small score differences are not reliable. Move explanations and reasons are human-readable strategic interpretations, not engine-generated commentary or evidence of actual player intentions.

## Contents

- [001 — French Defense: Gatekeeper Variation](#opening-001)
- [002 — Caro-Kann Defense: Outpost Variation](#opening-002)
- [003 — Zukertort Opening: Quiet Air Variation](#opening-003)
- [004 — Scandinavian Defense: Lugovskoy Gambit](#opening-004)
- [005 — Scandinavian Defense: Central Shelter Variation](#opening-005)
- [006 — Clemenz Opening: Paulsen Variation](#opening-006)
- [007 — Nimzowitsch Defense: Falcon Attack](#opening-007)
- [008 — Nimzowitsch Defense: Foundation Variation](#opening-008)
- [009 — Nimzowitsch Defense: Anchor Variation](#opening-009)
- [010 — Nimzowitsch Defense: Vanguard Attack](#opening-010)
- [011 — Owen Defense: Crossfire Variation](#opening-011)
- [012 — Owen Defense: Cavalry Variation](#opening-012)
- [013 — Owen Defense: Iron Front Variation](#opening-013)
- [014 — Owen Defense: Mirror Fianchetto Variation](#opening-014)
- [015 — Owen Defense: Shelter Variation](#opening-015)
- [016 — Pirc Defense: Flexible Knight Variation](#opening-016)
- [017 — Pirc Defense: Spearpoint Variation](#opening-017)
- [018 — Pirc Defense: Queen's Lance Variation](#opening-018)
- [019 — Pirc Defense: Reserve Variation](#opening-019)
- [020 — Caro-Kann Defense: Hammerhead Attack](#opening-020)
- [021 — Caro-Kann Defense: Premature Advance Variation](#opening-021)
- [022 — Caro-Kann Defense: Flexible Knight Variation](#opening-022)
- [023 — French Defense: Open Diagonal Variation](#opening-023)
- [024 — French Defense: Inner Knight Variation](#opening-024)
- [025 — French Defense: Delayed Kingside Fianchetto Variation](#opening-025)
- [026 — Polish Opening: Queenside Brace Variation](#opening-026)
- [027 — Scandinavian Defense, Portuguese Gambit: Queenside Interposition Variation](#opening-027)
- [028 — Caro-Kann Defense, von Hennig Gambit: Pawn Wedge Defense](#opening-028)
- [029 — Caro-Kann Defense, von Hennig Gambit: Bishop Chase Attack](#opening-029)
- [030 — Polish Opening: Early Castling Variation](#opening-030)
- [031 — English Opening: Crosswing Gambit](#opening-031)
- [032 — Polish Opening: Eastern Fianchetto Defense](#opening-032)
- [033 — Polish Opening: Parallel Fianchetto Defense](#opening-033)
- [034 — Portuguese Gambit: Queen Shield Variation](#opening-034)
- [035 — French Defense Advance: Bishop Check Variation](#opening-035)
- [036 — Danish Gambit: Queen Pressure Defense](#opening-036)
- [037 — Danish Gambit: Advanced Pawn Defense](#opening-037)
- [038 — Danish Gambit: Crosscurrent Countergambit](#opening-038)
- [039 — Danish Gambit: Westwind Countergambit](#opening-039)
- [040 — King's Gambit: Opposite Wing Countergambit](#opening-040)
- [041 — Queen's Gambit: Sidewinder Countergambit](#opening-041)

<a id="opening-001"></a>
## 001. French Defense: Gatekeeper Variation

**Move sequence:** `1.e4 e6 2.h3`  
**Final preliminary evaluation:** -0.25  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may want to prevent ...Bg4 before committing the center, or simply steer the French Defense into unfamiliar territory. The drawback is using a tempo on a flank pawn.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Occupies e4, controls d5 and f5, and frees the queen and king's bishop. |
| 1...e6 | +0.42 | Prepares ...d5 and opens a path for the king's bishop, while leaving the c8 bishop behind the e6 pawn. |
| 2.h3 | -0.25 | Controls g4 and gives the king a possible escape square later; does not develop a piece or add central pressure. |

**Game evidence:** 365Chess explorer lists the exact line and recorded continuations, including ...g6, ...c5 and ...d5. The earlier Johnpaul game lead is not needed. [Source](https://www.365chess.com/opening.php?m=4&ms=e4.e6.h3&n=747&ns=1.46.747)

<a id="opening-002"></a>
## 002. Caro-Kann Defense: Outpost Variation

**Move sequence:** `1.e4 c6 2.a4`  
**Final preliminary evaluation:** +0.06  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may seek queenside space, discourage ...b5, or prepare a later a5 advance. Black can still challenge the center normally.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims central space and opens the king's bishop and queen. |
| 1...c6 | +0.62 | Prepares ...d5 with pawn support from c6. |
| 2.a4 | +0.06 | Controls b5 and gains queenside space; delays central development. |

**Game evidence:** 365Chess lists two games: Barrow–Al Il and Grube–Yanik, both 0–1. [Source](https://www.365chess.com/opening.php?m=4&ms=e4.c6.a4&n=1461&ns=97.187.1461)

<a id="opening-003"></a>
## 003. Zukertort Opening: Quiet Air Variation

**Move sequence:** `1.Nf3 d6 2.h3`  
**Final preliminary evaluation:** +0.08  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may prefer a flexible knight opening with early kingside prophylaxis against ...Bg4. The center is still uncommitted.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.Nf3 | +0.11 | Develops the knight, controls d4 and e5, and prepares kingside castling. |
| 1...d6 | +0.39 | Controls e5 and opens the c8 bishop's diagonal; keeps several central structures available. |
| 2.h3 | +0.08 | Controls g4, preventing an unsupported piece from comfortably occupying that square, at the cost of a tempo. |

**Game evidence:** No direct game record confirmed in this audit. The Postny–Klenburg search result on 365Chess displayed a conflicting opening header, so it is not counted.

<a id="opening-004"></a>
## 004. Scandinavian Defense: Lugovskoy Gambit

**Move sequence:** `1.e4 d5 2.b3`  
**Final preliminary evaluation:** -0.99  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may intentionally leave the e4 pawn available to Black in order to develop the queenside bishop to b2 and seek activity. Compensation is not guaranteed.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims the center and frees the king's bishop. |
| 1...d5 | +0.21 | Immediately challenges the e4 pawn. |
| 2.b3 | -0.99 | Prepares Bb2 but leaves e4 available to ...dxe4; White may pursue development instead of immediate recovery. |

**Game evidence:** Maxim Lugovskoy–Debaraj Chatterjee, 2019, ½–½; HugoChess indexed game 2042422 displays the defining sequence. Source search result was accessible, but the player page redirected when reopened. [Source](https://www.hugochess.com/wbase/player/5070)

<a id="opening-005"></a>
## 005. Scandinavian Defense: Central Shelter Variation

**Move sequence:** `1.e4 d5 2.d3`  
**Final preliminary evaluation:** -0.40  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may want a solid center without exchanging pawns immediately. Black retains freedom to develop and challenge the position.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and opens lines for the queen and bishop. |
| 1...d5 | +0.21 | Directly challenges the e4 pawn. |
| 2.d3 | -0.40 | Supports e4, opens the c1 bishop, and accepts a relatively modest central setup. |

**Game evidence:** 14,514 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/scandinavian-defense/)

<a id="opening-006"></a>
## 006. Clemenz Opening: Paulsen Variation

**Move sequence:** `1.h3 e5 2.c4`  
**Final preliminary evaluation:** -0.39  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may aim for an English-style setup while using h3 to discourage ...Bg4. The early flank move costs time.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.h3 | +0.06 | Controls g4 and leaves the central pawns uncommitted. |
| 1...e5 | -0.03 | Claims central space and frees the f8 bishop and queen. |
| 2.c4 | -0.39 | Controls d5 and establishes an English-style queenside pawn structure. |

**Game evidence:** Wilfried Paulsen–Hermann von Gottschall, 1892; 365Chess indexed score displays 1.h3 e5 2.c4. The full page returned 403 when reopened. [Source](https://www.365chess.com/game.php?gid=2695115)

<a id="opening-007"></a>
## 007. Nimzowitsch Defense: Falcon Attack

**Move sequence:** `1.e4 Nc6 2.Bc4`  
**Final preliminary evaluation:** 0.00  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may seek rapid development and early pressure on f7 rather than establish a two-pawn center.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Occupies e4 and frees the king's bishop. |
| 1...Nc6 | +0.23 | Develops the knight, attacks e5, and controls d4. |
| 2.Bc4 | 0.00 | Develops the bishop toward f7 and prepares castling; ...Nf6 can challenge e4. |

**Game evidence:** 10,299 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/nimzowitsch-defense/)

<a id="opening-008"></a>
## 008. Nimzowitsch Defense: Foundation Variation

**Move sequence:** `1.e4 Nc6 2.c3`  
**Final preliminary evaluation:** -0.44  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may prepare a broad e4–d4 pawn center and avoid committing either knight immediately.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and frees the king's bishop. |
| 1...Nc6 | +0.23 | Develops the knight and controls d4 and e5. |
| 2.c3 | -0.44 | Supports a future d4 pawn advance, but occupies the natural c3 square for White's knight. |

**Game evidence:** 1,905 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/nimzowitsch-defense/)

<a id="opening-009"></a>
## 009. Nimzowitsch Defense: Anchor Variation

**Move sequence:** `1.e4 Nc6 2.d3`  
**Final preliminary evaluation:** -0.16  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may want a flexible, defended e4 pawn and a slower development plan.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and frees the king's bishop. |
| 1...Nc6 | +0.23 | Develops the knight and controls d4 and e5. |
| 2.d3 | -0.16 | Reinforces e4 and frees the c1 bishop, without directly challenging the c6 knight. |

**Game evidence:** 3,051 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/nimzowitsch-defense/)

<a id="opening-010"></a>
## 010. Nimzowitsch Defense: Vanguard Attack

**Move sequence:** `1.e4 Nc6 2.f4`  
**Final preliminary evaluation:** -0.18  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may aim for a broad kingside pawn center or attacking play; moving the f-pawn also loosens king safety.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and opens lines for the queen and bishop. |
| 1...Nc6 | +0.23 | Develops the knight and controls d4 and e5. |
| 2.f4 | -0.18 | Controls e5 and gains kingside space, while weakening the e1 king's diagonal toward h4. |

**Game evidence:** 4,300 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/nimzowitsch-defense/)

<a id="opening-011"></a>
## 011. Owen Defense: Crossfire Variation

**Move sequence:** `1.e4 b6 2.Bc4`  
**Final preliminary evaluation:** +0.27  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may seek quick bishop development and pressure on f7 before Black's queenside bishop is fully active.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and frees the king's bishop. |
| 1...b6 | +0.70 | Prepares ...Bb7 to pressure the long diagonal and e4. |
| 2.Bc4 | +0.27 | Develops the bishop toward f7 and prepares kingside castling. |

**Game evidence:** 13,104 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/owen-defense/)

<a id="opening-012"></a>
## 012. Owen Defense: Cavalry Variation

**Move sequence:** `1.e4 b6 2.Nf3`  
**Final preliminary evaluation:** +0.57  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may prefer normal knight development and a flexible center against the upcoming queenside fianchetto.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims the center. |
| 1...b6 | +0.70 | Prepares to develop the c8 bishop on b7. |
| 2.Nf3 | +0.57 | Develops the knight, controls e5 and d4, and prepares castling. |

**Game evidence:** 37,503 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/owen-defense/)

<a id="opening-013"></a>
## 013. Owen Defense: Iron Front Variation

**Move sequence:** `1.e4 b6 2.f4`  
**Final preliminary evaluation:** +0.12  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may seek a powerful pawn center and kingside initiative before Black completes the fianchetto.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and frees the king's bishop. |
| 1...b6 | +0.70 | Prepares ...Bb7 and long-diagonal pressure. |
| 2.f4 | +0.12 | Controls e5 and expands on the kingside; weakens the king's diagonal and may expose e4 to ...Bb7. |

**Game evidence:** 4,986 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/owen-defense/)

<a id="opening-014"></a>
## 014. Owen Defense: Mirror Fianchetto Variation

**Move sequence:** `1.e4 b6 2.g3`  
**Final preliminary evaluation:** +0.07  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may prefer a kingside fianchetto opposite Black's queenside fianchetto and a flexible central structure.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims central space and frees the king's bishop. |
| 1...b6 | +0.70 | Prepares ...Bb7. |
| 2.g3 | +0.07 | Prepares Bg2, potentially contesting the opposite long diagonal; does not directly defend e4. |

**Game evidence:** 1,367 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/owen-defense/)

<a id="opening-015"></a>
## 015. Owen Defense: Shelter Variation

**Move sequence:** `1.e4 b6 2.d3`  
**Final preliminary evaluation:** +0.33  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may want to reinforce e4 before ...Bb7 and keep the center compact.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and frees the king's bishop. |
| 1...b6 | +0.70 | Prepares queenside bishop development. |
| 2.d3 | +0.33 | Defends e4 and opens the c1 bishop's diagonal. |

**Game evidence:** 3,736 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/owen-defense/)

<a id="opening-016"></a>
## 016. Pirc Defense: Flexible Knight Variation

**Move sequence:** `1.e4 d6 2.Nf3`  
**Final preliminary evaluation:** +0.44  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may develop naturally without committing the d-pawn, retaining several possible opening structures.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and frees the king's bishop. |
| 1...d6 | +0.48 | Controls e5, opens the c8 bishop's diagonal, and keeps ...Nf6 or ...g6 available. |
| 2.Nf3 | +0.44 | Develops the knight, controls d4 and e5, and prepares kingside castling. |

**Game evidence:** Magnus Carlsen–Hikaru Nakamura, 2023-07-21, ½–½; TWIC game score confirms 1.e4 d6 2.Nf3. Also 80,977 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/games/2235820-carlsen-vs-nakamura-bullet-chess-winners-2023/)

<a id="opening-017"></a>
## 017. Pirc Defense: Spearpoint Variation

**Move sequence:** `1.e4 d6 2.Bc4`  
**Final preliminary evaluation:** +0.22  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may look for early activity on the a2–g8 diagonal and pressure on f7.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims central space and frees the king's bishop. |
| 1...d6 | +0.48 | Controls e5 and keeps Black's setup flexible. |
| 2.Bc4 | +0.22 | Develops the bishop toward f7 and prepares castling; Black may gain time with central pawn play. |

**Game evidence:** 22,733 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/pirc-defense/)

<a id="opening-018"></a>
## 018. Pirc Defense: Queen's Lance Variation

**Move sequence:** `1.e4 d6 2.Qf3`  
**Final preliminary evaluation:** -0.17  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may support e4 and combine the queen with a future Bc4 attack on f7, although early queen development can invite attacks.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and opens the queen's diagonal. |
| 1...d6 | +0.48 | Controls e5 and opens the c8 bishop's diagonal. |
| 2.Qf3 | -0.17 | Places the queen on f3, supports e4, eyes f7 along the f-file and occupies the knight's natural f3 square. |

**Game evidence:** 3,081 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/pirc-defense/)

<a id="opening-019"></a>
## 019. Pirc Defense: Reserve Variation

**Move sequence:** `1.e4 d6 2.d3`  
**Final preliminary evaluation:** +0.04  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may want a quiet, compact center and avoid committing to a specific Pirc main line.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and frees the king's bishop. |
| 1...d6 | +0.48 | Controls e5 and keeps central options open. |
| 2.d3 | +0.04 | Supports e4 and frees the c1 bishop; White has not developed a piece yet. |

**Game evidence:** 6,390 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/pirc-defense/)

<a id="opening-020"></a>
## 020. Caro-Kann Defense: Hammerhead Attack

**Move sequence:** `1.e4 c6 2.f4`  
**Final preliminary evaluation:** +0.10  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may seek kingside space and an e4–f4 pawn duo rather than immediately play d4.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Occupies e4 and frees the king's bishop. |
| 1...c6 | +0.62 | Prepares ...d5 with pawn support. |
| 2.f4 | +0.10 | Controls e5, gains space, and weakens the e1–h4 diagonal; Black can still challenge e4 with ...d5. |

**Game evidence:** 25,400 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/caro-kann-defense/)

<a id="opening-021"></a>
## 021. Caro-Kann Defense: Premature Advance Variation

**Move sequence:** `1.e4 c6 2.e5`  
**Final preliminary evaluation:** +0.07  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may seek space or avoid the conventional Caro-Kann move order by advancing before ...d5. Black can attack the advanced pawn and exploit the lost central tempo.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and opens lines for development. |
| 1...c6 | +0.62 | Prepares ...d5 and supports that square. |
| 2.e5 | +0.07 | Gains space and controls d6 and f6, but leaves e5 without pawn support. |

**Game evidence:** 7,463 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/caro-kann-defense/)

<a id="opening-022"></a>
## 022. Caro-Kann Defense: Flexible Knight Variation

**Move sequence:** `1.e4 c6 2.Nf3`  
**Final preliminary evaluation:** +0.42  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may prefer flexible knight development instead of immediately building an e4–d4 center.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and frees the king's bishop. |
| 1...c6 | +0.62 | Prepares a supported ...d5. |
| 2.Nf3 | +0.42 | Develops the knight, controls e5 and d4, and prepares castling. |

**Game evidence:** 184,156 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/caro-kann-defense/)

<a id="opening-023"></a>
## 023. French Defense: Open Diagonal Variation

**Move sequence:** `1.e4 e6 2.Bc4`  
**Final preliminary evaluation:** -0.18  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may seek quick bishop development and f7 pressure before the French central pawn structure is established.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and opens the bishop's diagonal. |
| 1...e6 | +0.42 | Prepares ...d5 and frees the f8 bishop. |
| 2.Bc4 | -0.18 | Develops the bishop toward the a2–g8 diagonal; the e6 pawn blocks its direct line to f7, and ...d5 may attack the bishop. |

**Game evidence:** 35,283 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/french-defense/)

<a id="opening-024"></a>
## 024. French Defense: Inner Knight Variation

**Move sequence:** `1.e4 e6 2.Ne2`  
**Final preliminary evaluation:** +0.09  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may reserve f3 for the f-pawn or another piece and develop the knight toward g3 or c3 later.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims central space and opens the king's bishop. |
| 1...e6 | +0.42 | Prepares ...d5 and opens the f8 bishop's diagonal. |
| 2.Ne2 | +0.09 | Develops the knight to e2, supports f4 and d4, and keeps the f-pawn free, but temporarily blocks the f1 bishop. |

**Game evidence:** Hikaru Nakamura–Wesley So, 2021-12-19, 1–0; TWIC 1415; exact sequence in PGN. [Source](https://chessmoments.com/games/1705414-nakamura-vs-so-chess-com-speed-2021/)

<a id="opening-025"></a>
## 025. French Defense: Delayed Kingside Fianchetto Variation

**Move sequence:** `1.e4 e6 2.d4 g6`  
**Final preliminary evaluation:** +0.65  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** Black may want a flexible double-pawn setup and a bishop on g7 rather than immediate ...d5. White has time to establish the center.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and opens lines for development. |
| 1...e6 | +0.42 | Prepares ...d5 and opens the f8 bishop's diagonal. |
| 2.d4 | +0.19 | Establishes a two-pawn center and frees the c1 bishop. |
| 2...g6 | +0.65 | Prepares ...Bg7 to pressure the long diagonal, delaying the standard ...d5 challenge. |

**Game evidence:** Maxime Vachier-Lagrave–Hikaru Nakamura, 2016-08-24, 0–1; TWIC 1138; exact sequence in PGN. [Source](https://chessmoments.com/games/593857-vachier-lagrave-vs-nakamura-chess-com-sf-blitz-1m-1spm-2016/)

<a id="opening-026"></a>
## 026. Polish Opening: Queenside Brace Variation

**Move sequence:** `1.b4 e6 2.Bb2 Nf6 3.a3`  
**Final preliminary evaluation:** -0.51  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may reinforce b4 against attacks and prepare a later b5 advance, while accepting delayed central development.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.b4 | -0.44 | Gains queenside space and prepares Bb2. |
| 1...e6 | -0.44 | Opens the f8 bishop and prepares central play. |
| 2.Bb2 | -0.42 | Develops the c1 bishop onto the long diagonal. |
| 2...Nf6 | -0.31 | Develops the knight and controls e4 and d5. |
| 3.a3 | -0.51 | Reinforces b4 and creates a queenside pawn base; does not develop another piece. |

**Game evidence:** Hikaru Nakamura–Gukesh D, 2025-10-04, 1–0; exact sequence in PGN. [Source](https://chessmoments.com/games/3185849-nakamura-vs-d-checkmate-usa-vs-india-2025/)

<a id="opening-027"></a>
## 027. Scandinavian Defense, Portuguese Gambit: Queenside Interposition Variation

**Move sequence:** `1.e4 d5 2.exd5 Nf6 3.d4 Bg4 4.f3 Bf5 5.Bb5+ c6`  
**Final preliminary evaluation:** +0.85  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** Black may block a bishop check while attacking the checking bishop and offering the c-pawn. White can consider taking it, so Black needs to justify the activity.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and frees the king's bishop. |
| 1...d5 | +0.21 | Challenges e4 immediately. |
| 2.exd5 | +0.14 | Takes Black's d-pawn and makes the e-file half-open for White. |
| 2...Nf6 | +0.76 | Develops the knight and attacks d5 instead of moving the queen to recapture immediately. |
| 3.d4 | +0.13 | Occupies d4 with a second central pawn and claims space; the d5 pawn is not defended by it. |
| 3...Bg4 | +1.22 | Develops the c8 bishop and pressures the d1 queen along g4–f3–e2–d1. |
| 4.f3 | +1.06 | Attacks the g4 bishop with the f-pawn and weakens White's kingside. |
| 4...Bf5 | +0.90 | Retreats the bishop to an active diagonal, where it attacks c2. |
| 5.Bb5+ | +0.82 | Checks the king along b5–c6–d7–e8 and develops the bishop. |
| 5...c6 | +0.85 | Blocks the check, attacks the b5 bishop, and leaves c6 available to capture. |

**Game evidence:** Anton Demchenko–Marat Dzhumaev, 2017-10-29, 1–0; exact opening sequence in recorded game. [Source](https://chessmoments.com/games/791764-demchenko-vs-dzhumaev-2nd-paytakht-cup-2017/)

<a id="opening-028"></a>
## 028. Caro-Kann Defense, von Hennig Gambit: Pawn Wedge Defense

**Move sequence:** `1.e4 c6 2.d4 d5 3.Nc3 dxe4 4.Bc4 Nf6 5.f3 e3`  
**Final preliminary evaluation:** +0.58  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** Black may advance the captured pawn to e3 to create a nuisance, gain space and interfere with White's intended recapture. White can try to surround or remove it.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and opens lines. |
| 1...c6 | +0.62 | Prepares ...d5 with support. |
| 2.d4 | +0.45 | Establishes the e4–d4 center. |
| 2...d5 | +0.56 | Challenges e4 with a supported central pawn. |
| 3.Nc3 | +0.30 | Develops the knight and defends e4. |
| 3...dxe4 | +0.28 | Captures the e4 pawn, opening the d-file for Black. |
| 4.Bc4 | -0.23 | Develops the bishop toward f7 instead of immediately recapturing. |
| 4...Nf6 | -0.40 | Develops the knight and defends the e4 pawn. |
| 5.f3 | -0.31 | Attacks the e4 pawn and offers another pawn if Black captures on f3. |
| 5...e3 | +0.58 | Pushes the pawn to e3, avoiding the immediate f-pawn capture and creating an advanced wedge. |

**Game evidence:** Lazaro Lorenzo De La Riva–Pavel Eljanov, 2023-04-11, 0–1; TWIC 1484; exact sequence in PGN. [Source](https://chessmoments.com/games/2128025-riva-vs-eljanov-titled-tue-11th-apr-early-2023/)

<a id="opening-029"></a>
## 029. Caro-Kann Defense, von Hennig Gambit: Bishop Chase Attack

**Move sequence:** `1.e4 c6 2.d4 d5 3.Nc3 dxe4 4.Bc4 Nf6 5.f3 Bf5 6.g4`  
**Final preliminary evaluation:** -0.39  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may try to gain time by attacking Black's exposed bishop and opening kingside lines. The f- and g-pawn advances can leave White's king vulnerable.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and opens lines. |
| 1...c6 | +0.62 | Prepares ...d5 with support. |
| 2.d4 | +0.45 | Establishes a two-pawn center. |
| 2...d5 | +0.56 | Challenges e4. |
| 3.Nc3 | +0.30 | Develops the knight and defends e4. |
| 3...dxe4 | +0.28 | Captures e4 and gives Black a temporary extra pawn. |
| 4.Bc4 | -0.23 | Develops the bishop toward f7 instead of recapturing. |
| 4...Nf6 | -0.40 | Develops the knight and reinforces e4. |
| 5.f3 | -0.31 | Challenges the e4 pawn with the f-pawn. |
| 5...Bf5 | -0.26 | Develops the c8 bishop to f5, adding another defender of e4. |
| 6.g4 | -0.39 | Attacks the f5 bishop and gains kingside space, at the cost of king safety. |

**Game evidence:** Oleg Badmatsyrenov–Rasmus Svane, 2023-08-15, 1–0; TWIC 1502; exact sequence in PGN. [Source](https://chessmoments.com/games/2266426-badmatsyrenov-vs-svane-titled-tue-15th-aug-early-2023/)

<a id="opening-030"></a>
## 030. Polish Opening: Early Castling Variation

**Move sequence:** `1.b4 e5 2.Bb2 Bxb4 3.Bxe5 Nf6 4.e3 O-O`  
**Final preliminary evaluation:** -0.93  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** Black may prioritize king safety over winning back the e5 pawn or further central activity; White can attempt to exploit the exposed bishop and incomplete development.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.b4 | -0.44 | Gains queenside space and prepares Bb2. |
| 1...e5 | -0.27 | Claims the center and opens the f8 bishop. |
| 2.Bb2 | -0.75 | Develops the bishop and attacks e5 along the long diagonal. |
| 2...Bxb4 | -0.71 | Captures b4 and develops the bishop. |
| 3.Bxe5 | -0.60 | Captures e5 and restores material balance. |
| 3...Nf6 | -0.74 | Develops the knight, protects h7, and prepares castling. |
| 4.e3 | -0.93 | Frees the f1 bishop and supports d4. |
| 4...O-O | -0.93 | Castles kingside, bringing the rook to f8 and improving king safety. |

**Game evidence:** Shakhriyar Mamedyarov–Anish Giri, 2018-09-07, 0–1; TWIC 1244; exact sequence in PGN. [Source](https://chessmoments.com/games/946856-mamedyarov-vs-giri-chess-com-speed-3m-1spm-2018/)

<a id="opening-031"></a>
## 031. English Opening: Crosswing Gambit

**Move sequence:** `1.c4 e5 2.b4`  
**Final preliminary evaluation:** -1.16  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may offer the b-pawn to obtain open queenside lines and rapid bishop development. Black may simply accept the pawn with ...Bxb4.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.c4 | -0.06 | Controls d5 and prepares flexible development. |
| 1...e5 | +0.01 | Claims e5 and opens the f8 bishop. |
| 2.b4 | -1.16 | Offers the b-pawn to the f8 bishop while gaining queenside space; White hopes for activity. |

**Game evidence:** Three distinct game IDs in the 20,058-row Lichess CSV dataset (datasnaek/chess, mirrored at [GitHub source](https://github.com/Tanvib24/chess-outcome-prediction/blob/main/data/games.csv), blob `21bbb99067886a2a6eec881b99f30621cc2706a4`): [mwcADhNn](https://lichess.org/mwcADhNn), [EcGpAnob](https://lichess.org/EcGpAnob), [GtaYRXbm](https://lichess.org/GtaYRXbm). All three move lists start c4 e5 b4; two are rated. Live game pages were not retrievable. **Naming conflict:** a [ChessBio indexed entry](https://chessbio.com/term/english%20opening%3A%20wing%20gambit) describes this exact sequence as English Opening: Wing Gambit, but its full page returned an error. Crosswing is retained as a proposal under naming review, not a verified unnamed line.

<a id="opening-032"></a>
## 032. Polish Opening: Eastern Fianchetto Defense

**Move sequence:** `1.b4 g6`  
**Final preliminary evaluation:** -0.03  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** Black may prefer a kingside fianchetto against White's flank opening, keeping the central pawn structure flexible.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.b4 | -0.44 | Gains queenside space and prepares Bb2. |
| 1...g6 | -0.03 | Prepares ...Bg7 to control the long diagonal, including b2 and a1. |

**Game evidence:** 2,354 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/polish-opening/)

<a id="opening-033"></a>
## 033. Polish Opening: Parallel Fianchetto Defense

**Move sequence:** `1.b4 b6`  
**Final preliminary evaluation:** +0.09  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** Black may mirror White's intended queenside bishop development and reserve the central pawns.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.b4 | -0.44 | Gains queenside space and prepares Bb2. |
| 1...b6 | +0.09 | Prepares ...Bb7 and controls a5 and c5, while leaving the center uncommitted. |

**Game evidence:** 1,328 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/openings/polish-opening/)

<a id="opening-034"></a>
## 034. Portuguese Gambit: Queen Shield Variation

**Move sequence:** `1.e4 d5 2.exd5 Nf6 3.d4 Bg4 4.Qd3`  
**Final preliminary evaluation:** +0.01  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may move the queen away from the bishop's pressure while defending the d4 pawn. The queen can become a target for developing moves.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and opens lines. |
| 1...d5 | +0.21 | Challenges the center. |
| 2.exd5 | +0.14 | Captures Black's d-pawn. |
| 2...Nf6 | +0.76 | Develops the knight and attacks d5. |
| 3.d4 | +0.13 | Occupies d4 and claims additional central space; the pawn on d5 remains undefended by d4. |
| 3...Bg4 | +1.22 | Develops the bishop and attacks the d1 queen along the open diagonal. |
| 4.Qd3 | +0.01 | Moves the queen off the attacked d1 square, directly defends d4, and leaves the queen available for later central or kingside play. |

**Game evidence:** 70 games in the September 2026 Lichess sample; 4.Qd3 after 1.e4 d5 2.exd5 Nf6 3.d4 Bg4. [Source](https://chessmoments.com/openings/scandinavian-defense-portuguese-gambit/).

<a id="opening-035"></a>
## 035. French Defense Advance: Bishop Check Variation

**Move sequence:** `1.e4 e6 2.d4 d5 3.e5 c5 4.Bb5+`  
**Final preliminary evaluation:** +0.12  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** White may seek to interrupt Black's development with a check and gain a tempo to rearrange the bishop. Black can block the check and continue attacking d4.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and frees the king's bishop. |
| 1...e6 | +0.42 | Prepares ...d5. |
| 2.d4 | +0.19 | Establishes a two-pawn center. |
| 2...d5 | +0.43 | Challenges e4. |
| 3.e5 | +0.17 | Advances e5, gaining space and controlling d6 and f6. |
| 3...c5 | +0.39 | Attacks d4, challenging the base of White's pawn chain. |
| 4.Bb5+ | +0.12 | Develops the bishop with check along b5–c6–d7–e8. |

**Game evidence:** 2,448 games in the September 2026 Lichess sample; 4.Bb5+ after 1.e4 e6 2.d4 d5 3.e5 c5. [Source](https://chessmoments.com/openings/french-defense-advance-variation-2/).

<a id="opening-036"></a>
## 036. Danish Gambit: Queen Pressure Defense

**Move sequence:** `1.e4 e5 2.d4 exd4 3.c3 Qe7`  
**Final preliminary evaluation:** -0.35  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** Black may aim to put immediate pressure on e4 with the queen and avoid automatically accepting the c-pawn. Early queen development can invite tempi.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and opens lines. |
| 1...e5 | +0.25 | Matches White's central pawn and frees the f8 bishop. |
| 2.d4 | +0.02 | Challenges e5 and offers the d-pawn. |
| 2...exd4 | +0.01 | Captures White's d-pawn. |
| 3.c3 | -0.48 | Offers the c-pawn to accelerate development and open lines. |
| 3...Qe7 | -0.35 | Develops the queen to e7, attacking e4 down the e-file; does not take the c-pawn. |

**Game evidence:** Nikolas Theodorou–Gawain Jones, 2022-11-12, 1–0; TWIC 1462. Also 633 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/games/1986601-theodorou-vs-jones-chess-com-speedchess-q2sw-2022/)

<a id="opening-037"></a>
## 037. Danish Gambit: Advanced Pawn Defense

**Move sequence:** `1.e4 e5 2.d4 exd4 3.c3 d3`  
**Final preliminary evaluation:** +0.46  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** Black may advance the captured d-pawn rather than accept the c-pawn, forcing White to decide how to deal with the wedge on d3.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims e4 and frees the king's bishop. |
| 1...e5 | +0.25 | Claims e5 and frees the king's bishop. |
| 2.d4 | +0.02 | Challenges e5 and offers the d-pawn. |
| 2...exd4 | +0.01 | Captures d4. |
| 3.c3 | -0.48 | Offers c3 to open development lines. |
| 3...d3 | +0.46 | Advances the pawn to d3, where it may restrict White's pieces or be captured by the f1 bishop. |

**Game evidence:** Nikolas Theodorou–Pa Iniyan, 2022-05-21, 0–1; TWIC 1437. Also 1,138 games in the September 2026 Lichess sample. [Source](https://chessmoments.com/games/1822479-theodorou-vs-iniyan-chess-com-rcc-wk15-swiss-2022/)

<a id="opening-038"></a>
## 038. Danish Gambit: Crosscurrent Countergambit

**Move sequence:** `1.e4 e5 2.d4 exd4 3.c3 f5`  
**Final preliminary evaluation:** +0.13  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** Black may counter White's pawn sacrifice with a direct f-pawn offer, hoping to undermine e4 and create open lines. This can also weaken Black's king.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims the center. |
| 1...e5 | +0.25 | Matches White's central pawn. |
| 2.d4 | +0.02 | Challenges e5 and offers the d-pawn. |
| 2...exd4 | +0.01 | Accepts the d-pawn. |
| 3.c3 | -0.48 | Offers a second pawn to speed development. |
| 3...f5 | +0.13 | Challenges e4 and offers f5 to exf5; declines the immediate c-pawn capture. |

**Game evidence:** No direct game record confirmed in this audit. Zero exact prefixes in the 20,058-row Lichess CSV sample; this is not an all-time count.

<a id="opening-039"></a>
## 039. Danish Gambit: Westwind Countergambit

**Move sequence:** `1.e4 e5 2.d4 exd4 3.c3 b5`  
**Final preliminary evaluation:** +0.81  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** Black may counter the Danish Gambit with a queenside pawn offer to distract White's development and create open lines. The pawn can be captured by the f1 bishop.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims the center. |
| 1...e5 | +0.25 | Occupies e5. |
| 2.d4 | +0.02 | Challenges e5 and offers the d-pawn. |
| 2...exd4 | +0.01 | Captures d4. |
| 3.c3 | -0.48 | Offers the c-pawn for development. |
| 3...b5 | +0.81 | Advances b5 and offers the pawn to Bxb5, seeking queenside activity instead of taking c3. |

**Game evidence:** No direct game record confirmed in this audit. Zero exact prefixes in the 20,058-row Lichess CSV sample; this is not an all-time count.

<a id="opening-040"></a>
## 040. King's Gambit: Opposite Wing Countergambit

**Move sequence:** `1.e4 e5 2.f4 b5`  
**Final preliminary evaluation:** +0.72  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** Black may decline the conventional f-pawn capture and counter with a queenside pawn offer, hoping to surprise White and divert development.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.e4 | +0.05 | Claims central space. |
| 1...e5 | +0.25 | Matches White's central pawn. |
| 2.f4 | -0.62 | Offers the f-pawn to ...exf4 in exchange for central and attacking chances. |
| 2...b5 | +0.72 | Offers b5 to Bxb5, opening the possibility of queenside activity instead of accepting the f-pawn. |

**Game evidence:** No direct game record confirmed in this audit. A 1981 Tennessee Chess News text extraction has ambiguous notation (B5), so it is not counted as 2...b5.

<a id="opening-041"></a>
## 041. Queen's Gambit: Sidewinder Countergambit

**Move sequence:** `1.d4 d5 2.c4 g5`  
**Final preliminary evaluation:** +0.71  
**Engine:** Sunfish 2023 JS port, depth 5.

**Why play it?** Black may answer White's c-pawn offer with an unconventional kingside pawn sacrifice, hoping for open lines and surprise value. The move exposes Black's kingside and can be met by Bxg5.

| Move | Position evaluation (White) | What the move does |
|---|---:|---|
| 1.d4 | +0.19 | Claims d4 and frees the c1 bishop. |
| 1...d5 | +0.20 | Contests the center with d5. |
| 2.c4 | -0.27 | Offers the c-pawn to challenge Black's central pawn. |
| 2...g5 | +0.71 | Offers g5 to Bxg5 while gaining kingside space, instead of capturing c4. |

**Game evidence:** Exact sequence independently indexed on [Schachzeit](https://www.schachzeit.com/en/openings/queens-gambit/with/g5), but the full page could not be retrieved and no actual game or count was confirmed.
