# Kendrick Replay Lab

Play at **https://276kendrick.github.io/replay-lab/**.

The complete source, tests, and licensed assets are in `replay-lab-source.zip`. The read-only Pages workflow extracts this bundle, runs the checks, and publishes `dist/`. Download and extract the bundle to edit individual files.


A mobile-friendly chess arcade for 276kendrick. The title screen opens into tactical exercises from completed games, an opening bot, a character locker, and a cosmetic shop. Progress stays in the current browser and can be moved with save export/import.

## What works

- Fifteen reviewed exercises from thirteen real games, with exact game replay, move validation, hints, alternative-move checking, original-game comparison, and automatically played training replies.
- Separate labels for mistakes, missed opportunities, faster finishes, and successful patterns.
- Five-position sessions and browser-local spaced review. Mastery requires clean reviews when positions are due; immediate repetition does not manufacture mastery.
- Public completed-game refresh and optional local Stockfish 19 lite scans that create up to three additional practice positions per game.
- Progress backup import/export. Progress is browser-local, not synchronized across devices.

## Source and validation

`dist/` is a buildless static application. `chess.js` 1.4.0 handles legality and game state. The optional unmodified Stockfish.js 19.0.2 lite worker runs in the browser. The curated exercises were reviewed with full Stockfish 19. A quick browser scan is not an exhaustive game review.

`scripts/build-drills.py` regenerates the reviewed deck from public completed-game PGNs. `node scripts/check.mjs` checks exact original-game replay, all training lines and alternatives, mate variations, queen captures, and spaced-review behavior.

The application never sends chess moves or commands to Chess.com and does not read ongoing games.

## Licenses

Application code: GPL-3.0-or-later. Third-party notices and license texts are in `dist/licenses/`. Stockfish corresponding source and build instructions: https://github.com/nmrugg/stockfish.js/releases/tag/v19.0.2 .


Board motion and explanations: pieces animate between legal positions, including castling, promotion and en passant. Hints and reviewed continuations show colored arrows; hypothetical routes use dashed lines. The board controls offer Normal, Slow and Off motion plus an arrow toggle. Device reduced-motion settings are respected. These preferences are included in browser-local backups; old backups receive safe defaults. Replaying an already-solved explanation preserves its recorded result.

Additional verification: `node scripts/check-board-effects.mjs` checks all stored move transitions, special moves, flipped-board geometry, staged hint arrows, and explanation sequences. UI checks cover desktop and phone layouts, rejected-move arrows, solution replay without duplicate grading, and disabling motion/arrows.


## Opening bot

The Opening bot tab offers nine starting positions for the user's 1.e4 and ...e5 repertoire, including open games, the Sicilian, Smith–Morra, Danish, Italian, Scotch and Vienna positions. Practice and Challenge use varied legal opening replies, then Stockfish with different skill/search settings. They are not calibrated Elo ratings. Rounds are untimed and end after move 12 or 20; the user can end earlier or continue into a full game.

The bot shares the existing local engine through its serialized queue; starting or reviewing a bot round is blocked while a completed-game scan runs. Analysis explicitly restores full skill, while bot turns set the selected skill. Position tokens prevent canceled searches or line playback from making stale moves.

The first twelve moves are reviewed after the round. Preset moves are excluded from player grading. Legal improvements from quick engine comparisons can become up to three retry exercises, with optional hints and animated continuations. Opening habit observations and engine suggestions are labeled separately. No accuracy percentage or rated strength is inferred. Active rounds and the last eight completed rounds are saved in browser storage and included in backups; PGN export is available. Saved reviews are recomputed when reopening a completed round.

`node scripts/check-opening-bot.mjs` validates all nine presets and 149 prepared-reply positions, serialization and backup sanitization, both colors' takebacks, hints, pause/resume, stale-search cancellation, automatic round completion and continuation. Browser QA checks actual Stockfish free play, tactical reviews for both colors, retry exercises, hints/arrows, solution playback, persistence after reload, board flip, and phone layouts.


## Arcade progression

The interface now uses an arcade cabinet style with an XP display, daily missions, clean-solve chains and eight achievements. XP measures practice activity and is separate from rating and the existing due-review mastery system. Existing saved real-game drill history is credited once per position and Pacific date, with one possible clean-solve upgrade. Replaying a viewed explanation does not add another award.

Opening rounds qualify after at least six player decisions in the opening, excluding preset moves. The first three qualifying rounds per Pacific day receive XP. Repairs earn credit once per round/position, with a three-repair daily limit. A five-position session bonus is awarded once daily. Mission bonuses are deduplicated; streaks use America/Los_Angeles dates. The award ledger travels in the existing backup format, and older backups are migrated from their actual saved history.

`node scripts/check-arcade.mjs` verifies reward limits, duplicates, upgrades, missions, dates, streaks, achievements, qualifying bot rounds, repairs, session bonuses, imports and mastery separation. `node scripts/check-arcade-views.mjs` renders the actual app templates and tests active/solved practice panels, the new dashboard, mobile shell and session completion in Node. Existing chess, opening-bot and animation checks remain applicable.


## Characters, styles, and boards

The title screen shows the equipped character, current level, and coins. The locker unlocks the Pawn, Knight, Bishop, Rook, Queen, and King characters at levels 1, 3, 5, 8, 12, and 18. These are practice ranks, separate from Chess.com ratings. Characters appear in the profile and beside the player on the board; every chess piece keeps its correct identity and legal moves.

One coin is earned per five XP. Coins buy six additional piece palettes and six custom board themes. Purchased styles can be equipped separately from the character; the equipped palette applies to the player’s side, including moving and captured animation sprites. The other side uses the classic set. Purchases and equipped items travel with exported saves. Repeated purchases and insufficient-balance spending are rejected.

All 72 cosmetic sprites preserve the bundled Cburnett chess-piece paths and change only their palettes. `node scripts/build-skins.mjs` regenerates them. Their existing third-party license terms remain in `dist/licenses/`.

`node scripts/check-cosmetics.mjs` checks ranks, coins, purchases, equipped ownership, saves, palettes, and board variables. `node scripts/check-pages.mjs` checks root/project-prefix assets and the GitHub Pages workflow. See [GITHUB_PAGES.md](GITHUB_PAGES.md) for publishing and moving an existing save.


## Focused screens

Home now recommends one short five-position session. Missions and achievements live in Progress, with a separate tab for each. Practice and game libraries initially show five entries. The locker surfaces owned characters and the next unlock, while later items stay in expandable sections. Bot setup uses simple defaults with optional customization. Board options and original-game comparisons open on request.

The app still uses the fixed 276kendrick profile. General Chess.com username onboarding is planned, not implemented; see [PRODUCT_ROADMAP.md](PRODUCT_ROADMAP.md). Existing saves, rewards, and equipment remain compatible.
