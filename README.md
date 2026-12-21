# RAX Investment Table

Real Sports RAX investment table: bulk sale price + rarity -> max price to pay per Real Score, served by GitHub Pages: https://xeinnex.github.io/notification-test/app/
Installable web app (Chrome ⋮ > Install app). Runs entirely on the phone; settings saved in localStorage.

- Rarity thresholds, multipliers, colors, fee options and defaults live in the config block at the top of the script in `docs/app/index.html`.
- Hamburger menu (top right) switches between the calculator and Color Tap (`docs/app/colors.html`): 8 color buttons (blue, red, yellow, green, orange, purple, black, white); tapping one turns the whole background that color. Colors are in `COLORS` in that file.
- Selling fee is an assumption, not a verified marketplace rule.
- Previous experiments (ntfy workflows, web push, Hoop Edge) are on the `backup-hoop-edge` branch.
