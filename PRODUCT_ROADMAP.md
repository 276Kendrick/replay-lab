# Replay Lab product direction

## Now: short, focused screens

The title has one main action. Home recommends five positions. Practice shows five library entries initially and reveals more on request. Progress uses separate Overview, Missions, and Achievements tabs. The locker shows owned characters and the next rank; the full path and later shop items are available in expandable sections. Opening setup starts with side selection and useful defaults; customization, recent rounds, board options, original-move comparison, and source details open only when needed. Existing rewards and saved progress remain intact.

## Later: personalized Chess.com accounts

This release still trains the fixed 276kendrick profile. There is no working username connection form yet. Add a short first-run flow: enter a public Chess.com username, verify the public profile, import a small set of completed games, then show one recommended training session. Keep cosmetics and other optional features out of onboarding.

Before supporting multiple accounts, namespace game libraries, due reviews, scan status, and training recommendations by normalized username. Keep local arcade ownership separate from imported game identity, and decide explicitly whether coins and equipment belong to the local player or a profile. Version and migrate backups without mixing one account's tactical history with another's. Replace fixed account labels, PGN headers, API paths, and backup checks together.

Use public read-only Chess.com profile, stats, archive index, and monthly archives. Request monthly archives serially, account for caching and month boundaries, and read completed games only. No Chess.com password is required for public game import. Treat unavailable usernames and empty histories as clear, recoverable states.

Generate a few relevant drills from verified legal positions. Validate tactical suggestions with the available engine and label the search limits. Record the source game and move number, avoid ongoing-game analysis, and let the user try a position before showing the answer. An account switch must not silently replace or erase existing saved progress.
