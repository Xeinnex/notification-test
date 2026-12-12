# notification-test

Learning demo: a GitHub Actions workflow that sends sample push notifications with [ntfy](https://ntfy.sh).

- Runs only when started by hand (Actions tab > "ntfy demo" > Run workflow). No schedule.
- The ntfy topic is stored in the repo secret `NTFY_TOPIC`, so it is not visible in the code.
- Samples: plain message, title + emoji tags, priorities 1-5, Markdown, click URL, action buttons, image attachment, delayed delivery.

## Web push without ntfy

`docs/` is a GitHub Pages site (https://xeinnex.github.io/notification-test/) that subscribes Chrome on the phone to standard Web Push.
The `web push (no ntfy)` workflow sends to it through Google's push service directly.
Secrets: `VAPID_PRIVATE_KEY` (signing key) and `PUSH_SUBSCRIPTION` (the "ticket" the page shows). The VAPID public key is in the page and workflow.

## Best value tonight (runs on the phone)

`docs/best-bet.html`: a button that, in the phone's browser, reads ESPN's NBA scoreboard (DraftKings moneylines) and ESPN's BPI game projection, removes the bookmaker's cut, picks the team with the biggest ESPN-minus-book edge, and shows one local notification. No GitHub Actions, no ntfy, no server.

## Hoop Edge (installable app)

`docs/app/` is an installable web app (PWA): https://xeinnex.github.io/notification-test/app/
Tap the ball: the phone reads ESPN's NBA odds and BPI projections, picks the biggest edge, shows it with the full board, and sends one notification.
The service worker keeps a copy of the app on the phone, so after install it opens without reaching GitHub.
