# Inbox Impossible — An IMAP Puzzle

A short, funny mailbox adventure where students fix a school email mix-up and find out first-hand why IMAP keeps folders and read/unread status in sync across devices.

**[▶ Play it live](https://richardtokar.github.io/IMAP/)** · No install, no login — runs in any modern browser.

![Screenshot of Inbox Impossible](.github/screenshot.png)

## What students do

- Read a 30-second briefing on mail servers, email clients, and protocols, with quick cards for IMAP, POP3, SMTP, and HTML. Then "accept the mission": the principal's cat has scrambled the school's email.
- **Puzzle 1 – Read here. Unread there?!** Mark an email read on the Phone using POP3, switch to the Laptop, and spot that its copy is still unread. Then pick the right repair tool from POP3, SMTP, HTML, or IMAP. Each wrong choice explains what that protocol actually does.
- **Puzzle 2 – Operation: sort the chaos.** With IMAP connected, mark messages read and move them into the right folders (School, Snack Vault, Inbox), then switch devices to confirm every online device shows the same mailbox.
- **Puzzle 3 – The tablet missed the memo.** Update a message on the Laptop while the Tablet is offline, predict what the Tablet will show after it syncs, then reconnect it and watch it catch up.
- Use the mission checklist, **Check my work**, and **Need a hint?** buttons along the way. They earn a badge for each puzzle.
- Finish with a two-question check (IMAP vs. POP3/SMTP/HTML, and what happens when an offline device reconnects), then reach a "Mission accomplished" screen with all three badges.

## Learning objectives

- Students will be able to explain what IMAP does and how it differs from POP3.
- Students will be able to distinguish the jobs of IMAP, POP3, and SMTP, and recognize that HTML is a formatting language, not a mail protocol.
- Students will be able to predict how folder moves and read/unread status appear on multiple devices using IMAP.
- Students will be able to describe what happens when an offline device reconnects and synchronizes with the mail server.

## Exam alignment

- **CompTIA Network+ (N10-009)**
  - 1.0 Networking Concepts: common application-layer protocols (IMAP, POP3, SMTP)
- **CompTIA A+ Core 1 (220-1201)**
  - 1.0 Mobile Devices: keeping email in sync across phones, tablets, and laptops
  - 2.0 Networking: email protocols and what each one is used for

## Using it in class

- **Time:** 5–7 minutes for most students (the start screen says the same). Plan 10 minutes with a short debrief.
- **Hook:** project the intro and ask, "Have you ever read an email on your phone and still seen it as unread on your laptop? Why?" before anyone plays.
- **Exit ticket:** the two-question check at the end is a ready-made exit ticket. Follow up by asking students to write one sentence each on what IMAP, POP3, and SMTP do.
- **Checking completion:** there is no code. Students show you the "Mission accomplished" screen or take a screenshot. Progress lives only in the browser tab and resets if the page reloads, so have them screenshot before closing.
- **Pairs work well:** one student drives while the other predicts what each device will show before they switch to it.

## Run it locally

Everything is in one `index.html` file.

```bash
git clone https://github.com/richardtokar/IMAP.git
cd IMAP
# then open index.html in any modern browser
```

## License

Released under the [MIT License](LICENSE). © 2026 Richard Tokar. Teachers: feel free to use and adapt it with your classes.

## About

Built by [Richard Tokar](https://richardtokar.us), Computer Technology teacher at OCM BOCES.
