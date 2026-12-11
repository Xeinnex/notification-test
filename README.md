# notification-test

Learning demo: a GitHub Actions workflow that sends sample push notifications with [ntfy](https://ntfy.sh).

- Runs only when started by hand (Actions tab > "ntfy demo" > Run workflow). No schedule.
- The ntfy topic is stored in the repo secret `NTFY_TOPIC`, so it is not visible in the code.
- Samples: plain message, title + emoji tags, priorities 1-5, Markdown, click URL, action buttons, image attachment, delayed delivery.
