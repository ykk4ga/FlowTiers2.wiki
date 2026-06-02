# FlowTiers 1.10-1.14

  **New — Nametag Layout Editor**
  - Reworked the nametag layout changer — drag modules between the **left** and **right** of your name
  - Right-click any module to open its settings
  - Per-module controls: choose side (Left/Right), toggle **Visible**, toggle **Label** (e.g. for the SR module)
  - Live preview now shows your **real player stats** instead of placeholders

  **Changed**
  - General improvements and polish across the mod

  **Compatibility**
  - NeoForge fixes

  **Fixed**
  - Fixed nametag rendering
  - Fixed author name misspelling (decl → fecl)

  ---

  # FlowTiers 1.9

  **New**
  - Added a separator for cleaner UI
  - New player stats screen, plus more info shown on the leaderboard

  **Compatibility**
  - Now works with Lunar Client

  **Changed**
  - Small tweaks across various areas to improve the overall feel

  **Performance**
  - General performance improvements

  **Fixed**
  - Fixed multiple bugs

  ---

  # FlowTiers 1.8

  **ELO History Graph**
  - Click any ladder row on the player stats screen to see a full ELO history graph
  - Hover over dots to see ELO + gain/loss tooltips
  - Works on all versions (1.21 through 26.x)

  **Leaderboard**
  - Always opens on the **Global** tab
  - Clicking a player from a specific ladder auto-opens their graph for that ladder
  - Removed the title bar for more space

  **Player Stats Screen**
  - More compact layout — now fits laptop screens
  - Columns no longer run off screen

  **New Keybind**
  - `K` — instantly view your own stats screen

  **Fixed**
  - Tab-list stats now show correctly on 26.x
  - Ranked duplicate suppression no longer causes false positives
  - Nametag layout screen now fits small screens
  - Keybinds menu now shows the category name "FlowTiers" correctly

  ---

  # FlowTiers 1.7

  *Colored nametag stats, position color, HUD improvements, and leaderboard layout.*

  **Nametag Colors**
  - Added colored tier option (by tier rank, default **ON**)
  - Added colored ELO option (default **ON**)
  - Added colored position option (default **OFF**, white)
  - Position color now matches the player's tier color
  - The `#` label before a position uses the same color as the number
  - ELO is now white when color is disabled (was green)

  **Position**
  - Fixed `positionColor()` to use tier-based coloring instead of the rank number
  - Fixed the `#` before a position using the wrong gray color

  **HUD**
  - Fixed hardcoded gold color on the position line
  - Fixed hardcoded gold color on the gamemode name
  - Position line now uses tier-based color when `coloredPosition` is enabled
  - Added `positionColor()` method to both HUD versions

  **Config**
  - Added `coloredTier`, `coloredElo`, and `coloredPosition` toggles to the Nametag & Tab section
  - All three toggles added to both `src/client` and `client26` config screens
  - Added `coloredTier` and `coloredPosition` to `FlowTierClientConfig` load/save
  - Moved the Nametag Layout and Place HUD buttons to the top of their sections

  **Leaderboard**
  - Reduced row height and moved the table up for more visible entries
  - Removed the title text from the leaderboard screen
  - Fixed the Streak column overflowing off screen on the player stats screen
  - Fixed spacing between all columns on the player stats screen

  **Preview**
  - Nametag layout preview now uses real player stats when available
  - Preview shows colors matching the actual nametag

  **fabric.mod.json**
  - Added contact links (homepage: flowpvp.gg, issues: GitHub)
  - Added both authors (decl, micahcode)

---

**Older versions:** changes 1.0-1.6 on the old GitHub:
  [ykk4ga/FlowTiers](https://github.com/ykk4ga/FlowTiers).