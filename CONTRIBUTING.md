# Contributing to Project Opening

Anyone may propose a chess opening name. No title, minimum rating or audience is required.

## Proposal requirements

- One opening per proposal; include exact moves in standard algebraic notation (SAN), starting from the standard position.
- Check the resulting position and alternate move orders against existing opening databases, including [Lichess chess-openings](https://github.com/lichess-org/chess-openings) and [Chess.com openings](https://www.chess.com/openings). Report what was checked; absence from one database is not proof of novelty.
- Prefer a distinctive, meaningful, non-offensive name. Use the established parent opening where appropriate.
- A gambit must offer material intentionally; a countergambit must respond to the opponent's gambit with a material offer. Use Variation, Defense, Attack or System when more appropriate.
- Include a game, link, PGN or original analysis where available. A legal, interesting line can be proposed without a historical game, but clearly disclose missing evidence.
- For names honoring players, distinguish documented use from invention. Do not claim priority without evidence or imply a player's endorsement. Earlier documented use is relevant, not necessarily decisive.
- Engine evaluations are optional; if included, identify engine, version and search settings.

## Review

Reviewers check legality, transpositions, existing terminology, rationale, evidence and classification. The goal is to avoid duplicate names, misleading claims and low-effort spam, not to exclude unusual or weak lines.

Maintainers record the decision and reasons in the issue. Suggested statuses: proposed, needs evidence, under review, accepted by Project Opening, declined, superseded. Acceptance here does not confer official or independent recognition. Corrections are welcome.

Please be respectful. Do not post private personal information or submit names intended to harass others. Do not copy copyrighted annotations without permission.

## Data format

The tab-separated catalog stores a stable ID, proposed name, defining moves, status and evidence notes. Retain stable IDs when correcting a name. Existing proposals are a starting point, not an authoritative opening dictionary.
